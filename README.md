# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.6.3)
- **v0.6.3 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.6.3
- **Direct APK download (v0.6.3):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.3/ParcelYard-v0.6.3-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.3/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.3/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.6.3/RELEASE_NOTES.md

## Current release file details (v0.6.3)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.6.3-arm64.apk` |
| Size | 72,163,886 bytes (~68.82 MiB) |
| Version | `0.6.3` (versionCode 14) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `6cf437065e005e821997402cbd5ec21e661b32e08545cf2269fd60c492f21e52` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.6.2, v0.6.1,
v0.6.0, v0.5.3, v0.5.2, v0.5.1 and earlier releases, so it installs as an
in-place update. Package `com.parcelyard.game`, versionName `0.6.3`,
versionCode `14`, ARM64-only ABI, minSdk 24 and targetSdk 36 were verified with
`aapt2` and `apksigner` (v2 signature valid, zip integrity clean).

## Install

1. Download `ParcelYard-v0.6.3-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.6.2, v0.6.1, v0.6.0, v0.5.3, v0.5.2 or v0.5.1 to keep saves,
   Radio preferences and any already installed music pack.

```text
adb install -r ParcelYard-v0.6.3-arm64.apk
```

## Built-in updater (v0.6.3)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.6.3 manifest points at `v0.6.3` with
versionCode 14. Update installation was covered by the automated suite, but was
not exercised on a physical Android device for v0.6.3.

## What is new in v0.6.3

- **Compact Rift Terminal maps.** All 12 Rift Terminal levels (109-120) were
  rebuilt as smaller maps that fit the screen: 109 8x8, 110 9x8, 111-112 9x9,
  113 10x9, 114-120 10x10. The camera mode, FIT MAP and RESET VIEW controls are
  gone for these levels.
- **All game logic kept.** Every Rift level uses portals (at least one pair per
  level; two pairs on 111, 112 and 116-120), gates, sorters, one-way lanes and
  locked belts. Levels 115-120 add multi-parcel routing.
- **Hidden move counts during play.** The gameplay HUD shows `TARGET X` and
  `X / X`, `X`, `X` until the map is finished; level tiles show `TARGET X`.
  Real rotations, target, move limit and best score are revealed only when the
  parcel is delivered.
- All earlier features are unchanged: levels 1-108, 120-level campaign, Daily
  Depot, economy/cosmetics/achievements, 60-track Parcel Yard Radio with
  background playback, reliable music-pack downloader, updater and saves.

## Verification summary (v0.6.3)

- Python level tool: 120/120 valid, 138,152 validator search nodes; core 3,622;
  UI 693 (720x1280) + 693 (720x1599); UX 478; music 500; update 194; startup
  216; performance 13/13 - all passed.
- Performance: 13/13 checks pass; compact 10x10 Rift setup 13.1 ms, headless
  Rift frame average 6.8 ms against the 25 ms threshold on this shared VM.
- Layout: the largest 10x10 Rift board and its HUD fit at 360x800, 390x844,
  412x915, 720x1280 and 720x1599 with no clipping or HUD overlap.
- APK: `aapt2`, `apksigner` and zip integrity checks passed; embedded
  `levels.json` matches the regenerated source file.
- **Not verified on Android hardware:** no device, emulator or ADB was
  available. Device-only visual, touch, performance, audio, background service,
  installer and install-over-v0.6.2 checks are listed in `RELEASE_NOTES.md`.

## Documents

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.6.3 changes, verification and
  device-test checklist.
- [`update-manifest.json`](update-manifest.json) - machine-readable latest
  release metadata for the built-in updater.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) - APK checksum.
- [`STORE_METADATA.md`](STORE_METADATA.md) - store listing draft.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - economy audit (unchanged).

Private source and signing keys are kept separate from this public distribution
repository.
