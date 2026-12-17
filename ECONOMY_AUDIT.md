# Parcel Yard v0.4.0 - Reward Economy Audit and Redesign

Internal design and balance report. Values match `src/core/economy.gd`, `src/core/rewards.gd`, `src/core/warehouse.gd` and `src/core/save_manager.gd`.

> **v0.4.1 update:** The campaign now has 108 levels (12 per chapter). The rules, prices, thresholds and v0.3.0 migration below are unchanged. With 108 levels, a full 3-star campaign with all 15 achievements pays 2808 (levels) + 720 (chapters) + 825 (achievements) = 4353 credits, or 4388 with 7 daily first clears, against unchanged sinks of 3410 credits. Campaign XP becomes 2700 (levels) + 540 (chapters) + 375 (achievements) + 75 (five paid area unlocks) = 3690, so finishing the campaign reaches reputation level 10 (2900 XP). Campaign Master and All-Star Dispatcher now require all 108 levels. The v0.4.0 four-profile simulation below was calculated for the old 72-level campaign and is kept as the v0.4.0 baseline. Old saves keep their progress and paid rewards; the 36 new levels pay normal first-clear rewards.

## 1. Audit of the v0.3.0 economy

The v0.3.0 build had no currency. Cosmetics were unlocked directly by 10 achievements:

| v0.3.0 achievement | Skins unlocked | Approximate effort |
| --- | --- | --- |
| Clean Run | Emerald Belts | First hint-free delivery (level 1-2) |
| Perfect Delivery | Gold Burst | First 3-star level |
| Efficient Operator | Sunset Line | First at-target, no-undo solve |
| Master Dispatcher | Midnight Neon, Mint Floor | Complete any one chapter (8 levels) |
| Multi-Package Expert | Blue Wrap | Complete first multi-parcel level (41) |
| Perfectionist / Star Collector | Gift Wrap | 24 three-star levels |
| Half Yard | Violet Ribbon, Star Burst | Complete 24 levels |
| Daily Regular | Blue Night Shift | One Daily Depot puzzle |
| Daily Devotee | Aurora Pulse | Seven Daily Depot puzzles |
| Yard Master | Golden Dispatch Hall | Complete 48 levels |

Findings:

- 12 of 16 cosmetics were free achievement side-effects; 4 were default. There was no price, no saving decision and no spending sink.
- A player could unlock several cosmetics inside the first three levels (Clean Run, Perfect Delivery, Efficient Operator). A new cosmetic appeared after almost every early action.
- A third of the collection arrived together at 24 completed levels (Violet Ribbon and Star Burst), and the whole collection was reachable with no currency management and no warehouse progression.
- No reward could be duplicated, but there was no way to make premium-looking skins feel earned or to give players a long-term goal after chapter 6.
- Before v0.4.0 the campaign ended at 48 levels, so there was no reward track beyond Yard Master.

## 2. v0.4.0 economy rules

One currency: **credits**. No second currency, no energy and no waiting timers.

### Credits earned

| Source | Credits | Rule |
| --- | --- | --- |
| First level completion, 1 star | 10 | Once per level |
| First level completion, 2 stars | 18 | Once per level |
| First level completion, 3 stars | 26 | Once per level |
| Star upgrade | Difference (8 or 16) | Only when best stars increase |
| Plain replay | 0 | Unlimited replays give no credits or XP |
| Chapter completion, chapters 1-3 | 60 | Once per chapter |
| Chapter completion, chapters 4-6 | 80 | Once per chapter |
| Chapter completion, chapters 7-9 | 100 | Once per chapter |
| First Daily Depot clear per day | 5 | Once per calendar day |
| Achievements | 15-210 per achievement | Paid once when first unlocked |

### Achievements (15 total, 825 credits)

Original 10: Perfect Delivery (20), Efficient Operator (25), Clean Run (20), Master Dispatcher (30), Multi-Package Expert (20), Daily Regular (15), Daily Devotee (30), Half Yard (35), Star Collector (40), Yard Master (60).

New 5: Warehouse Builder (30), Warehouse Foreman (50), Chapter Ace (60, prestige), Campaign Master (210, prestige), All-Star Dispatcher (180, prestige).

`Efficient Operator` now requires at or below the level's rotation target with no undo/reset. Campaign Master requires all 72 levels; All-Star Dispatcher requires 3 stars on all 72 levels.

### Warehouse reputation XP

| Source | XP |
| --- | --- |
| First completion, 1 / 2 / 3 stars | 15 / 20 / 25 |
| Star upgrade | 5 per new star |
| Chapter completion | 60 |
| Achievement | 25 |
| First Daily Depot clear per day | 10 |
| Warehouse area unlock | 15 |

Reputation thresholds: 0, 100, 240, 430, 680, 980, 1350, 1780, 2280, 2900 (levels 1-10). The campaign does not hand out level 10 immediately; a 7-day completionist run ends at level 9 with 2860 XP.

### Credits spent

