# [Working Title: Solo Castle Roguelike] — Mobile Design Specification (v3.0)

> **Working Title:** `[Placeholder Name — TBD]` (*"Castle Fight" is already used by other games; final title is intentionally deferred.*)  
> **Version:** `v3.0` (Replaces 3v3 as the first-release core; keeps [`docs/mobile_design_spec.md`](mobile_design_spec.md) `v2.0` untouched for comparison.)  
> **Engine Target:** Godot 4.8 (3D, GDScript 2.0, `mobile` renderer with `gl_compatibility` fallback)  
> **Platform:** Android / iOS (Landscape 16:9–20:9, offline-first, 60 FPS target / 30 FPS fallback)  
> **Standards Reference:** [`MOBILE-GAME-DESIGN-STANDARDS.md`](../MOBILE-GAME-DESIGN-STANDARDS.md) (`v1.0`)  
> **Evidence Labels Used Throughout:**
> * **`[DECIDED]`** — Locked by MJ's design brief.
> * **`[SIM-INFORMED]`** — Guided by earlier one-lane 1v1 bot-vs-bot simulation warnings (not yet tested in roguelike pacing or with humans).
> * **`[UNTESTED]`** — Proposed starting value awaiting simulation or device playtesting.

---

## 1. Decisions Summary & What Changed From `v2.0`

### Locked Decisions (`[DECIDED]`)
* **Roguelike first, single-player.** Multiplayer is deferred to later updates.
* **Auto-battling buildings:** Buildings automatically send out troops that march and fight on their own.
* **Theme:** Real warriors from around the world in a **toy-like stylized 3D** look (no gods, crosses, holy symbols, real flags/crests, slavery/sacrifice, or pirate drinking). Replaces Vanguard, Verdant, and Crypt completely.
* **Builders:** Room for **10**, release with **5** (*Larkstone Knights*, *Stormoar Raiders*, *Kingfisher Clan*, *Laurel Legion*, *Salt Fox Crew*). First playable test uses **Larkstone Knights only**.
* **Weapons, armor, land & air all stay:** `Blade / Pierce / Crush / Siege` vs. `Light / Medium / Heavy / Buildings`, plus flying units with strict anti-air fairness rules.
* **First playable slice:** One lane, against a bot, ground troops first → then flyers & air rules → then next builders.
* **Monetization:** Cosmetics only, post-launch. Nothing sold may increase player power.

### What Stays, Changes, or Goes From `v2.0`
| Area | `v2.0` (3v3 Spec) | `v3.0` (Solo Roguelike Spec) | Status |
| :--- | :--- | :--- | :--- |
| Core Engine | Godot 4.8, `15 Hz` pure `XZ` sim, `MultiMeshInstance3D`, blob shadows | Same fixed-step deterministic sim & instanced rendering | **STAYS** |
| Unit Cap | `20` active units/player (`120` max 3v3) | `20` active units/side (`40` max 1v1 lane) + **max `4` flyers/side** | **CHANGES** |
| Overflow Power | Up to `+90% DMG` & `+60% Armor` | **Zero damage bonus.** Charges Order Meter + minor shield only (`[SIM-INFORMED]`) | **CHANGES** |
| Sudden Death | Flat `45 HP/s` castle decay on both sides | **Territorial decay:** split by ground control so ties never occur (`[SIM-INFORMED]`) | **CHANGES** |
| Castle/Bastion Cover | Flat armor only | **Early cover → late vulnerability** damage curve (`[SIM-INFORMED]`) | **CHANGES** |
| Factions | Vanguard, Verdant, Crypt | 5 release builders (10 planned), starting with **Larkstone Knights** | **REPLACES** |
| Weapons | Normal, Pierce, Magic, Siege | **Blade, Pierce, Crush, Siege** (no magic) | **RENAMES** |
| Build Bar | Static 6-card bar | **Deck / Hand (`4`) / Discard / Exhaust** + Shop + Draft | **REPLACES** |
| Modes | Real-time 3v3 online | Solo **8–9 fight run** (~3 min/fight); multiplayer later (cheapest first) | **REPLACES** |
| Lanes | 3 parallel lanes | **1 focused lane** zoomed tighter for phone readability | **CHANGES** |

