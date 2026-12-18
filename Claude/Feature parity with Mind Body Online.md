---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/17/2026
Version: 0.2
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

Please look at [[Feature parity with VAMP]] for context.

Mind Body Online is a software platform for health and wellness businesses. Many spas, acrobatics studios, yoga studios, and gyms use it. It is wildly expensive and gives horrible customer support. 

Please search for Mind Body Online and what it provides. Look at  the other design documents in this vault and the code base to determine what of their features we support and which we don't. Please don't list things that are already part of VAMP feature parity. Please create a comprehensive list of what they support. Then generate a table showing which features that they support that we do as well. Generate another table showing the features that they support that we do. For completeness generate a high level list of features that we support that they don't. Then pause and create a list of features that they support that we don't with places for me to comment if we want to support the feature and what the priority is. Then we will put together an implementation plan with phases after we interactively have completed the list.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Place plan here

**Status (12/17/2026, v0.2):** ready for your review. This pass stops at the decision list, as the Overview asks. There are no phases yet.
- **What's here:** Mindbody's 490 features with where we stand on each (sections 1 to 5), the list to mark up (section 6, 81 items), and research on competing with Mindbody (section 7).
- **What I need from you:**
  - Mark up section 6. A blank line accepts my suggestion.
  - Answer the four open questions, which follow section 7. Each has a default.
- **Worth reading first:** "Found along the way" at the top of section 6. It lists 14 defects and loose ends in what we have today. I found them by reading the code and didn't run them.
- **Next:** once the list is marked up, I write the phases.
- **The research report and raw notes** are in this session's temporary folder, `C:\Users\mason\AppData\Local\Temp\claude\s\769489157711\scratchpad` (`reports`, `research_notes` and `inventory`). A reboot can clear that folder, so copy anything you want to keep.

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
- **Two more passes on costs and rules** feed sections 7.7 to 7.12: one on text messages, phone apps and outside channels, and one on payments, tax and legal rules.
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

## 2. Everything Mindbody supports

The IDs are used in every table and list that follows. Each line ends with where we stand:
- **Have**: we support it today. Details are in section 3.
- **Partly** or **Missing**: details are in section 4.
- **VAMP 8** (any number): that phase of [[Feature parity with VAMP]] covers it, so it isn't listed again. **VAMP: no** means you turned it down there.
- **Terms**: a business term, not software, such as contract length or support hours. Mindbody's term and the choice it leaves us are in section 4.3.

Two more marks appear where they apply:
- The Mindbody plan a feature needs when it isn't on the \$79 plan: *Accelerate+*, *Ultimate*, *add-on* (sold separately), *partner* (another company's product) or *enterprise* (only under a custom agreement with a large group).
- *unconfirmed*: the only source is a search summary of Mindbody's help centre.

**Classes and the class schedule (CL)**
- CL1. Repeating class schedule: repeats daily, weekly or monthly; each class has a teacher, up to two assistants, a room and a pay rate; a block of schedules can be copied. **Have**
- CL2. Class catalog: a description, level, category and photo per class. **Have**
- CL3. Total capacity per class. **Partly**
- CL4. Online capacity: fewer spots bookable online than the room holds, to keep some for walk-ins. **Missing**
- CL5. Booking windows: how far ahead and how close to class a client can book, with a rolling, weekly or monthly release at a set time. **Partly**
- CL6. Early booking for members. *unconfirmed* **Partly**
- CL7. Clients cancel their own booking, up to a cancellation window. **Have**
- CL8. Automatic late-cancel and no-show fees, charged to the card on file or taken as a visit off a pass. *Accelerate+* **Missing**
- CL9. Class waitlist that fills itself when a spot opens. *automatic filling: Accelerate+* **Have**
- CL10. A waitlist size per class, and a cap on how many waitlists one client can be on. *unconfirmed* **Missing**
- CL11. Waitlist rules close to class time: a lock window, then either add the next person or text everyone and give the spot to the first who replies. *Accelerate+* **Partly**
- CL12. Who gets the freed spot: members before non-members, and only clients who have paid. **Partly**
- CL13. Standing weekly class reservations, made by staff for a client. *unconfirmed* **Partly**
- CL14. Booking without paying first, with a cap on unpaid bookings (a 3-class plan holds 3 future bookings). **Missing**
- CL15. Free classes, donation classes and classes for new clients only. *unconfirmed* **Partly**
- CL16. Who may sign up: members only, or clients who meet a prerequisite. **Have**
- CL17. Minimum and maximum age per class. *unconfirmed* **VAMP 8**
- CL18. Booking for family or another client (Family Accounts). *Accelerate+* **Have** (children with no email of their own: VAMP 25)
- CL19. Bringing a guest: the guest needs no account and is paid for from the client's passes or the membership's guest passes. **Partly**
- CL20. The studio cancels one class and emails the clients. *unconfirmed* **Partly**
- CL21. Themed classes: a special name or note for one date (new 6/30/2026). **Missing**
- CL22. Livestream and hybrid classes: a stream link on a class, emailed 30 minutes before. *add-on, from \$49 a month* **Missing**
- CL23. Add to calendar: a calendar attachment on emails. **Have**

**Courses, workshops and events (CE)**
- CE1. Courses and workshops: a named programme on set dates with its own description, organizer and image. **Have**
- CE2. Prices that belong to one course or one date. **Have**
- CE3. Picking single sessions of a course: open enrollment, drop-ins, and an overflow capacity. *overflow: unconfirmed* **Partly** (single dates of a series: VAMP 28)
- CE4. Joining a course after it has started, at a prorated price. *unconfirmed* **Have** (staff adding someone mid-run: VAMP 17)
- CE5. Course capacity and a waitlist. Mindbody's course waitlist is filled by hand. *unconfirmed* **Partly**
- CE6. Semesters, with a discount for registering for several courses. **VAMP: no**
- CE7. Payment plans for a course: a down payment, then instalments. *unconfirmed* **VAMP: no**
- CE8. Make-up sessions. **VAMP 18**
- CE9. One person pays for two places. **Have**
- CE10. Leaders and followers: balancing two roles in a partner course. *unconfirmed* **Missing**
- CE11. Course roster and sign-in sheet. **Have**
- CE12. Cancelling a course or one of its dates. **Have**

**Appointments and services (AP)**
- AP1. Service set-up: appointment types, each with a length and a price. **Have**
- AP2. A length, prep time, finish time and pay rate per staff member for each service. **Partly**
- AP3. Staff availability and unavailability. **Have**
- AP4. Buffer time between appointments. **Have**
- AP5. Booking grid: the step between start times, and keeping clients to the hour and half hour while staff book finer. *unconfirmed* **Partly**
- AP6. How far ahead and how late an appointment can be booked. **Missing**
- AP7. Add-ons a client can add to an appointment. **Have**
- AP8. Request to book: the client asks, and staff accept or decline. **Missing**
- AP9. Members-only services, with the membership sold in the same checkout (new 11/27/2025). **Partly**
- AP10. Choosing a provider, a gender preference, and suggested alternatives when a time is taken. **Partly**
- AP11. Recurring appointments. **VAMP 10**
- AP12. Automatic no-show, 10 minutes after the start. **Partly**
- AP13. A cancellation window for appointments. **Have**
- AP14. Late-cancel and no-show fees for appointments, flat or a percentage, with a card kept on file. *Accelerate+* **Partly**
- AP15. Deposits, and book now and pay at the visit. *deposits: unconfirmed* **Missing**
- AP16. Several services or several people in one checkout. **Have**
- AP17. Semi-private, duet and group appointments. *unconfirmed* **Missing**
- AP18. Appointment waitlist: ask for a time or the next opening, and get a text when one opens (new in 2025). **Missing**
- AP19. Staff move an appointment to another time. **Missing**
- AP20. Staff book and take payment for a client. **Have**

**Check-in and attendance (CK)**
- CK1. Staff class sign-in screen. **Have**
- CK2. Payment warnings at sign-in: colours for prepaid, nothing owed, and money owed or no valid pass. *unconfirmed* **Partly**
- CK3. Automatic sign-in of everyone who booked, for studios that don't take attendance. *unconfirmed* **Missing**
- CK4. Arrivals: checking in to the building with no class, for gym-style access. **Missing** (a paid door pass: VAMP 9)
- CK5. Self check-in on a desktop screen or a tablet app. **Missing**
- CK6. Barcode, key tag and member card scanning. *unconfirmed* **Missing** (QR codes on show tickets: VAMP 23)
- CK7. Clients check in from their own phone. *branded app; unconfirmed* **Missing**
- CK8. A missing-waiver flag on the roster. **VAMP 1** (built)
- CK9. Client alerts for staff: a red and a yellow alert on the client's record. **Partly**
- CK10. First-visit, birthday and milestone flags at sign-in (new 11/27/2025). **Missing**
- CK11. Progress and rank tracking at sign-in (formerly belt tracking). **VAMP 15**
- CK12. Unpaid visits tracked so payment can be collected later. *unconfirmed* **Partly**
- CK13. Visit states on the attendance record: signed in, late cancelled, missed, made up. **Partly**
- CK14. Stopping a client from booking when their autopay has failed. *unconfirmed* **Partly**
- CK15. Door access. *partner* **Missing**
- CK16. Check-in for appointments: arrived, then completed. **Have**

**Staff scheduling, rooms and resources (SR)**
- SR1. A teacher and assistants on each class; staff see their own schedule. **Have**
- SR2. Quick substitution of a teacher for one class. **Have**
- SR3. Substitute requests: ask several teachers by text, and the first to accept takes the class. *Ultimate; unconfirmed* **Partly**
- SR4. Staff unavailability blocks. **Have**
- SR5. Calendar sync for staff: Google Calendar and the phone's calendar. *unconfirmed* **VAMP 30** (two-way Google sync: VAMP: no)
- SR6. Closed business days: a date on which nothing new can be booked. **Partly**
- SR7. Mass cancel of classes, courses and appointments. It emails nobody. *unconfirmed* **Partly**
- SR8. Rooms. *Accelerate+* **Have**
- SR9. Warnings when a teacher or a room is double-booked. **Partly**
- SR10. Resources a service needs, such as a room or equipment. *Accelerate+* **VAMP 20**
- SR11. Pick-a-Spot: room layouts with numbered spots that clients choose. *Accelerate+* **Missing**
- SR12. One calendar showing classes and appointments together. **Partly**

**Passes, memberships and contracts (PM)**

Mindbody calls anything that pays for visits a "pricing option" (here: a pass) and anything that bills on a schedule a "contract" (here: a membership).

- PM1. Drop-in passes: one visit, with an in-person price and a separate online price. **VAMP 28**
- PM2. Class packs: a set number of visits that last a set time. **VAMP 9**
- PM3. Unlimited passes for a set time. **Have**
- PM4. A pass starts on the sale date or on the first visit, and lasts a number of days or months. *unconfirmed* **Partly**
- PM5. Staff change a pass after it's sold: move its dates or the visits left. *unconfirmed* **Missing**
- PM6. Intro offers: one per client, for new clients only or for everyone. *unconfirmed* **Missing** (the same gap as CL15 and MP3)
- PM7. An online price, an in-person price, and a "sell online" switch on every pass. **Partly**
- PM8. Member prices and members-only items. *unconfirmed* **Have** (staff prices through roles: VAMP 27)
- PM9. A different price depending on which staff member gives the service. **Missing**
- PM10. Visit limits on a pass or membership, such as four a week. *unconfirmed* **Missing** (a set number of visits a month: VAMP 9)
- PM11. Sharing a pass or membership with family. *unconfirmed* **Have**
- PM12. Guest passes and bringing a guest. *add-on (branded app)* **Partly** (the same as CL19)
- PM13. Paying for someone else, and moving a sale to another account. *unconfirmed* **Have**
- PM14. Packages: passes, products, gift cards and credit sold as one bundle at a discount. *unconfirmed* **Partly**
- PM15. A month-to-month membership that renews by itself. **Have**
- PM16. Billing schedules: every N weeks, months or years, on the sale date, the 1st, the 15th or a chosen day. *unconfirmed* **Partly**
- PM17. Fixed terms, a minimum commitment, and a switch for auto-renewal. **Missing**
- PM18. Sign-up fees, deposits and ending fees. *unconfirmed* **Missing**
- PM19. A later start date, and proration at sign-up. *unconfirmed* **Have**
- PM20. First or last month free, a promotional price for the first few payments, and promo codes on memberships. *unconfirmed* **Partly**
- PM21. Pre-sale memberships sold before a studio opens, with one opening date that can move. **Partly**
- PM22. Upgrading or downgrading a membership. *unconfirmed* **Have**
- PM23. Freezing a membership: by reason, with a set length, an optional fee and a cap per year. Staff only. *unconfirmed* **Missing**
- PM24. Clients cancel online, where the studio allows it and only in some US states (new July 2025). *unconfirmed* **Have**
- PM25. Staff end a membership with a reason code. *unconfirmed* **Partly**
- PM26. Renewal notices 15 days ahead with the amount and a cancel link, and cancellation emails (new 8/25/2025). **Partly** (the same gap as MS7)
- PM27. Failed payments: a retry every day for a set number of days, with an email after each try. *unconfirmed* **Partly**
- PM28. Card updater: new card numbers fetched automatically. *add-on, about \$1 per updated card* **Partly**
- PM29. Agreement terms the client accepts at purchase by typing their name, with the signed copy kept. *unconfirmed* **Missing**
- PM30. Managing one member's billing: the schedule, a one-off charge, a different amount, the card. *unconfirmed* **Partly**
- PM31. Price list tools: a pricing screen and one-click duplicate (new in 2026). **Have**

**Selling, checkout and discounts (SL)**
- SL1. A front-desk sale screen that sells anything to a named client, with saved tickets and the staff member credited. *unconfirmed* **Partly**
- SL2. Sales with no client record. *unconfirmed* **Missing** (guest checkout for show tickets: VAMP 23)
- SL3. One sale split across several payment methods. *unconfirmed* **Partly**
- SL4. Cash, cheque and payment methods the studio defines. *unconfirmed* **Missing**
- SL5. A discount typed in at the desk, as a percentage or an amount. *unconfirmed* **Partly**
- SL6. Promo codes: a percentage or amount off between two dates, with a total-use cap, limited by category or pass. *Accelerate+* **Partly**
- SL7. Rules for how discounts combine. Only one kind applies to an item. *unconfirmed* **Have**
- SL8. Early-bird prices between two dates. *unconfirmed* **Have**
- SL9. Dynamic pricing: class prices that move with demand between a floor and a ceiling. **Missing**
- SL10. Sales tax: up to five rates per location, set per item, with tax-inclusive prices. *unconfirmed* **Missing**
- SL11. Revenue categories on every item. **Missing** (income by product kind: VAMP 14)
- SL12. Receipts by email and on paper, with wording the studio edits. *unconfirmed* **Partly**
- SL13. Refunds and voids of any sale, to the card or to account credit. *unconfirmed* **Partly**
- SL14. Returns and exchanges of goods, back into stock. *unconfirmed* **Missing**
- SL15. Chargebacks: a disputes tool to accept or challenge each one. *unconfirmed* **Missing**
- SL16. Money owed: a client's account can go negative, and unpaid visits are settled later. *unconfirmed* **Missing** (the same gap as CK12)
- SL17. Online cart and checkout. **Have**
- SL18. Tips. *unconfirmed* **Missing** (the same as SF25)
- SL19. Cash drawer and end-of-day closeout. *unconfirmed* **Missing** (the same as RP2)
- SL20. Payment plans: paying in instalments. *unconfirmed* **VAMP: no**
- SL21. Rewards points used as payment. *unconfirmed* **Missing** (points as a kind of pass: VAMP 9)

**Retail and gift cards (RT)**
- RT1. Retail product records: cost price, supplier, maker, categories and barcode. **Partly** (merchandise: VAMP 24)
- RT2. Sizes and colours. **VAMP 24**
- RT3. Barcodes on products, passes and clients, scanned at the till. *unconfirmed* **Missing**
- RT4. Stock levels, reorder levels, counts and corrections. **VAMP 24**
- RT5. Suppliers and purchase orders, with an order built from everything below its reorder level. *unconfirmed* **Missing**
- RT6. Moving stock between locations. *unconfirmed* **Missing**
- RT7. Selling goods online, for pickup. **VAMP 24** (shipping: VAMP: no)
- RT8. Gift cards sold at the desk, each with its own number. *unconfirmed* **Partly**
- RT9. E-gift cards bought online: the buyer picks a design, an amount, a message and a delivery date. **Missing**
- RT10. Physical gift cards from outside card companies. *partner* **Missing**
- RT11. Reloading a gift card. *unconfirmed* **Partly**
- RT12. Checking a gift card's balance. **Have**
- RT13. Spending a gift card online and at the desk. *unconfirmed* **Have**
- RT14. Gift value loaded straight into someone's account. *unconfirmed* **Partly**
- RT15. Account credit: sold, given and spent. *unconfirmed* **VAMP 4** (built)

