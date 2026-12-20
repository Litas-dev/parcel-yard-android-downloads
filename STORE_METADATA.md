# Parcel Yard - Store Metadata (v0.8.0 draft)

Prepared listing copy for a future store release.

- **Game name:** Parcel Yard
- **Developer / publisher display name:** Bytes2 Ltd
- **Package:** `com.parcelyard.game`
- **Version:** 0.8.0 (versionCode 20)
- **Category:** Puzzle
- **Platform:** Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait

> Google Play distribution has separate technical requirements from the direct
> GitHub APK build. See `PLAY_STORE_DISTRIBUTION.md`; no Google Play submission
> is part of v0.8.0. The developer name shown on a store listing is configured
> in the store console and is not changed by the game.

## Branding and attribution

Parcel Yard is a game by **Bytes2 Ltd**. The in-game splash, main menu and
About section show the exact attribution "A game by Bytes2 Ltd" with the
typographic wordmark. No official Bytes2 Ltd corporate logo is claimed or used.
Music remains under its own Creative Commons licences; no claim is made that
Bytes2 Ltd owns third-party music or third-party software.

## Short description (80 characters or fewer)

Sort every parcel. 120 conveyor logic puzzles. Offline radio.

## Full description (draft)

Parcel Yard is an offline conveyor-belt logic puzzle game for Android. Rotate
belts, switch gates and guide coloured parcels to matching chutes without
collisions, loops or dead ends.

- 120 hand-built campaign levels across 10 chapters (12 per chapter): Starter
  Depot, The Busy Sorting Yard, Night Shift, Sort and Send, Switchyard, Double
  Dispatch, Precision Depot, Cargo Chaos, Master Dispatcher and the new
  compact tenth zone, The Rift Terminal (levels 109-120, 8x8 up to 10x10
  boards that fit the screen).
- Locked belts, one-way lanes, automatic sorters, switch gates, real linked
  energy portals and multi-parcel puzzles.
- Compact screen-fit Rift Terminal boards with real linked energy portals,
  gates, sorters, one-way lanes, locked belts and multi-parcel puzzles, plus
  Godot-native portal, gate, conveyor and particle effects. Move counts stay
  stay hidden during play (no move-count cards in the HUD) and are shown on
  the completion card when a map is finished. Startup
  opens with a cinematic animated
  nighttime parcel terminal: layered artwork, parallax drift, blue/amber local
  lighting, dust/sparks/ambient particles, animated conveyor chevrons and a
  glowing loading bar with genuine threaded progress. The official Bytes2 Ltd
  wordmark and Parcel Yard title are rendered by Godot, and installed Parcel
  Yard Radio music starts during the opening before the main menu.
- Optional Daily Depot puzzle with a deterministic generator on 86 maps,
  three medals per Daily (Delivered, Clean Delivery, Sharp Run), milestone
  stamps, a 7-day archive, best-streak tracking and an optional local reminder
  at 09:00 device time that opens Daily Depot directly (off by default, no
  server or tracking).
- 12 fixed Challenges on real campaign levels with extra rules (No Undo, No
  Hints, Perfect Run). Each unlocks when its campaign level is completed and
  pays 10 credits for the first clear.
- Campaign Complete hub after level 120, plus 8 Mastery remixes with Perfect
  Run rules (no undo, reset, hint or preview) and a 25-credit first-clear reward.
- Share results as plain text with puzzle codes from any completion card or the
  Daily Depot hub through the Android share sheet, with clipboard fallback.
  Enter codes to open campaign levels, challenges, dated Daily puzzles and
  Mastery remixes. No accounts and no tracking.
- Bonus goals on every map (No Undo, No Hints, On Target) with a small credit
  reward, plus a Zone Perfect goal for 3 stars on all 12 maps in a zone.
- Hints and previews mark a run as assisted (maximum 2 stars), so 3 stars are
  earned with clean solves.
- Accessibility options: color-blind symbols on parcels and chutes, reduced
  motion (no confetti, drifting background or splash motion) and larger text.
- Earn credits from first clears, star upgrades, chapter bonuses,
  achievements, first challenge clears and first Mastery clears. Unlock 19
  cosmetics across conveyor, parcel, board theme, destination and stamp
  categories, with a live board preview before buying or equipping.
- Separate Skins and Achievements views, readable progress cards and filters
  for all, in-progress and completed achievements.
- Optional Parcel Yard Radio: 60 licensed lo-fi instrumentals (43 CC BY 4.0,
  17 CC0 1.0) downloaded once from a separate public music repository, then
  played offline with a radio-style tuner deck, station presets, TRACKS / SOUND
  / LIBRARY tabs, independent volume controls and background playback while the
  app is open. Music stops when you pause, close the app or swipe the task away.
- Simple mobile Settings with volume, feedback, help, updates, about and saved
  data sections, plus one central Credits & Licences screen readable offline.
- No ads, no in-app purchases, no loot boxes, no energy timers, no accounts, no
  analytics and no tracking. Internet access is used only for optional GitHub
  update checks/downloads and the optional music pack download.
- Saves from earlier versions migrate automatically, preserving progress,
  stars, achievements, owned cosmetics, credits, music and settings. The
  one-time migration is never repeated.

A game by Bytes2 Ltd.

## Permissions and privacy summary (direct GitHub APK build)

- `INTERNET`: optional GitHub app update checks/downloads and optional music
  pack downloads only.
- `VIBRATE`: haptic feedback.
- `REQUEST_INSTALL_PACKAGES`: hand a verified update APK to Android's own
  installer for the direct-download build; Android still asks the user to
  confirm. This permission is not used by a future Google Play build.
- `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: keep Parcel Yard
  Radio playing in the background with a media playback foreground service.
- `POST_NOTIFICATIONS`: shows the ongoing Parcel Yard Radio notification with
  the current track, and the optional once-daily Daily Depot reminder when the
  player turns it on. No promotional notifications are sent.
- `RECEIVE_BOOT_COMPLETED`: reschedules the optional daily reminder after a
  device restart, only if the player enabled it. No data leaves the device.
- No storage, location, camera, microphone, contacts or advertising
  permissions.
- Progress, settings, cosmetics, music and downloaded updates stay in
  app-private storage.
- No ads SDK, analytics SDK, account system or third-party tracking.

## Assets and credits

- Application icon and in-game artwork: original Parcel Yard artwork.
- Music: 60 lofi instrumentals from the Free Music Archive: 43 tracks under
  CC BY 4.0 (Purrple Cat 38, A. Cooper 5) and 17 tracks under CC0 1.0
  (HoliznaCC0). Full attribution, source URLs, licence texts, artwork/sound
  notes and the complete Godot copyright notice appear in the central Credits &
  Licences screen and in the release notes. Music pack v1.1.0.
- Fonts and engine: Barlow under SIL OFL 1.1; Godot 4.8 MIT and bundled
  third-party notices shown in full in Credits & Licences.
- Branding: Parcel Yard, Bytes2 Ltd, cinematic startup opening, main menu and
  About attribution, and dynamic version display.

## Data safety checklist for a future listing

- Collects no user data; no data shared with third parties.
- No account creation.
- Network requests are optional automatic update checks against the public
  GitHub release API (direct build), user-triggered app update downloads and
  user-triggered music pack downloads.
- No ads, in-app purchases or subscriptions.
