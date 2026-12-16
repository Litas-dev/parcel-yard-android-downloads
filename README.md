# Parcel Yard - Android downloads

Public download repository for **Parcel Yard**, an offline conveyor-belt logic puzzle game for Android by **Bytes2 Ltd**.

This repository contains distribution material only: the release APK, checksums, update manifest, release notes and public documentation. It does not contain game source code, signing keys or credentials.

## Download

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest
- **v0.4.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.0
- **Direct APK download (v0.4.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/ParcelYard-v0.4.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/RELEASE_NOTES.md
- **Economy audit:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/ECONOMY_AUDIT.md
- **Store metadata draft:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/STORE_METADATA.md
- **Older releases:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.3.0, https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.2.0 and https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.1.0

## Current file details (v0.4.0)

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.4.0-arm64.apk` |
| Size | 70,857,089 bytes (about 70.9 MB) |
| Package | `com.parcelyard.game` (unchanged) |
| Version | `0.4.0` (versionCode 4) |
| SHA-256 | `d7c2790e28bc99c3316808742c63bc4bf388581c18f5ba3af05fd21ec6612265` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`); no storage permissions |
| Signing | Original Parcel Yard release key (APK Signature Scheme v2) |
| Certificate SHA-256 | `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17` |

The checksum is also in [`SHA256SUMS.txt`](SHA256SUMS.txt):

```text
d7c2790e28bc99c3316808742c63bc4bf388581c18f5ba3af05fd21ec6612265  ParcelYard-v0.4.0-arm64.apk
```

## Install on an Android phone

