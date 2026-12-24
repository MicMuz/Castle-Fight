# Mobile game design standards

Version 1.1 · Shared by Fluxways, Sunbeam Street, Yoimachi Roads and Castle Fight Mobile

Use this guide to plan a design revision, hand it to an implementer and evaluate a playable build. Start with the current project specification and the last verified build. Record where they differ. Project rules and explicit task scope take precedence over these defaults.

For a small change, review the affected rows and their dependencies. For a release candidate, review every row and the release checks. Keep project examples in AGENTS.md and versioned decisions in the project's existing specs. When revising this shared guide, bump the version and compare all four copies.

## 1. What to review

Each row has a test and a scoring group. Record a result, a link to evidence or a reason for exclusion. A test is a starting point. Choose a specific scenario and success threshold before evaluating it.

| ID | Category | Test | Group |
|---|---|---|---|
| 01 | Core gameplay | Can a new player make a meaningful choice and explain how it changed the outcome? | A |
| 02 | Game loop | Follow one action through feedback, reward, next decision, session end and replay. Count idle steps. | B |
| 03 | Game feel | Record a tap, its first visible response and its resolution. Check that one action produces one result. | C |
| 04 | Balance | Replay the same setup with two strategies. Check counterplay, recovery and whether the loss was understandable. | D |
| 05 | Progression | Trace first unlock, midgame goal and late payoff. Check what new decision each introduces. | E |
| 06 | Content and variety | Compare consecutive sessions. Identify when a different approach becomes useful. | F |
| 07 | Art direction | Review a busy screenshot at phone size. Can players distinguish action, danger and decoration? | G |
| 08 | UI | Check HUD, dialogs and results with long labels, large values and safe insets. | H |
| 09 | UX and accessibility | Complete the main flow, cancel and recover from a mistake with sound off and reduced motion. | H |
| 10 | Audio | Trigger several simultaneous cues. Check priority, separate volume settings and recovery after interruption. | I |
| 11 | Controls | Try thumb-edge taps, drag cancellation and a second finger. Count missed and accidental actions. | J |
| 12 | Onboarding | Observe a first session without coaching. Record the first hesitation and first unaided success. | K |
| 13 | Retention | Ask what the player wants to return for. Compare that answer with later voluntary returns. | L |
| 14 | Player psychology | Ask players to describe a moment of mastery, curiosity or frustration. Look for pressure to keep playing. | L |
| 15 | Economy | Trace sources, costs and balances for a new and a returning player. Check for dead ends and duplicate rewards. | M |
| 16 | Monetization | If offered, decline, cancel and restore purchases or interrupt an optional ad. Verify entitlements and free play. | M |
| 17 | Social and community | Where relevant, test fairness, disconnection, unwanted interaction and available player protections. | B |
| 18 | Technical performance | Measure startup, frame times, memory, heat and save integrity on target hardware. | N |
| 19 | Analytics and testing | Reproduce a funnel or outcome from a known run. Check duplicate events, offline behavior and data boundaries. | O |
| 20 | Publishing and live operations | Match listing claims to the build. Rehearse an update with an older save and document recovery. | O |

## 2. Score a build out of 100

| Group | Weight | Area |
|---|---:|---|
| A | 15 | Core gameplay |
| B | 10 | Loop, replayability and applicable social play |
| C | 10 | Game feel |
| D | 5 | Balance |
| E | 8 | Progression |
| F | 6 | Content and variety |
| G | 7 | Art direction |
| H | 8 | UI and UX |
| I | 3 | Audio |
| J | 5 | Controls |
| K | 4 | Onboarding |
| L | 10 | Retention and player motivation |
| M | 2 | Economy and monetization |
| N | 5 | Technical performance |
| O | 2 | Analytics, testing and publishing |

Rate each applicable category from 0 to 5 against its recorded test.

- **0** — The tested flow is broken or required functionality is absent.
- **1** — Players can rarely finish or need intervention.
- **2** — Players finish with repeated friction or a workaround.
- **3** — The normal path meets the stated target.
- **4** — The normal path and specified edge cases pass.
- **5** — Repeat observations across the target audience or device range confirm the result.

