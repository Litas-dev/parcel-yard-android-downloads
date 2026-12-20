# Parcel Yard v0.4.2 - Reward Economy Audit

> **v0.5.0 note:** The campaign now has **120 levels across 10 chapters**
> (360 stars). Reward rates and the one-time warehouse refund rule are
> unchanged; campaign completion achievements and chapter bonuses extend to
> the new **The Rift Terminal** chapter 10 (levels 109-120). Save format is now
> **v7** (backup `.v6.bak`); the numbers below describe the v0.4.2 baseline
> economy and remain valid for levels 1-108.

> **v0.8.0 note:** Completion stamps (`src/core/rewards.gd`) add one free
> stamp (Amber Stamp) and two paid stamp cosmetics: Airmail Stamp (360 credits)
> and Night Stamp (390 credits). The shop now has 19 cosmetics across five
> categories for 2,910 credits total. Eight Mastery remixes add an optional
> one-time reward of 25 credits each (200 credits total); replays pay 0. Daily
> awards and milestone stamps are cosmetic only. Existing campaign, star,
> chapter, achievement and Daily credit rates are unchanged.

> **v0.7.2 note:** Fixed challenges (`src/core/challenges.gd`) add an
> optional one-time reward of **10 credits per challenge** (12 challenges,
> **120 credits** in total). Only the first clear pays; replays pay 0. These
> rewards do not change campaign, star, chapter, achievement or Daily Depot
> rates, and the automated economy profiles below do not include them.

Internal design and balance report. Values match `src/core/economy.gd`,
`src/core/rewards.gd` and `src/core/save_manager.gd`.

## 1. Summary of changes from v0.4.1

- The abandoned warehouse-management system was removed completely: no areas,
  upgrades, reputation, XP, cutaway, Warehouse screen or warehouse currency sink.
- One currency remains: **credits**. There is no second currency, no energy, no
  waiting timers, no loot boxes and no in-app purchases.
- Prestige cosmetics are achievement-only and can never be bought.
- Warehouse Builder and Warehouse Foreman were replaced by puzzle-focused
  achievements, Route Architect and Sorter Specialist. Old achievement rewards
  are preserved through migration and never paid twice.
- Old warehouse areas and upgrades are refunded once at their exact v0.4.1
  prices (see section 6). Existing credits and owned cosmetics are never
  confiscated.

## 2. Credits earned (new saves)

| Source | Credits | Rule |
| --- | --- | --- |
| First completion / star upgrade to 1 star | 6 | Once per level; star upgrades pay only the difference |
| First completion / star upgrade to 2 stars | 10 | Once per level; star upgrades pay only the difference |
| First completion / star upgrade to 3 stars | 14 | Once per level; star upgrades pay only the difference |
| Plain replay with no star improvement | 0 | Unlimited replays give no credits |
| Chapter completion, chapters 1-3 | 30 | Once per chapter |
| Chapter completion, chapters 4-6 | 40 | Once per chapter |
| Chapter completion, chapters 7-9 | 50 | Once per chapter |
| First Daily Depot clear per calendar day | 5 | Once per day |
| First clear of a fixed Challenge | 10 | Once per challenge (12 challenges, 120 total) |
| Achievement rewards | 10-150 per achievement (635 total) | Paid once when first unlocked |

A full 3-star campaign with all 15 achievements earns 1512 (levels) + 360
(chapters) + 635 (achievements) = 2507 credits before optional Daily Depot
and Challenge rewards. A 7-day completionist run adds 35 daily credits, for
2542. Clearing all 12 fixed challenges adds up to 120 more optional credits
(10 each, first clear only), for 2662.

## 3. Achievements (15 total, 635 credits)

| Achievement | Requirement | Credits | Prestige |
| --- | --- | --- | --- |
| Perfect Delivery | Earn 3 stars on any puzzle | 10 | No |
| Efficient Operator | Finish at the rotation target with no undo or reset | 15 | No |
| Clean Run | Deliver a parcel without using a hint | 10 | No |
| Master Dispatcher | Complete all 12 levels in any chapter | 25 | No |
| Multi-Package Expert | Finish a multi-parcel puzzle | 20 | No |
| Daily Regular | Complete a Daily Depot puzzle | 10 | No |
| Daily Devotee | Complete 7 different Daily Depot puzzles | 25 | No |
| Half Yard | Complete 24 campaign levels | 25 | No |
| Star Collector | Earn 3 stars on 24 campaign levels | 40 | No |
| Yard Master | Complete 48 campaign levels | 45 | No |
| Route Architect | Complete 10 levels that use sorters | 35 | No |
| Sorter Specialist | Earn 3 stars on 12 levels that use sorters | 55 | No |
| Chapter Ace | Earn 3 stars on all 12 levels of any chapter | 50 | Yes |
| Campaign Master | Complete all 108 campaign levels | 120 | Yes |
| All-Star Dispatcher | Earn 3 stars on all 108 campaign levels | 150 | Yes |

Total achievement credits: **635**.

## 4. Cosmetics (16 items, 4 categories, 2160 credits in the shop)

