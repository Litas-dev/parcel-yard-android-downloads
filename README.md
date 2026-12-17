# Parcel Yard - Android downloads

Public download repository for **Parcel Yard**, an offline conveyor-belt logic
puzzle game for Android by **Bytes2 Ltd**.

This repository contains distribution material only: the release APK, checksums,
update manifest, release notes and public documentation. It does not contain
game source code, signing keys or credentials.

## Download

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest
- **v0.4.2 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.2
- **Direct APK download (v0.4.2):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/ParcelYard-v0.4.2-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/RELEASE_NOTES.md
- **Economy audit:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/ECONOMY_AUDIT.md
- **Store metadata draft:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/STORE_METADATA.md
- **Older releases:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.1, https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.0, https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.3.0, https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.2.0 and https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.1.0

## Current file details (v0.4.2)

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.4.2-arm64.apk` |
| Size | 70,892,416 bytes (about 67.6 MiB) |
| Package | `com.parcelyard.game` (unchanged) |
| Version | `0.4.2` (versionCode 6) |
| SHA-256 | `53a600b86377e9766ddf77b7c44acf238236433c473fa073d84b1e2c8b4cb0e8` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`); no storage permissions |
| Signing | Original Parcel Yard release key (unchanged from v0.4.1) |
| Certificate SHA-256 | `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17` |

The release checksum is in [`SHA256SUMS.txt`](SHA256SUMS.txt) and the manifest
digest in [`update-manifest.json`](update-manifest.json). APK inspection
(`apksigner verify`, `aapt2 dump badging`, `unzip -t`) confirms the certificate
matches v0.4.1, package `com.parcelyard.game`, versionCode 6, `arm64-v8a` only
and the expected permissions.

## Install on an Android phone

