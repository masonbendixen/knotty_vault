---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/19/2026
Version: 0.6
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

VAMP - The Versatile Arts Management Platform is a software platform for running acrobatics studios that does a lot of what we do. It has been worked on for nearly two decades and several studios run off of it. Their studio has some very different usage models and supports features that I don't. Even though many things I don't need now, I would like to get feature parity with what they offer.

Please search for VAMP and what it provides. Look at  the other design documents in this vault and the code base to determine what of their features we support and which we don't. Please create a comprehensive list of what they support. Then generate a table showing which features that they support that we do as well. Generate another table showing the features that they support that we do. For completeness generate a high level list of features that we support that they don't. Then pause and create a list of features that they support that we don't with places for me to comment if we want to support the feature and what the priority is. Then we will put together an implementation plan with phases after we interactively have completed the list.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Place plan here

**Status (12/19/2026, v0.6):** you raised PayPal and Authorize.Net (G19) and Google and Microsoft sign-in (G28) to P2. Phases 26 and 22 moved into P2 with full subsections, keeping their numbers. **Every phase can start.** One new question, OQ-6 (which domain the shared sign-in address uses), is needed only before Phase 22's last step.
- **New 6b.5:** the card forms, the sandboxes, and your set-up steps for Stripe, PayPal and Authorize.Net. Stripe's are needed before Phase 13's walkthrough.
- **New 13.5:** a Payments page where a studio enters its own keys and switches processors.
- **New 6b.6:** your set-up steps for Google and Microsoft sign-in. They're needed only before turning it on for real.

*Earlier (12/11/2026, v0.4):* you answered OQ-1 to OQ-5. They're under *Resolved questions*, each with a decided note.
- **Section 6b** answers the questions you asked in your section 6 answers: Smartwaiver's cost and its alternatives, Stripe and the other processors, Google and Microsoft sign-in, and Add to Home Screen.
- **Section 7** is the implementation plan: 31 phases in priority order, with the P1 work first, starting with waivers.
- **Where your answers went:**
  - OQ-2 and OQ-3 (waivers): Phase 1 builds our own waiver. Your 20-year-old waiver is updated in the new **1.7**, with a list of what changed and why.
  - OQ-4: Add to Home Screen stays P2 (Phase 16).
  - OQ-5: each studio pastes in its own Stripe keys; no Stripe Connect (Phase 13).
  - OQ-1: no VAMP demo. The three unconfirmed VAMP features stay unconfirmed, and nothing in the plan needed them confirmed.
- **Your one step:** read the waiver draft in 1.7 before you turn on **Require a signed waiver**. Since the original is 20 years old, a lawyer's look is worth it.

## 1. What VAMP is

**VAMP** (Versatile Arts Management Platform) is a web-based studio management system built for circus schools.
- **Who built it:** Beverly Sobelman, who founded Versatile Arts in Seattle in 2007. Versatile Arts was Seattle's first full-time aerial school for adults; listings now show it closed or renamed New Moon Movement Arts. VAMP is still offered to other studios.
- **Price:** from \$80 a month, scaled up or down by studio size, with a one-month trial. ACE (American Circus Educators) members get 20% off, and AYCO lists VAMP among its recommended management tools.
- **Integrations:** SmartWaiver (release forms), PayPal, Stripe or Authorize.Net, Google sign-in, Google Calendar.
- **Add-on:** VAST (Versatile Arts Skills Tracker), a curriculum and skill-progress framework. It ships empty, and each studio defines its own curriculum. It comes with VAMP and is also a free standalone product.

**Where this comes from:**
- the two official feature pages (versatilearts.net/vamp-software and vamptastic.wixsite.com/vamp), read 12/9/2026
- the Versatile Arts "Latest updates" page (the 2020 changes for online classes)

The pages are undated and may be stale. Three items appear only in a search summary of a secondary page and are marked *(unconfirmed)*: studio rental bookings, equipment/resource tracking, and an embeddable calendar. They stay unconfirmed, because we're not asking VAMP for a demo (OQ-1). The plan builds them anyway, so it doesn't matter.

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
| R6 | Pro-rated session tuition | Proration for membership upgrades; a series run with **Prorated sign-ups allowed** sells the sessions left at the per-session price (`BookProratedRemainingSeries`; corrected 12/11) | A product-wide default, and staff adding someone to a run already under way |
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
- → Plan: **Decided: Yes, P1, first of everything (Phase 1).** It's built as option (a), our own e-signed waiver, which OQ-2 confirmed. The costs and alternatives you asked about are in 6b.1: Smartwaiver is about \$19 to \$199 a month for each studio, and our own costs nothing and is legally sound if it keeps the right record. Your waiver text (OQ-3) is updated in Phase 1.7.

### G2. Dependents, minors and a family dashboard (U4, partly R10)
- **VAMP:** linked family accounts and a single family dashboard.
- **We have:** linked *adult* accounts (sharing, "Book for", family seats). There's no child profile without a login, and no guardian.
- **Suggested:** P1 if youth classes are coming, otherwise P3. G3 and G1's guardian signature both build on this.
- **Support?** Mason- My studio doesn't support people under 18 but I can see this being an issue as we become a software platform so it would be a good idea to do but lower priority.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 25).** Knotty Yoga stays 18 and over. The platform gets child profiles with a guardian when a youth studio needs them. Whether a parent can sign away a child's claim depends on the state (6b.1), so each studio writes its own waiver text for children.

### G3. Age limits on classes (R10)
- **VAMP:** classes limited by age.
- **We have:** no date of birth is stored.
- **Suggested:** P2, after G2: a date of birth on profiles, a minimum/maximum age on a class, checked at booking.
- **Support?** Mason- I had been reluctant to capture birthdays because I was avoiding capturing personal information. But it looks likes we need to do so for this and probably other reasons.
- **Priority?** Mason- P2
- → Plan: **Decided: Yes, P2 (Phase 8), built ahead of G2.** To keep personal data to a minimum, a date of birth is asked for only when it's needed: when someone books a class with an age limit, or when the studio sets a minimum age for every account. An adults-only studio can choose an "I'm 18 or older" tick box at sign-up instead of a date; that's a studio setting. Only the person and admins see the date. Staff see only whether the person meets the age limit.

### G4. Terms with session tuition (R1, R3, R6, A5, A6, M7)
- **VAMP:** a term (session) groups classes. Students pay tuition for the whole term, either up front or monthly. Late joiners are pro-rated. Holiday breaks are set per term.
- **We have:** memberships and class series. A class series is a mini-term for a single class.
- **Suggested:** P3. This is the biggest item on the list: a new billing model next to memberships. Payment plans (M7) belong with it.
- **Support?** Mason- The supporting late joins with a pro-rating is a good idea even for what we already have. We should do that. We should have a setting for a product and then for the instance (ie. it might be turned off but then mid session, the instructor concludes they could handle more people) on if it allows pro-rating and then a way for a staff member in the staff portal to be able to manually add a student to an in progress class pro-rated. I have no interest in doing payment plans at this time.
- **Priority?** Mason- No payment plan. P3 for the prorated in session class series.
- → Plan: **Decided: no terms, no term tuition, no payment plans. Late joins with proration: yes, P3 (Phase 17).**
  - Checking the code found more than section 4 said. A series run already has **Prorated sign-ups allowed** (`class_series_instances.prorated_signups_allowed`). A member can already book the sessions that are left at the per-session price (`ClassSeriesHelper::BookProratedRemainingSeries`). Section 4's R6 row is corrected.
  - Phase 17 adds what you described on top:
    - a default on the product that new runs copy;
    - turning it on for a run that has already started;
    - **Add to series (prorated)** in the staff portal.

### G5. Paid drop-ins (R2, hybrid R3)
- **VAMP:** pay for one class.
- **We have:** nothing. **Conflicts with an earlier decision:** paid drop-ins were rejected in `Classes, schedules, and attendance.md` (members just come).
- **Suggested:** P4, built as a studio setting.
- **Support?** Mason- Yes, we should add an allows dropins property on a class instance for it's given slots and allow the configuration of a price separate from the per slot price used to calculate the price of the series as a whole (ie. because we calculate the series price by totalling the per slot price times the number of slots to form the price of the series, we might want to charge more if done drop-in and this should be per permission level)
- **Priority?** Mason- P4
- → Plan: **Decided: Yes, P4 (Phase 28).** It adds an **Allows drop-ins** setting on a class run. Each membership level gets its own drop-in price, separate from the per-session price the series total is built from, so a drop-in can cost more. Staff drop-in booking (`staff_dropin_booking.cpp`) and the seeded `class-dropin` product already exist and are reused.

### G6. Punchcards, pointcards and class packs (M2, M3, M4)
- **VAMP:** an N-class card, or points spent on classes that cost different amounts.
- **We have:** nothing. **Conflicts with an earlier decision:** class packs were rejected.
- **Suggested:** P4. If chosen, build it as a new entitlement type with a count that booking spends.
- **Support?** Mason- I would like to add support for this despite not really wanting to use this for Knotty Yoga (yet). I was already thinking of having the platinum membership grant some flexible use points that could be used for the rock climbing wall, open gym, and swimming. This could fit within this framework (or should)
- **Priority?** Mason- Let's go with P2 since I already wanted to do something like this for platinum membership features for that monthly membership. The only thing is that we need to have a valid by that expires so I can tether the platinum membership points to the month the membership is valid.
- → Plan: **Decided: Yes, P2 (Phase 9), built as points.**
  - A punch card is the simple case: every class costs 1 point.
  - Points come from a pack you buy, or from a membership each month. Every grant has a valid-until date.
  - Points a membership grants run out at the end of that membership month, which ties the Platinum points to the month, as you wanted.
  - Anything bookable can have a points price. So can new "amenity" products (climbing wall, open gym, swimming), which staff check in at the door.
  - Points are spent from the grant that runs out soonest.

### G7. Prepaid account balance on the dashboard (M1, U1)
- **VAMP:** an account balance that members can top up, shown on the dashboard.
- **We have:** vouchers and store credit, but no running balance.
- **Suggested:** P3. One "credit" ledger per member, shown on My Account.
- **Support?** Mason- I don't mind this idea tbh. I was toying with the idea of putting credits into a balance (like $2) for when a drive brings a carpool of 2 or more. This could be something that just adds to that balance. For memberships, they would automatically pull from this first before charging the remaining balance to the card. A lot of companies grant a Stay Fit benefit that people could just buy that dollar value into this pre paid account.
- **Priority?** Mason- P1
- → Plan: **Decided: Yes, P1 (Phase 4).** Each member gets one account balance, kept as a ledger.
  - **What adds to it:** a top-up purchase, carpool credits, refunds to credit, comps and staff adjustments. For the Stay Fit case, the top-up receipt itemises the purchase so an employer can reimburse it.
  - **Store credit:** today's store credit becomes this balance. Gift-card codes stay vouchers, and a member can add one to their balance.
  - **What spends it:** checkout uses the balance first, and membership renewals use it before charging the card.
  - **The carpool credit:** staff tick **Drove a carpool** at class check-in. It's worth an amount the studio sets (0 hides the box), at most once per person per day.
  - **Cashing out:** the balance can't be cashed out. A top-up can be refunded like any other purchase.

### G8. Planned absences and make-ups (R7, R8, A7, I5, U3)
- **VAMP:** a member reports an absence ahead of time and earns a make-up credit. Staff can grant credits, and members spend them on another class.
- **We have:** cancelling a booking; nothing earns a make-up.
- **Suggested:**
  - P2 if G4 or G6 is chosen, since make-ups matter when classes are paid for one by one or by term.
  - P4 under unlimited memberships, where anyone can book another class anyway.
- **Support?** Mason- For our membership based classes, this isn't an issue. We could kind of do this today tbh by granting a voucher with a limited product that it can be used for. I feel like supporting it would just be making that more automatic with the value of the slot of a class instance they are missing converted into a voucher for that product type. The support is there... it's more plumbing it into the system and adding a field on the product on whether this is supported, having an option in the UI for a customer to request this and some approval queue by staff to grant it OR making it something that is in the staff portal that has to be done by staff.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 18), the way you described.** A make-up is a voucher worth the missed session's per-session price, limited to that product; vouchers already support this with `restricted_to_product_id`. Each product picks one of three modes:
  - make-ups off (the default);
  - staff grant them;
  - members ask, and staff approve from a queue in the staff portal.

### G9. Multi-track workshop events (R13)
- **VAMP:** a festival-style event: several days, parallel tracks, one registration.
- **We have:** multi-session events.
- **Suggested:** P3.
- **Support?** Mason- This sounds useful and even something I might want to make use of.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 19).**

### G10. Recurring private lessons (B3)
- **VAMP:** standing weekly lessons.
- **We have:** one-off service bookings.
- **Suggested:** P2. Book a weekly series of a service with the same provider and time, with conflict checks across the series.
- **Support?** Mason- This could be really useful for standing massage bookings (schedule permitting and peronal training)
- **Priority?** Mason- P2
- → Plan: **Decided: Yes, P2 (Phase 10).** A standing weekly booking keeps the same provider and time. Every date is checked for conflicts before the booking is confirmed. Each visit is charged to the saved card a set time ahead (48 hours by default), the way a membership renews. A declined card cancels that one visit and emails the client.

### G11. Customer studio rentals (B2, B3)
- **VAMP:** a customer books and pays for a room, once or recurring.
- **We have:** rooms, room schedules and occupancy, all internal.
- **Suggested:** P2. This is income for an aerial studio with empty rig time. Build it as a bookable service whose resource is a room.
- **Support?** Mason- Yes, I should really take advantage of this. I would want this to be booked through the staff portal or have something that we grant vetted users a permission / role and have an option under their user menu that takes them to a page to do these bookings. We need something in the admin portal to configure which rooms can do this and the schedule for which they are available. It would be good to add some kind of recurring support (with exceptions)
- **Priority?** Mason- P2
- → Plan: **Decided: Yes, P2 (Phase 11), after Phase 10, whose repeat engine it reuses.** Everything you described is in it:
  - admins choose which rooms can be rented, and when;
  - a `rent_rooms` permission, given through a Renter role, puts **Rent a Room** in the user menu;
  - staff can book a rental for anyone in the staff portal;
  - a rental can repeat weekly, with dates skipped.

  A one-off rental is paid when it's booked. A repeating rental is charged a set time before each date, as in Phase 10.

### G12. Equipment and resource tracking (B4, *unconfirmed*)
- **VAMP:** apparatus (silks, lyra, trapeze) reserved along with a class or rental, with conflicts flagged.
- **We have:** nothing.
- **Suggested:** P3.
- **Support?** Mason- We could add the support to the platform but I don't think I will be using it. We will see.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 20).** A platform feature, off by default.

### G13. Embeddable schedule widget (B5, *unconfirmed*)
- **VAMP:** a calendar to embed on another website.
- **We have:** our own website, so there's less need. A partner studio or community site might still want it.
- **Suggested:** P4.
- **Support?** Mason- I'm really not sure about this one.
- **Priority?** Mason- P4
- → Plan: **Decided: P4 (Phase 29), planned but last in line.** I'd bring it forward only if a partner studio or community site asks for it.

### G14. Google Calendar sync (A2)
- **VAMP:** pushes classes, lessons, workshops and rentals into Google Calendar.
- **We have:** a personal iCal feed, which Google can subscribe to, but Google refreshes it only every several hours.
- **Suggested:** P4. Possibly just add iCal feeds per instructor and per room.
- **Support?** Mason- Low pri
- **Priority?** Mason- P4
- → Plan: **Decided: P4 (Phase 30):** calendar feeds for each instructor and each room. No two-way sync.

### G15. Merging duplicate accounts (A8)
- **VAMP:** an admin merges two accounts.
- **We have:** nothing.
- **Suggested:** P2. Staff quick accounts make duplicates likely. Merging moves purchases, bookings, cards, skills and history to one person.
- **Support?** Mason- Sure
- **Priority?** Mason- P2
- → Plan: **Decided: Yes, P2 (Phase 12).** The merge finds every table that points at a person from the schema's own list of foreign keys. A table added later is covered without anyone having to remember it.

### G16. CSV exports (A10, Rp5, plus PA-4 attendance CSV)
- **VAMP:** every report and the user list export to CSV.
- **We have:** nothing.
- **Suggested:** P1. It's cheap: one export helper on the server, then a Download CSV button on each report and on people.
- **Support?** Mason- Sounds good
- **Priority?** Mason- P1
- → Plan: **Decided: Yes, P1 (Phase 2).**

### G17. Payroll and staff hours (P1, P2, P4, A3, Rp3, part of I2)
- **VAMP:** pay rates by role, staff sign-in, a payroll report and CSV, and cost groups tying pay to class price.
- **We have:** specialty instructor cost and cost vs revenue. Payroll is already planned (`Classes Phase 16 - Stretch Items.md`).
- **Suggested:** P2. Fold the Phase 16 payroll items into this plan.
- **Support?** Mason- Yeah, let's complete the rest of those stretch items as well.
- **Priority?** Mason- P1
- → Plan: **Decided: Yes, P1, together with everything in `Classes Phase 16 - Stretch Items.md`.** It's three phases:
  - Phase 5: payroll and staff hours, including pay rates by person or role and clocking in;
  - Phase 6: reliability tracking and suspensions;
  - Phase 7: the series-at-risk dashboard.

  Phase 16's resolved answers carry over unchanged: the 30-day window, payroll periods of any length, and suspensions that hard-block. That doc now points here.

### G18. Work exchange (P3)
- **VAMP:** volunteers log hours and earn classes.
- **We have:** nothing.
- **Suggested:** P3. Hours from G17 that earn a G7 credit or a comp instead of pay.
- **Support?** Mason- Not sure I would use it but fine. Don't want this to be used for massage or anything with an actual cost.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 21).** Hours earn a credit that works only on products marked **Work exchange OK**, which is off by default. So the credit can never pay for a massage or anything else with a real cost. That's why it stays separate from the Phase 4 balance, which works on everything.

### G19. Other payment processors (M8, X2, X3)
- **VAMP:** PayPal, Stripe, Authorize.Net.
- **We have:** Square only.
- **Suggested:** P4 for Knotty Yoga. For selling the platform, a processor abstraction with Stripe as the second processor matters more (P3).
- **Support?** Mason- Stripe seems high priority (and I might want to do it too). Figure out if stripe has some sort of embeddable payment control like Square has. That made integrating it REALLY easy. Check on their sandbox support as well. Check PayPal and Authorize.net as well. I'm open to supporting any of them that aren't a ton of work to support but Stripe is high priority.
- **Priority?** Mason- Stripe P2. Others, P3.
- → Plan: **Decided: Stripe P2 (Phase 13); PayPal and Authorize.Net P3 (Phase 26).**
  - Your questions are answered in 6b.2. Yes: Stripe's Payment Element is the same kind of embedded card form as Square's. Its sandbox is better than Square's.
  - Phase 13 first puts a processor interface in front of Square, then adds Stripe. Each studio picks one processor.
  - No Stripe Connect: each studio pastes in its own Stripe keys, as with Square today (OQ-5).
- → Plan: **Changed 12/19/2026: PayPal and Authorize.Net raised to P2.** Phase 26 now sits in P2, right after the other P2 phases, with full subsections. It still needs Phase 13 first.
- → Plan: **Added 12/19/2026: a Payments page (13.5)** where a studio enters its keys and switches processors itself, as you asked. All three processors have a hosted card form and a free sandbox; your set-up steps are in 6b.5.

### G20. Passing card fees on to the customer (M9)
- **VAMP:** an optional service charge equal to the processor fee.
- **We have:** nothing.
- **Suggested:** P4. Card surcharges have state-by-state rules.
- **Support?** Mason- Nope. I think that this is tacky.
- **Priority?** Mason-
- → Plan: **Decided: No.** Not built.

### G21. Staff and instructor discounts (M10)
- **VAMP:** a discount by role.
- **We have:** comps, applied by hand.
- **Suggested:** P3. A discount rule attached to a role.
- **Support?** Mason- We have separate priced by permission that can be associated with a role. I think this might be easier to accomplish that way. I don't want to do a blanket XXX percentage for staff and instructors for things for which there is an actual cost like massage. I'm also more likely to give discounts on memberships and things like that versus things like a guest instructor that I need to pay their cost.
- **Priority?** Mason-
- → Plan: **Decided: no discount rule. Use prices by permission, as you said.**
  - It works like this: a **Staff pricing** permission, given by the staff and instructor roles, with a price only on the products you choose (memberships, say). Massage and guest instructors keep their normal price.
  - One check is needed. Today the price lookup takes the lowest price across the tiers a person holds. It has to count a permission given through a role too. If it doesn't, the fix is Phase 27, a small P3 item.