---

## 2. Full Run Flow (Builder Pick → Boss / Loss)

1. **Pick a Builder:** Choose from unlocked builders (*Larkstone Knights* only in first test). Start with **8 basic cards** (`[UNTESTED]`).
2. **Run Map (9 Nodes, 3 Acts, `[UNTESTED]`):**
   * `Node 1`: Normal Fight (*Border Patrol*)
   * `Node 2`: Normal Fight (*Outpost Watch*)
   * `Node 3`: **Hard Fight (Elite)** — extra gold/card rarity
   * `Node 4`: **Shop** (guaranteed mid-Act stop)
   * `Node 5`: Normal Fight
   * `Node 6`: **Hard Fight (Elite)**
   * `Node 7`: **Shop** (pre-boss prep)
   * `Node 8`: Normal / Branching Elite choice
   * `Node 9`: **Boss Castle** (breaks one rule — e.g., *Twin-Gate Castle*)
   * *Branching:* Nodes `2, 5, 8` offer 2 path choices (e.g., Normal vs. Elite or Normal vs. Shop) for meaningful routing.
3. **Fight (`~3 min` target, `[UNTESTED]`):** Spend Gold to place buildings, upgrades, and one-time orders from your `4`-card hand. Destroy the Enemy Castle to win.
4. **Card Reward:** After every win, pick **`1 of 3` cards** (or Skip for **`+20` Run Coins** `[UNTESTED]`). Elites guarantee at least 1 Rare/Upgrade choice.
5. **Victory / Loss:** Beat the Node 9 Boss to win the run. If your Castle falls first, the run ends immediately with a clear summary & instant **New Run** button (`< 2s` to restart).

| Run Metric | Starting Target | Label |
| :--- | :--- | :--- |
| Fights in a run | `8`–`9` (Boss last) | `[UNTESTED]` |
| Target single fight length | `~3:00` (`180s`, SD begins at `150s`) | `[UNTESTED]` (7 min in equal 1v1 bots!) |
| Total run length | `~25–30 min` (saved after every command) | `[UNTESTED]` |
| Deck size | `8` start → `~15` end | `[UNTESTED]` |
| New player win rate | `25%–35%` | `[UNTESTED]` |
| Skilled player win rate | `65%–75%` | `[UNTESTED]` |

---

## 3. Answers to All 8 Open Questions

| # | Question | Design Answer (v3.0) | Status |
| :-: | :--- | :--- | :--- |
| **1** | **Hand, draw & gold?** | **`4`-card hand.** Battle starts with `4` cards (**guaranteed 1 Pierce building**). Playing a **Building** card places it on a slot and sends the card to **Discard** (can be redrawn later to place another copy or sell/replace). **Upgrades** apply to an existing building and go to **Discard**. **One-Time Orders** go to **Exhaust** (once per fight). An empty hand slot refills **`1.5s`** after play (`[UNTESTED]`). **Reroll** discards hand & draws 4 for **`15g`** (`+5g` each reroll per fight). Gold starts at **`220g`** and pays every **`5.0s`** (`[UNTESTED]`). | `[UNTESTED]` |
| **2** | **Do buildings, castle HP & gold carry over?** | **Buildings & Battle Gold reset** every fight (fresh tactical opening + no unbeatable snowball). **Player Castle HP carries over** across the run (`1000` max `[UNTESTED]`), healing **`+150 HP`** after each Elite and at Shops (paid repair option). **Run Coins** carry over for Shops. | `[UNTESTED]` |
| **3** | **What is kept after a lost run?** | **Unlocks & cosmetics only — zero stat power:** unlock new builders, add newly discovered cards/orders to the reward pool, earn cosmetic banners/shields, and unlock higher Heat/Difficulty tiers. Keeps Daily Runs and future 1v1 Draft fair. | **Recommended — pending MJ sign-off** |
| **4** | **Difficulty curve & win-rate targets?** | Enemy Castle HP, starting income, and army tier step up across Acts 1→3 (see Section 6). Target **25–35%** win rate for new players, **65–75%** for skilled players. | `[UNTESTED]` |
| **5** | **What makes Run 2 & Run 10 different?** | (a) 5 distinct builders (`10` planned) with unique passive specials, (b) branching map paths (Normal/Elite/Shop), (c) randomized enemy builder matchups & army plans, (d) Boss rule-breakers (Twin-Gate, Early Tide, Double Air), (e) Heat/Difficulty modifiers post-victory. | `[UNTESTED]` |
| **6** | **How is a flyer answered without drawing Pierce?** | **4-layer safety net:** (1) **Opening-hand guarantee:** every fight deals at least `1` affordable Pierce building (`Bow Range`) in the opening hand. (2) **Bastion & Castle anti-air bow** defeat early flyers cleanly (Bastion keeps ~70% HP vs 4 basic flyers). (3) **Max `4` flyers/side**, no Siege flyers, and flyers stop to fight first enemy. (4) **`Rescue Strike`** hits air, and any Pierce card in hand **pulses/glows** when enemy builds a flyer building. | `[SIM-INFORMED]` + `[UNTESTED]` |
| **7** | **What does the shop sell? Card removal?** | Sells: **`3` random cards** (`45–90` Run Coins), **`1` card upgrade** (`50` coins), **Castle repair `+250 HP`** (`40` coins), and **`1` Card Removal** (`40` coins, `+15` per prior removal in the run so players can trim starter cards). | `[UNTESTED]` |
| **8** | **App closed mid-fight?** | Persist **`run_seed` + `fight_idx` + command log** to `user://save_run.json` on **every committed command** (a few KB). On relaunch, replay deterministically at headless speed (`<100 ms`) to restore the exact live tick. No lost fights, no duplicate rewards. | `[DECIDED]` design rule |

