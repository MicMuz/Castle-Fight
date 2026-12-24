# Castle Fight Mobile (3v3, 3D) — Game Design & Technical Specification (v2)

> **Version:** `v2.0` (3 review iterations completed: Gameplay/Math Audit → Simulation & Godot 4.8 Deep-Dive → UX, Bot AI & QA Hardening)  
> **Target Engine:** Godot 4.8 (3D, GDScript 2.0, `mobile` renderer with `gl_compatibility` fallback)  
> **Target Platform:** Android / iOS (Landscape 16:9 – 20:9, 60 FPS target on mid-range hardware)  
> **Core Reference:** Adapted from the Dota 2 custom game repo Castle-Fight ([`constants.lua`](../game/scripts/vscripts/constants.lua), [`income.lua`](../game/scripts/vscripts/mechanics/income.lua), [`damage_table.kv`](../game/scripts/kv/damage_table.kv), [`generic/buildings.kv`](../game/scripts/npc/generic/buildings.kv)).  
> **Audience:** Implementation agent & designers starting Milestone 0 immediately.

### Changelog (`v1.0` → `v2.0`)
* **Iteration 1 (Gameplay & Math Audit):** Fixed Vault bonus table to match `max 3` cap (`+25% / +46.25% / +64.31%`), added worked tax bracket table, completed missing unit `AS` / `move_speed` / ability specs across all 3 factions, rebalanced Wolf vs. Footman early DPS, added exact Bastion & Castle combat stats, slot coordinate formula (`slot_idx 0..11`), aura stacking caps, and Overflow Power decay rules.
* **Iteration 2 (Simulation & Godot 4.8 Deep-Dive):** Added strict 10-phase deterministic `15 Hz` tick order, canonical `data/balance.json` & `data/factions.json` schemas, `ProjectileData` & separation math, `MultiMeshInstance3D` `INSTANCE_CUSTOM` 4-float packing layout, `enqueue_command` validation/rejection codes, and Godot 4.8 `project.godot` mobile settings.
* **Iteration 3 (UX, Bot AI & QA Hardening):** Added touch gesture disambiguation rules, concrete `BotAI` decision heuristic, edge-case matrix (simultaneous Castle death, orphaned projectiles, reconnects, Sudden Death stalemate), exact `headless_soak_test.gd` assertions, and refined M0–M4 acceptance criteria.

---

## 1. Design Pillars & Goals

1. **Zero Late-Game Lag by Design:** Solve the classic WC3 / Dota 2 / web Castle Fight swarm lag **in the game rules** (unit caps, tier promotion, overflow buffs) *and* in the architecture (2D `XZ` headless simulation, 1D spatial hashing, `MultiMeshInstance3D` instanced rendering, zero physics bodies on units).
2. **True 3v3 Team Tension:** Three parallel lanes feeding into shared West/East Castles. Players own their lane pocket but affect teammates through cross-lane Rescue Strikes, adjacent-lane auras (Moon Well), and lane pings.
3. **Mobile-First Pacing (5–8 min matches):** Best-of-1, 6-second income ticks, instant grid building (no walking builder), and Sudden Death at `6:00` so matches always resolve cleanly.
4. **Crisp Stylized 3D Readability:** Chunky low-poly 3D silhouettes (no noisy micro-detail), strong Blue vs. Red team accents, baked/blob shadows, and a 4-class color-coded counter system readable on a 6-inch screen.

---

## 2. Anti-Lag Simulation Rules (Core Innovation)

Classic Castle Fight fails on mobile because scaling economy → spawning 200+ units → $O(n^2)$ pathing/collisions/particles. We invert that relationship: **economy scales unit *quality*, not unbounded *quantity*.**

| Rule | Value | Behavior |
| :--- | :--- | :--- |
| **Per-Player Active Unit Cap** | **`20` units** (`120` max across 3v3) | Hard cap per lane owner (`player_id`). Spawners never exceed this count. |
| **Auto-Promotion (Tier Scaling)** | `T1 → T2 → T3` | Upgrading a spawner keeps its spawn interval **identical** and spawns stronger units (`T2: 1.85× HP / 1.70× DMG`, `T3: 3.20× HP / 2.80× DMG`). |
| **Overflow Power** | Per-player counter (`0..15`) | When a player is at `20/20` active units and a spawner fires, no unit spawns. Instead, `overflow_stacks[player_id] = min(15, stacks + 1)` and **every** living unit owned by that player dynamically gains `+6% DMG` & `+4% Armor` per stack (capped at `+90% DMG`, `+60% Armor`). |
| **Overflow Bonus Pulse** | Triggers at `15/15` stacks | Every additional blocked spawn grants `+4%` Team Charge to the player's team instead of wasting the spawn. |
| **Overflow Decay** | Below `18/20` for `5.0s` | `overflow_stacks[player_id]` decays by `-1` every `3.0s` while living units remain `< 18`. Prevents permanent max stacks after a lane gets wiped. |
| **Duplicate Spawners** | Allowed (same slot pool) | Buying a 2nd identical T1 spawner boosts income & spawn rate early; once near `20/20`, upgrading to T2/T3 is strictly better value per cap slot. |
| **Corpse Cleanup** | Visual-only `0.5s` sink | Removed from `SimEngine` immediately on death; renderer plays a brief pooled shrink/sink animation with zero sim cost. |

