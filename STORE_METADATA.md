# Parcel Yard - Google Play preparation metadata (v0.4.1)

Internal preparation document for a future Google Play publication. No Google Play Console account, developer profile or store listing was created or changed during v0.4.1.

## Identity

| Field | Value |
| --- | --- |
| Application name | Parcel Yard |
| Package identifier (unchanged) | `com.parcelyard.game` |
| Version name | `0.4.1` |
| Version code | `5` |
| Intended Google Play developer display name | **Bytes2 Ltd** |
| Company attribution in game | "A game by Bytes2 Ltd" |
| Splash / About company name | Bytes2 Ltd (exact spelling) |
| Platform | Android |
| Category | Puzzle / Logic |
| Price model | Free, no ads, no in-app purchases |
| Orientation | Portrait |
| Minimum Android | 7.0 (API 24) |
| Native ABI | ARM64 (`arm64-v8a`) |

The Google Play developer display name is set separately in Google Play Console. Showing Bytes2 Ltd inside the game does not change the publisher identity on Google Play. No claim is made that Bytes2 Ltd owns third-party music or third-party software; music remains under its own CC BY 4.0 / CC0 1.0 licences and third-party notices stay in the app and release notes.

## Short description (80 characters or fewer)

Sort every parcel. Build your warehouse. 108 conveyor logic puzzles.

## Full description (draft)

Parcel Yard is an offline conveyor-belt logic puzzle game for Android. Rotate belts and switch gates, route coloured parcels to matching chutes, and avoid collisions and dead ends.

- 108 hand-built campaign levels across 9 chapters (12 per chapter): Starter Depot, The Busy Warehouse, Night Shift, Sort and Send, Switchyard, Double Dispatch, Precision Depot, Cargo Chaos and Master Dispatcher.
- Locked belts, one-way lanes, automatic sorters, switch gates and multi-parcel puzzles.
- Grow your own warehouse: open six working areas, install seven upgrades and raise warehouse reputation as you play.
- Earn credits from first-time clears, star upgrades, chapter bonuses and achievements. Spend them on practical upgrades and tiered Common, Uncommon, Rare and Prestige cosmetics.
- Offline Daily Depot puzzle with deterministic daily rewards.
- Optional Parcel Yard Radio: 30 licensed lo-fi instrumentals downloaded from a separate public music pack repository, then played offline. Independent master, music and effect volume controls.
- No ads, no tracking, no account registration, no analytics and no unnecessary permissions. Internet access is used only for optional GitHub update checks/downloads and the optional music pack download.
- Progress from earlier versions is migrated automatically with progress, stars, achievements, owned cosmetics, audio and music settings preserved.

A game by Bytes2 Ltd.

## Permissions and privacy summary

- `INTERNET`: optional GitHub app update checks/downloads and optional music pack downloads only.
- `VIBRATE`: haptic feedback.
- `REQUEST_INSTALL_PACKAGES`: hand a verified update APK to Android's own installer; Android still asks the user to confirm.
- No storage, location, camera, microphone, contacts or advertising permissions.
- Progress, settings, music and downloaded updates stay in app-private storage.
- No ads SDK, analytics SDK, account system or third-party tracking.

## Assets and credits

- Application icon and in-game artwork: original Parcel Yard artwork.
- Music: 30 instrumentals by Purrple Cat (21), A. Cooper (5) under CC BY 4.0 and HoliznaCC0 (4) under CC0 1.0. Credits and licence texts appear in Parcel Yard Radio, the music pack and release notes.
- Fonts and engine: Godot 4.8 and its bundled third-party notices remain as shipped.
- No official Bytes2 Ltd logo exists in the project assets; the splash and branding use a typographic wordmark with the exact company name "Bytes2 Ltd".

## Data safety checklist for a future listing

- Collects no user data; no data shared with third parties.
- No account creation.
- Network requests are user-triggered or optional automatic update checks against the public GitHub release API; music pack downloads are user-triggered.
- No ads or in-app purchases.
