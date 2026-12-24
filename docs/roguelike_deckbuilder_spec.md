# Castle Fight: Deckbuilder Roguelike (3D, Mobile) — Design & Technical Specification

> **Version:** `v1.0`  
> **Target Engine:** Godot 4.8 (3D, GDScript 2.0, `mobile` renderer with `gl_compatibility` fallback)  
> **Target Platform:** Android / iOS (Offline-first, Landscape 16:9 – 20:9, 60 FPS target)  
> **Core Dependency:** Reuses the pure deterministic `SimEngine`, `MultiMeshInstance3D` renderer, 20-unit cap, T1–T3 promotion, Overflow Power, and 4×4 counter matrix from [`docs/mobile_design_spec.md`](mobile_design_spec.md) (`v2.0`).  
> **Audience:** Implementation agent & designers building the solo Roguelike Deckbuilder mode/game.

---

## 1. Vision & Why It Pairs With v2 `SimEngine`

**Pitch:** *Castle Fight × Slay the Spire / Balatro.* Build a lane army by playing **Blueprint, Support, and Spell cards** from a rotating hand, collect rule-bending **Relics**, mix & match **cross-faction synergies** (Vanguard + Verdant + Crypt), and break through **9 escalating enemy Castles** in **10–15 minute offline runs**.

### Reused Verbatim from `docs/mobile_design_spec.md` (`v2.0`)
* Fixed `15 Hz` pure-GDScript `XZ` simulation (zero Physics3D bodies on units).
* Per-player **`20`-unit active cap** + **T1 → T2 → T3** scaling + **Overflow Power** (`+6% DMG / +4% Armor` per stack, max `15`).
* **`2×6` flanking build grid** (`12` slots, `slot_idx 0..11`, lane `Z = 0` corridor unobstructed).
* **4×4 Attack/Armor counter matrix** (`Normal / Pierce / Magic / Siege` vs. `Light / Medium / Heavy / Fortified`) with Amber / Emerald / Violet / Crimson badges.
* **`MultiMeshInstance3D` rendering** with `INSTANCE_CUSTOM` shader animation and blob shadows.
* **Command-only mutation contract** (makes Daily Seed runs & future co-op/ghost PvP trivial).

### New Roguelike Layer
* **Single focused lane** (`lane 1`, Mid, `Z = 0`) per encounter — zoomed tighter for dramatic 3D readability on phones.
* **Deck / Hand / Discard / Exhaust** card loop replacing static faction build bars.
* **Hook-based Relic System** that creates explosive, Balatro-style synergies without raising unit counts.
* **`1× / 2×` Battle Speed toggle** and instant Pause/Save-on-exit (essential mobile roguelike QoL).

---

## 2. Run Structure & Pacing (10–15 Minutes)

A full run consists of **9 encounters across 3 Acts** (`~60–90s` combat each):

```mermaid
flowchart LR
    A1["Act 1<br/>R1 Skirmish → R2 Skirmish → R3 Boss"]
    S1["Camp / Draft"]
    A2["Act 2<br/>R4 Skirmish → R5 Elite → R6 Boss"]
    S2["Camp / Draft"]
    A3["Act 3<br/>R7 Skirmish → R8 Elite → R9 Final Boss"]
    WIN["Victory + Heat++"]

    A1 --> S1 --> A2 --> S2 --> A3 --> WIN
```

* **Player Castle HP:** Starts at **`1000 HP`** (`Fortified`, `8` armor). **Carries over** between encounters; restores **`+200 HP`** after each Act Boss (or `+250 HP` at Camp).
* **Per-Encounter Prep & Sudden Death:**
  * `8.0s` Prep Phase (enemy intent badge visible before combat begins).
  * **Encounter Sudden Death (`120.0s`):** Both Castles take **`30 HP/s`** decay (`60 HP/s` at `150.0s`) so no battle drags on.
