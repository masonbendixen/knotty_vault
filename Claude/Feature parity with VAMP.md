---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/9/2026
Version: 0.2
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

VAMP - The Versatile Arts Management Platform is a software platform for running acrobatics studios that does a lot of what we do. It has been worked on for nearly two decades and several studios run off of it. Their studio has some very different usage models and supports features that I don't. Even though many things I don't need now, I would like to get feature parity with what they offer.

Please search for VAMP and what it provides. Look at  the other design documents in this vault and the code base to determine what of their features we support and which we don't. Please create a comprehensive list of what they support. Then generate a table showing which features that they support that we do as well. Generate another table showing the features that they support that we do. For completeness generate a high level list of features that we support that they don't. Then pause and create a list of features that they support that we don't with places for me to comment if we want to support the feature and what the priority is. Then we will put together an implementation plan with phases after we interactively have completed the list.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Place plan here

**Status (12/9/2026):** parts 1–5 are written. **Paused at part 5**, waiting on your answers in the decision list. Part 6 (the phased implementation plan) gets written once the list is filled in.

## 1. What VAMP is

**VAMP** (Versatile Arts Management Platform) is a web-based studio management system built for circus schools.
- **Who built it:** Beverly Sobelman, who founded Versatile Arts in Seattle in 2007. Versatile Arts was Seattle's first full-time aerial school for adults; listings now show it closed or renamed New Moon Movement Arts. VAMP is still offered to other studios.
- **Price:** from \$80 a month, scaled up or down by studio size, with a one-month trial. ACE (American Circus Educators) members get 20% off, and AYCO lists VAMP among its recommended management tools.
- **Integrations:** SmartWaiver (release forms), PayPal, Stripe or Authorize.Net, Google sign-in, Google Calendar.
- **Add-on:** VAST (Versatile Arts Skills Tracker), a curriculum and skill-progress framework. It ships empty, and each studio defines its own curriculum. It comes with VAMP and is also a free standalone product.

**Where this comes from:**
- the two official feature pages (versatilearts.net/vamp-software and vamptastic.wixsite.com/vamp), read 12/9/2026
- the Versatile Arts "Latest updates" page (the 2020 changes for online classes)

The pages are undated and may be stale. Three items appear only in a search summary of a secondary page and are marked *(unconfirmed)*: studio rental bookings, equipment/resource tracking, and an embeddable calendar.

**How our side was checked:** I went through the code (UI routes, server endpoints and business logic, honuware components) and the design docs in this vault. Each "we have it" below names a file.

## 2. Everything VAMP supports

The IDs are used in every table and list that follows.

**Registration (R)**
- R1. Session (term) registration with session tuition
- R2. Drop-in classes paid per class
- R3. Hybrid classes (session students and drop-ins in the same class)
- R4. Multi-day classes (one class meeting on several days a week)
- R5. Calendar view on the registration pages
- R6. Customisable pro-rating of session tuition when joining late
- R7. Planned-absence notification form
- R8. Make-up class tracking
- R9. Prerequisites by discipline and level
- R10. Age limits on classes
- R11. Waitlist management
- R12. Workshops
- R13. Multi-day, multi-track workshop events (festival or conference style)
- R14. Shopping cart for session classes

**Other bookings (B)**
- B1. Private lessons
- B2. Studio rentals booked by customers
- B3. One-off or recurring bookings for lessons and rentals
- B4. Equipment/resource tracking during scheduling *(unconfirmed)*
- B5. A customisable calendar you can embed on an outside website *(unconfirmed)*

**Administration (A)**
- A1. Schedule creation tools
- A2. Google Calendar sync for classes, lessons, workshops and rentals
- A3. Cost groups that bundle a class's price with its staff pay
- A4. Customisable disciplines and levels (these drive R9)
- A5. Several holiday breaks per session
- A6. Monthly tuition billing
- A7. Make-up credits assigned by staff
- A8. Merging duplicate user accounts
- A9. Calendar view of the class schedule
- A10. User data export to CSV

