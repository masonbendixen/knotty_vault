---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/11/2026
Version: 0.1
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

- **Both new tiers are underpriced for the hours they sell.** Take Platinum's \$300 out and Elite's \$800 pays about \$94 per provider hour; Concierge at \$1,500 pays about \$92. Your own rack rates are \$100 for an hour of personal training and \$160 for a massage, so the new tiers sell your hours more cheaply than a walk-in pays. I'd price Elite at **\$1,000** and Concierge at **\$2,400**, and offer your numbers (\$800 / \$1,800) as a **founding-member rate**, locked for 12 months, for the first few who join (section 1).
- **One arithmetic slip:** Concierge's "\$216,000 gross" is 10 members at \$1,800 a month, not \$1,500. At \$1,500 the gross is \$180,000 and the net after provider pay is about \$76,000 (section 1.2).
- **Capacity is the real limit, not demand.** Ten Elite plus ten Concierge members is about 42 provider hours a week, including about 12 massages a week. That's on top of teaching and running the studio, with you and Caleb as the only providers. Start with **Elite 8 and Concierge 4** and raise the caps as you hire (section 1.3).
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
- **Suggested starting caps:** Elite **8**, Concierge **4** (about 22 provider hours a week). Raise each cap as you hire a trainer or a massage therapist. The cap is a setting on the product, not a promise (section 6).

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

<!-- SECTION 5 AND 6 PENDING -->

# Open questions

<!-- OPEN QUESTIONS PENDING -->