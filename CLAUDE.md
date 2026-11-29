# CLAUDE.md

Personal macOS time-blocking app. Read `SPEC.md` first: it is the source of truth for scope. Keep it lightweight and don't add features beyond the spec without asking.

## Stack and build
- Swift + SwiftUI, macOS 14+, Apple Silicon.
- No Xcode project. `build.sh` compiles `Sources/*.swift` with `swiftc` and assembles `build/FocusFlowLite.app` (with Info.plist).
- `./build.sh` builds it, `open build/FocusFlowLite.app` runs it.
- Must be built and tested on the Mac (a local session), not in a Linux cloud container.

## Conventions
- Small, plain code. A handful of files: app entry, model and store, day view, block view.
- Times are stored as minutes from midnight. Snap to 15 minutes.
- Save to `~/Library/Application Support/FocusFlowLite/plans.json` on every change.
