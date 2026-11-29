# Focus Flow Lite: Spec (v1)

A lightweight native macOS app for planning one day in time blocks. Open it in the morning, map out the day, and glance at it as the day goes on.

## Goals
- Fast to open, with nothing in the way: no login, no password, no browser tab.
- One day at a time.
- The plan is the only thing it holds. No tracking or reporting.

## Platform
- macOS (Apple Silicon), SwiftUI.
- Built with `build.sh` (swiftc) into a `.app` bundle. No Xcode project required.
- A regular window app with a Dock icon.

## Features
- **Day view:** a vertical timeline (default 6:00 AM to 10:00 PM, scrollable), with hour labels and faint 15-minute gridlines.
- **Current-time line** on today's view.
- **Navigation:** previous and next day buttons and a "Today" button. Keyboard: ←/→ to change day, T for today.
- **Create a block:** drag on empty space. It snaps to 15 minutes, then the title field is focused right away.
- **Move a block:** drag its body. **Resize:** drag its top or bottom edge. Both snap to 15 minutes.
- **Rename:** double-click a block.
- **Delete:** select a block and press Delete (or use its context menu).
- **Block content:** title, start time and end time. One neutral accent color. Blocks show their time range.
- **Overlaps** are allowed and render side by side.

## Persistence
- Plans are saved automatically to a local JSON file:
  `~/Library/Application Support/FocusFlowLite/plans.json`
- Shape: `{ "2026-11-30": [ { "id", "title", "start", "end" } ] }`, with times as minutes from midnight.
- No sync and no iCloud. *(Open decision: confirm the user wants plans kept between launches rather than starting blank.)*

## Out of scope (v1)
- Categories or colors by type
- Done or checkoff tracking
- Recurring blocks
- Calendar sync or import
- Week view
- Passwords or encryption (macOS login and FileVault cover this)

## Maybe later
- A high-level week plan (rough themes or goals per day, not a full grid).
- A global hotkey to bring the window forward.
