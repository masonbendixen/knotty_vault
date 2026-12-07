---
Category: Claude
Status: Waiting for review
Stream: Beta feedback Phase 14 (on master, uncommitted)
Recorded: 12/7/2026
---
# Beta feedback Phase 14 — Verification

This packet has three parts:
- the recording of the one walkthrough that covers every phase, **Testing everything locally (14.3)** in *Beta feedback*;
- screenshots of the steps worth a look, including the four things the walkthrough caught;
- what I did and why.

Write anything you'd like different under **Anything you'd like different?**

## The recording

One run of all sixteen Parts, A to P, took about 14 minutes on 12/7, 05:06–05:20. It used a blank scratch database and the server built at honuware **`b4da168`**, the same code you'd commit, and started after the doc's last edit. **972 checks, all passing**: every Expect, word for word. The 37 lines about pictures and colours were screenshotted and looked at.

Playwright records each window separately, so there are two videos. This one has no captions; the step numbers are in the screenshots' names below.

Your window (the admin, and Mason2 in Part G):

![[Claude/Review/media/beta-p14/p14-1-yours.mp4]]

The private window (a visitor who becomes Kit, and Caleb in Part O):

![[Claude/Review/media/beta-p14/p14-4-private.mp4]]

## Screenshots

| | |
|---|---|
| ![[Claude/Review/media/beta-p14/01-A1-private.png]] A1: the home page, signed out | ![[Claude/Review/media/beta-p14/02-A16-private.png]] A16: **Classes**, three "Prerequisite needed" |
| ![[Claude/Review/media/beta-p14/03-A21-private.png]] A21: Memberships, the laurels | ![[Claude/Review/media/beta-p14/04-B11-private.png]] B11: "Invalid card data." |
| ![[Claude/Review/media/beta-p14/05-C16-yours.png]] C16: pricing, product names as links | ![[Claude/Review/media/beta-p14/06-D10-private.png]] D10: **fixed**, "6:00 PM - 7:00 PM" |
| ![[Claude/Review/media/beta-p14/07-E7-yours.png]] E7: your membership | ![[Claude/Review/media/beta-p14/08-F9-private.png]] F9: **fixed**, "Decline (VISA ...0002)" and Square's decline |
| ![[Claude/Review/media/beta-p14/09-F12-private.png]] F12: Change Payment Method | ![[Claude/Review/media/beta-p14/10-F14-private.png]] F14: the upgrade's confirm |
| ![[Claude/Review/media/beta-p14/11-G11-private.png]] G11: seats by invitation | ![[Claude/Review/media/beta-p14/12-H15-yours.png]] H15: after the billing run, January |
| ![[Claude/Review/media/beta-p14/13-H16-private.png]] H16: **fixed**, Kit's "Through Jan 31, 2027" | ![[Claude/Review/media/beta-p14/14-I15-private.png]] I15: My Bookings, **fixed** times |
| ![[Claude/Review/media/beta-p14/15-J8-private.png]] J8: shared listings | ![[Claude/Review/media/beta-p14/16-K13-private.png]] K13: the week planned |
| ![[Claude/Review/media/beta-p14/17-L11-private.png]] L11: the new class picture | ![[Claude/Review/media/beta-p14/18-M12-yours.png]] M12: exceptions |
| ![[Claude/Review/media/beta-p14/19-N1-private.png]] N1: Cancel Membership | ![[Claude/Review/media/beta-p14/20-O2-yours.png]] O2: Manage Data's **Listings** |
| ![[Claude/Review/media/beta-p14/21-P4-yours.png]] P4: Change Password | |

## What I did and why

**14.1, the gates.** Every suite on Windows and Linux, the full mobile audit at all seven sizes, `pay-once` and Back/Forward, and `@honuware/ui`. The audit caught that the stand-in admin used in tests couldn't open Manage Data after Phase 12; it now holds the Developer role, as the blank database's admin does.

**14.2, end to end.** 82 scripted checks against a real server, plus a rehearsal of Phase 15's reinstall on the Linux Release build. Two bugs fixed:
- A card Square declines with its general code answered "An unexpected error occurred". Every decline now reads as a decline.
- honuware's security headers threw away the `Vary` the site's cached answers need. Fixed in honuware `b4da168` and pinned in both apps.

**14.3, one walkthrough for everything.** Sixteen Parts, 243 steps, transcribed literally into Playwright. Where the site was right and the draft wasn't, the draft now says what the site shows: exact labels, **Add a Card**, the **Card** list's wording, and so on. Where the site was wrong, I fixed the site:
1. **Times had a leading zero** ("06:00 PM") on event cards and My Bookings. Now "6:00 PM".
2. **A card ending 0002 showed as "…2".** The server sent the digits as a number. Any real card whose last four start with 0 would have shown the same way.
3. **Kit's seat read "Through Dec 31" after your renewal was charged,** while your My Membership showed January. The Sharing page now follows the seat into a month that's already paid.
4. **A console error** when picking a permission for a class's requirements. Nothing showed on the page.

The walkthrough runs at desktop size only, so after these fixes I reran the full mobile audit: every route at all seven sizes, from a 320 px phone to desktop. **1501 passed.** The only 2 failures are the known staff-table bug on a phone, the same as in 14.1. The staff table on a session card sticks out past the card: Staff ▸ My Sessions and Manage ▸ Event Sessions, open since 5.11.

**Then that's fixed too (you asked).** Both of the card's tables now scroll sideways inside the card on a phone. In the staff table, the **Edit** and **Remove** buttons moved to the end of each row, so the name stays put while you scroll. The mobile audit is now **1503 passed, none failed**. Angular: 5352 on Windows and on Linux.

**Choices I made without asking:**
- **No migration work**, as you said: the second beta and the real release each start from a new database.
- The walkthrough leaves out what the automated tests already cover (the list is at its top), so a hand run stays one sitting.

**Noticed, not changed:** Manage Data's links under **Products** list "Product Add-Ons" twice, and one confirmation email's subject goes out as raw UTF-8 (mail clients show it fine).

## Anything you'd like different?

