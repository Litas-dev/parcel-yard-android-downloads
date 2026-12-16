# Parcel Yard v0.3.0 - Parcel Yard Radio

Feature update for **Parcel Yard**, the offline conveyor-belt logic puzzle game for Android. This release adds **Parcel Yard Radio**: 30 licensed lo-fi instrumentals in a separate public music pack, a full-screen radio and player, independent Master / Music / SFX volume controls and new navigation and achievement sounds. All existing levels, progress, achievements, settings and GitHub app updates are preserved.

## Download

**File:** `ParcelYard-v0.3.0-arm64.apk`
**Size:** 70,788,147 bytes (about 70.8 MB)

**SHA-256:**
`d19cc50f6f9d6b0f95ba76c73f994ee32275a80a44194ca512c80bdb90d76f62`

The same checksum is in `SHA256SUMS.txt` and `update-manifest.json`.

## Parcel Yard Radio

- **Separate public music pack repository:** `Litas-dev/parcel-yard-music`, release `music-v1.0.0`. The APK stays small; the music pack can be updated on its own.
- **Pack:** 30 instrumental tracks (21 Purrple Cat, 5 A. Cooper, 4 HoliznaCC0) from the Free Music Archive. 26 tracks are CC BY 4.0 and 4 tracks are CC0 1.0. No NC or ND tracks. Full credits, attribution, licence texts and per-track SHA-256 values ship in the archive and appear in the app.
- **Pack archive:** `ParcelYard-Music-v1.0.0.zip`, 74,458,408 bytes (about 71 MB), ZIP SHA-256 `5fed3d743e32aa85e8a75aeb026d69e900df5f0cfa4e425596681a8fda6e3233`.
- **Official public URL:** https://github.com/Litas-dev/parcel-yard-music/releases/download/music-v1.0.0/ParcelYard-Music-v1.0.0.zip
- **Radio screen:** open from **RADIO** on the main menu or from the gameplay pause menu. The first open shows **"Your warehouse radio is ready."** with 30 tracks, total download size, download button, licence summary, credits and all 30 playlist entries.
- **Download and update:** checks the public GitHub music release, shows download amount, percentage, progress bar and retry, checks free storage, downloads to app-private storage, verifies SHA-256 and release manifest and `SHA256SUMS.txt`, validates every archive entry, rejects unexpected or missing files and swaps the new library in atomically. The previous working library stays intact on any failure. A newer pack is offered as an update; an installed pack is never downloaded again.
- **Offline playback:** after one download, all 30 tracks play with no network connection. No external storage permission is requested or needed.
- **One persistent player:** play, pause, resume, next, previous, sequential playback, shuffle, repeat all, repeat one and repeat off. Playlist selection, track title, artist, album, cover art, duration and progress are shown. Tracks crossfade smoothly. The player survives screen changes and continues on menus, level select, gameplay and settings without restarting.
- **Preferences:** last track, shuffle, repeat mode, started state and resume-on-launch are saved. Music never autoplays before the user has started it. A user pause stays paused on the next launch.
- **Mini player:** compact radio control on the main menu and in the gameplay pause menu, with play/pause and a RADIO button. Opening Radio from a paused level keeps the level paused underneath.
- **Original cover art:** created for Parcel Yard (CC0 1.0).

## Audio controls and sound effects

- **Master, Background Music and SFX controls** in Settings and in Parcel Yard Radio.
- Each control has a 0-100 slider, a visible percentage, a mute button, immediate response and automatic saving. 0% or mute is true silence on that bus.
- Music and SFX are independent. Master controls both through the Godot bus layout Master <- Music, Master <- SFX. Defaults: Master 100%, Music 65%, SFX 80%.
- Existing sounds are kept. New subtle navigation and achievement sounds use the SFX bus and respect SFX volume and mute.

## Android audio behaviour

- Background and foreground handling pauses music when the app goes to the background and resumes only if it was playing.
- Android audio focus is requested while music plays. Transient focus loss (for example a call or another audio app) pauses and resumes; permanent focus loss pauses. Focus is released on pause and exit.
- Exiting the app stops playback and does not leave unexpected playback behind.
- Native code adds audio focus methods and a storage-space method. No storage permissions are added.

## Compatibility and signing

- Android 7.0 (API 24) or newer, ARM64 devices (`arm64-v8a`) only, portrait orientation.
- Package: `com.parcelyard.game` (unchanged), version `0.3.0`, versionCode `3`.
- Signed with the original Parcel Yard release key (APK Signature Scheme v2, certificate SHA-256 `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`).
- Permissions: `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus the AndroidX signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`). No storage permissions.
- Installs over v0.2.0 as an in-place update with the same package and key. The save file moves from v2 to v3 automatically; levels, stars, best rotations, chapter unlocks, achievements, daily records, sound and haptics, app-update cache and all existing preferences are kept. Settings reset does not erase audio or music preferences.

## Tests run for this release

- Automated music tests (322 checks): release and manifest validation, SHA-256 and archive checks, unexpected/missing/tampered file rejection, atomic install and rollback, download progress, interruption and retry, storage limits, offline and update flows, all 30 tracks, next/previous, playlist selection, shuffle, repeat modes, pause/resume, crossfade, volume and mute controls, persistence, single-player restart, background and audio-focus handling.
- Live music integration check (58 checks): real public GitHub API check, real 74 MB download with progress, SHA-256 and archive validation, 30 extracted tracks, licence and artist metadata, offline check, up-to-date check, playback of all 30 tracks, crossfade, pause/resume, next/previous, shuffle/repeat, offline playback, controls and preference persistence after restart.
- Core tests (1,377 checks): all 48 levels, v1/v2 to v3 save migration, existing progress and achievement data, and new audio/music save fields.
- Headless UI integration tests (879 checks on each of two viewport sizes): all existing flows plus Radio first-open state, download states, installed/update state, playlist and player buttons, mini players, gameplay pause menu, settings audio controls, layout bounds and pack update keeping preferences.
- APK verification: `apksigner verify` passed with the original release certificate; `aapt2` confirmed package `com.parcelyard.game`, version `0.3.0`, versionCode `3`, ARM64 only and permissions; `unzip -t` passed; compiled Java plugin contains the audio focus and storage methods.

## Limitations

- No physical Android device or Android emulator was available during this work. Installation on a device, on-device audio output, real call/audio-focus callbacks, background/foreground behaviour and the on-device v0.2.0 to v0.3.0 upgrade were not executed. Those paths were verified by code review, headless tests and APK/plugin inspection only.

## Still private and offline-first

- No ads, no analytics, no tracking, no accounts, no third-party services.
- Internet permission is used only for official GitHub app update checks/downloads and the optional music pack download. Music playback works offline after one download.
