# Parcel Yard v0.6.2 - Release Notes

**Status:** signed release (versionCode 13, versionName 0.6.2). This release
fixes the Parcel Yard Radio music pack download stopping in the middle of a
transfer. It replaces the old download path with a streaming downloader that
saves bytes as they arrive, recovers from stalls, reconnects automatically and
resumes with HTTP Range. All automated suites pass. Android device-only checks
remain **Not verified** because no Android device, emulator or ADB was
available.

## Fix: music pack download stops in the middle

Reported problem in v0.6.0: the 140.4 MB music pack download stopped around
103.6 MB / 140.4 MB, showed `DOWNLOAD PAUSED` with `0%`, and `RETRY DOWNLOAD`
started again from 0 MB.

### What changed in v0.6.2

- **Streaming `HTTPClient` downloader.** `src/audio/music_downloader.gd` no
  longer downloads the ZIP with `HTTPRequest` and a temporary segment file. It
  connects with `HTTPClient`, follows GitHub redirects, and writes response
  bytes directly to the `.part` file as they arrive. There is no total
  transfer timeout.
- **Bytes are saved during the transfer.** Data is flushed to disk every
  256 KB. If the connection drops or no data arrives for 45 seconds, only the
  current attempt stops; every byte received stays in the `.part` file.
- **Automatic reconnect and Range resume.** Up to 4 attempts run automatically.
  Each retry sends `Range: bytes=<saved bytes>-` and keeps the Range header
  after redirects. `206 Partial Content` appends from the saved offset; a
  server `200` response replaces the partial file from 0; `416` is handled
  safely. `Content-Range` start is checked before appending.
- **RETRY DOWNLOAD resumes from saved bytes.** The saved `.part` file is kept
  on pause and no longer deleted at the start of a retry. It is removed only
  after checksum/archive failures or after a successful install.
- **Paused progress is clear.** The overlay shows the real saved percentage and
  MB (for example `74%`, `103.6 MB / 140.4 MB`) with `DOWNLOAD PAUSED`, and says
  "Download paused at 74%. Check your connection and tap RETRY DOWNLOAD to
  continue." Permanent checksum/archive failures reset progress to 0.
- **Why v0.6.1 was replaced.** The first v0.6.1 fix used `HTTPRequest` with no
  timeout and a stall watchdog that called `cancel_request()`. In Godot 4.8,
  `cancel_request()` does not emit `request_completed` and deletes the active
  download segment, so a stalled attempt could wait forever. v0.6.2 removes
  that path completely.

The old music library remains untouched until the new pack passes exact size,
SHA-256, archive listing, per-track SHA-256 and atomic install checks.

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

## Automated verification (v0.6.2)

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

Download checks:

- **Unit tests** cover interrupted download auto-retry, kept `.part` file with
  saved progress, retry resuming from saved offset, paused overlay percentage /
  MB / message / RETRY button, and checksum failure clearing progress while
  keeping the old library.
- **Live fresh download** (one-off, not committed): downloaded the published
  147,254,879-byte `music-v1.1.0` zip from GitHub through its redirect, passed
  SHA-256 and archive verification, and installed version 1.1.0 with 60 tracks.
- **Live Range resume** (one-off, not committed): started from a pre-seeded
  31,457,280-byte partial file, resumed with HTTP Range and installed all 60
  tracks with a clean log.
- **Local stall check** (one-off, not committed): a local test server stopped
  sending after 300 KB on every request. The downloader aborted each stalled
  attempt, kept received bytes, and the next Range retry continued from the
  saved file (300,000 -> 600,000 -> 900,000 -> 1,200,000 bytes).

## Visual review and screen sizes

The updated download overlay paused state was exercised in the headless UI
suite at 720x1280 and 720x1599. Exported-build screenshots were not captured
for v0.6.2. Android device checks remain **Not verified.**

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device download over real Wi-Fi / mobile data (including
  switching networks and long screen-off downloads), visual quality, touch
  accuracy, background audio with the foreground service and notification,
  task-swipe stop, OEM battery management, PackageInstaller flows and
  installing v0.6.2 over v0.6.1/v0.6.0 while keeping saves were not run on
  hardware.
- **Notification controls:** the ongoing radio notification shows the current
  track and opens the app, but has no play/pause buttons inside it yet.
- **Background playback depends on Android:** real-device behaviour,
  especially aggressive battery savers, is not verified.
- **Performance frame-time check:** headless Rift frame average measured
  6.9 ms against 25 ms on this shared VM. Real-device frame rate is **Not
  verified.**
- **Live download tests:** the live Range-resume and stall checks ran on the
  build VM. Interrupted mobile-network behaviour is not yet verified on a
  phone.

## Release metadata

- versionName: `0.6.2`, versionCode: `13` (v0.6.1 was 12, v0.6.0 was 11)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.6.2-arm64.apk`
- Size: 72,164,962 bytes (~68.82 MiB)
- SHA-256: `8d2106c254876ee9e260db8b56af648a03f7be66272dc54ab6b7fe86389fcff6`
- Signing certificate SHA-256:
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`
  (same original release certificate as earlier releases; APK Signature Scheme
  v2 valid, zip integrity clean, APK signing verified with `apksigner`)
- Manifest verified with `aapt2`: package `com.parcelyard.game`, versionCode 13,
  versionName 0.6.2, native-code `arm64-v8a`, service
  `com.parcelyard.game.RadioPlaybackService` with `stopWithTask=true`,
  `foregroundServiceType=mediaPlayback`, and permissions INTERNET, VIBRATE,
  REQUEST_INSTALL_PACKAGES, FOREGROUND_SERVICE,
  FOREGROUND_SERVICE_MEDIA_PLAYBACK and POST_NOTIFICATIONS.
- Release assets: APK, README.md, RELEASE_NOTES.md, STORE_METADATA.md,
  update-manifest.json, SHA256SUMS.txt and ECONOMY_AUDIT.md.