---

## 4. Fight Rules (Exact Numbers)

### 4.1 Single-Lane Battlefield & Build Grid
* **Map Plane:** `XZ`, `X ∈ [-58, +58]` (`116 m` shortened for `~3 min` roguelike pacing `[UNTESTED]`).
* **Lane Corridor:** `Z ∈ [-5.5, +5.5]` (`11 m` wide).
* **Structures:**
  * **Player Castle:** `(-50, 0)`, **`1000 HP`** (carries over), `Buildings/Fortified` armor (`8`), **anti-air bow** (`22 Pierce DMG`, `12m` range, `1.4s AS`, **air targets only**).
  * **Enemy Castle:** `(+50, 0)`, HP scales by fight (`550` to `2200` `[UNTESTED]`), anti-air bow (`20 Pierce DMG`, `12m`, `1.5s AS`).
  * **Bastions (1 per side):** `(-32, 0)` and `(+32, 0)`, **`520 HP`** `[UNTESTED]`, `24 Pierce DMG`, `11m` range, `1.4s AS` (hits **ground + air**).
* **Build Grid (`2×6` flanking grid, `12` slots):** Same non-blocking layout from `v2.0` (`row 0: Z = -7.8`, `row 1: Z = +7.8`, `6` cols spaced `3.8 m`).

### 4.2 Early Cover → Late Vulnerability Curve (`[SIM-INFORMED]`)
In earlier bot tests, flat Castle HP allowed either cheese rushes or endless 7-minute stalemates. For a `~3 min` roguelike fight (`[UNTESTED]` scaled times):
* **`0:00 – 1:15` (`0–75s`):** Bastions & Castles take **`0.60×` damage** (*Reinforced Gate* visual shield shimmer).
* **`1:15 – 2:30` (`75–150s`):** Normal **`1.00×` damage**.
* **`2:30+` (`150s+`):** **`1.45×` damage** + **Territorial Sudden Death** begins.

### 4.3 Territorial Sudden Death (Zero Ties, `[SIM-INFORMED]`)
At **`2:30` (`150s`)**, total decay pool = **`50 HP/s`** (doubles to **`90 HP/s`** at `3:30` `[UNTESTED]`):
* Compute `front_x` = midpoint between furthest living Player unit and furthest living Enemy unit (or `0.0` if empty).
* `player_share = clamp((front_x + 50.0) / 100.0, 0.15, 0.85)`
* **Player Castle decay** = `total_decay * (1.0 - player_share)`
* **Enemy Castle decay** = `total_decay * player_share`
* Pushing past midfield guarantees the enemy Castle dies first — **0 ties in 400 bot tests** in the brief's reference run.