Use **unknown** for missing evidence. Use **N/A** only for deliberately excluded features and explain why. Offline solo games can omit social features. Free games can omit purchases. Do not add a feature just to earn points.

Average the applicable ratings within each group. Multiply the mean by the group weight and divide by 5. For example, UI 4 and UX 3 earn 5.6 of 8. If any applicable row is unknown, leave that group pending and report earned points against assessed weight with the pending groups listed. Never extrapolate a partial review. Once complete, divide total earned points by total applicable weight and multiply by 100. Round once to one decimal.

| Score | Interpretation |
|---|---|
| 95 to 100 | Exceptional |
| 90 to under 95 | Excellent |
| 85 to under 90 | Strong release candidate |
| 80 to under 85 | Promising, refine weak areas |
| 70 to under 80 | Significant improvements needed |
| 60 to under 70 | Prototype quality |
| Below 60 | Revisit core decisions |

These bands guide priorities. A score cannot establish market demand or waive a release blocker. Design-only reviews should list hypotheses and planned tests. Reserve build scores for observed results.

## 3. Mobile acceptance checks

Use these initial targets unless the project defines others. Document any adjustment with its reason, device range and replacement test.

| Area | How to check |
|---|---|
| Startup | On a named lower-tier and mid-range device, record five cold launches each. Aim for a usable screen under 5 seconds and playable input under 10 seconds from launch. Report median and worst. |
| Session | For casual play, aim for a satisfying stopping point in 2–10 minutes. Time defeat to restored control on local retry, aiming under 2 seconds. Separate matchmaking time. |
| Rendering | Aim for sustained 60 FPS with a stable 30 FPS fallback. Run a busy scene for 15 minutes. Record median and 95th percentile frame time, stalls, peak memory, heat and battery change at fixed brightness. Compare with the previous build. |
| Size | Aim below 100 MB initial download where practical. Report download, installed size and additional assets separately. |
| Screens and touch | Test the smallest supported screen and a tall or wide cutout device in supported orientations. Start with 48 dp touch areas for buttons. Check thumb reach, gesture edges and finger occlusion. |
| Accessibility | Test larger text, muted audio, reduced motion and cues distinguishable without color. Keep critical state readable with effects disabled. |
| Lifecycle | Background during an action, interrupt a reward, terminate and reopen, then upgrade an old save. Preserve committed progress and grant each reward exactly once. |
| Connectivity | Launch offline, lose connection mid-action and reconnect. Preserve local play where supported. For connected modes, explain retry, timeout and recovery. |

### Player timeline

Observe the first session without prompting. Ask afterward what the player noticed. Adapt timing to the genre.

| Window | Question |
|---|---|
| 3 / 10 / 30 seconds | What caught attention? Was the first action clear? Did its effect make sense? |
| 1 / 3 minutes | Was there a satisfying decision? Did the player choose another turn or round? |
| 10 / 30 minutes | Is a next goal visible? Can the player explain an improved strategy? |
| Day 1 / 3 / 7 | Did the player return, discover variety and pursue a meaningful goal? |
| Day 30 / 90+ | Does a lasting goal or a fresh challenge still motivate play? |

For day-N retention, divide distinct first-time players active on calendar day N after first play by first-time players whose full day N has elapsed. Use one stated timezone, build cohort and definition of active play. Report counts alongside percentages. Keep local observations local unless separate collection is authorized. Label simulations, interviews, device measurements and population data separately.

## 4. Run a design cycle

Select the cycle that addresses the biggest observed problem. The full sequence offers 150 passes across 15 cycles. A focused revision can use one ten-pass cycle. Keep the existing project version sequence.

