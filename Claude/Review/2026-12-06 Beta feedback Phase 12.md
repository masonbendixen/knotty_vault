---
Category: Claude
Status: Waiting for review
Stream: Beta feedback Phase 12 (on master, uncommitted)
Recorded: 12/6/2026
---
# Beta feedback Phase 12 — Manage Data becomes a developer's tool, and a red-team pass

A recording of **Testing Phase 12 locally** (in *Beta feedback*), a screenshot of every step with what it should show, and what I did and why. Watch the recording and flip through the screenshots; write anything you'd like different under **Anything you'd like different?**

## The recording

The whole walkthrough, about a minute and a half: Parts A to E as written, in your window and Caleb's. Each step's caption is at the bottom left, and the red dot is the mouse.

![[Claude/Review/media/beta-p12/p12-walkthrough.mp4]]

Recorded on 12/6 against a blank scratch database, the server built at honuware **`6908d29`** and `ui\` with `@honuware/ui` **0.7.0**: the same code you'd commit. 27 checks, all passing: every Expect, word for word, run after the doc's last edit.

## What I did and why

**12.1 Manage Data gets its own permission** (honuware `6908d29`, `@honuware/ui` 0.7.0, knottyyoga):
- A framework permission **`manage_data`** and a **Developer** role holding only it. Manage Data's page, its menu item and `get_db_schema` need it; being an admin isn't enough.
- **Who holds it:** your account, from the seed. Your local database and production get it through two migrations:
  - honuware `0006` gives Developer to every admin, but only on the run that creates the role;
  - knottyyoga `0022` then takes it from everyone but your account.

  After that, you give it or take it away on **Roles** (Part D).
- The page's banner: "⚠ **Developer tool:** this edits the raw data, with no undo. Day-to-day work belongs in Manage Products."
- **A price schedule's Product Prices** used Manage Data's table viewer, which needs the schema, and its rows opened Manage Data to edit. It's now a plain list. Each product links to its own page, where prices are edited (Part E).

**12.2 The red-team pass** (details and the full findings list are in *Beta feedback*, 12.1–12.2 as built):
- **Seven "admin" route files only checked that you were signed in**, so any member could cancel a session, block dates, promote a waitlist, approve time off or shift swaps, or write availability. They now take `manage_products`, with a 403 test each.
- **`manage_products` could rename a permission** to `admin_portal` and pass admin checks. Only an admin adds, deletes or renames a permission now.
- **Booking a class series for someone else** now checks the gift permission, as single bookings do.
- **A route census test** sends every route signed out and fails on anything but 401 unless the route is on a reviewed public list.
  - Its first run found 31 routes (4 honuware, 27 knottyyoga) that read the request before checking sign-in. None let anything through, but each told a stranger its field names. All 31 now check sign-in first.
  - knottyyoga's public list has 31 entries, each with a reason (`app_public_routes_test.cpp`).

**Choices I made without asking:**
- **Developer is a separate role, not part of Admin.** An admin without it sees no Manage Data (Part C). Easy to change: add `manage_data` to the admin role on **Roles**.
- **CommunityFinder stays on honuware `0925eec`.** Its curators work in Manage Data, so moving it needs its own grants and its own public-route list. The CommunityFinder session wrote that up as its EV3 **OQ15** for you, and didn't change its files. It did take `@honuware/ui` 0.7.0 (its EV3 §8.14).
- **Planned in 12.4 rather than built here**, because each changes what a page can do or touches dozens of files:
  - `manage_products`' generic writes to money and access tables;
  - changing your email without a password;
  - register's rate limit and the raw database errors;
  - wrong JSON types answering 500;
  - the ownership tests.

## Found while recording it

- [x] **The banner's Manage Products link looked like plain text.** It's underlined now (spec added).
- [x] **Product Prices' product names looked like plain text**, and Massage's lengths listed 120, 90, 60. The names are in the link colour now, and options follow the product's own order: 60, 90, 120 (specs added).
- [ ] **Massage's Pricing card shows raw tier names** (`gold_member`, `platinum_fitness`, `silver_member`; last screenshot). It's older than Phase 12, and I left it alone. Want it to say "Gold member" like Pricing Overview?

## Anything you'd like different?

Write each under its Part, or here. I'll apply them and note what changed, with new screenshots where you can see it.

- [ ] 

## Step by step

### Part A: Manage Data, for you (12.1). Your window.
![[Claude/Review/media/beta-p12/p12-part-A.mp4]]

**2. The Admin menu.** Expect **Manage Data**, **Manage Products** and **Blog Posts**.
![[Claude/Review/media/beta-p12/01-A2-admin-menu.png]]

**3. Manage Data.** Expect **Admin Portal** and the orange banner, with **Manage Products** underlined; **Select Table** under it.
![[Claude/Review/media/beta-p12/02-A3-manage-data.png]]

**4. Manage Products in the banner.** Expect **Manage Products**, with **Business Overview**.
![[Claude/Review/media/beta-p12/03-A4-manage-products.png]]

### Part B: the Developer role (12.1). Your window.
![[Claude/Review/media/beta-p12/p12-part-B.mp4]]

**1. Roles.** Expect **Developer**, "Develops the site: may open Manage Data, the raw table editor.", People 1, "Manage data".
![[Claude/Review/media/beta-p12/04-B1-roles.png]]

**2. Developer.** Expect **What it allows: Manage data** and **People with this role (1)**: you.
![[Claude/Review/media/beta-p12/05-B2-developer.png]]

### Part C: an admin who isn't a developer (12.1). Caleb's window.
![[Claude/Review/media/beta-p12/p12-part-C.mp4]]

**2. The Admin menu.** Expect **Manage Products** and **Blog Posts**, and no **Manage Data**.
![[Claude/Review/media/beta-p12/06-C2-no-manage-data.png]]

### Part D: giving the role, and taking it back (12.1).
![[Claude/Review/media/beta-p12/p12-part-D1.mp4]]

**1. Add Caleb.** Expect **People with this role (2)**, with **Caleb Ault**.
![[Claude/Review/media/beta-p12/07-D1-caleb-added.png]]

![[Claude/Review/media/beta-p12/p12-part-D2-D3.mp4]]

**2. Caleb reloads.** Expect **Manage Data**, above **Manage Products**.
![[Claude/Review/media/beta-p12/08-D2-manage-data-appears.png]]

**3. Manage Data.** Expect **Admin Portal** and the same banner.
![[Claude/Review/media/beta-p12/09-D3-caleb-manage-data.png]]

![[Claude/Review/media/beta-p12/p12-part-D4.mp4]]

**4. Remove Caleb.** Expect **People with this role (1)**.
![[Claude/Review/media/beta-p12/10-D4-caleb-removed.png]]

![[Claude/Review/media/beta-p12/p12-part-D5.mp4]]

**5. Caleb reloads.** Expect **Manage Products** and **Blog Posts**, and no **Manage Data**.
![[Claude/Review/media/beta-p12/11-D5-gone-again.png]]

### Part E: a price schedule's prices (12.1). Your window.
![[Claude/Review/media/beta-p12/p12-part-E.mp4]]

**1. 2026 Standard Pricing.** Expect **Product Prices**: the hint, nine Standard prices with each product a link, and Massage's lengths in order. Nothing to edit.
![[Claude/Review/media/beta-p12/12-E1-schedule-prices.png]]

**2. Massage.** Expect its own page, marked **Bookable Service**, with its **Pricing** card.
![[Claude/Review/media/beta-p12/13-E2-product.png]]

## Gates

All on 12/6, after the last change:
- **honuware** `6908d29`: 2100 on Windows and Linux; GitHub CI green.
- **knottyyoga server**, pinned to `6908d29`: 6319 on Windows and Linux. On Linux all four programs built, and the build cloned exactly `6908d29`.
- **knottyyoga `ui\`**, with `@honuware/ui` 0.7.0: 5330 on Windows and Linux; lint clean.
- **The walkthrough**: 27 of 27 Expects, on a blank database.
