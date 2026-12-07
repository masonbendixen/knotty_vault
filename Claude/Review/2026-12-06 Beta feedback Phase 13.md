---
Category: Claude
Status: Waiting for review
Stream: Beta feedback Phase 13 (on master, uncommitted)
Recorded: 12/6/2026
---
# Beta feedback Phase 13 — Search engines and the first page

This packet has three parts:
- a recording of **Testing Phase 13 locally** (in *Beta feedback*);
- a screenshot of every step, with what it should show;
- what I did and why.

Watch the recording and flip through the screenshots. Write anything you'd like different under **Anything you'd like different?**

## The recording

The whole walkthrough runs about a minute and three-quarters: Parts A to D as written. A recording has no tab bar, so each step's caption at the bottom left says what the **tab** reads. The red dot is the mouse.

![[Claude/Review/media/beta-p13/p13-walkthrough.mp4]]

Recorded on 12/6 against a blank scratch database, with the server built at honuware **`a3fd7ef`**: the same code you'd commit. That's 51 checks, all passing. They cover every Expect, word for word, plus Part D's contents, and ran after the doc's last edit.

## What I did and why

**13.1 Each page has its own name** (honuware `a3fd7ef`, knottyyoga):
- **In the tab.**
  - Each public page reads "*page* | *the site's title*", the home page has the site's title alone, and your own pages keep the site's title.
  - The page names are the menu's own words: Get Started, About Knotty Yoga, All Classes, Memberships, Sign In.
  - Classes, instructors, products and providers use their own names.
- **For search engines and link previews.** In production the server already sends each page (9.4). Its `<title>`, description and preview tags (picture, address) are now that page's own, so a shared class link previews as that class.
  - Angular sets the same tags as you move around, from one new public route, so the two never disagree.
- **`/robots.txt`** keeps search engines out of the signed-in pages, Manage, the cart and checkout, and the booking pages. It points them at the sitemap.
- **`/sitemap.xml`** lists the home page, the public pages, every active class, every instructor and every provider, all on the site's address. It updates itself as classes and instructors come and go.

**Choices I made without asking:**
- **About's title names the studio** ("About Knotty Yoga"), the way the menu does. It comes from the studio's name, so another studio gets its own name there.
- **Sign In and Create an account** use the site's own description and aren't in the sitemap: nobody searches for a sign-in page.
- **The renewal links' Memberships page** (`/shop/subscriptions`) is named **Memberships** too, but isn't in the sitemap. One listing of the same memberships is enough.
- **CommunityFinder** is pinned to `a3fd7ef` too. It doesn't list its own pages yet, so its robots.txt allows everything and its sitemap is empty, which is harmless. Giving it a page list is its own small job.
- **After the next deploy**, check that /robots.txt and /sitemap.xml come back through CloudFront. If you like, submit the sitemap in Google Search Console. Both are in Phase 15's checklist.

## Found while recording it

Nothing: every step read as written on the first run, once the script found the **Browser tab title** box.

## Anything you'd like different?

Write each under its Part, or here. I'll apply them and note what changed, with new screenshots where you can see it.

- [ ] 

## Step by step

### Part A: page names, signed out (13.1)

**1. The site.** Expect **Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/01-A1-home.png]]

**2. Get Started.** Expect **Get Started | Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/02-A2-get-started.png]]

**5. Caleb Ault.** Expect **Caleb Ault | Knotty Yoga Fitness Studio**. Steps 3 and 4, About and Instructors, are in the recording.
![[Claude/Review/media/beta-p13/03-A5-instructor.png]]

**7. Beginner Knotty Yoga.** Expect **Beginner Knotty Yoga | Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/04-A7-class.png]]

**9. Memberships**, the last of the four. Expect **Memberships | Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/05-A9-memberships.png]]

**10. Sign In.** Expect **Sign In | Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/06-A10-sign-in.png]]

### Part B: signed in (13.1)

**2. Classes.** Expect **Classes | Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/07-B2-classes.png]]

**3. Profile.** Expect **Knotty Yoga Fitness Studio**.
![[Claude/Review/media/beta-p13/08-B3-profile.png]]

### Part C: the site's title (13.1)

**2. Saved.** Expect "Saved. Your site is using these changes now." and **Knotty Yoga Studio** at once.
![[Claude/Review/media/beta-p13/09-C2-saved.png]]

**3. Events.** Expect **Events | Knotty Yoga Studio**.
![[Claude/Review/media/beta-p13/10-C3-events.png]]

### Part D: what search engines and link previews read (13.1, shown by Playwright)

**A class page's source.** The class's own title, description, picture and address, before any JavaScript runs.
![[Claude/Review/media/beta-p13/11-D1-class-source.png]]

**robots.txt.**
![[Claude/Review/media/beta-p13/12-D2-robots.png]]

**sitemap.xml.** On the blank database it lists 27 addresses: the home page, 14 public pages, 6 classes, 5 instructors and 1 provider.
![[Claude/Review/media/beta-p13/13-D3-sitemap.png]]

The addresses say `localhost:4200` because that's the blank database's site address. In production it's your domain.

## Gates

All on 12/6, after the last change:
- **honuware** `a3fd7ef`: 2119 on Windows and Linux; GitHub CI green.
- **knottyyoga server**, pinned to `a3fd7ef`: 6347 on Windows and Linux. All four programs built on both, and the build cloned exactly `a3fd7ef`.
- **CommunityFinder server**, pinned to `a3fd7ef`: 2874 on Windows and Linux. All four programs built on both, and the build cloned exactly `a3fd7ef`.
- **knottyyoga `ui\`**: 5344 on Windows and Linux; lint and `ng build` clean.
- **The walkthrough**: 51 of 51 checks, on a blank database.