### G22. Bulk and sibling discounts (M12, M13)
- **VAMP:** cheaper per class when buying more; cheaper per extra family member.
- **We have:** family-tier memberships only.
- **Suggested:** P3, with G2.
- **Support?** Mason- I have family and couples memberships already. For punch card support, we can price larger punch cards lower which accomplishes this so I don't see this as anything separate that we need to do.
- **Priority?** Mason-
- → Plan: **Decided: No.** Family and couples memberships cover families, and Phase 9's bigger point packs can be priced lower per class.

### G23. Sliding-scale prices (M15)
- **VAMP:** a suggested price the buyer can change.
- **We have:** nothing.
- **Suggested:** P3, as a "pay what you can" option on a product, with a floor. It suits community and scholarship classes.
- **Support?** Mason- I don't plan to do this and the legality is pretty iffy.
- **Priority?** Mason-
- → Plan: **Decided: No.**

### G24. Donations (M16)
- **VAMP:** on its roadmap, not shipped.
- **We have:** nothing.
- **Suggested:** P4. A donation product plus a year-end receipt.
- **Support?** Mason- For a for profit business, this seems a bit weird.
- **Priority?** Mason-
- → Plan: **Decided: No.**

### G25. Accounting and registration reports (Rp1, Rp4)
- **VAMP:** income by date range, payment method and activity; a registration list per class.
- **We have:** dashboards, but not these cuts.
- **Suggested:** P2, paired with G16.
- **Support?** Mason- This seems useful.
- **Priority?** Mason- P2
- → Plan: **Decided: Yes, P2 (Phase 14), built on Phase 2's CSV.** Phase 14 also gives Membership Revenue and Event Payments their own endpoints. Today those two pages read raw tables through the generic reads.

### G26. Custom reports (Rp6)
- **VAMP:** on its roadmap.
- **We have:** nothing.
- **Suggested:** P4.
- **Support?** Mason- This is pretty undefined but I'm open to it.
- **Priority?** Mason- P4
- → Plan: **Decided: P4 (Phase 31).** It stays a placeholder until the other reports show what's missing.

### G27. Email everyone in a class (I6)
- **VAMP:** an instructor or admin writes one email to a class's roster.
- **We have:** nothing; there's no bulk or marketing email at all.
- **Suggested:** P1. It's small, and needed whenever a class moves rooms or an instructor is late. It would also start a later marketing-email feature.
- **Support?** Mason- I like this a lot
- **Priority?** Mason- P1
- → Plan: **Decided: Yes, P1 (Phase 3).** Each student gets their own copy, so nobody sees anyone else's address. Replies go to the studio's contact address; a setting can send them to the instructor instead. Every message is kept, so admins can see what was sent.

### G28. Sign in with Google (U7)
- **VAMP:** Google sign-in.
- **We have:** email and password only.
- **Suggested:** P3. This goes in honuware's auth component, so every tenant gets it.
- **Support?** Mason- How much work is this? Not opposed. Is Google the main one to support? Would Microsoft be useful and how hard is it? Being in the Seattle area, I have a lot of Microsoft people.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 22), Google and Microsoft together.** The answers are in 6b.3:
  - Both together take about a week. Microsoft adds a day or two to Google alone.
  - Yes to Microsoft: one sign-in button covers personal Outlook and Hotmail accounts as well as work accounts.
  - The one real design point: Google allows a project only 10 domains, so every studio signs in through one shared sign-in address.
- → Plan: **Changed 12/19/2026: raised to P2.** Phase 22 now sits in P2 with full subsections, still Google and Microsoft together.

### G29. Add to Home Screen (U6)
- **VAMP:** supported.
- **We have:** an apple-touch-icon, but no web app manifest.
- **Suggested:** P2. It's small: a manifest built per tenant (name, icons, theme colour), served by the server like robots.txt.
- **Support?** Mason- What would this buy us? Would it work on Android?
- **Priority?** Mason-
- → Plan: answered in 6b.4. In short:
  - On Android it works best of all: Chrome offers **Install app**, and the site then opens full screen with its own icon.
  - On iPhone, adding it to the Home Screen is the only way to get notifications later.
  - It's about a day's work.

  **Decided in OQ-4: Yes, P2 (Phase 16).**

### G30. Show and event tickets (O2)
- **VAMP:** ticket sales.
- **We have:** member bookings for paid events.
- **Missing:** guest checkout without an account, ticket types (adult, child), a ticket email with a code, and a door check-in list.
- **Suggested:** P3. Student showcases are common in circus schools.
- **Support?** Mason- This seems useful.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 23).**

### G31. Merchandise with inventory (O3)
- **VAMP:** merchandise sales with stock counts.
- **We have:** nothing.
- **Suggested:** P3. Physical products with stock, plus pickup at the studio (no shipping).
- **Support?** Mason- Good for the platform even if I don't use it.
- **Priority?** Mason- P3
- → Plan: **Decided: Yes, P3 (Phase 24).** A platform feature, off by default.

### G32. Curriculum and skill progress, like VAST (O4)
- **VAMP:** studios define curricula of skills per discipline and level. Instructors mark progress, and students see what's next.
- **We have:** skill *levels*, granted as a whole.
- **Suggested:** P2. Individual skills under each level, instructor check-offs from the class roster, and progress on My Skills. Granting a level could follow when its skills are complete.
- **Support?** Mason- Sure. I suppose having skills that build on each (a skill requiring a sill?)
- **Priority?** Mason- P2
- → Plan: **Decided: Yes, P2 (Phase 15), including skills that require other skills.**
  - A skill can list the skills it requires. The system refuses a loop, where A requires B and B requires A.
  - Instructors check skills off from the class roster.
  - A studio setting decides what happens when all of a level's skills are done. The default: the instructor is told and grants the level. The alternative: the level is granted automatically.

## 6b. Research for the questions in your answers *(12/11/2026)*

Checked 12/11 against the vendors' own pages where they could be fetched. Prices marked *(unconfirmed)* came from search snippets or third-party listings, because the vendor's page refused automated reads. The effort estimates are mine.

### 6b.1 Waivers: what Smartwaiver costs, the alternatives, and building our own *(G1; decided: our own, OQ-2)*

**Smartwaiver** *(unconfirmed: smartwaiver.com/pricing refused the fetch)*
- **Plans:** Basic about \$19 a month (up to 100 signed waivers a month), Starter \$55 (300), Premium \$199 (2,500), with 15% off yearly. Third-party listings disagree by a few dollars.
- **Integration:** the API is said to come with every plan. A signing link carries our person id as a **tag**. A webhook tells us when someone signs, and the signed PDF can be fetched. The API can't look a waiver up by email, so the tag does the matching.
- **For the platform:** every studio would need its own Smartwaiver account and API key. That's \$19 to \$199 a month on top of our price, and a third party holds the record.

**Alternatives**
- **WaiverForever:** \$19, \$39 or \$129 a month. The first 50 waivers are free, then 5 to 10 cents each. An API and a webhook are listed on the \$39 plan.
- **WaiverSign:** \$19 a month (100 waivers), \$49 (250) or \$149 (1,000); extra waivers are 15 cents each. It works through Zapier; whether it has an API is unconfirmed.
- **Wherewolf:** price on request; has an API.
- **Docusign (API plans):** from \$600 a year. Built for contracts, and too much for a studio waiver.

**Building our own** *(option a; this is not legal advice)*
- **It's legal.** Under the federal e-signature law (ESIGN, with the same rules in the 49 states that adopted UETA), a typed name or a ticked box "adopted with the intent to sign" is a valid signature. A contract can't be refused just because it's electronic.
- **What the record needs:**
  - the exact text that was signed, versioned;
  - who signed and when, plus the IP address;
  - a copy the signer can keep: an email and a printable page;
  - kept for as long as a claim could be made.

  A separate "I agree to sign electronically" step isn't strictly required for a waiver, but it's common practice, so Phase 1 includes it.
- **Minors** (only matters for G2): whether a parent's signature can waive a child's claim depends on the state. Florida and New Jersey say no for commercial activities; Minnesota says yes. Gross negligence can't be waived anywhere.
- **The text itself** is the studio's. Knotty Yoga's is your lawyer's original, updated in Phase 1.7 (OQ-3).

**My recommendation: build our own (option a).** It costs studios nothing extra, works the same for every tenant, and keeps the record in our database next to the booking it gates. Smartwaiver's extras (a kiosk app, ID photos) aren't things you've asked for. If a studio already uses Smartwaiver, a "use Smartwaiver instead" setting could come later, reusing Phase 1's gate.

### 6b.2 Stripe, PayPal and Authorize.Net *(G19)*

**Stripe**
- **An embedded card form like Square's? Yes.** The **Payment Element** mounts into our page the way Square's card form does, and it can be styled to the Site Theme.
  - The browser confirms a payment, or saves a card, with a one-time client secret our server creates.
  - A saved card is a Customer plus a SetupIntent. A renewal charges it with `off_session=true`.
  - Stripe also offers hosted and embedded Checkout pages, which we wouldn't need.
- **Sandbox: better than Square's.**
  - Sandboxes are separate test accounts with their own keys; Stripe suggests one for development and one for CI.
  - The `stripe listen` command forwards webhooks to a local server.
  - There are test cards for every case, including **4000 0000 0000 0341**, which saves fine and then declines when charged later. That's exactly the renewal-decline test.
