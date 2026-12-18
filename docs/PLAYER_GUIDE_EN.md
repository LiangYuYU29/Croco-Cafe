# Croco Cafe -- English Player Guide

**English Player Guide** | [简体中文玩家手册](PLAYER_GUIDE_ZH.md)

Welcome to **Croco Cafe**, a cozy Game Boy Color cafe management game built for the **ModRetro Chromatic** and classic GBC hardware.

Step into the apron of **Luna**, a young crocodile with a dream of brewing the finest cup of coffee in town. Starting from a humble wooden **Street Cart** with zero coins in your pocket, you will master handcrafted drinks, invest in 25 upgradeable tools, recruit a lively team of animal partners, decorate your home, and grow your cafe across **7 chapters, 35 levels, and 6 distinct shops**.

> **Edition Note:** Both the **English Edition (`Croco-Cafe-EN.gbc`)** and **Simplified Chinese Edition (`Croco-Cafe.gbc`)** are available in the latest GitHub Release. Both 4 MiB ROMs share the exact same `32 KiB` 3-slot FRAM save format, so saves transfer seamlessly between editions.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Controls and Shortcuts](#2-controls-and-shortcuts)
3. [Drink Recipes and Brewing Techniques](#3-drink-recipes-and-brewing-techniques)
4. [Rating, Tips, and the 3-Day Level Loop](#4-rating-tips-and-the-3-day-level-loop)
5. [Home Features](#5-home-features)
6. [Playing on Hardware and Emulators](#6-playing-on-hardware-and-emulators)

---

## 1. Getting Started

### Your First Morning at Home

When you start a new save file, you watch the opening musical prologue (which you can skip at any time with `B`, `SELECT`, or by holding `START`) and arrive in Luna's room with:

- **0 coins** in cash
- **Level `1-1`** unlocked at the **Street Cart**
- **3 starter tools** already in your collection: **Gooseneck Kettle**, **Welcome Bell**, and **Specialty Beans**

Before heading out the front door, get acquainted with two desk essentials:

1. **Piggy Bank (Right end of the desk):** Walk up to the piggy bank and press `A` to pop up your current cash balance and outstanding bank debt. Press `A`, `B`, or simply walk away to tuck it back down.
2. **Green Telephone and Clam Bank (By the window):** On your first visit, a floating `[A]` bubble hovers above the green telephone. Walk up and press `A` to open the phone menu:
   - **Line 1 -- Shift Schedule:** Press `Left` or `Right` to pick an unlocked level, then press `A` to confirm.
   - **Line 2 -- Clam Bank:** Press `A` to visit **Clam** for interest-free loans, repayments, and balance checks.

### Interest-Free Loans from Clam Bank

Opening a shop requires a refundable shift **deposit** (`150` coins for the Street Cart). Since you start with `0` coins, call **Clam Bank** on the telephone to take out your first **150-coin interest-free loan** (on your very first call, the cursor lands directly on the borrow option after the brief introduction; press `A` to receive the funds).

- **Zero interest:** Loans from Clam Bank never accrue interest. Repay them whenever you like from the phone menu.
- **Shop Leases:** Later chapters require a one-time lease or expansion fee to unlock new shops. If you are short on cash, Clam Bank lets you borrow the exact shortfall automatically upon confirmation (up to a `30,000`-coin total credit limit; cash on hand caps at `32,767` coins).
- **No Softlocks:** If you have already leased a shop, still owe debt, and ever drop below the required shift deposit, the game lets you open from the front door with the deposit waived so you can always earn your way back.

### First Day `1-1` Practice with Clam

Once you have `150` coins, walk to the **front door** at the bottom of Luna's room and press `A` to depart.

On a brand-new file's very first `1-1` Day 1, the morning briefing prompts you to press `A` for a guided practice session before opening:

- **Guided Espresso Practice:** **Clam** visits the Street Cart alone and orders an **Espresso**. You will practice **Cup Pickup**, **Tamping**, and **Extraction** on the live gauge. If you slip up, you can retry as many times as you like.
- **Kettle Comparison:** After grading your Espresso, you run a quick water-pouring test with both a standard kettle and the **Gooseneck Kettle** so you can feel how tools change pointer speed.
- **Risk-Free Head Start:** Practice spends no money, consumes no ingredients, and does not run down the shift clock. Your finished practice cup's grade carries over as a small opening boost to your upper-right rating (for example, from `3.5`: Good stays `3.5`, Pretty Good lifts to `3.6`, and Excellent lifts to `3.7`).
- **Opening Bell:** Hand the practice cup to Clam at the counter, and your first regular customer will walk up within 5 seconds.

---

## 2. Controls and Shortcuts

| Handheld Button | Common Emulator Keys | Primary Functions |
|---|---|---|
| **D-Pad** | Arrow Keys | Walk, move menu cursors, pick levels (`Left`/`Right` on Telephone Line 1). Press **`Left`** on turnable story pages to open the manual Save Book. |
| **A** | `Z` / `J` | Confirm, interact, take orders, start brewing steps, lock timing gauges, drizzle caramel, hold steam temperature, add ice, use holding tray, wash/redo cup, clean counter, serve drinks. |
| **B** | `X` / `K` | Cancel, go back one layer. During service, skip an active brewing gauge (scores `Normal` and finishes faster). Skip prologue or cutscenes. |
| **START** | `Enter` | Enter from Title Screen. Open the **3-Slot Save Book** at Home. Pause during service to view help (in practice) or **Close Early / Retreat**. Hold briefly during cutscenes to skip. |
| **SELECT** | `Shift` / `Backspace` / `P` | Pause during service to inspect **Controls, Order Requirements, and Active Daily Traits**. Open the **Drink Recipe Sheet** from the Staff Roster. Open the **Polaroid Photo Wall** from the Notice Board. **Polish Tools** on a tool's detail page (when debt-free). Rotate preview angles in the **Wardrobe Mirror**. Toggle **Day / Starry Night** on Chapter 7 in the Telephone after clearing the game. |

### Quick Context Guide

- **Title Screen:** Press `START` or `A` to jump in (`A` continues Auto-Save Slot 1, or starts the prologue if Slot 1 is empty). If you have saved a manual file in Slot 2 or Slot 3, press **`B`** to open the Save Book directly from the title flow.
- **At Home:** Walk up to any fixture and press `A`. Closing a menu or cancelling a save always returns Luna to her exact spot and facing direction.
- **During Cutscenes and Story Notes:** Press `A` to turn pages. Press **`Left`** whenever a page is turnable to save your exact bookmark into Manual Slot 2 or 3. Press `B`, `SELECT`, or hold `START` to skip a cutscene.
- **Inside the Save Book:** Press `Up`/`Down` to choose Slots 1--3. At Home, press `Left`/`Right` to switch between **Save** and **Load** modes. Every overwrite or load displays both records side by side before asking you to confirm with `A` (or cancel with `B`).

---

## 3. Drink Recipes and Brewing Techniques

Every drink follows the same rhythm:

1. **Take Order** at the front counter (`A`), or let an assigned Order Taker handle regular guests automatically.
2. **Complete 3 Core Brewing Steps** across the cup rack, espresso machine, and milk pitcher stations. Each step is graded on a 6-color timing arc.
3. **Apply Optional Finishes** if the top order bar requests **Caramel** or a specific **Temperature (Iced, Warm, or Hot)**.
4. **Serve** the finished cup back at the front counter (`A`).

### Drink Menu and Base Pricing

*Croco Cafe* features **6 core recipes** plus **2 named Caramel classics** (making up the 8 entries in your in-game Recipe Sheet, accessible anytime by pressing `SELECT` inside the Desk Staff Roster). Any drink can also be customized with Caramel, Ice, Warm, or Hot finishes as chapters unlock them.

| Drink | Unlocks | Step 1 | Step 2 | Step 3 | Base Price (`Normal`) | Ingredient Cost |
|---|---|---|---|---|---:|---:|
| **Espresso** | `1-1` | Cup (`Tap`) | Tamp (`Hold & Release`) | Extract (`Tap`) | 13 | 7 |
| **Americano** | `1-1` | Cup (`Tap`) | Extract (`Tap`) | Hot Water (`Quick Sweep`) | 15 | 8 |
| **Latte** | `1-2` | Cup (`Tap`) | Extract (`Tap`) | Pour Milk (`Hold & Release`) | 21 | 12 |
| **Warm Milk / Milk** | `1-3` | Cup (`Tap`) | Pour Milk (`Hold & Release`) | Froth Milk (`Quick Sweep`) | 14 | 8 |
| **Cappuccino** | `1-3` | Cup (`Tap`) | Extract (`Tap`) | Froth Milk (`Quick Sweep`) | 22 | 12 |
| **Caramel Latte** | `1-4` | *(Make a Latte, then add Caramel Drizzle)* | -- | -- | 23 | 13 |
| **Caramel Macchiato** | `1-4` | *(Make a Cappuccino, then add Caramel Drizzle)* | -- | -- | 24 | 13 |
| **Milk-Brick Latte (Cream Brick Latte)** | `2-1` | Cup (`Tap`) | Double Extraction (`Double Tap`) | Pour Milk (`Hold & Release`) | 26 | 15 |

> **Caramel and Temperature Pricing:** Adding **Caramel Drizzle** to any drink adds `+1` ingredient cost and `+2` base selling price (for example, Caramel Milk has a base price of `16` and cost of `9`). **Iced, Warm, and Hot** finishes add `0` extra cost or base price, though Daily Traits often grant bonus coins for serving them.

### Brewing Techniques

All timing steps use the same symmetric 6-color arc with **Gold** in the center. If you miss the first pass, the pointer bounces at the ends so you can catch it on the return sweep (at the cost of a little extra time).

- **Tap** *(Cup Pickup, Extraction)*: Press `A` at the station to open the arc, then press `A` again when the moving pointer enters your target zone.
- **Hold & Release** *(Tamping, Pouring Milk)*: Press and release `A` once to start the step. As soon as the pointer appears, **hold `A`** to push it across the arc and **release `A`** to lock your grade. *(Tip: If you were already holding `A` before the pointer appeared, release briefly and hold again.)*
- **Quick Sweep** *(Hot Water, Frothing Milk)*: Works just like **Tap**, but the pointer moves noticeably faster, testing your reflexes.
- **Double Tap** *(Double Extraction on Milk-Brick Latte, from `2-1`)*: Lock the pointer **twice** during a single step. Your grade for the step equals the **lower** of your two taps, so stay steady on both clicks.
- **Skipping a Step (`B`):** Pressing `B` while a gauge is active skips the step, records **`Normal` (0 points)**, and trims the remaining brew time to a short finish. Useful when a line is about to boil over!

### Finishes, Trays, and Fixing Mistakes

- **Caramel Drizzle (`1-4+`):** After completing the 3 base steps, walk to the syrup bottle and press `A`. There is no timing gauge—just make sure you drizzle caramel only when the order bar shows the caramel droplet icon.
- **3-Stage Steam Temperature (`1-4+`):** Every drink starts at **Room Temp**. If the order shows a single warm-steam icon (**Warm**) or double-flame icon (**Hot**), walk to the steam wand and **hold `A`**. Watch the vertical 3-stage thermometer climb from **Room Temp -> Warm -> Hot**, then release `A` in the right zone. Heat cannot be undone once you overshoot!
- **Holding Tray (`2-2+`) and Ice Machine (`2-3+`):** Starting in the **Timber Cafe**, you gain a **2-Cup Holding Tray** to park or swap cups while juggling busy orders, followed by a standalone **Ice Machine** (`A` to chill a drink for **Iced** orders). You can add Ice and Caramel in either order. *(In the Greenhouse, where the tray overlaps the ice/syrup area, pressing `A` with a matching drink automatically fills any missing ice or caramel first.)*
- **Wash / Redo Bin (`1-4+`):** Over-steamed a cup or added caramel by mistake? Walk to the **Wash Bucket** and press `A` to dump the cup and remake it. You lose the spent ingredients, but you take **zero rating penalty**. By contrast, serving a mismatched order pays only ingredient cost, gives no tip, and immediately deducts **`-0.2` rating**.
- **Cleaning After a Walkout:** If a waiting customer loses patience and leaves after you have already invested ingredients into their cup, the top bar directs you back to the front counter. Press `A` once to **Clean** the counter before taking the next order.

---

## 4. Rating, Tips, and the 3-Day Level Loop

### The 6-Color Grading Arc

Every timed step lands in one of six color zones (from center outward):

| Arc Color | Step Grade | Step Score | Cup Rating Effect (When Final Grade) |
|---|---|---:|---|
| **Gold** | `Excellent` | `+3` | `+0.2` rating + `15%` quality tip (rounded up) |
| **Blue** | `Pretty Good` | `+2` | `+0.1` rating |
| **Green** | `Good` | `+1` | `0.0` (no change) |
| *(Skip / Timeout)* | `Normal` | `0` | `0.0` (no change) |
| **Yellow** | `Just soso` | `-1` | `0.0` (no change) |
| **Orange** | `Bad` | `-2` | `-0.1` rating |
| **Red** | `Awful` | `-3` | `-0.2` rating |

### 3-Step Average and Pricing Math

1. **Overall Cup Grade:** Add the scores of your 3 timed steps, divide by `3`, and round to the nearest integer. For example, `Excellent (+3) + Excellent (+3) + Good (+1) = 7 / 3 = 2.33 -> +2 (Pretty Good)`. Three Golds always deliver an `Excellent` cup.
2. **Quality Price Bonus:** Every grade step above or below `Normal (0)` adjusts the selling price by **`+/- 4` coins** (or **`+/- 6` coins** when **Specialty Beans** are equipped). For example, an `Excellent (+3)` Latte sells for `21 + (3 x 4) = 33` coins!
3. **Tips:** By default, serving an **`Excellent`** cup earns a **15% quality tip** calculated on its final selling price (rounded up). Certain Daily Traits can extend tips to `Pretty Good` cups or double your tips.
4. **Penalties and Failure Line:**
   - Delivering a wrong order: **`-0.2` rating** (capped at `-0.2` per cup even if the cup quality was also low).
   - Customer walking out from empty patience: **`-0.2` rating**.
   - Maximum rating is **`5.0`**. If your rating ever drops to **`2.5` or below**, the shift ends immediately in failure.

### Customer Queue and Mood Bubbles

Up to **3 customers** can wait in line at once (if the line is full, passersby walk on without penalty). Each customer displays a mood bubble reflecting their remaining patience:

- **Green (Smiling):** Plenty of patience left.
- **Yellow (Sweating):** Getting anxious.
- **Red (Grumpy):** About to stomp off—serve or take their order fast!

Normally, patience resets into a fresh waiting bar once you take a customer's order. When an **Order Taker** partner is on duty at the front counter, regular guests receive a single merged, extra-long patience bar and have their orders taken automatically.

### Daily Buff and Debuff Drafts (`1-2` Onward)

Before each shift starting in `1-2`, you choose **1 of 3 Buff cards** to shape your day's strategy (such as faster customers, bonus tips, cheaper ingredients, or longer shifts). Once locked in, the game draws a matching-tier **Debuff** from the pool and reveals it.

- Both the Buff and Debuff stay active for the remainder of the 3-day level and stack day over day.
- Everything resets cleanly once the 3-day level ends.
- Press `SELECT` anytime during service to inspect all traits drafted so far.

### The 3-Day Level Loop, Reputation, and Progression

Each level runs for **3 consecutive days** (base shift length is **3 minutes**, adjustable by `+30s` / `-30s` traits). When the clock hits `0:00` on a natural close, waiting guests leave without penalty, and you still get to finish and serve the cup in your hands.

- **Shop Reputation:** Every shop tracks its own Reputation starting at `3.5`. At the end of every shift (pass, retreat, or fail), Reputation blends smoothly:
  `New Reputation = (Old Reputation x 3/4) + (Closing Rating x 1/4)`
  When you depart for a new level, your starting rating is the higher of that shop's Reputation or `3.0` (rounded to one decimal place). Higher starting ratings also attract livelier customer traffic!
- **Clearing a Level:** Finish all **3 natural closing days** with a final rating at or above the shop's **Pass Threshold** to clear the level and unlock the next stage.
- **Deposits:** Paid at the front door when departing. **100% refunded** if you clear the level or voluntarily **Retreat** (`START` -> Close Early). **Forfeited** only if you Fail. Either way, you keep your net earnings from the drinks you sold.

### Chapters and Shops Overview (Spoiler-Free)

| Chapter | Levels | Shop | One-Time Lease / Upgrade | Shift Deposit | Base Pass Rating (`High Standard` Trait) |
|---|---|---|---|---:|---:|
| **Ch. 1** | `1-1` -- `1-5` | **Street Cart** | Free | 150 | `4.0` (`4.1`) |
| **Ch. 2** | `2-1` -- `2-5` | **Timber Cafe** | 600 | 200 | `4.1` (`4.2`) |
| **Ch. 3** | `3-1` -- `3-5` | **Greenhouse** | 1,200 | 250 | `4.2` (`4.3`) |
| **Ch. 4** | `4-1` -- `4-5` | **Roast Bakery** *(Timber Cafe expansion)* | 1,800 | 300 | `4.3` (`4.4`) |
| **Ch. 5** | `5-1` -- `5-5` | **Lighthouse** | 2,400 | 350 | `4.3` (`4.4`) |
| **Ch. 6** | `6-1` -- `6-5` | **Pier Hut** | 3,000 | 400 | `4.3` (`4.4`) |
| **Ch. 7** | `7-1` -- `7-5` | **Bay Flagship** *(Day & Starry Night)* | 3,600 | 450 | `4.3` (`4.4`) |

### Branch Shop Passive Income

As you expand into new shops and recruit more animal partners, you can assign spare staff to run your previous locations (**Street Cart**, **Timber Cafe / Roast Bakery**, **Greenhouse**, and **Pier Hut**), while **Old Turtle** watches over the **Lighthouse** once unlocked.

- On every **natural closing day**, up to your **top 3 highest-earning active branch shops** automatically generate daily passive net profit on the end-of-day summary.
- The shop you are personally operating does not double-count as a branch.
- Retreating early or failing on low rating forfeits that day's branch payout (though you keep profits from earlier completed days).

---

## 5. Home Features

Luna's room is a calm, interactive hub between shifts. Walk around and press `A` on each station to customize your tools, crew, style, and space.

### 25 Tools and 3-Tier Polishing (Right-Side Tool Rack)

Equip up to **2 different tools** at once before opening shop. The 25 tools span four playstyles:

- **Precision:** Fine Cup, Gooseneck Kettle, Tamper, Digital Scale, Electric Grinder, Metronome
- **Tempo:** Fast Dripper, Portafilter, Auto Frother, Light Apron, Cup Warmer
- **Customer Care:** Welcome Bell, Cookie Jar, Sample Cup, Record Player, Wait Ticket
- **Profit & Risk:** Specialty Beans, Stamp Card, Latte Art Pin, Tip Jar, Airtight Tin, Chalkboard, Reputation Plaque, Knock Box, Neon Sign

Tools unlock as you clear levels, or you can buy locked tools directly from the rack whenever you are **debt-free**.

**3-Tier Polishing:** Open any owned tool's detail page and press **`SELECT`** (while debt-free) to polish it:

1. **Standard (`Lv.1`):** Base tool effect.
2. **Masterwork (`Lv.2`):** Upgraded, perfected mechanic (removing drawbacks or adding powerful perks).
3. **Heirloom (`Lv.3`):** Marks the tool with a golden crown and adds extra coin value to every positive-grade cup you serve.

### 9 Staff Members and Training (Left Desk Notebook)

Throughout the seven chapters, you can befriend and recruit **9 animal partners** onto your shared **Staff Roster**—either by fulfilling their special **Wish Orders** or by clearing milestone chapters—plus **Old Turtle**, who tends the Lighthouse:

- **Order Takers (Front Counter):** **Bear**, **Grandpa Goat**, **Wave**, and **Clam** *(joins after partnership milestones and 33 personally brewed all-Gold Espressos)*. Order Takers automatically take regular orders and grant merged patience, leaving Wish guests and Clam for Luna to serve personally.
- **Brewers (Production Counter):** **Hazel**, **Specs**, **Woody**, **Octo**, and **Owl**. Brewers automatically prepare and serve regular orders with zero recipe errors and solid quality (never lowering your rating).
- **Lighthouse Keeper:** **Old Turtle** tends the **Lighthouse** branch automatically once you reach Chapter 5.

Inside the **Staff Roster** at the left end of the desk:

- Press **`A`** to assign a partner to your **Main Shop**, a **Branch Shop**, or **Standby**. (Partners working at the Main Shop or a Branch Shop will not appear as regular customers while on duty. If you switch to a shop with fewer slots, extra staff politely wait on standby and restore automatically when you return.)
- Press **`START`** (when debt-free) to pay for **Staff Training** up to **`Lv.3`**, improving brew speed, patience support, and `Excellent` cup odds.
- Press **`SELECT`** anytime—even before hiring your first partner—to open the built-in **Drink Recipe Sheet**.

### 20 Wardrobe Outfits (Bed-End Mirror)

Walk to the standing mirror at the foot of Luna's bed and press `A` to browse **10 Hats** and **10 Outfits** (20 pieces total):

- Try on any combination for free before buying.
- Press **`SELECT`** to rotate Luna through front, back, and side views.
- Your equipped outfit appears both at home and behind the counter in every shop.

### 6x8 Home Decor Mix-and-Match (Center Rug or Bedside)

Stand on the center rug (or beside the bed) and press `A` to open the **Home Decor Catalog**:

- **6 Full Room Themes:** Morning Timber, Nautical Teak, Jazz Walnut, Berry Cocoa, Amber Conservatory, and Starry Quiet.
- **8 Independent Modules:** Walls & Floor, Desk Set, Tool Rack, Notice Board, Telephone & Side Table, Mirror, Bed & Bookcase, and Window & Rug.
- **Row 0** lets you buy a complete theme set at a **15% bundle discount** (or re-apply any owned set for free). **Rows 1--8** let you buy and mix-and-match individual modules freely across all 6 themes.

### 11 Collectible Chiptune Vinyls (Record Player)

Listen to original Game Boy Color chiptune tracks right in Luna's room (or from the Record Player tool detail page):

- Every new save starts with 1 cozy track (*Warm Timber Home*).
- **10 more records** (11 total) unlock naturally as you clear chapters and experience key moments across `1-3`, `1-5`, `2-4`, `3-1`, `3-5`, `4-5`, `5-1`, `6-1`, and `7-5`.
- Use `Left`/`Right` to flip through unlocked sleeves, `A` to play/pause, and `B` to close.

### Notice Board and Polaroid Photo Wall (Wall Notice Board)

Walk up to the wall Notice Board and press `A` to check your overall Reputation and read neighborhood notes and character stories as your cafe grows.

- Press **`SELECT`** inside the Notice Board directory to open the **Polaroid Photo Wall**—a 2x2 keepsake album holding **11 unlockable photos** plus the opening prologue cover.
- Press `A` on any unlocked Polaroid to view its full artwork, and press `A` again to replay that chapter's cutscene anytime without affecting your active save progress.

### 3-Slot Save Book

*Croco Cafe* provides **3 independent save slots** stored directly on battery-free cartridge memory:

- **Slot 1 (Auto-Save):** Automatically updates at key milestones (level completion, bank transactions, tool/wardrobe/decor/staff changes) and resumes at Home.
- **Slots 2 and 3 (Manual Saves):** Press **`START`** at Home—or press **`Left`** on any turnable story page—to save a snapshot of your run (including mid-story bookmarks!).
- Loading a manual slot never overwrites Slot 1 until your next normal auto-save, so you can safely revisit favorite chapters or test new loadouts.

---

## 6. Playing on Hardware and Emulators

*Croco Cafe* (`Croco-Cafe-EN.gbc` / `Croco-Cafe.gbc`) is a **Game Boy Color exclusive** (`4 MiB` ROM, `MBC5` mapper with `32 KiB` save RAM). Make sure your hardware or emulator is set to **Game Boy Color (GBC) mode** rather than original monochrome Game Boy mode.

### Physical Hardware

- **ModRetro Chromatic (Codex Edition & Standard):**
  - *Croco Cafe* is designed directly for the **ModRetro Chromatic**'s pixel-perfect IPS display and tactile controls.
  - **Codex Edition Cartridge Flashing:** To play on a reflashable ModRetro Codex cartridge (`4 MiB` NOR Flash + `32 KiB` battery-free FRAM), download `Croco-Cafe-EN.gbc` (or `Croco-Cafe.gbc`) from the latest GitHub Release and flash it using the ModRetro cartridge flasher / official ModRetro desktop tool. Because Codex cartridges use battery-free FRAM, all 3 save slots are retained permanently without needing a coin-cell battery.
- **Original Game Boy Color:**
  - Load `Croco-Cafe-EN.gbc` onto any flash cartridge supporting `MBC5 + 32 KiB RAM` saves (such as the **EverDrive GB X-series** or **EZ-Flash Junior**).
- **Analogue Pocket:**
  - Play directly from a flashed physical cartridge in the cartridge slot, or load `Croco-Cafe-EN.gbc` through an OpenFPGA Game Boy Color core (such as Spiritualized GBC or Budude2 GBC).

### Desktop and Mobile Emulators

| Platform | Recommended Emulators | Quick Setup |
|---|---|---|
| **macOS / Windows / Linux** | **SameBoy** *(recommended)*, **mGBA** | Download `Croco-Cafe-EN.gbc` and drag it directly into the emulator window. Both automatically create a standard `32 KiB` `.sav` file alongside the ROM. |
| **iOS / iPadOS** | **Delta**, **SameBoy** | Install from the App Store, import `Croco-Cafe-EN.gbc` from Files, and start playing. |
| **Android** | **Pizza Boy GBC**, **RetroArch** *(SameBoy or Gambatte core)* | Point the emulator to your downloaded `Croco-Cafe-EN.gbc` and make sure GBC color mode is enabled. |

---

*Wish you a warm cup of coffee -- see you behind the counter!*
