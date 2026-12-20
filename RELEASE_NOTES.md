# Parcel Yard v0.6.4 - Release Notes

**Status:** signed release (versionCode 15, versionName 0.6.4). This release
removes the X placeholder cards from the gameplay HUD and shows the real
target on level tiles again. All automated suites pass. Android device-only
checks remain **Not verified** because no Android device, emulator or ADB was
available.

## What changed in v0.6.4

### X placeholder cards removed from the gameplay HUD

- The ROTATIONS, MOVE LIMIT and BEST cards are gone from the gameplay HUD.
- The `TARGET X` line is gone from the header chip. The chip shows only the
  zone label (for example `ZONE 10`).
- No X placeholders show during play. Tapping, Undo, Reset, Hint, Preview and
  RUN DELIVERY work as before.
- The freed vertical space goes to the board.
- The completion card still shows the real rotation count, target, moves and
  best score after a delivery. The completion card was not changed.
- Level-select tiles show the real `TARGET <n>` number again.

### Unchanged from v0.6.3

- All 12 compact Rift Terminal maps (levels 109-120) are unchanged: 109 `8x8`,
  110 `9x8`, 111-112 `9x9`, 113 `10x9`, 114-120 `10x10`, no camera mode, no
  pan/zoom controls. Every Rift level keeps its portals, gates, sorters,
  one-way lanes, locked belts and multi-parcel routing.
- Levels 1-108, Daily Depot, economy, cosmetics, achievements, Settings,
  startup opening, updater/PackageInstaller, Radio and save format v7 are
  unchanged.

## Automated verification (v0.6.4)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid, 138,152 validator search nodes |
| Core tests (`tests/test_core.gd`) | PASSED - 3,622 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 692 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 692 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 478 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 194 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks; compact 10x10 Rift setup 8.9 ms, headless frame average 6.8 ms vs 25 ms threshold on this VM |

Coverage highlights:

- The level tool still solves all 120 levels and checks compact Rift sizes
  (<=10x10), no `large_map` flag, portal pairs on every Rift level, gates,
  one-way lanes, locked belts, sorters and 3-parcel routing on 115-120.
- Core tests verify each Rift level grid, target, canonical solution and
  mechanics counts.
- UI tests load all 12 Rift levels and check that the gameplay HUD has no
  TARGET text, no ROTATIONS / MOVE LIMIT / BEST cards and no `X / X`. They
  check completion card values, portal popup, level 112 solve with real linked
  portals, and five phone viewports (360x800, 390x844, 412x915, 720x1280,
  720x1599) with the whole board inside its control and no HUD overlap. Both
  720x1280 and 720x1599 tall runs pass.
- UX tests check that the HUD has no move-count cards or X placeholders, that
  the header keeps the zone label, that completion card values are real, and
  that the compact Rift layout fits all five phone viewports.

## APK verification

- `apksigner verify` passed: APK Signature Scheme v2 valid, same release
  certificate SHA-256
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.6.4`,
  versionCode `15`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- Zip integrity check: no errors detected.
- The `levels.json` inside the APK matches the regenerated source file
  byte-for-byte.

## Visual review and screen sizes

The HUD without X cards was checked in the headless UI and multi-viewport
layout suites at the five phone sizes above. Exported-build screenshots were
not captured for v0.6.4. Android device checks remain **Not verified.**

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device rendering, true touch hit accuracy, frame rate,
  audio, background service/notification, PackageInstaller update flow and
  installing v0.6.4 over v0.6.3/v0.6.2/v0.6.1 while keeping saves were not run
  on hardware.
- **Rift difficulty:** compact maps are intentionally shorter; exact solver
  targets range from 9 to 15 taps in chapter 10.
- **Performance frame-time check:** measured headless on this shared VM
  (6.8 ms average over 120 frames for the 10x10 Rift board). Real-device frame
  rate is **Not verified.**

## Release metadata

- versionName: `0.6.4`, versionCode: `15` (v0.6.3 was 14, v0.6.2 was 13)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.6.4-arm64.apk`
- Size: 72,161,238 bytes (~68.82 MiB)
- SHA-256: `70b240aad9b5f9a3ef4fff6384cfe3bfa6c74e75a132ac6256db8f0d03bb24a5`
- Signing certificate SHA-256:
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`
- Release page:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.4
- Direct APK:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.4/ParcelYard-v0.6.4-arm64.apk
