---
Category: Claude
Status: Waiting for review
Stream: Beta feedback Phase 11 (on master, uncommitted; not a branch yet)
Recorded: 12/6/2026
---
# Beta feedback Phase 11 — Manage Products for running the business

The first review packet, made by hand ahead of *Better using Claude for Agentic development* Phase 3: a recording of the whole walkthrough, a screenshot of every step with what it should show, and what I did and why. Instead of rebuilding and clicking through, watch the recording and flip through the screenshots; write anything you'd like different under **Anything you'd like different?**

## The recording

The whole walkthrough, about four minutes: **Testing Phase 11 locally** Parts A to H as written, in your window and Kit's, then Part I, which shows 11.3 working. Each step's caption is at the bottom left, and the red dot is the mouse.

![[Claude/Review/media/beta-p11/p11-walkthrough.mp4]]

Recorded on 12/6 against a blank scratch database, the server built at honuware **`a169840`** and `ui\` with `@honuware/ui` **0.6.0**: the same code you'd commit. 73 checks, all passing: Parts A to H's 67 Expects, word for word, and Part I's six.

Money and dates are December 6's: *X* = \$134.19 (26 of 31 days), *U* = \$33.55, the workshop on Dec 13, Kit's planned class on Sunday Dec 13 (the trend week of Dec 7).

## What I did and why

**Phase 11** (built 12/5, v0.23; details under each item in *Beta feedback*):
- **11.1** Manage Products opens with a **Business Overview**: members, what memberships bill a month, revenue, next month, class fill, revenue by month, and the slots usually under 40% or usually full.
- **11.2** The tiles in six headed groups, each alphabetical, each tile shown only to people who can use it.
- **11.3** You stay signed in: the session running out mid-visit, two tabs at once, and a blip at start-up (Part I). Released 12/6 as honuware `a169840` and `@honuware/ui` 0.6.0.
- **11.4** Attendance Templates finds anyone, with a plan or without.
- **11.5** Instructors can add a visiting teacher, and **New Workshop** puts a one-off class on sale in one form.
- **11.6** Pricing Overview says what its columns are.
- **11.8** Enrollment Trends and the Open-Seat Heatmap look forward too.
- **11.9** Staff change a member's membership the way the member does.
- **11.10** **Duplicate** copies a service whole.

**Choices I made without asking:**
- **No capacity, no percentage.** When no class has a capacity, the Classes card shows **—** and says how to set one, instead of "0%". Your classes have no capacities, so the fill figures and the Open-Seat Heatmap stay empty until they do: that's **OQ-58**, still open. Easy to change.
- **Enrollment Trends counts classes without a capacity**; the Heatmap doesn't, since it's about open seats. Easy to change.
- **The 30-second grace** for a second tab's remember-me token (11.3). Long enough for two tabs restoring at once, short enough that a stolen old token is of little use. One constant (`kDeviceTokenRotationGraceMicros`).
- **One retry, a second later,** when the server doesn't answer at start-up (11.3); a 401 is never retried. One constant (`STARTUP_RETRY_DELAY_MS`).
- **0.6.0, not 0.5.2**, because the library gained exports.

**Since 12/5:** honuware `a169840` is pinned in both apps and `@honuware/ui` 0.6.0 installed in both (gates below).

## Found while recording it

- [ ] **The session running out on a Manage Products list isn't recovered.** Pages that read a members-only table through the generic table endpoints (Memberships, and other Manage Products lists built the same way) get **400** "Table(…) is not an allowed table" when signed out, not 401, so 11.3's restore never starts: the page says "Failed to load memberships" (Part I, the "found" step, screenshot 41). Pages with their own endpoints, like Enrollment Trends, do recover (step 2).
  - Proposed fix, in honuware: a signed-out request for a table that isn't public answers **401**, so the restore starts; a signed-in one without access keeps its 400. Tests on the endpoint helper and the generic endpoints. It needs another honuware push and pin bump, so I haven't started it; it's **11.11** in *Beta feedback*.

## Anything you'd like different?

Write each under its Part, or here. I'll apply them and note what changed, with new screenshots where you can see it.

- [ ] 

## Step by step

### Part A: Manage Products before any sales (11.1, 11.2). Your window.
![[Claude/Review/media/beta-p11/p11-part-A.mp4]]

**2. Admin ▸ Manage Products.** Expect **Business Overview**: Members 0, Monthly memberships \$0.00, Revenue \$0.00, Next month \$0.00, Classes **—** with how to set a capacity; twelve months with no bars; both slot lists "Shown once a class has a capacity."
![[Claude/Review/media/beta-p11/01-A2-overview.png]]

**3. Scroll down.** Expect six headed groups, each in alphabetical order.
![[Claude/Review/media/beta-p11/02-A3-groups.png]]

### Part B: a visiting teacher, and a workshop with them (11.5). Your window.
![[Claude/Review/media/beta-p11/p11-part-B.mp4]]

**1. Instructors ▸ Add instructor.** Expect **Someone new** chosen, the hint about a visiting teacher, then First name, Last name, Email, Bio, Photo and **Create**.
![[Claude/Review/media/beta-p11/03-B1-add-instructor.png]]

**2. Nadia Visitor, Create.** Expect in green: "Added Nadia Visitor. We've emailed nadia.visitor@example.com a link to set a password." She's in the list.
![[Claude/Review/media/beta-p11/04-B2-added.png]]

**3. New Workshop.** Expect its intro, "Visiting teacher? Add them under Instructors first.", and "Still needed: a title, a date, a room, an instructor and a price." with **Save** greyed out.
![[Claude/Review/media/beta-p11/05-B3-new-workshop.png]]

**4. Fill it in.** Expect Nadia among the instructors, Capacity 12, and **Save** ready.
![[Claude/Review/media/beta-p11/06-B4-filled.png]]

**5. Save.** Expect **Book Event**: Partner Acro Intensive, Dec 13, 10:00 AM - 12:00 PM, Main Gym, "12 of 12 spots remaining", Total \$45.00.
![[Claude/Review/media/beta-p11/07-B5-workshop-page.png]]

**6. Events.** Expect Partner Acro Intensive with \$45.00 and **Book Now**.
![[Claude/Review/media/beta-p11/08-B6-events.png]]

### Part C: Pricing Overview (11.6). Your window.
![[Claude/Review/media/beta-p11/p11-part-C.mp4]]

**1. Pricing Overview.** Expect the intro with **Standard** in bold, columns Standard (everyone), Gold member, Platinum fitness, Silver member, and the workshop at \$45.00 under Standard.
![[Claude/Review/media/beta-p11/09-C1-pricing.png]]

**2. By Schedule.** Expect the same intro and columns under **2026 Standard Pricing**.
![[Claude/Review/media/beta-p11/10-C2-by-schedule.png]]

### Part D: Kit buys a membership and plans a class (11.1, 11.8). Kit's window.
![[Claude/Review/media/beta-p11/p11-part-D.mp4]]

**2. Silver, Subscribe.** Expect **Start today**: "\$134.19 today for the rest of December, then \$160.00 on the 1st of each month."
![[Claude/Review/media/beta-p11/11-D2-subscribe.png]]

**3. Card, Subscribe & pay.** Expect **Membership Created!** and "Your first payment of \$134.19 has been processed."
![[Claude/Review/media/beta-p11/12-D3-created.png]]

**4. Classes ▸ Next week.** Expect **Classes I can take**, every class **Not planned**, "Tap to plan".
![[Claude/Review/media/beta-p11/13-D4-next-week.png]]

**5. Beginner Knotty Yoga on Sunday.** Expect **Going**, "Planned".
![[Claude/Review/media/beta-p11/14-D5-going.png]]

### Part E: the overview after a sale, and changing Kit's membership (11.1, 11.9). Your window, then Kit's.
![[Claude/Review/media/beta-p11/p11-part-E1-E10.mp4]]

**1. Manage Products.** Expect Members 1 (Silver 1), Monthly \$160.00, Revenue \$134.19, Next month \$160.00, one bar over Dec.
![[Claude/Review/media/beta-p11/15-E1-overview-after-sale.png]]

**2. Memberships.** Expect one row: Kit, Silver, Active, Dec 6 – Dec 31, next billing Jan 1, card on file Yes.
![[Claude/Review/media/beta-p11/16-E2-memberships.png]]

**3. The membership.** Expect Active, Card on File "VISA ••••1111", **Change membership**.
![[Claude/Review/media/beta-p11/17-E3-detail.png]]

**4. Change membership.** Expect every other tier, each with today's cost (Gold: "Upgrade — \$33.55 today, then \$200.00 a month"), and **Never mind**.
![[Claude/Review/media/beta-p11/18-E4-panel.png]]

**5. Gold ▸ Choose.** Expect "We'll charge \$33.55 to Kit's VISA ••••1111 today for the 26 days left in this month…", **Confirm**, **Back**.
![[Claude/Review/media/beta-p11/19-E5-confirm-upgrade.png]]

**6. Confirm.** Expect Gold, Active, and in green "Kit is now on Knotty Yoga Gold Membership. We charged \$33.55."
![[Claude/Review/media/beta-p11/20-E6-upgraded.png]]

**7. Change membership again.** Expect Silver first, "Switch on Jan 1, 2027, then \$160.00 a month"; no Gold.
![[Claude/Review/media/beta-p11/21-E7-panel-on-gold.png]]

**8. Silver ▸ Choose.** Expect "Kit keeps Knotty Yoga Gold Membership until Dec 31, 2026. … Nothing is charged today."
![[Claude/Review/media/beta-p11/22-E8-confirm-switch.png]]

**9. Confirm.** Expect the green notice, then one blue sentence "Changing to **Knotty Yoga Silver Membership from Jan 1, 2027**.", and the Cancel Reason.
![[Claude/Review/media/beta-p11/23-E9-switching.png]]

**10. Manage Products.** Expect Members 1 under Gold, Monthly \$200.00, Revenue \$167.74, Next month \$160.00.
![[Claude/Review/media/beta-p11/24-E10-overview-after-change.png]]

**11. Kit's window, My Membership.** Expect Gold, Active, and the same blue sentence.
![[Claude/Review/media/beta-p11/p11-part-E11.mp4]]
![[Claude/Review/media/beta-p11/25-E11-my-membership.png]]

### Part F: Attendance Templates (11.4). Your window.
![[Claude/Review/media/beta-p11/p11-part-F.mp4]]

**1.** Expect the intro, **Search by name or email**, and Kit Williams, "No classes yet".
![[Claude/Review/media/beta-p11/26-F1-attendance.png]]

**2. Kit Will.** Expect Kit Williams again.
![[Claude/Review/media/beta-p11/27-F2-kit-will.png]]

**3. Nadia.** Expect Nadia Visitor, "No plan yet".
![[Claude/Review/media/beta-p11/28-F3-nadia.png]]

**4. Nadia Visitor.** Expect her empty plan: "No membership or role lets Nadia Visitor plan a weekly class.", Exceptions "None."
![[Claude/Review/media/beta-p11/29-F4-nadia-plan.png]]

**5. Back to the list.** Expect the search still showing Nadia.
![[Claude/Review/media/beta-p11/30-F5-back.png]]

### Part G: reports that look forward (11.8). Your window.
![[Claude/Review/media/beta-p11/p11-part-G.mp4]]

**1. Enrollment Trends.** Expect the Reports row, "Each class's weeks so far: the people checked in.", Last 12 weeks, "No classes in this range."
![[Claude/Review/media/beta-p11/31-G1-trends.png]]

**2. Range.** Expect five Last ranges and **Next 4 weeks**, **Next 8 weeks**.
![[Claude/Review/media/beta-p11/32-G2-ranges.png]]

**3. Next 4 weeks.** Expect a row of bars per class, weeks labelled by their Monday; Beginner Knotty Yoga reads 1 in the week of Dec 7, everything else 0.
![[Claude/Review/media/beta-p11/33-G3-next-4.png]]

**4. Open-Seat Heatmap, Next 4 weeks.** Expect the forward intro and "No weekly classes with seats in these weeks." (OQ-58).
![[Claude/Review/media/beta-p11/34-G4-heatmap.png]]

### Part H: Duplicate a bookable service (11.10). Your window.
![[Claude/Review/media/beta-p11/p11-part-H.mp4]]

**1. Products ▸ Massage.** Note its cancellation policy, Provider Type, Required Room Type, three lengths and prices, and the 7-day booking window.
![[Claude/Review/media/beta-p11/35-H1-massage.png]]

**2. Duplicate.** Expect **Massage (Copy)**, inactive, with all of step 1.
![[Claude/Review/media/beta-p11/36-H2-copy.png]]

**3. Products.** Expect no Massage (Copy).
![[Claude/Review/media/beta-p11/37-H3-products.png]]

**4. Show Inactive.** Expect Massage (Copy), `massage_copy`, under Massage, marked inactive.
![[Claude/Review/media/beta-p11/38-H4-show-inactive.png]]

### Part I: staying signed in (11.3). Shown by Playwright, not a hand step.
Playwright does what you can't on cue: deletes a cookie, reloads two tabs at the same moment, makes one server answer fail.
![[Claude/Review/media/beta-p11/p11-part-I.mp4]]

**1. Sign in with Remember Me, open Manage Products.**
![[Claude/Review/media/beta-p11/39-I1-signed-in.png]]

**2. The session runs out mid-visit; click Enrollment Trends.** Expect the page, still signed in: its request got a 401, one `/api/remember` restored the session, and the request was sent again.
![[Claude/Review/media/beta-p11/40-I2-session-ran-out.png]]

**Found:** the same on **Memberships** says "Failed to load memberships" (above, *Found while recording it*).
![[Claude/Review/media/beta-p11/41-I2b-found-memberships.png]]

**3. Two tabs reload at once with the same Remember Me cookie.** Expect both signed in. Before 11.3 the slower one was signed out.
![[Claude/Review/media/beta-p11/42-I3-second-tab.png]]
![[Claude/Review/media/beta-p11/43-I3-first-tab.png]]

**4. The server's first answer at start-up fails (503).** Expect still signed in: it asked again a second later.
![[Claude/Review/media/beta-p11/44-I4-blip.png]]

**5. Both cookies gone, open Manage Products.** Expect **Log In**, remembering the page.
![[Claude/Review/media/beta-p11/45-I5-log-in.png]]

**6. Sign in again.** Expect Manage Products.
![[Claude/Review/media/beta-p11/46-I6-back.png]]

## Gates

At honuware **`a169840`**, `@honuware/ui` **0.6.0**:
- knottyyoga C++: **6,272** on Windows and on Linux (all four programs built on Linux).
- CommunityFinder C++: **2,813** on Windows and on Linux (both programs built on Linux).
- knottyyoga `ui\`: **5,320** on Windows and on Linux (Linux with the published 0.6.0); lint and `ng build` clean.
- CommunityFinder `ui\`: **733** on Windows and on Linux; `ng build` clean.

## Try it yourself

Only what a recording can't show:
- **Your own database needs honuware's migration 0005** (11.3's two columns). Until it has them, Remember Me can't sign you back in. Run **knottyyoga_database_helper** with `--migrate`, or `--recreate_database` as the walkthrough's setup does.
- Payments are Square's sandbox, and the set-password email to Nadia isn't sent locally.

## Sign-off

- [ ] Approved. *(Ticking it is your go-ahead to commit; once streams exist, it's mine to merge.)*