Categories: conveyor, parcel, board theme and destination effects. Each card
shows its name, category, rarity tier, unlock requirement or price, and
owned/equipped state.

| Tier | Item | Category | Price / requirement |
| --- | --- | --- | --- |
| Common | Amber Classic | Conveyor | Default, owned |
| Common | Cardboard Classic | Parcel | Default, owned |
| Common | Carbon Grid | Board theme | Default, owned |
| Common | Green Rings | Destination | Default, owned |
| Common | Emerald Belts | Conveyor | Direct: Route Architect |
| Common | Gold Burst | Destination | Direct: Star Collector |
| Prestige | Golden Circuit | Board theme | Direct: Campaign Master. Cannot be bought |
| Common | Blue Wrap | Parcel | 100 credits |
| Common | Blue Night Shift | Board theme | 140 credits |
| Uncommon | Sunset Line | Conveyor | 180 credits |
| Uncommon | Aurora Pulse | Destination | 240 credits |
| Uncommon | Mint Floor | Board theme | 240 credits |
| Uncommon | Gift Wrap | Parcel | 260 credits |
| Rare | Midnight Neon | Conveyor | 300 credits |
| Rare | Star Burst | Destination | 340 credits |
| Rare | Violet Ribbon | Parcel | 360 credits |

- Default/free items: 7 (4 defaults plus 3 achievement-unlocked items).
- Purchasable items: 9, costing **2160 credits** in total.
- Legacy ids map safely: `warehouse` -> `carbon_grid`,
  `gold_hall` -> `golden_circuit`.
- Returning players keep every cosmetic they already owned under older
  achievement or shop rules, even if that item is now sold or earned another
  way.

## 5. Pacing targets and player simulation

Design targets for a new save (owned cosmetics after N campaign levels):
5 levels: 4-5, 10: 5-6, 24: 7-8, 48: 9-11, 72: 11-13, 108: full collection
for a skilled completionist. These are balance targets, not hard unlock rules.

The automated simulation uses the real `SaveManager` rules with a greedy
policy: buy the cheapest affordable unowned cosmetic (and collect free
achievement items). Daily Depot is included for the completionist profile.

| Profile | Owned at 5 / 10 / 24 / 48 / 72 levels | Credits earned by end | Credits left |
| --- | --- | --- | --- |
| Casual (1-star clears, hints/undo used) | 4 / 4 / 5 / 6 / 8 | 1512 | 32 |
| Normal (mixed 1-3 stars, some hints) | 4 / 5 / 6 / 6 / 9 | 1870 | 236 |
| Skilled (3 stars, hint-free, no undo) | 5 / 5 / 7 / 8 / 11 | 2472 | 312 |
| Completionist (3 stars, all goals, 7 dailies) | 5 / 6 / 7 / 8 / 11 | 2542 | 382 |

Notes:

- All pacing targets are met at 5, 10, 24, 48 and 72 levels.
- Early levels do not flood the player with premium skins: the 4 defaults are
  the baseline, and the first shop purchase requires saving or a clear.
- Skilled players progress faster; difficult achievements remain meaningful.
- A completionist who clears the campaign and optional dailies earns enough to
  obtain the full collection without endless grinding or replay farming.
- Nothing requires a purchase to solve any campaign, Daily Depot or Challenge
  puzzle.
- Challenge rewards are optional extras: they speed up cosmetic collection
  slightly for completionists and never repeat after the first clear.

## 6. Migration and legacy balances

- Save format **v6**. Before writing the migrated save, the old file is copied
  once as `<save>.v5.bak` when coming from v5.
- Preserved: completed levels, stars, best rotations, credits, lifetime
  credits/spending, achievements, chapter unlocks, owned and equipped
  cosmetics, daily records, tutorials seen, audio/mute settings, haptics,
  music preferences, installed music pack information, update cache and
  settings.
- Old warehouse purchases receive a one-time exact refund using the v0.4.1
  price tables in `SaveManager._legacy_warehouse_refund`:
  - Areas: main hall 0, conveyor workshop 80, loading docks 140, storage area
    200, dispatch centre 260, advanced sorting 340.
  - Upgrades: warm lighting 60, conveyor capacity 70, sorting arm 110, dock
    ramp 100, shelf racks 90, dispatch board 130, scanner 170.
  - Unknown/legacy records are kept in the migration record instead of
    inventing a refund amount.
- Old Warehouse Builder and Warehouse Foreman achievements no longer appear.
  Players who earned them keep their achievement credit value once through the
  migration; the replacement achievements, Route Architect and Sorter
  Specialist, are evaluated only from real puzzle progress.
- A migration marker (`warehouse_removed` / completed version) makes the
  refund and migration one-time. Reopening the app does not repeat it.
- The real v0.4.1 fixture test (`tests/fixtures/v041_actual_save.json`) uses a
  48-level save with old achievements, cosmetics, warehouse areas and upgrades:
  it verifies the `.v5.bak` backup, preservation, the **560-credit** refund,
  idempotence across three reopens, and reset-marker handling.
- New-save balancing and migrated legacy balances differ on purpose: returning
  players keep all credits, cosmetics and achievements already earned under the
  old tables, while new saves earn at the v0.4.2 rates.
