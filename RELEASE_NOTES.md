# Parcel Yard v0.4.2 - Mobile Redesign, Warehouse Removal and Updater Repair

Feature and reliability update for **Parcel Yard**, the offline conveyor-belt
logic puzzle game for Android by **Bytes2 Ltd**. This release makes the game
feel finished on a phone: larger and clearer interface, reliable scrolling,
a bigger board, better skins and achievements, simpler Settings, a redesigned
mobile Radio, corrected completion sound, complete removal of the abandoned
warehouse-management system with fair save migration, and a modern Android
installer flow for app updates.

All existing players keep their progress, stars, credits, achievements, owned
cosmetics, music and settings.

## Download

**File:** `ParcelYard-v0.4.2-arm64.apk`

**Release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.4.2

**Direct APK:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.4.2/ParcelYard-v0.4.2-arm64.apk

**Size:** 70,892,416 bytes (about 67.6 MiB).

**SHA-256:** `53a600b86377e9766ddf77b7c44acf238236433c473fa073d84b1e2c8b4cb0e8`

The same size and digest are listed in `update-manifest.json` and
`SHA256SUMS.txt` attached to this release.

## Removed: warehouse management

- The Warehouse screen, navigation button, cutaway illustration, areas,
  upgrades, reputation/XP, campaign plaque, management descriptions and all
  warehouse-management navigation are gone.
- Warehouse Builder and Warehouse Foreman are removed. They are replaced by
  puzzle-focused achievements: **Route Architect** (complete 10 sorter levels)
  and **Sorter Specialist** (3 stars on 12 sorter levels). No achievement is
  unlocked unless its real puzzle condition was met.
- Cosmetic names are puzzle-oriented: **Carbon Grid** and **Golden Circuit**.
  Old ids map safely (`warehouse` -> `carbon_grid`, `gold_hall` ->
  `golden_circuit`); owners keep them.
- No warehouse management wording remains in player-facing screens, store
  metadata or level display text. The level formerly titled "The Busy
  Warehouse" is now "The Busy Sorting Yard".

## Save migration (format v5 -> v6)

- The old save is copied once as `<save>.v5.bak` before migration writes.
- Preserved: completed levels, stars, best rotations, achievements, chapter
  unlocks, Daily Depot records, owned and equipped cosmetics, credits, lifetime
  credits/spending, settings, audio and mute settings, haptics, music
  preferences, installed music pack information, update cache and tutorials.
- Old warehouse area and upgrade purchases are refunded once at their exact
  v0.4.1 prices from tables in `SaveManager`. Unknown records are kept in the
  legacy migration record instead of inventing a refund.
- The migration marker prevents a second refund or repeated migration on later
  launches. Resetting progress keeps the marker.
- Tested with a real v0.4.1 save fixture (48 levels, old warehouse achievements
  and purchases): backup, preservation, **560-credit** refund and idempotence
  across three reopens pass. Legacy v0.1-v0.3 migration remains covered.

## Reward economy rebalance

- One currency remains: credits. No second currency, energy timers, loot boxes
  or paid items.
- Star rewards are now **6 / 10 / 14** credits for 1 / 2 / 3 stars, with delta
  payment on star upgrades. Chapter bonuses are **30 / 40 / 50** by chapter
  range; Daily Depot pays 5 credits. Achievement rewards total **635** across
  15 achievements.
- 16 cosmetics in 4 categories: 7 free/default (4 defaults plus Emerald Belts,
  Gold Burst and Golden Circuit from achievements), and 9 purchasable costing
  **2160** credits in total: Blue Wrap 100, Blue Night Shift 140, Sunset Line
  180, Aurora Pulse 240, Mint Floor 240, Gift Wrap 260, Midnight Neon 300, Star
  Burst 340, Violet Ribbon 360.
- Prestige items are achievement-only and cannot be bought.
- New-save pacing simulation owned cosmetics after 5 / 10 / 24 / 48 / 72
  levels:
  - Casual: 4 / 4 / 5 / 6 / 8
  - Normal: 4 / 5 / 6 / 6 / 9
  - Skilled: 5 / 5 / 7 / 8 / 11
  - Completionist: 5 / 6 / 7 / 8 / 11
- Skilled players earned 2472 credits and completionists 2542 in the
  simulation; a completionist can obtain the full collection. Migrated players
  keep their existing credits and cosmetics.

## Rewards and Achievements redesign

- Separate **SKINS** and **ACHIEVEMENTS** tabs with large cards.
- Large live preview board rendered with the real game graphics shows how the
  selected conveyor, parcel, destination or board theme looks. Preview never
  changes the equipped loadout until **EQUIP** is pressed.