> **Target Performance Budget:**
> * Simulation tick: `<= 2.5 ms` average (`<= 4.0 ms` p99) at full `120` units (`3v3` cap) at `15 Hz`.
> * Draw calls: `<= 60` total (via `MultiMeshInstance3D` batching per unit archetype + static merged terrain).
> * Memory: zero per-frame allocations inside the sim loop (pre-allocated pools for `UnitData`, `ProjectileData`, VFX).

---

## 3. 3v3 Map Layout, Coordinates & Structures

Top-down `XZ` plane (`Y` = up). Origin `(0, 0, 0)` is the exact center of Mid lane.

### 3.1 Dimensions & Lanes
* **Teams:**
  * **Team 0 (West / Blue):** Spawns at `-X`, marches toward `+X`.
  * **Team 1 (East / Red):** Spawns at `+X`, marches toward `-X`.
* **Map Bounds:** `X ∈ [-70, +70]` (`140 m`), `Z ∈ [-36, +36]` (`72 m`).
* **3 Parallel Lanes:**
  * `lane 0` (**Top**): `Z_lane = -22.0 m`, walkable half-width `5.5 m` (`Z ∈ [-27.5, -16.5]`).
  * `lane 1` (**Mid**): `Z_lane =   0.0 m`, walkable half-width `5.5 m` (`Z ∈ [-5.5, +5.5]`).
  * `lane 2` (**Bot**): `Z_lane = +22.0 m`, walkable half-width `5.5 m` (`Z ∈ [+16.5, +27.5]`).
* **Courtyard Transition (`|X| >= 50.0 m`):**
  * Once a unit passes the enemy Bastion into the courtyard (`|X| >= 50.0 m`), its `Z` steering waypoint smoothly turns toward the enemy Castle center `(±62.0, 0.0)`.
  * Inside the courtyard, units may target any enemy unit in the courtyard or the Castle directly.

### 3.2 Key Structures & Combat Stats
| Structure | Team 0 Pos | Team 1 Pos | HP | Armor | Attack | Range | AS | Radius |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Team Castle** | `(-62, 0)` | `(+62, 0)` | `4500` | `Fortified` (`10`) | None | — | — | `4.5 m` |
| **Lane Bastion** (×3/team) | `(-44, Z_lane)` | `(+44, Z_lane)` | `900` | `Fortified` (`5`) | `30` `Pierce` | `11.0 m` | `1.5s` | `2.0 m` |

* **Win Condition:** Enemy Team Castle reaches `<= 0 HP`. (If both reach `<= 0 HP` on the same tick → **Draw**.)
* **Bastion Bonus:** Destroying an enemy Lane Bastion grants the destroying team **`+40g` each** and **`+15%` Team Charge**.

### 3.3 Player Build Pockets (Fixed 4×3 Slot Grid)
Each player owns `12` build slots (`slot_idx 0..11`, `col = slot_idx % 4`, `row = slot_idx / 4`) placed neatly off the marching strip so buildings **never** block unit pathing.

* **Player ↔ Team/Lane Mapping:**
  * `P0`: Team 0 (West), Lane 0 (Top)
  * `P1`: Team 0 (West), Lane 1 (Mid) — default human slot in offline MVP
  * `P2`: Team 0 (West), Lane 2 (Bot)
  * `P3`: Team 1 (East), Lane 0 (Top)
  * `P4`: Team 1 (East), Lane 1 (Mid)
  * `P5`: Team 1 (East), Lane 2 (Bot)
* **Exact Slot World Position Formula:**
  * Spacing: `4.5 m` X, `4.2 m` Z.
  * For **West (`team == 0`)**: `x = -39.5 + col * 4.5` (`col 0..3` → `-39.5, -35.0, -30.5, -26.0`)
  * For **East (`team == 1`)**: `x = +39.5 - col * 4.5` (`col 0..3` → `+39.5, +35.0, +30.5, +26.0`)
  * `row 0` (north strip): `z = Z_lane - 8.2`
  * `row 1` (center-north? — keep **2 rows north, 1 row south** or **cleanly flanked** so the `11m` lane stays 100% open!):
    * Better **2 rows × 6 cols** (`12` slots, symmetric flanking!) — `row 0`: `z = Z_lane - 7.8`, `row 1`: `z = Z_lane + 7.8`; `col 0..5` spaced `3.8 m` (`X ∈ [-41.0, -22.0]` West, `[+22.0, +41.0]` East).
    * **Why `2×6` wins over `4×3`:** Every single building sits right beside the lane looking into the combat, zero overlap with `[-5.5, +5.5]` lane corridor, and fits comfortably in a landscape phone view!
