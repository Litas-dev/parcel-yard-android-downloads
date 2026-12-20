# Parcel Yard v0.6.3 - Release Notes

**Status:** signed release (versionCode 14, versionName 0.6.3). This release
replaces the big Rift Terminal maps with compact maps that fit the screen
without a camera, and hides move counts during play until the map is finished.
All automated suites pass. Android device-only checks remain **Not verified**
because no Android device, emulator or ADB was available.

## What changed in v0.6.3

### Compact Rift Terminal maps (levels 109-120)

The long 40x24-style Rift Terminal maps and their camera controls are gone.
Every Rift Terminal level is now a compact board that fits fully on screen:

| Level | Size | Mechanics |
| --- | --- | --- |
| 109 | 8x8 | portal pair, one-way lanes |
| 110 | 9x8 | portal pair, one-way lanes, locked belts |
| 111 | 9x9 | 2 portal pairs, sorter, gate, one-way lanes, locked belts |
| 112 | 9x9 | 2 portal pairs, sorter, gate, one-way lanes, locked belts |
| 113 | 10x9 | portal pair, sorter, gate, one-way lanes, locked belts |
| 114 | 10x10 | 2 portal pairs, 2 sorters, gates, one-way lanes, locked belts |
| 115-120 | 10x10 | multi-parcel levels with portals, sorters, gates, one-way lanes and locked belts |

- Every Rift level uses at least one real linked portal pair; levels 111, 112
  and 116-120 use two pairs.
- Portals still draw their energy beams and effects, with the portal info popup
  on tap. Rift levels also draw gates, sorters, one-way lanes, locked belts and
  multi-parcel routing (levels 115-120 use 3 parcels, 2 sorters, 2 portal pairs
  and 2 gates).
- No camera mode, pan, pinch, zoom, FIT MAP or RESET VIEW controls are used on
  these levels. The whole board is laid out inside the board control, with
  square cells and matching touch positions.
- Levels 1-108 are unchanged.

### Hidden move counts while playing

- The gameplay HUD shows `TARGET X` in the header and `X / X`, `X`, `X` in the
  rotation, move-limit and best cards during play. You no longer see how many
  taps a map needs before you finish it.
- Level-select tiles show `TARGET X` before completion instead of the target
  number.
- Tapping belts, Undo, Reset, Hint and Preview still work normally and do not
  reveal the counts.
- When the parcel is delivered, the real target, rotation count, move limit and
  best score are revealed in the HUD and the completion card.
- Tutorials for Rift levels and the zone 10 description were updated for the
  compact maps and hidden counts.

## Preserved from v0.6.2 / v0.6.0

- Reliable streaming music-pack downloader with saved bytes, automatic retry
  and HTTP Range resume.
- Parcel Yard Radio: 60 lofi tracks (music pack `music-v1.1.0`, 43 CC BY 4.0,
  17 CC0 1.0), radio-style tuner deck, station presets, TRACKS / SOUND /
  LIBRARY tabs and background playback.
- All 120 levels, economy, cosmetics, achievements, Daily Depot, Settings,
  startup opening, updater/PackageInstaller and save format v7 are unchanged.

## Automated verification (v0.6.3)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid, 138,152 validator search nodes |
| Core tests (`tests/test_core.gd`) | PASSED - 3,622 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 693 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 693 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 478 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 194 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks; compact 10x10 Rift setup 13.1 ms, headless frame average 6.8 ms vs 25 ms threshold on this VM |

Coverage highlights:

- The level tool solves all 120 levels and checks compact Rift sizes (<=10x10),
  no `large_map` flag, portal pairs on every Rift level, gates, one-way lanes,
  locked belts, sorters and 3-parcel routing on 115-120.
- Core tests verify each Rift level grid, target, canonical solution and
  mechanics counts.
- UI tests load all 12 Rift levels, check no camera/camera row, code-drawn
  and touch-mapped 10x10 boards, portal popup, level 112 solve with real linked
  portals, completion reveal, and all five phone viewports (360x800, 390x844,
  412x915, 720x1280, 720x1599) with the whole board inside its control and no
  HUD overlap. Both 720x1280 and 720x1599 tall runs pass.
- UX tests check hidden `X` HUD values, completion reveal, compact Rift layout
  and all five phone viewports.

## APK verification

- `apksigner verify` passed: APK Signature Scheme v2 valid, same release
  certificate SHA-256
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.6.3`,
  versionCode `14`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- Zip integrity check: no errors detected.
- The `levels.json` inside the APK matches the regenerated source file
  byte-for-byte (compact Rift maps included).

## Visual review and screen sizes

The compact Rift boards and hidden-count HUD were checked in the headless UI
and multi-viewport layout suites at the five phone sizes above. Exported-build
screenshots were not captured for v0.6.3. Android device checks remain
**Not verified.**

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device rendering, true touch hit accuracy, frame rate,
  audio, background service/notification, PackageInstaller update flow and
  installing v0.6.3 over v0.6.2/v0.6.1 while keeping saves were not run on
  hardware.
- **Rift difficulty:** compact maps are intentionally shorter; exact solver
  targets range from 9 to 15 taps in chapter 10.
- **Performance frame-time check:** measured headless on this shared VM
  (6.8 ms average over 120 frames for the 10x10 Rift board). Real-device frame
  rate is **Not verified.**

## Release metadata

- versionName: `0.6.3`, versionCode: `14` (v0.6.2 was 13, v0.6.1 was 12)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.6.3-arm64.apk`
- Size: 72,163,886 bytes (~68.82 MiB)
- SHA-256: `6cf437065e005e821997402cbd5ec21e661b32e08545cf2269fd60c492f21e52`
- Signing certificate SHA-256:
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`
- Release page:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.3
- Direct APK:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.3/ParcelYard-v0.6.3-arm64.apk
