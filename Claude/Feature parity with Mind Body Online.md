---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/17/2026
Version: 0.1
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

Please look at [[Feature parity with VAMP]] for context.

Mind Body Online is a software platform for health and wellness businesses. Many spas, acrobatics studios, yoga studios, and gyms use it. It is wildly expensive and gives horrible customer support. 

Please search for Mind Body Online and what it provides. Look at  the other design documents in this vault and the code base to determine what of their features we support and which we don't. Please don't list things that are already part of VAMP feature parity. Please create a comprehensive list of what they support. Then generate a table showing which features that they support that we do as well. Generate another table showing the features that they support that we do. For completeness generate a high level list of features that we support that they don't. Then pause and create a list of features that they support that we don't with places for me to comment if we want to support the feature and what the priority is. Then we will put together an implementation plan with phases after we interactively have completed the list.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Place plan here

**Status (12/17/2026, in progress):** section 1 is written. Sections 2 to 7 and the open questions are being written now. Nothing is ready to review yet.
- **If this session stopped early:** the research report and the raw notes are in the session's temporary folder, `C:\Users\mason\AppData\Local\Temp\claude\s\769489157711\scratchpad` (`reports`, `research_notes` and `inventory`). A reboot can clear that folder.

## 1. What Mind Body Online is

**Mindbody** (its site is still mindbodyonline.com) is the largest studio-management system for fitness, yoga, Pilates, dance, spa and wellness businesses. A studio runs its schedule, bookings, memberships, front-desk sales, pay figures and marketing in it. Its clients book through Mindbody's own consumer app, which is also a marketplace where people find studios.

- **Who owns it:**
  - Founded in San Luis Obispo. Vista Equity Partners took it private in February 2019, and it bought ClassPass in October 2021.
  - The parent company was renamed **Playlist** on 6/4/2025, with Mindbody, Booker (its spa product) and ClassPass under it. The product is still sold as Mindbody.
  - Playlist merged with EGYM (gym equipment and a corporate-wellness network) on 3/31/2026, at a \$7.5 billion valuation.
- **Size:** "more than 40,000" businesses, a number that didn't change between June 2025 and March 2026. More than half run a single location. The consumer app has over 3 million active users.
- **Price:**
  - Only the entry plan has a published price: **Starter, from \$79 a month per location**. Accelerate and Ultimate are sold by quote.
  - What owners say they pay, from complaint records and competitors' reports: about \$100 to \$170 at entry, \$200 to \$310 for the middle bundle, and \$500 to \$575 for the top one. That's a small sample, not a price list.
  - The branded phone app is about \$249 a month more (unpublished; a competitor's figure). Livestream is \$49 a month and the video library \$99.
  - Card processing costs a studio more than the software. The rates aren't published; one payments consultancy reports 2.99% plus 30¢ in person and 3.6% plus 30¢ online.
  - Through its consumer app, Mindbody also takes 20% of a new client's first purchase, capped at \$30.
- **What the \$79 plan leaves out:**
  - From Accelerate up: text reminders, promo codes, spot booking, automatic waitlist filling, and automatic late-cancel and no-show fees.
  - Ultimate, or a paid add-on: marketing email and texts, the sales pipeline, and the AI front desk.
  - Always a paid add-on: the branded app and video.
- **Contract:**
  - Order forms run 12, 24 or 36 months, renew automatically, and can't be cancelled mid-term. The rest of the term is owed.
  - Prices can rise at each renewal.
  - On the way out, a full data export costs about \$500, the data stays available for 30 days, and saved cards aren't handed back to the studio.
- **What owners say:**
  - Ratings: 3.7 of 5 on G2, about 4.0 on Capterra, and C-minus at the Better Business Bureau with 104 complaints in three years. Trustpilot shows 4.4, but Mindbody invites those reviews during onboarding.
  - Complaints, counted across 79 recent one- and two-star reviews: the contract and cancelling it (about a third), support (about 30%), onboarding that failed or dragged (23%), bugs (16%), and sales promises that weren't kept (15%). **Missing features barely appear.**
  - Praise: everything in one system, the waitlist, the marketplace and the ClassPass link, and years of dependability.
- **Where it's strong:** booking rules, passes and membership contracts, waitlists, retail, reports, multi-location and franchise tools, and above all distribution (its consumer app, ClassPass and Google).
- **Where it's weak:**
  - courses and make-up classes;
  - failed-payment handling;
  - closing for a day: existing bookings aren't cancelled and nobody is told;
  - the check-in tablet app, rated 1.8 of 5;
  - payroll: changing a pay rate rewrites past records;
  - a website the studio can't edit itself;
  - getting your own data out.

**What that means for this plan:** matching features is the cost of entry, but missing features aren't why studios leave. Section 7 covers what is: price, contract terms, support, and moving a studio across without losing its autopay.

**Where this comes from:** nine research passes on 12/17/2026.
- **Read directly:** Mindbody's pricing and product pages, its product-updates feed (91 updates between December 2025 and November 2026), the terms of service, the public API definition, the partner store, the status page, the App Store listings, Trustpilot and the Better Business Bureau, plus competitors' and trade-press pages.
- **Not readable by a program:** Mindbody's help centre, Capterra, G2 and Reddit. A detail that rests on a search summary of one of those is marked *unconfirmed* in section 2. Set-up-level details are the least certain part of this document.
- **Written by competitors:** several prices and "Mindbody can't do X" claims come from rivals' comparison pages. Wherever one is used, it's named as a competitor's figure.
- The full report, with every source link, is in the temporary folder named above. The links that matter most are under *Sources* at the end.

**How our side was checked:** six passes over the code (the app's server and UI, the honuware server components and the UI library) and the design docs in this vault, on 12/17/2026. Each "we have it" below names a file. Where a pass contradicted an older doc, I read the code myself:
- **Failed renewals:** a past-due membership is charged again only when the member presses **Retry**. The nightly billing job picks up active memberships only (`sql_util/table_helpers/subscriptions.cpp`). The VAMP doc's "billing retries" overstated this.
- **Sign-up windows:** the window for each membership tier is shown and drives the "sign-up is open" reminders, but the booking code doesn't refuse an early booking. Two per-product fields (`advance_booking_days`, `booking_cutoff_hours`) are stored and never read.
- **Closing classes:** closing a date range doesn't cancel, refund or notify people already booked (`class_closure_helper.h` says so itself).
- **Refunds:** staff can refund only by cancelling something. There's no way to refund an arbitrary purchase or amount.
- **Couple's appointments:** there are none. "Couple" in the code is a membership seat label, so the VAMP doc's "couple's sessions" was wrong.

**How the VAMP plan is handled:** you asked me not to list what [[Feature parity with VAMP]] already covers.
- Section 2 has to name those features for the list to be complete, so each one carries a **VAMP** tag with its phase number and then doesn't appear again.
- Sections 3 to 6 leave them out. Where Mindbody goes further than a VAMP phase, only the extra part is listed. For example, the VAMP plan builds merchandise with sizes and stock counts; Mindbody adds barcodes, suppliers and purchase orders, so only those three are in the lists below.
- Section 7 names the VAMP phases a studio leaving Mindbody would need first, because that may change their order.