### 4.4 Weapons, Armor, Shapes & Air Rules
Each weapon beats **one** armor type (`[SIM-INFORMED]` pattern, renamed for real-world theme):

| Weapon (Silhouette) | Light (Slim) | Medium (Shield/Plate) | Heavy (Wide/Armored) | Buildings (Fortified) | Hits Air? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Blade** (sword/axe, Amber) | `0.80×` | **`1.45×`** | `0.95×` | `0.60×` | No |
| **Pierce** (bow/gun, Emerald) | **`1.50×`** | `1.00×` | `0.75×` | `0.50×` | **Yes** |
| **Crush** (hammer/bomb, Violet) | `1.00×` | `0.75×` | **`1.55×`** | `0.45×` | No |
| **Siege** (ram/catapult, Crimson) | `0.75×` | `0.75×` | `0.85×` | **`1.75×`** | No |

* **Design Invariant (`[SIM-INFORMED]`):** *No troop may be its own best counter.* Verify in automated unit tests across all units of every builder.
* **Overflow Power (`20/20` unit cap, `[SIM-INFORMED]`):** Excess spawns **do not** add damage. Each blocked spawn adds **`+5%` Order Charge** (for Rescue Strike / free Order boost) and **`+1` small Shield/Armor stack** (`+2` flat armor, max `5` stacks, decays below `18/20`).
* **7 Air Rules:** (1) Opening hand guarantees Pierce, (2) No Siege flyers, (3) Flyers stop & fight first enemy, (4) Max **`4` flyers** inside the `20`-unit cap, (5) Bastions & Castle anti-air bow hit flyers, (6) Pierce card glows when enemy builds a flyer building, (7) Rescue Strike hits air.

### 4.5 Economy (`[UNTESTED]` — Tuned for ~3 Min Fight)
* **Starting Battle Gold:** `220g`
* **Income Tick:** Every **`5.0s`**, base **`14g / tick`** + building bonuses (`Spawner 0.028×`, `Siege 0.022×`, `Support 0.018×`, `Vault 0.015×` + Vault multiplier `+25% / +46.25% / +64.31%`, max `3`).
* **Tax Brackets:** `10%` per bracket of `35g` gross, capped at `60%`.
* **Sell Refund:** `70%` of Battle Gold invested.
* **Bounty:** `+2g` per enemy troop defeated (capped at **`+20g` per payday** for balance; Pirate *Salt Fox Crew* Loot raises this cap).

---

## 5. First Test Version Card List (`30` Cards — Larkstone Knights + Shared)

> **Vault Counting Rule:** The **Vault** is one of every builder's `7` building slots so the grid template is identical across all 5–10 builders. In deck rewards, `Vault` counts once inside each builder's `7` buildings (`7 buildings + 8 upgrades + 5 orders = 20 builder cards`).

### 5.1 Starter Deck (`8` Cards)
`2× Drill Yard`, `1× Bow Range` *(guaranteed in opening hand)*, `1× Hammer Hall`, `1× Banner Tower`, `1× Rescue Strike`, `1× Field Mend`, `1× Supply Cart`.

