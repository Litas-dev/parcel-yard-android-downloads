# Parcel Yard v0.5.3 - Release Notes

**Status:** signed release (versionCode 10, versionName 0.5.3). This release
contains all fixes from the v0.5.2 work: the complete mobile UX/UI redesign,
the taller large-map board and the large-map delivery lag fix. All automated
tests pass, including the performance suite (14/14 checks). The redesigned UI
was visually reviewed in exported web builds at all five phone viewports.
Android-device-only visual, touch, audio, performance, PackageInstaller and
install-over-save checks are **Not verified** because no Android device,
emulator or ADB was available.

## Highlights - complete mobile UX and UI redesign

**Big text. Big buttons. Simple words. Clear screens. Less clutter. Easy
navigation.**

The game renders at 720 logical px wide for a 360 dp phone (2 logical px = 1 dp).
Every screen now uses a doubled mobile scale: minimum text 32 logical (16 sp),
body 36 (18 sp), buttons 38-44 (19-22 sp), section headings 44 (22 sp), screen
titles 64 (32 sp). Touch targets are at least 96 logical (48 dp); main buttons
are 112-128 logical (56-64 dp); sliders and switches are 96 logical high.

- **Main menu:** large logo/wordmark, compact SHIFT PROGRESS card (delivered
  count, percent, stars, chapters, credits), settings icon, and only four
  actions: CONTINUE (shown only with saved progress), CAMPAIGN, DAILY DEPOT and
  EXTRAS. The Radio mini player is no longer on the menu. Bytes2 Ltd branding
  and the v0.5.1 startup sequence are preserved.
- **Extras:** one secondary screen for Parcel Yard Radio (with compact mini
  player), Skins, Achievements and CREDITS & LICENCES.
- **Daily Depot:** dedicated hub screen with today's date, READY/COMPLETED and
  COLLECTED status, stars, best score, reward, streak and one large play
  button. Daily puzzle generation, date handling, records and rewards are
  unchanged.
- **Campaign:** two-step flow. Zone list shows large icon badge, zone code/name,
  "8 / 12 completed" progress, lock state and large 196-logical touch cards
  (with Rift Terminal artwork on zone 10). Zone detail shows a 3-column grid of
  232-logical level tiles with 96 px numbers, stars, target, NEXT badge and
  clear lock state. Back returns levels -> zones -> menu.
- **Gameplay HUD:** fixed compact 2x HUD with level title, objective, target,
  rotations/move limit/best cards, large Undo/Reset/Hint/Preview controls and a
  large RUN DELIVERY primary action. Large maps keep the camera drag/pinch/zoom,
  FIT MAP and RESET VIEW controls. Full objective text is shown (up to 4 lines)
  with no HUD/board overlap. Large-map boards fill all space below the fixed HUD,
  so tall phones show about 11 rows at normal zoom instead of about 7 and
  panning up/down reveals more of the map.
- **Large-map delivery performance:** RUN DELIVERY on Rift maps (levels 109-120)
  no longer lags. One chained tween runs the whole delivery with linear fast
  steps (no stop at every cell), idle boards redraw at 30 fps, the board caches
  arrow geometry, label widths and Rift rim style, zoomed-out views use a
  level-of-detail tile pass, the Rift backdrop draws far fewer primitives,
  panning rebuilds styles only on zoom, the Rift shader avoids `pow()`, and
  rapid step sounds are throttled.
- **Pause:** clean card with Resume, Restart, Settings and Main Menu; Restart
  and Main Menu ask for confirmation; Android Back closes confirm first, then
  pause. Settings opens as an overlay while gameplay/pause state stays intact.
- **Completion:** big card with Level Complete badge, title, stars, summary
  values, reward/achievement lines, NEXT LEVEL primary, REPLAY/LEVELS row and
  full-width MAIN MENU. Daily completion uses BACK TO MENU. Completion sounds,
  confetti, scoring and rewards are unchanged, with one completion sound.
- **Settings:** single scrolling screen with AUDIO (Master/Music/Sound effects
  sliders with 96-high touch areas and mute buttons, Sound effects switch),
  GAMEPLAY (How to play, Replay basic tutorial), CONTROLS & ACCESSIBILITY
  (Haptics), APP (Updates card, Reset progress with confirmation, collapsible
  Privacy & technical info) and ABOUT & CREDITS (version, save format, Bytes2
  Ltd, one CREDITS & LICENCES button). Saved settings keys are unchanged.
- **Credits & Licences:** one central screen reachable from Extras, Settings and
  Radio. Collapsible, lazily built sections: MUSIC (all 30 tracks with title,
  artist, album, licence, source URL, licence URL and modification note, plus
  CC BY 4.0 / CC0 1.0 counts and Free Music Archive source), ARTWORK & GRAPHICS,
  SOUND EFFECTS, FONTS (Barlow OFL 1.1 with full licence text), OPEN-SOURCE
  SOFTWARE (Godot 4.8 MIT plus the full 100,339-byte Godot COPYRIGHT.txt in a
  read-only text view) and OTHER THIRD-PARTY ASSETS. Everything is readable
  offline; no external site is required. Duplicated licence paragraphs were
  removed from Radio and Settings.
