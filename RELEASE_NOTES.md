# Parcel Yard v0.6.1 - Release Notes

**Status:** signed release (versionCode 12, versionName 0.6.1). This release
fixes the Parcel Yard Radio music pack download stopping in the middle of a
transfer and adds resume, automatic reconnect and clear paused progress. All
automated suites pass. Android device-only checks remain **Not verified**
because no Android device, emulator or ADB was available.

## Fix: music pack download stops in the middle

Reported problem: the 140.4 MB music pack download stopped around
103.6 MB / 140.4 MB, showed `DOWNLOAD PAUSED` with `0%`, and `RETRY DOWNLOAD`
started again from 0 MB.

Causes and fixes:

- **Removed the 30-second total HTTP timeout.** The downloader used
  `HTTPRequest.timeout = 30.0`, which could cancel a large transfer while data
  was still arriving. Download requests now use no total timeout.
- **Added a no-data stall detector.** If no bytes arrive for 45 seconds, the
  current request is cancelled and the retry loop resumes it.
- **Automatic reconnect and retries.** Interrupted transfers retry up to 4
  times. While reconnecting, the overlay shows "Connection lost. Reconnecting
  to continue...".
- **HTTP Range resume.** Incomplete bytes are kept in a `.part` file. The next
  request sends `Range: bytes=<saved>-`; a `206 Partial Content` response is
  appended to the saved file. If a server ignores Range and returns `200`, the
  full response safely replaces the partial file. `416` is handled cleanly.
- **RETRY DOWNLOAD resumes.** The saved partial file is no longer deleted at
  the start of a retry. Progress starts from the saved byte count. Partial data
  is kept on pause and removed after checksum/archive failures or after a
  successful install.
- **Paused progress is clear.** The paused screen keeps the saved MB and shows
  the real percentage (for example `74%` and `103.6 MB / 140.4 MB`) instead of
  `0%`. The message says: "Download paused at 74%. Check your connection and
  tap RETRY DOWNLOAD to continue." Checksum and other permanent failures reset
  progress to 0.

The old music library remains untouched until the new pack passes its exact
size, SHA-256, archive listing, per-track SHA-256 and atomic install checks.

## Preserved from v0.6.0

- **Parcel Yard Radio: 60 lofi tracks.** Music pack `music-v1.1.0`:
  147,254,879 bytes, SHA-256
  `4a1602ad617d862a989614c13d9f20d8c055f8b188dcb442c56453914c565938`.
  43 CC BY 4.0 + 17 CC0 1.0 (Purrple Cat 38, HoliznaCC0 17, A. Cooper 5),
  instrumental, unique and legally redistributable. Legacy 30-track packs stay
  accepted and can be updated in the app.
- **Radio rework.** Fixed tuner deck with ON AIR / PAUSED state, large
  PREV / PLAY-PAUSE / NEXT / SHUFFLE / REPEAT controls, three direct tabs
  (TRACKS / SOUND / LIBRARY), and four station presets.
- **Background playback.** Radio keeps playing across screens, when paused, in
  the background and with the screen off. Native foreground media playback
  service `RadioPlaybackService` with ongoing notification and
  `stopWithTask=true`; playback stops on PAUSE, app shutdown or task removal.
- All 120 levels, economy, cosmetics, achievements, Daily Depot, Settings,
  startup opening, updater/PackageInstaller and save format v7 are unchanged.

## Automated verification (v0.6.1)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid |
| Core tests (`tests/test_core.gd`) | PASSED - 3,568 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 625 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 625 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 476 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 194 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 14 checks; headless Rift frame avg 6.9 ms vs 25 ms threshold on this VM |

New/updated tests cover:

- interrupted download auto-retries and keeps the `.part` file with saved bytes;
- retry passes the saved offset and resumes instead of restarting at 0;
- paused overlay shows saved percent/MB, resume message and RETRY / CLOSE;
- checksum failure clears stale progress and keeps the old library;
- live check (one-off, not committed): the published 147 MB `music-v1.1.0`
  pack resumed from a pre-seeded 31,457,280-byte partial file, emitted progress
  from 21% to 100%, passed SHA-256/archive verification and installed version
  1.1.0 with 60 tracks.

## Visual review and screen sizes

The updated download overlay paused state was exercised in the headless UI
suite at 720x1280 and 720x1599. Exported-build screenshots were not captured
for v0.6.1. Android device checks remain **Not verified.**

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device download over real Wi-Fi / mobile data (including
  switching networks and long screen-off downloads), visual quality, touch
  accuracy, background audio with the foreground service and notification,
  task-swipe stop, OEM battery management, PackageInstaller flows and
  installing v0.6.1 over v0.6.0 while keeping saves were not run on hardware.
- **Notification controls:** the ongoing radio notification shows the current
  track and opens the app, but has no play/pause buttons inside it yet.
- **Background playback depends on Android:** real-device behaviour,
  especially aggressive battery savers, is not verified.
- **Performance frame-time check:** headless Rift frame average measured
  6.9 ms against 25 ms on this shared VM. Real-device frame rate is **Not
  verified.**
- **Live download test:** the live Range-resume check ran on the build VM
  against the published GitHub music release. Interrupted mobile-network
  behaviour was tested with a mock transport and is not yet verified on a
  phone.

## Release metadata

- versionName: `0.6.1`, versionCode: `12` (v0.6.0 was 11, v0.5.3 was 10)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.6.1-arm64.apk`
- Size: 72,160,962 bytes (~68.82 MiB)
- SHA-256: `d5d04d6f38cbc5836bb656c2694ef0f58ab2a4ff0530974a9de718f3933c09e2`
- Signing certificate SHA-256:
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`
  (same original release certificate as earlier releases; APK Signature Scheme
  v2 valid, zip integrity clean, APK signing verified with `apksigner`)
- Manifest verified with `aapt2`: package `com.parcelyard.game`, versionCode 12,
  versionName 0.6.1, native-code `arm64-v8a`, service
  `com.parcelyard.game.RadioPlaybackService` with `stopWithTask=true`,
  `foregroundServiceType=mediaPlayback`, and permissions INTERNET, VIBRATE,
  REQUEST_INSTALL_PACKAGES, FOREGROUND_SERVICE,
  FOREGROUND_SERVICE_MEDIA_PLAYBACK and POST_NOTIFICATIONS.
- Release assets: APK, README.md, RELEASE_NOTES.md, STORE_METADATA.md,
  update-manifest.json, SHA256SUMS.txt and ECONOMY_AUDIT.md.