### 5.2 Larkstone Knights — `7` Buildings (Passive Special: *Mend* — units out of combat for `2.5s` heal `10 HP/s` `[UNTESTED]`)
| Card (`id`) | Cost | Role / Stats (T1 `[UNTESTED]`) | Upgrade Effect (`+` / Tier) |
| :--- | :---: | :--- | :--- |
| `k_drill_yard` (*Drill Yard*) | `75g` | **Blade / Medium** — *Man-at-Arms*: `155 HP`, `14 DMG`, `1.15s AS`, `1.6m`, `3.8 m/s`, spawn `6.0s` | `T2`: `1.8× HP`, `1.65× DMG` |
| `k_bow_range` (*Bow Range*) | `95g` | **Pierce / Light** — *Longbow Archer*: `90 HP`, `18 DMG`, `1.10s AS`, `9.5m`, `3.6 m/s`, spawn `7.0s` *(Anti-Air)* | `T2`: `1.75× HP`, `1.65× DMG` |
| `k_hammer_hall` (*Hammer Hall*) | `125g` | **Crush / Heavy** — *Hammer Knight*: `240 HP`, `22 DMG`, `1.35s AS`, `1.7m`, `3.3 m/s`, spawn `9.5s` | `T2`: `1.8× HP`, `1.65× DMG` |
| `k_engine_yard` (*Engine Yard*) | `185g` | **Siege / Heavy** — *Stone Thrower*: `210 HP`, `40 DMG`, `2.2s AS`, `12.0m`, `2.6 m/s`, splash `2.2m`, spawn `12.0s` | `T2`: `1.8× HP`, `1.7× DMG` |
| `k_falcon_loft` (*Falcon Loft*) | `110g` | **Pierce / Light (Air)** — *Hunting Falcon*: `85 HP`, `16 DMG`, `1.0s AS`, `4.5m`, `4.4 m/s`, spawn `8.0s` | `T2`: `1.75× HP`, `1.65× DMG` |
| `k_banner_tower` (*Banner Tower*) | `115g` | **Support:** `+14% DMG` to all allied units in lane (max 2 stack: `100% + 50%`) | `T2`: `+22% DMG` |
| `shared_vault` (*Vault*) | `210g` | **Econ:** `+25%` gross income boost (diminishing, max `3` placed) | `T2`: `+3.5` extra base income |

### 5.3 Larkstone Knights — `8` Upgrades (Reuse Building Art; Discard After Play)
| Card (`id`) | Cost | Target | Effect (`[UNTESTED]`) |
| :--- | :---: | :--- | :--- |
| `k_upg_steel_drill` | `90g` | `Drill Yard` | `+1 Tier` + Men-at-Arms gain `+3` armor |
| `k_upg_broad_shield` | `80g` | `Drill Yard` | Men-at-Arms take `-15%` Pierce damage |
| `k_upg_double_string` | `100g` | `Bow Range` | Archers fire a `2nd` arrow at `45% DMG` |
| `k_upg_iron_tips` | `85g` | `Bow Range` | `+1 Tier` + `+30%` damage vs **Air** |
| `k_upg_heavy_maul` | `110g` | `Hammer Hall` | Every 3rd hit **stuns** target for `0.6s` |
| `k_upg_siege_frame` | `120g` | `Engine Yard` | `+1 Tier` + `+1.0m` splash radius |
| `k_upg_swift_wings` | `90g` | `Falcon Loft` | `+1 Tier` + Falcons heal `15 HP` on kill |
| `k_upg_gilded_banner` | `95g` | `Banner Tower` | Banner also grants **`+10%` Move Speed** |

### 5.4 Larkstone Knights — `5` One-Time Orders (Exhaust After Play)
| Card (`id`) | Cost | Target | Effect (`[UNTESTED]`) |
| :--- | :---: | :--- | :--- |
| `k_ord_rescue_strike` | `70g` | Ground/Air area | `160` true AoE dmg (`5.5m` radius) + `0.8s` stun (**hits air!**) |
| `k_ord_field_mend` | `55g` | Allied lane | Immediately heals all allied troops `35%` max HP |
| `k_ord_banner_rally` | `65g` | Allied lane | `+25%` attack speed for `8.0s` |
| `k_ord_arrow_volley` | `60g` | Enemy area | `95` **Pierce** dmg (`6.0m`, `1.5×` vs Air & Light) |
| `k_ord_reinforce_gate` | `50g` | Player Castle | Restores `+120 HP` + `+8` temp armor (`10s`) |