**Payroll (P)**
- P1. Pay rates by staff role
- P2. Staff sign-in to track hours
- P3. Tracking paid staff and work exchange (volunteer hours traded for classes)
- P4. Payroll export to CSV

**Payments (M)**
- M1. Prepaid account balance
- M2. Punchcards
- M3. Pointcards (points spent on classes of different values)
- M4. Class packages
- M5. Memberships that renew automatically
- M6. Monthly billing options
- M7. Customisable payment plans (instalments)
- M8. Online payment by PayPal, Stripe or Authorize.Net
- M9. Optional pass-through of card and PayPal fees as a service charge
- M10. Discounts by role (instructor, staff)
- M11. Discounts by membership level
- M12. Bulk discounts by number of classes or hours
- M13. Family discounts by number of family members
- M14. Discount codes
- M15. Sliding-scale prices, where the suggested amount can be changed (added in 2020)
- M16. Donation management (on VAMP's own roadmap; not yet shipped)

**Reporting (Rp)**
- Rp1. Class registration report (session and drop-in)
- Rp2. Each student's class, sign-in, account and payment history
- Rp3. Payroll and work-exchange report
- Rp4. Accounting by date, payment method or activity
- Rp5. CSV export of every report
- Rp6. Customisable reporting (roadmap), plus extra reports on request

**Member features (U)**
- U1. Dashboard: status, upcoming classes, account balance, punchcards
- U2. Class confirmation emails with downloadable calendar items
- U3. Absence notification form (the member side of R7)
- U4. Linked family accounts with one family dashboard
- U5. Weekly studio schedule calendar
- U6. "Add to Home Screen" on phones
- U7. Sign in with Google

**Instructor features (I)**
- I1. Instructor dashboard: upcoming classes and lessons, plus shortcuts to common tasks
- I2. Attendance pages that sign in both students and staff, for classes and private lessons
- I3. A roster for each class
- I4. Assigning substitutes, with notification
- I5. Scheduling make-up classes
- I6. Emailing every student in a class
- I7. Instructor schedule calendar

**Optional components (O)**
- O1. Gift certificates
- O2. Event ticket sales
- O3. Merchandise sales with inventory tracking
- O4. VAST skills tracker and curriculum builder

**Integrations (X)**
- X1. SmartWaiver release forms and user agreements
- X2. PayPal
- X3. Stripe or Authorize.Net

Google sign-in is U7 and Google Calendar is A2.

## 3. VAMP features we already support

| ID | VAMP feature | What we have | Evidence |
|---|---|---|---|
| R4 | Multi-day classes | A recurring class's versioned schedule has any number of weekly slots | `business_logic/scheduling/class_schedule_helper.h` |
| R5 | Calendar on registration | Public calendar (day, week and month) that books from the calendar | `endpoints/get_calendar.h` |
| R9 | Prerequisites by discipline and level | "Prepares you for" or a preceding class, plus skill levels that gate classes | `endpoints/admin_class_prepares_for.h`, `business_logic/skills/skill_level_helper.h` |
| R11 | Waitlist | Waitlist with auto-promotion, an auto-confirm cap and stale expiry | `endpoints/admin_promote_waitlist.h` |
| R12 | Workshops | One-off workshops | `endpoints/admin_workshops.h` |
| R14 | Shopping cart | Cart checkout | `ui/.../pages/shop/shop.routes.ts` |
| B1 | Private lessons | Bookable services: provider availability, buffers, booking windows, couple's sessions | `business_logic/scheduling/service_booking_helper.h` |
| A1 | Schedule creation tools | Class, then run, then versioned schedule, with a preview | `class_schedule_helper.h` |
| A4 | Disciplines and levels | Skill levels with photos, plus class tags and filters | `skill_level_helper.h`, `ui/.../manage/class-tags` |
| A5 | Holiday breaks | Closures, blocked dates, single-occurrence cancels | `endpoints/admin_close_classes.h` |
| A9 | Admin schedule calendar | Calendar, room schedules, schedule fill grid | `endpoints/room_occupancy.h` |
| M5 | Auto-renewing memberships | Membership autopay with retries and grace periods | `business_logic/payment/subscription_helper.h` |
| M6 | Monthly billing | Monthly memberships; start now or next month | `endpoints/subscriptions.h` |
| M8 | Online card payments | Square (not PayPal or Stripe): saved cards, default card, expiring-card alerts | `business_logic/payment/card_helper.h` |
| M11 | Membership-level discounts | Prices per membership tier | `ui/.../manage/membership-tiers` |
| M14 | Discount codes | Coupons | `endpoints/admin_coupons.h` |
| O1 | Gift certificates | Vouchers and store credit with expiry | `endpoints/admin_vouchers.h` |
| Rp2 | Student history | Attendance history with filters; purchase and payment history | `endpoints/get_my_attendance_history.h` |
| U2 | Confirmations with calendar items | About 40 transactional emails, with .ics attachments | `business_logic/scheduling/` |
| U5 | Weekly studio schedule | Public calendar and My Schedule | `ui/.../account/my-schedule` |
| I1 | Instructor dashboard | Staff portal: my sessions, schedule, bookings | `ui/.../pages/staff/staff.routes.ts` |
| I3 | Per-class roster | Class check-in's expected list | `ui/.../staff/class-checkin` |
| I4 | Substitutes and notification | Substitutions, co-instructors, per-session staffing, shift trades | `endpoints/admin_class_substitute.h` |
| I7 | Instructor schedule calendar | Staff portal schedule | `staff.routes.ts` |

## 4. VAMP features we support only partly, or not at all

**Partly:**

| ID | VAMP feature | What we have | What's missing |
|---|---|---|---|
| R1 | Session registration and tuition | Class series (fixed length, minimum attendees, auto-cancel and refund); runs have date windows | A term that groups many classes under one tuition |
| R6 | Pro-rated session tuition | Proration for membership upgrades | Proration for joining a term late |
| R7, U3 | Planned absence | Members can cancel a booking; weekly attendance plan | An absence notice that earns a make-up |
| R13 | Multi-track workshop events | Events with several sessions, booked for several seats | One event with parallel tracks under one ticket |
| B3 | Recurring lessons and rentals | One-off service bookings | A standing weekly private lesson |
| A2 | Google Calendar sync | One-way personal iCal feed | Two-way sync; staff and room calendars |
| A3 | Cost groups | Specialty instructor cost; cost vs revenue per class | Pay rates tied to the price |
| A6 | Monthly tuition | Monthly membership autopay | A term's tuition split into monthly payments |
| M1 | Prepaid balance | Vouchers and store credit | A running account balance shown on the dashboard |
| M4 | Packages | Bundles and add-ons | Class packages (deliberately rejected; see G6) |
| M10 | Role-based discounts | Comps; tier pricing | An automatic staff/instructor discount |
| M13 | Family discount | Family/couple membership seats | A sibling or per-member discount rule |
| Rp1 | Registration report | Enrollment trend, fill grid, open-seat heatmap | A per-class registration list you can export |
| Rp4 | Accounting report | Business overview, subscription revenue, event payments | Totals by payment method or activity for a date range |
| U1 | Member dashboard | My Account's membership card plus the account pages | Balance and pack counts in one view |
| U4 | Family accounts | Sharing, gift permissions, "Book for" across linked accounts, family seats | Dependents (children with no login) and one family dashboard |
| U6 | Add to Home Screen | An apple-touch-icon | A web app manifest (no `manifest.webmanifest` in `ui/src`) |
| I2 | Attendance for students and staff | Student check-in for classes and services | Staff signing in for hours (see G17) |
| O2 | Event tickets | Paid events with multi-seat booking | Tickets for non-members, seating, door scanning |
| O4 | VAST skills tracker | Skill levels, grants, history, class gating, My Skills | A curriculum of individual skills, evaluations, progress reports |

**Not at all:**

| ID | VAMP feature | Notes |
|---|---|---|
| R2 | Drop-ins paid per class | Deliberately rejected: members just come (`Classes, schedules, and attendance.md`) |
| R3 | Hybrid session and drop-in classes | Needs R1 and R2 |
| R8, A7, I5 | Make-up tracking, credits and scheduling | Not found |
| R10 | Age limits | No date of birth is stored |
| B2 | Customer studio rentals | Rooms exist, for internal use only |
| B4 | Equipment tracking *(unconfirmed)* | Not found |
| B5 | Embeddable calendar *(unconfirmed)* | Not found; the iCal feed is personal |
| A8 | Merging duplicate accounts | Not found |
| A10, Rp5 | CSV exports | Not found; attendance CSV is PA-4, still open |
| P1–P4, Rp3 | Payroll, staff hours, work exchange | Payroll is planned in `Classes Phase 16 - Stretch Items.md`, with nothing built |
| M2, M3 | Punchcards, pointcards | Deliberately rejected along with class packs |
| M7 | Payment plans | Not found |
| M8, X2, X3 | PayPal, Stripe, Authorize.Net | Square only |
| M9 | Fee pass-through | Not found |
| M12 | Bulk discounts by number of classes | Not found |
| M15 | Sliding-scale prices | Not found |
| M16 | Donations | Not found (VAMP hasn't shipped it either) |
| Rp6 | Custom reports | Not found |
| U7 | Google sign-in | Not found; email and password only |
| I6 | Email everyone in a class | Not found |
| O3 | Merchandise with inventory | Not found; products are memberships, services and events |
| X1 | Waivers and release forms | Not found anywhere in code or docs |

## 5. What we support that VAMP doesn't (high level)

VAMP's pages don't list any of these:
- **A platform, not one studio's tool:**
  - Multi-tenant, white-label sites, each with its own Site Theme (colours, fonts, theme file export/import)
  - A built-in website CMS: home sections, About, Location, galleries, blog, video sections
  - SEO: page meta, robots.txt, sitemap, server-rendered signed-out pages
- **Payments depth:**
  - Saved cards, expiring-card alerts, billing retries and grace periods, double-charge protection
  - Prorated upgrades, downgrades at period end
  - Comps, bundles and add-ons, multi-seat products
  - Refunds by cancellation-policy windows
- **Sharing and gifting:** gift permissions, invitations, couple/family seats, "Book for" another account
- **Scheduling depth:**
  - Versioned recurring schedules
  - Class series that cancel and refund below their minimum
  - Sign-up windows per membership tier, with "email me when sign-up opens"
  - Shared-room capacity
  - Multiple locations and rooms in different time zones; room occupancy
- **Staff management:** time-off requests, shift trades and transfers, the instructor load grid, cost vs revenue per class, staff quick-create accounts
- **Services:** provider availability templates, buffers, provider types, couple's sessions
- **Engagement:** favourite instructors with alerts, weekly digests, an instructor digest, notification preferences, site announcements, a weekly attendance plan
- **Analytics:** business overview, open-seat heatmap, refund effectiveness, schedule fill grid
- **Security and operations:** login rate limiting, encrypted secrets at rest, CloudFront origin guard, a release pipeline with health checks
- **Planned:** a creator video platform (`Video Streaming Platform.md`)

## 6. Decision list: VAMP features we don't fully have

Related IDs are grouped into one item. Under each item:
- **Support?** Yes, No, or Later.
- **Priority:** P1 (next), P2 (soon), P3 (someday), P4 (parity only).

My suggested priority is beside each item. Wherever an item conflicts with an earlier design decision, it says so.

Whatever you choose, each feature is built for the platform: it's a studio setting that's **off by default**, so Knotty Yoga doesn't change unless you turn it on.

### G1. Waivers and release forms (X1)
- **VAMP:** SmartWaiver integration. Members sign before they can book.
- **We have:** nothing.
- **Options:**
  - (a) Our own e-signed waiver: a versioned waiver text, a signature with timestamp and IP, and booking blocked until signed. Re-sign when the text changes.
  - (b) SmartWaiver integration.
  - Emergency contact and medical notes could join the same form.
- **Suggested:** P1, option (a). For aerial and acro this is a liability basic.
- **Support?** Mason- Yes! Let's do it. Can you check what the costs are for SmartWaiver integration and if there are other alternatives?
- **Priority?** Mason- This is high(est) priority.

### G2. Dependents, minors and a family dashboard (U4, partly R10)
- **VAMP:** linked family accounts and a single family dashboard.
- **We have:** linked *adult* accounts (sharing, "Book for", family seats). There's no child profile without a login, and no guardian.
- **Suggested:** P1 if youth classes are coming, otherwise P3. G3 and G1's guardian signature both build on this.
- **Support?** Mason- My studio doesn't support people under 18 but I can see this being an issue as we become a software platform so it would be a good idea to do but lower priority.
- **Priority?** Mason- P3

### G3. Age limits on classes (R10)
- **VAMP:** classes limited by age.
- **We have:** no date of birth is stored.
- **Suggested:** P2, after G2: a date of birth on profiles, a minimum/maximum age on a class, checked at booking.
- **Support?** Mason- I had been reluctant to capture birthdays because I was avoiding capturing personal information. But it looks likes we need to do so for this and probably other reasons.
- **Priority?** Mason- P2

### G4. Terms with session tuition (R1, R3, R6, A5, A6, M7)
- **VAMP:** a term (session) groups classes. Students pay tuition for the whole term, either up front or monthly. Late joiners are pro-rated. Holiday breaks are set per term.
- **We have:** memberships and class series. A class series is a mini-term for a single class.
- **Suggested:** P3. This is the biggest item on the list: a new billing model next to memberships. Payment plans (M7) belong with it.
- **Support?** Mason- The supporting late joins with a pro-rating is a good idea even for what we already have. We should do that. We should have a setting for a product and then for the instance (ie. it might be turned off but then mid session, the instructor concludes they could handle more people) on if it allows pro-rating and then a way for a staff member in the staff portal to be able to manually add a student to an in progress class pro-rated. I have no interest in doing payment plans at this time.
- **Priority?** Mason- No payment plan. P3 for the prorated in session class series.

### G5. Paid drop-ins (R2, hybrid R3)
- **VAMP:** pay for one class.
- **We have:** nothing. **Conflicts with an earlier decision:** paid drop-ins were rejected in `Classes, schedules, and attendance.md` (members just come).
- **Suggested:** P4, built as a studio setting.
- **Support?** Mason- Yes, we should add an allows dropins property on a class instance for it's given slots and allow the configuration of a price separate from the per slot price used to calculate the price of the series as a whole (ie. because we calculate the series price by totalling the per slot price times the number of slots to form the price of the series, we might want to charge more if done drop-in and this should be per permission level)
- **Priority?** Mason- P4

### G6. Punchcards, pointcards and class packs (M2, M3, M4)
- **VAMP:** an N-class card, or points spent on classes that cost different amounts.
- **We have:** nothing. **Conflicts with an earlier decision:** class packs were rejected.
- **Suggested:** P4. If chosen, build it as a new entitlement type with a count that booking spends.
- **Support?** Mason- I would like to add support for this despite not really wanting to use this for Knotty Yoga (yet). I was already thinking of having the platinum membership grant some flexible use points that could be used for the rock climbing wall, open gym, and swimming. This could fit within this framework (or should)
- **Priority?** Mason- Let's go with P2 since I already wanted to do something like this for platinum membership features for that monthly membership. The only thing is that we need to have a valid by that expires so I can tether the platinum membership points to the month the membership is valid.

### G7. Prepaid account balance on the dashboard (M1, U1)
- **VAMP:** an account balance that members can top up, shown on the dashboard.
- **We have:** vouchers and store credit, but no running balance.
- **Suggested:** P3. One "credit" ledger per member, shown on My Account.
- **Support?** Mason- I don't mind this idea tbh. I was toying with the idea of putting credits into a balance (like $2) for when a drive brings a carpool of 2 or more. This could be something that just adds to that balance. For memberships, they would automatically pull from this first before charging the remaining balance to the card. A lot of companies grant a Stay Fit benefit that people could just buy that dollar value into this pre paid account.
- **Priority?** Mason- P1

### G8. Planned absences and make-ups (R7, R8, A7, I5, U3)
- **VAMP:** a member reports an absence ahead of time and earns a make-up credit. Staff can grant credits, and members spend them on another class.
- **We have:** cancelling a booking; nothing earns a make-up.
- **Suggested:**
  - P2 if G4 or G6 is chosen, since make-ups matter when classes are paid for one by one or by term.
  - P4 under unlimited memberships, where anyone can book another class anyway.
- **Support?** Mason- For our membership based classes, this isn't an issue. We could kind of do this today tbh by granting a voucher with a limited product that it can be used for. I feel like supporting it would just be making that more automatic with the value of the slot of a class instance they are missing converted into a voucher for that product type. The support is there... it's more plumbing it into the system and adding a field on the product on whether this is supported, having an option in the UI for a customer to request this and some approval queue by staff to grant it OR making it something that is in the staff portal that has to be done by staff.
- **Priority?** Mason- P3

### G9. Multi-track workshop events (R13)
- **VAMP:** a festival-style event: several days, parallel tracks, one registration.
- **We have:** multi-session events.
- **Suggested:** P3.
- **Support?** Mason- This sounds useful and even something I might want to make use of.
- **Priority?** Mason- P3

### G10. Recurring private lessons (B3)
- **VAMP:** standing weekly lessons.
- **We have:** one-off service bookings.
- **Suggested:** P2. Book a weekly series of a service with the same provider and time, with conflict checks across the series.
- **Support?** Mason- This could be really useful for standing massage bookings (schedule permitting and peronal training)
- **Priority?** Mason- P2

### G11. Customer studio rentals (B2, B3)
- **VAMP:** a customer books and pays for a room, once or recurring.
- **We have:** rooms, room schedules and occupancy, all internal.
- **Suggested:** P2. This is income for an aerial studio with empty rig time. Build it as a bookable service whose resource is a room.
- **Support?** Mason- Yes, I should really take advantage of this. I would want this to be booked through the staff portal or have something that we grant vetted users a permission / role and have an option under their user menu that takes them to a page to do these bookings. We need something in the admin portal to configure which rooms can do this and the schedule for which they are available. It would be good to add some kind of recurring support (with exceptions)
- **Priority?** Mason- P2

### G12. Equipment and resource tracking (B4, *unconfirmed*)
- **VAMP:** apparatus (silks, lyra, trapeze) reserved along with a class or rental, with conflicts flagged.
- **We have:** nothing.
- **Suggested:** P3.
- **Support?** Mason- We could add the support to the platform but I don't think I will be using it. We will see.
- **Priority?** Mason- P3

### G13. Embeddable schedule widget (B5, *unconfirmed*)
- **VAMP:** a calendar to embed on another website.
- **We have:** our own website, so there's less need. A partner studio or community site might still want it.
- **Suggested:** P4.
- **Support?** Mason- I'm really not sure about this one.
- **Priority?** Mason- P4

### G14. Google Calendar sync (A2)
- **VAMP:** pushes classes, lessons, workshops and rentals into Google Calendar.
- **We have:** a personal iCal feed, which Google can subscribe to, but Google refreshes it only every several hours.
- **Suggested:** P4. Possibly just add iCal feeds per instructor and per room.
- **Support?** Mason- Low pri
- **Priority?** Mason- P4

### G15. Merging duplicate accounts (A8)
- **VAMP:** an admin merges two accounts.
- **We have:** nothing.
- **Suggested:** P2. Staff quick accounts make duplicates likely. Merging moves purchases, bookings, cards, skills and history to one person.
- **Support?** Mason- Sure
- **Priority?** Mason- P2

### G16. CSV exports (A10, Rp5, plus PA-4 attendance CSV)
- **VAMP:** every report and the user list export to CSV.
- **We have:** nothing.
- **Suggested:** P1. It's cheap: one export helper on the server, then a Download CSV button on each report and on people.
- **Support?** Mason- Sounds good
- **Priority?** Mason- P1

### G17. Payroll and staff hours (P1, P2, P4, A3, Rp3, part of I2)
- **VAMP:** pay rates by role, staff sign-in, a payroll report and CSV, and cost groups tying pay to class price.
- **We have:** specialty instructor cost and cost vs revenue. Payroll is already planned (`Classes Phase 16 - Stretch Items.md`).
- **Suggested:** P2. Fold the Phase 16 payroll items into this plan.
- **Support?** Mason- Yeah, let's complete the rest of those stretch items as well.
- **Priority?** Mason- P1

### G18. Work exchange (P3)
- **VAMP:** volunteers log hours and earn classes.
- **We have:** nothing.
- **Suggested:** P3. Hours from G17 that earn a G7 credit or a comp instead of pay.
- **Support?** Mason- Not sure I would use it but fine. Don't want this to be used for massage or anything with an actual cost.
- **Priority?** Mason- P3

### G19. Other payment processors (M8, X2, X3)
- **VAMP:** PayPal, Stripe, Authorize.Net.
- **We have:** Square only.
- **Suggested:** P4 for Knotty Yoga. For selling the platform, a processor abstraction with Stripe as the second processor matters more (P3).
- **Support?** Mason- Stripe seems high priority (and I might want to do it too). Figure out if stripe has some sort of embeddable payment control like Square has. That made integrating it REALLY easy. Check on their sandbox support as well. Check PayPal and Authorize.net as well. I'm open to supporting any of them that aren't a ton of work to support but Stripe is high priority.
- **Priority?** Mason- Stripe P2. Others, P3.

### G20. Passing card fees on to the customer (M9)
- **VAMP:** an optional service charge equal to the processor fee.
- **We have:** nothing.
- **Suggested:** P4. Card surcharges have state-by-state rules.
- **Support?** Mason- Nope. I think that this is tacky.
- **Priority?** Mason-

### G21. Staff and instructor discounts (M10)
- **VAMP:** a discount by role.
- **We have:** comps, applied by hand.
- **Suggested:** P3. A discount rule attached to a role.
- **Support?** Mason- We have separate priced by permission that can be associated with a role. I think this might be easier to accomplish that way. I don't want to do a blanket XXX percentage for staff and instructors for things for which there is an actual cost like massage. I'm also more likely to give discounts on memberships and things like that versus things like a guest instructor that I need to pay their cost.
- **Priority?** Mason-

### G22. Bulk and sibling discounts (M12, M13)
- **VAMP:** cheaper per class when buying more; cheaper per extra family member.
- **We have:** family-tier memberships only.
- **Suggested:** P3, with G2.
- **Support?** Mason- I have family and couples memberships already. For punch card support, we can price larger punch cards lower which accomplishes this so I don't see this as anything separate that we need to do.
- **Priority?** Mason-

### G23. Sliding-scale prices (M15)
- **VAMP:** a suggested price the buyer can change.
- **We have:** nothing.
- **Suggested:** P3, as a "pay what you can" option on a product, with a floor. It suits community and scholarship classes.
- **Support?** Mason- I don't plan to do this and the legality is pretty iffy.
- **Priority?** Mason-

### G24. Donations (M16)
- **VAMP:** on its roadmap, not shipped.
- **We have:** nothing.
- **Suggested:** P4. A donation product plus a year-end receipt.
- **Support?** Mason- For a for profit business, this seems a bit weird.
- **Priority?** Mason-

### G25. Accounting and registration reports (Rp1, Rp4)
- **VAMP:** income by date range, payment method and activity; a registration list per class.
- **We have:** dashboards, but not these cuts.
- **Suggested:** P2, paired with G16.
- **Support?** Mason- This seems useful.
- **Priority?** Mason- P2

### G26. Custom reports (Rp6)
- **VAMP:** on its roadmap.
- **We have:** nothing.
- **Suggested:** P4.
- **Support?** Mason- This is pretty undefined but I'm open to it.
- **Priority?** Mason- P4

### G27. Email everyone in a class (I6)
- **VAMP:** an instructor or admin writes one email to a class's roster.
- **We have:** nothing; there's no bulk or marketing email at all.
- **Suggested:** P1. It's small, and needed whenever a class moves rooms or an instructor is late. It would also start a later marketing-email feature.
- **Support?** Mason- I like this a lot
- **Priority?** Mason- P1

### G28. Sign in with Google (U7)
- **VAMP:** Google sign-in.
- **We have:** email and password only.
- **Suggested:** P3. This goes in honuware's auth component, so every tenant gets it.
- **Support?** Mason- How much work is this? Not opposed. Is Google the main one to support? Would Microsoft be useful and how hard is it? Being in the Seattle area, I have a lot of Microsoft people.
- **Priority?** Mason- P3

### G29. Add to Home Screen (U6)
- **VAMP:** supported.
- **We have:** an apple-touch-icon, but no web app manifest.
- **Suggested:** P2. It's small: a manifest built per tenant (name, icons, theme colour), served by the server like robots.txt.
- **Support?** Mason- What would this buy us? Would it work on Android?
- **Priority?** Mason-

### G30. Show and event tickets (O2)
- **VAMP:** ticket sales.
- **We have:** member bookings for paid events.
- **Missing:** guest checkout without an account, ticket types (adult, child), a ticket email with a code, and a door check-in list.
- **Suggested:** P3. Student showcases are common in circus schools.
- **Support?** Mason- This seems useful.
- **Priority?** Mason- P3

### G31. Merchandise with inventory (O3)
- **VAMP:** merchandise sales with stock counts.
- **We have:** nothing.
- **Suggested:** P3. Physical products with stock, plus pickup at the studio (no shipping).
- **Support?** Mason- Good for the platform even if I don't use it.
- **Priority?** Mason- P3

### G32. Curriculum and skill progress, like VAST (O4)
- **VAMP:** studios define curricula of skills per discipline and level. Instructors mark progress, and students see what's next.
- **We have:** skill *levels*, granted as a whole.
- **Suggested:** P2. Individual skills under each level, instructor check-offs from the class roster, and progress on My Skills. Granting a level could follow when its skills are complete.
- **Support?** Mason- Sure. I suppose having skills that build on each (a skill requiring a sill?)
- **Priority?** Mason- P2

## 7. Implementation plan

*Written after section 6 is filled in.* The plan will:
- group the chosen items into phases by priority
- in each phase, work bottom-up through the layers: schema and migration, then table helpers, business logic, endpoints, and finally the UI
- number every subsection and give every work item a checkbox, ticked as it lands
- give every item C++ tests next to the code, plus Angular specs (including `ServerAccess.mock.spec.ts`)

## Open questions

- **OQ-1. Can you get VAMP demo access?** VAMP offers a free trial (vamp.versatilearts.net/vamp/account_req.php). Signing up needs a studio's contact details, which I won't send. If you can get a trial or a demo, three things are worth checking: whether B2, B4 and B5 exist, how pointcards price classes, and what the family dashboard shows.

## Sources

- [VAMP feature page (Versatile Arts)](https://www.versatilearts.net/vamp-software/)
- [VAMP site: features, VAST, pricing](https://vamptastic.wixsite.com/vamp)
- [Versatile Arts latest updates (2020 VAMP changes)](https://www.versatilearts.net/latest-updates/)
- [AYCO management tools listing](https://www.americanyouthcircus.org/management-tools)
- [VAMP Software for Circus (Facebook)](https://www.facebook.com/vampsoftware/)