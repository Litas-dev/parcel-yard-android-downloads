# Parcel Yard v0.4.0 - 72 Levels, Warehouse, Balanced Rewards and Bytes2 Ltd

Feature update for **Parcel Yard**, the offline conveyor-belt logic puzzle game for Android. This release adds 24 new campaign levels (72 total across 9 chapters), a growing warehouse with reputation and upgrades, a rebalanced one-currency reward economy, a documented save migration and understated Bytes2 Ltd branding. All existing players keep their progress, cosmetics, music and settings.

## Download

**File:** `ParcelYard-v0.4.0-arm64.apk`
**Size:** 70,857,089 bytes (about 70.9 MB)

**SHA-256:**
`d7c2790e28bc99c3316808742c63bc4bf388581c18f5ba3af05fd21ec6612265`

The same checksum is in `SHA256SUMS.txt` and `update-manifest.json`.

**Direct APK:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.0/ParcelYard-v0.4.0-arm64.apk

## UI bug fixes

- **Reward window scrolling:** the Rewards list now uses a shared `DragScrollContainer`. It recognises a vertical drag from anywhere inside the list - cards, titles, descriptions, icons, buttons, gaps, top and bottom - with a 12 px deadzone and a horizontal-motion rejection rule. Mouse drag and native mouse wheel also work. Normal taps still press EQUIP/BUY buttons; a drag swallows its release so the touched button does not activate. Acceptance tests cover all eight requested starting positions plus horizontal drags, small movements and last-reward reachability.
- **One-way conveyor information:** replaced the old narrow toast with the shared responsive `InfoPopup`. Width is clamped between 250 and 520 px with 16 px side padding, word-smart wrapping and an explicit inner text width set before height calculation. Text stays horizontal at both tested portrait viewports.
- **Locked belt information and arrow:** the same shared `InfoPopup` displays locked-belt text horizontally with title, body and an enabled arrow control. Preserving the existing game rule that locked belts cannot rotate, the arrow control confirms the fixed direction, plays deny feedback and never alters puzzle state; switch gates still rotate directly. Repeated open/close cycles, both viewports and popup screen bounds are tested. No font size was reduced.

## Campaign: 72 levels, 9 chapters

- Existing levels 1-48 are preserved unchanged.
- New chapters: **7 Precision Depot** (49-56, single-parcel locked and one-way precision puzzles), **8 Cargo Chaos** (57-64, 2-3 parcels with sorters and switch gates) and **9 Master Dispatcher** (65-72, 2-3 parcels, larger 9x9/10x10 networks, gates, sorters, locked/one-way belts and tight rotation targets).
- Level 72 "Master Dispatcher" is a 10x10, 3-parcel, 15-rotation final puzzle.
- Every one of the 72 levels is solved by both the Python validation tool and the in-engine exact validator/simulation. The Python tool reports `OK: 72 levels validated, total search nodes 31858`; the in-engine validator solved all 72 levels while core tests ran.
- Level select shows 9 chapter tabs, all 72 tiles, completion, stars, locks and overall progress, with drag scrolling.
- Completing all 72 levels unlocks **Campaign Master**, the Prestige **Golden Dispatch Hall** and the **Golden Dispatch Plaque** warehouse decoration.

## Reward economy redesign

- One currency: **credits**. No second currency, no energy and no timed waiting.
- First-time level credits: 10 / 18 / 26 for 1 / 2 / 3 stars. Star upgrades pay only the difference. Plain replays pay 0 credits and 0 XP.
- Chapter completion: 60 credits for chapters 1-3, 80 for 4-6, 100 for 7-9, each paid once.
- First Daily Depot clear per day: 5 credits and 10 XP.
- 15 achievements (10 existing + Warehouse Builder, Warehouse Foreman, Chapter Ace, Campaign Master, All-Star Dispatcher). Achievement credits range 15-210, paid once.
- Cosmetic tiers and prices: Common (defaults, Clean Run and Perfect Delivery direct rewards, Blue Wrap 70, Blue Night Shift 100), Uncommon (Aurora Pulse 150, Sunset Line 160, Gift Wrap 170, Mint Floor 200), Rare (Star Burst 260, Midnight Neon 270, Violet Ribbon 280), Prestige (Golden Dispatch Hall, Campaign Master only - cannot be bought).
- The collection stays at 16 distinct skins; no near-identical clutter was added.
- Warehouse spending: 5 additional areas (80/140/200/260/340 = 1020) and 7 upgrades (60/70/110/100/90/130/170 = 730). Total sinks incl. all 9 buyable cosmetics = 3410.
- Full 3-star campaign with all achievements pays 3417 credits; a completionist with 7 daily clears earns 3452, can own all 16 cosmetics, all areas and all upgrades, and finishes with 42 credits. Simulated normal, skilled, casual and completionist profiles all complete the campaign without purchases or excessive grinding.
- Full audit, old-versus-new comparison and simulation table: [`ECONOMY_AUDIT.md`](ECONOMY_AUDIT.md).

## Warehouse evolution and reputation

- Six areas: Main Sorting Hall (starts open), Conveyor Workshop, Parcel Loading Docks, Storage Area, Dispatch Centre, Advanced Sorting Facility. Each opens with completed-level requirements and credits.
- Seven upgrades: Warm Bay Lighting, High-Speed Belt Rollers, Workshop Sorting Arm, Heavy Dock Ramp, Extra Storage Racks, Route Dispatch Board, Advanced Parcel Scanner.
- The drawn 2D/isometric-style warehouse visibly changes as areas, upgrades, lighting, racks, docks and the campaign plaque appear.
- Reputation XP: 15/20/25 for first 1/2/3-star clears, 5 per star upgrade, 60 per chapter, 25 per achievement, 10 per first daily clear, 15 per area unlock. Ten reputation levels with thresholds 0, 100, 240, 430, 680, 980, 1350, 1780, 2280, 2900.
- Warehouse screen shows level, total XP, progress bar, credits, chapter progress, unlocked areas, upgrades and the campaign plaque. A level-up banner fades in and out when reputation rises.
- Campaign puzzles never depend on warehouse upgrades.