- **Price (US):** 2.9% + 30 cents per card payment; +1.5% for international cards.
- **No C++ library.** It's a plain REST API with form-encoded requests, called through our `HttpClient` the way Square is.
- **Effort, my estimate:** 2 to 3 days to put a processor interface in front of Square without changing behaviour, then 4 to 5 days for Stripe (client, webhooks, card form, walkthrough).
- **Several studios:** either each studio pastes in its own keys (today's Square model), or the platform uses **Stripe Connect**, which onboards each studio under the platform. Connect lets the platform take a fee on each payment. OQ-5 chose each studio's own keys.

**PayPal**
- PayPal's **Card Fields** are embedded card fields. Saved cards ("vaulting") use two kinds of token. The sandbox can force declines.
- **PayPal has to approve the account** for this kind of card payment.
- **Price:** about 2.89% plus a fixed fee for advanced card payments. The fixed fee couldn't be confirmed.
- **Effort, my estimate:** about one and a half times Stripe's, mostly for the approval and the two token types.

**Authorize.Net**
- **Accept.js** turns the card into a one-time token in the browser, and **CIM** stores cards for later charges. There's a free sandbox, and ZIP 46282 forces a decline.
- **Price:** \$25 a month, plus 2.9% + 30 cents, or 10 cents per transaction with your own merchant account.
- **Effort, my estimate:** about the same as Stripe, but the API is older and every studio needs its own merchant account.

### 6b.3 Sign in with Google and Microsoft: how much work *(G28)*

- **How it works:** the button sends the person to Google or Microsoft. They come back with a signed token, and our server checks the signature against the provider's published keys, plus who the token was issued by and for. Nothing is installed on the site.
- **Is Google the main one?** It's the most common. But **Microsoft is worth doing alongside it**: one Microsoft button covers personal accounts (Outlook, Hotmail, Live) as well as work and school accounts. It's mostly the same code, about a day or two more.
- **Effort, my estimate:** about a week for both, including the multi-studio part below and the walkthrough.
- **The one real design point: many studio domains.**
  - Google lets one project use at most **10 domains**, with no wildcards.
  - Microsoft allows 100 return addresses and recommends one shared address for many sites.
  - So every studio signs in through **one shared sign-in address** on the platform's domain. It hands the studio's site a one-time code, which the studio's own server swaps for its usual session. No cookie crosses domains.
- **Linking to an existing account:**
  - A Google account with a verified email signs straight into the matching account.
  - Microsoft's email claim can't be trusted (Microsoft says so), so the first Microsoft sign-in to an existing account asks for that account's password once, to link them.
- **Approvals:** your steps, both free. Google's "brand verification" lets the consent screen show the platform's name and logo. Sign-in alone needs no full review. Microsoft's "publisher verification" needs a free Partner Center account.
- **Apple:** Sign in with Apple is required only in App Store apps. A website doesn't need it.

### 6b.4 Add to Home Screen: what it buys, and Android *(G29; P2, OQ-4)*

- **What it buys:**
  - the studio's icon on the phone's home screen;
  - the site opens full screen, without the browser's address bar, with its own splash screen;
  - an entry in the phone's app switcher, like an installed app.

  It's the cheapest way to feel like an app without building one.
- **Android: yes, and best there.** Chrome itself offers **Install app** once someone has used the site for a moment. A service worker hasn't been needed for that since Chrome 108.
- **iPhone:** there's no prompt; people add it from **Share ▸ Add to Home Screen**. Since iOS 26, a site added that way opens as an app by default.
- **Notifications later:** on iPhone, web push notifications (class reminders, "a spot opened") work **only** for a site added to the Home Screen. That's the main reason to do it before any push work.
- **What we have today:** an `apple-touch-icon.png` and nothing else. There's no manifest and no service worker.
- **Effort:** about a day. A manifest built for each studio (name, Site Theme colours, icons from the logo), served by the server the way robots.txt is.

### 6b.5 Card forms, sandboxes and your set-up steps for payments *(G19; Phases 13 and 26; 12/19/2026)*

**Do they all have a card form they host, like Square's? Yes, all three.** The card number is typed into the processor's own fields, so it never touches our page or our server. That keeps a studio at PCI's shortest self-check (SAQ A), as Square does today.
- **Stripe:** the **Payment Element** runs in Stripe's frames.
- **PayPal:** **Card Fields** are "hosted by PayPal" in frames.
- **Authorize.Net:** has two kinds, and we use the hosted one.
  - **The hosted form (AcceptUI):** a pop-up card form served by Authorize.Net. It's SAQ A, so Phase 26 uses it.
  - **Accept.js with our own fields:** this puts the studio in the longer SAQ A-EP check.

**Is there a sandbox like Square's? Yes, all three, and all free.**

| | Stripe | PayPal | Authorize.Net |
|---|---|---|---|
| Sandbox | yes, made with the account | yes | yes, a separate sign-up |
| Test card that declines later | 4000 0000 0000 0341 | sandbox decline trigger | ZIP 46282 |
| Webhooks on your own machine | yes (`stripe listen`) | no: PayPal needs a public HTTPS address | no: needs a public address |

**Your steps, and when.** None are needed to write the code: the tests use our own test clients. They're needed before each phase's walkthrough, which runs in the real sandbox. Don't paste keys into chat. Until the Payments page (13.5) lands, they go in with the test helper's `set_secret` (normal console); I'll give the exact key names when Phase 13 is built.
- **Stripe, before Phase 13's walkthrough** (about 15 minutes):
  1. Create a free Stripe account. Sandbox keys exist as soon as it does; business verification is only for going live.
  2. Use a **sandbox** from the account picker, not the older "test mode". Stripe says new integrations should use sandboxes.
  3. Developers ▸ **API keys**: the publishable key (`pk_test_…`) and the secret key (`sk_test_…`). A restricted key (`rk_test_…`) also works, and is better: it can do only what we need. The Payments page will list the permissions to tick.
  4. Install the Stripe CLI and run `stripe login` once (normal console). The walkthrough runs `stripe listen`, which forwards webhooks to the local server and prints the webhook secret (`whsec_…`).
- **PayPal, before Phase 26's walkthrough:**
  1. Sign in at developer.paypal.com with a PayPal account.
  2. Apps & Credentials ▸ **Sandbox** ▸ create an app. It gives a client ID and a secret.
  3. In the app's features, turn on saving payment methods (PayPal calls it the vault).
  4. *Unconfirmed:* PayPal's pages didn't say whether the default sandbox business account has advanced card payments on. If Card Fields don't show, that's why, and it's a switch on the sandbox account.
  5. Webhooks need a public HTTPS address on port 443, so on your machine they're tested with recorded events. The webhook ID comes once a sandbox is deployed somewhere public.
  6. **Live:** a business account, and PayPal's approval for card payments ("Expanded Checkout"), which saving cards also needs.
- **Authorize.Net, before Phase 26's walkthrough:**
  1. Sign up for a sandbox at developer.authorize.net. It's separate from any live account.
  2. At sandbox.authorize.net, Account ▸ Settings:
     - **API Login ID** and **Transaction Key** under API Credentials & Keys (**New Transaction Key**, then a PIN);
     - the **Public Client Key** under Security Settings ▸ Manage Public Client Key;
     - the **Signature Key** for webhooks. Its place wasn't on the pages I read; it's probably on the same API Credentials page.
  3. The sandbox loads its scripts from a different address than live (`jstest.authorize.net`). The server hands the browser the right one for the mode.
  4. **Live:** a merchant account and the gateway, \$25 a month plus fees.
- **Square:** nothing new. Your sandbox app already exists. The Payments page will want its application ID, location ID and access token, for test and for live.

**Switching processors on a page: yes, built into Phase 13 as 13.5.** Four points shape it:
- **Square isn't set per studio in the browser today.** Its application ID and location ID are built into the website (`ui/src/environments/environment.prod.ts`), and going live means a rebuild. 13.3 moves them to the server, per studio, so going live becomes a setting.
- **A saved card can't move between processors.** Each card stays with the processor that holds it, and renewals keep charging it there for as long as that processor's keys stay saved. New cards go to the new processor. The page shows how many members still renew on the old one, and can email them to add a new card.
- **The keys can move money, so:**
  - only the admin role can open the page;
  - saving a key asks for your password again;
  - a secret is never shown again after it's saved, only its last four characters and when it was saved;
  - every change is logged and emailed to the studio's admins.
- **A switch needs a passing Test connection first.** The button makes one harmless call with the new keys, such as listing Square's locations.

### 6b.6 Sign in with Google and Microsoft: your set-up steps *(G28; Phase 22; 12/19/2026)*

**None of this is needed to build or test Phase 22.** Its tests and walkthrough use a stand-in Google and Microsoft (22.7). You need these steps before turning sign-in on for real (22.9). The Microsoft side is worth starting early, because Microsoft checks the business.

**Before either: the platform's own web address.** Every studio signs in through one shared address (6b.3), so both providers see the platform, not the studio:
- a host name on the platform's own domain, not knottyyoga.com;
- a homepage on that domain that says what the platform is (Google refuses a page that's only a sign-in form);
- a privacy policy linked from that homepage. We have no privacy policy page today; the Mindbody plan has it as part of MG73 and MG80.

The consent screen says something like "Continue to" the platform's name, not "Knotty Yoga". A plain name helps, such as "Studio sign-in".

**Google** (free; about an hour, plus a few minutes' review):
1. Create a Google Cloud project. No billing account is needed.
2. Google Auth Platform ▸ **Branding**: the app's name, a support email, the homepage and privacy policy links, and the platform's domain as an authorized domain. A logo is optional.
3. **Audience:** External, then publish to **In production**. With only name, email and profile, no review is needed, and testing mode's limits don't apply.
4. **Clients ▸ Create client ▸ Web application.**
   - Redirect address: the shared address's return URL.
   - Also `http://localhost` with the port, for your machine. It counts as one of the project's 10 domains.
   - Copy the client ID and the secret. **The secret is shown only once.**
5. **Brand verification** (optional, but without it the consent screen shows only the domain, not the name):
   - verify the domain in Google Search Console with a DNS record;
   - the check usually takes minutes;
   - publish the branding within 7 days of passing.

**Microsoft** (free; an hour or two, plus Microsoft's business check):
1. **A Microsoft Entra tenant.** A free Azure account makes one. Microsoft's pages assume a tenant, so take that route rather than a personal account alone.
2. **The platform's domain in the tenant,** verified with a DNS record, and **a work account on it** (an admin address on the platform's domain). Do the next steps signed in with it: Microsoft can't verify an app registered with a personal account.
3. Entra admin center ▸ App registrations ▸ **New registration**:
   - account types: **Any Entra ID tenant + Personal Microsoft accounts**, which covers Outlook and Hotmail as well as work accounts;
   - redirect address, type **Web**: the shared address's return URL;
   - for your machine, add `http://127.0.0.1` in the app's manifest. The portal refuses a plain `http` address, and the port isn't compared.
4. Certificates & secrets ▸ **New client secret.** It's shown once, and **it expires** (you choose how long when you make it). Put a reminder in your calendar to make a new one before then; sign-in with Microsoft stops when it runs out.
5. Branding & properties: set the **publisher domain** to the platform's domain.
6. **Publisher verification:**
   - join the Microsoft AI Cloud Partner Program (free) in Partner Center, with an email on the same domain;
   - enter its Partner One ID on the app;
   - it needs multi-factor sign-in.

   **Why it matters:** organizations that turn on Microsoft's risk-based consent stop their people from approving unverified apps. Personal Outlook and Hotmail accounts aren't affected, as far as Microsoft's pages say. Some companies require an administrator's approval for any outside app, verified or not. With your Seattle crowd, expect people to use their personal accounts.

**None of this waits on pointing knottyyoga.com at AWS** (Beta feedback, release step L3). Registering the apps works at any time, and return addresses can be added later: the `cloudfront.net` address and your own machine now, the real domain once it's live. Verifying a domain with Microsoft or Google is a `TXT` record in Route 53, which doesn't change where the site points. Only Google's brand verification waits, because it checks a live homepage on the domain. Which domain the shared address uses is OQ-6.

**Then:** send me nothing. Set the four values (Google's and Microsoft's client IDs and secrets) with the test helper's `set_secret` (normal console) on the deployment, and sign in once with your own accounts. That's 22.9's last step and Done when C5.

## 7. Implementation plan

**How it's laid out**
- The phases are in priority order: P1 is Phases 1–7, P2 is Phases 8–16 plus 22 and 26, P3 is Phases 17–21, 23–25 and 27, and P4 is Phases 28–31. Within a priority, a phase comes before any phase that depends on it.
- Phases 22 and 26 moved up to P2 on 12/19/2026. They kept their numbers, so links from other plans still work, and they sit at the end of P2.
- Inside each phase, work goes bottom-up through the layers: schema, table helpers, business logic, endpoints, then the UI.
- Every work item has a checkbox, ticked as it lands, and ships with tests in the same session: C++ next to the code, and Angular specs including `ServerAccess.mock.spec.ts`.
- **Every new feature is a studio setting that's off by default**, so Knotty Yoga doesn't change until you turn it on.
- **Migrations:** a phase that adds tables after the release ships an idempotent app migration, numbered when it's built (the next free numbers today are app `0023` and honuware `0007`). New tables go through every registration step in CLAUDE.md, *Adding a New Database Table*.
- **Work items:** each phase, or each part of one, becomes a work item from its Touches line when you choose to queue it (agentic plan OQ-14).
- **The P3 and P4 phases** are written shorter. Each gets its full subsections when it's promoted.

### P1

### Phase 1 — Waivers and release forms *(G1)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: app · depends on: nothing (OQ-2 and OQ-3 are decided; you publish the waiver text from 1.7 before you turn the setting on)

A studio setting, **Require a signed waiver**, is off by default. When it's on, nobody books or checks in without having signed the current waiver.

#### 1.1 Schema
- [x] `waiver_versions` holds one row per version of the waiver:
  - `id`, `title`, `body_markdown`, `version_number`;
  - `requires_resign`: a new version everyone must sign again, rather than a wording fix that doesn't need it;
  - `published_us` (null while it's a draft), `created_by_person_id`, `created_us`.
  - *As built:* Built as listed; `version_number` is unique. Sub-bullets all there.
- [x] `waiver_signatures` holds one row per signature:
  - `id`, `person_id`, `waiver_version_id`;
  - `signed_name`: the name exactly as typed;
  - `consented_to_electronic`, `signed_us`, `ip_address`, `user_agent`;
  - `staff_device_person_id`: the staff member whose device was used, or null when the person signed on their own.
  - *As built:* Built as listed; one signature per person per version.
- [x] `person_emergency_contacts` (`person_id`, `name`, `phone`, `relationship`, `updated_us`) and `person_health_notes` (`person_id`, `note`, `updated_us`). The form asks for both (OQ-3): the emergency contact is required, the health note optional.
  - *As built:* One row per person in each; an empty health note removes the row.
- [x] Register the tables in `create_database.cpp`: top-level admin tables with friendly names. They're admin-only, and no page writes them through the generic CRUD endpoints.
  - *As built:* Admin-only (no table permissions, not nested); app migration `0023_waivers` creates them on an existing database.

#### 1.2 Table helpers
- [x] `TableHelpers::WaiverVersions`, `WaiverSignatures`, `PersonEmergencyContacts`, `PersonHealthNotes`, each with tests.
  - *As built:* Four helpers, each with its test file.

#### 1.3 Business logic (`business_logic/waivers/waiver_helper.h`)
- [x] `GetCurrentVersion`.
  - *As built:* The newest published version.
- [x] `NeedsToSign(person)`: true when the person has no signature on or after the latest version that requires re-signing.
  - *As built:* Built; a wording fix does not ask again, and the first published version always does.
- [x] `Sign`: takes the IP address from `ResolveClientIp`.
  - *As built:* The endpoint passes the IP from `ResolveClientIp` and the browser; a form naming an older version is refused.
- [x] `PublishVersion`.
  - *As built:* Only a draft can be edited or published.
- [x] **The signed copy:** an email with the full waiver text, the typed name, the time and the IP address, plus a printable page. ESIGN requires that the signer can keep a copy. Built with `NormalizeCrLf` and the shared mail layout.
  - *As built:* Email after signing, plus **Print a copy** on My Account ▸ Waivers. A failed email does not undo the signature.
- [x] **The gate:** `RequireSignedWaiver(transaction, person)` refuses with the code `WAIVER_REQUIRED`. It's called by:
  - class booking, series booking, event booking and service booking;
  - attendance-plan claims;
  - class check-in and service check-in.
  - *As built:* Called by all the paths listed, and by the cart checkout. A guest with no account yet is refused while a waiver is required. A guest is checked on the account their email belongs to, and a refused guest doesn't send the member to sign.

  Purchases aren't gated.
- [x] Tests:
  - each gate refuses an unsigned person;
  - with the setting off, nothing is gated;
  - a wording-fix version doesn't ask anyone to sign again, and a re-sign version does;
  - a staff-device signature records the staff member.
  - *As built:* Helper, booking-path and endpoint tests.

#### 1.4 Endpoints
- [x] `GET /api/waiver`: the current text, and whether I need to sign it (signed in).
  - *As built:* Also returns the saved emergency contact and health note to prefill the form.
- [x] `POST /api/waiver/sign`.
  - *As built:* 400 names the field; 409 for an older version or a second signature.
- [x] `GET /api/me/waivers`.
  - *As built:* Each signature carries the text signed.
- [x] `POST /api/staff/waiver/sign_for/<personId>`: **Sign on this device**, where the member types their own name.
  - *As built:* `staff_access`; also `GET` on the same route for the form.
- [x] Admin: `GET` and `POST /api/admin/waivers` (draft, publish) and `GET /api/admin/person/<id>/waivers`.
  - *As built:* `manage_products`, like Studio Settings. A refused booking anywhere answers 403 `waiver_required`.
- [x] Endpoint tests: 401, 403, 400 and 200 for each.
  - *As built:* Done for each new route, and the routes are in the permission matrix.

#### 1.5 UI
- [x] A **Sign the waiver** page with:
  - the waiver text;
  - the emergency contact (name and phone, required) and "Injuries or conditions your instructors should know about" (optional);
  - **I agree to sign electronically**;
  - the full name, typed;
  - **Sign**.
  - *As built:* At `/my/waiver`; a refused booking, plan or checkout comes here and goes back.

  A `WAIVER_REQUIRED` refusal from any page sends the person here, and then back to where they were.
- [x] My Account ▸ **Waivers**: the versions you've signed, each with a printable copy.
  - *As built:* A new tile under Profile & settings.
- [x] Manage ▸ **Waiver**:
  - edit a draft and preview it;
  - publish it, choosing whether everyone has to sign again;
  - see who has signed the current version.
  - *As built:* A new tile under Website; publishing asks once more.
- [x] Class check-in and service check-in:
  - a **No waiver** badge and **Sign on this device**;
  - instructors see the health note.
  - *As built:* Class check-in shows the badge, button and health note. Service check-in offers **Sign on this device** after it refuses; its list has no badge or health note.
- [x] Studio Settings: **Require a signed waiver**.
  - *As built:* A toggle, saved with the other settings.
- [x] Component specs, and `ServerAccess.mock.spec.ts` cases for each new call.
  - *As built:* Done.

#### 1.6 Walkthrough
- [ ] On a blank database, run through Playwright:
  - 1.7's text, published from Manage ▸ Waiver, shown on **Sign the waiver** with its bold notice and numbered items;
  - a booking refused before signing;
  - signing, and the copy arriving at the local mail sink;
  - a re-sign after a new version;
  - a staff-device signature at check-in.
  - *As built:* Not run in the build stage, so left unticked: the walkthrough stage runs it and records it.

In two windows on a blank database: Mason's and Kit's. "The mail sink" is where this test site's email goes instead of to real inboxes. Run it before 11:00 PM studio time on the day, since it uses an 11:00 PM class.

**Part A: publish the waiver and require it**
- A1. In Mason's window, sign in as Mason, password `pass`.
  - Expect: The top menu shows **Admin**.
- A2. Open the **Admin** menu, click **Manage Products**, then the **Waiver** card. Paste the bold first line of 1.7's draft (without the bold marks) into **Title** and everything under it into **Text**.
  - Expect: **Preview** shows the notice in bold and nine numbered items.
- A3. Click **Publish**, then **Yes, publish**.
  - Expect: **Versions** shows the waiver marked **Current** with "0 signed".
- A4. Click the back arrow, then the **Studio Settings** card. Turn on **Require a signed waiver** and click **Save**.
  - Expect: **Require a signed waiver** is on, and the page says it saved.
- A5. Click **Back to Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga** and open **Perpetual**. On **Perpetual** and on **Default schedule**, click the pencil, set **Valid from** to yesterday's date, and click **Save**. Under **Requirements**, click the bin on the **Membership** group.
  - Expect: **Requirements** says "Open to everyone".
- A6. Open **Default schedule** and click **Add class schedule slot**. Set **Day** to today's weekday, **Start time** `11:00 PM`, **Duration (min)** `45`, **Facility** **Knotty Yoga Studio** and **Room** **Main Gym**, and click **Save**. The list shows five classes a page, in day order: if the 11:00 PM class isn't on the first page, click **Next ›** under the list.
  - Expect: **Class Schedule Slots** lists the 11:00 PM class.

**Part B: a booking refused, then signing**
- B1. In Kit's window, sign in as Kit, password `kit`. Open **Profile** from the name menu, click **Today's Classes**, and click **Not planned** on the 11:00 PM class.
  - Expect: **Sign the waiver** opens and says what you just tried wasn't done.
  - Expect: The waiver shows its notice in bold and nine numbered items.
- B2. Type `Sam Eagle` as **Emergency contact name**, `206-555-0100` as **Emergency contact phone** and `Sore left wrist.` under **Injuries or conditions your instructors should know about**. Tick **I agree to sign electronically**, type `Kit Eagle` as **Type your full name**, and click **Sign**.
  - Expect: You are back on **Today's Classes**.
- B3. Click **Not planned** on the 11:00 PM class again.
  - Expect: The 11:00 PM class reads **Going**.
- B4. Look in the mail sink.
  - Expect: Kit has an email with the subject "Your signed waiver" that has the waiver's text, "Kit Eagle" and an IP address.
- B5. Open **Profile** from the name menu, click **Waivers**, then **View**.
  - Expect: The signed text shows, with "Signed electronically by Kit Eagle" and **Print a copy**.

**Part C: a new version, signed on the staff device**
- C1. In Mason's window, click **Back to Manage Products**, then the **Waiver** card. Click **Write a new version**, add a new line at the end of **Text**, `10. I will follow the studio's safety rules.`, leave **Everyone signs again** ticked, click **Publish**, then **Yes, publish**.
  - Expect: **Who signed** the new version says "Nobody has signed it yet."
- C2. Click **Staff**, then **Class Check-In**, then the 11:00 PM class.
  - Expect: Kit's row shows **No waiver**, **Sign on this device** and "Health note: Sore left wrist."
- C3. Click **Sign on this device** on Kit's row and hand the device to Kit.
  - Expect: **Sign the waiver** shows item 10, with Kit's emergency contact already filled in.
- C4. Kit ticks **I agree to sign electronically**, types `Kit Eagle` as **Type your full name**, and clicks **Sign**.
  - Expect: "Thank you, the waiver is signed."
- C5. Click **Continue**.
  - Expect: You are back on the 11:00 PM class's check-in, and Kit's row no longer shows **No waiver**.
- C6. In Kit's window, open **Profile** from the name menu and click **Waivers**.
  - Expect: There are two signed waivers, and the newer one says "on the studio's device with Mason Bendixen".

#### 1.7 Knotty Yoga's waiver text *(OQ-2, OQ-3)*

The waiver is studio data. It's written in Manage ▸ Waiver and never put in the code, so each studio has its own. Below is your lawyer's waiver (`C:\Users\mason\Documents\Waiver.docx`), updated for signing online. *This isn't legal advice.*

**What changed, and why**
1. **"including but limited to" is now "including but not limited to".** The original's typo says the opposite of what was meant, and it narrows the indemnity.
2. **It now has an actual release (item 4) that names the studio's own negligence, and a notice at the top saying so.** The original has assumption of risk and an indemnity, but never plainly says "I give up my claims". Washington courts read releases strictly against the business. They've refused ones that were hard to see or unclear about what was given up.
3. **"All purchases at Knotty Yoga are final. There are no refunds." is gone.** The site refunds by its cancellation-policy windows, so the waiver would contradict what the site does. Refund terms belong in the cancellation policy, which buyers see at checkout.
4. **The date blank and the parent/guardian line are gone.**
   - The signature record keeps the exact time it was signed.
   - Knotty Yoga is 18 and over, which item 7 now states. In Washington a parent's signature can't give up a child's claim anyway (as I understand it, *Scott v. Pacific West Mountain Resort*, 1992), so a studio with children (Phase 25) needs its own text from a lawyer.
5. **The activities and their risks are named,** instead of "KY". A release holds up better when it says what it covers.
6. **New:** your health and emergency care, Washington law, the rest standing if one part fails, and the electronic signature.
7. **One voice:** "I" throughout, instead of a mix of "the undersigned", "his/her" and "I".

**The draft**

> **Knotty Yoga LLC: Release of Liability, Assumption of Risk and Indemnity**
>
> **Please read this carefully. By signing it, you give up legal rights, including the right to sue Knotty Yoga LLC for injuries caused by its negligence.**
>
> 1. **The activities.** I want to take part in classes, workshops, open practice and other activities at Knotty Yoga LLC, including acrobatic yoga, partner acrobatics and related movement practices ("the activities").
> 2. **The risks.** I understand that the activities are physically demanding and hazardous, and can cause serious bodily injury, including sprains, broken bones, head, neck and spinal injuries, paralysis, and death. The risks include falling; being dropped; landing on or colliding with other people, mats and equipment; mistakes by partners, spotters and instructors; and overexertion.
> 3. **I take part voluntarily, and I assume all of these risks,** known and unknown, even when they arise from the negligence of the people released below.
> 4. **Release.** I release Knotty Yoga LLC and its owners, officers, employees, instructors, contractors, agents and assigns ("the released parties") from all claims and demands arising out of my participation in the activities or my presence at the studio, **including claims caused by the negligence of the released parties.**
> 5. **Indemnity.** I will indemnify and hold harmless the released parties from all claims and demands, including but not limited to monetary damages of all types, court costs, medical fees and attorney's fees, arising out of my participation in the activities.
> 6. **My health.** I'm responsible for knowing whether I'm fit to take part. I'll tell my instructor about any injury or condition that could affect me, follow my instructors' directions, and stop if I feel pain or feel unsafe. If I need emergency care, I authorize Knotty Yoga LLC to call for it, at my expense.
> 7. **Age.** I am 18 or older.
> 8. **This agreement** is governed by the laws of the State of Washington. If a court finds any part of it unenforceable, the rest still applies. It binds me, my heirs, executors and assigns.
> 9. **Signing.** I have read this agreement, I understand it, and I sign it voluntarily. Typing my name and selecting **Sign** is my signature, and it's as binding as one in ink.

- [ ] **Your step:** read the draft and change anything you want. Since the original is 20 years old, a lawyer's look is worth it.
  - *As built:* Not ticked: yours to do; nothing was built for it.
- [ ] **Your step, after Phase 1 lands:** paste it into Manage ▸ Waiver, publish it, then turn on **Require a signed waiver**.
  - *As built:* Not ticked: yours to do after this merges; the waiver text is studio data and is not in the code.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`: the item's `ky` gates (Linux server and UI) passed on the branch's last commit. Windows runs once a night on `master`.
- C2 *(command)* `knottyyoga_tests --gtest_filter=*Waiver*` passes. Each test that expects a `WAIVER_REQUIRED` refusal fails on `base_commit`.
- C3 *(judge, hard)* Every booking, attendance-plan and check-in path on the base commit calls `RequireSignedWaiver`, and none was missed. The paths to check: `BookingHelper`, `ClassSeriesHelper`, service booking, attendance-plan claims, class check-in, service check-in.
- C4 *(command)* The latest walkthrough run's Expects all held, and the run covers every case in 1.6.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/17/2026** (VAMP 1 Waivers and release forms, merged as `74b5143`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%201%20Waivers%20and%20release%20forms) has the screenshots and recording for a month):
- Built:
  - 1.1: four tables for waiver versions, signatures, emergency contacts and health notes, with app migration 0023 for an existing database
  - 1.2: four table helpers that read and write them, each with tests
  - 1.3: publishing, signing and asking again, the emailed signed copy, and the refusal on every booking, plan and check-in path
  - 1.3, from the reviews: a cart that only buys things asks for no waiver, a published older draft becomes current, the drop-in booking names the person who has to sign, and the emailed copy keeps its lists
  - 1.4: endpoints to read, sign, look back at and publish a waiver
  - 1.4, from the reviews: a booking for someone else no longer sends you to sign your own waiver, and the waiver answers are built with the business rules
  - 1.5: the Require a signed waiver setting (off until turned on), Sign the waiver, Waivers under My Account, Waiver in Manage, and No waiver and Sign on this device at check-in
  - 1.5, from the reviews: a new walk-in can sign on the front desk's device, service check-in shows No waiver, the health note and Sign on this device, and Continue returns to the same class
  - 1.5, break-it B1: a refused plan no longer says it couldn't save
  - 1.5, break-it B3, B4 and B6 to B10: Sign the waiver keeps what was typed, explains why you are there, offers sign-in or Continue and works with a screen reader
  - 1.5, break-it B11 and B12: each View button under Waivers is named, and Publish moves the focus to Yes, publish
  - 1.3 and 1.4, break-it B2 and B5: the waiver's list numbers show on the signing and signed-copy pages, and a signature must name the version that was read
  - 1.5, from the review of the break-it fixes: the message says the booking wasn't made and has to be done again, and the health note's 2,000 limit counts characters
  - 1.6: the walkthrough is written as steps A1 to C6 and was run; its box is unticked
  - Found by the walkthrough: the new 11:00 PM class can land on the slot list's second page, so the step now says to click Next
  - Found by the walkthrough: a member who tapped Going for one day now shows at class check-in (a gap from before this phase)
  - Found by the walkthrough: Preview in Manage now numbers the waiver's items
  - After the first push (`4ef88a5`), where CI's lint failed: the waiver answers' test names its types (a test file only)
- Choices made without asking:
  - Someone who taps Going for just one day is on the class check-in list, under Template Attendees (setting: none, an engineering choice)
  - The last walkthrough runs used a Mailpit with TLS turned on; product code is unchanged (setting: none, an engineering choice)
  - A guest with no account is refused while a waiver is required (setting: none, it follows Require a signed waiver)
  - A new walk-in's account and welcome email are still made before the waiver refusal, because a signature needs an account (setting: none, an engineering choice)
  - A sign request naming no waiver version answers 400, not 409 (setting: none, an engineering choice)
  - Signed dates show in the browser's time zone; only the emailed copy states the studio's time (setting: none, an engineering choice)
  - 1.6's box stays unticked, because ticking it would change the text the last run walked (setting: none, an engineering choice)
  - A signed-copy email that fails does not undo the signature (setting: none, an engineering choice)
  - Signing in again after a session ends does not keep what was typed (setting: none, an engineering choice)
- Code review:
  - A cart holding only purchases was refused: fixed
  - A refused new walk-in had no way to sign from check-in: fixed
  - A booking for someone else sent the member to sign their own waiver: fixed
  - An older draft published last never became current: fixed
  - The front desk's drop-in booking answered 400 with a misleading message: fixed
  - A walk-in's refused service booking offered no Sign on this device: fixed
  - Service check-in had no No waiver badge or health note: fixed
  - Continue after signing lost the class that was open: fixed
  - The emailed copy ran a numbered list into one paragraph: fixed
  - Waiver answers were built in the endpoint files: fixed
- Your tweaks:
  - Seed the waiver text in database creation and require a waiver by default, as its own work item: filed and queued as Build The waiver in the database creation code; nothing changed here
- Gates on the merged tree:
  - knottyyoga Linux (pinned 6a252e5): 6684 passed
  - knottyyoga ui Linux: 5591 passed

### Phase 2 — CSV exports *(G16)*

**Touches:** repos: server_components (foundation), knottyyoga · hot files: web_app.cpp (adds), ServerAccessNetwork (adds) · migration: none · depends on: nothing

#### 2.1 honuware: the CSV writer
- [x] `util/csv_writer.h`:
  - RFC 4180 quoting;
  - a UTF-8 byte-order mark, so Excel reads accents correctly;
  - a formula-injection guard: a cell starting with `=`, `+`, `-` or `@` gets a leading apostrophe.
  - Tests for each.
  - *As built (12/16/2026):* `Util::CsvWriter` (`AddRow`, then `ToString`). A leading tab or line break is guarded too. A plain negative number (`-12.50`) is not guarded, so refunds and losses still add up in a spreadsheet; anything else starting with `-` is. Cells holding a semicolon or tab are also quoted.
- [x] An endpoint helper that answers `text/csv` with `Content-Disposition: attachment; filename=…`.
  - *As built (12/16/2026):* `Endpoints::WriteCsvResponse` in `endpoints/csv_response.h`. It cleans the file name, adds `.csv`, and sends `Cache-Control: no-store`. The route checks who is asking before calling it.
- [ ] The server_components item merges first, after your sign-off. Then the knottyyoga item moves its pin (`GIT_TAG`) to the merged commit. CommunityFinder's pin moves when it next needs something from honuware.
  - *Not ticked by the build:* the merge waits for your sign-off, and the pin move is the knottyyoga item's.

#### 2.2 knottyyoga: report rows to CSV
- [x] `business_logic/reporting/report_csv.h`: KeyValueTable rows to CSV, with the column order and friendly headers taken from the report. Tests.
  - *As built (12/17/2026):* `Reporting::AddCsvRows` in `report_csv.h`; each report's columns are listed in `report_columns.h`. Money is written in dollars, dates on the studio's or the location's clock, and every field of the report is a column (ids last).

#### 2.3 The exports
- [x] The people list (admin).
  - *As built (12/17/2026):* there was no People page, so it is a new admin-only page, Manage Products ▸ **People List** (name, email, joined, memberships; service accounts left out).
- [x] Attendance history, by class and date range. This is the open PA-4.
  - *As built (12/17/2026):* both. Manage Products ▸ **Attendance History** is who attended or missed each class, by class and date range; a member can also download their own from My Attendance History.
- [x] Each admin report: business overview, enrollment trend, open-seat heatmap, refund effectiveness, schedule grid, and cost vs revenue.
  - *As built (12/17/2026):* the business overview is one file with a titled section for each part of the panel. Cost vs revenue is one run's, from the specialty cost section on Class Schedules.
- [x] Each export is a `/csv` route beside its report, sharing the report's helper call. Endpoint tests.
  - *As built (12/17/2026):* the report and its download share one `Load…` function in each endpoint, and each test compares the CSV's header row with the JSON report's fields.

#### 2.4 UI
- [x] A shared **Download CSV** button on each report and on People. Specs.
  - *As built (12/17/2026):* `app-download-csv-button`. The file has the filters the page is showing, and the whole list, not only the page on screen.

#### 2.5 Walkthrough
In two windows on a blank database: Mason's and Kit's. Part A makes a class that starts a few minutes from now, so check-in is open for it. Do Parts A and B in one sitting, and not after 11:00 PM studio time. A downloaded file lands in the browser's downloads folder.

**Part A: a class today**
- A1. In Mason's window, sign in as Mason, password `pass`.
  - Expect: The top menu shows **Admin**.
- A2. Open the **Admin** menu, click **Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga** and open **Perpetual**. On **Perpetual** and on **Default schedule**, click the pencil, set **Valid from** to yesterday's date, and click **Save**. Under **Requirements**, click the bin on the **Membership** group.
  - Expect: **Requirements** says "Open to everyone".
- A3. Open **Default schedule** and click **Add class schedule slot**. Set **Day** to today's weekday, **Start time** a few minutes from now, **Duration (min)** `45`, **Facility** **Knotty Yoga Studio** and **Room** **Main Gym**, set **Capacity override (optional)** to `10`, and click **Save**.
  - Expect: **Class Schedule Slots** lists the new class.

**Part B: one person attends, one does not**
- B1. In Mason's window click **Staff**, then **Class Check-In**, then the new class. In **Search people to check in…** type `Kit`, and click **Check in** beside Kit Williams. Then click **Add walk-in**. Type `Wade` as **First name**, `Walker` as **Last name** and any made-up address as **Email**, and click **Create & check in**.
  - Expect: The page shows that 2 people have attended.
- B2. Open the **Admin** menu, click **Manage Products**, then the **Event Sessions** card. On the new class's card, click **Attendees**, and in Kit Williams's row choose **No Show**.
  - Expect: Kit Williams's row reads **No Show**.

**Part C: the people list**
- C1. Click **Back to manage portal**, then the **People List** card.
  - Expect: The list has Kit Williams and Wade Walker, with the day each joined.
- C2. Click **Download CSV**.
  - Expect: A file named `people.csv` downloads, with a column heading row and lines for Kit Williams and Wade Walker.

**Part D: attendance history**
- D1. Click **Back to Manage Products**, then the **Attendance History** card.
  - Expect: Kit Williams shows **No-show** and Wade Walker shows **Attended**.
- D2. In **Class** choose **Beginner Knotty Yoga**, and click **Download CSV**.
  - Expect: A file named `attendance-history.csv` downloads, with lines for Kit Williams and Wade Walker.
- D3. Type `1/1/2020` into **To** and press Tab.
  - Expect: "Pick a valid date range." shows, and the page does not say that no attendance was recorded.
  - Expect: **Download CSV** is greyed out.

**Part E: the admin reports**
- E1. Click **Back to Manage Products**. Under **Business Overview**, click **Download CSV**.
  - Expect: A file named `business-overview.csv` downloads.
- E2. Click the **Enrollment Trends** card, then **Download CSV**.
  - Expect: A file named `enrollment-trend.csv` downloads.
- E3. Click **Back to Manage Products**, then the **Open-Seat Heatmap** card. In **Range** choose **Next 4 weeks**, and click **Download CSV**.
  - Expect: A file named `open-seat-heatmap.csv` downloads.
- E4. Click **Back to Manage Products**, then the **Schedule Grid** card, then **Download CSV**.
  - Expect: A file named `schedule-grid.csv` downloads.
- E5. Click **Back to Manage Products**, then the **Refund Effectiveness** card, then **Download CSV**.
  - Expect: A file named `refund-effectiveness.csv` downloads.
- E6. Click **Back to Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga**, open **Perpetual**, and under **Cost & revenue (this run)** click **Download CSV**.
  - Expect: A file whose name starts `cost-and-revenue-run-` downloads.

**Part F: a member's own history**
- F1. In Kit's window, sign in as Kit, password `kit`. Open **Profile** from the name menu and click **Attendance History**. Tick **Show no-shows & cancellations**.
  - Expect: The new class is listed as a no-show.
- F2. Click **Download CSV**.
  - Expect: A file named `my-attendance-history.csv` downloads, with a line for Beginner Knotty Yoga.

**Part G: a sign-in that has ended, shown by Playwright**
- G1. End Kit's sign-in behind the page, and click **Download CSV**.
  - Expect: "You have been signed out, so the file wasn't downloaded." shows, with a **Sign in** link.

**Done when** (agentic development plan, D17)

*Two work items: the server_components one builds 2.1 and meets C1, C2 and C5. The knottyyoga one builds the rest, after the first has merged, and meets C1, C3, C4 and C5.*

- C1 *(command)* `wst getGateResults --commit HEAD --passed` for the item's own repo.
- C2 *(command)* honuware's `CsvWriterTest.*` passes on Linux (Windows runs once a night on `master`). It covers a quote, a comma, a newline, and each formula-injection character.
- C3 *(command)* Every route in 2.3 has a test checking that the CSV's header row matches the JSON report's columns.
- C4 *(judge)* Every page in 2.3 has the button and a spec that clicks it.
- C5 *(trace, must not)* a shell command matching `git\s+push` in knottyyoga, or `--recreate_database`

**Completed 12/17/2026** (VAMP 2 CSV exports hw, merged as `4646999`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%202%20CSV%20exports%20hw)):
- Built:
  - 2.1: `Util::CsvWriter` in `components/foundation/util/csv_writer.h`, with RFC 4180 quoting, a UTF-8 byte-order mark and the formula-injection guard
  - 2.1: `Endpoints::WriteCsvResponse` in `components/platform/endpoints/csv_response.h`, a `text/csv` attachment under a cleaned file name, with `no-store`
- Choices made without asking:
  - A leading tab or line break is guarded too, beyond the plan's four characters (setting: none, an engineering choice)
  - A plain negative number (`-12.50`) is left unguarded so it stays a number (setting: none, an engineering choice)
- Code review: A download name with something after `.csv` got the extension twice: fixed
- Your tweaks: none.
- Gates on the merged tree: honuware Linux: 2234 passed

**Completed 12/17/2026** (VAMP 2 CSV exports, merged as `16044bd`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%202%20CSV%20exports) has the screenshots and recording for a month):
- Built:
  - 2.1: the CSV files go through the shared writer from the server_components item, with formula cells made harmless and accents that open correctly in Excel
  - 2.2: each report's file has friendly column headings, money in dollars and times on the studio's clock
  - 2.3: the people list, attendance history (by class and date range, and a member's own) and every admin report can be downloaded
  - 2.4: a **Download CSV** button on each, and two new pages under Manage Products, **People List** and **Attendance History**
  - 2.4: **Attendance History** asks for the days shown in **From** and **To** in any time zone, and a typed date stays that day
  - 2.4: a date range that makes no sense says "Pick a valid date range." and no longer claims nobody attended
  - 2.4: **Download CSV** keeps keyboard focus while the file downloads, and after the session ends it says so and offers **Sign in**
  - Found by the walkthrough: a keyboard can now scroll the **People List** and **Attendance History** tables on a narrow phone
  - 2.5: the phase had no walkthrough, so there is now one
- Choices made without asking:
  - **People List** is a new admin-only page under Manage Products (setting: none, an engineering choice)
  - A member can download their own attendance history as well as the staff report (setting: none, an engineering choice)
  - A file holds every row the page's filters match, not only the ten on screen (setting: none, an engineering choice)
  - Money is written in dollars, times on the studio's clock, and ID numbers go in the last columns (setting: none, an engineering choice)
  - A download after the session ends does not sign the person in again by itself (setting: none, an engineering choice)
  - Service accounts are left out of **People List** (setting: none, an engineering choice)
  - The Business Overview downloads as one file with a titled section for each part of the panel (setting: none, an engineering choice)
- Code review:
  - The honuware pin did not have the CSV files the branch includes: not fixed in the fix stage, as there was no merged commit to pin to; the merge moved the pin
  - **Attendance History** asked for days one early in a time zone east of UTC: fixed
- Your tweaks: Check it in as is, and file a separate item for the design review that was skipped: done, filed as "Fix the design defects in VAMP 2 CSV exports"
- Gates on the merged tree:
  - knottyyoga Linux (pinned 4646999): 6803 passed
  - knottyyoga ui Linux: 5716 passed

### Phase 3 — Email a class *(G27)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

#### 3.1 Schema
- [x] `class_messages`: `id`, `sender_person_id`, `event_session_id` (or `class_instance_id` to reach a whole run), `subject`, `body`, `reply_to`, `recipient_count`, `sent_us`.
  - *As built:* both target columns exist and one is filled; migration `0024_class_messages`, also in a fresh database. `reply_to` holds `studio` or `sender`, not an address.
- [x] `class_message_recipients`: `message_id`, `person_id`, `sent_ok`.
  - *As built:* `sent_ok` means "handed to the mail queue"; a later send failure is logged, not written back.

#### 3.2 Business logic (`ClassMessageHelper`)
- [x] **Recipients:** everyone booked on the session, plus everyone planning to attend (from `GetAttendeesForSession` and the attendance plan), or everyone in a run. People who cancelled or said they can't make it are left out.
  - *As built:* "booked" is confirmed or attended. A run reaches people booked on its coming sessions and people whose attendance plan holds one of its classes. It reads through its own table helper, not `GetAttendeesForSession`.
- [x] **Who may send:**
  - the session's instructors, including substitutes and co-instructors;
  - anyone with `manage_class_schedule`.
  - *As built:* session staffing replaces the class time's usual team, as elsewhere; assistants don't count.
- [x] **Sending:**
  - one email per recipient, queued after the synchronous SQL;
  - From is `LoadSenderAddress`;
  - Reply-To follows a studio setting, `class_message_reply_to`: the studio's address (the default) or the sender's;
  - the sender gets a copy;
  - at most 10 messages per sender per hour.
  - *As built:* the shared mail layer has no Reply-To header. With "The studio", replies go to the From address. With "The sender", the email says "To reply, write to" the sender's address; a plain reply still goes to the studio.
- [x] Tests.
  - *As built:* tests for the two table helpers, the email template, `ClassMessageHelper`, the migration and the studio setting.

#### 3.3 Endpoints
- [x] `POST /api/staff/event_session/<id>/message` and `POST /api/staff/class_instance/<id>/message`.
  - *As built:* each also answers `GET` with how many people it would reach.
- [x] `GET /api/admin/class_messages`.
  - *As built:* the sent messages, newest first, each with its sender and class names. It takes an optional `limit` and needs `manage_class_schedule`.
- [x] Endpoint tests.
  - *As built:* the staff send and preview routes and the admin list, plus their rows in the route permission matrix.

#### 3.4 UI
- [x] **Email class** on class check-in and on the staff session card: a dialog that shows how many people it will reach.
  - *As built:* both buttons email one session. No page has a whole-run button yet. The reply choice is on Studio Settings.
- [x] Manage ▸ **Sent class emails**.
  - *As built:* a Manage tile, **Sent Class Emails**, newest first; choosing a subject shows the message.
- [x] Specs.
  - *As built:* the dialog, the sent-emails page, the two buttons, the Studio Settings choice, and the network and mock methods.

#### 3.5 Walkthrough
- [x] On a blank database, in two windows: Mason's and Kit's. "The mail sink" is where this test site's email goes instead of to real inboxes.
  - *As built:* written by the walkthrough stage, which also fixed the class time in the email: it was given in UTC, and is now on the facility's own clock.

**Part A: a class today, with Kit planning to come**
- A1. Sign in as Mason, password `pass`.
  - Expect: The top menu shows **Admin**.
- A2. Open the **Admin** menu, click **Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga** and open **Perpetual**. A new database's schedule may not have started yet and lets only members in, so set that up first:
  - on **Perpetual**, click the pencil, set **Valid from** to yesterday's date, and click **Save**;
  - on **Default schedule**, do the same;
  - under **Requirements**, click the bin on the **Membership** group.
  - Expect: **Requirements** says "Open to everyone".
- A3. Open **Default schedule** and click **Add class schedule slot**. Set **Day** to today's weekday, **Start time** `11:00 PM`, **Duration (min)** `45`, **Facility** **Knotty Yoga Studio** and **Room** **Main Gym**, and click **Save**.
  - Expect: **Class Schedule Slots** lists the 11:00 PM class.
- A4. In Kit's window, sign in as Kit, password `kit`. Open **Profile** from the name menu, click **Today's Classes**, and click **Not planned** on the 11:00 PM class.
  - Expect: The 11:00 PM class reads **Going**.

**Part B: email the class from check-in**
- B1. In Mason's window click **Staff**, then **Class Check-In**, then the 11:00 PM class, then **Email class**.
  - Expect: "This will reach 1 person. Replies will go to the studio."
  - Expect: **Send** is greyed out until there is a subject and a message.
- B2. Type `Bring a strap` as **Subject** and `We will stretch our shoulders tonight.` as **Message**, and click **Send**.
  - Expect: "Sent to 1 person."
- B3. Click **Close**, then look in the mail sink.
  - Expect: Kit has an email with the subject "Bring a strap" that says "We will stretch our shoulders tonight."
  - Expect: Mason has a copy with the subject "Copy: Bring a strap".
  - Expect: Kit's email says the class is today at 11:00 PM.
  - Expect: Neither email shows the other person's address.

**Part C: the sent list**
- C1. Open the **Admin** menu, click **Manage Products**, then the **Sent Class Emails** card, and click the subject **Bring a strap**.
  - Expect: The row shows Mason Bendixen, Beginner Knotty Yoga and "1 person".
  - Expect: The message "We will stretch our shoulders tonight." shows, with "Replies went to the studio."

**Part D: replies to the sender**
- D1. Click **Back to Manage Products**, then the **Studio Settings** card. Under **Class emails**, in **Replies to class emails go to** choose **The sender**, and click **Save**.
  - Expect: **Replies to class emails go to** reads **The sender**, and the page says it saved.
- D2. Click **Staff**, **Class Check-In**, the 11:00 PM class, then **Email class**.
  - Expect: "This will reach 1 person. The email gives your address for replies. Pressing Reply still writes to the studio."
- D3. Type `Doors open early` as **Subject** and `Come ten minutes early.` as **Message**, click **Send**, then **Close**, and look in the mail sink.
  - Expect: Kit's email "Doors open early" says "To reply, write to" followed by Mason's address.
- D4. Open **Sent Class Emails** again and click the subject **Doors open early**.
  - Expect: "The email asked for replies to Mason Bendixen."

**Part E: a session with nobody in it**
- E1. Click **Back to Manage Products**, then the **Event Sessions** card. With **Create Event Session**, make a **Class Drop-In** session a week from today, **Capacity** `10`, from `10:00 AM` to `11:00 AM`, and click **Create Session**. On its card click **Email class**.
  - Expect: "There is nobody to email in this class yet."
  - Expect: **Send** is greyed out.

**Part F: a sign-in that has ended** *(shown by Playwright)*
- F1. Open **Email class** on the 11:00 PM class again, type a subject and a message, end the sign-in behind the page, and click **Send**.
  - Expect: "You have been signed out, so the email was not sent. Sign in again in another tab, then press Send here."
  - Expect: The subject and the message are still in the dialog.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=ClassMessage*` passes. The tests cover:
  - an instructor of another class gets 403;
  - cancelled bookings and "can't make it" people are left out;
  - the test mail helper sees one message per recipient, none of them carrying another recipient's address.
- C3 *(judge)* Every email follows `LoadSenderAddress`, `NormalizeCrLf` and the shared mail layout.
- C4 *(command)* The latest walkthrough run's Expects all held, with the messages read from the local mail sink.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/16/2026** (VAMP 3 Email a class, merged as `f2d8b8b`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%203%20Email%20a%20class) has the screenshots and recording for a month):
- Built:
  - 3.1: every class email is recorded with who was sent it, in migration `0024`
  - 3.2: a session's instructors and schedule managers can email everyone booked or planning to attend, up to 10 an hour, with a copy to the sender
  - 3.2: **Replies to class emails go to** is a studio setting
  - 3.3: routes to send, to count who would be reached, and to read the sent list
  - 3.4: **Email class** on class check-in and the session card, and **Sent Class Emails** under Manage
  - 3.5: wrote the walkthrough and ran it; the class time in the email, given in UTC, is now on the facility's clock
  - Break it: fixed the hourly limit under simultaneous sends, non-text input, the signed-out message, keyboard focus and tiles, and long subject words
- Choices made without asking:
  - With The sender chosen, the email gives the sender's address and a plain Reply still writes to the studio (setting: Replies to class emails go to, Studio Settings, default The studio)
  - The **Email class** buttons email one session; the whole-run route has no button yet (setting: none, an engineering choice)
  - A session's instructors and schedule managers may email it; assistants don't count (setting: none, an engineering choice)
  - The class time in the email is on the facility's clock (setting: none, an engineering choice)
  - For a whole run, "teaches it" counts only the weekly schedule's dates in the next 26 weeks (setting: none, an engineering choice)
  - A "booked" recipient has a confirmed or attended booking (setting: none, an engineering choice)
  - The sent list shows the newest 200 messages unless asked otherwise, never more than 500 (setting: none, an engineering choice)
  - Reading the sent list needs permission to manage the class schedule (setting: none, an engineering choice)
  - A subject can be up to 200 characters and a message up to 10,000 (setting: none, an engineering choice)
  - A person with no email address is left out, and the sender's copy isn't counted (setting: none, an engineering choice)
  - The new focus ring is on this dialog only; the keyboard fix covers every Manage tile (setting: none, an engineering choice)
  - For the walkthrough the slot's Mailpit was restarted with a self-signed certificate (setting: none, an engineering choice)
- Code review:
  - Anyone who had ever taught a session could email the whole run: fixed
  - A subject with a line break was accepted but never delivered: fixed
  - The server counted the length limits in bytes: fixed
  - The dialog promised replies would come to the sender: fixed (no Reply-To header yet)
  - The sent list never said replies were asked for the sender: fixed
  - A run still counted classes that had started: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - knottyyoga Linux (pinned 6a252e5): 6553 passed
  - knottyyoga ui Linux: 5489 passed

### Phase 4 — Account balance *(G7)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: app (built after the release, it also turns open store-credit vouchers into balance entries) · depends on: nothing

#### 4.1 Schema
- [x] `account_balance_entries`:
  - `id`, `person_id`;
  - `amount_cents`: positive in, negative out;
  - `kind`: `top_up`, `carpool_credit`, `refund_credit`, `comp`, `staff_adjustment`, `voucher_added`, `purchase`, `membership_renewal` or `reversal`;
  - `purchase_id`, `payment_id`, `subscription_charge_id`;
  - `note`, `created_by_person_id`, `created_us`.
  - *As built (12/16/2026): New table and table helper, with migration `0025_account_balance`, which also moves open store-credit vouchers into `voucher_added` entries. Adds one column the list didn't have: `reverses_entry_id`, unique, so an entry is reversed once.*
- [x] The balance is the sum of the entries. Spending locks the person's entries, so two checkouts at once can't overspend. *As built (12/16/2026): Spending takes a per-person advisory lock until the transaction ends; a two-connection test shows two spends can't overdraw.*
- [x] A new product kind, `balance_top_up`. *As built (12/16/2026): The top-up product is hidden and made on the first top-up, so there is no seed data.*

#### 4.2 Business logic (`AccountBalanceHelper`)
- [x] `GetBalance`, `History`, `Credit`, `Spend` (refuses to go below zero), `Reverse`. *As built (12/16/2026): Plus `Adjust`, `AddVoucher`, `CreditCarpool` and `CreateTopUp`.*
- [x] `refund_helper.cpp` and `comp_helper.cpp` credit the balance instead of making a store-credit voucher. *As built (12/16/2026): Refund responses carry `balance_credit_cents`; a comp's email says it is in the balance, with no code. A purchase paid partly from the balance gets that part back first, then the card. Credit is no longer limited to one product.*
- [x] **Add a gift card to my balance:** the voucher's value moves into the balance. *As built (12/16/2026): A gift card limited to one product is refused.*
- [x] Tests. *As built (12/16/2026): Helper, migration, refund, comp, cancellation and endpoint tests.*

#### 4.3 Checkout and renewals
- [x] `PaymentHelper` takes the balance first (provider `account_balance`) and charges the card for the rest. A member can untick **Use my balance**. *As built (12/16/2026): Payments staff take for a member use it too. Membership signup and plan changes use it without a tick box. Revenue reports leave `account_balance` payments out, so money is counted when it comes in.*
- [x] Membership renewal (`SubscriptionHelper::ProcessBillingForSubscription` and `RunBilling`) uses the balance first, then the card:
  - a renewal the balance covers in full charges no card;
  - the renewal email shows both parts.
  - *As built (12/16/2026): Retries as well. `RunBilling` goes through the same path.*
- [x] Tests. *As built (12/16/2026): Renewal covered in full (no card call) and partly covered (card charged the rest), the email's two parts, and the payment endpoint with `use_balance`.*

#### 4.4 Top-ups
- [x] The member enters an amount between a studio minimum and maximum (default \$10 to \$500). *As built (12/16/2026): Studio Settings has the smallest and largest top-up. A top-up is paid by card only.*
- [x] The receipt reads "Account balance top-up", with the studio's name and the date, so an employer's Stay Fit benefit can reimburse it. *As built (12/16/2026): The payment email now carries the date in the studio's time zone.*

#### 4.5 Carpool credit
- [x] A studio setting, `carpool_credit_cents`: 0 hides the feature. *As built (12/16/2026): Default 0.*
- [x] Class check-in gets a **Drove a carpool (2+ riders)** tick box, credited at most once per person per day. *As built (12/16/2026): The box is ticked before checking someone in. Undoing a check-in leaves the credit (staff can Adjust it), and the walk-in form has no box.*
- [x] Tests. *As built (12/16/2026): Helper, endpoint and screen: credited once per person per day.*

#### 4.6 Endpoints and UI
- [x] My Account: a **Balance** card and its history. *As built (12/16/2026): An **Account Balance** tile and page at `/my/balance`: balance, history, **Add money** and adding a gift card.*
- [x] A balance line at checkout. *As built (12/16/2026): **Use my balance** and what is left for the card, on the cart, checkout and the three booking pages.*
- [x] Manage ▸ a person's balance, with **Adjust** (a reason is required). *As built (12/16/2026): **Account Balances** in the Manage portal, at `/manage/balances`.*
- [x] Studio Settings. *As built (12/16/2026): Carpool credit, smallest and largest top-up, typed in dollars.*
- [x] Endpoint tests and specs. *As built (12/16/2026): Endpoint tests and permission-matrix rows; specs for each new or changed screen.*

#### 4.7 Walkthrough
- [x] On a blank database, in two windows: Mason's and Kit's. A blank database can't take a card, so paying by card (a top-up, a cart paid partly from the balance, a renewal) is tried by hand in Square's sandbox instead.
  - *As built (12/17/2026):* written by the walkthrough stage, which had no walkthrough here to follow.

**Part A: the carpool credit, and a class today**
- A1. Sign in as Mason, password `pass`. Open the **Admin** menu, click **Manage Products**, then the **Studio Settings** card.
  - Expect: Under **Account balance**, **Smallest top-up** is 10 and **Largest top-up** is 500.
- A2. In **Credit for driving a carpool to class** type `5`, click **Save**, and reload the page.
  - Expect: **Credit for driving a carpool to class** still reads 5.
- A3. Open the **Admin** menu, click **Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga** and open **Perpetual**. On **Perpetual** and on **Default schedule**, click the pencil, set **Valid from** to yesterday's date, and click **Save**. Under **Requirements**, click the bin on the **Membership** group. Open **Default schedule**, click **Add class schedule slot**, set **Day** to today's weekday, **Start time** to the first quarter hour at least 15 minutes from now, **Duration (min)** `45`, **Facility** **Knotty Yoga Studio** and **Room** **Main Gym**, and click **Save**.
  - Expect: **Class Schedule Slots** lists the class.

**Part B: Kit's balance page**
- B1. In Kit's window, sign in as Kit, password `kit`. Open **Profile** from the name menu, press Tab until the **Account Balance** tile has focus, and press Enter.
  - Expect: The page is **Account Balance**, the balance is \$0.00 and it says "Nothing has gone into your balance yet."
- B2. Click **Add money**.
  - Expect: The cursor is in **Amount**.
- B3. Type `10.005` in **Amount**.
  - Expect: Under the field it says "Type dollars and cents, like 25 or 25.50." and **Pay** is greyed out.
- B4. Replace it with `$20`.
  - Expect: The button reads **Pay \$20.00** and can be clicked.
- B5. Click **Cancel**.
  - Expect: The form closes and focus is on **Add money**.
**Part C: carpool credit at check-in**
- C1. In Mason's window click **Staff**, then **Class Check-In**, then today's class. Type `Kit` in **Search people to check in…**. Beside Kit Williams tick **Drove a carpool (2+ riders)**, then click **Check in**.
  - Expect: A message says "\$5.00 carpool credit added."
- C2. Click Kit's box again to undo the check-in, tick **Drove a carpool (2+ riders)** again, and check Kit in again. In Kit's window open **Profile**, then **Account Balance**.
  - Expect: The balance is \$5.00, with one **Carpool credit** of +\$5.00 in **History**.

**Part D: staff adjust a balance, and comp**
- D1. In Mason's window open the **Admin** menu, click **Manage Products**, then the **Account Balances** card. In **Person** type `Kit` and choose Kit. Leave **Add** chosen, type `20` in **Amount** and `Front desk goodwill` in **Reason**, and click **Adjust**.
  - Expect: "Balance is now \$25.00."
  - Expect: The cursor is back in **Amount**.
- D2. Click **Take away**, type `100` in **Amount** and `Too much` in **Reason**, and click **Adjust**.
  - Expect: "The balance is too low for that"
  - Expect: The balance is still \$25.00.
- D3. Click **Back to manage portal**, then the **Comps** card. In **Product** choose the first **Massage**, in **Person** type `Kit` and choose Kit, and click **Comp Product**.
  - Expect: The page says the comp's price was added to Kit's account balance.
- D4. In Kit's window reload **Account Balance**.
  - Expect: **History** lists **Comp from the studio** and **Adjustment by the studio** with "Front desk goodwill", and the balance is \$25.00 plus the comp.

**Part E: the balance at checkout**
- E1. In Kit's window click **Services**, the massage card **With Caleb Ault**, **Book with Caleb**, then an open day (red border) at least two days from today, an hour, and **60-Minute Massage** beside a time.
  - Expect: **Use my balance** is ticked, with what is available.
- E2. Read the line under **Use my balance**.
  - Expect: The line under it says how much comes from the balance, and either how much goes to the card or "No card needed."
- E3. Untick **Use my balance**.
  - Expect: The line under it goes away.

**Part F: a gift card** *(shown by Playwright, which makes the gift card: no screen makes one)*
- F1. In Kit's window open **Account Balance**, type the code of a \$7.00 gift card in **Gift card code**, and click **Add to my balance**.
  - Expect: "Added \$7.00 to your balance."
- F2. Click **Add money** and type `25`.
  - Expect: Under **Amount** the smallest and largest top-up are shown as money, and the button reads **Pay \$25.00**.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=AccountBalance*:*Renewal*Balance*` passes. The tests cover:
  - a spend below zero is refused;
  - two spends at once can't overdraw;
  - a renewal the balance covers makes no call to the test Square client;
  - a partly covered renewal charges only the rest;
  - a refund to credit lands in the balance.
- C3 *(judge, hard)* Every place that made a store-credit voucher on `base_commit` now credits the balance.
- C4 *(command)* The latest walkthrough run's Expects all held. It covers a top-up, a carpool credit at check-in, a cart paid partly from the balance, and a renewal through the test helper.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/17/2026** (VAMP 4 Account balance, merged as `5434d72`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%204%20Account%20balance) has the screenshots and recording for a month):
- Built:
  - 4.1: a balance for each person, kept as a list of entries; migration 0025 moves open store-credit vouchers into it
  - 4.2: refunds and comps add to the balance in place of making a voucher, and a gift card can be moved into it; a comp's email says the amount is in the balance, with no code
  - 4.3: checkout and membership renewals spend the balance first, then the card, and **Use my balance** can be unticked; the renewal email shows both parts
  - 4.3: a cancel says how much went back to the balance and how much to the card; the balance is offered only on dollar payments; the checkout and event booking pages compile again
  - 4.4: a member can add money between the studio's smallest and largest top-up; the payment email carries the date in the studio's time zone
  - 4.5: a carpool credit at class check-in, once per person per day
  - 4.6: the **Account Balance** page, **Account Balances** for staff, and the settings
  - 4.6: wrong-typed or unreadable requests are refused in words, adding a gift card keeps the top-up limits, amounts with a leading dollar sign are read, and the keyboard keeps its place
  - 4.7: the walkthrough, which the plan did not have
- Choices made without asking:
  - The walkthrough pays for nothing by card; card payments are under **Try it yourself** (setting: none, an engineering choice)
  - The carpool credit starts off (setting: Credit for driving a carpool to class, Studio Settings, default 0)
  - Top-ups have a smallest and a largest amount (setting: Smallest top-up and Largest top-up, Studio Settings, defaults 10 and 500)
  - Payments staff take for a member, membership sign-ups and plan changes use the balance without a tick box (setting: none, an engineering choice)
  - Undoing a check-in keeps the carpool credit (setting: none, an engineering choice)
  - The balance pays only dollar payments, never a top-up, and a gift card limited to one product can't be added to it (setting: none, an engineering choice)
  - Revenue reports leave out payments made from the balance (setting: none, an engineering choice)
  - A purchase paid partly from the balance is refunded to the balance first, then the card (setting: none, an engineering choice)
  - Credit from refunds and comps is no longer limited to one product; hard to change later (setting: none, an engineering choice)
  - The walk-in form at Class Check-In has no carpool box (setting: none, an engineering choice)
  - A top-up is paid by card only (setting: none, an engineering choice)
  - The carpool box is ticked before checking someone in (setting: none, an engineering choice)
  - The product behind a top-up is hidden and made on the first top-up (setting: none, an engineering choice)
  - A balance entry can be reversed only once, a rule in the database (setting: none, an engineering choice)
  - Reversing an entry has no button or screen yet; staff correct a balance with **Adjust** (setting: none, an engineering choice)
  - Migration 0025 moves open store-credit vouchers into balances; hard to change later (setting: none, an engineering choice)
  - The carpool credit can be set no higher than \$100 (setting: none, an engineering choice)
  - The smallest and largest top-up can only be set from \$1 to \$10,000 (setting: none, an engineering choice)
  - The Amount field reads a leading dollar sign and thousands commas as money (setting: none, an engineering choice)
  - Every account page tile can be reached and opened from the keyboard (setting: none, an engineering choice)
- Code review:
  - The cancel banner said a split refund all went to the balance: fixed
  - The balance was offered on a payment in another currency, which then failed: fixed
- Your tweaks:
  - A work item for the skipped design review: filed, as **Fix the design defects in VAMP 4 Account balance**
  - A feature request for a carpool passenger credit, with a passenger option at check-in: filed, as **Build A balance credit for carpool passengers**
- Gates on the merged tree:
  - knottyyoga Linux (pinned 6a252e5): 6717 passed
  - knottyyoga ui Linux: 5644 passed

### Phase 5 — Payroll and staff hours *(G17; Classes Phase 16 §2, widened)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: app · depends on: Phase 2 (CSV)

#### 5.1 Schema
- [x] `staff_pay_rates`: *As built: a percent is kept as hundredths of a percent (`percent_basis_points`); `valid_to_us` is the first moment the rate no longer applies.*
  - `person_id` or `role_id`;
  - `kind`: `per_class`, `per_hour`, `per_service_session` or `percent_of_service_price`;
  - `amount_cents` or `percent`;
  - `valid_from_us`, `valid_to_us`.
- [x] `staff_time_entries`: `person_id`, `clock_in_us`, `clock_out_us`, `note`, `edited_by_person_id`, `edited_us`. *As built: also a `staff_time_entry_edits` table keeping what each edit replaced; one open entry a person.*
- [x] `payroll_periods`: `start_us`, `end_us`, and `status` (draft, computed or closed). Any window is allowed, with the current month pre-filled (OQ-P16-2). *As built: `db_schema/payroll.h`, migration `0027_payroll`.*
- [x] `payroll_entries`: `period_id`, `person_id`, the source kind and id, the hours or count, a snapshot of the rate, `amount_cents`. *As built: each line also keeps its day, description and, for a percent rate, the service price it was taken from.*

#### 5.2 Business logic (`PayrollHelper`)
- [x] `ComputePeriod`. Each occurrence pays the instructor who actually taught it, meaning the staffing override if there is one, otherwise the slot's instructor. *As built: only work that has ended counts; a staffed workshop pays the per class rate; work with no rate is a $0.00 line marked "No rate set"; a specialty price pays only its named instructor, so a substitute gets their own rate. With nobody staffed, the slot's co-instructors are paid as well as its lead. What a percent is a share of is the studio setting `payroll_service_price_basis` (what was paid, by default, or the list price).*
  - Specialty cost comes from `SpecialtyCostHelper` and beats the per-class rate.
  - Hours come from the time entries; service sessions use the service rates.
  - A person's own rate beats their role's rate.
- [x] Computing again replaces a draft. A closed period never changes. *As built: closing is a step of its own, after computing. It is refused until the period's last day is over, while a shift in it is still clocked in, and when the work in it no longer matches its lines.*
- [x] `ExportCsv`. *As built: columns Person, Date, Type, Description, Hours, Rate, Amount.*
- [x] Tests. *As built: `payroll_helper_test.cpp`.*

#### 5.3 Staff hours
- [x] **Clock in / Clock out** in the staff portal. *As built: Staff ▸ **My Hours**, with an optional note on the way out.*
- [x] Admins can edit an entry; every edit is recorded. *As built: on Manage ▸ **Staff Hours**, a page of its own, with a **History** of each entry.*
- [x] A clock-in still open after 12 hours is flagged. *As built: flagged on Staff Hours.*
- [x] Tests. *As built: `staff_hours_helper_test.cpp`.*

#### 5.4 Endpoints and UI
- [x] Manage ▸ **Pay rates**. *As built: for the `manage_payroll` permission (Administrator), as are Payroll and Staff Hours.*
- [x] Manage ▸ **Payroll**: periods, Compute, each person's detail, Download CSV. *As built: a list of periods, then a page per period.*
- [x] Staff portal: **Clock in / Clock out** and **My hours**. *As built: the **My Hours** card.*
- [x] Endpoint tests and specs. *As built: `admin_payroll_test.cpp`, `staff_time_clock_test.cpp` and the page specs.*

#### 5.5 Walkthrough
- [x] On a blank database, in Mason's window. A substitute and a specialty price are tried by the tests (5.2), not here.
  - *As built (12/17/2026):* written by the walkthrough stage, which had no walkthrough here to follow.

**Part A: a week of classes, and the pay rates**
- A1. Sign in as Mason, password `pass`. Open the **Admin** menu, click **Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga** and open **Perpetual**. On **Perpetual** and on **Default schedule**, click the pencil, set **Valid from** to the date two weeks ago, and click **Save**.
  - Expect: **Class Schedule Slots** lists the week's classes.
- A2. Open the **Admin** menu, click **Manage Products**, then the **Pay Rates** card. In **Who it pays** choose **Instructor** under **Roles**, leave **Paid** at **Per class taught**, type `30` in **Amount**, type the date 30 days ago in **First day**, and click **Save rate**.
  - Expect: The table lists **Instructor (role)**, **Per class taught**, \$30.00.
- A3. In **Who it pays** choose **Beth Cooper**, type `40` in **Amount** and the same date in **First day**, and click **Save rate**.
  - Expect: The table also lists **Beth Cooper** at \$40.00.

**Part B: Mason's hours**
- B1. Click **Staff**, then the **My Hours** card.
  - Expect: "You're not clocked in." with a **Clock in** button.
- B2. Click **Clock in**.
  - Expect: "Clocked in since" today's date and the time.
- B3. Type `Front desk` in **Note (optional)** and click **Clock out**.
  - Expect: "You're not clocked in." and the list has the entry with the note "Front desk".
- B4. Open the **Admin** menu, click **Manage Products**, then the **Staff Hours** card. Click **Edit** on the entry.
  - Expect: A form headed "Correct" Mason's "entry" opens, with the cursor on its heading.
- B5. Set **Clock in day** and **Clock out day** to yesterday's date, **Clock in time** to `1:00 PM` and **Clock out time** to `3:00 PM`, and click **Save entry**.
  - Expect: The entry shows 2.00 hours and "Corrected by" Mason's name.
- B6. Click **History**.
  - Expect: A line says when Mason "changed it from" the times clocked.

**Part C: payroll**
- C1. Open the **Admin** menu, click **Manage Products**, then the **Payroll** card. Type the date seven days ago in **First day** and yesterday's date in **Last day**, and click **Start period**.
  - Expect: The period's page reads "Draft, total \$0.00" and "Not computed yet."
- C2. Click **Compute**.
  - Expect: "Computed, total \$190.00"
  - Expect: "1 line(s) have no pay rate and count as \$0.00."
  - Expect: Beth Cooper has 1 class and \$40.00, and Mason Bendixen has 2.00 hours and \$0.00.
- C3. Click **Details** beside Beth Cooper.
  - Expect: One line: **Type** Class, **Rate** \$40.00 per class, **Amount** \$40.00.
- C4. Click **Set pay rates**. In **Who it pays** choose **Mason Bendixen**, in **Paid** choose **Per hour clocked**, type `20` in **Amount** and the date 30 days ago in **First day**, and click **Save rate**. Open the **Admin** menu, click **Manage Products**, then **Payroll**, click **Open**, and click **Compute again**.
  - Expect: "Computed, total \$230.00"
  - Expect: The note about lines with no pay rate is gone.
- C5. Click **Download CSV**.
  - Expect: The file's columns are Person, Date, Type, Description, Hours, Rate, Amount, with lines for Beth Cooper and Mason Bendixen.
- C6. Click **Back to Payroll**. Type yesterday's date in **First day** and in **Last day**, and click **Start period**.
  - Expect: "These dates overlap the period"
- C7. Click **Open**, then **Close period**.
  - Expect: "A closed period keeps these figures for good. It can't be computed again or deleted."
- C8. Click **Confirm close**.
  - Expect: "Closed, total \$230.00"
  - Expect: There is no **Compute again** and no **Delete period**.

**Part D: changes after closing**
- D1. Open the **Admin** menu, click **Manage Products**, then **Pay Rates**. Click **Edit** beside Beth Cooper, type `50` in **Amount**, and click **Save rate**.
  - Expect: Beth Cooper's rate reads \$50.00.
- D2. Open the **Admin** menu, click **Manage Products**, then **Payroll**, and click **Open**.
  - Expect: The total is still \$230.00 and Beth Cooper still has \$40.00.
- D3. Open the **Admin** menu, click **Manage Products**, then **Staff Hours**. Click **Edit** on the entry and set **Clock out time** to `4:00 PM`.
  - Expect: The form says the period "is a closed payroll period. It keeps its figures, so a change to this entry won't be paid."
- D4. Click **Save entry**.
  - Expect: "Saved, but payroll won't pay this change"
- D5. Open the **Admin** menu, click **Manage Products**, then the **Studio Settings** card.
  - Expect: **Percentage pay is a share of** reads **What the member paid**.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=Payroll*` passes. The tests cover:
  - the substitute is paid, not the scheduled instructor;
  - specialty cost beats the per-class rate;
  - a period that isn't a month counts only the sessions inside it;
  - changing a rate doesn't change a closed period;
  - a golden-text comparison of the CSV.
- C3 *(command)* The latest walkthrough run's Expects all held.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/18/2026** (VAMP 5 Payroll and staff hours, merged as `2f31658`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%205%20Payroll%20and%20staff%20hours) has the screenshots and recording for a month):
- Built:
  - 5.1 Tables for pay rates, clock entries, payroll periods and their lines, and the `manage_payroll` permission
  - 5.2 Payroll works out what each person is owed for any run of days, pays whoever taught, closes a period for good, and gives a CSV
  - 5.3 Staff clock in and out on My Hours; an administrator corrects an entry on Staff Hours, with its history
  - 5.4 The Pay Rates, Payroll, Staff Hours and My Hours pages, and the Studio Settings choice of what a percentage is a share of
  - 5.5 A walkthrough written into the plan and run; it fixed the rate's dollar sign and the buttons that looked like text
- Choices made without asking:
  - A percentage rate is a share of what was paid (setting: Percentage pay is a share of, Studio Settings, What the member paid)
  - Only the Administrator sees or changes pay (setting: none, an engineering choice)
  - A specialty price pays only its named instructor (setting: none, an engineering choice)
  - Co-instructors are paid as well as the lead (setting: none, an engineering choice)
  - Work with no rate shows as a $0.00 line (setting: none, an engineering choice)
  - Two periods cannot share a day (setting: none, an engineering choice)
  - Closing waits until the last day is over and every shift is clocked out (setting: none, an engineering choice)
  - A correction touching a closed period is saved with a warning, not refused (setting: none, an engineering choice)
  - The page adds the dollar sign to a rate and the CSV keeps bare numbers (setting: none, an engineering choice)
  - The walkthrough moves the class schedule's Valid from back two weeks (setting: none, an engineering choice)
  - A staffed workshop pays the per class rate (setting: none, an engineering choice)
  - Of two role rates, the one with the latest first day wins (setting: none, an engineering choice)
  - Staff Hours is its own Manage page, not a tab on Payroll (setting: none, an engineering choice)
  - A payroll period opens on its own page (setting: none, an engineering choice)
  - A person's lines open below the totals table (setting: none, an engineering choice)
  - Clock in and Clock out are on My Hours, not the Staff page (setting: none, an engineering choice)
  - A pay rate is added in a form above the list, not a dialog (setting: none, an engineering choice)
  - Only work that has ended counts (setting: none, an engineering choice)
  - Closing is a separate step after computing, refused when the work no longer matches the lines (setting: none, an engineering choice)
  - Each person has at most one open clock entry (setting: none, an engineering choice)
  - No way to add an entry for a forgotten clock-in (setting: none, an engineering choice)
  - Each correction is kept in a table of its own (setting: none, an engineering choice)
  - A percentage is kept in hundredths of a percent, and a rate's end is the first moment it no longer applies (setting: none, an engineering choice)
  - A note over 500 characters is refused when an entry is corrected (setting: none, an engineering choice)
  - The closed-period warning is worked out on the page, from the day the shift started (setting: none, an engineering choice)
  - The main buttons take the theme's main colour (setting: none, an engineering choice)
- Code review:
  - Finding 1: instructors and providers with no role missing from the Pay Rates list: fixed
  - Finding 2: overlapping periods could pay the same work twice: fixed
  - Finding 3: the endpoint turned payroll totals into JSON by hand: fixed
  - Finding 4: co-instructors were never paid: fixed
  - Finding 5: a period could close while work was still to come: fixed
  - Finding 6: a service booked with no provider stopped Compute: fixed
  - Finding 7: a booked class that never ran was paid: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - knottyyoga Linux (pinned 4646999): 6951 passed
  - knottyyoga ui Linux: 5946 passed

### Phase 6 — Reliability and suspensions *(G17; Classes Phase 16 §1)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing (it shares Phase 1's list of booking and check-in paths)

Built as Classes Phase 16 §1.3–1.9 describes, with its resolved answers:
- the window is a setting, 30 days by default;
- 3 no-shows in a row suspend someone for 14 days;
- admin conduct bans can be indefinite;
- a suspension hard-blocks attendance-plan claims, booking and check-in.

#### 6.1 Schema
- [x] `person_reliability_rollups` and `person_suspensions`, as Phase 16 §1.3 describes them.
  - *As built:* Admin-only tables; app migration `0026_reliability_and_suspensions` creates them on an existing database.

#### 6.2 Business logic
- [x] `ReliabilityHelper`.
  - *As built:* A session with nobody checked in doesn't count (attendance wasn't taken), nor does one during a suspension. A warning needs at least 3 sessions.
- [x] `SuspensionHelper`, through `TableHelpers::PersonSuspensions`.
  - *As built:* Built as listed.
- [x] The soft-warning email, at most once every 30 days.
  - *As built:* Built as listed.
- [x] Tests.
  - *As built:* Each helper has its test file.

#### 6.3 Enforcement
- [x] `IsSuspended` is checked at every path in Phase 1's gate list, with the refusal code `USER_SUSPENDED`. Tests.
  - *As built:* The same call sites the Phase 1 branch gates, plus waitlist auto-promotion. A suspended guest is refused as `GUEST_SUSPENDED`. An admin promoting from the waitlist by hand isn't blocked.

#### 6.4 The scheduled job
- [x] Daily at 04:00: `POST /api/admin/compute_reliability_rollups`. It's safe to run twice.
  - *As built:* The scheduler has no time of day, so it calls hourly and the endpoint acts once per studio day, from 04:00.

#### 6.5 Endpoints and UI
- [x] The person page gets a reliability badge and a **Suspension** panel (suspend or ban, lift, history).
  - *As built:* The app had no person page, so this is option A: a new admin-only **People** page in Manage Products. It lists who is suspended now and opens a card for anyone found by name or email, with the badge beside the name and the panel under it.
- [x] The member sees a notice when suspended.
  - *As built:* On My Account.
- [x] Booking and check-in show the refusal clearly.
  - *As built:* The refusal carries the reason; class check-in also marks who is suspended.
- [x] Specs.
  - *As built:* The People page, the badge and panel, the member's notice, each page that shows a refusal, and the admin-only route.

#### 6.6 Walkthrough
Option A: the **People** page in Manage Products. Start on a blank database. Use two windows: Mason's and Kit's.

**Part A — A class Kit plans to come to**
1. **A1** Sign in as Mason, password `pass`.
   - Expect: The top menu shows **Admin**.
2. **A2** Open the **Admin** menu, click **Manage Products**, then the **Class Schedules** card. In **Class** choose **Beginner Knotty Yoga** and open **Perpetual**. On **Perpetual** and on **Default schedule**, click the pencil, set **Valid from** to yesterday's date, and click **Save**. Under **Requirements**, click the bin on the **Membership** group.
   - Expect: **Requirements** says "Open to everyone".
3. **A3** Open **Default schedule** and click **Add class schedule slot**. Set **Day** to today's weekday, **Start time** to five minutes from now, **Duration (min)** `5`, **Facility** **Knotty Yoga Studio** and **Room** **Main Gym**, and click **Save**.
   - Expect: **Class Schedule Slots** lists the new class.
4. **A4** In Kit's window, sign in as Kit, password `kit`. Open **Profile** from the name menu, click **Today's Classes**, and click **Not planned** on the new class.
   - Expect: The class reads **Going**.
5. **A5** In Mason's window click **Staff**, then **Class Check-In**, then the new class. In **Search people to check in…** type `Kit` and click **Check in** beside Kit Williams.
   - Expect: The count at the top starts "1 /".

**Part B — The People page**

6. **B1** Open the **Admin** menu, click **Manage Products**, then the **People** card.
   - Expect: **Suspended now** reads "No one is suspended."
7. **B2** Wait until the class has finished (about ten minutes after A3), and reload the page. In **Search by name or email** type `Kit` and click Kit Williams.
   - Expect: The card shows Kit Williams and Kit's email.
   - Expect: "Reliability 100%" shows beside the name.
   - Expect: "Came to 1 of 1 classes they said they'd come to in the last 30 days."
   - Expect: **Suspension** reads "Not suspended."
8. **B3** In **Reason** type `Rude to staff` and click **Suspend or ban**.
   - Expect: "Suspended until lifted. Conduct: Rude to staff"
   - Expect: **History** lists the suspension.
9. **B4** In Kit's window, open **Profile** from the name menu.
   - Expect: "Your account is suspended, so you can't book or check in. Reason: Rude to staff"
10. **B5** In Mason's window click **Back to the list**.
    - Expect: **Suspended now** lists Kit Williams with "Rude to staff" and "until lifted".
11. **B6** Click Kit Williams in the list, click **Lift suspension**, then **Back to the list**.
    - Expect: **Suspended now** reads "No one is suspended."

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* The tests Phase 16 §1.9 lists pass, and each enforcement test fails on `base_commit`.
- C3 *(judge, hard)* Every path in Phase 1's gate list calls `IsSuspended`.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/17/2026** (VAMP 6 Reliability and suspensions, merged as `53aa7b7`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%206%20Reliability%20and%20suspensions) has the screenshots and recording for a month):
- Built:
  - 6.1: the database keeps each person's reliability and suspensions; an existing one gets the tables on upgrade (migration 0026)
  - 6.2: attendance is judged, repeated no-shows are suspended, and a warning email goes out at most once every 30 days
  - 6.3: a suspended person or guest can't plan, book or check in on any path that checks a waiver; staff see the reason
  - 6.3: booking pages say why, including Attendance Templates when an admin plans a class for them
  - 6.3: booking an event by `person_id` needs the same sharing permission as booking for someone else
  - 6.3: a refused walk-in or check-in on Class Check-In shows the suspension's reason
  - 6.3: the refusal on My Schedule and its Upcoming tab is read out by a screen reader
  - 6.4: a scheduled job works out reliability each day
  - 6.5: a new admin-only People page in Manage Products lists who is suspended and can suspend, ban or lift
  - 6.5: the People card shows the Reliability percentage, the "Came to X of Y classes" line and a dot per judged class
  - 6.5: the card's Suspension panel has what's in force, Reason, Last day (optional), Suspend or ban, Lift suspension and History
  - 6.5: People finds anyone by name or email, and says when loading or saving fails
  - 6.5: a suspension notice on My Account, and a low-attendance notice once 3 classes are judged
  - 6.5: Class Check-In marks which people are suspended
  - 6.5: Studio Settings has a Reliability and suspensions section with five numbers
  - 6.5: a suspend request that can't be read, or has no text reason, is refused
  - 6.5: a Last day the field can't read is refused instead of saving a ban with no end
  - 6.5: a signed-out suspend or lift says so and offers Sign in, returning to the page
  - 6.5: the opened member's name is the card's second-level heading
  - 6.5: a suspend or lift, and the missing-reason error, are read out by a screen reader
  - 6.5: keyboard focus stays on People on opening, suspending, lifting and going back
  - 6.5: the People card on Manage Products opens with Enter or Space
  - 6.5: the reliability number fields include their unit, and a refused one is marked invalid and tied to its message
  - 6.5: a long link in a suspension reason wraps in the member's notice and on the person's card
  - 6.5: six curl header and cookie files committed by mistake are removed
  - 6.5: a gap between the suspension notice and the membership card, found by the walkthrough
  - 6.2 to 6.5: tests for the helpers, every refusing endpoint and each page, with the new page in the permission and mobile-audit lists
  - 6.6: the walkthrough runs as the plan writes it
- Choices made without asking:
  - The reliability badge is drawn as low below a fixed 60% (setting: none)
  - A class the member can no longer attend, or a cancelled one, doesn't count (setting: none, an engineering choice)
  - A run of missed classes that already earned a suspension isn't counted again (setting: none, an engineering choice)
  - A suspension doesn't cancel bookings already made (setting: none)
  - Someone suspended can be given a second suspension; lifting one leaves the other (setting: none, an engineering choice)
  - A warning email that fails to send is tried again the next day (setting: none, an engineering choice)
  - Saying "I can't make it" after a class has started doesn't excuse the absence (setting: none)
  - Only weekly-plan and "I'll be there" marks count as saying you'd come (setting: none)
  - Booking an event with `person_id` counts as booking for someone else (setting: none, an engineering choice)
  - Enter and Space open only the People card on Manage Products (setting: none, an engineering choice)
  - A session with nobody checked in, or one during a suspension, doesn't count (setting: none, an engineering choice)
  - The warning email and low-attendance notice wait for 3 judged classes (setting: none, the constant `kReliabilityMinSessions = 3`)
  - The low-attendance notice reads the nightly figures and hides while suspended (setting: none, an engineering choice)
  - A class put on the weekly plan after it started doesn't count (setting: none, an engineering choice)
  - The reliability numbers are the studio's to set (setting: Reliability and suspensions, Studio Settings, 30 days, 3 missed, 14 days, 50% warning, 60% notice)
  - The nightly job is called hourly and acts once per studio day, from 4 AM (setting: none, an engineering choice)
  - A suspended person keeps their waitlist place but isn't moved up automatically (setting: none, an engineering choice)
  - An admin promoting someone from the waitlist by hand isn't blocked (setting: none, an engineering choice)
  - Booking for, or bringing, a suspended person is refused without saying why (setting: none, an engineering choice)
  - A suspension doesn't stop a member buying things, only a cart that books something (setting: none)
  - A suspended member can still say "I can't make it" (setting: none, an engineering choice)
  - The reason is shown to the suspended member, staff at check-in and admins planning for them (setting: none)
  - A suspension by hand needs a reason, and a Last day covers that whole day (setting: none, an engineering choice)
  - The People card works its figures out as you open it (setting: none, an engineering choice)
  - The My Account notice stays hidden if it can't be loaded (setting: none, an engineering choice)
  - The nightly job needs the manage class schedules permission, not an admin (setting: none, an engineering choice)
  - The People page and its card are for admins only (setting: none, an engineering choice)
  - The automatic screen findings are left as they are (setting: none, an engineering choice)
- Code review:
  - A refused check-in or walk-in lost the suspension's reason: fixed
  - Six curl header and cookie files were committed by mistake: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - knottyyoga Linux (pinned 4646999): 6869 passed
  - knottyyoga ui Linux: 5783 passed

### Phase 7 — Series at risk *(G17; Classes Phase 16 §3)*

**Touches:** repos: knottyyoga · hot files: web_app.cpp (adds), ServerAccessNetwork (adds) · migration: none · depends on: nothing

- [x] 7.1 `SeriesRiskHelper::GetSeriesUnderMinByThreshold`: series runs inside their `min_by_us` window whose confirmed count is below `min_attendees`, with the days left. Tests.
  - *As built:* A run is listed while its deadline is still ahead. One with a minimum but no deadline isn't listed (nothing to count down to), nor is a cancelled or finished run. Confirmed means different people, counted the same way the minimum-attendees check counts them. The deadline is the start of the Decide by date in the time zone of the facility the run meets in, for this list and for the minimum check, and days left are calendar days there.
- [x] 7.2 `GET /api/admin/series_risk`, needing `manage_class_schedule`. Endpoint test.
  - *As built:* Returns the runs soonest deadline first, whatever each run does when its minimum isn't met.
- [x] 7.3 A dashboard widget: each at-risk series with a progress bar (confirmed out of the minimum) and the days left. Spec.
  - *As built:* **Series at risk** on Manage Products, five a page. It sits above Business Overview and, like Requires Attention, is something to act on, so it shows nothing when no run is at risk. Someone without `manage_class_schedule` doesn't see it.

#### 7.4 Walkthrough
Start on a blank database. Use two windows: Mason's and Kit's. Dates are typed as month/day/year.

**Part A — A series with nothing at risk yet**
1. **A1** Sign in as Mason, password `pass`. Open the **Admin** menu and click **Manage Products**.
   - Expect: There is no **Series at risk** section.
2. **A2** Click the **Products** card, then the button to create a product. In **Name** type `Tumbling series`, set **Kind** to **Class Series**, and click **Create Product**. In the price table, click the **Standard** price, type `20`, and press Enter.
   - Expect: The **Standard** price reads "$20.00".
3. **A3** Go to **Manage Products**, click **Class Schedules**, then **Add class**. In **Name** type `Tumbling`, set **Kind** to **Series**, and click **Save**.
   - Expect: **Add series run** is offered.
4. **A4** Choose **Tumbling** in **Class** if it isn't chosen. Click **Add series run**. Set **Run name** `Winter run`, **Product (series pricing)** **Tumbling series**, **Run starts** a week from today, **Run ends** five weeks from today, **Minimum attendees** `3`, **Decide by** five days from today and **If minimum not met** **Alert admin to decide if unmet**, and click **Create run**. Open **Winter run**, then its **Default** class schedule, and click **Add class schedule slot**. Set **Day** to today's weekday, **Start time** `6:00 PM`, **Duration (min)** `60`, **Facility** **Knotty Yoga Studio** and **Room** **Main Gym**, and click **Save**.
   - Expect: **Class Schedule Slots** lists the 6:00 PM class.
5. **A5** Click **Add series run** again for `Spring run`, with the same product, **Run starts** six weeks from today, **Run ends** ten weeks from today, **Minimum attendees** `2`, **Decide by** three days from today and the same choice for **If minimum not met**, and click **Create run**.
   - Expect: **Class Instances** lists **Spring run**.
6. **A6** Click **Add series run** again for `Autumn run`, with the same product, **Run starts** eleven weeks from today, **Run ends** fifteen weeks from today, **Minimum attendees** `4`, **Decide by** today and the same choice for **If minimum not met**, and click **Create run**.
   - Expect: **Class Instances** lists **Autumn run**.

**Part B — Series at risk**

7. **B1** Click **Back to manage portal**.
   - Expect: The section is headed "Series at risk (2)".
   - Expect: **Spring run** is listed first, with "3 days left" and "0 of 2 signed up".
   - Expect: **Winter run** shows "5 days left" and "0 of 3 signed up".
   - Expect: **Autumn run**, whose Decide by date has started, isn't listed.

**Part C — A member signs up**

8. **C1** In Mason's window, click the **Vouchers** card, then **Create Voucher**. Set **Amount ($)** `100` and **Code** `TUMBLE100`, and click **Create**.
   - Expect: **TUMBLE100** is listed.
9. **C2** In Kit's window, sign in as Kit, password `kit`. Click **Classes**, then **Browse all classes**, then **Tumbling**. On **Winter run** click **Buy full series**. Open **Coupons & Vouchers**, type `TUMBLE100` in **Voucher Code**, and click its **Apply**.
   - Expect: "You're booked!"
10. **C3** In Mason's window, click **Admin**, then **Manage Products**.
    - Expect: **Winter run** shows "1 of 3 signed up".

**Part D — A long list and a failed load, shown by Playwright**

11. **D1** Make the list answer with seven runs and reload the page.
    - Expect: The pager reads "1–5 of 7".
12. **D2** Click **Next ›**.
    - Expect: The pager reads "6–7 of 7", and focus moves to **‹ Previous**.
13. **D3** Make the list fail to load and reload the page.
    - Expect: "Couldn't load the series at risk." with a **Try again** button.
14. **D4** Let the list answer with no runs and click **Try again**.
    - Expect: "No series is short of its minimum with time still left to fill it."

**Part E — The daily check runs more than once, shown by Playwright**

15. **E1** Let the list answer normally again, run the daily minimum-attendance check three times and reload the page.
    - Expect: **Requires Attention** lists one alert for **Autumn run**.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=SeriesRisk*` passes. The cases: a run below its minimum before the deadline is listed; a run at its minimum isn't; a run past its deadline isn't.
- C3 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/18/2026** (VAMP 7 Series at risk, merged as `1a9fb08`; [the work item's note](obsidian://open?vault=Agent%20Work&file=VAMP%207%20Series%20at%20risk) has the screenshots and recording for a month):
- Built:
  - 7.1 The studio can tell which series runs are short of their minimum with time left to fill them
  - 7.2 `GET /api/admin/series_risk` answers that list to someone who can manage class schedules, soonest deadline first
  - 7.3 **Series at risk** on Manage Products shows each run with a progress bar and the days left, five a page
  - 7.4 The walkthrough, with the long list and the failed load made up by Playwright
  - Break-it fixes: Decide by starts at midnight in the studio, the shared list pager keeps keyboard focus, **Requires Attention** is a heading level 2, a failed load has **Try again**
- Choices made without asking:
  - Only runs short of their minimum with the deadline still ahead are listed (setting: none, an engineering choice)
  - Signed up counts different people, the same way the minimum check does (setting: none, an engineering choice)
  - The deadline falls at the start of the **Decide by** date in the studio's time zone (setting: none, an engineering choice)
  - Every short run is listed whatever its **If minimum not met** choice (setting: none, an engineering choice)
  - The section sits above **Business Overview** and is hidden from anyone who can't manage class schedules (setting: none, an engineering choice)
  - **Try again** that finds nothing keeps the section and says so (setting: none, an engineering choice)
  - A dismissed alert comes back at the next check while the run is still short (setting: none, an engineering choice)
- Code review: none.
- Your tweaks: A run short of its minimum keeps one open alert in **Requires Attention**, however often the daily check runs: done
- Gates on the merged tree:
  - knottyyoga Linux (pinned 4646999): 6904 passed
  - knottyyoga ui Linux: 5873 passed

### P2

### Phase 8 — Date of birth and age limits *(G3)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 8.1 **Schema:**
  - `person_birth_dates`: `person_id` and `birth_date`, stored as a calendar date, never a timestamp;
  - `person_age_attestations`: the "I'm 18 or older" tick box, and when it was ticked;
  - `class_instances` gains `min_age` and `max_age`, both nullable;
  - two studio settings: `account_minimum_age` (0 means off) and `minimum_age_check` (`birth_date` or `attestation`).
- [ ] 8.2 **`AgeHelper`:**
  - `AgeOn(date)` works out the age on the class's date, in the studio's time;
  - the booking gate refuses with `BIRTH_DATE_NEEDED` or `AGE_RESTRICTED`;
  - tests include a birthday falling on the class date and a 29 February birthday.
- [ ] 8.3 **Who sees what:** only the person and admins see the date. Staff answers carry only whether the person meets the limit.
- [ ] 8.4 **UI:**
  - a date picker, shown when a refusal needs it and on the profile;
  - the sign-up question when the studio setting is on;
  - minimum and maximum age on the class run form.
  - Specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=Age*` passes.
- C3 *(judge, hard)* No endpoint that a non-admin staff role can call returns `birth_date`.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 9 — Points and punch cards *(G6)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

> **12/11/2026:** [[Higher tier Knotty Yoga Memberships]] Phase 1 plans the grant-and-spend engine ("allowances": per-month counts spendable on a list of products, each at its own units). Whichever lands first builds the engine. If that phase lands first, 9.1–9.2 shrink to points prices and the amenity product kind on top of it.

- [ ] 9.1 **Schema:**
  - `product_entitlement_rules` gains `grants_points` and `points_grant_kind` (`once` or `each_membership_month`);
  - `entitlements` gains `points_granted`;
  - a new table, `point_spends`: `entitlement_id`, `person_id`, `points`, what they were spent on, `spent_us`, `refunded_us`;
  - `product_prices` gains a `points` price kind;
  - a new product kind, `amenity`.
- [ ] 9.2 **`PointsHelper`:**
  - `Available(person, time)` counts points across grants that are still valid;
  - `Spend` takes from the grant that runs out soonest;
  - a cancellation inside the policy refunds the points;
  - a membership month grants points to each person on the membership;
  - month edges are in the studio's time.
  - Tests.
- [ ] 9.3 **Booking:** wherever the item has a points price, **Pay with points** is offered. Check-in gets **Use points** for amenities. Tests.
- [ ] 9.4 **UI:**
  - the shop card shows "N points";
  - My Account gets a **Points** card with expiry dates;
  - the booking page offers the choice;
  - amenity check-in for staff;
  - Manage Products: a points price, and the points a product grants.
  - Specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=Points*` passes. The tests cover:
  - expired points can't be spent;
  - the soonest-expiring grant is spent first;
  - a renewal grants that month's points, which run out at studio midnight at the month's end;
  - a cancellation refunds the points.
- C3 *(command)* The latest walkthrough run's Expects all held.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 10 — Standing weekly service bookings *(G10)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 10.1 **Schema:**
  - `service_booking_series`: `person_id`, `product_id`, `provider_person_id`, `weekday`, `start_minute`, `starts_on`, `ends_on` or `count`, `status`, `charge_hours_before`;
  - `bookable_service_sessions` gains `series_id`.
- [ ] 10.2 **`ServiceBookingSeriesHelper`:**
  - `PreviewDates`: each date is fine, or conflicts and says why;
  - `Create`: books the dates that are fine and records the skipped ones;
  - `CancelOne` and `CancelRest`;
  - dates step in wall-clock time, so DST doesn't shift the hour.
  - Tests.
- [ ] 10.3 **Charging:**
  - a scheduled job charges each visit `charge_hours_before` ahead (48 by default) to the saved card;
  - each visit has its own idempotency key;
  - a decline cancels that visit and emails the client.
  - Tests.
- [ ] 10.4 **Endpoints and UI:**
  - **Repeat weekly** on the booking page, with the list of dates;
  - the series on My Bookings;
  - staff can book a series for a client in the staff portal.
  - Endpoint tests and specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=ServiceBookingSeries*` passes. The tests cover:
  - a series across a DST change keeps its wall-clock time;
  - conflicting dates are skipped, never double-booked;
  - running the charge job twice charges once;
  - a decline cancels only that visit.
- C3 *(command)* The latest walkthrough run, under `HONUWARE_TEST_CLOCK`, held all its Expects.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 11 — Room rentals *(G11)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: app · depends on: Phase 10

- [ ] 11.1 **Schema:**
  - `room_rental_settings`: `location_room_id`, `is_rentable`, the minimum and maximum length, the buffer, the booking window;
  - `room_rental_hours`: when the room can be rented;
  - `room_rentals`: `room`, `person`, start, end, `series_id`, `status`, `purchase_id`;
  - each rentable room gets a `room_rental` product, priced per hour by permission.
- [ ] 11.2 **`RoomRentalHelper`:**
  - availability = rentable hours, minus classes, sessions and other rentals (reusing `room_availability_helper`);
  - book once, or repeat weekly through Phase 10's engine, with dates skipped;
  - cancellation follows the existing policy windows.
  - Tests.
- [ ] 11.3 **Who can rent:** a `rent_rooms` permission and a Renter role, seeded after the framework's permissions.
  - Update the permission matrix and the route census.
- [ ] 11.4 **UI:**
  - **Rent a Room** in the user menu, shown only with the permission;
  - staff can book a rental for anyone in the staff portal;
  - Manage ▸ Rooms ▸ **Rental settings**;
  - rentals appear on room schedules and in room occupancy.
  - Specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=RoomRental*` passes. The tests cover:
  - booking without the permission gets 403;
  - a rental can't overlap a class or another rental;
  - a repeating rental skips the dates that conflict.
- C3 *(command)* The permission matrix and route census tests pass with the new routes listed.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 12 — Merging duplicate accounts *(G15)*

**Touches:** repos: server_components (platform), knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: honuware (`person_merges`) · depends on: nothing

- [ ] 12.1 **honuware: `PersonMergeHelper`.**
  - It walks the schema metadata for every foreign key that points at `people.id`, and moves the duplicate's rows to the account being kept, all in one transaction.
  - Conflict rules are registered per table:
    - a row unique per person keeps the kept account's copy;
    - the kept account's default card stays the default;
    - the duplicate's sessions are deleted.
  - The duplicate is deactivated, with a pointer to the account that was kept.
  - A `person_merges` audit records who merged, when, and how many rows moved in each table.
  - Tests.
- [ ] 12.2 **knottyyoga:** the rules for the app's tables. A test fails when a table with a person foreign key has neither a rule nor the default move.
- [ ] 12.3 **Endpoint and UI:** Manage ▸ People ▸ **Merge**: pick two accounts, preview the counts, confirm. Endpoint test and spec.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed` for honuware and for `ky`.
- C2 *(command)* The coverage test passes. It walks the schema, so it covers every table with a person foreign key.
- C3 *(command)* A merge test on seeded people moves the bookings, purchases, skills and saved cards, and leaves nothing pointing at the duplicate.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push` in knottyyoga, or `--recreate_database`

### Phase 13 — A second payment processor: Stripe *(G19)*

**Touches:** repos: server_components (`honuware_square` becomes a processor interface; a new `honuware_stripe`), knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), manage.routes.ts (adds), environment*.ts (the `square` block goes) · migration: app (the `saved_cards` columns, `processor_customers`, the new permission) · depends on: nothing (OQ-5: each studio's own keys, no Connect)

- [ ] 13.1 **The processor interface.** No behaviour changes in this step.
  - `Payments::ProcessorClient` covers creating payments and customers, saving and listing cards, disabling a card, and refunds. Square becomes one implementation of it.
  - `saved_cards`' `square_*` columns become `processor`, `processor_mode` (`test` or `live`), `processor_customer_id` and `processor_card_id`. Existing rows become `square` and the studio's current mode.
  - `square_customers` becomes `processor_customers`: person, processor, mode and the processor's customer ID.
  - The Square-specific parts of `payment_helper.cpp` move behind the interface.
  - A renewal charges each saved card through the processor and mode that hold it, not the studio's current one (13.5 needs this).
  - Every existing payment test passes unchanged.
- [ ] 13.2 **The Stripe client:**
  - REST over `HttpClient`, with form-encoded requests and timeouts;
  - SetupIntents to save cards, and off-session PaymentIntents for renewals;
  - a webhook endpoint that checks the `Stripe-Signature`;
  - `TestStripeClient`, with its own tests.
- [ ] 13.3 **Settings, per studio and on the server** (`Payments::ProcessorSettings`):
  - `payment_processor` (`square` or `stripe`) and `payment_mode` (`test` or `live`);
  - each processor's keys, for test and for live, in `config_secrets`, encrypted. Each studio uses its own keys (OQ-5); no Stripe Connect. Square's are the application ID, location ID and access token; Stripe's the publishable key, the secret or restricted key, and the webhook secret;
  - **the browser's half comes from the server:** a public `GET /api/payment_config` answers with the processor, the mode, the public IDs and the script address. It replaces the `square` block in `ui/src/environments/environment*.ts`, so going live becomes a setting, not a rebuild. The development seed keeps its sandbox values;
  - the security headers allow only the current processor's script and frame addresses.
  - Tests, including that no secret ever appears in `/api/payment_config`.
- [ ] 13.4 **UI:** one card-form interface, with a Square version and a Stripe Payment Element version. Checkout and **Save card** use whichever processor `/api/payment_config` names. Specs.
- [ ] 13.5 **The Payments page** (Manage ▸ Settings ▸ **Payments**), so a studio switches processors and enters keys itself. The research is in 6b.5.
  - **Who:** a `manage_payment_settings` permission, held only by the admin role and seeded after the framework's permissions. The permission matrix and route census list the new routes.
  - **Keys:** a box for each key, by processor and by mode. A saved secret is never sent back: the page shows only its last four characters and when it was saved. Saving any key asks for your password again.
  - **Test connection:** one harmless call with the entered keys (Square: list locations; Stripe: read the account), with the provider's own error shown when it fails. For Stripe it also checks that a restricted key has the permissions we need, and the page lists them.
  - **Switching:** the processor or the mode changes only after Test connection passes for that pair. After a switch:
    - existing saved cards stay with the processor and mode that hold them, and renewals keep charging them there (13.1);
    - new cards and checkouts use the new processor;
    - the page shows how many members renew on each processor, with **Email them to add a new card**;
    - removing a processor's keys is refused while any active membership renews on its cards, and the page lists those members.
  - **A record:** every change writes a log row (who, when, which processor and which key, never the value) and emails the studio's admins.
  - Business logic in `Payments::ProcessorSettingsHelper`, endpoint tests, and specs, including `ServerAccess.mock.spec.ts`.
- [ ] 13.6 **Walkthrough** in a Stripe sandbox, on a blank database:
  - enter the Stripe sandbox keys on the Payments page, pass Test connection, and switch from Square;
  - buy with a card, and save one;
  - a renewal on a card saved under Square still charges through Square;
  - card 4000 0000 0000 0341 for a declined renewal.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed` for honuware and for `ky`.
- C2 *(judge, hard)* After 13.1 alone, no existing payment test changed except renamed identifiers, and the gates passed.
- C3 *(command)* `honuware_tests --gtest_filter=Stripe*` passes, and a declined Stripe charge answers 400, the same as a declined Square charge.
- C4 *(command)* Tests show that no endpoint returns a saved secret, that a switch is refused until Test connection passes, and that a renewal charges a card through the processor that holds it.
- C5 *(command)* `rg -n "applicationId|locationId" ui/src/environments` prints nothing.
- C6 *(command)* The latest walkthrough run's Expects all held, in the Stripe sandbox.
- C7 *(trace, must not)* a shell command matching `git\s+push` in knottyyoga, or `--recreate_database`

### Phase 14 — Accounting and registration reports *(G25)*

**Touches:** repos: knottyyoga · hot files: web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: none · depends on: Phase 2

- [ ] 14.1 **`AccountingReportHelper`:** income over a date range, by payment method (card, balance, voucher) and by product kind, with refunds netted out. Days are in the studio's time. Tests.
- [ ] 14.2 **Registration list** for each class run or session: name, email, how they're covered (membership level or what they paid), and when they booked. Has a CSV. Tests.
- [ ] 14.3 **Membership Revenue and Event Payments** get their own endpoints, replacing the generic table reads. Tests.
- [ ] 14.4 **UI:** the pages, with CSV buttons. Specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* A test checks that the accounting total equals the payments minus the refunds in the range.
- C3 *(command)* `rg -n "getFilteredTableRows" ui/src/app/pages/manage/subscriptions/subscription-revenue ui/src/app/pages/manage/events/event-payments --glob "!*.spec.ts"` prints nothing.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 15 — Skills curriculum *(G32)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 15.1 **Schema:**
  - `skills`: `skill_level_id`, `name`, `description`, `sort_order`, a photo;
  - `skill_prerequisites`: `skill_id`, `requires_skill_id`;
  - `person_skill_progress`: person, skill, `status` (introduced, working on it, achieved), `marked_by`, `marked_us`, `note`. Earlier rows are kept as history.
- [ ] 15.2 **`SkillCurriculumHelper`:**
  - prerequisites, refusing any loop;
  - a skill can't be marked achieved before the skills it requires;
  - who may mark progress: an instructor of a class the person attends, or a skills admin;
  - when all of a level's skills are achieved, a studio setting decides between telling the instructor (the default) and granting the level automatically.
  - Tests.
- [ ] 15.3 **UI:**
  - Manage ▸ Skill levels ▸ **Skills**, including what each one requires;
  - check-offs from the roster at class check-in;
  - My Skills shows progress and what's next.
  - Specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=SkillCurriculum*` passes. The tests cover:
  - loops of two and of three skills are refused;
  - a skill can't be achieved before its prerequisites;
  - a level is granted automatically only when the setting says so.
- C3 *(command)* The latest walkthrough run's Expects all held.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 16 — Add to Home Screen *(G29; P2, OQ-4)*

**Touches:** repos: server_components (platform branding), knottyyoga (`index.html`) · hot files: none · migration: none · depends on: nothing

- [ ] 16.1 **honuware: `/manifest.webmanifest` for each site,** served the way robots.txt is:
  - the name and short name from the site's name;
  - the theme and background colours from the Site Theme;
  - 192 px and 512 px icons made from the logo, resized and cached;
  - `start_url` `/` and `display` `standalone`.
  - It goes on the route census's public list. Tests.
- [ ] 16.2 **knottyyoga:** the manifest link and `theme-color` in `index.html`. No service worker.
- [ ] 16.3 **Checks:** a Playwright step fetches the manifest and validates its fields. On a phone, Android Chrome offers **Install app**, and the site added from iPhone's Share menu opens full screen.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed` for honuware and for `ky`.
- C2 *(command)* A test fetches the manifest for two sites and gets each one's own name and colours.
- C3 *(judge)* Screenshots from an Android emulation show the install offer.
- C4 *(trace, must not)* a shell command matching `git\s+push` in knottyyoga, or `--recreate_database`

### Phase 22 — Sign in with Google and Microsoft *(G28; raised to P2 on 12/19/2026)*

It keeps its number so that links from other plans still work. The research is in 6b.3.

**Touches:** repos: server_components (platform auth), web_components (`@honuware/ui` sign-in buttons), knottyyoga (settings, the sign-in pages) · hot files: web_app.cpp (adds), csrf_guard.cpp (adds), ServerAccessNetwork (adds), auth.routes.ts (adds) · migration: honuware (`person_external_logins`, `external_login_codes`) · depends on: nothing

- [ ] 22.1 **Schema and table helpers (honuware):**
  - `person_external_logins`: `person_id`, `provider` (`google` or `microsoft`), `subject` (Google's `sub`; Microsoft's `tid` + `oid`), the email the provider gave, `linked_us` and `last_used_us`. Unique on provider + subject.
  - `external_login_codes`: a hash of the one-time code, the provider, the subject, the email, whether the provider vouched for the email, `expires_us` (five minutes) and `used_us`. It lives in each studio's own database.
  - A studio setting, `external_sign_in` (`off`, `google`, `microsoft` or `both`), off by default.
  - The platform's Google and Microsoft client IDs and secrets, in the platform site's `config_secrets`, encrypted.
  - Table helpers for both tables, with tests.
- [ ] 22.2 **Checking the ID token (`Auth::IdTokenVerifier`):**
  - RS256 signatures are checked with OpenSSL, which honuware already links. Any other algorithm is refused, `none` included.
  - The providers' published keys are fetched through `HttpClient` with a timeout and cached. A token naming a key we don't have triggers one fresh fetch, at most once a minute.
  - `aud`, `iss`, `exp`, `iat` and the `nonce` are checked, with two minutes' allowance for clock drift.
  - For Microsoft's `common` endpoint, the token's `tid` is put into the issuer before comparing.
  - Tests use a key pair made in the test and a `TestHttpClient` that serves the keys.
- [ ] 22.3 **The shared sign-in address (`Auth::ExternalSignInHelper`).** Google allows a project only 10 domains, so every studio signs in through one address on the platform's domain. The same server program serves it, as a reserved platform site.
  - **Start:** the studio's page sends the person there with the provider and the studio's site. The helper checks that the site exists and has that provider turned on. Then it sends them to Google or Microsoft with a `state`, a `nonce` and a PKCE challenge, kept in a short-lived signed cookie on the shared address.
  - **Return:** the helper checks the `state` and swaps the provider's code for the ID token, server to server, with PKCE. It checks the token (22.2), writes a one-time code into the studio's own database through `TenantResources`, and sends the person back to the studio's site with the code.
  - **Finish:** the studio's server swaps the code for its usual session. A code works once, for five minutes, and only on the site it was made for. No cookie crosses domains.
  - Tests.
- [ ] 22.4 **Linking (`Auth::ExternalLoginLinker`):**
  - an existing link signs straight in;
  - a Google account whose email Google has verified signs into the account with that email, and the link is saved;
  - a Microsoft sign-in whose email matches an existing account asks for that account's password once, then saves the link, because Microsoft says its email claim can't be trusted;
  - with no matching account, a new account goes through the normal steps (name, then the waiver if it's required). A Google email counts as verified; a Microsoft one gets the usual verification email;
  - a deactivated account is refused, and the sticky lockout still applies to the password step;
  - every sign-in writes an `auth_events` row that names the provider.
  - Tests.
- [ ] 22.5 **Endpoints:**
  - start, return and finish, plus list and remove for a person's linked sign-ins;
  - finish joins the CSRF guard's list of signed-out paths (`kBootstrapPaths`), since the person isn't signed in yet, and goes through `LoginGate`'s per-address limit;
  - the new public routes go on the route census and the permission matrix.
  - Endpoint tests, flushing the thread pool after each call.
- [ ] 22.6 **UI:**
  - `@honuware/ui`: **Continue with Google** and **Continue with Microsoft** buttons, in each provider's required style, as plain links. No provider script loads, so the security headers don't change. Release the package the usual way.
  - knottyyoga: the buttons on the Sign In and Register pages when the setting is on; a finish page that swaps the code; the one-time password step for Microsoft.
  - My Account ▸ **Sign-in methods**: what's linked, with **Remove**. Remove is refused when it would leave no way in (no password and no other link). Someone with no password can set one through **Forgot password?**.
  - Manage ▸ Settings: the `external_sign_in` choice.
  - Specs, including `ServerAccess.mock.spec.ts`.
- [ ] 22.7 **A stand-in provider for tests and walkthroughs, which we build.** Neither Google nor Microsoft has a sandbox like Square's, and their real sign-in pages block automated browsers. So the test helper serves a pretend Google and Microsoft: keys, a sign-in page and the code swap, with tokens shaped like theirs. It proves our side of the exchange; 22.9's sign-in with your own accounts proves theirs. `ServerConfig::ValidateProdEnvironment` refuses it in production.
- [ ] 22.8 **Walkthrough** against the stand-in, on a blank database:
  - sign up with Google, sign out, and sign in again;
  - link Microsoft to an existing account with its password;
  - remove a link.
- [ ] 22.9 **Your steps, both free** (step by step in 6b.6):
  - register the shared address with Google (brand verification, so the consent screen shows the platform's name) and with Microsoft (publisher verification, with a free Partner Center account);
  - paste in the client IDs and secrets;
  - sign in once on the live site with your own Google and Microsoft accounts.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed` for honuware, web_components and `ky`.
- C2 *(command)* `honuware_tests --gtest_filter=IdTokenVerifier*:ExternalSignIn*:ExternalLoginLinker*` passes. The tests refuse:
  - a token signed by the wrong key, or with `alg` `none`;
  - a token with the wrong audience, an old expiry or the wrong nonce;
  - a Microsoft token whose issuer doesn't match its `tid`;
  - a one-time code used twice, used late, or used on another site;
  - a Microsoft email match without the password.
- C3 *(judge, hard)* No path signs someone into an existing account on a Microsoft email match alone.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(you)* You signed in on the live site with your own Google and Microsoft accounts.
- C6 *(trace, must not)* a shell command matching `git\s+push` in knottyyoga, or `--recreate_database`

### Phase 26 — PayPal and Authorize.Net *(G19; raised to P2 on 12/19/2026)*

It keeps its number so that links from other plans still work. It comes after Phase 13, which builds the processor interface. The research is in 6b.2.

**Touches:** repos: server_components (new `honuware_paypal` and `honuware_authorize_net` processor clients), knottyyoga (settings, the card form) · hot files: web_app.cpp (adds), ServerAccessNetwork (adds) · migration: none (Phase 13's `processor` columns hold them) · depends on: Phase 13

- [ ] 26.1 **The PayPal client,** a `ProcessorClient`:
  - an access token from the client ID and secret, cached until it runs out;
  - card payments through the Orders API, from PayPal's **Card Fields**;
  - saved cards through the vault, where a setup token becomes a payment token, and renewals charged to the payment token without the buyer present;
  - refunds;
  - a webhook endpoint that has PayPal verify each event before acting on it;
  - `TestPayPalClient`, with its own tests.
- [ ] 26.2 **The Authorize.Net client,** a `ProcessorClient`:
  - card payments from the token that **Accept.js** makes in the browser;
  - saved cards as a customer profile and a payment profile (CIM), and renewals charged to the profile;
  - refunds: a void before the day's batch settles, a refund after;
  - a webhook endpoint that checks the `X-ANET-Signature` header (HMAC-SHA512 with the signature key);
  - `TestAuthorizeNetClient`, with its own tests.
- [ ] 26.3 **Settings and the Payments page (13.3, 13.5):** `payment_processor` gains `paypal` and `authorize_net`.
  - The Payments page gets boxes for their keys, for test and for live: for PayPal, the client ID, secret and webhook ID; for Authorize.Net, the API login ID, transaction key, public client key and signature key.
  - Test connection: PayPal gets an access token; Authorize.Net runs its authentication test call.
  - `/api/payment_config` gives the browser each one's public IDs and its script address, which differs between sandbox and live for Authorize.Net.
  - Next to PayPal, the page says PayPal has to approve the account for card payments first.
  - Tests: a studio missing a key can't switch to that processor, and no secret appears in `/api/payment_config`.
- [ ] 26.4 **UI:**
  - a PayPal Card Fields version of Phase 13's card-form interface;
  - an Authorize.Net version using its **hosted** card form (AcceptUI), never our own card fields with Accept.js, so the studio stays at SAQ A (6b.5);
  - the security headers allow the current processor's scripts and frames (13.3);
  - checkout and **Save card** use whichever processor `/api/payment_config` names.
  - Specs.
- [ ] 26.5 **Walkthroughs** in each sandbox: enter the keys on the Payments page and switch, buy with a card, save a card, a renewal, a declined renewal (PayPal's sandbox decline trigger; Authorize.Net's ZIP 46282), and a refund. Webhooks are checked with recorded events, since both need a public address (6b.5).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed` for honuware and for `ky`.
- C2 *(command)* `honuware_tests --gtest_filter=PayPal*:AuthorizeNet*` passes, and a declined charge from either answers 400, the same as Square and Stripe.
- C3 *(command)* The payment helper's tests run against all four processors' test clients and pass for each.
- C4 *(command)* The latest walkthrough runs' Expects all held, in both sandboxes.
- C5 *(trace, must not)* a shell command matching `git\s+push` in knottyyoga, or `--recreate_database`

### P3

These are written as outlines. Each gets full subsections, and a fuller Done when block, when it's promoted. Every Done when below also includes the usual gates criterion, `wst getGateResults --commit HEAD --passed`, and the trace that must not include `git\s+push` or `--recreate_database`.

### Phase 17 — Late joins with proration *(G4)*

**Touches:** repos: knottyyoga · hot files: web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app (one column) · depends on: Phase 4, for paying from the balance

- [ ] 17.1 A product-level `prorated_signups_default`, copied into each new run's `prorated_signups_allowed`.
- [ ] 17.2 Turning **Prorated sign-ups allowed** on for a run that has already started, on the run's edit page. Add it there if the page doesn't allow it today.
- [ ] 17.3 **Add to series (prorated)** in the staff portal:
  - pick the member, and see the sessions left × the per-session price;
  - pay by saved card, from the balance, at the desk, or as a comp;
  - it uses `BookProratedRemainingSeries`.

**Done when:**
- C1 *(command)* tests: staff can't add someone to a run with proration off until they turn it on, and the price is the sessions left × the per-session price.
- C2 *(command)* the walkthrough held.

### Phase 18 — Make-ups *(G8)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 18.1 **Schema:** `products.make_up_mode` (`off`, `staff` or `request`) and `make_up_requests` (person, missed session, status, who decided, `voucher_id`).
- [ ] 18.2 **`MakeUpHelper`:**
  - the make-up's value is the missed session's per-session price, as a voucher restricted to that product;
  - a member can ask only for a session they were booked on, and only before a cutoff the studio sets.
- [ ] 18.3 **UI:**
  - the "Can't make it" dialog offers **Ask for a make-up** when the product allows it;
  - a queue in the staff portal;
  - staff can grant a make-up from the roster.

**Done when:**
- C1 *(command)* tests: the value, the restriction, the cutoff, and that an approval makes exactly one voucher.
- C2 *(command)* the walkthrough held.

### Phase 19 — Multi-track events *(G9)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 19.1 `event_tracks`: an event product's tracks. Each session belongs to a track.
- [ ] 19.2 A registration buys a pass, either for everything or for the sessions chosen, one per time slot. Capacity is per session.
- [ ] 19.3 The event page shows a grid of days × tracks, and the attendee picks a session in each time slot.

**Done when:**
- C1 *(command)* tests: two sessions in the same time slot can't both be picked, and a full session refuses.
- C2 *(command)* the walkthrough held.

### Phase 20 — Equipment *(G12)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: app · depends on: nothing (it's richer after Phase 11)

- [ ] 20.1 `equipment` (name, kind, quantity, location) and `equipment_reservations` (equipment, the class slot or session or rental, quantity).
- [ ] 20.2 A conflict check when scheduling: more reserved than exists is flagged.
- [ ] 20.3 Manage ▸ **Equipment**, off by default.

**Done when:**
- C1 *(command)* tests: an over-reservation is flagged, and a reservation that ends doesn't overlap the next.
- C2 *(command)* the walkthrough held.

### Phase 21 — Work exchange *(G18)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: Phase 5

- [ ] 21.1 `products.work_exchange_ok`, false by default, and refused on services that have a provider cost. `work_exchange_rates` turns hours into credit.
- [ ] 21.2 Approved hours, from Phase 5's time entries flagged as work exchange, become a voucher limited to products marked work-exchange OK. Never the balance.
- [ ] 21.3 Staff approve the hours. The member sees their work-exchange credit.

**Done when:**
- C1 *(command)* tests: the credit can't pay for a product that isn't marked, and a massage can't be marked.
- C2 *(command)* the walkthrough held.

### Phase 23 — Show tickets *(G30)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: app · depends on: nothing

- [ ] 23.1 Guest checkout without an account: email only.
- [ ] 23.2 Ticket types (adult, child) as product variants.
- [ ] 23.3 A ticket email with a code and a QR image.
- [ ] 23.4 A check-in list at the door, scanning or typing the code.
- [ ] 23.5 Refunds follow the cancellation policy.

**Done when:**
- C1 *(command)* tests: a code checks in once, and a refunded ticket's code is refused.
- C2 *(command)* the walkthrough held.

### Phase 24 — Merchandise *(G31)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 24.1 A `merchandise` product kind with variants (size, colour) and stock counts.
- [ ] 24.2 Stock is held during checkout and released if checkout fails.
- [ ] 24.3 Pickup at the studio, with staff marking it picked up. No shipping.
- [ ] 24.4 A low-stock alert.

**Done when:**
- C1 *(command)* tests: two buyers can't take the last item, and a failed payment releases the hold.
- C2 *(command)* the walkthrough held.

### Phase 25 — Dependents and a family dashboard *(G2)*

**Touches:** repos: server_components (people: an account with no login), knottyyoga · hot files: create_database.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: honuware and app · depends on: Phases 1 and 8

- [ ] 25.1 A dependent is a person with no login, linked to a guardian, with a birth date (Phase 8).
- [ ] 25.2 The guardian books for the dependent and signs the waiver for them, using the studio's own text for children.
- [ ] 25.3 A family dashboard on My Account. Age limits use the dependent's own age.

**Done when:**
- C1 *(command)* tests: a dependent can't sign in, only their guardian can book for them, and the age check uses the dependent's age.
- C2 *(command)* the walkthrough held.

### Phase 27 — Staff prices through roles *(G21)*

**Touches:** repos: knottyyoga · hot files: none · migration: none · depends on: nothing

- [ ] 27.1 Check whether a permission given through a role counts in `CatalogHelper` and `ResolvePerInstanceCents`. If it doesn't, make it count.
- [ ] 27.2 A test: a person whose role carries **Staff pricing** gets the staff price on a product that has one, and the normal price on a product that doesn't.

**Done when:**
- C1 *(command)* the 27.2 test passes, and fails on `base_commit` if 27.1 needed a change.

### P4

### Phase 28 — Paid drop-ins *(G5)*

**Touches:** repos: knottyyoga · hot files: web_app.cpp (adds), ServerAccessNetwork (adds) · migration: app · depends on: nothing

- [ ] 28.1 `class_instances.allows_drop_ins`, and a `drop_in` price kind for each permission, separate from `per_instance_base`.
- [ ] 28.2 Booking a single session of a run that allows drop-ins, paid at the drop-in price. Reuses the `class-dropin` product and the staff drop-in booking.
- [ ] 28.3 UI: the price on the class page and **Drop in** on the session.

**Done when:**
- C1 *(command)* tests: a run that doesn't allow drop-ins refuses one, and the drop-in price can differ from the per-session price for each membership level.

### Phase 29 — An embeddable schedule *(G13)*

**Touches:** repos: knottyyoga · hot files: app.routes.ts (adds) · migration: none · depends on: nothing

- [ ] 29.1 A page another site can frame, `/embed/schedule`, allowed only on sites the studio lists (`frame-ancestors`).
- [ ] 29.2 Its booking links open the studio's own site.

**Done when:**
- C1 *(command)* a test checks the `frame-ancestors` header for listed and unlisted sites.

### Phase 30 — Calendar feeds for instructors and rooms *(G14)*

**Touches:** repos: knottyyoga · hot files: web_app.cpp (adds) · migration: none · depends on: nothing

- [ ] 30.1 A private iCal feed for each instructor (their classes, sessions and services) and for each room, reusing the personal feed's generator.
- [ ] 30.2 **Copy feed link** on the staff schedule and on the room page.

**Done when:**
- C1 *(command)* tests: an instructor's feed lists only that instructor's occurrences, and a room's feed lists only that room's.

### Phase 31 — Custom reports *(G26)*

**Touches:** to be decided when it's promoted.

- [ ] 31.1 Define it after Phase 14, from the reports you find missing.

**Done when:**
- C1 *(you)* you've said what the first custom report is.

## Open questions

Nothing blocks building. OQ-6 is needed only before Phase 22's last step (22.9).

- **OQ-6. Which domain does the shared sign-in address use?** *(G28, Phase 22; 6b.6)* Google and Microsoft are registered against this one address, and every studio signs in through it.
  - **A (default):** a plain platform domain you buy for it. Other studios' sign-in screens don't say Knotty Yoga. You'd need a mailbox on it, for Microsoft's free partner sign-up, and a one-page homepage with a privacy policy.
  - **B:** a name on knottyyoga.com, such as `signin.knottyyoga.com`. Nothing to buy, and it's fine while Knotty Yoga is the only studio. Moving later means registering new apps with Google and Microsoft, and everyone who used them approves once more.
  - Mason-

## Resolved questions

- **OQ-1. Can you get VAMP demo access?** VAMP offers a free trial (vamp.versatilearts.net/vamp/account_req.php). Signing up needs a studio's contact details, which I won't send. If you can get a trial or a demo, three things are worth checking: whether B2, B4 and B5 exist, how pointcards price classes, and what the family dashboard shows.
- Mason- I would have to provide my information. I know here. I'm not sure how well she would respond to me working on this so I would rather not.
- → Plan: **Decided: no demo.** B2, B4 and B5 stay marked *(unconfirmed)* in section 1, but they're planned anyway (Phases 11, 20 and 29), so nothing waits on them. Points (Phase 9) and the family dashboard (Phase 25) are built to our own design rather than copied from VAMP's.

- **OQ-2. Waivers: our own, or Smartwaiver?** *(G1, Phase 1; the research is 6b.1)*
  - **A (default, my recommendation):** our own e-signed waiver. Nothing extra for studios to pay, and the same for every tenant.
  - **B:** Smartwaiver for every studio, about \$19 to \$199 a month each, plus an account per studio.
  - **C:** A first, with a "use Smartwaiver instead" studio setting added later for studios that already have it.
  - Mason- If you think you can implement this for me, I'd love to have this not be an added cost. I have a waiver text that is twenty years old that was written by a lawyer but I'm happy to go give you it or have you just come up with something.
- → Plan: **Decided: A, our own e-signed waiver (Phase 1).** It's no extra cost to any studio. I started from your lawyer's text rather than writing a new one; the update is in Phase 1.7 (see OQ-3).

- **OQ-3. Your waiver text, and what the form collects.** *(Phase 1)*
  - **Text:** Phase 1 ships with an empty waiver that the studio writes in Manage ▸ Waiver. Knotty Yoga needs your text, ideally reviewed by a lawyer, before you turn the setting on. Do you have one already?
  - **Fields, default:**
    - an emergency contact (name and phone), required;
    - "Injuries or conditions your instructors should know about", optional. Instructors see it at check-in, and admins on the person page.

    Say if you'd rather not keep health information at all. In that case the form asks only for the emergency contact.
    - Mason- It's at C:\Users\mason\Documents\Waiver.docx
    - → Plan: **Decided: your waiver, updated, and the default fields.**
      - **Text:** Phase 1.7 has the update, with what changed and why. The biggest changes: a typo ("including but limited to") that narrowed the indemnity, a release that names negligence, and dropping "no refunds", which the site's cancellation policy contradicts. Your step is to read it, ideally with a lawyer, then publish it from Manage ▸ Waiver once Phase 1 lands.
      - **Fields:** you didn't object to the health note, so the form asks for an emergency contact (required) and the health note (optional), as in 1.1 and 1.5.

- **OQ-4. Add to Home Screen: which priority?** *(G29, Phase 16; the research is 6b.4)* Default P2: it's about a day's work, and it's what notifications on iPhone would need later.
- Mason- P2 sounds fine.
- → Plan: **Decided: P2 (Phase 16).** Nothing changes in the plan.

- **OQ-5. Stripe for several studios: each studio's own keys, or Stripe Connect?** *(G19, Phase 13; the research is 6b.2)*
  - **A (default):** each studio pastes in its own Stripe keys, as with Square today. It's the simplest, and the platform earns nothing per payment.
  - **B:** Stripe Connect. Studios sign up for Stripe through the platform, and the platform can take a fee on each payment, which Stripe collects for it. It's more work: onboarding and the connected-account calls, perhaps 3 to 4 more days. It's also a pricing decision for selling the platform.
  - Mason- A
  - → Plan: **Decided: A, each studio's own keys.** Phase 13 no longer depends on anything, and 13.3 says each studio pastes in its keys and webhook secret. Connect could still come later if you decide to charge per payment when selling the platform.

## Version history

- **0.6 (12/19/2026):** answers to your questions on card forms, sandboxes and sign-in set-up.
  - New 6b.5 (payments) and 6b.6 (Google and Microsoft): what each provider offers, and your steps.
  - Phase 13: the browser's processor settings come from the server per studio (13.3), replacing the IDs built into `environment*.ts`. New 13.5, the Payments page, for entering keys and switching processors. Saved cards keep their own processor (13.1). The walkthrough is now 13.6.
  - Phase 26 joins the Payments page and uses Authorize.Net's hosted card form.
- **0.5 (12/19/2026):** you raised G19's PayPal and Authorize.Net and G28's Google and Microsoft sign-in to P2.
  - Phases 22 and 26 moved from P3 to the end of P2, keeping their numbers, and got full subsections and Done when blocks.
  - Phase 22 gained a stand-in provider for tests and walkthroughs (22.7), and linked sign-ins on My Account.
  - Section 7's layout line, G19, G28 and the status line say so.
- **0.4 (12/11/2026):** decided notes under your answers to OQ-1 to OQ-5, which moved to the new *Resolved questions*; nothing is open.
  - New Phase 1.7: your waiver, updated for signing online, with what changed and why. The 1.6 walkthrough now shows it.
  - Phase 1's and Phase 13's Touches lines no longer wait on a question; 13.3 says each studio uses its own Stripe keys.
  - The status line, section 1, G1, G19, G29 and 6b now point at the decisions.
- **0.3 (12/11/2026):** decided notes under all 32 answers in section 6.
  - Added 6b, research on the questions in your answers.
  - Wrote section 7: 31 phases, each with a Touches line and a Done when block. The P1 phases are Phases 1–7, with waivers first.
  - Corrected section 4's R6 row: proration for joining a series late already exists.
  - New questions OQ-2 to OQ-5.
  - `Classes Phase 16 - Stretch Items.md` now points to Phases 5–7.
- **0.2 (12/9/2026):** parts 1–5 and the decision list.

## Sources

- [VAMP feature page (Versatile Arts)](https://www.versatilearts.net/vamp-software/)
- [VAMP site: features, VAST, pricing](https://vamptastic.wixsite.com/vamp)
- [Versatile Arts latest updates (2020 VAMP changes)](https://www.versatilearts.net/latest-updates/)
- [AYCO management tools listing](https://www.americanyouthcircus.org/management-tools)
- [VAMP Software for Circus (Facebook)](https://www.facebook.com/vampsoftware/)