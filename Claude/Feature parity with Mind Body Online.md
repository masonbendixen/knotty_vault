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

## 2. Everything Mindbody supports

The IDs are used in every table and list that follows. Each line ends with where we stand:
- **Have**: we support it today. Details are in section 3.
- **Partly** or **Missing**: details are in section 4.
- **VAMP 8** (any number): that phase of [[Feature parity with VAMP]] covers it, so it isn't listed again. **VAMP: no** means you turned it down there.

Two more marks appear where they apply:
- The Mindbody plan a feature needs when it isn't on the \$79 plan: *Accelerate+*, *Ultimate*, *add-on* (sold separately) or *partner* (another company's product).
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

*More of section 2 is being added here.*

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
| AP20 | Staff book and take payment | The staff check-in page has a Walk-In Booking panel: pick a customer, a service or event and a time, then Book and Pay. | `endpoints/staff_dropin_booking.cpp` |
| CK1 | Staff class sign-in | Today's sessions, each with a roster filled in ahead (paid bookings, members who planned to come, recent attendees), check in and undo, and add a walk-in with a quick account. | `business_logic/scheduling/class_checkin_helper.h` |
| CK16 | Check-in for appointments | A staff page lists upcoming service and event bookings. Staff check the person in and can extend the session. It's one step, where Mindbody has "arrived" and then "completed". | `endpoints/staff_checkin.cpp` |
| SR1 | Teacher and assistants | An instructor per weekly slot, any number of co-instructors, extra staff with roles on a session, a "who's teaching what" grid and a "my sessions" page. | `db_schema/event_session_staffing.h` |
| SR2 | Quick substitution | Staff substitute the instructor for one date with a reason. The calendar and home page show the new name. | `business_logic/scheduling/instructor_substitution_helper.h` |
| SR4 | Staff unavailability and time off | Providers request time off and an admin approves or denies. Providers can also transfer or trade a shift. Mindbody has no approval step. | `db_schema/shift_change_requests.h` |
| SR8 | Rooms | Locations with their own time zone, rooms with a type and a limit on sessions at once, room hours with exceptions, and a room occupancy page. | `db_schema/location_rooms.h` |

*More of section 3 is being added here.*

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

*More of section 4.1 is being added here.*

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

*More of section 4.2 is being added here.*