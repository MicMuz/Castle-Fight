# Castle Fight Mobile (3v3, 3D) — Game Design & Technical Specification

> **Target Engine:** Godot 4.8 (3D, GDScript 2.0, `mobile` renderer with `gl_compatibility` fallback)  
> **Target Platform:** Android / iOS (Landscape 16:9 – 20:9, 60 FPS target on mid-range hardware)  
> **Core Reference:** Adapted from the Dota 2 custom game repo [Castle-Fight](file:///home/antigravity/MicMuz/Castle-Fight) ([`constants.lua`](../game/scripts/vscripts/constants.lua), [`income.lua`](../game/scripts/vscripts/mechanics/income.lua), [`damage_table.kv`](../game/scripts/kv/damage_table.kv), [`generic/buildings.kv`](../game/scripts/npc/generic/buildings.kv)).  
> **Audience:** Implementation agent & designers starting Milestone 0 immediately.

---

## 1. Design Pillars & Goals

1. **Zero Late-Game Lag by Design:** Solve the classic WC3 / Dota 2 / web Castle Fight swarm lag **in the game rules** (unit caps, tier promotion, overflow buffs) *and* in the architecture (2D `XZ` headless simulation, spatial hashing, `MultiMeshInstance3D` instanced rendering, zero physics bodies on units).
2. **True 3v3 Team Tension:** Three parallel lanes feeding into shared West/East Castles. Players own their lane pocket but affect teammates through cross-lane Rescue Strikes, global buffs, and lane pings.
3. **Mobile-First Pacing (5–8 min matches):** Best-of-1, 6-second income ticks, instant grid building (no walking builder), and a Sudden Death clock at 6:00 so matches always resolve cleanly.
4. **Crisp Stylized 3D Readability:** Chunky low-poly 3D silhouettes (no noisy micro-detail), strong Blue vs. Red team accents, baked/blob shadows, and a 4-class color-coded counter system readable on a 6-inch screen.

---

## 2. Anti-Lag Simulation Rules (Core Innovation)

Classic Castle Fight fails on mobile because scaling economy → spawning 200+ units → $O(n^2)$ pathing/collisions/particles. We invert that relationship: **economy scales unit *quality*, not unbounded *quantity*.**

| Rule | Value | Behavior |
| :--- | :--- | :--- |
| **Per-Player Active Unit Cap** | **20 units** (120 max total on map across 3v3) | Hard cap per lane owner. Spawners never exceed this count. |
| **Auto-Promotion (Tier Merging)** | T1 → T2 → T3 | When a spawner is upgraded **or** a player owns duplicate spawners of the same type, it spawns higher-tier units instead of more weak units (e.g., 1 unit at `2.4× HP`, `2.0× DPS`, `1.22× scale` with tier trim/glow). |
| **Overflow Power** | Active when player is at `20/20` units | Any spawn timer that fires at cap does **not** create a unit. Instead, it grants `+1 Overflow Stack` to the player's living lane units (`+6% DMG`, `+4% Armor`, max 15 stacks, shown via a subtle gold chevron/aura). At 10 stacks, every subsequent overflow spawns a free mini-barrage pulse or charges Team Rescue Strike by `+4%`. |
| **Duplicate Spawner Rule** | Optional optimization | Placing a 2nd identical T1 spawner is allowed (increases spawn cadence & income), but if total player units hit 20, it naturally feeds Overflow Power or encourages upgrading to T2/T3. |
| **Corpse Cleanup** | Instant / `0.6s` sink animation | No persistent corpse entities on the field (reduces memory/UI clutter). |

> **Target Performance Budget:**
> * Simulation tick: `<= 2.5 ms` at full 120 units (3v3 max cap) at `15 Hz`.
> * Draw calls: `<= 60` total (via `MultiMeshInstance3D` batching per unit archetype + static merged terrain).
> * Memory: zero per-frame allocations inside the sim loop (object pooling for projectiles, damage numbers, VFX).

---

## 3. 3v3 Map Layout & Coordinate System

Top-down `XZ` plane (`Y` = up). Origin `(0, 0, 0)` is the exact center of Mid lane.

* **Teams:**
  * **Team 0 (West / Blue):** Spawns at `-X`, attacks toward `+X`.
  * **Team 1 (East / Red):** Spawns at `+X`, attacks toward `-X`.
* **Map Dimensions:**
  * Total length (`X`): `140 m` (`-70` to `+70`).
  * Total width (`Z`): `72 m` (`-36` to `+36`).
* **3 Parallel Lanes:**
  * **Top Lane:** `Z = -22 m` (walkable corridor half-width: `5.5 m`)
  * **Mid Lane:** `Z = 0 m` (walkable corridor half-width: `5.5 m`)
  * **Bot Lane:** `Z = +22 m` (walkable corridor half-width: `5.5 m`)
  * Lane dividers are low stylized cliffs/rivers (`~11 m` wide) — units **cannot** cross lanes except at the Castle Courtyard (`|X| >= 50 m`). This keeps 3v3 clashes cleanly partitioned and cheap to compute.
* **Key Structures per Team:**
  * **Shared Team Castle:** West at `(-62, 0)`, East at `(+62, 0)`. HP: `4500`, Armor: `Fortified (10)`. **Win Condition:** Destroy enemy Castle.
  * **Lane Bastion (Optional outer defense tower per lane):** West at `(-44, Z_lane)`, East at `(+44, Z_lane)`. HP: `900`, fires mild defensive bolts to prevent instant cheese rushes.
* **Player Build Pockets (Fixed Slot Grid — No Freeform Placement / No Caging):**
  * Each of the 6 players owns **1 lane pocket** on their side: `4 columns × 3 rows = 12 build slots` per player.
  * Slot size: `4.0 m × 4.0 m` (world center spacing `4.5 m`).
  * West pocket `X` range: `[-40, -26]` (facing toward center).
  * East pocket `X` range: `[+26, +40]`.
  * Row offsets centered around each lane's `Z_lane` (placed just off the marching strip so buildings never block pathing).
  * **Buildings cannot be attacked until the lane is pushed into the pocket** — in MVP, units march straight down the center strip to attack the enemy Bastion and Castle (faster, cleaner, zero path-blocking bugs). Buildings can still be targeted by Rescue Strike or future siege spells.

```mermaid
flowchart LR
    WC["West Castle<br/>(-62, 0)<br/>4500 HP"]
    W_T["P0 Pocket (Top)<br/>4x3 Build Grid"]
    W_M["P1 Pocket (Mid)<br/>4x3 Build Grid"]
    W_B["P2 Pocket (Bot)<br/>4x3 Build Grid"]
    MID_T["Top Clash<br/>(0, -22)"]
    MID_M["Mid Clash<br/>(0, 0)"]
    MID_B["Bot Clash<br/>(0, +22)"]
    E_T["P3 Pocket (Top)<br/>4x3 Build Grid"]
    E_M["P4 Pocket (Mid)<br/>4x3 Build Grid"]
    E_B["P5 Pocket (Bot)<br/>4x3 Build Grid"]
    EC["East Castle<br/>(+62, 0)<br/>4500 HP"]

    WC --- W_T --- MID_T --- E_T --- EC
    WC --- W_M --- MID_M --- E_M --- EC
    WC --- W_B --- MID_B --- E_B --- EC
```

---

## 4. Core Loop, Economy & Counter Matrix

### 4.1 Match Timing & Sudden Death
* **Prep Phase:** `10s` (starting Gold granted, players place first 1–2 buildings before first spawn wave).
* **Income Tick:** Every **`6.0s`** (down from `10s` in [`constants.lua`](../game/scripts/vscripts/constants.lua)).
* **Sudden Death (`6:00` / 360s):**
  * Both Castles begin losing `45 HP/s` armor-ignoring decay (visualized as glowing storm/cracks).
  * Income ticks accelerate to every `4.0s`.
  * Hard-capped match target: **5–8 minutes**.

### 4.2 Streamlined Economy (Adapted from `income.lua`)
Replace Gold + Lumber + Cheese with **2 clear resources**:
1. **Gold (personal):** Spent to construct, upgrade, and sell buildings.
   * Starting Gold: **`250`**
   * Starting Base Income: **`10 / tick`**
   * Building Income Bonus: each building adds `cost × multiplier` to base income per tick:
     * Unit Spawner: `0.025`
     * Siege Spawner: `0.020`
     * Support / Aura: `0.015`
     * Vault (Treasure Box): `0.012` + diminishing global income boost (same formula as [`income.lua`](../game/scripts/vscripts/mechanics/income.lua): 1st `+25%`, each subsequent `-15%` relative: `+25%`, `+46%`, `+64%`, `+79%`).
   * **Anti-Snowball Tax Brackets:** Progressive tax on income over `30` gold/tick (`+10%` per bracket of `30`, capped at `60%`). Displayed simply as a single **"Net Income: +XX (YY% eff.)"** readout.
   * **Sell Refund:** `70%` of total invested gold.
   * **Last-Hit Bounty:** Small gold trickle (`+2` to `+8` gold) for enemy units killed in your lane to reward winning the frontline.
2. **Team Charge (shared 0–100%):**
   * Passively charges `+2.0% / sec`, plus bonus charge from unit kills and Overflow Power.
   * Powers the **Rescue Strike** (shared team panic button, big radial tap): calls an orbital/meteor strike anywhere in any lane, dealing heavy AoE damage to enemy units (`220` dmg, `7m` radius) + brief stun (`1.2s`). Consumes `100%` Team Charge (cooldown `45s` implicit).

### 4.3 Streamlined 4×4 Counter Matrix
Condensed from the 7×6 matrix in [`damage_table.kv`](../game/scripts/kv/damage_table.kv) so mobile players can read counters at a glance:

| Attack Type \ Armor Type | **Light** (Swarm/Ranged) | **Medium** (Infantry) | **Heavy** (Brutes/Tanks) | **Fortified** (Castles/Bastions) |
| :--- | :---: | :---: | :---: | :---: |
| **Normal** (Melee, Sword icon) | `0.80×` | **`1.45×`** | `0.95×` | `0.60×` |
| **Pierce** (Arrow icon) | **`1.50×`** | `1.00×` | `0.75×` | `0.50×` |
| **Magic** (Orb/Bolt icon) | `1.00×` | `0.75×` | **`1.55×`** | `0.45×` |
| **Siege** (Cannon icon) | `0.75×` | `0.75×` | `0.85×` | **`1.75×`** |

Color coding on unit badges & build buttons:
* Normal / Medium: **Amber**
* Pierce / Light: **Emerald**
* Magic / Heavy: **Violet**
* Siege / Fortified: **Crimson**

---

## 5. MVP Roster (3 Factions × 6 Buildings Each)

All factions share **1 generic economic building** (**Vault / Treasure Box**, `300g`, boosts income %, max 3 per player) plus **5 faction buildings** (each upgradable T1 → T2 → T3).

### 5.1 Vanguard (Humans — Balanced Frontline & Buffs)
| Building | Cost | Role | Spawns / Effect (T1 base stats) | Interval |
| :--- | :---: | :--- | :--- | :---: |
| **Barracks** | `90g` | Spawner (Normal/Medium) | *Footman*: `140 HP`, `14 DMG`, `1.2s AS`, `1.6m rng`, `3.8 m/s` | `6.5s` |
| **Rifle Post** | `120g` | Spawner (Pierce/Light) | *Marksman*: `85 HP`, `19 DMG`, `1.1s AS`, `9.5m rng`, `3.6 m/s` | `7.5s` |
| **Arcane Sanctum** | `160g` | Spawner (Magic/Light) | *Cleric*: `110 HP`, `12 DMG` (heal aura `8 HP/s` nearby ally), `8.0m rng` | `10.0s` |
| **Siege Workshop** | `240g` | Spawner (Siege/Heavy) | *Mortar Team*: `220 HP`, `42 DMG` (splash `2.5m`), `12.0m rng`, `2.6 m/s` | `13.0s` |
| **War Banner** | `140g` | Support Aura | Grants `+15% DMG` & `+10% Move Speed` to all allied units in your lane (no spawn). | Passive |

### 5.2 Verdant (Nature — Fast Sustain & Swarm-to-Beasts)
| Building | Cost | Role | Spawns / Effect (T1 base stats) | Interval |
| :--- | :---: | :--- | :--- | :---: |
| **Den** | `80g` | Spawner (Normal/Light) | *Wolf*: `115 HP`, `16 DMG`, `0.95s AS`, `1.5m rng`, `4.6 m/s` | `5.8s` |
| **Thorn Spire** | `115g` | Spawner (Pierce/Medium) | *Dryad*: `105 HP`, `17 DMG` (slows hit target `-20%` 2s), `8.5m rng` | `7.5s` |
| **Grove Shrine** | `175g` | Spawner (Magic/Heavy) | *Treant*: `280 HP`, `18 DMG`, `1.4s AS`, `1.8m rng`, `3.1 m/s` | `11.0s` |
| **Bramble Mound** | `230g` | Spawner (Siege/Medium) | *Spore Hurler*: `190 HP`, `38 DMG` (poison DoT), `11.0m rng`, `2.8 m/s` | `12.5s` |
| **Moon Well** | `150g` | Support Aura | Regenerates `+6 HP/s` for all allied units in your lane + adjacent ally lane (`50%` effect). | Passive |

### 5.3 Crypt (Undead — Heavy Bruisers & Attrition)
| Building | Cost | Role | Spawns / Effect (T1 base stats) | Interval |
| :--- | :---: | :--- | :--- | :---: |
| **Graveyard** | `85g` | Spawner (Normal/Medium) | *Skeleton*: `120 HP`, `15 DMG`, `1.1s AS`, `1.5m rng`, `3.9 m/s` | `6.0s` |
| **Bone Archer** | `125g` | Spawner (Pierce/Light) | *Shade*: `90 HP`, `20 DMG`, `1.05s AS`, `9.0m rng`, `3.7 m/s` | `7.5s` |
| **Necropolis** | `180g` | Spawner (Magic/Heavy) | *Lich*: `150 HP`, `28 DMG` (chain hits 2 targets), `8.5m rng`, `3.2 m/s` | `11.5s` |
| **Abattoir** | `260g` | Spawner (Siege/Heavy) | *Golem/Catapult*: `360 HP`, `48 DMG`, `10.5m rng`, `2.4 m/s` | `14.0s` |
| **Dread Obelisk** | `145g` | Support Debuff | Reduces enemy units' armor by `-15%` inside your lane. | Passive |

### 5.4 Universal Upgrade Formula (T1 → T2 → T3)
* **Upgrade Cost:** `T1→T2` = `1.4× base cost`; `T2→T3` = `2.2× base cost`.
* **Unit Stat Scaling:**
  * `T2`: `1.85× HP`, `1.70× DMG`, `1.15× visual scale`, slight silver trim/aura.
  * `T3`: `3.20× HP`, `2.80× DMG`, `1.32× visual scale`, gold crown/emissive trim.
* **Support/Vault Scaling:** `T2` = `1.6×` effect, `T3` = `2.3×` effect.
* **Spawn interval** stays the same across tiers (prevents late-game unit count explosion!).

---

## 6. Controls, Camera & Mobile HUD

* **Orientation:** Landscape (`1280×720` baseline reference resolution, `canvas_items` stretch mode, safe-area inset margins for notches).
* **Camera:**
  * Fixed tilted 3D perspective camera (FOV `38°`, pitch `-48°`).
  * Horizontal swipe pans `X` smoothly along the player's lane (`clamp(-64, +64)`).
  * 3 quick-snap buttons on left edge: **My Base**, **Frontline** (auto-tracks furthest clash), **Mid/Allies**.
* **Touch Interaction:**
  * **Tap empty build slot:** Opens bottom **Build Dock** with the 6 building cards (cost, color-coded attack/armor badge, icon). Tap card to place instantly with a satisfying pop-in scale animation & dust puff.
  * **Tap existing building:** Opens compact **Upgrade / Sell** popover showing exact stat delta and income delta.
  * **Rescue Strike button** (bottom-right, big circular charge gauge): Tap to arm targeting reticle → tap anywhere on map (or drag-release) to fire orbital strike.
  * **Team Pings** (small edge toggles): `Help!`, `Push!`, `Siege!` — displays a pulsing 3D ring on that lane for 4 seconds.
* **Top HUD Bar (Slim):**
  * Left: West Castle HP bar.
  * Center: Match clock (`MM:SS` → turns red + skull icon at `6:00` Sudden Death) + active unit cap pill (`14/20`).
  * Right: East Castle HP bar.
  * Below clock (personal pill): Gold, Net Income (`+XX / 6s`), Team Charge %.

---

## 7. Technical Architecture (Godot 4.8 3D)

### 7.1 Rendering Strategy (Low-Poly 3D, High FPS)
* **Renderer:** `mobile` (Vulkan Mobile / Metal) with `gl_compatibility` fallback for older phones.
* **No per-unit SceneTree nodes!** Do **not** instantiate `CharacterBody3D`, `Area3D`, or `RigidBody3D` for lane units.
* **Rendering via `MultiMeshInstance3D`:**
  * Group visuals by `(mesh_archetype)` (one `MultiMeshInstance3D` per unit type or shared chunky low-poly meshes using `INSTANCE_CUSTOM` shader parameter for team color + tier tint + hit-flash + procedural hop/bob walk cycle!).
  * **Procedural Vertex/Shader Animation:** Simple vertex-shader walk bounce + forward lunge on attack driven by `phase` & `attack_t` packed into `custom_data` — zero skeletal `AnimationPlayer` CPU cost for 120 units.
  * **Shadows:** Turn **off** dynamic shadow casting on units and projectiles. Draw a single `MultiMeshInstance3D` of soft dark quad **blob shadows** just above ground (`Y = 0.03`). One directional sun light for chunky 3D lighting on terrain & buildings.

### 7.2 Simulation Architecture (Pure Data, Headless-Friendly)
All simulation logic lives in pure GDScript classes (`RefCounted`) with **zero Node/scene dependencies**, so:
1. It can run headlessly for automated tests/bot soak tests.
2. It is strictly **fixed-timestep** (`SIM_DT = 1.0 / 15.0` = `15 Hz`) with visual interpolation (`lerp`) in `_process(delta)` for 60 FPS smoothness.
3. Multiplayer only exchanges tiny **command structs**.

**Flat Struct-of-Arrays (SoA) / Typed Dictionary Pool for Units:**
```gdscript
class_name UnitData
extends RefCounted
var active: bool = false
var id: int = 0
var team: int = 0          # 0 = West, 1 = East
var owner_player: int = 0  # 0..5
var lane: int = 0          # 0 = Top, 1 = Mid, 2 = Bot
var archetype_id: StringName
var tier: int = 1          # 1..3
var x: float = 0.0
var z: float = 0.0
var prev_x: float = 0.0    # For render interpolation
var prev_z: float = 0.0
var radius: float = 0.65
var hp: float = 100.0
var max_hp: float = 100.0
var damage: float = 15.0
var attack_type: int = 0   # 0=Normal,1=Pierce,2=Magic,3=Siege
var armor_type: int = 0    # 0=Light,1=Medium,2=Heavy,3=Fortified
var range_m: float = 1.6
var move_speed: float = 3.8
var attack_cd: float = 0.0
var attack_interval: float = 1.1
var target_id: int = -1    # Unit ID, or -2=Bastion, -3=Castle
var overflow_stacks: int = 0
var anim_phase: float = 0.0
var hit_flash: float = 0.0
```

**Spatial Hash (Zero $O(n^2)$ Scans):**
* Partition each lane into 1D `X` buckets (cell width `4.0 m`, 36 buckets per lane).
* Rebuild buckets once per `15 Hz` tick (120 units → `< 0.1 ms`!).
* Target acquisition & soft circle separation only inspect `[bucket - 3 .. bucket + 3]` inside the same lane (and courtyard near castles).

**Command-Only Interface (Single Source of Truth for UI, Bots, & Netcode):**
```gdscript
# All state mutations go through SimEngine.enqueue_command(cmd)
# cmd: Dictionary
# { "type": "build",          "tick": int, "player_id": int, "slot_idx": int, "building_id": String }
# { "type": "upgrade",        "tick": int, "player_id": int, "slot_idx": int }
# { "type": "sell",           "tick": int, "player_id": int, "slot_idx": int }
# { "type": "rescue_strike",  "tick": int, "player_id": int, "x": float, "z": float }
# { "type": "ping",           "tick": int, "player_id": int, "lane": int, "kind": int }
```

### 7.3 Multiplayer & Bot Backfill Strategy
* **MVP Phase (Offline / Bots):** Local `SimEngine` runs with 1 human (`player_id = 1`, Mid lane) and 5 AI bots driving the exact same `enqueue_command()` API.
* **Online 3v3 Phase (Authoritative Host or Dedicated Relay):**
  * Use Godot's `ENetMultiplayerPeer` (or WebRTC/Nakama for mobile NAT traversal later).
  * **Never replicate unit transforms!** The server/host validates incoming commands, assigns authoritative `tick`, and broadcasts the tiny command array (`~50–200 bytes/sec`). Every client simulates identically using a seeded `RandomNumberGenerator` (`rng.seed = match_seed`).
  * Periodic lightweight checksum hash every `5s` (`sum of unit HPs + castle HPs + player golds`) detects any desync.
  * **Bot Backfill:** If a player drops for `> 10s`, a bot immediately takes over their `player_id` and seamlessly reconnects back if they return.

---

## 8. Recommended Godot Project Structure

Create a new clean Godot 4.8 project directory (separate from the Dota 2 repo or in a dedicated subfolder/repo, e.g., `CastleFightMobile/`):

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
│   │   ├── spatial_hash.gd   # Per-lane 1D X-bucket lookup
│   │   ├── sim_engine.gd     # Fixed-tick loop, commands, economy, combat, SD
│   │   └── bot_ai.gd         # Generates build/upgrade/strike commands
│   ├── render/
│   │   ├── battlefield_renderer.gd  # MultiMeshInstance3D units, shadows, projectiles
│   │   ├── arena_builder.gd         # Procedural low-poly 3-lane map & build tiles
│   │   ├── camera_controller.gd     # Isometric pan + quick-snap buttons
│   │   └── vfx_pool.gd              # Pooled hit puffs, Rescue Strike beam
│   ├── net/
│   │   └── net_session.gd    # Local/ENet command relay wrapper
│   └── ui/
│       └── hud_controller.gd # Top bar, Build Dock, Upgrade/Sell sheet, Pings
├── shaders/
│   ├── unit_instanced.gdshader  # Team color, tier trim, hit flash, hop anim
│   └── blob_shadow.gdshader     # Soft alpha circle shadow
├── scenes/
│   ├── main.tscn             # Root game scene
│   └── ui/hud.tscn           # Mobile landscape HUD
└── tests/
    └── headless_soak_test.gd # Run via godot --headless to verify 0 crashes & perf
```

---

## 9. Phased Implementation Milestones (For the Implementation Agent)

| Milestone | Deliverable | Verification Criteria |
| :--- | :--- | :--- |
| **M0 — Project Scaffold & Data** | Initialize Godot 4.8 project, `data/balance.json`, `data/factions.json`, `project.godot` (`mobile` renderer, landscape `1280×720`). | Project opens & runs cleanly with `godot --headless --quit`. |
| **M1 — Headless Sim + Soak Test** | Build `scripts/sim/` (`sim_engine.gd`, `spatial_hash.gd`, `bot_ai.gd`) with 3v3 lanes, 20-unit cap, T1–T3 promotion, Overflow Power, income/tax, 4×4 matrix, Bastions/Castles, Sudden Death, Rescue Strike. | `godot --headless -s tests/headless_soak_test.gd` completes a full 6-bot 3v3 match cleanly to Castle destruction; prints tick time (`< 3ms`) and verifies unit count never exceeds `20/player`. |
| **M2 — Stylized 3D Battlefield & MultiMesh** | Build `arena_builder.gd`, `battlefield_renderer.gd`, `unit_instanced.gdshader`, `blob_shadow.gdshader`, `camera_controller.gd`. Distinct low-poly shapes/colors for units, tiers, buildings, castles, and blob shadows. | Visually clear 3-lane 3D battle with 6 bots fighting smoothly; team colors, attack projectiles, Rescue Strike ring, and Sudden Death decay visible. |
| **M3 — Mobile Touch UI & Controls** | Build `hud.tscn` & `hud_controller.gd`: tap empty slot → Build Dock, tap building → Upgrade/Sell, Rescue Strike targeting reticle, quick camera snaps, unit cap pill, income/tax readout, pings. | Human can play a full 3v3 match on Mid lane (with 5 bots) from Prep to Win/Loss screen purely via tap/click, with zero UI blocking center clash. |
| **M4 — Networking Layer (Command Relay)** | Wire `net_session.gd` (`ENetMultiplayerPeer` loopback/LAN test) so 2+ clients sync only commands + checksum hash, with instant bot takeover on disconnect. | Two headless/windowed instances stay in sync across a full match with matching state checksums. |

---

## 10. Key Open Decisions Before Scaling Beyond MVP
* **Exact Faction Art Style:** Pure procedural/Blender low-poly vs. free CC0 asset packs (e.g., KayKit / Kenney medieval packs) for M2+.
* **Backend / Matchmaking Service:** Nakama (open-source, great for Godot 4 mobile) vs. Godot dedicated headless server on a small VPS for public 3v3 matchmaking.
* **Meta-Progression:** Cosmetic skins/banners/emotes only (avoid pay-to-win stats that break competitive 3v3 balance).