## Save migration and preservation

- Save format version 4. Old saves v1/v2/v3 migrate automatically; the old file is backed up once as `<save>.v3.bak` before v3-to-v4 migration.
- Preserved: every completed level, star rating, best rotation count, achievement, chapter unlock, equipped loadout, daily record, tutorial flag, app-update cache, music preferences, installed music pack info, audio volumes/mutes and settings.
- Every skin owned under the old reward table stays owned permanently (direct mapping in `Rewards.LEGACY_UNLOCKS`), including skins that are now bought with credits.
- One-time fair back-pay: credits and warehouse XP are granted from old level, chapter and achievement progress. Completed chapters are marked claimed and never pay twice; restarting never duplicates migration credit or XP.
- Migration tests use a v0.3.0-format save fixture and reload it twice; a physical v0.3.0-to-v0.4.0 device upgrade was not possible without an Android device.

## Achievements and replayability

- 15 achievements, including the requested Perfect Delivery, Efficient Operator (now requires at or below target rotations with no undo/reset), Clean Run, Master Dispatcher, Multi-Package Expert, Warehouse Builder and Campaign Master, plus Warehouse Foreman, Chapter Ace, All-Star Dispatcher, Daily Regular, Daily Devotee, Half Yard, Star Collector and Yard Master.
- Daily Depot stays deterministic and offline with its own first-clear reward and daily achievements.
- Small credit/XP rewards appear as a discreet line on the completion panel; chapter and achievement unlocks keep their own emphasis. No large animation plays for every small reward.

## Bytes2 Ltd branding

- Startup splash shows the PARCEL YARD wordmark, "A GAME BY" and "Bytes2 Ltd" on a charcoal panel, with 0.25 s fade-in, 1.0 s hold and 0.25 s fade-out (1.5 s total). It ignores pointer input, is mounted once per app launch and is not shown again on scene changes. The main menu is built immediately underneath; no artificial loading delay was added.
- Main menu attribution: **"A game by Bytes2 Ltd"**.
- Settings **About** section: Game: Parcel Yard; Company: Bytes2 Ltd; Version: read dynamically from application version information (shows v0.4.0 in this build); Platform: Android. Credits and existing music/third-party acknowledgements are preserved.
- Intended Google Play developer display name: **Bytes2 Ltd**. This is configured separately in Google Play Console; the game did not create or modify any Play developer account or store listing. No claim is made that Bytes2 Ltd owns third-party music or software. See [`STORE_METADATA.md`](STORE_METADATA.md).

## Music and audio preservation

- Parcel Yard Radio, the 30-track offline music library, downloader, update check, shuffle, repeat, playlist, mini players, crossfades, master/music/SFX volume and mute controls are unchanged.
- No music is bundled in the APK and no redownload is required for existing installations.
- New warehouse/navigation/achievement sounds use the existing SFX bus and respect SFX volume/mute. The single persistent music player continues across menus, warehouse and gameplay.

## Compatibility and signing

- Android 7.0 (API 24) or newer, ARM64 (`arm64-v8a`) only, portrait.
- Package: `com.parcelyard.game` (unchanged), version `0.4.0`, versionCode `4`.
- Signed with the original Parcel Yard release key (APK Signature Scheme v2). Certificate SHA-256: `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- Permissions: `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` plus the AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. No storage or new permissions.
- No ads, no analytics, no tracking, no accounts, no new third-party runtime dependencies. Internet is used only for optional GitHub update checks/downloads and the optional music pack download.

## Tests run for this release

- Level validation: `python3 tools/level_tool.py --check` -> `OK: 72 levels validated, total search nodes 31858`, with all rotation targets, solutions, collision and loop rules checked.
- Core tests: 2,099 checks passed. Covers all 72 levels, exact in-engine validation, reward math, replay limits, duplicate-claim protection, purchases, warehouse areas/upgrades/reputation, four player profile simulations, v0.3.0-format save migration with backup and reload, and v1/v2 migration.
- Headless UI integration tests: 1,288 checks passed at each of two portrait viewports (720x1280 and 720x1599 logical). Covers every screen, all 72 levels loading and solving, reward scrolling from all eight starting positions plus button tap/drag behaviour, shared popup width/wrapping/arrow/reopen tests, splash timing and once-only behaviour, dynamic About version, warehouse unlock/upgrade/level-up effect and layout bounds.
- Music tests: 322 checks passed.
- Updater tests: 164 checks passed.
- APK verification: `apksigner verify` passed with the original certificate and v2 scheme; `aapt2` confirmed package `com.parcelyard.game`, version `0.4.0`, versionCode `4`, ARM64 only and the unchanged permission list; `unzip -t` reported no errors.

## Limitations and unverified paths

- No physical Android device or Android emulator was available during this work. Real on-device touch scrolling, real rendering/animation appearance, audio output, audio-focus callbacks, background/foreground behaviour, installing over a real v0.3.0 installation, and actual on-device save migration were not executed. Those paths were checked by headless simulated input, two responsive viewports, code review, tests and APK inspection only.
- Live post-publish checks against the public v0.4.0 GitHub release are described in the final delivery report once executed.
