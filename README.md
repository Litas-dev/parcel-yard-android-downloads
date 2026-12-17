# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.6.0)
- **v0.6.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.0
- **Direct APK download (v0.6.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.0/ParcelYard-v0.6.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.0/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.0/RELEASE_NOTES.md

## Current release file details (v0.6.0)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.6.0-arm64.apk` |
| Size | 72,155,438 bytes (~68.81 MiB) |
| Version | `0.6.0` (versionCode 11) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `2607435d77ee0aaec002c44a1497df6b4e6c356feb381bd25846f11cda414945` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.5.3, v0.5.2,
v0.5.1 and earlier releases, so it installs as an in-place update. Package
`com.parcelyard.game`, versionName `0.6.0`, versionCode `11`, ARM64-only ABI,
minSdk 24 and targetSdk 36 were verified with `aapt2` and `apksigner` (v2
signature valid, zip integrity clean).

## Install

1. Download `ParcelYard-v0.6.0-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.5.3, v0.5.2 or v0.5.1 to keep saves, Radio preferences and
   any already installed 30-track music pack.

```text
adb install -r ParcelYard-v0.6.0-arm64.apk
```

## Built-in updater (v0.6.0)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.6.0 manifest points at `v0.6.0` with
versionCode 11. Update installation was covered by the automated suite, but was
not exercised on a physical Android device for v0.6.0.

## What is new in v0.6.0

- **Parcel Yard Radio: 30 new lofi tracks.** The music pack is now 60 tracks
  (new release `music-v1.1.0`): 43 CC BY 4.0 and 17 CC0 1.0, all instrumental
  lofi tracks from the Free Music Archive (Purrple Cat 38, HoliznaCC0 17,
  A. Cooper 5). New tracks are verified unique (hashes, titles, source URLs and
  acoustic similarity checks).
  - Music pack zip: 147,254,879 bytes (~140.4 MiB), SHA-256
    `4a1602ad617d862a989614c13d9f20d8c055f8b188dcb442c56453914c565938`.
  - The app still accepts an installed legacy 30-track pack and offers the free
    60-track update in the LIBRARY tab. Fresh installs download the 60-track
    pack once and play offline.
- **Radio reworked into a radio-style player.**
  - Fixed tuner deck keeps track info, cover, ON AIR / PAUSED state, progress,
    time and large `PREV`, `PLAY`/`PAUSE`, `NEXT`, `SHUFFLE` and `REPEAT`
    controls visible all the time.
  - Three direct tabs: `TRACKS` (station presets + playlist), `SOUND` (volume
    and playback note) and `LIBRARY` (download, update, credits).
  - Station presets filter by artist and count: ALL TRACKS (60),
    PURRPLE CAT (38), HOLIZNA CC0 (17), A. COOPER (5). Selecting a station tunes
    the radio to that station while music is playing; NEXT/PREV stay within the
    station.
- **Background playback.** Radio keeps playing across game screens, when the
  game is paused, and while the app is in the background or the screen is off.
  Android uses a foreground media playback service with a small ongoing radio
  notification. Music stops when you press PAUSE, close the app, or swipe the
  app away from recent apps.
- **New permissions (radio background playback only):** `FOREGROUND_SERVICE`,
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` and `POST_NOTIFICATIONS`.
- **Credits & Licences:** all 60 tracks with licence, source URL, licence URL
  and modification note; 43 CC BY 4.0 and 17 CC0 1.0 counts; new `music-v1.1.0`
  release source link. Download overlay and Radio wording show 60 tracks and
  140.4 MB.
- All v0.5.3 features are preserved: 120 levels in 10 zones, mobile UX/UI
  redesign, tall Rift map board, large-map delivery performance fix, Daily
  Depot, Skins, Achievements, Settings, Credits & Licences, startup
  opening/music, updater/PackageInstaller and save format v7 (no save migration
  or refunds).

## Verification summary (v0.6.0)

- Python level tool: 120/120; core 3,568; UI 621 (720x1280) + 621 (720x1599);
  UX 476; Music 496; Update 194; Startup 216 - all passed.
- Performance: 14/14 checks pass; headless Rift frame average measured 15.3 ms
  against the 25 ms threshold on this shared VM.
- APK: `aapt2` and `apksigner` checks passed; manifest contains the foreground
  radio service and permissions listed above.
- Music pack `music-v1.1.0`: 60 tracks, 43 CC BY 4.0 + 17 CC0 1.0, zip size
  147,254,879 bytes and SHA-256 verified; release assets and digests verified
  through the GitHub API.
- **Not verified on Android hardware:** no device, emulator or ADB was
  available. Device-only visual, touch, background audio/foreground service
  and notification, task-swipe stop, OEM battery, performance, installer and
  install-over-v0.5.3 checks are listed in `RELEASE_NOTES.md`.

## Documents

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.6.0 changes, verification and
  device-test checklist.
- [`update-manifest.json`](update-manifest.json) - machine-readable latest
  release metadata for the built-in updater.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) - APK checksum.
- [`STORE_METADATA.md`](STORE_METADATA.md) - store listing draft.

Private source and signing keys are kept separate from this public distribution
repository.