* **Run Economy:**
  * **Battle Gold (resets each encounter):** Starts at **`220g`** (+ relics). Pays for playing cards onto the board and rerolling your hand. Income tick every **`5.0s`** (`12` base + building bonuses + Vaults, same progressive tax brackets from `v2.0`).
  * **Run Coins (persistent across the run):** Earned from victories (`+40` Skirmish, `+70` Elite, `+100` Boss). Spent between battles at the **Camp/Merchant** to buy a card, remove a starter card (`40` coins, `+15` each removal), upgrade a card (`50` coins), or heal Castle (`+250 HP` for `45` coins).
* **Victory Condition:** Destroy the Round 9 Final Boss Castle.
* **Defeat Condition:** Player Castle reaches `<= 0 HP`.

---

## 3. Card & Deck Rules

### 3.1 Hand, Draw & Reroll Mechanics
* **Hand Size:** **`4` cards** displayed along the bottom edge.
* **Battle Start:** Shuffle `draw_pile` using deterministic `run_rng`, draw **`4` cards** immediately.
* **Playing a Card:**
  * Must have enough Battle Gold (and valid target slot/ground position).
  * On play → deduct Battle Gold, execute card effect, move card to `discard_pile` (or `exhaust_pile` if `exhaust = true`).
  * **Auto-Refill:** Empty hand slot draws a replacement card **`1.2s`** later (instant reshuffle of `discard_pile` into `draw_pile` when empty).
* **Hand Reroll Button:**
  * Discards entire current hand and immediately draws `4` fresh cards.
  * Cost: **`15g`**, increasing by **`+5g`** per reroll inside the same battle (resets to `15g` next battle).
* **Upgraded (`+`) Cards:**
  * **Building `+`:** Spawns at **`T2` immediately** (or costs `-20%` Gold, specified per card).
  * **Spell `+`:** `+35%` damage/effect OR `-25%` Gold cost.

### 3.2 Starter Deck (`10` Cards — Guaranteed Balanced Opening)
| Qty | Card (`id`) | Category | Cost | Role |
| :---: | :--- | :--- | :---: | :--- |
| `2` | `card_footman` (Barracks) | Spawner | `80g` | Vanguard `Normal`/`Medium` frontline |
| `1` | `card_marksman` (Rifle Post) | Spawner | `110g` | Vanguard `Pierce`/`Light` ranged |
| `1` | `card_treant` (Grove Shrine) | Spawner | `160g` | Verdant `Magic`/`Heavy` tank |
| `1` | `card_vault` (Vault) | Econ | `220g` | `+25%` income boost (max 3 on board) |
| `2` | `card_promote` (Field Promote) | Upgrade | `95g` | Upgrade target building `+1 Tier` (up to T3) |
| `2` | `card_rescue_strike` (Mini Strike) | Spell | `75g` | `150` AoE dmg (`5.5m` radius) + `0.8s` stun |
| `1` | `card_tax_holiday` (Tax Holiday) | Utility | `0g` | Instant `+55g` (Exhaust) |

---

## 4. MVP Card Catalog (`24` Cards)

**Rarity Weights (Draft Rewards):** `Common` `60%` | `Rare` `30%` | `Epic` `10%`

