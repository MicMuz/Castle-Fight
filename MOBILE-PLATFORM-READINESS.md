# Castle Fight Mobile platform readiness

Scope is the [mobile 3v3 design](docs/mobile_design_spec.md). The reviewed tree contains no Godot project. Keep the legacy desktop project unchanged. The following are proposed acceptance tests for the first mobile build.

- **Layout** — Keep the specified landscape phone range. Test 16:9 and 20:9 with mirrored cutouts. Explore 4:3 tablet framing before offering tablet support. Preserve equal tactical visibility across aspect ratios and keep build controls clear of the gesture area.
- **Rules** — For a fixed bot match, record seed, build commands and ticks. Compare income, spawn counts and objective health at agreed checkpoints. Device frame rate must not change the result.
- **Recovery** — Interrupt while placing a building. Verify an unconfirmed placement costs nothing and one accepted command results in one debit and one building. Separate local pause from any future authoritative online reconnect.
- **Services and saves** — Define versioned settings and progression fixtures with the first mobile project. Keep optional platform identity outside combat. Verify the bot match remains available when social sign-in is declined.

## Evidence at baseline

Reviewed revision `9d1de97a28`. Both native targets await a mobile project. This review inspected source only. Runtime checks below remain open.

Use the [shared test matrix and export procedure](MOBILE-GAME-DESIGN-STANDARDS.md#6-android-first-ios-later). Record evidence against the tested build.

| Check | Status | Evidence needed |
|---|---|---|
| Windows layout and rules | Pending | Fixture captures and reproducible results |
| Save migration and services | Pending | Before and after states, optional service results or exclusions |
| Android release | Pending | Device, build and lifecycle results for this matrix |
| iOS export | Pending | Signed Xcode build and tool versions |
| Apple hardware | Pending | iPhone and applicable iPad results |
