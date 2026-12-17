# Parcel Yard - Android downloads

Public distribution repository for **Parcel Yard**, an offline conveyor-belt logic
puzzle game for Android by **Bytes2 Ltd**.

This repository contains distribution material only: the release APK, checksums,
update manifest, release notes and public documentation. It does not contain
game source code, signing keys or credentials.

## Download

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.5.0)
- **v0.5.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.5.0
- **Direct APK download (v0.5.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.0/ParcelYard-v0.5.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.0/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.0/RELEASE_NOTES.md
- **Older releases:** v0.4.2, v0.4.1, v0.4.0, v0.3.0, v0.2.0 and v0.1.0

## Current release file details (v0.5.0)

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.5.0-arm64.apk` |
| Size | 70,937,117 bytes (about 67.65 MiB) |
| Package | `com.parcelyard.game` (unchanged) |
| Version | `0.5.0` (versionCode 7) |
| SHA-256 | `53c01411d4d4188df29ef5bf98a489e8051d9885d942210dbf7a6e8bd297166b` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`); no storage permissions |
| Signing | Original Parcel Yard release key (unchanged from v0.4.2) |
| Certificate SHA-256 | `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17` |

The release checksum is in [`SHA256SUMS.txt`](SHA256SUMS.txt) and the manifest
digest in [`update-manifest.json`](update-manifest.json). APK inspection
(`apksigner verify`, `aapt2 dump badging`) confirms the certificate matches
v0.4.2, package `com.parcelyard.game`, versionCode 7, versionName 0.5.0,
`arm64-v8a` only and the expected permissions.

## Install on an Android phone

1. Download `ParcelYard-v0.5.0-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing
   apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**. Updating over v0.4.2 preserves
   progress, stars, credits, achievements, owned cosmetics, audio, music and
   settings. The existing save is backed up as `<save>.v6.bak` and migrated to
   v7 automatically; the package identifier and signing key are unchanged.

With ADB:

```sh
adb install -r ParcelYard-v0.5.0-arm64.apk
```

## Built-in updater (v0.5.0)

Parcel Yard checks the latest public release through the unauthenticated GitHub
Releases API. The app reads `update-manifest.json` and `SHA256SUMS.txt`,
cross-checks the APK SHA-256 and asset digest, and verifies the downloaded
APK's package name, version code, version name and signing certificate.

A full-screen update overlay shows installed version, new version, download
size, progress bar, percentage, downloaded MB / total MB, verification status
and installation status. Verified APKs are reused instead of downloaded again.
Installation uses an Android `PackageInstaller` session; Android still asks the
user to review and confirm every install. No API token or third-party service
is used.

The updater flow is unchanged from v0.4.2 and is covered by the update test
suite, but was not exercised on a physical Android device for v0.5.0.

## What is new in v0.5.0

- **The Rift Terminal:** new tenth zone with its own dark metallic/cyan-teal/
  purple/amber visual identity and chapter-10 level-select artwork.
- **12 designed large levels (109-120):** 18x14 up to 40x24, dense routes,
  real linked portals, sorters, gates and one-way/locked belts.
- **Large-map camera:** one-finger pan, pinch zoom around the finger midpoint,
  mouse drag/wheel, Zoom In/Out, Fit Map and Reset View. Normal zoom shows
  about 9x7 cells; Fit Map is optional and never automatic.
- **Godot effects:** reused GPUParticles2D, shader overlay, AnimationPlayer,
  Line2D portal beams, procedural tiles, animated chevrons, gate shutters,
  portal jump flashes and completion bursts.
- **Startup:** Bytes2 Ltd splash holds about 3 seconds with smooth fades.
  Startup Radio music begins during the splash in the existing persistent
  player if a valid pack is installed, respects volume/mute/shuffle/repeat and
  never auto-downloads.
- **Save v7:** one-time `.v6.bak` backup, idempotent migration, camera
  preferences added, all existing progress preserved, warehouse refund never
  repeated.
- **Preserved:** all 108 earlier levels (120 total), 10 chapters, Daily Depot,
  achievements, credits, cosmetics, Parcel Yard Radio and attribution, Bytes2
  Ltd branding, settings, haptics, tutorials and the PackageInstaller updater.
  No ads, purchases or monetisation features were added.

## Campaign

120 levels across 10 chapters, 12 levels per chapter: Starter Depot (1-12),
The Busy Sorting Yard (13-24), Night Shift (25-36), Sort and Send (37-48),
Switchyard (49-60), Double Dispatch (61-72), Precision Depot (73-84), Cargo
Chaos (85-96), Master Dispatcher (97-108) and The Rift Terminal (109-120).

## Verification summary (v0.5.0)

- Level validation: 120/120 valid (Python solver and exact in-engine validator,
  81,014 search nodes total).
- Automated suites: core 3,568 checks; UI 578 checks at 720x1280 and 578 at
  720x1599; music/startup 373 checks; update 194 checks; performance 14 checks.
- Real-browser web-build screenshots in `screenshots/`.
- **Android device checks: Not verified.** No Android device, emulator or ADB
  was available; use the device checklist in [`RELEASE_NOTES.md`](RELEASE_NOTES.md).

## Documentation

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.5.0 changes, test results and device-test checklist.
- [`STORE_METADATA.md`](STORE_METADATA.md) - store listing draft.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - reward economy audit.
