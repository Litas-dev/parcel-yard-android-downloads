# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.5.1)
- **v0.5.1 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.5.1
- **Direct APK download (v0.5.1):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.1/ParcelYard-v0.5.1-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.1/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.1/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.1/RELEASE_NOTES.md

## Current release file details (v0.5.1)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.5.1-arm64.apk` |
| Size | 72,078,940 bytes (~68.73 MiB) |
| Version | `0.5.1` (versionCode 8) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `9b3fda80b095309abe3d4e3f734adbb314879c978eda7fb0de67e9cb58316b08` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.5.0 and
earlier releases, so it installs as an in-place update. Package
`com.parcelyard.game`, versionName `0.5.1`, versionCode `8`, ARM64-only ABI,
minSdk 24 and targetSdk 36 were verified with `aapt2` and `apksigner` (v2
signature valid, zip integrity clean).

## Install

1. Download `ParcelYard-v0.5.1-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over an older version to keep saves and Radio preferences.

```text
adb install -r ParcelYard-v0.5.1-arm64.apk
```

## Built-in updater (v0.5.1)

The app checks `update-manifest.json` / GitHub releases. If a newer
versionCode exists, it downloads the APK, verifies size/SHA-256/package/signature
and launches Android PackageInstaller. The v0.5.1 manifest points at
`v0.5.1` with versionCode 8. Update installation was covered by the automated
suite, but was not exercised on a physical Android device for v0.5.1.

## What is new in v0.5.1

- Completely redesigned cinematic nighttime parcel-terminal startup scene with
  layered artwork, Parallax2D depth drift, local PointLight2D blue/amber
  lighting, CanvasModulate, three GPUParticles2D systems, CanvasItem shaders for
  conveyor chevrons, light sweeps and glowing progress edges, and an
  AnimationPlayer opening timeline.
- Official Bytes2 Ltd typographic wordmark with 96% -> 100% entrance, soft
  light sweep and no invented tagline; separate white/amber Parcel Yard title.
- Genuine ResourceLoader threaded startup preload with real percentage progress,
  indeterminate fallback, failure handling and menu mounting only when ready.
- New static native boot splash matching the animated scene's dark-navy palette
  and wordmark placement (600 ms).
- Startup Radio music continues to use the existing persistent player and
  starts during the splash before the menu; all audio settings and pack checks
  are unchanged.
- VRAM-compressed startup layers (ETC2/ASTC) for Android with lossless boot
  splash; all existing campaign, saves, Daily Depot, rewards, achievements,
  cosmetics, settings, Radio, updater and package identity are preserved.

## Verification summary (v0.5.1)

- Python level tool: 120/120; in-engine validator: 120/120 (81,014 nodes).
- Core 3,568; UI 578 (720x1280) + 578 (720x1599); Music 373; Update 194;
  Startup 216; Performance 14 - all passed.
- Visual review in exported web build at 360x800, 390x844, 412x915, 720x1280
  and 720x1599; see `screenshots/v051/` and `v051_startup_opening.mp4`.
- **Not verified on Android hardware:** no device, emulator or ADB was
  available. Device-only visual, performance, audio, touch and install checks
  are listed in `RELEASE_NOTES.md`.

## Documents

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.5.1 changes, test results and
  device-test checklist.
- [`update-manifest.json`](update-manifest.json) - machine-readable latest
  release metadata for the built-in updater.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) - APK checksum.
- [`STORE_METADATA.md`](STORE_METADATA.md) - store listing draft.

Private source and signing keys are kept separate from this public distribution
repository.
