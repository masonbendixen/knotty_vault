---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/11/2026
Version: 0.2
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

I was thinking about my memberships for my studio.

The plan has currently been:

- Knotty Yoga Silver
	- $160/mo
	- Includes all the beginner classes
	- Moderate discount on specialty classes and massage ($160 60min massage becomes $150)
- Knotty Yoga Silver Partner Acro
	- $200/mo (really targetting that $300 couple's membership)
	- Includes all the beginner classes and the beginner partner acro classes
	- Same as Silver otherwise
- Knotty Yoga Gold
	- $240/mo
	- Includes all non specialty classes
	- Heavier discounts on specialty classes and massage ($160 60min massage becomes $135)
- Knotty Yoga Platinum
	- $300/mo
	- Includes the same classes as gold
	- Heavier discounts on specialty classes and massage ($160 60min massage becomes $120)
	- Discounts on spa
	- Flex points that can be used for swimming, rock climbing wall, open gym, late night spa access
	- Monthly Platinum member event

I am thinking of adding:

- Knotty Yoga Elite
	- $800/mo (help me out here)
	- Includes Knotty Yoga Platinum benefits
	- Includes one massage a month (has to be booked that month with no rollover)
	- Includes four spa visits a month (no rollover)
	- Includes one personal training session a week (no rollover)
	- Knotty Yoga platinum is $300, massage is generally base rate $160 with therapist pay of $80, Personal training is base rate of $100/hr with pay of $60/hr. The spa benefit is generally $60 per session. So fixed cost of $60 week times 4 plus the $80 for massage so $320 fixed cost just in service provider pay. The fixed cost of $320 plus the included $300 platinum membership plus the value of the four spa visits ($60 base price). Even valuing the included spa visits at $30, that is basically $710. I should make some profit above the cost of the therapists and trainers so I'm thinking that $800 but I think that might be low.
	- I'm thinking I could cap this at 10 people. This would be an additional 12.5 hours a week of work but it would be $96,000 of gross revenue on $38,400 of costs for $57,600 net. At the start, when Caleb and I are the only providers, we would be making the gross.

- Knotty Yoga Concierge
	- ???/mo (I'm thinking $1,500/mo)
	- Includes Knotty Yoga Platinum benefits
	- Includes one massage / stretching session a week (four per month with no rollover)
	- Includes two personal training sessions a week (no rollover)
	- Includes unlimited spa access
	- Includes unlimited access to specialty classes
	- Knotty Yoga platinum is $300, massage is generally base rate $160 with therapist pay of $80, Personal training is base rate of $100/hr with pay of $60/hr. I don't generally grant unlimited spa access. I also have fixed costs for instructors for specialty classes and have no other way to get unlimited access to those so this is an unusual membership. So fixed cost of $60 + $60 + $80 a week ($200) times 4 is $800 fixed cost just in service provider pay. I'm also thinking of initially capping this to 10 people since it will largely be Caleb and me providing the services initially so that is 30 hours a week of work. Granted that would also be $216,000 of gross revenue with $96,000 of costs for $120,000 net. At the start, when Caleb and I are the only providers, we would be making the gross. The fixed cost of $800 plus the included $300 platinum membership means I am making an additional $400 beyond that which seems like a reasonable cut above cost and factoring in the unlimited spa membership and unlimited specialty class access which is the only way to get such a benefit.
	- We would also meet with the person to go over goals and put together a comprehensive plan to meet those goals. This would be the acrobat in a box package to take a rich tech person and get them a press handstand, no legs rope climb, splits, and VERY fast results. This would also a great package for wealthy older person to age gracefully and keep range of motion and strength.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Place plan here

> Status: **v0.2 draft (12/11/2026).** Sections 1–4 are the business side: the numbers, a recommended tier ladder, a brainstorm with a verdict per idea, and the policies these tiers need. Section 5 is what the platform already does. Section 6 holds the implementation phases. Questions only you can answer are at the bottom.
>
> Read alongside: [[Marketing plan for studio]] (avatar, couples as the retention engine, "Day 1 vs Day 90" as the best ad format), [[Consulting and Extra Revenue]] (massage hours are physically capped), [[Feature parity with VAMP]] (Phase 4 account balance, Phase 9 points, Phase 10 standing weekly bookings), [[Permission-based class access redesign]] (tiers nest through `permission_implications`), [[Classes Phase 12 - Specialty Instructor Cost]] (specialty instructors are paid a base plus a per-student amount).

## Summary

- **Both new tiers are underpriced for the hours they sell.** Take Platinum's \$300 out and Elite's \$800 pays about \$94 per provider hour. Concierge at \$1,500 pays about \$92 per hands-on hour, or \$80 once you count planning and check-ins. Your own rack rates are \$100 for an hour of personal training and \$160 for a massage, so the new tiers sell your hours more cheaply than a walk-in pays. I'd price Elite at **\$1,000** and Concierge at **\$2,400**, and offer your numbers (\$800 / \$1,800) as a **founding-member rate**, locked for 12 months, for the first few who join (section 1).
- **One arithmetic slip:** Concierge's "\$216,000 gross" is 10 members at \$1,800 a month, not \$1,500. At \$1,500 the gross is \$180,000 and the net after provider pay is about \$76,000 (section 1.2).
- **Capacity is the real limit, not demand.** Ten Elite plus ten Concierge members is about 42 hands-on provider hours a week (about 47 with planning), including about 12 massages a week. That's on top of teaching and running the studio, with you and Caleb as the only providers. Start with **Elite 8 and Concierge 4** and raise the caps as you hire (section 1.3).
- **The way to deliver "a high level, fast" is the program, not more sessions.** Two or three sessions a week don't produce a press handstand. Daily practice does. The best ideas are the ones that make the other six days count: a written plan, daily homework videos, video form checks between sessions, monthly retests, and a professionally shot Day 1 vs Day 90 reel (section 3). Most of that costs little provider time, so it's where the margin is.
- **On the software side,** most of it is data: products, permissions, discounts and the member event already work. What's missing: monthly **included-service allowances** that don't roll over (one mechanism, built on VAMP Phase 9 points), a **member cap with an application and a waitlist**, and a **goal plan with assessments** that the member and coach can both see (sections 5 and 6).

## 1. What the numbers say

All figures per member per month. A month averages 4.33 weeks (52 ÷ 12), which matters for anything sold "per week."

### 1.1 Elite as written (\$800)

- **Retail value of what's included:**
  - Platinum: \$300
  - Personal training, 1 a week: 4.33 × \$100 = \$433
  - Massage, 1 a month: \$160
  - Spa, 4 a month: 4 × \$60 = \$240
  - **Total: about \$1,133**
- **Provider pay:** 4.33 × \$60 + \$80 = **\$340** (your \$320 counts 4 weeks, so it's slightly low).
- **Provider hours:** 5.33 a month.
- **What the add-on earns per provider hour:** (\$800 − \$300) ÷ 5.33 = **\$94**, even with the four spa visits treated as free. A walk-in pays \$100 for training and \$160 for massage.
- **Your 10-member totals check out:** \$96,000 gross, \$38,400 in provider pay (at 4 weeks), \$57,600 net. 12.5 hours a week is right.
- **At \$1,000:** the add-on earns \$131 per provider hour, and the member still saves about \$130 a month (12%) on buying it all separately.

### 1.2 Concierge as written (\$1,500)

- **Retail value of what's included:**
  - Platinum: \$300
  - Personal training, 2 a week: 8.67 × \$100 = \$867
  - Massage or stretch, 1 a week: 4.33 × \$160 = \$693
  - Unlimited spa: say 2 a week, about 8.67 × \$60 = \$520
  - Unlimited specialty classes: say 4 a month at \$45 = \$180
  - Assessment, written plan and monthly check-ins: there's no rack rate yet, but this is the part that produces results (section 3)
  - **Total: about \$2,560, before the planning**
- **Provider pay:** 8.67 × \$60 + 4.33 × \$80 = **\$867** (your \$800 counts 4 weeks).
- **Provider hours:** 13 hands-on hours, plus about 2 hours of planning, check-ins and video review = **about 15 hours.**
- **What the add-on earns per provider hour:** (\$1,500 − \$300) ÷ 15 = **\$80.** That's the lowest rate anywhere in the studio, on the tier that gives the most.
- **The gross figure:** 10 × \$1,500 × 12 = **\$180,000**, not \$216,000. \$216,000 is \$1,800 a month. Net after provider pay (at 4.33 weeks) is \$180,000 − \$104,000 = **about \$76,000**, not \$120,000.
- **At \$2,400:** (\$2,400 − \$300) ÷ 15 = \$140 per provider hour, roughly level with Elite at \$1,000, and still about 6% under retail before you count the plan.

### 1.3 Capacity

- **10 Elite:** 12.5 hours a week, about 2.3 massages a week.
- **10 Concierge:** about 30 hands-on hours plus about 5 hours of planning and review a week, and 10 massages a week.
- **Both full:** about **47 provider hours a week**, including **12 massages a week**. [[Consulting and Extra Revenue]] already flags massage as physically taxing. Most full-time massage therapists stop at 15–25 hands-on hours a week, and that's without also coaching and teaching.
- **While it's just you and Caleb:** your shared time is worth the most it ever will be, so don't sell it at \$80–94 an hour. Every hour sold that cheaply is an hour you can't spend teaching a class with 15 people in it, or selling a \$160 massage.
- **Suggested starting caps:** Elite **8**, Concierge **4** (about 22 hands-on provider hours a week, about 24 with planning). Raise each cap as you hire a trainer or a massage therapist. The cap is a setting on the product, not a promise (section 6).

### 1.4 What happens when hired providers deliver it

Your net per member is the price minus provider pay, and the spa's running cost:

- Elite at \$800: \$460. At \$1,000: \$660.
- Concierge at \$1,500: \$633. At \$2,400: \$1,533.

The tiers only scale through hired providers, so the price has to work then, not just while you and Caleb are earning the gross.

## 2. Recommended tier ladder

### 2.1 Keep Silver, Silver Partner Acro, Gold and Platinum as they are

They're class memberships with discounts, priced for the avatar, and you rarely lose anyone after six months ([[Marketing plan for studio]]). The changes below sit on top of Platinum.

### 2.2 Elite — \$1,000 (founding rate \$800, locked 12 months)

- Everything in Platinum.
- **4 personal-training sessions a membership month** (not "1 a week": section 4.1).
- 1 massage a membership month.
- 4 spa visits a membership month.
- An intake assessment and a written plan, retested every three months (lighter than Concierge's monthly).
- Daily homework programme in the member's video library (section 3.3).
- Cap: 8 to start.

### 2.3 Concierge — \$2,400 (founding rate \$1,800, locked 12 months)

- Everything in Elite, and instead of Elite's allowances:
  - **8 personal-training sessions** a membership month;
  - **4 massage or assisted-stretch sessions** a membership month;
  - unlimited spa (fair use: one visit a day);
  - unlimited specialty classes (booked like any member, no reserved seat: section 4.4).
- An intake consult, a written goal plan, a **monthly retest**, and **video form checks within 24 hours** between sessions.
- A **standing weekly slot** with their coach ("Tuesdays 7am with Caleb").
- A **Day 1 vs Day 90 reel**, professionally shot (section 3.2).
- Joining is **by application** (section 3.6).
- Cap: 4 to start.

### 2.4 Couples Concierge — about 1.7× (your call: OQ-4)

- Two people, one plan with partner acro goals in it, private sessions as a couple.
- A training hour with two people paying is the best yield you can get, and couples are the retention engine ([[Marketing plan for studio]] §1).

## 3. Getting people to a high level fast — ideas, each with a verdict

Verdicts: **Yes** (it's in a phase in section 6), **Later** (good, but not first), **Your call** (an open question), **No**.

### 3.1 Sell outcomes: Skill Sprints — **Yes**

- Fixed-length programs with one named goal and milestones you can check:
  - **Press Handstand** (16 weeks)
  - **Legless Rope Climb** (12 weeks)
  - **Front Splits / Middle Splits** (12 weeks)
  - **First Standing Hand-to-Hand** (couples, 12 weeks)
  - **First Aerial Drop** (8 weeks)
- Each one has an entry check (example: Legless Rope Climb needs 8 strict pull-ups), weekly sessions, daily homework, a mid-point retest and a final test on video.
- Two ways to sell it:
  - a **Concierge member's plan** is one or two Sprints at a time;
  - a **standalone Sprint** is about \$3,000–4,500 for 12 weeks, paid up front, for someone who wants the goal but not the membership. A Sprint is also the natural way into Concierge.
- **Be honest about timelines, because the buyer is a tech person who will track it.** A press handstand from scratch takes most adults 6–18 months. A strong climber or ex-gymnast can get one in 12–16 weeks. A legless rope climb is realistic in 12 weeks for someone who already has 8 or more pull-ups. Splits take 3–6 months of near-daily work. So **promise the milestone, not the end goal**: "a 30-second freestanding handstand and a straddle press against the wall in 16 weeks." The entry check is what makes that promise safe.

### 3.2 The Day 1 vs Day 90 reel — **Yes**

- Film the intake assessment, retest monthly, and have your video team cut a 60-second progress reel at day 90.
- The member gets something to show off, which is the brand promise: "Strength you can show off." With consent, it's also the most effective ad format in [[Marketing plan for studio]] §2B. Every Concierge member becomes a case study.

### 3.3 Daily homework through the video library — **Yes**

- Results come from how often someone practises. A 15–20 minute daily routine, built from short clips (wall handstand drills, compression work, active flexibility), assigned per member in their plan.
- This is where [[Video Streaming Platform]] starts paying for itself inside your own studio.
- Coach time per member: about 15 minutes a month, to change the assignments.

### 3.4 Video form checks between sessions — **Yes (Concierge), Later (Elite)**

- The member uploads a clip of their homework; the coach replies with a voice note or text within 24 hours.
- About 5–10 minutes per check. Two or three a week per Concierge member is cheap and keeps people practising.

### 3.5 Assisted stretching as the weekly "massage" slot — **Yes, after a scope-of-practice check (OQ-6)**

- For a splits or press goal, a 60-minute PNF stretch session is worth more than a massage. Caleb could deliver it, which takes load off your hands.
- In Washington, hands-on soft-tissue work can need a massage licence, so confirm with the Department of Health or your insurer what a non-LMT may do in a stretch session.

### 3.6 Join by application, with a waitlist — **Yes**

- "Apply for Concierge" → a 20-minute consult → an invitation to pay.
- It screens for fit (the avatar excludes rehab and injury cases), makes the cap feel like status instead of a problem, and gives you the intake conversation before money changes hands.
- When the cap is full, applicants join a waitlist and get an email when a place opens.

### 3.7 Results guarantee — **Your call (OQ-5)**

- "Hit your milestone, or we keep coaching you free until you do." It only applies if the member attended 90% of sessions and logged their homework.
- It sells hard to an outcome-minded buyer, and the entry check plus the homework log keep it safe. The risk is a member who does everything and still stalls. You'd be giving away hours.

### 3.8 Semi-private training "pods" — **Later**

- 2 or 3 members with the same Sprint share one coaching hour.
- Each pays less, the hour earns about twice as much, and it's social, which fits "playful, not grind-y."
- Needs enough members on the same goal, so it comes after launch.

### 3.9 Standing weekly slot — **Yes (depends on VAMP Phase 10)**

- A Concierge member owns "Tuesdays 7am with Caleb." Busy, well-paid people value a guaranteed time more than a discount.
- VAMP Phase 10 (standing weekly service bookings) already plans the engine. Concierge just books it from the allowance instead of charging a card.

### 3.10 Priority booking, guest passes and the member event — **Yes (mostly data)**

- Longer booking windows per tier already exist (`product_booking_windows`).
- A members-only event is a product visible only to a permission (`visibility_permission_id`, as Late Night Spa does).
- Guest passes (one a month for Elite, two for Concierge) are cheap prestige and bring in new members. They would be a small allowance on the guest-pass product, using the same mechanism as section 6.

### 3.11 "Acrobat for a Day" VIP day — **Later**

- About \$900: 3 private hours across handstand, aerial and partner acro, then a massage, the spa, lunch and a 30-second clip.
- It works as a gift (birthdays, corporate gifts), as a trial for Concierge, and as content. Technically it's a bundle product, which already exists.

### 3.12 Longevity track for older clients — **Your call (OQ-7)**

- The same engine (assessment, plan, retests, allowances) with different goals: balance, grip strength, hip and shoulder range of motion, getting up off the floor, fall prevention.
- It fits the spa and massage audience that [[Marketing plan for studio]] calls a later cross-sell. It needs a health questionnaire and a waiver (VAMP P1 waivers), and its own name and imagery, so it doesn't dilute "train for the impossible."

### 3.13 Employer-paid executive wellness — **Later**

- Sell Concierge to Eastside companies as an executive perk, or let members pay with Stay Fit stipends through the account balance (VAMP Phase 4).
- It's the same B2B room as chair massage ([[Consulting and Extra Revenue]] §4).

### 3.14 Quarterly intensive weekend and an annual retreat — **Later**

- High-ticket, great content, and it builds community among the top tiers. It's a class series or a bundle product today. Revisit once there are 8 or more top-tier members.

### 3.15 One pool of flexible credits instead of typed allowances — **No, for launch**

- "12 credits a month, spend them on training, massage, stretch or spa" is flexible, but members would drift toward whatever is worth the most (massage) and you can't control the mix while you're the only LMT.
- Launch with typed allowances ("4 training, 1 massage, 4 spa"). Platinum's flex points for amenities stay the open pool they were meant to be. The mechanism in section 6 supports both, so this can change later without new code.

## 4. Policies these tiers need

Each of these becomes a setting or product data in section 6, not a hard-coded rule.

### 4.1 Count allowances per membership month, not per week

- "1 a week" is 4 in some months and 5 in others, and a missed week can't be made up without breaking "no rollover."
- **"4 a month, no rollover"** is clearer, matches how VAMP Phase 9 points already expire at the end of the membership month, and is what your cost math assumed.
- If you want to keep the weekly rhythm, have the coach book the standing slot (section 3.9) instead of limiting bookings per week.

### 4.2 When the studio cancels, the session isn't lost

- No rollover is fair when the member skips. It isn't when the provider is sick.
- A session the studio cancels goes back to the member, valid for 14 days past the end of the month. That's a grant with its own valid-until date, which the allowance mechanism supports.

### 4.3 Pausing for travel

- Your avatar travels. One pause a year of up to 4 weeks, with no charge and no allowance, keeps a member from cancelling. A paused member keeps their place under the cap. (OQ-8)

### 4.4 Unlimited specialty classes don't come with a reserved seat

- A specialty instructor is paid a base plus an amount per student past a threshold ([[Classes Phase 12 - Specialty Instructor Cost]]), so every Concierge member in the room past that threshold costs you money and takes a seat someone could have paid for.
- "Unlimited" means they book free, like any member, while seats remain. It doesn't let them jump a waitlist. The instructor cost report should show Concierge seats at \$0 revenue so you can see what this costs.

### 4.5 Minimum term or an onboarding fee

- The assessment, plan and first reel take the most time in month one. A member who leaves after one month gets the expensive part for a month's fee.
- Two options: a **3-month minimum** for Concierge, or a **\$500 onboarding fee** that is credited back in month 4. (OQ-3)

### 4.6 Taxes — check with your accountant

- Washington treats physical fitness services (personal training, gym-style memberships) as retail sales subject to sales tax. Massage by a licensed therapist is generally not taxed.
- A bundle that mixes the two may need the taxable part split out on the receipt. Ask before launch; the purchase line items can carry the split if needed. (OQ-9)

## 5. What the platform already does, and what's missing

From a read of the code on 12/11/2026. Paths are under `server/knottyyoga_server/src/`.

### 5.1 Already works (data only, no code)

- **Memberships at any price:** `SubscriptionHelper` bills \$1,000 or \$2,400 a month like any other membership, with sizes (single, couple), upgrades, seat sharing, grace periods and studio-time months.
- **Tiers that nest:** a membership grants one permission, and `permission_implications` expands it, so a new tier that implies Platinum gets everything Platinum gets (`CatalogHelper::GetEffectivePermissionIds`).
- **Member prices** on massage, spa, specialty classes and workshops: one `product_prices` row per tier, and the lowest price you qualify for wins. A \$0 tier price makes something free for that tier.
- **Classes included by tier:** class requirement groups, checked by `ClassAccessHelper::CheckAccess`.
- **Longer booking windows per tier:** `product_booking_windows` (but see 5.2).
- **Members-only products and events:** `products.visibility_permission_id` / `booking_permission_id` (but see 5.2).
- **Bundles** for a VIP day: `product_addons`.
- **Specialty instructor cost and revenue per run:** `SpecialtyCostHelper`.

### 5.2 A bug to fix first: membership permissions don't reach events or booking windows

Five checks look only at permissions that come from **staff roles** (`role_assignments` + `role_permissions`). They ignore permissions a member gets from a membership, and the tier hierarchy:

- `business_logic/scheduling/event_session_helper.cpp:53` — upcoming events hidden by `visibility_permission_id`
- `business_logic/scheduling/event_session_helper.cpp:85` — the same on the home page
- `business_logic/scheduling/event_session_helper.cpp:320` — `canBook` on an event's detail
- `business_logic/scheduling/booking_helper.cpp:399` — the `booking_permission_id` check when booking
- `sql_util/table_helpers/product_booking_windows.cpp:15` — `ResolveAdvanceDaysForUser`, so members get the non-member booking window

So today a paying Platinum member can't see or book a Platinum-only event, and gets the non-member booking window. This matters for your existing tiers too, so Phase 0 fixes it on its own.

### 5.3 Missing

- **Included services each month** (1 massage, 4 spa, 4 training): nothing counts usage per membership month, and nothing books a session as "covered by your membership." Vouchers hold dollars, not counts. VAMP Phase 9 plans a points currency, but it's not built and it counts points, not "4 training sessions." → **Phase 1**
- **A cap on members, an application, a waitlist:** nothing stops the eleventh signup. `CreateSubscription` and `ChangeSubscriptionProduct` have no capacity check. → **Phase 2**
- **Goal plans, assessments, milestones, homework:** nothing at all. The closest things are skills and the weekly class plan. → **Phase 3**
- **The tiers themselves as seed data** (new installs start from a fresh database). → **Phase 4**
- **Standing weekly slot:** VAMP Phase 10, plus spending the allowance instead of charging a card. → **Phase 5**
- **Video form checks:** need video upload, which belongs to [[Video Streaming Platform]]. → **Phase 6**, after that.

## 6. Implementation phases

Order: Phase 0 can ship on its own, now. Phases 1–3 are the engine, and each stands alone. Phase 4 needs 1–3 and your prices (OQ-1). Phases 5–6 wait on other plans.

**Migrations:** none while each release installs a fresh database (Beta feedback Phase 14 decision). If a live database exists by the time a phase is built, it takes the next app migration (`0023` onward) and the new tables get idempotent migrations.

**Generic platform:** nothing below says "Elite" or "Concierge" in code. The tiers are products, permissions and allowances in the data, so another studio can build its own.

### Phase 0 — Membership permissions reach events and booking windows

**Touches:** repos: knottyyoga · hot files: none · migration: none · depends on: nothing

#### 0.1 Table helper

- [ ] `ProductBookingWindows::ResolveAdvanceDaysForUser` takes the person's **effective permission ids** (a list) instead of reading roles itself: `pbw.permission_id = ANY($2::bigint[])`.
- [ ] Tests in `product_booking_windows_test.cpp`: an empty list gives the base window; a list with a tier's id gives that tier's window; the largest window wins.

#### 0.2 Business logic

- [ ] `SignupReminderHelper::ResolveBestAdvanceDaysForPerson` passes `CatalogHelper::GetEffectivePermissionIds`.
- [ ] `EventSessionHelper`: the upcoming and home-page queries take the effective ids as `$2::bigint[]` (`p.visibility_permission_id = ANY($2)`); `canBook` uses the same list. Delete `kSqlCheckPersonHasPermission` there.
- [ ] `BookingHelper`: the `booking_permission_id` check uses the effective ids. Delete its `kSqlCheckPersonHasPermission`.
- [ ] Tests in `event_session_helper_test.cpp`, `booking_helper_test.cpp` and `signup_reminder_helper_test.cpp`, each for:
  - a member whose membership grants the permission (sees it, can book, gets the tier's window);
  - a member whose tier **implies** it (Platinum, on a Gold-only event);
  - a person on a **shared seat** of that membership;
  - a membership that has **ended** (doesn't see it);
  - a staff role granting it (still works);
  - signed out (doesn't see it).

#### 0.3 UI

- [ ] No change. Check that the event page's **Book** button follows `can_book`; add a spec if one doesn't already pin it.

#### 0.4 Walkthrough

- [ ] Blank database: create an event visible only to Platinum members; a new account buys Platinum on the site; the event appears on Upcoming and books. Run it in Playwright.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=EventSessionHelperTest.*:BookingHelperTest.*:ProductBookingWindowsTest.*:SignupReminderHelperTest.*` passes
- C3 *(command)* `rg -l "JOIN role_permissions" server/knottyyoga_server/src/business_logic server/knottyyoga_server/src/sql_util/table_helpers --glob '!*_test.cpp'` prints nothing
- C4 *(command)* the latest walkthrough run's Expects all held
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 1 — Included services each month ("allowances")

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds) · migration: none (see above) · depends on: Phase 0

**One engine with VAMP Phase 9.** An allowance is a count a membership grants each membership month, spendable on a list of products, each costing some number of units. "4 personal-training sessions" is 4 units on the training product at 1 unit each. Platinum's flex points are an allowance on the amenity products, each with its own point price. VAMP Phase 9 then only adds points prices on the shop and amenity check-in on top of this. A one-line pointer goes into VAMP Phase 9.

#### 1.1 Schema (`db_schema/`, registered per CLAUDE.md's 11 steps)

- [ ] `membership_allowances`: `id`, `product_id` (the membership), `name` ("Personal training"), `quantity`, `period_kind` (`membership_month` or `once`), `per_seat` (default true: each person on a couple's membership gets their own), `sort_order`, `created_us`, `updated_us`.
- [ ] `membership_allowance_products`: `id`, `allowance_id`, `product_id` (what it can be spent on), `units_per_use` (default 1).
- [ ] `allowance_grants`: `id`, `allowance_id`, `entitlement_id`, `person_id`, `quantity`, `valid_from_us`, `valid_to_us`, `source` (`membership_month`, `studio_cancelled`, `staff_adjustment`), `note`, `created_us`. Unique on (`allowance_id`, `entitlement_id`, `person_id`, `source`) where `source = 'membership_month'`, so a grant can't be made twice.
- [ ] `allowance_spends`: `id`, `grant_id`, `person_id`, `units`, `spent_on_table`, `spent_on_id`, `spent_us`, `returned_us`.
- [ ] Admin metadata: all four tables in `admin_top_level_tables` (they have column metadata); allowances and their products nested under `products`; grants and spends read-only for everyone but developers. Friendly names, display templates (`{name} ({quantity} a month)`).
- [ ] Studio setting `allowance_makeup_days` (default 14): how long a session the studio cancels stays usable.
- [ ] `create_database_test.cpp` still passes (it checks the admin keys).

#### 1.2 Table helpers (`sql_util/table_helpers/`)

- [ ] `MembershipAllowances`, `AllowanceGrants`, `AllowanceSpends`, on DbCrud. Custom SQL only for "remaining units per grant" (grant quantity minus live spends) and "grants valid at a time for a person and a product".
- [ ] Tests for each, including: a returned spend doesn't count; an expired grant isn't valid; the unique grant key refuses a second membership-month grant.

#### 1.3 Business logic: `AllowanceHelper` (`business_logic/payment/`)

- [ ] `GrantForEntitlement(entitlement)`: one grant per allowance per person on the entitlement, valid for the entitlement's period (studio-time month edges). Called from `CreateSubscription`, each renewal in `RunBilling`, and when someone takes a shared seat. Idempotent.
- [ ] Upgrade mid-month (`ChangeSubscriptionProduct`): grants the **difference** between the new tier's quantity and what was already granted this month, never less than 0. A downgrade takes effect next month already, so it needs nothing.
- [ ] `Available(person, product, at)`: the grants that can pay for this product now, with units left, soonest expiry first.
- [ ] `Spend(person, product, spentOn)`: takes from the grant that expires soonest; refuses if nothing is left or everything has expired. Runs in the booking's transaction.
- [ ] `Return(spend, reason)`: a member's cancellation inside the cancellation policy returns the units to the same grant. When the **studio** cancels, the member gets a new `studio_cancelled` grant valid for `allowance_makeup_days` past the original grant's end (section 4.2).
- [ ] `StaffAdjust(person, allowance, quantity, note)`: a staff grant with a note.
- [ ] Tests (`allowance_helper_test.cpp`), including a property test like the other `*_property_test.cpp` files (spends never exceed grants; returns restore exactly):
  - expired units can't be spent;
  - the soonest-expiring grant is spent first;
  - a renewal grants the new month's units, which run out at studio midnight at the month's end;
  - a couple's membership grants each seat its own;
  - an upgrade grants only the difference;
  - a studio cancellation gives a make-up grant past the month's end.

#### 1.4 Booking

- [ ] `ServiceBookingHelper::BookService` and event booking: when `Available` has units for the product, the quote shows the line as **Included** and the booking spends one use instead of charging. The purchase keeps a \$0 line naming the spend, so history, receipts and the provider pay reports still see the session. Check each \$0 path the code survey flagged (`refund_helper.cpp:126`, voucher and comp handling) and add a test for each.
- [ ] Cancelling a covered booking calls `Return`, not a refund.
- [ ] The member can choose to pay instead (if they want to save the allowance): **Use my included session** is ticked by default.
- [ ] Tests in `service_booking_helper_test.cpp` and `booking_helper_test.cpp`, plus `refund_helper_test.cpp` for the \$0 line.

#### 1.5 Endpoints (thin; conversion in `payment_key_value_table`)

- [ ] `GET /api/me/allowances`: name, units left, units granted, valid until, per membership.
- [ ] Quote and booking responses carry `covered_by_allowance` (name, units left after this one).
- [ ] Manage Products: allowance CRUD for a membership product goes through the generic table endpoints (allowed by 1.1's registration). A staff **Give one back** / **Add one** on a member goes through `POST /api/admin/people/<id>/allowance_adjustment` (manage_subscriptions).
- [ ] Endpoint tests, including another member can't read someone else's allowances.

#### 1.6 UI

- [ ] Manage Products ▸ a membership ▸ **Included each month** card: name, how many, what it can be spent on (product picker, units each).
- [ ] My Membership ▸ **Included this month**: "Personal training — 3 of 4 left, until December 31."
- [ ] Booking page and cart: "Included with your membership (3 left)" with the tick box; the price reads \$0.
- [ ] Staff ▸ a person: the same card, with **Add one** / **Give one back** and a required note.
- [ ] Memberships page and compare table: each tier's allowances listed under what it includes.
- [ ] `ServerAccess.mock` + specs for every changed component; `ServerAccessNetwork` mapping by hand (it drops fields it doesn't name).

#### 1.7 Walkthrough and gates

- [ ] Blank database: give a test membership "2 training sessions a month"; a member books two (both \$0, "1 left", then "0 left"); the third charges; cancelling one gives the use back; the test helper's billing run grants next month's two. Run in Playwright.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=*Allowance*` passes
- C3 *(command)* the latest walkthrough run's Expects all held
- C4 *(judge)* a member's My Membership and booking page say what's included and how many are left, in words a member understands, at 360 px and 1280 px
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Member caps, applications and a waitlist

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: none · depends on: nothing

#### 2.1 Schema

- [ ] `products.member_cap` (nullable; empty = no cap). It counts **seats**, since each seat uses provider hours. Each size has its own cap, and the Memberships card shows the total places left across sizes. (Couples Concierge is OQ-4.)
- [ ] `products.joins_by_application` (bool).
- [ ] `membership_applications`: `id`, `product_id`, `person_id`, `status` (`applied`, `invited`, `joined`, `waitlisted`, `declined`, `withdrawn`, `invitation_expired`), `answers_markdown` (goals, training background, injuries, preferred times), `staff_note`, `invited_us`, `invitation_expires_us`, `created_us`, `updated_us`.
- [ ] Studio setting `membership_invitation_days` (default 3): how long an invitation holds a place.
- [ ] Admin metadata as in 1.1.

#### 2.2 Table helpers

- [ ] `MembershipApplications` (DbCrud), and a count of seats taken per product (active, past-due-in-grace and paused memberships, plus live invitations).
- [ ] Tests.

#### 2.3 Business logic

- [ ] `MembershipCapHelper::SeatsLeft(product)`. `SubscriptionHelper::CreateSubscription` and `ChangeSubscriptionProduct` refuse a full product, unless the person holds a live invitation for it. A `joins_by_application` product refuses anyone without one.
- [ ] `MembershipApplicationHelper`: `Apply` (waitlisted if full), `Invite`, `Decline`, `Withdraw`, `ExpireInvitations` (a scheduled job), and when a place frees, an email to staff naming the next person on the waitlist. Staff invite by hand, since the consult comes first.
- [ ] Emails (`FormatString` templates, the shared mail layout, `NormalizeCrLf`, studio name in the subject): application received (to the applicant and to staff), invitation (with a link to join), place opened (to staff), invitation expiring tomorrow.
- [ ] Tests: the cap refuses the extra seat; an invitation holds a place and lets its holder through; an expired invitation frees the place; an upgrade into a full tier is refused; a couple's membership takes two seats.

#### 2.4 Endpoints

- [ ] Catalog products carry `seats_left` (only when capped) and `joins_by_application`.
- [ ] `POST /api/memberships/<product_id>/apply`, `GET /api/me/membership_applications`, `POST …/withdraw`.
- [ ] Staff: list, invite, decline and note (`manage_subscriptions`).
- [ ] The invitation expiry job is registered with the scheduler ([[Scheduled Jobs]]).
- [ ] Endpoint tests, including the ownership checks.

#### 2.5 UI

- [ ] Memberships card: "2 places left", **Apply** instead of **Subscribe** when the tier is by application, **Join the waitlist** when full.
- [ ] An application page (goals, background, injuries, preferred times), then a "We'll be in touch within 2 days" page.
- [ ] Staff: Manage ▸ **Applications** (by tier, status, oldest first; Invite, Decline, notes).
- [ ] The subscribe page accepts an invitation; My Account shows the application's status.
- [ ] Specs, mock, network mapping.

#### 2.6 Walkthrough and gates

- [ ] Blank database: cap a membership at 1 seat; member A joins; member B sees **Join the waitlist**; A cancels at month's end; staff get the email and invite B; B joins.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=*MembershipCap*:*MembershipApplication*` passes
- C3 *(command)* the latest walkthrough run's Expects all held
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Goal plans, assessments and progress

**Touches:** repos: knottyyoga · hot files: create_database.cpp (adds), make_database_info.cpp (adds), web_app.cpp (adds), ServerAccessNetwork (adds), app.routes.ts (adds) · migration: none · depends on: nothing (Phase 2 for the intake trigger)

This is the "Acrobat in a Box" engine. A Skill Sprint (section 3.1) is a **plan template**.

#### 3.1 Schema

- [ ] `goal_plan_templates`, with child rows for goals, milestones (name, target, week due) and homework (title, link, how often). A template is a Skill Sprint ("Press Handstand, 16 weeks").
- [ ] `goal_plans`: `id`, `person_id`, `coach_person_id`, `template_id` (nullable), `title`, `starts_on`, `ends_on`, `status` (`draft`, `active`, `finished`), `summary_markdown`.
- [ ] `goal_plan_goals`, `goal_plan_milestones` (`due_on`, `achieved_on`), `goal_plan_homework`.
- [ ] `goal_assessments` (`plan_id`, `assessed_on`, `coach_person_id`, `notes_markdown`) and `goal_assessment_measures` (`assessment_id`, `name` — "Freestanding handstand", `value`, `unit` — seconds, reps, cm from floor). A video or photo attaches through `table_item_photos` where it fits.
- [ ] Permission `coach_goal_plans` (framework permissions seed first: never hard-code ids).
- [ ] **Privacy:** injury and health notes are health information. Only the member, their coach and admins see a plan. These tables stay out of the generic CRUD endpoints for everyone but developers.

#### 3.2 Table helpers

- [ ] One per table, DbCrud. Tests.

#### 3.3 Business logic: `GoalPlanHelper` (`business_logic/coaching/`)

- [ ] `CreateFromTemplate(person, template, coach, startsOn)`: copies goals, milestones (due dates from the start) and homework.
- [ ] `RecordAssessment`, `MarkMilestone`, `ProgressSummary` (each measure, first vs latest, and the next retest date).
- [ ] A membership product gets `goal_plan_template_id` (nullable). When such a membership starts, a **draft** plan is made and the coach is emailed "book the intake."
- [ ] Access checks: member (own plan, read-only except homework ticks), coach (assigned plans), admin.
- [ ] Tests, including another member and an unassigned coach can't read the plan.

#### 3.4 Endpoints

- [ ] `GET /api/me/goal_plan`, `POST /api/me/goal_plan/homework/<id>/done` (a daily tick, for the homework log the guarantee in OQ-5 would need).
- [ ] Coach: plans list, plan detail, edit, record assessment, mark milestone. Admin: templates.
- [ ] Endpoint tests, including ownership.

#### 3.5 UI

- [ ] My Account ▸ **My Plan**: goals, milestones with ticks and due dates, next retest, today's homework with a **Done** tick, and a progress chart per measure.
- [ ] Staff ▸ a person ▸ **Plan**: edit, record an assessment (measures in a short form), mark milestones.
- [ ] Manage ▸ **Plan Templates** (the Sprints).
- [ ] Specs, mock, network mapping; mobile first (members will check homework on a phone).

#### 3.6 Walkthrough and gates

- [ ] Blank database: a template with two goals; a coach creates a plan from it for a member; records two assessments; the member sees their progress and ticks homework.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=*GoalPlan*` passes
- C3 *(command)* the latest walkthrough run's Expects all held
- C4 *(judge)* My Plan on a 360 px phone shows today's homework and the next milestone without scrolling past the fold
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 4 — Seed Elite, Concierge and the Skill Sprints

**Touches:** repos: knottyyoga · hot files: seed_app_data.cpp (adds) · migration: none · depends on: Phases 1–3, OQ-1, OQ-2, OQ-4

#### 4.1 Seed data (`database_helper/seed_app_data.cpp`)

- [ ] Permissions `elite_member` (implies Platinum's) and `concierge_member` (implies `elite_member`).
- [ ] Products: Elite, Concierge (and Couples Concierge if OQ-4 says yes) on one listing each, with prices from OQ-1, caps from OQ-2, `joins_by_application` on Concierge.
- [ ] Bookable services: **Personal Training (60 min)**, **Assisted Stretch (60 min)** (if OQ-6 clears it), **Intake Consult (30 min)**.
- [ ] Allowances per section 2.
- [ ] \$0 tier prices for Concierge on spa and specialty products; booking windows for both tiers.
- [ ] A **Members' Evening** event product visible to Platinum and up.
- [ ] Plan templates for the five Sprints in 3.1 (goals, milestones, homework titles; links blank until the videos exist).
- [ ] Tests in the seed's test file, asserting through the production readers (catalog, allowances, `GetEffectivePermissionIds`), not the tables.

#### 4.2 Walkthrough

- [ ] Blank database, reinstalled: the Memberships page shows Elite and Concierge with their allowances and places left; a test account applies for Concierge, staff invite, the account joins, books a training session at \$0, and a draft plan exists.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* the latest walkthrough run's Expects all held
- C3 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 5 — Standing weekly slot paid from the allowance

**Touches:** repos: knottyyoga · hot files: none beyond VAMP Phase 10's · migration: none · depends on: VAMP Phase 10, Phase 1

- [ ] 5.1 `ServiceBookingSeriesHelper` charging (VAMP 10.3): when the member has an allowance for the product, each date spends one use at the time it would have been charged, and only charges a card when the allowance is used up. Tests.
- [ ] 5.2 The series preview shows which dates the allowance covers. Specs.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `knottyyoga_tests --gtest_filter=*ServiceBookingSeries*Allowance*` passes
- C3 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 6 — Video form checks (sketch)

**Touches:** repos: knottyyoga · depends on: video upload from [[Video Streaming Platform]], Phase 3

- [ ] 6.1 A member uploads a clip against a homework item; the coach replies in writing or with a voice note; replies are due within a studio-set number of hours (default 24).
- [ ] 6.2 An allowance-style limit per tier (Concierge: 3 a week), reusing Phase 1.
- [ ] 6.3 Planned in detail once the video plan's upload phase is built.

**Done when** (agentic development plan, D17)
- C1 *(judge)* this phase has been expanded into numbered steps with tests and its own Done when block before any code is written

# Open questions

- **OQ-1. Prices.** I recommend Elite **\$1,000** and Concierge **\$2,400**, with founding rates of **\$800** and **\$1,800** locked for 12 months for the first members (section 1). What prices do you want, and how many founding places per tier?
- **OQ-2. Starting caps.** I recommend Elite **8** and Concierge **4** while it's you and Caleb (about 22 provider hours a week). What caps do you want?
- **OQ-3. Concierge commitment.** A 3-month minimum, a \$500 onboarding fee credited back in month 4, or neither (section 4.5)?
- **OQ-4. Couples Concierge.** Offer it at launch? At about 1.7× (\$4,000)?
- **OQ-5. Results guarantee.** Offer "hit your milestone or we keep coaching free," conditional on 90% attendance and logged homework (section 3.7)? If yes, Phase 3's homework log becomes required, not optional.
- **OQ-6. Assisted stretching.** Who would deliver it, and have you confirmed what a non-LMT may do in Washington (section 3.5)? Until then, the weekly Concierge slot is massage only.
- **OQ-7. Longevity track.** Build a plan template set for older clients now, or wait until the spa and massage side opens (section 3.12)?
- **OQ-8. Pausing.** Allow one pause a year of up to 4 weeks for the top tiers, keeping their place (section 4.3)? Pausing needs its own small phase if yes.
- **OQ-9. Sales tax.** Ask your accountant whether the training part of a bundle needs to be split out on the receipt (section 4.6). The answer decides whether Phase 1's \$0 lines need a tax category.
- **OQ-10. Skill Sprints on their own.** Sell Sprints as standalone 12-week programs (about \$3,000–4,500, paid up front) as well as inside Concierge (section 3.1)? If yes, it's a class series or bundle product plus a plan template, with no new code beyond Phases 1–3.