**Payment processing (PY)**
- PY1. Built-in card processing (Mindbody Payments, which runs on Stripe), with a portal for bank details, payouts and disputes. **Have**
- PY2. A choice of processor. **VAMP 13** and **VAMP 26**
- PY3. Processing rates: not published, quoted in a demo. **Have** (our studios pay Square directly, at Square's published rates)
- PY4. Cards kept on file. **Have**
- PY5. Bank debit (ACH) for memberships. *unconfirmed* **Missing**
- PY6. Apple Pay and Google Pay online. **Missing**
- PY7. Pay later with Klarna. The studio pays 4.99% plus 30¢. *partner* **Missing**
- PY8. Card readers at the desk. **Missing**
- PY9. Tap to Pay on a staff member's phone, 15¢ a tap. *unconfirmed* **Missing**
- PY10. Passing the card fee on to the client (new 11/25/2026). **VAMP: no**
- PY11. Payouts, and matching them to the bank. **Missing** (the same as RP3)
- PY12. Card security, fraud review, and the extra bank check European cards need. **Partly**
- PY13. Local payment methods in 40 countries, and other currencies. **Missing** (the same as PL19)
- PY14. Business financing: cash advances repaid from sales (Mindbody Capital). *partner* **Missing**

**Client records, forms and leads (CR)**
- CR1. Standard profile fields: names, three phone numbers, address, birthday, gender, home location, and six message opt-ins. **Partly** (birth date: VAMP 8)
- CR2. Emergency contact on the profile. *unconfirmed* **Partly**
- CR3. Client photo. *unconfirmed* **Partly**
- CR4. A client ID number the studio sets, a barcode and a locker number. *unconfirmed* **Missing**
- CR5. The studio chooses which profile fields are required. *unconfirmed* **Missing**
- CR6. Custom fields: any number of date, number or text fields per client. *unconfirmed* **Missing**
- CR7. Client indexes and client types: labels on clients (student, senior, veteran) that staff or a class can assign, with a bulk tool. *unconfirmed* **Missing**
- CR8. Red and yellow alerts that staff write on a client and see at check-in. *unconfirmed* **Partly** (the same gap as CK9)
- CR9. A staff-only notes box on the client. It has no date or author. *unconfirmed* **Missing**
- CR10. Contact logs: a dated record of each call or conversation, with a follow-up date and a reminder to the staff member. *unconfirmed* **Missing**
- CR11. Client documents: files uploaded to a profile, 4 MB each. **Missing**
- CR12. "Referred by": how the client heard about the studio, from a list the studio edits. *unconfirmed* **Missing**
- CR13. Relationships between clients, and "Pays For", where one client always pays for another. *unconfirmed* **Partly**
- CR14. Family accounts: one login books and pays for dependents. **VAMP 25**
- CR15. Merging duplicate clients. **VAMP 12**
- CR16. Deactivating and reactivating a client. *unconfirmed* **Missing**
- CR17. Client search with filters, saved lists that refresh themselves, and bulk changes. **Partly**
- CR18. Staff view of one client: billing details, purchases, payments and visits. **Partly**
- CR19. Birthday and first-visit prompts for staff. **Missing** (the same gap as CK10)
- CR20. The client's own account: profile, saved card, bookings, and ending a membership online where the studio allows it. **Have**
- CR21. Client sign-in with email and password, a confirmation code, and a lock after wrong passwords. **Have**
- CR22. Sign-in with a one-time code and no password (new 11/25/2026). **Missing**
- CR23. Staff tools for a client who can't sign in (new 5/30/2026). **Missing**
- CR24. Liability waiver, signed online or at the desk. **VAMP 1** (built)
- CR25. Waivers and forms that expire after a set time, with automatic reminders to sign again (new 10/25/2026). **Partly**
- CR26. A form builder: intake, consent and staff-only forms, sent by hand, to new clients, or with a booking. *unconfirmed* **Missing**
- CR27. Signatures, initials beside single clauses, and the signed copy stored on the profile. **Partly**
- CR28. Form answers that fill in and update the profile (new 10/25/2026). **Missing**
- CR29. SOAP notes: treatment notes tied to an appointment. *Accelerate+* **Missing**
- CR30. Progress notes, formula notes and appointment notes written by staff. *unconfirmed* **Missing**
- CR31. Health-information rules: Mindbody signs the agreement a medical practice needs before storing health data. **Missing**
- CR32. Lead Management: a sales board with stages and a timeline for each lead. *Ultimate* **Missing**
- CR33. Follow-up tasks on a lead, assigned to a staff member, with a daily digest. *Ultimate* **Missing**
- CR34. Rules that move leads between stages or create tasks. *Ultimate* **Missing**
- CR35. Lead capture with the source recorded: Google Ads forms, sign-up forms, a website widget. *Ultimate* **Missing**
- CR36. The older prospect tools: a prospect flag with stages, sales reps, and a sales-by-rep report. *being retired* **Missing**

**Staff, permissions and payroll (SF)**
- SF1. Staff profile details: contact details, employment dates, a staff ID, private notes, a schedule nickname and a contractor flag. **Partly**
- SF2. Public staff bios and photos. **Have**
- SF3. A login for every staff member, with no charge per person. **Have**
- SF4. One owner login that permissions don't apply to, with owner-only settings. *unconfirmed* **Partly**
- SF5. Permission groups the owner creates, copies and edits. Each staff member gets exactly one. *Accelerate+ (sources disagree)* **Partly**
- SF6. Fine-grained permissions in eleven areas, such as view or edit a client, export reports, merge clients. *Accelerate+ (sources disagree)* **Partly**
- SF7. Limiting staff sign-in to a list of internet addresses. *unconfirmed* **Missing**
- SF8. A second sign-in step for staff, using an authenticator app. *unconfirmed* **Missing**
- SF9. Password rules (eight characters, letters and numbers), self-service reset, and "sign out on all devices". *unconfirmed* **Partly**
- SF10. Single sign-on for large groups, by agreement. **Missing**
- SF11. Entry Logs report: which clients and staff signed in. *unconfirmed* **Partly**
- SF12. Staff Activity report: who opened sensitive reports. *unconfirmed* **Missing**
- SF13. Change logs on a few features. Mindbody has no general "who changed what" record. **Partly**
- SF14. Staff told about bookings, cancellations and schedule changes, by email, text and push. **Partly** (the same gap as MS8)
- SF15. Time clock: clock in and out against a named task. *unconfirmed* **VAMP 5** (built, not merged)
- SF16. Hourly pay rates that differ by task. *unconfirmed* **Missing** (one hourly rate per person or role: VAMP 5)
- SF17. Class pay: a flat amount per class. *unconfirmed* **VAMP 5**
- SF18. Class pay: an amount per client in the class. *unconfirmed* **Partly**
- SF19. Class pay: tiers by attendance, up to five ranges. *unconfirmed* **Partly**
- SF20. Class pay: a percentage of the class's revenue. *unconfirmed* **Missing** (a percentage for service sessions: VAMP 5)
- SF21. Bonus pay, a rate for a class nobody signed up for, and a rule for pay when a client misses. *unconfirmed* **Missing**
- SF22. Assistant pay. *unconfirmed* **Missing**
- SF23. Appointment pay rates per staff member. *unconfirmed* **VAMP 5**
- SF24. Commission on product and pass sales, per item or per staff member. **Missing**
- SF25. Tips, with a choice of whether they go through payroll. *unconfirmed* **Missing**
- SF26. Payroll report: what each staff member is owed. Mindbody works out the amounts but doesn't run payroll. **VAMP 5**
- SF27. Payroll export to a spreadsheet. **VAMP 5**
- SF28. Payroll files laid out for ADP, Paychex or Exact. It's a file sent by email, not a live link. *unconfirmed* **Missing**
- SF29. Payroll partner products (Paychex, Equifax). *partner* **Missing**
- SF30. The staff phone app, free on every plan. **Partly** (the same as AW4)

**Data import and export (DT)**
- DT1. Data conversion service: Mindbody's team moves a new customer's data in. "Fees may apply", and it needs at least 200 records of each kind. *unconfirmed* **Missing**
- DT2. Importing client contact records. *unconfirmed* **Missing**
- DT3. Importing gift card balances and remaining classes. *unconfirmed* **Missing**
- DT4. Importing attendance history and future appointments. *unconfirmed* **Missing**
- DT5. Importing stored card details from the previous provider. *unconfirmed* **Missing**
- DT6. Self-serve file import. Mindbody has none for client data, only for marketing lists (new 10/25/2026). **Missing**
- DT7. Exporting any report to Excel, with a permission for who may. **Partly** (CSV downloads: VAMP 2, built; money reports: VAMP 14)
- DT8. Exporting the client list. **VAMP 2** (built)
- DT9. A full data export, offered only to a studio that is cancelling, within 25 to 30 days. Whole site only; it leaves out client forms and signed waiver copies. *unconfirmed* **Missing**
- DT10. Stored cards handed to another card processor on leaving, never to the studio itself. *unconfirmed* **Partly**
- DT11. Written terms on who owns the data and how long it stays available after cancelling (30 days). **Missing**
- DT12. Privacy requests: a client asks to see, move or erase their data, and the studio approves or denies. *unconfirmed* **Missing**

**Messaging and marketing (MS)**
- MS1. Booking confirmation and cancellation emails, unlimited. **Have**
- MS2. Reminder emails before a booking. **Partly**
- MS3. Text confirmations, reminders and waitlist texts. *Accelerate+* **Missing**
- MS4. WhatsApp confirmations and reminders (new in 2026; not confirmed for the US). **Missing**
- MS5. Automatic email set-up: the studio chooses which automatic emails go out and edits them. *unconfirmed* **Partly**
- MS6. Client message preferences: email, text or both for each kind of message. *unconfirmed* **Partly**
- MS7. Renewal notices: an email 15 days before a membership renews, built for California's rules. **Partly**
- MS8. Staff alerts on their phones for new bookings, cancellations and schedule changes. **Partly**
- MS9. Automatic push notifications to clients when a class or appointment changes. *add-on (branded app)* **Partly** (home-screen install: VAMP 16)
- MS10. One-off email and text campaigns. *Ultimate, or add-on* **Missing**
- MS11. Journeys: automatic message sequences started by a visit, a sales stage or a lapse. *Ultimate, or add-on* **Missing**
- MS12. Welcome and first-visit follow-up messages. *Ultimate, or add-on* **Partly**
- MS13. Win-back messages for lapsed clients. *Ultimate, or add-on* **Missing**
- MS14. Birthday, anniversary and milestone messages. *Ultimate, or add-on* **Missing**
- MS15. A drag-and-drop campaign editor, ready-made templates and A/B tests. *Ultimate, or add-on* **Missing**
- MS16. Segments and smart lists: saved groups of clients by visits, purchases and membership that keep themselves up to date. *Ultimate, or add-on* **Missing**
- MS17. List growth: sign-up forms, pop-ups, QR codes and uploading a subscriber list. *Ultimate, or add-on* **Missing**
- MS18. Campaign results: opens, clicks, opt-outs, and bookings and revenue traced back to a message. *Ultimate, or add-on* **Missing**
- MS19. Message allowances and a usage screen: unlimited email, 5,000 marketing texts per billing cycle. *Ultimate, or add-on* **Missing**
- MS20. Consent and opt-out handling for marketing messages (reply STOP; consent records). **Partly**
- MS21. The older in-house Marketing Suite, still running for accounts not yet moved to the new one. *being retired* **Missing**
- MS22. Limited-time promotions, and "Boost" offers to fill slow classes. *being retired* **Partly**
- MS23. Marketing links that open one offer, appointment or class, with a copy-link button (new in 2026). **Partly**
- MS24. A contact form for the website; on the top plan, leads captured from sign-up forms, chat and Google Ads. *lead capture: Ultimate* **Missing**
- MS25. Connections to outside email tools: Klaviyo, Constant Contact, ActiveCampaign and others. *partner* **Missing**

**AI tools (AI)**
- AI1. AI Concierge: an assistant that answers clients by text and web chat at any hour (new 7/8/2026). *Ultimate; add-on on Accelerate* **Missing**
- AI2. A text back to anyone whose call was missed. *Ultimate; add-on on Accelerate* **Missing**
- AI3. Booking, moving and cancelling inside the chat. *Ultimate; add-on on Accelerate* **Missing**
- AI4. The assistant records each enquiry as a lead. *Ultimate; add-on on Accelerate* **Missing**
- AI5. Hand-off to staff, and one shared inbox for every conversation. *Ultimate; add-on on Accelerate* **Missing**
- AI6. Tone and brand-voice settings, and control over specific answers. *Ultimate; add-on on Accelerate* **Missing**
- AI7. Messenger ai, the earlier assistant: chat on Facebook, mass texts, selling passes by text. *being retired* **Missing**
- AI8. AI-written campaign text and send times. *Ultimate, or add-on* **Missing**
- AI9. An AI helper that answers staff questions about the software. *unconfirmed* **Missing**
- AI10. AI agents from 12 partner companies. *partner* **Missing**
- AI11. Class recommendations worked out from a client's history. *being retired* **Partly**

**Referrals, loyalty and reviews (RF)**
- RF1. Referral rewards: a personal code, and both people get account credit after the friend's first purchase (new 9/25/2026). *add-on (branded app)* **Missing**
- RF2. Tracked referral links. **Missing**
- RF3. The older referral programme, with different rewards for a first and a later referral. *being retired; unconfirmed* **Missing**
- RF4. Inviting a friend and booking for guests. *add-on (branded app)* **Partly** (guest checkout for show tickets: VAMP 23)
- RF5. Achievements, visit streaks and milestones shown to the client. *add-on (branded app)* **Missing** (skill progress: VAMP 15)
- RF6. Points and rewards. Mindbody has none of its own. *partner: Perkville, \$159 to \$259 a month* **Missing** (a points ledger: VAMP 9)
- RF7. Star ratings and written reviews in the Mindbody app. **Missing**
- RF8. Replying to reviews, flagging them, and a ratings report. **Missing**
- RF9. Messages that ask for a review. *Ultimate; partners* **Missing**
- RF10. Feedback surveys and a recommend-us score. *being retired; unconfirmed* **Missing**
- RF11. Sharing to social media from the app, and links to the studio's social pages. *add-on (branded app)* **Partly**

**Marketplace and distribution (MP)**
- MP1. A listing in the Mindbody consumer app and web marketplace, where over 3 million users search for studios. **Missing**
- MP2. Listing rules: cards taken through Mindbody, online booking switched on, a complete profile. **Missing**
- MP3. Intro offers for new clients, one per client. **Partly**
- MP4. Promoted intro offers: paid placement in the app, charged only when a client books. **Missing**
- MP5. Last-minute deals, and prices that move with demand, shown to shoppers in the app (US only). **Missing**
- MP6. The new-client fee: 20% of a new client's first purchase, capped at \$30. A charge, not a feature. **Missing**, on purpose
- MP7. Daily payouts net of fees, a client-acquisition dashboard and a fees report. **Missing**
- MP8. The Affiliate Network: the studio's classes sold on Google, FitOn Health and Tivity Health for a fee per sale. **Missing**
- MP9. Reserve with Google: a Book button on the studio's Google listing. **Missing**
- MP10. ClassPass: the schedule syncs by itself and reservations update live. **Missing**
- MP11. ClassPass tools that decide how many spots to release and at what price. *unconfirmed* **Missing**
- MP12. ClassPass payouts for attended reservations. *unconfirmed* **Missing**
- MP13. The ClassPass revenue guarantee: twice the shortfall if revenue doesn't rise in 90 days. **Missing**
- MP14. Wellhub (formerly Gympass): bookings and check-ins from company-paid members. *partner* **Missing**
- MP15. EGYM Wellpass and other corporate wellness networks. *partner* **Missing**
- MP16. A booking tab on the studio's Facebook page, and deal sites such as Groupon. *deal sites: partner* **Missing** (a schedule other sites can show: VAMP 29)

**Branded app, web tools and websites (AW)**
- AW1. A branded phone app, built by Mindbody and published in the app stores under the studio's name. *add-on, about \$249 a month* **Missing** (home-screen install: VAMP 16)
- AW2. Booking and buying in the app. *add-on (branded app)* **Partly**
- AW3. Push messages the studio writes and sends to everyone with the app. *add-on (branded app)* **Missing**
- AW4. A staff phone app (the Mindbody Business app). **Partly**
- AW5. A schedule widget for the studio's own website. **VAMP 29**
- AW6. An appointment booking widget. **Partly**
- AW7. Staff profile and account sign-up widgets. **Partly**
- AW8. Buying on the page: membership and gift-card widgets, and a pricing page (new 9/2026). **Partly**
- AW9. A snippet that puts any of the widgets into Squarespace, Wix or WordPress. **Missing** (the schedule: VAMP 29)
- AW10. Widget styling, 22 languages and several currencies. **Partly**
- AW11. Web checkout: a new cart, sign-in by a one-time code, Google Pay (2026). **Partly** (Google sign-in: VAMP 22)
- AW12. Visitor tracking: Google Analytics, Google Tag Manager and Meta Pixel on the widgets (new 2026). **Missing**
- AW13. Hosted links that open one booking or purchase page. **Have**
- AW14. A website that Mindbody builds and hosts for the studio (new 9/25/2026). **Have**
- AW15. Editing that website. The studio can't; changes are requested once a quarter. **Have**
- AW16. Search-engine set-up: page descriptions, business markup, and a file for AI crawlers. **Partly**
- AW17. Outside website and app builders. *partner* **Missing**

**Video and virtual (VD)**
- VD1. Livestream classes. *add-on, from \$49 a month* **Missing**
- VD2. A video-on-demand library. *add-on, \$99 a month* **Missing**
- VD3. A paywall: which passes and memberships may watch, and single paid views. *add-on; unconfirmed* **Missing**
- VD4. Virtual classes listed in the consumer app. **Missing**
- VD5. Mindbody Flex: a studio's virtual classes sold to other app users. *status unknown* **Missing**
- VD6. Streaming partners such as ZoomConnect. *partner, \$69 a month* **Missing**
- VD7. FitMetrix: heart-rate tracking and leaderboards. *being retired* **Missing**
- VD8. Performance-tracking partners. *partner* **Missing**
- VD9. Client ranks and progress tracking. **VAMP 15**
- VD10. Challenges and leaderboards. *partner* **Missing**

**Reports and analytics (RP)**

Most of Mindbody's older reports are known only by the title of a help article, so their detail is *unconfirmed* throughout this area.

- RP1. Sales reports by product, category, service, staff member and room, with best sellers and year-on-year figures. **Partly** (income by payment method and product kind: VAMP 14)
- RP2. Daily closeout by payment type, and cash-drawer counts. **Missing** (a day's totals by payment method: VAMP 14)
- RP3. Card payment, settlement and payout reports, with deposits matched to the bank statement. **Missing**
- RP4. Sales tax report. **Missing**
- RP5. Returns, voids and refunds reports. **Partly**
- RP6. Gift card, promotion and account balance reports. **Partly**
- RP7. Revenue per class and per visit. **Partly**
- RP8. Autopay reports: upcoming charges, declines and expiring cards. **Partly**
- RP9. Membership reports: new members, past due, growth, contracts ending. **Partly**
- RP10. Attendance, no-show and cancellation reports. **Have**
- RP11. Class fill and schedule-use reports. **Have**
- RP12. Client list reports: phone book, mailing list, clients with a given pass, clients without a waiver. **Partly** (the same gap as CR17)
- RP13. First visit, last visit, lapsed-client and retention reports. **Missing**
- RP14. Marketing, referral and lead reports, with an intro-offer dashboard (new 6/30/2026). **Missing**
- RP15. Staff and payroll reports. **VAMP 5** (built, not merged)
- RP16. Retail and stock reports: stock on hand, cost of goods, sales by supplier. **Missing** (merchandise with stock counts: VAMP 24)
- RP17. Appointment reports: provider performance, time-of-day patterns, no-show trends. **Missing**
- RP18. Audit and activity logs. **Partly** (the same gap as SF11 to SF13)
- RP19. Analytics dashboards with filters, drill-down and two locations side by side (released from 1/30/2025). **Partly**
- RP20. A weekly AI summary of what changed and why, by email. Questions in plain words are "coming soon". **Missing**
- RP21. Clients at Risk: a list of clients likely to stop coming, with the revenue at stake (new 9/22/2026). **Missing**
- RP22. Big Spenders: the top spenders over a date range. **Missing**
- RP23. Comparing a studio with similar businesses, from data across 110,000 venues. *Accelerate+* **Missing**
- RP24. Revenue forecasts and goals. **Partly**
- RP25. Reports emailed on a schedule. Documented for only two reports. **Missing**
- RP26. Report downloads as CSV, PDF and sometimes Excel, and printing. **Partly** (the same as DT7)
- RP27. Saved views and favourite reports. **Missing**
- RP28. Data history and freshness: analytics go back to 2021 and refresh about once a day. **Have**
- RP29. Data Mart: a feed for business-intelligence tools. Price not published. **Missing**
- RP30. Custom reports. A paid service; Mindbody has no report builder a studio can use itself. *enterprise* **VAMP 31** (a placeholder)

**Multiple locations, franchise and enterprise (ML)**
- ML1. Several locations in one site: shared clients and staff, a home location per client, a sale location per sale. Each location pays the plan price. **Partly**
- ML2. Separate sites linked as one organization, with client lookup and profile sync between them. *enterprise* **Missing**
- ML3. Memberships and passes used at other locations, with fees settled between locations. *enterprise* **Partly**
- ML4. Different prices at different locations. **Missing**
- ML5. A head-office dashboard that pushes prices, products, classes and promotions to many sites. *enterprise* **Missing**
- ML6. Template set-up for new locations. *enterprise* **Partly**
- ML7. Head-office, regional and location roles. *enterprise* **Partly**
- ML8. Franchise fees and royalties, worked out and collected. *enterprise* **Missing**
- ML9. Reports rolled up across locations. **Partly**
- ML10. Time zone per location. **Have**
- ML11. Single sign-on for staff. *enterprise* **Missing** (the same as SF10)
- ML12. An enterprise agreement: service levels, a named account manager, phone support. *enterprise* **Terms**
- ML13. White-label products and custom development for large brands. *enterprise* **Partly**
- ML14. Kite, a separate product for franchisors with several brands (launched 4/21/2026). **Missing**

**API, webhooks and integrations (DV)**
- DV1. A public API: about 150 operations over appointments, classes, clients, sales and staff. No report data. **Missing**
- DV2. API keys, owner approval of each integration, and a developer portal. **Missing**
- DV3. API usage fees, billed to the developer per call. Two published rate cards disagree. **Missing**
- DV4. API rate limits, a test sandbox and usage rules. The rules forbid use in a competing product. **Missing**
- DV5. Webhooks: about 40 event types pushed to outside software. **Missing**
- DV6. Partner network APIs for approved marketplaces. **Missing**
- DV7. An integrations store: 103 products in 16 categories, each billed by its maker at \$65 to \$260 a month. *partner* **Missing**
- DV8. Accounting connectors for QuickBooks and Xero. *partner, \$65 a month* **Missing** (an income report a bookkeeper can enter: VAMP 14)
- DV9. Payroll provider connectors. *partner* **Missing** (the same as SF28 and SF29)
- DV10. Door access control. *partner* **Missing** (the same as CK15)
- DV11. Email, text and CRM connectors. *partner* **Missing** (the same as MS25)
- DV12. Loyalty, referral and review products. *partner, from \$159 a month* **Missing** (the same as RF6 to RF9)
- DV13. Streaming and on-demand video products. *partner, \$69 a month* **Missing** (the same as VD1 and VD2)
- DV14. Website builders and online shop connectors. *partner* **Missing** (a schedule other sites can show: VAMP 29)
- DV15. Wearables and performance tracking. *partner* **Missing** (the same as VD7)
- DV16. Visitor analytics and ad tracking tags on the booking pages (new 8/30/2026). **Missing** (the same as AW12)
- DV17. Automation connectors. Zapier isn't one of them. *partner* **Missing**
- DV18. Calendar connectors and feeds. *partner* **Have** for members; a feed per instructor and room is **VAMP 30**; two-way sync is **VAMP: no**
- DV19. Other store categories: financing, insurance, collections, tax filing, health-account payments, lobby screens. *partner* **Missing**

**Staff app and hardware (HW)**
- HW1. The staff phone app. **Partly** (the same as AW4)
- HW2. Running classes and appointments from a phone. **Have**
- HW3. Selling and taking payment from a phone: products, memberships, gift cards, split payments, tips. *unconfirmed* **Partly**
- HW4. Client records, photos, documents and waiver signing on a phone. **Partly** (the same gaps as CR3, CR11 and CR18)
- HW5. Reports on a phone. **Have**
- HW6. Push alerts to staff (new 5/30/2026). **Missing** (the same as MS8)
- HW7. Barcode scanners, key tags and label printers. *unconfirmed* **Missing** (the same as CK6)
- HW8. Receipt printers and cash drawers. *unconfirmed* **Missing**
- HW9. A tablet as a self check-in station. **Missing** (the same as CK5)
- HW10. Runs in a web browser, with nothing to install. **Have**

**Platform, support and terms (PL)**
- PL1. Four plans (Starter, Accelerate, Ultimate, Enterprise), with features switched on by plan. **Missing**
- PL2. Published prices: only the \$79 floor. Everything above it is by quote. **Terms**
- PL3. Guided onboarding with a specialist, about 30 days for one location, no fee. **Terms**
- PL4. A data transfer service when joining. "Fees may apply." **Terms** (the tool it needs is DT1 to DT6)
- PL5. Support by phone, chat and email, said to be around the clock. No response time is promised. **Terms**
- PL6. An AI assistant inside the product that answers staff how-to questions. **Missing** (the same as AI9)
- PL7. A help library, courses, a certificate, an owner community and a monthly product-updates feed. **Missing**
- PL8. Account managers: a success manager after go-live; a technical one by the hour. *add-on* **Terms**
- PL9. Contract length: 12, 24 or 36 months, renewing automatically, with no cancelling mid-term. **Terms**
- PL10. Price changes: fees can rise at each renewal, with no cap. **Terms**
- PL11. Data access when leaving: 30 days, and a paid full export. **Terms** (the tool it needs is DT9)
- PL12. A public status page with incident history. **Missing**
- PL13. An uptime promise: 99.9% a year, paid in free months. **Terms**
- PL14. Security certificates: HITRUST, SOC 1 and card-industry attestations, on request. **Terms**
- PL15. Security controls in the product: encryption, backups, monitoring, staff permissions. **Partly**
- PL16. A position on health-data rules. **Missing** (the same as CR31)
- PL17. Accessibility. No statement or conformance claim was found for Mindbody. **Partly**
- PL18. Languages: six for staff; 22 for booking pages on Ultimate (new 6/30/2026). **Missing**
- PL19. Currencies, countries and regional tax rules. **Missing**
- PL20. Three hosting regions and data-protection terms for Europe. **Missing**

## 3. Mindbody features we already support

Paths that start with `ui/` are under `ui/src/app/`. The rest are under `server/knottyyoga_server/src/`.

**Scheduling and check-in**

| ID | Mindbody feature | What we have | Where |
|---|---|---|---|
| CL1 | Repeating class schedule | A class has dated runs. Each run has schedule versions with weekly slots (day, time, length, room, instructor, co-instructors, capacity), and a new version can copy an old one's slots. Slots repeat weekly only; other patterns were turned down earlier. | `db_schema/class_schedule_slots.h` |
| CL2 | Class catalog | Class pages with a description, photos, coloured tags with a filter, skill levels and a sort order. | `db_schema/classes.h` |
| CL7 | Clients cancel their own booking | The person booked, or whoever paid, cancels from their account and sees the refund first. Refunds follow tiers by hours before the start and can go to store credit. There's no switch to turn self-cancelling off for one product. | `endpoints/cancel_booking.cpp` |
| CL9 | Self-filling waitlist | A sold-out workshop or event has a waitlist, paid up front. A cancellation promotes the first in line and emails them. Anyone never promoted is refunded in full. Every studio gets this; Mindbody needs Accelerate. | `business_logic/scheduling/booking_helper.h` |
| CL16 | Who may sign up | Requirement groups of membership permissions and skills per class, skills that need an instructor's approval, "prepares for" links between classes, and a logged staff override at check-in. | `business_logic/scheduling/class_access_helper.h` |
| CL18 | Booking for someone else | Every booking page asks who it's for: me, a contact who accepted sharing, or someone invited by email. Payer and attendee are kept apart. | `ui/shared/components/book-for-selector/` |
| CL23 | Add to calendar | Confirmation and cancellation emails carry a calendar file. Each member also has a private calendar feed of planned classes and paid bookings. | `business_logic/scheduling/personal_ical_feed_helper.h` |
| CE1 | Courses and workshops | A class series is a named run with dates and weekly slots, a workshop is made from one form, and an event can have any number of sessions. A run can set a minimum number of attendees and a decide-by date. | `db_schema/class_series_instances.h` |
| CE2 | Prices for one course or date | A series has its own per-session price, an event session can override the event's price, and prices can differ by membership tier. | `business_logic/scheduling/class_series_helper.h` |
| CE4 | Joining after the start, prorated | A run can allow mid-run sign-ups. The member pays the per-session price for the sessions left. | `business_logic/scheduling/class_series_helper.h` |
| CE9 | One person pays for two places | A payer books for themselves and then for someone else, by contact or by email invitation. | `ui/shared/components/book-for-selector/` |
| CE11 | Roster and sign-in sheet | The check-in roster starts with the paid bookings, events have attendee and payment views, and staff can add walk-ins. | `business_logic/scheduling/class_checkin_helper.h` |
| CE12 | Cancelling a course or a date | Staff cancel a whole run or one date. Each person is refunded their share and emailed. A run below its minimum cancels and refunds itself. | `business_logic/scheduling/class_series_helper.h` |
| AP1 | Service set-up | Services with variants (a length and a price each), provider types that say who can perform them, a public service list and a provider directory. | `db_schema/product_variants.h` |
| AP3 | Staff availability | Weekly schedule templates per provider, dated availability, and blocked dates for one provider or the whole location. | `db_schema/provider_availability.h` |
| AP4 | Buffer time | Studio-wide set-up, tear-down and walk-in buffers with per-provider overrides, an automatic lunch break in a long shift, and a limit on unusable gaps. | `business_logic/scheduling/service_availability_helper.h` |
| AP7 | Add-ons | Add-on suggestions at booking, with bundle discounts. Staff can extend a session at check-in for the price difference. | `business_logic/payment/addon_helper.h` |
| AP13 | Cancellation policy for appointments | The same tiered refund policy as events, with a refund preview. A client whose provider changes gets a free cancel. | `business_logic/scheduling/booking_helper.h` |
| AP16 | Several services or people in one checkout | The cart holds several bookings, each for the buyer or someone else, and pays for them in one order. | `business_logic/scheduling/cart_checkout_helper.h` |
| AP20 | Staff book and take payment | The staff check-in page has a Walk-In Booking panel: pick a customer, a service or event and a time, then Book and Pay. It works for an administrator only, because the server lets nobody else pay for another person (read in `endpoints/cart_checkout.cpp`, not tried). | `ui/pages/staff/check-in/` |
| CK1 | Staff class sign-in | Today's sessions, each with a roster filled in ahead (paid bookings, members who planned to come, recent attendees), check in and undo, and add a walk-in with a quick account. | `business_logic/scheduling/class_checkin_helper.h` |
| CK16 | Check-in for appointments | A staff page lists upcoming service and event bookings. Staff check the person in and can extend the session. It's one step, where Mindbody has "arrived" and then "completed". | `endpoints/staff_checkin.cpp` |
| SR1 | Teacher and assistants | An instructor per weekly slot, any number of co-instructors, extra staff with roles on a session, a "who's teaching what" grid and a "my sessions" page. | `db_schema/event_session_staffing.h` |
| SR2 | Quick substitution | Staff substitute the instructor for one date with a reason. The calendar and home page show the new name. | `business_logic/scheduling/instructor_substitution_helper.h` |
| SR4 | Staff unavailability and time off | Providers request time off and an admin approves or denies. Providers can also transfer or trade a shift. Mindbody has no approval step. | `db_schema/shift_change_requests.h` |
| SR8 | Rooms | Locations with their own time zone, rooms with a type and a limit on sessions at once, room hours with exceptions, and a room occupancy page. | `db_schema/location_rooms.h` |

**Selling and payments**

| ID | Mindbody feature | What we have | Where |
|---|---|---|---|
| PM3 | Unlimited passes for a set time | A product can grant a membership level for a set number of days, which opens every class that level covers. | `db_schema/product_entitlement_rules.h` |
| PM8 | Member prices and members-only items | We're ahead. Every product can have its own price for each membership level, and a person pays the lowest price among the levels they hold. A product can be visible or bookable only for chosen levels. Mindbody has one discount percentage for services and one for retail. | `business_logic/payment/catalog_helper.h` |
| PM11 | Sharing with family | We're ahead. A membership or purchase can have several named seats: one person pays, each seat holder agrees first, and people without an account can be invited. | `business_logic/payment/membership_sharing_helper.h` |
| PM13 | Paying for someone else | A member can buy for another person by email and change the recipient later. Mindbody's clients can't hand a pass over themselves. On our side staff can't move a sale between two accounts; only the payer can. | `endpoints/change_purchase_recipient.cpp` |
| PM15 | Month-to-month membership | Monthly memberships renew on the 1st until cancelled. A renewal takes the member's balance first, then the saved card, and sends a receipt. | `business_logic/payment/subscription_helper.h` |
| PM19 | Start date and proration | A member picks "start today" (the rest of the month charged by the day) or "next month". Staff can also give the rest of the month free, or start on the 1st of a later month. | `business_logic/payment/subscription_start_planner.h` |
| PM22 | Upgrade or downgrade | Member or staff can upgrade now and pay the difference for the days left, or switch down at the end of the paid month, with a preview first. | `business_logic/payment/subscription_helper.h` |
| PM24 | Clients cancel online | We're ahead. Every member can cancel their own membership, in any state. At Mindbody the studio has to allow it, and only in some US states. | `endpoints/subscriptions.cpp` |
| PM31 | Price list tools | A Pricing Overview that shows every price by product and by price list, and a duplicate action for products. | `endpoints/admin_duplicate_product.cpp` |
| SL7 | How discounts combine | We're ahead. Discounts add up: the member price first, then a promo code, then bundle discounts. Mindbody applies one kind per item. | `business_logic/payment/purchase_helper.cpp` |
| SL8 | Early-bird and other dated prices | Staff make a dated price list on the Price Schedules pages: a name, a start date, an optional end date, and prices copied from another list and then changed product by product. It takes over on its start date and hands back when it ends. One event session can also have its own price. One list is in force at a time, so a dated price on a single product means a whole list. | `ui/pages/manage/schedules/` |
| SL17 | Online cart and checkout | A cart holds several appointments, events and add-ons. It takes a promo code, a gift card, the account balance and a card, and warns when the same order was placed minutes ago. | `endpoints/cart_checkout.cpp` |
| RT12 | Checking a gift card's balance | A member checks what's left on a code and sees their own cards. Staff see every use. | `endpoints/check_voucher.cpp` |
| RT13 | Spending a gift card | Any gift card works at online checkout, wherever it was issued. Part can be used and the rest stays on the card. | `endpoints/purchase_pay_voucher.cpp` |
| PY1 | Card processing | Each studio takes cards through its own Square account, and manages bank details and payouts in Square's own dashboard. We enter the studio's Square key for it; there's no owner page for that. | `business_logic/app_secret_keys.h` |
| PY3 | Processing rates | Nothing to build. The studio pays Square's published rates directly, and we add no fee. | `square/util/square/square_client.h` (honuware) |
| PY4 | Cards kept on file | Members keep several saved cards, name them, pick a default and remove them. Staff can add a card for a member. An email warns when a card is about to expire. | `business_logic/payment/card_helper.h` |

**Clients and staff**

| ID | Mindbody feature | What we have | Where |
|---|---|---|---|
| CR20 | The client's own account | My Account covers name, email and photo, password, saved cards, purchases, memberships (change or cancel online without asking the studio), sharing, vouchers, account balance, skills, waivers, schedule, attendance history and email choices. | `ui/pages/account/account.routes.ts` |
| CR21 | Client sign-in | Email and password, an activation link by email, "Remember Me", a password reset link, limits on sign-in attempts, and a 30-minute lock after 10 wrong passwords. | `platform/business_logic/auth/login_gate.h` (honuware) |
| SF2 | Public staff bios and photos | Public instructor and provider pages with a bio, photo and classes. Managers edit them. Members can mark a favourite instructor and get an email when that instructor is added to a class. | `endpoints/get_instructor_profile.h` |
| SF3 | A login for every staff member | Staff are ordinary accounts given a role, with no limit and no charge per person. A manager can add an instructor who has no account yet. Taking the role away ends staff access and keeps their history. | `endpoints/admin_add_instructor.cpp` |

**Marketing, distribution and apps**

| ID | Mindbody feature | What we have | Where |
|---|---|---|---|
| MS1 | Confirmation and cancellation emails | Emails for a booking, a cancellation, joining a waitlist and coming off it, each in the studio's colours with a calendar file. A cart of unrelated bookings sends one email per booking. | `business_logic/scheduling/booking_confirmation_mail.h` |
| AW13 | Hosted booking and purchase links | Every class, event, product, membership, instructor and provider has its own address, with a link preview. | `business_logic/page_content/app_page_tags.h` |
| AW14 | A website built and hosted for the studio | The product is the studio's website, on its own domain: home, About, Getting Started, classes, calendar, instructors, blog, gallery, location and shop. Connecting a domain is work we do for the studio, not a setting. | `ui/pages/public/public.routes.ts` |
| AW15 | Editing the website | We're ahead. Owners change the home sections, About, Getting Started, announcements, blog posts, galleries, colours, fonts and logo themselves, at any time. Mindbody's customers can't edit theirs. | `ui/pages/manage/page-content/` |

**Reports and platform**

| ID | Mindbody feature | What we have | Where |
|---|---|---|---|
| RP10 | Attendance, no-show and cancellation reports | Attendance History lists who attended, missed or cancelled each class, with a CSV download. Enrollment Trends shows weekly check-ins per class. Who's Teaching What counts classes and attendees per instructor. Every person has a reliability score. | `business_logic/scheduling/attendance_history_helper.h` |
| RP11 | Class fill and schedule-use reports | We're ahead. The Schedule Grid colours each weekly class by how full it is, the Open-Seat Heatmap shows fill by day and hour, and the Business Overview lists the five emptiest and five fullest slots. | `endpoints/admin_open_seat_heatmap.cpp` |
| RP28 | Data history and freshness | Every report reads live data, with no cut-off date. Mindbody's analytics start at 2021 and refresh about once a day. | `business_logic/reporting/business_overview_helper.cpp` |
| ML10 | Time zone per location | Each location has its own time zone. Class times, emails and report days follow it. | `db_schema/facilities.h` |
| DV18 | Calendar feeds | Each member has a private calendar feed of their bookings that any calendar app can subscribe to. | `business_logic/scheduling/personal_ical_feed_helper.h` |
| HW2 | Running classes and appointments from a phone | In a phone browser staff check people in, add a walk-in, email a class, and ask for time off or a shift swap. Managers edit schedules and put in a substitute. | `ui/pages/staff/staff.routes.ts` |
| HW5 | Reports on a phone | Every report page is laid out for a phone. | `ui/mobile-audit-routes.spec.ts` |
| HW10 | Runs in a web browser | Everything, for members, staff and owners, runs in a current browser with nothing to install. | `ui/app.routes.ts` |

## 4. Mindbody features we support only partly, or not at all

Features that a VAMP phase covers are left out. Where a VAMP phase covers part of a feature, the row lists only what's left over and names the phase.

### 4.1 Partly

**Scheduling and check-in**

| ID | Mindbody feature | What we have | What's missing |
|---|---|---|---|
| CL3 | Total capacity | A capacity per class, weekly slot and session. It's a hard limit with a waitlist for workshops and events. | For membership classes it's only a warning at check-in. Booking a class series never checks it, so a run can be overbooked (read in `class_series_helper.cpp`, not tried on a running server). |
| CL5 | Booking windows | A sign-up window in days per product. It drives the "opens on" dates and the reminder email. Booking stops once a session starts. | The server doesn't refuse an early booking. No "closes N minutes before class" cutoff. No weekly or monthly release at a set time. |
| CL6 | Early booking for members | A product can carry a longer window per membership tier. | It isn't enforced (CL5). The lookup also reads staff roles only, so a paying member gets the non-member window. [[Higher tier Knotty Yoga Memberships]] already records this as a defect. |
| CL11 | Waitlist rules close to class | Each member sets their own cutoff ("don't confirm me less than N hours before"). Promotion skips people past it, and an hourly job refunds stale entries. | A studio-wide lock window, "first to claim", and any text message. |
| CL12 | Who gets the freed spot | Everyone on a waitlist has already paid. The order is first come, first served. | Members ahead of non-members. |
| CL13 | Standing class reservations | Members keep a weekly attendance plan, which holds no seat. A paid series is booked as a whole run. | A standing weekly booking that holds a seat in a class with limited capacity. Turned down earlier: the plan "is a personal fitness-planning tool, not a reservation". |
| CL15 | Free, donation and new-client classes | A workshop priced at zero books as Free, and membership classes are free to members. | A new-clients-only rule. A free first class was turned down earlier, and donations were turned down in the VAMP plan. |
| CL19 | Bringing a guest | On a workshop or event, one adult guest as a second paid seat, with a quick account made for them. | Free guest passes that come with a membership, more than one guest, and guests at membership classes. |
| CL20 | The studio cancels one class | Staff cancel one date with a reason. Paid bookings are refunded in full and everyone booked is emailed. | Members who only planned to come, with no booking, get no email. There's no undo. |
| CE3 | Single sessions of a course | Each session of an event is booked on its own. | An overflow capacity that keeps room for full-course students. (Buying one date of a series is VAMP Phase 28.) |
| CE5 | Course capacity and waitlist | Workshops and events have a hard capacity and a self-filling waitlist. | A class series has neither (CL3). |
| AP2 | Length and prep time per staff member | A provider can have their own buffer for a service. | A different length for the same service depending on who performs it. |
| AP5 | Booking grid | Start times on a fixed five-minute grid, with a rule that avoids leaving gaps too short to sell. | A setting for the step, and keeping clients to the hour and half hour. |
| AP9 | Members-only services | A different price per membership tier. | A members-only rule for services (the product's booking permission is checked for events only), and offering the membership in the same checkout. |
| AP10 | Choosing a provider | The client picks "Anyone" or a named provider and sees only free times. | A gender preference and a saved favourite provider. A provider-preference toggle was turned down earlier. |
| AP12 | Automatic no-show | Staff mark a no-show by hand. The hourly job that does it automatically covers class sessions only. | Automatic no-show for appointments and events. |
| AP14 | Late-cancel and no-show fees for appointments | Every appointment is paid in full at booking, so the refund tiers act like a percentage fee: a late cancel refunds part and a no-show refunds nothing. | A flat fee, a fee on a booking that wasn't prepaid, and a card hold. |
| CK2 | Payment warnings at sign-in | The roster flags "Requirements not met", and staff can check in anyway with a reason. | Any sign that the person owes money or has a failed payment. |
| CK9 | Client alerts for staff | The roster shows the health note from the waiver, a suspension reason and the member's own can't-make-it notes. | An alert or note that staff write on a person. |
| CK12 | Unpaid visits | Check-in refuses someone without the membership or skill. Staff can override with a logged reason, or sell the visit at the desk. | A record that the visit is owed, and a list to chase. |
| CK13 | Visit states | Bookings are confirmed, waitlisted, cancelled, attended or no-show, with an attendance history and a CSV download. | A "late cancelled" state. (Made-up visits are VAMP Phase 18.) |
| CK14 | No booking after a failed autopay | Staff can suspend a person, and the system suspends after repeated no-shows. | A suspension set off by a failed payment. |
| SR3 | Substitute requests | An instructor offers one class to one named instructor, and it takes effect when they accept. | Asking several instructors at once with the first to accept, and text messages. A matching pool was turned down earlier as not enough volume. |
| SR6 | Closed business days | "Close Classes" closes chosen classes for a date range. "Block Dates" closes services at a location. | One "studio closed" action that covers classes and services together and cancels, refunds and tells the people already booked. Mindbody has the same gap. |
| SR7 | Mass cancel | One date, or a whole series run, can be cancelled with refunds and emails. | Cancelling everything in a date range in one step, and undo. |
| SR9 | Double-booking warnings | A class slot is refused when its room would be over its limit. | A warning when an instructor is put on two classes at once. |
| SR12 | One calendar for classes and appointments | Separate staff views: the class schedule, a schedule grid, room occupancy, each provider's schedule and upcoming check-ins. | One day or week calendar that shows both. Deferred earlier "until demand". |

**Selling and payments**

| ID | Mindbody feature | What we have | What's missing |
|---|---|---|---|
| PM4 | When a pass starts and ends | Every pass starts at purchase and runs a set number of days, or doesn't expire. An email goes out before it ends. | A pass that starts on the first visit, and a length in months. |
| PM7 | Online and in-person prices | A product can be switched off, or shown only to people who hold a chosen membership level. | A separate online price, a "desk only" or "online only" switch, and "sold only inside a bundle". |
| PM12 | Guest passes | Same as CL19. | Same as CL19. |
| PM14 | Packages | An add-on can be discounted when bought with its base product, add-ons are suggested at checkout, and several products can share one shop card. | A free-standing package of any mix of items, sold as one line at one price. |
| PM16 | Billing schedules | One schedule: monthly, on the 1st. | Weekly and yearly billing, billing on the sign-up date, and "bill again when the pack runs out". |
| PM20 | Free months and promo prices on memberships | Staff can start a membership with the rest of the month free, or add money to the member's balance, which then pays the next renewal. | Promo codes on memberships, first month free as a setting, a lower price for the first few months, and a standing discount for one member. |
| PM21 | Pre-sale memberships | A member can sign up now to start next month. Staff can sign someone up for the 1st of a later month, with nothing charged until then. | Members choosing a later month themselves, and one shared opening date that can be moved for everyone at once. |
| PM25 | Staff end a membership | Staff end a membership now, with a refund for the unused days to the card or the member's balance, and a typed reason. | A staff cancel at the end of the paid month. The staff page shows a "Cancel (End of Period)" button, but the server refuses it for anyone except the member (read in the code, not tried). Also ending on a chosen later date, and a list of reason codes to report on. |
| PM26 | Renewal and cancellation notices | A receipt at each renewal, an email when a renewal fails, and an "expiring soon" email. | A notice before each renewal (the same gap as MS7), and an email confirming a cancellation. |
| PM27 | Failed payments | A declined renewal starts a grace period (7 days by default) and emails the member. The member can retry, and staff can extend the grace period. When it runs out the membership ends. | Automatic retries and reminder emails during the grace period, a retry that staff can run, and one list of failed payments. The staff page shows a Retry Payment button, but the server refuses it for anyone except the member. |
| PM28 | Card updater | Square refreshes a saved card itself when the member's bank takes part, at no charge, so a renewal on a replaced card often still goes through. | We keep our own copy of each card's expiry date and last four digits and never hear about the refresh. The account can show the old card, and the monthly "card expiring" email can go to a member whose card is already renewed. |
| PM30 | Managing one member's billing | Staff see a membership with its seat holders, each billing period and the next charge date. They can extend a grace period, change the level, and manage cards and the balance. | A special price for one member, moving one charge date, and an extra one-off charge. You turned down keeping old prices for existing members in [[Payment Design Document]]. |
| SL1 | Front-desk sale screen | On separate pages: an administrator books and charges a walk-in for an appointment or event and comps a product. Staff with the right permission start a membership, add a card, adjust a balance and make a quick account. | One screen that sells any item to any client, desk sales by staff who aren't administrators, a record of who made the sale, and a staff view of all sales or of one client's purchases. |
| SL3 | Split payments | One purchase can be paid from the account balance and a card together, or from a gift card and a card. | Cash or cheque as one of the parts, and two cards. |
| SL5 | Desk discounts | Staff can comp a product, or add any amount to a balance with a reason. | A percentage or amount taken off one sale at the desk and shown on the receipt. |
| SL6 | Promo codes | Codes give a percentage or amount off, with a total-use cap, dates, a list of products, an on-off switch and a list of who used them. Checkout suggests codes the member can use. | Codes on memberships, a staff-only switch, and one use per person (Mindbody lacks that too). |
| SL12 | Receipts | Every payment sends an emailed receipt under the studio's name. Members see their purchase history. | A printable receipt, wording the studio edits, and staff sending a receipt again. |
| SL13 | Refunds and voids | We're ahead on policy: a cancellation refunds by the studio's own time windows, with a preview, to the card or the balance. | "Refund this purchase" or "refund this amount" for any sale. |
| RT1 | Retail product records | A simple one-time product with a name, description, picture and a price per membership level. | Cost price, suppliers and product categories. (Sizes, colours and stock are VAMP Phase 24.) |
| RT8 | Gift cards at the desk | An administrator issues a gift card for any amount with a code, an optional owner, an expiry date and notes. | Taking payment for the card as part of issuing it (no sale is recorded), emailing or printing it, and limiting a card to one product (the data allows it, but no page sets it). |
| RT11 | Reloading a gift card | A member can move a gift card into their account balance and add money to the balance by card. | Adding paid value to an existing card. |
| RT14 | Gift value into someone's account | Staff can issue credit tied to one person or add money to a balance. A member can buy an item for another person. | A client paying online to put money on someone else's balance. |
| PY12 | Card security | Card numbers are typed into Square's own form and never reach our server. Each charge carries a one-time key, so nobody is charged twice by accident. | The extra bank check that European cards need. |

**Clients and staff**

| ID | Mindbody feature | What we have | What's missing |
|---|---|---|---|
| CR1 | Standard profile fields | A person has a first name, last name, email and password. Members edit their own name, email and photo. | A phone number, postal address, gender or pronouns, and a way for staff to correct a member's details outside the developer-only data editor. (Birth date is VAMP Phase 8.) |
| CR2 | Emergency contact | The waiver form asks each signer for one: name and phone required, relationship optional. | No staff page shows it. The member can't change it until the studio publishes a waiver that everyone signs again. |
| CR3 | Client photo | A member can upload their own photo. | No staff page shows it: the check-in roster and Manage People show names and emails only. |
| CR8 | Alerts on a client | Fixed badges on the check-in roster: No waiver, Health note, Suspended, Requirements not met. | An alert that staff write themselves. |
| CR13 | Relationships and "Pays For" | Two accounts can link by consent, a membership can have seats given to linked people, and a buyer can buy for someone else. | Named relationships (parent, spouse), and a standing "this person always pays for that person" rule. (Child profiles are VAMP Phase 25.) |
| CR17 | Client search, saved lists and bulk changes | Staff search people by name or email, and admins get a People List with a CSV download. | Any filter on the list (by membership, waiver status, last visit or skill level), saved lists, and bulk actions. |
| CR18 | Staff view of one client | Staff can look a person up in several separate places: Account Balances, Memberships, Entitlements, Manage People and the person's skills. | One profile page per person, with their purchases, payments and visits. The "view person" links on two Manage pages open the developer-only data editor. |
| CR25 | Waiver expiry and reminders | A signature lasts until the studio publishes a new version with "Everyone signs again" ticked. | Expiry after a set time (say, every 12 months), and a reminder email asking people to sign. |
| CR27 | Signatures and the signed copy | Each signature is kept against the exact text, with the typed name, the time and the device. The signer gets the signed text by email and can print it. | Initials beside single clauses, and a staff page that opens one person's signed copy (the server can already answer it). |
| SF1 | Staff profile details | A staff member is a person (name, email, photo) with roles. Instructors add a bio; providers add service types and booking preferences. | Staff phone and address, employment dates, a payroll ID, private notes about a staff member, and a contractor or employee marker. |
| SF4 | Owner login | The Administrator role holds every admin permission, several people can hold it, and nobody can remove their own. | A single protected owner account: one administrator can remove another. Payment keys, mail settings and many timing settings have no owner page at all; the platform operator sets them. |
| SF5 | Permission groups | Roles bundle permissions. Seven come ready-made, a person can hold several at once, and an administrator adds or removes people on Manage, Roles. | Creating, renaming, copying or deleting a role, and changing what a role allows, from the normal admin pages (today that needs the developer-only data editor). There's no ready-made front-desk role. |
| SF6 | Fine-grained permissions | Every protected action checks a named permission. About a dozen exist, and instructors and providers see only their own sessions. | The finer splits an owner expects: view or edit a client, who may download reports, who may see money reports. |
| SF9 | Password rules and sign-out everywhere | Anyone can change their password or reset it by an emailed link. Accounts staff create get a temporary password that must be changed. | **Any rule on password length: a password only has to be non-empty** (checked in the code). Also "sign out on all devices". |
| SF11 | Sign-in report | Every sign-in, failed sign-in, lock, sign-out and password change is recorded with the time and internet address. | Any page or download that shows the record. Nobody at a studio can read it. |
| SF13 | Change logs | Several features record who did what and show it: balance adjustments, suspensions, skill grants, class emails, waiver signatures. | A record of edits to people, bookings, memberships, prices and settings, and one page to read it. Mindbody has no general record either. |
| SF14 | Staff notifications | Same as MS8. | Same as MS8. |
| SF18 | Class pay per client | A "specialty cost" on one class run has a per-student bonus on top of a base rate. | Per-client pay for regular instructors. (VAMP Phase 5 has no per-client rate.) |
| SF19 | Class pay in tiers | The specialty cost has one step: a threshold above which the per-student bonus starts. | More than one step, and tiers for regular instructors. |
| SF30 | Staff phone app | Same as AW4. | Same as AW4. |
| DT7 | Exporting reports | Eight reports download as CSV files that open in Excel. | A download on the other report pages (Who's Teaching What, the Memberships and Entitlements lists, Room Occupancy), and a separate permission for downloading. (Money reports with downloads are VAMP Phase 14.) |
| DT10 | Taking stored cards along | Saved cards live with Square under the studio's own Square account, so a studio that leaves us keeps them. | A list for the leaving studio that ties each Square customer and card to a person and membership, and a written process. |

**Marketing, distribution and apps**

| ID | Mindbody feature | What we have | What's missing |
|---|---|---|---|
| MS2 | Reminder emails | An hourly job emails a reminder before events, workshops and series sessions, and the weekly digest lists the week ahead. | Reminders for appointments (the reminder query reads event sessions only). |
| MS5 | Automatic email set-up | 39 styled emails go out automatically in each studio's colours, font and sender name. | An owner screen that lists them, switches one off or changes its wording. The timing values (reminder hours, expiry days) have no owner page. |
| MS6 | Client message preferences | A weekly digest switch with its own day and hour, a waitlist limit, and the list of sign-up reminders. Every optional email ends with "Change which emails you get". | A switch for each kind of email, and one-click unsubscribe. |
| MS7 | Renewal notices | Emails for a new membership, each renewal charge, a failed renewal, a plan change, an expiring card, and "expiring soon". | A notice before the charge that names the date and the amount, with a lead time the studio sets. |
| MS8 | Staff alerts | By email: a provider is told when a client books, and there are shift-trade emails and a daily digest of students' notes. | An alert to the provider when a client cancels, alerts for class and event sign-ups, and anything on the phone. |
| MS9 | Schedule-change alerts to clients | By email: a session the studio cancelled, a changed provider, an approved shift change. | A notice when a class moves time or room, and any push to the phone. (Home-screen install is VAMP Phase 16; push has no phase.) |
| MS12 | Welcome and first-visit follow-up | Single emails: account activation, a welcome for accounts staff create, and a new-membership email. | Any follow-up after a first class or intro workshop. |
| MS20 | Consent and opt-out | Optional emails link to the preferences page, and emails that always go say why. | A marketing opt-in per person, one-click unsubscribe, consent records and the studio's postal address in the email. All of it is needed before any marketing email. |
| MS22 | Limited-time promotions | A coupon with start and end dates and a total use limit, and a dated announcement on the home page. | Sending the offer to anyone, and one use per person. (The list of series short of their minimum is VAMP Phase 7.) |
| MS23 | Marketing links | Every bookable thing has its own address and preview. | A copy-link button on the Manage pages, and links that carry a coupon or record where the visitor came from. |
| AI11 | Class recommendations | By rule only: an email when a favourite instructor is added to a class, add-on suggestions at checkout, and "prepares for" links between classes. | Suggestions worked out from what a member has attended or bought. |
| RF4 | Inviting a friend | A member can book for another person and bring one paid adult guest, who gets a quick account. | An invitation the friend completes alone. (Guest checkout for show tickets is VAMP Phase 23.) |
| RF11 | Social sharing | The footer shows the studio's social links, and a link pasted into a post shows a proper preview. | A Share button. |
| MP3 | Intro offers for new clients | An intro workshop is sold as an ordinary event and featured on the home and Getting Started pages for visitors who aren't members. | An "intro offer" marker limited to new clients, one per person. A free trial was turned down earlier. |
| AW2 | Booking and buying in the app | All of it works on the studio's website on a phone. | It isn't an app. No Apple Pay or Google Pay. (Guest checkout for tickets is VAMP Phase 23.) |
| AW4 | Staff phone app | The staff pages work in a phone browser: check-in, my sessions, my schedule, time off, shift requests and waiver signing. | An installable app and push alerts. (Home-screen install is VAMP Phase 16.) |
| AW6 | Appointment booking widget | On the studio's own site: a service list, a choice of length and provider, add-ons, a cart and booking for another person. | Appointment requests, buying the membership inside the booking, and re-ordering a past service. (Children's profiles are VAMP Phase 25.) |
| AW7 | Staff profile and sign-up widgets | Instructor and provider pages, and sign-up with email verification, on the studio's own site. | Versions that can sit inside another website. |
| AW8 | Buying on the page | Shop, service and membership pages on the studio's own site. A visitor sees membership prices before signing in. | Buying a gift card online (staff create vouchers today), and versions that can sit inside another website. |
| AW10 | Styling, languages and currencies | Styling goes further than Mindbody's: about 50 theme settings, fonts, a logo, and a theme that exports and imports as a file. | Any language but English and any currency but US dollars. |
| AW11 | Web checkout | A cart for several bookings, coupons and vouchers, the account balance, saved cards and the waiver check. | Sign-in by an emailed code, and Apple Pay and Google Pay. (Google sign-in is VAMP Phase 22.) |
| AW16 | Search-engine set-up | The server fills each page's title, description and link preview, and serves a sitemap per site. | Business markup that search engines read, and a file for AI crawlers. Page bodies are drawn in the browser; server rendering was put off earlier. |

**Reports and platform**

| ID | Mindbody feature | What we have | What's missing |
|---|---|---|---|
| RP1 | Sales reports | The Business Overview shows money taken per month for 12 months. Membership Revenue shows 12 months of membership charges. Event Payments shows who paid for one event. | Sales by single product, staff member or location, best sellers, and period comparisons. (Income by date range, payment method and product kind is VAMP Phase 14.) |
| RP5 | Refund reports | Refund Effectiveness reports cancellations, goodwill vouchers and refunds over a date range, with a CSV download. Mindbody has nothing like it. | A plain list of every refund with its date, amount, product and who issued it. |
| RP6 | Gift card, promotion and balance reports | Manage pages list each voucher with what's left, each coupon with its use count, and one person's balance with its history. | Totals: sold against redeemed, money still owed on gift cards and balances, everyone's balance on one page, and which coupon brought in new members. |
| RP7 | Revenue per class | For one class run: sessions, attendees, instructor pay, revenue and margin, with a CSV download. | One report ranking all classes by revenue, and revenue per visit for membership classes. |
| RP8 | Autopay reports | Membership Revenue counts completed, failed and pending charges per month. The Memberships list filters by status. Members get an email before a saved card expires. | For the owner: upcoming charges by date, declined charges with the reason, and a list of cards about to expire. |
| RP9 | Membership reports | The Business Overview shows memberships now and a month ago, the count per tier, and monthly recurring revenue. | New memberships per period, cancellations and a churn rate, memberships about to end, and growth over more than one month. |
| RP12 | Client list reports | Same as CR17. | Also a list of people who haven't signed the waiver. |
| RP18 | Audit and activity logs | Same as SF11 and SF13. | Same as SF11 and SF13. |
| RP19 | Dashboards | One Business Overview panel: members, revenue, next month's forecast, a 12-month chart and seat use, with a CSV download. | Filters (dates, location, product), drill-down, day or week trends, visit and client panels, and alerts for things that need attention. |
| RP24 | Forecasts and goals | The Business Overview forecasts next month's membership billing. | A forecast that includes classes, events and services, and goals to measure against. |
| RP26 | Report downloads | Same as DT7. | Also Excel and PDF files, and print layouts. |
| ML1 | Several locations in one studio | A studio can have several locations, each with an address, time zone, rooms and staff. Classes belong to a location, and three reports filter by location. | A home location per member, a sale location on purchases, and location filters on the money and membership reports. |
| ML3 | Memberships across locations | Inside one studio a membership works at every location with no set-up. | Limiting a membership to some locations, and using one at a different studio. |
| ML6 | Templates for a new location | A new studio is created with a baseline catalog. A site's whole look exports as one file and imports into another. | Copying products, prices, classes and policies from a template studio, from a screen. |
| ML7 | Roles by level | Roles inside one studio (see SF5). | A role limited to one location, and any role above a studio. |
| ML9 | Reports across locations | Three reports filter by location. | Location as a filter on the Business Overview and on the money, membership and attendance reports; locations side by side; any report across studios. |
| ML13 | White-label and custom work | We're ahead on white-label: every studio gets its own domain, name, logo, colours, fonts and copy as standard. At Mindbody that's a custom job for large brands. | Custom development as a service. |
| HW1 | Staff phone app | Same as AW4. | Same as AW4. |
| HW3 | Selling from a phone | In a phone browser staff book a walk-in appointment and charge a session upgrade. Managers start a membership, give a comp, issue a gift card and adjust a balance. | A staff checkout screen for ringing up any product, cash, split payments and tips. (Adding someone to a running series with payment is VAMP Phase 17.) |
| HW4 | Client records on a phone | Staff search people, create a quick account, take a waiver signature on their own device and see the health note at check-in. | Same as CR3, CR11 and CR18. |
| PL15 | Security controls | Sign-in rate limits and lockout, protection against forged requests, secrets encrypted at rest, strong password hashing, security headers, and a separate database per studio. | A second sign-in step (SF8), a page to see and end your own sessions, a backup step we own and test (backups rest on the database host's settings today), and an outside penetration test. |
| PL17 | Accessibility | Every page is in the phone-width audit, and the reduced-motion setting is respected. | Automated accessibility tests, a contrast check, and a published statement. Mindbody has no statement either. |

### 4.2 Not at all

**Scheduling and check-in**

| ID | Mindbody feature | Notes |
|---|---|---|
| CL4 | Online capacity below the total | We have one capacity only. |
| CL8 | Automatic late-cancel and no-show fees | No fee is ever charged. What we have instead: refund tiers on prepaid workshops, automatic no-show marking, reliability scores, warning emails and automatic suspension. **Turned down earlier**: "the studio prefers a discretionary staff-issued voucher over a punitive fee schedule". Mindbody says a small yoga studio collects about \$1,900 a year this way. |
| CL10 | Waitlist size and per-client cap | Our waitlist has no length limit, and a person can be on any number of them. |
| CL14 | Booking without paying first | Every paid booking is charged when it's made. (Punch cards are VAMP Phase 9.) |
| CL21 | Themed class names | A session has no name of its own that members see. |
| CL22 | Livestream and hybrid classes | Nothing. Video is planned separately in [[Video Streaming Platform]]. |
| CE10 | Leaders and followers | Nothing. What Mindbody's version does couldn't be read. |
| AP6 | How far ahead and how late to book | Only times already past are hidden. Two product fields for this exist and nothing reads them. |
| AP8 | Request to book | Service booking is instant and paid. |
| AP15 | Deposits, and pay at the visit | Payment in full at booking is the only way. |
| AP17 | Semi-private and group appointments | A service session has one provider and one client. |
| AP18 | Appointment waitlist | Nothing. |
| AP19 | Moving an appointment | Cancel, then book again. A reschedule action was put off earlier ("Cancel + rebook. No first-class reschedule operation initially"). |
| CK3 | Automatic sign-in of everyone booked | We do the opposite: a paid booking nobody checked in becomes a no-show. |
| CK4 | Arrivals with no class | Check-in is always for a class or a booking. (A paid door pass is VAMP Phase 9.) |
| CK5 | Self check-in | Nothing. **Turned down earlier**: self check-in "would allow users to mark friends present to game prerequisite gates". Mindbody's tablet app is rated 1.8 of 5. |
| CK6 | Barcode and key tag scanning | Nothing. Same earlier decision as CK5. (QR codes on show tickets are VAMP Phase 23.) |
| CK7 | Check-in from the client's phone | Members can mark "I'll be there", which tells staff but doesn't record attendance. Same earlier decision as CK5. |
| CK10 | First-visit, birthday and milestone flags | Nothing. (Date of birth arrives with VAMP Phase 8.) |
| CK15 | Door access | Nothing. Mindbody has it only through four partner products. |
| SR11 | Pick-a-Spot | Nothing. |

**Selling and payments**

| ID | Mindbody feature | Notes |
|---|---|---|
| PM5 | Changing a pass after it's sold | The staff passes page is read-only. The nearest thing is extending the grace period of a past-due membership. |
| PM6 | Intro offers | Nothing limits an offer to one per person or to new clients. Same gap as CL15 and MP3. |
| PM9 | A price per staff member | A price belongs to a product, a length and a membership level. The workaround is a separate product per provider. |
| PM10 | Visit limits | A membership level opens its classes without a count. (A set number of visits a month is VAMP Phase 9. A weekly limit isn't in it.) |
| PM17 | Fixed terms and minimum commitment | A membership runs month to month until someone cancels. A 3-month minimum is an open question in [[Higher tier Knotty Yoga Memberships]]. |
| PM18 | Sign-up fees, deposits and ending fees | Nothing. An onboarding fee is the other half of that open question. |
| PM23 | Freezing a membership | Nothing. Our "suspensions" are booking bans, a different thing. A pause for travel is an open question in [[Higher tier Knotty Yoga Memberships]]. |
| PM29 | Agreement terms at purchase | Membership sign-up has no terms box. The signing machinery exists for the liability waiver only (built in VAMP Phase 1). |
| SL2 | Sales with no client record | Every purchase belongs to a signed-in account. At the desk staff first make a quick account. (Guest checkout for show tickets is VAMP Phase 23.) |
| SL4, SL19 | Cash, cheque, the studio's own payment methods, and the cash drawer | No screen records a cash or cheque payment. (VAMP Phase 17 adds "at the desk" for one kind of sale only.) |
| SL9 | Dynamic pricing | Nothing. It also needs a drop-in price to start from (VAMP Phase 28). |
| SL10 | Sales tax | Tax is always zero. Same as RP4. |
| SL11 | Revenue categories | Income can be grouped only by the kind of product (VAMP Phase 14). Categories the studio defines aren't in it. |
| SL14 | Returns and exchanges of goods | Nothing returns a product. (VAMP Phase 24 adds merchandise but not returns.) |
| SL15 | Chargebacks | The studio deals with disputes in its own Square dashboard. Our software isn't told, and the purchase stays marked paid. |
| SL16 | Money owed | A balance can't go below zero, and a booking needs payment first. Same gap as CK12. |
| SL18 | Tips | Same as SF25. |
| SL21 | Points earned and spent like money | VAMP Phase 9 builds points as a kind of pass. Points earned from visits or referrals, and spent on any sale, aren't in it. Same as RF6. |
| RT3 | Barcodes | Nothing. Same as CK6. |
| RT5, RT6 | Suppliers, purchase orders and stock transfers | Nothing. (VAMP Phase 24 covers stock counts and a low-stock alert. Uploading a full count and stock per location aren't in it.) |
| RT9 | E-gift cards bought online | Gift cards are issued by staff only. |
| RT10 | Outside gift card companies | Nothing. Staff can type a printed card's number in as the code of one of our own gift cards. |
| PY5 | Bank debit | Card only. |
| PY6 | Apple Pay and Google Pay | The card form is the only way to pay. |
| PY7 | Pay later | Nothing. |
| PY8, PY9 | Card readers and Tap to Pay | At the desk staff type the card in or charge the member's saved card. |
| PY11 | Payouts | Same as RP3. |
| PY13 | Local payment methods and currencies | Same as PL19. |
| PY14 | Business financing | Nothing. |

**Clients and staff**

| ID | Mindbody feature | Notes |
|---|---|---|
| CR4 | Client ID number, barcode and locker number | People have only an internal ID. |
| CR5 | Required profile fields | Sign-up always asks for name, email and password, and there are no optional fields to require. The one switch is "Require a signed waiver". |
| CR6 | Custom fields | Nothing. |
| CR7 | Labels on clients | People can't be labelled or grouped. Class tags, skill levels and roles do other jobs. |
| CR9 | Staff notes on a client | Staff have nowhere to write a note about a person. |
| CR10 | Contact logs with follow-ups | The only record of contact is the list of emails sent to a whole class. |
| CR11 | Client documents | The only uploads are photos. |
| CR12 | "Referred by" | Sign-up doesn't ask how someone found the studio. |
| CR16 | Deactivating a client | An account can't be switched off or hidden. A suspension blocks booking, but the person can still sign in and buy. (Switching off a merged duplicate is VAMP Phase 12.) |
| CR19 | Birthday and first-visit prompts | Same as CK10. |
| CR22 | Sign-in with a one-time code | Sign-in always needs a password. (Google and Microsoft sign-in are VAMP Phase 22.) |
| CR23 | Staff tools for sign-in problems | Staff can create a quick account for a walk-in. They can't resend an activation email, send a reset, change a member's email or lift a lock. |
| CR26, CR28 | Form builder, with answers that update the profile | The only form is the waiver, with two fixed extras (emergency contact and health note). The VAMP plan left general forms out of Phase 1. |
| CR29, CR30 | Treatment notes and progress notes | A client can type a note when booking a service and the provider sees it. Providers and staff can't write a note about a session or a client. |
| CR31 | Health-information rules | We hold one piece of health information, the optional health note from the waiver. There's no written position on health data and no privacy policy page. |
| CR32, CR33, CR34 | Lead pipeline, follow-up tasks and rules | There's no idea of a lead: a person exists only once they register or staff create an account. Staff have no task list. |
| CR35 | Lead capture | Same as MS24. |
| CR36 | The older prospect tools | Nothing. |
| SF7 | Limiting staff sign-in by internet address | Nothing. Sign-in attempts are limited per address, which is a different protection. |
| SF8 | A second sign-in step for staff | Sign-in is a password only, for staff and members alike. |
| SF10 | Single sign-on for large groups | Nothing. Mindbody offers it only by agreement with large customers. |
| SF12 | Record of who opened sensitive reports | Opening or downloading a report leaves no record. |
| SF16 | Hourly rates that differ by task | VAMP Phase 5 gives one hourly rate per person or role. A different rate for each task is left over. |
| SF20 | Class pay as a share of revenue | No pay is worked out from class revenue. (VAMP Phase 5 has a percentage rate for service sessions only.) |
| SF21 | Bonus pay, empty-class rate, pay when a client misses | No rule of this kind. |
| SF22 | Assistant pay | A session can be staffed with an assistant, but assistants carry no pay rule. |
| SF24 | Commission on sales | Nothing computes a commission, and no sale records who sold it. |
| SF25 | Tips | A payment has no tip amount. |
| SF28, SF29 | Payroll provider files and partners | Nothing. VAMP Phase 5 makes a plain CSV per pay period and says there's no payroll-provider link. |
| DT1 to DT4 | Moving a studio's data in: clients, balances, passes, history, future bookings | No import of any kind. People arrive one at a time: they register, or staff create a quick account, which emails a welcome straight away. Opening balances would be typed in one person at a time. |
| DT5 | Bringing in stored cards | Card numbers never touch our servers. Cards would be moved by Square into the studio's Square account, and we have no tool to link them to our people and memberships. |
| DT6 | Self-serve file import | The only file a studio can load is a theme file. Mindbody has no client file import either: its team does it. |
| DT9 | Full data export | A studio can't take a full copy of its data, on leaving or at any other time. Each studio has its own database, so a complete copy is simple for us to hand over, but no page or written process does it. |
| DT11 | Who owns the data | There are no written terms between the platform and a studio, and no terms of service or privacy policy page on a studio's site. |
| DT12 | Privacy requests | A member can't ask for, download or delete their data, and an admin has no tool to erase a person. |

**Marketing, distribution and apps**

Related IDs share a row where the answer is the same.

| ID | Mindbody feature | Notes |
|---|---|---|
| MS3, MS4 | Text and WhatsApp messages | Email only. A member's phone number isn't even stored. |
| MS10, MS15 | Email and text campaigns, with an editor and templates | The nearest thing is "Email a class" (VAMP Phase 3). There's no wider audience, no marketing consent and no scheduling. You said "I don't want to spam emails", so this could only ever be something a studio opts into. |
| MS11, MS13, MS14 | Automatic sequences: win-back, birthday, milestone | Scheduled jobs send single emails. Nothing is triggered by a first visit, a purchase or a lapse. |
| MS16 | Segments and smart lists | People have no tags, groups or saved filters. The People List has no filter, only a CSV download. |
| MS17 | List growth | The footer's "Join our mailing list" button was removed on 10/8/2026 because there's no list. |
| MS18, MS19 | Campaign results, allowances and a usage screen | Nothing. Only needed once we send campaigns or texts. |
| MS21 | The older Marketing Suite | Its parts are the rows above. |
| MS24 | Contact form and lead capture | "Contact us" is an email link. There's nowhere for staff to see or answer enquiries. |
| MS25 | Connections to outside email tools | No connectors. A studio can download the People List as a CSV and load it elsewhere by hand. |
| AI1 to AI7 | An AI front desk by text and web chat | No chat and no AI of any kind. The facts it would need are already studio data: the schedule, prices, the cancellation policy and the Getting Started questions. |
| AI8 | AI-written campaign text | There are no campaigns to write for. |
| AI9 | AI help for staff | Staff have no in-product help at all. |
| AI10 | Partner AI agents | No way for an outside agent to read the schedule or book. |
| RF1, RF2, RF3 | Referral rewards and tracked links | No referral code and no record of who referred whom. Two building blocks exist: coupons, and the account balance a reward could be paid into. Your marketing plan has the idea: "bring a friend who joins → you both get a free month". |
| RF5 | Achievements, streaks and milestones | Members see their attendance history and a reliability figure. Nothing marks a streak or a 100th class. (Skill progress is VAMP Phase 15.) |
| RF6 | Points and rewards | Mindbody has it only through a partner at \$159 to \$259 a month. (VAMP Phase 9 builds a points ledger; earning points for visits or referrals isn't in it.) |
| RF7, RF8, RF9 | Reviews, replies and review requests | Nothing. Your marketing plan wants "a quick QR card at the door" for Google reviews. |
| RF10 | Surveys | Nothing. |
| MP1, MP2, MP4, MP5, MP7 | The Mindbody marketplace: listing, promoted offers, deals and its dashboards | Each studio has its own website. There's no shared place where shoppers find studios, and software can't produce 3 million shoppers. |
| MP6 | The new-client fee | We take no commission on a studio's clients. A selling point, not a gap. |
| MP8, MP9 | The Affiliate Network and Reserve with Google | Nothing sends our schedule anywhere else, and no Book button appears on a studio's Google listing. |
| MP10 to MP13 | ClassPass | Nothing. |
| MP14, MP15 | Wellhub and Wellpass | Nothing. |
| MP16 | Facebook page booking and deal sites | Our pages refuse to load inside another site. (A schedule other sites can show is VAMP Phase 29.) |
| AW1, AW3 | A branded app in the stores, and push messages | A website that works well on a phone. (Home-screen install is VAMP Phase 16; push has no phase.) |
| AW9 | Embedding in any website | Today our site is the studio's website. (A schedule that other sites can show is VAMP Phase 29; booking, buying and sign-up inside another site aren't in it.) |
| AW12 | Visitor tracking | No analytics script, and the security rules allow only our own scripts. |
| AW17 | Outside website and app builders | No way for an outside builder to read schedules or take bookings. |
| VD1, VD6 | Livestream classes | Same as CL22. |
| VD2, VD3 | A video library with a paywall | A home-page section can show one video. The gate a paywall needs exists: classes and products can already be limited to membership levels. |
| VD4, VD5 | Virtual classes in the consumer app | Nothing, and no consumer app to show them in. |
| VD7, VD8, VD10 | Heart-rate tracking, leaderboards and challenges | Nothing. This matters mainly to cycling and interval-training studios. |

**Reports and platform**

| ID | Mindbody feature | Notes |
|---|---|---|
| RP2 | Daily closeout and cash drawer | Nothing totals a day by payment type, and no code takes a cash payment. (A one-day income report is VAMP Phase 14.) |
| RP3 | Card settlement and payout reports | Square settles the money and the owner matches deposits in Square's own dashboard. We hold no payout, fee or dispute data, and there's no studio-wide list of payments. |
| RP4 | Sales tax report | Purchases have a tax column that is always zero. Whether Washington taxes fitness services is an open question in [[Higher tier Knotty Yoga Memberships]]. |
| RP13 | First visit, last visit, lapsed-client and retention reports | Nothing: no first-visit date, no days since last visit, no "hasn't been in for N weeks" list. |
| RP14 | Marketing, referral and lead reports | Nothing records where a member came from. |
| RP16 | Retail and stock reports | We sell no stocked goods. (Merchandise with stock counts is VAMP Phase 24. Stock reports, suppliers and cost of goods aren't in it.) |
| RP17 | Appointment reports | Appointments are booked, staffed and checked in, but no report totals them. |
| RP20 | Weekly AI summary | No weekly summary for the owner, and no AI anywhere in the product. |
| RP21 | Clients at Risk | Nothing lists members whose attendance is dropping. A plain rule ("no visit in 21 days") would do before any prediction. |
| RP22 | Big Spenders | No total spend per person. |
| RP23 | Comparing with similar businesses | Each studio's data sits in its own database. A comparison means nothing until many studios are on the platform. |
| RP25 | Reports emailed on a schedule | Nothing, though the job runner that would send them exists. |
| RP27 | Saved views and favourite reports | Nothing. |
| RP29 | A feed for business-intelligence tools | The CSV downloads are the only way out. |
| ML2 | Linked studios in one organization | Each studio is its own database and site. A person needs a separate account at each. |
| ML4 | Prices by location | A product has one price list for the whole studio. |
| ML5 | Head-office dashboard | Nothing reaches more than one studio. |
| ML8 | Franchise fees and royalties | Nothing. |
| ML11 | Single sign-on for staff | Same as SF10. |
| ML14 | A product for franchisors | We have studios only, with nothing above them. |
| DV1 to DV4 | A public API, with keys, fees and limits | Our `/api` routes serve only our own website. They're undocumented and need a signed-in browser. |
| DV5 | Webhooks | We send none and receive none. |
| DV6 | Partner network APIs | Nothing. It matters only once many studios are on the platform. |
| DV7, DV17, DV19 | Integrations store, automation connectors and other partner categories | No store. Four connections are built in: Square, email sending, a calendar feed and video embeds. |
| DV8 | Accounting connectors | Nothing sends sales to accounting software. (An income report a bookkeeper can enter by hand is VAMP Phase 14.) |
| DV9 to DV13, DV15, DV16 | Payroll, door, mailing, loyalty, video, wearables and tracking connectors | Same as SF28, CK15, MS25, RF6, VD1, VD7 and AW12. |
| DV14 | Website builder connectors | Same as AW9 and AW17. |
| HW6 | Push alerts to staff | Same as MS8. |
| HW7 | Scanners, key tags and label printers | Same as CK6. |
| HW8 | Receipt printers and cash drawers | Receipts are emails, and no cash is handled. |
| HW9 | Tablet check-in station | Same as CK5. |
| PL1 | Plans with features switched by plan | Every studio gets every feature. There are no plans, and no way to bill a studio at all. |
| PL6 | AI assistant for staff | Same as AI9. |
| PL7 | Help library, courses and a product-updates feed | Nothing for owners or staff. The only help content is what a studio writes for its own members. |
| PL12 | Status page | Operators have a health check address and an alerts email. Nothing is public. |
| PL16 | Health-data position | Same as CR31. |
| PL18 | Languages | English only. Every label is fixed English text; a studio's own copy can be in any language. |
| PL19 | Currencies and countries | US dollars only, with US date and number formats. |
| PL20 | Hosting regions and data-protection terms | One deployment serves every studio. There are no data-protection terms, and no list of the outside services that handle member data. |

### 4.3 Terms, not software

These are things Mindbody offers as a business, not features to build. Each one is a choice about how we'd sell and support the platform. Section 7 and the open questions pick them up.

| ID | Mindbody's term | The choice for us |
|---|---|---|
| PL2 | Only the \$79 floor is published. Everything above it is by quote. | A published price list (7.2, OQ-2). |
| PL3 | A specialist leads set-up: about 30 days for one location, no fee. | We set each studio up by hand today. There's no sign-up page, set-up wizard or written runbook. |
| PL4 | A data transfer service when joining. "Fees may apply." | Whether moving a studio's data in is free (7.3). |
| PL5 | Phone, chat and email, said to be around the clock. No response time is promised. | Stated support hours, one contact route, and a response time one person can keep. |
| PL8 | A success manager after go-live, and a technical one sold by the hour. | Whether you are each studio's named contact, and whether that time is included. |
| PL9 | 12 to 36 months, automatic renewal, no cancelling mid-term. | Month to month (7.1). |
| PL10 | Fees can rise at each renewal, with no cap. | A price that doesn't rise for a stated time (7.1). |
| PL11 | 30 days of access after notice, a paid full export, and saved cards not handed back. | A free full export on any day (7.1). |
| PL13 | 99.9% uptime a year. The remedy is free months, for customers who claim within 30 days. | Whether to promise an uptime figure. Nothing is measured today. |
| PL14 | HITRUST, SOC 1 and card-industry reports, on request. | Which audits to pay for, if any. Card numbers go from the browser straight to Square, so our card-security duty is the lightest kind. |
| ML12 | Service levels and a named account team for large groups. | Nothing to offer until a group with several studios asks. |

## 5. What we support that Mindbody doesn't (high level)

A short list, as the Overview asks. Everything on it is built and on master today.

- *not found* marks a feature the research found no trace of in Mindbody. Its help centre can't be read by a program, so that means "not found", not "confirmed missing".
- *higher plan* and *add-on* mark things Mindbody has but charges more for.
- One thing was taken off this list: an expiry date on gift cards. Mindbody has none, and under Washington's rules that's the right answer (MG37).

**Classes and schedule**
- **Refunds by time window.** The studio sets refund tiers by hours before the start, and the client sees the amount before cancelling. Mindbody is reported to have one late-cancel window per kind of service.
- **A waitlist that fills itself, for every studio.** *higher plan*
- **A run that cancels itself.** A series or workshop can set a minimum number of sign-ups and a decide-by date. *not found*
- **Joining a series late, online, at a prorated price.** Mindbody's website widgets can't sell a course that has started.
- **Skills that open classes.** Staff sign off a skill, a class can require it, and classes link to what they prepare for. Mindbody has a belt-level filter and rank alerts.
- **A weekly attendance plan** that members keep for classes that take no booking. *not found*
- **Shift trades and time off with an approval step.** Mindbody's substitute request goes to the first teacher who accepts, and its request board needs the top plan.
- **A reliability figure with automatic no-show suspensions,** and conduct bans with a reason and an end date. *not found*
- **Fill by day and hour:** the Open-Seat Heatmap. *not found*

**Memberships and money**
- **A price per membership level on every item.** Mindbody has one member discount for services and one for retail.
- **Shared memberships with named seats,** where each person agrees before joining.
- **A client can move their own purchase to someone else.** Mindbody's clients have to ask the studio.
- **Discounts that add up.** Mindbody applies one kind per item.
- **A membership that ends by itself** when the grace period after a failed payment runs out. Mindbody retries every day and has no setting that locks booking. We don't retry by ourselves yet (MG23).
- **Members change or cancel their own membership online,** always. At Mindbody, only where the studio switches it on.
- **Any gift card works anywhere,** online and at the desk.
- **A warning before the same order is charged twice.** *not found*
- **Published card rates.** Each studio pays Square directly at Square's public rates. Mindbody quotes its rates in a demo.
- **Margin for each class run** (revenue less instructor pay), and a report on how refunds worked out. *not found*

**People and records**
- **A waiver that knows its version.** Every signature is kept against the exact text signed, and the signer is emailed the full copy. A wording fix asks nobody to sign again; a real change asks everyone. Mindbody began storing signed copies on 6/30/2026, and its exit export still leaves them out.
- **Several roles for one person.** Mindbody allows one permission group each.
- **A health note in the member's own words,** shown to the instructor at check-in. Mindbody's alerts are written by staff. It brings a legal duty (MG73).
- **Sharing and paying for another person on every studio's site.** At Mindbody it works only on the site Mindbody hosts, and family accounts are *higher plan*.

**Website, brand and messages**
- **A website the owner edits at any time:** home sections, About, Getting Started, announcements, galleries, colours, fonts and logo. Mindbody's customers request changes once a quarter.
- **A blog.** *not found*
- **The studio's brand everywhere, as standard:** its own web address, name, colours, fonts and wording, on every page and every email. Mindbody sells white-label to large brands by quote, and its branded app is an *add-on* on every plan.
- **A weekly schedule email for each member, favourite-instructor alerts and "sign-up is open" reminders.** *not found*
- **No commission.** Through its app, Mindbody takes 20% of a new client's first purchase, capped at \$30.

**Platform**
- **Every feature for every studio.** No plans and no add-ons.
- **A separate database for each studio.** Mindbody describes shared systems where software keeps each customer's data apart.
- **Live figures with full history.** Mindbody's analytics start in 2021 and refresh about once a day.
- **A time zone per location.** *not found*

**Three more would belong here once they're built:** failed payments that retry by themselves (MG23), a free download of everything on any day (MG68), and a published price with no contract (OQ-2). Those are what owners complain about most (7.1).

The VAMP plan adds others where Mindbody is weak, such as make-up classes and pay rates that keep their history. They aren't listed because they aren't on master yet.

## 6. Decision list

This is the list to mark up: 81 items in eleven groups. Each item names the Mindbody feature, what we have, and what I'd do. Nothing here repeats the VAMP plan; where a VAMP phase covers part of an item, the item says which.

**How to mark it up**
- **Support?** Write Yes, No or Later.
- **Priority?** Write P1 to P4.
- Leave both blank to accept the suggestion. Where an item has options, name the letter.
- A few items list several small features, each with its own suggestion. There, name only the ones you'd change.
- The IDs in brackets point back to sections 2 and 4.

**What the words mean**
- **Yes:** it gets a phase when we write the implementation plan.
- **Later:** it's parked with its priority, and gets no phase yet.
- **No:** it's left out, and the item says why.
- **P1:** before a second studio pays us. **P2:** the round after that. **P3:** when a studio needs it. **P4:** only to match Mindbody on paper.
- **Size** is rough, because nothing is designed yet. Small is one screen or one layer with no new tables. Medium is new tables and screens, about one VAMP phase. Large is several phases.

**Where I'd start**
1. **Fix what's broken.** The list below. Most are small, and they affect Knotty Yoga today.
2. **The items with a legal edge:** sales tax (MG34), the membership agreement and notices (MG27), privacy and the health note (MG73), and gift card expiry (MG37).
3. **What a second studio needs on its first day:** terms and backups (MG80), billing (MG75), set-up (MG76), the full export (MG68), a client page (MG41), a Front Desk role and a checkout (MG47, MG31), refunds (MG33) and failed payments (MG23).
4. **What a studio leaving Mindbody needs:** booked spots (MG3), the importer and its cards (MG77, MG78), our pages on its website (MG61) and text reminders (MG51), plus VAMP Phases 9, 28 and 12 (7.6).
5. **Where a little work puts us ahead of Mindbody:** "studio closed" with emails and an undo (MG5), members pausing their own membership (MG25), referrals on every studio's site (MG56), the at-risk list and weekly summary in plain rules (MG69, MG70), and one "who changed what" record (MG48).

**Found along the way**

Defects and loose ends in what we have today. I found them by reading the code and didn't run them, so each is worth a quick check before it becomes a work item. Each sits inside the item named.

1. **Sign-up windows aren't enforced.** The server accepts a booking before the window opens, and a paying member gets the non-member window (MG1).
2. **A class series can be overbooked.** Booking a series never checks capacity (MG2).
3. **A cancelled class doesn't reach everyone.** Members who only planned to come, with no booking, get no email (MG5).
4. **A password can be one character long** (MG42).
5. **The "expiring soon" email may repeat.** Its job runs every day over a seven-day window and keeps no record of what it sent. If that's right, a monthly member gets the email on each of the last seven days of every month. Your own inbox at the end of a month will show it (MG27).
6. **Two staff buttons can't work.** Retry Payment and Cancel (End of Period) on the staff membership page call routes the server refuses for anyone but the member (MG23, MG24).
7. **A failed renewal is never retried by itself** (MG23).
8. **The Walk-In Booking panel works for an administrator only** (MG31, MG47).
9. **Appointments get no reminder email** (MG52).
10. **The emergency contact and the member's photo are collected and shown to nobody on staff** (MG41).
11. **The gift card form offers an expiry date.** Washington doesn't allow one on a card someone paid for. Today staff issue cards with no sale recorded, so it matters whenever money changed hands (MG37).
12. **Our copy of a saved card goes stale.** After Square refreshes a replaced card, we keep the old expiry date and last four digits, so the monthly "card expiring" email can go to someone whose card is fine (MG23).
13. **Tax is always zero,** and since 10/1/2025 Washington may tax workshops and courses. That's a question for an accountant before it's a code change (MG34).
14. **The waiver's health note falls under Washington's health-data law.** That's a question for a lawyer (MG73).

### 6.1 Booking and waitlists

#### MG1. Enforce sign-up windows (CL5, CL6, AP6)
- **Mindbody:** the studio sets how far ahead and how close to the start a client can book, for each type of class or service. Members can get an earlier window.
- **We have:**
  - A sign-up window per product and per membership tier, but it only drives what's shown and the reminder email. The server accepts an early booking.
  - Paying members get the non-member window, because the lookup reads staff roles only.
  - Services have no minimum notice and no furthest-ahead limit. Two product fields for this are stored and never read.
- **Suggested:** **Yes, P1.** Size: small to medium. This is a defect more than a feature, and [[Higher tier Knotty Yoga Memberships]] already plans the member-window fix. Mindbody's weekly or monthly release at a set time can wait (P3).
- **Support?** Mason-
- **Priority?** Mason-

#### MG2. A capacity and a waitlist for class series (CL3, CE5)
- **Mindbody:** a course has a capacity. Its waitlist is worked by hand.
- **We have:** workshops and events stop at capacity and have a waitlist that fills itself. A class series doesn't check capacity at all, so a run can be overbooked.
- **Suggested:** **Yes, P1.** Size: small to medium. Give series the waitlist that workshops already have. That beats Mindbody, where staff fill course waitlists by hand.
- **Support?** Mason-
- **Priority?** Mason-

#### MG3. Booked spots in membership classes (CL3, CL13, CL14)
- **Mindbody:** every class visit is a reservation. A class has a capacity and a waitlist, members reserve against their membership without paying again, the studio can cap how many future reservations a member holds, and staff can set up a standing weekly reservation for a client.
- **We have:** the opposite, on purpose. A class that comes with a membership takes no booking ("just show up"). Members keep a weekly plan that holds no seat, and capacity is only a warning at check-in.
- **Why it matters:** this is the largest difference between us and Mindbody. A studio whose classes fill up (eight reformers, ten rigging points, thirty mats) can't run on a plan that holds no seat.
- **Options:**
  - **A.** A setting on each class, "Members reserve a spot", off by default. Nothing changes for a studio that leaves it off. When it's on:
    - the class has a hard capacity and the waitlist we already have;
    - members reserve for free inside the sign-up window, up to a cancel-by time;
    - the studio can limit how many reservations a member holds at once;
    - a member's weekly plan can reserve for them when the window opens.
  - **B.** Leave it. A class that can fill is run as a series or a workshop.
- **Suggested:** **Yes, option A.** P1 if small yoga and Pilates studios are a target (OQ-1), P2 otherwise. Size: large.
  - For the studios that switch it on, it reverses two earlier decisions: "no booking for membership classes" and "the plan is not a reservation".
  - The code already makes unpaid bookings for membership classes at check-in, so this extends something that exists.
- **Support?** Mason-
- **Priority?** Mason-

#### MG4. Late-cancel and no-show fees (CL8, AP14, CK13)
- **Mindbody:** a fee charged to the card on file, or a visit taken off a pass, when a client cancels late or doesn't show. It's set once per type of class and is automatic from the Accelerate plan up. Mindbody says a small yoga studio collects about \$1,900 a year this way.
- **We have:** no fees. For prepaid workshops and appointments, the refund tiers keep part or all of the price. For everything else there's no-show marking, reliability scores, warning emails and automatic suspension.
- **Suggested:** **Yes, P2**, as a studio setting that's off by default. Size: medium.
  - You turned fees down for Knotty Yoga ("a discretionary staff-issued voucher over a punitive fee schedule"). With the setting off, that still holds for us.
  - Nearly every Mindbody studio with full classes charges them, so those studios will ask.
  - It only makes sense after MG3, because a fee needs a reserved spot.
  - Two things to do better than Mindbody: email the member when a fee is charged (Mindbody sends nothing), and let staff waive it in one click.
- **Support?** Mason-
- **Priority?** Mason-

#### MG5. Closing the studio and telling everyone (CL20, SR6, SR7)
- **Mindbody:** a "closed business day" only blocks new bookings. The mass-cancel tool emails nobody.
- **We have:**
  - Staff cancel one date, or a whole run, with refunds and an email to everyone booked. Members who only planned to come aren't told.
  - Closing a date range blocks new sign-ups and leaves existing bookings alone.
  - There's no undo.
- **Suggested:** **Yes, P2.** Size: medium.
  - One "Studio closed" action for a date or a range. It cancels classes, series dates and appointments, refunds what was paid, and emails everyone booked and everyone who planned to come.
  - An undo for a cancellation made by mistake.
  - Mindbody has the same gap, so this is a place to be better than it.
  - The smallest piece is worth doing first: emailing members who planned to attend a class that's cancelled.
- **Support?** Mason-
- **Priority?** Mason-

#### MG6. Waitlist controls (CL10, CL11, CL12)
- **Mindbody:** a waitlist size per class, a cap on how many waitlists one client can be on, members ahead of non-members, and a lock window close to class. Inside that window the studio picks: add the next person automatically, or text everyone and give the spot to the first who replies.
- **We have:** a waitlist with no size limit, first come first served. Each member sets their own "don't confirm me less than N hours before".
- **Suggested:** **Later, P3.** Size: small for each of the first three. "First to reply" needs text messages (see *Text messages* in 6.7).
- **Support?** Mason-
- **Priority?** Mason-

#### MG7. Guest passes with a membership (CL19)
- **Mindbody:** a member brings a guest who needs no account. The guest is paid for from the member's passes, or from guest passes that come with the membership.
- **We have:** on a workshop or event, one adult guest as a second paid seat.
- **Suggested:** **Later, P3.** Size: small to medium. [[Payment Design Document]] put guest passes off. A few free guest visits a month is the cheapest way a studio gets new people through the door, so it belongs with referrals (6.7).
- **Support?** Mason-
- **Priority?** Mason-

#### MG8. A name or note for one date of a class (CL21)
- **Mindbody:** "themed classes": a special name for one session, shown everywhere the class appears. New in June 2026.
- **We have:** a session has only an internal notes field.
- **Suggested:** **Later, P3.** Size: small.
- **Support?** Mason-
- **Priority?** Mason-

#### MG9. Roles in a partner class (CE10)
- **Mindbody:** "leaders and followers" for courses. What it does couldn't be read.
- **We have:** nothing.
- **Suggested:** **Later, P3.** Size: medium. In partner dance it's leaders and followers; in acro it's bases and flyers. People sign up in a role, the class keeps the roles balanced, and each role has its own waitlist. It's worth more to an acro studio than to most Mindbody customers.
- **Support?** Mason-
- **Priority?** Mason-

### 6.2 Appointments

#### MG10. Moving a booking to another time (AP19)
- **Mindbody:** staff move an appointment and the reminders are sent again. Clients cancel and rebook.
- **We have:** cancel, then book again, with the refund set by the cancellation policy.
- **Suggested:** **Yes, P2.** Size: medium. A "Move" action for staff and for the client, allowed inside the cancellation window. It keeps the payment and charges or refunds only the difference. This was put off earlier ("Cancel + rebook. No first-class reschedule operation initially").
- **Support?** Mason-
- **Priority?** Mason-

#### MG11. Automatic no-show for appointments and events (AP12)
- **Mindbody:** an appointment becomes a no-show 10 minutes after its start.
- **We have:** the hourly job covers class sessions only. Staff mark the rest by hand.
- **Suggested:** **Yes, P2.** Size: small.
- **Support?** Mason-
- **Priority?** Mason-

#### MG12. Deposits, and paying at the visit (AP15, CL14, CK12)
- **Mindbody:** a class or service can be booked without paying, and the unpaid visit is tracked on the client's account. Appointments can take a deposit.
- **We have:** payment in full at booking. A visit that staff let through unpaid leaves no record that it's owed.
- **Suggested:** **Later, P3.** Size: medium. A setting per product: pay in full (today), pay a deposit, or pay at the visit with a card on file. An unpaid visit goes on the person's account balance (built in VAMP Phase 4), so there's a list to chase.
- **Support?** Mason-
- **Priority?** Mason-

#### MG13. Request to book (AP8)
- **Mindbody:** the client asks for a time and staff accept or decline. On the website since December 2025.
- **We have:** booking is instant and paid.
- **Suggested:** **Later, P3.** Size: medium. A setting per service. The card is charged when the provider accepts.
- **Support?** Mason-
- **Priority?** Mason-

#### MG14. Two or more clients in one appointment (AP17)
- **Mindbody:** semi-private and duet sessions. No couple's appointment with two providers was found.
- **We have:** one provider and one client per session.
- **Suggested:** **Later, P3.** Size: medium for two clients with one provider (a Pilates duet, a shared private lesson). Large for two providers at once (a couple's massage).
- **Support?** Mason-
- **Priority?** Mason-

#### MG15. Appointment waitlist (AP18)
- **Mindbody:** the client asks for a time or the next opening, staff see a counter, and the client is texted when a time opens. New in 2025.
- **We have:** nothing.
- **Suggested:** **Later, P3.** Size: medium. "Tell me if an earlier time opens", by email first.
- **Support?** Mason-
- **Priority?** Mason-

#### MG16. Smaller appointment settings (AP2, AP5, AP9, AP10)
- **Mindbody:**
  - a different length for the same service depending on the provider (AP2);
  - a setting for the step between start times (AP5);
  - members-only services, with the membership sold in the same checkout (AP9);
  - a gender preference for the provider (AP10).
- **We have:** one length per service, a fixed five-minute step, a member price but no members-only rule, and a choice of provider.
- **Suggested:** **Later, P3** for members-only services (small: events already have the same check). **No** to the other three until a studio asks.
- **Support?** Mason-
- **Priority?** Mason-

### 6.3 Check-in and the front desk

#### MG17. What staff see at check-in (CK2, CK10)
- **Mindbody:** colours at sign-in for prepaid, nothing owed and money owed, plus flags for a first visit, a birthday and a visit milestone.
- **We have:** a "Requirements not met" flag, the waiver badge, the health note and the suspension reason. Nothing about money, first visits or milestones.
- **Suggested:** **Yes, P2.** Size: small to medium. Show "payment failed" and "owes \$40" on the roster, a first-visit badge, and milestones such as a 50th class. Birthdays come once date of birth exists (VAMP Phase 8).
- **Support?** Mason-
- **Priority?** Mason-

#### MG18. Self check-in (CK3, CK5, CK6, CK7, HW7, HW9)
- **Mindbody:** a desktop self check-in screen that reads barcodes and key tags, a tablet app rated 1.8 of 5, and check-in from the branded app.
- **We have:** staff check everyone in. You turned self check-in down because it "would allow users to mark friends present to game prerequisite gates".
- **Options:**
  - **A.** A studio setting, off by default: a check-in page for a tablet at the door, where a member taps their name or shows a code from their account.
  - **B.** The same, plus members check in on their own phone by scanning a code posted in the room.
  - **C.** Leave it. An instructor can already check people in from a phone.
- **Suggested:** **Later, P3, option A.** Size: medium.
  - To keep your earlier concern covered, a self check-in wouldn't count toward a prerequisite until staff confirm it.
  - Mindbody is weak here, so a good version is a selling point. But a small studio gets by with the instructor's phone.
- **Support?** Mason-
- **Priority?** Mason-

#### MG19. A warning when an instructor is double-booked (SR9)
- **Mindbody:** editing a class warns about teacher and room conflicts.
- **We have:** a class slot is refused when its room would be over its limit. Nothing checks the instructor.
- **Suggested:** **Yes, P2.** Size: small.
- **Support?** Mason-
- **Priority?** Mason-

#### MG20. One staff calendar for classes and appointments (SR12)
- **Mindbody:** classes and appointments on one screen.
- **We have:** separate views for the class schedule, room occupancy, each provider's schedule and upcoming check-ins.
- **Suggested:** **Later, P3.** Size: medium. Put off earlier "until demand".
- **Support?** Mason-
- **Priority?** Mason-

#### MG21. Pick a spot (SR11)
- **Mindbody:** a room layout with numbered spots. The client picks one when booking, and staff see who is where. Accelerate and up.
- **We have:** nothing.
- **Suggested:** **Later, P4.** Size: large. It needs MG3 first. It matters to reformer Pilates and cycling studios and to few others.
- **Support?** Mason-
- **Priority?** Mason-

#### MG22. Scheduling features I'd leave out (CL4, CE3, CK4, CK15, SR3)
- **Online capacity (CL4):** holding some spots back from online booking for walk-ins.
- **Overflow capacity for a course (CE3):** extra room kept for full-course students when drop-ins fill a date.
- **Checking in to the building with no class (CK4), and door systems (CK15):** gym features. Even Mindbody has door access only through partners.
- **Asking several teachers at once to cover a class (SR3):** you turned a matching pool down as "not enough volume", and Mindbody's version needs its top plan.
- **Suggested:** **No** to all five.
- **Support?** Mason- (name any you want kept)
- **Priority?** Mason-

### 6.4 Memberships and passes

Class packs and paid drop-ins aren't here: they're VAMP Phases 9 and 28.

#### MG23. Failed payments: retries, reminders and one list (PM27, PM28, CK14, RP8)
- **Mindbody:** retries a declined payment every day for a number of days the studio sets, and emails the client after each try. Since 12/27/2025 one Autopay tab lists declined payments and cards about to expire. A card updater that fetches new card numbers is an add-on at about \$1 per card. Nothing blocks booking after a failure.
- **We have:**
  - A declined renewal starts a grace period (7 days by default) and emails the member once. The member can retry, staff can extend the grace period, and the membership ends when it runs out.
  - Nothing retries by itself.
  - The staff page has a Retry Payment button that the server refuses for anyone except the member.
  - No list of failed payments.
  - Square already refreshes a replaced card when the bank takes part, at no charge. We never hear about it, so the account can show the old card.
- **Suggested:** **Yes, P1.** Size: medium.
  - Fix the staff retry (small; it's a defect).
  - Retry by itself the way Square advises: two or three tries, at least a day apart, with an email each time and a "payment failed" badge on the membership.
  - One "payments needing attention" list for the owner: failed, in grace, and cards about to expire.
  - A studio setting, off by default, that blocks new bookings while a payment is failed (CK14).
  - Pick up Square's card refresh so the card on the account is right (see *Chargebacks, and hearing from Square* in 6.5).
  - A failed renewal is how a studio loses a member without either side meaning it.
- **Support?** Mason-
- **Priority?** Mason-

#### MG24. Staff ending or changing one membership (PM25, PM30, PM5)
- **Mindbody:** staff end a contract on a chosen date with a reason code. For one member they can change the billing schedule or the amount, or add a one-off charge. They can change a pass after it's sold: its expiry, the visits left and its start date.
- **We have:**
  - Staff end a membership now, with a refund for the unused days and a typed reason. The "Cancel (End of Period)" button on the staff page is refused by the server for anyone except the member.
  - Staff see the billing periods and the next charge, extend a grace period, change the level, and manage cards and the balance.
  - The staff passes page is read-only.
- **Suggested:**
  - **Yes, P1** for the cancel button (small; a defect).
  - **Yes, P2** for ending on a chosen date, a studio list of reasons to report on, and moving a pass's end date with a reason. Size: small each.
  - **Later, P3** for a special price for one member, moving one charge date and a one-off charge. You turned down keeping old prices for existing members ("Not supporting this"), and a special price for one person is a narrow version of the same thing.
- **Support?** Mason-
- **Priority?** Mason-

#### MG25. Pausing a membership (PM23)
- **Mindbody:** staff suspend a contract between two dates, with or without a fee. Clients can't do it themselves.
- **We have:** nothing. A pause for travel is an open question in [[Higher tier Knotty Yoga Memberships]].
- **Options:**
  - **A.** Staff pause a membership for whole months. No charge and no access while it's paused, and it starts again by itself.
  - **B.** A, and the member can pause from My Account inside limits the studio sets (say two months a year, asked for before the 1st). The studio can charge a small holding fee.
  - **C.** Leave it. Members cancel and rejoin.
- **Suggested:** **Yes, option B, P2**, with the member's part behind a studio setting that's off by default. Size: medium.
  - Whole months fit how we bill, on the 1st.
  - "Pause instead of cancel" is the one offer worth showing a member who starts to cancel. The stricter states allow one such offer, as long as the cancel button stays in view.
  - Mindbody's clients can't pause themselves, so option B is better than what its studios have.
- **Support?** Mason-
- **Priority?** Mason-

#### MG26. Commitments and sign-up fees (PM17, PM18)
- **Mindbody:** a contract can run for a set time and then end or renew. It can carry a minimum commitment, a sign-up fee, a deposit and a fee for ending early.
- **We have:** month to month until someone cancels, with no fees. A 3-month minimum and an onboarding fee are an open question in [[Higher tier Knotty Yoga Memberships]].
- **Suggested:**
  - **Yes, P2** for a one-time sign-up fee on a membership (small), and for a minimum number of months before a member can cancel online, shown clearly at sign-up (small to medium).
  - **Later, P3** for a set term that ends or renews, such as six months and then monthly.
  - **No** to a fee for ending early. It's what people hate about gym contracts, and Washington's health studio law gives members rights to cancel that a contract can't take away (7.12).
  - A commitment only holds up with a signed agreement, so this follows MG27.
- **Support?** Mason-
- **Priority?** Mason-

#### MG27. The membership agreement, and renewal and cancellation notices (PM29, PM26, MS7)
- **Mindbody:** the client accepts the agreement at purchase by typing their name, and the signed copy is kept. Since 8/25/2025 it sends a notice 15 days before a renewal with the amount and a cancel link, and an email when a membership is cancelled.
- **We have:**
  - No terms at membership sign-up. The signing machinery exists for the waiver only.
  - Emails for a new membership, each renewal charge, a failed renewal and a plan change. There's no notice before a charge and no email confirming a cancellation.
  - Members can cancel online themselves, which is the part the law cares about most.
- **Why it matters:**
  - No federal "click to cancel" rule is in force. California, New York, Colorado and Virginia each ask for the same things: the terms shown before purchase, a separate consent to the renewal, a kept record of it, a confirmation the member can keep, and cancelling online.
  - Washington's health studio law asks for a written contract with a three-day right to cancel (7.12).
- **Suggested:** **Yes, P1.** Size: medium.
  - The studio writes its membership terms once. The member accepts them at sign-up with a box that starts unticked, and the accepted copy is kept and emailed with the steps to cancel. This reuses the waiver's machinery.
  - An email confirming every cancellation.
  - A notice before a renewal with the date, the amount and a cancel link. The studio sets the lead time. It's off by default for monthly memberships, in line with "I don't want to spam emails"; the states require it only for terms of a year or longer.
  - A notice before a price change.
  - A lawyer should read the template terms once.
- **Support?** Mason-
- **Priority?** Mason-

#### MG28. Billing schedules (PM16)
- **Mindbody:** weekly, monthly, yearly or every so many weeks or months, on the sign-up date or a fixed day, and "bill again when the pack runs out".
- **We have:** monthly, on the 1st.
- **Suggested:**
  - **Later, P3** for a yearly membership paid once. Size: medium.
  - **No** to billing on each member's own sign-up date, and to weekly billing, until a studio won't sign without it. Billing on the 1st runs through the whole billing code. The proration we already have ("start today, pay for the days left") lets an importer bridge each member from their Mindbody date to the 1st.
  - "Bill again when the pack runs out" belongs with punch cards (VAMP Phase 9).
- **Support?** Mason-
- **Priority?** Mason-

#### MG29. Intro offers and first-month deals (PM6, PM20, CL15, MP3, SL6)
- **Mindbody:** a pass can be marked as an introductory offer: new clients only, one per client. Promo codes work on contracts, and a contract can have a free first or last month or a lower price for the first few months.
- **We have:**
  - An intro workshop is an ordinary event that's featured for visitors who aren't members. A product can already grant a membership level for a set number of days, so "two weeks unlimited for \$39" can be sold today.
  - Nothing limits an offer to new clients or to one per person.
  - Promo codes don't work on memberships. Staff can give the rest of the month free.
  - You turned down a free first class and a free trial.
- **Suggested:** **Yes, P2.** Size: small to medium.
  - A "new clients only, one per person" switch on any product (small). It's how nearly every studio sells a first visit. It doesn't reopen the free-trial decision, because the offer is paid.
  - Promo codes that take money off a membership's first charge (medium).
  - One use per person on any promo code (small). Mindbody lacks this.
  - **Later, P3:** a lower price for the first few months.
- **Support?** Mason-
- **Priority?** Mason-

#### MG30. Smaller membership and pass settings (PM4, PM7, PM9, PM10, PM14, PM21)
- **A pass that starts on its first use (PM4):** **Later, P3.** Size: small. Useful for gift and intro passes.
- **Sold at the desk only or online only (PM7):** **Later, P3.** Size: small. **No** to a separate online price.
- **A weekly visit limit (PM10):** **Later, P3**, after punch cards (VAMP Phase 9), which bring a monthly count.
- **A package of any mix of items at one price (PM14):** **Later, P3.** Size: medium.
- **Members choosing a later start month, and one opening date for a studio that hasn't opened yet (PM21):** **Later, P4.**
- **A price per staff member (PM9):** **No.** A studio can make "Massage with a senior therapist" its own product.
- **Suggested:** as marked on each line.
- **Support?** Mason- (name any you'd move)
- **Priority?** Mason-

### 6.5 Selling and money

#### MG31. One checkout screen for staff (SL1, SL3, SL5, HW3)
- **Mindbody:** one point-of-sale screen sells anything to a named client: passes, packages, products, contracts, gift cards and account credit. It takes a discount typed at the desk, splits a payment, saves a ticket for later and records which staff member made the sale. The Business app does the same on a phone.
- **We have:**
  - Separate pages. An administrator books and charges a walk-in for an appointment or event. Staff with the right permission start a membership, add a card and adjust a balance.
  - The Walk-In Booking panel on the check-in page works for an administrator only. The server refuses anyone else who pays for another person.
  - A purchase doesn't record who sold it.
  - No discount at the desk. The nearest things are a comp and a balance adjustment.
- **Suggested:** **Yes.** Size: medium to large.
  - **P1:** let front-desk staff who aren't administrators use the walk-in panel, through a permission (small; a defect). It goes with the Front Desk role in 6.6.
  - **P2:** one Sell page. Pick a person or make a quick account, add any products, take a percentage or an amount off with a reason, and pay by saved card, new card, balance, gift card or cash. Record who made the sale.
  - **P2:** a staff list of all sales, and each person's purchases on their client page.
  - VAMP Phase 17 builds one desk sale (adding someone to a running series). It should use this screen.
- **Support?** Mason-
- **Priority?** Mason-

#### MG32. Cash, cheques and the day's totals (SL4, SL19, RP2, HW8)
- **Mindbody:** cash, cheque and payment methods the studio names itself, a cash drawer, and a daily closeout by payment type.
- **We have:** nothing records a cash or cheque payment. (VAMP Phase 17 adds "at the desk" for one kind of sale, and Phase 14 adds a one-day income report.)
- **Suggested:** **Yes, P2**, with MG31. Size: small to medium.
  - Record a payment as cash, cheque or a method the studio names, such as Venmo or ClassPass. No card is charged.
  - A day's totals by payment method, as part of the Phase 14 report.
  - **No** to cash drawers and receipt printers (HW8).
  - A studio that takes cash today has to give access with no sale on record, so its revenue reports are wrong.
- **Support?** Mason-
- **Priority?** Mason-

#### MG33. Refunding any sale (SL13, RP5)
- **Mindbody:** staff void a sale before it settles or refund it afterwards, in full or in part, to the same card or to account credit.
- **We have:** a refund happens only when something is cancelled, by the studio's policy windows, with a preview. That part is better than Mindbody's. But a paid one-time product can't be refunded at all, and no page lists refunds.
- **Suggested:** **Yes, P1.** Size: medium.
  - A Refund action on any purchase: all of it or an amount, to the card or the balance, with a reason and who did it. It takes back what the purchase gave.
  - A list of every refund.
  - Staff only. "No user self-serve refunds" still holds.
  - Square refunds up to a year back and keeps its own fee, so the page should say what a refund costs the studio.
- **Support?** Mason-
- **Priority?** Mason-

#### MG34. Sales tax (SL10, RP4)
- **Mindbody:** up to five tax rates per location, set per item, with prices that can include tax, and a tax report.
- **We have:** tax is always zero.
- **Why it matters:**
  - Merchandise is taxable nearly everywhere, and VAMP Phase 24 will sell it.
  - Washington taxes a gym's classes and memberships, but not classes at a studio that teaches only yoga or martial arts. Dance and gymnastics are treated like yoga. Aerial and acrobatics aren't named anywhere.
  - Since 10/1/2025 Washington also taxes "live presentations": group workshops, courses and seminars. Regular yoga classes look protected. Workshops, series and trainings at a studio like ours aren't clearly on either side.
  - New York City and Texas draw the lines differently again. So tax has to be a setting per studio and per product.
- **Suggested:** **Yes, P1.** Size: medium.
  - A tax rate per location with a start date, typed in by the studio.
  - A "taxable" switch on each product.
  - Tax shown at checkout and on the receipt, added on top or included in the price as the studio chooses.
  - A tax report by period.
  - The tax amount passed to Square with the payment, so Square's reports agree.
  - **No** to a paid rate service. Avalara's minimum is about \$237 a month and TaxJar with an API is \$99. Washington has a free rate lookup by address.
  - **For Knotty Yoga itself:** ask an accountant, or ask the Department of Revenue for a written ruling, whether our workshops and series are taxable. It's OQ-9 in [[Higher tier Knotty Yoga Memberships]], and the 2025 change makes it more pressing. The published guidance doesn't settle it (7.12).
- **Support?** Mason-
- **Priority?** Mason-

#### MG35. Receipts (SL12)
- **Mindbody:** printed and emailed receipts with the studio's own wording, and staff can send one again.
- **We have:** an emailed receipt for every payment, and a purchase history for the member.
- **Suggested:** **Yes, P2.** Size: small. A receipt page that prints, opened from the purchase history by the member or by staff, and a "send again" button. Members ask for these for health-spending accounts and for their taxes.
- **Support?** Mason-
- **Priority?** Mason-

#### MG36. Chargebacks, and hearing from Square (SL15, PY11, RP3)
- **Mindbody:** disputes and payouts are shown inside the software.
- **We have:** the studio handles a dispute in its Square dashboard and our software isn't told, so the purchase stays marked paid. We can't receive any notice from Square: no route exists for it. Payouts and fees are only in Square's dashboard.
- **Suggested:** **Yes, P2.** Size: medium.
  - Build the route that receives Square's notices. Then mark a disputed purchase and tell the owner, and pick up a refund made in Square's dashboard and a card Square has refreshed (MG23).
  - **Later, P3:** read Square's payouts and fees into a report, so the owner can match bank deposits without opening Square.
- **Support?** Mason-
- **Priority?** Mason-

#### MG37. Gift cards people can buy (RT8, RT9, RT11, RT14, AW8)
- **Mindbody:** e-gift cards bought online with an amount, a recipient, a message and a delivery date, and a gift card widget for the studio's website (new 9/2026). Cards sold at the desk can sell for less than their value.
- **We have:** an administrator issues a gift card with a code and an optional expiry date. No sale is recorded, and nothing emails or prints the card. A member can move a card into their balance and add money to the balance by card.
- **Why it matters:**
  - Gift cards are easy December revenue for a studio.
  - Washington doesn't allow an expiry date or any fee on a gift card someone paid for, and a balance under \$5 has to be paid out in cash on request. Federal law allows expiry after five years. Our form offers an expiry date on every card (7.12).
- **Suggested:** **Yes, P2.** Size: medium.
  - Buy a gift card online: amount, recipient, message, send date. The card arrives by email in the studio's colours.
  - At the desk, issuing a card for money records a sale (with MG31).
  - Two kinds of value: paid, which never expires, and promotional, which can expire and says so. The expiry field stays on promotional value only.
  - **Later, P3:** adding money to an existing card, paying into someone else's balance, and a card sold below its value.
- **Support?** Mason-
- **Priority?** Mason-

#### MG38. More ways to pay (PY5, PY6, PY7, PY8, PY9, PY12)
- **Apple Pay and Google Pay (PY6):** **Yes, P2.** Size: small to medium. Square's card form supports both at the card rate. They can't be saved for renewals, so a membership still needs a card.
- **Bank debit (PY5):** **Later, P3.** Size: medium.
  - Square charges 1%, at least \$1 and at most \$5. A \$1,500 teacher training costs \$5 this way, against about \$44 by card.
  - It's for one-off payments only: Square's recurring bank debit is closed to new developers.
  - It takes two to three working days, and the member can reverse it for 60 days.
- **A card reader at the desk (PY8):** **Later, P3.** Size: medium. A Square Terminal is \$299 and our server can drive it with no phone app. A tapped card costs the studio 2.6% plus 15¢, where a typed-in card costs 3.5% plus 15¢.
- **Tap to Pay on a phone (PY9):** **No.** It needs a phone app from the app stores.
- **Pay later (PY7):** **No.** Square offers Afterpay at 6% plus 30¢.
- **The extra bank check for European cards (PY12):** **No**, until a studio outside the US signs.
- **Suggested:** as marked on each line.
- **Support?** Mason- (name any you'd move)
- **Priority?** Mason-

#### MG39. Smaller selling items (SL2, SL6, SL11, SL14, SL16, SL18, RT1, RT3, RT5, RT6)
- **Tips (SL18, SF25):** **Later, P3**, or P2 if massage and spa studios are a target (OQ-1). Size: medium. A tip line at checkout for services, paid out through payroll (VAMP Phase 5).
- **Promo code extras (SL6):** staff-only codes and copying a code. **Later, P3.** Size: small.
- **Revenue categories the studio defines (SL11):** **Later, P3**, after the accounting report (VAMP Phase 14).
- **Returns and exchanges of goods (SL14):** **Later, P3**, after merchandise (VAMP Phase 24). MG33 covers the money.
- **Money owed (SL16):** see MG12.
- **Cost prices, suppliers, barcodes, purchase orders and stock transfers (RT1, RT3, RT5, RT6):** **No.** A studio's shop is a shelf of grip aids and T-shirts.
- **Sales with no client record (SL2):** **No**, beyond show tickets (VAMP Phase 23). A quick account takes seconds, and a sale with a name on it is worth more.
- **Suggested:** as marked on each line.
- **Support?** Mason- (name any you'd move)
- **Priority?** Mason-

#### MG40. Selling features I'd leave out (SL9, SL21, RT10, PY14)
- **Dynamic pricing (SL9):** class prices that move with demand. It needs a drop-in price first, and members of a small studio expect a posted price.
- **Points earned and spent like money (SL21, RF6):** VAMP Phase 9 builds points as a pass. Mindbody has loyalty points only through a partner, at \$159 to \$259 a month.
- **Outside gift card networks (RT10).**
- **Business loans (PY14):** a lending product from a partner.
- **Suggested:** **No** to all four.
- **Support?** Mason- (name any you want kept)
- **Priority?** Mason-

### 6.6 Clients and staff

#### MG41. One page per client, for staff (CR1, CR2, CR3, CR5, CR8, CR9, CR11, CR18, CR27, CK9, HW4)
- **Mindbody:** a client profile with the person's details, visits, purchases, account, documents, notes and alerts in one place. The studio chooses which profile fields are required.
- **We have:**
  - Staff look a person up in several separate places. The "view person" links on two Manage pages open the developer-only data editor.
  - A person has a name, an email and a photo. There's no phone number or address, and staff can't correct a member's details.
  - The waiver collects an emergency contact, and members upload a photo. No staff page shows either.
  - Staff have nowhere to write a note about a person, and can't add an alert of their own.
  - The server can return one person's signed waivers, but no page asks for them.
- **Suggested:** **Yes, P1.** Size: medium to large.
  - One profile page: contact details staff can correct, photo, emergency contact, memberships and passes, purchases and payments, visits, the waiver with its signed copy, skills, suspensions and balance.
  - Staff notes that carry a date and an author. Mindbody's notes have neither.
  - One alert line per person that shows on the check-in roster.
  - A phone number (texts need it), and an optional address and pronouns. The studio chooses which fields to ask for and which are required.
  - **Later, P3:** documents kept on a client (CR11).
- **Support?** Mason-
- **Priority?** Mason-

#### MG42. Helping a member who can't sign in, and password rules (CR16, CR22, CR23, SF9)
- **Mindbody:** staff tools for a client who can't sign in (new 5/30/2026), making a client inactive, sign-in with a one-time code and no password (new 11/25/2026), and password rules of eight characters with letters and numbers.
- **We have:**
  - Staff can make a quick account for a walk-in. They can't resend an activation email, send a reset, change a member's email or lift a lock.
  - An account can't be switched off.
  - A password only has to be non-empty. There's no minimum length.
- **Suggested:**
  - **Yes, P1** for a minimum password length (small; a defect).
  - **Yes, P2** for the staff actions: resend an activation, send a reset link, change an email with a notice to the old address, and lift a lock. Also for switching an account off and on again, which blocks sign-in and hides the person while keeping their history. Size: small to medium.
  - **Later, P3** for signing in with a code sent by email (it pairs with Google sign-in, VAMP Phase 22) and "sign out on all devices".
- **Support?** Mason-
- **Priority?** Mason-

#### MG43. Labels, filters and saved lists of people (CR6, CR7, CR17, MS16)
- **Mindbody:** labels on clients, custom fields, client searches saved as lists, bulk changes, and on the top plan "smart lists" that keep themselves up to date.
- **We have:** staff search people by name or email. Admins have a People List with a CSV download and no filters.
- **Suggested:** **Yes, P2.** Size: medium.
  - Filters on the People List: membership, waiver status, last visit, skill level and label.
  - Labels the studio defines.
  - A filter saved as a list that keeps itself up to date.
  - Acting on a list: email it (with the "Email a class" machinery from VAMP Phase 3) or download it.
  - This is the base for the at-risk list, win-back emails and every "who should I contact" question.
  - **Later, P3:** custom fields (CR6).
- **Support?** Mason-
- **Priority?** Mason-

#### MG44. Forms (CR26, CR28)
- **Mindbody:** a form builder for intake, consent and staff-only forms, sent by hand, to new clients or with a booking. Answers can update the profile. It offers only two kinds of question.
- **We have:** one form, the waiver, with two fixed extras (emergency contact and health note). The VAMP plan left general forms out of Phase 1.
- **Suggested:** **Later, P3**, or P2 if massage and spa studios are a target (OQ-1). Size: medium to large.
  - An intake form per service, with text, choice, yes-or-no, date and signature questions. The provider sees the answers before the appointment.
  - It reuses the waiver's signing.
  - Health answers fall under Washington's health-data law, so they need their own consent and a way to delete them (see *Privacy* in 6.10).
- **Support?** Mason-
- **Priority?** Mason-

#### MG45. Treatment notes and health information (CR29, CR30, CR31, PL16)
- **Mindbody:** treatment notes tied to an appointment (Accelerate and up), and progress and appointment notes. It signs the agreement a medical practice needs before health data is stored.
- **We have:** a client can type a note when booking a service, and the provider sees it. Providers can't write a note of their own. We hold one piece of health information, the optional health note from the waiver, and have no written position on health data.
- **Options:**
  - **A.** No treatment notes. Our terms say the product isn't for practices that bill health insurance.
  - **B.** Private provider notes on each session, built to Washington's rules for massage records: written within 24 hours, permanent with corrections left visible, signed, and kept three years. Still not for practices that bill insurance.
  - **C.** B, plus signing the health-privacy agreement and running the whole platform to that law's security rule.
- **Suggested:** **A now.** **B later, P3**, if massage and spa studios become a target (OQ-1). Size for B: medium.
  - **No** to C. It puts duties on every part of the platform, down to our hosting, backup and mail suppliers. That's too much for one person.
  - The health note we already hold has its own rules. If you'd rather not keep health information at all, *Privacy* in 6.10 is where to say so.
- **Support?** Mason-
- **Priority?** Mason-

#### MG46. Leads and enquiries (CR10, CR12, CR32, CR33, CR34, CR35, MS24, RP14)
- **Mindbody:** on its top plan, a sales board with stages, follow-up tasks and rules, and leads captured from forms, chat and Google Ads. On every plan: a contact form, a "referred by" list, and contact logs with follow-up dates.
- **We have:** "Contact us" is an email link. A person exists only once they register. Sign-up doesn't ask how they found the studio, and staff have no follow-up list.
- **Suggested:** **Yes, P2**, for a small version. Size: small to medium.
  - "How did you hear about us?" at sign-up, from a list the studio edits. It feeds a "where members come from" report.
  - A contact form whose messages land on a staff page with a status (new, answered). The sender becomes a prospect: a person with no password yet.
  - A follow-up date on any person, and a "follow up today" list.
  - **No** to the sales board, stages and rules. Mindbody keeps them on its top plan, and a small studio doesn't sell that way.
- **Support?** Mason-
- **Priority?** Mason-

#### MG47. Roles and permissions (SF4, SF5, SF6, ML7)
- **Mindbody:** permission groups the owner creates, copies and edits, with fine-grained permissions in eleven areas, and one owner login that sits above them.
- **We have:**
  - Seven ready-made roles. An administrator adds and removes people on Manage, Roles. A person can hold several roles, where Mindbody allows one.
  - Creating a role, or changing what one allows, needs the developer-only data editor.
  - There's no front-desk role, and about a dozen permissions in all.
  - One administrator can remove another.
- **Suggested:**
  - **Yes, P1** for a ready-made Front Desk role that can check people in, look them up, sell and book for walk-ins. Size: small. Today the desk needs an administrator.
  - **Yes, P2** for a roles editor (create or copy a role and tick what it allows), the finer splits an owner expects (see money reports, download reports, edit a client, refund, comp), and an owner account that other administrators can't remove. Size: medium.
  - **Later, P3:** a role limited to one location (ML7).
- **Support?** Mason-
- **Priority?** Mason-

#### MG48. Account security and "who did what" (SF8, SF11, SF12, SF13, RP18, PL15)
- **Mindbody:** a second sign-in step for staff with an authenticator app, a report of who signed in, a report of who opened sensitive reports, and change logs on a few features.
- **We have:** sign-in limits and lockouts. Every sign-in is recorded, but no page shows the record. Several features keep their own "who did what". There's no second step and no general record of changes.
- **Suggested:** **Yes, P2.** Size: medium.
  - A second sign-in step for staff with an authenticator app. A studio setting can require it for administrators.
  - A page that shows the sign-in record.
  - One "who changed what" page for people, memberships, prices, refunds and settings. Mindbody has no general record, so this would be ahead of it.
  - A "your sessions" page with "sign out everywhere".
  - **Later, P3:** a record of who opened sensitive reports (SF12).
  - An owner choosing software that keeps cards on file will ask whether staff sign-in has a second step.
- **Support?** Mason-
- **Priority?** Mason-

#### MG49. Pay rules beyond VAMP Phase 5 (SF1, SF16, SF18, SF19, SF20, SF21, SF22, SF24, SF25, SF28, SF29)
- **Mindbody:** class pay per client, in tiers, or as a share of revenue; bonus and empty-class rates; assistant pay; hourly rates by task; commission on sales; tips; and payroll files for outside providers.
- **We have:** VAMP Phase 5 (built, not merged) gives flat and hourly rates per person or role, a percentage for service sessions, and a CSV per pay period.
- **Suggested:** **Later, P3**, as one phase after Phase 5 merges. Size: medium. In the order studios use them:
  - pay per student, with tiers, for regular instructors (SF18, SF19);
  - a share of a class's revenue (SF20);
  - assistant pay (SF22);
  - commission on sales (SF24), which needs the seller recorded (MG31);
  - tips (SF25), with MG39;
  - staff details for payroll: a payroll ID, employment dates, and contractor or employee (SF1).
  - **Later, P4:** a file in one payroll provider's format, once a studio names its provider (SF28, SF29).
  - **No** to hourly rates by task (SF16) and to bonus, empty-class and no-show pay rules (SF21), until a studio asks.
- **Support?** Mason-
- **Priority?** Mason-

#### MG50. Smaller client and staff items (CR4, CR13, CR19, CR25, CR27, CR36, SF7, SF10, ML11)
- **Waivers that expire after a set time, with a reminder to sign again (CR25):** **Yes, P2.** Size: small.
- **Named relationships and a standing "pays for" rule (CR13):** **Later, P3**, with dependents (VAMP Phase 25).
- **Birthday and first-visit prompts (CR19):** see MG17.
- **Initials beside single clauses of a waiver (CR27):** **No.**
- **Client ID numbers, barcodes and locker numbers (CR4):** **No.**
- **The older prospect tools (CR36):** **No.** Mindbody is retiring them.
- **Limiting staff sign-in by internet address (SF7):** **No.**
- **Single sign-on for large groups (SF10, ML11):** **No**, until a group with several studios asks.
- **Suggested:** as marked on each line.
- **Support?** Mason- (name any you'd move)
- **Priority?** Mason-

### 6.7 Messages, marketing, referrals and reviews

#### MG51. Text messages (MS3, MS4, MS19, MS20, CL11)
- **Mindbody:** text confirmations, reminders and waitlist offers from the Accelerate plan up. Marketing texts (5,000 per billing cycle) come with the top plan or as an add-on. WhatsApp arrived in 2026 and isn't confirmed for the US.
- **We have:** email only. A member's phone number isn't stored.
- **What it costs** (7.7):
  - About 1.3¢ a text. A studio that sends 1,000 a month costs about \$15 a month, with its number and registration fees. Rivals charge far more: Arketa bills 20¢ a text past its allowance.
  - The carriers make each studio register as its own sender, with its legal name, tax ID and a website that has a privacy policy and terms. It's about \$20 once, and approval takes from days to weeks. That set-up work per studio is the real cost.
- **The rules** (7.7): a reminder text needs the member's consent. A marketing text needs separate written consent that can't be a condition of buying. A reply of "STOP" has to end the texts. The penalty is \$500 a text.
- **Options:**
  - **A.** Service texts only: reminders, waitlist offers, and "your class is cancelled or moved". Each member opts in when they give a number.
  - **B.** A, plus marketing texts.
  - **C.** No texts. Email, and push notifications (6.8) for members who install the site.
- **Suggested:** **Yes, option A.** P1 if small yoga and Pilates studios are a target (OQ-1), where a text reminder is standard; P2 otherwise. Size: medium to large.
  - It needs a verified phone number, a consent record, opt-out handling, the sender registration for each studio, a usage page, and the cost passed on (7.2).
  - Push notifications carry the same messages for free, so both should come from one "notify this member" path.
  - **Later, P4:** marketing texts. **No** to WhatsApp.
- **Support?** Mason-
- **Priority?** Mason-

#### MG52. Reminders and alerts that are missing (MS2, MS8, MS9, SF14, HW6)
- **Mindbody:** reminder emails before every booking, alerts to staff phones for bookings, cancellations and schedule changes, and automatic notices to clients when a class changes.
- **We have:**
  - An hourly job emails a reminder before events, workshops and series sessions. Appointments get none.
  - A provider is emailed when a client books, but not when one cancels. Instructors get no sign-up alerts.
  - Members are emailed when the studio cancels a session or changes a provider, but not when a class moves to another time or room.
- **Suggested:**
  - **Yes, P1** for appointment reminders (small). It's the reminder clients expect most.
  - **Yes, P2** for the cancel alert to providers, a notice when a class moves, and sign-up alerts an instructor can switch on. Size: small each. By email first, and by push once that exists (6.8).
- **Support?** Mason-
- **Priority?** Mason-

#### MG53. Which emails go out, and what they say (MS5, MS6)
- **Mindbody:** the studio chooses which automatic emails go out and edits their wording. Each client chooses email, text or both for each kind of message.
- **We have:** 39 automatic emails in each studio's colours, font and sender name. The owner has no page that lists them, switches one off or changes a timing. A member has a weekly digest switch and a few others, but no switch for each kind of email.
- **Suggested:** **Yes, P2.** Size: medium.
  - An owner page that lists every automatic email with a preview, an on-off switch for the optional ones, the timing settings (reminder hours, expiry days), and room for a paragraph of the studio's own in each.
  - A switch for each kind of optional email in the member's preferences.
  - **Later, P3:** editing the full wording. A studio that rewrites an email can break its layout or drop a line the law needs.
- **Support?** Mason-
- **Priority?** Mason-

#### MG54. Marketing email, done carefully (MS10, MS15, MS17, MS18, MS20, MS21, MS25)
- **Mindbody:** campaigns with a drag-and-drop editor, templates, A/B tests, sign-up forms and results, on the top plan or as an add-on. It also connects to outside email tools such as Klaviyo and Constant Contact. Its older Marketing Suite is being retired.
- **We have:** "Email a class" (VAMP Phase 3) and the weekly digest. There's no marketing consent, no list and no newsletter. The footer's mailing-list button was removed on 10/8/2026 because there was no list. You said: "Let's just do the weekly digest. I don't want to spam emails."
- **The rules** (7.7): the mailbox providers want each studio's mail signed by its own domain, a one-click unsubscribe, and almost no spam complaints. The law wants the studio's postal address in every marketing email. Sending costs 10¢ per 1,000 emails.
- **Options:**
  - **A.** A simple newsletter that each studio switches on. The owner writes one message, picks "everyone who opted in" or a saved list (MG43), and sends or schedules it. It comes with an opt-in box at sign-up, a mailing-list form for the website, one-click unsubscribe, the postal address in the footer, and counts of delivered, opened and unsubscribed.
  - **B.** A, plus an editor with templates and A/B tests.
  - **C.** No marketing email from us. A studio downloads its opted-in list and uses an outside tool.
- **Suggested:** **Option A, P2.** Size: medium.
  - Nothing changes for Knotty Yoga unless you switch it on.
  - Nearly every studio sends a newsletter, and Mindbody charges extra for it.
  - **No** to B. The download in C comes with A anyway.
- **Support?** Mason-
- **Priority?** Mason-

#### MG55. Automatic follow-ups (MS11, MS12, MS13, MS14, AI11)
- **Mindbody:** "journeys" on the top plan: message sequences started by a first visit, a lapse, a birthday or a milestone.
- **We have:** single emails only (activation, welcome, new membership). Nothing follows a first visit or notices a lapse.
- **Suggested:** **Yes, P2**, as three fixed follow-ups a studio can switch on. One email each, not a builder. Size: small to medium.
  - After a first visit: "how was it?", with the next step the studio chooses.
  - After no visit for a set time (21 days by default): one "we miss you" email. It goes only to members who opted in to marketing (MG54).
  - At a milestone, such as a 50th class.
  - Birthdays wait for date of birth (VAMP Phase 8).
  - **No** to a journey builder, and to class suggestions worked out from a member's history (AI11).
- **Support?** Mason-
- **Priority?** Mason-

#### MG56. Referrals (RF1, RF2, RF3, RF4, RF11)
- **Mindbody:** since 9/25/2026, referral rewards in the branded app: each client has a personal code, and both people get account credit after the friend's first purchase. Also tracked referral links.
- **We have:** no referral code and no record of who referred whom. The building blocks exist: coupons and the account balance. Your marketing plan has the idea: "bring a friend who joins → you both get a free month".
- **Suggested:** **Yes, P2.** Size: medium.
  - Each member gets a personal link. A friend who signs up through it and makes a first purchase earns both of them a reward the studio sets: balance credit or a free month.
  - A list of who referred whom.
  - A Share button on classes and events (RF11).
  - Mindbody sells this only with its branded app. Ours would be on every studio's site.
  - **No** to the older programme with different rewards for a first and a later referral (RF3).
- **Support?** Mason-
- **Priority?** Mason-

#### MG57. Reviews, feedback and streaks (RF5, RF7, RF8, RF9, RF10)
- **Mindbody:** star ratings and written reviews in its consumer app, replies to them, messages that ask for a review (top plan or partners), surveys (being retired), and visit streaks and milestones in the branded app.
- **We have:** nothing. Members see their attendance history. Your marketing plan wants "a quick QR card at the door" for Google reviews.
- **Suggested:**
  - **Yes, P3** for a review request: after a member's tenth visit (the studio sets the number), one email with the studio's Google review link, and a printable card with the same link as a QR code. Size: small.
  - **Later, P3** for a visit count and streak on My Account (RF5). Size: small.
  - **No** to our own star ratings and to surveys. A review helps a studio on Google, not on its own site.
- **Support?** Mason-
- **Priority?** Mason-

#### MG58. Promotions and links (MS22, MS23)
- **Mindbody:** limited-time promotions, and marketing links that open one offer or class, with a copy-link button.
- **We have:** a coupon with dates and a use limit, a dated announcement on the home page, and an address and preview for everything bookable.
- **Suggested:** **Later, P3.** Size: small. A copy-link button on the Manage pages, and links that carry a coupon and record where the visitor came from. Sending an offer out is MG54.
- **Support?** Mason-
- **Priority?** Mason-

#### MG59. An AI front desk (AI1 to AI10, PL6)
- **Mindbody:** AI Concierge (new 7/8/2026) on the top plan, or as an add-on to Accelerate. It answers clients by text and web chat at any hour, books and cancels inside the chat, texts back missed callers, records each enquiry as a lead and hands off to staff through a shared inbox. Rivals charge \$160 to \$399 a month for the same.
- **We have:** no chat and no AI. The facts an assistant needs are already studio data: the schedule, prices, the cancellation policy and the Getting Started questions.
- **Options:**
  - **A.** A chat on the studio's site that answers from the studio's own data and links to the right booking page. When it isn't sure, it hands the question to the staff inbox (MG46). It doesn't book.
  - **B.** A, plus booking and cancelling in the chat, and the same by text.
  - **C.** None.
- **Suggested:** **Later, P3, option A.** Size: medium. The running cost is small (7.10).
  - It's the feature Mindbody is pushing hardest in 2026, so some studios will ask.
  - The plain lists in 6.10 (clients at risk, the weekly summary) are worth more to an owner and need no AI.
  - **No** to AI-written campaign text (AI8) and to partner AI agents (AI10), which would need a public API first.
  - AI help for staff (AI9, PL6) belongs with the help pages in 6.11.
- **Support?** Mason-
- **Priority?** Mason-

### 6.8 Apps, website and channels

#### MG60. An app on the phone (AW1, AW2, AW3, AW4, MS9, SF30, HW1)
- **Mindbody:** a branded app in the app stores under the studio's name, as an add-on at about \$249 a month, with push messages the studio writes. Staff have the Mindbody Business app.
- **We have:** a website that works well on a phone, for members and staff. VAMP Phase 16 adds "Add to Home Screen" and says "No service worker", so no push.
- **The facts** (7.8):
  - A website can send push notifications. On Android and on a computer it takes one tap. On an iPhone the member first has to add the site to the home screen.
  - It costs nothing: no store account, no review, no fee.
  - A store app is a different matter. Apple's rules make each studio submit its own app from its own developer account, or make us ship one shared app where members pick their studio. Rivals charge \$97 to \$250 a month for a branded app.
- **Options:**
  - **A.** Push from the installed site: reminders, waitlist offers, "class cancelled", and alerts for staff. It needs a small service worker that only shows notifications, so it reopens that line of Phase 16 for this one purpose.
  - **B.** One shared app in the stores that wraps the site, with a studio picker.
  - **C.** An app per studio from the studio's own Apple account, as a paid extra.
- **Suggested:** **Yes, option A, P2**, straight after VAMP Phase 16. Size: medium. **Later, P4** for B and C: come back to them when a studio says it won't sign without an app in the store.
- **Support?** Mason-
- **Priority?** Mason-

#### MG61. Our pages inside the studio's own website (AW6, AW7, AW8, AW9, AW17, MP16, DV14)
- **Mindbody:** widgets for the schedule, appointments, staff, sign-up, memberships, gift cards and prices, with a snippet that drops any of them into Squarespace, Wix or WordPress.
- **We have:** our site is the studio's website, and our pages refuse to load inside another site. VAMP Phase 29 adds a schedule that other sites can show.
- **Why it matters:** a studio leaving Mindbody already has a website it paid for, with Mindbody's widgets in it. "Swap the widgets" is a far smaller ask than "replace your website".
- **Suggested:**
  - **Yes, P1** if we sell to Mindbody studios (OQ-1): move VAMP Phase 29 up, and let a studio run our pages on a sub-address of its own site (such as book.studio.com) in its own colours, with its main menu linking there.
  - **Later, P3:** the same for appointments, memberships and prices, gift cards and sign-up, one at a time. Size: medium each.
  - Checkout always stays on our own pages. A card form inside someone else's page is fragile.
  - **No** to a booking tab on Facebook and to deal sites (MP16).
- **Support?** Mason-
- **Priority?** Mason-

#### MG62. Being found on Google (MP8, MP9, AW16)
- **Mindbody:** a Book button on the studio's Google listing (Reserve with Google), its classes sold through Google and two health networks for a fee per sale, and search set-up for its hosted websites.
- **We have:** each page has a title, a description and a link preview, and each site has a sitemap. There's no business markup and no Book button.
- **The facts** (7.9): Google's booking programme isn't open sign-up. A vendor fills in an interest form that "may not receive a direct response", several mid-size rivals aren't in it, and classes that need a membership don't qualify. The free route is the booking link a studio adds to its own Google Business Profile, and that can only be pasted in by hand.
- **Suggested:** **Yes, P2.** Size: small.
  - A set-up checklist for the owner with the exact links to paste into the Google Business Profile.
  - Business markup on the home, location, class and event pages, so Google shows the studio's hours, address and coming events.
  - A file for AI crawlers.
  - **Later, P4:** apply to Google's programme once ten or more studios are live.
  - **No** to selling through affiliate networks (MP8).
- **Support?** Mason-
- **Priority?** Mason-

#### MG63. ClassPass, Wellhub and Wellpass (MP10 to MP15)
- **Mindbody:** ClassPass syncs the schedule and reservations by itself. Mindbody and ClassPass have the same owner, which merged with Wellpass's owner in March 2026. Wellhub comes through a partner.
- **We have:** nothing.
- **The facts** (7.9):
  - ClassPass has an API for booking software, behind a partner login and by request. It lists more than 80 integrated systems, small ones among them, and no fee to the software vendor was found.
  - Wellhub's API documents are public. Its engineers review each request.
  - A studio can be on either without any integration, by managing its spots and check-ins by hand in their own portals.
  - Both reserve a spot, so both need MG3.
- **Suggested:** **Later, P3**, or P2 if small yoga and Pilates studios are a target (OQ-1).
  - Now, at no cost: a help page on running ClassPass and Wellhub by hand beside us, and their names as payment methods at check-in so those visits are counted (MG32).
  - Ask both for access when the first studio that depends on them is ready to sign. Approval is theirs, with no published timeline.
  - Build after access comes. Size: medium to large each.
  - The risk: ClassPass belongs to Mindbody's owner.
- **Support?** Mason-
- **Priority?** Mason-

#### MG64. The Mindbody marketplace (MP1, MP2, MP4, MP5, MP6, MP7)
- **Mindbody:** a consumer app and website where over 3 million people search for studios, with promoted offers, last-minute deals, and a fee of 20% of a new client's first purchase, capped at \$30.
- **We have:** each studio has its own website. We take no commission on anyone's clients.
- **Suggested:** **No.** Software can't produce 3 million shoppers. Our answers are Google (MG62), referrals (MG56), ClassPass (MG63), and the line "we never charge you for your own clients".
- **Support?** Mason-
- **Priority?** Mason-

#### MG65. Website extras (AW10, AW11, AW12, PL18, PL19, PY13)
- **Visitor tracking (AW12):** **Later, P3.** Size: small to medium. The studio pastes in its Google Analytics or Meta Pixel ID. Our security rules allow only our own scripts today, so each outside script is a deliberate addition.
- **Other languages (AW10, PL18):** **No**, until a studio that needs one is ready to sign. Every label is fixed English text, so it's a large job.
- **Other currencies and countries (AW10, PL19, PY13):** **No**, until a studio outside the US is ready to sign. It brings currency formats, a Square account per country, that country's tax, and the extra bank check for European cards.
- **Sign-in by an emailed code at checkout (AW11):** see MG42.
- **Suggested:** as marked on each line.
- **Support?** Mason- (name any you'd move)
- **Priority?** Mason-

### 6.9 Video

#### MG66. Livestream and video on demand (CL22, VD1, VD2, VD3, VD6)
- **Mindbody:** livestream classes as an add-on from \$49 a month, a video library at \$99 a month, a paywall by pass or membership, and Zoom through a partner at \$69 a month.
- **We have:** a home-page section can show one video. The gate a paywall needs exists: classes and products can be limited to membership levels. [[Video Streaming Platform]] is a separate plan.
- **Options:**
  - **A.** A class or event can carry a private link (Zoom or any other) that only the people booked or entitled can see, with an "online" marker on the schedule.
  - **B.** A video library page. The studio pastes in links from its own video host, and each video is limited to chosen membership levels. We host nothing.
  - **C.** Our own hosted video and player. That's the Video Streaming Platform plan.
- **Suggested:** **Yes, P3** for A (small). **Later, P3** for B (small to medium). C stays in its own plan.
  - In Washington a recording is generally a taxable digital product, which is one more reason for MG34.
- **Support?** Mason-
- **Priority?** Mason-

#### MG67. Video and tracking features I'd leave out (VD4, VD5, VD7, VD8, VD10)
- **Virtual classes listed in a consumer app, and Mindbody Flex (VD4, VD5):** there's no consumer app to list them in.
- **Heart-rate tracking, leaderboards and challenges (VD7, VD8, VD10):** these matter to cycling and interval-training studios. Mindbody is retiring its own version.
- **Suggested:** **No** to all five.
- **Support?** Mason- (name any you want kept)
- **Priority?** Mason-

### 6.10 Reports and data

#### MG68. A free, full copy of a studio's data on any day (DT9, DT10)
- **Mindbody:** a full export only for a studio that's cancelling, for a fee of about \$500, with 30 days of access after notice. It leaves out client forms and signed waivers, and saved cards go only to another card processor.
- **We have:** no export beyond single reports. Each studio has its own database, so a full copy is simple for us to produce, but no page or written process does it.
- **Suggested:** **Yes, P1.** Size: small to medium.
  - An owner page with "Download everything": people, memberships, passes, purchases, payments, visits, bookings, gift cards, balances and signed waivers, as files a spreadsheet can open.
  - A list that ties each person to their Square customer and saved cards, so a studio that leaves can keep billing its members elsewhere.
  - This is the promise in 7.1. It has to exist before we make it.
- **Support?** Mason-
- **Priority?** Mason-

#### MG69. Clients at risk, and first and last visits (RP13, RP21, RP22)
- **Mindbody:** "Clients at Risk" (new 9/22/2026) and "Big Spenders" lists worked out for the owner, and reports of first visits, last visits and retention.
- **We have:** none of it. No first-visit date, no "days since last visit", and no total spend per person.
- **Suggested:** **Yes, P2.** Size: small to medium.
  - One "who needs attention" page by plain rules the owner can read: new this month, no visit in 21 days (the studio sets the number), membership ending, payment failed (MG23), and top spenders.
  - Each list can be emailed or downloaded (MG43).
  - A rule the owner understands beats a score they don't.
- **Support?** Mason-
- **Priority?** Mason-

#### MG70. A weekly summary for the owner (RP20, RP25, RP27)
- **Mindbody:** a weekly AI-written summary by email on every plan, reports emailed on a schedule, and favourite reports.
- **We have:** nothing is sent to the owner, though the job runner that would send it exists.
- **Suggested:** **Yes, P2.** Size: small to medium.
  - A Monday email to the owner: last week's revenue, new and cancelled memberships, visits, the fullest and emptiest classes, failed payments and the people who need attention, each with a link.
  - Plain numbers. It needs no AI.
  - **Later, P3:** any report emailed on a schedule (RP25). **No** to saved views (RP27).
- **Support?** Mason-
- **Priority?** Mason-

#### MG71. Money and membership reports beyond VAMP Phase 14 (RP1, RP5, RP6, RP7, RP8, RP9)
- **Mindbody:** sales by product, staff member and location; refund, gift card and balance reports; revenue per class; autopay reports; and membership reports with churn.
- **We have:** the Business Overview, Membership Revenue, Event Payments, Refund Effectiveness and the margin report for one class run. VAMP Phase 14 adds income by date range, payment method and kind of product.
- **Suggested:** **Yes, P2**, as one reports phase after Phase 14. Size: medium. In this order:
  - memberships: new, cancelled, churn rate and ending soon (RP9);
  - autopay: coming charges, declines with the reason, and cards about to expire (RP8, with MG23);
  - what the studio owes: unspent gift cards and balances (RP6);
  - sales by product, with best sellers (RP1);
  - every refund (RP5, with MG33);
  - all classes ranked by revenue (RP7).
- **Support?** Mason-
- **Priority?** Mason-

#### MG72. Dashboards, appointment reports and downloads (RP12, RP16, RP17, RP19, RP23, RP24, RP26, RP29, DT7)
- **A download on every report page, with its own permission (DT7):** **Yes, P2.** Size: small.
- **A list of people who haven't signed the waiver (RP12):** **Yes, P2.** Size: small. It comes with the filters in MG43.
- **Appointment reports (RP17):** bookings, revenue and how full each provider is. **Later, P3**, or P2 if massage and spa studios are a target (OQ-1).
- **Filters and drill-down on the Business Overview (RP19):** **Later, P3.**
- **Stock reports (RP16):** after merchandise (VAMP Phase 24).
- **Excel and PDF files and print layouts (RP26):** **No.** The CSV files open in Excel.
- **Goals, and forecasts that include classes and events (RP24):** **No.**
- **A feed for business-intelligence tools (RP29):** comes with an API (MG74).
- **Comparing with similar businesses (RP23):** **No**, until many studios are on the platform.
- **Suggested:** as marked on each line.
- **Support?** Mason- (name any you'd move)
- **Priority?** Mason-

#### MG73. Privacy: a member's own data, and the health note (DT12, CR31, PL16)
- **Mindbody:** a client can ask to see, move or erase their data, and the studio approves or denies it.
- **We have:** a member can't download or delete their data, and an admin has no tool to erase a person. There's no privacy policy page. We hold one piece of health information: the optional health note on the waiver, which instructors see at check-in.
- **Why it matters:** Washington's My Health My Data Act covers health details that a studio collects. It asks for a separate health-data privacy policy linked from the home page, a consent for health details that's separate from accepting terms, and deletion on request within 45 days. People can sue under it. I'm not a lawyer, and one should confirm how it applies to Knotty Yoga (7.12).
- **Options:**
  - **A.** Keep the health note and build what the law asks for.
  - **B.** Stop asking for the health note. The instructor asks in person.
- **Suggested:** **Yes, P1, option A.** Size: small to medium.
  - A privacy policy page and a health-data policy page for each studio, from a template the studio edits, linked in the footer.
  - The health note gets its own consent line on the waiver.
  - An admin tool that exports one person's data, and one that erases a person while keeping the money records the studio has to keep.
  - "Download my data" and "delete my account" requests on My Account.
  - Option B is cheaper and removes the risk. Instructors would lose the note they see at check-in.
- **Support?** Mason-
- **Priority?** Mason-

#### MG74. A public API, webhooks and connectors (DV1 to DV17, DV19, AI10, AW17, RP29)
- **Mindbody:** a public API with about 150 operations, about 40 kinds of webhook, and an integrations store. It charges for API use, and its partners bill studios \$65 to \$260 a month each.
- **We have:** our `/api` routes serve only our own site. We send no webhooks. Four connections are built in: Square, email sending, a calendar feed and video embeds.
- **Suggested:** **Later, P3.** Size: medium to large.
  - A read-only API with a key per studio: schedule, people, visits and sales.
  - Webhooks for a booking, a sale and a new member.
  - One connection to an automation service such as Zapier. That reaches accounting, mailing and spreadsheet tools in one step (DV8, MS25, DV17).
  - Our edge would be that it's in the price.
  - **No** to an integrations store and partner network APIs (DV6, DV7) until many studios are on the platform.
- **Support?** Mason-
- **Priority?** Mason-

### 6.11 Selling the platform to other studios

None of these is a feature a member sees. They're what has to exist before a second studio pays us.

#### MG75. Billing the studios (PL1)
- **Mindbody:** four plans with features switched on by plan, billed under an order form.
- **We have:** every studio gets every feature, and we have no way to bill a studio at all.
- **Suggested:** **Yes, P1**, timed to the first paying studio. Size: small to medium.
  - For the first ten studios: a monthly subscription from our own Square account, set up by hand. No code.
  - After that: a plan record per studio with its start date and its "free until" date, text-message use added at cost, a card on file, and a notice to us when a payment fails.
  - No feature tiers (7.2).
- **Support?** Mason-
- **Priority?** Mason-

#### MG76. Setting a studio up (PL3, ML6, SF4, PY1)
- **Mindbody:** a specialist leads set-up, about 30 days for one location.
- **We have:** we set each studio up by hand, with no written runbook. Square keys, mail settings and many timing settings can be changed only by us. A new studio starts with a baseline catalog, and a site's look exports and imports as one file.
- **Suggested:** **Yes, P1.** Size: medium.
  - A written runbook for us, and a set-up checklist page for the owner: logo and colours, locations, first classes, prices, waiver, Square, the Google links.
  - "Connect with Square": the owner signs in to Square and approves us, in place of us pasting keys. It's also what a platform fee (OQ-3) would need.
  - Owner pages for the settings only we can change today.
  - **Later, P3:** a sign-up page where a studio creates itself, and copying products, prices, classes and policies from a template studio (ML6).
- **Support?** Mason-
- **Priority?** Mason-

#### MG77. A Mindbody importer (DT1, DT2, DT3, DT4, DT6, PL4)
- **Mindbody:** its own team moves a new customer's data in, and "fees may apply". There's no import a studio can run itself.
- **We have:** no import of any kind. People arrive one at a time, and a quick account emails a welcome straight away.
- **Suggested:** **Yes, P1** if we sell to Mindbody studios (OQ-1). Size: large. Do the first one or two studios by hand, then build these in order (7.3):
  - people from a spreadsheet file, with no email sent until go-live. It works for any previous system, not only Mindbody;
  - opening balances and gift cards;
  - memberships, each with its first charge date;
  - class packs, which need VAMP Phase 9;
  - visit and purchase history, to read only;
  - bookings for the next two weeks;
  - a "set your password" email at go-live, and the waiver signed again at first sign-in;
  - duplicates, which need account merge (VAMP Phase 12).
- **Support?** Mason-
- **Priority?** Mason-

#### MG78. Getting saved cards across (DT5)
- **Mindbody:** hands stored cards to another card processor only, never to the studio, and has to start the transfer itself.
- **We have:** card numbers never touch our servers, which is right. Nothing links cards that Square has imported to our people, and nothing asks members to add a card.
- **Suggested:** **Yes, P1**, with MG77. Size: medium.
  - An "add your card" campaign: an email to each imported member with their own link, a list for the owner of who has and hasn't, and reminders.
  - A tool that links cards Square imported into the studio's account to our people and memberships.
  - Written steps for the studio to ask Mindbody for the transfer.
  - Rivals say most cards don't make it across, so the campaign is the part that has to work.
- **Support?** Mason-
- **Priority?** Mason-

#### MG79. Help pages, a status page and support tools (PL7, PL12, AI9, PL6)
- **Mindbody:** a help library, courses, an owner community, a monthly product-updates feed, a public status page, and phone, chat and email support.
- **We have:** nothing for owners or staff. Operators have a health check and an alerts email, and nothing is public.
- **Suggested:** **Yes, P2.** Size: medium, and ongoing.
  - A help site for owners and staff. The step-by-step test instructions we already write for each feature are the first draft.
  - A public status page, from a hosted service.
  - A "what's new" note inside the product.
  - A way for us to open a studio's site as its administrator to help, with the studio's consent and a record of it.
  - Support hours and a response time are a promise, not code (OQ-2).
  - **Later, P3:** an assistant that answers staff questions from the help pages (AI9).
- **Support?** Mason-
- **Priority?** Mason-

#### MG80. Terms, backups and trust (DT11, PL15, PL17, PL20)
- **Mindbody:** written terms on data ownership, data-protection terms, three hosting regions, security reports on request, and a 99.9% uptime figure.
- **We have:** no written terms between us and a studio, no terms of service or privacy policy on a studio's site, and no list of the outside services that handle member data. Our code has no backup step: backups rest on whatever the database host does, which I didn't check. There's been no outside security test, and there are no automated accessibility checks.
- **Suggested:**
  - **Yes, P1:** terms of service and data-processing terms, written once with a lawyer. They say the studio owns its data, that we act on its instructions, and which outside services we use (Amazon, Square, the mail service).
  - **Yes, P1:** a backup we run ourselves, and a restore we test on a schedule. Size: small to medium.
  - **Yes, P2:** an outside security test before the tenth studio. A one-time cost.
  - **Later, P3:** automated accessibility checks in the test run, and a published statement. Mindbody has no statement.
  - **No**, for now, to audit reports such as SOC 2 and to an uptime figure we'd have to pay out on (4.3).
- **Support?** Mason-
- **Priority?** Mason-

#### MG81. More than one location, and franchises (ML1 to ML9, ML13, ML14)
- **Mindbody:** for large groups: linked sites with shared client lookup, a head-office dashboard that pushes prices and classes to every site, franchise fees and royalties, roll-up reports, and a separate product for franchisors.
- **We have:** one studio can have several locations, each with its own address, time zone, rooms and staff, and a membership works at all of them. Nothing reaches across two studios.
- **Suggested:**
  - **Later, P3**, when a studio with two locations is ready to sign: a home location per member, the location on each sale, a location filter on the money and membership reports, prices by location, memberships limited to some locations, and a role limited to one location. Size: medium.
  - **No** to everything above a single studio: linked studios, head-office dashboards, franchise fees and custom work for large brands. That's a different business, and Mindbody sells it by quote.
- **Support?** Mason-
- **Priority?** Mason-

## 7. Competing with Mindbody (research)

Each idea ends with a verdict: **yes now**, **later**, **your call** (it's in the open questions) or **no**.

### 7.1 Studios leave over the contract, support and price, not over features

- **What the reviews say:** across 79 recent one- and two-star reviews, the contract came up in about a third, support in about 30%, onboarding in 23% and bugs in 16%. Price on its own was the trigger in about 6%. Of 40 Better Business Bureau complaints read, 24 were about billing.
- **Mindbody agrees.** Its own blog says "Pricing is often the first reason studio owners start exploring new software" and "You shouldn't have to fight to access your own data."
- **The easy attacks are closed.** The entry price is \$79, the website is free, AI summaries are on every plan, and a new customer pays no marketplace fee for 60 days. Being cheaper at the door won't win.
- **What Mindbody can't change is how it sells:** quoted tiers, order forms of one to three years, a paid exit, and a consumer login that belongs to Mindbody and not to the studio. In July 2025 it merged client logins across studios, and owners read that as Mindbody taking their clients.
- **Our offer is the reverse of each one.** Most of it is a promise, not code:
  - a published price, month to month, cancel any day;
  - a free download of all the studio's data on any day (in the decision list under *Reports and data*);
  - clients see only the studio's brand and web address, which is already true;
  - card payments go straight into the studio's own Square account and the saved cards live there, so leaving us never strands them, which is also already true;
  - a price that doesn't rise for a stated time. No competitor offers that.
- **One more that nobody offers:** free until the studio's Mindbody term ends, up to six months. A studio with eight months left on its order form can't justify paying for two systems. It costs us only revenue we wouldn't have had. Momence and Walla, the two products leavers name most, tie their switching offers to an annual contract.
- **Verdict: yes now** for the promises. The amounts are OQ-2.

### 7.2 What to charge

What a one-location studio pays for software each month, before card fees. Published prices, read 12/17/2026.

| Product | A month | Notes |
|---|---|---|
| Mindbody | \$79 published; owners report \$100 to \$575 | 12 to 36 month order form |
| Momence | \$60 or \$199 | Marketing \$160, AI inbox \$399 and a branded app \$250 on top; annual contract |
| Walla | \$299, \$499 or \$749 | Yoga, Pilates and barre only |
| WellnessLiving | \$69, \$199 or \$349 | |
| Pike13 | \$159, \$225 or \$286 | |
| Punchpass | \$59, \$99 or \$149 | Simple class studios |
| Jackrabbit | from \$49 | Kids' dance and gymnastics |
| iClassPro | \$139, \$199 or \$299 | Kids' programmes |
| Amilia | \$99 plus 1% of sales | Three of ten circus schools sampled use it |
| VAMP | from \$80 | The only circus-specific product |

- **The going rate:** a typical one-location studio pays \$150 to \$300 a month. Reviewers call \$50 to \$130 fair and start saying "overpriced" at \$250. That's from a handful of reviews, so it's a hint, not a measurement.
- **Extras are where rivals earn:** a branded app is \$97 to \$250 a month, marketing email and texts \$109 to \$329, and an AI assistant \$160 to \$399.
- **Our costs:** hosting is about \$40 a month for the whole platform today ([[Deploying to AWS]]), and one more studio adds little until the server has to grow. Text messages are the one real cost per studio (7.7). The limit is your support time, not hosting.
- **Your target** in [[Consulting and Extra Revenue]] is at least \$5,000 a month. That's 51 studios at \$99, or 34 at \$149.
- **What I'd do:** one plan with everything in it, \$99 a month per location, text messages billed at cost. No tiers, because Mindbody's tiers are one of the main complaints and "everything, one price" is easy to say. The first ten studios get six months free in return for feedback and a quote we can publish.
- **Verdict: your call** (OQ-2). The only code this needs is billing the studios, which doesn't exist yet (in the decision list under *Selling the platform to other studios*).

### 7.3 Moving a studio off Mindbody is a feature to build

Every rival moves studios by hand, in two to eight weeks. The horror stories are about lost cards and double charges. Nobody has an importer a studio can run itself.

- **Mindbody's terms rule out the shortcuts.** They forbid scraping, sharing a login, and using the service or its API "to build any competing products". So an importer has to read the files the owner downloads personally: Mindbody's own report exports, and its paid full export (about \$500).
- **What moves, and how:**

| Data | How it leaves Mindbody | What we do |
|---|---|---|
| Client profiles and contact details | Free report exports | Import, matched on email; carry the opt-outs across |
| Memberships and autopay dates | The members report | Rebuild each one; the first charge lands on the date Mindbody would have charged |
| Pass balances | A report that needs Accelerate or higher, or the paid export | Import the visits left and the expiry date |
| Visit and purchase history | Reports, split by year | Import as read-only history |
| Gift cards and account credit | The paid export | Import the balances |
| Saved cards | Processor to processor only, and Mindbody has to start it | Import through Square; ask the rest to re-enter their card |
| Passwords | Never | A "set your password" email at go-live |
| Signed waivers | Only "signed" and the date | Sign again at first login or first check-in |
| Future bookings | Schedule exports | Import about two weeks, or ask clients to rebook |

- **Saved cards are the hard part.**
  - Mindbody's cards sit with Stripe, under Mindbody's account. Stripe releases them only to another certified processor, and only when Mindbody asks. That can take from days to months.
  - Square documents a one-time import that takes up to 15 business days. A 2024 post from Square staff limits it to accounts that have an account manager; a July 2026 thread shows it working. Whether a small studio qualifies is unknown (7.14).
  - Rivals report that most cards don't make it. Momence's answer to "do saved cards transfer?" is "Most of the time, no". So the fallback has to exist from day one: an email to each member with their own link to re-enter a card.
- **Autopay never transfers.** Every vendor rebuilds it: import with billing switched off, put each member's first charge on their existing date, run both systems for one cycle, and cancel Mindbody only after a clean billing run.
- **The order that works:** read the order form for the term end; open the Square account; ask for the card transfer and the paid export while the Mindbody site is still active; go live; run one clean billing cycle; then let the notice take effect. Giving notice first cuts data access to 30 days. A studio should start about three months before its renewal date.
- **Verdict: yes now**, if we sell to Mindbody studios at all (OQ-1). Do the first one or two by hand with a studio that's willing, then build the importer from what that teaches. The pieces are in the decision list under *Selling the platform to other studios*.

### 7.4 Card fees are half of what rivals earn

- **The numbers:** Andreessen Horowitz estimated in 2020 that Mindbody made about \$250 a month per customer, \$100 of it from card fees. The European vendor bsport earns 40% of its revenue that way. Mindbody's rates are unpublished; a consultancy reports 3.6% plus 30¢ online.
- **Where we are:** each studio uses its own Square account and pays Square directly. We earn nothing on payments. You chose this in the VAMP plan, and Stripe's platform product was turned down there.
- **The option that keeps that choice:** Square lets an app add its own fee to each payment when the studio connects its account by signing in to Square (today we enter each studio's keys by hand). The money and the cards still belong to the studio's account. At half a percent, a studio taking \$15,000 a month in cards would pay us \$75 a month, which nearly doubles a \$99 subscription.
- **The cost:** it muddies "one price, everything included", and the studio would pay more than Square's normal rate. It's a different thing from the client-facing fee you called tacky, because members never see it. Studios do.
- **Verdict: your call** (OQ-3). My default is no for now: the plain promise is worth more while nobody knows us.

### 7.5 Who to sell to first

- **Circus, aerial, acro and pole schools.**
  - Somewhere between 250 and 1,000 in the US. Nobody has counted since 2010, when it was "some 250".
  - One product is built for them: VAMP, from \$80. Of ten school websites sampled, three run on Mindbody, three on Amilia, and one each on four others.
  - It's the closest fit to what we've built and to where the VAMP plan lands us. Walla's terms exclude them outright.
  - 51 schools at \$99 meets your target. That's between 5% and 20% of the niche.
- **Small yoga, Pilates and barre studios leaving Mindbody.**
  - 37,377 studios in the US, and the largest pool of unhappy Mindbody customers.
  - Crowded: Momence, Walla, WellnessLiving, Arketa and Punchpass all want them.
  - They expect things we don't have: a booked spot in a membership class, class packs, late-cancel fees, text reminders, a ClassPass link and a phone app.
- **Dance, gymnastics, ninja and parkour schools.**
  - 14,622 dance studios alone. They have the same shape as circus schools: runs of classes, make-ups, families, skills.
  - They run on term tuition and payment plans, which you turned down in the VAMP plan. Jackrabbit and iClassPro are entrenched. If you pick this group, those two decisions are the first to revisit.
- **Massage and spa.**
  - 22,060 spas. Our appointment booking is solid.
  - They expect treatment notes, intake forms, deposits, tips and text reminders. Leavers in this group go to Vagaro, Mangomint and Jane.
- **What I'd do:** the circus group first, and the small yoga studios second. Five things serve both: booked spots with a waitlist in membership classes, passes, text messages, the Mindbody importer, and billing the studios.
- **A note on size:** the research report calls the circus niche "a beachhead, not a business", worth under \$1 million a year in software. That's a venture investor's measure. For one person, 50 to 100 schools is \$5,000 to \$10,000 a month.
- **Verdict: your call** (OQ-1). The suggestions in section 6 assume my pick.

### 7.6 The VAMP phases a Mindbody studio needs first

The VAMP plan is ordered for a circus school. A studio coming from Mindbody would miss these soonest:
- **Phase 9, punch cards and points.** Every Mindbody studio sells class packs.
- **Phase 28, paid drop-ins.**
- **Phase 12, account merge.** An import always produces duplicate people.
- **Phase 25, dependents.** Mindbody's Family Accounts.
- **Phase 29, the schedule on the studio's own website.** Every Mindbody studio has its widgets there now.
- **Phase 24, merchandise.**
- **Phase 14, the accounting report.**
- **Verdict: later.** When we write the phases for this plan, I'd move 9, 28 and 12 up. Nothing changes in the VAMP plan until you say so.

### 7.7 Text messages and email: what they cost and what the law asks

- **What a text costs:** about 1.3¢ in the US. That's 0.83¢ to the provider (Twilio's price) plus a carrier fee of about 0.4¢. A long message counts as two.
- **A studio's bill:** 1,000 texts a month comes to about \$15 at Twilio or Amazon and \$11 at Telnyx, with the phone number and the monthly registration fee included. 5,000 a month is \$44 to \$66.
- **Every studio registers as its own sender.** The US carriers require it for texts from an ordinary number.
  - It takes the studio's legal name, its tax ID, and a website with a privacy policy and terms.
  - It costs about \$20 once, then \$1.50 to \$10 a month.
  - Approval takes days to weeks.
  - A toll-free number is the other route: free to verify, 3 to 15 business days, the same paperwork.
  - We can't register once for all studios. So text messaging is a set-up step for each studio, not a switch.
- **What rivals charge:** Arketa bills 20¢ a text past its allowance. Walla includes 2,000 to 10,000 texts in plans of \$299 to \$749. Mindbody includes text reminders from Accelerate up.
- **The law on texts** (the Telephone Consumer Protection Act):
  - A reminder or other service text needs the person's consent, spoken or written.
  - A marketing text needs written consent, and that consent can't be a condition of buying anything.
  - "STOP" and six similar words have to end the messages, within ten business days at the latest.
  - The penalty is \$500 a text, up to three times that when it was wilful, and people can sue directly.
  - Some states add quiet hours. Florida, Oklahoma and Maryland are reported to allow texts only from 8 a.m. to 8 p.m., and three a day.
  - The providers add rules of their own: keep proof of each consent, and tell people how to opt out.
- **What that means for the build:** a verified phone number, a consent record with its date and wording, opt-out handling, quiet hours in the location's time zone, a registration per studio, and a count of texts per studio for billing.
- **Email in bulk:**
  - Gmail, Yahoo and Microsoft set rules for anyone who sends their users about 5,000 messages a day: mail signed for the sender's own domain, one-click unsubscribe on marketing mail, and spam complaints under 0.1%.
  - US law asks for a postal address in every marketing email and an opt-out honoured within ten business days.
  - Sending costs 10¢ per 1,000 emails at Amazon.
  - So each studio's newsletter should go out from the studio's own domain. Then one studio's complaints can't hurt another studio's delivery, or the delivery of receipts and reminders.
- **Verdict: yes now** for service texts and a simple newsletter, at the priorities in MG51 and MG54. **No** to marketing texts: the consent rules are stricter and the penalty is per message.

### 7.8 A phone app

- **A website can already do most of it.**
  - Push notifications work from a website on Android and on computers, after one tap to allow them.
  - On an iPhone or iPad they've worked since iOS 16.4, but only after the member adds the site to the Home Screen and then taps to allow them.
  - There's no fee, no store account and no review.
  - Not every member will do the iPhone steps, so email stays the fallback.
- **Why this reopens one line of VAMP Phase 16:** that phase says "No service worker". A push needs a small one on Android and on computers. It would only show notifications, and it would store no pages. A newer iPhone method needs none.
- **An app in the stores is a different size of job.**
  - Apple charges \$99 a year and Google \$25 once.
  - Apple's rule for apps made from a template: each business submits its own app from its own developer account, which needs a registered legal entity. The alternative is one shared app in which members pick their studio.
  - Rivals charge for it: PushPress \$97 a month, Zen Planner \$99, Vagaro \$100, and fitDEGREE \$150 plus \$250 to set up. Mindbody's is about \$249 by a competitor's account.
  - A store app is also what Square's small card reader and Tap to Pay need. Square Terminal needs no app (7.11).
- **Verdict: yes now** for push from the installed site, after VAMP Phase 16 (MG60). **Later** for store apps, when a studio won't sign without one.

### 7.9 ClassPass, Wellhub and Google

- **ClassPass:**
  - It has an API for booking software, behind a partner login, with access by request.
  - Its site lists more than 80 integrated systems. Small ones are among them: Arketa, Walla, fitDEGREE, Wodify and bsport.
  - No fee to the software vendor was found.
  - A studio can list without an integration and manage its spots by hand.
  - ClassPass belongs to the company that owns Mindbody, so approval isn't something to count on.
- **Wellhub** (formerly Gympass): its developer documents are public. A check-in has to be confirmed within 20 minutes. A manual partner portal covers studios with no integration. Requests to integrate are reviewed.
- **EGYM Wellpass:** free for US studios, with a QR code at check-in. It needs nothing from us.
- **Google:**
  - Its booking programme takes vendors through an interest form that "may not receive a direct response".
  - For fitness it lists only a link through to the studio's own booking page, and it excludes services that need a membership.
  - Momence, Mariana Tek, Arketa, Walla and Glofox aren't on its partner list, so being absent is normal.
  - The free route is the booking link on the studio's Google Business Profile. Google's API can't set it, so the owner pastes it in.
- **Verdict: later** for the two integrations, with the free steps now (MG63). **Yes now** for the Google checklist and markup, at MG62's priority.

### 7.10 AI

- **What rivals charge:** \$160 to \$399 a month for an AI front desk. Mindbody includes its own on the top plan and sells it as an add-on below that.
- **What it would cost us to run.** An estimate, for a chat that answers from the studio's own data:
  - Each reply reads about 8,000 tokens (the studio's schedule, prices and policies, plus the conversation so far) and writes about 300. A conversation is four replies.
  - At Anthropic's list prices on 11/3/2026, one conversation costs about 0.4¢ on Claude Haiku 5.5, about 8¢ on Claude Sonnet 5.5 and about 15¢ on Claude Opus 5.5. (Per million tokens read and written: \$0.10 and \$0.50, \$2 and \$10, \$4 and \$20.)
  - A studio with 500 conversations a month would cost us about \$2, \$38 or \$76. Caching the studio's facts between replies lowers the last two.
  - Which model answers well enough is a test for when we build it.
- **The risks aren't the cost:**
  - a wrong answer about a price or a policy, given in the studio's name;
  - a member's messages going to an outside AI service, which the privacy policy and our terms would have to say;
  - people trying to make it say things it shouldn't.
- **So option A in MG59 is narrow on purpose:** it answers only from what the studio has published, links to the booking page without booking, hands off when it isn't sure, and keeps every conversation for the owner to read.
- **Where AI isn't needed:** the at-risk list and the weekly summary (MG69, MG70) are plain rules and plain numbers. Mindbody sells both as AI.
- **Verdict: later** (MG59).

### 7.11 Payments: what Square can do for us

- **More ways to pay on the card form we already use:** Apple Pay, Google Pay, bank debit, Cash App Pay and Afterpay.
  - A card online costs the studio 2.9% plus 30¢. Bank debit costs 1%, at least \$1 and at most \$5. Afterpay costs 6% plus 30¢.
  - Apple Pay needs each studio's web address registered with Square.
  - A wallet can't be saved for later charges, so a membership still needs a card.
  - Bank debit is US only, takes two to three business days and can be reversed for 60 days. Recurring charges to a saved bank account are a closed trial at Square (Square staff, October 2026), so memberships can't use it yet.
- **The card-on-file rate isn't confirmed.** Square publishes 3.5% plus 15¢ for a card on file and 2.9% plus 30¢ for a card online. Which one applies to a renewal we charge through the API, the documents don't say. On a \$120 membership that's \$4.35 or \$3.78. Plan for the higher (7.14).
- **Refunds:** Square keeps its fee when a payment is refunded, and refunds can go back up to a year.
- **Saved cards refresh themselves.** When a bank replaces a card, Square updates the saved card where the bank takes part, and sends a notice. We don't listen for it, so our copy of the expiry date and last four digits goes stale (MG23, MG36).
- **Failed charges:** Square's advice is two or three more tries, at least 24 hours apart (MG23).
- **At the desk:** our server can drive a Square Terminal (\$299) with no app. The small reader (\$59) and Tap to Pay on a phone need an app from the stores. A card that's tapped or inserted costs 2.6% plus 15¢.
- **A platform fee:** Square lets an app add its own fee to each payment.
  - The studio has to connect by signing in to Square, not by giving us keys.
  - The fee is capped at 90% of the payment, doesn't apply to cash or gift card payments, and lands in our own Square account.
  - Square's sign-in tokens expire after 30 days, so the server has to renew them.
- **Gift cards:** Square's own gift card product charges 2.5% to load a card. Ours is our own ledger and costs nothing.
- **Stripe, for comparison:** a card is 2.9% plus 30¢, and bank debit 0.8%, capped at \$5. Its platform product adds \$2 a month per active account and 0.25% plus 25¢ per payout when the platform sets the prices. VAMP Phase 13 uses each studio's own Stripe keys, which avoids that.
- **Verdict: yes now** for hearing from Square and for retries (MG36, MG23). The other items are at the priorities in MG38.

### 7.12 Rules that come with the features

I'm not a lawyer or an accountant. This is what the research found, so that the right question reaches the right professional.

- **Sales tax in Washington:**
  - A business that gets more than half of its use or revenue from exercise classes, strength programs or personal training is an "athletic or fitness facility", and what it charges is taxed as a retail sale.
  - Yoga, tai chi, chi gong and martial arts classes held outside such a facility aren't retail sales. The Department of Revenue says the same of dance and gymnastics. Aerial and acrobatics aren't named.
  - Since 10/1/2025, "live presentations" are retail sales: workshops, courses and seminars given to a group. The exclusions were amended on 7/1/2026, and the category is set to end on 1/1/2029.
  - Massage isn't a retail sale, unless it's bundled with something taxable under one price. A bundle is taxed whole unless each part has its own price.
  - The state rate is 6.5%. With local tax it's about 7.7% to 10.5%, by address, and the Department has a free rate lookup.
  - Gift cards are taxed when they're spent, not when they're bought.
  - New York City and Texas draw the lines differently.
  - Square adds only the tax we tell it to. Rate services start at \$39 to \$99 a month (TaxJar) and about \$237 a month (Avalara).
- **Gift cards:**
  - Federal rule: no expiry sooner than five years, and limits on fees.
  - Washington: a gift certificate someone paid for can't expire and can't carry fees, and a balance under \$5 has to be paid in cash on request. Expiry is allowed on a certificate given away as an award, a loyalty reward or a promotion, or donated to a charity.
- **Memberships that renew:**
  - No federal "click to cancel" rule is in force. A court threw out the Federal Trade Commission's 2024 rule on 7/8/2025, and the agency started over in March 2026.
  - California's law is the strictest, and New York, Colorado and Virginia are close to it. It asks for clear terms before the purchase; a separate consent to the renewal; a record of that consent kept for three years; a confirmation that says how to cancel; a reminder 15 to 45 days before a term of a year or longer renews; notice of a price change 7 to 30 days ahead; and cancelling online, with at most one offer to stay beside a cancel button that stays in view.
  - Washington's health studio law may cover a studio that sells memberships. It asks for a written contract and a written price list, three business days to cancel, the right to cancel on death, disability or a move of more than 25 miles, contracts of at most 36 months, dues raised at most once a calendar year, and money taken before opening held in trust.
- **Health information:**
  - The federal health-privacy law (HIPAA) covers a studio only if it bills health insurance electronically. If one of our studios did, we'd need a signed agreement with it, even with the data encrypted.
  - Washington's rules for massage records: written within 24 hours, permanent, signed, and kept three years. The client's consent lasts a year.
  - Washington's My Health My Data Act covers health details a business collects from consumers. The studio is the "regulated entity" and we're its "processor", under a contract. It asks for a separate health-data privacy policy linked from the home page, a consent that's separate from accepting terms, and access or deletion within 45 days. People can sue under it.
- **Verdict: yes now** for two conversations: an accountant on sales tax (MG34), and a lawyer on the membership terms, the health note and our own terms with studios (MG27, MG73, MG80).

### 7.13 Support and trust as a one-person company

- **Support is Mindbody's second-biggest complaint** (about 30% of its bad reviews), and onboarding that failed is third (23%). It's also where one person is weakest.
- **So the promise should be small and kept:**
  - one way to reach us, stated hours, and a reply within one working day;
  - a separate route for "members can't sign in or pay";
  - Mindbody promises no response time at all (4.3).
- **What keeps the volume down:** the help pages and the set-up checklist (MG79, MG76), a public status page, and taking studios on at a pace you can support. I'd start at no more than two new studios a month.
- **"What if something happens to you?"** An owner will ask. The honest answers are already in the offer: the studio can download its data free on any day (MG68), its cards and money sit in its own Square account, and it can leave in any month. It's also worth writing down who could keep the servers running for 90 days.
- **Backups:** our code makes none. They rest on the database host's settings, which I didn't check. A backup we run, and a restore we test, come before a second studio's data (MG80).
- **Audits:** Mindbody shows HITRUST, SOC 1 and card-industry reports on request. Card numbers never reach our servers, so our card-security paperwork is the shortest kind. An audit such as SOC 2 is sized for a vendor with staff. My read is that small studios won't ask for one, and a group with several locations might.
- **Uptime:** nothing is measured today. Measure it for six months before promising a number.
- **Verdict: yes now** for the support promise (OQ-2), the backups and the status page. **No** to audits and an uptime guarantee for now.

### 7.14 What desk research can't answer

Each of these needs a person, a real studio or a test. None of them blocks marking up section 6.

1. **Will Square import saved cards for a small studio?** Its help page describes the import, and a 2024 post from its staff limits it to accounts with an account manager. Ask Square with a real case. Until then, plan on the "add your card" emails (MG78).
2. **Which rate does Square charge on our renewals:** 2.9% plus 30¢, or 3.5% plus 15¢? One Knotty Yoga renewal in the Square dashboard shows it.
3. **Are Knotty Yoga's workshops, series and aerial classes taxable in Washington?** An accountant, or a written ruling from the Department of Revenue (MG34).
4. **How does the health-data law apply to the waiver's health note?** A lawyer (MG73).
5. **What do Mindbody's export files really contain?** The column lists here come from other vendors' help pages. The first studio we move by hand will show the real files (MG77).
6. **Would ClassPass, Wellhub or Google accept us?** Only applying tells (MG62, MG63).
7. **What will studios pay, and will circus schools switch?** Ten conversations with owners would answer more than any further reading. Three of the ten circus schools sampled run on Mindbody.
8. **Mindbody's set-up details.** Lines marked *unconfirmed* in section 2 rest on search summaries of its help centre. An owner with a Mindbody login could settle any that matter.
9. **Does the "expiring soon" email really repeat?** Your inbox in the last week of a month will show it (the list at the top of section 6).

Items 2 and 9 take a few minutes. Items 3 and 4 take one conversation each. The rest wait for a real studio.

## Open questions

Four need you. Each has a default, and the suggestions in section 6 assume the defaults. Everything else is a line to mark up in section 6.

- **OQ-1. Who do we sell to first?** *(7.5)*
  - **A (default, my recommendation):** circus, aerial, acro and pole schools first. Small yoga, Pilates and barre studios leaving Mindbody second.
  - **B:** small yoga, Pilates and barre studios first. That moves these up to P1: booked spots (MG3), late-cancel fees (MG4), text reminders (MG51), ClassPass (MG63), and VAMP Phases 9 and 28.
  - **C:** dance, gymnastics, ninja and parkour schools. That reopens two VAMP decisions: term tuition and payment plans.
  - **D:** massage and spa. That moves up forms (MG44), treatment notes (MG45), deposits (MG12), tips (MG39) and text reminders (MG51).
  - **E:** nobody yet; Knotty Yoga only. Then 6.11 waits, and P1 shrinks to the defects and the legal items.
  - Mason-

- **OQ-2. The price and the promises.** *(7.1, 7.2, 7.13)* The default is every line below. Change any of them.
  - One plan, \$99 a month per location, with every feature.
  - Text messages billed at cost.
  - Month to month. Cancel any day.
  - A free download of all the studio's data on any day.
  - The price doesn't rise for two years after a studio signs.
  - The first ten studios get six months free, for their feedback and a quote we can publish.
  - A studio leaving Mindbody pays nothing until its Mindbody term ends, up to six months.
  - Moving a studio's data in is free.
  - Support by email, answered within one working day.
  - Mason-

- **OQ-3. A share of card fees?** *(7.4, 7.11)*
  - **A (default):** no. Each studio pays Square's normal rate, and we earn nothing on payments. "Connect with Square" in MG76 keeps B possible later.
  - **B:** yes: a small fee on each payment through Square, such as half a percent, stated in the published price.
  - Mason-

- **OQ-4. Where does this plan sit beside the VAMP plan?** *(7.6)*
  - **A (default):** the defects and the legal items here go first, because they affect Knotty Yoga today. Then the VAMP phases carry on, with Phases 9, 28 and 12 moved up. The rest of this plan's P1 list is timed to the first outside studio.
  - **B:** finish the VAMP plan first, then start this one.
  - **C:** this plan's whole P1 list first, then the VAMP plan.
  - Mason-

## Resolved questions

None yet.

## Version history

- **0.2 (12/17/2026):** the first full draft for review.
  - Sections 1 to 5: what Mindbody is, its 490 features with where we stand on each, what we already match, what we match partly or not at all, and what we have that it lacks.
  - Section 6: the decision list, 81 items, with 14 defects and loose ends found along the way.
  - Section 7: research on competing with Mindbody.
  - Four open questions.
  - No phases yet. They follow your answers.
- **0.1 (12/17/2026):** the Overview.

## Sources

The full report cites several hundred pages. These are the ones the main claims rest on.

**Mindbody's own pages**
- [Pricing](https://www.mindbodyonline.com/business/pricing)
- [Pricing in the United States (blog)](https://www.mindbodyonline.com/business/education/blog/mindbody-pricing-united-states)
- [Fees explained (blog)](https://www.mindbodyonline.com/business/education/blog/mindbody-fees-explained)
- [What a new client from the Mindbody app costs in 2026 (blog)](https://www.mindbodyonline.com/business/education/blog/what-does-a-new-client-from-the-mindbody-app-cost-in-2026)
- [Contracts, cancellation and data (blog)](https://www.mindbodyonline.com/business/education/blog/mindbody-contracts-cancellation-data)
- [Terms of service](https://www.mindbodyonline.com/company/legal/terms-of-service)
- [Service level agreement](https://www.mindbodyonline.com/company/legal/terms-of-service/service-level-agreement)
- [Product updates feed](https://www.mindbodyonline.com/business/product-updates)
- [2026 product updates (blog)](https://www.mindbodyonline.com/business/education/blog/mindbody-2026-product-updates)
- [AI Concierge](https://www.mindbodyonline.com/business/ai-concierge)
- [Branded app](https://www.mindbodyonline.com/business/branded-app)
- [Customized websites](https://www.mindbodyonline.com/business/customized-websites)
- [Public API definition](https://api.mindbodyonline.com/public/v6/swagger/doc)
- [Developer agreement](https://developers.mindbodyonline.com/Resources/DeveloperAgreement)
- [Partner store](https://integrations.mindbodyonline.com/)
- [Status history](https://status.mindbodyonline.com/history)
- [Trust centre (Playlist)](https://trust.playlist.com/)

**The company and its money**
- [Playlist and EGYM merge (TechCrunch, 3/31/2026)](https://techcrunch.com/2026/03/31/the-company-behind-classpass-and-mindbody-just-got-a-lot-bigger-with-a-7-5b-merger/)
- [Playlist announced (press release)](https://www.playlist.com/press/introducing-playlist-next-generation-platform-wellness-experiences)
- [Fintech scales vertical SaaS (Andreessen Horowitz)](https://a16z.com/fintech-scales-vertical-saas/)
- [Mindbody payment processing review (Merchant Cost Consulting)](https://merchantcostconsulting.com/lower-credit-card-processing-fees/mindbody-payment-processing-review/)

**What owners say**
- [Better Business Bureau complaints](https://www.bbb.org/us/ca/san-luis-obispo/profile/computer-software-developers/mindbody-inc-1236-5002899/complaints)
- [Trustpilot reviews](https://www.trustpilot.com/review/mindbodyonline.com)
- [G2 reviews](https://www.g2.com/products/mindbody/reviews_and_filters)

**Rivals' prices**
- [Momence](https://lp.momence.com/pricing/new)
- [Walla](https://hellowalla.com/pricing)
- [WellnessLiving](https://www.wellnessliving.com/pricing/)
- [Arketa](https://arketa.com/pricing)
- [Pike13](https://www.pike13.com/pricing)
- [Punchpass](https://punchpass.com/pricing/)
- [Jackrabbit](https://www.jackrabbitclass.com/pricing/)
- [iClassPro](https://www.iclasspro.com/pricing)
- [Amilia](https://www.amilia.com/pricing)
- [VAMP](https://vamptastic.wixsite.com/vamp)

**Moving a studio off Mindbody**
- [Momence: switching](https://momence.com/switch-to-momence/)
- [Walla: how to switch studio software](https://www.hellowalla.com/blog/how-to-switch-yoga-studio-software)
- [Gymdesk: Mindbody exports](https://docs.gymdesk.com/help/mindbodyexports)
- [Mariana Tek: what membership data migrates](https://support.marianatek.com/en/articles/8541658-what-membership-data-migrates-to-mariana-tek-from-mindbody-online)
- [Stripe: exporting card data to another processor](https://docs.stripe.com/get-started/data-migrations/pan-export)
- [Square: importing card data from another processor](https://squareup.com/help/us/en/article/7888-import-third-party-card-data-to-square)

**Market size**
- [Pilates and yoga studios in the US (IBISWorld)](https://www.ibisworld.com/united-states/number-of-businesses/pilates-yoga-studios/4185)
- [Dance studios in the US (IBISWorld)](https://www.ibisworld.com/industry-statistics/number-of-businesses/dance-studios-united-states/)
- [Circus schools (CNN, 2016)](https://money.cnn.com/2016/07/27/smallbusiness/circus-schools-btm/index.html)

**Text messages, push and email**
- [Twilio: US text prices](https://www.twilio.com/en-us/sms/pricing/us)
- [Twilio: sender registration for software vendors](https://www.twilio.com/docs/messaging/compliance/a2p-10dlc/onboarding-isv)
- [Amazon: text prices](https://aws.amazon.com/end-user-messaging/pricing/)
- [Telnyx: text prices](https://telnyx.com/pricing/messaging)
- [The federal rule on calls and texts (47 CFR 64.1200)](https://www.law.cornell.edu/cfr/text/47/64.1200)
- [WebKit: web push for web apps on iPhone and iPad](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- [WebKit: declarative web push](https://webkit.org/blog/16535/meet-declarative-web-push/)
- [Google: email sender guidelines](https://support.google.com/a/answer/81126?hl=en)
- [Yahoo: sender best practices](https://senders.yahooinc.com/best-practices/)
- [FTC: CAN-SPAM guide for business](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [Amazon: email prices](https://aws.amazon.com/ses/pricing/)

**Apps and channels**
- [Apple: App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Apple: developer enrollment](https://developer.apple.com/support/enrollment/)
- [ClassPass: booking integrations](https://classpass.com/partners/classpass-booking-integrations)
- [Wellhub: developer documents](https://developers.gympass.com/)
- [Wellhub: integrating booking software](https://wellhub.com/en-us/partners/integrate-with-wellhub/)
- [EGYM Wellpass: partners](https://us.egym-wellpass.com/en-us/partners)
- [Google: booking redirect policies](https://developers.google.com/actions-center/verticals/appointments/redirect/policies/platform-policies)
- [Google Business Profile: booking links](https://support.google.com/business/answer/6218037?hl=en)

**Square and Stripe**
- [Square: fees](https://squareup.com/help/us/en/article/5068-what-are-square-s-fees)
- [Square: payment pricing for developers](https://developer.squareup.com/docs/payments-pricing)
- [Square: taking a fee on a payment](https://developer.squareup.com/docs/payments-api/take-payments-and-collect-fees)
- [Square: bank debit payments](https://developer.squareup.com/docs/payments-api/take-payments/ach-payments)
- [Square: declines on a saved card](https://developer.squareup.com/docs/cards-api/manage-card-on-file-declines)
- [Square: Terminal API](https://developer.squareup.com/docs/terminal-api/overview)
- [Stripe: pricing](https://stripe.com/pricing)
- [Stripe: Connect pricing](https://stripe.com/connect/pricing)

**Tax and law**
- [Washington: athletic or fitness facilities](https://dor.wa.gov/education/industry-guides/recreational-and-fitness-services/athletic-or-fitness-facilities)
- [Washington: live presentations](https://dor.wa.gov/taxes-rates/live-presentations)
- [Washington: what a retail sale is (RCW 82.04.050)](https://app.leg.wa.gov/RCW/default.aspx?cite=82.04.050)
- [Washington: sales tax rate lookup](https://dor.wa.gov/wa-sales-tax-rate-lookup-url-interface)
- [Washington: gift certificates (RCW 19.240)](https://app.leg.wa.gov/RCW/default.aspx?cite=19.240&full=true)
- [Federal gift card rule (12 CFR 1005.20)](https://www.consumerfinance.gov/rules-policy/regulations/1005/20/)
- [California: automatic renewals (Business and Professions Code 17602)](https://california.public.law/codes/business_and_professions_code_section_17602)
- [Washington: health studio services (RCW 19.142)](https://app.leg.wa.gov/RCW/default.aspx?cite=19.142&full=true)
- [The court ruling on the FTC's click-to-cancel rule (Latham and Watkins)](https://www.lw.com/en/insights/eighth-circuit-vacates-ftc-click-to-cancel-rule)
- [FTC: negative option rule](https://www.ftc.gov/legal-library/browse/rules/negative-option-rule)
- [Washington: My Health My Data Act (RCW 19.373)](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373&full=true)
- [Washington Attorney General: health data and privacy](https://www.atg.wa.gov/protecting-washingtonians-personal-health-data-and-privacy)
- [Washington: massage records (WAC 246-830-565)](https://app.leg.wa.gov/WAC/default.aspx?cite=246-830-565)
- [HHS: cloud services and HIPAA](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html)