### 4.1 Building Spawners (`10` Cards — Cross-Faction)
| Card (`id`) | Rarity | Faction | Cost | Building / Spawn Stats (T1) |
| :--- | :--- | :--- | :---: | :--- |
| `card_footman` | Common | Vanguard | `80g` | *Footman* (`Normal`/`Medium`, `150 HP`, `14 DMG`, `6.5s`) |
| `card_marksman` | Common | Vanguard | `110g` | *Marksman* (`Pierce`/`Light`, `85 HP`, `19 DMG`, `9.5m`, `7.5s`) |
| `card_wolf` | Common | Verdant | `75g` | *Wolf* (`Normal`/`Light`, `115 HP`, `14 DMG`, `4.6 m/s`, `6.2s`) |
| `card_dryad` | Common | Verdant | `110g` | *Dryad* (`Pierce`/`Medium`, `105 HP`, `17 DMG`, slow `-20%`, `7.5s`) |
| `card_skeleton` | Common | Crypt | `80g` | *Skeleton* (`Normal`/`Medium`, `120 HP`, `15 DMG`, `6.0s`) |
| `card_shade` | Common | Crypt | `115g` | *Shade* (`Pierce`/`Light`, `90 HP`, `20 DMG`, `9.0m`, `7.5s`) |
| `card_cleric` | Rare | Vanguard | `145g` | *Cleric* (`Magic`/`Light`, `110 HP`, `+8 HP/s` heal aura, `10.0s`) |
| `card_treant` | Rare | Verdant | `160g` | *Treant* (`Magic`/`Heavy`, `280 HP`, `18 DMG`, `6` armor, `11.0s`) |
| `card_lich` | Rare | Crypt | `170g` | *Lich* (`Magic`/`Heavy`, `150 HP`, `26 DMG`, chain 2 targets, `11.5s`) |
| `card_mortar` | Epic | Vanguard | `220g` | *Mortar Team* (`Siege`/`Heavy`, `220 HP`, `42 DMG`, `2.5m` splash, `13.0s`) |
| `card_catapult` | Epic | Crypt | `240g` | *Catapult Golem* (`Siege`/`Heavy`, `360 HP`, `48 DMG`, `14.0s`) |

*(Note: 11 spawners total gives even richer Siege & Magic choices; `card_bramble_mound` can be added post-MVP.)*

### 4.2 Support & Economy Buildings (`4` Cards)
| Card (`id`) | Rarity | Cost | Effect (on board) |
| :--- | :--- | :---: | :--- |
| `card_vault` | Common | `220g` | Income boost (`+25% / +46.25% / +64.31%`, max `3` placed). |
| `card_war_banner` | Rare | `130g` | `+15% DMG` & `+10% Move Speed` to allied units in lane. |
| `card_moon_well` | Rare | `140g` | `+6 HP/s` regen to all allied units in lane. |
| `card_dread_obelisk` | Rare | `135g` | `-18%` armor shred to all enemy units in lane. |

### 4.3 Upgrade & Utility Spells (`5` Cards)
| Card (`id`) | Rarity | Cost | Exhaust? | Effect |
| :--- | :--- | :---: | :---: | :--- |
| `card_promote` | Common | `95g` | No | Upgrades any player building `+1 Tier` (max `T3`). |
| `card_overclock` | Rare | `65g` | No | Target spawner spawns immediately + `2×` speed for `10s`. |
| `card_tax_holiday` | Common | `0g` | **Yes** | Grants `+55g` immediately (`+85g` when upgraded `+`). |
| `card_fortify` | Common | `60g` | No | Restores `+160 HP` to Player Castle & grants `+10` temp armor (`8s`). |
| `card_salvage` | Rare | `0g` | No | Sells target building for `100%` refund (instead of `70%`) + draw 1. |

### 4.4 Combat Spells (`4` Cards — Aimed Anywhere on Lane)
| Card (`id`) | Rarity | Cost | Exhaust? | Effect |
| :--- | :--- | :---: | :---: | :--- |
| `card_rescue_strike` | Common | `75g` | No | `150` AoE Siege/True DMG (`5.5m` radius) + `0.8s` stun. |
| `card_frost_nova` | Rare | `85g` | No | `80` Magic DMG + `-50%` move/attack speed for `4.0s` (`6.5m`). |
| `card_chain_lightning` | Rare | `90g` | No | Hits up to `5` enemies in lane for `120` Magic DMG (`-10%` per bounce). |
| `card_rally_horn` | Epic | `110g` | **Yes** | Grants all living allied units **`+3` Overflow Stacks** + heals `30%` max HP. |

---

## 5. Relic System (`12` Rule-Bending Relics)

Relics are purely event-driven (`RefCounted` hook handlers) so adding a new relic never requires editing core combat loops.

