# Parcel Yard - Android downloads

Public download repository for **Parcel Yard**, an offline conveyor-belt logic puzzle game for Android by **Bytes2 Ltd**.

This repository contains distribution material only: the release APK, checksums, update manifest, release notes and public documentation. It does not contain game source code, signing keys or credentials.

## Download

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest
- **v0.4.1 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.1
- **Direct APK download (v0.4.1):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/ParcelYard-v0.4.1-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/RELEASE_NOTES.md
- **Economy audit:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/ECONOMY_AUDIT.md
- **Store metadata draft:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/STORE_METADATA.md
- **Older releases:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.0, https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.3.0, https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.2.0 and https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.1.0

## Current file details (v0.4.1)

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.4.1-arm64.apk` |
| Size | 70,865,978 bytes (about 70.9 MB) |
| Package | `com.parcelyard.game` (unchanged) |
| Version | `0.4.1` (versionCode 5) |
| SHA-256 | `c3543e9efb01dfc591801801e3ac15e17586192af6c23d42ea0ca737e58de392` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`); no storage permissions |
| Signing | Original Parcel Yard release key (APK Signature Scheme v2) |
| Certificate SHA-256 | `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17` |

The checksum is also in [`SHA256SUMS.txt`](SHA256SUMS.txt):

```text
c3543e9efb01dfc591801801e3ac15e17586192af6c23d42ea0ca737e58de392  ParcelYard-v0.4.1-arm64.apk
```

## Install on an Android phone

1. Download `ParcelYard-v0.4.1-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**. Updating over v0.4.0, v0.3.0, v0.2.0 or v0.1.0 keeps progress, stars, credits, achievements, owned cosmetics, audio and music settings. The save file is backed up and migrated automatically; the package identifier and signing key are unchanged.

With ADB:

```sh
adb install -r ParcelYard-v0.4.1-arm64.apk
```

## Built-in updater

Parcel Yard v0.2.0 and newer check the latest public release in this repository through the unauthenticated GitHub Releases API. The app reads `update-manifest.json` and `SHA256SUMS.txt`, cross-checks the APK SHA-256 and the GitHub asset digest, verifies the package name and version code, and hands the verified APK to Android's own installer using a FileProvider URI. Android still asks the user to confirm every install; nothing is installed silently. No API token or third-party service is used. The music pack check is separate from the Android app update check and lives in the public music repository.

## What is new in v0.4.1

- **108 campaign levels, 12 per chapter:** every one of the 9 chapters now has 12 levels. The old 8 levels stay at positions 1-8 and 4 new harder levels are added at the end of every chapter (36 new levels). Old saves move to the new level IDs without losing progress, stars, credits or unlocks.
- **Visual polish:** animated conveyor belts, parcel squash-and-stretch, route glow, delivery confetti and animated stars, a subtle living background, and light menu bounce and transitions.
- **Warehouse screen update:** removed the factory cutaway illustration. Areas, upgrades, reputation, credits, chapter progress and the campaign plaque stay. Upgrade purchase notice reads `UPGRADE INSTALLED`.
- **Phone Back button fix:** Android Back now goes back one step instead of closing the app. It closes the top popup or panel first, then leaves a level to the screen that opened it (main menu or level select), returns from Settings to the main menu, and closes the radio overlay first. Duplicate back notifications are ignored. The on-screen gameplay back arrow still opens the pause menu.
- **Save migration:** version 5 with backup of the old save; all progress, credits, achievements, owned cosmetics, loadout, warehouse progress, audio, music settings and settings preserved; completed old chapters never pay twice; the 36 new levels pay normal first-clear rewards.
- **Audio, privacy and permissions unchanged:** Parcel Yard Radio, 30-track offline library, downloader, volume and mute controls remain; no new permissions, ads, analytics or accounts.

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

## About the game

Parcel Yard is a complete offline logic puzzle game built with Godot 4 and GDScript.

- 108 levels across 9 chapters, 12 levels per chapter: Starter Depot (1-12), The Busy Warehouse (13-24), Night Shift (25-36), Sort and Send (37-48), Switchyard (49-60), Double Dispatch (61-72), Precision Depot (73-84), Cargo Chaos (85-96) and Master Dispatcher (97-108).
- Coloured parcels and chutes, automatic sorters, switch gates, one-way lanes, locked belts and multi-parcel collision puzzles.
- Daily Depot: one deterministic offline solvable puzzle per day with completion, stars, personal best and a small first-clear reward.
- 15 achievements, warehouse reputation, six warehouse areas and seven upgrades.
- Cosmetic collection of 16 distinct items in Common, Uncommon, Rare and Prestige tiers, shown with preview, tier, ownership and price/requirement.
- Preview the next few moves, hints, undo, reset, clear failure explanations and smooth animations.
- Three-star scoring based on the rotation target.
- Parcel Yard Radio: 30 licensed lo-fi instrumentals, full-screen player with playlist, shuffle, repeat, crossfade, mini player on the main menu and gameplay pause menu, offline playback after one download.
- Independent Master, Background Music and SFX sliders (0-100), visible percentages, mute buttons, immediate response and saved settings. Defaults: Master 100%, Music 65%, SFX 80%.
- Phone Back support: Android Back goes back one step through panels and screens instead of closing the app.
- Saves from v0.1.0, v0.2.0, v0.3.0 and v0.4.0 migrate automatically. Resetting progress keeps audio and music preferences and the downloaded music library.
- No ads, no accounts, no analytics, no tracking and no third-party services. Internet access is used only for official GitHub update checks/downloads and the optional music pack download.

## Privacy

Parcel Yard stores progress, settings, installed music and downloaded updates only in the app's private storage on the device. The Android build requests `INTERNET` for optional GitHub update checks/downloads and the optional music pack download, `VIBRATE` for haptics, and `REQUEST_INSTALL_PACKAGES` so Android can install a user-confirmed downloaded update. No storage permission is requested. No data is collected, shared or sent anywhere except direct requests to GitHub for the public release files. Settings reset never touches downloaded music, audio volumes, mute states or music preferences.

## Public documentation

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.4.1 feature and fix summary.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - reward economy audit, v0.4.1 campaign totals and v0.4.0 baseline.
- [`STORE_METADATA.md`](STORE_METADATA.md) - future Google Play listing text, intended developer display name **Bytes2 Ltd**, permissions and credits. The Play developer name is configured separately in Google Play Console; it is not changed by this game or repository.

## Tests run for this release

- Level validation: `python3 tools/level_tool.py --check` -> `OK: 108 levels validated, total search nodes 74311`.
- Core tests: 2,975 checks passed.
- Headless UI integration tests: 1,657 checks passed at 720x1280 logical viewport and 1,656 checks passed at 720x1599 logical viewport.
- Music tests: 322 checks passed.
- Updater tests: 164 checks passed.
- APK verification: `apksigner verify` passed with the original certificate; `aapt2` confirmed package `com.parcelyard.game`, version `0.4.1`, versionCode `5`, ARM64 only and permissions; `unzip -t` passed.

## Limitations

- No physical Android device or Android emulator was available during this work. Real on-device installation, touch feel, visual appearance, hardware Back button behaviour, audio output, audio-focus callbacks, background/foreground behaviour and the on-device v0.4.0 to v0.4.1 upgrade were not executed. Those paths were verified by headless simulated input, tests at two responsive viewports, code review and APK inspection only.

## Still private and offline-first

- No ads, no analytics, no tracking, no accounts, no third-party services.
- Internet permission is used only for official GitHub app update checks/downloads and the optional music pack download. Music playback works offline after one download.
