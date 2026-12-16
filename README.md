# Parcel Yard - Android downloads

Public download repository for **Parcel Yard**, an offline conveyor-belt logic puzzle game for Android.

This repository contains distribution material only: the release APK, checksums, update manifest and release notes. It does not contain game source code, signing keys or credentials.

## Download

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest
- **v0.3.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.3.0
- **Direct APK download (v0.3.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.3.0/ParcelYard-v0.3.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.3.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.3.0/SHA256SUMS.txt
- **Older releases:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.2.0 and https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.1.0

## Current file details (v0.3.0)

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.3.0-arm64.apk` |
| Size | 70,788,147 bytes (about 70.8 MB) |
| Package | `com.parcelyard.game` |
| Version | `0.3.0` (versionCode 3) |
| SHA-256 | `d19cc50f6f9d6b0f95ba76c73f994ee32275a80a44194ca512c80bdb90d76f62` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`); no storage permissions |
| Signing | Original Parcel Yard release key (APK Signature Scheme v2) |

The checksum is also available in [`SHA256SUMS.txt`](SHA256SUMS.txt):

```text
d19cc50f6f9d6b0f95ba76c73f994ee32275a80a44194ca512c80bdb90d76f62  ParcelYard-v0.3.0-arm64.apk
```

## Music pack (separate public repository)

The 30-track Parcel Yard Radio music collection is **not** in this repository or in the APK. It is published in the separate public music pack repository:

- **Repository:** https://github.com/Litas-dev/parcel-yard-music
- **Release tag:** `music-v1.0.0`
- **Pack archive:** `ParcelYard-Music-v1.0.0.zip`, 74,458,408 bytes (about 71 MB)
- **Pack SHA-256:** `5fed3d743e32aa85e8a75aeb026d69e900df5f0cfa4e425596681a8fda6e3233`
- **Manifest asset:** `music-manifest.json` (SHA-256 `7fa9d81256b98e81738df29f6caed31170f6e2e695a294e60f580aacd3344117`)
- **Checksums asset:** `SHA256SUMS.txt` (SHA-256 `8302c0f0db939e322604993c11d88b2d94d73443c22fd1a83a9d5d82e9910ad0`)
- **Direct archive:** https://github.com/Litas-dev/parcel-yard-music/releases/download/music-v1.0.0/ParcelYard-Music-v1.0.0.zip

The pack contains 30 OGG Vorbis instrumentals: 21 by Purrple Cat and 5 by A. Cooper under CC BY 4.0, and 4 by HoliznaCC0 under CC0 1.0. It also contains `music-manifest.json`, `MUSIC_CREDITS.md`, `LICENSES/CC-BY-4.0.txt`, `LICENSES/CC0-1.0.txt`, `README.md`, `SHA256SUMS.txt` and original CC0 cover art (`artwork/cover.png`). The app's **RADIO** screen checks this release, downloads the archive into app-private storage with progress, checks free storage, verifies the release digest, manifest and `SHA256SUMS.txt`, validates every archive entry, rejects unexpected or missing files and installs atomically. After one download all 30 tracks play offline with no storage permission.

## Install on an Android phone

1. Download `ParcelYard-v0.3.0-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**. Updating over v0.2.0 or v0.1.0 keeps your progress and settings. The save file is migrated automatically; the package identifier and signing key are unchanged.

With ADB:

```sh
adb install -r ParcelYard-v0.3.0-arm64.apk
```

## Built-in updater

Parcel Yard v0.2.0 and newer check the latest public release in this repository through the unauthenticated GitHub Releases API. The app reads `update-manifest.json` and `SHA256SUMS.txt`, cross-checks the APK SHA-256 and the GitHub asset digest, verifies the package name and version code, and hands the verified APK to Android's own installer using a FileProvider URI. Android still asks the user to confirm every install; nothing is installed silently. No API token or third-party service is used. The music pack check is separate from the Android app update check and lives in the public music repository.

## About the game

Parcel Yard is a complete offline logic puzzle game built with Godot 4 and GDScript.

- 48 levels across 6 chapters: Starter Depot (1-8), The Busy Warehouse (9-16), Night Shift (17-24), Sort and Send (25-32), Switchyard (33-40) and Double Dispatch (41-48).
- Coloured parcels and chutes, automatic sorters, switch gates, one-way lanes and multi-parcel collision puzzles.
- Daily Depot: one deterministic offline solvable puzzle per day with completion, stars and personal best.
- Achievements and unlockable conveyor styles, parcel skins, warehouse themes and destination effects earned only through play.
- Preview the next few moves, hints, undo, reset, clear failure explanations and smooth animations.
- Three-star scoring based on the rotation target.
- Parcel Yard Radio: 30 licensed lo-fi instrumentals, full-screen player with playlist, shuffle, repeat, crossfade, mini player on the main menu and gameplay pause menu, offline playback after one download.
- Independent Master, Background Music and SFX sliders (0-100), visible percentages, mute buttons, immediate response and saved settings. Zero or mute is silent. Defaults: Master 100%, Music 65%, SFX 80%.
- Saves from v0.1.0 and v0.2.0 migrate automatically with levels, stars, best tap counts, unlocked chapters, achievements, daily records, sound and haptics preserved. Resetting progress keeps audio and music preferences.
- No ads, no accounts, no analytics, no tracking and no third-party services. Internet access is used only for official GitHub update checks/downloads and the optional music pack download.

## Privacy

Parcel Yard stores progress, settings, installed music and downloaded updates only in the app's private storage on the device. The Android build requests `INTERNET` (GitHub update checks, music pack checks/download and APK download only), `VIBRATE` (haptic feedback) and `REQUEST_INSTALL_PACKAGES` (opening Android's package installer for user-confirmed updates). It does not request external storage permissions and uses no advertising, analytics or tracking SDKs.

## Verification

The v0.3.0 release APK passed these checks before publication:

- `apksigner verify`: valid APK Signature Scheme v2 signature from the original Parcel Yard release certificate (`F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`, identical to v0.2.0).
- Package metadata checked with `aapt2`: `com.parcelyard.game`, versionName `0.3.0`, versionCode `3`, label `Parcel Yard`, ARM64 (`arm64-v8a`) native code only, permissions `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` and the AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`; no storage permissions.
- ZIP archive integrity checked with `unzip -t`.
- Compiled Java plugin in `classes.dex` inspected for `requestAudioFocus`, `abandonAudioFocus`, `audioFocusChanged` and `getAvailableStorageBytes`.
- SHA-256 cross-checked against `SHA256SUMS.txt`, `update-manifest.json`, the live update check and GitHub's asset digest.

Automated tests run in headless Godot:

- Music tests: 322 checks.
- Live music integration check against the public GitHub release: 58 checks (real 74 MB download, verification, 30 extracted tracks, playback of all 30 tracks, offline playback, preferences, restart).
- Core and save migration tests: 1,377 checks.
- UI integration tests: 879 checks on each of two viewport sizes.

Limitation: no physical Android device or emulator was available. On-device install/upgrade, real audio output, call/audio-focus callbacks and background/foreground behaviour were not executed on hardware; they are covered by code review, compiled plugin inspection and headless tests only.
