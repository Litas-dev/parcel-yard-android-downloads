# Parcel Yard v0.4.1 - 108 Levels, Visual Polish and Phone Back Fix

Feature update for **Parcel Yard**, the offline conveyor-belt logic puzzle game for Android. This release adds 36 harder campaign levels (108 total, 12 per chapter), adds the visual polish pass, removes the warehouse factory cutaway illustration and fixes the Android Back button so it goes back one step. All existing players keep their progress, stars, credits, cosmetics, music and settings.

## Download

**File:** `ParcelYard-v0.4.1-arm64.apk`
**Size:** 70,865,978 bytes (about 70.9 MB)

**SHA-256:**
`c3543e9efb01dfc591801801e3ac15e17586192af6c23d42ea0ca737e58de392`

The same checksum is in `SHA256SUMS.txt` and `update-manifest.json`.

**Direct APK:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.1/ParcelYard-v0.4.1-arm64.apk

## Campaign: 108 levels, 12 per chapter

- Every one of the 9 chapters now has 12 levels.
- The old 8 levels in each chapter stay in the same order at positions 1-8. Old level IDs move to the 12-per-chapter layout automatically: old chapter 1 levels 1-8 stay 1-8, old chapter 2 levels 9-16 become 13-20, and so on up to old level 72 becoming level 104.
- Four new harder levels are added at the end of every chapter (positions 9-12), for 36 new levels in total. New levels use the existing puzzle pieces: sorters, switch gates, one-way lanes, locked belts and multi-parcel routing.
- All 108 levels are solved by both the Python validation tool and the in-engine exact validator. The Python tool reports `OK: 108 levels validated, total search nodes 74311`.
- Completing all 12 levels of a chapter unlocks the next chapter and pays the chapter completion bonus. Existing chapter unlocks from old saves are kept.
- The first level of every unlocked chapter is always open, so migrated saves can continue without replaying old levels.
- Level select shows 9 chapter tabs and 12 tiles per chapter, with completion, stars, locks and overall progress out of 108.
- `Master Dispatcher` now requires all 12 levels in any chapter. `Chapter Ace` requires 3 stars on all 12 levels of any chapter. `Campaign Master` requires all 108 levels. `All-Star Dispatcher` requires 3 stars on all 108 levels. `Half Yard` (24 levels) and `Yard Master` (48 levels) are unchanged.
- The warehouse plaque text and warehouse chapter counters use the 108-level / 12-per-chapter layout.

## Save migration from v0.4.0 and older

- Save format version 5. Older saves (v1-v4) migrate automatically.
- The old save file is copied once as `<save>.v<old>.bak` before migration writes.
- Preserved: completed levels, stars, best rotations, credits, lifetime credits and spending, achievements, chapter unlocks, owned and equipped cosmetics, daily records, tutorial flags, warehouse areas, upgrades, XP, decorations, app-update cache, music preferences, installed music pack info, audio volumes/mutes and settings.
- Old level records are moved from 8-per-chapter IDs to 12-per-chapter IDs without loss. Tutorial flags move with them.
- Completed old 8-level chapters stay complete for reward purposes: they never pay the chapter bonus twice. The 36 new levels pay normal first-clear credits and XP when played.
- Legacy v0.1-v0.3 saves still get the same one-time fair credit and XP back-pay, calculated from the old 8-per-chapter, 72-level map.
- Campaign Master and All-Star Dispatcher are awarded when the new 108-level requirements are met. Existing progress is never taken away.

## Visual polish

- Conveyor belts show moving belt detail instead of static tiles.
- Parcels squash and stretch as they move and are delivered.
- The active route has a soft glow.
- Delivery shows confetti and animated stars on the completion panel.
- Backgrounds have subtle living motion.
- Menus, buttons and screen changes use light bounce and transition motion.
- All motion stays light for phones. No new permissions, services or libraries were added.

## Warehouse screen update

- Removed the factory cutaway illustration from the Warehouse screen.
- The Warehouse screen keeps the clean list of warehouse areas, upgrades, reputation level, XP progress bar, credits, chapter progress and campaign plaque.
- Buying an upgrade now shows the notice `UPGRADE INSTALLED`.
- Warehouse areas and upgrades still cost credits, and campaign puzzles never require them.

## Phone Back button fix

- Android Back no longer closes the app from gameplay or Settings. `quit_on_go_back` is disabled and duplicate back notifications from the same press are ignored.
- From a level: Back closes the top panel first (tutorial, failure explanation, completion panel, pause menu or tile info popup). When no panel is open, Back leaves the level and returns to the screen that opened it: the main menu or level select. From Daily Depot, Back returns to the main menu.
- From Settings: Back closes the confirm or help panel first; otherwise it returns to the main menu.
- From the radio overlay: Back closes the player overlay first.
- The on-screen back arrow in gameplay still opens the pause menu.

## Compatibility and signing

- Android 7.0 (API 24) or newer, ARM64 (`arm64-v8a`) only, portrait.
- Package: `com.parcelyard.game` (unchanged), version `0.4.1`, versionCode `5`.
- Signed with the original Parcel Yard release key (APK Signature Scheme v2). Certificate SHA-256: `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- Permissions: `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` plus the AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. No storage or new permissions.
- No ads, no analytics, no tracking, no accounts, no new third-party runtime dependencies. Internet is used only for optional GitHub update checks/downloads and the optional music pack download.

## Music and audio preservation

- Parcel Yard Radio, the 30-track offline music library, downloader, update check, shuffle, repeat, playlist, mini players, crossfades, master/music/SFX volume and mute controls are unchanged.
- No music is bundled in the APK and no redownload is required for existing installations.

## Tests run for this release

- Level validation: `python3 tools/level_tool.py --check` -> `OK: 108 levels validated, total search nodes 74311`, with all rotation targets, solutions, collision and loop rules checked.
- Core tests: 2,975 checks passed. Covers all 108 levels, exact in-engine validation, reward math, replay limits, duplicate-claim protection, purchases, warehouse areas/upgrades/reputation, v0.4.0-to-v0.4.1 level ID migration with backup and reload, legacy v1/v2/v3 migration, and preservation of credits, achievements, cosmetics and chapter unlocks.
- Headless UI integration tests: 1,657 checks passed at 720x1280 logical viewport and 1,656 checks passed at 720x1599 logical viewport. Covers every screen, all 108 levels loading and solving, level select with 12 tiles per chapter, warehouse without the cutaway, and hardware Back behaviour including popup closing, return to the opening screen and duplicate notification debounce.
- Music tests: 322 checks passed.
- Updater tests: 164 checks passed.
- APK verification: `apksigner verify` passed with the original certificate and v2 scheme; `aapt2` confirmed package `com.parcelyard.game`, version `0.4.1`, versionCode `5`, ARM64 only and the unchanged permission list; `unzip -t` reported no errors.

## Limitations and unverified paths

- No physical Android device or Android emulator was available during this work. Real on-device touch feel, visual animation appearance, audio output, actual hardware Back button behaviour, installing over a real v0.4.0 installation and on-device save migration were not executed. Those paths were checked by headless simulated input, two responsive viewports, code review, tests and APK inspection only.
- Live post-publish checks against the public v0.4.1 GitHub release are described in the final delivery report once executed.