### 5.5 Shared Pool — `10` Cards (`[UNTESTED]`, Release Expands to `30`)
| Card (`id`) | Cost | Type | Effect (`[UNTESTED]`) |
| :--- | :---: | :--- | :--- |
| `s_supply_cart` | `0g` | Order (Exhaust) | Gain **`+50g`** Battle Gold immediately |
| `s_field_contract` | `45g` | Order (Exhaust) | Next building card played costs **`-40%` Gold** |
| `s_timber_brace` | `55g` | Order (Exhaust) | Bastion gains `+220` shield & `+100% AS` (`8s`) |
| `s_double_time` | `70g` | Order (Exhaust) | Target spawner fires **immediately** + `2×` speed (`10s`) |
| `s_repair_crew` | `60g` | Order (Exhaust) | Heals Player Bastion `+200 HP` and Castle `+80 HP` |
| `s_scout_flare` | `40g` | Order (Exhaust) | Marked enemies in `7m` take `+20%` damage (`8s`) |
| `s_windfall` | `30g` | Order (Exhaust) | Draw `2` cards immediately; reroll cost resets to `15g` |
| `s_demolition` | `0g` | Order (Exhaust) | Sell target building at **`100%` refund** + draw `1` |
| `s_hold_the_line` | `65g` | Order (Exhaust) | All allied troops gain **`+3` armor** for `10s` |
| `s_banner_exchange` | `20g` | Order (Exhaust) | Discard hand, draw `4` guaranteed distinct types |

---

## 6. Enemy Castles & Bosses (`9`-Fight Run, `[UNTESTED]`)

Enemies reuse the same **5 release builders** (Knights-only fallback allowed in first test build, ramping army mix & HP):

| Node | Type | Name | Builder Archetype | Castle HP | Threat / Special Rule |
| :-: | :--- | :--- | :--- | :---: | :--- |
| `1` | Normal | **Village Levy** | Larkstone Knights | `550` | Ground Blade/Pierce opener; easy read |
| `2` | Normal | **Raider Shore** | Stormoar Raiders | `700` | Early Axe Raider rush (tests gate cover) |
| `3` | **Elite** | **Falcon Ridge** | Larkstone / Mixed | `950` | **Air test:** sends Falcon Loft early (`Pierce` check!) |
| `4` | Shop | **Roadside Camp** | — | — | Cards, Upgrade, Repair, Remove Card |
| `5` | Normal | **Kite Outpost** | Kingfisher Clan | `1050` | Few strong units (tests Crush/crowd play) |
| `6` | **Elite** | **Shieldwall Road** | Laurel Legion | `1300` | Slow Heavy wall (tests Crush + Siege!) |
| `7` | Shop | **Siege Market** | — | — | Final prep before Boss Act |
| `8` | Normal/Elite | **Corsair Dock** | Salt Fox Crew | `1450` | Fast gold scaler + early Balloon flyer |
| `9` | **Boss** | **Twin-Gate Citadel** | Mixed / Knights+Siege | `2000` | **Breaks 1 rule:** Spawns waves from **two gates** (alternating top/bottom of lane corridor, bypassing single-line splash) + extra T2 push at `1:30`. |

---

## 7. Landscape Phone Screens (`1280×720` Baseline, `48 dp` Touch Targets)

All screens respect safe-area notch insets, use **shape + icon + color** (never color alone), and remain readable with **sound off** and **reduced motion**.

1. **Map Screen:** Horizontal scrolling 3-Act node path (left→right). Next node pulses; each node shows an icon (Sword / Crown / Shop / Skull) + enemy dominant armor/air preview icons. Top strip shows Castle HP, Run Coins, Deck count (`12`), and Pause.
2. **Fight Screen:**
   * *Top Bar:* Player Castle HP | Clock (`SD 2:30`) + Units (`12/20`) + Air (`2/4`) | Enemy Castle HP.
   * *Sub-Bar:* Gold (`220g`) | Income (`+16 / 5s`) | Speed (`1× / 2×`) | Pause.
   * *Center:* Zoomed 3D lane with flanking `2×6` build grid (glows valid slots when a card is selected).
   * *Bottom:* **`4`-card hand fan** + right-side **Reroll (`15g`)** button + Draw/Discard badges. `14 px` drag threshold distinguishes pan from tap; tapping a selected card again or empty sky cancels cleanly.
3. **Card Reward Screen:** `3` bold cards side-by-side showing silhouette, weapon/armor icon, cost, and 1-line effect. Bottom **Skip (`+20 coins`)** button.
4. **Shop Screen:** Clear 4-section row: `3 Cards` | `Upgrade Card` | `Repair Castle (+250 HP)` | `Remove Card (40+)`. Shows owned Run Coins and confirmation sheet before spending.
5. **Result Screen (Win / Loss):** Clear banner, Run Summary (Node reached, fights won, damage dealt, duration), unlocked items (if any), and instant **`New Run`** / **`Menu`** buttons (`<2s` retry).