| Cycle | Focus | Deliverable |
|---|---|---|
| 01 | Core gameplay | Decision, consequence and win or loss example |
| 02 | Game feel | Input and feedback timing |
| 03 | Loop and replayability | Session, exit and retry flow, including shared play if applicable |
| 04 | UI and UX | Screen states, navigation and error recovery |
| 05 | Art and animation | Visual hierarchy and motion examples |
| 06 | Progression | Unlock sequence and save impact |
| 07 | Balance | Comparable scenarios and expected bounds |
| 08 | Variety | Encounter or content matrix |
| 09 | Retention and motivation | Voluntary return hypothesis and observation plan |
| 10 | Economy and monetization | Resource ledger and transaction failure cases |
| 11 | Audio and immersion | Cue priorities and silent equivalents |
| 12 | Performance | Device budgets and stress scenario |
| 13 | Onboarding and accessibility | Unaided first-session test and alternate cues |
| 14 | Analytics and playtesting | Test protocol, permitted data and cohort definitions |
| 15 | Publishing and polish | Release evidence, known issues and recovery plan |

### Ten passes within a cycle

Carry each decision into the next pass. Record what changed or why an alternative was rejected. Keep one consolidated specification for the implementation agent.

1. Reproduce the current experience and identify the player problem.
2. Define the desired outcome, measurable threshold and constraints.
3. Compare two plausible solutions against the same criteria.
4. Walk through the preferred solution from entry to completion.
5. Refine what the player sees, touches and hears at each decision.
6. Test the design against a novice and an experienced player's choices.
7. Check extreme values, mistakes, interruption and recovery.
8. Check interactions with existing rules, saves, accessibility and device limits.
9. Try to disprove the improvement with a counterexample. Revise or discard weak changes.
10. Resolve conflicts, consolidate the final behavior and write acceptance tests.

### Handoff template

Copy into the current versioned spec or review. Keep the pass history brief and give each final rule one authoritative location.

```markdown
## [Game] · [version] · [cycle]
- Baseline build or commit and current spec
- Player problem and evidence
- Target outcome, threshold and unchanged behavior
- Affected category IDs and exclusions

| Pass | Finding | Decision and reason | Effect on next pass |
|---|---|---|---|

### Final behavior
Describe entry, actions, state changes, feedback, exit and recovery.
Include exact values, boundaries, dependencies and save impact where relevant.

| Test ID | Given | When | Then | Device or fixture | Result and evidence |
|---|---|---|---|---|---|

| Category ID | Rating or unknown or N/A | Evidence or reason | Next action |
|---|---|---|---|

### Review outcome
Record assessed weight, pending groups, blockers and the next decision.
```

The designer owns proposed behavior and test cases. The implementer records the build, changed behavior, regression results and deviations. The reviewer checks evidence and unresolved risks. Keep design-only requests scoped to documentation.

## 5. Release decision

Before recommending release, verify the main loop on target hardware, save migration and recovery, critical controls, applicable transactions, data handling and store claims. Record the exact build, test date, devices and remaining issues.

Hold release for a reproducible critical crash, lost progress, blocked primary action, incorrect charge or entitlement, unauthorized data transfer or a comparable critical defect. If a critical check lacks evidence, mark readiness pending. Retest the failing case and adjacent flows before clearing it. Later retention windows can remain open after launch. Schedule their review when cohorts mature.

## 6. Android first, iOS later

Keep one Godot gameplay implementation per game across Android and iOS. Preserve any existing web reference and parity tests. Release Android independently. Treat iOS as a future target until native evidence exists. Use [the project readiness plan](MOBILE-PLATFORM-READINESS.md) for specific paths and scenarios. This section extends the existing review groups without changing their weights.

### Platform boundaries

| Responsibility | Shared behavior | Platform-specific work |
|---|---|---|
| Simulation | Same initial state, seed, rules, inputs and ticks produce the same game outcome. | Translate touch, pause and resume into game commands. Keep SDK calls outside rules and scoring. |
| Layout | Separate full-bleed scenery from interactive content. Recompute bounds on resize, rotation and resume. | Convert the safe rectangle to canvas coordinates with the actual stretch and offsets. Respect all four edges, including Dynamic Island and the home indicator. Avoid applying insets twice. |
| Purchases | Map each logical product to store metadata. Distinguish unavailable, pending, cancelled, failed and verified. Grant each verified transaction once. | Use Play Billing or StoreKit if enabled. Use localized store prices. Reconcile restorable entitlements on launch and restore. |
| Optional ads | Show an offer only when available and permitted. A completed offer grants once. Cancellation or failure returns control. | Isolate consent, availability and completion callbacks behind the provider. Preserve existing ad restrictions. |
| Achievements and scores | Stable internal IDs and local progress survive sign-out. Ignore duplicate completion events. | Map to Play Games or Game Center if enabled. Handle declined sign-in and offline play without blocking the core loop. |
| Saves | Use versioned logical fields and stable content IDs. Keep a last-known-good copy. Checkpoint committed changes before suspension. | Keep device paths, credentials, receipts and account tokens out of portable state. Recheck purchases with the appropriate provider. |