- Cards show name, category, rarity tier, unlock requirement or price, and
  owned/equipped status with clear **BUY**, **EQUIP**, **EQUIPPED**,
  **PREVIEW** and **LOCKED** actions. Remaining credits are always visible.
- Achievement cards show a 66 dp icon badge, 20 sp title, 15 sp description,
  progress bar, "PROGRESS x / y", reward information and unlocked/locked
  state. Filters: **ALL**, **IN PROGRESS**, **COMPLETED**.

## Settings redesign

- Fixed header with shared drag-scrolling content.
- Sections: **AUDIO** (Master, Music, SFX volume and mute), **FEEDBACK**
  (sound effects, haptic feedback), **HELP** (How to Play, Replay Basic
  Tutorial), **UPDATES** (installed version, latest version, last check,
  status, check and update buttons), **ABOUT** (Parcel Yard, A game by Bytes2
  Ltd, dynamic version, save format, credits), **MORE INFO** (collapsible
  privacy/update/radio/technical details), **SAVED DATA** (reset with
  confirmation).
- Vertical dragging now scrolls from labels, cards, buttons and sliders alike;
  horizontal dragging on a volume slider adjusts volume; vertical dragging on a
  slider scrolls the page without leaving the slider changed; dragging from a
  button does not trigger it; short taps still work; mouse wheel still works.
- About no longer claims release notes are bundled in the app.

## Board and mobile controls

- Gameplay side margins are reduced so the board uses about 92-96% of the safe
  screen width on phones (14 logical-pixel side margins at 720 width).
- Grid cells stay square and scale dynamically for every grid size (4x4 up to
  10x10) using available width and height. Touch hitboxes use the same computed
  cell geometry.
- BoardView supports preview loadouts for the Rewards preview without touching
  the real save.

## Parcel Yard Radio redesign

- Mobile-first layout: fixed top bar with Back and PARCEL YARD RADIO title,
  large 190 dp artwork, 21 sp track title, 17 sp artist, 68 dp play button,
  56 dp previous/next, 54 dp shuffle/repeat, three volume rows with 48+ dp
  touch targets, 72 dp playlist rows with active highlight and accessible
  credits.
- Shared drag scrolling works over artwork, track rows, text, buttons, panels
  and sliders. A short tap selects a track; dragging from a row scrolls
  without accidentally starting it.
- First open shows the exact message **"Parcel Yard Radio is ready."** with a
  **DOWNLOAD 30 TRACKS** action, track count, 71.0 MB download size, about
  160 MB free storage requirement and offline explanation.
- Starting a download opens a persistent full-screen interface in the app
  shell showing progress %, downloaded MB / total MB, verification status and
  installation status. It blocks accidental navigation/Back while active and
  keeps running even if the Radio screen is closed. If the app is interrupted,
  retry is offered and the existing verified library stays untouched.
- Completion shows **"Your music library is ready."**, installed track count
  and **OPEN RADIO**. No redownload is required.
- The 30-track music pack, atomic install, SHA-256/archive checks, offline
  playback and all CC BY 4.0 / CC0 1.0 credits are preserved. Music download
  requests use the dynamic app version in their User-Agent; scraped
  `license_statement` fields were cleaned without changing licences or
  attribution.

## Completion audio fix

- Root cause: completion audio could be triggered from more than one place
  around the delivery result (completion flow plus star/achievement chimes in
  the completion panel), causing doubled or overlapping sounds in v0.4.1.
- Fix: `GameplayScreen` guards exactly one completion sound per unique
  delivery (`_completion_sound_played`, reset for a new run), star animations
  are silent, and multiple achievement unlocks play one grouped discreet chime
  after the completion sound. Opening/closing the panel, Next Level, replay,
  returning to menu and background/foreground do not replay it.
- Automated tests verify event counts for 1, 2 and 3-star deliveries and the
  panel/Next/replay/background paths; real speaker output was not device-tested.

## Main menu and tutorial fixes

- Chapter completion now uses `SaveManager.LEVELS_PER_CHAPTER` (12) instead of
  the old hardcoded 8. Tests cover 7, 8 and 11 completed levels as incomplete
  and 12 as complete for all 9 chapters.
- Tutorial icon selection no longer checks a duplicate gate condition twice.
  Priority: multi-parcel/multi-chute -> package, sorter -> grid, gate -> target,
  one-way -> chevron, locked belt -> reset, basic -> hint.
- The 108-level campaign, 9 chapters, all level layouts and solutions, Daily
  Depot and puzzle rules are unchanged. The exact level validator passes.

## Application updater repair