- **Parcel Yard Radio:** 2x player (240 cover, 112 play, 96 previous/next,
  shuffle/repeat), two-line volume rows, large download panel, 112-high
  playlist rows, clear selected/download/offline state, friendly messages and
  one CREDITS & LICENCES button. Offline music, download, installed pack and
  playback logic are unchanged.
- **Skins & Achievements:** large tabs, live board preview, vertical skin cards
  with 160 thumbnails, name, tier, state, price, PREVIEW/BUY/EQUIP actions and
  visible credits; achievement cards with 128 badge, title, short description,
  progress, reward and locked/completed state.
- **Popups and tutorials:** TutorialPanel (large icon, one instruction at a
  time, BACK/NEXT/SKIP, Android Back steps back), FailurePanel, InfoPopup
  (large readable mechanic info for locked belts, one-way lanes, sorters,
  portals) and radio mini player all use the mobile scale and fit phone screens.
- **Update and download overlays:** scrollable update content with fixed bottom
  actions, large progress percentage/bar, friendly messages for checking,
  downloading, verifying, ready to install, permission needed, Android
  installer, cancelled, failed and manual GitHub fallback. The updater,
  checksum/package/signature verification and PackageInstaller handoff are
  unchanged; raw exceptions are not shown.

## Preserved features and data

All 120 levels across 10 zones, Rift Terminal 40x24 maps and camera controls,
portals, sorters, gates, switches, locked/one-way belts, stars, credits and
economy, cosmetics, achievements, Daily Depot and streaks, Radio and installed
music, licences/attribution, settings, haptics, tutorials, Bytes2 Ltd branding,
v0.5.1 startup splash/animations/music, Android updater and save data are
preserved. `SaveManager.SAVE_VERSION` remains 7; there is no new save migration,
refund or credit change. The only save-manager addition is additive
`daily_streak()`.

## Automated verification (v0.5.3)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid, 81,014 search nodes |
| Core tests (`tests/test_core.gd`) | PASSED - 3,568 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 601 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 601 checks |
| UX tests (`tests/test_ux.tscn`, new) | PASSED - 476 checks |
| Music/startup tests (`tests/test_music.tscn`) | PASSED - 373 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 194 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 14 checks; Rift frame avg 7.7 ms vs 25 ms threshold on this VM |

The new UX suite covers new screens, Extras -> Radio/Skins/Achievements/Credits
navigation, the central credits content (all 30 tracks, URLs, licences, OFL and
full Godot notice), settings sliders/mute/toggles/persistence, friendly update
messages, pause/settings/back/Android Back state preservation, completion
actions, Daily Depot hub and streak, gameplay regression, v0.5.1 save fixture
preservation with no repeated refunds, typography/touch minimums, and layout of
every redesigned screen at 360x800, 390x844, 412x915, 720x1280 and 720x1599.

## Visual review and screen sizes

New UI screenshots were captured in the exported QA web build at all five
required viewports (360x800, 390x844, 412x915, 720x1280, 720x1599) for all 15
screens during the v0.5.2 redesign; the v0.5.3 changes are board drawing and
animation performance only, so those layouts are unchanged. Old v0.5.1
screenshots were captured at 390x844 for comparison.

Issues found during visual review and fixed before release: update overlay
content overflow and clipped bottom note, Rewards header overflow, long Rift
objective truncation, completion 3-button row clipping, pause radio clutter,
main-menu progress overflow at 720x1280, and board width ratio at 720x1280.

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device visual quality, touch accuracy, safe areas, audio
  output, frame rate, native splash transition, PackageInstaller permission and
  install flows, and installing v0.5.3 over v0.5.2 or v0.5.1 while keeping saves
  were not run on hardware.
- **Performance frame-time check:** the headless Rift frame average now measures
  7.7 ms against the 25 ms threshold on this shared VM. Real-device frame rate
  during large-map delivery is still **Not verified**; re-check on hardware.
- **Credits:** all attributions were carried over from the existing playlist
  data and licence files; no missing authors or licences were invented. The
  Godot copyright file is shown in full offline.
- **Old v0.5.1 did not have a central Credits & Licences screen**; the old
  comparison image shows the Radio licence paragraph that was replaced.

## Release metadata

- versionName: `0.5.3`, versionCode: `10` (v0.5.2 was 9, v0.5.1 was 8)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.5.3-arm64.apk`
- Size: 72,142,962 bytes (~68.80 MiB)
- SHA-256: `08b448d5ca581fc8e56d98d1ee563e3d42197775eae68837828bf6c1cd63a975`
- Signing certificate SHA-256:
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`
  (same original release certificate as v0.5.2 and v0.5.1; APK Signature Scheme
  v2 valid, zip integrity clean)
- Package identifier, permissions (INTERNET, VIBRATE,
  REQUEST_INSTALL_PACKAGES), release signing key, Radio pack/licensing/
  attribution, campaign levels, gameplay systems and renderer
  (`gl_compatibility`) are unchanged.