**Supported Hook Events:**
`on_battle_start`, `on_income_tick`, `on_card_play`, `on_unit_spawn`, `on_unit_death`, `on_overflow`, `on_spell_cast`

| Relic (`id`) | Hook | Effect (Balatro-style rule twist) |
| :--- | :--- | :--- |
| `rel_brass_crown` | `on_unit_spawn` | Every **3rd** unit you spawn automatically starts at **`+1 Tier`** (capped `T3`). |
| `rel_volatile_cap` | `on_overflow` | Every **Overflow** event fires a `60`-dmg lightning bolt at the enemy Castle. |
| `rel_tax_haven` | `on_income_tick` | **Vaults** bypass progressive tax brackets entirely. |
| `rel_venom_tip` | `on_unit_spawn` | All `Pierce` units gain Poison DoT (`5 DMG/s`, `3.0s`). |
| `rel_blood_ledger` | `on_unit_death` | Every enemy killed grants **`+2` extra Battle Gold** (on top of bounty). |
| `rel_swift_draw` | `on_card_play` | Playing a card costs **`0.0s`** refill delay (instant draw). |
| `rel_war_drum` | `on_battle_start` | Start each battle with a free **`T1` War Banner** in `slot 11`. |
| `rel_mirror_shard` | `on_spell_cast` | First Combat Spell each battle casts **twice** (second at `60%` power). |
| `rel_iron_mortar` | `on_unit_spawn` | `Siege` units spawn with **`+35%` max HP** and `+3` armor. |
| `rel_soul_jar` | `on_unit_death` | Every 10th allied death grants **`+1` Overflow Stack**. |
| `rel_lucky_dice` | `on_battle_start` | First **2 Hand Rerolls** each battle cost **`0g`**. |
| `rel_ascended_core` | `on_overflow` | Raise `overflow_max_stacks` from **`15` → `25`**. |

---

## 6. Encounter & Boss Roster (`9`-Stage Run)

Players see the next encounter's **Name**, **Enemy Castle HP**, and **Dominant Armor/Attack icons** *before* drafting and starting combat.

| Round | Type | Encounter Name | Enemy HP | Bias / Threat | Rewards |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `1` | Skirmish | **Border Outpost** | `700` | Light/Normal (Wolves + Footmen) | Draft `1/3`, `+40` coins |
| `2` | Skirmish | **Marksman Ridge** | `900` | Light/Pierce (Dryads + Marksmen) | Draft `1/3`, `+40` coins |
| `3` | **Boss (Act 1)** | **Iron Bastion** | `1600` | **Heavy / Armor** (Treants + Footmen) + `+10` Castle armor | Draft `1/3` (Rare+), **Relic**, `+100` coins, `+200 HP` |
| `4` | Skirmish | **Crypt Vanguard** | `1350` | Medium/Heavy (Skeletons + Liches) | Draft `1/3`, `+45` coins |
| `5` | **Elite** | **Artillery Line** | `1750` | **Siege** (Mortars + Shades) — hits Castle hard! | Draft `1/3`, **Relic**, `+70` coins |
| `6` | **Boss (Act 2)** | **Brood Hive** | `2400` | **Swarm** (2× Wolf/Skeleton spawn rate, caps `20`) | Draft `1/3` (Rare+), **Relic**, `+100` coins, `+200 HP` |
| `7` | Skirmish | **Sanctum Guard** | `2000` | Sustain (Clerics + Moon Well + Treants) | Draft `1/3`, `+50` coins |
| `8` | **Elite** | **Obsidian Wall** | `2500` | Shred (Dread Obelisk + Catapults + Liches) | Draft `1/3`, **Relic**, `+75` coins |
| `9` | **Final Boss** | **Dread Citadel** | `3600` | Mixed T2/T3 army + spawns a `T3` Siege wave every `25s` | **Run Victory!** |

