Experimental iOS app (HealthDataBridge) and Swift package that sync WHOOP data into Apple Health. `README.md`, `CONTRIBUTING.md`, `PRIVACY.md`, and `SECURITY.md` are the source of truth for behavior and policy. Read them before a behavior change and do not contradict them.

## Repository layout

- `Package.swift`, `Sources/WHOOPHealthSyncCore`, `Tests/WHOOPHealthSyncCoreTests`: the Swift package with the core logic and its XCTest suite.
- `iOS/WHOOPHealthSync.xcodeproj`: the app, unit test, and UI test targets (`iOS/WHOOPHealthSync`, `iOS/WHOOPHealthSyncTests`, `iOS/WHOOPHealthSyncUITests`). The target and module names keep the legacy `WHOOPHealthSync` prefix on purpose.
- `scripts/`: `verify_local.sh`, the `*_smoke_check.swift` files it runs, and `install_on_device.sh`.
- `docs/`: `BUILDING.md`, `TESTING.md`, `USAGE.md`, design notes, validation reports, and release notes.
- `.github/pull_request_template.md`: the PR sections (Change, Validation).

## Commands to prefer

- `swift test --jobs 2` runs the core XCTest suite.
- `./scripts/verify_local.sh` builds the package and runs the smoke checks.
- The unsigned simulator build is in `docs/BUILDING.md`. Simulator UI and native tests are in `docs/TESTING.md`; follow that file instead of improvising `xcodebuild` arguments.
- Say plainly when a check cannot run in your environment (no Xcode, no isolated simulator). Do not report it as passed.

## CI and validation rules

- `.github/workflows/core.yml` is the only workflow. It runs on push to `main`, pull requests, and manual dispatch, on `macos-latest`: toolchain version, `swift test --jobs 2`, then `./scripts/verify_local.sh`.
- Hosted CI does not call WHOOP and does not write to HealthKit. It does not cover the simulator UI tests or physical-device cases.
- Pin new actions to a commit SHA with a version comment, as `core.yml` does.

## Release and commits

- This repository has no release automation: no release-please, no Renovate, no `CHANGELOG.md`. Do not add them unless asked.
- Maintainers bump versions by hand in a commit such as `feat: Release 0.4.1 (9)`. Do not bump a version unless asked.
- Release notes and validation reports live in `docs/` (for example `docs/RELEASE_NOTES_0.4.1.md`, `docs/VALIDATION_0.4.1.md`).
- Use Conventional Commits. Work on `feature/*` or `fix/*` branches and merge through a pull request.
- Ask before committing, and show the commit message first. Do not add AI attribution (for example `Co-Authored-By`) to commits, PRs, or messages.

## Privacy and safety rules

- Use synthetic fixtures only. Do not put real health values, tokens, WHOOP user IDs, or email addresses in code, fixtures, logs, commits, or PRs.
- Automated tests do not call real WHOOP services.
- Do not run synthetic HealthKit writes on a physical phone. Native tests run only on a simulator whose name contains `WHOOP 0.2 QA` (see `docs/TESTING.md`).
- Do not run `scripts/install_on_device.sh`. It builds and installs onto a paired iPhone.
- Do not change the bundle identifier, Keychain service, `WHOOPHealthSync` application-support directory, record-ownership metadata, or checkpoints as a side effect. Treat such a change as an explicit migration with tests (`CONTRIBUTING.md`, `docs/BUILDING.md`).
- Do not change the checked-in signing team. Pass `DEVELOPMENT_TEAM` on the `xcodebuild` command line instead.
- Keep WHOOP parsing strict: do not guess ambiguous units, source states, or sleep associations, and respect `Retry-After`.
- Do not force-add files that `.gitignore` excludes: `outputs/`, `sync-store.json*`, `.env` files, signing files, and `*.log`, among others.
- When behavior changes, update `PRIVACY.md` and `SECURITY.md` in the same change.

## What to avoid

- Do not add credentials, signing files, personal diagnostics, or device identifiers to the repository, including validation reports and release notes under `docs/`.
- Do not paste unredacted logs into issues or PRs. Inspect and minimize them first (`PRIVACY.md`).