Reuse existing adapters. An absent optional service returns unavailable and leaves play intact. Do not add an SDK, login, ads, cloud sync or a new purchase just to satisfy this review. Preserve any online requirements for connected modes.

### Tests that can start on Windows

Use these synthetic window sizes and insets in the same units. They exercise geometry and do not certify any device. Swap dimensions and rotate the inset values for the game's supported orientations.

| Fixture | Width × height | Left / top / right / bottom |
|---|---|---|
| Compact phone | 375 × 667 | 0 / 20 / 0 / 0 |
| Tall cutout phone | 393 × 852 | 0 / 59 / 0 / 34 |
| Landscape phone | 852 × 393 | 59 / 0 / 24 / 21 |
| Tablet | 768 × 1024 | 0 / 24 / 0 / 20 |

1. Run each applicable shape with zero insets and with the listed insets injected into the layout test. Mirror the landscape cutout. Where injection is unavailable, overlay the unsafe regions on captures and mark runtime inset handling pending. Check long labels and the largest supported text size.
2. Open the busiest scene and a modal. All critical labels and hit areas must fit inside the safe region, stay reachable and match the rendered target. Check the corners after resize. Extra tablet space must preserve game rules and input mapping.
3. Replay a fixed scenario with services disabled and with fake success, denial, cancellation and duplicate callbacks where applicable. Compare the simulation and ledger. Only the intended service effects may differ.
4. Load a sanitized previous-version save, migrate, save, restart twice and compare the logical state. Interrupt a write and verify recovery. Preserve unsupported newer saves without overwriting them. Reuse the same fixture on each platform. Schema compatibility alone provides no live transfer between devices.
5. Repeat on physical Android hardware for release evidence. Record interruption, gesture navigation, back behavior, offline recovery, memory and sustained performance. Keep desktop, Android and Apple results separate.

### When to invest in iOS

Before committing money, review Android first-session completion, voluntary replay, mature day-1 and day-7 cohorts where available, stability, player requests and estimated port costs. Record build, sample sizes, uncertainty and the decision to proceed, defer or gather more evidence. If data is local only, use opt-in playtests and label the sample. Set project-specific goals in advance. No hardware or membership purchase is required for the design review.

### Native iOS validation when access is available

1. Check [Godot's iOS export guide](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_ios.html) for the project version and [Apple's submission requirements](https://developer.apple.com/support/upcoming-requirements/). Record the macOS, Xcode, SDK, engine and matching export template versions.
2. On macOS with Xcode, add a separate iOS preset. Configure the team ID, unique bundle ID, version, build, icon, device families and orientations. Check native plugin compatibility and exclude Android-only dependencies. Keep signing secrets and generated builds out of version control.
3. Export the Xcode project, configure signing and required capabilities, then build and launch. Repeat the same save fixture and gameplay scenario on an iPhone and on an iPad if supported. Verify actual insets, touch, system interruptions, audio recovery, cold restart and sustained performance.
4. Test enabled services in their sandbox environments, including restore, cancellation and repeated callbacks. Check privacy disclosures against actual SDK behavior. Archive, validate and review a TestFlight build before recommending release.

Record each check as **pass**, **fail**, **pending** or **N/A with reason**. Attach the commit, fixture, device or host, OS, expected and observed result, and evidence link. Missing Apple access leaves iOS pending and does not block Android. A shared defect that affects Android still applies to its release review.