**Heat / Ascension Modifiers (`0..5`, Optional Replayability):**
* `Heat 1`: Enemy Castles `+15% HP`.
* `Heat 2`: Player starts with `-20g` Battle Gold.
* `Heat 3`: Elites start with `1` extra T1 building.
* `Heat 4`: Camp heal reduced by `30%`.
* `Heat 5`: Final Boss spawns T3 wave every `18s`.

---

## 7. Mobile UI / UX Layout (Landscape `1280×720`)

* **During Battle:**
  * **Top Bar:** `Player Castle HP` | `Round 3/9` + `Clock (SD at 2:00)` + `Units 14/20` + `Overflow x3` | `Enemy Castle HP`.
  * **Sub-Bar:** Battle Gold (`220g`) | Net Income (`+16 / 5s`) | Active Relic icons strip (tap for tooltip) | **`1× / 2×` Speed Toggle** | Pause.
  * **Playfield:** Zoomed **single Mid lane** with flanking **`2×6` build grid** clearly highlighted when dragging/tapping a Building card.
  * **Bottom Hand Fan (`4` Chunky Cards):**
    * Tap a card to **select** (lifts card slightly, highlights valid targets: empty slots for buildings, existing buildings for Upgrade/Utility, lane ground for Combat Spells).
    * Tap target to **play** (or drag-and-release directly onto slot/lane).
    * Right side of hand: **`Reroll (15g)`** button + compact **Draw/Discard pile counters**.
* **Between Battles (Overlay Panel):**
  * **Reward Screen:** `3` Draft Cards (tap 1 or Skip for `+20` Run Coins) + `1 of 3` Relic picker on Elites/Bosses.
  * **Camp / Merchant (Before Act 2 & Act 3):** Buy 1 card, Upgrade a card (`+`), Remove a card, or Repair Castle.
  * **Next Encounter Preview Banner:** Clearly shows enemy armor/attack icons so the player can draft counters intelligently.

---

## 8. Technical Architecture (Godot 4.8 Extensions on `v2.0` `SimEngine`)

### 8.1 New Folder Layout (Extends `CastleFightMobile/`)
```text
CastleFightMobile/
├── data/
│   ├── balance.json          # Existing v2 balance
│   ├── factions.json         # Existing v2 units/buildings
│   ├── cards.json            # NEW: 24 card definitions & upgrade (+) deltas
│   ├── relics.json           # NEW: 12 relic definitions & hook bindings
│   └── encounters.json       # NEW: 9-stage Act/Boss blueprints & Heat scaling
├── scripts/
│   ├── sim/                  # Existing pure RefCounted v2 sim (REUSED)
│   └── roguelike/            # NEW: Pure RefCounted roguelike layer (zero Node deps)
│       ├── card_def.gd       # Typed card descriptor
│       ├── deck_manager.gd   # Draw/hand/discard/exhaust + deterministic shuffle
│       ├── relic_system.gd   # Event-hook dispatcher (7 hooks)
│       ├── encounter_gen.gd  # Builds enemy BotAI script + initial slots for Round 1..9
│       └── run_state.gd      # Persistent HP, coins, deck, relics, heat, seed, save JSON
├── scripts/ui/
│   ├── hand_hud.gd           # 4-card hand fan, targeting highlight, reroll button
│   └── reward_ui.gd          # Draft 1/3, Relic 1/3, Camp/Merchant, Enemy Preview
└── tests/
    └── roguelike_soak_test.gd # Simulates complete 9-round seeded runs headlessly
```

### 8.2 New Command Types (Same Command-Only Interface as `v2.0`)
```gdscript
# { "type": "play_card",    "tick": int, "hand_idx": int, "slot_idx": int, "x": float, "z": float }
# { "type": "reroll_hand",  "tick": int }
# { "type": "set_speed",    "speed": int }          # 1 or 2 (scales sim ticks/frame, NOT SIM_DT!)
# Meta-phase commands (outside combat tick):
# { "type": "draft_card",   "card_id": String }     # or "" to skip for +20 coins
# { "type": "pick_relic",   "relic_id": String }
# { "type": "camp_action",  "action": String, "card_uid": int } # upgrade / remove / heal / buy
```
> **Important:** `2×` speed runs **twice as many fixed `SIM_DT` ticks per rendered frame** — it never changes `SIM_DT`, preserving 100% determinism!