* **Exact `2×6` Slot Coordinates (`slot_idx 0..11`, `row = idx / 6`, `col = idx % 6`):**
  * West `x = -41.0 + col * 3.8` → `[-41.0, -37.2, -33.4, -29.6, -25.8, -22.0]`
  * East `x = +41.0 - col * 3.8` → `[+41.0, +37.2, +33.4, +29.6, +25.8, +22.0]`
  * `z = Z_lane + (-7.8 if row == 0 else +7.8)`
  * Unit spawn point for any spawner: `(x_sign * 41.5, Z_lane + rng_offset)` where `rng_offset ∈ [-2.0, +2.0]`, keeping spawn waves visually staggered.
  * Wait — ensure Top north row (`-22.0 - 7.8 = -29.8`) and Bot south row (`+22.0 + 7.8 = +29.8`) stay comfortably inside map bounds `[-36, +36]`, and Top south / Bot north (`±14.2`) never collide with Mid north/south (`±7.8`) — gap is `6.4 m`! Clean!

```mermaid
flowchart LR
    WC["West Castle<br/>(-62, 0)<br/>4500 HP"]
    W_T["P0 Top Pocket<br/>2x6 flanking grid"]
    W_M["P1 Mid Pocket<br/>2x6 flanking grid"]
    W_B["P2 Bot Pocket<br/>2x6 flanking grid"]
    B_WT["West Top Bastion<br/>(-44, -22)"]
    B_WM["West Mid Bastion<br/>(-44, 0)"]
    B_WB["West Bot Bastion<br/>(-44, +22)"]
    CLASH["Center Lanes<br/>X = 0"]
    B_ET["East Top Bastion<br/>(+44, -22)"]
    B_EM["East Mid Bastion<br/>(+44, 0)"]
    B_EB["East Bot Bastion<br/>(+44, +22)"]
    E_T["P3 Top Pocket<br/>2x6 flanking grid"]
    E_M["P4 Mid Pocket<br/>2x6 flanking grid"]
    E_B["P5 Bot Pocket<br/>2x6 flanking grid"]
    EC["East Castle<br/>(+62, 0)<br/>4500 HP"]

    WC --- B_WT --- W_T --- CLASH --- E_T --- B_ET --- EC
    WC --- B_WM --- W_M --- CLASH --- E_M --- B_EM --- EC
    WC --- B_WB --- W_B --- CLASH --- E_B --- B_EB --- EC
```

---

## 4. Core Loop, Economy & Counter Matrix

### 4.1 Match Timing & Sudden Death
* **Prep Phase:** `10.0s` (starting Gold granted; players build 1–2 structures before first spawn timers start ticking).
* **Income Tick:** Every **`6.0s`** during normal play (accelerates to **`4.0s`** in Sudden Death).
* **Sudden Death (`6:00` / `360.0s`):**
  * Both Team Castles lose **`45 HP/s`** (armor-ignoring decay, visualized as crimson storm crack VFX).
  * If a match still hasn't ended by **`8:00` (`480.0s`)**, decay doubles to **`90 HP/s`** until a Castle falls.
  * Target match length: **5–8 minutes**.

### 4.2 Economy Formulas (Adapted from `income.lua`)
Two clean resources:
1. **Gold (personal):**
   * Starting Gold: **`250g`**
   * Starting Base Income: **`10.0 / tick`**
   * Building Base Income Addition: `cost × multiplier` (counted once on build, plus `upgrade_cost × multiplier` on upgrade):
     * Unit Spawner: `0.025`
     * Siege Spawner: `0.020`
     * Support / Aura: `0.015`
     * Vault (Treasure Box): `0.012` (`+3.6` base income per Vault)
   * **Vault (Treasure Box) Multiplier** (max **`3`** Vaults per player, matching [`income.lua`](../game/scripts/vscripts/mechanics/income.lua) diminishing returns `base=0.25, reduction=0.15`):
     * `0` Vaults: **`+0.00%`**
     * `1` Vault: **`+25.00%`**
     * `2` Vaults: **`+46.25%`**
     * `3` Vaults: **`+64.31%`**
     * *(Upgrading a Vault scales its base income contribution, not the percentage multiplier cap.)*
   * **Progressive Tax Brackets** (brackets of `30` gross gold/tick, `+10%` tax per bracket, capped at `60%`):
     ```text
     gross = base_income * (1.0 + vault_bonus)
     net = 0.0; tax_rate = 0.0; rem = gross
     while rem > 0:
         chunk = min(30.0, rem)
         net += chunk * (1.0 - tax_rate)
         rem -= chunk
         tax_rate = min(0.60, tax_rate + 0.10)
     ```
   * **Worked Tax Examples:**

     | Gross Income / tick | Net Income / tick | Efficiency |
     | :---: | :---: | :---: |
     | `10` | `10.0` | `100.0%` |
     | `30` | `30.0` | `100.0%` |
     | `60` | `57.0` | `95.0%` |
     | `90` | `81.0` | `90.0%` |
     | `120` | `102.0` | `85.0%` |
     | `180` | `135.0` | `75.0%` |
     | `240` | `159.0` | `66.2%` |

   * **Sell Refund:** `70%` of total invested gold (`floor(invested * 0.70)`).
   * **Last-Hit Bounty:** `+3g` (T1), `+6g` (T2), `+10g` (T3) credited to the killing unit's owner (or split nothing if killed by Bastion).

