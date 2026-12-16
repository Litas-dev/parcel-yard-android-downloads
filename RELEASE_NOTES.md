# Parcel Yard v0.2.0

Major update for **Parcel Yard**, the offline conveyor-belt logic puzzle game for Android. This release adds automatic GitHub updates, 24 new levels, a daily puzzle and gameplay rewards. Existing progress from v0.1.0 is preserved.

## Download

**File:** `ParcelYard-v0.2.0-arm64.apk`
**Size:** 69,411,436 bytes (about 69.4 MB)

**SHA-256:**
`2b532271968b75191a913b7f0b76be8186df9ba7e6e486a17d81adb6fce01a0a`

The same checksum is in 
`SHA256SUMS.txt` and `update-manifest.json`.

## Automatic GitHub updates

- **Settings > Update** shows the installed version, latest version, last check time, update availability, release notes, download size and progress.
- Checks GitHub once on startup after the main menu loads, at most once every 24 hours, and whenever **Check again** is pressed. The last check is cached and the game never polls or blocks gameplay.
- The main menu shows a small update badge when a newer release is available.
- Downloads the APK from the official public release repository into app-controlled storage, verifies SHA-256 against the manifest, `SHA256SUMS.txt` and the GitHub asset digest, then checks the package identifier and version code before installing.
- Opens Android's own package installer through a secure FileProvider URI. Installation always needs user confirmation and Android checks the signing certificate. Nothing is installed silently.
- If Android needs permission to install unknown apps, the app explains why and provides a button to open the permission page. If the installer cannot be opened, the release page is offered as a normal download fallback.
- Offline, rate-limit, missing-asset, bad-JSON, bad-version, interrupted-download, low-storage, checksum-mismatch and cancellation errors are reported clearly. The game stays fully playable offline.
- No GitHub token, no accounts and no third-party update service.

## 24 new levels - 48 total across 6 chapters

The original 24 levels are unchanged.

- **Chapter 4 - Sort and Send (levels 25-32):** coloured parcels, matching colour chutes and automatic colour-sorting tiles (`SORT` / `*`).
- **Chapter 5 - Switchyard (levels 33-40):** player-controlled switching gates, direction-changing junctions and fixed one-way conveyors.
- **Chapter 6 - Double Dispatch (levels 41-48):** two parcels, multiple destinations, shared conveyors and collision prevention.

Each new mechanic gets a short interactive tutorial the first time it appears. Every level is deterministic and verified solvable.

## Daily Depot and achievements

- **Daily Depot:** one deterministic, offline, solvable puzzle per day generated from the campaign yard templates. Saves completion, daily stars and personal-best tap count. No account or server.
- **Achievements:** Perfect Delivery, Efficient Operator, Clean Run, Master Dispatcher, Multi-Package Expert, Half Yard, Perfectionist, Yard Master, Daily Regular and Daily Devotee.
- **Rewards unlocked only by gameplay:** four conveyor styles, four parcel skins, four warehouse themes and four destination effects. Equip them from the Rewards screen.

## Gameplay and quality of life

- Improved conveyor and parcel animations with route highlighting and delivery feedback.
- **PREVIEW** highlights the next 1-3 helpful moves without solving the puzzle. **HINT** still highlights one needed step at a time.
- Clear failure explanations for missing belts, loops, wrong chutes, wrong colours, one-way lanes, collisions and unsorted parcels.
- Six-chapter level select with progress across all 48 levels and 144 stars.
- New-player tutorial and clear objectives on every level. No timers or forced waiting.

## Saves and privacy

- Saves store completed levels, stars, best tap counts, unlocked chapters, sound and haptics. A v0.1.0 save is migrated automatically on first launch with all progress kept. The package identifier is unchanged (`com.parcelyard.game`).
- Still offline-first: no ads, no analytics, no tracking and no accounts. Internet permission is used only for checking and downloading official GitHub updates.
- Permissions: `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES`.

## Compatibility and signing

- Android 7.0 (API 24) or newer, ARM64 devices (`arm64-v8a`) only, portrait orientation.
- Package: `com.parcelyard.game`, version `0.2.0`, versionCode `2`.
- Signed with the original Parcel Yard release key (APK Signature Scheme v2). Upgrades v0.1.0 in place without uninstalling.

## Install

Download `ParcelYard-v0.2.0-arm64.apk`, open it on the phone and confirm installation when Android asks. Or use:

```sh
adb install -r ParcelYard-v0.2.0-arm64.apk
```

## Notes

- Progress and settings are stored only on the device. Uninstalling removes them.
- Resetting progress in Settings clears levels, stars, achievements and daily records while keeping sound and haptic settings.
- The update download/installation flow was tested with automated mocks and against the published release metadata. On-device Android installer confirmation was not run because no Android device or emulator was available in the build environment.