---

## 8. Build Order (Smallest Fun Test First)

1. **Slice 0 (Ground-Only 1v1 Core):** *Larkstone Knights vs. Larkstone Knights*, 1 lane, 1 bot, ground troops only (`Drill Yard`, `Bow Range`, `Hammer Hall`, `Engine Yard`, `Banner Tower`). Tune to verify fights feel punchy and resolve in `~3:00`.
2. **Slice 1 (Deck Loop + Save):** Add `8`-card starter deck, `4`-card hand, Discard/Exhaust, Reroll, and command-log mid-fight save/resume.
3. **Slice 2 (Air Units & 7 Air Rules):** Add `Falcon Loft`, Bastion/Castle anti-air bow, `4`-flyer cap, Pierce opening-hand guarantee, and Pierce glow alert.
4. **Slice 3 (Full 9-Fight Run + UI):** Add Map, Card Reward, Shop, `Twin-Gate Citadel` boss, and all `30` first-test cards.
5. **Slice 4 (Builders 2–5):** Add *Stormoar Raiders*, then *Kingfisher Clan* (cheap swarm vs. strong few), then *Laurel Legion*, then *Salt Fox Crew*.
6. **Multiplayer Later (Cheapest First):**
   * (a) **Daily Run** (shared seed + leaderboard),
   * (b) **Async Deck Bot** (fight another player's saved run deck),
   * (c) **Live 1v1 Draft**, then **3v3**.

---

## 9. Shared Standards Review & Handoff

## Castle Fight Mobile · `v3.0` · Cycle 01 (Core Solo Roguelike Pivot)
* **Baseline commit & specs:** Commit `9d1de97` (`docs/mobile_design_spec.md` `v2.0` left untouched; supersedes `v1` fantasy roguelike draft in `docs/roguelike_deckbuilder_spec.md`).
* **Player problem & evidence:** Equal 1v1 bot tests ran ~7 min, Overflow Power `+90% DMG` ended fights prematurely, flat SD caused ties, and pure 3v3 PvP risks empty queues at launch.
* **Target outcome & unchanged behavior:** Complete solo 9-fight roguelike run (`~3 min`/fight, zero ties, fair air counterplay) while keeping Godot 4.8 fixed-step `15 Hz` `XZ` sim, `MultiMeshInstance3D` rendering, `20`-unit cap, and `2×6` build grid.
* **Affected category IDs & exclusions:** `01–15`, `18–19` active; `16` (Monetization) and `17` (Social/multiplayer) deferred (`N/A` for offline MVP); `20` (Publishing) pending pre-launch.

| Pass | Finding | Decision and reason | Effect on next pass |
| :-: | :--- | :--- | :--- |
| 1 | Fantasy factions overlapped *Castle Lanes* | Adopted toy-like world warriors (*Larkstone Knights* first) | Enables single humanoid rig + KayKit reuse |
| 2 | Overflow `+90% DMG` distorted pacing | Zero damage bonus; grants Order Charge + minor armor cap | Keeps equal matchups competitive |
| 3 | Flat SD created ties | Territorial SD split by `front_x` ground control | Guarantees clear winner |
| 4 | Random draw could lock out anti-air | Guarantee `1` Pierce card in opening hand + Bastion/Castle bow | Prevents unfair early flyer losses |
| 5 | App kill mid-30-min run loses progress | Deterministic seed + command-log save on every command | Fast `<100 ms` headless resume |

### Acceptance Tests (To Run When Implemented)
| Test ID | Given | When | Then | Device / Fixture | Result & Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `T-01` | Equal Knight bot decks | Simulate 200 1-lane fights | `0` ties; avg duration between `2:30` and `4:00` | Headless Godot CLI | **Pending** |
| `T-02` | Any builder's unit table | Test each unit vs. all weapons | No troop is its own best counter | Headless unit test | **Pending** |
| `T-03` | Opening hand draw (100 seeds) | Start fight with starter deck | Every opening hand has `>= 1` Pierce building | Headless unit test | **Pending** |
| `T-04` | `20/20` active units + spawner fires | Trigger 10 blocked spawns | Unit count stays `<= 20`; flyer count `<= 4`; zero dmg buff | Headless soak test | **Pending** |
| `T-05` | Enemy builds `Falcon Loft` | Player holds `Bow Range` | Bastion survives 4 basic flyers; Pierce card glows | Headless + device | **Pending** |
| `T-06` | Active fight at `1:20` | Force-kill app & relaunch | Restores exact tick, HP, gold & hand with zero duplicate rewards | Android / iOS | **Pending** |
| `T-07` | Busy lane clash (`30+` units, air + siege) | Screenshot at landscape phone size | Player identifies top threat & plays counter in `<3s` | Landscape phone | **Pending** |

| Category ID | Rating / Status | Evidence or reason | Next action |
| :--- | :--- | :--- | :--- |
| `01` Core gameplay | `unknown` | Design-only spec; no playable Slice 0 build yet | Build Slice 0 & run `T-01`, `T-07` |
| `02` Game loop | `unknown` | Full 9-node run & reward flow specified | Verify idle steps in Slice 3 |
| `03` Game feel | `unknown` | Card tap/drag & `48 dp` target specified | Record tap-to-response on phone |
| `04` Balance | `unknown` | 1v1 bot warnings applied; roguelike numbers `[UNTESTED]` | Run `T-01`, `T-02` & tune |
| `05` Progression | `unknown` | Post-loss unlocks recommendation awaits MJ sign-off | Confirm open item #3 with MJ |
| `06` Content & variety | `unknown` | 30 cards (Knights+shared), 9 fights, 1 boss specified | Expand to 5 builders after Slice 0–3 |
| `07` Art direction | `unknown` | Toy-like silhouettes & cultural guardrails defined | Check busy screenshot at phone size |
| `08` UI | `unknown` | 5 landscape screens defined; no mockup tested | Test long labels & notch insets |
| `09` UX & accessibility | `unknown` | Shape+icon cues, muted/reduced-motion rules defined | Run sound-off walkthrough |
| `10` Audio | `unknown` | Not yet specified in detail | Add cue priority table in Slice 3 |
| `11` Controls | `unknown` | `14 px` drag threshold & `48 dp` buttons specified | Measure missed taps on device |
| `12` Onboarding | `unknown` | Opening-hand Pierce & glowing cue specified | Run uncoached first-session test |
| `13` Retention | `unknown` | Run variety & Daily Run roadmap defined | Observe voluntary returns post-MVP |
| `14` Player psychology | `unknown` | No pressure/FOMO timers in solo loop | Interview after Slice 3 playtest |
| `15` Economy | `unknown` | Battle Gold + Run Coins ledger `[UNTESTED]` | Tune shop prices via soak runs |
| `16` Monetization | `N/A` | Cosmetics only, deferred past first release | Revisit post-launch |
| `17` Social & community | `N/A` | Offline single-player MVP (Daily/Async later) | Revisit when Daily Run starts |
| `18` Technical performance | `unknown` | `15 Hz` sim + `MultiMesh` budget inherited from `v2.0` | Profile 15-min busy scene on device |
| `19` Analytics & testing | `unknown` | Seeded command-log save & `T-01..T-06` planned | Implement headless CI tests |
| `20` Publishing & live ops | `unknown` | Placeholder name; store & cultural review pending | Run trademark + cultural review |

### Review Outcome
* **Assessed weight:** `0 / 100` (design-only revision; all applicable build rows remain `unknown` pending playable Slice 0–3 evidence per `MOBILE-GAME-DESIGN-STANDARDS.md`).
* **Pending decision for MJ:** Confirm **Open #3** (unlocks-only meta-progression vs. small persistent upgrades after a lost run) and choose final game title before store prep.
* **Next step:** Begin **Slice 0** (Larkstone Knights vs. Larkstone Knights, ground-only, 1 lane, 1 bot) and validate `T-01` & `T-02` in headless Godot before adding art or additional builders.
