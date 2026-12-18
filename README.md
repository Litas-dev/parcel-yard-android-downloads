# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.6.1)
- **v0.6.1 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.1
- **Direct APK download (v0.6.1):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.1/ParcelYard-v0.6.1-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.1/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.1/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.1/RELEASE_NOTES.md

## Current release file details (v0.6.1)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.6.1-arm64.apk` |
| Size | 72,160,962 bytes (~68.82 MiB) |
| Version | `0.6.1` (versionCode 12) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `d5d04d6f38cbc5836bb656c2694ef0f58ab2a4ff0530974a9de718f3933c09e2` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.6.0,
v0.5.3, v0.5.2, v0.5.1 and earlier releases, so it installs as an in-place
update. Package `com.parcelyard.game`, versionName `0.6.1`, versionCode `12`,
ARM64-only ABI, minSdk 24 and targetSdk 36 were verified with `aapt2` and
`apksigner` (v2 signature valid, zip integrity clean).

## Install

1. Download `ParcelYard-v0.6.1-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.6.0, v0.5.3, v0.5.2 or v0.5.1 to keep saves, Radio
   preferences and any already installed music pack.

```text
adb install -r ParcelYard-v0.6.1-arm64.apk
```

## Built-in updater (v0.6.1)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.6.1 manifest points at `v0.6.1` with
versionCode 12. Update installation was covered by the automated suite, but was
not exercised on a physical Android device for v0.6.1.

## What is new in v0.6.1

- **Fixed music download stopping in the middle.** The music pack download no
  longer has a 30-second total transfer timeout. The 140.4 MB pack can now
  finish on slower connections.
- **Automatic reconnect and resume.** If the connection drops or no data
  arrives for 45 seconds, the download retries automatically (up to 4 attempts).
  Saved bytes stay in the partial file and the next request uses HTTP Range to
  continue from that point.
- **RETRY DOWNLOAD continues.** After a paused download, the saved partial file
  is kept. RETRY DOWNLOAD resumes from the saved bytes instead of starting at
  0 MB.
- **Clear paused progress.** The paused screen now shows the saved percentage
  and MB (for example `74%`, `103.6 MB / 140.4 MB`) and says the download will
  continue from there, instead of showing `0%`.
- **Clean failures.** Partial data is removed after checksum or archive
  failures, and progress is reset for those errors. The old music library stays
  untouched until the new pack is verified and installed.
- All v0.6.0 features are unchanged: 60 lofi tracks (music pack v1.1.0),
  radio-style tuner deck, station presets, TRACKS / SOUND / LIBRARY tabs,
  background playback and stop on PAUSE / app close / task removal.

## Verification summary (v0.6.1)

- Python level tool: 120/120; core 3,568; UI 625 (720x1280) + 625 (720x1599);
  UX 476; music 500; update 194; startup 216; performance 14/14 - all passed.
- Performance: 14/14 checks pass; headless Rift frame average measured 6.9 ms
  against the 25 ms threshold on this shared VM.
- Live download check: the real 147,254,879-byte `music-v1.1.0` zip resumed
  from a pre-seeded 31,457,280-byte partial file over HTTP Range (206) and
  installed version 1.1.0 with all 60 tracks. Checksum and archive validation
  passed.
- APK: `aapt2` and `apksigner` checks passed; manifest contains the foreground
  radio service and permissions.
- **Not verified on Android hardware:** no device, emulator or ADB was
  available. Device-only visual, touch, download-over-Wi-Fi/mobile-data,
  background audio/foreground service and notification, task-swipe stop, OEM
  battery, performance, installer and install-over-v0.6.0 checks are listed in
  `RELEASE_NOTES.md`.

## Documents

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.6.1 changes, verification and
  device-test checklist.
- [`update-manifest.json`](update-manifest.json) - machine-readable latest
  release metadata for the built-in updater.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) - APK checksum.
- [`STORE_METADATA.md`](STORE_METADATA.md) - store listing draft.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - economy audit (unchanged).

Private source and signing keys are kept separate from this public distribution
repository.
