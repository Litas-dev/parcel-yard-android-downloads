# Parcel Yard v0.7.0 - Release Notes

**Status:** signed release (versionCode 17, versionName 0.7.0). This release
adds costs for hints, an accessibility pack, bonus goals on the 120 maps and
an optional local Daily Depot reminder. All automated suites pass. Android
device-only checks remain **Not verified** because no Android device, emulator
or ADB was available.

## What changed in v0.7.0

### Hints and preview cost something

- Pressing HINT or PREVIEW marks the run as **assisted**.
- Stars are capped at 2 on an assisted run. The first hint or preview toast
  says "Assisted run: max 2 stars." and the completion card shows **ASSISTED**
  instead of AT TARGET / OVER TARGET.
- Normal runs without hints still use tap count only for 1, 2 or 3 stars.
- Perfect Delivery and Clean Run still need an unassisted 3-star or hint-free
  solve. Completion results include `assisted` and `hints_used`.

### Accessibility pack

- **Color-blind symbols:** adds a circle (amber), triangle (blue) or square
  (pink) badge to parcels, destination chutes and start tiles.
- **Reduced motion:** turns off completion confetti, background drift, board
  idle rotation/particle/tween feedback, splash ambient motion and screen slide
  or fade transitions. The completion card appears immediately without
  animation.
- **Larger text:** scales menus, buttons and dialogs to 1.15x.
- All three switches are in Settings > Controls & Accessibility, persist in
  the save file and survive Reset progress. Defaults are off.

### Bonus goals on the same 120 maps

- Every map tracks three optional goals: **No Undo**, **No Hints** and
  **On Target** (at or below the target rotation count).
- Completing all three goals on a level pays **1 credit** once. Replays cannot
  farm it.
- **Zone Perfect**: earn 3 stars on all 12 maps in a zone to earn **10
  credits**, once per zone.
- Level tiles show three goal pips (filled green when earned). The completion
  card lists new bonus goals and the total credit reward. Save format stays v7
  with additive `goals` data, sanitised on load. No new maps were added.

### Optional Daily Depot reminder

- New Daily reminder switch in Settings > App (default off) with a status
  line. When on, the app schedules one local notification at **09:00 device
  time** each day when the new Daily Depot puzzle is ready.
- No server, no account and no tracking. It asks for Android 13+ notification
  permission when enabled, uses AlarmManager with a daily inexact repeating
  alarm, cancels when switched off, and reschedules after reboot or app update
  through a BOOT_COMPLETED / MY_PACKAGE_REPLACED receiver.
- Native additions: `DailyReminderReceiver.java`, plugin methods
  `scheduleDailyReminder`, `cancelDailyReminder`, `isDailyReminderScheduled`,
  `hasNotificationPermission`, `requestNotificationPermission`, and the
  `RECEIVE_BOOT_COMPLETED` permission.

### Unchanged

- All 120 levels and existing game logic, save format v7, Daily Depot, economy
  structure (with the new small goal rewards), cosmetics, achievements, Radio,
  updater and startup opening.

## Automated verification (v0.7.0)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid, 138,152 validator search nodes |
| Core tests (`tests/test_core.gd`) | PASSED - 3,657 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 704 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 704 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 514 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 195 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks; headless frame average 6.8 ms vs 25 ms threshold on this VM |

Coverage highlights:

- Core tests cover bonus goal claiming, replay no-farm, zone goal, persistence,
  sanitising, accessibility/reminder settings persistence and the reminder
  bridge (schedule/cancel/permission/status) with a fake native bridge.
- UI and UX tests cover assisted scoring, ASSISTED completion label, hint
  toast, all Settings switches, large-text scaling on settings, main menu,
  level select and gameplay, reduced-motion completion, goal pips metadata,
  reminder UI flow and native bridge calls.
- Dex inspection confirmed `DailyReminderReceiver` with
  `setInexactRepeating`, notification channel `parcel_yard_daily`, preferences
  `parcel_yard_reminder`, `BOOT_COMPLETED`/`MY_PACKAGE_REPLACED` handling and
  the five new `ParcelYardInstaller` plugin methods.

## APK verification

- `apksigner verify` passed: APK Signature Scheme v2 valid, same release
  certificate SHA-256
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.7.0`,
  versionCode `17`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- Manifest contains `RECEIVE_BOOT_COMPLETED`, `POST_NOTIFICATIONS` and the
  `DailyReminderReceiver` with `DAILY_REMINDER`, `BOOT_COMPLETED` and
  `MY_PACKAGE_REPLACED` intent filters.
- Zip integrity check: no errors detected.

## Visual review and screen sizes

New UI (accessibility switches, reminder panel, goal pips, ASSISTED label) was
covered by headless layout checks at 720x1280 and 720x1599, including large
text on Settings, main menu, level select and gameplay. Exported-build
screenshots were not captured. Android device checks remain **Not verified**.

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device rendering of color-blind symbols, reduced-motion
  behaviour, large text, notification permission dialog, 09:00 alarm delivery,
  reboot/update reschedule, rendering, touch, frame rate and audio were not run
  on hardware. Notification tests use a fake native bridge and dex inspection.
- **Large text layout:** tested at 720x1280 and 720x1599 in headless mode;
  very small screens or long localized text were not tested.
- **Rift difficulty:** compact maps are intentionally shorter; exact solver
  targets range from 9 to 15 taps in chapter 10.
- **Performance frame-time check:** measured headless on this shared VM
  (6.8 ms average over 120 frames for the 10x10 Rift board). Real-device frame
  rate is **Not verified.**

## Release metadata

- versionName: `0.7.0`, versionCode: `17` (v0.6.5 was 16)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.7.0-arm64.apk`
- Size: 72,176,495 bytes (~68.83 MiB)
- SHA-256: `2f56c522ff22bd5f8b778b59ffb7cf2a20eeacfd088af71f9dba3bdf999a3d45`
- Signing certificate SHA-256:
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`
- Release page:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.7.0
- Direct APK:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.0/ParcelYard-v0.7.0-arm64.apk