- The download/checksum flow was kept; the Android installation handoff was
  rebuilt on Android's `PackageInstaller` session API instead of the legacy
  FileProvider/`ACTION_VIEW` handoff.
- The app verifies the downloaded APK's SHA-256, package name, version code,
  version name and signing certificate before staging it in app-controlled
  storage. Already downloaded verified APKs are reused, not downloaded again.
- Android 8+ install permission is checked with
  `canRequestPackageInstalls()`. If missing, the overlay explains the
  requirement, offers **OPEN ANDROID SETTINGS**, and resumes automatically when
  the user returns. It never loops the settings screen by itself.
- New full-screen **PARCEL YARD UPDATE** overlay shows installed version, new
  version, download size, progress bar, percentage, MB, verification status and
  installation status. It blocks background navigation and asks for
  confirmation before cancelling a download. Android Back is handled.
- The system installer opens automatically after verification; the user still
  confirms the install in Android. Results show **"Parcel Yard updated
  successfully."** or explain cancellation with **TRY AGAIN** and keep the old
  version.
- Errors distinguish download, checksum, APK validation, install permission,
  installer launch, signature mismatch, cancellation and Android installation
  failure. The manual GitHub release link is only a fallback button, not the
  normal update path.

## Compatibility and signing

- Android 7.0 (API 24) or newer, ARM64 (`arm64-v8a`) only, portrait.
- Package: `com.parcelyard.game` (unchanged), version `0.4.2`, versionCode `6`.
- Signed with the original Parcel Yard release key. Certificate SHA-256:
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`.
- Permissions: `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` plus the
  AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. No
  storage or new permissions.
- No ads, no analytics, no tracking, no accounts, no new third-party runtime
  dependencies.
- Future Google Play distribution requires a separate AAB build without the
  self-update installer and without `REQUEST_INSTALL_PACKAGES`; see
  `PLAY_STORE_DISTRIBUTION.md`. No Play submission is made in v0.4.2.

## Tests and verification

- Level solver: `python3 tools/level_tool.py --check` validates 108 of 108
  levels (layout and stored solutions unchanged).
- Automated suites passed: core tests **3142 checks** (economy, pacing
  profiles, v0.4.1 real-fixture migration and legacy migrations); headless UI
  tests **341 checks** at 720x1280 and **341 checks** at 720x1599 (tall
  viewport); music tests **322 checks** (30-track pack, atomic
  verify/install, playback); updater tests **194 checks** (release check,
  download, checksum, identity/signature, permission, pending action, cancel,
  reuse, failure paths); level solver **108 of 108** levels valid.
- APK checks passed: `apksigner verify` verifies APK Signature Scheme v2 with
  certificate SHA-256 `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`
  (identical to v0.4.1); `aapt2 dump badging` reports `com.parcelyard.game`,
  versionCode `6`, versionName `0.4.2`, targetSdk 36, `arm64-v8a` only, and
  permissions `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES`;
  `unzip -t` reports no errors.
- Live public download, checksum, update-manifest and music-pack checks are run
  after publishing; results are recorded in the release delivery report.

## Device-test checklist and honest limitations

**No physical Android device, Android emulator or ADB was available during
this work.** The following on-device checks therefore remain unverified:

- [ ] Install v0.4.1, then install v0.4.2 over it with the same signing key;
      confirm progress, credits, cosmetics, settings and tutorials survive.
- [ ] Verify the v5 -> v6 save backup file exists and migration does not refund
      twice after several app restarts.
- [ ] Check completion sound output for 1-star, 2-star, 3-star, achievement and
      multi-achievement deliveries; open/close panel, Next Level, replay and
      background/foreground; confirm no doubled sound.
- [ ] Check board size and touch alignment at 360x800, 390x844, 412x915,
      720x1280 and 720x1599, and on a real phone.
- [ ] Scroll Settings from text, cards, buttons and volume sliders; drag
      sliders horizontally; confirm vertical drag on a slider scrolls instead
      of changing volume.
- [ ] Scroll Radio over artwork, rows, text, buttons and download panel; tap a
      track row and drag a row without starting playback.
- [ ] Start the music download, leave Radio, background/foreground the app,
      interrupt network, retry, and confirm "Your music library is ready." and
      offline playback.
- [ ] From v0.4.1 or v0.4.2, run Check for Updates -> Update, confirm download
      progress, verification, Android install permission explanation and
      settings return, PackageInstaller prompt, success, cancel and retry
      results, and inspect `adb logcat` for the installer handoff.
- [ ] Review visual appearance of Main menu, Gameplay, Level select, Settings,
      Radio, download overlay, update overlay, Rewards, Achievements, popups,
      About and Splash on a real phone.