| Sink | Costs | Total |
| --- | --- | --- |
| Warehouse areas (5 beyond the free Main Hall) | 80, 140, 200, 260, 340 | 1020 |
| Warehouse upgrades (7) | 60, 70, 110, 100, 90, 130, 170 | 730 |
| Buyable cosmetics (9) | 70, 100, 160, 170, 150, 200, 270, 280, 260 | 1660 |
| **All sinks** | | **3410** |

Total credits available from a full 3-star campaign with all 15 achievements: **3417** (1872 levels + 720 chapters + 825 achievements), plus 5 per daily first clear. A completionist who also clears 7 dailies earns 3452 and can buy every area, upgrade and cosmetic, finishing with 42 credits. Nothing requires a purchase to solve campaign puzzles.

### Cosmetics and tiers (16 items, unchanged count - no clutter added)

| Tier | Items | Price / requirement |
| --- | --- | --- |
| Common | Amber Classic, Cardboard Classic, Warehouse Charcoal, Green Rings | Default (owned) |
| Common | Emerald Belts | Direct: Clean Run |
| Common | Gold Burst | Direct: Perfect Delivery |
| Common | Blue Wrap | 70 credits |
| Common | Blue Night Shift | 100 credits |
| Uncommon | Aurora Pulse | 150 credits |
| Uncommon | Sunset Line | 160 credits |
| Uncommon | Gift Wrap | 170 credits |
| Uncommon | Mint Floor | 200 credits |
| Rare | Star Burst | 260 credits |
| Rare | Midnight Neon | 270 credits |
| Rare | Violet Ribbon | 280 credits |
| Prestige | Golden Dispatch Hall | Direct: Campaign Master (all 72 levels). Cannot be bought |

Prestige rewards are earned only, never sold. Existing prices are displayed with tier, ownership and requirement on the Rewards screen.

### Notification pacing

- Small credit + XP amounts are shown as one discreet caps line on the completion panel.
- Chapter bonuses, new achievements and rare/prestige unlocks appear on the completion panel with the normal achievement sound.
- No large modal reward animation plays for every small payment.
- Warehouse area unlocks play a dedicated level-up banner when reputation rises. Repeated replays show no reward text.

## 3. Player profile simulation

Simulation uses the real `SaveManager` rules and a deterministic greedy spending policy: buy open areas as soon as level and credit requirements allow, then affordable upgrades, then cheapest unowned cosmetic. The completionist also clears 7 Daily Depot puzzles.

| Profile | Credits earned | Credits spent | Credits left | Cosmetics owned | Areas | Upgrades | Rep level (XP) | Chapters done |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Normal (mixed 1-3 stars, some hints, all 72 levels) | 2396 | 2300 | 96 | 13 / 16 | 6 / 6 | 5 / 7 | 8 (2230) | 9 |
| Skilled (all 3 stars, no hints/undo, all 72 levels) | 3372 | 3130 | 242 | 15 / 16 | 6 / 6 | 7 / 7 | 9 (2740) | 9 |
| Casual (1 star, hints/undo used, all 72 levels; buys on a slow cadence) | 1875 | 1760 | 115 | 10 / 16 | 5 / 6 | 5 / 7 | 8 (1855) | 9 |
| Completionist (all 3 stars, no hints/undo, all 72 levels + 7 dailies, buys everything) | 3452 | 3410 | 42 | 16 / 16 | 6 / 6 | 7 / 7 | 9 (2860) | 9 |

First purchase checkpoints under the greedy policy:

- Common: normal level 11, skilled level 6, casual level 8, completionist level 3.
- Uncommon: normal level 40, skilled level 27, casual level 29, completionist level 24.
- Rare: completionist first buys a rare cosmetic at level 69 because areas, upgrades and cheaper items are bought first under the greedy policy; a player who saves credits can buy a 260-280 credit rare item much earlier. Rare cosmetics cost about 10-11 three-star first completions (26 credits each) before other spending.

All four profiles can complete the campaign without purchases. Casual players still afford useful areas, upgrades and several cosmetics. A completionist can own every cosmetic and upgrade from campaign play plus a week of dailies, without repeated replays.

## 4. Migration from v0.3.0 saves

- Save version bumps from 3 to 4. Migration runs once and backs up the old file as `<save>.v3.bak` before writing.
- Previously equipped/owned loadout and every skin unlocked under the old achievement table are added to permanent ownership (`Rewards.LEGACY_UNLOCKS`), including skins that are now shop items.
- Old achievements and completed levels are preserved. Completed chapter bonuses are marked claimed so they cannot pay twice.
- One-time back-pay: `migration_credit_grant(levels, achievements)` pays old progress value using the new tables; `migration_xp_grant` pays warehouse XP for old progress and achievements. Old saves had no credit balance, so nothing is confiscated.
- Migration never re-grants currency on later launches. Levelling and cosmetic ownership persist after restart. Gold Hall and Gold Burst legacy owners keep them even if the corresponding new achievement has not yet unlocked.
