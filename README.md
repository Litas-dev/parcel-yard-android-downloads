# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.6.5)
- **v0.6.5 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.5
- **Direct APK download (v0.6.5):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.5/ParcelYard-v0.6.5-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.5/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.5/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.5/RELEASE_NOTES.md

## Current release file details (v0.6.5)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.6.5-arm64.apk` |
| Size | 72,161,318 bytes (~68.82 MiB) |
| Version | `0.6.5` (versionCode 16) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `05655c79dcdd09c726e1ad2a92020add166c72dbc654f4189a27e793efbb8cf4` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.6.4,
v0.6.3, v0.6.2, v0.6.1, v0.6.0, v0.5.3, v0.5.2, v0.5.1 and earlier releases, so
it installs as an in-place update. Package `com.parcelyard.game`, versionName
`0.6.5`, versionCode `16`, ARM64-only ABI, minSdk 24 and targetSdk 36 were
verified with `aapt2` and `apksigner` (v2 signature valid, zip integrity clean).

## Install

1. Download `ParcelYard-v0.6.5-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.6.4, v0.6.3, v0.6.2, v0.6.1, v0.6.0, v0.5.3, v0.5.2 or
   v0.5.1 to keep saves, Radio preferences and any already installed music pack.

```text
adb install -r ParcelYard-v0.6.5-arm64.apk
```

## Built-in updater (v0.6.5)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.6.5 manifest points at `v0.6.5` with
versionCode 16.

**Important:** v0.6.4 and older have an Android 13 signature-check bug that
makes the in-app install fail after the download. Install v0.6.5 manually once
from this release page. After that, in-app updates use the fixed code. Update
installation was covered by the automated suite and dex inspection, but was
not exercised on a physical Android device for v0.6.5.

## What is new in v0.6.5

- **In-app update install fixed.** The updater now requests both
  `GET_SIGNING_CERTIFICATES` and `GET_SIGNATURES` and falls back to the legacy
  `signatures` field when Android 13 returns a null `signingInfo`. This stops
  the false signature mismatch that blocked installation after download.
- **Hardened install session.** Sets the user install reason, requires the
  normal confirmation, marks the source as a downloaded file on Android 13+,
  and reports a clear error if the confirmation dialog cannot open.
- **Success result trusted.** A native `installed` result is accepted even if
  the old process still reports the old version code until restart.
- **Unchanged:** gameplay HUD without X placeholder cards, compact Rift
  Terminal maps (levels 109-120), all 120 levels, game logic, Daily Depot,
  economy/cosmetics/achievements, 60-track Parcel Yard Radio with background
  playback, reliable music-pack downloader and saves.

## Verification summary (v0.6.5)

- Python level tool: 120/120 valid, 138,152 validator search nodes; core 3,622;
  UI 692 (720x1280) + 692 (720x1599); UX 478; music 500; update 195; startup
  216; performance 13/13 - all passed.
- Performance: 13/13 checks pass; headless Rift frame average 6.8 ms against
  the 25 ms threshold on this shared VM.
- APK: v2 signature valid with the same certificate, versionName 0.6.5,
  versionCode 16, minSdk 24, targetSdk 36, arm64-v8a, zip clean, embedded
  `levels.json` matches source. Dex inspection confirms the combined signature
  flags and hardened session calls are in the built APK.
- Android device checks remain **Not verified** (no phone, emulator or ADB).

## Files in this repository

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.6.5 changes, verification and
  known limitations.
- [`STORE_METADATA.md`](STORE_METADATA.md) - listing copy for a future store
  release.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - reward economy audit.
- [`update-manifest.json`](update-manifest.json) - machine-readable update
  manifest used by the app.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) - checksum for the release APK.