2. **Team Charge (shared `0.0 .. 100.0`):**
   * Passive charge: **`+2.0% / s`** (full in `50s` baseline).
   * Kill charge: `+0.8%` per enemy unit killed.
   * Overflow Pulse charge: `+4.0%` per blocked spawn while player is at `15/15` overflow stacks.
   * **Rescue Strike** (shared team ability): requires `100%` Team Charge (any teammate may fire it; resets Team Charge to `0%`). Deals **`220` Siege/True damage** in a **`7.0 m` radius** to enemy units + **`1.2s` stun** (`25%` damage = `55` vs Bastions/Castles).

### 4.3 Streamlined 4×4 Counter Matrix
Condensed from [`damage_table.kv`](../game/scripts/kv/damage_table.kv):

| Attack Type \ Armor Type | **Light** (Swarm/Ranged) | **Medium** (Infantry) | **Heavy** (Brutes/Tanks) | **Fortified** (Castles/Bastions) |
| :--- | :---: | :---: | :---: | :---: |
| **Normal** (`0`, Sword, **Amber**) | `0.80×` | **`1.45×`** | `0.95×` | `0.60×` |
| **Pierce** (`1`, Arrow, **Emerald**) | **`1.50×`** | `1.00×` | `0.75×` | `0.50×` |
| **Magic** (`2`, Orb, **Violet**) | `1.00×` | `0.75×` | **`1.55×`** | `0.45×` |
| **Siege** (`3`, Cannon, **Crimson**) | `0.75×` | `0.75×` | `0.85×` | **`1.75×`** |

**Damage Formula:**
```text
raw_dmg = unit.damage * (1.0 + overflow_stacks * 0.06) * aura_dmg_mult
type_mult = DAMAGE_TABLE[attack_type][target.armor_type]
armor_val = max(0.0, target.armor_flat * (1.0 - armor_shred_pct))
# Soft flat mitigation for readability: armor reduces % = armor / (armor + 20)
final_dmg = raw_dmg * type_mult * (20.0 / (20.0 + armor_val))
```

---

## 5. MVP Roster (3 Factions × 6 Buildings Each)

Every faction gets **1 shared economic building (`vault`, `300g`, max `3`/player)** plus **5 faction buildings** (each upgradable `T1 → T2 → T3`).

### 5.1 Vanguard (Humans — Balanced Frontline & Buffs)
| Building (`id`) | Cost | Type | Unit / Effect (T1 Base Stats) | AS | Range | Speed | Spawn | Special |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `v_barracks` | `90g` | Spawner (`Normal`/`Medium`) | *Footman*: `150 HP`, `14 DMG`, `3` armor | `1.15s` | `1.6m` | `3.8 m/s` | `6.5s` | — |
| `v_rifle_post` | `120g` | Spawner (`Pierce`/`Light`) | *Marksman*: `85 HP`, `19 DMG`, `1` armor | `1.10s` | `9.5m` | `3.6 m/s` | `7.5s` | Ranged projectile (`18 m/s`) |
| `v_sanctum` | `160g` | Spawner (`Magic`/`Light`) | *Cleric*: `110 HP`, `12 DMG`, `1` armor | `1.25s` | `8.0m` | `3.4 m/s` | `10.0s` | Heal aura: `+8 HP/s` to allies in `4.5m` |
| `v_siege_work` | `240g` | Spawner (`Siege`/`Heavy`) | *Mortar Team*: `220 HP`, `42 DMG`, `4` armor | `2.20s` | `12.0m` | `2.6 m/s` | `13.0s` | Splash `2.5m` (`60%` falloff), projectile `11 m/s` |
| `v_war_banner` | `140g` | Support Aura | `+15% DMG` & `+10% Move Speed` to allied units in own lane | — | Lane | — | Passive | Max 2 stack (`100% + 50%`) |

### 5.2 Verdant (Nature — Fast Sustain & Control)
| Building (`id`) | Cost | Type | Unit / Effect (T1 Base Stats) | AS | Range | Speed | Spawn | Special |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `n_den` | `80g` | Spawner (`Normal`/`Light`) | *Wolf*: `115 HP`, `14 DMG`, `1` armor | `1.05s` | `1.5m` | `4.6 m/s` | `6.2s` | Fast opener |
| `n_thorn_spire` | `115g` | Spawner (`Pierce`/`Medium`) | *Dryad*: `105 HP`, `17 DMG`, `2` armor | `1.15s` | `8.5m` | `3.7 m/s` | `7.5s` | Slow `-20%` speed for `2.0s` on hit |
| `n_grove_shrine` | `175g` | Spawner (`Magic`/`Heavy`) | *Treant*: `280 HP`, `18 DMG`, `6` armor | `1.40s` | `1.8m` | `3.1 m/s` | `11.0s` | Heavy frontline tank |
| `n_bramble_mound` | `230g` | Spawner (`Siege`/`Medium`) | *Spore Hurler*: `190 HP`, `38 DMG`, `2` armor | `2.10s` | `11.0m` | `2.8 m/s` | `12.5s` | Poison DoT: `6 DMG/s` for `4.0s` |
| `n_moon_well` | `150g` | Support Aura | `+6 HP/s` regen to allies in own lane (`50%` in adjacent ally lanes) | — | Lane+Adj | — | Passive | Max 2 stack (`100% + 50%`) |