1. Download `ParcelYard-v0.4.0-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**. Updating over v0.3.0, v0.2.0 or v0.1.0 keeps progress, stars, achievements, owned cosmetics, audio and music settings. The save file is backed up and migrated automatically; the package identifier and signing key are unchanged.

With ADB:

```sh
adb install -r ParcelYard-v0.4.0-arm64.apk
```

## Built-in updater

Parcel Yard v0.2.0 and newer check the latest public release in this repository through the unauthenticated GitHub Releases API. The app reads `update-manifest.json` and `SHA256SUMS.txt`, cross-checks the APK SHA-256 and the GitHub asset digest, verifies the package name and version code, and hands the verified APK to Android's own installer using a FileProvider URI. Android still asks the user to confirm every install; nothing is installed silently. No API token or third-party service is used. The music pack check is separate from the Android app update check and lives in the public music repository.

## What is new in v0.4.0

- **Reward window scrolling fixed:** vertical drag works from reward cards, titles, descriptions, icons, buttons, gaps, top and bottom. Taps still buy/equip; drags do not activate buttons. Mouse wheel and mouse drag work on desktop. Horizontal movement and small finger movement do not scroll.
- **One-way and locked-belt information fixed:** both use a shared responsive info card with 250-520 px width, padding and normal horizontal word wrapping. The locked-belt arrow control stays visible, confirms the fixed direction and never breaks the locked-belt rule. Switch gates rotate directly.
- **72 campaign levels in 9 chapters:** existing levels 1-48 preserved; new chapters Precision Depot (49-56), Cargo Chaos (57-64) and Master Dispatcher (65-72), ending with a 10x10, 3-parcel, 15-rotation final puzzle. All 72 validated by exact solver and in-engine validation.
- **Reward economy redesign:** one currency (credits), one-time first-clear rewards (10/18/26), star-upgrade difference, zero plain-replay credits, chapter bonuses (60/80/100), limited daily reward (5) and 15 achievements. 16 distinct cosmetics across Common, Uncommon, Rare and Prestige tiers; Prestige is earned, not sold. See `ECONOMY_AUDIT.md`.
- **Warehouse evolution:** six areas, seven upgrades, visible drawn warehouse progression, optional campaign plaque, warehouse reputation with 10 levels, XP, progress bar and level-up banner. Campaign levels never require upgrades.
- **Save migration:** version 4 with backup of the old save; all progress, achievements, owned legacy skins, loadout, audio, music library info and settings preserved; one-time fair credit/XP back-pay; no duplicate chapter rewards or repeat compensation.
- **Bytes2 Ltd branding:** understated 1.5 s splash ("PARCEL YARD - A GAME BY Bytes2 Ltd"), main menu attribution "A game by Bytes2 Ltd", Settings About with dynamic version, company, platform Android and credits. Intended Google Play developer display name is Bytes2 Ltd (set separately in Play Console; no Play account or listing was changed).
- **Music and privacy preserved:** Parcel Yard Radio, 30-track offline library, downloader, shuffle/repeat, playlist, volume and mute controls remain; no ads, analytics, accounts or new permissions.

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

- 72 levels across 9 chapters: Starter Depot (1-8), The Busy Warehouse (9-16), Night Shift (17-24), Sort and Send (25-32), Switchyard (33-40), Double Dispatch (41-48), Precision Depot (49-56), Cargo Chaos (57-64) and Master Dispatcher (65-72).
- Coloured parcels and chutes, automatic sorters, switch gates, one-way lanes, locked belts and multi-parcel collision puzzles.
- Daily Depot: one deterministic offline solvable puzzle per day with completion, stars, personal best and a small first-clear reward.
- 15 achievements, warehouse reputation, six warehouse areas and seven upgrades.
- Cosmetic collection of 16 distinct items in Common, Uncommon, Rare and Prestige tiers, shown with preview, tier, ownership and price/requirement.
- Preview the next few moves, hints, undo, reset, clear failure explanations and smooth animations.
- Three-star scoring based on the rotation target.
- Parcel Yard Radio: 30 licensed lo-fi instrumentals, full-screen player with playlist, shuffle, repeat, crossfade, mini player on the main menu and gameplay pause menu, offline playback after one download.
- Independent Master, Background Music and SFX sliders (0-100), visible percentages, mute buttons, immediate response and saved settings. Defaults: Master 100%, Music 65%, SFX 80%.
- Saves from v0.1.0, v0.2.0 and v0.3.0 migrate automatically. Resetting progress keeps audio and music preferences and the downloaded music library.
- No ads, no accounts, no analytics, no tracking and no third-party services. Internet access is used only for official GitHub update checks/downloads and the optional music pack download.

## Privacy

Parcel Yard stores progress, settings, installed music and downloaded updates only in the app's private storage on the device. The Android build requests `INTERNET` for optional GitHub update checks/downloads and the optional music pack download, `VIBRATE` for haptics, and `REQUEST_INSTALL_PACKAGES` so Android can install a user-confirmed downloaded update. No storage permission is requested. No data is collected, shared or sent anywhere except direct requests to GitHub for the public release files. Settings reset never touches downloaded music, audio volumes, mute states or music preferences.

## Public documentation

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.4.0 feature and fix summary.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - old-versus-new reward audit, new prices, migration grants and four-profile simulation.
- [`STORE_METADATA.md`](STORE_METADATA.md) - future Google Play listing text, intended developer display name **Bytes2 Ltd**, permissions and credits. The Play developer name is configured separately in Google Play Console; it is not changed by this game or repository.

## Tests run for this release

- Level validation: `python3 tools/level_tool.py --check` -> `OK: 72 levels validated, total search nodes 31858`.
- Core tests: 2,099 checks passed.
- Headless UI integration tests: 1,288 checks passed on each of two portrait viewports (720x1280 and 720x1599 logical).
- Music tests: 322 checks passed.
- Updater tests: 164 checks passed.
- APK verification: `apksigner verify` passed with the original certificate; `aapt2` confirmed package `com.parcelyard.game`, version `0.4.0`, versionCode `4`, ARM64 only and permissions; `unzip -t` passed.

## Limitations

- No physical Android device or Android emulator was available during this work. Real on-device installation, touch scrolling, audio output, audio-focus callbacks, background/foreground behaviour and the on-device v0.3.0 to v0.4.0 upgrade were not executed. Those paths were verified by headless simulated input, tests at two responsive viewports, code review and APK inspection only.

## Still private and offline-first

- No ads, no analytics, no tracking, no accounts, no third-party services.
- Internet permission is used only for official GitHub app update checks/downloads and the optional music pack download. Music playback works offline after one download.
