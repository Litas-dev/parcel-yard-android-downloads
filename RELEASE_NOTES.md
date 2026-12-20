# Parcel Yard v0.6.5 - Release Notes

**Status:** signed release (versionCode 16, versionName 0.6.5). This release
fixes the in-app updater failing to install a downloaded update. All automated
suites pass. Android device-only checks remain **Not verified** because no
Android device, emulator or ADB was available.

## What changed in v0.6.5

### In-app update install fixed

- **Root cause:** on Android 13 (and some vendor builds), Android's
  `getPackageArchiveInfo()` returns a null `signingInfo` when the app asks only
  for `GET_SIGNING_CERTIFICATES`. The updater then read no signature from the
  downloaded APK, marked it as a signature mismatch and refused to open the
  installer. The download finished, but the install never started.
- **Fix:** the updater now requests both `GET_SIGNING_CERTIFICATES` and
  `GET_SIGNATURES` on Android 9+ and falls back to the legacy `signatures`
  field when `signingInfo` is empty. The same check is used for the installed
  app.
- **Hardened install session:** the PackageInstaller session now sets the user
  install reason, requires the normal user confirmation, and marks the package
  source as a downloaded file on Android 13+. If the confirmation dialog cannot
  open, the updater reports a clear error instead of waiting forever.
- **Success result trusted:** when Android confirms the install, the updater
  accepts it even if the old app process still reports the previous version
  code until it restarts.
- **One-time manual install needed:** v0.6.4 and older contain the broken
  signature check. Install `ParcelYard-v0.6.5-arm64.apk` manually once from the
  release page. After that, in-app updates use the fixed code.

### Unchanged from v0.6.4

- Gameplay HUD without X placeholder cards, compact Rift Terminal maps
  (levels 109-120), all 120 levels, game logic, Daily Depot, economy,
  cosmetics, achievements, Settings, startup opening, Radio and save format v7
  are unchanged.

## Automated verification (v0.6.5)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid, 138,152 validator search nodes |
| Core tests (`tests/test_core.gd`) | PASSED - 3,622 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 692 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 692 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 478 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 195 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks; headless frame average 6.8 ms vs 25 ms threshold on this VM |

Coverage highlights:

- Update tests cover signature mismatch rejection, permission flow, pending
  user action, cancellation, retry, tampered files and the new rule that a
  native `installed` result is accepted before the app restarts.
- The built APK dex was inspected: `inspectApk()` and the installed-package
  check both pass the combined flags `0x08000040`
  (`GET_SIGNING_CERTIFICATES | GET_SIGNATURES`), and the session calls
  `setInstallReason`, `setRequireUserAction` and `setPackageSource` are
  present.

## APK verification

- `apksigner verify` passed: APK Signature Scheme v2 valid, same release
  certificate SHA-256
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.6.5`,
  versionCode `16`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- Zip integrity check: no errors detected.
- The `levels.json` inside the APK matches the source file byte-for-byte.

## Visual review and screen sizes

No UI layout changed in v0.6.5. Exported-build screenshots were not captured.
Android device checks remain **Not verified.**

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. The on-device PackageInstaller update flow, installing
  v0.6.5 over v0.6.4 while keeping saves, rendering, touch, frame rate, audio
  and background playback were not run on hardware. The Android 13 signature
  fix is based on the known platform bug and dex inspection, not a device test.
- **Rift difficulty:** compact maps are intentionally shorter; exact solver
  targets range from 9 to 15 taps in chapter 10.
- **Performance frame-time check:** measured headless on this shared VM
  (6.8 ms average over 120 frames for the 10x10 Rift board). Real-device frame
  rate is **Not verified.**

## Release metadata

- versionName: `0.6.5`, versionCode: `16` (v0.6.4 was 15, v0.6.3 was 14)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.6.5-arm64.apk`
- Size: 72,161,318 bytes (~68.82 MiB)
- SHA-256: `05655c79dcdd09c726e1ad2a92020add166c72dbc654f4189a27e793efbb8cf4`
- Signing certificate SHA-256:
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`
- Release page:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.5
- Direct APK:
  https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.5/ParcelYard-v0.6.5-arm64.apk