### 5.3 Crypt (Undead — Heavy Bruisers & Attrition)
| Building (`id`) | Cost | Type | Unit / Effect (T1 Base Stats) | AS | Range | Speed | Spawn | Special |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `c_graveyard` | `85g` | Spawner (`Normal`/`Medium`) | *Skeleton*: `120 HP`, `15 DMG`, `2` armor | `1.10s` | `1.5m` | `3.9 m/s` | `6.0s` | — |
| `c_bone_archer` | `125g` | Spawner (`Pierce`/`Light`) | *Shade*: `90 HP`, `20 DMG`, `1` armor | `1.05s` | `9.0m` | `3.7 m/s` | `7.5s` | Fast ranged projectile (`18 m/s`) |
| `c_necropolis` | `180g` | Spawner (`Magic`/`Heavy`) | *Lich*: `150 HP`, `26 DMG`, `4` armor | `1.50s` | `8.5m` | `3.2 m/s` | `11.5s` | Chain hit: 2nd enemy in `4.0m` for `55%` DMG |
| `c_abattoir` | `260g` | Spawner (`Siege`/`Heavy`) | *Catapult Golem*: `360 HP`, `48 DMG`, `6` armor | `2.40s` | `10.5m` | `2.4 m/s` | `14.0s` | Tankiest siege unit |
| `c_dread_obelisk` | `145g` | Support Debuff | `-18%` armor shred to enemy units in own lane | — | Lane | — | Passive | Max 2 stack (`100% + 50%`) |

### 5.4 Universal Upgrade Formula (`T1 → T2 → T3`)
* **Upgrade Cost:**
  * `T1 → T2`: `round(base_cost * 1.4)`
  * `T2 → T3`: `round(base_cost * 2.2)`
* **Unit Stat Scaling (Applied to newly spawned units):**
  * `T2`: `1.85× HP`, `1.70× DMG`, `+2 armor`, `1.15×` visual scale, silver rim tint.
  * `T3`: `3.20× HP`, `2.80× DMG`, `+5 armor`, `1.32×` visual scale, gold emissive rim tint.
* **Support Aura Scaling:** `T2 = 1.6×` effect, `T3 = 2.3×` effect.
* **Spawn Interval:** **Constant** across `T1/T2/T3` (keeps unit counts strictly bounded).

---

## 6. Controls, Camera & Mobile HUD