1. Download `ParcelYard-v0.4.2-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing
   apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**. Updating over v0.4.1, v0.4.0,
   v0.3.0, v0.2.0 or v0.1.0 keeps progress, stars, credits, achievements, owned
   cosmetics, audio, music and settings. The save file is backed up as
   `<save>.v5.bak` (from v5) and migrated automatically; the package identifier
   and signing key are unchanged.

With ADB:

```sh
adb install -r ParcelYard-v0.4.2-arm64.apk
```

## Built-in updater (v0.4.2)

Parcel Yard checks the latest public release through the unauthenticated GitHub
Releases API. The app reads `update-manifest.json` and `SHA256SUMS.txt`,
cross-checks the APK SHA-256 and asset digest, and verifies the downloaded
APK's package name, version code, version name and signing certificate.

A full-screen update overlay shows installed version, new version, download
size, progress bar, percentage, downloaded MB / total MB, verification status
and installation status. It blocks accidental navigation and asks for
confirmation before cancelling. Verified APKs are reused instead of downloaded
again.

Installation uses an Android `PackageInstaller` session with the APK staged in
app-controlled storage. Android still asks the user to review and confirm every
install; nothing is installed silently. If Android 8+ install permission is
missing, the app explains why, offers a button to open the right Android
setting and resumes when the user returns. Cancellation keeps the old version
and offers retry. The manual GitHub release link is only a fallback, not the
normal update path. No API token or third-party service is used.

For a future Google Play build, Play's own update mechanism and an AAB without
`REQUEST_INSTALL_PACKAGES` or this self-update installer are required (Google
Play policy: https://support.google.com/googleplay/android-developer/answer/18977446).
No Google Play release is part of v0.4.2.

## What is new in v0.4.2

- **Mobile interface redesign:** Rewards now has separate SKINS and
  ACHIEVEMENTS tabs with large cards, filters and a live board preview using the
  real game graphics. Previewing or buying never changes the equipped loadout
  until EQUIP.
- **Simple Settings:** fixed header with shared drag scrolling over labels,
  cards, buttons and sliders; AUDIO, FEEDBACK, HELP, UPDATES, ABOUT, collapsible
  MORE INFO and SAVED DATA sections.
- **Larger board:** uses about 92-96% of safe screen width with square cells
  that scale dynamically from 4x4 to 10x10; touch hitboxes match cells.
- **Parcel Yard Radio redesign:** large artwork, readable titles, big transport
  controls, 72 dp playlist rows, shared drag scrolling, first-open text
  "Parcel Yard Radio is ready.", explicit DOWNLOAD 30 TRACKS prompt with size
  and offline explanation, and a persistent full-screen download overlay with
  progress, verification, installation, retry and "Your music library is
  ready." + OPEN RADIO.
- **Completion sound fixed:** exactly one completion sound per unique delivery;
  star animations are silent; multiple achievement unlocks play one grouped
  chime. Opening/closing the panel, Next Level, replay and background/foreground
  do not replay it.
- **Warehouse management removed completely:** Warehouse screen, button,
  cutaway, areas, upgrades, reputation/XP, plaque and warehouse-management
  wording are gone. Warehouse Builder and Warehouse Foreman are replaced by
  Route Architect and Sorter Specialist based on real puzzle progress.
  Warehouse Charcoal/Golden Dispatch Hall become Carbon Grid/Golden Circuit
  with safe id aliases.
- **Save format v6 migration:** backup `.v5.bak`, full progress/credits/
  cosmetics/settings/tutorials/music preservation, one-time exact refund of old
  warehouse areas and upgrades using the v0.4.1 price tables, and a migration
  marker that prevents a repeated refund.
- **Rebalanced economy:** 6/10/14 star credits, 30/40/50 chapter bonuses, 635
  total achievement credits, 9 buyable cosmetics totaling 2160 credits, 7 free
  items and 3 achievement-only prestige goals. Full details in `ECONOMY_AUDIT.md`.
- **Fixes:** main menu chapter completion uses 12 levels (not 8); tutorial icon
  selection uses correct priority with no duplicate gate check; update and
  music-download User-Agent versions are dynamic; music manifest license text
  cleaned; store metadata no longer advertises factory/warehouse building.
- **Preserved:** 108 levels across 9 chapters, all puzzle rules and solutions,
  Daily Depot, 30-track music pack with CC BY 4.0 / CC0 1.0 credits, Bytes2 Ltd
  branding and splash, no ads/analytics/accounts/IAP.

## Music pack (separate public repository)

The 30-track Parcel Yard Radio music collection is **not** in this repository
or in the APK. It is published in the separate public music pack repository:

- **Repository:** https://github.com/Litas-dev/parcel-yard-music
- **Release tag:** `music-v1.0.0`
- **Pack archive:** `ParcelYard-Music-v1.0.0.zip`, 74,458,408 bytes (about 71 MB)
- **Pack SHA-256:** `5fed3d743e32aa85e8a75aeb026d69e900df5f0cfa4e425596681a8fda6e3233`
- **Manifest asset:** `music-manifest.json` (SHA-256 `7fa9d81256b98e81738df29f6caed31170f6e2e695a294e60f580aacd3344117`)
- **Checksums asset:** `SHA256SUMS.txt` (SHA-256 `8302c0f0db939e322604993c11d88b2d94d73443c22fd1a83a9d5d82e9910ad0`)
- **Direct archive:** https://github.com/Litas-dev/parcel-yard-music/releases/download/music-v1.0.0/ParcelYard-Music-v1.0.0.zip

The pack contains 30 OGG Vorbis instrumentals: 21 by Purrple Cat and 5 by
A. Cooper under CC BY 4.0, and 4 by HoliznaCC0 under CC0 1.0. It also contains
`music-manifest.json`, `MUSIC_CREDITS.md`, `LICENSES/CC-BY-4.0.txt`,
`LICENSES/CC0-1.0.txt`, `README.md`, `SHA256SUMS.txt` and original CC0 cover art
(`artwork/cover.png`). Credits and licences remain available in Parcel Yard
Radio and the pack; scraped `license_statement` entries in the catalogue were
corrected without changing licences or attribution. The downloader keeps
atomic installation, SHA-256/archive verification and offline playback.

## About the game

Parcel Yard is a complete offline logic puzzle game built with Godot 4 and
GDScript.

- 108 levels across 9 chapters, 12 levels per chapter: Starter Depot (1-12),
  The Busy Sorting Yard (13-24), Night Shift (25-36), Sort and Send (37-48),
  Switchyard (49-60), Double Dispatch (61-72), Precision Depot (73-84),
  Cargo Chaos (85-96) and Master Dispatcher (97-108).
- Coloured parcels and chutes, automatic sorters, switch gates, one-way lanes,
  locked belts and multi-parcel collision puzzles.
- Daily Depot: one deterministic offline solvable puzzle per day with
  completion, stars, personal best and a small first-clear reward.
- 15 achievements; 16 cosmetics in 4 categories (conveyor, parcel, board theme,
  destination) with live preview, rarity tier, ownership and price/requirement.
- Preview the next few moves, hints, undo, reset, clear failure explanations
  and smooth animations.
- Parcel Yard Radio: 30 licensed lo-fi instrumentals, mobile player, playlist,
  shuffle, repeat, crossfade, mini players and offline playback after one
  download.
- Independent Master, Background Music and SFX sliders (0-100), visible
  percentages, mute buttons and saved settings. Defaults: Master 100%,
  Music 65%, SFX 80%.
- Phone Back support goes back one step through panels, screens and overlays.
- Saves from v0.1.0 through v0.4.1 migrate automatically. Resetting progress
  keeps audio and music preferences and the downloaded music library.
- No ads, no accounts, no analytics, no tracking and no third-party services.
  Internet access is used only for official GitHub update checks/downloads and
  the optional music pack download.

## Privacy

Parcel Yard stores progress, settings, installed music and downloaded updates
only in the app's private storage on the device. The direct-download Android
build requests `INTERNET` for optional GitHub update checks/downloads and the
optional music pack download, `VIBRATE` for haptics, and
`REQUEST_INSTALL_PACKAGES` so Android can install a user-confirmed downloaded
update. No storage permission is requested. No data is collected, shared or
sent anywhere except direct requests to GitHub for the public release files.
Settings reset never touches downloaded music, audio volumes, mute states or
music preferences.

## Public documentation

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.4.2 changes, fixes,
  verification summary and device-test checklist.
- [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md) - reward economy rules, prices,
  simulation results, migration/refund details and legacy balance notes.
- [`STORE_METADATA.md`](STORE_METADATA.md) - future store listing draft,
  intended developer display name **Bytes2 Ltd**, permissions, credits and Play
  distribution notes. The developer name is configured separately in the store
  console and is not changed by this game or repository.

## Verification and limitations

- Level validation (108/108 levels), core tests (3142 checks), headless UI
  tests (341 checks at 720x1280 and 341 checks at 720x1599), music tests (322
  checks) and updater tests (194 checks) passed before release.
- APK inspection (`apksigner`, `aapt2`, `unzip -t`) confirmed the certificate,
  package, versionCode 6, ARM64 architecture and permissions. Size and SHA-256
  are in `update-manifest.json` / `SHA256SUMS.txt`.
- Live checks against the public v0.4.2 release download, manifest and music
  pack are performed after publishing and recorded in the release delivery
  report.
- **No physical Android device or Android emulator was available during this
  work.** Real on-device installation over v0.4.1, save migration backup,
  completion audio output, touch feel, visual appearance, hardware Back,
  audio-focus callbacks, background/foreground behavior, music download
  interruption and the Android PackageInstaller handoff were not executed on
  device. They were checked by headless simulated input, automated tests, code
  review and APK inspection only. The device-test checklist is in
  `RELEASE_NOTES.md`.

## Still private and offline-first

- No ads, no analytics, no tracking, no accounts, no third-party services.
- Internet permission is used only for official GitHub app update checks/
  downloads and the optional music pack download. Music playback works offline
  after one download.