### 8.3 Save / Resume (Mobile App Kill Safety)
* Serialize `run_state.gd` to `user://roguelike_save.json` after **every** battle victory, draft choice, and camp action.
* Contains `seed`, `round_idx`, `player_hp`, `run_coins`, `heat`, `deck[]`, `relics[]`. Resuming drops the player straight into the next Prep/Draft screen.

### 8.4 Canonical `data/cards.json` Excerpt
```json
{
  "cards": [
    {
      "id": "card_footman",
      "name": "Barracks",
      "category": "spawner",
      "faction": "vanguard",
      "rarity": "common",
      "cost": 80,
      "exhaust": false,
      "building_id": "v_barracks",
      "upgrade": { "start_tier": 2, "cost_delta": 0 }
    },
    {
      "id": "card_rescue_strike",
      "name": "Rescue Strike",
      "category": "spell",
      "faction": "neutral",
      "rarity": "common",
      "cost": 75,
      "exhaust": false,
      "effect": { "kind": "aoe_damage", "dmg": 150.0, "radius": 5.5, "stun_s": 0.8 },
      "upgrade": { "dmg_mult": 1.35, "cost_delta": -15 }
    }
  ]
}
```

---

## 9. Phased Implementation Milestones & Acceptance Criteria

| Milestone | Deliverable | Hard Verification / Acceptance Criteria |
| :--- | :--- | :--- |
| **R0 — Data & RunState** | `data/cards.json`, `data/relics.json`, `data/encounters.json`, `run_state.gd`, `deck_manager.gd`. | Deck shuffle/draw/discard/exhaust unit tests pass deterministically with seeded RNG; `save/load` round-trips cleanly. |
| **R1 — Headless Roguelike Soak** | `relic_system.gd`, `encounter_gen.gd`, `play_card` / `reroll_hand` hooked into `SimEngine`, `tests/roguelike_soak_test.gd`. | Headless CLI simulates **20 complete 9-round runs** with zero crashes, zero `NaN`/`INF`, unit cap `<= 20`, every relic hook exercised at least once, and **identical checksums** for repeated seeds. |
| **R2 — Single-Lane 3D Arena + VFX** | Reuse `v2.0` `MultiMeshInstance3D` renderer zoomed onto Mid lane, add spell VFX (`Frost Nova`, `Chain Lightning`, `Rescue Strike`) + `1×/2×` speed toggle. | Battles look crisp at 60 FPS with clear enemy Castle theming per Act. |
| **R3 — Hand Fan, Draft & Camp UI** | `hand_hud.gd`, `reward_ui.gd`, card drag/tap targeting, Enemy Preview banner, Relic tooltips. | Human can play a complete 9-round run (Victory or Defeat), close/reopen app mid-run, and resume cleanly. |
| **R4 — Balance & Polish Pass** | Tune encounter HP/Gold curves from soak win-rate logs, add **Heat `0..5`** and **Daily Seed** screen. | Automated bot completes `Heat 0` at `~55–70%` win rate and `Heat 5` at `~15–30%` win rate. |

---

## 10. Post-MVP Expansion Path
* **Shared `SimEngine` Bonus:** Once the Roguelike Deckbuilder ships and proves the 3D visuals + feel, you can offer:
  1. **Async Ghost PvP:** Upload your Round 9 winning board + deck as a ghost encounter for other players to fight.
  2. **3v3 Co-op vs. Boss Raid:** Bring 3 players' roguelike decks into the `v2.0` 3-lane map against a mega-boss.
  3. **More Races from the Dota 2 Repo:** Convert the remaining 9 races (`elf`, `mech`, `naga`, `north`, `orc`, `chaos`, `corrupted`, `elemental`, `night_elves`) into themed Draft Booster packs!