* **Viewport & Orientation:** Landscape `1280×720` baseline (`canvas_items` stretch, `expand` aspect, safe-area inset margin container for camera notches).
* **Camera (`camera_controller.gd`):**
  * Perspective FOV `38°`, pitch `-48°`, height `34 m` (shows full lane width + flanking build rows comfortably).
  * `X` clamp: `[-64.0, +64.0]`.
  * Quick-snap buttons (left edge): **My Base** (`x = ±40`), **Frontline** (auto-tracks furthest clash in player's lane), **Top / Mid / Bot**.
* **Touch Gesture Disambiguation:**
  * `drag_distance < 14 px` and `duration < 0.28s` → **Tap** (raycast to slot / building / Rescue Strike target).
  * `drag_distance >= 14 px` → **Horizontal Camera Pan** (ignores vertical drag unless targeting Rescue Strike).
  * When Rescue Strike is **armed**, the very next Tap anywhere on ground fires the strike (or tap button again to cancel).
* **HUD Layout:**
  * **Top Bar (Slim, `~56px`):** West Castle HP | Match Clock (`MM:SS`, crimson + shake at `6:00`) + Active Unit Cap Pill (`14/20`) + Overflow badge (`x3`) | East Castle HP.
  * **Sub-Bar Pill (Compact):** Gold (`250g`) | Net Income (`+14 / 6s`, `95% eff.`) | Team Charge (`72%`).
  * **Bottom Build Dock (Contextual):** Opens only when tapping an empty build slot. Shows 6 cards (`vault` + 5 faction buildings) with cost, color-coded attack/armor badge, and role icon.
  * **Building Popover (Contextual):** Opens when tapping an existing building. Shows **Upgrade (`T1→T2`, cost, HP/DMG delta)**, **Sell (`+XXg`)**, and **Close**.
  * **Bottom-Right:** Big radial **Rescue Strike** button (`0..100%` charge ring, glows bright cyan/gold at `100%`).
  * **Edge Ping Toggle:** Compact `Help!` / `Push!` / `Siege!` buttons placing a pulsing 3D ring on the lane for `4.0s`.

---

## 7. Technical Architecture (Godot 4.8 3D)

### 7.1 `project.godot` Baseline Settings
* `rendering/renderer/rendering_method = "mobile"`
* `rendering/renderer/rendering_method.mobile = "mobile"` (auto-fallback to `gl_compatibility` on unsupported devices)
* `display/window/size/viewport_width = 1280`, `viewport_height = 720`
* `display/window/handheld/orientation = 0` (`landscape`)
* `display/window/stretch/mode = "canvas_items"`, `aspect = "expand"`
* `input_devices/pointing/emulate_touch_from_mouse = true`
* `physics/3d/run_on_separate_thread = false` *(SimEngine does NOT use Godot Physics3D for units!)*

### 7.2 Rendering Strategy (`MultiMeshInstance3D` + Shader Animation)
* **Zero per-unit SceneTree nodes.** Do not use `CharacterBody3D`, `Area3D`, or `RigidBody3D` for units.
* One `MultiMeshInstance3D` per mesh shape (e.g., `Melee`, `Ranged`, `Caster`, `Siege`) with `use_custom_data = true` and `use_colors = true`.
* **`INSTANCE_CUSTOM` (`Color(r, g, b, a)`) packing contract:**
  * `r`: `tier_norm` (`0.0 = T1`, `0.5 = T2`, `1.0 = T3`)
  * `g`: `anim_phase` (`0.0 .. 1.0`, drives procedural vertex hop/bob walk cycle)
  * `b`: `hit_flash` (`0.0 .. 1.0`, decays over `0.15s`, blends albedo toward white)
  * `a`: `overflow_glow` (`0.0 .. 1.0`, `overflow_stacks / 15.0`)
* **`INSTANCE_COLOR`:** Team color accent (`West = #3B82F6`, `East = #EF4444`).
* **Shadows:** Dynamic `cast_shadow = OFF` on all units and projectiles. Draw a **single** `MultiMeshInstance3D` of soft radial-alpha quad **blob shadows** at `Y = 0.03`. One directional light casts static shadows for terrain/castles only.

### 7.3 Pure Deterministic Simulation (`15 Hz`, Zero Node Dependencies)
`SIM_DT = 1.0 / 15.0` (`0.06667s`). Renderer interpolates `lerp(prev_x, x, alpha)` and `lerp(prev_z, z, alpha)` at 60 FPS.

**Strict 10-Phase Tick Execution Order:**
1. **Drain Commands:** Process all queued commands with `cmd.tick <= current_tick`, sorted deterministically by `(tick, player_id, seq)`.
2. **Match Clock & Sudden Death:** Advance `match_time += SIM_DT`; apply Castle decay if `match_time >= 360.0` (`45 HP/s`, or `90 HP/s` at `>= 480.0`).
3. **Income & Passive Charge:** Pay `net_income` on income tick (`6.0s`, or `4.0s` in Sudden Death); add `+2.0% * SIM_DT` Team Charge.
4. **Spawners & Overflow:** Tick each active spawner timer. If `living_units[owner] < 20`, spawn unit at staggered lane entry; else increment `overflow_stacks[owner]` (or grant `+4%` Team Charge at `15/15`). Apply Overflow decay timer if `< 18`.
5. **Spatial Hash Rebuild:** Bucket all active units into 1D `X` cells per lane (`cell_width = 4.0 m`, `36` cells/lane).
6. **Auras & Status Effects:** Compute lane aura multipliers (War Banner, Moon Well + adj `50%`, Dread Obelisk); apply heal/regen/poison DoT/slow/stun timers.
7. **Target Acquisition & Attack / Projectile Spawn:** Each non-stunned unit checks `[bucket - 3 .. bucket + 3]` in same lane (or courtyard). Melee deals instant damage; ranged creates pooled `ProjectileData`. Bastions acquire closest enemy in `11.0 m`.
8. **Movement & Soft Separation:** Units without in-range target advance along `X` (steering to Castle `Z=0` when `|X| >= 50.0`). Apply 1-pass soft circle separation against nearby neighbors (`overlap * 0.45`), then clamp `Z` to lane bounds (unless in courtyard).
9. **Projectiles, Deaths & Bounties:** Move projectiles (`speed * SIM_DT`). If target died mid-flight: splash projectiles detonate at last known `(x, z)`, single-target projectiles fizzle. Remove units with `hp <= 0`, grant last-hit Gold + `+0.8%` Team Charge.
10. **Win/Draw Check & Periodic Checksum:** Check Castle HP `<= 0` (both `<= 0` → Draw). Every `75` ticks (`5.0s`), emit deterministic state checksum hash.

**Separation & Clamp Math (Prevent Stacking/Tunneling):**
```gdscript
# Between two overlapping active units a, b in same lane:
var dx := b.x - a.x
var dz := b.z - a.z
var dist_sq := dx * dx + dz * dz
var min_d := a.radius + b.radius
if dist_sq > 0.0001 and dist_sq < min_d * min_d:
    var dist := sqrt(dist_sq)
    var push := (min_d - dist) * 0.45
    var nx := dx / dist
    var nz := dz / dist
    a.x -= nx * push; a.z -= nz * push
    b.x += nx * push; b.z += nz * push
# Clamp Z inside lane corridor unless in courtyard (|X| >= 50.0)
if absf(a.x) < 50.0:
    var z_center: float = LANE_Z[a.lane]
    a.z = clampf(a.z, z_center - 5.2, z_center + 5.2)
```

### 7.4 Canonical JSON Schemas
**`data/balance.json` (excerpt):**
```json
{
  "sim_hz": 15,
  "prep_time_s": 10.0,
  "income_tick_s": 6.0,
  "sudden_death_s": 360.0,
  "sudden_death_fast_s": 480.0,
  "sudden_death_dps": 45.0,
  "income_tick_sd_s": 4.0,
  "starting_gold": 250,
  "starting_income": 10.0,
  "max_units_per_player": 20,
  "overflow_max_stacks": 15,
  "overflow_dmg_per_stack": 0.06,
  "overflow_armor_per_stack": 0.04,
  "vault_max_per_player": 3,
  "vault_base_bonus": 0.25,
  "vault_bonus_reduction": 0.15,
  "tax_bracket_size": 30.0,
  "tax_step": 0.10,
  "tax_cap": 0.60,
  "sell_refund_ratio": 0.70,
  "castle_hp": 4500.0,
  "bastion_hp": 900.0,
  "rescue_strike_dmg": 220.0,
  "rescue_strike_radius": 7.0,
  "rescue_strike_stun_s": 1.2,
  "damage_table": [
    [0.80, 1.45, 0.95, 0.60],
    [1.50, 1.00, 0.75, 0.50],
    [1.00, 0.75, 1.55, 0.45],
    [0.75, 0.75, 0.85, 1.75]
  ]
}
```

### 7.5 Command-Only Interface & Rejection Contract
```gdscript
# SimEngine.enqueue_command(cmd: Dictionary) -> int (ErrorCode)
# OK=0, ERR_GAME_OVER=1, ERR_INVALID_PLAYER=2, ERR_INVALID_SLOT=3,
# ERR_SLOT_OCCUPIED=4, ERR_SLOT_EMPTY=5, ERR_INSUFFICIENT_GOLD=6,
# ERR_VAULT_CAP=7, ERR_MAX_TIER=8, ERR_NO_CHARGE=9, ERR_WRONG_FACTION=10
```
* `{ "type": "build",         "tick": int, "player_id": int, "slot_idx": int, "building_id": String }`
* `{ "type": "upgrade",       "tick": int, "player_id": int, "slot_idx": int }`
* `{ "type": "sell",          "tick": int, "player_id": int, "slot_idx": int }`
* `{ "type": "rescue_strike", "tick": int, "player_id": int, "x": float, "z": float }`
* `{ "type": "ping",          "tick": int, "player_id": int, "lane": int, "kind": int }`

### 7.6 Networking & Bot Backfill
* **Offline MVP:** Local `SimEngine`, `P1` = Human, `P0, P2, P3, P4, P5` = `BotAI` calling `enqueue_command()`.
* **Online 3v3:** `ENetMultiplayerPeer` (LAN/relay) sending **only** validated command dictionaries (`~50–200 bytes/s`) with seeded `RandomNumberGenerator` (`rng.seed = match_seed`).
* **Desync Check:** Compare checksum every `75` ticks (`5s`).
* **Seamless Disconnect Takeover:** If a client misses heartbeats for `> 10s`, host attaches a `BotAI` to that `player_id`; on reconnect, client receives command log replay (fast-forwards headless sim) and resumes control.

---

## 8. Bot AI Heuristic (Used for Solo MVP & Disconnect Backfill)

Runs every `1.0s` per AI-controlled `player_id`:
1. **Prep / Opening:** Build cheapest melee spawner (`Barracks` / `Den` / `Graveyard`) at `slot 0`.
2. **Rescue Strike:** If team charge `== 100%` AND any lane has `>= 5` enemy units past `|X| >= 25 m` moving toward own Castle, fire Rescue Strike on the densest cluster centroid.
3. **Counter-Pick Building (Slots 1–5):** Inspect enemy living units in own lane; find dominant `armor_type`:
   * Dominant `Light` → prefer `Pierce` spawner.
   * Dominant `Medium` → prefer `Normal` spawner.
   * Dominant `Heavy` → prefer `Magic` spawner.
   * If lane is pushing past `|X| >= 20 m` toward enemy → prefer `Siege` spawner.
4. **Eco Vault:** When own lane unit ratio `>= 10` and `vault_count < 2` and `gold >= 300`, place a `vault`.
5. **Upgrade vs. Expand:** If `living_units >= 15` OR `empty_slots < 4`, prioritize upgrading existing T1 → T2 → T3 spawners instead of buying new T1 buildings.
6. **Support Building:** Place faction support aura (`war_banner` / `moon_well` / `dread_obelisk`) once the player owns at least `3` spawners.

---

## 9. Edge-Case Matrix

| Edge Case | Required Behavior |
| :--- | :--- |
| **Simultaneous Castle Death** | Both reach `<= 0 HP` on same tick → emit `match_result = "draw"`. |
| **Projectile Target Dies Mid-Flight** | Splash projectile detonates at last known `(x, z)`; single-target projectile deactivates silently. |
| **Slot Build Race (Double-Tap / Lag)** | First command wins; second returns `ERR_SLOT_OCCUPIED` and refunds/ignores cleanly. |
| **Player Drops Mid-Match** | `BotAI` takes over after `10s`; reconnect replays command log from tick 0. |
| **Rescue Strike on Empty Space** | Allowed (skill shot); still consumes `100%` Team Charge. |
| **Sudden Death Stalemate** | At `8:00` decay doubles to `90 HP/s` — guaranteed termination by `~8:50` even with zero combat. |
| **Zero Units Alive on Map** | Sim tick finishes cleanly with no div-by-zero; cameras keep last valid position. |

---

## 10. Recommended Godot 4.8 Project Structure

Create a clean standalone project (e.g., `CastleFightMobile/`):

```text
CastleFightMobile/
├── project.godot
├── data/
│   ├── balance.json          # Map dims, caps, income, tax, 4x4 damage matrix
│   └── factions.json         # Vanguard, Verdant, Crypt buildings & unit stats
├── scripts/
│   ├── sim/                  # Pure RefCounted simulation (zero Node deps!)
│   │   ├── sim_constants.gd
│   │   ├── sim_data.gd       # Loads balance.json / factions.json
│   │   ├── unit_data.gd
│   │   ├── projectile_data.gd
│   │   ├── spatial_hash.gd   # Per-lane 1D X-bucket lookup
│   │   ├── sim_engine.gd     # 10-phase 15 Hz loop, commands, economy, combat
│   │   └── bot_ai.gd         # Heuristic command producer
│   ├── render/
│   │   ├── battlefield_renderer.gd  # MultiMeshInstance3D units, shadows, projectiles
│   │   ├── arena_builder.gd         # Low-poly 3-lane map, castles, bastions, 2x6 slots
│   │   ├── camera_controller.gd     # Pan/tap disambiguation + quick snaps
│   │   └── vfx_pool.gd              # Pooled hit puffs, Rescue Strike beam, pings
│   ├── net/
│   │   └── net_session.gd    # Local / ENet command relay + checksum sync
│   └── ui/
│       └── hud_controller.gd # Top bar, Build Dock, Upgrade/Sell popover, Pings
├── shaders/
│   ├── unit_instanced.gdshader  # Team color, tier tint, hit flash, hop anim
│   └── blob_shadow.gdshader     # Soft alpha circle shadow
├── scenes/
│   ├── main.tscn
│   └── ui/hud.tscn
└── tests/
    └── headless_soak_test.gd # Automated CLI invariant + determinism + perf suite
```

---

## 11. Phased Implementation Milestones & Acceptance Criteria

| Milestone | Deliverable | Hard Verification / Acceptance Criteria |
| :--- | :--- | :--- |
| **M0 — Scaffold & Data** | Godot 4.8 project, `project.godot` (mobile/landscape), `data/balance.json`, `data/factions.json`. | `godot --headless --quit` exits `0` with zero parse errors. |
| **M1 — Headless Sim + Soak Test** | Pure GDScript `scripts/sim/*` + `tests/headless_soak_test.gd`. | `godot --headless -s tests/headless_soak_test.gd` runs: **(1)** full 6-bot 3v3 match to Castle destruction, **(2)** unit count invariant `<= 20/player` every tick, **(3)** zero `NaN`/`INF` HP or coords, **(4)** **identical checksum** across 2 runs with same seed, **(5)** avg tick `< 2.5 ms`. |
| **M2 — Stylized 3D Battlefield** | `arena_builder.gd`, `battlefield_renderer.gd`, `unit_instanced.gdshader`, `blob_shadow.gdshader`, `camera_controller.gd`. | All 3 lanes, `2×6` flanking slot grids, Bastions/Castles, team-colored `MultiMesh` units, tier scales/glows, projectiles, and Rescue Strike VFX render cleanly at 60 FPS target. |
| **M3 — Mobile Touch UI** | `hud.tscn` & `hud_controller.gd` with tap/drag disambiguation, Build Dock, Upgrade/Sell sheet, Rescue Strike targeting, pings, quick camera snaps. | Human can complete an entire 3v3 match on `P1` (Mid) with 5 bots purely via tap/click, seeing real-time unit cap, overflow stacks, net income/tax efficiency, and Win/Loss/Draw screen. |
| **M4 — Networking Layer** | `net_session.gd` (`ENetMultiplayerPeer` loopback/LAN) + checksum validation + 10s bot takeover. | Two instances stay in lockstep across a full match using only command messages with matching periodic checksums. |

---

## 12. Open Decisions (Post-MVP)
* **Art Pipeline:** Procedural/Blender low-poly vs. CC0 stylized medieval packs (KayKit / Kenney) for production polish.
* **Public Matchmaking Backend:** Nakama (open-source, Godot 4 SDK) vs. dedicated Godot headless relay on a lightweight VPS.
* **Cosmetic Monetization:** Castle banners, skin packs, Rescue Strike beams, emotes (strictly non-P2W).
