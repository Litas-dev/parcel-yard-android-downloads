# Parcel Yard v0.7.1 - Release Notes

**Status:** signed release (versionCode 18, versionName 0.7.1). This release
adds clear main-menu cards for the optional Radio music pack and for available
app updates. All automated suites pass. Android device-only checks remain
**Not verified** because no Android device, emulator or ADB was available.

## What changed in v0.7.1

### Music pack prompt when no pack is installed

- The main menu now shows a **RADIO MUSIC PACK** card when the optional music
  pack is not installed and no download is active.
- The card says "60 lofi tracks - about 140 MB. Use Wi-Fi. Optional download."
  and has a **GET MUSIC** button.
- **GET MUSIC** opens the Radio screen on its LIBRARY tab, where the download
  button is already available.
- The card hides while a download, verify or install is active and after the
  pack is installed. It comes back if the download fails or is not active.
- Radio LIBRARY now also says **Use Wi-Fi** in the first-time facts line and
  under the download button: "Use Wi-Fi. This music pack is large (140.4 MB)."

### Update card on launch and main menu

- When an app update is available, the main menu now shows an **UPDATE
  AVAILABLE** card. It tells the player the new version and its size, with an
  **UPDATE V&lt;version&gt;** button.
- Pressing the button opens the existing full-screen update flow directly over
  the main menu. The player no longer needs to go through Settings.
- The card appears after the normal startup update check and when update state
  changes. It hides when no update is available or after the update installs.
- Update download, checksum, package and signature checks, Android installer
  handoff, cancel confirmation and GitHub fallback are unchanged.

### Scrollable main menu

- The main menu is wrapped in the shared drag-scroll container. On smaller
  screens the cards and menu buttons can scroll without cutting off content.

### Unchanged

- All 120 levels, game logic, Daily Depot, rewards, cosmetics, achievements,
  save format v7, Radio playback, accessibility options, daily reminder,
  startup opening and updater security checks.
- Package `com.parcelyard.game` and the signing certificate stay the same, so
  v0.7.1 installs as an in-place update over v0.7.0 and earlier releases.

## Automated verification (v0.7.1)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid |
| Core tests (`tests/test_core.gd`) | PASSED - 3,657 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 710 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 710 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 520 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 195 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks |

Coverage highlights:

- UI and UX tests check the music pack card text, Wi-Fi and 140 MB wording,
  GET MUSIC opening Radio on the LIBRARY tab, hiding during an active download,
  and hiding after the pack is installed.
- UI tests check the update card title, version message, button and direct
  opening of the update overlay with the main menu still underneath.
- Layout, touch-size and typography checks pass on the scrollable main menu at
  720x1280 and 720x1599.

## APK verification

- `apksigner verify` passed: same release certificate SHA-256
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.7.1`,
  versionCode `18`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- APK size: 72,180,231 bytes (~68.84 MiB).
- APK SHA-256:
  `59efd2c91e92ca2a6dacab068019559754d97d48d76bd0dcefc34cad32316799`.

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device rendering of the new main-menu cards, scrolling,
  touch, update overlay, music download, audio and frame rate were not run on
  hardware.
- **Wi-Fi recommendation is text only.** The app does not detect the active
  network type and does not block mobile-data downloads.
- **Update checks:** the power-on update card uses the existing online check
  and GitHub release manifest; offline devices show no update card.
