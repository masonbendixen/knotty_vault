---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 11/19/2026
Version: 0.6.1
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

I put the website with largely full functionality up with the Square sandbox and had my students try it. I'd like to take this feedback and have you convert it into a plan. I note higher priority items in comments.

Her is my feedback from my student Thomas Potthast. He's an M2 manager at Microsoft and has extensive feedback and his comments should be high priority.

Overall: functionality is all there, but it feels like I am managing database tables instead of going through user journeys. The most critical issue I found: It is far too easy to be repeatedly charged and end up with multiple subscriptions. Sharing and setting up a couple's membership is also complex and unfriendly. Besides these, the biggest opportunity I see is revamping user flows. Right now, I would be concerned about conversion from views to sign-ups.  

User Experience 

 Sign Up 

- Ideally the intro workshop button takes you to something filtered specifically to intro workshops. I would also consider a call to action for intros specifically, where if none are scheduled you give them a message to email and set something up.  
    

- I would suggest slightly expanding the textual description for the memberships. There are enough options on the page that it might be best to more explicitly call out the differences between silver and gold. Likewise, you may want to give an option to say if they are looking for membership for one, two, or family. That both lets you reduce the options on the page and gives you an opportunity to explicitly say couples and family membership are discounted. 
    

- Once the account is created, the homepage prompts you to plan your week. Going to it shows no eligible classes, because you don't have a membership. I would make the messaging clearer when there is no membership at all (and explicitly surface intro workshops), and give a clearer funnel for a membership. It's actually pretty tricky to get from that page to a membership sign up. 
    

- If I don't have a membership, that should be the top thing on the my account page. Likewise, I would recommend thinking about the list order for My Account based on user jobs. I likely want to use that page to sign up for new classes, pay or upgrade my membership, or see which workshops are coming up. Those should be easy to find.  
    

- The title to manage my membership should be "My Membership" (with a clear call out of I don't have one). My subscription took three scans through the list to figure out that was where I change my membership. 
    

- "My subscriptions" as a page title has the same issue. There's also an unnecessary click in the empty state on that page. If I don't have a membership, your goal is to minimize the amount of thinking I need to do in order to get one. Every click is a funnel dropoff. 
    

- I accidentally hit back and ended up on the purchase page again. I then accidentally hit the button to re-purchase. It looks like it would have charged me twice (two emailed receipts). I would make sure you have a transaction id assigned the first time and make sure that purchases can only happen once. Second submit should not charge. 
    

- It's way too easy to end up paying for the same membership twice. Membership when I am logged in should show me my current level and an option to change, not the non-membership checkout flow. 
    

Sharing /  Membership 

- I like that signing up for a couple's membership immediately prompts me to add the second person. However, the ux is wonky. It shows 1/2 seats assigned (presumably to me), but also a button that says assign to me. I would make it clearer that one is assigned to me and I am assigning the other. The sharing flow also has a ton of steps 
    

- There are no links in the email I send someone to share with them. The most important thing in that mail is making it easy for the person I am sharing with to create an account. Right now the email doesn't even have a URL.  
    

- When Bri created her account, she couldn't find the sharing request. Ideally this would have been embedded in a link in the email that she could click once, sign up/in, and then immediately be prompted to accept or deny the request. This was not a smooth flow.  
    

- I do not enjoy how separated the "sharing permissions" and "sharing membership" experiences are. It feels like I am managing database tables, not planning gym time with my wife. 
    

- There isn't a way to convert a silver membership to a gold one. It looks like it is cancel and re sign up. There needs to be an upsell/upgrade flow. 
    

Registering for Classes 

-  On the class detail page, I would suggest explicitly reinforcing that the one of goals of beginner (or regular) knotty yoga classes is to help you meet the prerequisites for the other classes. In that vein, it might be worth ordering the classes by requirement (or another way to make it immediately clear what is appropriate at each level of fitness). Right now if you have no baseline it seems confusing. 
    

-  I find it very frustrating that the entire schedule reloads when I selected one item in "My weekly plan". I want only that item to update. My intent is to quickly tap the classes I am planning on attending. 
    

-  The sign up page seems to only filter by day. It shows me classes that already happened today. It should filter by time as well.  
    

- The page that shows classes ("Our Classes") lets me sign up for classes that are already in my weekly schedule - despite it showing under "My Schedule". It should reflect that I am already planning on attending. 
    

-  Going to the aerial rope page and clicking through to scheduling led to a surprisingly slow loading experience for the class list. 
    

UI Polish 

- The favicon appears to be the default Angular one 
    

- Footer gets cutoff by the bottom bar on Android. Scrolling up then down fixes it 
    

- Get started button always seems to take me to the bottom of the list (past step 7) 
    

- I ended up with three memberships. It should not be this easy to accidentally do so.  
    

- The loading icon pushes the word processing down to the next line on mobile when you check out. It should stay on the same line.  
    

- I do not think people want to see the underscores in the tags on my subscriptions (gold_member, silver_member).  
    

- In your bio, I would suggest better emphasizing your own teaching and training experience. To me it drastically undersells your experience, and most readers have no idea who Ana forrest is. Beth's is a great example to follow.  
    

- For me, Gifford's bio also somewhat undersells his abilities.  
    

- It isn't really clear what favorite instructors does. I would expect to see their upcoming classes or another action, vs just seeing the list.  
    

- Change password seems to duplicate the wrong field. I am not sure if I expect to have to enter the old password at all since I am already logged in, but I definitely do not expect to do so twice. I expect the old password at most once and the new one twice.  
    

Admin Experience 

Enormous functionality, but I would personally want a clearer dashboard that gives me an overview of how the business is running – number of memberships, forecasted monthly revenue, last month's revenue, class utilization, classes that are commonly underutilized or usually at capacity. This is information that lets me make decisions. Right now the experiences are powerful but expose all the complexity from the start.  

Manage Data 

- Manage data gives me zero context as to what I am managing. It looks like this is the raw table editing frontend vs Manage Product's UI. After realizing that it made more sense, but even then some of these feel like unless I have the schema memorized I will break something. At a minimum I would consider explanatory text for schema fields and an experience for foreign keys that shows a preview of the record being edited.  
    

- I don't see any versioning or way to rollback changes that break things. Combined with the above, granting access to anyone seems very risky.  
    

Manage Products 

- On my first trip to manage products, I immediately hit a login prompt despite being logged in.  
    

- The gigantic grid of abilities is exceedingly non-intuitive. I would recommend ~5 subheaders grouping closely related activities (e.g. something around staffing, something around staffing, something about pricing / vouchers / comps, something about usage and monetization.  
    

- When searching attendance plans, I would suggest ensuring all users show, even those who don't have one. I was very confused when I could not find Bri.  
    

- I tried to figure out how I would create a one-off workshop (e.g., visiting artist). I could not.   
    

- As a tool, pricing overview is really nice. It's cool that you can set pricing by role. I would consider making it clear that's what the big table does, and that Standard is the default if not set.  
    

- I would really like more of the utilization experiences (enrollment trends, open seat heatmap, etc) to be both forward looking as well as backwards. Historic can use checkin data and forward looking can use signup/registration data. It looks like functionality mostly exists, but it is both separate and somewhat non-intuitive to find.  
    

- Nit: LLMs like to leave references to previous decisions in the output. I would do a quick pass to look for any of them. One example: On the Site Theme page, there's the string "Type it exactly as you want it to read — it is no longer forced to capitals." 
    

Architecture / Tech 

- I have mixed feelings on Session Tokens vs client-side JWT's for auth. This site is very unlikely to hit the scale where that will be an issue, but I would be a bit concerned about any cross-replica edge cases (e.g. the backing information is in memory and the node fails over to another node, will the session token's use info and claims still be there). I appreciate setting the cookie as http only though.  
    

- Back and forth buttons work somewhat inconsistently throughout the site.  
    

- Having what is effectively a raw DB api is a very large attack surface and exposes plenty of details about your site. I would have the most cooperative model you can red-team it.  
    

- I would consider moving all the inline style out of your returned index document to a stylesheet.  
    

- It looks like all the JS chunks start loading after the initial document returns. I would consider putting the appropriate references to them in the HEAD of your document and streaming that back as soon as possible. That could get you back 60 ms or so of FCP / LCP / PLT on my machine.  
    

- I would be a strong advocate of having a server rendered non-logged in homepage. Not every SEO crawler supports JS, and it can be used to give a better user experience.  
    

- That site_info call is very late in the boot sequence and is not quick (589ms start time and 1.3s response on my machine). I would look at what is driving it and consider a caching story at least. It seems to be public strings, which can be served from memory with expiry.  
    

- The font requests starts a bit late. I would see about pulling it in sooner to avoid fouc.

END THOMAS POTTHAST FEEDBACK

Here is feedback from a student and teacher at my studio, Gifford Cheung:

**

# Summary

Along with a number of observations, probably my biggest idea is to ask if the site can help newbies get information and explore without feeling the burden of committing to a subscription or even setting up an account. This would apply most to the Getting Started as well as the check out flow.

Some of the information architecture deserves some thought as well: moving Gallery out of About, surfacing the Weekly Schedule and Calendar, and thinking a bit about the word “Services”.

I have a set of [5 personas](https://docs.google.com/document/d/1Ad-E-2IWAg87DmZNZUnevD2ciiZSLWQoJSCKwL9wnwI/edit?tab=t.z9beu2t8cwhz) that I generately quickly to help me evaluate. Presumably, they could be applied with an agent-based analysis, but for now, I generally walked throught the site myself.

# Main site

## Overall

- Consider adding a search feature? (Not a strong recommendation)
    
- Make the use of the word "Our" consistent. Sometimes the About page has items as "Our" and sometimes not. We have "Our Classes" but we have Services (with page title "Our services").
    
- Visual - links are styled in blue, do you want them to be a different color, conforming to your design system?
    

## Landing page

- Consider also putting the nice red button "Show me how" button under "Get into the best shape of your life, the right way."
    

## Getting Started

- Great page to have in general
    
- Feel a little heavy on commitment right away to pick a membership, plan, and get highly involved. How about something light:
    

- Most of the steps include information and exploration and only the last step is a commitment: "Sign Up for an account and start browsing our members classes" or something like that.
    

- Consider adding a Pre-requisites Step here or a New Student FAQ elsewhere
    

- Physical requirements
    
- What to Wear (including what not to wear)
    
- What to Bring (nothing!, no mat)
    

## About

- Consider moving Gallery to the top level near Blog. Yes, it helps you understand what KY is about, but you might start using the Gallery in a way that is similar to the Blog, current event photos, etc...
    

## Classes

- Weekly Schedule and Calendar
    

- Unbury these pages a little and consider making them siblings of All Classes. Currently, its navigation is not consistent with the other pages, it exists as red buttons within a different page while most other content is available from the top navigation.
    
- If possible, improve performance so that you don't have to wait 3+ seconds to see the schedule
    

## Services

- List the Providers alongside the services so that you can, for example, see “Our Message therapists: Caleb, etc…” and click on profiles to see more information.
    
- (Minor question, not necessarily substantiated) Massage services might have a discoverability challenge. This could be unclear if people think that Knotty Yoga is a typical workout studio. It's good that you have that on the Landing page, curious if a better name the top would help too.
    

## Upcoming Events

- Consider calling it Events instead of Upcoming Events
    

## Memberships

- Unsure why "Browse bookable services →" is at the top of the page. I am assuming a visitor would not be looking for bookable services in the Membership page.  
    Memberships > Subscribe
    
- Instead of taking you to the Sign in page first, consider showing the form on shop/subscribe/4 instead so that prospective shoppers can look over the financial commitment before creating an account. I'm taking inspiration for airline sites and Amazon where you can see what's in your cart and don't have to log in or sign up for an account until necessary.
    

## Account

- There is a tag that shows your current subscription, recommend adding details from My Subscriptions such as "Active" and subscription dates  
    Account > Favorite Instructors
    
- Recommend showing classes and events that your Favorite Instructor is teaching  
    Account > My Subscriptions
    
- Unsure how the “Search people to assign” feature works. I typed "Tiana" and didn't know if I was supposed to click a button or press Enter. Consider how to add more affordances: a Search button etc. Or, if you are likely to have sharing permissions with a small number of people, show that list here and have the subscriber choose from the existing list. E.g., If sharing is set up, show the list of people shared with and a link under that says, "Add a person". Else, show an Empty State list with a call to action to "Add a person to your sharing list".
    

# Admin

## Admin > Tables

- Instead of a dropdown, how about a left navigation panel listing each item?
    

##  Admin > Manage Products

- Recommendation: Categorize the products so that it’s easier to manage the big collection of products
    

END GIFFORD FEEDBACK

Jennifer Schulte offered this feedback:

So far, I’ve only found one minor kink - when selecting “Browse services” from the My Bookings page, it somehow takes you to the Membership page. Although it does show “Browse bookable services” link on the top, it is just a bit confusing… Don’t know why it does that take you to the “Our Services” page.

Also, when navigating to a different page from the Get Started page and hit the back button on the browser, it does not take u back to where u were. For example, select “Plan your weekly schedule” on the Get Started page, then hit the back button on the browser, you’ll notice that it does not take you back to the top of the Get Started page, instead of the “Plan your weekly schedule” section. Same behavior when u select any other sections on this page.

END JENN FEEDBACK


START ASHLEY FEEDBACK

The site looks great!  I clicked around as a basic member and had a few notes (mostly on content and links, though I did find one cart issue).  I was logged in as another.rainy.night@gmail.com for almost everything - I also made another.rainy.night+bonus@gmail.com for testing.

Schedule list (home page top, and https://dv1tgxa9ok30f.cloudfront.net/my/my-schedule ) – I got confused by the statuses – there’s a small checkbox to show I’m going, and a big button that says “I can’t make it”, so at first glance I assume that I’m going to class on Monday & Weds and can’t go on Tues & Thurs, because the buttons are large in their own column.  The display at https://dv1tgxa9ok30f.cloudfront.net/classes  with the buttons with checkboxes is great.  Though I did rsvp no for Weds Nov 4th and it’s showing up with my note on the home & my schedule, but as un-rsvp’d on the Classes page. 

Could the My Schedule view at https://dv1tgxa9ok30f.cloudfront.net/calendar?view=month have an option to show just the classes I've opted in to?  I picked just weds & thurs as my weekly options, but I still see all the classes on Sun & Mon in the calendar (though the checkboxes are unchecked).  
 
Maybe a way to upgrade your membership mid-month?
 
The Browse Services link at https://dv1tgxa9ok30f.cloudfront.net/my/events goes to the membership shop at https://dv1tgxa9ok30f.cloudfront.net/shop instead of Bookable Services at https://dv1tgxa9ok30f.cloudfront.net/shop/services. 

Feature request - I don't think anyone is going to have tons of linked accounts.  Could it be a dropdown on the subscription sharing page at https://dv1tgxa9ok30f.cloudfront.net/my/subscriptions/5 that shows your available linked accounts, instead of having to search for them?
 
Would you link the cancellation policy from the cancellation warning on https://dv1tgxa9ok30f.cloudfront.net/my/events (I’m looking in Upcoming Bookings). 
 
I put two massage things (a one-hour and a two-hour) in my cart & paid for them together.  Then, I cancelled the one-hour massage and the site gave credit for the full cart amount instead of the $160 for the one-hour massage.  It let me book things using the full credit afterwards.  I like the gift card setup - it's great
  
The schedule link from the class detail page (https://dv1tgxa9ok30f.cloudfront.net/classes/2) goes to the monthly calendar at https://dv1tgxa9ok30f.cloudfront.net/calendar?view=month, but that calendar is auto-filtered by your classes, so if you’re not in it then it won’t show up and you don’t know when it happens.  It’s also the only page for me that takes a while to load for me.  Could you have the weekly info directly on the detail page, e.g Monday & Weds 6-7; Sat 10 – 12?   (It’s also tricky to find the list of all classes.)
What about a ‘Book with Caleb’ link from his card on https://dv1tgxa9ok30f.cloudfront.net/providers? 

END ASHLEY FEEDBACK


Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Revision notes and working agreement

- **v0.27 (12/8/2026)**: **12.4 split into 12.4a to 12.4h for agentic streams.** Each part has a **Touches** line so the streams can tell what runs side by side. Nothing else changed. The first pair to run is 12.4f and 12.4a (*Better using Claude for Agentic development*, D7).
- **v0.26 (12/6/2026)**: **Phase 14, verification, done.** Not shipped.
  - **12/7, 14.3:** the walkthrough across every phase is written and runs green in Playwright (972 of 972). The run found four more bugs, now fixed: leading-zero times, card last fours losing their zeros, a seat holder's "Through" not following a renewal, and a console error. Afterwards: knottyyoga 6356 and Angular 5350, each on Windows and Linux. Then 5.11's staff table, the audit's last 2 failures, was fixed too: Angular 5352 on both platforms, and the mobile audit is fully green (1503 passed).
  - **Decided (Mason): no migration work.** The second beta and the real release each start from a new database. The migrate check is dropped (Phases 14 and 15).
  - **Three bugs found and fixed, each with tests:**
    - A card Square declines with its general code (`GENERIC_DECLINE`) made paying an order answer "An unexpected error occurred". Every decline now answers as a decline (14.2).
    - honuware's security headers threw away `Vary: X-Honuware-Site` on every live response. Fixed in honuware **`b4da168`**, and both apps are pinned to it (14.2).
    - The mobile audit's stand-in admin couldn't open Manage Data after Phase 12 (14.1).
  - **14.2:** 82 of 82 scripted checks pass end to end, and the production reinstall is rehearsed. It attaches 36 pictures, not 34, so Finishing website 19.2 is updated.
  - **14.1:** honuware 2122, knottyyoga 6352, CommunityFinder 2877, Angular 5345 and `@honuware/ui` 631, each on Windows and Linux. The full mobile audit has only its 2 known failures.
- **v0.25 (12/6/2026)**: **Phase 13, search engines and the first page, built and gated.** Not shipped.
  - honuware **`a3fd7ef`** (CI green) is in both apps. Commit each app's `CMakeLists.txt` and the rest of its working tree; CommunityFinder's other change is its `app_public_routes_test.cpp`. No `@honuware/ui` release: the page-title service is the app's own.
  - No migration. The next are still app `0023` and honuware `0007`.
  - CommunityFinder serves `/robots.txt` and `/sitemap.xml` too, but registers no pages yet: its robots.txt allows everything and its sitemap is empty.
  - Gates: honuware 2119, knottyyoga 6347, CommunityFinder 2874 (all four programs built for each app) and Angular 5344, each on Windows and Linux; lint and `ng build` clean.
  - Review packet: `Claude\Review\2026-12-06 Beta feedback Phase 13.md`, a 1¾-minute recording, 51 checks passing on a blank database. Nothing found while recording.
- **v0.24 (12/6/2026)**: **Phase 12, Manage Data becomes a developer's tool, built and gated.** Not shipped.
  - honuware **`6908d29`** (CI green) and `@honuware/ui` **0.7.0** (npm) are in knottyyoga. Commit `server\knottyyoga_server\CMakeLists.txt`, `ui\package.json`, `ui\package-lock.json` and the rest of the working tree.
  - Migrations taken: honuware **`0006`** (the `manage_data` permission and the Developer role) and app **`0022`** (Developer only on the site developer). The next are app `0023` and honuware `0007`.
  - CommunityFinder stays on `0925eec` until you decide its EV3 OQ15. It took `@honuware/ui` 0.7.0 for its client.
  - Gates: honuware 2100, knottyyoga 6319 (all four programs built on Linux) and Angular 5330, each on Windows and Linux; lint clean.
  - Review packet: `Claude\Review\2026-12-06 Beta feedback Phase 12.md`, a 1½-minute recording, 27 Expects passing on a blank database. Found while recording, and fixed: the banner's link and Product Prices' product names now look like links, and a product's options list in their own order. One question there: Massage's Pricing card shows raw tier names.
- **v0.23.2 (12/6/2026)**: **11.11 fixed and released.** honuware **`0925eec`** (CI green) answers a signed-out generic table read 401, so a session that runs out on Memberships and the other Manage Products lists is restored. Both apps are pinned to it; commit each app's `CMakeLists.txt`, plus CommunityFinder's `crud_test.cpp`. No migration and no `@honuware/ui` release (the library didn't change; its new spec is `web_components` `9539946`). Gates under 11.11.
- **v0.23.1 (12/6/2026)**: 11.3 released, and Phase 11's first review packet.
  - honuware **`a169840`** and `@honuware/ui` **0.6.0** are in both apps. Commit each app's `CMakeLists.txt`, `ui\package.json` and `ui\package-lock.json`.
  - Gates: knottyyoga C++ 6,272 and CommunityFinder C++ 2,813, each on Windows and on Linux (pinned). Angular: knottyyoga 5,320 and CommunityFinder 733, each on Windows and on Linux; lint and build clean.
  - **Your database needs honuware's `0005`** before Remember Me works on it: `--migrate`, or `--recreate_database`.
  - **The review packet:** `Claude\Review\2026-12-06 Beta feedback Phase 11`, with a four-minute recording, a screenshot per step and what I did and why. The walkthrough ran as written on a blank scratch database (67 Expects), plus a Part I showing 11.3 (6 checks).
  - **Found recording it:** a session that runs out isn't recovered on generic-table pages like Memberships; they answer 400, not 401. New **11.11**.
- **v0.23 (12/5/2026)**: Phase 11, Manage Products for running the business, built and gated. Not shipped. No app migration (the next is still `0022`); 11.3 adds honuware's `0005`, so Phase 12's is `0006`. The app is still pinned to honuware **`7635ec2`** with `@honuware/ui` **0.5.1**.
  - **Waiting on you (11.3):** the login prompt is in `server_components` and `@honuware/ui`, neither released. Publish the library, push `server_components`, then bump both apps' pins.
  - **What you can see:**
    - Manage Products opens with a **Business Overview**: members, monthly memberships, revenue, next month, class fill, and revenue by month (11.1).
    - The tiles sit in six headed groups (11.2).
    - Attendance Templates finds anyone, with a plan or without (11.4).
    - **Instructors** can add a visiting teacher, and **New Workshop** puts a one-off class on sale in one form (11.5).
    - Pricing Overview says what its columns are (11.6).
    - Enrollment Trends and the Open-Seat Heatmap look forward too (11.8).
    - Staff change a member's membership the way the member does (11.9).
    - **Duplicate** copies a service whole (11.10).
  - **Found by the walkthrough run and fixed:**
    - Duplicate dropped the cancellation policy, the booking windows and the other Access & Scheduling settings (11.10).
    - Enrollment Trends hid every class without a capacity, which is all of yours (11.8).
    - The overview read "0%" when no class has a capacity (11.1).
    - The "Changing to …" banner fell into columns (11.9).
  - **Found by the mobile audit and fixed:** an opened plan's **Also on the plan** wasn't paged (11.4).
  - **New question:** OQ-58, class capacities.
  - **Walkthrough:** *Testing Phase 11 locally* (Parts A to H) under 11.10, run in a browser as written before you see it: 67 Expects.
  - **Gates:**
    - knottyyoga C++: 6,261 on Windows and on Linux (pinned), with all four programs built on Linux.
    - Angular: 5,320 on Windows and on Linux. Build and lint clean.
    - Strict mobile audit: the Manage pages and My Membership.
    - Playwright layout specs: 396 passed, plus the 2 known staff-table failures.

- **v0.22 (12/4/2026)**: Phase 10, polish, built and gated, except **10.10** (the bios), which waits on OQ-7. Not shipped. No migration (the next is still `0022`). Still honuware **`7635ec2`** and `@honuware/ui` **0.5.0**.
  - **What you can see:**
    - Pages open at the top, and Back and Forward go back to where you were. The page scrolls inside the app, under the header, so the browser's own restore never moved it (10.1, 10.11).
    - On an Android phone the footer shows in full above the address bar (10.1; check it at the deploy, see 10.14).
    - The studio's own tab icon (10.2). Change Password's labels and messages (10.3). The menu says **Classes** and **All Classes**, and About names the studio (10.4).
    - Services name who provides them; **Book with Caleb** opens his times only (10.6).
    - Each notification email ends with **Change which emails you get**; the app's always-sent ones say why you're getting them; the seat email names the last day (10.12). honuware's verify, reset and welcome emails are unchanged.
    - "Show me how" under the headline (10.5), readable link colours (10.7), **Browse services** going to Services (10.8), and no "Phase 3"-style wording left in hints (10.9).
    - The cancellation policy shows on its own page (footer link), on each booking page, and in a warning before a cancel. A cancel that refunds nothing says so (10.13).
  - **Found by the walkthrough run and fixed:** the **Cancellation policy** link breaking in two; the **About** menu keeping "About Us", with no **Providers**, on a first visit; the 3-second wait for late content running long when the page was busy (all in 10.14).
  - **Walkthrough:** *Testing Phase 10 locally* (Parts A to C) under 10.14, run in a browser as written before you see it.
  - **Gates:** knottyyoga C++ 6,194 on Windows and on Linux. Angular 5,204 on Windows and on Linux. Build and lint clean.

- **v0.21 (12/4/2026)**: Phase 9, speed, built and gated. Not shipped. No migration (the next is still `0022`). `@honuware/ui` is still **0.5.0**.
  - **honuware pin: `7635ec2`** (Phase 9's honuware changes, CI green), in both knottyyoga and CommunityFinder. Pinned gates: knottyyoga 6,128 and CommunityFinder 2,665, each on Windows and on Linux, with all programs built on Linux. Build with the plain **x64-Debug**.
  - **What you can see:**
    - The schedule pages answer in tens of milliseconds, with 9 to 19 times fewer queries and byte-for-byte the same answers (9.5).
    - Public pictures are kept by the browser and, after the deploy, by CloudFront. A replaced picture shows for visitors within a minute; on the manage pages at once (9.8).
    - A Site Theme change shows for visitors within a minute; for you at once (9.2).
  - **Changed from the plan:** 9.8's pictures are named without their stamp, and the server redirects to the stamped address. The class page still works out 120 days of sessions; it now costs a handful of queries.
  - **At the next deploy:** the CloudFront steps in 9.4 and 9.8, after the server and the UI.
  - **Walkthrough:** *Testing Phase 9 locally* (Parts A to D) under 9.9, run in a browser as written before you see it.
  - **Gates:** honuware 2,061, knottyyoga C++ 6,128, CommunityFinder C++ 2,665 and Angular 5,027, each on Windows and on Linux. All programs built on Linux for both apps.

- **v0.20.1 (12/4/2026)**: Mason's first try of Phase 8's walkthrough. Not shipped. No migration. Still honuware `0512548` and `@honuware/ui` 0.5.0.
  - **What you can see** (8.9, 8.10):
    - A class page's "Members only: Gold membership" links to **Memberships**.
    - Each **Required skills** pill shows its skill's description underneath, while the pointer is over it or after a click or tap.
    - The "Can't make it?" dialog's title names the class: "Can't make Knotty Yoga?".
  - **Server:** the class page now gets each required skill's description, with tests at every layer.
  - **Walkthrough fixes:**
    - Part C step 1 left out the **Weekly schedule** click.
    - Part F step 5 promised a **Next** that a Friday doesn't have.
    - Part H step 4 never set **Day**, and the slot form opens on Monday.
    - All three came from the run's script doing more than the steps said. Parts C to H were run again as written, one script line per written click or field.
  - **Your `ng serve` had been serving a build from 12/2.** That's why the dialog showed **Cancel**. Restart it.
  - **Gates:** C++ 6,041 and Angular 4,991, each on Windows and on Linux. All four programs built on Linux, against the pinned SHA. `ng build` and lint clean.
- **v0.20 (12/4/2026)**: Phase 8, planning the week, built and gated. Not shipped. Still honuware `0512548` and `@honuware/ui` 0.5.0. Migrations **`app/0020_classes_sort_order`** and **`app/0021_class_prepares_for`**.
  - **What you can see:**
    - One check box beside every class, on five pages: the home page, My Weekly Plan's **Upcoming** tab, **Today's Classes**, Our Classes and the calendar. It reads **Going**, **Can't make it** (name struck through, note under it) or **Not planned**.
    - One **Can't make it?** dialog for all five pages.
    - Our Classes and the calendar have three views: **On my plan**, **Classes I can take** and **Full schedule**. Anyone without a membership starts on **Full schedule**.
    - My Weekly Plan saves each tap in the background, and its link puts the plan on your calendar.
    - Classes stay listed until two hours after they end, under **Earlier today**, and the window is a setting on **Studio Settings**.
    - Class pages have **Start here**, **How to get here**, **Leads to**, the weekly times, and a calendar link filtered to the class.
  - **Your database, and production, after `--migrate`:** every class has **Sort order** 0 and no **Prepares you for**, so lists run A to Z and no class page has a **Leads to** line until the studio sets them in the class dialog. Part A of the walkthrough sets one of each.
  - **The browser run fixed:**
    - Day View not redrawing after a tap;
    - the calendar ticking **Full schedule** while it loaded;
    - the toggle three lines tall on a 320 px phone;
    - two different "Can't make it" dialogs;
    - **I can't make it** in the delete colour;
    - the calendar card's box at the far edge, away from the name.
  - **Walkthrough:** *Testing Phase 8 locally*, under 8.7. Do Part A first: it migrates the database you have now.
  - **Gates** (8.8): C++ 6,038 on Windows and on Linux against the pinned SHA, all four programs built. Angular 4,969 on both. `ng build` and lint clean. The strict audit found only the two known staff-table failures.
- **v0.19 (12/4/2026)**: Phase 7, product listings on the pages, built and gated. Not shipped. Still honuware `0512548` and `@honuware/ui` 0.5.0. Migration **`app/0019_product_listing_column_names`**, so 8.4's are now `0020` and `0021`.
  - **What you can see:** products that share a listing share a card on **Memberships**, the home page's membership band, the comparison table and **Services**. A product's page in Manage Products has a **Listing** card to share or unshare, with its own **Save Listing**. **Products** has a sortable **Listing** column. **Size Label** is now **Option Label**. A blank database seeds two membership listings, Silver and Gold, each with a plain laurel.
  - **Your database, and production, after `--migrate`:** one card per product, as now, until listings are shared. Nothing is grouped by itself. Part A of the walkthrough shares them by hand; production needs the same steps after the deploy.
  - **0019:** Manage Data's names for Created and Updated (Listings and Products), Option Label, and three more raw names the browser run found on Products: **Provider Type**, **Product Booking Windows** and **Service Sessions**. Eleven other tables still show raw names; they're listed in 12.3.
  - **The browser run fixed:** the "Shared with" line drawn as columns, and "from \$180.00" on a service with one length. It also corrected four walkthrough steps (room, sort order, the variant form's labels, the payment box).
  - **Found and left as they are,** both older than this phase and written up as 11.10: **Duplicate** doesn't copy a service's lengths, provider type or room type, and **deleting a product** leaves its listing's picture row behind.
  - **Gates:** C++ 5,973 and Angular 4,768, each on Windows and Linux. All four programs built on Linux, against the pinned SHA. `ng build` and lint clean. Strict audit in 7.8: the two failures are 5.11's known staff-table bug.
  - **Walkthrough:** *Testing Phase 7 locally*, under 7.7. Do Part A first: it migrates the database you have now.
- **v0.18.1 (12/3/2026)**: Phase 6's walkthrough, run in a browser before you run it. Not shipped. No migration, no server change.
  - **Why:** you found that a saved duplicate "wasn't there" on **Products**. Copies start inactive, and **Products** hides inactive products until **Show Inactive** is on, but step 5 never said so. Running the steps once would have caught it.
  - **From now on:** before handing over a walkthrough, Claude runs every step with Playwright against a real server on a blank scratch database, screenshots each Expect, and looks at the screenshots. Steps and bugs get fixed before you see the walkthrough.
  - **What that run fixed in *Testing Phase 6 locally*:**
    - Part A step 7: **Manage Data** opens on About Sections, so the step now says to pick **Listings**, then **Products**, from **Select Table**.
    - Part C step 5: split into steps 5 to 8, with **Show Inactive**.
    - "Click **Create Product** once more": that button isn't on a product's page, so the step now goes back to **Products** first.
  - **What it fixed on screen:** the refusal on **Create Product** and the "Saved" beside **Save Changes** were in their tone's pale border shade (`--theme-danger-line`, `--theme-success-line`), too faint to read on white. Both now use the tone's text colour (`-strong`). The same mistake was on three other forms' error messages (Create Event, Event Payments, Create Schedule) and on Schedule detail's "Saved", so those changed too. Each has a test that compares the rendered colour with the token's; the tests use a new helper, `tokenColour()`, which has its own spec. The tick and cross icons that use `-line` were left as they are.
  - **Gates:** Angular 4,703 on Windows and Linux (4,693 plus 10). `ng build` and lint clean. C++ unchanged, so still 5,949.
- **v0.18 (12/3/2026)**: Phase 6, product listings underneath, built and gated. Not shipped. Still honuware `0512548` and `@honuware/ui` 0.5.0. Migration **`app/0018_product_listings`**, so 8.4's are `0019` and `0020`.
  - **What changed underneath:** a `product_listings` table holds each product's description. Every product points at a listing of its own (`listing_id`, required). `products.description` is gone, and `size_label` is now `option_label`, still shown as **Size Label** until 7.5.
  - **What you can see:** nothing on the site, by design. Manage Data has a new **Listings** table, and its products table shows **Listing** instead of **Description**.
  - **Two small improvements came with the new create step.** On **Create Product**, an empty **Code** is now made from the name (`gift-card`, then `gift-card-2`) instead of being saved empty. A refusal now says why ("Another product already uses the code gift-card.") instead of "Failed to create product".
  - **Left for Phase 7:** Duplicate copies the listing's description and title but not a listing picture, since listings have none until 7.1.
  - **Gates:** C++ 5,949 and Angular 4,693, each on Windows and Linux. All four programs built on Linux. `ng build` and lint clean. Strict audit: shop pages 77 and Manage Products 21, and a pixel comparison shows nothing on those pages moved.
  - **Walkthrough:** *Testing Phase 6 locally*, under 6.7. Do Part A first: it migrates the database you have now.
- **v0.17.6 (12/3/2026)**: 5.11 and 5.17 built and gated, which closes Phase 5's boxes. C++ 5,910 and Angular 4,679, each on Windows and Linux. The gates also found an older phone-layout bug on the session card's staff table, written up under 5.11 and left for later. Not shipped. Still honuware `0512548` and `@honuware/ui` 0.5.0. No migration.
  - **5.11, no more Knotty Yoga in code.**
    - Email subject lines and calendar text name the studio. The calendar's `PRODID` names the software.
    - All 31 of the app's emails share one layout, in the studio's body font and theme colours. With no theme, they look exactly as before.
    - The site's built-in defaults name no studio. Blank values show as nothing, not as gaps.
    - The tab's name and the footer's year come from the studio and today.
  - **Kept on purpose:** calendar entries' `UID` domain, so entries already in calendars still match.
  - **Left for later:** the bundled logo and favicon, now a box in 10.2. The `Server:` header is noted in 5.11.
  - **5.17:** one cards-and-comparison block on Memberships, the Shop page and My Membership with no membership, with a card grid that fills its row.
  - **Walkthrough:** *Testing 5.11 locally*. 5.17 was checked by its strict audit.
  - **Gates:** in 5.11. They cover 5.17.
- **v0.17.5 (12/3/2026)**: Mason: "Can we finish 5.11 and 5.17 before moving onto phase 6? I'm afraid they will never get done."
  - **Phase 5 finishes first.** 5.11 and 5.17 are next, before Phase 6. They're Phase 5's only open boxes.
  - **5.17 is back in Phase 5.** It's no longer 7.6, and Phase 7's items after it moved up one. It builds the frame: one cards-and-comparison block on both pages, a wide page, and a grid that fills its row. Phase 7 changes what's inside the cards. About half a day.
  - **5.11 has a plan**, with defaults, and is about two days:
    - studio names in subject lines and calendar text;
    - a neutral `PRODID`, default site config, cart key, tab title and footer year;
    - one shared mail layout for the app's 31 emails.
  - **The one honuware email** that sets Arial is a box in 9.2, the next item that changes honuware's platform code.
- **v0.17.4 (12/3/2026)**: Mason split product listings into two phases of their own, after Phase 5, and moved the rest down.
  - **New Phase 6, product listings underneath.** The table, migration `0018` and the server. Every product gets a listing of its own, and nothing on screen changes. About a day and a half.
  - **New Phase 7, product listings on the pages.** Sharing, the cards grouped by listing, the Services card, Manage Products and 5.17 (now 7.6). Two to two and a half days.
  - **Old Phases 6–13 are now 8–15,** with every reference in this document renumbered: Planning the week is 8, Speed 9, Polish 10, Manage Products 11, Manage Data 12, Search engines 13, Verification 14, Release 15. Your two answers that name a number keep your words, with the new one beside it: "8.13 *(now 10.13)*" and "7.6 *(now 9.6)*".
  - 5.16's plan section now points at Phases 6 and 7, which hold the checklists.
  - Before Phase 6: the checkpoint commit of everything through 5.15. Its gates are ticked in 5.15.
- **v0.17.3 (12/3/2026)**: 5.16 decided, not started. Waiting for Mason's go.
  - **Product listings:** products stay distinct. A new `product_listings` table holds the **Title**, **Description** and a picture, and every product points at one. It's one to one, except that the sizes of a membership share a listing.
  - **Pictures:** products keep their own pictures.
  - **Services** groups the same way as Memberships.
  - **Size Label** becomes **Option Label**.
  - Migration `0018`; 8.4's become `0019`/`0020`.
  - The plan is at the end of 5.16. About three and a half days, 5.17 included.
- **v0.17.2 (12/3/2026)**: Mason ran Part F. His **Size Label** and **Description** edits saved but didn't show on Memberships, and he asked how three sizes can each have a description, where Size Label is used, and why My Membership is a different page.
  - **Built, 5.15:** a bug. The app's network code dropped Size Label on the way from the server, so on a real server every size was named by its product's name. Fixed, with the first spec of that call. Gates in 5.15.
  - **Under discussion, 5.16:** what ties a membership's sizes together. Grouping by the permission they grant goes either way. 5.16 sets out the options (a tier record, a tier that also decides the classes, one product with sizes as options, no grouping, a general product group), my lean, and six questions for you. If a new table comes out of it, it takes migration `0018`, and 8.4's become `0019`/`0020`.
  - **Planned, 5.17:** one shared cards-and-comparison block, used by Memberships and by My Membership with no membership, with a card grid that fills its row.
- **v0.17.1 (12/3/2026)**: Mason ran Part E and chose a 6:00 PM start; **End Time** stayed at 11:00 AM. Built as 5.14, not shipped:
  - **The end time follows the start.** Every form with a start and an end time now moves the end to an hour after a new start: Create Event Session, Room Schedules (four forms), the check-in walk-in window, and a provider's weekly hours and availability. A provider's End lists now start after Start, as the others do.
  - **Walkthrough:** Part E's steps 3 and 4 now expect End Time to become 7:00 PM by itself.
  - **Gates:** in 5.14.
- **v0.17 (12/3/2026)**: Mason's follow-ups to Phase 5, built as 5.7–5.10 and 5.13. Not shipped. Still honuware `0512548` and `@honuware/ui` 0.5.0. What changed:
  - **Silver includes Beginner Partner Acro** (5.7). Its class rule admits Silver or Gold, like Beginner Knotty Yoga, so the comparison table shows ✓ under both.
  - **The membership card is the chosen size's product** (5.8). Each size is named by its product's new **Size Label**, edited in **Manage Products**. The seed sets **Just me**, **Couple** and **Family (3)**. A size with no label is named by its product. Choosing a size changes the card's name, description and picture to that product's. The words "Just me", "Couple" and "Family" are no longer in the code. Migration **`app/0017_products_size_label`**, so 8.4's are now 0018 and 0019.
  - **Events filters by any product** (5.9). `?product=` takes a product code, and the page is headed with that product's name. The intro-workshop links use `?product=intro-workshop`.
  - **The newcomer link is the studio's** (5.9). "New here? …" on the home page, the My Account card, My Membership and the membership-needed block all show the Get Started banner's **Link label** and **Link route**, edited in **Manage ▸ Page Content ▸ Home**. Leave either blank for no link. The seed sets **Try an intro workshop**. A database you keep has no link until you set one there (D8: no content migration). The Get Started page's closing note no longer names intro workshops: "Still not sure where to start? Ask us. Our email address is at the bottom of every page."
  - **Every time field uses the time picker** (5.10). Create Event Session, room schedules (four places), the check-in walk-in window and the digest's send time. Later fields' lists start after the earlier field's time.
  - **Every font is the studio's** (5.13). The `.din` classes were already the Site Theme roles under an old name. The audit removed four DIN families the site never loaded, the Google Fonts link in `index.html`, the bundled D-DIN files and Tailwind's own font stacks. A new spec fails on any typeface named in the global styles. Emails still set Arial; they're in 5.11's inventory.
  - **Walkthrough:** *Testing Phase 5 locally* updated, with a new Part F where the studio edits the size labels and the newcomer link. No new questions.
  - **Gates:** C++ 5,884 on Windows and on pinned Linux; Angular 4,617 on Windows and Linux. `ng build` and lint are clean, and the strict Playwright audit of the changed pages had 370 passed and 1 expected skip. Details in 5.12, with a test leak the gates found and fixed.
- **v0.16 (12/2/2026)**: Mason asked for Phase 5, *The newcomer's path*. Built, not shipped. No new library release: both stay on honuware `0512548` and `@honuware/ui` 0.5.0. What changed:
  - **Intro workshops have a page of their own** (5.1). **Upcoming Events** with `?type=intro` is headed **Intro Workshops**. When none is scheduled, it says so, with **Email us** to the studio's contact address. Every intro-workshop link goes there: the second Get Started step, the About block's new **Find an intro workshop**, a "New here? **Start with an intro workshop**" line in the home page's Get Started band, and My Membership's.
  - **Memberships compare two tiers** (5.2). Silver and Gold are a card each, with your descriptions and the sizes as radio buttons: **Just me**, **Couple** and **Family (3)**, each with its price and what a person saves. Under them, **What each membership includes** marks each class ✓, ✓ with approval, or —, read from the same rules the door checks. "Browse bookable services →" is gone.
  - **The subscribe page opens before you sign in** (5.2, OQ-14). A visitor sees the tier, size, start choices and amounts, then **Sign in** or **Create an account**. Both come back to the same page with the size and start choice kept.
  - **Get Started looks first and commits last** (5.3, OQ-8). Six steps in your order. **What to expect** is your FAQ under three headings, with a **contact us** link to the studio's address. The steps now render Markdown and have anchors.
  - **My Account starts with your membership** (5.4). The card shows each membership you pay for, with My Membership's badge and dates, and each you're on, with "Shared by …", then **Manage membership**. Without one, it says "You don't have a membership yet", with **Choose a membership** and **Try an intro workshop**. The tiles are in four groups. **My Schedule** is **My Weekly Plan**, on the tile and the page.
  - **Favorite Instructors shows their next classes** (5.4). Each card leads to the instructor's page and lists their next three classes, each linking to its class page, from one call.
  - **No membership, no dead end** (5.5). The home page's **Upcoming classes** row is for members only. My Weekly Plan and its **Upcoming** tab tell someone without a membership "You need a membership to plan classes", with the same two buttons.
  - **Seed only:** the tier text, the About button, the steps and the members-only row reach a fresh database, and production gets them with the reinstall (D8). There's no new migration; 0017 and 0018 stay with 6.4.
  - **New walkthrough:** *Testing Phase 5 locally*, under 5.6. No new questions.
  - **Gates:**
    - C++ 5,869 on Windows and Linux, all four programs built on Linux.
    - Angular 4,537 on Windows and Linux; `ng build` and lint clean.
    - Playwright: the strict audit passed 202 of 202 on the changed pages, at seven sizes.
- **v0.15 (12/2/2026)**: Mason answered OQ-55, OQ-56 and OQ-57, and asked for more: "If someone types an email address that exists in the system for who to share a purchase with, I would like the name of that person to show up immediately and allow the user sharing the membership to select them right now." Built as 4.8–4.11, not shipped. **Later on 12/2:** Mason pushed `server_components` as `0512548`, and both apps are pinned to it. knottyyoga's pinned gates passed 5,858 on Windows and Linux, and CommunityFinder's 2,579 on both (4.8's last box). Then Mason released `@honuware/ui` 0.5.0 and installed it in both apps. The Angular tests pass on Windows and Linux: knottyyoga 4,441 and CommunityFinder 629 (4.5's last box). What changed:
  - **The name shows as you type** (4.10). On the seat card, an address that belongs to an account shows a button with the person's name once you stop typing. Clicking it is the same as **Invite**. Other addresses get a sentence, such as "No one has an account with that address yet. Invite emails them a link to join."
  - **Choosing someone saves them the seat** (4.9). A request or invitation that names a seat now holds it until they accept, decline, or you call it off, so no one else can be offered it. Accepting puts them on it straight away, as before. The card lists saved seats under the people on it, with **Waiting for them** or **Invited** and a **✕**, and counts them: "1/2 seats assigned · 1 saved". Staff can't give a saved seat away either.
  - **The emails say it your way** (4.9): "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you", then "To start using it, accept purchase sharing from Mason. Your seat is saved until you do.", with **Accept purchase sharing**. The banner and **Waiting for you** say "… is sharing their … with you. Accept to start using it."
  - **An invitation can be called off** (OQ-56). **Remove** on an **Invited** row, or the card's **✕**, cancels it and frees its seat.
  - **Remove says what happens to seats** (OQ-55): "Stop sharing with Kit Williams? They keep any seat they hold now. You can ask again later." Requests and invitations say their saved seat is free again.
  - **Addresses are stored lower-cased** (OQ-57, 4.8). OQ-57 was wrong: account addresses are a case-insensitive type, so sign-in and lookups already ignored capitals. The answer under it says so. As you asked, honuware now stores new and changed addresses trimmed and lower-cased, and the migration `honuware/0004_lower_case_emails` fixes the ones already there. A booking's "for someone else" address is stored the same way. No app migration.
  - **Mutation check:** four mutations, each caught (4.11).
  - **Walkthrough:** *Testing Phase 4 locally* updated. Part A picks Kit by name, Part D cancels a mistyped invitation, and Part E has the new confirm. No new questions.
  - Gates: honuware 1,975 on Windows and Linux. knottyyoga 5,832 on Windows and on pinned Linux, and 5,858 on Linux against the local honuware. CommunityFinder 2,579 on Linux against the local honuware. Angular 4,441 on Windows and Linux.
- **v0.14 (12/1/2026)**: Mason asked for Phase 4, *Share a membership in one step*. Built, not shipped. 4.5's last box is yours: releasing `@honuware/ui` **0.5.0** and installing it. What changed:
  - **Invite from the seat card.** After **Subscribe** and on My Membership, an empty seat offers the people you already share with and an email field.
    - If they've already accepted you, they're seated at once and emailed.
    - If they have an account, they get a request that names the seat, and **Accept** puts them on it.
    - If they have no account, they get an invitation. Registering from its link turns it into the same request.
    - Each outcome answers with a sentence, and refusals such as "Every seat on your … is taken." are sentences too, not errors.
  - **The seat card reads its own seats.** Seat 1 says **You**, and **Assign to myself** no longer shows to someone already seated. The cart, booking and **Subscribe** pages had passed it an empty list. A membership nobody's on yet asks "**Who is this membership for?**", with **Me**.
  - **Sharing** replaces **Purchase Sharing**, at `/my/sharing`. The old address redirects there, the My Account tile is renamed to match, and **Remove** asks first. It has five sections:
    - **Waiting for you**
    - **People you share with**, with each person's status and seat
    - **Add a person**
    - **Shared with you**, which now includes class packs (OQ-52)
    - **People who share with you**
  - **The banner** (D5): signed in with a request waiting, the home page and My Account show it with **Accept** and **Decline**, three at most. Accepting refreshes the page's membership without a reload.
  - **No one new while a switch to fewer seats waits** (OQ-48). Inviting and assigning are refused with a sentence naming the switch, for staff too. The seat card says it before anyone tries. **Keep** lifts it.
  - **Emails with links:** the request (**Accept or decline**), the invitation (**Create your account**, **Sign in**), and two new ones: "You're now on Mason's …" to someone seated, and "… accepted, but isn't on your … yet" to the payer. They say "their", not "his".
  - **Addresses ignore capitals** for sharing: invitations are stored lower-cased, and the account lookup tries the address as typed, then lower-cased. Accounts themselves don't, which is OQ-57.
  - **Migration `app/0016_sharing_invites_name_a_seat`** gives requests and invitations the seat they offer. 8.4's are still `0017` and `0018`.
  - **`@honuware/ui` 0.5.0** (4.5): **Create Account** fills in the email from the link and keeps the way back to **Sharing** through activation, which opens a new tab. It's bumped, built and tested, not released. The app is still on 0.3.1, so the install also brings 0.4.0's image upload limit. Tested against a packed 0.5.0: the app builds, and its 4,414 specs passed.
  - **Mutation check:** four mutations, each caught (4.7).
  - **New walkthrough:** *Testing Phase 4 locally*, under 4.7. New questions: OQ-55 (Remove leaves the seat), OQ-56 (no way to call off an invitation) and OQ-57 (capitals in account emails).
  - Gates: C++ 5,798 on Windows and on pinned Linux, with all four programs built on Linux. Angular 4,415 on Windows and Linux. `@honuware/ui` 566 on Windows and Linux.
- **v0.13.1 (12/1/2026)**: Mason ran *Testing 3.6 locally* at 6:15 PM. My Membership and **Membership Details** both showed December 2, 2026 – January 1, 2027. Answered under Part A's step 5. What changed:
  - **The server had it right.** It charged $300.00 for all of December, and the membership runs from 6:15 PM on December 1 to midnight Pacific on January 1, next charge January 1. That's the same check run directly on your database, read-only.
  - **The pages were in UTC.** They fetched the studio's zone once, when the tab loaded, and if that one fetch failed they stayed on UTC until the next reload. A fresh load against your server gets Pacific (checked headless, signed out), so your tab most likely loaded while the server was stopped or still starting. Signing in doesn't reload the tab.
  - **Fixed:** each page that shows membership dates now fetches the zone before it opens, unless the server has already given it. A failed fetch is tried again by the next such page, so a tab opened while the server was down puts itself right. The fetch at start-up is gone.
  - Gates: Angular 4,353 on Windows and on Linux. C++ is unchanged.
- **v0.13 (12/1/2026)**: Mason asked for the rest of Phase 3, with hand-testing steps for what the automated tests don't cover. That's **3.6**, months in the studio's time zone, which answers OQ-35. 3.4's release box is still yours. Built, not shipped. What changed:
  - **Months run midnight to midnight in the studio's zone**, `default_studio_timezone` (Pacific), instead of UTC. Bought at 6 PM on November 30, **Start today** now charges one day of November, and the next charge is December 1. Upgrades, **Start on the 1st**, later months, the billing run and the five membership emails all count the studio's days. Your 11/30 Part H run is the case it fixes.
  - **Migration `app/0015_membership_months_in_studio_time`** moves live memberships, their charges, entitlements and seats from UTC midnight to the studio's midnight on the same date. So Phase 4.1's migration is now `0016`, and 8.4's are `0017` and `0018`.
  - **The pages read the zone once at start-up** *(v0.13.1: now before each membership page opens, until the server has answered)*, from a new public `GET /api/studio_timezone`, not from each membership response as planned. My Membership, the detail and subscribe pages, and the staff Memberships, Create Membership, Entitlements and product pages all show the studio's dates. The staff filters and later-month lists count from the studio's month.
  - **The evening notes are gone** from Phase 2's and Phase 3's walkthroughs and from Part H: the same day gives the same amount, morning or evening.
  - **New walkthrough:** *Testing 3.6 locally*, under 3.6, to run between 4 PM and midnight Pacific.
  - Gates: in 3.6.
- **v0.12 (11/30/2026)**: Mason reran Part H and noted that `start_membership` charged a full month, and two billing runs charged January and February. He also felt the first purchase shouldn't be on the command line. The answer is under Part H's last step, and the changes are the new **3.9**. Built, not shipped. What changed:
  - **Not a bug.** He ran it at 10:46 PM on 11/30, already December 1 in UTC, when the server counts months (OQ-35). So **Start today** charged December in full, on the site as well. Each billing run then bills one more month.
  - **The billing commands say which month.** `advance_subscription_billing` names the month it makes due. `run_billing` gives each charge's amount and month, e.g. "Sub 1: charged $300.00 for January 1, 2027 to January 31, 2027". Checked live on a scratch database.
  - **Part H buys on the site.** Kit subscribes with **Start today** and the 4111 card, then the test helper runs the billing once. Its dates are for a test in December, with the rule for other days up front. Part I's **Ends** date follows.
  - Gates: in 3.9.
  - **The server didn't relink**, since it was running. Nothing it shows changed in 3.9, so Part H works with the one you have; rebuild it when you next stop it. The test helper did relink.
- **v0.11 (11/30/2026)**: Mason asked for Part H to run on its own from a blank database, and, in his note on Part I, for "membership" in place of "subscription" everywhere. Both are the new **3.8**. Built, not shipped. What changed:
  - **Part H stands alone.** It starts with the database helper. Then two new test-helper commands set Kit up: **`add_good_card`** saves Square's sandbox test card as Kit's default, and **`start_membership --product=gold-couples`** signs Kit up as **Start today** does. Then the billing run charges December, as before. Checked live against the sandbox on a scratch database.
    - Square's test card saves as VISA ending **5858**, not 1111. The walkthrough says so.
  - **"Membership" everywhere people read it**, about 45 places: **Cancel Membership** (Part I), **Keep Membership**, **Membership Details**, **Membership Created!**, the staff pages (**Memberships**, **Create Membership**, **Upgrade Membership**, **Membership Revenue Summary**), the product kind, six emails and the server's messages. The renewal email's subject is now "… Gold Couple's Membership Payment Confirmation".
    - Kept: the verb **Subscribe**, the calendar feed's "subscribe", and what only developers see. Part I's answer says why.
  - Walkthroughs updated: Parts B, D, H and I, and Phase 11's page names.
  - Gates: in 3.8.
  - **Before your next hand test:** close the test helper and stop the server, then rebuild both. Both were running, so neither has these changes, and the new commands are only in the new test helper.
- **v0.10 (11/30/2026)**: Mason hand-tested Phase 3 and noted nine things in *Testing Phase 3 locally*, the last after trying the first fixes. Each now has an answer under it, marked "→", and the fixes are the new **3.7**. Built, not shipped. What changed:
  - **Fixed:**
    - **User Information** didn't show **Gold member** to someone on another person's membership. It read only their own subscriptions. It now reads the membership summary, which names what each membership grants. **Shared with you** shows the same badge.
    - **The test helper couldn't reach Square** ("Problem with the SSL CA cert"). The build now puts the CA bundle beside it.
    - **A renewal was refused**: "Different request parameters used for the same idempotency_key". A renewal's key was only the membership's id and month, which repeat in every database sharing the Square account. This one collided with my own scratch check. The key now includes when the membership was created.
    - **A card Square refused** showed only "Failed to save card." Saved Cards and the card picker now show Square's reason.
    - **Past memberships** compared the end date with the browser's clock, which can run behind the server's. It now goes by the server's list of current memberships. I couldn't reproduce the miss itself, so this removes its likely cause.
  - **New:**
    - The test helper's **`add_declining_card`** gives someone a saved card that Square's sandbox declines, since the sandbox won't save its decline card. Part C uses it.
    - **Seat Assignments** lists up to ten people you share with, to click without searching (your request, and part of 4.6).
  - **No change:** **Details** works. The walkthrough now says which button it is.
  - Gates, on the same pin: C++ Windows 5,643 passed, Linux 5,643 passed. Angular Windows 4,311 passed, Linux 4,311 passed. Details in 3.7.
  - **Before your next hand test:** close the test helper and stop the server, then rebuild. Both were running, so neither picked up these changes.
- **v0.9 (11/20/2026)**: Mason answered OQ-32 to OQ-54. What changed:
  - **Built now: one email per renewal** (OQ-36, new **3.5**). A monthly renewal, and a retry after a failed one, now send only the billing confirmation, which carries the receipt. Before, `PayWithCard` sent its own payment confirmation as well.
    - *Found while building, and fixed:* that email gave the period as "December 1, 2026 – January 1, 2027". It now ends on the period's last day, December 31. Both billing subjects (paid and failed) also hard-coded "Knotty Yoga". They now take the studio's name from its settings, as the change emails do.
    - C++: Windows 5,636 passed, Linux 5,636 passed: Phase 3's 5,634 plus the two new tests. Angular is unchanged at 4,290, since nothing in `ui/` changed.
    - *Testing Phase 3 locally* gains **Part H**, a renewal run from the test helper. The cancel moves to **Part I**.
  - **Planned, not built: months in the studio's time zone** (OQ-35, new **3.6**). The setting already exists: `default_studio_timezone`, seeded as Pacific, which the instructor digests already use. Only the membership code ignores it. OQ-35 stays open on when to build it. My recommendation is before Phases 2 and 3 ship.
  - **OQ-51 is resolved.** It never needed a decision. 5.1's list of intro-workshop links now names My Membership's.
  - **Your defaults are recorded where the work lands:**
    - OQ-44 and OQ-47 → 10.13: a refund puts store credit back first, and a member can cancel their own unpaid order.
    - OQ-46 → 9.6: the two-at-once signup test.
    - OQ-48 → 4.3 and 4.6: no new seat while a switch to fewer seats waits.
    - OQ-52 → 4.6: other shared purchases are listed on **Sharing**.
    - OQ-53 → 10.12: the seat email names the last day.
    - OQ-54 → new **11.9**: staff get the member's **Change membership** panel.
    - OQ-32, 33, 34, 37, 38, 40, 42, 43, 45, 49 and 50 stay as built, with nothing to change.
  - **Open questions:** OQ-7 (the bios) and OQ-35 (when to build 3.6). Everything else is under *Resolved 11/20/2026*.
- **v0.8 (11/20/2026)**: Phase 3 is built and tested, and not shipped. What changed:
  - **3.1–3.3 are done, with tests.** 3.4 has the gates and the walkthrough; the release is left for Mason. Phase 3 changes only knottyyoga, so the pin is unchanged.
    - C++: Windows 5,634 passed, Linux 5,634 passed. That's 41 more than v0.7.1's 5,593.
    - Angular: 4,290 passed on Windows and on Linux. That's 59 more than v0.7's 4,231.
  - **New: *Testing Phase 3 locally*** under 3.4. It runs from a blank database and walks Kit through Silver, a declined upgrade, an upgrade from **Switch to this**, a second seat for Mason2, a switch to one seat naming who comes off, changing their mind, and a cancel.
  - **OQ-41 is settled.** All four bugs were real. Each is fixed, with a test.
  - **Where the build differs from the plan.** Each is noted in its item as *As built*:
    - Upgrades are priced by a new `PlanUpgradeCharge`, not `CalculateProratedCharge`. It counts days as **Start today** does (OQ-35).
    - A change at period end is a waiting membership of its own (`replaces_subscription_id`). The people coming off are marked on their seat (`leaves_us`). Migration `app/0014_membership_changes` adds both, so Phase 4.1's migration is now `0015`, and 8.4's are `0016` and `0017`.
    - Choosing the current tier while a switch waits calls the switch off, instead of being refused.
    - A membership that hasn't started changes tier in place, and one with no card can't change.
    - My Membership keeps a **Past memberships** list, so ended memberships and their billing history stay reachable.
    - **Shared with you** lists memberships only (OQ-52).
    - **Switch to this** on the Memberships pages opens the change at that tier.
    - The admin change lost its `immediate` flag and shows the server's reason when it's refused.
  - **Found while building, and fixed:**
    - A `?change=` link for the tier you're already on opened an empty panel. It now shows the card alone.
    - A seat coming off read "leaves Dec 1", the first day without it. It now reads "until Nov 30", the last day with it, like the period and the **Ends** badge.
    - The mock's many-rows seed (for the paging specs) needed 23 memberships shared with you, since **Shared with you** now reads the membership summary.
  - **New open questions:** OQ-48 to OQ-54, each built to its default.
- **v0.7.1 (11/20/2026)**: found while hand-testing Phase 2. In Part C, Mason booked a massage, then another an hour earlier, and got no **Already bought** dialog. The walkthrough expected one. The code was right and the plan was wrong: the check compares booked times as well as items (2.5). A new time is a new order, which suits members who book the next few massages at once. What changed:
  - 2.5's *As built* note and OQ-39 now say so. OQ-39 is settled.
  - Two tests pin it: `PurchasesTest.FindRecentPaidMatchTellsMassageTimesApart` and `…TellsClassDatesApart`. Removing the booked times from the check now fails three tests (2.10's mutation table).
  - Part C now expects no dialog. Part D checks the setting saves, not its effect on a massage. The dialog itself joins the automated-tests list, since no seeded product can be ordered the same way twice.
  - Tests after the change, C++ on pin `838045f`: Windows 5,593 passed, Linux 5,593 passed (pinned volume; both shipped programs built). That's the 5,591 plus the two new tests. Angular is unchanged at 4,231, since nothing in `ui/` changed.
- **v0.7 (11/19/2026)**: Phase 2 is built and tested, and not shipped. What changed:
  - **2.1–2.9 are done, with tests.** 2.10's mutation check and gates are done; only the release is left, for Mason.
    - C++ on pin `838045f`: Windows 5,591 passed, Linux 5,591 passed.
    - Angular: 4,231 passed on Windows and on Linux.
    - All 13 mutants are caught. Two needed new or fixed tests: a member's cancel of one cart booking (2 new `BookingHelper` tests), and the window's fallback (2 tests now expect 10, not the constant).
  - **New: *Testing Phase 2 locally*** and the **`sandbox.15` release notes**, both under 2.10. The walkthrough runs from a blank database: Square's decline card for 2.1, Ashley's two-massage cart for 2.9, and Studio Settings in a second window.
  - **Where the build differs from the plan.** Each is noted in its item as *As built*:
    - The duplicate check is in `purchase_pay_card` only, which every card payment goes through (OQ-38). The check-in desk and the provider's upgrade charge skip it (OQ-40).
    - `RefundBookingShare` takes the booking's id and finds its line itself.
    - The two-at-once signup test checks the row lock on one connection. The true race test waits for 9.6 (OQ-46).
    - The Studio Settings tile sorts with the others, two after **Site Theme**, until 11.2's Website group.
    - Idempotency keys: kept after a lost answer or a 5xx, renewed after a 4xx (Square refuses a reused key with another card).
    - A saved card must be the subscriber's own and active, for every start choice (`CARD_NOT_USABLE`).
    - The admin create checks `manage_subscriptions` before it reads the body.
    - The event, service and series booking pages also ask "Buy it again?". Six pages, not four, keep **Processing...** on one line.
    - The cancel banner names the amount and no longer shows the credit's voucher code.
  - **Found while building, and fixed:**
    - The header's **Memberships** opens `/shop`, which had no "You're a **Gold** member" line. The line is now shared by both Memberships pages (2.7).
    - The membership warnings printed the whole product name ("a **Knotty Yoga Gold Membership** membership"). They now say "a **Gold** membership". The specs' data had used short names, which hid it.
    - **My Purchases** printed the raw `partially_refunded`. It now reads **Partially Refunded**, and such an order reopens as a receipt.
    - The server sends true/false flags as the strings `"true"`/`"false"`, and `"false"` is truthy. The subscribe pages now compare the string, so a staff-only start choice never shows to a member.
    - The mutation check found that no `BookingHelper` test cancelled one booking out of a cart. A member's own cancel could have gone back to refunding the whole order and every test would still pass. There are now two such tests (service as credit, event to the card).
    - The new **Studio Settings** page was missing from the mobile audit's route list. It's added, and the audit passes.
  - **New open questions:** OQ-33 to OQ-47, each built to its default. OQ-47 grew: an unpaid cart keeps its booked times, and opening the cart again makes a second order.
  - **12.2 gained *Carried from Phase 2*:** two server answers found while testing.
- **v0.6.1 (11/19/2026)**: found while hand-testing Phase 1. The Class Schedules details card now shows the class's name as its heading, laid out as Mason asked: photo left; name; facts on one line; description underneath (*Class Schedules: the class card*, under 1.6). Before, the name appeared only in the **Class** picker. *Testing Phase 1 locally* now expects it, and its build setup reflects the 11/18 pin bump. Part C now also expects **Failed to load requirements** for Kit. The Requirements card's read needs `manage_class_schedule`, which predates Phase 1; OQ-32 records it.
- **v0.6 (11/18/2026)**: Phase 1 is built and tested but not shipped. Mason is holding it to ship with later phases. What changed:
  - **1.1–1.5 are done, with tests.** The 1.6 gates passed on both platforms, and the mutation check caught every mutation. The release steps (push, pin bump, `@honuware/ui` release, `sandbox.14`, the production probe) wait for ship time.
  - **1.2's expectations, corrected to what's true:**
    - `manage_products` is *allowed* on `classes` (1.1's grant), not refused.
    - GET `delete_item` answers 405, not "not found".
    - The existing CRUD tests had to sign in: they all wrote signed out.
  - **New: *Testing Phase 1 locally*** under 1.6, a click-by-click walkthrough. It covers an admin's saves and deletes, Manage Data's delete, and a non-admin with `manage_products` on Class Schedules. It also lists what only the automated tests can check.
  - **OQ-32 grew a point:** on `manage_products` alone, Class Schedules saves the class but can't load its instances or set its tags, which need `manage_class_schedule`.
  - **12.2 gained *Carried from Phase 1*:** three items found during the inventory and census.
- **v0.5 (11/17/2026)**: OQ-31 is answered and confirmed: no hardcoded policy, and the three seeded policies as proposed. Still planning only. What changed:
  - **Policies are data, and the seed only writes the starting rows.** Which policy a product uses is already picked on its product page. 10.13's **Cancellation Policies** page edits the policies themselves.
  - **The one hardcoded rule goes.** Class bookings' no-refund rule (P-6) was code (`booking_helper.cpp:900-911`). It becomes a seeded **Class bookings** policy on the class and series products. The fixed sentences about classes, series and services on the booking and My Bookings pages are built from the rows instead (10.13).
  - **Two rules stay in code:** a cancellation by the studio, and leaving a waitlist, both refund in full.
  - **Still open:** OQ-7, the bios.
- **v0.4 (11/17/2026)**: OQ-22 is decided, and Ashley's feedback is folded in. This is still planning only. What changed:
  - **Fonts: option D** (OQ-22). The server fills in the page head, as 9.4 describes. 9.4 is no longer marked as a default, and option A's fallback lines are gone from 9.4, 9.7 and 11.1.
  - **Ashley's eleven points are mapped** in *Where each piece of feedback goes* (A1–A11), and nothing is dropped. Five of them add work:
    - **Cancelling one item of a cart refunds the whole cart** (A8, F23). Her one-hour massage credited her for both massages. Checking it turned up the same fault when the studio cancels a session (P15). New **2.9** refunds only that booking's item. It ships with Phase 2, since it's money.
    - **No cancellation policy exists, so every cancellation refunds in full, at any time** (P16, F24). New **10.13** seeds your policy, shows it on a page, and links it from the cancel warning together with the exact amount. It needs your policy (OQ-31).
    - **One attendance control with three states** (A1, A2, F25; new **8.6**): *going*, *can't make it* (with the note) and *not planned*. It looks the same on the home page, My Weekly Plan, Our Classes and the calendar. Today a skipped class looks unplanned on Our Classes, and the big **I can't make it** button reads as a status.
    - **An On my plan view** on Our Classes and the calendar (A3, 8.3).
    - **The class page lists its weekly times,** and its calendar link shows that class (A9, F26, 8.5). **Book with Caleb** from the Providers page (A11, 10.6).
  - **Her other points were already in the plan:**
    - an upgrade mid-month (Phase 3, prorated by OQ-2)
    - Browse Services going to Memberships (10.8, as Jennifer found)
    - picking a linked account instead of searching (4.6)
    - the slow calendar (9.5)
    - finding All Classes (10.4 adds a link and keeps your OQ-13 menu call)
  - **New open question:** OQ-31, the cancellation policy itself.
- **v0.3 (11/17/2026)** — Mason's second round of answers folded in. Still planning only. Eight questions are now resolved; two stay open (OQ-7 bios, OQ-22 fonts). What changed:
  - **Approved as written:** the FAQ and the Silver and Gold text (OQ-9), the subscribe page before sign-in (OQ-14), sizes inside each card (OQ-15), no products regrouping (OQ-19), CloudFront for public photos (OQ-21, 9.8) and 4 database connections (OQ-30).
  - **Manage Data: the Developer role, and no rollback** (OQ-20). You asked for my view: the role is the right call, and rollback isn't worth building now. RDS already keeps seven days of point-in-time backups, and you'll be the only person using the page. Phase 12 is no longer a default.
  - **Starting a membership is redesigned** (OQ-27, 2.3):
    - Members choose **Start today**, paying for the rest of this month by the day, or **Start on the 1st** of next month, with nothing charged until then.
    - Staff get a third choice: **rest of this month free**, with next month charged now.
    - The server works out the dates and amounts from the choice, and one preview endpoint shows the same numbers on the page, signed in or not.
  - **Found while checking OQ-27 (P13):** a member who subscribes "for this month" pays the **whole** month's price, even on the 28th. The page sends the full calendar month, so nothing is prorated (F4). 2.3 fixes it.
  - **Also found (P14): every monthly renewal drops the shared seats.** The billing run makes a new entitlement each month and seats only the payer, so whoever shares a couple's or family membership loses access on the 1st (F22). 2.2 now carries the seats over. That's urgent for Phase 4, since sharing is what it makes easy.
  - **OQ-22 has a new option, and it's now the default:** the server fills in the page's `<head>` from the database, so a font change in **Site Theme** reaches first paint without a deploy. That rewrites 7.4. No timer is needed: the server builds the head when asked and caches it, and a Site Theme save clears the cache.
  - **A correction to v0.2.** I wrote that 13.1's per-page titles and preview tags would fix link previews. They wouldn't on their own. The page is a static file from S3, and Angular adds those tags only once JavaScript runs, which link previews never do. They work once the server fills them into the served page, the same mechanism as the new 7.4. 13.1 and 13.2 now say so.
- **v0.2 (11/16/2026)** — Mason's answers folded in (see *Open questions*; his answers are kept as written). Still planning only. What changed:
  - **More than one membership is allowed,** behind a warning the buyer must tick that names what they already pay for (OQ-1, D2, 2.2). A second membership doesn't give the buyer its first seat, since it's usually for someone else.
  - **Production is reinstalled from the seed** at the final release, not migrated (OQ-6, D8, Phase 15). The testers register again. Every "production edit" step is gone, along with the migrations that only fixed data or wording. 2.8's clean-up of the testers' extra memberships is gone too (OQ-5).
  - **Upgrades are prorated** (OQ-2). **A downgrade to fewer seats asks who comes off** (OQ-3, 3.1, 3.3).
  - **New Studio Settings page** (2.8). It holds the "you just bought this" window (default 10 minutes, OQ-4) and the late sign-up window.
  - **A class stays on the sign-up lists until two hours after it ends,** so walk-ins and late arrivals can still be marked (OQ-26, 8.2). It sits under **Earlier today** so it isn't mistaken for an upcoming class.
  - **No Classes menu, and Gallery stays under About** (OQ-12, OQ-13). Instead, **Our Classes opens on Full Schedule for anyone without a membership,** with the existing lock and "Requires a membership" on members' classes (8.3).
  - **No email per weekly-plan tap, and every notification email links to its settings** (OQ-28, 8.1, 10.12). Calendar entries come from the personal calendar feed instead of one email per class.
  - **A visiting teacher needs an account;** the "Led by" column is dropped (OQ-18, 11.5).
  - **Your copy is in:**
    - the new-student FAQ, as a draft for your approval (5.3)
    - the Silver and Gold descriptions (5.2)
    - your "prepares you for" pairs (8.4)

    The favicon is the logo's figure in the red fabric (OQ-25, 10.2).
  - **Manage Data becomes a developer's tool** behind its own permission, by default. Its help text, foreign-key previews, table list and history are deferred (OQ-20, Phase 12).
  - **Public photos are cached at CloudFront's edge,** in answer to your image-cache question (OQ-21, new 9.8).
  - **The questions you asked me to explain** each have a fuller write-up and a recommendation: OQ-14, 15, 19, 20, 21, 22, 27 and 30. OQ-29 needed no decision and is closed.
  - **Checked while revising:** no member page writes through the generic data API (the shop's `addItem` calls are the cart service's), so Phase 1.2 breaks no member page. The generic writes come from about twenty Manage Products pages (1.1).
- **v0.1 (11/16/2026)** — First plan from the three testers' feedback. Planning only; no code changed.
  - Every piece of feedback is mapped to a plan item in *Where each piece of feedback goes*. Nothing is dropped. One item, a site search, is left as a question (OQ-24).
  - **Checking the code turned up five problems that nobody reported.** Two of them are urgent, and they come first:
    1. **Anyone, signed in or not, can add, change or delete products and classes through the generic data API** (F1). This is live on the sandbox site today. **Phase 1** closes it and ships on its own, before anything else.
    2. **A declined card leaves an active, unpaid membership behind** (F3). The monthly billing job will charge it later, and every retry adds another one. Together with the double charge (F2), this is the likely source of Thomas's "three memberships". **Phase 2**.
    3. Choosing a future start month makes that month free (F4). Phase 2.
    4. Changing a membership cancels the old one *before* charging for the new one, so a declined upgrade leaves the member with neither (F6). Phase 3.
    5. Several smaller ones, listed under the phase that fixes each: the Pricing Overview shows staff permissions as price columns (11.6), Who's Teaching What misses every recurring class (11.8), and an invitation is lost if the email's capital letters differ (4.1).
  - Thomas's feedback is ordered first, as asked. His "most critical issue" (paying twice, three memberships) is Phase 2, sharing a couple's membership is Phase 4, and the conversion funnel is Phases 3, 5 and 8.
  - **Releases:** Phase 1 goes out alone, as soon as it is green. Phase 2 goes next. The rest ship together after verification (Phase 15).
- **Migration numbers** follow build order: app `0013`–`0016`, honuware `0004`–`0005` (v0.2: content and data-fix migrations dropped, D8). If phases are built in a different order, they are renumbered then. *(v0.13: Phase 3 took `0014` and 3.6 took `0015`, so Phase 4.1 is `0016` and 8.4's are `0017` and `0018`. v0.17: 5.8 took `0017`, so 8.4's are `0018` and `0019`. v0.18: Phase 6 took `0018`, so 8.4's are `0019` and `0020`.)*
- **Who builds (standing agreement, Finishing website OQ-18).** The Overview's line "I will build the C++ server and run tests myself" is superseded. **Claude builds and runs the tests on both Windows and Linux, fixes what fails, and reports the result for each platform** ("Windows: N passed. Linux: M passed."). Claude says so before long or destructive runs. Git stays Mason's: Claude only reads history. Mason commits, pushes and tags, unless he asks Claude to tag.
- **Three repos.** Some items change the framework:
  - `server_components` (honuware C++), pinned by `GIT_TAG` in both knottyyoga and CommunityFinder
  - `honuware-web-components` (`@honuware/ui`), exact-pinned in `ui/package.json`

  Each such item ends with the usual cycle: gates → Mason pushes → CI → pin bump or npm release → the app's gates. Items are tagged *(server_components)*, *(@honuware/ui)* or *(knottyyoga)*.
- **The working tree isn't clean.** The iCal feed work is uncommitted: `personal_ical_feed_helper.*`, `get_my_ical_feed.cpp`, `create_database.cpp`, `web_app.cpp`, two CMakeLists and two tests. Phase 1's release needs Mason to commit it or set it aside first, so the tag carries only what's meant to ship.

---

# Where each piece of feedback goes

**T** = Thomas, **G** = Gifford, **J** = Jennifer, **A** = Ashley, **P** = found while planning.

| # | Feedback | Plan |
|---|---|---|
| T1 | Intro workshop button should land on intro workshops; say what to do when none are scheduled | 5.1 |
| T2 | Longer membership descriptions; Silver vs Gold; choose one, two or family | 5.2 |
| T3 | "Plan your week" with no membership shows "no eligible classes" and no way to a membership | 5.5 |
| T4 | My Account: no-membership call-out first; order by what people come to do | 5.4 |
| T5, T6 | "My Subscriptions" should be "My Membership"; extra click in its empty state | 3.3 |
| T7 | Back, then Purchase again, charged twice | 2.1, 2.5, 2.6 |
| T8 | Signed in, Memberships should show my level and a way to change it | 2.2, 2.7, 3.3 |
| T9 | Couple's: "1/2 seats" plus "Assign to me"; too many steps | 4.6 |
| T10 | Sharing email has no link | 4.3 |
| T11 | Bri couldn't find the sharing request | 4.1, 4.3, 4.5, 4.6 |
| T12 | "Sharing permissions" and "sharing membership" are separate | D4, 4.6 |
| T13 | No way to go from Silver to Gold | Phase 3 |
| T14 | Class page: beginner classes lead to the others; order by level | 8.4 |
| T15 | Tapping one class in My Weekly Plan reloads everything | 8.1 |
| T16 | Sign-up list shows classes that already happened today | 8.2 |
| T17 | Our Classes offers sign-up for classes already on my plan | 8.3 |
| T18 | Aerial Rope → schedule is slow | 9.5 |
| T19 | Default Angular favicon | 10.2 |
| T20 | Footer hidden behind Android's bottom bar | 10.1 |
| T21 | Get Started button lands past step 7 | 10.1 |
| T22 | Ended up with three memberships | 2.1, 2.2 |
| T23 | Spinner pushes "Processing" to a new line | 2.6 |
| T24 | `gold_member` / `silver_member` with underscores | 3.3, 5.4 |
| T25, T26 | Mason's and Gifford's bios undersell them | 10.10 |
| T27 | Favorite Instructors does nothing | 5.4 |
| T28 | Change Password asks for the old password twice | 10.3 |
| T29 | A business overview for the owner | 11.1 |
| T30 | Manage Data gives no context; schema help; foreign-key preview | 12.1: developer-only; help deferred (OQ-20) |
| T31 | No versioning or rollback | 12.1, 12.3 (OQ-20) |
| T32 | Login prompt on the first visit to Manage Products | 11.3 |
| T33 | The grid of tiles; group it under ~5 headings | 11.2 |
| T34 | Attendance plan search can't find people without a plan | 11.4 |
| T35 | No way to create a one-off workshop | 11.5 |
| T36 | Pricing Overview: say the table is by role, and Standard is the default | 11.6 |
| T37 | Utilization reports should look forward as well as back | 11.8 |
| T38 | Leftover "decision history" wording | 10.9 |
| T39 | Session tokens vs JWTs across replicas | F15, D6 (no change) |
| T40 | Back and forward behave inconsistently | 2.6, 10.1, 10.11 |
| T41 | A raw database API is a big attack surface; red-team it | Phase 1, 12.2 |
| T42 | Inline style in the index document | D7, 9.7 |
| T43 | Script references belong in the head | 9.3, 9.7 |
| T44 | Server-rendered signed-out home page | Phase 13 |
| T45 | `site_info` is late and slow | 9.2, 9.3 |
| T46 | Fonts start late | 9.4 |
| G1 | Let newcomers explore before committing or making an account | 5.2, 5.3 |
| G2, G8, G9 | Gallery to the top level; unbury Weekly Schedule and Calendar | No menu change (OQ-12, OQ-13); 8.3 |
| G3 | A site search | Not now (OQ-24) |
| G4 | "Our" used inconsistently | 10.4 |
| G5 | Blue links | 10.7 |
| G6 | "Show me how" under the headline | 10.5 |
| G7 | Getting Started: lighter, with a prerequisites / new-student FAQ | 5.3 |
| G10 | 3+ seconds to see the schedule | 9.5, 9.6 |
| G11 | List providers with services; massage discoverability | 10.6 |
| G12 | "Events", not "Upcoming Events" | 10.4 |
| G13 | Why is "Browse bookable services →" on Memberships? | 5.2 |
| G14 | Show the subscribe page before sign-in | 5.2 |
| G15 | Account tag: add status and dates | 5.4 |
| G16 | Favorite instructors' classes | 5.4 |
| G17 | "Search people to assign" has no affordance | 4.6 |
| G18 | Manage Data: left navigation instead of a dropdown | 12.3 |
| G19 | Categorize products | 11.2 (OQ-19) |
| J1 | My Bookings' "Browse services" goes to Memberships | 10.8 |
| J2 | Back from a Get Started link doesn't return to the step | 10.1 |
| A1 | Schedule list: the big **I can't make it** button reads as the class's status | 8.6 |
| A2 | A class marked "can't make it" shows as unplanned on Our Classes | 8.6 |
| A3 | The calendar's My Schedule should show only the classes I've planned | 8.3 |
| A4 | Upgrade a membership mid-month | Phase 3 |
| A5 | My Bookings' Browse Services goes to Memberships | 10.8 (as J1) |
| A6 | Pick from my linked accounts instead of searching | 4.6 (as G17) |
| A7 | Link the cancellation policy from the cancel warning | 10.13 (OQ-31) |
| A8 | Cancelling one massage of a two-massage cart credited the whole cart | 2.9 |
| A9 | The class page's schedule link hides a class I'm not in; put the weekly times on the page; the calendar is slow | 8.5, 9.5 |
| A10 | Hard to find the list of all classes | 10.4 |
| A11 | **Book with Caleb** from his card on Providers | 10.6 |
| P1 | Generic writes need no sign-in | Phase 1 |
| P2 | Declined card leaves an active membership | 2.1 |
| P3 | A future start month is free | 2.3 |
| P4 | Two emails for one subscription | 2.4 |
| P5 | Change of membership cancels before charging | 3.1 |
| P6 | Pricing Overview shows every permission | 11.6 |
| P7 | Attendance Templates tile shown to people who can't use it | 11.4 |
| P8 | Who's Teaching What misses recurring classes; Subscription Revenue mislabels counts as money | 11.8 |
| P9 | Invitations match email case-sensitively | 4.1 |
| P10 | Registration drops `returnUrl` | 4.5 |
| P11 | The browser sends one request at a time | 9.6 |
| P12 | The seat card's sharing link goes nowhere (`/my/account#sharing`) | 4.6 |
| P13 | Subscribing "for this month" charges the whole month, whatever the date | 2.3 |
| P14 | A monthly renewal drops shared seats and seats the payer again | 2.2 |
| P15 | The studio cancelling a session also refunds the booking's whole cart | 2.9 |
| P16 | No cancellation policy is seeded, so every cancellation refunds in full | 10.13 (OQ-31) |

---

# Current state (verified against the code, 11/16/2026)

Production runs `v1.0.0-sandbox.13` (10/30) on the Square sandbox. Commit `777e5363` (11/4) is on master but not released.

**Facts the plan depends on:**

1. **The generic write endpoints check only the table allow-list, not the caller.**
   - `add_item`, `add_item_fetch_primary_key`, `update_item` and `delete_item` all call `IsTableAllowed` (server_components `platform/endpoints/add_item.cpp:59` and the same line in the others).
   - That list starts from the app's base `allowed_tables`, which applies even when signed out. It includes **`products`** and **`classes`** (`create_database.cpp:353-376`).
   - `RequireTableWriteAccess` exists for exactly this case (`endpoint_auth_helper.cpp:284-313`, "it would let any logged-in user write to every public table"), but only the photo endpoints use it.
   - The CSRF guard compares a cookie with a header (`csrf_guard.cpp:115-122`). A script that isn't a browser sets both.
   - `delete_item` is a **GET** route, so the CSRF guard skips it altogether (`csrf_guard.cpp:57-66`). With the session cookie on `SameSite=Lax`, a link on another site that an admin clicks can delete rows as that admin.
   - The base list also exposes every member's attendance plan, notification preferences and iCal feed rows to anyone (the token hash is redacted).
2. **Back, then Purchase again, charges twice.**
   - The order lives only in the page component (`checkout.component.ts:29`, `subscription-signup.component.ts:130`). Coming back builds a new component with no order and a new `crypto.randomUUID()` key (`checkout.component.ts:253-257`, `subscription-signup.component.ts:125`).
   - Both server paths create a fresh row. The "already paid" guard (`payment_helper.cpp:135-149`) and the idempotency record (scoped to `purchase_pay_card/<purchaseId>`, `:152-157`) protect only the *same* purchase.
3. **A declined first charge leaves an active membership.**
   - `CreateSubscription` inserts the `active` row with the saved card and next billing date (`subscription_helper.cpp:141`) *before* charging (`:183`).
   - On a decline it returns (`:185-189`). The endpoint answers 400 but returns normally from its transaction (`endpoints/subscriptions.cpp:439-442`), which commits.
   - The billing run picks the row up later. Each retry adds one.
4. **Start months: a later one is free, and this one isn't prorated.** The member's **Subscribe** page offers this month and the next five.
   - **A later month is free.** No charge is made: the "no entitlement yet" path makes a $0, pre-credited entitlement for that month (`subscription_helper.cpp:289-314`), and the first bill is at its *end* (`:132-133`). The page promises a charge on the 1st (`subscription-signup.component.html:104`).
   - **This month costs the whole month, whatever the date (P13).** The endpoint sends the full calendar month (`endpoints/subscriptions.cpp:423-424`), so `CalculateProratedCharge` finds nothing to prorate (`subscription_helper.cpp:51-67`). The button reads **Subscribe & Pay $160** on the 28th too.
   - **The staff page already does more** (**Manage Products** ▸ **Subscriptions** ▸ **Create Subscription**). It works out the dates in the browser and sends them (`create-subscription.component.ts:271-309`):
     - this month, with **Prorate for remaining days** (on by default)
     - next month, with **Include this month free**: the rest of this month is free, and the first charge is on the 1st, not today
     - a later month, as on the member page
   - The billing run always charges the period that starts where the current one ends (`subscription_helper.cpp:597`), at `next_billing_us`. A membership can therefore wait for its start with an empty current period and nothing granted.
5. **Nothing checks for an existing membership.** There's no guard in the server or the page. `Subscriptions::GetActiveByPersonId` exists, but only its own test calls it. The Memberships page and tier cards don't know who is signed in (`membership-tier-cards.component.ts:13-21`).
6. **Changing a membership works on the server, but members can't reach it.**
   - `POST /api/subscriptions/<id>/change_product` exists (`endpoints/subscriptions.cpp:657-744`), but only the admin page calls it.
   - An upgrade charges the full price difference and **cancels the old subscription and revokes its entitlement before charging** (`subscription_helper.cpp:1051-1085` vs `:1122`). A decline leaves neither.
   - A downgrade takes effect at period end and transfers no seats.
7. **Signing up for a membership sends two emails:** the payment confirmation (`payment_helper.cpp:285`) and "Welcome to …" (`subscription_helper.cpp:337`).
8. **Sharing is two mechanisms.**
   - A **gift permission** is the recipient's consent to the payer (`gift_permissions`, pending/accepted/denied).
   - A **seat assignment** uses a seat of an entitlement (`entitlement_assignments`).
   - A seat can only go to someone who has already accepted a gift permission (`entitlement_helper.cpp:254-259`).
   - The two have separate pages: **Purchase Sharing** and the seat card.
   - Invitations to emails without an account are stored and turned into requests at registration (`gift_permission_helper.cpp:332-358`). The match is a plain string compare (`gift_permission_invitations.cpp:39-44`), so different capitalisation loses the invitation.
9. **Both sharing emails have no link,** though the site address is already passed in (`branding.websiteUrl`, from `website_address_login`). The invitation's copy talks about "massages, spa visits". Assigning a seat sends no email at all.
10. **"Assign to myself" is a page bug.** The server gives the buyer a seat (`subscription_helper.cpp:316-326`). But the post-purchase card doesn't pass `[assignments]` to the seat component (`subscription-signup.component.html:50-54`), so it thinks the buyer has none.
    - The card's "sharing" link goes to `/my/account#sharing`, an anchor that doesn't exist.
    - The seat search filters only people who have already accepted, needs a pick from the dropdown, and says nothing when there's no match.
11. **Registration drops `returnUrl`.** Login honours it; the register link, register, check-email and verify pages don't carry it (`@honuware/ui` `login.component.html:41`, `register.component.ts:87-89`, `verify.component.ts:70`).
12. **The app scrolls an inner `div`, not the window** (`app.component.html:1` `h-screen` and `:14` `overflow-y-scroll`).
    - Angular's scroll restoration (`app.config.ts:62`) acts on the window, so every page keeps the previous page's scroll position. Back doesn't restore it, and Get Started (steps load after a spinner) lands at the bottom.
    - `h-screen` is `100vh`, which on Android Chrome is taller than the visible area, so the footer and the checkout bar sit under the browser's bottom bar.
13. **The browser sends one request at a time.** `ServerAccessProxy.serialize()` (`ServerAccess.ts:229-273`) queues every call, because "the C++ backend … rejects concurrent requests". The server runs one database connection per site (`main.cpp`'s `FixedTenantResolver`, `maxConnections` 1).
    - Start-up is three calls in a row (`/api/me`, `/api/site_info`, then `/api/remember` or `/api/get_user_info`), and the page renders only after all of them.
    - `/api/site_info` makes about 105 separate `config_secrets` reads, with no cache, and sends `Cache-Control: no-cache` (server_components `platform/endpoints/site_info.cpp`).
14. **The schedule pages do their N+1 on the server.**
    - `/api/calendar` (90 days) and `/api/me/upcoming_classes` (90 days) each derive every occurrence and, per occurrence, look up the instructors, facility, room, predecessor (about 6 queries) and advance-days again (`calendar_helper.cpp:329-346`, `attendance_template_helper.cpp:654-813`).
    - The class page derives 120 days of sessions for a recurring class whose list the page hides (`class_catalog_helper.cpp:25,180`).
15. **Sessions live in Postgres** (`sessions`, `device_tokens`), looked up on every request. Nothing about a login is held in memory, so a replica failing over loses none (T39). Every `/api/remember` uses up the device token and issues a new one, so two tabs racing can sign one out (11.3).
16. **No business overview exists.** The reports look back only (enrollment trend, open-seat heatmap: past 12 weeks of materialized sessions), or forward only over materialized rows (Who's Teaching What, which so misses recurring classes). Subscription Revenue sums all time and puts counts in money-named fields.
17. **There's no change history** for anything edited through Manage Data. `admin_table_friendly_names.description` exists and reaches the browser, but nothing shows it.
18. **Production deploys migrate; they don't reseed.** Seed changes reach only new installs, which is why the final release reinstalls (D8).
19. **Our Classes starts every signed-in person on My Schedule** (`our-classes.component.ts:113`). That view hides every class the viewer can't take, so someone with an account but no membership sees "Your current filters hide everything." The schedule's compact chip already shows a lock and "Requires a membership" on a members' class (`calendar-event.component.ts:46-49`).
20. **CloudFront caches nothing under `/api/*`** (`Managed-CachingDisabled`, Deploying to AWS), and that includes photos. A public scaled photo is sent as `public, no-cache` with an ETag (`get_scaled_photo.cpp:172-241`), so even a repeat view is a round trip to the server. A first view is a database read, since the scaled bytes are cached there.
21. **There's no general settings page.** Site Theme edits its own `site_*` values. `/api/admin/secrets` exists (`endpoints/admin_secrets.cpp`), but no page in the app or `@honuware/ui` calls it. Other values change only through `knottyyoga_test_helper --command=set_secret`. A setting a studio owner should change needs its own page (2.8).
22. **A monthly renewal drops every seat except the payer's (P14; found in v0.3 while checking OQ-27).**
    - Each month the billing run charges through `PayWithCard` (`subscription_helper.cpp:640-650`; the past-due retry is the same at `:847-856`). That makes a new entitlement and seats only the payer (`payment_helper.cpp:267-271`).
    - Nothing copies last month's seats across. `EntitlementHelper::TransferAssignments` does exactly that, but only a change of membership calls it (`subscription_helper.cpp:1136`).
    - So on the 1st, Bri's seat on a couple's membership is gone, and the seat card reads "1/2" again. A membership bought for a friend seats its payer again, too.
    - No test renews a shared membership. `GetCurrentEntitlementForSubscriptionAfterBilling` (`subscription_helper_test.cpp:599`) only checks that the entitlement is new.
23. **Cancelling one booking from a cart refunds the whole cart (A8, P15; found in v0.4).**
    - A cart checkout makes one purchase and one payment. Each booking keeps its own line, `purchase_item_id` (`cart_checkout_helper.cpp:327-352`).
    - Every cancel refunds a percentage of the **whole payment**: `RefundHelper::ProcessRefund` takes the payment's amount × the percent (`refund_helper.cpp:123-126`). The callers are:
      - a member's cancel (`booking_helper.cpp:819`, `:872`, `:930`, `:985`)
      - the studio cancelling a session (`session_cancellation_helper.cpp:142`, `:154`)
    - The purchase is then marked `refunded` while the other booking stays confirmed (`refund_helper.cpp:331-332`). So Ashley's $160 cancellation credited her for the whole cart.
    - Cancelling the second booking refunds nothing, because the newest payment row is now the negative refund (`:107-115`).
    - A refund by amount already exists for series occurrences, `ProcessPartialRefundCents` (`:137-202`). It is capped at what the purchase still has paid.
24. **No cancellation policy exists, so every cancellation refunds in full (P16; found in v0.4).**
    - `CalculateRefundPercent` returns 100% when a product has no policy (`refund_helper.cpp:56-58`). The seed creates no `cancellation_policies` rows, only their admin metadata.
    - For a service, My Bookings' warning says only "Cancellation policy applies. Refund will be calculated based on the cancellation policy." (`my-events.component.ts:235`).
    - No page shows a policy. Manage Products can attach one to a product (`product-detail.component.html:105`) but has no page for editing policies.
25. **The attendance controls disagree (A1–A3).**
    - The home page's class list and My Weekly Plan's **Upcoming** tab are one component (`upcoming-classes.component.html:83-93`). **Today's Classes** works the same way.
      - The status is a small check mark by the class name.
      - The big button beside it is the *action*: **I can't make it** on a class you're going to, **I'll be there** on one you're not. At a glance the button reads as the status.
    - Our Classes and the calendar use a check box with two states, **I'll be there** or **Tap to plan attendance** (`calendar-event.component.html:32-34`, `:100-102`).
      - A skipped class, with its note, shows as the second, the same as a class never planned.
      - The skip is already in the data those pages load (`attendance-map.ts:19-41`).
    - The calendar has the same **My Schedule** / **Full Schedule** toggle as Our Classes (`calendar-home.component.html:9-10`). It too filters by access (F19), so a member who plans two days a week still sees every class they can take.
26. **The class page doesn't say when the class runs (A9, A10).**
    - A recurring class's **When it runs** card says it "runs on a weekly schedule" and links to `/calendar` with no filter (`class-detail.component.html:268-285`).
      - The calendar opens on the eligible-only view, so a class the viewer can't take isn't there.
      - The class detail response has no weekly times.
    - Signed in, All Classes isn't in the menu. **My Classes** opens the weekly page, which links to All Classes through **Browse all classes** (`mockHeaderResponse.ts:64-79`, `our-classes.component.html:5-10`).

---

# Design decisions

- **D1 — The server enforces "once"; the page only helps.**
  - The server refuses: a second membership nobody confirmed, a paid order paid again, an unpaid membership left active. Each has its own error code that the page turns into a sentence.
  - The page avoids getting there: the order in the URL, history replaced on success, the button disabled while processing. A bug or a second tab in the page can't charge twice.
- **D2 — A second membership takes an explicit yes** (OQ-1).
  - People do pay for a friend's membership, so a person may pay for more than one. What the server refuses is a second one *by accident*: anyone who already pays for a current membership, or holds a seat on one, must send `confirm_additional_membership`. The page sends it only after the buyer ticks a warning.
  - A membership is a product of kind `subscription`. "Current" means active or past due, **or** cancelled but running until its period ends, **or** a scheduled change that starts next period. So Back, Reactivate and Change all hit the warning.
  - The warning names what you already have: "You already pay for **Gold** (for you) and **Silver** (for Bri). This adds another membership, charged separately every month. To change a membership instead, go to My Membership."
  - A second membership is usually for someone else. So if the buyer already holds a seat on a current membership, the new one doesn't seat them: its seat card starts with "Who is this membership for?" (4.6).
- **D3 — Every checkout carries its order in the URL, and success replaces history.**
  - After the first Pay click the URL gains the purchase id (`?purchase=123`, `replaceUrl`). Coming back to it shows that order: its receipt if paid, the same order if not.
  - Success navigates with `replaceUrl`, so Back lands on the page *before* checkout, never on the form. This is Thomas's "a transaction id assigned the first time".
- **D4 — Sharing is one action: invite a person to a seat.**
  - The gift permission stays as the consent record underneath. Accepting an invitation that names a seat grants the permission **and** takes the seat, in one step.
  - The member sees one **Sharing** page (people, their status, which seat each holds) and one "Add a person" field. Nobody needs to know there are two tables (T12).
- **D5 — Every link in an email works for someone who isn't signed in and may have no account.**
  - It goes to the page that does the job, and sign-in or registration returns there.
  - As a backstop, a signed-in person with a request waiting sees it as a banner on the home page and My Account. That covers losing the link.
- **D6 — Sessions stay server-side tokens in Postgres; no JWTs** (T39). They are already replica-safe (F15). A JWT would add a revocation problem: a stolen token lives until it expires, and sign-out, password reset and "end every session" (D13 of Finishing website) depend on server-side revocation.
- **D7 — Critical CSS stays inlined** (T42).
  - The inline `<style>` in the served page is Angular's *critical CSS*: the rules the first screen needs, put in the page so the first paint doesn't wait for a stylesheet. Moving it to a stylesheet would make first paint slower, not faster.
  - What *does* go is the Google Fonts CSS that the build also inlines, which Phase 9.4 replaces (OQ-22).
- **D8 — Content goes into the seed; production is reinstalled from it** (OQ-6).
  - The final release (Phase 15) reinstalls production from the seed, as Finishing website D11 did: `--install_schema --force`, then the `set_secret` block. The testers' accounts and history go with it, and they register again.
  - So content changes go **only** into the seed, each with a seed test through its reader: Getting Started, bios, descriptions, home rows, admin hints. No hand edits, and no migrations that only fix data or wording.
  - Schema changes still get an idempotent migration (the project's rule). Mason's local databases need them, and so do the two interim releases: sandbox.14 and .15 deploy with `--migrate`.
- **D9 — Framework fixes go in honuware; studio-specific screens stay in this repo.** The generic API, auth, registration, the CRUD editor and `site_info` are honuware. Memberships, sharing, scheduling, reports and the workshop wizard are knottyyoga.
- **D10 — Each fix is tested through the reader that production uses** ([[feedback_assert_through_the_reader]]):
  - "no unpaid membership" through the billing run's due-row reader and `GetCurrentMembership`
  - "seat taken on accept" through the entitlement's assignment reader
  - "writes refused" by reading the row back unchanged
  - "fewer queries" through a query counter (9.1)

---

# Phase 1 — Close the open data API *(found while planning; ships alone, first)*

F1: anyone can write to `products` and `classes` through the generic API, and a GET can delete as an admin. This is outside the testers' feedback, but it is the most urgent item in the plan, and the start of Thomas's red-team request (T41).

### 1.1 Inventory *(read-only, recorded here)*
- [x] Every caller of the generic API in `ui/` and `@honuware/ui`:
  - the writes `addItem`, `addItemFetchPrimaryKey`, `updateItem`, `deleteItem`
  - the reads `getTableRows`, `getRow`, `getFilteredTableRows`, `getDbSchema`

  For each: the table, and who reaches it (signed out, member, staff, `manage_products`, `manage_class_schedule`, admin).
- [x] Any **member** page that writes through the generic API gets a dedicated endpoint first (in 1.4), so 1.2 doesn't break it.
  - **Checked 11/16:** none do. The shop pages' `addItem` calls go to the cart service, not the generic API.
  - The generic writes come from about twenty Manage Products pages and two shared editors (`event-session-card`, `event-session-price-override-editor`). Each of their tables needs a grant to the permission that opens the page; the inventory lists any that are missing.
- [x] The same inventory for CommunityFinder's UI, which takes the same pin.

**Result (11/18):**
- **No signed-out or member page writes through the generic API,** in either app. Every write comes from a staff or admin page. All of CommunityFinder's are behind its admin guard.
- **One page 1.2 would have broken, now fixed.** Manage Products ▸ Class Schedules is opened by `manage_products`. It saves `classes`, `class_requirement_groups` and `class_requirement_group_literals`. Only `manage_class_schedule` had grants on those three. Their writes passed because the tables are on the public list, which 1.2 stops counting for writes.
  - `PopulateAdminTablePermissions` now grants all three to `manage_products`. That's a seed change only, with no migration: no seeded non-admin holds `manage_products`, so nobody's access changes on an existing database.
  - Test: `CreateDatabaseTest.ManageProductsCanEditAClassAndItsRequirements`.
- **Already broken for a non-admin before this phase, and not changed by it.** A non-admin holder of the opening permission is refused on the tables below today, because nothing grants them. Admins are unaffected, and today only admins use these pages. OQ-32 asks when to fix them.
  - `product_booking_windows`, which is nested-only and has no grant
  - `instructors`
  - `skill_levels`, for a `manage_products` holder without `manage_skills`
  - `provider_type_assignments`, `provider_availability`, `schedule_templates`
  - `home_sections`, `getting_started_steps`, `about_sections`, `announcements`, `image_carousels`, `image_carousel_photos`
  - the Staff ▸ Sessions card (`event_session_staffing`, `bookings`, `event_session_price_overrides`), for someone who holds only Instructor
- **Two side notes:**
  - The server doesn't expand `permission_implications` when checking a grant. Only the permission itself counts.
  - The `manage_products` grant on `permissions` lets its holder edit any permission row, including `admin_portal`. Admin-only would be safer. Carried to the red-team pass (12.2).
- **knottyyoga's UI doesn't use the library's `deleteItem`.** `app.config.ts:73` points the library's CRUD access at the app's own `ServerAccessNetwork`, so the app-side change in 1.5 is what knottyyoga runs. The `@honuware/ui` release matters for CommunityFinder, whose admin pages use the library's `CrudHttpAccess`.

### 1.2 Writes need a grant *(server_components: platform/endpoints)*
- [x] `add_item`, `add_item_fetch_primary_key`, `update_item`, `delete_item` call `RequireTableWriteAccess` instead of `IsTableAllowed`:
  - 401 signed out
  - 403 without a grant
  - admins, and the tables a person's permissions grant, as today
- [x] `delete_item` becomes **POST**, and the GET route goes, so the CSRF guard covers it.
- [x] `get_db_schema`: `display_templates` are filtered to the caller's allowed tables, as the column data already is.
- [x] Tests, all through `handle_full`, reading the row back afterwards to prove nothing changed:
  - signed out, each of the four writes on `products` → 401, and the row unchanged
  - a member with no grants → 403
  - `manage_products` → allowed on `products`, 403 on `classes`
  - admin → allowed
  - GET `delete_item` → not found
  - the existing CRUD tests pass unchanged

**As built (11/18):**
- **The order of the checks.** The missing-field checks come first (400), as before. Then `RequireTableWriteAccess` (401 or 403). Then `IsTableAllowed` still applies, so an admin can't write to a table that's on no list at all (400 "not an allowed table"). Reading a table never gives the right to change it.
- **The framework tests use honuware's own tables.** Each of the four write tests now has `SignedOutIsRefused` (401), `WithoutGrantIsRefused` (403) and `WithGrantIsAllowed`, and `add_item` and `delete_item` also have `GrantIsPerTable`. They run on `people` with a test permission that grants it, and every refusal reads the table back to show nothing changed. `products` and `manage_products` are app tables, so the app's half is `CreateDatabaseTest.ManageProductsCanEditAClassAndItsRequirements`, run against the real seed. One line of the list changed with 1.1: `manage_products` is now **allowed** on `classes`, because the Class Schedules page it opens saves classes.
- **GET `delete_item` answers 405**, Crow's "method not allowed", not 404. `DeleteItemTest.GetIsNotAllowed` checks that, and that the row is still there.
- **The existing CRUD tests did not pass unchanged.** Every one of them wrote signed out, which is exactly what 1.2 forbids. They now sign in as an admin, and their row comparisons leave out the caller's own `people` row. CommunityFinder's `crud_test.cpp` and `roles_permissions_test.cpp` needed the same changes: their delete uses POST, and the non-admin self-assignment now expects 403 instead of 400. A new CommunityFinder test, `AnonymousCannotChangeAPublicTable`, shows a signed-out delete and update on its public `categories` are refused and change nothing.
- **`display_templates`:** `DbSchemaTest.GetDbSchemaDisplayTemplatesOnlyForAllowedTables`, signed out with a template for `people` (allowed) and `roles` (not). `DatabaseRestHelperTest.DatabaseMetadataWithDisplayTemplates` now expects the same filtering.

### 1.3 No GET that writes *(server_components + knottyyoga)*
- [x] A census of every `CROW_ROUTE` registered for GET whose handler writes. Each becomes POST, with a test that the GET is gone. `delete_item` is the known one; the census says whether there are others.
- [x] Record the census here.

**Census (11/18):** 17 framework GET routes and 109 app GET routes (out of 245 live app routes). Every live app route names its method. Six framework routes had no `.methods()`, which Crow treats as GET. `delete_item` was one of them and is now POST. The other five are reads.
- **Writes something the user would call a change:**
  - `delete_item`: now POST. Test: `DeleteItemTest.GetIsNotAllowed` (405, row still there).
  - `/api/account_activation/<email>/<token>` marks the email verified and deletes the verification row. **It stays GET.** It's the link in the activation email, so it has to work when clicked. It reads no session, and only the secret token from the email works, so a cross-site link gains an attacker nothing. Anyone with the token can already call it directly.
- **Bookkeeping writes, left as GET:**
  - `/api/get_scaled_photo/…` stores a resized copy on a cache miss and touches its last-used time on a hit. Not a CSRF risk. A signed-out caller can, though, ask for any size up to the cap on public tables, and each new size stores another copy. Carried to 10.2.
  - `GET /api/me/notification_preferences` creates the default row on first read.
  - `/api/me/ical_feed.ics` updates the feed token's last-used time. It authenticates by the token in the URL, not the cookie.
- **Found on the way:**
  - When an activation token is wrong, the attempt counter and the admin alert are both written and then rolled back: the endpoint throws, and the transaction commits only on a normal return. So the attempt limit probably never builds up through this route. Carried to 12.2, with a test first.
  - `src/main.cpp.bak` carries ten old method-less routes (`/addclass`, `/removeclassbyid`, …). It's in no CMakeLists and isn't built. Deleting it is safe.

### 1.4 Private tables off the public list *(knottyyoga: database_helper + migration)*
- [x] `PopulateAllowedTables` stops listing these tables:
  - `attendance_templates`, `attendance_template_entries`, `attendance_template_exceptions`
  - `user_notification_preferences`
  - `ical_feed_tokens`

  Admins still reach them through the admin top-level and nested lists, and `manage_class_schedule` through its table grant. To verify against `PopulateAdminTablePermissions`.
- [x] Migration **`app/0013_private_tables_not_public`**: deletes those five `allowed_tables` rows. It is idempotent, and a second run changes nothing.
- [x] Tests, through `IsTableAllowed` (the reader every generic endpoint uses):
  - signed out, refused on all five
  - admin, allowed
  - `manage_class_schedule`, allowed on the template tables
  - the migration clears the rows on a database that has them, and running it twice is harmless
- [x] Any member write that 1.1 found moves to a dedicated endpoint here, with tests. *(1.1 found none.)*

**As built (11/18):**
- **Verified against `PopulateAdminTablePermissions`:** `manage_class_schedule` grants the three attendance-template tables. Nothing grants `user_notification_preferences` or `ical_feed_tokens`, so only admins reach those two now. No UI reads any of the five through the generic API (1.1), so no page changes.
- **The five names are in one place,** `Migration::kPrivateTablesRemovedFromPublicList` in `app_migrations.h`, which the migration and the tests share.
- **`PopulateAllowedTables` and `PopulateAdminTablePermissions` are now declared in `create_database.h`,** like `PopulateAdminMetadata`, so a test can seed them.
- **The tests ask the real endpoint** (`/api/get_table_rows`, which calls `IsTableAllowed`) over the real seed:
  - `CreateDatabaseTest.SignedOutVisitorsCannotReadMembersPrivateTables`: all five refused, and `classes` still readable as the control
  - `AdminsStillReadMembersPrivateTables`
  - `StudioManagersStillReadAttendanceTemplatesOnly`: the three templates allowed, and the other two refused
  - `AppMigrationsTest.PrivateTablesNotPublicTakesThemOffTheListAndIsIdempotent`, through `AllowedTables::IsTableAllowed`, with `products` surviving both runs

### 1.5 The browser side *(@honuware/ui: access; knottyyoga: ServerAccessNetwork)*
- [x] `deleteItem` sends POST in `crud-http-access.ts` and in any app-side copy. A spec pins the verb and path.
  - `@honuware/ui`: `crud-http-access.spec.ts` now says "deleteItem POSTs the delete_item path, never GET".
  - knottyyoga: `ServerAccessNetwork.ts`, pinned by the new `server-access-network-crud.spec.ts`. This is the copy knottyyoga's pages actually use (1.1).
- [x] `@honuware/ui` patch release; `npm install @honuware/ui@X.Y.Z --save-exact` in `ui/`. *(Mason, at ship time. knottyyoga works without it; CommunityFinder's admin delete needs it.)* ✅ 2026-11-19

### 1.6 Ship it
- [x] Gates: server_components (Windows + Linux); knottyyoga against the local checkout (Linux); Angular (Windows + Linux).
- [x] Mutation check: put `IsTableAllowed` back on each write, and GET back on delete. The new tests must catch every one.
- [x] **Mason** pushes server_components; CI; Claude bumps the pin in knottyyoga and CommunityFinder and reruns both pinned gates.
- [x] `@honuware/ui` release (Mason tags), install, Angular gates.
- [ ] Release as **`v1.0.0-sandbox.14`**: server and UI together. The new server refuses the old UI's GET delete, so they must ship as a pair.
- [ ] After deploy, Claude probes production signed out (`curl -m 10`, read-only and write attempts on a throwaway `products` row name). Every write must answer 401. Results recorded here.

*The last two wait for ship time. Mason is holding Phase 1 to ship with later phases (11/18).*

**Pin bump and library release (11/18):**
- **The pin.** honuware pushed as `838045f`. The commit message reads "Bucket CM3 — Event photos & video", but its diff against the old pin `f445a49` is exactly the 15 Phase 1 files. Both apps' `CMakeLists.txt` `GIT_TAG` now point at it.
- **The library release.** `@honuware/ui` **0.3.1** is published. Its first publish failed with npm's `E404` on the upload, which means an expired `NPM_TOKEN`. Mason renewed the token and reran the job.
- **Installed:** `npm install @honuware/ui@0.3.1 --save-exact` in knottyyoga `ui/` (from 0.3.0) and CommunityFinder `ui/` (from **0.1.2**).
- **CommunityFinder's UI went from 0.1.2 to 0.3.1 with no code changes.** 0.2 and 0.3 add the check-your-email, forgot-password and reset-password pages, but only behind *optional* `AuthRoutes` paths. CommunityFinder's `AUTH_ROUTES` sets none of them, so registration still goes to the login page and there is no **Forgot password?** link. Turning those pages on for CommunityFinder is separate work: routes, its paths, and its mail.
- **The knottyyoga Windows tree is back on the pinned honuware** (`FETCHCONTENT_SOURCE_DIR_HONUWARE` empty, `_deps\honuware-src` at `838045f`).

| Pinned gate | Windows | Linux |
|---|---|---|
| knottyyoga | 5475 | 5475; both programs built |
| CommunityFinder | 2523 | 2523; both programs built |
| knottyyoga `ui/` (0.3.1) | 4050 | 4050 |
| CommunityFinder `ui/` (0.3.1) | 487; `ng build` OK | 487 |

CommunityFinder's `ng build` prints a bundle-size *warning*: 918 kB initial against a 500 kB budget. It isn't an error, and I haven't checked whether it predates 0.3.1.

**Gate results (11/18, all against the local, unpushed honuware):**

| Suite | Windows | Linux |
|---|---|---|
| honuware (`server_components`) | 1949 | 1949 |
| knottyyoga | 5475 | 5475 |
| CommunityFinder | not run: its Windows tree is pinned | 2523; both programs built |
| knottyyoga `ui/` (Angular) | 4050 | 4050 |
| `@honuware/ui` | 514 | 514 |

- The knottyyoga Linux run also built the database helper and the server.
- **One compile fix along the way.** `create_database_test.cpp` used `DbSchema::kPermissionManageClassSchedule` without including `db_schema/permissions.h`, and failed on both platforms. The include is added.
- **One unrelated failure on Windows, cleared on rerun.** The first Windows honuware run failed four `TenantPhysicalIsolationTest` tests: "database `test_honuware_tenant_b_windows` is being accessed by other users". Nothing held that database when I checked afterwards, and a full rerun passed all 1949. Phase 1 doesn't touch those tests.

**Mutation results (11/18).** Each mutation undid one change and rebuilt, and at least one new test failed every time.
- honuware:
  - The write check turned off in `add_item` → `AddItemTest.AddItemSignedOutIsRefused`, `…WithoutGrantIsRefused` and `…GrantIsPerTable` fail.
  - The same in `add_item_fetch_primary_key` → `…SignedOutIsRefused` and `…WithoutGrantIsRefused`.
  - The same in `update_item` → `…SignedOutIsRefused` and `…WithoutGrantIsRefused`.
  - The same in `delete_item` → `DeleteItemTest.SignedOutIsRefused`, `WithoutGrantIsRefused` and `GrantIsPerTable`.
  - `delete_item` back on GET → `DeleteItemTest.GetIsNotAllowed`, and every POST delete test.
  - `display_templates` unfiltered → `DbSchemaTest.GetDbSchemaDisplayTemplatesOnlyForAllowedTables` and `DatabaseRestHelperTest.DatabaseMetadataWithDisplayTemplates`.
  - My script restored files with their old timestamps, so later mutations still built against earlier mutants. Each mutation's own tests were measured correctly, because sed always gives the mutated file a new timestamp. To clear the mutants, I touched the five files afterwards and reran the full gate: 1949 passed.
- knottyyoga:
  - The five private tables back on the public list → `CreateDatabaseTest.SignedOutVisitorsCannotReadMembersPrivateTables` and `StudioManagersStillReadAttendanceTemplatesOnly` fail.
  - Each of the three `manage_products` grants removed, one at a time → `ManageProductsCanEditAClassAndItsRequirements`.
  - The Studio Manager's grant on `attendance_templates` removed → `StudioManagersStillReadAttendanceTemplatesOnly`.
  - `app/0013` made a no-op → `AppMigrationsTest.PrivateTablesNotPublicTakesThemOffTheListAndIsIdempotent`.
  - After the restore, the same 13 tests pass, and the full gates above ran afterwards.

**What to commit, by repository:**
- `server_components`: the four write endpoints, `database_rest_helper.cpp`, and their tests (`add_item`, `add_item_fetch_primary_key`, `update_item`, `delete_item`, `db_schema` and `database_rest_helper` tests). *Committed and pushed, 11/18: `838045f`.*
- `honuware-web-components`: `crud-http-access.ts` and its spec. *Committed and tagged, 11/18: `v0.3.1`, published.*
- knottyyoga:
  - `app_migrations.h`, `app_migrations.cpp` and `app_migrations_test.cpp`
  - `create_database.h`, `create_database.cpp` and `create_database_test.cpp`
  - `ui/…/ServerAccessNetwork.ts` and the new `server-access-network-crud.spec.ts`
  - added with the pin bump (11/18): `server/knottyyoga_server/CMakeLists.txt` (the `GIT_TAG`), and `ui/package.json` with `ui/package-lock.json` (0.3.1)
- CommunityFinder: `crud_test.cpp` and `roles_permissions_test.cpp`.
  - added with the pin bump (11/18): `server/communityfinder_server/CMakeLists.txt` (the `GIT_TAG`), and `ui/package.json` with `ui/package-lock.json` (0.3.1)
  - That working tree also has other uncommitted work that isn't Phase 1: the "CM3 OQ10" photo-cap override, in `app_secret_values.*`, `create_app_tables.*`, `create_database.cpp`, `register_app_services_test.cpp` and `test/src/main.cpp`.
  - The 2523 above ran with it in place.

**Ship order when the time comes:**
1. Push `server_components`.
2. Bump the pin in both apps, then rerun both pinned gates.
3. Release `@honuware/ui`; CommunityFinder needs it.
4. Ship knottyyoga's server and UI in one release. An old UI's delete is refused by the new server.

#### Testing Phase 1 locally, before it ships
**Setting up**
1. **Server build.** Since the 11/18 pin bump, the pinned honuware (`838045f`) includes Phase 1. `out\build\x64-Debug` is back on that pin, so a normal **x64-Debug** build has everything. CommunityFinder's Windows tree is on the same pin.
   - If you go back to building a local `server_components` checkout (**x64-Debug (local honuware checkout)**), the local path stays in the CMake cache of that shared folder. To return to the pin, run `cmake --preset x64-Debug -DFETCHCONTENT_SOURCE_DIR_HONUWARE=` from `server\knottyyoga_server`, or pick **x64-Debug** in Visual Studio and use **Delete Cache and Reconfigure**. Switching the dropdown alone isn't enough.
2. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings already pass `--recreate_database`.
   - `--migrate` on your current database would apply `app/0013`, but it wouldn't add 1.1's new `manage_products` grants. They're seed-only (1.1), so Part C needs the recreated database.
3. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`. The site needs no `@honuware/ui` install: its pages use the app's own `ServerAccessNetwork`, which already sends the delete as POST.

**Part A: an admin's saves and deletes still work.** This also proves the server and UI pair up: with the old UI, every delete in this part fails.
1. Click **Sign In** at the top of the page. On **Log In**, enter Email `masonbendixen@gmail.com` and Password `pass`, then click **Sign in**.
2. Go to **Admin ▸ Manage Products** and open the **Class Schedules** card.
3. Click **Add class**. In the **Add class** dialog, enter Name `Phase 1 test class` and Default capacity `10`, choose Kind **Recurring**, and click **Save**.
   - Expect: `Phase 1 test class` is selected in **Class**, with no red banner. The details card under it shows `Phase 1 test class` as its heading, beside the photo.
4. Click **Edit class**. Change Name to `Phase 1 test class edited`, and click **Save**.
   - Expect: **Class** and the details card's heading both show the new name.
   - The details card had no name until 11/19. Mason noticed while running this walkthrough. The card was then laid out as he asked: see *Class Schedules: the class card* below Part C.
5. In the **Requirements** card, type `Members` in **New group label** and click **Add group**.
   - Expect: a `Members` group appears.
6. In that group's **Add a permission**, type `platinum` and pick **platinum_fitness — Knotty Yoga Platinum Fitness Membership.**
   - Expect: a `platinum_fitness` chip.
7. Click the chip's **✕**.
   - Expect: the chip is gone.
8. Click the group's **Delete group** icon.
   - Expect: the card says **Open to everyone — no requirements.**
9. Click **Delete class**.
   - Expect: `Deleted class "Phase 1 test class edited".`, and the class is gone from **Class**.
   - With the old UI, this fails with **Could not delete class. Remove its class instances first.**
10. Go to **Admin ▸ Manage Data**. In **Select Table**, choose **Roles**. Click **New Item**, enter Name `Products Only` and Description `Phase 1 test`, and click **Create**.
11. In **Select Table**, choose **Role Permissions**. Click **New Item**, pick Role **Products Only** and Permission **manage_products**, and click **Create**. Keep this row: Part C uses it.

**Part B: Manage Data's delete.**
1. Still in **Manage Data**, choose **Roles** again and click **New Item**. Enter Name `Throwaway` and Description `delete me`, and click **Create**.
2. On the `Throwaway` row, click the **Delete** icon. In **Confirm Delete**, click **Delete**.
   - Expect: the row is gone, and no **Failed to delete row**.

**Part C: someone with `manage_products` who isn't an admin (1.1's new grants).**
1. Go to **Admin ▸ Manage Products** and open the **Roles** card. Under **Find a person**, type `Kit` and click **Kit Williams**. In **Add a role**, choose **Products Only** and click **Add**.
2. Open the menu under your name and click **Sign Out**. Sign in as `kiteagle@gmail.com` with password `kit`.
3. Go to **Admin ▸ Manage Products ▸ Class Schedules**. Click **Add class**, enter Name `Kit's class`, choose Kind **Recurring**, and click **Save**.
   - Expect: `Kit's class` appears in **Class**. That's the new grant on `classes`. Without it, the banner reads **Could not create class (the name may already be in use)** and no class appears.
   - Also expected, and not Phase 1:
     - a red banner at the top, such as **Class saved, but updating its tags failed.** or **Failed to load class instances**
     - **Failed to load requirements** inside the **Requirements** card
   - The tags, instances, schedules, and the Requirements card's list need `manage_class_schedule`, which this role doesn't have (OQ-32). The Requirements card's read has wanted it since July (`admin_class_requirements_list.cpp:64`); Phase 1 didn't change it.
   - Don't add a requirement group as Kit. It saves, because 1.1 granted the table, but the card can't load it back, so it never appears.
4. Click **Delete class**.
   - Expect: `Deleted class "Kit's class".`

**Class Schedules: the class card** *(found while hand-testing, 11/19; ui only)*
- [x] The card had no name: it showed only in the **Class** picker. Then, with Description as one of five equal columns, a long description ran down a narrow strip.
- [x] As Mason asked:
  - the photo on the left, now 240 px instead of 160, fetched at three times that size so it stays sharp
  - on the right, the name as a heading in a larger font, on its own line
  - **Default capacity**, **Kind** and **Active** sharing the next line
  - **Description** underneath, across the rest of the card
  - a card too narrow for the photo beside the details (a phone) puts the photo on top. On the narrowest phones a label wraps ("Default / capacity") so the three facts stay on one line.
- [x] Tests:
  - `class-schedule-manage.component.spec.ts`: the order of the pieces, the photo URL, a rename, and a sweep of the card at 320–1200 px wide
  - `e2e/mobile-audit/layout/class-properties.spec.ts`: the same checks on the real page at every audit size, and at 1680 and 2560 px

**Not checkable by hand, so covered by the automated tests.** No page sends these requests, and the hand tests don't use curl:
- a signed-out visitor's or a member's add, update or delete (401 or 403)
- reading the five private tables signed out
- GET on `delete_item` (405)
- CommunityFinder's public tables

The tests are listed under 1.2 and 1.4.

---

# Phase 2 — Pay once *(Thomas: "the most critical issue")*

T7, T8, T22, T23 and A8, plus F3, F4, F7, F22 and F23.

### 2.1 A failed first charge leaves nothing behind *(business_logic/payment)*
- [x] `CreateSubscription` charges **before** it writes the subscription:
  1. Validate.
  2. Create the purchase.
  3. Charge.
  4. Only on success, insert the subscription and its charge record.

  On a decline, the pending purchase is cancelled. No subscription row, no entitlement and no next-billing date are left.
- [x] The admin no-card path keeps its behaviour. The complimentary path (**Include this month free**) is replaced by 2.3's **rest of this month free**.
  - *As built:* without a card, only **Start today** is allowed (OQ-37). A saved card must be one of this person's active cards, for every start choice: someone else's card, or a removed one, is refused with `CARD_NOT_USABLE` before anything is charged.
- [x] Tests, through the billing run's due-row reader and `GetActiveByPersonId`:
  - declined card → no subscription, nothing due for billing, the purchase cancelled
  - `RunBilling` afterwards charges nothing
  - retrying three times with a declined card leaves zero subscriptions, then one after a good card
  - the success path is unchanged: one subscription, one entitlement, the buyer seated

### 2.2 A second membership needs a yes *(table helpers + business_logic/payment + endpoints; OQ-1)*
- [x] `TableHelpers::Subscriptions::GetCurrentPaidByPerson(personId, nowUs)`: the D2 definition, in one query. Tests for each of its four cases, plus expired (not current).
- [x] `TableHelpers::EntitlementAssignments::GetCurrentMembershipSeatsForPerson(personId, nowUs)`: the seats a person holds on current memberships, with each payer's name. Tests.
- [x] `SubscriptionHelper::GetMembershipSummary(personId)`:
  - the memberships they pay for: the product, and who holds each seat
  - the memberships they hold a seat on: the product, and the payer
- [x] `CreateSubscription` refuses with **`ALREADY_HAS_A_MEMBERSHIP`** when the summary isn't empty and the request doesn't say `confirm_additional_membership: true`. With the flag, the membership is created.
- [x] **Seating the buyer.** Today the buyer always takes seat 1 (`subscription_helper.cpp:316-326`). That stays for a first membership. A buyer who already holds a seat on a current membership gets a new one with every seat empty.
- [x] **Seats carry over at renewal (P14, F22).**
  - The billing run and the past-due retry copy the current seats onto the new month's entitlement with `TransferAssignments`, which already exists.
  - `PayWithCard` gets a flag, set only by membership charges, that skips its automatic payer seat. A payer who had no seat last month then has none this month either.
  - A membership waiting for its 1st (2.3) has no seats to copy, so its first charge seats by the rule above.
  - Tests through the seat reader and `ClassAccessHelper::CheckAccess`:
    - a couple's membership with both seats renews with both, and the second person can still book on the 2nd
    - a membership bought for a friend renews with only the friend
    - a seat removed before the 1st stays removed
    - the past-due retry does the same
    - one-off purchases still seat their payer
- [x] `POST /api/subscriptions` and the admin create both take `confirm_additional_membership` and answer 409 `{code, summary}`. The admin Subscriptions page gets the same warning.
  - *As built:* the admin create now checks `manage_subscriptions` before it reads the body, so someone without it gets 403 whatever they send.
- [x] Tests:
  - a second subscribe without the flag → 409 with the summary, and still exactly one subscription
  - the same for each "current" case (cancelled-but-running, past due, a pending downgrade) and for a seat holder
  - with the flag → two subscriptions, the second with nobody seated
  - expired → allowed without the flag, and the buyer seated
- [x] Today a site has one database connection, so one person's two requests can't overlap (F13). 9.6 raises that, so this item adds a row lock on the person (`SELECT … FOR UPDATE`) inside `CreateSubscription`. Concurrency test: two simultaneous first subscribes make one subscription and one 409.
  - *As built:* the lock is in. Its test checks that the person's row is held `FOR UPDATE` during a signup. The true two-connection test waits for 9.6 (OQ-46).

### 2.3 Start today or on the 1st *(business_logic/payment + endpoints + ui; OQ-27)*
Fixes F4 and P13. The server works out the dates and the amount from a named **start choice**, so the page no longer sends dates. Examples are for a $160 membership bought on November 17.

| Choice | Who | Charged now | Access from | Next charge |
|---|---|---|---|---|
| **Start today** (`today`) | members and staff | the rest of this month, by the day: 14 of 30 days, **$74.67** | today | $160 on December 1 |
| **Start on December 1** (`next_month`) | members and staff | nothing | December 1 | $160 on December 1, by the billing run |
| **Start today, rest of November free** (`today_rest_free`) | staff only | December's full **$160** | today | $160 on January 1 |
| **Start on the 1st of a later month** (`later_month`, with the month) | staff only | nothing | that month's 1st | on that 1st |

- [x] **`SubscriptionStartPlanner`** (business_logic/payment): given a choice, a product and "now", it returns the period, the amount to charge now, the access start and the next billing date. It is the only place these are worked out. The checkout and the preview both call it, so they can't disagree.
  - "By the day" counts today, so the proration rule is the one `CalculateProratedCharge` and 3.1's upgrades already use. On the 1st, **Start today** costs the full month. On the last day it costs one day.
  - Unit tests for each choice on the 1st, the 17th and the last day, across a year end (December → January), and for February.
- [x] **`CreateSubscription` follows the plan** (on top of 2.1's charge-first order):
  - **Start today:** the prorated charge now, and the period runs to the 1st. This is what the staff page's prorate path already does; the server now does it for members too.
  - **Start on December 1 / a later month:** no purchase, no entitlement, no charge. The current period runs from now to the start, with nothing granted, and `next_billing_us` is the start. On the 1st, the billing run charges and grants the month like any renewal (F4's last point). The $0 entitlement path at `subscription_helper.cpp:289-314` no longer runs for a later start, which ends the free month. It stays only for the admin no-card path (2.1).
  - **Rest of this month free:** one charge of the full price now, with access and the period from today to the end of next month. `next_billing_us` is the 1st of the month after. The charge record and the receipt say "includes 14 free days of November".
  - A declined card on the 1st makes the membership past due, as a failed renewal does. Cancelling before the 1st costs nothing.
- [x] **Endpoints:**
  - `POST /api/subscriptions` takes `start: "today" | "next_month"`. Anything else gets 400, so a member can't send a staff-only choice.
  - The admin create takes all four choices (with `start_month` for the later one), behind `manage_subscriptions`.
  - The old date fields go from both (`start_year`/`start_month`/`charge_now`, and `period_start_us`/`period_end_us`/`charge_now`/`complimentary_period`). The page and the server ship together in sandbox.15.
  - **New `GET /api/subscriptions/start_options?product_id=`** answers signed out too. For each member choice it returns the amount today, the first full charge with its date, and the access start. It's a GET, so it needs no CSRF bootstrap. The signed-out subscribe page (5.2, OQ-14) shows these numbers.
- [x] **The welcome email (2.4) says what happened with the money:**
  - "You've been charged $74.67 for November 17–30. Your next charge is $160 on December 1."
  - "Nothing has been charged yet. Your membership starts on December 1, with a charge of $160."
  - "You've been charged $160 for December. The rest of November is on us."
- [x] **Pages:**
  - **Subscribe** (member): the **Start month** list becomes two choices, each with its numbers from `start_options`:
    - **Start today:** "$74.67 today for the rest of November, then $160 on the 1st of each month."
    - **Start on December 1:** "Nothing today. $160 on December 1, then on the 1st of each month."

    The button reads **Subscribe & pay $74.67** or **Subscribe**. Later months go from the member page, since you described two choices. Say if members should keep them.
  - **Create Subscription** (staff): the month list and its two checkboxes become the table's four choices. Each line says what's charged now and when the next charge is, and **a later month** opens the month list.
    - The unticked **Prorate for remaining days** (full price for a part month) goes. Say if staff use it.
- [x] **Tests** (server):
  - **Start today** on the 17th: 14/30 of the price charged, access from today, and the billing run on December 1 charges the full price
  - **Start on December 1:**
    - nothing is charged, and `GetCurrentMembership` is empty until the 1st
    - the billing run on the 1st charges and grants December; a decline makes it past due
    - cancelling before the 1st means nothing is ever charged
  - **Rest of November free:** the full price is charged now, and access runs to December 31. The billing run on December 1 charges nothing; on January 1 it charges.
  - a member sending `today_rest_free` or `later_month` → 400; staff sending either → created
  - `start_options` signed out answers the same amounts that checkout then charges
  - `GetCurrentPaidByPerson` counts a membership waiting to start, so Back hits the 2.2 warning
  - the three email texts, against the mail double
- [x] **Specs:**
  - each page's choices and their text
  - what each choice sends
  - the button's amount
  - the staff page's month list appearing only for a later month

### 2.4 One email per signup *(business_logic/payment)*
- [x] A subscription's first charge sends one email: "Welcome to Gold", with the receipt (amount, card, period) folded in. `PayWithCard` gets a `suppressConfirmationEmail` flag that only `CreateSubscription` sets.
- [x] Tests against the mail double: exactly one email per signup, containing the amount and the period. One-off purchases still send their confirmation.

### 2.5 The same order twice in a row asks first *(services + table helpers + business_logic/payment + endpoints)*
- [x] **The window is a setting** (OQ-4):
  - `duplicate_purchase_window_minutes` in `config_secrets`. The default is **10**, and `0` turns the check off.
  - `StudioSettings` (business_logic) reads it, using the default when the row is missing, and validates writes: whole minutes, 0–1440.
  - Tests: the default, a stored value, a bad value refused.
- [x] `TableHelpers::Purchases::FindRecentPaidMatch(payerId, items, sinceUs)`: a paid purchase by the same payer, with the same products and quantities, since the window began.
  - *As built:* it compares variants too, and takes the new order's id instead of its items. It also compares the booked times: each booking's session and person. A massage at another time is another order and goes straight through (OQ-39).
- [x] `purchase_pay_card` and `cart_checkout` refuse with 409 **`RECENT_DUPLICATE`** (name, paid at) unless `confirm_duplicate: true`.
  - *As built:* only `purchase_pay_card` checks. The cart, checkout and the three booking pages all pay through it (OQ-38). The check-in desk and the provider's upgrade charge send `confirm_duplicate: true` (OQ-40).
- [x] Tests:
  - a second identical order inside the window → 409, and Square isn't called
  - with the flag → charged
  - a different item, or outside the window → charged without asking
  - the same massage or class at another time → charged without asking; the same time again → asks (`PurchasesTest.FindRecentPaidMatchTellsMassageTimesApart` and `…TellsClassDatesApart`, added 11/20)
  - the window set to 0 → never asks

### 2.6 The checkout pages follow the order *(ui: pages/shop)*
- [x] **Checkout** (`checkout`):
  - after `createPurchase`, the URL gains `?purchase=<id>` (`replaceUrl`)
  - opening with that parameter loads the purchase: paid → the receipt view with no **Pay** button; pending → the same order
  - success → `replaceUrl` to the receipt view
- [x] **Subscribe** (`subscription-signup`):
  - someone who already pays for or holds a membership sees the D2 warning above the card form:
    - **Subscribe** stays disabled until they tick **I want an additional membership**
    - **Change my membership instead** goes to **My Membership**
    - a 409 `ALREADY_HAS_A_MEMBERSHIP` (bought in another tab) shows the same warning
  - the start choice, with its amounts, is 2.3's
  - the idempotency key is made once per visit and kept with the order, so a retry reuses it
  - success → `replaceUrl`
- [x] **Cart**: the same as checkout.
  - *As built:* once the cart's order exists, the page shows that fixed order instead of the editable cart, without the coupons and "book for someone else". Both pages got a receipt view (Order #, lines, amount paid, a refunded note).
- [x] `RECENT_DUPLICATE` opens a dialog: "You bought **Drop-in Class** at 3:42 PM. Buy it again?" with **Buy again** and **Cancel**.
  - *As built:* the event, service and series booking pages open it too. There, **Cancel** leaves the booking unpaid and says "Nothing was charged. Your earlier order is in My Purchases." On checkout and the cart, **Cancel** shows the earlier order's receipt. The new order stays **Pending**, since the server has no cancel route (OQ-47).
  - *As built:* a resend after a lost answer or a 5xx keeps its idempotency key. A 4xx refusal gets a new one: Square refuses a reused key with a different card.
- [x] **"Processing…" stays on one line** (T23):
  - `.inline-spinner` beats Material's `display:block`: a selector of two classes, in `_patterns.scss`, with a comment saying why
  - a layout spec checks the spinner and the word share a line, at 320 and 1280 px, on all four pages that use it
  - *As built:* six pages use it (checkout, cart, subscribe, and the event, service and series booking pages), and `processing-on-one-line.spec.ts` checks all six. With the old one-class selector, all six fail.
- [x] Specs:
  - each page's resume, receipt and redirect paths
  - the duplicate dialog
  - the membership warning: shown, the tick required, the flag sent
  - the key reused on retry
  - `replaceUrl` on success
- [x] A Playwright spec for Thomas's exact path: pay, Back, Pay again. It must not reach the server's pay call a second time.
  - `e2e/mobile-audit/layout/pay-once.spec.ts`, in mock mode: pay, Back, Pay asks first, and **Cancel** shows the first receipt (one order **Paid**, the other **Cancelled**). Back then Forward reopens the receipt with no **Pay**. Both pass against a hand-started :4300 server.

### 2.7 Memberships knows who's signed in *(ui: shop catalog, membership-tier-cards)*
- [x] Signed in with a membership, the page opens with a line naming it: "You're a **Gold** member · **Change membership**". A seat holder sees "You're on **Thomas's Gold Couple's** membership".
- [x] The tier cards take the membership summary (2.2):
  - the card you have reads **Your membership**, with **Manage**, which goes to My Membership
  - the others read **Switch to this** (Phase 3's change flow, or **My Membership** until Phase 3 lands)
  - every card keeps a smaller **Buy another membership** link, which opens the subscribe page with the D2 warning (2.6)
- [x] The catalog loads the summary when signed in. Specs: signed out, a member, a seat holder, and someone paying for two.
- [x] *Found while writing the walkthrough:* the header's **Memberships** opens `/shop`, not the subscriptions page that had the line. The line is now one shared component (`app-membership-line`), on both pages, and `/shop`'s tier cards take the summary too. Specs: `membership-line.component.spec.ts`, plus `/shop` signed out, as a member, after a failed read, and after signing out.
- [x] *Also found:* the subscribe page's warning printed the whole product name: "You already have a **Knotty Yoga Gold Membership** membership." It now says "a **Gold** membership", as the line does, and so does the staff page's warning. The specs had used short names in their data, which hid it; they now use the seed's names.

### 2.8 Studio Settings *(endpoint + ui)*
- [x] `GET` and `PUT /api/manage/studio_settings` (`manage_products`). The settings are the duplicate-purchase window (2.5) and, from Phase 8, the late sign-up window (8.2). Endpoint tests: 401, 403, a read, a write, and a bad value → 400.
- [x] **Studio Settings** under **Manage Products** (a tile in the **Website** group, 11.2; until 11.2 the tile sits beside **Site Theme**). Each setting is one field with a sentence saying what it does, for example: "**Ask before charging for the same order again within** [10] minutes. 0 turns this off." Specs.
- [x] The testers' duplicate memberships on the live site are left alone. They're Square sandbox charges, and the Phase 15 reinstall removes them (OQ-5). Nothing to build.
  - *As built:* the tile sorts alphabetically with the others, two tiles after **Site Theme** (Skills sits between them), until 11.2's Website group. The setting is stored in `config_secrets`; a missing row reads as 10, so no migration is needed.

### 2.9 Cancelling one item refunds only that item *(business_logic/payment + business_logic/scheduling; A8, P15)*
F23: one booking cancelled from a cart refunds the whole cart.
- [x] **`RefundHelper::RefundBookingShare(purchaseId, purchaseItemId, percent, reason, asCredit)`** refunds one booking's share of what was paid:
  - *As built:* it takes the booking's id and finds its purchase and line itself (`RefundBookingShare(bookingId, percent, reason, asCredit)`). `CalculateBookingShareCents(bookingId)` works out the share. Shares are cut from running totals, so they add up to the cent.
  - *As built:* no discount column is needed. A line's share is the purchase's `total_cents`, after every discount and coupon, in proportion to its `line_total_cents`.
  - *As built:* a cart paid partly by store credit refunds against its first payment only (OQ-44). A booking from before bookings named their line shares the whole purchase evenly (OQ-45).
  - **The share** is its line's `line_total_cents`, less the line's pro-rata part of any cart discount or coupon, divided by the bookings on that line. A guest pair (two bookings on one line, cancelled together) therefore refunds the line once. To verify: which purchase columns hold the discount.
  - **The amount** is the share × the policy's percent. It goes through `ProcessPartialRefundCents`, which is capped at what the purchase still has paid, so repeated cancels can never refund more than was charged.
  - The purchase reads `partially_refunded` until every line is refunded, then `refunded`.
  - To verify: a cart paid partly with store credit and partly by card. It should refund the store credit first, as credit, and then the card.
- [x] **Who calls it:**
  - the four member-cancel calls in `BookingHelper::CancelBooking` (`booking_helper.cpp:819`, `:872`, `:930`, `:985`)
  - both studio-cancel calls (`session_cancellation_helper.cpp:142`, `:154`)

  `ProcessRefund` (a percent of the whole purchase) stays only where the whole purchase is meant, as in the subscription refund (`subscription_helper.cpp:446`). Series occurrences keep their own per-occurrence path (`class_series_helper.cpp:742`).
- [x] The cancel result and its banner name the amount: "Booking cancelled. **$160** was added to your store credit."
  - *As built:* the banner names the amount and no longer shows the credit's voucher code. A card refund reads "… will be refunded to your card."
  - *Found while writing the walkthrough:* **My Purchases** and the purchase page printed the raw `partially_refunded`. They now read **Partially Refunded**. Reopening such an order on checkout or the cart shows its receipt, never a **Pay** button.
- [x] Tests, read back through the voucher balance reader and the purchase reader:
  - **Ashley's case:** a cart with a $160 and a $320 massage, paid together.
    - Cancel the $160 one: $160 of credit, the purchase `partially_refunded` with $320 still paid, and the other booking still confirmed.
    - Then cancel the $320 one: $320 more, and the purchase `refunded`.
  - the same by card: the test Square client sees one refund of $160, not $480
  - a cart with a coupon: each refund is its line's discounted share, and the two refunds add up to what was charged
  - the studio cancels one session of a cart: only that line is refunded
  - a guest pair: both seats cancelled, the line refunded once
  - a single-booking purchase refunds exactly as before
  - a 50% policy window on one line refunds half of that line only
- [x] The testers' existing over-credits are sandbox money. The Phase 15 reinstall removes them (D8). Nothing to build.

### 2.10 Ship it
- [x] Mutation check:
  - subscription inserted before the charge
  - the `ALREADY_HAS_A_MEMBERSHIP` guard removed, and the buyer seated on a second membership
  - **Start on December 1** granting the waiting days; **Start today** charging the full month; a member allowed `today_rest_free`
  - the renewal's seat copy removed
  - the booking cancel back on the whole-purchase refund
  - the duplicate window set to zero
  - the email flag ignored
  - `replaceUrl` dropped

  *As run (11/19, Windows; one mutant at a time, each restored before the next).* 13 mutants. All are caught, two of them only after new tests:

  | Mutant | Caught by |
  |---|---|
  | A declined first charge leaves a membership row behind | 2 tests (`CreateSubscriptionDeclinedCardLeavesNothingBehind`, `…RetryAfterDeclinesCreatesOneMembership`) |
  | The `ALREADY_HAS_A_MEMBERSHIP` guard removed | 6, including both endpoints' 409 tests |
  | A confirmed second membership seats the buyer | 1 (`…ConfirmedSecondMembershipLeavesTheBuyerUnseated`) |
  | **Start on December 1** grants the waiting days | 10, including the welcome email's wording |
  | **Start today** charges the full month | 6, including the admin endpoint |
  | A member's `today_rest_free` accepted | 1 (`PostRejectsAStaffOnlyStart`) |
  | The renewal's seat copy removed | 4, including the past-due retry |
  | The cart share skipped inside `RefundBookingShare` | 5 |
  | **The member's service cancel back on `ProcessRefund`** | **Survived at first.** No `BookingHelper` test cancelled one booking out of a cart. Added `CancelOneServiceBookingOfACartRefundsOnlyItsShare` (Ashley's $160 + $300, as credit). It catches it now. |
  | The member's event cancel back on `ProcessRefund` | Added `CancelOneEventBookingOfACartRefundsOnlyItsShareToTheCard`; it catches it |
  | The window's fallback set to 0 | **Would have survived.** Two tests compared the fallback against the constant itself. They now expect 10, and both catch it. |
  | A new site seeded with a window of 0 | 5, including `SameOrderAgainAsksFirstAndSquareIsNotCalled` |
  | The "no confirmation email" flag ignored | 3 |
  | `replaceUrl` dropped (Checkout, Cart, Subscribe) | 16 Karma tests across the three pages |
  | *Added 11/20:* the booked times dropped from the "same order" check | 3: the two new `PurchasesTest.FindRecentPaidMatchTells…Apart` tests, and `…IgnoresADifferentOrder` (the friend case). Before 11/20 only that third test would have caught it. |

  The two waitlisted-cancel calls (`RefundBookingShare` at 100%) have no cart test. A waitlisted booking in a cart is rare, and the share code they reach is the one tested above.
- [x] Gates on both platforms; hand-testing walkthrough (written when built, blank database, exact labels). It uses Square's sandbox decline card for 2.1, and Ashley's two-massage cart for 2.9.

  *As run (11/19), on the final tree after the mutation check:*

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++, on pin `838045f` | 5,591 passed | 5,591 passed (pinned volume; both shipped binaries built) |
  | Angular `ui/` (Karma) | 4,231 passed | 4,231 passed (CI's `node:22-bookworm` + chromium run) |
  | Playwright `layout/pay-once.spec.ts` | 2 passed (12 skip by viewport) | — |
  | Mobile audit, `/manage/studio-settings`, strict | 7 of 7 viewports | — |

  - The co-dev Linux gate (mounting the local `server_components`) shows 5,611. The extra 20 are honuware tests in that working tree and not in `838045f` (`SchemaCheck`, `ImageUploadLimit`, `CsrfGuard`). They aren't Phase 2's, and the app's own tests match.
  - The first full Karma run caught one miss: the new **Studio Settings** page wasn't in the mobile audit's route list (`e2e/mobile-audit/routes.ts`). It's added, and the strict audit of it passes at every size.
  - The walkthrough is *Testing Phase 2 locally*, below.
- [ ] Release as **`v1.0.0-sandbox.15`**, by `--migrate` (D8).

#### Release notes: `v1.0.0-sandbox.15`
**What changes for members**
- A declined card on a new membership leaves nothing behind: no membership, no access, no bill on the 1st (2.1).
- Someone who already has a membership is asked before buying another (2.2). The Memberships pages say which one you have (2.7).
- **Start today** charges only for the rest of the month, by the day. **Start on the 1st** charges nothing until then (2.3).
- One welcome email per signup, with the receipt in it (2.4).
- Paying for the same order again within 10 minutes asks "Buy it again?" first (2.5, 2.6). The same order means the same items and, for a booking, the same time: booking the next massage doesn't ask. Back, Forward or a reload on a finished checkout shows the receipt, never a second **Pay**.
- **Processing...** stays on one line inside the Pay button (T23).
- Cancelling one booking of a cart refunds only that booking's share, and the banner names the amount (2.9).
- Shared seats on a couple's or family membership carry over at each monthly renewal (P14).

**What changes for staff**
- **Manage Products ▸ Studio Settings** sets the duplicate-order window (2.8). It starts at 10 minutes. 0 turns it off.
- **Create Subscription** offers the four start choices instead of dates and two checkboxes (2.3). The unticked **Prorate for remaining days** is gone (OQ-34).

**Deploying**
- **Database:** `--migrate`. Phase 2 adds no table, column or migration. The new setting lives in `config_secrets`, and a missing row reads as 10.
- **Ship the server and the UI together.** The new server refuses the old subscribe page's date fields (400), and the new page needs `GET /api/subscriptions/start_options`, which the old server doesn't have.
- **Ship after, or with, `sandbox.14`** (Phase 1). Phase 2 was built and tested on top of it.
- **No new environment variables,** and no honuware change: the pin stays `838045f`.
- **Existing memberships:** nothing is rewritten. From the next 1st, renewals copy their seats forward. Memberships the testers bought twice stay as they are (2.8, OQ-5).

**After deploying**
- On production (Square sandbox), sign in as a test member with no membership and walk Parts A, B, C and E of *Testing Phase 2 locally*. Production uses the same Square sandbox, so the same test cards apply.
- Check **Studio Settings** reads 10.

#### Testing Phase 2 locally, before it ships
Every payment goes to Square's sandbox: a local Debug database is seeded with the sandbox keys, so no real money moves. Use two windows: an ordinary one for Kit, and a private one for Mason (Part D).

**Setting up**
1. **Server build.** A normal **x64-Debug** build. Phase 2 changes only knottyyoga, so the pinned honuware (`838045f`) is fine.
2. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings pass `--recreate_database`. Phase 2 changes no tables, but a blank database starts Kit with no membership, no saved card and no store credit.
3. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`.

**The amounts are for a test on November 19.** **Start today** charges by the day, today included, in the studio's months (Pacific since 3.6, v0.13). On the 19th that's 12 of November's 30 days of the $200.00 Gold price, so **$80.00**, morning or evening.

**Part A: a declined card leaves nothing behind (2.1, 2.3, 2.4)**
1. Click **Sign In**, and sign in as `kiteagle@gmail.com` with password `kit`.
2. Click **Memberships** in the header.
   - Expect: the membership cards, each with **Subscribe**, and no "You're a … member" line above them.
3. On **Knotty Yoga Gold Membership**, click **Subscribe**.
   - Expect, under **When to Start**, two choices, and no **Start month** list:
     - **Start today**: "$80.00 today for the rest of November, then $200.00 on the 1st of each month."
     - **Start on December 1**: "Nothing today. $200.00 on December 1, then on the 1st of each month."
4. Under **Payment Method**, **Card** shows **Add new card...**. Enter Square's decline card `4000 0000 0000 0002`, any future expiry date, any CVV and any ZIP. Type `Decline` in **Card nickname (optional)** and click **Save Card**.
   - The sandbox may refuse to save this card. If it does, write down its message here and go on to step 7. The page charges only saved cards, so 2.1 then rests on its server tests.
5. Leave **Start today** chosen and click **Subscribe & pay $80.00**.
   - Expect: while it works, the button shows its spinner and **Processing...** on one line (T23).
   - Then a red message that the card was declined, with the form still there.
6. Click **Subscribe & pay $80.00** twice more, as the testers did.
   - Expect: the same message each time.
   - Open the menu under your name and click **My Subscriptions**. Expect: no subscription.
   - Click **Memberships**. Expect: still no "You're a … member" line.
7. Open the Gold **Subscribe** page again. In **Card**, choose **Add new card...**, enter `4111 1111 1111 1111`, type `Good` as the nickname, and click **Save Card**. Click **Subscribe & pay $80.00**.
   - Expect: **Subscription Created!**
   - If mail is set up locally, expect exactly one email to Kit, **Welcome to Knotty Yoga Gold Membership!** It says "You've been charged $80.00 for November 19–30. Your next charge is $200.00 on December 1." There's no separate payment receipt (2.4).
8. Press the browser's **Back**, then **Forward**.
   - Expect: **Subscription Created!** again, not a fresh form.

**Part B: a second membership needs a yes (2.2, 2.6, 2.7).** Still Kit.
1. Click **Memberships**.
   - Expect, above the cards: "You're a **Gold** member", with **Change membership**.
   - **Knotty Yoga Gold Membership** reads **Your membership**, with **Manage**.
   - The other cards read **Switch to this**.
   - Every card has a smaller **Buy another membership**.
2. On **Knotty Yoga Silver Membership**, click **Buy another membership**.
   - Expect, above **Payment Method**: "You already have a **Gold** membership. Subscribing adds another membership, billed separately."
   - **Subscribe & pay** is greyed out.
3. Tick **I want an additional membership**.
   - Expect: the button turns on. Don't click it.
4. Click **Change my membership instead**.
   - Expect: **My Subscriptions**, listing Kit's Gold.

**Part C: booking the next massage doesn't ask (2.5).** Still Kit.

*Corrected 11/20.* This part used to expect an **Already bought** dialog for a second massage at another time. That was wrong: the check compares booked times, so a new time is a new order (OQ-39). Mason saw no dialog, which is right.

The dialog is for the same order again: same items, same quantities, and the same booked times for the same people. On the booking pages that can't happen, because the time Kit just booked is taken. It matters on **Checkout** and **Shopping Cart**, for one-off products, and the seed has none. So it's in the automated list at the end.
1. Click **Services**. On **Our Services**, under **Massage**, click **Book Now**.
2. Click a day that has times, click an hour to open it, and click **60-Minute Massage $160.00** beside one of its times.
3. Under **Payment Details**, choose **Card on File** and pick `Good`. Click **Book and Pay $160.00**.
   - Expect: **Booking Confirmed!**
4. Press the browser's **Back** to return to **Our Services**. Click **Book Now** under **Massage**, and pick another time with **60-Minute Massage $160.00**, such as the hour before step 3's. Pay with `Good` again: click **Book and Pay $160.00**.
   - Expect: no dialog, straight to **Booking Confirmed!**
5. Open the menu under your name and click **My Bookings**.
   - Expect: both massages under **Upcoming Bookings**, each **Confirmed**.

**Part D: Studio Settings (2.8).** Mason, in a private window.
1. Sign in as `masonbendixen@gmail.com` with password `pass`.
2. Go to **Admin ▸ Manage Products** and open the **Studio Settings** card.
   - Expect: **Duplicate orders**, and "Ask before charging for the same order again within **10** minutes." with "0 turns this off." under it.
3. Type `1441` and click **Save**.
   - Expect: "The duplicate-order window must be a whole number of minutes, from 0 to 1440". Nothing is saved.
4. Type `0` and click **Save**.
   - Expect: "Saved. The shop is using this now."
5. Reload the page.
   - Expect: the field still reads `0`.
6. Set it back to `10` and click **Save**.
   - What 0 does at the till (never asks) is in the automated list: no seeded product reaches the question (Part C).

**Part E: cancelling one massage refunds only that one (2.9, Ashley's cart).** Kit.
1. Click **Services**, then **Book Now** under **Massage**. Pick a time and click **60-Minute Massage $160.00**. Under **Booking Summary**, click **Add to Cart**.
   - Expect: **Shopping Cart**, with the 60-minute massage.
2. Click **Services**, then **Book Now** under **Massage** again. Pick another time, click **120-Minute Massage $300.00**, and click **Add to Cart**.
   - Expect: both massages in **Shopping Cart**.
3. Under **Payment Details**, choose **Credit Card**, enter `4111 1111 1111 1111`, and click **Pay $460.00**.
   - Expect: no dialog, since this order isn't the same as Part C's.
   - Expect: **Payment Complete!** with both lines, and **Purchase Details**.
4. Press the browser's **Back**, then **Forward**.
   - Expect: **Payment Complete!** again, with no **Pay** button (2.6).
5. Open the menu under your name and click **My Bookings**. Under **Upcoming Bookings**, find step 1's 60-minute massage and click **Cancel Booking**. Tick **Refund as store credit instead of card refund**, and click **Yes, Cancel**.
   - Expect: "Booking cancelled. **$160.00** was added to your store credit."
   - The 120-minute massage still reads **Confirmed**.
   - Before 2.9, this cancel credited the whole $460.00 (F23).
6. Menu ▸ **Profile** ▸ **Vouchers & Credits**.
   - Expect: one active credit of **$160.00**.
7. Menu ▸ **My Purchases**.
   - Expect: the cart's order reads **Partially Refunded**.
   - Opened: **Total** $460.00 and **Paid** $300.00.
8. Back on **My Bookings**, cancel the 120-minute massage, this time without ticking the box.
   - Expect: "Booking cancelled. **$300.00** will be refunded to your card."
   - **My Purchases**: the order reads **Refunded**.
   - **Vouchers & Credits**: still only the $160.00.

**Not checkable by hand, so covered by the automated tests:**
- the billing run on the 1st: a December 1 start charged and granted, and seats carried over at renewal
- a member sending a staff-only start choice (400)
- two first signups at the same moment (the row lock, OQ-46)
- coupon-discounted shares, guest pairs, a 50% policy window, and the studio cancelling one session of a cart
- the pay-twice path on Checkout, which no seeded product reaches. The Playwright spec `e2e/mobile-audit/layout/pay-once.spec.ts` runs Thomas's exact pay, Back, Pay in mock mode.
- the **Already bought** dialog (2.5, 2.6): the same order again within the window asks first and Square isn't called; **Buy again** charges; **Cancel** charges nothing; a window of 0 never asks. Server: `PurchasePayCardTest.SameOrderAgain…` and `…DuplicateWindowZeroNeverAsks`. Pages: the checkout, cart and three booking-page specs.

---

# Phase 3 — My Membership: see it, change it

T5, T6, T8, T13, T24 and A4, plus F6.

### 3.1 Changing a membership charges first *(business_logic/payment)*
- [x] **Upgrade order:**
  1. Create the purchase.
  2. Charge.
  3. Only on success: cancel the old subscription, revoke its entitlement, create the new one, and move the seats.

  A decline changes nothing.
  - *As built:* the purchase is the new tier less a discount, so its total is the prorated difference. A decline cancels that purchase and returns `Upgrade charge failed: <Square's reason>`. The old membership, its entitlement, its seats and any scheduled change are untouched (`ChangeProductDeclinedUpgradeLeavesEverythingIntact`).
  - The change email carries the receipt, so the upgrade sends one email, not two (as 2.4).
- [x] **What an upgrade costs:** the price difference, prorated over the days left in the period (OQ-2, decided).
  - *As built:* a new `PlanUpgradeCharge` in `subscription_start_planner`, not `CalculateProratedCharge`. It counts the days the way **Start today** does: today included, in the studio's months since 3.6 (UTC months before). So a member who started mid-month and upgrades pays for the same days twice over at the two prices, never more. That fixes OQ-41's first bug: the old code credited the old tier's full price.
  - The whole month on the 1st, 16 days on the 15th of a 30-day month, one day on the last day, and February's 28 (`SubscriptionStartPlannerTest.Upgrade…`).
- [x] **Downgrades** stay at period end. The new subscription's first entitlement carries the seat holders over.
  - **Fewer seats** (OQ-3, decided): the change must name who comes off (`remove_person_ids`), exactly enough to fit. Without that, the server refuses with **`CHOOSE_WHO_TO_REMOVE`** and lists the seat holders. The payer may name themselves.
  - The people named keep their seat until the period ends. Each gets an email when the change is made, giving the date, and the payer gets a confirmation that names them.
  - *As built:* a change at period end is a waiting replacement membership. It grants nothing and names the one it replaces (`subscriptions.replaces_subscription_id`). The old membership reads `cancelled`, effective at period end, with reason "Switching to \<tier>". The billing run charges the replacement on the 1st like any renewal and carries the seats over. That fixes OQ-41's third bug: the first month after a downgrade was skipped.
  - The people coming off are marked on their seat (`entitlement_assignments.leaves_us`). The carry-over leaves them behind.
  - Migration **`app/0014_membership_changes`** adds both columns. It is idempotent.
  - Duplicate names, a name that holds no seat, or the wrong number all get `CHOOSE_WHO_TO_REMOVE` (409, with the preview attached so the page can ask again).
  - The payer's own confirmation says who comes off. The people named who aren't the payer get **"Your seat on \<tier> ends \<date>"**.
- [x] Changing to the same product is refused. Changing while a change is already scheduled replaces the scheduled one.
  - *As built:* **the current tier while a switch waits is not refused: it calls the switch off** (`keep_current`) and makes the membership active again, clearing the leaving marks. Otherwise the same tier is `SAME_PRODUCT`.
  - The replaced or called-off change is cancelled with its reason ("Replaced by an upgrade to …", "Replaced by a change to …", "Change called off: keeping …"). Cancelling the membership calls off a waiting change too.
  - The waiting membership itself can't be changed (`SCHEDULED_CHANGE`): change the one it replaces.
  - A membership that hasn't started yet (a **Start on December 1**) simply changes tier, with no charge (`not_started`).
- [x] `PreviewChange(subscriptionId, newProductId)` writes nothing. It returns:
  - immediate or at period end
  - the charge today
  - the date it takes effect
  - when the new tier has fewer seats: the seat holders, and how many must come off
  - *As built:* also the kind (`upgrade`, `switch`, `not_started`, `keep_current`), the days charged, the next charge and its amount, both tiers' names and prices, and the scheduled change it would replace. `ChangeProduct` runs the same preview first, so the two can't disagree.
  - A membership with no card on file can't change (`NO_CARD_ON_FILE`).
- [x] Tests:
  - a declined upgrade leaves the old subscription active, with its entitlement and seats
  - the prorated amount on the 1st, the 15th and the last day
  - a downgrade carries seats over, through the billing run and the assignment reader
  - 3 seats to 2: refused with no one named, or with the wrong number. With one person named, they keep the seat until the period ends and lose it after, read through the billing run and the assignment reader.
  - the preview equals what the change then does

  *As built:* all five, in `SubscriptionHelperTest.ChangeProduct…`, plus:
  - replacing a scheduled change, and calling one off
  - cancelling a membership that has a change waiting
  - a not-started membership changing in place
  - the waiting half refused
  - a switch whose first charge is declined (OQ-50)
  - the summary folding a waiting change into the old membership (`SubscriptionsTest.GetCurrentPaidByPersonFoldsAScheduledChangeIntoTheOldOne`), which fixes OQ-41's fourth bug
  - the migration
  - both emails

  OQ-41's second bug, a failed upgrade shortening access, is gone with the new order: nothing changes until the charge succeeds.

### 3.2 Endpoints *(endpoints/subscriptions)*
- [x] `GET /api/subscriptions/<id>/change_preview?product_id=` returns the preview. Only the subscriber may call it: 404 for anyone else's subscription.
- [x] `POST …/change_product` gets the same ownership test (to confirm), takes `remove_person_ids`, and returns the codes from 3.1.
  - *As built:* the response carries `change` (the preview it acted on) and, for an upgrade, `payment`. `CHOOSE_WHO_TO_REMOVE` is a 409 with the fresh preview.
  - The admin change (`/api/admin/subscriptions/<id>/change_product`) runs the same code. Its old `immediate` flag is gone: the price decides, as for members.
- [x] Endpoint tests: 401, 404 for another person's subscription, the preview shape, and a decline.
  - *As built:* also a preview with no `product_id` (400), a switch, the fewer-seats 409, and the same tier. The admin endpoint's tests cover an upgrade and a cheaper tier waiting for the period end.

### 3.3 "My Membership" *(ui: pages/account/subscriptions, header menu, shared pipe)*
- [x] **My Subscriptions** becomes **My Membership** everywhere: the user menu item, the My Account tile, and the page title. The URL stays.
  - *As built:* also the subscribe page's **View My Membership** and the detail page's **Back to My Membership**. The tile's subtitle is "See your membership and change it".
- [x] **With a membership:**
  - the tier and a status badge (**Active**, **Past due**, **Ends Dec 31**)
  - this period's dates and the next charge
  - the seats, with who holds each one (Phase 4 adds **Add a person**)
  - the card on file
  - **Change membership**, which opens the tier cards with each one's preview: "**Upgrade** — $42.67 today, then $X a month", or "**Switch** on Jan 1". Choosing one opens a confirm.
  - a downgrade to fewer seats asks first: "Gold Couple's has 2 seats. Choose who comes off on Jan 1:", with a check box per seat holder. **Confirm** is enabled once enough are ticked.
  - *As built:*
    - Dates carry the year ("Jan 1, 2027") and prices show cents (OQ-43).
    - A membership with a switch waiting reads **Active**, with "Changing to **\<tier> from \<date>**." The next charge names the new tier. A seat coming off reads "until \<its last day>".
    - The tier cards are the subscription products on sale, each with its monthly price and the server's preview. One the server refuses shows the reason instead of **Choose**, for example no card on file.
    - While a switch waits, the current tier is offered as **Keep \<tier> — calls off the switch to \<tier>**, and the waiting tier isn't offered.
    - The confirm says it all in words before anything happens, for example "We'll charge $51.33 to VISA ••••1111 today for the 11 days left in this month…". **Back** returns to the tiers, and **Never mind** closes them.
    - Once enough people are ticked, the other boxes grey out. If the seats changed in the meantime (the 409), it asks again with the server's list: "Who holds a seat has changed. Choose again."
    - A refusal or a decline keeps the confirm open, adding "Nothing has changed." to the server's reason, and a retry is a new request. If the answer was lost, it says to reload and check, and a retry replays the same request.
    - **Details** opens the old detail page (billing history, **Change Payment Method**, **Seat Assignments**, cancel).
    - **Switch to this** on the Memberships pages opens My Membership straight at that tier's confirm (`?change=<id>`).
    - The admin subscription page's change now shows the server's reason when it's refused.
- [x] **More than one membership:** each one you pay for is its own card. Then **Shared with you** lists the memberships you hold a seat on, with the payer's name.
  - *As built:* "Shared by Kit Williams". Below them, **Past memberships** keeps ended ones reachable, each opening its detail page and showing why it ended ("Upgraded to …"). Called-off changes aren't listed; they never ran. **Shared with you** lists memberships only (OQ-52).
- [x] **Without a membership:** the tier cards themselves, with no "Browse Memberships" click (T6), plus "Not sure yet? Try an intro workshop" (5.1).
  - *As built:* "You don't have a membership yet. Choose one to start:", then the Memberships page's own tier cards with **Subscribe**. The intro-workshop link opens **Upcoming Events** until 5.1 adds its filter (OQ-51).
- [x] Permission names display as words: a shared `permissionDisplayName` turns `gold_member` into **Gold member**, reusing `role.types.ts`'s rule. Used on My Membership, its detail page and User Information (T24).
  - *As built:* the `permissionDisplayName` pipe, `shared/pipes/permission-display-name.pipe.ts`.
- [x] Specs: both states, the preview text, confirm and decline, the menu label, and the display names.
  - *As built:* `my-subscriptions.component.spec.ts` (rewritten for the new page) and `my-membership.spec.ts` for every sentence the page builds. The pipe, the menu, the My Account tile, the tier cards' **Switch to this** link and both detail pages have specs, as do the mock's preview and change (`ServerAccess.mock.spec.ts`, with the same refusals as the server).

### 3.4 Verify *(added in v0.8)*
- [x] Gates on both platforms.

  *As run (11/20), on the final tree:*

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++, on pin `838045f` | 5,634 passed | 5,634 passed |
  | Angular `ui/` (Karma) | 4,290 passed | 4,290 passed (CI's `node:22-bookworm` + chromium run) |
  | `ng build` (production) and `eslint` on the changed areas | clean | — |
  | Mobile audit, `/my/subscriptions` and `/my/subscriptions/1`, strict | 14 of 14 (7 sizes each) | — |
  | Playwright `layout/pagination.spec.ts`, My Membership (10 a page; **Shared with you** 5 a page) | 2 passed (390 and 1280 px; the other sizes skip) | — |
  | Playwright `layout/sticky-action-bar.spec.ts` and `layout/pay-once.spec.ts` (the subscribe page) | 38 passed (53 skip by viewport) | — |

  - The first Windows Karma run failed one new spec, which read the seat list's text and got the person icon's ligature ("personMason Bendixen"). The spec now reads the names. The page was right.
  - No mutation check was run: Phase 3's plan didn't ask for one. The decline, the proration, the carry-over and the choose-who rules each have tests that assert the exact outcome, but none has been proved to fail with the rule broken. Say if you want 2.10's treatment before it ships.
  - v0.9 reran the C++ gate with 3.5 in the tree. Its numbers are under 3.5.
- [x] Hand-testing walkthrough: *Testing Phase 3 locally*, below.
- [ ] Release with Phase 4 or on its own, by `--migrate` (D8), together with 3.5. `0014_membership_changes` adds two nullable columns. Ship the server and the UI together: the new page needs `change_preview`, and the old admin page sends the `immediate` flag the server no longer reads.

#### Testing Phase 3 locally
Every charge goes to Square's sandbox, so no real money moves. Use two windows: an ordinary one for Kit, and a private one for Mason2 (Parts E and F).

**Setting up**
1. **Server build.** A normal **x64-Debug** build. Phase 3 changes only knottyyoga, so the pinned honuware is fine. Parts C and H also use **knottyyoga_test_helper.exe** from the same build. Close any open test helper and stop the server first: a program that's running can't be rebuilt (v0.10's fixes need both rebuilt).
2. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings pass `--recreate_database`. That creates Phase 3's two new columns, and starts Kit with no membership, no saved card and no sharing.
3. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`.

**The amounts are for a test on November 20.** Like **Start today**, an upgrade charges by the day, today included, in the studio's months (Pacific since 3.6, v0.13): the price difference × the days left ÷ the days in the month. On the 20th that's 11 of November's 30 days, morning or evening. On another day, work it out the same way and expect it to the cent.

| On the…        | Silver, **Start today** | Silver to Gold Couple's | Silver to Gold | Gold Couple's to Gold Family |
| -------------- | ----------------------- | ----------------------- | -------------- | ---------------------------- |
| 20th (11 days) | $58.67                  | $51.33                  | $14.67         | $36.67                       |

The dates below are for November too. In December, read "Dec 1, 2026" as January 1, and so on.

**Part A: the new name, and the page with no membership (3.3, T6).** Kit.
1. Click **Sign In**, and sign in as `kiteagle@gmail.com` with password `kit`.
2. Open the menu under your name.
   - Expect: **My Membership**, where **My Subscriptions** was.
3. Click **Profile**.
   - Expect: a **My Membership** tile, "See your membership and change it".
4. Click it.
   - Expect: the page is titled **My Membership**, with "You don't have a membership yet. Choose one to start:".
   - Under that: the five membership cards (Silver, Silver Couple's, Gold, Gold Couple's, Gold Family), each with **Subscribe**. There's no **Browse Memberships** button.
   - Under the cards: "Not sure yet? **Try an intro workshop**".
5. Click **Try an intro workshop**.
   - Expect: **Upcoming Events**. It lists every event, not only intro workshops, until 5.1 (OQ-51).

**Part B: a membership, as the card shows it (3.3).** Still Kit.
1. Menu ▸ **My Membership**. On **Knotty Yoga Silver Membership**, click **Subscribe**.
2. Leave **Start today** chosen. Under **Payment Method**, **Card** shows **Add new card...**. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Type `Good` in **Card nickname (optional)** and click **Save Card**.
3. Click **Subscribe & pay $58.67**.
   - Expect: **Membership Created!**, with **View My Membership**. (It read **Subscription Created!** before 3.8.)
4. Click **View My Membership**.
   - Expect one card, **Knotty Yoga Silver Membership**, with a green **Active** badge and a **Silver member** badge. It says **Silver member**, not `silver_member` (T24).
   - **This period**: Nov 20, 2026 – Nov 30, 2026
   - **Next charge**: Dec 1, 2026 · $160.00
   - **Card on file**: VISA ••••1111
   - **Seats (1 of 1)**: Kit Williams
   - Buttons **Change membership** and **Details**.
5. Click **Details**, the outlined button beside the red **Change membership**.
   - Expect: the membership's page, with **Silver member** in words, and a back link that reads **Back to My Membership**. Click it.
   - Mason- It does not say Back to My Membership. There are buttons for the other membership icons, a red Never mind button, and a Back to account backlink
     - → What you describe is the **Change membership** panel: the other tiers' cards with **Choose**, and **Never mind**. **Back to account** is My Membership's own back link, so the page never changed. **Details** opens the membership's page with **Back to My Membership**. I checked it on your site (11/30), and `subscription-detail.component.spec.ts` checks it too. The step now says which button to click. If **Details** itself opened the panel, tell me: that would be a bug.
6. Menu ▸ **Profile** ▸ **User Information**.
   - Expect: **Memberships:** **Silver member** (T24).

**Part C: a declined upgrade changes nothing (3.1).** Still Kit.
1. Menu ▸ **Profile** ▸ **Saved Cards**. Click **Add Card**, enter Square's decline card `4000 0000 0000 0002` with any future date, CVV and ZIP, and click **Save Card**.
   - Expect: a red message giving Square's reason, and no new card. The sandbox won't save this card at all. Click **Cancel**.
   - Mason- It says "Failed to save card."
     - → Square refusing the card is expected. "Failed to save card." was the page hiding Square's reason, which it now shows (3.7). The next step adds a card that saves and then declines.
2. **Give Kit a card that declines.** Run **knottyyoga_test_helper.exe**. Press **:** for **Command mode**, type `add_declining_card --email=kiteagle@gmail.com` and press Enter.
   - Expect: "Added VISA ending 0002 (Decline) for Kit Williams. Square's sandbox declines every charge to it."
   - Type `quit` and press Enter.
3. Menu ▸ **My Membership** ▸ **Details** ▸ **Change Payment Method**. In **Payment method**, choose **VISA ••••0002 (Decline)** and click **Save**. Click **Back to My Membership**.
   - Expect: **Card on file** reads VISA ••••0002.
   - Mason- I couldn't create the decline card.
     - → Step 2 creates it now (3.7). Square's sandbox declines every charge to that card, so it saves like any other.
4. Click **Change membership**.
   - Expect: a **Change membership** panel inside the card, with the four other tiers, each with its monthly price. Silver itself isn't offered.
     - **Knotty Yoga Silver Couple's Membership**: "**Upgrade** — $29.33 today, then $240.00 a month"
     - **Knotty Yoga Gold Membership**: "**Upgrade** — $14.67 today, then $200.00 a month"
     - **Knotty Yoga Gold Couple's Membership**: "**Upgrade** — $51.33 today, then $300.00 a month"
     - **Knotty Yoga Gold Family Membership**: "**Upgrade** — $88.00 today, then $400.00 a month"
   - Each has **Choose**, and the panel ends with **Never mind**.
5. On Gold, click **Choose**.
   - Expect: **Upgrade to Knotty Yoga Gold Membership**, and "We'll charge $14.67 to VISA ••••0002 today for the 11 days left in this month, and you move to Knotty Yoga Gold Membership now. From Dec 1, 2026 it's $200.00 a month."
   - Buttons **Confirm** and **Back**. Nothing has been charged yet.
6. Click **Confirm**.
   - Expect: **Confirming...** with a spinner, then a red message under the text that starts "Upgrade charge failed:", gives Square's reason, and ends "Nothing has changed." The sandbox's reason for this card is "Authorization error: 'GENERIC_DECLINE'".
   - The confirm stays open.
7. Reload the page.
   - Expect: still **Knotty Yoga Silver Membership**, **Active**, **Silver member**, with Kit's seat and the same period and next charge. No **Past memberships**.
   - Mason- I can't test this flow with the declined card.
     - → Steps 2 and 3 give Kit the card, so this part runs now.
8. Put the good card back: **Details** ▸ **Change Payment Method**, choose **VISA ••••1111 (Good)**, click **Save**, and click **Back to My Membership**.

**Part D: an upgrade, from the Memberships page (3.1, 3.3).** Still Kit.
1. Click **Memberships** in the header.
   - Expect: "You're a **Silver** member". The Silver card reads **Your membership**, and the others **Switch to this**.
2. On **Knotty Yoga Gold Couple's Membership**, click **Switch to this**.
   - Expect: **My Membership**, with the panel already open at **Upgrade to Knotty Yoga Gold Couple's Membership**: "We'll charge $51.33 to VISA ••••1111 today for the 11 days left in this month, and you move to Knotty Yoga Gold Couple's Membership now. From Dec 1, 2026 it's $300.00 a month."
3. Click **Back**.
   - Expect: the four tiers again. Click **Never mind**: the panel closes and **Change membership** comes back.
4. Click **Change membership**, then **Choose** on Gold Couple's, then **Confirm**.
   - Expect, in green at the top: "You're now on Knotty Yoga Gold Couple's Membership. We charged $51.33."
   - The card now reads **Knotty Yoga Gold Couple's Membership**, **Active**, **Gold member**.
     - **This period**: Nov 20, 2026 – Nov 30, 2026
     - **Next charge**: Dec 1, 2026 · $300.00
     - **Seats (1 of 2)**: Kit Williams. The seat moved over.
   - Under **Past memberships**: **Knotty Yoga Silver Membership**, "Nov 20, 2026 – ended Nov 20, 2026", "Upgraded to Knotty Yoga Gold Couple's Membership".
   - Mason- Where is Past memberships?
     - → I couldn't reproduce it afterwards: your database has Silver ended by the upgrade, and on your site **Past memberships** lists it (checked 11/30). The likely cause: the page decided what had ended by the browser's clock. The upgrade ends the old membership at the server's "now", so a browser clock even a moment behind the server's kept Silver out until a later reload. It now goes by the server's list of current memberships, so the browser's clock can't matter (3.7). If it happens again, tell me whether a reload brought it back.
5. If mail is set up locally: exactly one email to Kit, "… — Your membership has been updated", headed **Membership Updated**. It says "Your membership has been upgraded.", gives **Previous Plan** Silver and **New Plan** Gold Couple's, **Prorated Charge: $51.33** and **Next Billing Date: December 1, 2026**. There's no separate receipt.

**Part E: a second person on the membership (3.3).** Kit, then Mason2 in the private window.
1. Kit: Menu ▸ **Profile** ▸ **Purchase Sharing**. Type `masonbendixen@hotmail.com` in **Email address** and click **Send Request**.
   - Expect: "Sharing request sent successfully."
2. Private window: sign in as `masonbendixen@hotmail.com` with password `mason`. Menu ▸ **Profile** ▸ **Purchase Sharing**. Under **Pending Requests for You**, click **Accept** beside Kit Williams.
3. Kit: Menu ▸ **My Membership** ▸ **Details**. In **Seat Assignments** (1/2 seats assigned), under **People you share with**, click **Mason2 Bendixen**. (Typing `Mason2` in **Search people to assign** and picking **Mason2 Bendixen** still works too.)
   - Expect: 2/2 seats assigned. **People you share with** and the search go away, since both seats are taken.
   - Mason- This works but it would be nice to see five or ten people listed that I have setup to do membership sharing with and click from that list in addition to the searching support.
     - → Done (3.7). **Seat Assignments** lists up to ten of the people you share with who don't have a seat, by name, above the search. Click one to seat them. With more than ten it says "and 3 more: search for them below". 4.6's new seat card keeps it.
4. Click **Back to My Membership**.
   - Expect: **Seats (2 of 2)**: Kit Williams, Mason2 Bendixen.
5. Mason2: Menu ▸ **My Membership**.
   - Expect: no membership card and no tier cards. Under **Shared with you**: **Knotty Yoga Gold Couple's Membership** with a **Gold member** badge, and "Shared by Kit Williams".
6. Mason2: Menu ▸ **Profile** ▸ **User Information**.
   - Expect: **Memberships:** **Gold member**.
   - Mason- This pathway does not show Gold member. Oddly enough, when I click on profile itself, there is a pill for Knotty Yoga Gold Couple's Membership
     - → A real bug, fixed (3.7). User Information read only Mason2's own subscriptions, and the seat is on Kit's. It now reads the membership summary, which counts a seat on someone else's membership. Profile's pill comes from different code: it falls back to the purchases shared with you, which is why it found Gold Couple's.

**Part F: to fewer seats, choosing who comes off (3.1, 3.3; OQ-3).** Kit.
1. Menu ▸ **My Membership** ▸ **Change membership**.
   - Expect:
     - **Knotty Yoga Silver Membership**: "**Switch** on Dec 1, 2026, then $160.00 a month"
     - **Knotty Yoga Silver Couple's Membership**: "**Switch** on Dec 1, 2026, then $240.00 a month"
     - **Knotty Yoga Gold Membership**: "**Switch** on Dec 1, 2026, then $200.00 a month"
     - **Knotty Yoga Gold Family Membership**: "**Upgrade** — $36.67 today, then $400.00 a month"
2. On Gold, click **Choose**.
   - Expect: **Switch to Knotty Yoga Gold Membership**, and "You keep Knotty Yoga Gold Couple's Membership until Nov 30, 2026. Knotty Yoga Gold Membership starts Dec 1, 2026 at $200.00 a month. Nothing is charged today."
   - A box: "Knotty Yoga Gold Membership has 1 seat. Choose who comes off on Dec 1, 2026:", with a check box for **Kit Williams** and one for **Mason2 Bendixen**.
   - **Confirm** is greyed out.
3. Tick **Mason2 Bendixen**.
   - Expect: **Confirm** turns on, and Kit's box greys out.
4. Untick it.
   - Expect: **Confirm** greys out again. Tick **Mason2 Bendixen** again.
5. Click **Confirm**.
   - Expect, in green: "You're switching to Knotty Yoga Gold Membership on Dec 1, 2026. Mason2 Bendixen keeps a seat until then."
   - The card still reads **Knotty Yoga Gold Couple's Membership** and **Active**. Under the title: "Changing to **Knotty Yoga Gold Membership from Dec 1, 2026**."
   - **Next charge**: Dec 1, 2026 · $200.00 (Knotty Yoga Gold Membership)
   - **Seats (2 of 2)**: Kit Williams; Mason2 Bendixen, marked **until Nov 30, 2026**.
   - **Past memberships** still lists only Silver.
6. If mail is set up locally:
   - Kit: "… — Your membership has been updated", saying the change is scheduled, effective December 1, 2026, and "Coming off on December 1, 2026: Mason2 Bendixen."
   - Mason2's mailbox: "… — Your seat on Knotty Yoga Gold Couple's Membership ends December 1, 2026". It says Kit Williams is changing the membership you share to Knotty Yoga Gold Membership, which has fewer seats. The email dates the end by the first day without the seat; the page shows the last day with it (OQ-53).
7. Mason2: reload **My Membership**.
   - Expect: **Shared with you** still lists Gold Couple's. The seat lasts until the 1st.

**Part G: changing your mind (3.1).** Kit.
1. Click **Change membership**.
   - Expect: **Knotty Yoga Gold Couple's Membership**, "**Keep** Knotty Yoga Gold Couple's Membership — calls off the switch to Knotty Yoga Gold Membership". Gold isn't offered, since it's the switch already waiting. Silver, Silver Couple's and Gold Family are offered as in Part F.
2. On **Knotty Yoga Silver Couple's Membership**, click **Choose**.
   - Expect: the confirm ends "This replaces your switch to Knotty Yoga Gold Membership." Silver Couple's has 2 seats, so no one is asked to come off. Click **Back**.
3. On Gold Couple's (**Keep**), click **Choose**.
   - Expect: **Keep Knotty Yoga Gold Couple's Membership**, and "You stay on Knotty Yoga Gold Couple's Membership, and the switch to Knotty Yoga Gold Membership is called off."
4. Click **Confirm**.
   - Expect, in green: "You're staying on Knotty Yoga Gold Couple's Membership. The switch to Knotty Yoga Gold Membership is off."
   - No "Changing to" line. **Next charge**: Dec 1, 2026 · $300.00. Mason2 has no **until** mark.
   - **Past memberships** still lists only Silver. The called-off Gold never ran, so it isn't there.

**Part H: the next month's charge, one email (3.5; OQ-36).** The database helper, Kit, then the test helper. *(v0.12: Kit buys the membership on the site, and the test helper only runs the billing. Part H still stands alone: it starts from a blank database, so run it after Part G or on its own.)*

**The dates are for a test in December 2026.** In January, read every month one later, and so on. **Start today** charges $300.00 × the days left in the month, today included, ÷ the days in the month. Since 3.6 (v0.13) the server counts the studio's days, so a month's last evening is still that month. *(Before 3.6 it counted UTC days, so after 4 PM Pacific on a month's last day it charged the whole of the next month. That's what happened in your 11/30 run.)*

1. **Blank database.** Stop **knottyyoga_the_server.exe** and close any test helper. Run **knottyyoga_database_helper.exe** (its launch settings pass `--recreate_database`), then start **knottyyoga_the_server.exe** again. `ng serve` can keep running.
   - Kit now has no card and no membership, and any window signed in before is signed out.
2. Kit: click **Sign In** and sign in as `kiteagle@gmail.com` with password `kit`. Menu ▸ **My Membership**.
   - Expect: "You don't have a membership yet. Choose one to start:", and the five membership cards, each with **Subscribe**.
3. On **Knotty Yoga Gold Couple's Membership**, click **Subscribe**.
   - Expect: **Subscribe to Knotty Yoga Gold Couple's Membership**, with **Start today** chosen under **When to Start**. The line under it names the month this charge is for:
     - on December 1: "$300.00 today for December, then $300.00 on the 1st of each month."
     - later in December, "for the rest of December". On December 10, for example: "$212.90 today for the rest of December, then $300.00 on the 1st of each month."
4. Under **Payment Method**, **Card** shows **Add new card...**. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Type `Good` in **Card nickname (optional)** and click **Save Card**.
5. Click **Subscribe & pay**, which shows the amount from step 3.
   - Expect: **Membership Created!**, "Your first payment of" that amount "has been processed.", an **Assign Your Seats** card for the 2 seats, and **View My Membership**. Kit already holds a seat, so leave the seats alone.
   - If mail is set up locally: Kit gets the welcome email, "Welcome to Knotty Yoga Gold Couple's Membership!".
6. Click **View My Membership**.
   - Expect: **Knotty Yoga Gold Couple's Membership**, **Active**, **Gold member**.
     - **This period**: from today to Dec 31, 2026
     - **Next charge**: Jan 1, 2027 · $300.00
     - **Card on file**: VISA ••••1111
     - **Seats (1 of 2)**: Kit Williams
7. Run **knottyyoga_test_helper.exe**. Its launch settings pass nothing, so it opens on **Knotty Yoga Test Helper**'s menu and sends real email. Press **:** for **Command mode**.
8. Type `advance_subscription_billing --subscription_id=1` and press Enter. Do this **once**: each pass of this step and the next charges Kit for one more month.
   - Expect: "Subscription 1 next_billing set to 1 hour ago. Its next charge is for January 1, 2027 to January 31, 2027."
   - Then: "Run 'run_billing' to charge it. Each advance_subscription_billing and run_billing charges one more month."
9. Type `run_billing` and press Enter.
   - Expect: **Billing complete.**, **Total due: 1**, **Charged: 1**, and "Sub 1: charged $300.00 for January 1, 2027 to January 31, 2027". Square's sandbox has charged VISA ••••1111.
   - Mason- I got this error: `knotty [Mason]> run_billing` `Error: Command 'run_billing' failed: CURL error: Problem with the SSL CA cert (path? access rights?)`
     - → Fixed (3.7). The HTTP client looks for `certs\cacert.pem` in the folder the program starts in, and the build only put one beside the server. The build now puts one beside the test helper too. I also copied it beside the test helper you have open, so `run_billing` there should work now, without a rebuild. Checked with the new build on a scratch copy of your database: `run_billing` reached Square.
   - Mason- I now get:
     ```
     knotty [Mason]> advance_subscription_billing --subscription_id=2
                                                                     Subscription 2 next_billing set to 1 hour ago.
     Run 'run_billing' to process it.
     knotty [Mason]> run_billing
                                Billing complete.
       Total due: 1
       Charged: 0
       Failed: 1
       Sub 2: FAILED
         Different request parameters used for the same idempotency_key: sub_billing_2_1796083200000000.
     ```
     - → My fault, and fixed (3.7). Square remembers every idempotency key its sandbox account has seen, and a renewal's key was only the membership's id and month. When I checked the declining card earlier today, I ran billing on a scratch copy of your database, so membership 2's December charge went to Square under that key, with the Decline card. Your run sent the same key with VISA ••••1111, and Square refused it. The same thing would have happened every time you restarted the walkthrough from a blank database, where membership 2 and Dec 1 come round again. The key now adds when the membership was created, which differs from one database to the next: `sub_bill_2_20261201_` and then that time.
     - Kit is now **Payment Past Due**: Square's refusal was handled like a decline, and if mail is set up, Kit got a payment-failed email. To carry on, as Kit: **My Membership** ▸ **Details** ▸ **Retry Payment**. A retry makes a new key each time, so it works on the build you have running now. Expect **Active**, then carry on from step 10. You'll get one payment confirmation email, as in step 12.
     - From a blank database, with the new build, step 9 works as written.
10. Type `quit` and press Enter.
11. Kit: reload **My Membership**.
    - Expect: **Knotty Yoga Gold Couple's Membership**, **Active**, **Gold member**.
      - **This period**: Jan 1, 2027 – Jan 31, 2027
      - **Next charge**: Feb 1, 2027 · $300.00
      - **Card on file**: VISA ••••1111
      - **Seats (1 of 2)**: Kit Williams. The seat carried over to January.
12. If mail is set up locally: after the welcome, **exactly one** new email to Kit, "Knotty Yoga — Knotty Yoga Gold Couple's Membership Payment Confirmation". Before 3.5 a second one, "Knotty Yoga - Payment Confirmation", came with it, and before 3.8 the subject ended "Membership Subscription Payment Confirmation".
    - **Membership:** Knotty Yoga Gold Couple's Membership
    - **Amount:** $300.00
    - **Billing Period:** January 1, 2027 – January 31, 2027. Before 3.5 it ended on the next 1st, "– February 1, 2027".
    - **Card:** VISA ending 1111
    - **Next Billing Date:** February 1, 2027
    - Mason- The first start_membership --email=kiteagle@gmail.com --product=gold-couples caused the $300 full month to get purchased instead of the rest of the month like you said. The following two advance_subscription_billing / run_billing pairs caused January and then February to be purchased. I am not sure that there is a bug or if your understanding of test helper is wrong.
      - → Neither, and the test helper did what **Start today** does. Your database shows `start_membership` ran at 10:46 PM on November 30. The server counts months in UTC (OQ-35), and in UTC that was already December 1, so it charged the whole of December: $300.00 "for 31 of 31 days", next charge January 1. The old step 4 mentioned this for after 4 PM, but it was easy to miss, and the steps after it gave November's dates. **Start today** on the site would have charged the same.
      - Each `advance_subscription_billing` and `run_billing` pair then bills the next month: the first January, and the second February. That's how it stands in for a month going by. Neither command said which month it was billing, so I've fixed that (3.9). `advance_subscription_billing` names the month it makes due, and `run_billing` gives the amount and the month it charged, e.g. "Sub 1: charged $300.00 for January 1, 2027 to January 31, 2027". I reran your exact sequence tonight on a scratch database, also after 4 PM: December, then January, then February, each named.
      - You're right about the command line. Kit now buys on the site (steps 2–6), with the card form's 4111 card, as in Part B. The test helper only runs the billing (steps 7–10). `add_good_card` and `start_membership` stay in the test helper for quick setups.
      - The real fix for buying in the evening is 3.6, months in the studio's time zone. That was OQ-35 under Open questions.
      - → v0.13: 3.6 is built. Bought at 10:46 PM on November 30, **Start today** now charges one day of November, $10.00 for Gold Couple's ($300.00 ÷ 30), and the next charge is December 1. *Testing 3.6 locally* under 3.6 checks it on an evening.

**Part I: cancelling (3.3's "Ends" badge).** Kit. Do this last, since it ends the membership.
1. Click **Details**, then **Cancel Membership**, the red outlined button beside **Change Payment Method**.
   - Expect: a **Cancel Membership** card, "Your membership will remain active until the end of the current billing period.", an optional **Reason for cancellation**, and the buttons **Confirm Cancellation** and **Keep Membership**.
2. Click **Confirm Cancellation**, then **Back to My Membership**.
   - Expect: a grey badge with **Ends** and the last day Kit has paid for. After Part H in December that's **Ends Jan 31, 2027**, since the billing run paid for January. After Part G, on the walkthrough's November dates, it's **Ends Nov 30, 2026**. **Next charge**: None. No **Change membership**; **Details** is still there.
   - Mason- Should this say cancel subscription since the language has morphed to membership for all other places? Can you change this case and do a global search to make this consistent?
     - → Yes, and done (3.8): **Cancel Membership**, and **Keep Membership** on the confirm. The search found about 45 more, all changed:
       - your own pages: **Membership Details**, the subscribe page's **Membership Created!** (Part B, step 3), and the error messages
       - the staff pages: **Manage Products** ▸ **Memberships**, **Create Membership**, **Upgrade Membership**, **Membership Revenue**, and the product kind, now **Membership**
       - the emails: "… Gold Couple's Membership Payment Confirmation", "Your membership payment…", "Membership Updated", and three more that said "subscription"
       - the server's messages, such as "Membership not found" and "Cannot cancel membership"
     - Kept on purpose: the verb **Subscribe** (the tier cards, **Subscribe & pay**), which reads naturally for a monthly membership. Tell me if you'd rather it said **Join**. Also kept: the calendar feed's "subscribe", which isn't about memberships, and the developer tools (Manage Data's table names and the test helper's own words).

**Not checkable by hand, so covered by the automated tests:**
- the billing run on the 1st: the waiting tier charged and granted, its seats carried over, and the person who came off left behind (`ChangeProductSwitchCarriesSeatsThroughTheBillingRun`, `ChangeProductToFewerSeatsNamesExactlyWhoComesOff`)
- the upgrade amount on the 1st, the 15th, the last day and in February
- a switch whose first charge on the 1st is declined (OQ-50)
- the seats changing between opening the confirm and pressing **Confirm**: the 409 and "Who holds a seat has changed. Choose again."
- naming the wrong people, too many or too few (the server's 409; the page only lets you tick the right number)
- the **Past due** badge, which needs a failed renewal
- a failed renewal's one email ("… — Payment Failed for …"), and a retry's one receipt (`FailedRenewalThenRetrySendsOneEmailEach`). Part H shows only the paid path.
- a **Start on December 1** membership changing tier in place
- someone else's membership (404), and the waiting membership itself refused
- cancelling a membership with a switch waiting, which calls the switch off
- **Shared with you** paging past five, and My Membership paging past ten (`pagination.spec.ts`)
- *(v0.10)* **Past memberships** with the browser's clock behind the server's (`my-membership.spec.ts`, `my-subscriptions.component.spec.ts`)
- *(v0.10)* more than ten people you share with: **People you share with** shows ten and "and N more: search for them below" (`seat-assignment.component.spec.ts`)
- *(v0.10)* the test helper's declining card for someone with no saved card, or with production Square (`AddSandboxDecliningCardRefusals`)
- *(v0.11)* the test helper's good card with production Square, or one Square refuses (`AddSandboxApprovingCardRefusals`)
- *(v0.11)* cancelling someone else's membership: "Cannot cancel membership", and it stays active (`CancelSomeoneElsesSaysCannotCancelMembership`)
- *(v0.11)* every member and staff email saying "membership", never "subscription" (a `SaysMembershipNotSubscription` test per email)
- *(v0.12)* a second billing run charging the month after the first, and a declined renewal naming its month (`EachBillingRunChargesTheNextMonthAndSaysWhich`, `ADeclinedRenewalSaysWhichMonthItWasFor`). Part H runs the billing once.

### 3.5 One email per renewal *(business_logic/payment; OQ-36, added in v0.9)*
- [x] A monthly renewal, and a retry after a failed one, send one email: the billing confirmation, which carries the receipt (amount, card, period, next billing date).
  - *As built:* `ProcessBillingForSubscription` and `RetryBilling` set `PayCardRequest::suppressConfirmationEmail`, as signup (2.4) and an upgrade (3.1) already did. Before, `PayWithCard` sent its own "… - Payment Confirmation" as well.
- [x] *Found while building, fixed:* the billing period ended on the wrong day. The stored end is the next 1st, so the email read "December 1, 2026 – January 1, 2027". It now gives the last day, December 31, as the welcome email and My Membership do.
- [x] *Found while building, fixed:* both billing subjects hard-coded "Knotty Yoga". They now take the studio's name from its settings (`mail_sender_name`), as the change emails do:
  - "Knotty Yoga — Knotty Yoga Gold Couple's Membership Subscription Payment Confirmation" *(3.8 drops "Subscription": "… Membership Payment Confirmation")*
  - "Knotty Yoga — Payment Failed for Knotty Yoga Gold Couple's Membership"
- [x] Tests (`SubscriptionHelperTest`), each under another studio's name:
  - `RenewalSendsOneEmailWithTheReceipt`: exactly one email, to the payer, with that name in the subject, the amount, the card, the period ending on its last day, and the next billing date.
  - `FailedRenewalThenRetrySendsOneEmailEach`: a declined renewal sends one "Payment Failed" email, and a successful retry sends one confirmation.
  - The one-off purchase receipt ("Knotty Yoga - Payment Confirmation", pinned in `PurchasePayCardTest`) is unchanged.
- [x] Gates, on the same pin `838045f`. Nothing in `ui/` changed, so Angular stays at 4,290.

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++ | 5,636 passed (all four programs built) | 5,636 passed (pinned volume, both programs built) |

  That's Phase 3's 5,634 plus the two new tests.
- [x] Hand test: *Testing Phase 3 locally*, **Part H**.

### 3.6 Months in the studio's time zone *(business_logic/payment + migration + endpoints + ui; OQ-35, planned in v0.9, built in v0.13)*
A membership month ran midnight to midnight **UTC**. In Pacific time, the 1st began at 4 PM on the last day of the month (5 PM in summer). Someone who chose **Start today** at 6 PM on November 30 was charged as if it were December 1: the whole of December now, instead of one day of November now and December on the 1st. An upgrade that evening was priced by December's days too. The studio's time zone already existed as a setting: `default_studio_timezone`, seeded `America/Los_Angeles`, which the instructor digests read. Only the membership code ignored it. Now months run midnight to midnight in that zone, and a studio without one stays on UTC.

Lower layers first:
- [x] **One studio-month helper** *(business_logic/payment)*. It gives an instant's month start and the next month start in a zone, by date token: `LocalDateTokenUs` → `StartOfContainingMonthUs` / `EndOfContainingMonthUs` on the token → `CalendarDateWallClockToUs(token, 0, zone)`. It also gives a period's last day as a date, never "the end minus 24 hours", which is a DST bug in any zone whose clocks change on a month's last day (see the wall-clock gotcha). App-side for now, so no honuware pin bump. Unit tests: across both DST changes, a zone east of UTC, and `UTC` itself.
  - *As built:* `business_logic/payment/studio_month.h`. It has `LoadStudioTimezone` (the setting, or UTC when it's empty), `StudioMidnightUs`, `StudioMonthStartUs` and `StudioNextMonthStartUs`, the day counts, `FormatStudioDate`, and `FormatStudioLastDay`. A period's last day is the date of the moment before its end.
  - Nine tests in `studio_month_test.cpp`: 6 PM Pacific on the 30th is still November, 12:30 AM on the 1st is the new month, the months the clocks go back and forward, a zone east of UTC, UTC itself, and the setting.
- [x] **The planner takes the zone** *(subscription_start_planner)*. It covers **Start today**'s days, **Start on the 1st**'s date, and the upgrade's days. The existing tests pass `UTC` and keep their numbers. New Pacific tests:
  - 6 PM on November 30 is still November: one day charged.
  - 12:30 AM on December 1 is December.
  - An upgrade at 6 PM on the 30th pays for November's last day, not December's 31.
  - *As built:* `PlanSubscriptionStart` and `PlanUpgradeCharge` take the zone. There are ten Pacific tests (`SubscriptionStartPlannerTest.Pacific…`): the three above, plus:
    - the first day after the clocks go back, and a day in the month they go forward
    - **Start on the 1st** and **rest of the month free** on the 30th's evening
    - a later month starting at the studio's midnight
    - an upgrade that counts days, not hours
    - a check that the tests' Pacific times are the moments they're named for
  - A later month ("2027-03") still arrives as a date and starts at the studio's midnight on that 1st.
- [x] **Signup and the billing run** use the helper for each new period's end, and for the entitlement's dates (`SubscriptionHelper`). `GetDueForBilling` compares instants, so it needs no change.
  - *As built:* `SubscriptionHelper` reads the zone once per call. It uses it for the period's end, the next charge, the entitlement's dates and every date it writes into an email.
  - `StartTodayOnAPacificEveningIsThatDayNotTheNextMonth` signs up at 6 PM on November 30: $1.67 for one day of a $50.00 membership, then December 1.
  - `NextBillingPeriodIsTheStudiosMonth` bills December, then March, whose end moves an hour with the clocks. `StudioTimezoneIsTheSetting` follows the setting.
  - Renewal idempotency keys are unchanged: a Pacific midnight is on the same UTC date.
- [x] **Existing memberships** *(migration, the next free number when built)*. A live membership's period end, next billing date and current entitlement end move from UTC midnight to the studio's midnight on the same date. Until they move, the billing run would read a Pacific "December 1" that starts at 4 PM on November 30 as November, and give it an eight-hour month. It must be idempotent, as the others are. Its test seeds UTC-midnight rows, runs it twice, and reads the result through `GetSubscription`.
  - *As built:* `app/0015_membership_months_in_studio_time`. It moves every boundary that sits at UTC midnight on a 1st to the studio's midnight on the same date:
    - a membership's period start and end, next charge, and cancellation date
    - its charges' periods
    - its entitlements' dates, and the leave dates of seats on them
  - Class packs and other entitlements aren't touched. Grace periods aren't either, since they aren't month boundaries. Every boundary moves by the same rule, so they stay lined up: a period's end is still the next charge, and a charge's period is still its entitlement's.
  - The period start moves too, which the plan didn't say. Left at UTC midnight, a renewed membership's period would show as starting November 30 on the pages.
  - It reads the zone straight from the settings table, decrypting it as the server does (`HONUWARE_SECRET_KEY`). A studio with no zone changes nothing, and a second run changes nothing.
  - Three tests: an encrypted Pacific setting, a plain New York one, and a studio with none. Each reads back through `GetSubscription`, `DescribeBillingPeriod`, and the entitlement and seat helpers, then runs again.
  - It took `0015`, so 4.1's is now `0016`, and 8.4's are `0017` and `0018`.
- [x] **Emails** format their dates in the studio's zone (`FormatDateFromMicroseconds(us, zone)`): the welcome, renewal, change, seat and failed-payment emails.
  - *As built:* all five, through `SubscriptionHelper`. The welcome on that evening reads "You've been charged $1.67 for November 30. Your next charge is $50.00 on December 1." (`StartTodayOnAPacificEveningIsThatDayNotTheNextMonth`). The welcome's wording has its own Pacific tests too: $5.33 for November 30 on a $160.00 membership, and the later starts naming the Pacific 1st (`DescribeStartTodayOnThePacificEveningOfTheThirtieth`, `DescribePacificLaterStartsNameThePacificFirst`).
  - The test helper's `start_membership`, `advance_subscription_billing` and `run_billing` name their dates in the zone too.
- [x] **Endpoints**: subscription and change-preview responses carry the studio's zone, as events already carry their facility's.
  - *As built, differently:* one public **`GET /api/studio_timezone`** instead, which the page loads once at start-up *(v0.13.1: before the first membership page opens instead)*. Every membership page needs the zone, including the subscribe page before anyone signs in. One small call is simpler than adding the zone to six responses. Three tests: signed out, a changed setting, and an empty setting (UTC). The previews' and plans' numbers were already the server's.
- [x] **UI**: My Membership, the detail page, the subscribe page and the admin pages format membership dates in that zone. Today they use UTC on purpose (`subscription-signup.component.ts`). Specs at 6 PM Pacific on the 30th.
  - *As built:* `StudioTimeService` loads the zone at start-up, as the branding does. If the call fails, or the browser doesn't know the zone, it uses UTC. The formatters are in `shared/utils/studio-dates.ts`. *(v0.13.1: a failed call stuck until a reload, so the fetch moved to the pages. See the next item.)*
  - These pages changed: My Membership and its wording, the member's **Membership Details**, the subscribe page, and these staff pages:
    - **Memberships**: its **Year** and **Month** filters now start on the studio's month, not the browser's
    - **Create Membership**: its later months count from the studio's month, as the server does
    - a membership's own page
    - **Entitlements**
    - a membership product's page
  - Each has a spec at 6 PM Pacific on November 30. The helpers have their own spec, covering March 14 2027 (23 hours long) and a zone east of UTC.
  - The mock server's studio is UTC, matching its UTC start plans.
- [x] Walkthrough: *Testing Phase 3 locally*'s note "after 4 PM Pacific the server's day is already the 21st" goes, and the amounts table loses its second row. Part H's rule for a month's last evening goes too (v0.12).
  - *As built:* done, and Phase 2's note on the 20th goes as well. Part H's last answer points here.
- [x] **v0.13.1: the zone can't get stuck on UTC** *(ui)*. Mason's retest showed 6:15 PM on December 1 as "December 2, 2026 – January 1, 2027". The tab's one fetch at start-up had failed, and nothing asked again.
  - Every route whose page shows membership dates resolves the zone first (`studioTimezoneResolver`): My Membership, **Membership Details**, the subscribe page, and the staff product, Memberships, Create Membership, membership and **Entitlements** pages. So a page's first render already has the studio's days.
  - `StudioTimeService.ready()` asks the server until it has answered once, and then not again. A failed fetch gives UTC for that page, and the next membership page asks again. A zone the browser doesn't know, or none, is UTC for good, as before. The start-up fetch (`APP_INITIALIZER`) is gone, so pages without membership dates don't wait on it.
  - Specs:
    - the service asks once, and asks again after a failure
    - a router test replays the retest: the first visit opens in UTC while the server is down, and the next opens in Pacific once it's back
    - the account, shop and manage route tables put the resolver on exactly those eight pages

- [x] **Migration checked live, 12/1**, on a scratch copy of your local database. Nothing was billed, the copy is dropped, and yours wasn't touched.
  - Its `schema_migrations` was empty, as after a `--recreate_database`, so `--migrate` replayed all 18 migrations.
  - Your one membership, cancelled, ran January. Its period, next charge and cancellation date moved from 4 PM on December 31 and January 31 to midnight Pacific on January 1 and February 1. Its two charges and two entitlements moved with it.
  - The first period's start, 10:59 AM on December 1 (a **Start today**), stayed where it was.
  - A second `--migrate` applied nothing and changed nothing.
- [x] Gates on both platforms, on the same pin `838045f`:

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++ | 5,686 passed | 5,686 passed (pinned volume; database helper, server and test helper all built) |
  | Angular `ui/` | 4,346 passed | 4,346 passed |

  - That's v0.12's 5,656 plus 30 new C++ tests, and 4,321 plus 25 new specs. `ng build` is clean, apart from the old size warnings on stylesheets 3.6 didn't touch. Lint is clean on the changed files.
  - On Windows all four programs are built from this code: the server, the database helper, the test helper and the tests. Neither the server nor the test helper was running.
- [x] **v0.13.1 gates** (UI only, so C++ is unchanged at 5,686): Angular `ui/` **4,353 passed on Windows, 4,353 on Linux**, which is 4,346 plus 7 new specs. `ng build` and lint are clean. Your running `ng serve` picked it up: a signed-out page load no longer fetches the zone.

#### Testing 3.6 locally
Every charge goes to Square's sandbox, so no real money moves. Use two windows: an ordinary one for Kit, and a private one for Mason (Part B).

**Do this between 4 PM and midnight Pacific.** In those hours UTC is already tomorrow, which is when the old code got it wrong. Earlier in the day the two agree on the date, so the steps pass but prove nothing new.

**Setting up**
1. **Server build.** Your **x64-Debug** build already has 3.6: all four programs relinked during the gates. If you rebuild, close any open test helper and stop the server first. 3.6 changes only knottyyoga, so the pinned honuware is fine. Part C uses **knottyyoga_test_helper.exe** from the same build.
2. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings pass `--recreate_database`. A new database has the studio's zone, Pacific, and Kit has no card and no membership.
3. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`, or leave it running: it picks up the v0.13.1 change by itself. No reload is needed. Each membership page fetches the studio's zone as it opens.

**The amounts are for December 2026.** On the evening of December *D*, **Start today** for Gold Couple's charges $300.00 × (32 − *D*) ÷ 31, rounded to the cent:

| Evening of  | Now                 | Before 3.6                                |
| ----------- | ------------------- | ----------------------------------------- |
| December 1  | $300.00, 31 days    | $290.32, 30 days, from December 2         |
| December 2  | $290.32, 30 days    | $280.65, 29 days                          |
| December 3  | $280.65, 29 days    | $270.97, 28 days                          |
| December 31 | $9.68, one day      | $300.00, all of January                   |

Below, *D* is today's date and *X* is today's amount from the table.

**Part A: buying in the evening (3.6's planner, signup, emails and member pages).** Kit.
1. Click **Sign In**, and sign in as `kiteagle@gmail.com` with password `kit`. Menu ▸ **My Membership**.
   - Expect: "You don't have a membership yet. Choose one to start:", and the five membership cards.
2. On **Knotty Yoga Gold Couple's Membership**, click **Subscribe**.
   - Expect, under **When to Start**:
     - **Start today**, with "*X* today for the rest of December, then $300.00 on the 1st of each month." On December 1 it's "$300.00 today for December, then …".
     - **Start on January 1**, with "Nothing today. $300.00 on January 1, then on the 1st of each month."
   - Before 3.6, on December 1's evening, it said "$290.32 today for the rest of December": the server's day was already the 2nd. On December 31's evening, **Start today** was all of January, and the other choice was **Start on February 1**.
3. Under **Payment Method**, **Card** shows **Add new card...**. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Type `Good` in **Card nickname (optional)** and click **Save Card**.
4. Keep **Start today** and click **Subscribe & pay**, which shows *X*.
   - Expect: **Membership Created!**, and "Your first payment of *X* has been processed."
   - If mail is set up locally: Kit's welcome email, "Welcome to Knotty Yoga Gold Couple's Membership!", says "You've been charged *X* for December *D*–31. Your next charge is $300.00 on January 1." (On the 31st, "for December 31.") **Access from:** is December *D*, 2026.
5. Click **View My Membership**.
   - Expect: **Knotty Yoga Gold Couple's Membership**, **Active**.
     - **This period**: Dec *D*, 2026 – Dec 31, 2026. Before 3.6, it began a day later.
     - **Next charge**: Jan 1, 2027 · $300.00
 - Mason- It shows Current Period December 2, 2026 – January 1, 2027
   - → v0.13.1: those are the UTC dates of the right moments. The server charged $300.00 for all of December, and stored 6:15 PM on December 1 to midnight Pacific on January 1. The page had fallen back to UTC. It fetched the studio's zone once when the tab loaded, and that fetch failed, most likely while the server was stopped or starting. Now each membership page fetches the zone as it opens, and tries again if the last try failed. Your membership is still there: sign in as Kit and open **My Membership**. Expect **This period**: Dec 1, 2026 – Dec 31, 2026, and **Next charge**: Jan 1, 2027 · $300.00. No reload or new database is needed.
1. Click **Details**.
   - Expect: under **Membership Details**, **Current Period** reads December *D*, 2026 – December 31, 2026, and **Next Billing Date** reads January 1, 2027.
   - Mason- Mason- It shows Current Period December 2, 2026 – January 1, 2027
   - → v0.13.1: same cause and fix as above. Expect December 1, 2026 – December 31, 2026, and January 1, 2027.

**Part B: the staff pages (3.6's admin pages).** Mason, in a private window.
1. Sign in as `masonbendixen@gmail.com` with password `pass`.
2. Go to **Admin ▸ Manage Products** and open the **Memberships** card.
   - Expect: **Year** reads 2026 and **Month** reads December, the studio's month.
   - Kit's row: **Current Period** "Dec *D*, 2026 - Dec 31, 2026", and **Next Billing** "Jan 1, 2027". Before 3.6, the period began a day later.
   - Mason- It shows December 2, 2026 – January 1, 2027
1. Click Kit's row.
   - Expect: **Current Period** "Dec *D*, 2026 – Dec 31, 2026", **Next Billing Date** "Jan 1, 2027", and under **Billing History** one row for that period, *X*.
   - Mason- It shows Dec 2, 2026 – Jan 1, 2027

**Part C: the next month's charge names January (3.6's billing run).** The test helper, then Kit.
1. Run **knottyyoga_test_helper.exe**. Its launch settings pass nothing, so it opens on **Knotty Yoga Test Helper**'s menu and sends real email. Press **:** for **Command mode**.
2. Type `advance_subscription_billing --subscription_id=1` and press Enter. Do this **once**.
   - Expect: "Subscription 1 next_billing set to 1 hour ago. Its next charge is for January 1, 2027 to January 31, 2027."
3. Type `run_billing` and press Enter.
   - Expect: **Billing complete.**, **Charged: 1**, and "Sub 1: charged $300.00 for January 1, 2027 to January 31, 2027".
4. Type `quit` and press Enter. Kit: reload **My Membership**.
   - Expect: **This period** Jan 1, 2027 – Jan 31, 2027, and **Next charge** Feb 1, 2027 · $300.00.
   - If mail is set up locally: one new email, "… Gold Couple's Membership Payment Confirmation", with **Billing Period:** January 1, 2027 – January 31, 2027 and **Next Billing Date:** February 1, 2027.

**Not checkable by hand, so covered by the automated tests:**
- the months the clocks change: November (30 days, one of them 25 hours long) and March (one day 23 hours long), in the planner, the billing run and the page's last-day dates (`studio_month_test.cpp`, `SubscriptionStartPlannerTest.Pacific…`, `NextBillingPeriodIsTheStudiosMonth`, `studio-dates.spec.ts`)
- an upgrade on a Pacific evening, priced by that month's days (`PacificUpgradeAtSixPmOnTheThirtiethChargesOneDay`)
- **Start on a later month**, from the server, and **Create Membership**'s list of later months on a month's last evening (`PacificLaterMonthStartsAtTheStudiosMidnight`, `create-subscription.component.spec.ts`)
- a studio east of UTC, and one with no zone (UTC)
- existing memberships moving to the studio's midnight: the migration's three tests, and the live run on a copy of your database above
- the start-up call failing, or naming a zone the browser doesn't know: the pages use UTC (`studio-time.service.spec.ts`)

### 3.7 Fixes from Mason's hand test *(added in v0.10, 11/30)*
Mason ran *Testing Phase 3 locally* on 11/30 and noted eight things, then a ninth after trying the first fixes. Each is answered under its step, with a "→". Six were bugs or gaps, fixed here; one was a request, built here; two weren't reproducible, and one of those gets a fix that removes its likely cause. Lower layers first:

- [x] **The membership summary names what each membership grants** *(business_logic/payment)*. `PaidMembership` and `HeldMembership` gain `grantedPermissionName` ("gold_member"), read from the tier's entitlement rule through the permissions table helper. The summary's `paid_for` and `seat_on` carry it as `granted_permission_name`, left out when the tier grants nothing.
  - Tests: `GetMembershipSummaryNamesThePermissionEachMembershipGrants` (the payer's and the seat holder's), `MembershipsNameThePermissionTheyGrant` (the conversion), and the endpoint's `MembershipSummaryForAMember`.
- [x] **A renewal's idempotency key is unique to its database** *(business_logic/payment; Part H, Mason's second note)*. The monthly charge's key was `sub_billing_` plus the membership's id and the period's start. Square remembers keys across the whole account, and every database using it shares that: one recreated for a hand test, a copy, another studio on the same sandbox. Ids and months repeat across those, so a second database's charge reused the first's key with a different card, and Square refused it: "Different request parameters used for the same idempotency_key". `SubscriptionHelper::RenewalIdempotencyKey` adds the membership's `created_us`: `sub_bill_2_20261201_` and then that time, 45 characters at most (Square's limit). It's still the same on a rerun of the same month, so a run that fails after Square charged can't charge twice.
  - What tripped it was my scratch check of the declining card, which billed membership 2's December from a copy of Mason's database. A copy shares `created_us` too, so even the new key can't protect against that; checks that charge Square now bill a membership created in the scratch copy.
  - Retries (`sub_retry_`) and upgrades (`sub_upgrade_`) already put the time of the attempt in the key, and refunds use a random one.
  - Tests: `RenewalIdempotencyKeyNamesTheMembershipItsMonthAndItsCreation` (the format, Mason's month, another database's membership 2, a 10-digit id within 45), `ProcessBillingSendsSquareTheRenewalKey` (what Square is sent, and the reader carrying `created_us`).
- [x] **A saved card the sandbox always declines** *(business_logic/payment + test helper; Part C)*. Square's sandbox won't save its decline card, 4000 0000 0000 0002, which is where Part C stopped. It does decline every charge to the card-on-file id `ccof:customer-card-id-declined` (Square's sandbox test values). `CardHelper::AddSandboxDecliningCard` saves that id for a person as **VISA ••••0002 (Decline)**, with the Square customer of a card they've already saved. It refuses unless Square is in sandbox mode. The id is unique, so asking for someone else moves the card to them.
  - The test helper's new **`add_declining_card --email=…`** (Cards) calls it.
  - Tests: `AddSandboxDecliningCardCopiesTheirCustomer`, `AddSandboxDecliningCardMovesToTheNextPersonWhoAsks`, `AddSandboxDecliningCardRefusals`.
  - Checked 11/30 on a scratch copy of Mason's database: Kit got the card, and `run_billing` on Kit's due membership came back from Square's sandbox with "Authorization error: 'GENERIC_DECLINE'". A stranger's email and someone with no saved card were each refused with a message. The scratch database is dropped.
- [x] **The test helper finds the CA bundle** *(test_helper/CMakeLists.txt; Part H)*. "Problem with the SSL CA cert" came from the HTTP client, which reads `certs/cacert.pem` relative to the folder it starts in. The build copied it only beside the server. The test helper now gets its own copy, so `run_billing` reaches Square. The same scratch check proved it. I also copied the bundle beside the test helper Mason had open, so his window works without a rebuild.
- [x] **A refused card says why** *(ui: Saved Cards and the card picker; Part C)*. Both said "Failed to save card." whatever the server answered. They now show the server's reason, which for a card Square refuses is Square's own: `failureMessageOf` in `shared/utils/pay-once.ts`. Specs for the helper and both pages.
- [x] **User Information counts a seat on someone else's membership** *(ui; Part E)*. It read only the person's own `active` subscriptions, so Mason2, on Kit's Gold Couple's, wasn't shown as a **Gold member**. It now reads the membership summary: the memberships they pay for and sit on, and their seats on others'. A cancelled membership still running counts until it ends. `membershipPermissions` in `my-membership.ts`, with specs; the page's spec is rewritten around the summary.
  - My Membership's **Shared with you** card gains the same badge, **Gold member**.
  - *Noticed, not changed:* Profile's membership pill (the one Mason saw) takes the first `active` subscription the person pays for, else the first purchase shared with them, of any kind. So it could name a class pack. It belongs with 5.4's My Account rework.
- [x] **Past memberships goes by the server** *(ui; Part D)*. It decided what had ended by comparing the end date with the browser's clock. An upgrade ends the old membership at the server's "now", so a browser clock a moment behind kept it out of **Past memberships**. It now lists every ended or cancelled membership the summary doesn't count as current. I couldn't reproduce Mason's miss afterwards (his site lists Silver), so this removes the likely cause rather than a seen one. Specs with the browser's clock a minute behind.
- [x] **People you share with, one click** *(ui: Seat Assignments; Mason's request, part of 4.6)*. Above the search, **Seat Assignments** lists up to ten of the people you share with who don't have a seat, by name. Clicking one seats them. With more than ten it says "and N more: search for them below". Specs, including a long name at 300 px.
- [x] **Details** *(Part B)*: no change. **Details** opens the membership's page with **Back to My Membership**, checked on Mason's site and by `subscription-detail.component.spec.ts`. What Mason describes is the **Change membership** panel, so step 5 now names the button.
- [x] Gates on both platforms, on the same pin `838045f`:

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++ | 5,643 passed | 5,643 passed (pinned volume; database helper, server and test helper all built) |
  | Angular `ui/` (Karma) | 4,311 passed | 4,311 passed (CI's `node:22-bookworm` + chromium run) |
  | `ng build` (production), `eslint` on the changed files, `tsc` on the app and specs | clean | — |

  - C++ is v0.9's 5,636 plus seven new tests: five with the first fixes, then two for the renewal key. Angular is 4,290 plus 21 new specs; the renewal key changed no UI, so Angular wasn't rerun for it.
  - On Windows, the server and the test helper didn't relink: Mason had both running, which locks their files. The tests and the database helper did. For the scratch check I linked a copy of the new test helper into my scratch folder. Linux built all four programs.
  - The first Linux run was stopped for low memory, with nothing failed. The rerun, on six cores, passed.

### 3.8 Part H on its own, and "membership" everywhere *(added in v0.11, 11/30)*
Mason asked for two things: Part H to run from a blank database with the database helper and the test helper, and, from his note on Part I, "membership" in place of "subscription" wherever a member or staff member reads it. Lower layers first:

**Part H from a blank database**
- [x] **A good sandbox card, saved as the card form saves it** *(business_logic/payment)*. `CardHelper::AddSandboxApprovingCard` saves Square's sandbox test card token `cnon:card-nonce-ok` for a person through `CreateCard`, so it makes their Square customer if they have none, then the card at Square. It names the card "Good" and makes it their default. It refuses unless Square is in sandbox mode. The sandbox names the card VISA ending **5858**, not 1111.
  - Tests: `AddSandboxApprovingCardSavesSquaresTestCardAsTheirDefault` (the customer is made once, Square is sent the token, the card is the default, and a second one becomes the default), `AddSandboxApprovingCardRefusals` (production Square calls nothing; a card Square refuses saves nothing).
- [x] **Test helper: `add_good_card` and `start_membership`** *(test_helper)*.
  - `add_good_card --email=…` (Cards) calls the helper above.
  - `start_membership --email=… --product=gold-couples` (Subscriptions) does what **Subscribe**'s **Start today** does: `SubscriptionHelper::CreateSubscription` on the person's default card, charging this month's days now and leaving the 1st to the billing run. It says what it charged and how to run the next charge now. It refuses an unknown product code (and names `list_products --kind=subscription`) and someone with no default card (and names `add_good_card`).
  - Both take `--email` or `--person_id`, or default to the current user, through one shared `ResolveCommandPerson`, which `add_declining_card` now uses too. `--product` is a new command-line flag, so both work one-shot as well.
  - The test helper has no unit-test harness. Its commands are glue over the helpers, which are tested (`CreateSubscription` by `SubscriptionHelperTest`). The commands themselves were checked live, below.
- [x] **Checked live, 11/30**, against Square's sandbox, on a new empty scratch database (`--install_schema` with `HONUWARE_DB_NAME` set, and email off). It's dropped now. Mason's database wasn't touched.
  - `add_good_card`: "Added VISA ending 5858 (Good) for Kit Williams, as their default card."
  - `start_membership --product=gold-couples`: "Membership 1 … Charged $10.00 to VISA ending 5858 for 1 of 30 days." Next charge December 1.
  - `advance_subscription_billing --subscription_id=1` then `run_billing`: "Charged: 1". The membership's period moved to December, still **Active**, with two charges (the $10.00 and then $300.00) and Kit's seat carried over.
  - *Found while checking:* `--recreate_database` always drops and recreates the database named **knottyyoga**. `HONUWARE_DB_NAME` doesn't change that, so it can't be pointed at a scratch database. `--install_schema` into an empty database can. Nothing changes here; it's only for local use.
- [x] **Part H rewritten** to start from a blank database: the database helper, `add_good_card`, `start_membership`, then the billing run, and Kit signs in to check. It's no longer tied to Parts A–G. Part I still follows either Part G or Part H. *(3.9 moves the purchase back onto the site.)*

**"Membership" where people read it** *(Mason's note on Part I)*
The rule: the noun becomes "membership". Kept on purpose:
- the verb **Subscribe** (tier cards, **Subscribe & pay**)
- the calendar feed's "subscribe", which isn't about memberships
- what only developers see: code, routes, the API's field names, the product kind's stored value `subscription`, Manage Data's table names (`create_database.cpp`), and the test helper's own words

Lower layers first:
- [x] **Emails** *(business_logic/payment)*:
  - Renewal: subject "… Gold Couple's Membership Payment Confirmation" (the "Subscription" before "Payment" is gone), headed **Membership Payment Confirmation**, "Your membership payment has been processed successfully.", and **Membership:** in place of **Subscription:**
  - Failed renewal: **Membership Payment Failed**, "your membership payment", **Membership:**
  - Change: **Membership Updated**, "Your membership has been upgraded." / "Your membership change has been scheduled.", "You can manage your membership from your account portal…"
  - Card expiring: "…interruption to your memberships."
  - Access expiring: "If your membership renews monthly, your access will renew automatically…"
  - Gift permission request: "…available seats on their membership."
  - Tests: a `SaysMembershipNotSubscription` test in each mail's test file, plus the welcome email's (`subscription_created_mail_test.cpp`, already clean). Each checks the new words and that "ubscription" appears nowhere in the body or subject.
- [x] **Server messages** *(business_logic/payment + endpoints)*: "Membership not found", "Not your membership", "Membership is not active", "Membership is not past due", "That product isn't a membership", "Cannot cancel membership", "Cannot extend grace period (membership may not be past due)", and the payment notes staff see ("Membership billing: …", "Admin membership cancellation…", "Membership upgraded to …").
  - Tests: `SubscriptionsTest` checks the new details (not found, not yours, not past due), and the new `CancelSomeoneElsesSaysCannotCancelMembership` checks the cancel refusal and that the membership stays active. `SubscriptionHelperTest`'s subjects and messages are updated.
- [x] **Seeded permission descriptions** *(seed data)*: "…products, events, memberships, and pricing." and "Permission to manage memberships, billing, and grace periods." Only a new database gets them; the production reinstall (OQ-6) will.
- [x] **Member pages** *(ui)*:
  - The membership's page: **Membership Details**, **Cancel Membership** and its confirm card, **Keep Membership**, "Your membership will remain active…", "Failed to cancel membership…"
  - Subscribe: **Membership Created!**, **Membership Details**, and its error messages
  - The shop and checkout: the product kind shows as **Membership**
- [x] **Staff pages** *(ui)*:
  - The Manage Products tile **Memberships** ("View and manage active memberships")
  - The list: **Memberships**, **Create Membership**, and its loading, empty and error text
  - **Membership Revenue Summary**, with **Past Due Memberships** and **Cancelled Memberships**
  - The membership's page: **Upgrade Membership**, **Cancel Membership**, **Keep Membership**, "Membership cancelled. Refund…", and "member" for "subscriber"
  - **Create Membership**: the title, the **Membership** field, **Membership Created**, "Membership for … has been created.", **View Membership**
  - The product kind reads **Membership** on Products, New Product, the product's page (**Active Memberships**) and Pricing Overview
  - The mock server's messages match the real server's.
  - Specs: each page's spec checks the new labels and that the old ones are gone. The cancel buttons gain `data-test` names (`cancel-membership`, `keep-membership`).
- [x] **Walkthroughs**: Part B (**Membership Created!**), Part D (the change email), Part H (the renewal email), Part I (**Cancel Membership**). Phase 11's items now name **Memberships**, **Membership Revenue** and **Upgrade Membership**. Older sections, release notes and answered questions keep the words of their time.
- [x] Gates on both platforms, on the same pin `838045f`:

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++ | 5,653 passed | 5,653 passed (pinned volume; database helper, server and test helper all built) |
  | Angular `ui/` (Karma) | 4,321 passed | 4,321 passed (CI's `node:22-bookworm` + chromium run) |
  | `ng build` (production), `eslint` on the changed files, `tsc` on the app and specs | clean | — |

  - C++ is v0.10's 5,643 plus ten new tests: two for the good card, seven emails, one endpoint. Angular is 4,311 plus ten new specs.
  - The card tests were rerun on Windows after the live check changed their expected card to 5858: 21 passed. The Linux run had them already.
  - On Windows, the test helper and the server didn't relink, because you have both running. The tests and the database helper did. The live check used a copy of the new test helper linked into my scratch folder. Linux built all four programs.

### 3.9 Part H buys on the site, and the billing run names its month *(added in v0.12, 11/30)*
Mason reran Part H on 11/30 at 10:46 PM. `start_membership` charged all of December, and two billing runs then charged January and February. Nothing was broken: in UTC it was already December 1 (OQ-35), and each billing run stands in for one more month. But neither command said which month it billed, and the walkthrough's dates were November's. His view: the first purchase shouldn't be on the command line. Lower layers first:

- [x] **A billing result names its period** *(business_logic/payment)*. `BillingResult` gains `period` (`BillingPeriod`: start, and the next 1st), set as soon as the run has worked it out, so a decline names its month too. `SubscriptionHelper::NextBillingPeriod` gives the period a membership's next charge pays for (from the end of the current one to the 1st after), and `ProcessBillingForSubscription` now charges exactly that. `DescribeBillingPeriod` writes it as "January 1, 2027 to January 31, 2027", with the last day the renewal email uses.
  - Tests: `NextBillingPeriodStartsWhereThisOneEndsAndNamesItsLastDay` (December, and February in a leap year), `EachBillingRunChargesTheNextMonthAndSaysWhich` (two runs in a row bill the next two months, as Mason saw), `ADeclinedRenewalSaysWhichMonthItWasFor` (and a missing membership names none).
- [x] **The test helper says which month** *(test_helper)*.
  - `advance_subscription_billing` names the month it makes due: "Subscription 1 next_billing set to 1 hour ago. Its next charge is for January 1, 2027 to January 31, 2027." It adds that each pass with `run_billing` charges one more month, or says `run_billing` won't charge a membership that isn't active. It now refuses an unknown membership ("Membership 99 not found.") instead of updating nothing.
  - `run_billing` gives each charge's amount and month: "Sub 1: charged $300.00 for January 1, 2027 to January 31, 2027". A failure names its month too.
- [x] **Checked live, 11/30**, on a new empty scratch database, with email off, after 4 PM Pacific as Mason's run was. `start_membership` charged $300.00 for 31 of 31 days, and the two passes named and charged January, then February. An unknown membership was refused. The scratch database is dropped; Mason's wasn't touched.
- [x] **Part H rewritten**: from a blank database, Kit subscribes on the site with **Start today** and the card form's 4111 card, as in Part B, then the test helper runs the billing once. The dates are for a test in December, with the rule for other days and for a month's last evening up front. Part I's **Ends** date follows from it. Mason's note is answered under Part H's last step.
- [x] Gates on both platforms, on the same pin `838045f`:

  | Gate | Windows | Linux |
  |---|---|---|
  | knottyyoga C++ | 5,656 passed | 5,656 passed (pinned volume; database helper, server and test helper all built) |

  - That's v0.11's 5,653 plus the three new tests. Nothing in `ui/` changed, so Angular stays at 4,321.
  - On Windows the server didn't relink, because it was running. The tests, the database helper and the test helper did.

---

# Phase 4 — Share a membership in one step

T9–T12, G17 and A6, plus F8–F11.

### 4.1 Schema: an invitation remembers the seat *(db_schema + migration)*
- [x] `gift_permissions.entitlement_id` and `gift_permission_invitations.entitlement_id`: nullable foreign keys to `entitlements`.
  - *As built:* `ON DELETE CASCADE`, the rule every foreign key the schema code makes gets. Deleting an entitlement, which only Manage Data can do, deletes the requests and invitations that name its seat.
- [x] `gift_permission_invitations.invited_email` is stored lower-cased. Lookups lower-case too (P9).
- [x] The CLAUDE.md new-column checklist: admin column data info, friendly names, and the display template.
  - *As built:* the friendly name is **Seat Offered** on both tables. Neither gets column data info: a foreign key column already gets its picker from the display template, and `entitlements` had one.
- [x] Migration **`app/0016_sharing_invites_name_a_seat`** (renumbered in v0.8: Phase 3 took `0014_membership_changes`; and in v0.13: 3.6 took `0015_membership_months_in_studio_time`): adds both columns if missing. It is idempotent. Existing invitations aren't lower-cased, because production is reinstalled (D8).
- [x] Tests: the columns exist on a new database and after the migration; a mixed-case invitation is found by the registration lookup.

### 4.2 Table helpers *(sql_util/table_helpers)*
- [x] `GiftPermissions` and `GiftPermissionInvitations` read and write `entitlement_id`. The invitation lookup is case-insensitive.
- [x] Tests for both, in their existing test files.

### 4.3 Business logic: invite a person to a seat *(business_logic/payment)*
- [x] `MembershipSharingHelper::InviteToSeat(payerId, entitlementId, email)`, in a new `membership_sharing_helper.{h,cpp}`. It returns one of:
  - **`Seated`**: the person already accepted the payer before; the seat is assigned now.
  - **`RequestSent`**: an account exists; a pending request is made that names the seat.
  - **`InvitationSent`**: no account; an invitation is stored by email, naming the seat.
  - **`NoFreeSeat`**, **`NotYourMembership`**, **`AlreadySeated`**, **`Yourself`**.
  - *As built:* also **`SwitchWaiting`** (OQ-48), **`InvalidEmail`**, **`MembershipEnded`** and **`NotFound`**, each with a sentence for the page. They're checked in that order: not found, not yours, ended, a switch waiting, not an address, your own address, already on it, no seat free.
  - *As built:* **a request or invitation doesn't hold a seat.** With one seat free, Mason can invite three people; whoever accepts first takes it. The others are accepted without a seat, and Mason is emailed why.
  - *As built:* **a membership's seat follows it from month to month.** Each month's charge makes a new entitlement, so a request sent in November names November's. Accepting in December puts them on December's, and through an upgrade onto the new tier. It doesn't follow into a switch that's waiting and not charged yet.
- [x] **Accepting** (the existing `AcceptRequest`): when the request names a seat and one is free, the seat is assigned in the same transaction. If the membership is now full, the permission is still accepted, and the payer gets an email saying the seat is full.
  - *As built:* in `MembershipSharingHelper::AcceptRequest`. A switch waiting, or a membership that has ended, is accepted without a seat too, and the payer's email gives that reason instead: "Kit Williams accepted, but isn't on your Knotty Yoga Gold Couple's Membership yet".
  - *As built:* asking again after a decline reopens the same request, now naming the seat.
- [x] **Registering** (`ProcessInvitationsForNewUser`) carries the seat onto the request it makes.
- [x] **No new seat while a switch to fewer seats waits** (OQ-48, added in v0.9). With a switch to fewer seats waiting (3.1), assigning or inviting anyone to that membership's seat is refused with **`SWITCH_WAITING`**. **Seat Assignments**' existing assign gets the same refusal. Otherwise someone seated after the switch was chosen, and not named to come off, is dropped on the 1st with no email.
  - Calling the switch off (**Keep**, 3.1) lifts the refusal. Removing a person is still allowed.
  - Tests: the refusal from both paths, and the assign working again after **Keep**.
  - *As built:* staff are refused too, on the staff membership page's seat card: the seat would be dropped on the 1st whoever filled it.
- [x] **Emails, with links** built from `branding.websiteUrl` (D5), the address URL-encoded as the reset link does:
  - **Request:** "Thomas Potthast wants to share his Gold Couple's membership with you." **Accept or decline** → the Sharing page.
  - **Invitation:** the same sentence. **Create your account** → registration with the email filled in and a return to Sharing. **Already have an account? Sign in** → sign-in with the same return.
  - **Seated:** "You're now on Thomas's Gold Couple's membership", linking to My Membership. This is a new email.
  - The copy says *membership*, not massages and spa visits.
  - *As built:* the copy says **"their"**, not "his", since we don't know anyone's pronouns: "Thomas Potthast wants to share their Knotty Yoga Gold Couple's Membership with you" is the request's and the invitation's subject. A request that names no seat (one sent from **Add a person**) says "wants to share with you at Knotty Yoga".
  - *As built:* a fourth email, to the payer, when someone accepts and isn't seated (above). It links to My Membership.
- [x] Tests:
  - each outcome, read through the assignment reader and `GetGiftPermissions`
  - accept takes the seat; accept with no seat free accepts without one and emails the payer
  - registration with different capitals finds the invitation
  - each email contains its link, with a plus address correctly encoded (`mason+test@…`)
  - no brand literal in the templates

### 4.4 Endpoints
- [x] `POST /api/entitlements/<id>/invite` `{email}`: the outcome and a sentence.
  - *As built:* a refusal such as **no seat free** is an ordinary answer, a 200 with its `result` and sentence, so the card can show it. Only "no such membership" (404) and "someone else's" (403) are errors.
- [x] `GET /api/gift_permissions` gains each person's seat (the membership name) for the Sharing page.
  - *As built:* also what each pending request and invitation offers, and `shared_with_me` for OQ-52. Accepting answers with `result` (`seated`, `seat_not_taken` or `accepted`) and the sentence the page shows.
  - *As built, in 4.6:* `GET /api/entitlements/<id>/assignments` gains `switch_waiting_message`, so the seat card can say why the seat stays empty before anyone tries to fill it.
- [x] Endpoint tests for every outcome, plus 401/404.
- [x] The register CSRF bootstrap path is unchanged: only signed-in calls are added.

### 4.5 Registration keeps where you were going *(@honuware/ui: auth)*
- [x] The login page's **Register** link carries `returnUrl`.
- [x] Register reads `?email=` (pre-fills it) and `?returnUrl=`. It keeps `returnUrl` in `sessionStorage` through check-email and verify.
  - *As built:* in **`localStorage`**, not `sessionStorage`. The activation link opens a new tab, and a new tab starts with empty `sessionStorage`. It's checked by `sanitizeReturnUrl` when it's kept and again when it's used, never kept for the home page, and forgotten at the next sign-in.
- [x] After activation, login uses the stored `returnUrl` when it has no query parameter, still through `sanitizeReturnUrl`.
- [x] Library specs for each step, including a hostile `returnUrl`.
- [x] `@honuware/ui` minor release; install; Angular gates. *(Mason)*
  - *As built (12/2):*
    - Mason committed `6f8887d` ("Release 0.5.0: register remembers where you were going"), tagged `v0.5.0`, and CI published it to npm.
    - He installed it with `--save-exact` in both apps: knottyyoga's `ui/` moves from 0.3.1, so it also gets 0.4.0's configurable image upload limit, and CommunityFinder's from 0.4.0. Only `ui/package.json` and `ui/package-lock.json` change in each.
    - Angular gates against the published 0.5.0:
      - knottyyoga: **4,441 passed on Windows and 4,441 on Linux**. `ng build` and lint are clean on Windows, and `ng build` on Linux.
      - CommunityFinder: **629 passed on Windows and 629 on Linux**, and `ng build` is clean on both.
    - Both apps' `AUTH_ROUTES.registerPath` is `/register`, so the login page's **Create an account** link, which now reads it, goes where it did before.

### 4.6 One Sharing page and a two-field seat card *(ui)*
- [x] **Sharing** replaces **Purchase Sharing**. Its URL is `/my/sharing`, and the old one redirects to it.
  - **Waiting for you** comes first: each request with **Accept** and **Decline**, naming the membership and seat.
  - **People you share with**: each person, their status (**Invited**, **Waiting for them**, **Sharing**) and the seat they hold ("On your Gold Couple's membership"). **Remove** asks to confirm.
  - **Add a person**: one email field and an **Invite** button.
  - *As built:* the sections run **Waiting for you**, **People you share with**, **Add a person**, **Shared with you** (below) and **People who share with you**, each five to a page. The My Account tile is **Sharing** now, "The people you share memberships and class packs with".
  - *As built:* **Remove** is on everyone you share with, everyone waiting for you to answer, and everyone who shares with you. Invited addresses have none: the server has no way to cancel an invitation yet (OQ-56). Removing someone doesn't take them off a seat (OQ-55).
  - *As built:* accepting shows the server's sentence in green at the top: "You're on Thomas's Knotty Yoga Gold Couple's Membership now."
- [x] **The seat card** (after Subscribe and on My Membership):
  - Seat 1 reads "**You**" (the `[assignments]` bug fixed), and **Assign to myself** never shows to someone already seated.
  - When no seat is taken yet (a second membership, 2.2), the card asks "**Who is this membership for?**" It offers **Me**, the people you already share with, and the invite field.
  - Each empty seat shows the people you already share with as buttons, then "Or invite someone new" with an email field and an **Invite** button. Enter works too. That is Gifford's and Ashley's "pick from the people I already share with" (G17, A6). With a handful of people, buttons save the extra tap a dropdown needs.
    - *Built early, in v0.10 (3.7), at Mason's request:* today's **Seat Assignments** lists up to ten of the people you share with as buttons, with "and N more: search for them below". The new card reuses it and adds the invite field.
  - "No one by that name" shows when a search matches nobody (G17).
  - The sharing link goes to `/my/sharing`.
  - While a switch to fewer seats waits, the empty seat says why it can't be filled: "You're switching to Gold on Jan 1, 2027, which has 1 seat." It offers no invite field (OQ-48, 4.3).
  - *As built:* **the `[assignments]` bug** was the cart and the three booking pages passing an empty list, and Subscribe passing none. The card now reads its own seats when it opens, so every page shows who's on it.
  - *As built:* the search field shows only when you share with more people than the ten buttons show. Sharing with no one, the card says "Invite someone by email"; otherwise "Or invite someone new". A class pack's card asks "Who is this for?".
  - *As built:* the sentence after **Invite** is the server's, green when an email went out and amber when it was refused ("Every seat on your … is taken."). It stays when the invite filled the last seat, and so does **See everyone you share with**. The switch-waiting sentence reads "You're switching to Knotty Yoga Gold Membership on January 1, 2027, which has 1 seat, so no one new can join before then."
  - *As built:* the staff membership page's card has no invite field. Only the person who pays can share by email.
- [x] **Shared with you, everything** (OQ-52, added in v0.9). My Membership's **Shared with you** lists memberships only (3.3). **Sharing** also lists what else is shared with you, such as class packs, each with the payer's name, so they're findable in one place again.
  - *As built:* each reads "From Thomas Potthast" and the last day it's good for, "Through Dec 31, 2026", in the studio's time zone.
- [x] **The banner** (D5): signed in with a request waiting, the home page and My Account show "**Thomas Potthast** wants to share his **Gold Couple's** membership with you", with **Accept** and **Decline**.
  - *As built:* "**Thomas Potthast** wants to share their **Knotty Yoga Gold Couple's Membership** with you." It shows three requests at most, then "And 2 more waiting for you on Sharing." After **Accept** it says what happened, with **See My Membership** (seated) or **See Sharing**, and the page re-reads the membership, so the members-only home rows and My Account's membership name appear without a reload.
- [x] Specs: each section, each outcome's message, the banner, the redirect, Enter on the field, and the seated state. Mock and network methods, with `ServerAccess.mock.spec.ts` cases.
  - *As built:* also the booking page's "book for someone else" hint, which said "purchase sharing": "After payment, we'll email this address an invitation to share with you."

### 4.7 Ship it
- [x] Mutation check: the seat not taken on accept; the lookup case-sensitive again; the link dropped from each email; `[assignments]` unbound.
  - *As built:* each mutation was put in, built and run, then taken out. Every one failed tests:
    - **The seat not taken on accept:** 5 tests, among them `AcceptRequestPutsThemOnTheSeat`, `AcceptRequestFollowsAnUpgrade` and the endpoint's `AcceptPutsThemOnTheSeatOffered`.
    - **The invitation lookup case-sensitive again**, in both the table helper and the helper, since each backs up the other: 5 tests, among them `GetPendingByEmailIgnoresCapitals` and `AcceptRequestFromAnInvitationAfterRegistering`.
    - **The link dropped from each email**, all five links in the four emails: 9 tests, at least one per email.
    - **`[assignments]` unbound** became "the card doesn't read its own seats", since it no longer needs the binding: 2 specs, `loads the seats itself, so a page that passes none still shows them` and the switch-waiting one.
- [x] Hand-testing walkthrough, written when built. Two browsers: Mason buys Gold Couple's; Kit is invited by email; a brand-new address is invited and registers from the email.
  - *As built:* *Testing Phase 4 locally*, below.
- [x] **Gates** (on the pinned honuware, app and library):
  - C++ **5,798 passed on Windows and 5,798 on Linux**, up from 5,686. All four programs built on Linux.
  - Angular `ui/` **4,415 passed on Windows and 4,415 on Linux**, up from 4,353. `ng build` and lint are clean.
  - `@honuware/ui` 0.5.0: **566 passed on Windows and 566 on Linux**, and lint is clean. Packed and installed into a copy of `ui/` in Docker, the app built and its 4,414 specs passed. That was before the last seat-card spec was added.

#### Testing Phase 4 locally
Every charge goes to Square's sandbox, so no real money moves. Use two windows: an ordinary one for Mason, and a private one for Kit and then for a brand-new person (Part D).

**Setting up**
1. **Server build.** A normal **x64-Debug** build. Stop the server first: a program that's running can't be rebuilt. It's pinned to honuware `0512548`, which stores new addresses lower-cased (4.8).
2. **The library.** `ui\` is on `@honuware/ui` **0.5.0**. If `ng serve` was already running when it was installed, stop it and start it again.
3. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings pass `--recreate_database`. That creates 4.1's two new columns, and starts everyone with no membership, no saved card and no sharing.
4. **Mail.** Part D registers a brand-new address, so it needs the activation email. That's `masonbendixen+share1@gmail.com`, which lands in your own Gmail. Mail works locally once the database helper's launch settings have the Gmail app password (`server/SERVER.md`, *Gmail app password for outgoing mail*).
5. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`.

**Part A: share from the seat card (4.3, 4.6).** Mason.
1. Click **Sign In**, and sign in as `masonbendixen@gmail.com` with password `pass`.
2. Click **Memberships** in the header. On **Knotty Yoga Gold Couple's Membership**, click **Subscribe**.
3. Leave **Start today** chosen. Under **Payment Method**, **Card** shows **Add new card...**. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Type `Good` in **Card nickname (optional)** and click **Save Card**. Click **Subscribe & pay**.
   - Expect: **Membership Created!**, and under it **Assign Your Seats** with "1/2 seats assigned".
   - The one seat reads **You**, with no email beside it. There's no **Assign to myself** button.
   - "Invite someone by email", an **Email address** field and an **Invite** button, then **See everyone you share with**.
4. Type `kit` in **Email address** and click **Invite**.
   - Expect, in amber: "Enter an email address, like name@example.com." The field keeps `kit`.
5. Clear the field and type `KitEagle@Gmail.com`, capitals and all. Don't press anything; stop typing for a moment.
   - Expect, under the field (4.9): a **Kit Williams** button, and "Choose them to save them a seat. It's theirs once they accept."
   - Type one more letter: the button goes. Delete it: the button comes back.
6. Click **Kit Williams**.
   - Expect, in green: "We've saved Kit Williams a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they accept." The field empties.
   - "1/2 seats assigned · 1 saved". Under **You**, a row for Kit Williams, `kiteagle@gmail.com`, an amber **Waiting for them** and a **✕**.
   - The email field is gone: one seat is yours and the other is saved for Kit.
7. Click **See everyone you share with**.
   - Expect the page titled **Sharing**. Under **People you share with**: Kit Williams, `kiteagle@gmail.com`, "A seat saved on your Knotty Yoga Gold Couple's Membership", an amber **Waiting for them**, and **Remove**.
   - Then **Add a person**, with **Email address** and **Invite**.
8. If you can read Kit's mailbox: "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you". It says "To start using it, accept purchase sharing from Mason. Your seat is saved until you do.", with **Accept purchase sharing**.

**Part B: the banner (4.6, D5).** Kit, in the private window.
1. Sign in as `KitEagle@Gmail.com`, capitals and all, with password `kit` (OQ-57).
   - Expect, at the top of the home page: "**Mason Bendixen** is sharing their **Knotty Yoga Gold Couple's Membership** with you. Accept to start using it.", with **Accept** and **Decline**.
2. Open the menu under your name and click **Profile**.
   - Expect: the same request under **Welcome, Kit**, and no membership name under the welcome.
   - The tiles include **Sharing**, "The people you share memberships and class packs with", where **Purchase Sharing** was.
3. Click **Accept**.
   - Expect, in green: "You're on Mason's Knotty Yoga Gold Couple's Membership now.", with **See My Membership**. The request is gone.
   - **Knotty Yoga Gold Couple's Membership** appears under **Welcome, Kit** without a reload.
4. Click **See My Membership**.
   - Expect: under **Shared with you**, **Knotty Yoga Gold Couple's Membership** and "Shared by Mason Bendixen".
5. Menu ▸ **Profile** ▸ **Sharing**.
   - Expect: no **Waiting for you**. Under **Shared with you**: **Knotty Yoga Gold Couple's Membership**, "From Mason Bendixen", and "Through" this month's last day (in December, "Through Dec 31, 2026").
   - Under **People who share with you**: Mason Bendixen, with **Remove**.

**Part C: Mason sees Kit on it (4.6).** Mason, in the ordinary window.
1. Menu ▸ **My Membership** ▸ **Details**.
   - Expect, in **Seat Assignments**: "2/2 seats assigned", **You**, and Kit Williams with `kiteagle@gmail.com`. No invite field, since both seats are taken. **See everyone you share with** is still there.
2. Menu ▸ **Profile** ▸ **Sharing**.
   - Expect: Kit Williams, "On your Knotty Yoga Gold Couple's Membership", a green **Sharing**, and **Remove**.

**Part D: a mistyped address is called off, and a brand-new person registers from the email (4.3, 4.5, 4.9).** Mason, then the private window.
1. Mason: Menu ▸ **My Membership** ▸ **Details**. In **Seat Assignments**, click the **✕** beside Kit Williams.
   - Expect: "1/2 seats assigned". Under **People you share with**, a **Kit Williams** button, then "Or invite someone new".
2. Type `masonbendixen+shar1@gmail.com`, missing its "e", in **Email address**, and stop typing for a moment.
   - Expect, under the field: "No one has an account with that address yet. Invite emails them a link to join." No name button.
3. Click **Invite**.
   - Expect, in green: "We've saved masonbendixen+shar1@gmail.com a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they create an account and accept."
   - "1/2 seats assigned · 1 saved", and a row for `masonbendixen+shar1@gmail.com` with a blue **Invited** and a **✕**. The email field is gone.
4. Menu ▸ **Profile** ▸ **Sharing**.
   - Expect: under **People you share with**, a row with only `masonbendixen+shar1@gmail.com`, "A seat saved on your Knotty Yoga Gold Couple's Membership", a blue **Invited**, and **Remove** (OQ-56). Kit Williams is still **Sharing**, with no "On your …" line now.
5. Beside `masonbendixen+shar1@gmail.com`, click **Remove**.
   - Expect a box, **Cancel the invitation?**: "Cancel the invitation to masonbendixen+shar1@gmail.com? The seat saved for them is free again.", with **Remove** and **Cancel**.
6. Click **Remove** in the box.
   - Expect: the row is gone.
7. Menu ▸ **My Membership** ▸ **Details**.
   - Expect: "1/2 seats assigned", no "saved", and the email field back.
8. Type `masonbendixen+share1@gmail.com` and click **Invite**.
   - Expect, in green: "We've saved masonbendixen+share1@gmail.com a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they create an account and accept."
9. Private window: open the menu under Kit's name, click **Sign Out**, and confirm with **Log Out**.
10. In your Gmail: "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you". It says "To start using it, create a free account with this email address (masonbendixen+share1@gmail.com), then accept purchase sharing. Your seat is saved until you do.", with **Create your account**, then "Already have an account? **Sign in**".
    - Gmail delivers every `masonbendixen+…` address to you, so the mistyped one's email (step 3) is there too. Use the newer one, for `+share1`.
11. Right-click **Create your account**, copy the link, and paste it into the **private** window. Stay in the private window until step 15: it remembers where the new person was going, and the ordinary one stays signed in as you.
    - Expect: **Create Account**, with **Email** already filled in as `masonbendixen+share1@gmail.com`.
12. Type `Share` in **First name**, `Tester` in **Last name**, and `share` in **Password** and **Reenter password**. Click **Register**.
    - Expect: **Check your email**.
13. In your Gmail, copy the activation email's link into the private window.
    - Expect: "Verifying your email...", then **Log In**.
14. Log in as `masonbendixen+share1@gmail.com` with password `share`.
    - Expect: **Sharing**, not the home page. Under **Waiting for you**: "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you. Accept to start using it.", with **Accept** and **Decline**.
15. Click **Accept**.
    - Expect, in green at the top: "You're on Mason's Knotty Yoga Gold Couple's Membership now." The request moves to **Shared with you** and **People who share with you**.
16. Mason: reload **Details**.
    - Expect: "2/2 seats assigned", no "saved": **You**, and Share Tester with `masonbendixen+share1@gmail.com`.

**Part E: Remove asks first (4.6, OQ-55).** Mason.
1. Menu ▸ **Profile** ▸ **Sharing**. Beside Kit Williams, click **Remove**.
   - Expect a box, **Stop sharing?**: "Stop sharing with Kit Williams? They keep any seat they hold now. You can ask again later.", with **Remove** and **Cancel**.
2. Click **Cancel**.
   - Expect: Kit Williams is still listed.
3. Click **Remove** again, then **Remove** in the box.
   - Expect: Kit Williams is gone. Share Tester is still **Sharing**, "On your Knotty Yoga Gold Couple's Membership".

**Part F: a second membership asks who it's for (2.2, 4.6).** Mason.
1. Click **Memberships**. On **Knotty Yoga Silver Membership**, click **Buy another membership**, the small link under **Switch to this**.
   - Expect, above **Payment Method**: "You already have a **Gold Couple's** membership. Subscribing adds another membership, billed separately.", with **I want an additional membership** and **Change my membership instead**.
2. Tick **I want an additional membership**. Leave **Start today**, choose **VISA ••••1111 (Good)** in **Card**, and click **Subscribe & pay**.
   - Expect: **Membership Created!** and "0/1 seats assigned". You aren't on it: you already have a seat on Gold Couple's.
   - "**Who is this membership for?**", then **Me**, then **Share Tester** under **People you share with**, then "Or invite someone new" with the email field.
3. Click **Share Tester**.
   - Expect: "1/1 seats assigned", Share Tester.
   - In your Gmail: "You're now on Mason's Knotty Yoga Silver Membership", with **See My Membership**.

**Part G: no one new joins while a switch to fewer seats waits (OQ-48).** Mason.
1. Menu ▸ **My Membership**. On **Knotty Yoga Gold Couple's Membership**, click **Change membership**, then **Choose** on **Knotty Yoga Gold Membership** ("**Switch** on Jan 1, 2027").
   - Expect, as in Phase 3's Part F: "Knotty Yoga Gold Membership has 1 seat. Choose who comes off on Jan 1, 2027:", with a check box for **Mason Bendixen** and one for **Share Tester**.
2. Tick **Share Tester** and click **Confirm**.
   - Expect, in green: "You're switching to Knotty Yoga Gold Membership on Jan 1, 2027. Share Tester keeps a seat until then."
3. On Gold Couple's, click **Details**. In **Seat Assignments** (2/2 seats assigned), click the **✕** beside Share Tester.
   - Expect: "1/2 seats assigned", and in place of the buttons and the email field: "You're switching to Knotty Yoga Gold Membership on January 1, 2027, which has 1 seat, so no one new can join before then." (Run in another month, the date is the 1st of the next one.)
4. Click **Back to My Membership**. On Gold Couple's, click **Change membership**, then **Choose** on Gold Couple's (**Keep**), then **Confirm**.
   - Expect, in green: "You're staying on Knotty Yoga Gold Couple's Membership. The switch to Knotty Yoga Gold Membership is off."
5. Click **Details** again.
   - Expect: the sentence is gone. "1/2 seats assigned", a **Share Tester** button under **People you share with**, and the email field are back.

### 4.8 Account addresses stored lower-cased *(server_components: platform; OQ-57, added in v0.15)*
Mason (12/2): "email should not be case sensitive. Let's fix this to be lowercase normalized now."
- [x] `People::AddPerson` and `People::UpdatePerson` store the address trimmed and lower-cased. `LookupPersonByEmail` and `VerifyPersonEmail` trim what they're given.
  - *As built:* one function, `People::NormalizePersonEmail`, does the trimming and lower-casing for all four.
  - *As built:* **OQ-57's premise was wrong, and I should have checked it.** honuware's `people.email` is `CITEXT`, a case-insensitive text type, so sign-in and every lookup already ignored capitals. Someone registered as `Kit@Example.com` could sign in as `kit@example.com`, and sharing found them. What changes now: the address is stored as lower case and without stray spaces. Emails, pages and Manage Data show it the same way everywhere, and `" kit@example.com"` with a space is no longer a different account.
- [x] Framework migration **`honuware/0004_lower_case_emails`**: lower-cases addresses already stored. It is idempotent.
  - *As built:* it compares the address as plain text. Compared as `CITEXT`, `Kit@` and `kit@` are equal, so the rows needing it would never match. The unique index is case-insensitive already, so two rows can't collide when lower-cased.
- [x] Tests: register as `Kit@Example.COM` and read back `kit@example.com`; sign in with other capitals; a profile change of address; the migration, twice.
  - *As built:* `NormalizePersonEmailTrimsAndLowerCases`, `AddPersonStoresTheAddressLowerCasedAndTrimmed`, `UpdatePersonStoresANewAddressLowerCased`, `VerifyPersonEmailFindsTheAccountWhateverTheCapitals`, `LoginIgnoresCapitalsAndSpacesInTheAddress` and `LowerCaseEmailsMigrationLowerCasesStoredAddresses`, which runs it twice. `AddPersonEmailCaseInsensitive` now expects the lower-cased address back.
- [x] knottyyoga: a booking's "for someone else" address (`intended_for_email`) is stored lower-cased and matched ignoring capitals, so a booking made for `Kit@Example.com` moves to Kit when they accept.
  - *As built:* `Purchases::SetIntendedForEmail` stores it trimmed and lower-cased, and `GetPurchasesByIntendedForEmail` matches the same way. `PurchasesTest.IntendedForEmailIgnoresCapitals` and `GiftPermissionHelperTest.AcceptRequestTransfersABookingTypedWithCapitals`. `FindPersonByEmail` no longer tries the address twice: one lookup of the trimmed address, which `CITEXT` matches whatever the capitals.
  - *As built:* no app migration for older rows. Production is reinstalled (D8), as `app/0016` already notes.
- [x] The honuware pin bump in knottyyoga and CommunityFinder, after Mason pushes `server_components`. *(Mason, then Claude)*
  - *As built (12/2):*
    - Mason pushed `0512548` ("Store account emails trimmed and lower-cased"), and its CI passed.
    - Both apps' `CMakeLists.txt` `GIT_TAG` now point at it. knottyyoga moves from `838045f`, which also brings in `0b249be`'s schema check, upload limit and CSRF exemption. CommunityFinder moves from `0b249be`.
    - Pinned gates, all four programs built on each platform: **knottyyoga 5,858 passed on Windows and 5,858 on Linux; CommunityFinder 2,579 on Windows and 2,579 on Linux.** knottyyoga is up 26 from 5,832; those are honuware's own tests, now in the pin.
    - Both Windows trees and the Linux pinned volumes cloned `0512548`.
    - Files to commit: `server/knottyyoga_server/CMakeLists.txt` in knottyyoga and `server/communityfinder_server/CMakeLists.txt` in CommunityFinder.

### 4.9 A seat saved for the person you pick *(table helpers + business_logic/payment + endpoints; Mason 12/2 and OQ-56, added in v0.15)*
Mason (12/2): "If someone types an email address that exists in the system for who to share a purchase with, I would like the name of that person to show up immediately and allow the user sharing the membership to select them right now. The actual sharing won't take affect until the person receiving accepts it but the shared membership should take affect right when they accept the purchase sharing. In this flow, I would like the email to the person to say that they are having a membership shared with them but that they have to accept purchase sharing."
- [x] **A request or invitation that names a seat saves it** for that person until they accept, decline, or the payer withdraws it. This replaces 4.3's "a request or invitation doesn't hold a seat": with one seat free, a second person can't be offered it.
  - Inviting, **Assign to myself**, the people-you-share-with buttons and staff assigning all count saved seats as taken.
  - Offering the same person the same seat again sends the email again. It doesn't take a second seat.
  - Accepting takes the saved seat. It still follows the membership from month to month and through an upgrade (4.3).
  - *As built:* nothing new is stored. A pending request or invitation already names its seat (`app/0016`), so a seat is free when the people on it plus the pending offers naming it are fewer than its seats. The person a seat is saved for is the exception: they can still be seated in it, by accepting or by staff.
  - *As built:* there is one request per pair of people. Offering Kit a seat on another membership moves the saved seat there, and the first one is free again.
  - *As built:* the sentences say so: "We've saved Kit Williams a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they accept.", and with every seat held or saved, "Every seat on your … is taken or saved for someone who hasn't answered yet." Staff assigning the last unsaved seat are told "Every free seat is saved for someone who hasn't answered yet."
  - *As built:* three things still seat someone without asking about saved seats: creating a membership (the payer's own seat), a switch taking effect, and the billing run's renewal. None of them adds a person, so none can take a saved seat from someone else.
  - *As built:* `ARequestSavesTheSeatForThem`, `AnInvitationSavesTheSeatToo`, `OfferingTheSameSeatAgainEmailsAgain`, `InvitingTheSameAddressAgainKeepsOneSavedSeat`, `StaffCanSeatThePersonTheSeatIsSavedFor`, `CallingAnOfferOffFreesTheSeat`, `ASavedSeatFollowsAnUpgrade` and `AnOfferOfAnotherMembershipSavesNothingHere`.
- [x] **Look a person up by address:** `MembershipSharingHelper::FindPersonForSeat`. Only the person who pays, on a membership that hasn't ended, with a seat free. It answers with the person's name when the address is an account, and a sentence for every case: they'll be asked, they're seated at once, already on it, already waiting, your own address, no account yet.
  - *As built:* it runs the same checks as **Invite**, in the same order, and offers nothing. The answers are `will_ask`, `will_seat`, `already_offered` and `no_account`, plus **Invite**'s refusals. A name comes back only with the first three and with `already_seated`.
  - *As built:* this does let the person who pays learn whether an address has an account, and whose name it is. That's what you asked for. It's limited to someone paying for a live membership with a seat free, one address at a time; anyone else gets the 403 or 404 that **Invite** gives.
  - *As built:* `FindPersonForSeatNamesSomeoneWithAnAccount`, `…SaysWhenTheyreSeatedStraightAway`, `…SaysWhoseSeatIsSaved`, `…WithNoAccount`, `…RefusesLikeInviteToSeat` and `…RefusedWhileASwitchWaits`.
- [x] **Cancel an invitation** (OQ-56): `GiftPermissionHelper::CancelInvitation`, the person who sent it only. A pending request is withdrawn with the existing **Remove**.
  - *As built:* it deletes the invitation, and the seat it saved is free again. Someone else's, or one that already became a request, is refused. `CancelInvitationCallsItOff`, `CancelInvitationRefusesSomeoneElses`, `CancelInvitationRefusesOneThatBecameARequest`, and the table helper's `DeleteRemovesOnlyThatInvitation`.
- [x] **Emails** (Mason's wording): a request or invitation naming a seat says "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you", then that to start using it they accept purchase sharing, and that their seat is saved until then. The link reads **Accept purchase sharing**.
  - *As built:* the request says "To start using it, accept purchase sharing from Mason. Your seat is saved until you do." The invitation says "To start using it, create a free account with this email address (…), then accept purchase sharing. Your seat is saved until you do." The subject of both is "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you". A request with no seat keeps "… wants to share with you" and **Accept or decline**.
  - *As built:* the page they land on is called **Sharing** (4.6), not Purchase Sharing. The email keeps your phrase, since it names the step, and the page's **Accept** button is right under the sentence.
- [x] **Endpoints:**
  - `POST /api/entitlements/<id>/find_person` `{email}`: `result`, `message`, and the name when there is one.
  - `GET /api/entitlements/<id>/assignments` gains `offers`, the saved seats, for the payer and staff only.
  - `DELETE /api/gift_permission_invitations/<id>`.
  - *As built:* `offers` lists each saved seat's kind (`request` or `invitation`), its id, the address, and the name for a request. Someone who only holds a seat doesn't get it. Cancelling answers 400 for an invitation that isn't the caller's or isn't waiting, the same as **Remove** on a request.
- [x] Tests for each, in the helpers' and endpoints' own test files.
  - *As built:* endpoints: `GetAssignmentsListsTheSavedSeats`, `GetAssignmentsHidesTheSavedSeatsFromSomeoneOnASeat`, six `PostFindPerson…` tests, and three `CancelInvitation…` tests. `payment_key_value_table_test.cpp` has the two new conversions.

### 4.10 The seat card names them as you type *(ui; OQ-55, OQ-56, added in v0.15)*
- [x] Typing a whole address in **Email address** looks it up. An account shows a button with the person's name, and clicking it saves them a seat. Other answers show their sentence, such as "No one has an account with that address yet."
  - *As built:* the lookup waits until typing pauses for 0.3 seconds, and only for something shaped like an address: one "@", a dot after it, no spaces. A button shows for `will_ask` and `will_seat`. Clicking it is the same as **Invite**, which still works without waiting.
  - *As built:* the name goes the moment the address changes, so it never sits under an address it doesn't belong to, and an answer that arrives after more typing is dropped. A lookup that fails says nothing; **Invite** still says what went wrong.
- [x] Saved seats are rows on the card, with **Waiting for them** or **Invited** and a **✕** that withdraws the offer.
  - *As built:* under the people on it, each with an hourglass, the name and address (or just the address), and the badge in the Sharing page's tones. The count reads "1/2 seats assigned · 1 saved". When every seat is held or saved, **Me**, the buttons and the email field go, as they do when the seats are full.
  - *As built:* **✕** withdraws a request (the same call as **Remove**) or cancels an invitation, then the card reads its seats again. Staff pages show the rows without **✕**: only the person who pays calls an offer off.
- [x] **Sharing:** an **Invited** row gets **Remove**, which cancels the invitation (OQ-56). **Remove**'s confirm says what happens to seats (OQ-55): "Stop sharing with Kit Williams? They keep any seat they hold now. You can ask again later."
  - *As built:* each row's confirm fits it:
    - **Sharing:** the line above.
    - **Waiting for them:** "Stop sharing with Kit Williams? The seat saved for them is free again. You can ask again later."
    - **Invited:** **Cancel the invitation?**, "Cancel the invitation to `kit@example.com`? The seat saved for them is free again."
    - **People who share with you:** "Stop sharing with Thomas Potthast? You keep any seat you hold now. You can ask again later."
    - The seat sentence is left out when the request or invitation names no seat.
  - *As built:* the seat line on a request or invitation reads "A seat saved on your …" in place of "Offered a seat on your …".
- [x] The banner and **Waiting for you** read "Mason Bendixen is sharing their Knotty Yoga Gold Couple's Membership with you. Accept to start using it."
  - *As built:* a request with no seat still reads "… wants to share with you."
- [x] Specs for each, plus mock and network methods with `ServerAccess.mock.spec.ts` cases.
  - *As built:* the mock saves seats, looks people up and cancels invitations as the server does, with the server's sentences, so `ng serve -c local` behaves the same. Accepting while a switch waits now answers as the server does, too.

### 4.11 Ship it *(added in v0.15)*
- [x] Mutation check: a saved seat not counted; the lookup answering for someone else's membership; addresses stored as typed again.
  - *As built:* each mutation was put in, built and run on Linux against the sharing suites (honuware's people and sign-in suites for the last), then taken out. Every one failed tests:
    - **A saved seat not counted**, for inviting and for staff assigning: 4 tests, among them `ARequestSavesTheSeatForThem`, `ASavedSeatFollowsAnUpgrade` and `FindPersonForSeatSaysWhoseSeatIsSaved`. The staff-assigning half on its own: 2.
    - **Someone other than the payer let through**, which is what lets the lookup answer for someone else's membership: 4 tests, among them the lookup's own `FindPersonForSeatRefusesLikeInviteToSeat` and the endpoint's `PostFindPersonNotThePayer`.
    - **A booking's "for someone else" address stored as typed:** 2 tests, `IntendedForEmailIgnoresCapitals` and `AcceptRequestTransfersABookingTypedWithCapitals`.
    - **Accounts stored as typed** (honuware's `AddPerson` and `UpdatePerson`): 4 tests, among them `AddPersonStoresTheAddressLowerCasedAndTrimmed` and `LoginIgnoresCapitalsAndSpacesInTheAddress`.
- [x] Gates: honuware on Windows and Linux; knottyyoga on Windows and Linux; CommunityFinder on Linux against the local honuware; Angular on Windows and Linux.
  - *As built:*
    - honuware, with 4.8: **1,975 passed on Windows and 1,975 on Linux**, up from 1,949.
    - knottyyoga on the pinned honuware: **5,832 passed on Windows and 5,832 on Linux**, up from 5,798. All four programs built on Linux. On Windows your running server held its program, so the rest were built by name and the server was linked to a spare copy, which linked cleanly.
    - knottyyoga against the local honuware, with 4.8: **5,858 passed** on Linux. The extra 26 are honuware's own tests that aren't in the pin yet.
    - CommunityFinder against the local honuware: **2,579 passed** on Linux.
    - Angular `ui/`: **4,441 passed on Windows and 4,441 on Linux**, up from 4,415. `ng build` and lint are clean.
- [x] The walkthrough, *Testing Phase 4 locally*, updated for 4.8–4.10.
  - *As built:* Part A picks Kit by name as the address is typed and sees the saved seat. Part B signs Kit in with capitals and reads the new banner. Part D mistypes an address, cancels it from **Sharing**, then invites the right one. Part E's confirm says Kit keeps any seat.

---

# Phase 5 — The newcomer's path

T1–T4, T27, G1, G7 and G13–G16.

### 5.1 Intro workshops *(endpoints + ui)*
- [x] `visible_event_sessions` returns `product_code` (through its `KeyValueTable` conversion). Endpoint test.
  - *As built:* it already did. The session reader joins the product and returns its code, and `visible_event_sessions_test` already checked it. Two tests were added: `EventSessionHelperTest.SessionsCarryTheProductCode` covers all three session queries, and `SchedulingKeyValueTableTest.EventSessionCarriesTheProductCode` covers the conversion.
- [x] **Events** filters to intro workshops with `?type=intro` (product code `intro-workshop`). The heading reads **Intro Workshops**, with **See all events**.
  - *As built:* the page filters the list it already loads, so there's no new endpoint. The "what's on" highlight above the list is hidden in the intro view, and paging starts over when the view changes.
- [x] When none is scheduled: "No intro workshop is on the calendar right now. **Email us** and we'll set one up." **Email us** is a `mailto:` to the studio's contact address from `site_info`. Which slot holds that address is to verify.
  - *As built:* the slot is `site_contact_email`, set in **Site Theme ▸ Contact email**. The ordinary Events empty state is unchanged. A blank database schedules no intro workshop, so this is what the intro view shows until one is added.
- [x] Every intro-workshop link points at the filtered list:
  - Getting Started's first step
  - the About block that says "Please come to our next intro workshop"
  - the new home call to action for visitors who aren't members: "**New here? Start with an intro workshop**"
  - My Membership's "Not sure yet? **Try an intro workshop**" (3.3), which opens all of **Upcoming Events** until this lands
  - *As built:*
    - **Getting Started:** with 5.3's new order, the intro workshop is step 2, with **See intro workshops**.
    - **About:** that block's button is now **Find an intro workshop**. Our Location stays in the About menu.
    - **Home:** the call to action is a line inside the Get Started band, which only visitors and non-members see. It isn't a new row, because a new row would flip the photo sides of every feature row below it. The band's own sentence dropped its "New here?", so the words don't appear twice.
    - **My Membership:** now opens the intro view.
  - *As built, a fix this needed:* a link stored as text, such as `/events?type=intro` in a home row or a Getting Started step, lost its `?type=intro`: Angular escapes a `?` in a plain link. A new `routeLink` pipe reads the stored link as an address, query and all. Home features, banners and the Getting Started buttons use it.
- [x] Specs: the filter, both empty states, and each link's target.

### 5.2 Memberships *(business_logic/payment + endpoints + ui)*
- [x] **What each tier includes, from the data:** `CatalogHelper` lists, for each membership product, the classes its granted permission opens. The data is the classes' requirement groups (the `ClassAccessHelper` rules), with "needs instructor approval" when a skill is also required. It goes on the catalog response.
  - Tests through `ClassAccessHelper::CheckAccess`, against the seeded rules: Silver lists only Beginner Knotty Yoga; Gold lists all six, three marked approval.
  - *As built:* the list is `ClassAccessHelper::ClassesOpenedByPermission`, in scheduling, not `CatalogHelper`. Scheduling already depends on the payment code, so payment calling back into scheduling would be a cycle. The catalog endpoint attaches it instead: each membership carries `grants_permission_id` and `included_classes`, each with the class's id, name and whether it needs approval.
    - A permission that implies another opens that one's classes too, as at the door. Retired classes and series are left out, since a series is bought on its own.
    - Tests:
      - `ClassAccessHelperTest.ClassesOpenedByPermissionFollowsTheRules` and `…FollowsImplications`.
      - `SeedAppDataTest.EachTierListsTheClassesItsMembersCanAttend`. Silver lists Beginner Knotty Yoga. Gold lists six: Handstands, Aerial Rope and Intermediate Partner Acro marked approval. Every listed class is then checked through `CheckAccess`, for a member of each tier with and without the skills.
      - `CatalogProductsTest.MembershipsListTheClassesTheirTierIncludes`, signed out.
- [x] **One / Two / Family** (T2; OQ-15, option A): two cards, **Silver** and **Gold**, with the size choice as radio buttons inside each card (the sketch in OQ-15).
  - The sizes come from the products, grouped by the permission they grant and by `seats_default`, so a new size needs no code.
  - Each size shows its price and saving: "Couple — $300/month ($150 each, save $50 a person)".
  - Silver has no Family size, so its card shows two.
  - **Subscribe** opens the chosen product.
  - *As built:*
    - **Card names:** each card is named after its smallest size: **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**.
    - **Sizes:** they read **Just me**, **Couple** and **Family (3)**, as in the sketch. Family's amounts are shown to the cent: "$133.33 each, save $66.67 a person".
    - **Members:** as in 3.3, a member's own size reads **Manage** and any other reads **Switch to this**, with the radio choosing which.
    - **The choice:** each card keeps its own choice.
    - **Products without a permission:** a product that grants none stays a card of its own, as before.
- [x] **Silver vs Gold:** under the cards, a comparison of the included classes from the line above (✓, ✓ with approval, —).
  - *As built:* **What each membership includes**, on both Memberships pages. The key reads "With approval: an instructor approves you for the class first." Each mark also has words for screen readers.
- [x] **The tier descriptions are Mason's** (OQ-9). In the seed they go on every product of the tier:
  - **Silver:** "Our introductory membership, with a selection of our most beginner-friendly and accessible classes. Start here until your instructors suggest moving on to Gold and you feel ready. Part of acrobatics is learning the terminology and body positions, and learning to move and organize yourself in a new way. These classes are the foundation for aerial, partner acro and handstand training."
  - **Gold:** "More advanced classes that also bring in elements of circus acrobatics, plus our specialty classes in handstands, aerial and partner acrobatics."
  - Seed test through the catalog reader.
  - Approved as written here (OQ-9).
  - *As built:* `SeedAppDataTest.EveryMembershipCarriesItsTiersDescription`, through the catalog. Like every seed change in this phase (the About button, the Get Started steps, the members-only Upcoming classes row), it reaches only a database created fresh. Production gets them with the reinstall (D8), so there's no migration, and 0017 and 0018 stay with 6.4. On a database you keep, edit them in **Manage Products** and **Page Content**.
- [x] **"Browse bookable services →"** comes off Memberships (G13).
- [x] **Look before you sign up** (G14; OQ-14, option A): the subscribe page opens signed out.
  - The route's sign-in guard comes off (`shop.routes.ts:20`).
  - Signed out, the page shows the tier, the size and both start choices with their amounts, from 2.3's `start_options` (which answers signed out).
  - Where the card form would be, it says **Sign in or create an account to continue**. Either one returns to this page with the size and start choice kept (4.5).
  - *As built:*
    - **Size:** the size has its own line under the price: **Size**, then **Just me**, **Couple** or **Family (3)**.
    - **Sign in and Create an account:** both buttons carry a return address with the product and `?start=` the choice made. The page starts on that choice when you come back.
    - **The membership summary:** signed out, the page doesn't ask for it, because a refusal would send the visitor to **Log In** before they'd seen anything.
    - **Other pages:** checkout and the booking pages still need sign-in first.
- [x] Specs: the size choice with its prices and savings, Silver without Family, the comparison, the signed-out subscribe page with its amounts, and the return with the choices kept.

### 5.3 Getting Started: look first, commit last *(seed + Page Content + ui)*
- [x] **New step order** (seed; OQ-8, decided):
  1. What to expect
  2. Try an intro workshop
  3. Find the classes for you
  4. Meet the instructors
  5. Pick a membership
  6. Create your account and plan your week

  Check-in, workshops and notifications move out of the steps, to the end of step 6 and to My Account.
  - *As built:* each step's button, in order:
    1. **See All Classes**
    2. **See intro workshops**
    3. **See the class schedule**
    4. **Meet the instructors**
    5. **Compare memberships**, to Memberships
    6. **Plan my week**, to My Weekly Plan

    No step is hidden when signed in. Step 6's body ends on check-in at the door, workshops booked on their own pages, and **My Account ▸ Notifications**.
  - *A note, not a question:* the bodies of steps 3, 4 and 6 are new wording, written to fit the new order. They're in the seed and editable in **Page Content**.
- [x] **What to expect** is the new-student FAQ (G7), from Mason's text (OQ-9).
  - Each class's own requirements stay on its class page; this step links to **All Classes** for them.
  - It is a step body in Markdown; to verify that the steps render Markdown. **Contact us** is a `mailto:` link to the studio's address (5.1).
  - The page text, approved (OQ-9): your wording, split under three headings.
  - *As built:* the steps didn't render Markdown; they do now, so any step can use it. The address isn't stored twice: the body says `{contact_email}`, and the page puts in the studio's contact address from **Site Theme**.

  > **Is Knotty Yoga right for me?**
  > Knotty Yoga is physically rigorous. You'll keep up best if you're reasonably fit and free of significant injuries; carrying a lot of extra weight makes classes hard to keep up with. If that describes you, **contact us** about one-on-one training to get started.
  >
  > **What to wear**
  > Fitted gym clothes that aren't baggy, so nothing catches on the equipment: tights, leggings or sweatpants (grippy cotton is best) and a fitted T-shirt or tank top. Men: snug underwear that keeps things in place. No watches, metal, zippers or jewelry.
  >
  > **What to bring**
  > A water bottle (strongly encouraged). You don't need a yoga mat: our floors are padded, with good traction.
- [x] Each step gets an `id` anchor. **Get started** links land at the top (10.1 fixes the cause).
  - *As built:* the anchor is the title in lower case with hyphens, such as `what-to-expect` and `try-an-intro-workshop`. Editing a title in Page Content changes its anchor.
- [x] Seed tests through the Getting Started reader: order, titles, links.
  - *As built:* `CreateDatabaseTest.SeededGetStartedStepsLookFirstAndCommitLast`, through the reader `/api/getting_started_steps` serves. The Angular specs check the Markdown headings, the contact link, the anchors and each button's address.

### 5.4 My Account by what people come to do *(endpoints + ui)*
- [x] **The membership card comes first.**
  - A member sees the tier, a status badge, the dates (G15) and **Manage membership**.
  - Someone without a membership sees "You don't have a membership yet", with **Choose a membership** and **Try an intro workshop**.
  - *As built:*
    - **What it lists:** every membership you pay for, with My Membership's own badge (**Active**, **Past due** or "Ends Dec 31, 2026") and dates. Then every one you're on, with "Shared by" and the payer's name, and no dates, since those are the payer's.
    - **Where it goes:** **Manage membership** opens My Membership, and **Choose a membership** opens Memberships.
    - **The old label:** the membership name under **Welcome** is gone, because the card says it.
    - **No flash:** the card waits for the answer, so a member never sees "You don't have a membership yet" flash past. If the answer fails, there's no card.
    - **Dates:** the page now opens once the studio's time zone is known, like My Membership.
- [x] **The tiles in four groups,** in this order (no longer alphabetical):

  | Group | Tiles |
  |---|---|
  | **Classes** | My Weekly Plan, Today's Classes, My Bookings, Workshops & Series, Attendance History |
  | **Membership & payments** | My Membership, Purchase History, Saved Cards, Vouchers & Credits |
  | **People** | Sharing, Favorite Instructors |
  | **Profile & settings** | User Information, Change Password, Notifications, My Skills |

  - *As built:* each group has a heading, and the tiles keep their ids. Favorite Instructors' description now reads "Instructors you follow and their next classes".
- [x] The **My Schedule** tile becomes **My Weekly Plan**, the name Thomas used and the page's own heading (to verify). It then no longer shares a name with the Our Classes toggle (8.3).
  - *As built:* verified, and it wasn't: the page was headed **My Schedule**, and only its first tab said **My Weekly Plan**. The heading is renamed too. The Our Classes toggle still says **My Schedule** until 6.3.
- [x] **Favorite Instructors** (T27, G16): each card links to the instructor's page and lists their next three classes.
  - The favorites endpoint returns them, from the same reader the instructor page uses, so it's one call, not one per instructor.
  - Endpoint test; spec.
  - *As built:*
    - **Server:** `FavoriteInstructorHelper::GetFavoriteInstructorProfiles` reads each favorite through `InstructorProfileHelper::GetInstructorProfile`, the instructor page's reader, and keeps three classes. `/api/me/favorite_instructors` returns them as `favorites`, next to the `instructor_ids` the heart buttons still use. Each upcoming class now names its class (`class_id`, `class_name`), since an instructor's classes span several.
    - **Tests:** `FavoriteInstructorHelperTest.ProfilesCarryTheNextThreeClasses`, `MeFavoriteInstructorsTest.ListCarriesEachInstructorsNextThreeClasses`, and a class-name check in the instructor profile test.
    - **The page:** it asks once (`getMyFavoriteInstructorCards`). The name and the photo lead to the instructor's page. **Next classes** lists the day and time, and each class name leads to its class page. With none, it says "Nothing on the schedule in the next few weeks."
- [x] Specs: both card states, the group order, and the display names.

### 5.5 No membership, no dead end *(seed + ui)*
- [x] The home page's **Upcoming classes** row gets `hidden_when_not_member` (seed). Non-members see the Get Started band and the intro call to action instead (T3).
  - *As built:* `CreateDatabaseTest.SeededHomePageIsInTheOrderTheDesignAsksFor` checks that it's the only members-only row. The mock does the same. Its no-eligible-classes mode, which the Playwright layout checks use, now seats the person on a shared Gold, so those checks still measure a member with nothing to plan.
- [x] **My Weekly Plan** with no membership: "You need a membership to plan classes", with **Choose a membership** and **Try an intro workshop**. A member who simply has no eligible classes keeps today's message, plus a link to the class pages.
  - *As built:*
    - **One block, two pages:** My Weekly Plan and its **Upcoming** tab show the same block (`app-membership-needed`).
    - **Who counts as a member:** paying for a membership, or holding a seat on someone else's.
    - **A member with nothing to plan:** today's message ends with **See all classes**, to All Classes.
    - **If the membership check fails:** the page treats you as a member, so it never asks a member to buy one.
- [x] The upcoming-classes empty text says the same.
  - *As built:* for a member it now reads "No upcoming classes you're eligible for. Add some from **My Weekly Plan** first, or **see all classes**.", with both as links. It used to say "My Schedule".
- [x] Specs for each state.

### 5.6 Ship it *(added in v0.16)*
- [x] **Gates** (pinned honuware `0512548`, `@honuware/ui` 0.5.0): C++ on Windows and Linux; Angular on Windows and Linux; `ng build`; lint.
  - *As built:*
    - **C++:** 5,869 passed on Windows and 5,869 on Linux, up from 5,858. All four programs built on Linux. On Windows, your running server held its program open, so it was linked to a scratch copy instead.
    - **Angular `ui/`:** 4,537 passed on Windows and 4,537 on Linux, up from 4,441. `ng build` and lint are clean; the six stylesheet-size warnings were already there.
    - **Playwright:** `layout/empty-states.spec.ts` passed at the phone sizes. The strict audit passed 202 of 202 at all seven sizes, on every public page and on the subscribe, My Account, Favorite Instructors and My Weekly Plan pages.
    - **A fix to the audit itself:** its overlap check flagged the Upcoming tab's new sentence. When **My Weekly Plan** wraps, the link's outer box spans two lines and takes in **see all classes**, though nothing is drawn over it. The check now measures each line of a link. The self-test has the case, and it fails against the old check.
- [x] The walkthrough, *Testing Phase 5 locally*, below.
  - No mutation check this time: none of Phase 5 guards money or access. The door rules 5.2 lists are read from the same rows the door checks, and `EachTierListsTheClassesItsMembersCanAttend` tries every listed class at the door.

#### Testing Phase 5 locally
Use two windows: a private one for a visitor who becomes Kit, and an ordinary one for Mason (Parts E, F and I). The one charge goes to Square's sandbox, so no real money moves. *(v0.17: updated for 5.7–5.10 and 5.13. Part F is new; the old F, G and H are now G, H and I.)*

**Setting up**
1. **Server build.** A normal **x64-Debug** build. Stop the server first: a program that's running can't be rebuilt. It's still pinned to honuware `0512548`, and `ui\` is still on `@honuware/ui` **0.5.0**.
2. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings pass `--recreate_database`. A fresh database is the only way to see this phase's new text: the tier descriptions, the About button, the six Get Started steps, and the Upcoming classes row for members only. Everyone starts with no membership and no favorites.
3. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`. No mail is needed.

**Part A: a visitor finds the intro workshops (5.1, 5.5).** The private window, not signed in.
1. Open the home page.
   - Expect: no **Upcoming classes** row; the page opens on the big photo.
   - Further down, the **Get Started** band: "The Get Started guide walks through your first visit, memberships and how classes work.", **Show me how**, and under it "New here? **Try an intro workshop**".
   - Nothing should look different from before in the type: the headings are still Barlow and the text Roboto, now loaded only from the studio's own fonts, the **Fonts** card under **Admin ▸ Manage Products** (5.13).
2. Click **Try an intro workshop**.
   - Expect: the heading **Intro Workshop** (the product's name), with **See all events** beside it, and no **Series & workshops coming up**.
   - "No Intro Workshop is on the calendar right now. **Email us** and we'll set one up." A blank database schedules none.
   - Clicking **Email us** starts an email to the studio's contact address (Site Theme's **Contact email**). Close it without sending.
3. Click **See all events**.
   - Expect: the heading **Upcoming Events**, and no **See all events**.
4. **About ▸ About Knotty Yoga**. Find the block that ends "Please come to our next intro workshop."
   - Expect: its button reads **Find an intro workshop**. Clicking it opens **Intro Workshop**.

**Part B: Get Started (5.3).** Still not signed in.
1. Click **Get Started** in the header.
   - Expect six numbered steps, in this order, each with its button:
     1. **What to expect**, with **See All Classes**
     2. **Try an intro workshop**, with **See intro workshops**
     3. **Find the classes for you**, with **See the class schedule**
     4. **Meet the instructors**, with **Meet the instructors**
     5. **Pick a membership**, with **Compare memberships**
     6. **Create your account and plan your week**, with **Plan my week**
   - Step 1 has three headings: **Is Knotty Yoga right for me?**, **What to wear** and **What to bring**, each over your text. "contact us", in the first, is a link.
   - Step 6 ends on check-in at the door, workshops booked on their own pages, and "My Account ▸ Notifications".
2. Click **contact us**.
   - Expect: an email to the same address as **Email us**. Close it.
3. Click **See intro workshops**.
   - Expect: **Intro Workshop**. Go back.
4. At the bottom of the page:
   - Expect: "Still not sure where to start? Ask us. Our email address is at the bottom of every page." No mention of intro workshops, and no link: the address is the one under **Email:** in the footer just below.
5. Click **Compare memberships**.
   - Expect: **Memberships**, where Part C starts.

**Part C: Memberships before an account (5.2).** Still not signed in.
1. On **Memberships**:
   - Expect two cards, **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**. Silver's text begins "Our introductory membership", and Gold's "More advanced classes".
   - Silver: **Just me** at \$160/month, already chosen, and **Couple** at \$240/month, with "\$120 each, save \$40 a person". No Family.
   - Gold: **Just me** at \$200/month; **Couple** at \$300/month, with "\$150 each, save \$50 a person"; **Family (3)** at \$400/month, with "\$133.33 each, save \$66.67 a person".
   - No "Browse bookable services →".
   - On the Gold card, choose **Couple**. Expect: the card's name changes to **Knotty Yoga Gold Couple's Membership** (5.8: the card is the chosen size's product). Choose **Family (3)**: **Knotty Yoga Gold Family Membership**. Choose **Just me** again: **Knotty Yoga Gold Membership**.
2. Under the cards, **What each membership includes**, with a column for each card:
   - **Beginner Knotty Yoga** and **Beginner Partner Acro**: ✓ under both (5.7).
   - **Knotty Yoga**: — under Silver, ✓ under Gold.
   - **Handstands**, **Aerial Rope** and **Intermediate Partner Acro**: — under Silver, and ✓ "with approval" under Gold.
   - Under the table: "With approval: an instructor approves you for the class first."
3. On the Gold card, choose **Couple**, then click **Subscribe**.
   - Expect: **Subscribe to Knotty Yoga Gold Couple's Membership**. Under **Membership Details**: \$300.00/mo, **Size** **Couple**, and Gold's text.
   - Under **When to Start**: **Start today**, with today's part-month amount then "\$300.00 on the 1st of each month", and **Start on** the 1st of next month, with "Nothing today."
   - Then "Sign in or create an account to continue", with **Sign in** and **Create an account**. There's no **Payment Method** and no subscribe button.
4. Choose **Start on** (the 1st), then click **Sign in**. Sign in as Kit: the address from Phase 4's Part B, password `kit`.
   - Expect: back on **Subscribe to Knotty Yoga Gold Couple's Membership**, with **Size** still **Couple** and **Start on** still chosen.
   - **Payment Method** shows now, and the button reads **Subscribe**, since nothing is charged today. Don't press it.

**Part D: Kit without a membership (5.4, 5.5).** Kit, in the private window.
1. Open the menu under your name and click **Profile**.
   - Expect, under **Welcome, Kit**: a card saying "You don't have a membership yet", with **Choose a membership** and **Try an intro workshop**.
   - Then the tiles in four groups, each under its heading:
     - **Classes**: My Weekly Plan, Today's Classes, My Bookings, Workshops & Series, Attendance History
     - **Membership & payments**: My Membership, Purchase History, Saved Cards, Vouchers & Credits
     - **People**: Sharing, Favorite Instructors ("Instructors you follow and their next classes")
     - **Profile & settings**: User Information, Change Password, Notifications, My Skills
   - There's no **My Schedule** tile.
2. Click **Try an intro workshop**, then go back. Click **Choose a membership**, then go back.
   - Expect: **Intro Workshop**, then **Memberships**.
3. Click **My Weekly Plan**.
   - Expect: the page heading **My Weekly Plan**. Under the **My Weekly Plan** tab, no classes; instead, "You need a membership to plan classes", with **Choose a membership** and **Try an intro workshop**.
4. Click the **Upcoming** tab.
   - Expect: the same block.
5. Go to the home page.
   - Expect: still no **Upcoming classes** row. The **Get Started** band now reads "Not sure what to do next? The Get Started guide walks through booking, memberships and planning your week.", with **Show me how** and "New here? **Try an intro workshop**".

**Part E: an intro workshop on the calendar (5.1).** Mason, in the ordinary window, then Kit.
1. Sign in as Mason, password `pass`. Go to **Admin ▸ Manage Products** and open the **Event Sessions** card. Click **Create Event Session**.
2. For **Product**, choose **Intro Workshop**.
3. Under **Time & Scheduling**, click the clock at the end of **Start Time** (5.10).
   - Expect: a list of times a quarter hour apart, not a box to type in. Choose **6:00 PM**.
   - Expect: **End Time** changes from 11:00 AM to **7:00 PM** by itself, an hour after the start (5.14).
4. Click the clock at the end of **End Time**.
   - Expect: the list starts at **6:15 PM**, so you can still pick a shorter or longer session. Choose **7:00 PM**.
5. Pick a **Date** in the next week. Leave the rest as it is and click **Create Session**.
   - Expect: back on **Event Sessions**, with the new session listed.
6. Kit, in the private window: on the home page, click **Try an intro workshop**.
   - Expect: under **Intro Workshop**, a card for **Intro Workshop** on the day you chose, at 6:00 PM. The "No Intro Workshop…" line is gone.
7. Click **See all events**.
   - Expect: the same card under **Upcoming Events**.

**Part F: the studio's own words (5.8, 5.9).** Mason in the ordinary window, Kit (still without a membership) in the private one.
1. Mason: go to **Admin ▸ Manage Products** and open the **Products** card. Click **Knotty Yoga Gold Couple's Membership**.
   - Expect: **Size Label** reads "Couple", with the hint "What the Memberships page calls this size, such as Couple. Blank: the product's name."
2. Change **Size Label** to `Two of us`. At the end of **Description**, add ` For two who train together.` Click **Save Changes**.
3. Kit: click **Memberships**.
   - Expect: Gold's sizes read **Just me**, **Two of us** and **Family (3)**.
   - Choose **Two of us**. Expect: the card's name is **Knotty Yoga Gold Couple's Membership**, and its text ends "For two who train together." Choose **Just me**: the name and the text go back.
4. Mason: back on **Knotty Yoga Gold Couple's Membership**, set **Size Label** back to `Couple`, take the added sentence out of **Description**, and click **Save Changes**.
5. Mason: go to **Admin ▸ Manage Products** and open the **Page Content** card. Under **Home sections**, click the pencil beside **Get Started banner**.
   - Expect: **Link route** `/events?product=intro-workshop`, with the hint "Also shown on My Account, My Membership and My Weekly Plan to people without a membership. Leave either blank for no link.", and **Link label** "Try an intro workshop". No **Body** field: the band writes its own words.
6. Change **Link route** to `/shop` and **Link label** to `See our memberships`. Click **Save**.
7. Kit: reload the page, then Menu ▸ **Profile**.
   - Expect: **Choose a membership** and **See our memberships**. Clicking **See our memberships** opens **Memberships**.
   - **My Weekly Plan** shows the same two buttons, and the home page's band ends "New here? **See our memberships**".
8. Mason: open **Get Started banner** again, clear **Link label**, and click **Save**. Kit: reload **Profile**.
   - Expect: only **Choose a membership**. The home page's band has no "New here?" line.
9. Mason: put it back. **Link route** `/events?product=intro-workshop`, **Link label** `Try an intro workshop`, **Save**.

**Part G: Kit becomes a member (5.2, 5.4, 5.5).** Kit.
1. Click **Memberships**. On the Gold card, choose **Couple** and click **Subscribe**.
   - Expect: no sign-in card this time, since Kit is signed in. **Payment Method** shows straight away.
2. Leave **Start today** chosen. Add the card as in Phase 4's Part A, step 3, then click **Subscribe & pay**.
   - Expect: **Membership Created!** Leave the second seat for Part I.
3. Menu ▸ **Profile**.
   - Expect, under **Welcome, Kit**: **Knotty Yoga Gold Couple's Membership**, a green **Active**, and its dates, from today to the month's last day (in December, ending "Dec 31, 2026"). Then **Manage membership**.
   - Click **Manage membership**. Expect: **My Membership**.
4. Menu ▸ **Profile** ▸ **My Weekly Plan**.
   - Expect: this week's classes to tick, including **Beginner Knotty Yoga**, **Knotty Yoga** and **Beginner Partner Acro**. No "You need a membership…".
5. Go to the home page.
   - Expect: the **Upcoming classes** row at the top, and no **Get Started** band.

**Part H: Favorite Instructors (5.4).** Kit.
1. **About ▸ Instructors**. Click the heart (**Add to favorites**) on **Caleb Ault**'s card, then on **Beth Cooper**'s.
2. Menu ▸ **Profile** ▸ **Favorite Instructors**.
   - Expect two cards, each with the photo, the name, the bio and **Next classes**, three lines each, like "Thu, Dec 3, 5:00 PM" then the class.
   - Beth: the next three Wednesdays at 5:00 PM, each **Beginner Knotty Yoga**.
   - Caleb: the next three of Sunday 10:00 AM, Monday 5:00 PM and Thursday 5:00 PM, each **Beginner Knotty Yoga**.
3. Click **Beginner Knotty Yoga** on one of the lines.
   - Expect: that class's page. Go back.
4. Click **Caleb Ault**.
   - Expect: Caleb's instructor page, with the heart filled in. Go back.
5. Click **Remove** on Beth's card.
   - Expect: only Caleb's card is left.

**Part I: a seat on someone else's membership (5.4).** Kit, then Mason.
1. Kit: Menu ▸ **My Membership** ▸ **Details**. In **Seat Assignments**, type Mason's address in **Email address**, and click the **Mason Bendixen** button that appears.
   - Expect: "We've saved Mason Bendixen a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they accept."
2. Mason, in the ordinary window: go to the home page.
   - Expect: "**Kit Williams** is sharing their **Knotty Yoga Gold Couple's Membership** with you." Click **Accept**.
3. Menu ▸ **Profile**.
   - Expect, under **Welcome, Mason**: **Knotty Yoga Gold Couple's Membership**, a green **Active**, and "Shared by Kit Williams", with no dates. Then **Manage membership**.

**What the automated tests cover instead**
- A member with no eligible classes. My Weekly Plan's "No eligible classes yet…" ends with **See all classes**, and the Upcoming tab says "No upcoming classes you're eligible for. Add some from **My Weekly Plan** first, or **see all classes**." No seeded membership gets there.
- A membership check that fails: the plan pages treat you as a member, and My Account shows no card.
- The **Past due** and "Ends …" badges on the My Account card, and a family with someone on a seat.
- Each Get Started step's anchor, and the signed-out subscribe page not asking for the membership summary.
- *(v0.17.1, 5.14)* The end time following a new start in the other four places (room schedules, the walk-in window, and a provider's weekly hours and availability), and the 11:59 PM stop for a late start.
- *(v0.17)* The other time pickers (room schedules, the walk-in window, the digest's send time), a size with no **Size Label** (named by its product, and no **Size** line on the subscribe page), an Events address with an unknown product code, and the newcomer link following a reorder in Page Content.
- *(v0.17, 5.13)* Fonts: the global stylesheet names no typeface; the four former DIN spots and the two monospace ones follow the theme. They're hard to reach by hand (two are load errors), so the specs swap a font role and check that each follows it.

### 5.7 Silver includes Beginner Partner Acro *(seed; Mason, 12/3/2026)*
Mason: "I would like Knotty Yoga Silver to include the beginner partner acro class."
- [x] Seed: **Beginner Partner Acro**'s membership group admits Silver or Gold, described "Silver or Gold membership", like **Beginner Knotty Yoga**.
- [x] Tests through the readers production uses: `SeedAppDataTest.EachTierListsTheClassesItsMembersCanAttend` (Silver lists Beginner Knotty Yoga and Beginner Partner Acro, and a Silver member gets through the door for both), and the members-only rule test.
- [x] Mock catalog: Silver's included classes add Beginner Partner Acro.
- On a database you keep, it's a data edit, not code: **Manage ▸ Class Schedules**, the class's **Requirements**, add Silver to its membership group. The table on **Memberships** follows straight away, since it reads the same rules.

### 5.8 A membership card is its products *(db_schema + migration + payment + ui; Mason, 12/3/2026)*
Mason asked whether the cards and table come from the database or are written for Knotty Yoga: "I really want this site to be generic and not hard coded to knotty yoga." And of the descriptions: "I would like this as part of the product and something that is edited in the product definition."

How 5.2 built them:
- **From the database:**
  - **Grouping:** the cards group the membership products by the permission each grants (its **Entitlement Rule**'s **Granted Permission**), with the sizes ordered by **Default Seats**.
  - **Text and pictures:** each product's name, description, price and image.
  - **The table:** made per tier from the classes' own access rules (`ClassAccessHelper::ClassesOpenedByPermission`): a weekly class is listed when the tier's permission, or one it implies, meets the class's membership group. When the class also needs a skill, it's marked "with approval".
- **Written in code:**
  - **Size words:** "Just me", "Couple" and "Family (N)" were chosen from the seat count.
  - **Description:** the card showed the smallest size's name and description, so editing **Gold Couple's** description changed nothing on the page.

What changes:
- [x] **`products.size_label`** (text, default empty): what the Memberships page calls this size, such as "Couple". Migration **`app/0017_products_size_label`** (`ADD COLUMN IF NOT EXISTS`), so 8.4's are now `0018` and `0019`. Admin metadata: data info and friendly name **Size Label**.
  - *As built:* `ProductsSizeLabelAddsTheColumnAndIsIdempotent` drops the column, applies the migration twice, and reads the label back through `CatalogHelper::GetProduct`. `ProductsSizeLabelHasAdminMetadata` checks both admin rows.
- [x] The catalog carries it (`ProductInfo.sizeLabel`, `size_label` on the product), and **Duplicate** copies it. Tests: the conversion, the catalog reader, the catalog endpoint, the duplicate.
- [x] Seed: **Just me**, **Couple** and **Family (3)** on the five memberships, tested through the catalog reader (`EveryMembershipSizeCarriesItsOwnLabel`).
- [x] **Manage Products ▸ (a membership) ▸ Size Label**, for memberships only, with the hint "What the Memberships page calls this size, such as Couple. Blank: the product's name."
- [x] The card is the chosen size's product: its name, description and image follow the radio button. Each size's label is its **Size Label**, or its name when that's blank. No size words in the code. The table's column headings stay the smallest size's name.
  - **Superseded by Phase 7 (v0.19):** the card no longer follows the chosen size. It's the listing's: its **Title**, **Description** and picture stay put whichever choice is picked, and the comparison's headings are the titles. Each choice shows its own small picture beside its **Option Label** (Phase 6's rename of **Size Label**). See 5.16 and 7.3.
- [x] The subscribe page's **Size** line reads the same label.
  - *As built:* with no label, the line is left out rather than repeating the name the heading already shows.
- [x] Specs: labels from the data, the blank fallback, a label made only of digits (the JSON layer turns those into numbers), the card following the choice, the editor field.

### 5.9 The newcomer link is the studio's *(page_content + seed + ui)*
Phase 5.1 wrote Knotty Yoga's intro workshop into the code: the product code `intro-workshop`, the `?type=intro` view, and "Try an intro workshop" on four pages. Now:
- [x] **Events filters by any event product:** `?product=` its code. The heading is the product's name, with **See all events**. With nothing scheduled, it reads "No *name* is on the calendar right now. **Email us** and we'll set one up." The name comes from the catalog when no session lists it.
  - *As built:* an unknown code, or a catalog that fails, reads "Nothing like that is on the calendar right now." The catalog is asked once, and only on a filtered page.
- [x] **The newcomer link** is the **Get Started banner** row's **Link label** and **Link route**, in **Manage ▸ Page Content ▸ Home**. The row shows those two fields, with the hint "Also shown on My Account, My Membership and My Weekly Plan to people without a membership. Leave either blank for no link."
  - *As built:* saving, deleting or reordering rows updates the link on every page at once, with no reload. A home list that fails to load leaves the link alone.
  - [x] Server: `/api/site_info` gains an app block, `newcomer`, with that `label` and `route`, read from the first Get Started banner row whether or not it's shown. Tests: the reader, and the block through `/api/site_info`.
    - *As built:* `PageContent::LoadNewcomerLink` trims both halves and gives no link when either is blank. The block is registered in `RegisterAllEndpoints` (`web_app.cpp`) with the other app blocks.
  - [x] Where it shows: the band's "New here? …", the My Account card for someone without a membership, My Membership's "Not sure yet? …", and the membership-needed block on My Weekly Plan and its Upcoming tab. With no link, each leaves it out.
    - *As built:* the Get Started page's closing note doesn't use the link after all. Its own steps already carry the intro-workshop button, so the note now reads "Still not sure where to start? Ask us. Our email address is at the bottom of every page." It links nothing: the site footer links the address on every page, and **What to expect** does too. An **Email us** link here was tried first, and the page's one-destination-once test caught it as a third copy.
  - [x] Seed: the banner row's link is **Try an intro workshop** to `/events?product=intro-workshop`, and the Get Started step and About button go to the same address.
  - **A database you keep:** migration 0002 made its Get Started banner row with no link, and D8 means no content migration, so it has no newcomer link until you set one: **Manage ▸ Page Content ▸ Home ▸ Get Started banner**, **Link route** `/events?product=intro-workshop`, **Link label** "Try an intro workshop". Production gets the seed's link with the reinstall.
- [x] The UI loses `INTRO_WORKSHOP_PRODUCT_CODE`, `?type=intro` and every "intro workshop" sentence. (`shared/constants/intro-workshops.ts` is deleted.)
- [x] Specs: the filter by code, the name from the catalog, each link from the setting, and each hidden when blank.

### 5.10 Times use the time picker, dates the date picker *(ui; Mason, 12/3/2026)*
Mason: "Create Event Session under the Time & Scheduling pane does not use the hour editing control that has intelligent dropdowns for time selection. Please fix that and audit the system for other places that edit dates and times that don't use those controls."
- [x] **Create Event Session**: **Start Time** and **End Time** use the time picker, with **End Time**'s choices after **Start Time**. What's sent to the server is unchanged.
  - *As built:* 15-minute steps. **End Time**'s list starts 15 minutes after **Start Time**, and an earlier end typed by hand shows "Pick an end time after the start time". The toggle that works out **End Time** from the product's length still does.
- [x] Every other place that edits a date or a time, found and converted.
  - *As built:* three more pages had their own hour or minute lists:
    - **Room schedules**, Open and Close, in four places: weekly hours, a date's hours, a product's window, and a product's date. 15-minute steps. Close's list starts after Open. An empty or unreadable time says "Enter an open time and a close time." instead of saving.
    - **Check-in ▸ Walk-in**, From and To. Whole hours. To's list starts at From, and To still keeps the whole hour it names.
    - **My Account ▸ Notifications ▸ Send time**. Whole hours, since the server stores an hour.
  - Already right: every other date field uses the date picker, and the class-schedule dialogs already used the time picker. The filters by year, month or day pick a period, not a date, so they stay lists.
  - **Not changed:** booking a service shows a row of the week's days, shaded by availability. It chooses among open days rather than editing a date, so it stays.
  - Shared: `shared/utils/time-of-day.ts` converts between the picker's value and minutes after midnight, and the `timeAfter` pipe sets where a later field's list starts.
- [x] Specs for each: the picker is there, no time box or hour list is left, and what's sent is unchanged.

### 5.11 Still written for Knotty Yoga *(found 12/3/2026; next, before Phase 6)*
Mason, 12/3: "Can we finish 5.11 and 5.17 before moving onto phase 6? I'm afraid they will never get done."

Lines that name the studio in code rather than reading it from the studio's settings. None came from Phase 5. The email bodies were done in the tenancy plan's Phase 4.5, which left the subject lines as a follow-on.
- [x] Email subject lines: `card_expiring_notification.cpp`, `entitlement_expiring_notification.cpp`, `voucher_expiry_notification.cpp`, `weekly_digest_helper.cpp` ("Your week at Knotty Yoga"), `shift_change_requests.cpp` ("Appointment Provider Change - Knotty Yoga"), `mail_check/test_email.cpp`.
  - *As built:* each takes the studio's name from its branding. The three expiry reminders begin with it ("*studio* — …"), and the digest is "Your week at *studio*".
  - The provider-change subject is made by a new `GenerateProviderChangeClientSubject`, beside the email it heads. It has its own test, because the shift-change tests never reach that email.
  - The test helper's test email names the studio in its subject and its heading.
  - Tests: each file's test sets a studio that isn't Knotty Yoga and checks its name is in the subject. The three reminders also check the body is in the studio's font.
- [x] Calendar entry text, "Your booking at Knotty Yoga" and similar: `payment_helper.cpp`, `book_service.cpp`, `cancel_booking.cpp`, `cart_checkout.cpp`, `staff_upgrade_session.cpp`, `attendance_template_helper.cpp`. Also the calendar's `PRODID` (`app_ical_config.h`).
  - *As built:* "Your booking at *studio*", "Your cancelled booking at *studio*", "Updated booking at *studio*" and "Your weekly class at *studio*".
  - `PRODID` is `-//Honuware//Studio Calendar//EN`.
  - **Kept:** the entries' `UID`s still end `@knottyyoga.com`. A calendar app matches an update or a cancellation to the entry it already has by its `UID`, so changing the domain would leave a second copy of every booking already in someone's calendar. `app_ical_config.h` says so.
  - Tests: each file's test uses the studio "Acme Movement Studio" with the body font Barlow. Each checks the calendar's description names Acme, the `PRODID`, that no "Knotty" is left in the entry, and that the email is in Barlow.
- [x] UI: `DEFAULT_SITE_CONFIG` (what shows until the studio's settings load), the cart's storage key `knotty_yoga_cart`, `app.component.ts`'s title, and `index.html`'s `<title>Knotty Yoga Fitness Studio</title>` (the tab's name until the app starts). Not the studio's name but also fixed in code: the footer's "© Copyright *studio* 2020 all rights reserved" year.
  - *As built:* `DEFAULT_SITE_CONFIG` has no name, browser title, logo description, address, email, tagline, social links or membership blurb. Its one sentence, the Get Started intro, now reads "New here? Here is the whole path…", which names nobody.
  - **A blank shows as nothing, not a gap.** Each place that read one of those defaults now copes without it:
    - the footer has no **Address:** or **Email:** row when there's none;
    - About's heading reads "What Makes Us an Amazing Studio?" when there's no name;
    - Upcoming Events leaves off "Email us and we'll set one up." when there's no address;
    - the home page's membership band has no empty paragraph for a missing blurb;
    - the header describes the logo by the studio's name when it wrote no description.
  - The cart is kept under `cart`. The mobile audit reads the same constant, so the two can't drift apart.
  - `app.component.ts`'s `title` is gone: nothing read it. `index.html`'s `<title>` is blank.
  - The tab's name is the studio's browser title, or else its name. It's now written every time the settings change, so clearing **Browser title** no longer leaves the old one in the tab. With neither (the settings failed to load) the tab is blank, not another studio's name.
  - The footer reads "© Copyright *studio* *this year* all rights reserved", as plain text. The name used to be a link to nowhere. With no name it's "© Copyright *this year* all rights reserved".
  - **Kept:** the mock server's `knottyyoga.mock…` storage keys. They exist only in local mock mode, never on a studio's site.
  - Specs: the defaults name no studio; the footer, header, About, Upcoming Events, the home membership band, the cart and the tab title each have a spec for the blank case and for a studio's own value.
- [x] Emails' look *(found in 5.13)*: the 34 templates each set `font-family: Arial, sans-serif` and fixed greys in their own styles. One shared layout would name the studio's body font first, with Arial after, and take the theme's colours.
  - *As built:* `business_logic/mail/mail_layout.h/.cpp`. The **mail look** is a font stack and nine colours, read from the studio's Site Theme: the body font, text, ink, muted text, background, surface, surface tint, border, and the inverse surface and its text for coloured headers.
  - It reads only the ten theme settings it needs, not the 90 or so the site reads. A test proves it gets the same values the site would.
  - The font stack is the studio's body font, then Arial, then the font's generic family, such as `Barlow, Arial, sans-serif`. A name with a space in it is quoted.
  - **A studio with no theme gets exactly the old greys**, so Knotty Yoga's emails look as they did, and stay in Arial until a body font is chosen under **Site Theme ▸ Fonts**.
  - All 31 templates (35 with their variants) start their styles with the shared ones (page, header, content, footer, muted text) and use the look's colours.
  - Status colours stay as they were (green for confirmed, red for cancelled, amber for a warning), because the colour carries the meaning.
  - Tests: `mail_layout_test.cpp`, 14 tests. `every_mail_template_test.cpp` renders all 35 for a made-up studio. It fails on any font that isn't the studio's, on any colour that's neither the studio's nor a listed status colour, and on a hand-set white background, a named colour or an inline colour.
  - Checked by breaking it: with the booking confirmation's details box put back to a fixed `#f7fafc`, the colour test failed, naming the colour and the template ("booking confirmation"). The other 18 tests still passed, since the neutral look uses that same grey. With the template restored, all pass.
  - Not changed: the favourite-instructor and sign-up reminder emails, which have no styles of their own.
- The fix is the same each time: the studio name from `::Mail::LoadTenantBranding`, or a neutral word.
- **Found, left for later:**
  - **The bundled logo and favicon** are Knotty Yoga's. Knotty Yoga hasn't set a logo of its own, so its site relies on them. A box in 10.2 seeds them as Knotty Yoga's own images, after which the bundle's fallback can be neutral.
  - **`main.cpp` sends `Server: Knotty Yoga`** with every response. It's the security review's deliberate opt-in (Phase 3.2), and visitors never see it. When one server hosts several studios, it should be a neutral word. That's a one-line change.
  - **The one honuware email**, `quick_account_welcome_mail.cpp`, is the box in 9.2.
  - **Found by the gates, and older than this phase: on a phone, the staff table on a session card runs past the card.** This is on Staff ▸ My Sessions and Manage ▸ Event Sessions. At 390 px the table needs 358 px and the card has 324 inside its padding, so it sticks out about 34 px past the card and 1 px past the screen. It failed the same way on two more runs.
    - Nothing in this batch touches the card, its styles, the mock's staff rows, the global styles or any dependency, so the bug is already in the committed code. The card was last changed 10/23 (Phase 17 of Finishing website), when this spec passed.
    - **Fixed 12/7/2026 in 14.3**, as proposed below.
    - It's left out of Phase 5 because the usual cure doesn't fit as it stands. Wrapping the table in `.data-table-scroll` pins the table's first column and gives it at least 10rem, and on this card the first column is the **Edit** and **Remove** buttons. The fix I'd make: move the buttons to the last column, as the admin staff page has them, then wrap the table so it scrolls. The attendee table on the same card gets the same treatment.
- [x] Gates *(12/3/2026)*, covering 5.17 too:
  - **C++:** 5,910 passed on Windows and 5,910 on Linux with honuware at its pinned commit (5,884 before). All four programs build on Linux.
  - **Angular:** 4,679 passed on Windows and 4,679 on Linux (4,644 before). What the first run found is just below.
  - **`ng build`** is OK. Its warnings are the old ones: six style-size budgets, and the initial bundle over its 1 MB budget (1.46 MB). None is on a file this touches.
  - **Lint:** clean.
  - **Strict Playwright audit, at seven sizes:** every public page, 167 passed and 1 expected skip (the open-menu check at desktop width). My Membership, both pages: 21 passed. The cart: 14 passed.
  - **Every layout spec**, since the footer is on every page: 385 passed, 2 failed. Both failures are the staff table above.
- [x] What the first Angular run found, fixed:
  - **14 specs counted on the old default name.** The membership line shortens "Knotty Yoga Gold Membership" to "Gold" by leaving off the studio's name. On a live site that name comes from the studio's settings, but these specs had been getting it from the bundle's default. Each now gives its studio's name itself. That's in the specs for the membership line, Memberships, the Shop page, Subscribe and Create Membership.
  - **Two Check-in specs from 5.14 depended on the time of day.** Walk-in **From** and **To** start an hour before now and two hours after. Typing the time a field already holds changes nothing, so one spec failed only in the 7 PM hour (it typed 6:00 PM, then 9:00 PM) and another would have failed in the 1 PM hour. Both now start from fixed times and let each typed time settle before the next. The page itself was right. Check-in is the only page whose times start from the clock.
  - Not changed, and older than 5.11: `page-not-found.component.spec.ts` checks a plain function as if it were a spy, after its test has finished. It logs an error and passes with "no expectations".
- [x] *Testing 5.11 locally*, below.

**How I'll build it** *(defaults; say if any is wrong)*:
- **Subject lines and calendar text:** the studio's name from its branding. Each file's test uses a studio that isn't Knotty Yoga and checks that its name appears and "Knotty Yoga" doesn't.
- **The calendar's `PRODID`** names the software, not the studio: `-//Honuware//Studio Calendar//EN`.
- **The UI:**
  - `DEFAULT_SITE_CONFIG` holds neutral values, with no studio name.
  - The cart's storage key is `cart`. A cart already saved under the old key is dropped. That only matters before release, and nothing's been released yet.
  - The tab's title comes from the studio's settings once they load. Until then, `index.html`'s `<title>` is blank. 9.4 puts the studio's real title in the served page for search engines.
  - The footer shows the current year.
- **Emails' look:**
  - One shared mail layout. It names the studio's body font first, then Arial, and takes the theme's text and border colours.
  - The app's 31 templates (35 font lines) use it.
  - Tests: the layout's own; and one that renders every template and fails on a hard-coded `font-family` or grey.
- **The one honuware email.** `quick_account_welcome_mail.cpp` also sets Arial. Fixing it needs a honuware commit, your push, and a pin bump in both apps, so it's a box in 9.2, the next item that changes honuware's platform code, rather than a loose end.
- **Size:** about two days.
  - Subject lines and calendar text: half a day.
  - UI: a few hours.
  - Mail layout: a day.
  - Gates: the rest.
- **Gates:** C++ and Angular on Windows and Linux, all four programs built, `ng build`, lint. Plus *Testing 5.11 locally*: a booking email and a calendar entry, checked for the studio's name and font.

#### Testing 5.11 locally
One booking, paid through Square's sandbox, so no real money moves. The booking email goes to your own Gmail. Mail works locally once the database helper's launch settings have the Gmail app password (`server/SERVER.md`, *Gmail app password for outgoing mail*).

The booking is an intro workshop, not a massage: booking a massage also emails its provider, and in the seed that's Caleb's real address.

**Setting up**
1. **Server build.** A normal **x64-Debug** build. Stop the server and close the test helper first: a program that's running can't be rebuilt. It's still pinned to honuware `0512548`, and `ui\` is still on `@honuware/ui` **0.5.0**.
2. **Blank database.** Run **knottyyoga_database_helper.exe**. Its launch settings pass `--recreate_database`. Part B changes the studio's name, and a fresh database is the easy way to put it back afterwards.
3. **Start the site.** Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`.

**Part A: the footer and the tab.**
1. Open the home page and scroll to the bottom.
   - Expect: "© Copyright Knotty Yoga 2026 all rights reserved". It said 2020 before. The name is plain text, no longer a link.
   - **Address:** and **Email:** with the studio's address and email, as before.
2. Look at the browser tab.
   - Expect: **Knotty Yoga Fitness Studio**, the seeded **Browser title**.

**Part B: the studio's name and font in a booking email.**
1. Start **knottyyoga_test_helper.exe** and type `set_secret --key=mail_sender_name --value=Sunrise`.
   - Expect: "Secret 'mail_sender_name' set to 'Sunrise'." That's the studio's name. No page edits it yet. It has to be one word, because the test helper splits on spaces.
2. Reload the site.
   - Expect, at the bottom: "© Copyright Sunrise 2026 all rights reserved". The tab still reads **Knotty Yoga Fitness Studio**, since a **Browser title** wins over the name.
3. Sign in as Mason, password `pass`. Go to **Admin ▸ Manage Products** and open the **Site Theme** card. Click the **Fonts** tab.
4. Under **Which font does what**, in **--font-body**, choose **Barlow**. Click **Save this section**.
   - Expect: "Saved. Your site is using these changes now." The site's ordinary text is now Barlow, like its headings.
5. Go to **Admin ▸ Manage Products** and open the **Event Sessions** card. Click **Create Event Session**. For **Product**, choose **Intro Workshop**. Pick a **Date** in the next week, leave the rest as it is, and click **Create Session**.
6. Go to the home page. In the **Get Started** band, click **Try an intro workshop**. On the **Intro Workshop** card, click **Book Now**.
   - Expect: **Book Event**. Under **Payment Details**, **Credit Card** is chosen.
7. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Click **Book and Pay \$9.00**.
   - Expect: **Booking Confirmed!**
8. In your Gmail, open **Booking Confirmation - Intro Workshop**.
   - Expect: it's from **Sunrise**.
   - The text is in Barlow only if your computer has Barlow installed. Most email programs don't download a site's fonts, so it probably looks like Arial, as before. To see what the email asks for, open the **⋮** menu at the top right of the email and click **Show original**. Search the page (Ctrl+F) for `font-family`. Expect `font-family: Barlow, Arial, sans-serif`. Before 5.11 it was `Arial, sans-serif`.
9. Back in the email, download the attachment **booking.ics** and open it in Notepad.
   - Expect: `DESCRIPTION:Your booking at Sunrise`. Before 5.11 it said "Knotty Yoga".
   - `PRODID:-//Honuware//Studio Calendar//EN`.
   - Two lines still say Knotty Yoga, from data rather than code: `LOCATION`, the seeded facility's name, and the `UID`, which ends `@knottyyoga.com` on purpose so entries already in calendars keep matching.
10. Put the name back: close the server and the test helper, and run **knottyyoga_database_helper.exe** again. The test helper can't type "Knotty Yoga", because of the space.

**Part C: a site with no settings shows no one else's.** Without the server, the site has only what's built into it.
1. Stop **knottyyoga_the_server.exe**, leave `ng serve` running, and reload the home page.
   - Expect, at the bottom: "© Copyright 2026 all rights reserved", with no name. No **Address:** or **Email:** rows, no tagline and no social links. Before 5.11 this showed Knotty Yoga's address and email, which every studio would have seen.
   - The tab has no name, so the browser shows the page's address there instead.
   - The logo is still Knotty Yoga's. That's the one exception, until 10.2 seeds it as Knotty Yoga's own image.
2. Start the server again and reload.
   - Expect: the footer's address, email, tagline and social links are back.

**Covered by the automated tests, not by hand:** the other emails' subjects and calendar text; every template using the studio's font and colours (`every_mail_template_test.cpp`); the cart's new storage key; About's "What Makes Us…" heading; Upcoming Events without "Email us"; the home membership band without a blurb; and the logo's description falling back to the studio's name.

### 5.12 Ship it again
- [x] Gates: C++ on Windows and Linux; Angular on Windows and Linux; `ng build`; lint; the strict Playwright audit on the changed pages. They cover 5.13 too.
  - C++ 5,884 on Windows and on pinned Linux, with all programs built on Linux.
  - Angular 4,617 on Windows and on Linux.
  - `ng build` clean apart from the same six style-size budget warnings as before.
  - Lint clean.
  - Strict Playwright audit, 370 passed and 1 skipped (the open-menu check at desktop width, where there is no menu button). Pages audited: every public page, Subscribe, My Account, My Membership, My Schedule, My Events, Notifications, Check-in, Create Event Session, Manage Products, Page Content, Room Schedules, Coupons, Service Providers, Class Tags and Blog Admin.
- [x] *Testing Phase 5 locally* updated for 5.7–5.10 and 5.13.
- [x] A test leak the gates found, fixed. The first Linux Angular run failed two home-page hero specs: each timed out at 5 seconds, and both passed when run alone. The likely cause was the Site Fonts spec in `site-config.service.spec.ts`. It left one of its test stylesheets (`https://ok.test/css`) in the page. The viewport helper behind the hero specs (`acrossViewports`) copies every stylesheet into its frames and waits for each to load, and an address that never answers holds it up. The spec now removes every `link` and `style` it added, whatever the address. After the fix, the full Linux run passed.

### 5.13 Every font is the studio's *(ui; Mason, 12/3/2026; added after 5.12)*
Mason, on seeing `class="din-bold"`: "are you using the site theme fonts? Please check this, add a memory for this, and audit the code base for hard coded font references and replace them with the site font themes."

The `.din` classes were already the theme's fonts. They are the type roles under the names of the first design's typeface: `.din` is the body font, `.din-bold` the heading font and `.din-condensed-bold` the display font, each the family chosen in **Manage ▸ Site Theme ▸ Which font does what**. They keep their names because about 1,600 template lines, and `@honuware/ui`'s own templates, use them. Renaming them needs a library release, not a find-and-replace here. The audit found typefaces written into the code all the same:
- [x] Four stylesheets named a DIN family the site never loads, so the browser fell back to its own font: the bundle-cancel warning in **My Bookings**, the load-error banners in **Check-in** and **Coupons**, and the preference chips in **Service Providers**. All four now use the studio's body font.
- [x] The Markdown editor and the class-tag colour value named monospace themselves. A new `--font-mono` token holds that stack in one place.
- [x] `index.html` loaded Roboto and Barlow from Google for every studio. It's gone: the studio's fonts already load from the **Fonts** card (Site Fonts) before the first page draws. This settles the open item in *Tenant Theming and Branding* (Phase 4B's "Still to do"), which is marked there.
  - A database with no Site Fonts rows (made before 8/13/2026 and never reinstalled) now shows Arial until Roboto and Barlow are added on the **Fonts** card. A fresh database and the production reinstall both seed them.
- [x] The bundled D-DIN files, their `@font-face` rules and the `"Din Bold"` entries in the default stacks are gone. A studio that wants D-DIN can upload it on the **Fonts** card.
- [x] Tailwind's base layer set `html` and `code` from its own font stacks; they now read the tokens.
- [x] Tests: `design-tokens.spec.ts` reads every rule in the global stylesheet and fails on any `font-family` that isn't a role token, or on any `@font-face`. A new helper, `followsFontRole` (`shared/testing/font-role.ts`, with its own spec), swaps a role for a probe font and checks that the element follows. Each of the six fixed components has a spec that uses it.
- **Not done here, the emails:** the server's 34 email templates set `font-family: Arial, sans-serif` (and fixed colours) in their own styles. Most mail programs, Gmail among them, don't load web fonts. The fix is a shared mail layout that names the studio's body font first with Arial after, and takes the theme's colours. That belongs with the 5.11 inventory, not this pass.
- A memory, `feedback_site_theme_fonts.md`, records the rule.

### 5.14 The end time follows the start *(ui; Mason, 12/3/2026; v0.17.1)*
Mason, running Part E: "In create event session, when I chose the start time of 6pm, the end time didn't advance to 6:15pm like the test said. It stayed at 11am. Honestly, I don't love 6:15pm either. I'd rather it by 7pm (one hour). Can you updat the document and this place but also check the other places in the system that have start / end time and make sure that the end time moves to an hour after the start time when the start time is adjusted?"

Why it stayed at 11:00 AM: **Create Event Session** moved **End Time** only while **Lock to N min** was on, which happens only when you arrive from a product's page. Part E's step 4 meant that the End Time *list* starts at 6:15 PM, not that the value moves; it now says both.
- [x] Every form with a start time and an end time now moves the end to **an hour after the new start** whenever the start changes, whether the start moved earlier or later. You can still pick another end afterwards. The end stops at 11:59 PM, so a late start never makes an end that wraps past midnight.
  - **Create Event Session**: **Start Time** moves **End Time**. With **Lock to N min** on, it still uses the product's length instead.
  - **Room schedules**: **Open** moves **Close** in all four forms: weekly hours, a date's hours, a product's window, and a product's date.
  - **Check-in ▸ Walk-in**: **From** moves **To** to the next hour, stopping at 11:00 PM, the last hour **To** offers.
  - **A provider's weekly hours** (Schedule Templates): a day's **Start** moves that day's **End**. Their **End** lists now also start half an hour after **Start**, like everywhere else; they used to start at midnight.
  - **A provider's availability**: **Start Time** moves **End Time**, and the **End Time** list starts after **Start Time** too.
  - Not affected: a class time slot takes a start and a length, so its end already follows. Every other range in the app is dates, not times.
  - On a saved range, like a provider's weekly template being edited, changing **Start** resets **End** to an hour later as well, so pick **End** again after moving **Start**.
- [x] Shared: `endFollowingStart` and `timeOfDayAfter` in `shared/utils/time-of-day.ts`, with the one-hour gap in `END_AFTER_START_MINUTES`. The `timeAfter` pipe now uses `timeOfDayAfter`.
- [x] Specs: Mason's case (a 6:00 PM start shows a 7:00 PM end on screen), a start moved earlier and later, the 11:59 PM stop, the product-length lock, each of the four room-schedule forms, the walk-in's 11:00 PM stop, a provider's weekly hours (only the changed day moves, a saved day too) and availability (what's saved), and the helpers themselves.
- [x] Gates *(12/3/2026)*: Angular 4,639 passed on Windows and 4,639 on Linux (4,617 before, plus 22 new), `ng build` and lint clean. No server change, so the C++ gates (5,884) still stand. I didn't rerun the Playwright audit: only the fields' behaviour changed, not the layout.

### 5.15 The Size Label never reached the page *(ui; Mason, 12/3/2026; v0.17.2)*
Mason, running Part F: "I changed the description and the size but nothing changed after saving changes when I click on Memberships. I went back to the product details for Gold Couple's membership and my changes were saved." Then: "I also have no idea where the size label gets used."

**Where Size Label is used:** it's the words beside each choice on a membership card, and the **Size** line on the subscribe page:

```
┌ Knotty Yoga Gold Membership ───────────┐
│ More advanced classes …                │
│                                        │
│ ● Just me      $200/month              │  ← Gold's Size Label
│ ○ Couple       $300/month              │  ← Gold Couple's Size Label
│     $150 each, save $50 a person       │
│ ○ Family (3)   $400/month              │  ← Gold Family's Size Label
│                                        │
│             [ Subscribe ]              │
└────────────────────────────────────────┘
```

**Why your edit didn't show:**
- **The label:** 5.8 added Size Label to the database, the server, and the stand-in server the automated tests use. It missed one step in the app: the code that copies each field from the real server's reply onto the product. So on a real server, the label never arrived. Each choice was named by its product's full name ("Knotty Yoga Gold Couple's Membership" instead of "Couple"), on Memberships and on the subscribe page's **Size** line. Part C's "Just me, Couple, Family (3)" would have shown the same way. The tests and the layout audit all run on the stand-in, so none of them caught it.
- **The description:** your edit did save, and it did reach the page, but only when **Couple** is the chosen size. 5.8 made the card show the *chosen* size's own name, description and picture, and the card opens on **Just me**. The three Gold sizes carry three copies of the same text, so the page changes only when you pick the size you edited. 5.16 is about that.

- [x] The app now copies `size_label` from the server (`ServerAccessNetwork.getCatalogProducts`).
- [x] New `server-access-network-catalog.spec.ts`: the real server's reply, run through the app's network code. This is the first spec of that call. It covers a label, a label made only of digits, no label, the description, the price, seats, tier, included classes, and the "true"/"false" flags.
- [x] Gates: Angular 4,644 passed on Windows **and** Linux. `ng build` and lint are clean. The only build warnings are style-size budgets on files this checkpoint doesn't touch. Run 12/3, before Mason's checkpoint commit. 5.15 changes no C++.

### 5.16 What ties a membership's sizes together *(decided 12/3/2026: product listings, E; waiting for your go)*
Mason: "Knotty Yoga Gold single, couples, and family are separate products with separate descriptions. Each one has it's own copy for the description so how is a change to one going to work? What is causing them to get aggregated into the same thing? … I'm wondering if we need to add a level of indirection here to have the gold memberships share some kind of root entity with the description and image. It feels like we are trying to link things that have no link in the system." And: "But I don't get how we can have each one of these have it's own description."

*A working section: options and questions, nothing decided. Reply under any question with "Mason-", or argue with an option right where it is. I'll answer under yours with "→" and change the options as we go.*

*→ Decided 12/3: Mason's own option, E (product listings). Options A to D below are kept as the record. The outcome is under* Decided *and* The plan, *near the end of this section.*

**Where we are.**
- The database has five separate membership products. Each has its own name, description, picture, price, seats and **Entitlement Rule**. Nothing in the database says that three of them are "Gold".
- The Memberships page shows two cards, Silver and Gold, by putting together the products that grant the same permission (`groupTiers`). That's the only link, and it's the wrong one. A permission decides which classes you can book, not what belongs on a card.
- With three descriptions and three pictures behind one card, the page has to choose one, and 5.8 made it choose the chosen size's. So an edit shows only while that size is picked, and the card's title changes with the radio button. 5.2 built the grouping; 5.8 made it worse.
- Whichever option we pick, grouping by permission goes.

**The question underneath: what is "Gold"?** There are two ways to read it.
1. **One membership that comes in sizes.** What you sell is Gold. Couple and Family are how many people it covers. Gold has one name, one description, one picture and one set of classes. A size has a head count and a price.
2. **Separate memberships shown side by side.** Gold, Gold Couple's and Gold Family are three things you sell that happen to be related, each fully described on its own.

The page presents reading 1 on top of data built for reading 2. Each option below makes one of the two true.

**A. A tier record above the products.**
- **What it is:** a new **Membership Tier** (name, description, picture, order), and a **Tier** choice on each membership. The card shows the tier. Each size stays a product, with its price, seats, **Size Label** and **Entitlement Rule**.
- **Good:**
  - The link is one you set, and you can see it in Manage Products.
  - Buying, billing, seats, changing membership, sharing and receipts don't change, because they all work on the product, which stays.
- **Weak:**
  - Each size keeps a **Description** and picture of its own that the shop doesn't show. Unless they're hidden or labelled, the confusion you hit comes back.
  - Each size still says which classes it opens, so two sizes of one tier could disagree.
- **Size:** about a day and a half.

**A2. A tier that also decides what you get.**
- **What it is:** A, but the permission (which classes) moves from each size's **Entitlement Rule** to the tier. The tier is *what you get*: the classes, the words, the picture. A size is *how many people, and what it costs*.
- **Good:**
  - Reading 1 for everything a customer sees, without changing how memberships are bought and billed.
  - The sizes can't disagree about classes.
  - A size in a tier has no description or picture of its own, so nothing is hidden.
  - The comparison table is per tier by construction.
- **Weak:** the code that reads the permission off a size's **Entitlement Rule** reads it through the tier instead. That's the server's entitlement-rule queries (the class access check is one), the catalog, and memberships (granting and changing). More server work and tests than A.
- **Size:** about two days.

**B. One product, with the sizes as its options.**
- **What it is:** Gold becomes one product, with Just me, Couple and Family as its options, the way Massage has 60- and 90-minute options.
- **Good:** reading 1 exactly. One name, one description, one picture and one set of classes, because there is only one product. Nothing to link.
- **Weak:**
  - Options were built for services (a length and a buffer). They have no seats and open no classes.
  - A membership, its seats and its charges record only the product today, not an option. Every membership feature from Phases 2–4 would need to learn about the option: buying, billing, changing size (which becomes changing option within one product), seats, sharing and receipts.
  - Existing memberships would need converting.
- **Size:** several days, plus a retest of most of Phases 2–4.

**C. No grouping: every membership is its own card.**
- **What it is:** five cards, each with its own name, description and picture.
- **Good:** completely honest to today's data. Nothing to build except removing the grouping, and every edit shows where you'd expect.
- **Weak:**
  - It undoes what Thomas asked for in OQ-15: fewer cards, and the saving said out loud.
  - "Save \$50 a person" has to know what Couple is compared with, and that's a link again.
- **Size:** half a day. It could be the stop-gap for release if A, A2 or B waits.

**D. A general product group.**
- **What it is:** A, but for any products, not just memberships: class packs of 5, 10 and 20, a workshop series, gift amounts. Memberships would be the first use.
- **Good:** one way to say "the same thing in different sizes" across the whole shop, which suits a platform.
- **Weak:**
  - It's wider than today's need, and other shop pages would each need a design to use it.
  - OQ-19 (product categories) found nothing to build yet.
- **Size:** A's, under a general name, growing later.

**Ruled out:**
- **The smallest size acting as the tier**, with the others pointing at it. Editing Gold's "Just me" would change the Couple and Family cards: the same hidden link, one level up.
- **The permission carrying the card's words.** Permissions are about access, and they're shared with seat holders and classes.

**Side by side:**

|                                      | A                 | A2                             | B                    | C              |
| ------------------------------------ | ----------------- | ------------------------------ | -------------------- | -------------- |
| The card's title and words come from | the tier          | the tier                       | the one product      | each product   |
| You edit Gold's words                | once, on the tier | once, on the tier              | once, on the product | on each card   |
| Sizes can disagree about classes     | yes               | no                             | no                   | separate cards |
| Billing, seats and sharing change    | no                | where they find the permission | throughout           | no             |
| Rough size                           | 1.5 days          | 2 days                         | several days         | half a day     |

**My lean: A2.** It makes reading 1 true wherever the studio or a customer looks: Gold has one name, one description, one picture and one set of classes. And it leaves buying, billing and sharing alone, because each size stays a product. B is the purest model, but it rebuilds Phases 2–4 right before release. If time is the worry: C for the release, then A2.

**Questions for you.**
1. Is Gold one membership in sizes (reading 1), or separate memberships shown together (reading 2)?
   - → Mason (chat): distinct products, so reading 2. See *Mason's idea* below.
2. Should the tier decide which classes you get (A2), or should each size keep deciding (A)?
   - → Each product keeps its own, under his idea.
3. Do you expect other "same thing, different sizes" products soon: class packs, gift amounts? If so, D's more general name is worth choosing now.
   - → Mason's idea covers every product, not just memberships.
4. For the release: build the chosen option first, or ship C and build it after?
5. What should receipts, emails and My Membership call a size? Its own name ("Knotty Yoga Gold Couple's Membership", as now), or the tier plus the size ("Knotty Yoga Gold Membership, Couple")? A and A2 can do either. B would have to be the second.
   - → Its own name: under his idea, the product keeps its name.
6. The card's picture. The seeded pictures are the sizes' laurels: one, two and three people, shared by Silver and Gold, so they show the size, not the tier.
   - **Picture 1:** the tier's own picture at the top of the card, and each size's laurel small, beside its choice. The seed gives the tiers no picture, so a seeded card has just its title.
   - **Picture 2:** only the tier's picture. The laurels go unused on the card.
   - **Picture 3:** the chosen size's laurel at the top, as now. It's the one thing left that changes with the choice.
   - → Superseded by question 10, below.

---

#### Mason's idea: products stay distinct and share their listing *(12/3, in chat)*
Mason: "I don't really love the tier thing. I like the idea of these things staying distinct products but I like the idea of adding a new table that holds image, description, and possibly other things that products refer to. For most things, this will be one to one. For memberships, all the golds, silver, and platinums will share the same product info. But it would be nice to see the table relationships. If we do this, we need to go and modify the overall product design documents since this is a pretty big change."

→ This answers questions 1–3 and 5: the products stay distinct (reading 2), each keeps its own classes, it's for every product rather than just memberships, and receipts keep each product's own name. I call it **E** below, and I like it better than my A2. It puts the link where it belongs: one row of words and a picture, which a product points at on purpose. And it doesn't invent a membership-only concept. "Tier" was also already taken: **Manage ▸ Membership Tiers** is where permissions are marked as customer-facing.

**The tables behind a membership card today**

```mermaid
erDiagram
  PRODUCTS {
    bigint id PK
    string name
    string description
    string kind
    string size_label
    bigint sort_order
  }
  PRODUCT_ENTITLEMENT_RULES {
    bigint product_id FK
    bigint grants_permission_id FK
    bigint seats_default
  }
  PRICE_SCHEDULES {
    bigint id PK
    bigint valid_from_us
    bigint valid_to_us
  }
  PRODUCT_PRICES {
    bigint product_id FK
    bigint price_schedule_id FK
    bigint permission_id FK
    bigint amount_cents
  }
  TABLE_ITEM_PHOTOS {
    string table_name
    bigint table_item_id
    bigint source_photo_id FK
  }
  SOURCE_PHOTOS {
    bigint id PK
  }
  PERMISSIONS {
    bigint id PK
    string name
  }
  PERMISSION_IMPLICATIONS {
    bigint permission_id FK
    bigint implies_permission_id FK
  }
  CLASSES {
    bigint id PK
    string name
    string kind
  }
  CLASS_REQUIREMENT_GROUPS {
    bigint id PK
    bigint class_id FK
  }
  CLASS_REQUIREMENT_GROUP_LITERALS {
    bigint group_id FK
    bigint permission_id FK
    bigint skill_level_id FK
  }
  PRODUCTS ||--o| PRODUCT_ENTITLEMENT_RULES : "product_id"
  PERMISSIONS ||--o{ PRODUCT_ENTITLEMENT_RULES : "grants_permission_id"
  PRODUCTS ||--o{ PRODUCT_PRICES : "product_id"
  PRICE_SCHEDULES ||--o{ PRODUCT_PRICES : "price_schedule_id"
  PERMISSIONS ||--o{ PRODUCT_PRICES : "permission_id"
  PRODUCTS ||--o| TABLE_ITEM_PHOTOS : "table_item_id"
  SOURCE_PHOTOS ||--o{ TABLE_ITEM_PHOTOS : "source_photo_id"
  PERMISSIONS ||--o{ PERMISSION_IMPLICATIONS : "permission_id"
  CLASSES ||--o{ CLASS_REQUIREMENT_GROUPS : "class_id"
  CLASS_REQUIREMENT_GROUPS ||--o{ CLASS_REQUIREMENT_GROUP_LITERALS : "group_id"
  PERMISSIONS ||--o{ CLASS_REQUIREMENT_GROUP_LITERALS : "permission_id"
```

How the catalog (`CatalogHelper::GetCatalog` and `/api/catalog_products`) builds each card, step by step:

| Step | Tables | Joined on | What it gives the card |
| --- | --- | --- | --- |
| 1 | `products` | active, kind `subscription` | name, description, Size Label, order |
| 2 | `price_schedules`, `product_prices` | the schedule valid now; `product_prices.product_id` = the product; a row for a permission you hold, else the row with none | the price |
| 3 | `product_entitlement_rules` | `product_id` = the product | the seats, and the permission it grants |
| 4 | `table_item_photos`, `source_photos` | `table_name` = 'products' and `table_item_id` = the product | the picture |
| 5 | `permission_implications`, `classes`, `class_requirement_groups`, `class_requirement_group_literals` | the granted permission plus everything it implies, checked against each weekly class's requirement groups (a group that needs a skill instead makes it "with approval") | the comparison table |
| signed in | `role_assignments`, `role_permissions`, `entitlement_assignments`, `entitlements`, `product_entitlement_rules`, `permission_implications` | the permissions you hold now | member prices, in step 2 |

**There is no line between the three Gold products.** Nothing in the diagram joins one product to another. The page decides they belong together in the browser: same `grants_permission_id` in step 3 means same card. That's the link you didn't like.

**E, drawn.** A new table, called `product_listings` here until we pick a name (question 7). Every product points at exactly one listing. The class-access tables don't change, so they're left out:

```mermaid
erDiagram
  PRODUCT_LISTINGS {
    bigint id PK
    string title
    string description
  }
  PRODUCTS {
    bigint id PK
    bigint listing_id FK
    string name
    string kind
    string size_label
    bigint sort_order
  }
  PRODUCT_ENTITLEMENT_RULES {
    bigint product_id FK
    bigint grants_permission_id FK
    bigint seats_default
  }
  PRODUCT_PRICES {
    bigint product_id FK
    bigint price_schedule_id FK
    bigint permission_id FK
    bigint amount_cents
  }
  TABLE_ITEM_PHOTOS {
    string table_name
    bigint table_item_id
    bigint source_photo_id FK
  }
  PRODUCT_LISTINGS ||--|{ PRODUCTS : "listing_id"
  PRODUCT_LISTINGS ||--o| TABLE_ITEM_PHOTOS : "table_item_id"
  PRODUCTS ||--o| TABLE_ITEM_PHOTOS : "table_item_id"
  PRODUCTS ||--o| PRODUCT_ENTITLEMENT_RULES : "product_id"
  PRODUCTS ||--o{ PRODUCT_PRICES : "product_id"
```

The seed, as rows:

| `product_listings` id | title | description |
| --- | --- | --- |
| 1 | Intro Workshop | Introduction to partner acrobatics |
| 2 | Massage | Relaxing therapeutic massage |
| 3 | Knotty Yoga Silver Membership | Our introductory membership … |
| 4 | Knotty Yoga Gold Membership | More advanced classes … |
| 5 | Class Drop-In | Per-session drop-in fee for recurring classes |

| `products` code | name | listing | Size Label |
| --- | --- | --- | --- |
| silver-membership | Knotty Yoga Silver Membership | 3 | Just me |
| silver-couples | Knotty Yoga Silver Couple's Membership | 3 | Couple |
| gold-membership | Knotty Yoga Gold Membership | 4 | Just me |
| gold-couples | Knotty Yoga Gold Couple's Membership | 4 | Couple |
| gold-family | Knotty Yoga Gold Family Membership | 4 | Family (3) |
| intro-workshop | Intro Workshop | 1 | |
| massage | Massage | 2 | |
| class-dropin | Class Drop-In | 5 | |

Five memberships point at two listings. Everything else is one to one.

**What moves, and what stays:**
- **Moves to the listing:** the description and the picture, plus the title, if question 8 says yes.
- **Stays on each product:**
  - its name (receipts, emails, My Membership, Seat Assignments);
  - code and kind;
  - price;
  - seats, and the permission it grants;
  - booking rules;
  - Size Label;
  - display order.

→ *Updated after question 10:*
- **The picture doesn't move.** Each product keeps its own, and the listing has one as well. The diagram above now shows both, so a photo row belongs to either a listing or a product (`table_name` says which).
- **Size Label becomes Option Label** (question 11).

**How each page would read it:**
- **Memberships:** one card per listing, with the listing's title, words and picture. Each product pointing at it is a size choice, showing its Size Label and price. Nothing changes when you pick a size, and nothing is grouped by permission.
- **Every other place that shows a description or picture** (Services, Events, the shop, the subscribe page): the product's listing. Each of those products has its own listing, so they look exactly as they do today.
- **Manage Products:** a product's page edits its listing's description and picture right there, as now. When the listing is shared, it says so above the fields: "Shared with Knotty Yoga Gold Couple's Membership and Knotty Yoga Gold Family Membership. A change shows on all three." Beside that: **Use another product's listing** (a product picker) and **Give this product its own**.

**What it costs:**
- **The migration moves data.** It gives every existing product its own listing, copies the description across, and moves the picture onto the listing. That's the table's structure, not seed content, so D8 doesn't rule it out: without it, every product on a migrated database loses its words and picture. A migrated database starts one to one, so its memberships are five cards until you share listings in Manage Products. New installs get the sharing from the seed.
- **Picture addresses.** In about 17 places, the app asks for a product's picture by the product's id. Either:
  - those places ask for the listing's picture instead, with the catalog sending each product's listing id; or
  - the server answers a product's picture with its listing's.

  The first is honest. The second touches fewer places, but it puts knowledge of products inside honuware's general photo code. I lean to the first.

  → *Not needed after question 10.* Products keep their pictures, so those places don't change and the migration moves no pictures. Only the cards that show a listing ask for its picture.
- **The server.** About 14 files read a product's name or description. The name stays, so only the description readers change: the catalog, **Duplicate**, the subscribe page's data and a few others.
- **Design documents.**
  - `Payment Design Document.md`: §5 *Core Entity Relationships* (the diagram) and §7 *Data Model* (`products`, plus the new table).
  - `Product, Event, and Subscription Admin Portal.md`: the product editor.
  - I'll check the rest for product columns when building.
- **Size:** about two and a half days with both gates, plus the design documents.

**More questions, for E:**

7. **The table's name.** `product_listings` (how a product is listed in the shop), `product_details`, `product_content`, or your "product info" (`product_info`)? Whichever it is, the screens use the same words.
   - Mason- I like product_listings
   - → Decided: `product_listings`, shown as **Listing** on screens.
8. **A title on the listing?** The Gold card needs a heading that isn't any one product's name. My suggestion: the listing has a **Title**, and each product keeps its own **Name** for receipts. A blank title shows the product's name, so one-to-one products need nothing new.
   - Mason (chat): "In the proposed product_listings table, what is title? Shouldn't size label be there as well? What is the size label for? The product has seats and the name has plain, couples, family, etc."
   - → See *Title and Size Label*, below question 12.
   - Mason- I understand and like this idea.
   - → Decided.
9. **Does a product's Description move entirely to the listing,** or stay on the product as well? I'd move it, so there's only one place to edit.
	- Mason- Yes, move description to listing.
	- → Decided: the products' **Description** column goes.
10. **The picture:** only on the listing, or can a product have its own that wins (the one-, two- and three-person laurels)? If only the listing: picture 1 or 2 from question 6.
	- Mason- I like the idea of the product and listing each having an image. For most things that have a one to one product : listing connection, they can just use the product image. But for this one, we could have one laurel for the column but then have each radio item have its's one, two, or three laurel thing next to it.
	- → Decided. Products keep their own pictures, and a listing can have one too:
		- A card's picture is the listing's. If the listing has none and only one product uses it, the card shows that product's picture, so one-to-one products need nothing new.
		- On a shared card, each choice shows its product's own small picture: the one-, two- and three-person laurels.
		- The seed gives the Silver and Gold listings a plain laurel: the same wreath without the people.
		- Nothing moves in the migration, and the roughly 17 places that load a product's picture stay as they are.
11. **On Memberships, products that share a listing share a card.** Is that the rule? It's a choice you make in Manage Products, not something inferred from the permission. On Services and Events, sharing a listing wouldn't merge cards. Or should it?
	- Mason- I did feel like the assorted massage options were starting to get a bit busy. It would be nice to have things like early bird, regular, and late night kind of grouped.
	- → Decided. Services groups the same way, in this build: products that share a listing share a card, with a choice for each product. See *Decided*.
	- **Events** stays one card per product.
	- The seed has one Massage product, with three lengths, so nothing in the seed groups on Services. You'd create the early-bird and late-night products and point them at Massage's listing.
	- One consequence: **Size Label** becomes **Option Label**. "Early bird" isn't a size.
12. **What else belongs on the listing?** Some possibilities:
    - a short summary for cards, beside the longer description for the product's own page;
    - a category for grouping the shop (OQ-19);
    - a few highlight lines.
    - Mason- I'm not sure we need anything else at this point.
    - → Decided: **Title**, **Description** and the picture.

**Title and Size Label** *(Mason's questions under 8)*

Both exist only because of the shared card. **Title** is its heading; **Size Label** is each of its rows:

```
┌ Knotty Yoga Gold Membership ─────────────┐   ← the listing's Title
│ More advanced classes …                  │   ← the listing's Description
│                                          │
│ ● Just me      $200/month                │   ← each product's Size Label,
│ ○ Couple       $300/month                │     then its price
│     $150 each, save $50 a person         │   ← from each product's seats
│ ○ Family (3)   $400/month                │
│                                          │
│             [ Subscribe ]                │
└──────────────────────────────────────────┘
```

- **Title.** A shared card needs a heading that belongs to none of its products, and so does its column in the comparison table. Without one, the card borrows a product's name, which is how it ends up saying "Gold Couple's" today. A listing with one product doesn't need a title, because the product's name is the heading. So Manage Products would only show **Title** when a listing is shared.
- **Why Size Label can't go on the listing.** It's the one thing that has to differ between the products sharing a listing. A label on the listing would read the same on all three choices.
- **What Size Label is for.** It gives each choice short words. Without it, each choice shows its product's full name ("Knotty Yoga Gold Couple's Membership \$300/month"), repeating the heading in every row. That's what your server showed, because of the 5.15 bug.
- **You're right that it repeats things.** "Couple" is already in the name, and two people is already in the seats.
  - The seats *are* used on the card, but only for the price per person ("\$150 each, save \$50 a person").
  - 5.2 did make the words from the seats ("Just me", "Couple", "Family (N)"). 5.8 replaced that with Size Label, because those were the code's words, not the studio's.

**Ways to stop the repetition:**
- **Keep Size Label, but only where it's needed.**
  - It shows in Manage Products only when the listing is shared. Left blank, the choice shows the product's name.
  - It works whatever makes the products differ: seats now, or monthly versus yearly later.
- **Make the words from the seats, in neutral terms:** "1 person", "2 people", "3 people".
  - There's no field to fill in, and nothing in it is specific to Knotty Yoga.
  - It can't say "Couple" or "Family".
  - It breaks as soon as two products on a listing have the same seats, like a monthly and a yearly Gold.
- **Show each product's full name on its choice,** with no Size Label.
  - Nothing is stored twice.
  - The card is wordier, and the heading repeats on every row.
- **Build each name from the listing.** A product's name becomes the listing's Title plus its Size Label ("Knotty Yoga Gold Membership, Couple"), on receipts too, so the product stops storing a full name of its own.
  - Nothing is stored twice.
  - The name leaves the product, which works against keeping them distinct products.
  - Every receipt, email and My Membership line changes.

**My lean: the first.** Title and Size Label are the two halves of a shared card, the heading and the rows. Both show up only when a listing is shared, so a one-to-one product never sees either.

13. **Size Label:**
    - keep it, shown only for a shared listing (my lean);
    - make the words from the seat count;
    - show the full names;
    - or build the names from the listing?
    - Mason (chat): "I like the idea of using title for the top level item and the size_label for each radio option. For things like product, we won't show products::name in the membership page but we will definitely show it in the purchase log and for their membership type. This seems like a pretty good plan."
    - → Settled: keep Size Label for each choice. See *Decided* below.

#### Decided *(12/3/2026)*
- **E:** products stay distinct, and every product points at a listing. The listing holds what the shop shows: **Title**, **Description** and the picture. It's one listing per product, except that the sizes of a membership share one.
- **Memberships page:**
  - one card per listing;
  - the heading is the listing's **Title**;
  - each radio choice is a product's **Size Label** and its price;
  - a product's **Name** doesn't appear on this page.
- **A product's Name stays on the product.** It's what purchase history, receipts and emails show, and what names a membership everywhere: My Membership, the Profile card, **Shared with you**, Seat Assignments, and the staff lists.
- **Nothing is grouped by permission** anywhere.
- **Built before release, not after** (question 4). Your words, 12/3: "I'd definitely rather make it before deployment."

**Your answers to 7–12, in the document, 12/3:**
- **Q7:** the table is `product_listings`, called **Listing** on screens.
- **Q8:** the listing has a **Title**, the heading of a shared card. A blank title shows the product's name.
- **Q9:** **Description** moves to the listing, and the products' **Description** column goes.
- **Q10, pictures:**
  - A product keeps its picture, and a listing can have one too.
  - A card shows the listing's picture. If the listing has none and only one product uses it, the card shows that product's picture.
  - On a shared card, each choice shows its product's small picture.
  - The seed gives Silver and Gold a plain laurel (the wreath without the people), and keeps the one-, two- and three-person laurels on the sizes.
- **Q11, Services:** Services groups too. Products that share a listing share one card, with a choice for each product and one **Book Now** for the chosen one.
  - Events stays one card per product.
  - Each choice needs a short name that isn't a size ("Early bird"), so **Size Label** becomes **Option Label** (`option_label`).
- **Q12:** nothing else on the listing for now.
- **Q14** (a page of listings): no answer yet. I'll build without one: you reach a listing through any of its products, and the Products list's **Listing** column shows the groups.
- **Duplicate** gives the copy a listing of its own, a copy of the original's. Sharing is something you choose.

**A grouped Services card** *(example; the seed doesn't have these products)*:

```
┌ Massage ───────────────────────────────┐   ← the listing's Title
│ [ the listing's picture ]              │
│ Relaxing therapeutic massage           │   ← the listing's Description
│                                        │
│ ● Early bird    from $120              │   ← each product's Option Label,
│ ○ Regular       from $160              │     then its lowest price
│ ○ Late night    from $180              │
│                                        │
│                         [ Book Now ]   │   ← books the chosen product
└────────────────────────────────────────┘
```

The length (60, 90 or 120 minutes) is chosen on the booking page, as it is now. A service alone on its listing keeps today's card, with its lengths and prices listed.

#### How you edit them *(Mason's questions, 12/3)*
Mason (chat): "How will we edit these? How do we know which things have a shared product listing versus a one to one? If we create products with create database, I suppose that things like memberships will create a single product listing for gold, silver, and platinum and then have the single, couple, family all point to the shared listing. I guess the thing is that we will show image, title, and description for each product but editing it for any of them (like gold) will affect all the other related products. Is that what you are thinking?"

→ Yes, exactly.
- Every product shows its listing's title, description and picture.
- Editing the listing from any Gold product (Just me, Couple or Family) changes all three, because there's only one Gold listing.
- A product with a listing of its own edits only itself, as it does today.

→ **The seed:** one **Silver** listing, shared by Just me and Couple, and one **Gold** listing, shared by Just me, Couple and Family. Every other product gets its own. There's no Platinum *product* in the seed: Platinum is only a permission today. A Platinum membership added later would get one listing, shared by its sizes.

**The product's page in Manage Products.** *(Updated for questions 10 and 11.)* **Description** moves from **Product Information** into a new **Listing** card. Today's **Image** card stays: it's the product's own picture. A shared listing says so at the top of the card, and names every product that uses it:

```
┌ Listing ───────────────────────────────────────────────────────┐
│ ⓘ Shared with Knotty Yoga Gold Membership and Knotty Yoga Gold │
│   Family Membership. A change here shows on all three.         │
│                                                                │
│ Title        [ Knotty Yoga Gold Membership              ]      │
│ Description  [ More advanced classes …                  ]      │
│ Picture      [ upload ]                                        │
│                                                                │
│ [ Save listing ]          Give this product its own listing    │
└────────────────────────────────────────────────────────────────┘
┌ Product Information ───────────────────────────────────────────┐
│ Name         [ Knotty Yoga Gold Couple's Membership     ]      │
│ Option Label [ Couple                                   ]      │
│ Code, Kind, Sort Order … as today                              │
└────────────────────────────────────────────────────────────────┘
┌ Image ─────────────────────────────────────────────────────────┐
│ This product's picture. On the shared card, it shows beside    │
│ its choice (Couple).                                           │
│ [ upload ]                                                     │
└────────────────────────────────────────────────────────────────┘
```

The two product names in the notice are links to those products. A listing of its own has only **Description**. There's no **Title**, no notice, no listing **Picture** and no **Option Label**. The product's **Image** card is the card's picture, as today:

```
┌ Listing ───────────────────────────────────────────────────────┐
│ Description  [ Relaxing therapeutic massage             ]      │
│                                                                │
│ [ Save listing ]          Use another product's listing …      │
└────────────────────────────────────────────────────────────────┘
┌ Image ─────────────────────────────────────────────────────────┐
│ [ upload ]                                        as today     │
└────────────────────────────────────────────────────────────────┘
```

**Title**, the listing's **Picture** and **Option Label** appear only when a listing is shared. The listing's **Picture** also shows if the listing already has one, so it can be removed.

**The Products list** gets a **Listing** column. A shared listing shows its title (shortened in the sketch below) and how many products use it. One of its own shows a dash. So you can see the groups at a glance, and sort on the column to keep them together:

```
Name                                       Kind               Listing
Knotty Yoga Silver Membership              Membership         Silver (2)
Knotty Yoga Silver Couple's Membership     Membership         Silver (2)
Knotty Yoga Gold Membership                Membership         Gold (3)
Knotty Yoga Gold Couple's Membership       Membership         Gold (3)
Knotty Yoga Gold Family Membership         Membership         Gold (3)
Massage                                    Bookable Service   —
Intro Workshop                             Event              —
```

**Sharing and unsharing:**
- **Share:** on the product's page, **Use another product's listing …** opens a picker of products. Choose **Knotty Yoga Gold Membership** and the page asks: "Use Gold's listing? This product's own description will be replaced." The product's own picture stays. When you confirm, its old listing is removed, since nothing else uses it.
- **Unshare:** **Give this product its own listing** copies the shared one, so nothing changes on screen until you edit it. The other products keep the shared listing.
- **A new product** starts with a listing of its own. To add a Platinum Couple's later, create it, then use Platinum's listing.
- **Duplicate** gives the copy its own listing, copied from the original.

14. **Is that enough to manage them,** or do you want a page that lists the listings themselves, with the products under each? My default is no separate page: you reach a listing through any of its products, and the **Listing** column shows the groups.

#### The plan → Phases 6 and 7 *(Mason, 12/3)*
Mason: "I'm thinking we could do one pass to just maintain things as they currently stand while adding the new product listings table and migrating all the things over and getting tests passing. Then another phase to actually make the changes to use this stuff."

→ Done. The build is now two phases of its own, right after this one, and the old Phases 6–13 moved down to 8–15:
- **Phase 6, product listings underneath:** the table, the migration and the server, with every product on a listing of its own and nothing on screen changing.
- **Phase 7, product listings on the pages:** sharing, the cards, Services and Manage Products. 5.17 is built first, in Phase 5 (Mason, 12/3).

The checklists are there. This section stays as the record of how we got there.

### 5.17 One place to compare memberships *(ui; Mason, 12/3/2026; next, before Phase 6)*
Mason: "when I click on My Membership from the user profile menu, it is a very different page that doesn't have the comparison table and the panes for silver and gold are really narrow and ugly. Why is this two different pages?"

**Why there are two.** **Memberships** is the shop: what's on sale, for anyone, signed in or not. **My Membership** is your account: what you pay for, its seats, next charge and card, and **Change membership** and **Details**. They overlap in one state only: no membership yet.

For that state, 3.3 put the cards on My Membership so the page wasn't empty and nobody had to click through to the shop (T6). But it was a second copy:
- It sits in the account pages' 800-pixel column, in a grid made for three cards across. Silver and Gold each get a third of 800 pixels, and the third column sits empty.
- It left out the comparison.

The Memberships page has the same grid: on a wide screen its two cards also leave the third column empty, but there's room enough that they don't look squeezed.

- [x] One shared block holding the cards and the comparison (what Memberships shows today), used by Memberships and by My Membership with no membership. T6 still holds: no extra click.
  - `shared/components/compare-memberships`. The Shop page (`/shop`, which also shows the tiers and the comparison) uses it too, so all three are one block.
- [x] My Membership with no membership becomes a wide page, like Memberships.
  - Only in that state. With a membership, a seat on someone else's, while it loads, or when loading fails, it keeps the account pages' 800-pixel column.
- [x] The card grid sizes itself to the number of tiers and the room it has, so two tiers fill the row instead of two-thirds of it. Memberships and the home page get this too.
  - Up to three across, none narrower than 16rem (256 pixels), and the full width on a phone narrower than that. Two tiers split the row. One tier keeps a third of a wide row rather than stretching across it. A fourth tier starts a new row.
  - The old grid chose its columns from the window's width (three from 1024 pixels up), whatever the width of the column it sat in. The new one goes by the room it has, so it behaves the same on Memberships, in a narrower column and on the home page.
- [x] Specs:
  - both pages show the same block;
  - two tiers fill the width at phone, 800-pixel and wide sizes, checked by measuring the cards.
  - `compare-memberships.component.spec.ts` has the block, and nine card-grid measurements: two tiers wide, in an 800-pixel row and on a phone; three across; a fourth on a new row; one tier on a wide row and on a phone; three in an 800-pixel row. **My Membership**, **Memberships**, the Shop page and the home page each check that they use the block, or the grid, and the two that show two tiers measure them.
  - The measurements are taken in a frame at a real desktop width. The first version sized the block inside the test runner's window, which gave the old grid two columns, so "two tiers fill the row" passed against the bug. With the old grid put back, five measurements now fail: two tiers wide, two in an 800-pixel row, three in an 800-pixel row, My Membership's page and the home page's band. With the new grid, all pass.
- [x] A strict audit of the three pages.
  - Every public page (Memberships, the Shop page and the home page among them): 167 passed, 1 skipped (the open-menu check at desktop width, where there's no menu button).
  - My Membership: 21 passed. That's three cases at each of seven sizes: with a membership, the detail page, and a new audit state, **no-membership**, for the wide page. The audit's own customer has a membership, so without that state the new page would never be audited.

**Order:** built now, before Phase 6 (Mason, 12/3). 5.17 is the frame: one block, a wide page, and a grid that fills its row. Phase 7 then changes what goes inside the cards (grouped by listing), not the frame. The only rework is the specs that count cards, which 7.3 updates anyway.

**Size:** about half a day, gates included.

---

# Phase 6 — Product listings underneath *(nothing on screen changes)*

The first half of 5.16's decision, and its own commit. A new `product_listings` table holds each product's description, and from Phase 7 its title and a picture. Every product gets a listing of its own. Nothing is shared yet, and the site looks and behaves exactly as it does now.

That's the point of doing it alone. The data move is the risky part: a new required column on every product, descriptions copied, a column dropped, a column renamed. The existing suites (5,884 C++ and 4,644 Angular) prove it broke nothing before anything on screen changes.

All of the structure goes in this phase's one migration, so Phase 7 has none.

### 6.1 The table *(db_schema + database_helper)*
- [x] `db_schema/product_listings.h/.cpp`: id, title, description, created, updated.
- [x] `products`:
  - gains `listing_id`, a required foreign key;
  - loses `description`;
  - `size_label` is renamed `option_label`. On screen it's still **Size Label** until 7.5.
  - *As built:* the key deletes its product with the listing (ON DELETE CASCADE, what every required key here does). Nothing deletes a listing in use: `Products::DeleteProduct` removes the product's own listing only when no other product points at it.
- [x] Registered in:
  - `make_database_info` and `CreateTables`;
  - `photo_support_tables`, so a listing can hold a picture (products keep theirs);
  - the admin metadata: a top-level table, column edit types, friendly names, the table's name, and the picker's display template (the title). `create_database_test` checks the keys.
  - *As built:* the picker shows `#{id} {title}`. Until Phase 7 every title is blank, so it reads `#12`; a title alone would be an empty choice. The table is **Listings** on Manage Data, and `manage_products` reaches it, so the product page can save a description (`CreateDatabaseTest.ManageProductsCanSaveADescriptionToTheListing`: 403 without the permission, 200 with it).
- [x] Manage Data shows the new table, and **Description** leaves the products table there. It's a debug page, so that's the one visible change.
  - The products table also gains a **Listing** column.

### 6.2 Migration `app/0018_product_listings` *(business_logic/migration)*
- [x] In order, each step safe to run twice:
  1. creates the table, and lets a listing hold a picture;
  2. gives every product without a listing one of its own, copying its description, with the title left blank;
  3. makes `listing_id` required;
  4. drops `products.description`;
  5. renames `size_label` to `option_label`, keeping the values.
  - *As built,* a sixth step: the admin lists a fresh database gets (the table on the allow list, `manage_products` on it, its column edit types and names; on products, the Size Label rows follow the rename and the Description rows go). Without it a migrated database would refuse the product page's save. `CreateDatabaseTest.ProductListingsMigrationMatchesAFreshDatabase` rolls a fresh database's lists back to the old shape, runs the migration, and compares every row.
- [x] No pictures move.
- [x] 8.4's migrations become `0019` and `0020`.
- [x] Tests:
  - built on the old shape;
  - run twice;
  - every product ends up with a listing that carries its old description;
  - the column is gone;
  - the labels survive the rename.
  - *As built:* `AppMigrationsTest.ProductListingsGivesEachProductItsOwnListing`, `…IsANoOpOnAFreshDatabase` and `…UpdatesTheAdminLists`. `ProductsSizeLabelThenListingsOnAPre58Database` runs 0017 and 0018 in turn on a database older than 5.8, which is what Mason's databases and CommunityFinder are.

### 6.3 Table helpers *(sql_util/table_helpers)*
- [x] `TableHelpers::ProductListings`: create, read, update, delete, with tests.
  - *As built:* also `CountProductsUsingListing`, for Phase 7's "shared by N products" and for `DeleteProduct` below. `ProductListingsTest` has eight tests.
- [x] `Products` reads and sets `listing_id` and `option_label`. Its reads include the listing's description, so `description` still arrives everywhere it did.
  - *As built:* `SetDescription` writes the listing. `DeleteProduct` takes the product's listing with it unless another product uses it (`DeleteProductRemovesItsOwnListing`, `DeleteProductKeepsAListingAnotherProductUses`).
- [x] `Products::AddProduct` keeps its signature and creates a one-to-one listing behind the scenes, so its 416 callers (165 files, nearly all tests) don't change.

### 6.4 Everything that writes a product *(business_logic/payment + endpoints)*
- [x] A **create-product endpoint** (admin only) creates the listing and the product in one transaction. Manage Products' **New product** uses the generic add-a-row call today, and that can't fill a required `listing_id`. Endpoint tests: 401, 403, 400, and a product with its listing.
  - *As built:* `/api/admin/create_product`, through `ProductHelper::CreateProduct`. It needs `manage_products`, as Duplicate does. A blank **Code** is made from the name (`Gift Card` → `gift-card`, then `gift-card-2`); before, a blank code was saved blank, so a second one hit the unique rule. A code in use, a blank name or an unknown kind is a 400 whose message the page now shows ("Another product already uses the code gift-card."), where it used to say only "Failed to create product". `AdminCreateProductTest` (5) and `ProductHelperTest.CreateProduct…` (6) plus `CodeFromName…`.
- [x] **Duplicate** gives the copy its own listing, copied from the original's.
  - *As built:* the description and the title. Not a picture on the listing: listings have none until Phase 7, and 7.1 adds the copy. `ProductHelperTest.DuplicateProductGivesTheCopyItsOwnListing`.
- [x] Every server reader and writer of a product's description goes through its listing: the catalog, Duplicate, the subscribe page's data and the rest. Each has tests.
  - *As built:* the catalog (`CatalogHelper`), a person's bookings (`BookingHelperTest.GetBookingsForPersonReadsTheListingsDescription`), event sessions (`EventSessionHelperTest.SessionsCarryTheListingsDescription`), a provider's bookings (`ProviderMyBookingsTest.ServiceDescriptionComesFromTheListing`) and `ProductInfoToKeyValueTable`. The subscribe page reads the catalog.
- [x] `/api/catalog_products` also sends each product's `listing_id`, for Phase 7.
  - `CatalogProductsTest.ProductsCarryTheirOptionLabelAndListing`.

### 6.5 The pages keep working *(ui)*
- [x] Types, network mapping, the stand-in server, `ServerAccess.mock.spec.ts`, and 5.15's network spec:
  - `size_label` becomes `option_label`;
  - `listing_id` is carried.
  - *As built:* the stand-in server has a `product_listings` table, and its Duplicate and `createProduct` behave like the server's: a listing of its own, the code from the name, and the 400s for a blank name and a code in use. Its Kind list can't send an unknown kind, so the stand-in doesn't check for one.
- [x] Manage Products:
  - **Description** saves to the product's listing;
  - **New product** calls the new endpoint;
  - both look the same as today.
  - *As built:* the product page reads the product, then its listing, before it shows anything, so a page never appears with a blank Description. **Save Changes** writes both rows and reports a failure if either refuses. `product-detail.component.spec.ts` and `product-create.component.spec.ts` cover each, including a listing that won't load and one that won't save.
- [x] Nothing groups or looks different. Memberships still groups by permission until 7.3.

### 6.6 Seed *(database_helper)*
- [x] Every product gets its own listing, carrying today's description.
- [x] Option Labels are today's Size Labels.
- [x] Tested through the catalog reader.
  - `SeedAppDataTest.EverySeededProductHasAListingOfItsOwn` and `PhotoSupportCoversProductListings`. `EveryMembershipSizeCarriesItsOwnLabel` now reads `option_label` through the catalog.

### 6.7 Documents and walkthrough
- [x] `Payment Design Document.md`, since the data model changes here:
  - §5's relationship diagram;
  - §7's `products` (loses `description`, gains `listing_id`, `size_label` becomes `option_label`) and the new `product_listings`;
  - a picture can belong to a product or a listing.
- [x] The other design documents that list product columns, checked and corrected.
  - `Product, Event, and Subscription Admin Portal.md`: D5, the product page's save, 3.3's create endpoint and 3.4's Duplicate.
- [x] *Testing Phase 6 locally*:
  - a blank database looks as it does today;
  - your own database, migrated: every description, picture and Size Label is where it was;
  - **New product** and **Duplicate** still work.

#### Testing Phase 6 locally
Nothing on the site should look different, except Manage Data, a debug page. These steps check that the move kept everything where it was. No purchase, so Square isn't involved.

**Do Part A first.** It migrates the database you have now. Part B replaces that database with a blank one, so there'd be nothing left to migrate.

**Setting up**
1. **Server build.** Your **x64-Debug** build already has Phase 6: the gates rebuilt it. If you rebuild, stop the server and close the test helper first, since a program that's running can't be rebuilt. It's still pinned to honuware `0512548`, and `ui\` is still on `@honuware/ui` **0.5.0**.
2. **Stop the server** if it's running. The new server reads each product's description from its listing, so it needs the migration before it starts.

**Part A: your own database, migrated (6.2).**
1. Open a command prompt in `server\knottyyoga_server\out\build\x64-Debug\src\database_helper` and run `knottyyoga_database_helper.exe --migrate`.
   - Expect: the last line reads `[migrate] event=success applied=N skipped=M`, with N at least 1. If your database came from `--recreate_database`, its migration list starts empty, so N counts every migration. The ones whose change your database already has change nothing.
2. Run the same command again.
   - Expect: `applied=0`. A second run changes nothing.
3. Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`. Sign in as Mason, password `pass`.
4. Click **Memberships**.
   - Expect: the same cards as before: each tier's text, its sizes (**Just me**, **Couple**, **Family (3)**, or what you set in Phase 5's Part F), its prices and its laurel pictures.
5. Click **Services**.
   - Expect: **Massage**, with "Relaxing therapeutic massage" (or your own text) and the same picture as before.
6. Go to **Admin ▸ Manage Products** and open the **Products** card. Click **Knotty Yoga Gold Couple's Membership**.
   - Expect: **Description** is Gold's text, **Size Label** reads "Couple", and the **Image** card shows the two-person laurel.
7. Go to **Admin ▸ Manage Data**. It opens on **About Sections**. Open **Select Table** and choose **Listings**, a new table.
   - Expect: one row per product. Each row's **Description** is its product's. **Title** is empty; Phase 7 fills it.
8. Open **Select Table** again and choose **Products**.
   - Expect: a **Listing** column and no **Description** column. **Size Label** is still there.

**Part B: a blank database looks as it does today.**
1. Stop the server. Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
2. Start the server again and reload the site.
3. Click **Memberships**.
   - Expect: Silver's card, "Our introductory membership, with a selection of our most beginner-friendly and accessible classes. …", with **Just me** and **Couple**. Gold's card, "More advanced classes that also bring in elements of circus acrobatics, …", with **Just me**, **Couple** and **Family (3)**.
4. Click **Services**.
   - Expect: **Massage**, "Relaxing therapeutic massage".

**Part C: New product and Duplicate (6.4, 6.5).** Mason, still signed in.
1. Go to **Admin ▸ Manage Products** and open the **Products** card. Click **Create Product**.
2. Fill in **Name** `Gift Card`, leave **Code** empty, **Description** `A gift for a friend.`, **Kind** **One Time**. Click **Create Product**.
   - Expect: the new product's page. **Name** "Gift Card", **Code** `gift-card` and **Description** "A gift for a friend."
   - Before Phase 6, an empty **Code** was saved empty, so a second product with no code was refused. Now the code is made from the name.
3. Change **Description** to `A gift for someone you love.` and click **Save Changes**. Reload the page.
   - Expect: **Description** still reads "A gift for someone you love."
4. Click **Duplicate**.
   - Expect: the copy's page. **Name** "Gift Card (Copy)", **Code** `gift-card_copy`, **Active** not ticked, and **Description** "A gift for someone you love."
5. Change the copy's **Description** to `Only the copy says this.` and click **Save Changes**.
   - Expect: "Saved" beside the buttons, and at the bottom of the window, "Product saved as inactive. Toggle "Show Inactive" on the product list to see it." A copy starts inactive, so it stays off the shop until you tick **Active**.
6. Go to **Admin ▸ Manage Products** and open the **Products** card.
   - Expect: **Gift Card** is listed and **Gift Card (Copy)** isn't. The list hides inactive products until you ask for them.
7. Turn on **Show Inactive**.
   - Expect: **Gift Card (Copy)** appears, with a pink cross under **Active**.
   - Click it. Expect: its **Description** reads "Only the copy says this."
8. Go back to **Products** the same way and click **Gift Card**.
   - Expect: its **Description** still reads "A gift for someone you love." Each product has a listing of its own.
9. Go back to **Products** and click **Create Product**. **Name** `Gift Card`, leave **Code** empty, **Kind** **One Time**. Click **Create Product**.
   - Expect: **Code** `gift-card-2`.
10. Go back to **Products** and click **Create Product** once more. **Name** `Another Gift`, **Code** `gift-card`. Click **Create Product**.
    - Expect: you stay on the form, and above its buttons, "Another product already uses the code gift-card." Before Phase 6 it said only "Failed to create product".

**Walked through in a browser first (12/3):** Claude ran Part B, Part C, and Part A's pages (steps 4 to 8) with Playwright against a real server on a blank scratch database. It took a screenshot at every Expect and looked at each one. That run found the three steps fixed here: Part A step 7 now says to pick the table from **Select Table**, Part C step 5 was missing **Show Inactive**, and "Create Product once more" was a button the product page doesn't have. It also found the refusal message and "Saved" in pale border shades too faint to read; both now use their tone's text colour. Part A's migration of your own, older database is the one thing a blank database can't show, so it's left to you and the migration tests.

**Covered by the automated tests, not by hand:** the migration on a database built the old way (descriptions carried, the column gone, Size Labels renamed, the admin lists matching a fresh database); every page that reads a product's description reading it from the listing (bookings, event sessions, a provider's bookings, the catalog); the create-product endpoint's 401, 403 and refusals; and the network code carrying `listing_id` and the renamed `option_label`.

### 6.8 Gates
- [x] C++ on Windows and Linux, with all four programs built.
  - 5,949 on both (5,910 before, plus 39). Linux on the pinned honuware `0512548`, with all four programs built; Phase 6 changes nothing in honuware.
- [x] Angular on Windows and Linux.
  - 4,693 on both (4,679 before, plus 14).
- [x] `ng build` and lint.
  - Both clean. The build's size warnings are the ones it already had; Phase 6 changes no styles.
- [x] A strict audit of Memberships, Services and Manage Products, to show nothing on screen moved.
  - Strict, all seven sizes: every shop page (Memberships, Services, a product, the subscribe page, the cart and checkout pages) 77 passed, and Manage Products (the list, **Create Product** and a product's page) 21 passed.
  - Nothing moved: each page's screenshot was compared pixel by pixel with the one taken on the committed Phase 5 code. Memberships, Services and the other public shop pages are identical at every size. The subscribe page and the three Manage Products pages differ in one strip only, the footer's "© Copyright Knotty Yoga 2020" now reading 2026. That's 5.11's current-year footer: those four "before" pictures were taken earlier on 12/3, before 5.11.
- [x] *Testing Phase 6 locally* run in a browser before hand-off (v0.18.1). Playwright against a real server on a blank scratch database, a screenshot at every Expect, each one looked at.
  - Fixed three steps (**Select Table** in Manage Data, **Show Inactive** after Duplicate, and going back to **Products** before **Create Product**) and two pale text colours: "Saved" and the refusal on Create Product. The same mistake was in four other places, fixed too.
  - Angular after the fix: 4,703 on Windows and Linux. Build and lint clean.

**Size:** about a day and a half.

---

# Phase 7 — Product listings on the pages

The second half of 5.16: products that share a listing share a card. Every decision is in 5.16's *Decided*. It needs Phase 6. Its one migration, `app/0019`, only names things in Manage Data: columns and two tables (7.5).

**Built and gated in v0.19 (12/4/2026).** Not shipped.

### 7.1 Share and unshare *(business_logic/payment + endpoints)*
- [x] `ProductListingHelper`:
  - **Share with** points a product at another product's listing, and removes the old listing if nothing else uses it;
  - **Give its own** copies the shared listing (title, description and picture) and points the product at the copy.
  - *As built:* `ShareListing` and `GiveOwnListing`. A listing removed by sharing takes its picture with it. `CopyListingPicture` copies the picture for **Give its own**, and for **Duplicate**, which until now left the picture behind (Phase 6's note).
- [x] An endpoint for each, admin only. Helper and endpoint tests, including that a listing still in use is never removed.
  - *As built:* `/api/admin/products/<id>/share_listing` and `/api/admin/products/<id>/own_listing`. Eight helper tests and four endpoint tests.

### 7.2 The catalog *(business_logic/payment + endpoints)*
- [x] `/api/catalog_products` sends `listing` (id, title, description, has_photo) on every product, beside the product's own `has_photo` and `option_label`.
- [x] A card's comparison column lists every class any of its products opens. Tests.

### 7.3 Memberships *(ui)*
- [x] One rule for a card's picture, shared by every page that groups: the listing's picture, or, when the listing has none and one product uses it, that product's.
  - *As built:* `shared/utils/listing-cards.ts` (`groupByListing`, `cardPicture`, `cardTitle`, `optionLabelOf`), used by Memberships and Services.
- [x] Memberships, the home page's membership band and the comparison table:
  - one card per listing, headed by its **Title** (blank: the product's name), with its **Description** and the card's picture;
  - each choice shows its product's small picture, **Option Label** (blank: its name) and price;
  - comparison headings are the titles;
  - `groupTiers` groups by listing; nothing reads the permission to group.
- [x] Subscribe page:
  - the heading stays the product's **Name**;
  - the text is the listing's **Description**;
  - the **Size** line becomes the product's **Option Label**, shown when its listing is shared.
- [x] Specs for each.

### 7.4 Services *(ui)*
- [x] One card per listing.
- [x] A shared listing's card has:
  - a choice for each product, with its **Option Label** and starting price;
  - one **Book Now**, for the chosen product.
  - *As built:* the price says "from" only when that service's lengths cost different amounts. 7.7's browser run found a service with one length reading "from \$180.00". Spec: *says "from" only when a choice's lengths cost different amounts*.
- [x] A listing with one product keeps today's card.
- [x] Specs.

### 7.5 Manage Products *(ui)*
- [x] On a product's page:
  - a **Listing** card with **Description**;
  - when the listing is shared: **Title**, the listing's **Picture**, and "Shared with … A change shows on all of them.", with each name a link;
  - **Use another product's listing …**, with a confirm, and **Give this product its own listing**;
  - **Size Label** is renamed **Option Label**, shown only on a shared listing;
  - the **Image** card stays: the product's own picture.
  - *As built:* the Listing card has its own **Save Listing**, separate from **Save Changes**, because a listing change shows on every product that shares it. The "Shared with" sentence sits in one span: `.notice` is a flex row, and 7.7's browser run showed each name and comma drawn as a column of its own. A spec checks the layout.
- [x] The **Products** list gets a **Listing** column: a shared listing's title and how many products use it, or a dash. Sortable.
  - *As built:* a shared listing with no Title reads "Shared (N)".
- [x] Specs.
- [x] Manage Data's **Listings** and **Products** tables name their timestamp columns **Created** and **Updated**, as About Sections does; today they show the raw `created_us` and `updated_us`. Found by v0.18.1's browser run.
  - Column friendly names in `create_database.cpp`, plus migration `app/0019` for databases that already ran 0018, yours included. When this is built, 8.4's migrations become `0020` and `0021`. `CreateDatabaseTest` checks that a migrated database matches a fresh one.
  - Found by 7.7's browser run and added to the same `0019`: the Products table's **Provider Type** column (it read `provider_type_id`), and two of a product's table links, **Product Booking Windows** and **Service Sessions** (they read `product_booking_windows` and `bookable_service_sessions`). Eleven other tables elsewhere in Manage Data still have no name of their own, among them `provider_availability`, `time_off_requests` and `admin_alerts`. They're left for Phase 12, Manage Data.

### 7.6 Seed *(database_helper)*
- [x] **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership** listings, with titles and today's text. The five sizes point at them.
- [x] Each of the two has a plain laurel as its picture: a new `membership_laurel.svg`, the size laurels' wreath without the people.
- [x] The sizes keep their one-, two- and three-person laurels.
- [x] Tested through the catalog reader.

### 7.7 Documents and walkthrough
- [x] `Product, Event, and Subscription Admin Portal.md`: the **Listing** card, sharing, and the grouped Services card.
- [x] 5.8 marked superseded: the card no longer follows the chosen size's text.
- [x] *Testing Phase 7 locally*:
  - Parts C and F rewritten for listings;
  - a new part that shares two massage products' listing and books from the grouped card.
  - *As built:* Phase 5's Parts C and F are this walkthrough's Parts C and D. The massage part is Part E. Every step was run in a browser first (see the walkthrough's intro).

#### Testing Phase 7 locally
Products that share a listing now share a card. Use two windows: an ordinary one for Mason, and a private one for a visitor who signs in as Kit. One massage is charged to Square's sandbox, so no real money moves. Parts C and D are Phase 5's Parts C and F, rewritten for listings. Part E is new.

**Walked through in a browser first.** Every step below was run in a browser against a real server, with a screenshot of each Expect: Parts B to E on a blank scratch database, and Part A on one set up the way a database from before Phase 7 looks once migrated. The run found and fixed three things:
- the "Shared with" line drew each name as a column of its own;
- a service with one length read "from \$180.00" on the shared card;
- Manage Data's Products page still had three raw names (see Part A, step 4).

It also corrected these steps:
- Hot Stone needs the **Massage Room**, because a blank database has no Treatment Room, and a **Sort Order** so it comes second;
- the variant form's real labels;
- the payment box.

**Covered by the automated tests, not here.**
- The home page's membership band uses the same cards as **Memberships**. A blank database has it switched off (Page Content's **Membership tiers** row isn't active), so no step visits it.
- Server tests cover keeping a listing that's still in use, the catalog's listing fields, and app/0019 on a database that already has the names.

**Do Part A first.** It migrates the database you have now. Part B replaces that database with a blank one.

**Setting up**
1. **Server build.** A normal **x64-Debug** build. If you rebuild, stop the server and close the test helper first, since a program that's running can't be rebuilt. It's still pinned to honuware `0512548`, and `ui\` is still on `@honuware/ui` **0.5.0**.
2. **Stop the server** if it's running.

**Part A: your own database, migrated (7.5's column names; how a database from before Phase 7 looks).** Mason.
1. Open a command prompt in `server\knottyyoga_server\out\build\x64-Debug\src\database_helper` and run `knottyyoga_database_helper.exe --migrate`.
   - Expect: the last line reads `[migrate] event=success applied=N skipped=M`. N is 1 if your database already ran Phase 6's migration, more if not.
2. Run the same command again.
   - Expect: `applied=0`.
3. Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`. Sign in as Mason, password `pass`.
4. Go to **Admin ▸ Manage Data**. Open **Select Table** and choose **Listings**.
   - Expect: the last two columns are **Created** and **Updated**, not `created_us` and `updated_us`.
   - Choose **Products** the same way. Expect: **Provider Type** after **Booking Permission** (it read `provider_type_id`). Under each product, a row of links to its tables, with **Product Booking Windows** (it read `product_booking_windows`).
   - The table is wider than the page. Scroll it to the right. Expect: **Option Label**, **Created** and **Updated** as the last columns, and **Service Sessions** in each row of links (it read `bookable_service_sessions`).
5. Click **Memberships**.
   - Expect: five cards, one for each size, each with its own laurel and its own price, and no choices to pick. Every product on a database from before Phase 7 has a listing of its own, so nothing is grouped until you share listings.
   - **The production site will look like this after the deploy**, until the same steps 6 to 10 are done there.
6. Go to **Admin ▸ Manage Products** and open the **Products** card.
   - Expect: a **Listing** column, with a dash on every row.
7. Click **Knotty Yoga Gold Couple's Membership**.
   - Expect: **Product Information** has no **Description** now. Below it, a **Listing** card, "What this product's card shows on the site.", with **Description** (this product's text), **Use another product's listing…** and **Save Listing**. No **Title**, **Option Label** or **Picture**: those are for a shared listing.
8. Click **Use another product's listing…**. Under **Product**, choose **Knotty Yoga Gold Membership**, then click **Use Its Listing**.
   - Expect: a **Use Another Listing** box: "Use Knotty Yoga Gold Membership's listing? This product's own description will be replaced." Click **Use Listing**.
   - Expect: at the bottom of the window, "This product now uses Knotty Yoga Gold Membership's listing." The **Listing** card now reads "Shared with Knotty Yoga Gold Membership. A change shows on all of them." and has **Title** (empty), Gold's **Description**, **Option Label** "Couple" and **Picture** (none yet).
9. Go back to **Products** (the header's **Admin ▸ Manage Products**, then the **Products** card) and do the same on **Knotty Yoga Gold Family Membership**, choosing **Knotty Yoga Gold Membership**. Then on **Knotty Yoga Silver Couple's Membership**, choosing **Knotty Yoga Silver Membership**.
   - Expect, back on **Products**: **Listing** reads "Shared (3)" on the three Gold rows and "Shared (2)" on the two Silver rows. "Shared" is what the column calls a listing with no **Title**.
10. Click **Knotty Yoga Gold Membership**. In the **Listing** card, type `Knotty Yoga Gold Membership` in **Title**. Under **Picture**, click **choose file** and pick `server\knottyyoga_server\src\database_helper\img\membership_laurel.svg`. Click **Save Listing**. Do the same on **Knotty Yoga Silver Membership** with its own name.
    - Expect, on **Products**: "Knotty Yoga Gold Membership (3)" and "Knotty Yoga Silver Membership (2)".
11. Click **Memberships**.
    - Expect: two cards, as on a blank database (Part C): the plain laurel at the top of each, and each size with its own small laurel beside its label.

**Part B: a blank database (7.5, 7.6).** Mason.
1. Stop the server. Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`. Start the server again and reload the site. Sign in as Mason again.
2. Go to **Admin ▸ Manage Products** and open the **Products** card.
   - Expect: **Listing** reads "Knotty Yoga Gold Membership (3)" on the three Gold sizes, "Knotty Yoga Silver Membership (2)" on the two Silver ones, and a dash on the rest.
3. Click the **Listing** heading.
   - Expect: Gold's three rows first, then Silver's two, then the rest.
   - Click it again. Expect: Silver's two, then Gold's three, then the rest.
   - Click it a third time. Expect: the usual order back.
4. Go to **Admin ▸ Manage Data** and choose **Listings**, then **Products**.
   - Expect: the same names as in Part A's step 4.

**Part C: Memberships before an account (Phase 5's Part C, for listings).** The private window, not signed in.
1. Click **Memberships**.
   - Expect: two cards, **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**. Each has a plain laurel at the top, with no people in it. Silver's text begins "Our introductory membership", and Gold's "More advanced classes".
   - Silver: **Just me** at \$160/month, already chosen, and **Couple** at \$240/month, with "\$120 each, save \$40 a person". Beside each, a small laurel with one or two people.
   - Gold: **Just me** at \$200/month; **Couple** at \$300/month, with "\$150 each, save \$50 a person"; **Family (3)** at \$400/month, with "\$133.33 each, save \$66.67 a person". One, two and three people in their laurels.
   - On the Gold card, choose **Couple**, then **Family (3)**. Expect: the heading, the text and the picture stay as they are. Only the chosen size changes. (Phase 5 changed the heading with the size; the card is now the listing's.)
2. Under the cards, **What each membership includes**.
   - Expect: the columns headed **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**, with the same ticks as before.
3. On the Gold card, choose **Couple**, then click **Subscribe**.
   - Expect: **Subscribe to Knotty Yoga Gold Couple's Membership**. Under **Membership Details**: \$300.00/mo, **Option** **Couple**, and Gold's text.
   - Then "Sign in or create an account to continue", with **Sign in** and **Create an account**.
4. Click **Sign in**. Sign in as Kit: the address from Phase 4's Part B, password `kit`.
   - Expect: back on **Subscribe to Knotty Yoga Gold Couple's Membership**, with **Option** still **Couple**. Don't subscribe.

**Part D: the studio's own words (Phase 5's Part F, for listings).** Mason in the ordinary window, Kit in the private one.
1. Mason: go to **Admin ▸ Manage Products** and open the **Products** card. Click **Knotty Yoga Gold Couple's Membership**.
   - Expect, in the **Listing** card: "Shared with Knotty Yoga Gold Family Membership, Knotty Yoga Gold Membership. A change shows on all of them." Each name is a link.
   - **Title** "Knotty Yoga Gold Membership", Gold's **Description**, **Option Label** "Couple", and under **Picture** the plain laurel.
   - The **Image** card below still shows this product's own two-person laurel, with "Beside this choice on the shared card. Square, with a transparent background."
2. Click **Knotty Yoga Gold Family Membership** in the "Shared with" line.
   - Expect: that product's page, with **Option Label** "Family (3)". Go back.
3. Change **Title** to `Gold` and **Option Label** to `Two of us`. At the end of **Description**, add ` For two who train together.` Click **Save Listing**.
   - Expect: "Saved" beside **Save Listing**.
4. Kit: click **Memberships**.
   - Expect: Gold's card is headed **Gold**, its text ends "For two who train together.", and its sizes read **Just me**, **Two of us** and **Family (3)**. Under the cards, the second column is headed **Gold**.
5. Mason: click **Give this product its own listing**.
   - Expect: no question first, since nothing is lost. At the bottom of the window, "This product has its own listing now, a copy of the shared one."
   - The **Listing** card has no "Shared with" line and no **Option Label**. **Title** "Gold", the **Description** and the laurel **Picture** are the copy's.
6. Kit: reload **Memberships**.
   - Expect: three cards. Silver; **Gold** with **Just me** and **Family (3)**; and a second **Gold**, with the same text and picture and a single price, \$300.00/mo. That's the copy. Each card can now be changed alone.
7. Mason: click **Use another product's listing…**, choose **Knotty Yoga Gold Membership**, click **Use Its Listing**, then **Use Listing**.
   - Expect: "Shared with Knotty Yoga Gold Family Membership, Knotty Yoga Gold Membership." again, and **Option Label** still "Two of us". The copy is gone: nothing else used it.
8. Mason: put it back. **Title** `Knotty Yoga Gold Membership`, **Option Label** `Couple`, take the added sentence out of **Description**, and click **Save Listing**.
9. Kit: reload **Memberships**.
   - Expect: the two cards from Part C.

**Part E: two massages, one card (7.4).** Mason, then Kit.
1. Mason: go to **Admin ▸ Manage Products** and open the **Products** card. Click **Create Product**.
2. **Name** `Hot Stone Massage`, leave **Code** empty, **Description** `Warm stones for deep tension.`, **Kind** **Bookable Service**. Click **Create Product**.
3. On its page, under **Service Provider Settings**, choose **Provider Type** **Massage Therapist** and **Required Room Type** **Massage Room**, the room Massage uses. In **Sort Order**, type `10`, so Massage (0) comes first and heads the card. Click **Save Changes**.
4. In the **Product Variants** card, click **Add Variant**. It opens Manage Data's **New Product Variants** form. Fill in **Code** `hot-stone-60`, **Name** `60-Minute Hot Stone` and **Duration (minutes)** `60`. Leave the rest as it is; **Active** looks unticked, but the variant is saved active. Click **Create**.
   - Expect: back on the product's page, with **60-Minute Hot Stone** in **Product Variants**.
5. In the **Pricing** card, under **60-Minute Hot Stone**, click the **--** in the **Standard** row. Type `180` and press Enter.
   - Expect: \$180.00 in that cell.
6. In the **Listing** card, click **Use another product's listing…**. Choose **Massage**, click **Use Its Listing**, then **Use Listing**.
   - Expect: "Shared with Massage. A change shows on all of them." **Description** is now "Relaxing therapeutic massage".
7. Type `Hot stone` in **Option Label** and click **Save Listing**. Then click **Massage** in the "Shared with" line, type `Classic` in its **Option Label**, and click **Save Listing**.
8. Kit: click **Services**.
   - Expect: one card, **Massage**, with "Relaxing therapeutic massage", and two choices: **Classic** "from \$160.00", already chosen, and **Hot stone** "\$180.00". One **Book Now**.
   - "from" is only on Classic: its three lengths cost different amounts, and Hot stone has one.
   - No picture at the top. The listing has none, and with two services on the card, neither one's own picture speaks for both.
9. Mason: on **Massage**'s page, under the **Listing** card's **Picture**, click **choose file** and pick `server\knottyyoga_server\src\database_helper\img\Massage.jpg`.
   - Kit: reload **Services**. Expect: the picture is back on the card.
10. Kit: choose **Hot stone** and click **Book Now**.
    - Expect: **Hot Stone Massage**, with "Relaxing therapeutic massage" under it.
11. Click a day that has times, click an hour to open it, and click **60-Minute Hot Stone \$180.00** beside one of its times.
    - Expect, under **Booking Summary**: "Hot Stone Massage — 60-Minute Hot Stone" and **Total** \$180.00.
12. Under **Payment Details**, **Credit Card** is already chosen. In its card box, enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP, and click **Book and Pay \$180.00**.
    - Expect: **Booking Confirmed!** "Your appointment for Hot Stone Massage is confirmed."
13. Click **Services** again and click **Book Now** without changing the choice.
    - Expect: **Massage**'s booking page, headed **Massage**. The card starts on its first choice again.

### 7.8 Gates
- [x] C++ on Windows and Linux, with all four programs built.
  - Windows: 5,973 passed. Linux, against honuware's pinned SHA: 5,973 passed, and all four programs built.
- [x] Angular on Windows and Linux.
  - Windows: 4,768 passed. Linux: 4,768 passed.
- [x] `ng build` and lint.
  - Both clean. The build's size warnings are the same ones as before. `product-detail.component.scss` grew from 6.93 to 7.33 kB, against its 4 kB budget.
- [x] A strict audit of Memberships, My Membership, the home page, Services, Events and Manage Products.
  - The public pages (home, Events, Services, Memberships) and every layout spec: 552 passed, 2 failed. Both failures are 5.11's known staff-table bug on a phone, on Staff ▸ My Sessions and Manage ▸ Event Sessions, which Phase 7 doesn't touch.
  - My Membership 21, Subscribe 7 and Manage Products 21, all passed.
  - Memberships and Services were also checked by eye at 360 px.

**Size:** about two days, the Services card included. 5.17's frame is already built by then.

---

# Phase 8 — Planning the week

T14–T17, A1–A3 and A9.

**Built and gated in v0.20 (12/4/2026).** Not shipped. Migrations **`app/0020_classes_sort_order`** and **`app/0021_class_prepares_for`**.

### 8.1 A tap changes one class *(business_logic/scheduling + ui)*
- [x] `AddTemplateEntry` checks the one slot (`IsSlotEligible`) instead of rebuilding the whole eligible list.
  - Test: for every seeded slot and a Silver, a Gold and an approved Gold member, it gives the same answer as the list reader.
  - *As built:* `IsSlotEligible` checks that the class is active and recurring, that the slot is on the class's current schedule, and the access gate. Four helper tests, plus `SeedAppDataTest.IsSlotEligibleAgreesWithTheEligibleListOnEverySeededSlot` for the comparison.
- [x] The per-tap confirmation email stops (OQ-28, decided); the weekly digest says what's planned. Test against the mail double: five taps, no email.
  - *As built:* tested in the helper (`AddTemplateEntrySendsNoEmail`) and through the endpoint (`AddsEntryAndSendsNoEmail`).
- [x] **Calendar entries without the emails:** a planned class reaches someone's calendar through the personal calendar feed. That's the iCal work in the tree, and **Notifications** already offers the subscription.
  - Verify the feed includes weekly-plan classes and their skips; add them if not, with tests through the feed reader.
  - **My Weekly Plan** gets an **Add your plan to your calendar** link to that subscription. Spec.
  - *As built:* the feed already had weekly-plan classes and their skips, and their tests. A one-off plan was in it too but untested; `FeedIncludesAOneOffPlan` covers it now. The link ends My Weekly Plan's first sentence and opens **Notification Preferences** at its **Subscribe to your calendar** card.
- [x] **My Weekly Plan:**
  - a tap flips that class at once and saves it in the background
  - each class has its own busy state, so several taps can be in flight
  - a failure flips it back with a message
  - no reload, no spinner over the grid
- [x] The **Upcoming** tab loads when it is opened, not with the page.
  - *As built:* the tab is built each time it's opened, so it also shows taps made on the first tab.
- [x] Specs: three quick taps make three calls and no reload; failure reverts.
  - The browser run saw the same: three taps, three calls, no reload.

### 8.2 A class leaves the lists two hours after it ends *(services + business_logic/scheduling + endpoints + ui; OQ-26)*
- [x] **A setting:** `late_signup_window_minutes` in `config_secrets`, default **120**, on **Studio Settings** (2.8). Read through `StudioSettings` with its default. Tests.
  - *As built:* 0 to 1,440 minutes. A missing or hand-edited bad row reads as 120. On the page it's a sentence: "Keep a class open for sign-up and attendance until [120] minutes after it ends."
- [x] **The cut-off:** a class stays on the sign-up lists until its **end + the window**. Until then it can still be signed up for or marked attended; after that it's gone.
  - Today the lists start at midnight and keep the whole day, while the sign-up check refuses a class once it has started. To verify which checks do that, and move each to this cut-off.
  - `GetUpcomingClassesForPerson`, `ResolveClassesInRange` and `GetTodayClassesForPerson` drop a class past the cut-off.
  - The same cut-off applies to a member's own sign-up, a weekly-plan "attending" mark, and staff check-in.
  - *As built:* one rule, `signup_cutoff.h`: closed from the class's end plus the window.
    - The three readers drop a class past it.
    - A member's mark (plan, skip, or a one-off "I'll be there") is refused past it. For a membership class, signing up *is* that mark.
    - Staff check-in's "after" window is never shorter than the late window, and finishing attendance waits for it too, so the desk can always record someone the lists still show.
    - **Paid bookings still close when they start** (workshops, series sessions, one-off events). The late window is for membership classes, which never book through `BookEvent`. An early draft moved `BookEvent` to the cut-off and was reverted.
- [x] **Labels, so a past class isn't mistaken for an upcoming one** (T16):
  - classes that have started sit under **Earlier today**, after the upcoming ones
  - an ended class reads "**Ended 6:00 PM** · You can still mark attendance until 8:00 PM"
  - a class under way reads "**Started 10 minutes ago**"
  - *As built:* on the home page's class list, My Weekly Plan's **Upcoming** tab and **Today's Classes**. **Earlier today** comes after today's classes still to come, or first when none are left today. A class that passes its window while the page is open leaves the list.
- [x] The page asks from now minus the window, not from midnight.
  - *As built:* it asks from a day back (the longest window), and the server drops each class at its own cut-off. A class from late last night still shows within its window.
- [x] Tests with a fixed clock, for a 5:00–6:00 class:
  - 5:30 → listed under **Earlier today** as started; sign-up allowed
  - 7:59 → still listed; sign-up and staff check-in allowed
  - 8:01 → gone, and sign-up refused
  - the window set to 0 → gone at 6:00
- [x] Specs for the grouping and both labels.

### 8.3 Our Classes: the right view first, and what you've planned *(ui)*
- [x] **Without a membership, the page opens on Full Schedule** (OQ-13, decided; F19):
  - signed in **with** a current membership or seat → the eligible-only view, as today
  - signed in **without** one, or signed out → **Full Schedule**. Each members' class shows the existing lock and "**Requires a membership**", linking to **Memberships**.
  - the page knows which from the membership summary (2.2), loaded with the schedule
  - *As built:* signed out, there's no toggle at all, only the full schedule with its locks. The calendar opens the same way. If the summary fails to load, the page treats the viewer as a member, so a member never lands on the full schedule by mistake.
- [x] **The toggle, on Our Classes and on the calendar,** gets three choices: **On my plan**, **Classes I can take** and **Full schedule**.
  - **Classes I can take** is today's **My Schedule**, renamed. It filters by access, and "My Schedule" was also the weekly-plan page's tile, which is likely what confused Thomas (OQ-29). Ashley read it on the calendar as "the classes I opted in to" (A3, F25).
  - **On my plan** is what Ashley asked for. It shows only the classes on your plan: your weekly plan, one-off plans and bookings. A class you can't make stays in the view, marked **Can't make it** (8.6), so your note is still there.
  - Members still start on **Classes I can take**. Each page remembers the last choice in the browser, and every read and write is wrapped so private mode works. Say if members with a plan should start on **On my plan** instead.
  - *As built, from the browser run:*
    - **Nothing is ticked until the starting view is settled.** The calendar used to tick **Full schedule** while it loaded, then jump to **Classes I can take**.
    - **On a phone** (below 640 px) the chosen view shows by its shading, without the tick and the room Material keeps for it. Material's 48 px line height is overridden too. At 320 px "On my plan" stood three lines and 145 px tall; it's now at most two lines, and the toggle is 56 px tall.
- [x] A class on your weekly plan shows **On your weekly plan** and no sign-up control. A one-off plan shows **Planned**.
  - *As built:* both under **Going**, in 8.6's check box.
- [x] A failed plan lookup shows "Couldn't load your plan", instead of silently treating nothing as planned (`our-classes.component.ts:219-222`).
  - *As built:* on the calendar too.
- [x] Specs:
  - the starting view for a member, a non-member and a visitor
  - the lock and its link
  - the rename, on both pages
  - **On my plan** for a member with two weekly days: only those days' classes, plus a one-off and a booking, with a skipped one shown as **Can't make it**
  - the remembered choice, and the page still working when the browser's storage throws
  - both planned states
  - the error

### 8.4 Which class is right for me *(db_schema + table helpers + seed + ui)*
- [x] `classes.sort_order` (`INT NOT NULL DEFAULT 0`), with migration **`app/0020_classes_sort_order`** (renumbered in v0.8, v0.13, v0.17, v0.18 and v0.19) and the admin metadata checklist.
  - `TableHelpers::Classes` orders by `sort_order`, then name.
  - Seed order: Beginner Knotty Yoga, Beginner Partner Acro, Knotty Yoga, Handstands, Aerial Rope, Intermediate Partner Acro.
  - A **Sort order** field in Class Schedules' class dialog.
  - *As built:* `BIGINT`, like `products.sort_order`. **A migrated database gives every class 0**, so its lists stay A to Z until someone sets a **Sort order**. The seed's order is only for a new database. On the same start time, Our Classes and the calendar also go by this order.
- [x] **Prepares you for** (OQ-23): a `class_prepares_for` table (`class_id`, `prepares_class_id`, unique pair), with migration **`app/0021_class_prepares_for`** (renumbered in v0.8, v0.13, v0.17, v0.18 and v0.19), the admin metadata checklist, and a table helper with tests. It is edited in the Class Schedules class dialog. Seed, from Mason's pairs (OQ-23):
  - Beginner Knotty Yoga → Knotty Yoga, Beginner Partner Acro
  - Knotty Yoga → Handstands, Aerial Rope, Beginner Partner Acro
  - Beginner Partner Acro → Intermediate Partner Acro
  - *As built:* **a migrated database gets the table with no pairs.** They're the studio's to add in the class dialog, which saves them through `GET`/`PUT /api/admin/class/<id>/prepares_for` (Manage Class Schedule permission). The dialog's **Prepares you for** is a multi-select of every other class, with the hint "Shown as "Leads to" on this class's page, and as "Build up to it in" on theirs."
- [x] **The class page:**
  - **Start here** on classes that need only a membership
  - on a class that needs more, a **How to get here** section: the required skills (as today), "Requires attending: Knotty Yoga" from the predecessor slot, and "Build up to it in **Beginner Knotty Yoga**" from `class_prepares_for`
  - on a class that prepares for others, "**Leads to:** Knotty Yoga, Aerial Rope"
  - the class detail endpoint returns both lists; endpoint test
  - *As built:* **Start here** goes on a class with no required skills, no "Requires attending", and nothing that builds up to it. So on a blank database it's on Beginner Knotty Yoga but not Knotty Yoga, which Beginner Knotty Yoga leads to. A class that has only "Build up to it in" still gets **How to get here**.
- [x] Our Classes and All Classes list by the new order.
- [x] No new description copy (OQ-9). The **Leads to** line says it on every class that prepares for another, and Beginner Partner Acro's description already says it leads to Intermediate.
- [x] Tests: the migration; the order through the catalog reader; specs for the badge and section.
  - *As built:* the migration tests include a replay that leaves existing pairs alone. `CreateDatabaseTest` checks that a migrated database's admin rows match a fresh one's. The browser run also migrated a scratch database set up like one from before Phase 8: `applied=2`, then `applied=0` (walkthrough Part A).

### 8.5 From a class to when it runs *(business_logic/scheduling + endpoints + ui; A9)*
F26: the class page doesn't say when a class runs, and its calendar link can land on a calendar without it.
- [x] **Weekly times on the class page.** The class detail response gains `weekly_times`, built in `ClassCatalogHelper` from the class's current schedule slots and grouped by time, for example:

  > Mondays & Wednesdays, 6:00–7:00 PM · Saturdays, 10:00 AM–12:00 PM

  - The times are in the studio's time zone. The location is added when a class runs in more than one.
  - A slot whose date range has ended is left out.
  - `class_schedule_slots` counts days 0 = Sunday … 6 = Saturday, unlike the weekly templates' ISO days.
  - It reads the slots, not derived sessions, so it adds nothing to the class page's load (9.5).
  - *As built:* `weekly_times.h` words each line as days, times and, only when the class runs in more than one place, the location. Three days read "Mondays, Wednesdays & Thursdays". A workshop or series has no weekly lines; its page lists its own dates.
- [x] The **When it runs** card shows the times above its calendar link.
- [x] **See this class on the calendar** opens the calendar filtered to that class (`?class=<id>`) in every view. A class you can't take shows with its lock instead of on an empty calendar.
  - *As built:* a notice above the calendar reads "Showing only Handstands." with **Show everything**. While filtered, the view toggle and the **Facility** choice step aside, so neither can hide the class. A class with no dates left says "No upcoming dates for …".
- [x] Tests:
  - through the class detail endpoint, on the seeded schedule
  - a class with slots on two days at one time and on a third day at another, which groups as in the example
  - an ended slot left out
  - a Sunday slot comes out as Sunday
- [x] Specs: the card's times, the link's address, and the filtered calendar showing a locked class.

### 8.6 Going, can't make it, or not planned *(ui: shared attendance control; A1, A2)*
F25: the class list's big button reads as the status, and a skipped class looks unplanned on Our Classes and the calendar.
- [x] **A shared attendance control:** one check box with three states, from the attendance data every page already loads (`attendance-map.ts`):
  - ☑ **Going**
  - ☒ **Can't make it**, with the class name struck through and the note under it
  - ☐ **Not planned**, with "Tap to plan"
  - *As built:* `app-attendance-control`. Under **Going** it says **On your weekly plan** or **Planned** (8.3). On the calendar's month view, each class chip carries the same box as a small icon; the month view has no room for the words.
- [x] **Tapping it:**
  - Not planned → Going.
  - Going → the existing **Can't make it?** dialog, for an optional note.
  - Can't make it → Going.
  - Each class keeps its own busy state, as in 6.1.
  - *As built:* **one dialog everywhere.** The home page and **Today's Classes** had their own "Can't make Knotty Yoga?" dialog with a **Reason** box. The browser run showed both on the same evening, so they're one now (the old one is deleted). It reads: "**Can't make it?** Let the instructor know you won't be at **Knotty Yoga** (Mon, Dec 7, 6:00 PM). They'll see your note before class." Then **Note for the instructor (optional)**, **Keep my spot** and **I can't make it**. The run also moved **I can't make it** from the delete colour to the studio's main colour, since skipping one class isn't a deletion. A failed save puts the box back and says so. Clicking the rest of a calendar card still opens the class, as before.
- [x] **Where it goes:**
  - the home page's class list, My Weekly Plan's **Upcoming** tab and **Today's Classes**, in place of the **I can't make it** / **I'll be there** buttons (`upcoming-classes`, `today-classes`)
  - Our Classes and the calendar, in place of the two-state row (`calendar-event`)

  The status sits next to the class name, so it can't be taken for an answer about another row.
  - *As built:* the box sits right after the class name, centred on it, and goes under the name only when the two don't fit on one line. A card's status badge (Full, Waitlist, and so on) moved above the title to make room. Day View now redraws after a tap. It used to read the day once, so the server saved a tap the page never showed; the browser run found that.
- [x] Specs:
  - each state on each page
  - **Ashley's Wednesday:** a class skipped with a note on the home page reads **Can't make it**, with the note, on Our Classes and on the calendar
  - unticking opens the dialog
  - a failed save puts the box back
  - a layout spec at 320 and 1280 px: the control and the class name share a line
  - *As built:* the layout specs measure where the name's words end, not the name's box, which stretched across the row and passed a box pushed to the far edge.
    - Whether the widest box ("Going · On your weekly plan") fits beside a short name at 320 px depends on the font. It did on Windows; on the Linux test run, with its wider fallback font, it didn't. That spec now measures first: beside the name when the two fit, right under it when they don't. The one-line spec uses "Going · Planned", which fits in either.

### 8.7 Documents and walkthrough
- [x] *Testing Phase 8 locally*, below. Every step was run in a browser first.

#### Testing Phase 8 locally
Planning the week: the check box beside each class, the three views, the late window, and the class pages. Use two windows, as in Phase 7: an ordinary one for Mason, and a private one for a visitor who signs in as Kit. Kit buys Gold in Square's sandbox, so no real money moves.

**Walked through in a browser first.** Every step below was run against a real server, with a screenshot of each Expect:
- Part A on a scratch database set up like one from before Phase 8, then migrated;
- Parts B to H on a blank scratch database, on Friday, December 4.

The run found and fixed six things:
- Day View didn't redraw after a tap. The tap was saved, but the page didn't show it.
- The calendar ticked **Full schedule** while it loaded, then jumped to **Classes I can take**. Now nothing is ticked until it knows.
- On a 320 px phone the view toggle stood three lines and 145 px tall. Now it's at most two lines and 56 px. A first fix made it vanish on both pages; a new spec in a real toolbar catches both.
- The home page and **Today's Classes** opened a different "Can't make it" dialog from the calendar's. Now there's one.
- **I can't make it** was in the delete colour.
- The check box sat at the far right edge of a calendar card, away from the name.

**Corrected 12/4, after Mason's first try.** Part C step 1 left out a click the browser run made: signed out, **Our Classes** in the header opens **All Classes**, and the week is behind its **Weekly schedule** button (now step 2). I've also checked every other click in the run's script against the written steps. That was the only one missing.

**Corrected again 12/4, after Mason's try of Part F.** Step 5 said "use **Next** if you need to"; on a Friday there's none, since the run never looked. The dialog Mason saw, with **Cancel**, came from an `ng serve` started on 12/2 that was still serving an old build. Restart it before going on (8.10). The dialog's title now names the class, "Can't make Knotty Yoga?", in steps 5 and G5. Part H step 4 now sets **Day** again, since the form starts on Monday each time.

**Run again 12/4 at noon, Parts C to H, on a new blank database.** This time each script line is one written click or one written field, and nothing else. Every Expect matched, including:
- Part C's new steps 4, 7 and 8;
- five classes on the home page with no **Next**;
- "Can't make Knotty Yoga?" with **Keep my spot**;
- Part H's 9:45 AM class, "Ended 10:45 AM · You can still mark attendance until 12:45 PM".

**Dates.** The Expects give the dates from the run, a Friday. The steps say "the next Monday", "the next Sunday" and so on. Early in the week, some of those fall in this week, not next, so look one week earlier.

**Covered by the automated tests, not here:**
- no email when you plan a class, and the calendar feed's contents;
- a failed save putting the box back, and a failed plan lookup;
- the layout at phone width: the box right after the name, the toggle on one row;
- a member's mark, and staff check-in, refused after the late window.

**Do Part A first.** It migrates the database you have now. Part B replaces that database with a blank one.

**Setting up**
1. **Server build.** A normal **x64-Debug** build. If you rebuild, stop the server and close the test helper first, since a program that's running can't be rebuilt. It's still pinned to honuware `0512548`, and `ui\` is still on `@honuware/ui` **0.5.0**.
2. **Stop the server** if it's running.

**Part A: your own database, migrated (8.4).** Mason.
1. Open a command prompt in `server\knottyyoga_server\out\build\x64-Debug\src\database_helper` and run `knottyyoga_database_helper.exe --migrate`.
   - Expect: `[migration] event=applied id=app/0020_classes_sort_order` and `[migration] event=applied id=app/0021_class_prepares_for` among the lines. The last reads `[migrate] event=success applied=N skipped=M`.
   - N is 2 (`skipped=23`) if you've run `--migrate` since the database was last recreated. **A database recreated in Phase 7's Part B and not migrated since keeps no record of any migration.** Then N is 25 and `skipped=0`: every migration runs again, harmlessly. The browser run tried both.
2. Run the same command again.
   - Expect: `applied=0 skipped=25`.
3. Start **knottyyoga_the_server.exe**, then run `ng serve` in `ui\`. If one is already running, stop it with Ctrl+C and start it again, so it serves this build (8.10). Sign in as Mason, password `pass`.
4. Click **My Classes**, then **Browse all classes**.
   - Expect: **All Classes** in A to Z order: Aerial Rope, Beginner Knotty Yoga, Beginner Partner Acro, Handstands, Intermediate Partner Acro, Knotty Yoga. A migrated database gives every class **Sort order** 0.
5. Click **Knotty Yoga**.
   - Expect: a green **Start here** under the title, since nothing builds up to it yet, and no **Leads to** line.
   - Expect, in **When it runs**: "Mondays & Wednesdays, 6:00–7:00 PM" and "Saturdays, 10:00 AM–12:00 PM", above **See this class on the calendar**.
6. Go to **Admin ▸ Manage Products** and open the **Class Schedules** card. Under **Class**, choose **Knotty Yoga**, then click **Edit class**.
   - Expect: **Sort order** 0. Scroll down in the box: **Prepares you for**, empty, with "Shown as "Leads to" on this class's page, and as "Build up to it in" on theirs."
7. Click **Prepares you for**, tick **Handstands**, press Esc to close the list, and click **Save**.
8. Under **Class**, choose **Aerial Rope**. Click **Edit class**, type `10` in **Sort order**, and click **Save**.
9. Click **My Classes**, then **Browse all classes**.
   - Expect: Aerial Rope is last now.
   - Click **Knotty Yoga**. Expect: **Start here** still, and "**Leads to:** Handstands".
   - Click **Handstands**. Expect: **How to get here** ends "Build up to it in **Knotty Yoga**".
   - **The production site will look like step 4 after the deploy**, with no **Leads to** lines, until the studio sets each class's **Sort order** and **Prepares you for** the same way. A blank database has them (Part C).

**Part B: a blank database.** Mason.
1. Stop the server. Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`. Start the server again and reload the site. Sign in as Mason again.

**Part C: a visitor (8.3, 8.4, 8.5).** The private window, not signed in.
1. Click **Our Classes** in the header.
   - Expect: **All Classes**, a tile for each class. Signed out, the header's **Our Classes** opens this catalog (Polish 1.8), not the week.
2. Click **Weekly schedule**, at the top of **All Classes**.
   - Expect: **Our Classes**, the rest of this week from today, with no view choice above it. Every class shows a lock and "Requires a membership".
3. Click **Next week**, then **Beginner Knotty Yoga** on the next Sunday.
   - Expect: **Start here** under the title, and "**Leads to:** Beginner Partner Acro, Knotty Yoga". **Pricing** reads "Members only: Silver or Gold membership", with "Silver or Gold membership" a link (8.9).
   - **When it runs:** "Sundays, 10:00–11:00 AM", "Mondays, Wednesdays & Thursdays, 5:00–6:00 PM" and "Tuesdays, 6:00–7:00 PM".
4. Click **Silver or Gold membership** (8.9).
   - Expect: **Memberships**, with the tiers. Go back.
5. Click **Knotty Yoga** in the **Leads to** line.
   - Expect: no **Start here**, since Beginner Knotty Yoga builds up to it. **How to get here** reads "Build up to it in **Beginner Knotty Yoga**". "**Leads to:** Beginner Partner Acro, Handstands, Aerial Rope".
   - **When it runs:** "Mondays & Wednesdays, 6:00–7:00 PM" and "Saturdays, 10:00 AM–12:00 PM".
6. Click **Handstands** in the **Leads to** line.
   - Expect, under **How to get here**: **Required skills** with a **Handstand** pill, with a small down arrow. Then "Requires attending: Knotty Yoga" and "Build up to it in **Knotty Yoga**". No **Leads to**. **When it runs:** "Mondays, 7:00–8:00 PM".
7. Point at the **Handstand** pill, without clicking (8.9).
   - Expect: under the pill, "Able to easily kick up to a wall and hold a belly to the wall handstand for thirty seconds." It stays while you move down onto it, and goes when the pointer leaves.
8. Click the **Handstand** pill, then move the pointer away.
   - Expect: the words stay, and the pill's arrow points up. Click the pill again: they go.
9. Click **See this class on the calendar**.
   - Expect: the month, with "Showing only Handstands." and **Show everything** above it. Handstands on every Monday at 7:00 PM, each with a lock.

**Part D: staff without a membership (8.3).** Mason, in the ordinary window.
1. Click **My Classes**.
   - Expect: three choices above the week, **On my plan**, **Classes I can take** and **Full schedule**, with **Full schedule** chosen. "My Schedule" is gone.
2. Click **Next week**. On the next Sunday's **Beginner Knotty Yoga**, click "Requires a membership".
   - Expect: **Memberships**.

**Part E: Kit becomes a member (8.3).** The private window.
1. Click **Sign In** and sign in as Kit: the address from Phase 4's Part B, password `kit`. Click **My Classes**.
   - Expect: **Full schedule** chosen, as for Mason. While the week loads, none of the three is chosen; that may be too quick to see.
2. Click **Memberships**. On the Gold card, leave **Just me** chosen and click **Subscribe**.
   - Expect: **Subscribe to Knotty Yoga Gold Membership**.
3. In the card box, enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP, and click **Save Card**. Then click **Subscribe & pay**. The amount is for the rest of this month.
   - Expect: **Membership Created!** "You are now subscribed to Knotty Yoga Gold Membership."
4. Click **My Classes**.
   - Expect: **Classes I can take** chosen now. Each class has a check box right after its name: an empty box, "Not planned", "Tap to plan".
5. Click **On my plan**.
   - Expect: "Nothing on your plan this week." with **Show full schedule**.

**Part F: Kit plans the week (8.1, 8.3, 8.6).** The private window.
1. Click **Plan your weekly schedule**.
   - Expect: **My Weekly Plan**, its first sentence ending with the link **Add your plan to your calendar**. The grid has every class Kit can take, none ticked: Sunday's Beginner Knotty Yoga 10:00 AM and Beginner Partner Acro 11:00 AM; Monday's Beginner Knotty Yoga 5:00 PM and Knotty Yoga 6:00 PM; Tuesday's Beginner Knotty Yoga 6:00 PM; Wednesday's Beginner Knotty Yoga 5:00 PM and Knotty Yoga 6:00 PM; Thursday's Beginner Knotty Yoga 5:00 PM and Beginner Partner Acro 6:00 PM; Saturday's Knotty Yoga 10:00 AM.
2. Quickly, one after another: tick Monday's **Knotty Yoga**, Wednesday's **Knotty Yoga** and Thursday's **Beginner Knotty Yoga**.
   - Expect: each ticks the moment you tap it. No spinner, and the grid doesn't reload. Reload the page: all three are still ticked.
3. Click **Add your plan to your calendar**.
   - Expect: **Notification Preferences**, scrolled to **Subscribe to your calendar**, with **Generate link**. Go back.
4. Click the **Upcoming** tab.
   - Expect: the coming classes by day. The next Monday's and Wednesday's **Knotty Yoga** and Thursday's **Beginner Knotty Yoga** read **Going**, "On your weekly plan", with a ticked box. The rest read **Not planned**, "Tap to plan".
5. Click the site's logo for the home page, and find **Upcoming classes**. On the next Monday's **Knotty Yoga** (Going), click its box.
   - **Upcoming classes** covers today and the next three days. On a Friday, as in the run, that's five classes: Saturday's Knotty Yoga, Sunday's two, and Monday's two. It shows five at a time, so there's no **Next**, and Monday's **Knotty Yoga** is last. From Tuesday to Thursday the next Monday isn't in it yet. Use **My Classes** then, as in step 8.
   - Expect: **Can't make Knotty Yoga?** "Let the instructor know you won't be at **Knotty Yoga** (Mon, Dec 7, 6:00 PM). They'll see your note before class." **Note for the instructor (optional)**, **Keep my spot**, and **I can't make it** in the studio's red. *(8.10)*
6. Type `Dentist` and click **I can't make it**.
   - Expect: **Knotty Yoga** struck through, the box crossed and orange, "Can't make it", and "Note: Dentist" under the class.
7. On the next Sunday's **Beginner Partner Acro**, click "Not planned".
   - Expect: **Going**, "Planned": a one-off, not on the weekly plan.
8. Click **My Classes**.
   - Expect: **On my plan** chosen, as you left it in Part E. The page remembers your last choice.
   - Click **Next week**. Expect: Sunday's **Beginner Partner Acro**, "Going", "Planned"; Monday's **Knotty Yoga** struck through, "Can't make it", "Note: Dentist"; Wednesday's **Knotty Yoga** and Thursday's **Beginner Knotty Yoga**, "Going", "On your weekly plan". The other days read "No classes".
   - The box sits right after each name, the name centred beside it.
9. Click **Classes I can take**.
   - Expect: every class Kit can take, with the same boxes on the planned ones and "Not planned" on the rest.

**Part G: the calendar (8.3, 8.6).** The private window.
1. Click **Your Calendar**.
   - Expect: while "Loading the schedule…" shows, none of the three choices is ticked. Then **Classes I can take**, with **My weekly plan** and **Facility** beside it.
2. Click **On my plan**.
   - Expect: only the planned classes. Each chip has a small ticked box, except the next Monday's **Knotty Yoga**, whose box is crossed.
3. Click that Monday's date number.
   - Expect: **Day View** for that Monday, with **Knotty Yoga**: "Can't make it" and "Note: Dentist".
4. Click its box.
   - Expect, at once: **Going**, "On your weekly plan".
5. Click it again.
   - Expect: the same **Can't make Knotty Yoga?** box as on the home page, "(Mon, Dec 7, 6:00 PM)". Type `Dentist` and click **I can't make it**.
   - Expect: "Can't make it" and "Note: Dentist" again.

**Part H: classes earlier today, and the late window (8.2).** Mason, then Kit. Do this part between 3:00 AM and 10:00 PM, so both classes fall on today.
1. Mason: go to **Admin ▸ Manage Products** and open the **Studio Settings** card.
   - Expect: **Late sign-up**: "Keep a class open for sign-up and attendance until **120** minutes after it ends." and "Late arrivals and walk-ins can still be marked until then. 0 closes a class as it ends."
2. Go back to **Manage Products** and open the **Class Schedules** card. Under **Class**, choose **Knotty Yoga**. Under **Class Instances**, click **Perpetual** to open it, then click **Default schedule** under it.
3. Click **Add class schedule slot**.
   - **Day**: today. **Start time**: the quarter hour 15 to 30 minutes ago (the run used `4:30 AM` at 4:55 AM). **Duration (min)** `60`. **Facility** **Knotty Yoga Studio**. **Room** **Main Gym**. Click **Save**.
4. Click **Add class schedule slot** again, for a class that's already over. The form starts on Monday each time it opens, so set every field again (8.10):
   - **Day**: today. **Start time**: an hour and three quarters before the first (the run used `2:45 AM`). **Duration (min)** `60`. **Facility** **Knotty Yoga Studio**. **Room** **Main Gym**. Click **Save**.
   - Expect: both under **Class Schedule Slots**, both on today, for example "Fri · 2:45 AM" and "Fri · 4:30 AM". If one says "Mon", click its pencil, set **Day** to today and click **Save**.
5. Kit: click **Kit** in the header, then **Profile**, then **Today's Classes**.
   - Expect, under **Earlier today**: the 2:45 AM – 3:45 AM **Knotty Yoga**, "**Ended 3:45 AM** · You can still mark attendance until 5:45 AM"; the 4:30 AM – 5:30 AM one, "**Started 26 minutes ago**". Each has a "Not planned" box.
   - The home page's **Upcoming classes** shows the same **Earlier today** group, first, since nothing else is left today.
6. Mason: go to **Admin ▸ Manage Products**, open **Studio Settings**, change 120 to `30` and click **Save**.
   - Expect: "Saved. The studio is using these now."
7. Kit: reload **Today's Classes**.
   - Expect: only the 4:30 AM class. The one that ended is past its 30 minutes and gone.
8. Mason: set it back to `120` and **Save**.
9. Mason: go to **Admin ▸ Manage Products** and open the **Class Schedules** card. Under **Class**, choose **Knotty Yoga** and click **Edit class**.
   - Expect: **Sort order** 30, and under **Prepares you for** (scroll down in the box): Beginner Partner Acro, Handstands, Aerial Rope. Click **Cancel**.
   - Click **My Classes**, then **Browse all classes**. Expect the seed's order, not A to Z: Beginner Knotty Yoga, Beginner Partner Acro, Knotty Yoga, Handstands, Aerial Rope, Intermediate Partner Acro.

### 8.8 Gates
- [x] C++ on Windows and Linux, with all four programs built.
  - Windows: 6,038 passed. Linux, against honuware's pinned SHA: 6,038 passed, and all four programs built.
- [x] Angular on Windows and Linux.
  - Windows: 4,969 passed. Linux: 4,969 passed.
  - The first Linux run failed one spec that passed on Windows: a short class name and the widest check box sharing one line at 320 px. The layout was right; the spec assumed Windows' font widths (8.6's last *As built* note).
- [x] `ng build` and lint.
  - Both clean, after lint caught three `!(… | async)` checks in the calendar's template; they're written as `=== null` and `=== false` now.
  - The build's size warnings are the same files as before. `class-detail.component.scss` grew from 6.15 to 6.97 kB with **How to get here** and the weekly times, against its 4 kB budget.
- [x] A strict audit of Our Classes, the calendar, My Weekly Plan, Today's Classes, the home page and a class page.
  - The public pages (home, Our Classes, All Classes, a class page, the calendar) and every layout spec: 548 passed, 6 failed.
    - Two are 5.11's known staff-table bug on a phone, as in Phase 7.
    - Four were Our Classes' row spec, at four sizes. It expected a state chip on every row, and since 8.6 a row only has one when it has something to say. The spec checks the chips that are there now, and that there's at least one: 7 passed.
  - My Weekly Plan 14, Today's Classes 14, Class Schedules 14 and Studio Settings 7, all passed.
  - Every page in the walkthrough was also checked by eye in a browser, and the view toggle at 320 px.

### 8.9 From Mason's first try of Part C *(business_logic/scheduling + endpoints + ui; 12/4/2026)*
Mason, on a class page: "for the pricing where it says Members only: Gold membership, I would like that Gold membership to be a clickable link to the Memberships page. For required skills, I would like hovering over or clicking the skill to show the description text for the skill under the skill pill."
- [x] **The skill's description reaches the class page.** It only had the skill names; the description is on the skill (**Admin ▸ Manage Products ▸ Skills**, the same words the "Skill required" dialog shows).
  - `RequirementLiteralView` reads `skill_levels.description` with the name. `ClassDetail` gains `requiredSkillDescriptions` (name, description), in the same order as the names.
  - The class detail endpoint sends `required_skill_descriptions`.
  - Tests: the access helper, the catalog reader (one skill with a description, one without), the key-value conversion, the endpoint, and the seed through the reader (Handstands' page carries the seed's Handstand description).
- [x] **Members only links each membership name** to Memberships (`/shop`), in the Leads to links' colour. "Silver or Gold membership" is one link, since it's one requirement; two requirements are two links.
- [x] **The Required skills pills open their description underneath:**
  - Hovering with a mouse previews it. It stays while the mouse is anywhere over the pills or the words, so they can be read.
  - A click or tap opens it until the pill is clicked again or another is opened. Enter and Space do the same; Escape closes it.
  - A pill has a small arrow that turns up when it's open. One whose skill has no description is a plain label with no arrow.
  - Signed in, the pills keep their held (green tick) and missing (red cross) marks.
  - The pills are 32 px high with a 44 px tap area.
  - *As built:* a small component of its own, `skill-pills`, so the class page's stylesheet stays under its 8 kB limit. A finger's tap doesn't count as a hover, so a second tap closes the pill.
- [x] Specs: the pills (open, close, hover, touch, keyboard, held marks, no description, tap area, words under the pill), the class page (links, pills built from the server's descriptions, signed in, skills lookup failed), the mock and the network mapping.
- [x] Gates, and Part C of the walkthrough updated and run in a browser.
  - Windows: C++ 6,041 passed, Angular 4,991 passed. Linux, against honuware's pinned SHA: C++ 6,041 passed with all four programs built, Angular 4,991 passed. `ng build` and lint clean. `class-detail.component.scss` went down from 6.97 to 6.53 kB; the pills' own stylesheet is under its budget.
  - Part C run as written on a blank database: the link opens **Memberships**; pointing, clicking and tapping the pill (desktop, 320 and 390 px) show and hide the words; the tap area is 44 px. Signed in without the skill, the pill keeps its red cross.
  - No strict audit of the class page: the audit's test data has no class with a required skill or a members-only line, so it would never show the pills or the links.

### 8.10 From Mason's try of Part F *(ui; 12/4/2026)*
Mason, on Part F step 5: "There is no Next. When I click on the Going button, your instructions say it should say Can't make it? The window actually says Can't make Knotty Yoga? Which is better but your instructions are wrong. In the document, you say the options should be Keep my spot and I can't make it. The windows says Cancel and I can't make it. I'd rather it say Keep my spot".
- [x] **Why the window differed: the running `ng serve` was serving an old build.** It was started on 12/2. Its home page still opened the note dialog that 8.6 deleted, which had the class in its title and **Cancel**. None of 8.6's or 8.9's changes were in what it served, though the source has them. **Restart `ng serve`** (Ctrl+C, then `ng serve` again) and reload. If its window shows a red error from earlier, that's what stopped it picking up changes.
- [x] **The one dialog's title names the class:** "Can't make Knotty Yoga?", as the old home page dialog did. The buttons stay **Keep my spot** and **I can't make it**.
  - Spec: the dialog's title reads "Can't make Knotty Yoga?" for Knotty Yoga.
- [x] **Step 5 said "use Next if you need to"**, and on a Friday there's none. It now says what the list holds on a Friday, and what to do on a day when the next Monday isn't in it. Part G step 5 names the new title.
- [x] **Part H step 4 left out the Day** (Mason, 11:45: "the 10am class isn't listed even though it is less than two hours ago"). The **Add class schedule slot** form starts on Monday each time it opens. Step 4 said only "Do it again" with a start time and duration, so Mason's 10:00 slot was saved for Monday and Today's Classes was right to leave it out. The run's script chose today in both forms; the step didn't say to. Step 4 now lists every field.
  - Checked every field the run's script filled against the written steps, not just its clicks. That was the only one left out, apart from an optional card nickname in Part E.
- [x] Gates, and Parts D to H run in a browser as written: the same gates as 8.9. The first Windows Angular run failed one older dialog spec that still looked for "Can't make it"; it checks the new title now.

---

# Phase 9 — Speed

T18, T43, T45, T46, G10, A9 (the slow calendar) and P11.

### 9.1 Measure first *(server_components: testing; knottyyoga)*
- [x] A **query-counting transaction provider** for tests: it wraps the test provider and counts statements. Its own test.
  - honuware's `CountingTransaction` (`test/src/util/counting_transaction.h`). It wraps the test's own transaction, so the rows and answers are real, and keeps the statements to show where they go.
- [x] Baselines, recorded here before any change: queries and time for `/api/site_info`, `/api/calendar` (90 days), `/api/me/upcoming_classes` (90 days) and `/api/classes/<id>` on the seeded schedule; and the signed-out home page's time to first paint (Playwright, against `ng serve` and the local server).
  - The server's numbers come from `SeededStudioSpeedTest` (`database_helper/seeded_studio_speed_test.cpp`). It seeds the studio as `--recreate_database` does, pins the clock to Monday 7 December 2026, 9:00 AM, and counts every statement. Linux, before any Phase 9 change:

    | Page | Queries | Time | Size |
    |---|---|---|---|
    | `/api/site_info` | 215 | 426 ms | 1,444 bytes |
    | `/api/calendar`, 90 days, signed out | 2,775 | 1,363 ms | 125,806 bytes |
    | `/api/classes/<id>` (Knotty Yoga) | 501 | 157 ms | 6,122 bytes |
    | `/api/calendar`, 90 days, a Gold member | 2,814 | 1,345 ms | 123,147 bytes |
    | `/api/me/upcoming_classes`, 90 days, a Gold member | 2,394 | 2,051 ms | 82,570 bytes |

  - Where the queries went: a column-list lookup on every row read (276 on the calendar, 571 on upcoming classes), and four reads per class per day to work out the schedule (the run, its schedule, that day's slots, then each occurrence's saved row). Then, per occurrence: the teacher's name, the co-instructors, the booking window, the facility, the room and the prerequisite.
  - **First paint was measured late**, after the UI changes, by serving Phase 8's committed UI next to Phase 9's. Both were production builds against the same Phase 9 server, so this compares the UIs only; the server's gains are in 9.5's table. The script is `p9_heading_why.mjs` (Playwright, seven fresh browsers each, medians): the time from opening the address to the first heading showing.

    | Signed-out home page | Phase 8 UI | Phase 9 UI |
    |---|---|---|
    | First visit: first paint | 180–184 ms | 196–204 ms |
    | First visit: the heading shows | 341–346 ms | 313–328 ms |
    | Second visit: the heading shows | 230 ms | 228–234 ms |
    | First visit: the page's data arrives | 320–326 ms | 232–239 ms |

    Phase 8's heading waited for the studio's fonts, which the app loaded after it started. With Google's font stylesheet answered instantly, one of its runs still took 832 ms. Phase 9's heading doesn't depend on it.
  - An earlier script reported Phase 9's first-visit heading as 200 ms *later*. It started timing only after the load event plus 300 ms. The load event now comes later, because the page names its fonts in the head and the browser fetches the font files during the load. Nothing the visitor sees is later.

### 9.2 `site_info` from memory *(server_components: platform)*
- [x] `SecretsHelper::LookupMany(names)` reads every slot in **one** query.
- [x] A per-site cache of the finished answer. It is cleared by any `config_secrets`, site-font or provider write in this process, and kept at most 60 s so other replicas catch up.
  - `Branding::SiteSettingsCache` on the `WebApp`, keyed by site and database. Each write bumps `Secrets::SiteSettingsGeneration()`, and an answer built under an older generation is never kept.
- [x] `ETag` and `Cache-Control: public, max-age=60`; a matching `If-None-Match` gets 304.
  - Manage ▸ Site Theme, Site Fonts and Page Content ask past the browser's copy (`?fresh=1`), so a save shows on the admin's own next load at once.
- [x] The three content fields this app no longer reads (`site_hero_headline`, `site_hero_image_url`, `site_about_markdown`) stay. CommunityFinder may use them; to verify.
  - Kept. Whether CommunityFinder reads them is still to check in that repo; nothing here depends on it.
- [x] Tests:
  - ≤ 4 queries, through the counter
  - a `set_secret` shows on the next call
  - a 304 on a matching tag
  - two sites don't share a cache entry (the existing two-tenant harness)
- [x] *(Carried from 5.11.)* honuware's `quick_account_welcome_mail.cpp` sets `font-family: Arial` itself.
  - 5.11's mail layout moves from the app into honuware's mail code, so the app's emails and this one share it: the studio's body font first, then Arial, and the theme's colours.
  - Same test as 5.11's: no hard-coded `font-family` or grey.
  - Done: the layout lives in honuware's mail code now, and the app's `mail_layout.cpp` is gone. The welcome mail's password line is the body font, spaced out, not a monospace face.

### 9.3 First paint doesn't wait *(ui)*
- [x] `SiteConfigService` applies the last site config from `localStorage` at once, then fetches in the background and re-applies if it changed. A first-ever visit applies the built-in defaults instead of waiting. Every read and write is wrapped, so private mode works.
- [x] Sign-in and site info start together at boot, not one after the other (needs 9.6).
- [x] `PreloadAllModules` gives way to preloading the routes linked from the current page, so the lazy chunks stop competing with the first page.
  - `LinkedRoutesPreloading` (`core/routing/linked-routes-preloading.ts`).
- [x] Specs: cached, uncached, and a changed config; and the boot order.

### 9.4 Fonts at first paint: the server fills in the page head *(server_components: platform; knottyyoga; ui; ui/package; OQ-22, decided)*
**Decided: OQ-22's option D.** The fonts stay a database setting, and the first byte of the page already names them. This is the biggest item in Phase 9: about twice the size of 9.8, plus a CloudFront change to how page addresses are served.

- [x] **The template** *(ui, ui/package)*:
  - The built `index.html` gets one marked block in its head, `<!-- site-head -->` … `<!-- /site-head -->`. The block holds the defaults (the seed's font address and the site's name), so `ng serve` and a direct S3 read still work.
  - The build stops inlining the Google Fonts CSS, since that would bake in the build's fonts (D7).
  - `deploy_ui.sh` also uploads the file as `shell/index.html`.
  - A spec checks the built file has exactly one block.
  - Built: the block holds an empty `<title>` (5.11: the tab is named once the studio's settings load) and the seed's Roboto and Barlow links. The site's name isn't in it, since the platform's build has no studio.
  - Angular's production build has `optimization.fonts: false`. Critical CSS is still inlined.
  - The "spec" is `ui/package/site_head_check.mjs`, since Karma can't read the built file. `build_ui_release.sh` runs it on the staged `index.html` and refuses to ship without exactly one block inside the head; `deploy_ui.sh` runs it again. Its tests: `node --test package/site_head_check.test.mjs`, which also checks the source `index.html`.
  - `deploy_ui.sh` uploads `shell/index.html` straight after `index.html`, with the same always-revalidate header, and invalidates `/shell/*` too.
- [x] **The server keeps a copy of the template** *(server_components: platform)*:
  - It fetches `/shell/index.html` through CloudFront at start-up, then at most once a minute with `If-None-Match`. A UI deploy reaches it within a minute, so the script names always match the live build.
  - To verify: the server can reach its own CloudFront address. It already reaches Square and SES.
  - Until the first fetch succeeds, it answers 503, and CloudFront serves its last good copy (below).
  - Built: `Branding::PageShellSource`, set from **`HONUWARE_SHELL_URL`** (in CLAUDE.md's table). Unset, as in local development, means no page route: `ng serve` serves the pages.
  - Each fetch has a 10-second limit. The HTTP client had no time limit at all before; `HttpRequest::timeoutMilliseconds` is new, with its own test.
  - A failed fetch, or a file without exactly one block, keeps the last good copy and logs a warning. The start-up line says whether the first fetch worked.
  - The 503 says `Retry-After: 10` and `no-store`, so CloudFront doesn't keep it.
  - Still to verify on the EC2: that it can reach its own CloudFront address (step 5 below).
- [x] **A page route for every address outside `/api/`** *(server_components: platform)*, through Crow's catch-all. It returns the template with the block filled in, everything HTML-escaped:
  - **Fonts:** the `preconnect`s and stylesheet links from the site's font rows. They're the addresses `SiteConfigService` applies after start-up, so that link becomes a cache hit.
  - **The site's own tags:** title, description and theme colour, from `site_info` (9.2's cache).
  - **Per-page tags from an app hook** *(knottyyoga)*: one for the class, instructor and event pages that looks up the page's title, description and photo (13.1). Any other address gets the site's defaults. A request for `/` arrives as `/index.html` (the distribution's default root object) and gets the home page's tags.
  - **Caching:** kept per site and address for at most 60 s, and cleared by the writes that clear 9.2's cache. With CloudFront's 60 s on top, a Site Theme or font save shows within a minute. No timer is needed.
  - `Cache-Control: public, s-maxage=60, stale-if-error=86400`. CloudFront then answers most visits itself, and keeps serving the last good page if the server is down.
  - Built: `endpoints/page_route.cpp` in honuware. What goes in the block:
    - **Title:** the Site Theme browser title, or else the studio's name. A page of its own reads "Aerial Flow | Knotty Yoga".
    - **Description:** the hero subline, or the page's own.
    - **Picture:** the logo, or the page's own photo, as an absolute address.
    - **The page's address:** the site's own address, taken from the sign-in address `site_info` already sends.
    - **Theme colour:** the primary colour.
    - **Fonts:** the font links.
    - **Link previews:** `og:` and `twitter:` tags. A tag with nothing to say is left out.
  - **The app's hook** (`PageContent::LookupAppPageTags`, knottyyoga):
    - `/classes/<id>`: an active class's name, its description as plain text (Markdown stripped, about 200 characters) and its photo.
    - `/instructors/<id>`: the teacher's name, bio and photo.
    - `/shop/event/<id>`: the event's listing title (or product name), its listing description and its listing or product photo; a class-linked one falls back to the class.
    - Photos use `get_scaled_photo` at 1200 × 630 until 9.8's public route exists.
  - **Caching:** the cache key includes the template's ETag, so a UI deploy is served at once.
  - **Cookies:** the route reads no session cookie, so a cached page can never set one (a new `EndpointAuthHelper::InitializeTenantOnly`).
  - **Other addresses:**
    - An unknown `/api/...` address keeps Crow's 404.
    - A HEAD for a page address gets 404, since Crow answers HEAD itself before the catch-all.
    - A POST to a page address gets 404.
- [ ] **CloudFront** *(Mason, in the console, from steps written here when the item is built; Deploying to AWS records it)*:
  - **Superseded 12/7/2026 by Phase 15.1 Part D.** That version adds `favicon.svg`, `apple-touch-icon.png`, `VERSION` and `MANIFEST.txt` to S3, and leaves `X-Honuware-Site` out of the cache key.
  - The default behaviour (page addresses) goes to the server.
  - New behaviours keep the built files on S3: `*.js`, `*.css`, `/media/*`, `/assets/*`, `/shell/*` and the favicon files.
  - The SPA error-page fallback goes, since the server now answers every page address.
  - **Not yet; this goes with the next deploy, in this order.** Each step names the console screen.
    1. **Deploy the server and the UI first** (the new `deploy_ui.sh` uploads `shell/index.html`). Check `https://dv1tgxa9ok30f.cloudfront.net/shell/index.html` shows the page source with one `site-head` block.
    2. **EC2:** add `HONUWARE_SHELL_URL=https://dv1tgxa9ok30f.cloudfront.net/shell/index.html` to `/etc/knottyyoga/server.env`, then `sudo systemctl restart knottyyoga-server`. `journalctl -u knottyyoga-server -n 50` should show `Page shell: https://… (fetched)`. If it says `(not yet reachable)`, stop: the server can't reach CloudFront, and step 5 would take the site down.
    3. **CloudFront → the distribution → Behaviors → Create behavior**, five times, each with origin **the S3 origin**, **Redirect HTTP to HTTPS**, GET and HEAD, cache policy `Managed-CachingOptimized`, response headers policy `Managed-SecurityHeadersPolicy`. Path patterns: `*.js`, `*.css`, `media/*`, `assets/*`, `shell/*`. Then one more for `favicon.ico`.
    4. **Behaviors:** check the order is `api/*` first, then the six new ones, then Default. Move with **Move up / Move down** if not.
    5. **Behaviors → Default (`*`) → Edit:**
       - Origin: **the API origin** (the EC2).
       - Allowed methods: GET, HEAD.
       - Cache policy: **Create cache policy**, named `knottyyoga-pages`: minimum TTL 0, maximum 86400, default 60. Its cache key has the header `X-Honuware-Site`, no cookies, no query strings, with Gzip and Brotli on.
       - Origin request policy: `Managed-AllViewerExceptHostHeader`.
       - Save.
    6. **Error pages:** delete both custom error responses (403 and 404 → `/index.html`).
    7. **Invalidations → Create invalidation:** `/*`.
    8. Check: open the site, view the page source, and the `site-head` block has the studio's title and fonts. Open a class page's source; its title is the class's. `Deploying to AWS.md` gets these steps as done.
- [x] **Tests:**
  - the page carries the seeded font address; after a font change through Site Theme's endpoint, the next request carries the new one
  - a class page has that class's title, description and photo; an unknown address gets the site's defaults; `/index.html` gets the home page's
  - a class name containing `<`, `"` or `&` comes out escaped, as a stored-XSS guard
  - `/api/…` never reaches the page route
  - two sites get their own heads (the two-tenant harness)
  - the template is fetched again when its ETag changes, and the old copy is kept when a fetch fails (test HTTP client)
  - the cache header
  - In honuware's `page_route_test.cpp`, `page_head_test.cpp` and `page_shell_source_test.cpp`. The app's hook has its own tests in `app_page_tags_test.cpp`: the class, instructor and event tags, an inactive or missing class, and addresses that aren't the app's.
- [x] The leftover D-DIN `@font-face` rules go (`mixins/_fonts.scss`).
  - Already gone in 5.13: there's no `mixins/_fonts.scss` and no font files in `assets/`. Checked again in the built CSS (9.7).

### 9.5 The schedule pages *(business_logic/scheduling + catalog)*
- [x] **Calendar and upcoming classes:**
  - per-request lookups for facility names, instructors, a class's advance days and each slot's predecessor
  - slots read once per range, not once per day
  - Built:
    - The schedule is worked out once per class per range. Its runs, their schedules and their slots are read once, then each day is matched against them in memory.
    - Each slot's saved sessions over the range come in one query (`EventSessions::GetBySlotsAndDateRange`).
    - Names, rooms, facilities, co-instructors (`EffectiveInstructorHelper::RememberSlotTeams`), prerequisites and each product's booking window are each read once per request.
    - A member's own skips and one-off adds are one read for the range, not one per class.
    - The data layer keeps each table's column list for the length of a transaction, which had been a quarter of all queries.
- [x] **Class page:** no 120-day derivation for a recurring class; the session count is a `COUNT`.
  - The count is `EventSessions::CountUncancelledByClass`.
  - **The 120-day derivation stays.** With the changes above it costs a handful of queries, and the whole page is now 57 queries (from 501). Dropping it would change what the page lists.
- [x] Tests:
  - the query count for each endpoint is below a ceiling set from 9.1's baseline (target ≥ 5× fewer)
  - the answers are identical to before on the seeded schedule (captured before the change and compared after)
  - `SeededStudioSpeedTest` fails if any page makes more than a fifth of its 9.1 count.
  - **Identical, byte for byte:** the five answers were saved before any change and again after, from the same seeded studio with the clock pinned. All five match. New tests: `GetBySlotsAndDateRangeReadsTheRangesRowsInOrder`, `CountUncancelledByClassCountsThisClassesLiveSessionsInTheRange` and `RememberedSlotTeamsAreReadOnceAndForgottenWhenAskedAgain`. The calendar, attendance-template and catalog helpers' existing tests pass unchanged.
- [x] Record the after numbers next to the baselines.

  | Page | Queries before → after | Time before → after (Linux) |
  |---|---|---|
  | `/api/site_info` | 215 → **4** | 426 → 10 ms |
  | `/api/calendar`, 90 days, signed out | 2,775 → **146** | 1,363 → 39 ms |
  | `/api/classes/<id>` | 501 → **57** | 157 → 9 ms |
  | `/api/calendar`, 90 days, a Gold member | 2,814 → **177** | 1,345 → 46 ms |
  | `/api/me/upcoming_classes`, 90 days, a Gold member | 2,394 → **119** | 2,051 → 24 ms |

  The times are inside a test, against a database on the same machine. Production adds a network round trip per query, so the drop in queries matters more there than these times show.

### 9.6 Requests in parallel *(server_components + knottyyoga + ui)*
- [x] Verify the comment in `ServerAccessProxy`: does the server still refuse two requests from one session at once? The pool now waits instead of failing (F13). Write a server test that makes two requests from one session at once, with a pool of 2.
  - It doesn't. `ConcurrentSessionRequestsTest` (honuware) runs a live server on a real pool of 2 over a scratch database. One signed-in session sends ten `get_user_info` and ten `/api/me` requests from two threads at once. Every one answers 200 as that person, and the pool never grows past 2.
  - The test hung the suite once while it was being written: a request thread threw, and that skipped stopping the server. It now records each request's error and always stops the server, so a failure fails instead of hanging.
- [x] Fix whatever that finds, including the `/api/remember` rotation race (11.3).
  - Nothing to fix from the test. The `/api/remember` race doesn't come from 9.6: the browser calls it once, at start-up, before any page's requests. It can still happen with two tabs opened at the same moment, as it could before. That stays 11.3's.
- [x] The fixed tenant's pool size comes from the app config, default 4 (OQ-30).
  - `kFixedTenantMaxConnections` in `app_database_config.h`, with `app_tenant_resources_test.cpp` checking the pool is four.
- [x] The browser allows 4 requests in flight instead of 1.
- [x] Tests: the concurrency test; the proxy spec (4 in flight, the 5th waits).
- [x] **Two first signups at once** (OQ-46, added in v0.9; 2.2's test). Two connections each start the same person's first membership at the same moment, on committed rows in a scratch database, since a test's rolled-back transaction can't be seen from a second connection. Exactly one succeeds. The other gets 2.2's "you already have a membership" question, not a second membership. 2.2's lock test (`FOR UPDATE` on the person's row) stays.
  - Done: `SubscriptionHelperConcurrencyTest.TwoFirstSignupsAtOnceMakeOneMembership`, with a pool of 2. Both transactions are open before either signs up. One succeeds; the other gets "you already have a membership" with that membership attached, and there is one subscription row.

### 9.7 The page shell and the CDN *(ui/package)*
- [x] With 9.4, the page comes from the server with `s-maxage=60`, so CloudFront stops checking on every visit. S3's `index.html` is then only the template behind `shell/index.html`, which the server re-reads with `If-None-Match`. To confirm in `deploy_ui.sh` that the deploy still invalidates both.
  - Confirmed: `INVALIDATE_PATHS` has `/index.html` and `/shell/*`. The deploy never deletes the previous build's scripts (no `--delete`; pruning is opt-in), so a page that still names them works during the minute or two before the server and CloudFront pick up the new shell.
- [x] Critical CSS stays inlined (D7). After 9.4, check the served page no longer carries the font CSS twice.
  - Checked on a production build: one `site-head` block, one Google Fonts stylesheet link, no `@font-face` in the page, one inlined critical-CSS `<style>`, and no D-DIN in any built stylesheet. The served page's fonts are the server's links in the block, so they're never baked in twice.
- [x] After numbers for first paint, next to 9.1's.
  - In 9.1's second table. Locally the UI is a little faster to its first heading (about 20–30 ms) and gets the page's data about 90 ms sooner, since sign-in and the site's settings are asked for together (9.3, 9.6). On one machine there's no network delay to save; the bigger wins are the server's (9.5) and CloudFront's (9.4, 9.8), which only the live site will show.

### 9.8 Public photos from CloudFront's edge *(server_components: platform; @honuware/ui: access; ui/package; OQ-21)*
- [x] **Measure first** (9.1): how many photo requests the home page and Gallery make, and how long each takes.
  - Measured with `p9_first_paint.mjs`, Phase 8's UI next to Phase 9's, against the same local server (medians of five):

    | | Phase 8 | Phase 9 |
    |---|---|---|
    | Home page: photo requests | 10 | 20 (10 redirects, 10 pictures) |
    | Home page, first visit: the slowest photo | 94–97 ms | 77–83 ms |
    | Home page, second visit: the slowest photo | 91–104 ms | 2–4 ms |
    | Gallery: photo requests | 7 | 14 (7 redirects) |
    | Gallery, second visit: the slowest photo | 68–70 ms | 3–5 ms |

  - On a second visit every picture now comes from the browser's own copy. Before, each one went back to the server, which read it from the database again.
  - A first visit costs one redirect per picture. Locally each takes a couple of milliseconds; on the live site CloudFront answers them itself once 9.8's cache policy is in.
- [x] **A public photo route:** `GET /api/public_photo/<table>/<id>/<width>/<height>?v=<stamp>`.
  - It serves only the tables `get_scaled_photo` already treats as public (the class, instructor, gallery and carousel photos; to list them from the code). Anything else gets 404. People's own photos stay on `get_scaled_photo`, `private, no-cache` (F20).
  - `v` is the photo's update stamp, so a replaced photo has a new address.
  - It sends `Cache-Control: public, max-age=31536000, immutable`. A stale `v` gets a redirect to the current one.
  - Built in honuware (`endpoints/public_photo.cpp`). The public tables, from `app_public_photo_tables.cpp`: classes, instructors, products, product listings, locations (`facilities`), home-page sections, About sections and carousel photos. The app's per-row rule (H15) applies too: a row it keeps private is a 404 here.
  - **A missing `v` is redirected as well as a stale one.** The 302 points at the same address with the current stamp, and is kept 60 s (`public, max-age=60`). So a page can name a picture without knowing its stamp; see the next item for why.
  - It reads no session cookie and sets none, like the page route, so one cached copy suits everyone.
  - The size limit is shared with `get_scaled_photo`: `ImageHelper::ClampToMaxScaledSize`, with its own test.
- [ ] **CloudFront:** a `/api/public_photo/*` behaviour, placed ahead of `/api/*`. It caches on the full URL (query included) and forwards no cookies. Nothing ever needs invalidating, because a new photo has a new URL.
  - Done by Mason in the console, from steps written here when the item is built. Deploying to AWS records the behaviour.
  - **Superseded 12/7/2026 by Phase 15.1 Part A2,** which leaves `X-Honuware-Site` out of the cache key.
  - **Steps, for the next deploy, after 9.4's** (CloudFront → the distribution):
    1. **Policies → Cache → Create cache policy**, named `knottyyoga-public-photos`: minimum TTL 0, default 60, maximum 31536000. Cache key: header `X-Honuware-Site`, query string **Include specified query strings** with just `v`, no cookies. Gzip and Brotli off (the pictures are already compressed).
    2. **Behaviors → Create behavior:** path pattern `api/public_photo/*`, origin **the API origin**, **Redirect HTTP to HTTPS**, GET and HEAD, the cache policy from step 1, origin request policy `Managed-AllViewerExceptHostHeader`.
    3. **Behaviors:** move it **above** `api/*` (**Move up**), so it's matched first.
    4. Check: open a class page, then the class's picture in a new tab. Its address ends `?v=` and a long number, and a second load is `X-Cache: Hit from cloudfront`.
- [x] `PhotoUrlBuilder` builds public photo URLs with the stamp. The pages that show public photos use it.
  - **Changed: the app builds the addresses itself, without the stamp.** None of the endpoints that list classes, teachers, products or sections sends a photo's stamp. Sending one would mean changing each of them and `@honuware/ui`'s `PhotoUrlBuilder` (a library release), so the route redirects instead. The cost is one small redirect per picture per minute, which CloudFront answers itself once step 1 is in place. The bytes stay cached for a year.
  - `ui/src/app/shared/utils/public-photo-url.ts` (`publicPhotoUrl`). Moved onto it: the class, teacher, product, listing, location, home section, About section and carousel builders, so every public page and the account pages that show the same pictures.
  - The manage screens stay on `get_scaled_photo`, so a photo an admin has just replaced shows at once: Instructors and Class Schedules use a new `manageCoverPhotoUrl`, and Page Content, Locations and Image Carousels build their own.
  - People's photos, skill badges and blog pictures aren't public tables, so they stay on `get_scaled_photo` too.
- [x] Tests:
  - the header on each route
  - a private table refused on the public route
  - a stale stamp redirected
  - a replaced photo's URL changes (library spec)
  - `public_photo_test.cpp` (honuware): the year-long header and no cookie on the current stamp; the minute-long redirect with no stamp; a stale stamp redirected, and a replaced photo's new stamp; an unlisted table, no public list, a row the rule refuses and a row without a photo each a 404. `get_scaled_photo`'s own tests still pass, so its headers are unchanged.
  - The replaced photo's new address is checked in that server test, since the browser's address no longer carries the stamp. The UI specs check each builder names the public route, and `cover-photo-url.spec.ts` checks the manage screens still use `get_scaled_photo`.
- [x] **No in-memory cache in the server yet.** Once CloudFront answers repeat requests, the server only sees each photo's first request per edge location. If 9.1's numbers show those first views are slow, a small LRU cache of scaled bytes in the server is the next step (OQ-21).
  - Not needed now: a first view's slowest picture is under 100 ms locally, read from the scaled copy already in the database. To revisit only if the live site's first views are slow.

### 9.9 Gates and the walkthrough
- [x] Gates on Windows and Linux, against the local honuware checkout (before honuware was pushed; the pinned gates are under the next item but one).
  - honuware: 2,061 on Windows and on Linux.
  - knottyyoga C++: 6,128 on Windows and on Linux, all four programs built on Linux (6,127 before `CountUncancelledByClass` got its own test).
  - CommunityFinder C++, Linux: 2,665, all four programs built.
  - Angular: 5,027 on Windows and on Linux. `ng build` and lint clean; the three stylesheet-size warnings on manage pages are older.
  - `site_head_check.test.mjs`: 4 on Linux.
  - Found by the gates: `app_page_tags_test.cpp` was missing an include, and `NewcomerLinkTest.SiteInfoCarriesTheLinkUnderAppNewcomer` added its row through a table helper. That's a path that doesn't clear 9.2's cache, so the test got the cached answer. The test now says the settings changed, as the Page Content save does.
- [x] The walkthrough below, run in a browser as written on a blank database, before Mason tries it.
- [x] **Mason:** push honuware, then bump `GIT_TAG` in knottyyoga's and CommunityFinder's `CMakeLists.txt` to that commit.
  - Pushed as **`7635ec2`** (12/4), CI green. Both apps' `GIT_TAG` bumped to it.
  - Pinned gates, each cloning `7635ec2` (checked in the build folder): knottyyoga C++ 6,128 on Windows and on Linux, with all four programs built on Linux. CommunityFinder C++ 2,665 on Windows and on Linux, with all four programs built on Linux.
  - Your Windows `x64-Debug` build folder is back on the pinned commit.
  - The walkthrough was run once more against that build, on a fresh blank database. All 33 Expects matched.
- [ ] **Mason, at the next deploy:** the CloudFront steps in 9.4 and 9.8, after the server and the UI are deployed.

#### Testing Phase 9 locally
Phase 9 makes the site faster without changing what it shows, so most of it is covered by the automated tests (9.5's answers are byte-for-byte the same as before). This walks through the parts you can see:
- the pictures, now at addresses that can be kept a year;
- a replaced picture showing up;
- a Site Theme change showing up;
- the calendar.

Use two windows: an ordinary one for Mason, and a private one for a visitor who never signs in.

**Walked through in a browser first,** on Friday, December 4, against a real server on a blank database, with a fresh `ng serve`. The script makes one action per written click or field and asserts all 33 Expects word for word. Every one matched, and a screenshot of each was checked by eye. It hit both sides of the one-minute rule: reloaded 11 seconds after Part A, the private window still showed the side planks, and after the minute, the handstands. The calendar's month took 0.4 s, **Full schedule** 0.2 s and the next month under 0.1 s, on the Debug server.

**One rule runs through Parts B and C.** A visitor's browser keeps a picture's current address, and the site's settings, for a minute. So the private window shows a change a minute after **it last loaded the page**, not a minute after the save. If it shows the old picture or title, wait until a minute has passed since its last load, then reload. Your own window shows your change at once, because the manage pages ask past the browser's copy.

**Covered by the automated tests, not here:**
- 9.4's page head (fonts, title and link previews in the page as served). Locally `ng serve` serves the pages, so the server's page route isn't in the path; it starts at the next deploy, with 9.4's CloudFront steps.
- 9.1 and 9.5's query counts, and the schedule pages' answers being the same as before.
- 9.3's remembered settings at start-up and the boot order, and 9.6's requests in parallel.
- 9.8's headers: a year for the current address, a minute for the redirect, no cookie, and a private table or row refused.

**Setting up**
1. **Stop the server** and close the test helper, since a program that's running can't be rebuilt.
2. **Server build.** In Visual Studio, choose the plain **x64-Debug** configuration and build. It's pinned to honuware **`7635ec2`**, which has Phase 9's changes. `ui\` is still on `@honuware/ui` **0.5.0**.
   - The build folder was pointed at the local honuware checkout for the gates, and is back on the pinned commit now. If Visual Studio still names the local checkout when it configures, use **Project ▸ Delete Cache and Reconfigure**.
3. **A blank database.** Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
4. **Start the server.** Then stop `ng serve` in `ui\` with Ctrl+C and start it again, so it serves this build.

**Part A: a visitor's pictures (9.8).** The private window.
1. Open the site.
   - Expect: the home page with every picture showing: the big photo at the top, the safe-space badge, the three studio photos in the carousel, the **Get Started** banner, the pictures beside **Why Knotty Yoga**, **Types of classes** and **Additional health services**, and the **Come join the fun!** banner near the bottom.
2. Click **Our Classes** in the header.
   - Expect: **All Classes**, with a picture on each of the six tiles.
3. Click **Knotty Yoga**.
   - Expect: the class page, and on the right a picture of people side-planking with one foot in red fabric slings.
4. Right-click the picture, choose **Open image in new tab**, and switch to that tab.
   - Expect: the picture, and an address with `public_photo/classes/` in it that ends `?v=` and a long number. Note the number, then close the tab.

**Part B: Mason replaces the picture (9.8).**
1. In Mason's window, open the site, click **Sign In** and sign in as Mason, password `pass`.
2. Go to **Admin ▸ Manage Products** and open the **Class Schedules** card. Under **Class**, choose **Knotty Yoga**.
   - Expect: the side-planks picture at the left of the class's card.
3. Click **Edit class**.
   - Expect: **Edit class**, with the same picture under **Photo**.
4. Under the picture, click **choose file**. Pick `Handstand.jpg` from `server\knottyyoga_server\src\database_helper\img`.
   - Expect: "Processing...", then a picture of people in handstands, each with a partner holding their hips.
5. Click **Save**.
   - Expect: the handstands picture on the class's card at once.
6. In the private window, reload Knotty Yoga's page.
   - Expect: the handstands picture. If this window loaded the page less than a minute ago, it still shows the side planks; wait until the minute is up and reload again.
7. Right-click the picture and choose **Open image in new tab** again.
   - Expect: the number after `?v=` is different from the one in Part A step 4. Close the tab.

**Part C: a Site Theme change (9.2).**
1. In Mason's window, go to **Admin ▸ Manage Products** and open the **Site Theme** card.
   - Expect: the **Brand basics** tab, with **Browser tab title** "Knotty Yoga Fitness Studio".
2. Change **Browser tab title** to `Knotty Yoga Test Studio` and click **Save this section**.
   - Expect: "Saved. Your site is using these changes now." The browser tab is called "Knotty Yoga Test Studio" at once.
3. In the private window, reload.
   - Expect: the tab is called "Knotty Yoga Test Studio". If this window last loaded a page less than a minute ago (Part B step 6), it's still "Knotty Yoga Fitness Studio"; wait until the minute is up and reload again.
4. Back in Mason's window, change **Browser tab title** back to `Knotty Yoga Fitness Studio` and click **Save this section**.
   - Expect: the tab is called "Knotty Yoga Fitness Studio" again.

**Part D: the calendar (9.5).** Mason's window.
1. Click **Your Calendar** in the header, then **Full schedule** above the month.
   - Expect: "Loading the schedule…" goes away within about a second each time.
   - Expect: this month. From today on, **Knotty Yoga** at 6:00 PM on every Monday and Wednesday, and at 10:00 AM on every Saturday. Every class has a lock, since Mason has no membership on a blank database.
2. Click the arrow to the right of the month's name.
   - Expect: next month, within about a second, with Knotty Yoga on the same days and times all month.

---

# Phase 10 — Polish and the site's navigation

T19–T21, T25, T26, T28, T38, T40, G2, G4–G6, G8, G9, G11, G12, J1, J2, A5, A7, A10, A11 and P16.

### 10.1 Scrolling, Back, and the Android footer *(ui: app shell)*
- [x] `h-screen` → `h-dvh` on the shell, so its bottom is the visible bottom on Android. The footer and the checkout bar show without scrolling (T20).
- [x] The inner scroller gets real scroll restoration. `AppComponent` listens for the router's `Scroll` event:
  - a new page goes to the top, or to its `#fragment` once the content has loaded
  - Back and Forward go to the saved position

  That fixes Get Started (T21, J2) and every "Back lands somewhere odd" (T40).
  - **How:** `ShellScroller` (`core/services/shell-scroller.service.ts`) is the router's `ViewportScroller`, pointed at the shell's own scroller (`data-test="page-scroller"`). The router's built-in restoration moved the *window*, which never scrolls here, so it did nothing. Now the router records real positions, and `follow` applies its `Scroll` events.
  - Back and Forward, and a `#fragment`, retry every 50 ms for up to 3 seconds while the page's content arrives, and stop the moment the reader scrolls (wheel, touch, a key or a click), so a page never pulls itself away from where they went.
  - A change of query only (a filter, the next week) keeps the place.
- [x] Specs: top on a new page; restored on Back; fragment after a delayed load. Also Forward, a reader scrolling first, giving up after 3 s, a query-only change, and the shell being the visible height.
- [x] A Playwright check at 390 px Android: the footer is fully visible at the end of the home page (`e2e/mobile-audit/layout/navigation.spec.ts`).
  - Headless Chromium has no address bar that comes and goes, so on it `dvh` and `vh` are the same height. The check pins the layout (the shell is exactly the screen's height, and the footer ends at its bottom edge), not the browser bar itself. The bar is for your phone in the walkthrough.

### 10.2 Favicon *(ui + seed)*
- [x] The icon is **the figure hanging in the red fabric** from the logo (OQ-25, decided). That's the emblem at the left of `assets/svg/KnottyYoga_logo_white.svg`, cropped away from the wordmark.
  - Its figure is white, which disappears on a light browser tab, so the icon puts the emblem on a rounded square in the brand ink.
  - It's made as `favicon.svg`, `favicon.ico` (16 and 32 px) and a 180 px `apple-touch-icon`.
  - Checked by eye at 16 px, where the fabric may need thickening.
  - **Changed:** the files in `ui/src` are now the *platform's* plain icon, which names no studio (see the third item). Knotty Yoga's figure-in-fabric icon is the seeded `favicon.svg` in `database_helper/img`.
  - iPhones only take a PNG for the home-screen icon, so a studio's `site_favicon_url` (an SVG for Knotty Yoga) changes the browser tab, not the home-screen icon. That stays the platform's.
- [x] `site_favicon_url` stays the studio override. A spec checks `index.html` names all three.
- [x] *(found in 5.11)* The logo and the icon are Knotty Yoga's, so the seed sets them as Knotty Yoga's own images (`site_logo_url`, `site_favicon_url`) rather than leaving them as the bundle's built-in files. The bundle's fallback then names no studio: the studio's name as text where the logo goes, and a plain icon. This is the last of the bundle's Knotty Yoga defaults. 5.11 removed the rest.

### 10.3 Change Password *(ui: update_user_password)*
- [x] Fields: **Current Password**, **New Password**, **Confirm New Password**. The validator compares the two new ones ("The new passwords don't match.").
- [x] A wrong current password stays on the page: "That current password isn't right." This closes Finishing website OQ-43. Any other refusal says "Your password wasn't changed. Please try again."
- [x] Specs: the labels, mismatch, the wrong current password, and success.

### 10.4 Navigation and names *(ui: header menu + page titles)*
- [x] There's no new **Classes** menu, and **Gallery** stays under **About** (OQ-12, OQ-13: there are already enough top-level items). 8.3 fixes the empty My Schedule view behind G9.
- [x] **Upcoming Events** becomes **Events**, menu and page (G12).
- [x] **"Our":** menu labels drop it, and each page's title matches the label that opened it (OQ-10, decided):
  - Classes / All Classes, Services, Instructors, Location, Providers
  - "My Classes" and "Our Classes" stop swapping titles
- [x] **Finding All Classes** (A10, F26). Signed in, **Classes** opens the weekly page, and All Classes is only a button on it. Ashley is the third tester to look for it. The menu stays as you decided (OQ-13), and two links are added:
  - every class page starts with **← All classes**
  - the home page's **Upcoming classes** row adds **All classes →** next to its **Plan your weekly schedule →** link
- [x] Specs: the back link on a class page, and the home row's link.
- [x] Specs: the menu for signed out, member, staff and admin, desktop and mobile (`header-menus.spec.ts`). The mobile-audit route list gains any new route: `/cancellation-policy` (10.13).
- *Found on the way:* the **About** menu's first item read "About Knotty Yoga" from a fixed string. It now names the studio from its settings.

### 10.5 "Show me how" under the headline *(seed + ui: home hero)*
- [x] The hero section shows its link as a button when it has one. The seed gives it **Show me how** → Getting Started. Spec, and a seed test through the home-sections reader.

### 10.6 Services name their providers *(endpoints + ui)*
- [x] Each service card lists who provides it ("Massage with **Caleb Ault**"), linking to the provider's bio. The data is from the providers directory reader, on the service catalog response. Endpoint test; spec.
  - The card says "With **Caleb Ault**" under the price, for the service chosen on the card; no line when nobody provides it yet.
- [x] **Book with a provider** (A11). Each card on **Providers**, and each provider's own page, gets **Book with Caleb**.
  - It opens the service booking page showing only that provider's times (`/shop/service/<id>?provider=<personId>`), with **Show every provider** to widen it.
  - Someone who offers more than one service gets a short list of them first.
  - Today the cards have only **View profile** (`providers.component.html:46-50`). The booking page already groups times by provider (`service-booking.component.html:102-106`), but its address can't name one.
  - The providers response gains each provider's bookable services. To verify where that link lives: the provider's types or their shifts.
  - Endpoint test. Specs for the button, the one-service and several-service cases, and the filtered booking page.
  - **Where the link lives:** the provider's types. A person offers each active bookable service whose **Provider Type** they hold (`provider_type_assignments`). The booking page says "Showing only Caleb Ault's times." above the week, with **Show every provider**; when that person has no open times in the dates shown, "… has no open times in these dates."
  - *12/5: 10.16 replaced that line and its button with a **Provider** choice, and the card counts its providers past three.*
- [x] The name **Services** stays, since more services than massage are coming (OQ-11, decided).

### 10.7 Link colour *(ui: tokens)*
- [x] A `--theme-link` token (default: the brand's primary). `.back-link`, prose links and the 15 `text-blue-600` templates use it. `design-tokens.spec.ts` covers it. No `text-blue-600` is left in a template.

### 10.8 "Browse services" goes to Services *(ui)*
- [x] My Bookings (both links), the cart and the service booking page go to **Services**, not Memberships. Jennifer and Ashley both hit it (J1, A5). Specs pin each target.

### 10.9 Leftover "decision history" wording *(ui + seed + migration)*
- [x] **Site Theme:**
  - "…Type it exactly as you want it to read — it is no longer forced to capitals." becomes "Type it exactly as you want it to read." (and its spec)
  - "Stored for future use — no page renders this today." becomes "Not shown on the site yet."
- [x] The Manage Data field hints that name a phase or ticket:
  - "(Phase 3 SL-11)", "(skill_levels.id, Phase 3)", "(Phase 4)", "(M-14; …)"
  - the "(M-13)" table description

  They are reworded in the seed only. Production gets them with the reinstall (D8).
- [x] **Guard tests:**
  - a C++ test that no seeded hint or description matches `Phase \d|OQ-\d|\(M-\d|SL-\d`
  - an Angular spec that no template under `src/app` has visible text matching `no longer|used to|Phase \d|OQ-\d`, outside comments
  - the developer-only style guide is exempt
  - The Angular guard (`template-wording.spec.ts`) found one more: My Weekly Plan's badge "This time slot no longer exists — pick a new one", now "This time slot was removed — pick a new one".

### 10.10 Bios *(seed)*
- [ ] Mason's and Gifford's bios, rewritten by Mason (OQ-7). They go into the seed (D8), and the seed test reads them back through the instructor reader.

### 10.11 Back and Forward, checked *(e2e)*
- [x] A Playwright journey spec at 390 and 1280 px. It goes Home → Classes → a class → Calendar → Back ×3, Forward ×3, then the purchase, sharing and Get Started paths. Each Back returns to the previous page, at its scroll position.
  - `e2e/mobile-audit/layout/navigation.spec.ts`, 11 tests, all passing: the journey (Home's **All classes →**, a class card from the bottom of the list, **See this class on the calendar**), Get Started (**Show me how**, a step's button, Back to each), a `#step` address opened fresh, Services → a service and Back, My Account → **Sharing** and Back, and 10.1's footer.
  - Each page is scrolled partway before it's left, so "restored" is a real position. Each new page must open at the top.
  - **Found by it:** Back from the calendar landed on the calendar again. Opened from a class page without a view, the calendar filled in its default view as a page of its own in the history. It now replaces the address instead (`calendar-home.component.ts`, with specs).
  - The mock's two home heroes now carry the seed's **Show me how**, so the spec can follow it.

### 10.12 Every email links to its settings *(business_logic: mail templates; OQ-28)*
- [x] Each notification email (the weekly digest, reminders, sharing, class changes) ends with "**Change which emails you get**", linking to **Notifications**. The link is built from the site address.
- [x] Emails that must always go (verify, password reset, receipts) explain instead: "You're getting this because…".
  - **Changed:** the verify, password reset and welcome emails are honuware's own, so they keep honuware's footer and weren't touched (a honuware change and release for three sentences). The app's always-sent emails (receipts, booking confirmations, billing, staff notices: 19 templates) each say why.
- [x] The notification emails share one footer template, so a new email can't leave it out (`business_logic/mail/mail_footer.h`: one footer for each kind, used by all 36 styled templates and the plain ones).
- [x] **The seat email names the last day** (OQ-53, added in v0.9). "Your seat on Knotty Yoga Gold Couple's Membership ends December 1, 2026" becomes "… ends after November 30, 2026", the date My Membership shows ("until Nov 30, 2026"). The payer's "Coming off on December 1, 2026" stays, since it matches the confirm's "Choose who comes off on Dec 1, 2026".
- [x] Tests:
  - every notification template's output contains the link
  - the test lists the templates, so a new one has to be added to it
  - the seat email's subject and body give the last day (`SubscriptionChangeMailTest`)
  - `every_mail_template_test.cpp` names each always-sent template, so every other one must carry the link, and a renamed one fails the test. The seat email's own test is `membership_seat_ending_mail_test.cpp`.

### 10.13 The cancellation policy, written down and linked *(seed + business_logic/scheduling + business_logic/payment + endpoints + ui; A7, P16; OQ-31)*
F24: no policy exists, so every cancellation refunds in full. The cancel warning names a policy that isn't there. **Decided: OQ-31.** Every policy is data: rows that staff edit, never rules in code.
- [x] **The policies in the seed** (D8), OQ-31's three, as starting rows only. The seed writes them once at install; `--migrate` never rewrites them, so staff edits stay.
  - **Massage and other services**, attached to the service products.
  - **Workshops and events**, attached to the workshop and event products.
  - **Class bookings**: one window, no refund at any time. Attached to every class drop-in and series product. Description: "Class bookings aren't refunded. If something comes up, contact the studio; staff may give a voucher."
  - Seed tests through `CalculateRefundPercent`, the reader the cancel uses: a massage booked 48, 23 and 1 hours away; a workshop 8 days, 3 days and 1 day away; a class 48 hours away.
  - The seeded descriptions: "Your provider sets this time aside for you. Cancel at least 24 hours ahead for a full refund." (24 h: 100%, then none), and "Workshops are planned around who's coming. Cancel a week ahead for a full refund." (a week: 100%, 48 h: 50%, then none).
- [x] **The class rule becomes that row** (business_logic/scheduling). Today P-6 is code: `booking_helper.cpp:900-911` skips the refund for any session with a class. That branch goes, and every user cancel reads its product's policy.
  - Two rules stay in code, because they aren't policy: a cancel by the studio refunds in full (`hasFreeCancelOverride`, `:926-927`), and so does leaving a waitlist, where there was never a seat (`:985-986`).
  - The cancel's `refund.reason` stays `non_refundable` whenever the policy gives nothing, for any product, and the response adds the policy's name.
  - Tests:
    - a class drop-in cancelled 48 hours ahead refunds nothing, through the seeded policy
    - the same class with its product switched to **No policy** refunds in full, which proves the rule is data
    - a series booking follows its product's policy the same way
    - a studio cancel of a class still refunds in full
    - the existing P-6 tests attach the Class bookings policy in their setup, so they still pass for the right reason
- [x] **A cart paid partly by store credit refunds the credit first** (OQ-44, added in v0.9; business_logic/payment). `RefundBookingShare` refunds the booking's share against the purchase's first payment only. It now refunds the store-credit part first, back as store credit, then the card, never more than each paid.
  - Tests: a cart paid \$50 by credit and \$110 by card, one booking cancelled for \$80 back: \$50 to credit, \$30 to the card. The same cart's second cancel takes all of it from the card. A card-only cart is unchanged.
- [x] **Cancel your own unpaid order** (OQ-47, added in v0.9; business_logic/payment + endpoints + ui). Today **Cancel** in "Buy it again?" leaves the order **Pending**, because `cancelPurchase` calls `/api/purchase_cancel`, which the server has never had.
  - `POST /api/purchase_cancel/<id>`: the payer may cancel their own order while nothing is paid. It also releases the order's bookings and service sessions, which `cart_checkout` writes as confirmed before payment. 404 for anyone else's order, and a refusal once anything is paid.
  - **Shopping Cart** finds your unpaid order and pays that one, instead of making a second unpaid order with its own bookings.
  - Tests: the cancel releases each booking and its time slot, read through the booking and session readers; 401, 404, and the paid refusal; a cart opened twice makes one order. Specs: **Cancel** on checkout and the cart.
  - **A bug found on the way:** an order's lines came back newest first. They were sorted by their `created_us`, which is the wall clock (`clock_timestamp()`), newest first. So whenever two lines of a cart landed in different microseconds, the order came back reversed. The checkout pairs lines with the cart's items by position, so each booking was hung on the wrong line, and a cancel could refund another line's share. An order's lines are now read `ORDER BY id` (`purchase_items.cpp`, with a test).
- [x] **Cancellation Policies** under **Manage Products** (the **Memberships & sales** group, 11.2): add, rename and edit each policy's description and refund windows. Today only Manage Data can, and that becomes developer-only (12.1).
  - Each policy lists the products that use it.
  - Which policy a product uses is already chosen on the product's page (**Cancellation Policy**, `product-detail.component.html:105`). A new product starts on **No policy (full refund always)**, as today.
  - Specs.
  - For now it's a tile of its own on the dashboard; 11.2 puts it in the **Memberships & sales** group.
  - **A bug found by the Linux gate:** each product's **Active** read "Inactive" on Linux. Postgres sends a boolean as `t`, and the helper compared it with `"true"`. It now reads it with `StringToBool`, as everything else does.
- [x] **A Cancellation Policy page** (`/cancellation-policy`, signed out too). It is built from the policy rows, so the page and the refund can't disagree:
  - each policy's name, its description, and its windows in words: "Full refund up to 24 hours before. No refund after that."
  - The class rule is simply the Class bookings row; the page has no fixed text about classes.
  - The footer links to it.
  - `GET /api/cancellation_policies` answers signed out. Endpoint test: signed out, with the windows in order.
- [x] **The booking pages say the product's own policy,** built from its windows, instead of fixed sentences:
  - service booking: "Cancellation policy applies. See your booking confirmation for details." (`service-booking.component.ts:422-426`)
  - event booking (`event-booking.component.ts:177`); event sessions already carry their windows (`event_session_helper.cpp:316-340`)
  - "Series purchases are non-refundable…" on the series booking and class pages (`series-booking.component.html:76`, `class-detail.component.html:151`)
  - The shop's product response gains its policy's name and windows, as event sessions have. Endpoint test.
  - Specs: a product with a policy and one with none, on each page.
  - **Also the class page's price box,** which said "No refunds — staff may issue a voucher case-by-case." for a paid class (a workshop). The class detail response, and each series run, now carries its product's policy (endpoint tests), and the page says that instead. A class page with several runs says it once above them when they share a policy, or on each run when they don't.
- [x] **A cancel preview:** `GET /api/bookings/<id>/cancel_preview` returns what cancelling now gives back: the amount (2.9's share), the percent, and the policy's name. It writes nothing. Only the booking's owner or payer may call it, as with the cancel; anyone else gets 404.
  - Tests: the preview equals what the cancel then refunds, for a single booking and for one item of a cart; 401; 404 for someone else's booking.
- [x] **The warning on My Bookings,** and on Purchase History's cancel (`purchase_history.component.html:99`), gives the number and links the policy:

  > Cancel now and you get **$160** back (full refund until 24 hours before). **Cancellation policy**

  The generic service text goes (`my-events.component.ts:235`), and so do the class-only sentences (`:248-253` before the cancel, `:358-361` after it). A class says "No refund under the **Class bookings** policy", with the same link. Events use the preview too, so a cart's event shows its own share.
- [x] Specs: the warning for a full, a partial and no refund, including a class; the message after a cancel that refunded nothing; the link; the page.

### 10.14 Gates and the walkthrough
- [x] Gates on Windows and Linux. No honuware change, so both build the pinned **`7635ec2`**.
  - knottyyoga C++: 6,194 on Windows and on Linux.
  - Your server was running, so its Windows link stopped at `LNK1168`; everything else built, and the tests ran. The Linux gate builds the server.
  - Angular: 5,204 on Windows and on Linux. Build and lint clean.
  - Playwright at 390 and 1280 px: `navigation.spec.ts` 11 passed; `header.spec.ts` 7 passed. The header spec still waited for a logo picture, which 10.2 replaced with the studio's name for a studio without one (the mock has none). It now takes either.
- [x] The walkthrough below, run in a browser as written on a blank database, before you try it. The last run came after the last change to the steps: 37 Expects, all passing. *12/5: again with 10.15 and 10.16's steps, 40 Expects, all passing; then with 10.17's Part C, 39 Expects, all passing.*
  - The first run found the **Cancellation policy** link breaking across two lines in the booking summary ("Cancellation / policy"). It now stays on one line, there and in the cancel warning (specs).
  - It also found the **About** menu wrong on a first visit: "About Us", and no **Providers**. Since 9.3 a first visit starts from the built-in settings, and the studio's arrive a moment later. The menu was only rebuilt when someone signed in or out, so it kept the built-in names until then. It's now rebuilt whenever the settings change (specs, checked against the old code). Only a browser's first visit showed it: after that the browser remembers the settings and applies them before the menu is built, which is why your own browser never did.
  - The full Angular run found 10.1's wait for late content running long. It counted 60 tries 50 ms apart, but a busy page runs timers late, so the "3 seconds" could stretch, and late content still moved the page. It now also stops at 3 seconds by the clock, whichever comes first (spec, checked against the old rule).
  - A signed-in customer's header asks for their own photo and gets a 400 ("people is not an allowed table"), then shows the plain person icon. That was already the case before Phase 10 and nothing looks wrong; it's noted here only because the walkthrough logs it.
- [ ] **Mason, at the next deploy:** on an Android phone, open the home page in Chrome and scroll to the end. The whole footer shows, down to the copyright line, with the address bar showing (10.1, T20). Headless Chrome can't show this.

#### Testing Phase 10 locally
Phase 10 is polish across the site. This walks through what you can see:
- the new icon and the **Show me how** button;
- Back and Forward going back to where you were;
- the menu's names;
- Services naming who provides them, **Book with Caleb**, and the booking page looking the same from **Book Now** and from **Book with Caleb** (10.16, 10.17);
- **Sign in** and **Update** saying they're working while the server checks a password (10.15);
- the cancellation policy: its page, the booking page, and the warning before a cancel;
- **Change Password**;
- Cancellation Policies and Site Theme's wording, for staff.

Use two windows: an ordinary one for Mason, and a private one for a visitor, who becomes Kit in Part C.

**Covered by the automated tests, not here:**
- The home page's **All classes →** (10.4). It's in the **Upcoming classes** row, which only shows classes on your weekly plan, and a blank database has none.
- 10.11's journeys at phone and desktop widths, and 10.1's footer at 390 px (Playwright).
- 10.12's emails. Locally the mail password is a fake one, so nothing is sent. The tests read every template.
- 10.13's workshop and series wording. A blank database has no workshop sessions or series. Also the store-credit refund order and cancelling your own unpaid order.
- The iPhone home-screen icon (10.2).
- A service with more than three providers reading "With 4 providers" (10.16), and its booking page's **Provider** choice (10.17). A blank database has one provider.
- **Register** reading **Registering…** while it waits (10.15).

**Setting up**
1. **Stop the server** and close the test helper, since a program that's running can't be rebuilt.
2. **Server build.** In Visual Studio, choose the plain **x64-Debug** configuration and build. It's pinned to honuware **`7635ec2`**, the same as Phase 9.
3. **`@honuware/ui` 0.5.1.** Nothing to do: it was released and installed in `ui\` on 12/5, and step 5's restart of `ng serve` picks it up. Part B's **Signing in…** needs it.
4. **A blank database.** Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
5. **Start the server.** Then stop `ng serve` in `ui\` with Ctrl+C and start it again, so it serves this build.

**Part A: a visitor (10.1, 10.2, 10.4, 10.5, 10.6, 10.13).** The private window.
1. Open the site.
   - Expect: the browser tab's icon is the figure hanging in the red fabric, in white, on a dark rounded square.
   - Expect: under the headline "GET INTO THE BEST SHAPE OF YOUR LIFE, THE RIGHT WAY.", a red **Show me how** button.
   - Expect: the header reads **Get Started**, **About**, **All Classes**, **Services**, **Events**, **Blog**, **Memberships**, **Sign In**.
2. Click **Show me how**.
   - Expect: **Get Started**, at the top of the page.
3. Click the browser's **Back** button.
   - Expect: the home page, at the top.
4. Scroll to the very bottom of the page.
   - Expect: the footer, ending in a **Cancellation policy** link and the copyright line.
5. Click **Cancellation policy**.
   - Expect: **Cancellation Policy**, at the top of the page, with three policies, each with its description and then its refunds in bold:
     - **Class bookings**: "Class bookings aren't refunded. If something comes up, contact the studio; staff may give a voucher." **No refund at any time.**
     - **Massage and other services**: "Your provider sets this time aside for you. Cancel at least 24 hours ahead for a full refund." **Full refund up to 24 hours before. No refund after that.**
     - **Workshops and events**: "Workshops are planned around who's coming. Cancel a week ahead for a full refund." **Full refund up to 7 days before. 50% refund up to 2 days before. No refund after that.**
6. Click the browser's **Back** button.
   - Expect: the home page, still scrolled to the bottom, with the footer showing.
7. Click the browser's **Forward** button.
   - Expect: **Cancellation Policy** again, at the top.
8. Click **Events** in the header.
   - Expect: **Events**, with "No upcoming events at this time."
9. Click **About** in the header.
   - Expect: **About Knotty Yoga**, **Instructors**, **Gallery**, **Location** and **Providers**. Press Esc to close the menu.
10. Click **Services** in the header.
    - Expect: the **Massage** card, with "With **Caleb Ault**" above **Book Now**.
11. Click **Caleb Ault**.
    - Expect: Caleb's page: **Caleb Ault**, "Massage Therapist", his bio, and a **Book with Caleb** button.
12. Click **Book with Caleb**.
    - Expect: **Log In**, since booking needs an account. Leave the window here for Part C.

**Part B: Mason (10.3, 10.4, 10.9, 10.13, 10.15).** The ordinary window.
1. Open the site and click **Sign In**. Fill in Mason's email and the password `pass`, and click the **Sign in** button.
   - Expect: for a second or two, the button reads **Signing in…** with a spinner, and can't be clicked.
   - Expect: then the header's class link reads **Classes**.
2. Click **Classes**, then **Browse all classes**.
   - Expect: **All Classes**.
3. Click **Knotty Yoga**.
   - Expect: the class page, starting with **‹ All classes** above the name **Knotty Yoga**.
4. Click **‹ All classes**.
   - Expect: **All Classes** again.
5. Click **Mason** in the header, then **Profile**, then the **Change Password** tile.
   - Expect: **Change Password**, with **Current Password**, **New Password** and **Confirm New Password**.
6. Type `wrong` in **Current Password**, `pass2` in **New Password** and `pass2` in **Confirm New Password**. Click **Update**.
   - Expect: after a second or two, "That current password isn't right." You stay on **Change Password**.
7. Change **Current Password** to `pass` and **Confirm New Password** to `pass3`.
   - Expect: "The new passwords don't match." under **Confirm New Password**.
8. Change **Confirm New Password** to `pass2` and click **Update**.
   - Expect: for a few seconds, the button reads **Updating…** with a spinner.
   - Expect: then **User Information**. Mason's password is now `pass2`; a blank database sets it back to `pass`.
9. Click **Admin** in the header, then **Manage Products**, then the **Cancellation Policies** tile.
   - Expect: the same three policies as the visitor's page, each with **Edit**. Under each, **Used by:** **Class Drop-In**, **Massage** and **Intro Workshop**.
10. Click **Admin**, then **Manage Products**, then the **Site Theme** tile, then its **Copy** tab.
    - Expect: under **About page heading**, a hint ending "Type it exactly as you want it to read.", and under **Hero subline**, "Not shown on the site yet."

**Part C: Kit books a massage (10.6, 10.8, 10.13, 10.16, 10.17).** The private window, still on **Log In** from Part A.
1. Sign in as Kit, password `kit`.
   - Expect: the **Massage** booking page: the week of days, and no **Provider** box, since Massage has only one provider.
2. Click an open day (red border) at least two days from today. If this week has none, use the arrow to the right of the week first.
   - Expect: the day as a heading, and a **Caleb Ault** card with hours.
3. Click the first hour, then **60-Minute Massage**.
   - Expect: **Booking Summary**, with **Total** **\$160.00**, and under it "Full refund up to 24 hours before. No refund after that." and a **Cancellation policy** link, its two words on one line.
4. In **Payment Details**, with **Credit Card** chosen, type the card `4111 1111 1111 1111`, expiry `12/30`, CVV `111` and zip `98052`. Click **Book and Pay \$160.00**.
   - Expect: **Booking Confirmed!**
5. Click **Kit** in the header, then **My Bookings**.
   - Expect: the **Massage** booking with **Cancel Booking**, and under it **Browse events →** and **Browse services →**.
6. Click **Cancel Booking**.
   - Expect: "Cancel now and you get **\$160.00** back (full refund until 24 hours before). **Cancellation policy**", then **Yes, Cancel** and **No, Keep It**.
7. Click **No, Keep It**.
   - Expect: the warning goes away, and the booking is still there.
8. Click **Browse services →**.
   - Expect: **Services**, not Memberships.
9. Under **Massage**, click **Book Now**.
   - Expect: the same **Massage** booking page as step 1: the week of days, and no **Provider** box.

### 10.15 Change Password says it's working *(ui; found in Mason's run of Part B, 12/5)*
Mason: "When I did part b and updated my password, when I clicked update, it sat there for several seconds before completing the operation. I thought the server had hung."

**What the wait is.** Nothing hung. The server hashes passwords with Argon2id, which is slow on purpose. If the database ever leaked, every guess at a password would cost an attacker the same time. **Change Password** hashes twice: once to check the current password, and once to store the new one. **Sign In** hashes once.
- The cost is libsodium's "moderate" setting: 3 passes over 256 MB. It comes from the security review (Phase 2.5), and the `auth_argon2_ops_limit` and `auth_argon2_mem_limit_kb` settings can change it. It should stay where it is.
- Timed with honuware's own test, which hashes at that cost:

| Build | One hash | Change Password (two) | Sign In (one) |
|---|---|---|---|
| Your Visual Studio **x64-Debug** | 2.2 to 2.5 s | about 5 s | about 2.3 s |
| Linux Release, like production (this PC) | 0.4 to 0.5 s | about 1 s | about half a second |

- The Debug build is about 5× slower because libsodium is compiled without optimisation there. The production server may be somewhat slower than this PC, so expect a second or two there.

**What was wrong.** While it waited, the page greyed out **Update** and nothing moved, so it looked frozen.
- [x] **Update** now shows a spinner and reads **Updating…** until the server answers, then goes back to **Update** if it stays on the page. Spec: "shows it is working while the server checks, then goes back to Update".
- [x] **Sign in** and **Register** (`@honuware/ui` **0.5.1**; Mason, 12/5: "Let's fix the sign in thing now. I'm fine with revving UI."). Both buttons used to stay as they were and take more clicks, each one another request and another hash.
  - Now each is disabled and reads **Signing in…** or **Registering…** with a spinner until the server answers. Enter in a field doesn't send a second one either.
  - Library specs: "shows it is working until the server answers, and takes one sign-in" (and "… one request" for Register), plus "is ready again after a sign-in that worked".
  - [x] **Released** (Mason, 12/5): 0.5.1 is on npm.
  - [x] **Installed in both apps** (12/5): `npm install @honuware/ui@0.5.1 --save-exact` in knottyyoga's `ui\` and in CommunityFinder's `ui\`. Each `package-lock.json` resolves to the npm registry's 0.5.1, so commit `package.json` and `package-lock.json` in both repos.
    - knottyyoga ui: 5,209 on Windows and on Linux (Linux through `npm ci` from the lockfile); lint and `ng build` clean.
    - CommunityFinder ui: 713 on Windows and on Linux (vitest, 84 files); `ng build` clean on both. It has no lint setup.
- The walkthrough checks both: Part B step 1 (**Signing in…**) and step 8 (**Updating…**).
- Gates (12/5), with 10.16:
  - `@honuware/ui`: 569 on Windows and on Linux; lint clean.
  - Angular ui: 5,209 on Windows and on Linux. Linux ran against the 0.5.1 package, with `ng build` clean. Windows ran on the installed 0.5.0 until the release: the app's specs don't touch the login page, so the count is the same. Lint and build are clean on Windows.
  - Only the UI changed, so the server counts are still 10.14's.
  - The walkthrough (*Testing Phase 10 locally*) ran again as written after these edits: a blank scratch database, the scratch server, and a scratch copy of `ui\` with 0.5.1. All 40 Expects passed, and I looked at the screenshots.

### 10.16 How many names fit on a Services card *(decided and built 12/5)*
Mason: "When I click Services it shows massage with Caleb Ault. That's fine right now with one provider but what will happen when we have 20? I'm not sure that this is a good change."

*→ Decided 12/5: B on the card, up to three names; and C on the booking page. Options A to D are kept below as the record. The plan is under* Decided, *at the end of this section.*

**My verdict: you're right, and it doesn't scale.** I built 10.6 for a studio with one to three providers. The card writes out every name, each one a link. With 20 providers that's a paragraph of 20 names under one service, repeated on every service they share, and nothing to help you choose among them.
- The booking page has the same problem. It already lists each provider's open hours under the chosen day, one card per person. With 20 providers, that's up to 20 cards per day. That one predates 10.6.
- One thing scales well: Gifford's request (G11), read the other way round. Each **Providers** card says what that person offers, through **Book with Caleb**. A provider offers a few services; a service can have many providers.

**The question underneath:** when there are many providers, how does a customer choose?
1. **Time first.** "I want a massage on Saturday." Whoever is free is fine, and names are detail.
2. **Person first.** "I want Caleb." With massage and bodywork, regulars usually follow their therapist.

Both readings happen, so the real question is where each one is served.

**A. A short list, then "and N more".**
- **What it is:** up to 3 names on the card, then "and 17 more". That links to **Providers**, showing only the people who offer this service.
- **Good:**
  - Today's card stays exactly as it is.
  - A big studio gets one line.
  - The person-first customer finds the full list one click away.
- **Weak:**
  - Which 3 names show is a choice that looks like favouritism, unless it's a rule you control (the Providers page's order, say).
  - **Providers** needs a "this service only" filter, a small server and UI change.
- **Size:** about half a day.

**B. A count, no names.**
- **What it is:** "With **Caleb Ault**" for one provider; "**3 providers**" for more, linking to the same filtered **Providers** page.
- **Good:** always one short line, and no one is picked out.
- **Weak:** a studio with two or three providers loses the names, which is what Gifford liked.
- **Size:** about half a day (the same filter as A).

**C. No names on the card; choose the person on the booking page.**
- **What it is:**
  - The card goes back to how it was before 10.6.
  - The booking page gets a **Provider** choice above the week: **Anyone**, then each name. That replaces "Showing only Caleb Ault's times." and **Show every provider**.
  - **Book with Caleb** from **Providers** opens the page with Caleb chosen, as it does today.
- **Good:**
  - It fits both readings. Time-first customers leave it on **Anyone**. Person-first customers pick a name, or come from **Providers**.
  - A list of 20 names is ordinary in a drop-down.
  - It is also the start of fixing the 20-cards-a-day problem on the booking page.
- **Weak:** on **Services**, a visitor can't see who does massage without opening the booking page or **Providers**.
- **Size:** about a day.

**D. Faces.**
- **What it is:** a row of small round photos, up to 5, then "+15". Each photo links to that person's page.
- **Good:** it looks like people, not a list, and it stays one row wide.
- **Weak:**
  - Many providers have no photo yet, so the row fills with placeholders.
  - It still picks 5.
  - It's the biggest visual change.
- **Size:** about a day.

**My lean:** C, plus A's short list if you want names on the card at all.
- C puts the choice where it's made, and it scales.
- A keeps today's look for a small studio.
- I'd skip D until most providers have photos.

**Questions**
1. On **Services**, should a visitor see who provides each service, or only what the service is?
2. For massage at Knotty Yoga, do clients mostly book a person or a time?
3. If names stay on the card, how many before "and N more", and in what order?
4. Until this is decided: leave the line as it is (one provider, so it reads well today), or take it off before the next deploy?

Mason (12/5): "For the provider thing, if there are three of fewer, let's show the names on the page. When we pass that, show the "{count} proviers". I like having the provider page let you filter by provider and defaulting to Anyone. I feel like most people really get favorites and gravitate towards those people but if they really need a massage and have a busy schedule, they will go with what is available. But some people are really loyal and will wait for their provider of choice. Regardless, we should support both models."

**Decided**
- **The card** (Services): three providers or fewer, their names, as 10.6 built it. More than three, "With **12 providers**", and no names.
  - The count isn't a link. **Book Now** opens the booking page, where the **Provider** list names them all.
  - Three is `ServiceCatalogComponent.MOST_PROVIDERS_NAMED`.
- **The booking page:** a **Provider** choice above the week, set to **Anyone** (everyone's times), then each provider by name.
  - It replaces "Showing only Caleb Ault's times." and **Show every provider**.
  - Choosing someone shows only their open days and times. The address carries it (`?provider=`), so a reload or a shared link keeps the choice. **Anyone** takes it out again. The page stays on the same week and day.
  - **Book with Caleb** arrives with **Caleb Ault** chosen.
  - "Caleb Ault has no open times in these dates." still shows when the chosen person has none that week.
  - ~~A service with one provider shows no choice when you come from **Services**. It does show when the address chose that person.~~ Replaced by 10.17: three providers or fewer, no choice from any link.
  - Both of your customers are covered: the loyal one picks their person (or comes from **Providers**); the busy one leaves it on **Anyone**.

**Built**
- [x] The card's count. Spec: "says how many, and names nobody, past three" (4 and 20 providers), and the three-name spec checks no count shows.
- [x] The **Provider** choice. Specs:
  - arriving with a provider chosen;
  - the list (**Anyone**, then by name);
  - choosing one (days, times, the address);
  - **Anyone** widening it again;
  - someone with no times, and someone the catalog doesn't list ("This provider");
  - the one-provider case.
- [x] The walkthrough's Part C steps 1–3 use the choice.
- Not built: the day still shows one card of hours per provider. With **Anyone** and 20 providers that's 20 cards. A choice narrows it; a better day view for **Anyone** (by time, say) is a later item if you see it in use.

### 10.17 The Provider choice should look the same however you arrive *(decided and built 12/5; Mason's hand test)*

Mason (12/5): "When I click Services and then Book Now, and then click a Date, I get a panel with Caleb Ault and then times. If I do Services, click on Caleb Ault from With Caleb Ault, and then click Book with Caleb, I get the same day picking page with a Provider dropdown with Caleb Ault selected. I don't know why I don't get the same page with the provider drop down set to anyone if I click Book Now from the Services page."

**Verdict:** you're right, and the inconsistency is mine. Your decision was "a Provider choice, defaulting to Anyone". I added a rule of my own on top: hide it when the service has only one provider, unless the address named someone. My reasoning was that **Anyone** plus one name isn't a real choice. But it makes the same page look different depending on the link you came from, and the box would suddenly appear the day a second provider joins. How you arrive should change only where the choice starts, not whether it's there.

**Options**

| | What you'd see | Good | Weak | Size |
|---|---|---|---|---|
| **A. Always show it** | **Book Now**: **Provider** set to **Anyone**. **Book with Caleb**: set to **Caleb Ault**. Same box either way, whether there's one provider or twenty. | One page, one rule. Tells the client whose service it is before they pick a day. Nothing changes when a second provider joins. | With one provider, **Anyone** and **Caleb Ault** show the same times. | Small: drop the one-provider rule, rewrite one spec, add a Book Now check to the walkthrough. |
| **B. Never show it with one provider** | No box from either link. The day's **Caleb Ault** card still names him. | The least on screen for a one-person service. | **Book with Caleb** gives no sign it did anything. The box appears out of nowhere at two providers. | Small. |
| **C. One provider: a plain line, not a list** | "Provider: **Caleb Ault**" from either link. The list takes its place at two or more. | Says who without offering a choice that changes nothing. | Two looks for one feature. The line still swaps for a list later. | Small to medium. |
| **D. Leave it as built** | What you saw. | Nothing to do. | What you saw. | None. |

**My lean:** A. It's what you asked for in the first place, it's the same at one provider as at twenty, and the cost (two entries with the same times) is small.

**Questions**
1. A, B or C?
2. If A: with one provider, should **Book Now** still start on **Anyone**, or start on that one person since the times are the same? I'd keep **Anyone**, so the rule doesn't depend on how many providers there are.

Mason (12/5): "I actually kind of like the idea of not showing the provider box and just braking things down into panes with names like do if there are three or fewer providers but I want it to be consistent no matter how you get there and the separated panes won't scale to a lot of providers."

**Decided:** the Services card's rule, on the booking page too.
- **Three providers or fewer:** no **Provider** box. The week shows every provider's open days, and a day shows one pane of times per provider, each named. **Book Now** and **Book with Caleb** open the same page; the provider in the address is ignored.
- **More than three:** the **Provider** box, as 10.16 built it. **Book Now** starts on **Anyone**; **Book with Caleb** starts on **Caleb Ault**.
- The one number lives in `shared/utils/providers-named.ts` (`MOST_PROVIDERS_NAMED`, `namesEveryProvider`). The Services card and the booking page both use it, so they switch together.
- A loyal client of a small studio finds their person by name on the day. One thing to watch: the week lights up a day when *anyone* is free, so they may open a day and find only someone else's pane. With three panes at most, that's quick to see.

**Built**
- [x] The rule. Specs: `providers-named.spec.ts` (0–3 named, 4/12/20 not, no providers listed); the booking page with 1, 2 and 3 providers, from no address, a listed provider and an unlisted one: no box, everyone's days, a pane per provider on the day; no providers listed; four providers from **Book Now** (**Anyone**) and from **Book with …** (that person). The choice's other specs now use four providers.
- [x] The walkthrough's Part C: step 1 expects no **Provider** box, the old steps 2–3 are gone, and a new last step clicks **Book Now** and expects the same page as step 1.
- Gates (12/5): Angular ui 5,214 on Windows and on Linux (both on the published 0.5.1); lint and `ng build` clean. The walkthrough ran as written after the last doc edit, on a blank scratch database: 39 Expects, all passing. The screenshots of Part C steps 1 and 9 are the same page.

---

# Phase 11 — Manage Products for running the business

T29, T32–T37, G19, and P6–P8.

### 11.1 Business overview *(table helpers + business_logic/reporting + endpoint + ui)*
- [x] **`TableHelpers::BusinessMetrics`**, aggregate SQL only:
  - active memberships by product
  - monthly recurring revenue (the sum of current memberships' prices)
  - next month's forecast (memberships due to bill, less cancellations taking effect before then)
  - revenue by month (completed payments less refunds)
  - class seats planned vs capacity, from the derived schedule and the weekly plans
- [x] **`Reporting::BusinessOverviewHelper`** builds the overview (OQ-17):
  - **Members:** total, by tier, and the change on last month
  - **Revenue:** last month, this month so far, next month's forecast
  - **Classes:** utilization, the last 4 weeks from check-ins and the next 4 weeks from plans and bookings
  - the five slots most often under 40% full, and the five most often full
- [x] `GET /api/admin/business_overview` (`manage_products`).
- [x] Tests through the helper, on a seeded set of subscriptions, payments, refunds and check-ins with a fixed clock: each number, each cut-off and each edge (a refund in the next month, a cancellation effective mid-month).
- [x] **Business Overview** at the top of Manage Products: a stat row, revenue by month (12 months), and two class lists. Specs.
- How each number is defined (built this way, 12/5):
  - **A membership is in force** at an instant when a completed charge covers that instant and no cancellation has taken effect by then.
  - **Monthly recurring revenue** is what billing would charge each membership in force: the catalog price of its tier for the person holding it. A tier that can no longer be bought counts 0, since billing would fail too.
  - **Next month's forecast** is the same sum over the memberships still active and not cancelled that start by next month's 1st.
  - **Revenue** is money taken through Square less card refunds, by the studio's calendar month. Store credit is left out: it isn't money in.
  - **The change on last month** compares today's count with the count at the same point of last month (the 31st falls back to last month's last day).
  - **The slot lists** are recurring classes only. A slot is "most often under 40%" or "most often full" when that holds for more than half of its meetings in the eight weeks around today.
  - Utilization and monthly recurring revenue are worked out in the helper, not in SQL, because both need the derived schedule or the catalog's price rules. The table helper still holds every query.
- **Found walking it (12/5):** no class or slot in the seed has a capacity, on a blank database or on yours. A class's fill is planned seats against its capacity, so the **Classes** card read **0%** and both lists said no class was usually under 40% or usually full, as if the classes ran empty. Now, when no class had a seat to fill on either side of today, the card shows **—** and "No class has a capacity yet, so there's nothing to fill. Set a class's Default capacity under Class Schedules.", and both lists say "Shown once a class has a capacity." Specs. Whether to set capacities is OQ-58.

### 11.2 Grouped tiles *(ui: manage dashboard)*
- [x] The tiles in headed groups (OQ-16, decided):

  | Group | Tiles |
  |---|---|
  | **Classes & scheduling** | Class Schedules, Schedule Grid, Close Classes, Scheduling Exceptions, Attendance Templates, Skills, Class Tags, Locations, Room Schedules |
  | **Staff** | Instructors, Who's Teaching What, Shift Requests, Time Off Requests, Service Providers, Roles |
  | **Memberships & sales** | Products, Pricing Overview, Price Schedules, Membership Tiers, Memberships, Entitlements, Event Sessions, Bundles, New Workshop, Cancellation Policies (10.13) |
  | **Discounts & credits** | Vouchers, Coupons, Comps, Refund Effectiveness |
  | **Reports** | Enrollment Trends, Open-Seat Heatmap, Room Occupancy, Membership Revenue |
  | **Website** | Site Theme, Fonts, Page Content, Studio Settings (2.8) |

  *(v0.11: the **Subscriptions** tile is **Memberships** since 3.8, and its revenue page is **Membership Revenue Summary**.)*

- [x] Each tile is shown only to people who can use it. Today only **Roles** is filtered (P7).
- [x] Specs: the groups and their order, and the per-permission tile sets. `manage-dashboard.component.spec.ts`'s flat-list tests are rewritten.
- Done (12/5): each group's tiles sort by title, and a group with none left isn't shown. A tile's gate is what its page's own endpoints check when it loads, not just the `manage_products` that Manage Products asks for. An admin sees every tile.
  - **Admins only:** Scheduling Exceptions, Time Off Requests, Service Providers, Roles, Entitlements, Vouchers, Coupons, Comps, Refund Effectiveness, Site Theme, Fonts, Page Content. Their endpoints are admin-only, or the tables they read are open only to an admin.
  - **`manage_class_schedule`:** Class Schedules, Schedule Grid, Close Classes, Attendance Templates (11.4), Class Tags, Enrollment Trends, Open-Seat Heatmap.
  - **`manage_skills`:** Skills. **`view_admin_instructor_load`:** Who's Teaching What.
  - **Everyone who reaches Manage Products:** the rest.
  - Found doing it: Manage Products itself is guarded by `manage_products`, so a scheduler or a skills manager who lacks it never reaches the tiles their permission opens. And `manage_products` alone can't read `people` or `purchase_items`, which is why Entitlements is for admins only. Both fall under OQ-32 (grants when someone needs them), so nothing more was changed.

### 11.3 The login prompt *(@honuware/ui: auth; server_components: platform/auth)*
- [x] **At start-up:** an error that isn't a 401 from `/api/me` or `/api/remember` (5xx, network, 429) is retried once. The person isn't treated as signed out on its account.
- [x] **Mid-visit:** a 401 tries `/api/remember` once and repeats the request. Only if that fails does it clear the sign-in and go to Log In **with `returnUrl`**.
- [x] **Two tabs:** a device token stays valid for 30 seconds after it is rotated, so the slower tab isn't signed out. The server records the previous token's hash and its expiry: two columns on `device_tokens`, framework migration **`honuware/0005_device_token_grace`** (0004 went to 4.8's lower-case emails).
- [x] Tests:
  - library specs for each path
  - server tests: the old token works for 30 s and is refused after, as any stale token is today. (The plan said a reused token "still ends every session, as today"; nothing does that today. A stale token is simply refused.)
- [x] Ship as one server_components change and one `@honuware/ui` release. *(Mason: publish the release and the knottyyoga pin.)*
  - **Released 12/6:** honuware **`a169840`** (CI green) and `@honuware/ui` **0.6.0** (a minor version: the library gained exports). Both apps' `GIT_TAG` bumped to `a169840` and 0.6.0 installed with `--save-exact`; commit each app's `CMakeLists.txt`, `ui\package.json` and `ui\package-lock.json`.
  - Pinned gates: knottyyoga C++ 6,272 and CommunityFinder C++ 2,813, each on Windows and on Linux, cloning `a169840` (checked in the build folder); all programs built on Linux. The 11 new tests are 11.3's honuware tests.
  - **An existing database needs honuware's `0005`** before Remember Me works on it: `knottyyoga_database_helper --migrate` (or `--recreate_database`).
- **Found recording it (12/6):** the session running out mid-visit isn't recovered on pages that read a members-only table through the generic table endpoints (Memberships, for one). Signed out, those answer **400** "Table(…) is not an allowed table", not 401, so the restore never starts and the page says "Failed to load memberships". Pages with their own endpoints (Enrollment Trends) recover. The fix is **11.11**.
- Done (12/5):
  - **Start-up:** the second try comes a second after the first. A 401 is an answer, so it isn't retried, and a failure that isn't a 401 doesn't spend the remember-me cookie. A failure of the profile read after `/api/me` succeeds isn't retried; the plan named only the two sign-in calls.
  - **Mid-visit:**
    - Requests signed out at the same moment share one `/api/remember`.
    - A repeated change carries the CSRF token the new session set; the old one would be refused.
    - `/api/remember` goes straight through `HttpClient`, not the app's request queue. The queue lets four run at once, and four requests that are each waiting for `/api/remember` would hold every place.
    - Log In gets `returnUrl`, except from the home page or Log In itself.
    - A 401 from a sign-in endpoint (Log In, `/api/me`, `/api/remember`, Register, the password-reset pair) never triggers any of this. An expired session reported by one of them used to redirect; it no longer does, because start-up handles those itself.
  - **Two tabs:** the slower tab's sign-in sends no device cookie back, because its browser already holds the newer one. Sign out everywhere and a password reset delete the row, so nothing outlives them. A second rotation ends the first token's 30 s.
  - **Found doing it:** the old hash is credential material, so it is hidden from Manage Data like `secret_hash`. The seed hides it on a new database, and 0005 on an existing one.

### 11.4 Attendance plans: search people, not plans *(table helpers + endpoint + ui)*
- [x] The search starts from `people`, left-joined to plans. It matches a full name ("Bri Smith") as well as each field, and pages with the shared pager instead of stopping at 25.
- [x] A person without a plan shows **No plan yet**. Opening them shows an empty plan the admin can fill.
- [x] The tile follows its endpoint's permission, `manage_class_schedule` (P7).
- [x] Tests: someone with no plan is found; full-name search; paging; the permission.
- **Found by the mobile audit (12/5):** an opened plan's **Also on the plan** (classes they can no longer plan) listed every one on one page; before 11.4 those were in the paged plan list. It pages ten at a time now, like **Weekly classes** and **Exceptions**, with a spec. The audit's "open someone's plan" step and the pagination layout spec still picked from the old drop-down; both open a row from the list now.

### 11.5 New Workshop *(business_logic/scheduling + endpoint + ui)*
- [x] `WorkshopHelper::CreateOneOffWorkshop`, in one transaction, makes:
  - an event product (name, description, capacity)
  - its price on the default schedule
  - one event session (date, start, duration, room)
  - the instructor's staffing. **The teacher must have an account and be an instructor** (OQ-18, decided). A visiting artist is set up under **Manage Products** ▸ **Instructors** first.
- [x] To verify: **Instructors** can add someone who has no account yet. If it can't, it gets **Add an instructor** (name, email), which creates the account and sends the set-password email. Tests.
  - Verified (12/5): it couldn't. **Add instructor** only searched people who already had an account. It now has **Someone new** (first name, last name, email), which creates the account, makes them an instructor and sends the set-password email. An email that already has an account is refused with a pointer to search for them instead.

  Tests read the result back through the Events reader and the catalog.
- [x] `POST /api/admin/workshops` (`manage_products`). Endpoint tests.
- [x] **New Workshop**, a one-page form, shown on the dashboard and on Event Sessions. Its fields:
  - Title, Description
  - Date, Start time, Length
  - Room
  - Instructor, with "Visiting teacher? Add them under **Instructors** first."
  - Capacity, Price
  - Photo

  Saving opens the workshop's public page. Specs.

### 11.6 Pricing Overview says what it is *(ui)*
- [x] An intro line: "Each column is a price for people holding that membership or role. **Standard** is what everyone else pays, and what a member pays when their column is blank."
- [x] **Standard** becomes **Standard (everyone)**. Permission columns use display names.
- [x] **Bug (P6):** only pricing-eligible permissions become columns, as Membership Tiers promises.
- [x] Specs: the text, the names, and an ineligible permission's absence.
- Done (12/5): both views (By Product and By Schedule) carry the new headings, and the back link reads **Back to Manage Products**. "Pricing-eligible" is the **Offered for pricing** tick on Membership Tiers, the same filter a product's own pricing matrix uses.

### 11.7 Products grouped *(OQ-19: nothing to build)*
- Gifford's "categorize the products" most likely meant Manage Products' grid of tiles, the same point as Thomas's, and 11.2 groups those.
- The **Products** list itself has eight seeded products, so it stays as it is. If it grows, sectioning it by each product's existing kind, plus a search box, is a small change.

### 11.8 Reports that look forward *(business_logic/reporting + ui)*
- [x] **Enrollment Trends** and **Open-Seat Heatmap** get **Last 12 weeks** / **Next 4 weeks**:
  - back: check-ins
  - forward: plans and bookings over the derived schedule
  - both count recurring classes, not only materialized sessions
- [x] **Who's Teaching What** counts recurring classes from the derived schedule (P8).
- [x] **Membership Revenue** (was Subscription Revenue until 3.8): totals by month, and counts labelled as counts (P8).
- [x] Each report links to the others in a **Reports** row, so they're found together (T37).
- [x] Tests through each helper on a fixed clock; specs.
- How it's built (12/5):
  - One rule fills a seat everywhere, the Business Overview included (`Scheduling::OccurrenceFill`): a class that has happened counts its check-ins; one still ahead counts its weekly plans if it's a recurring class, or its booked seats if it's paid.
  - **Enrollment Trends** buckets by Monday-to-Sunday week. "This week" is the week today falls in where the class is held. **Last 12 weeks** runs up to now, **Next 4 weeks** from now.
  - **Open-Seat Heatmap** buckets by the class's own day and start hour. It now shows weekly classes only: a one-off event doesn't repeat at a time of the week, so it doesn't belong in a weekly grid.
  - **Who's Teaching What** keeps counting its roster as booked plus checked in. A class nobody has booked yet now counts with a roster of 0, where before it didn't appear. One-off workshops still count for whoever is staffed to teach them.
- **Found walking it (12/5):** **Enrollment Trends** left out every class without a capacity, which is every one of yours (OQ-58). **Next 4 weeks** read "No classes in these weeks" over a full timetable, with Kit's plan in it. The trend counts people, so a class without a capacity now counts too; its bar's tooltip gives the number without "/ capacity (%)". The **Open-Seat Heatmap** is about open seats, so it still leaves such a class out. Tests through `ReportingHelper` (both directions, and the heatmap still skipping it) and a spec.

### 11.9 Staff change a member's membership as the member does *(ui: manage subscriptions; OQ-54, added in v0.9)*
- [x] The staff membership page's **Upgrade Membership** (**Upgrade Subscription** until 3.8) becomes the member's **Change membership** panel (3.3): every tier with its preview, the confirm in words, and "choose who comes off" for fewer seats. The server already takes any tier from there (3.2), and a cheaper one waits for the period end. Today the page offers only the dearer tiers, and a change to fewer seats gets the server's refusal, since the page can't ask.
  - The panel is shared, not copied, so the member's page and the staff page can't drift apart. The confirm names the member ("We'll charge \$51.33 to Kit's VISA ••••1111…").
- [x] Specs: the panel on the admin page, an upgrade, a switch, and fewer seats choosing who comes off.
- Done (12/5):
  - **Server:** two staff reads (`manage_subscriptions`). One gives the member's name, their card as "VISA ••••1111", and the membership as the member's own page sees it, so "can it change" and "a switch is waiting" agree on both pages. The other is the member's own preview for a tier. The change itself already took "who comes off".
  - **Page:** **Change membership** shows where the member's page would show it: an active membership, or one with a switch waiting. Its sentences are about the member ("Kit keeps Monthly Membership until…", "Kit is now on Premium Membership. We charged \$42.67."). An upgrade opens the new membership with that line on top. A switch stays on this one, now showing "Changing to … from …". **Card on File** names the card instead of Yes / No.
  - **Found building it:** **Manual payment** on a member's membership page always failed. The server wrote an empty value into the card column, which the database refused. Fixed, with a test.
  - **Found walking it (12/5):** "Changing to **…** from …." read as three columns, with a gap before the full stop, on this page and on the member's **My Membership**. The banner is a flex row, so the words, the bold name and the "." each became a column. They're one sentence now on both pages, with a layout spec on each.

### 11.10 Found while building Phase 7 *(business_logic/payment + table helpers; added in v0.19)*
Both are older than Phase 7 and were left as they are.
- [x] **Duplicate leaves a bookable service half-copied.** The copy gets the listing (and since 7.1 its picture) and the prices. It gets no lengths (product variants), no **Provider Type** and no **Required Room Type**. Each copied price still points at the source's length, so the copy can't be booked until those are set again by hand. Fix: copy the variants, the two types, and point each copied price at the copied variant. Tests through `ProductHelper` and the booking reader.
- [x] **Deleting a product leaves its listing's picture behind.** `Products::DeleteProduct` removes an unshared listing, but not its picture's `table_item_photos` row. Sharing removes both (`ProductListingHelper`). It's harmless clutter, since listing ids aren't reused. The fix belongs in business logic, because table helpers can't call `ImageHelper`. A test should check that no picture row is left for a listing that's gone.

  Done: Duplicate copies the lengths, **Provider Type** and **Required Room Type**, and points each copied price at the copied length (`ProductHelper::DuplicateProduct`; tests book the copy through `CatalogHelper`). `ProductHelper::DeleteProduct` removes the product and its unshared listing's picture. Note: nothing on the site called `Products::DeleteProduct`; a product is deleted today only through Manage Data's generic delete, which bypasses both. `ProductHelper::DeleteProduct` is ready for a **Delete** button when one is wanted.

  **Found walking it (12/5):** the copied **Massage** still wasn't the same service. Its **Cancellation Policy** read "No policy (full refund always)", and its **Booking Windows** had no "Anyone (no membership)" row, where the original has 7 days. Duplicate also dropped Visibility and Booking Permission, Reminder Hours, Booking Cutoff Hours, capacity, length, and the check-in and room-schedule settings. Now one table-helper call, `Products::CopyBookingSettings`, copies every one of those from the original's row in a single statement. Each Booking Window is copied too. Tests: the table helper's copy (every column, a blank one included, and nothing else moved), and `ProductHelper` reading the windows back as the booking page does.

### 11.11 A session that runs out on a generic-table page *(server_components: platform endpoints; found recording the review packet, 12/6)*
- [x] A signed-out request through the generic table endpoints for a table that isn't public answers **401** (not authenticated), so 11.3's restore starts. A signed-in request without access keeps today's **400** "not an allowed table". Public tables stay readable signed out.
- [x] Tests: each generic read and write endpoint signed out on a members-only table (401), signed in without the grant (400), and signed out on a public table (200); a library spec that a 401 from `get_filtered_table_rows` restores and repeats.
- [x] Ships as a honuware change and a pin bump in both apps. No migration.

  **Done 12/6, honuware `0925eec`** (committed and pushed by me, per Mason's go-ahead for the two honuware repos). The seven generic **reads** (`get_table_rows`, `get_filtered_table_rows`, `get_row`, `get_rows_by_column`, `get_row_by_values`, `get_fk_options`, `resolve_fk_display`) now share one check, `EndpointAuthHelper::RequireTableAllowed`: signed out, 401; signed in without access, 400 as before. The four **writes** already answered 401 signed out (`RequireTableWriteAccess`), and the two photo reads check sign-in first, so they didn't change.
  - Before switching to 401 I checked that no public page reads a members-only table signed out, because a 401 sends the visitor to Log In. In knottyyoga every caller is a Manage or Staff page; CommunityFinder's public pages read only its four public tables (categories, scene tags, neighbourhoods, venues); the library reads generic tables only in its admin editors.
  - **No `@honuware/ui` release:** the interceptor already restores any 401, so the library didn't change. Its new spec (`web_components` `9539946`) pins it for `get_filtered_table_rows`, but a 0.6.1 would publish the same code as 0.6.0. Both apps stay on 0.6.0.
  - CommunityFinder's `crud_test.cpp` expected 400 signed out in three places; now 401.
  - Gates: honuware **2,084** on Windows and on Linux (+12) and CI green; at the pin, knottyyoga **6,284** and CommunityFinder **2,825**, each on Windows and on Linux, every program built, both clones checked at `0925eec`. `@honuware/ui` 583 on Windows, lint clean, CI green. The apps' Angular code didn't change, so 5,320 and 733 stand.

#### Testing Phase 11 locally
Phase 11 is Manage Products for running the business. This walks through what you can see:
- the **Business Overview** and the tiles in groups (11.1, 11.2);
- a visiting teacher added under **Instructors**, and a **New Workshop** with them (11.5);
- **Pricing Overview**'s wording (11.6);
- the overview after a sale, and staff changing a member's membership as the member would (11.1, 11.9);
- **Attendance Templates** finding people, with a plan or without (11.4);
- the reports looking forward, and their **Reports** row (11.8);
- **Duplicate** on a bookable service (11.10).

Use two windows: an ordinary one for you, and a private one for Kit.

Money amounts and dates depend on the day you run it. Each step says how they're worked out, with the figures for December 5.

**Covered by the automated tests, not here:**
- 11.3, the login prompt: deleting a cookie or failing a server answer on cue isn't a hand step. The library specs and the server tests cover start-up, mid-visit and two tabs, and the review packet's recording shows each one (Part I of `Claude\Review\2026-12-06 Beta feedback Phase 11`).
- **Change membership**'s "choose who comes off" for fewer seats (11.9). Kit holds a one-seat membership.
- 11.2's tiles for someone who isn't an admin, and an Instructors email that already has an account being refused (11.5).
- 11.8's **Who's Teaching What** and **Membership Revenue** numbers, and the fill percentages once classes have a capacity (OQ-58).
- The set-password email to a new instructor. Locally the mail password is a fake one, so nothing is sent.
- 11.10's delete removing a listing's picture: nothing on the site deletes a product yet.

**Setting up**
1. **Stop the server** and close the test helper, since a program that's running can't be rebuilt.
2. **Server build.** In Visual Studio, choose the plain **x64-Debug** configuration and build. It's pinned to honuware **`a169840`**, which has 11.3.
3. **`@honuware/ui`.** Nothing to do: 0.6.0 is installed in `ui\`, and step 5's restart of `ng serve` picks it up.
4. **A blank database.** Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
5. **Start the server.** Then stop `ng serve` in `ui\` with Ctrl+C and start it again, so it serves this build.

**Part A: Manage Products before any sales (11.1, 11.2).** Your window.
1. Click **Sign In**, and sign in as yourself, password `pass`.
2. Open the **Admin** menu and click **Manage Products**.
   - Expect, under **Manage Products**, **Business Overview** with five figures:
     - **Members**: 0, "Same as last month"
     - **Monthly memberships**: \$0.00, "What the memberships in force bill each month"
     - **Revenue**: \$0.00, "This month so far", "Last month: \$0.00"
     - **Next month**: \$0.00, "Memberships due to bill, less cancellations"
     - **Classes**: **—**, "No class has a capacity yet, so there's nothing to fill. Set a class's Default capacity under Class Schedules." (OQ-58)
   - Expect, under them, **Revenue by month** with twelve month names and no bars, then **Often under 40% full** and **Often full**, each reading "Shown once a class has a capacity."
3. Scroll down.
   - Expect six headed groups, in this order, each group's tiles in alphabetical order:
     - **Classes & scheduling**: Attendance Templates, Class Schedules, Class Tags, Close Classes, Locations, Room Schedules, Schedule Grid, Scheduling Exceptions, Skills
     - **Staff**: Instructors, Roles, Service Providers, Shift Requests, Time Off Requests, Who's Teaching What
     - **Memberships & sales**: Bundles, Cancellation Policies, Entitlements, Event Sessions, Membership Tiers, Memberships, New Workshop, Price Schedules, Pricing Overview, Products
     - **Discounts & credits**: Comps, Coupons, Refund Effectiveness, Vouchers
     - **Reports**: Enrollment Trends, Membership Revenue, Open-Seat Heatmap, Room Occupancy
     - **Website**: Fonts, Page Content, Site Theme, Studio Settings

**Part B: a visiting teacher, and a workshop with them (11.5).** Your window.
1. Click **Instructors**, then **Add instructor**.
   - Expect **Add an instructor**, with **Someone new** chosen over **Someone with an account**, and under it: "A visiting teacher, say. If the email has no account, one is made and we email them a link to set a password."
   - Then **First name**, **Last name**, **Email**, **Bio**, **Photo**, and **Create**.
2. Type `Nadia` in **First name**, `Visitor` in **Last name** and `nadia.visitor@example.com` in **Email**. Click **Create**.
   - Expect, in green: "Added Nadia Visitor. We've emailed nadia.visitor@example.com a link to set a password." **Nadia Visitor** is in the list.
3. Click **← Back to Manage Products**, then **New Workshop**.
   - Expect **New Workshop** and "A one-off class with its own price. Saving puts it on sale and opens its page."
   - Under **Instructor**: "Visiting teacher? Add them under Instructors first."
   - Under the buttons: "Still needed: a title, a date, a room, an instructor and a price." **Save** is greyed out.
4. Fill it in:
   - **Title**: `Partner Acro Intensive`
   - **Description**: `Two hours of partner acrobatics with a visiting teacher.`
   - **Date**: a week from today
   - **Start time**: `10:00 AM`
   - **Length**: **2 hours**
   - **Room**: **Main Gym**
   - **Instructor**: **Nadia Visitor**. Expect her in the list, with the five seeded instructors.
   - Leave **Capacity** at 12. **Price**: `45`
   - Expect: the "Still needed" line is gone and **Save** can be clicked.
5. Click **Save**.
   - Expect the workshop's own page, **Book Event**: **Partner Acro Intensive**, "Two hours of partner acrobatics with a visiting teacher.", the date with "10:00 AM - 12:00 PM", "Knotty Yoga Studio — Main Gym", "12 of 12 spots remaining" and **Total** \$45.00.
6. Click **Events** in the header.
   - Expect **Partner Acro Intensive** with \$45.00 and **Book Now**.

**Part C: Pricing Overview (11.6).** Your window.
1. Open **Admin** ▸ **Manage Products** and click **Pricing Overview**.
   - Expect **← Back to Manage Products** above the title, and under it: "Each column is a price for people holding that membership or role. **Standard** is what everyone else pays, and what a member pays when their column is blank."
   - The price columns read **Standard (everyone)**, **Gold member**, **Platinum fitness**, **Silver member**. **Partner Acro Intensive** is listed at \$45.00 under **Standard (everyone)**.
2. Click **By Schedule**.
   - Expect the same intro, and the same four columns under **2026 Standard Pricing**.

**Part D: Kit buys a membership and plans a class (11.1, 11.8).** The private window.
1. Click **Sign In**, and sign in as Kit, password `kit`. Click **Memberships**.
2. On **Knotty Yoga Silver Membership**, leave **Just me** chosen and click **Subscribe**.
   - Expect **Subscribe to Knotty Yoga Silver Membership**, with **Start today**: "*X* today for the rest of December, then \$160.00 on the 1st of each month." *X* is \$160.00 times the days left in the month, today included, over the days in the month. On December 5 it's \$139.35.
3. Under **Payment Method**, enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP, and click **Save Card**. Then click **Subscribe & pay** *X*.
   - Expect **Membership Created!** and "Your first payment of *X* has been processed."
4. Click **Classes** in the header, then **Next week**.
   - Expect **Classes I can take** chosen, and each class marked **Not planned**, "Tap to plan".
5. On the first class, **Beginner Knotty Yoga** on Sunday, click **Not planned**.
   - Expect: **Going**, "Planned".

**Part E: the overview after a sale, and changing Kit's membership (11.1, 11.9).** Your window.
1. Open **Admin** ▸ **Manage Products**.
   - Expect, under **Business Overview**:
     - **Members**: 1, "1 more than last month", and under it **Knotty Yoga Silver Membership** 1
     - **Monthly memberships**: \$160.00
     - **Revenue**: *X*, "This month so far"
     - **Next month**: \$160.00
   - **Revenue by month** has one bar, over **Dec**.
2. Click **Memberships**.
   - Expect one row: **Kit Williams** with Kit's address, **Knotty Yoga Silver Membership**, **Active**, from today to the month's last day, next billing on the 1st of next month, card on file **Yes**.
3. Click **Knotty Yoga Silver Membership** in that row, not Kit's name, which opens Kit's record in Manage Data.
   - Expect **Knotty Yoga Silver Membership**, **Active**, **Card on File** "VISA ••••1111", and a **Change membership** button.
4. Click **Change membership**.
   - Expect **Change membership** with every other tier, and **Never mind**. Each says what today costs: the price difference times the same fraction of the month as in Part D. On December 5:
     - **Knotty Yoga Silver Couple's Membership**, \$240.00 a month: "Upgrade — \$69.68 today, then \$240.00 a month"
     - **Knotty Yoga Gold Membership**, \$200.00 a month: "Upgrade — \$34.84 today, then \$200.00 a month"
     - **Knotty Yoga Gold Couple's Membership**, \$300.00 a month: "Upgrade — \$121.94 today, then \$300.00 a month"
     - **Knotty Yoga Gold Family Membership**, \$400.00 a month: "Upgrade — \$209.03 today, then \$400.00 a month"
5. On **Knotty Yoga Gold Membership**, click **Choose**. Call its amount *U*.
   - Expect **Upgrade to Knotty Yoga Gold Membership**: "We'll charge *U* to Kit's VISA ••••1111 today for the *N* days left in this month, and Kit moves to Knotty Yoga Gold Membership now. From" the 1st of next month "it's \$200.00 a month." *N* counts today. Then **Confirm** and **Back**.
6. Click **Confirm**.
   - Expect **Knotty Yoga Gold Membership**, **Active**, and in green: "Kit is now on Knotty Yoga Gold Membership. We charged *U*."
7. Click **Change membership** again.
   - Expect **Knotty Yoga Silver Membership** first now: \$160.00 a month, "Switch on" the 1st of next month ", then \$160.00 a month". Kit is on Gold, so Gold isn't offered.
8. On **Knotty Yoga Silver Membership**, click **Choose**.
   - Expect **Switch to Knotty Yoga Silver Membership**: "Kit keeps Knotty Yoga Gold Membership until" the month's last day ". Knotty Yoga Silver Membership starts" the 1st of next month "at \$160.00 a month. Nothing is charged today."
9. Click **Confirm**.
   - Expect, in green: "Kit is switching to Knotty Yoga Silver Membership on" the 1st of next month.
   - Under it, in blue, one sentence with the full stop right after the date: "Changing to Knotty Yoga Silver Membership from Jan 1, 2027." (on December 5), all of it after "Changing to" in bold.
   - **Cancel Reason**: "Switching to Knotty Yoga Silver Membership".
10. Open **Admin** ▸ **Manage Products**.
    - Expect: **Members** 1, now under **Knotty Yoga Gold Membership**. **Monthly memberships** \$200.00. **Revenue** *X* + *U*. **Next month** \$160.00: Silver, from the 1st.
11. In Kit's window, open the menu under Kit's name and click **My Membership**.
    - Expect **Knotty Yoga Gold Membership**, **Active**, and the same blue sentence: "Changing to Knotty Yoga Silver Membership from Jan 1, 2027." (on December 5).

**Part F: Attendance Templates (11.4).** Your window.
1. Open **Admin** ▸ **Manage Products** and click **Attendance Templates**.
   - Expect "Members' weekly class plans. Find anyone by name or email, with a plan or without, and open them to see or change it.", a **Search by name or email** box, and **Everyone with a weekly plan:** with **Kit Williams**, "No classes yet". Part D's tap was for one date only, not every week.
2. Type `Kit Will` in **Search by name or email**.
   - Expect **Kit Williams** again: the search matches a whole name.
3. Clear the box and type `Nadia`.
   - Expect **Nadia Visitor**, nadia.visitor@example.com, "No plan yet".
4. Click **Nadia Visitor**.
   - Expect her plan, open and empty: **Back to the list**, **Weekly classes** with "No membership or role lets Nadia Visitor plan a weekly class.", and **Exceptions**, "None."
5. Click **Back to the list**.
   - Expect the search still showing **Nadia Visitor**.

**Part G: reports that look forward (11.8).** Your window.
1. Open **Admin** ▸ **Manage Products** and click **Enrollment Trends**.
   - Expect, under the title, a **Reports** row: **Enrollment Trends**, **Open-Seat Heatmap**, **Who's Teaching What**, **Room Occupancy**, **Membership Revenue**.
   - "Each class's weeks so far: the people checked in.", **Range** **Last 12 weeks**, and "No classes in this range.": no class has met yet.
2. Open **Range**.
   - Expect: **Last 4 weeks**, **Last 8 weeks**, **Last 12 weeks**, **Last 26 weeks**, **Last 52 weeks**, **Next 4 weeks**, **Next 8 weeks**.
3. Click **Next 4 weeks**.
   - Expect "Each class's coming weeks: the members planning to come, and the seats booked for paid classes."
   - A row of weekly bars for each class: **Aerial Rope**, **Beginner Knotty Yoga**, **Beginner Partner Acro**, **Handstands**, **Intermediate Partner Acro**, **Knotty Yoga**. Weeks run Monday to Sunday, each labelled with its Monday.
   - **Beginner Knotty Yoga** has one bar reading 1: the week holding the Sunday Kit planned. Every other bar reads 0.
4. Click **Open-Seat Heatmap** in the **Reports** row, then choose **Next 4 weeks** under **Range**.
   - Expect "How full the weekly classes are set to be, by day and hour: the members planning to come. Red slots have room to fill." and "No weekly classes with seats in these weeks.": it counts open seats, and no class has a capacity (OQ-58).

**Part H: Duplicate a bookable service (11.10).** Your window.
1. Open **Admin** ▸ **Manage Products**, click **Products**, then **Massage**.
   - Note what it has: **Cancellation Policy** "Massage and other services", **Provider Type** **Massage Therapist**, **Required Room Type** **Massage Room**, three lengths under **Product Variants** (60-, 90- and 120-Minute Massage), their prices \$160.00, \$220.00 and \$300.00, and under **Booking Windows**, "Anyone (no membership)" 7 days.
2. Click **Duplicate**.
   - Expect **Massage (Copy)**, "This product is inactive and will not appear in the product list by default.", and everything from step 1: the same cancellation policy, Provider Type, Required Room Type, three lengths, three prices and 7-day booking window.
3. Click **← Back to manage portal**, then **Products**.
   - Expect: no **Massage (Copy)** in the list.
4. Tick **Show Inactive**.
   - Expect **Massage (Copy)**, code `massage_copy`, under **Massage**, marked inactive.

---

# Phase 12 — Manage Data becomes a developer's tool, and a red-team pass *(mostly server_components)*

T30, T31, T41 and G18.

**Decided (OQ-20):** Manage Data is a developer's tool, so it gets its own permission and a warning rather than a friendlier editor. v0.1's help text, foreign-key previews, table list and history (its 12.1–12.4) are deferred to 10.3. A bad edit can still be undone, coarsely, from RDS's seven days of point-in-time backups (Deploying to AWS).

### 12.1 Its own permission *(server_components: platform; @honuware/ui: crud, auth; knottyyoga seed)*
- [x] A framework permission **`manage_data`**, given through a framework **Developer** role. Framework migration **`honuware/0006_manage_data_permission`** (0005 went to 11.3) adds both, and gives the role to every current admin so CommunityFinder's admins keep access. It is idempotent.
- [x] The Manage Data page (`/admin`), its menu item and `get_db_schema` require `manage_data`, not just admin.
  - The generic endpoints keep Phase 1's rule (a table grant), because about twenty Manage Products pages use them (1.1).
- [x] The knottyyoga seed gives **Developer** to Mason's account only. Testers made admins for the beta no longer see Manage Data.
- [x] A banner on the page: "Developer tool: this edits the raw data, with no undo. Day-to-day work belongs in Manage Products."
- [x] Tests:
  - an admin without the role gets 403 on `get_db_schema` and has no menu item; with the role, both work
  - the migration grants the role to existing admins, and running it twice changes nothing
  - library specs for the guard and the banner

### 12.2 Red-team pass *(server_components + knottyyoga)*
- [x] **Route census test:** walk every registered route. Signed out, each one must answer 401 unless it is on a reviewed public list. The list lives in the test with a reason per entry, so a new endpoint is private until someone says otherwise.
  - Crow's router exposes its rules; to verify. If it doesn't, a test-time list is checked against the anchors in `web_app.cpp`.
- [ ] **Ownership tests** for every route that takes another person's id or a row id (subscriptions, purchases, bookings, gift permissions, entitlements, templates): a second member gets 404.
- [ ] **An adversarial review by Claude** against a local server:
  - every route, signed out, as a member, as `manage_products` and as an admin
  - CSRF, IDOR, mass assignment through `update_item` (writing `person_id` or `status`), rate limits, and what `get_db_schema` reveals

  Findings are recorded here and each one is fixed with a test.
  - → Done as a code read of every route (findings 1–7 below). Findings 1, 2 and 4 are fixed with tests; the rest are planned in 12.4. The ownership tests above are planned there too.
- [ ] **Carried from Phase 1** (1.1 and 1.3), each with a test first:
  - `manage_products`' grant on `permissions` lets its holder edit any permission row, `admin_portal` included
    - → Fixed in 12.2 (finding 2): only an admin adds, deletes or renames a permission. The other two are planned in 12.4.
  - a wrong activation token's attempt count and admin alert are rolled back with the error, so the limit may never trip
  - `get_scaled_photo` stores a new copy for every size a signed-out caller asks for
- [ ] **Carried from Phase 2** (found while porting its tests), each with a test first:
  - a body field of the wrong JSON type (`"product_id": "abc"`) answers 500, not 400. Every endpoint that reads `Json::Value::Get<T>()` straight off the body does this, the two subscribe endpoints among them.
  - a refused signup (declined card, unknown product) answers a bare 400 with the message and no `code`, so a page can only show the text

### 12.1–12.2 as built *(12/6/2026)*

**12.1, decided while building:**
- **Who holds `manage_data`.** The framework seeds the permission and a **Developer** role holding only it. Administrator does *not* get it.
  - Migration `honuware/0006` gives Developer to every admin, but only when that run creates the role. A database seeded after 12.1 already has the role, with its app seed's choice of holders, so its first `--migrate` must not hand it to every admin.
  - knottyyoga's seed gives Developer to your account only. Your local database and production get the migration, which gives it to every admin there, so **app migration `0022`** then takes it from everyone but the seed's developer account. After that, you give or take it on **Manage Products ▸ Roles** like any role.
- **CommunityFinder's curators work in Manage Data** (CM3 OQ24: each curator sees their own tables there). So in CommunityFinder, `manage_data` means "may open the raw editor": its seed and a migration grant it to its admin and curator roles, and nothing changes for its users. Its page gets no Developer banner.
- **The Price Schedule page used Manage Data's table viewer** for its Product Prices card (**Manage Products ▸ Price Schedules ▸** a schedule). That viewer reads the schema, which now takes `manage_data`, and its rows opened Manage Data to edit. The card becomes a plain list of the schedule's prices, each product linking to its own page, where prices are edited.
  - Found by the recording: the rows listed a product's options by name (Massage's 120 before 60). They now sort by product, then **Standard** before any tier, then the product's own option order (its variants' `sort_order`). The product names are in the link colour, and Manage Data's banner link is underlined. Specs for all three.
- A Developer who isn't an admin sees in Manage Data only the tables their permissions grant. The generic endpoints keep Phase 1's rule, as planned.

**12.2, what the review found** (a code read of every route; each one is checked live before its fix):
1. **Seven "admin" routes check only that you're signed in.** Any member could cancel a class session (with refunds), block a provider's dates (cancelling their bookings), promote a waitlist and raise capacity, approve time off and shift swaps, and write any provider's availability and templates. Fixed by giving each the permission its page already requires.
2. **`manage_products` can edit the `permissions` table**, and every permission check looks a permission up by *name*. A holder could rename their own permission to `admin_portal` or `run_scheduled_jobs` and pass those checks. (Carried from Phase 1, now with the route to exploit it.)
3. **`manage_products`' table grants include other people's money and access rows** (subscriptions, charges, entitlements, bookings) through the generic writes, with no column limit.
4. **Booking a class series for someone else** skips the gift-permission check that single bookings and the cart make.
5. **Changing your email needs no password** and no confirmation of the new address, so a stolen session can take the account for good.
6. **Register has no rate limit**, and three generic writes echo raw database errors.
7. The two Phase 2 carry-overs are confirmed: a wrong JSON type in a body answers 500 (about 320 reads in 70 files), and a refused signup has no `code`.

The route census can't ask Crow for its routes (the list is private). It reads Crow's debug print of its routing tree, then sends every path in it signed out.

**12.2, what was fixed in this phase:**
- **Finding 1:** the seven route files (thirteen routes) take `manage_products`, the permission their pages already need. Each has a test: a signed-in member without it gets 403 and nothing changes.
- **Finding 2:** honuware's generic writes now leave the `permissions` table's names to admins. Adding a permission, deleting one, or changing a `name` takes the admin role; the grant still lets **Membership Tiers** tick "Offered for pricing". Tests: a grantee can't rename, add or delete, but can change other columns; an admin renames.
- **Finding 4:** booking a class series for someone else makes the same gift-permission check as a single booking. Tests: refused without the permission, and nothing is booked; allowed with it.
- **The route census** runs in honuware's tests, so it also runs in each app's test executable against all of that app's routes. Each app keeps its own public list in a test file, with a reason per entry.
  - **What its first runs found.** Signed out, 31 routes in honuware and the app checked the request before sign-in, so they answered 400 naming the missing field instead of 401:
    - honuware's three generic writes and `update_user_password`;
    - 27 app route files (class schedules, series, tags, specialty costs, the person plan, Add instructor, New Workshop, check-in, quick accounts).

    None of them let anything through: each refused the real request later. Each now checks sign-in first.
  - **The public lists.**
    - honuware's: 21 routes, which are signing in and out, the emailed links, site info, fonts and photos, the generic reads, and one route that only honuware's tests register.
    - knottyyoga's (`app_public_routes_test.cpp`): 31 routes, which are the public pages' content, classes, instructors and events, the shop and the cart quote, membership start options, and the calendar feed, whose address carries its token.
  - CommunityFinder will need its own list when it moves to this pin (its OQ15).

#### Testing Phase 12 locally
Phase 12 makes Manage Data a developer's tool. This walks through what you can see:
- Manage Data's menu item and banner, for you as the site's developer (12.1);
- the **Developer** role on **Roles**, and an admin without it (12.1);
- giving the role to someone and taking it back (12.1);
- a price schedule's **Product Prices**, now a plain list (12.1).

Use two windows: an ordinary one for you, and a private one for Caleb, an admin who isn't a developer.

**Covered by the automated tests, not here:**
- 12.2's fixes, because nothing on the site lets a member reach them:
  - the thirteen routes that now take `manage_products`;
  - the permissions table's names;
  - booking a class series for someone else;
  - the route census, and the 31 routes that now check sign-in first.
- `get_db_schema` refusing an admin without `manage_data`, which leaves Manage Data with no tables to show.
- Migrations `honuware/0006` and `0022` on a database that already has admins. This walkthrough starts from a blank one, which gets the role from the seed.

**Setting up**
1. **Stop the server** and close the test helper, since a program that's running can't be rebuilt.
2. **Server build.** In Visual Studio, choose the plain **x64-Debug** configuration and build. It's pinned to honuware **`6908d29`**, which has 12.1 and 12.2.
3. **`@honuware/ui`.** Nothing to do: 0.7.0 is installed in `ui\`, and step 5's restart of `ng serve` picks it up.
4. **A blank database.** Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
5. **Start the server.** Then stop `ng serve` in `ui\` with Ctrl+C and start it again, so it serves this build.

**Part A: Manage Data, for you (12.1).** Your window.
1. Click **Sign In**, and sign in as yourself, password `pass`.
2. Open the **Admin** menu.
   - Expect **Manage Data**, **Manage Products** and **Blog Posts**.
3. Click **Manage Data**.
   - Expect **Admin Portal**, and under it an orange banner: "⚠ **Developer tool:** this edits the raw data, with no undo. Day-to-day work belongs in Manage Products." **Manage Products** is underlined: it's a link.
   - Under the banner, **Select Table**, as before.
4. Click **Manage Products** in the banner.
   - Expect **Manage Products**, with **Business Overview**.

**Part B: the Developer role (12.1).** Your window.
1. Scroll to **Staff** and click **Roles**.
   - Under **All roles**, expect **Developer**, "Develops the site: may open Manage Data, the raw table editor.", with **People** 1 and **What it allows** "Manage data".
2. Click **Developer**.
   - Expect **Developer**, **What it allows:** **Manage data**, and **People with this role (1)**: you.

**Part C: an admin who isn't a developer (12.1).** The private window.
1. Click **Sign In**, and sign in as Caleb, password `caleb`.
2. Open the **Admin** menu.
   - Expect **Manage Products** and **Blog Posts**, and no **Manage Data**.

**Part D: giving the role, and taking it back (12.1).**
1. In your window, on **Developer**, type `Caleb` in **Search for a person** under **Add a person**, then click **Caleb Ault**.
   - Expect **People with this role (2)**, with **Caleb Ault** in it.
2. In Caleb's window, reload the page, then open the **Admin** menu.
   - Expect **Manage Data**, above **Manage Products**. The menu catches up when the site loads.
3. Click **Manage Data**.
   - Expect **Admin Portal** and the same banner as in Part A.
4. In your window, on **Caleb Ault**'s row, click **Remove**, then **Confirm**.
   - Expect **People with this role (1)**.
5. In Caleb's window, reload the page, then open the **Admin** menu.
   - Expect **Manage Products** and **Blog Posts**, and no **Manage Data**.

**Part E: a price schedule's prices (12.1).** Your window.
1. Click **← Back to Roles**, then **← Back to manage portal**. Scroll to **Memberships & sales** and click **Price Schedules**, then **2026 Standard Pricing**.
   - Expect **Product Prices**: "To change a price, open the product.", then the columns **PRODUCT**, **TIER**, **OPTION** and **PRICE**. It's a plain list, with no **New Item** and nothing to edit.
   - Nine prices, all **Standard**, by product. Each product's name is a link, in the link colour:
     - **Intro Workshop** \$9.00
     - **Knotty Yoga Gold Couple's Membership** \$300.00
     - **Knotty Yoga Gold Family Membership** \$400.00
     - **Knotty Yoga Gold Membership** \$200.00
     - **Knotty Yoga Silver Couple's Membership** \$240.00
     - **Knotty Yoga Silver Membership** \$160.00
     - **Massage**, in its own order: **60-Minute Massage** \$160.00, **90-Minute Massage** \$220.00, **120-Minute Massage** \$300.00
2. Click **Massage** in the list.
   - Expect **Massage**'s own page, marked **Bookable Service**, with its **Pricing** card, where prices are edited.

### 12.4 Follow-ups from the review *(planned, not built in Phase 12)*
These are bigger than a fix with a test. Each one changes what a page can do, or touches dozens of files.
- **Finding 3: `manage_products` writes money and access rows through the generic API.** About twenty Manage Products pages edit through it, so pulling the grants would break them. Plan:
  - give each page that writes `subscriptions`, `subscription_charges`, `entitlements`, `entitlement_assignments` or `bookings` its own endpoint;
  - then drop those tables from the grant.

  Until then, only admins hold `manage_products` in the seed, so no one gains anything an admin doesn't already have.
- **Finding 5: changing your email.**
  - **Your Account** asks for the current password before an email change.
  - The new address gets a link, and the change happens when it's opened. The old address is told.
  - This needs the page, the server and a walkthrough.
- **Finding 6: register and the generic writes.**
  - Register gets a per-address rate limit through the same gate as sign-in.
  - The three generic writes answer a plain "couldn't be saved" in place of the database's own message, which they log. Manage Data still shows a developer the reason, from the server log.
- **The Phase 2 carry-overs:**
  - **A wrong JSON type** in a body becomes `Json::TypeError`, which the shared endpoint handler turns into a 400. That touches about 70 endpoint files' catch blocks, so it's a sweep of its own.
  - **A refused signup** gets a `code`.
- **Ownership tests:** for each route that takes another person's id or a row id, a second member gets 404. The code read found no route missing its owner check, apart from finding 4. These tests keep it that way.
- **The Phase 1 carry-overs** (the `permissions` one is fixed, finding 2):
  - **The activation-token attempt count** is written outside the transaction that fails.
  - **`get_scaled_photo`** stores only the sizes the site asks for.

Split for two streams (D7), 12/8 (agentic development plan, Phase 5). Each part below is a work item (`wst createTask` makes it from its Touches line); a part in honuware and an app becomes one item per repo, honuware's first. Parts with no hot file in common run side by side.

#### 12.4a Manage Products writes money and access rows through its own endpoints *(finding 3, first half)*

**Touches:** repos: knottyyoga · hot files: web_app.cpp (adds), ServerAccessNetwork (adds) · migration: none · depends on: nothing

Each Manage Products page that writes `subscriptions`, `subscription_charges`, `entitlements`, `entitlement_assignments` or `bookings` gets its own endpoint (business logic, a thin endpoint, its test), and the page uses it in place of `add_item` / `update_item` / `delete_item`. The pages look and behave the same; the walkthrough shows each one still saving.

**Walkthrough** (12/15, written by the walkthrough stage). So far the branch moves one page: **Event Sessions** saves an attendee's status through `POST /api/admin/set_booking_status/{id}`. A blank database has no booking, so first the test helper seeds one: Kit Williams, attended, on last week's Sunday Beginner Knotty Yoga. Then, in your window:
1. Sign in as Mason, password `pass`. Open the **Admin** menu, click **Manage Products**, then the **Event Sessions** card.
   - Expect: **Event Sessions** with the buttons **New Workshop** and **Create Event Session**.
2. Under **Status**, choose **All Statuses**.
   - Expect: a **Class Drop-In** card with "1 / 0 booked".
3. On that card, click **Attendees (1)**.
   - Expect: a table with **Name**, **Status**, **Booked** and one row, **Kit Williams**, with **Attended** chosen.
4. In Kit Williams's **Status**, choose **No Show**.
   - Expect: **No Show** chosen.
5. Reload the page, choose **All Statuses** again, and click **Attendees (1)**.
   - Expect: Kit Williams still reads **No Show**: the change was saved.
6. In Kit Williams's **Status**, choose **Attended** again.
   - Expect: **Attended** chosen.

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`: the four `ky` gates (server and UI, Windows and Linux) passed on the branch's last commit.
- C2 *(command)* Outside spec files, no call to `addItem`, `addItemFetchPrimaryKey`, `updateItem` or `deleteItem` in `ui/src` names one of the five tables: `rg -n -U "(addItem\w*|updateItem|deleteItem)\([^;]*?['\"](subscriptions|subscription_charges|entitlements|entitlement_assignments|bookings)['\"]" ui/src --glob "!*.spec.ts"` prints nothing.
- C3 *(command)* Every endpoint `.cpp` the branch adds under `server/knottyyoga_server/src/endpoints/` has a `*_test.cpp` beside it that the branch also adds, and every business-logic `.cpp` it adds has one too.
- C4 *(judge, hard)* Every page that wrote one of the five tables through the generic writes on the base commit (`git grep` at `base_commit`, following table-name constants) now calls its own endpoint; each endpoint file holds only `HandlePost`/`SetupRouting` and the exported function, with the work in `business_logic/` (CLAUDE.md, "Endpoints are thin").
- C5 *(command)* Each new access call in `ServerAccessNetwork.ts` has a case in `ServerAccess.mock.spec.ts`, and each changed page's `*.component.spec.ts` changed with it.
- C6 *(command)* The latest walkthrough run's Expects all held, and the run has a step that saves on each page C4 names.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/15/2026** (Beta 12.4a, merged as `0cf7ade`; [the work item's note](obsidian://open?vault=Agent%20Work&file=Beta%2012.4a) has the screenshots and recording for a month):
- Built:
  - 12.4a: an attendee's Status on Event Sessions saves through its own route, `POST /api/admin/set_booking_status/{id}`, not the generic write on the bookings table; the page looks the same
  - The route has its row in the permission matrix, and refuses a waitlisted booking (those are promoted, not set)
  - A booking with no purchase (a class drop-in) saves No Show without an error
  - The Create Event Session time-preview spec sets up its own data, so random order no longer fails it
- Choices made without asking:
  - The walkthrough uses a class drop-in attendee seeded by the test helper (setting: none, an engineering choice)
  - The slot's secret key in `stream.json` lost its "=" padding, which the server refuses (setting: none, an engineering choice)
- Code review: a waitlisted booking could be set straight to confirmed without taking a seat count: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - knottyyoga Linux (pinned 6a252e5): 6497 passed
  - knottyyoga ui Linux: 5415 passed

#### 12.4b The grant loses those tables *(finding 3, second half)*

**Touches:** repos: knottyyoga · hot files: create_database.cpp, app migrations (adds) · migration: app · depends on: 12.4a

`manage_products` no longer grants the five tables in the seed, and an app migration takes the grants from existing databases. Test: a `manage_products` holder who isn't an admin gets 403 from the generic writes on each, and every Manage Products page still saves (12.4a's endpoints).

#### 12.4c Changing your email *(finding 5)*

**Touches:** repos: server_components, honuware-web-components, knottyyoga · hot files: register_framework_endpoints.cpp (adds), honuware migrations (adds), honuware public routes (adds), ServerAccessNetwork (adds) · migration: honuware · depends on: nothing

honuware: `set_user_info` asks for the current password before an email change, a pending change waits for the new address's link (a new framework table and migration), the old address is told, and the link's route is public. `@honuware/ui`: the access calls for it. knottyyoga: **Your Account**'s fields for it, and the pin and package bumps. CommunityFinder's account page needs the same once it moves to this pin.

#### 12.4d Register's rate limit, and plain errors from the generic writes *(finding 6)*

**Touches:** repos: server_components · hot files: none · migration: none · depends on: nothing

Register goes through the sign-in gate per address. The three generic writes answer "couldn't be saved" and log the database's own message.

#### 12.4e A wrong JSON type answers 400 *(the Phase 2 carry-over)*

**Touches:** repos: server_components, knottyyoga · hot files: everything · migration: none · depends on: nothing

The shared endpoint handler turns `Json::TypeError` into a 400, and the endpoints' own catch blocks stop turning it into a 500: about 70 files. A sweep, so it runs alone in each repo; best started when nothing else is waiting there.

#### 12.4f A refused signup gets a code *(the Phase 2 carry-over)*

**Touches:** repos: knottyyoga · hot files: none · migration: none · depends on: nothing

A declined card or an unknown product answers 400 with a `code` as well as the message, and the checkout pages use the code. Test per refusal; the walkthrough shows a declined card (the sandbox's declining card).

**12.4f as built** *(12/15/2026, branch `claude/ky/beta-12.4f`)*:
- **Server:** a new `Payment::PaymentRefusalCode` / `PaymentRefusalResponse` (`payment_refusal.h`) gives the two codes, `CARD_DECLINED` (any Square decline reason) and `PRODUCT_NOT_FOUND`.
  - Declined card: `purchase_pay_card`, member and staff signup (`subscriptions`, `admin_subscriptions`) and both membership changes now answer 400 with `code`. Signup and change results carry `declined`.
  - Unknown product: `purchase_create` (the checkout page's order) and the member signup answer 400 with `code`. The cart and service booking keep their 404 and gain the code, and the change-product 404 gains it too.
  - Tests: one per refusal at each endpoint (the staff change-product one in `admin_subscription_actions_test.cpp`, `cdd8159`), plus `payment_refusal_test.cpp` and the two helper assertions.
- **UI:** `shared/utils/payment-refusal.ts` reads the code; checkout, cart, event, series and service booking, the membership signup and the membership change panel show the page's own words for each code. The old `type === payment_declined` branches (which the server never sent) are gone. A spec per code each page handles.
- **Walkthrough:** the declined-card step uses the sandbox's declining card on a membership signup or a checkout.

**12.4f walkthrough** *(blank database, 12/15/2026)*

**What this walkthrough can and can't do.** A scratch database has no Square access token, and the build workflow's guard refuses to set one, so no card can be saved and no charge made. Both refusals are therefore **shown by Playwright**: it answers the signup call with the 400 and `code` the server sends (the shape `payment_refusal_test.cpp` and the endpoint tests pin down), and gives the page a saved card to pay with. What the page says for each code is what's checked here; the real sandbox decline is the **Try it yourself** step in the note.

**Part A: a declined card is told by its code (shown by Playwright).** Kit.
1. Click **Sign In**, and sign in as `kiteagle@gmail.com` with password `kit`.
2. Menu ▸ **My Membership**. On **Knotty Yoga Silver Membership**, click **Subscribe**. Playwright gives Kit one saved card, which **Payment Method** shows as **Decline (VISA ...0002)**.
3. Click **Subscribe & pay**. Playwright answers the signup with 400, the code `CARD_DECLINED` and Square's reason.
   - Expect: a red message "Your card was declined. Please try a different card."

**Part B: an unknown product is told by its code (shown by Playwright).** Still Kit.
1. Reload the page, and click **Subscribe & pay**. Playwright answers the signup with 400 and the code `PRODUCT_NOT_FOUND`.
   - Expect: a red message "This item is no longer available. Please go back and choose again."

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`: the four `ky` gates passed on the branch's last commit.
- C2 *(command)* The branch adds or changes at least one server test per refusal (a declined card; an unknown product) that checks the answer's status is 400 and its body has `code`: `knottyyoga_tests --gtest_filter=<those tests>` passes, and each fails on `base_commit` (run there by the validator).
- C3 *(command)* Outside spec files, no checkout page decides on the refusal's message text: `rg -n "(Card declined|declined|Unknown product)" ui/src/app/pages/shop --glob "!*.spec.ts"` finds no comparison against a server message (an `===`, `includes(` or `match(` on it).
- C4 *(judge, hard)* Every checkout page that can get either refusal (membership, class pack, workshop and any other the base commit's `PaymentHelper` callers reach) reads the `code`, and each has a spec case for each code it handles.
- C5 *(command)* The latest walkthrough run's Expects all held, and one of its steps pays with the sandbox's declining card (`ccof:customer-card-id-declined`) and shows the decline.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/15/2026** (Beta 12.4f, merged as `8b51f07`; [the work item's note](obsidian://open?vault=Agent%20Work&file=Beta%2012.4f) has the screenshots and recording for a month):
- Built:
  - 12.4f: A declined card answers 400 with `CARD_DECLINED` as well as Square's message, at the card payment, the member and staff signups and both membership changes
  - 12.4f: An unknown product answers 400 with `PRODUCT_NOT_FOUND` at every checkout, the cart, service booking and the change of tier included
  - 12.4f: Every checkout page reads the `code` and shows its own words; staff are told "The card was declined." and "This item is no longer available."
- Choices made without asking: The walkthrough shows both refusals with Playwright answering the signup call, because a scratch database has no Square token (setting: none, an engineering choice)
- Code review:
  - The cart, service booking and change of tier answered 404 for an unknown product: fixed
  - The staff change-product endpoint had no `PRODUCT_NOT_FOUND` code: fixed
  - No test for the member change-product and staff signup unknown-product codes: fixed
  - A declined staff upgrade said "Your card was declined": fixed
  - The staff signup, walk-in and upgrade pages never read the `code`: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - knottyyoga Linux (pinned 6a252e5): 6477 passed
  - knottyyoga ui Linux: 5395 passed

#### 12.4g Ownership tests

**Touches:** repos: knottyyoga · hot files: none · migration: none · depends on: nothing

For each route that takes another person's id or a row id, a second member gets 404. Tests only; nothing to walk through.

#### 12.4h The Phase 1 carry-overs

**Touches:** repos: server_components · hot files: none · migration: none · depends on: nothing

The activation-token attempt count is written in its own transaction, so it survives the failure it counts. `get_scaled_photo` stores only the sizes the site asks for.

### 12.3 Deferred (OQ-20)
- Help text: a description under each table and field, written for every table and column.
- Found by Phase 7's browser run: eleven tables show their raw table name, because they have no `admin_table_friendly_names` row. They are `admin_alerts`, `favorite_instructor_notifications`, `provider_availability`, `provider_buffer_overrides`, `schedule_template_entries`, `schedule_templates`, `scheduling_exceptions`, `shift_change_requests`, `signup_open_reminders`, `time_off_requests` and `user_favorite_instructors`. Most of their columns have no name either. 7.5 named the two under a product.
- Foreign keys show the record they point at, with **Open**.
- A left-hand list of tables instead of the dropdown (G18).
- History and restore, sized in OQ-20:
  - an `admin_change_log` that the four generic writes fill in the same transaction
  - a **History** list on each row
  - **Restore**

---

# Phase 13 — Search engines and the first page *(T44)*

### 13.1 The basics *(ui + server)*
- [x] Each public page has its own `<title>` and `<meta name="description">`, plus Open Graph tags for links shared in messages.
  - **They must be in the served HTML** for link previews and most crawlers, which don't run JavaScript. 9.4's page route puts them there, through the app hook for the class, instructor and event pages and the site's defaults elsewhere.
  - Angular sets the same tags as the visitor moves between pages, for Google and for the browser tab.
- [x] `robots.txt` and a `sitemap.xml`:
  - the public pages, every class and every instructor
  - generated by a server endpoint that CloudFront serves at `/sitemap.xml`
- [x] Tests: each route's title in the browser; each page's tags in the served HTML (with 9.4's tests); the sitemap lists the seeded classes and instructors.

**13.1, decided while building** (12/6/2026):
- **What 9.4 already did:** the served page carries a title, description and link-preview tags. Class, instructor and event pages get their own; every other page gets the site's. So Phase 13 is the rest.
- **One source for the tags, server and browser.** A new public **`GET /api/page_head?path=…`** (honuware) answers the tags the served page would carry for that address, built by the same code. Angular asks it on every page change and sets the tab's title, the description and the link-preview tags from the answer. Nothing is written twice, so what Google reads after running the page can't differ from the served HTML.
  - The answer isn't cached on the server: a renamed class shows on the next page change. The browser revalidates it each time (an ETag, so usually a 304).
  - If it fails, the tab keeps the site's title, as today.
- **Every public page gets its own title and description** (knottyyoga's hook, one list):
  - The title is the menu label that opens the page: **Get Started**, **About *studio***, **Location**, **Cancellation Policy**, **Classes**, **All Classes**, **Instructors**, **Gallery**, **Events**, **Providers**, **Blog**, **Memberships**, **Services**, **Calendar**, **Sign In**, **Create an account**. The tab reads "Classes | *the site's title*". The home page keeps the site's title alone.
    - *As built:* About's title names the studio, as its menu entry does ("About Harbor Pilates"). A studio with no name gets the site's title there.
  - The description is one sentence naming the studio, for example "Workshops and events coming up at *studio*." The studio's name is data (`{site_name}`, filled in by honuware); the sentence is the platform's.
  - Detail pages: a class, an instructor, a provider, an event, a product (`/shop/<id>` and its subscribe page) get their own name, description and photo.
  - Signed-in pages (My Account, Manage Products, Staff…) keep the site's title, as today.
- **`/robots.txt` and `/sitemap.xml`** (honuware routes; the app supplies the list):
  - The sitemap lists the public pages, every active class, every instructor on Instructors and every provider on Providers, as absolute addresses on the site's own address. Event pages need a sign-in, so they're left out.
  - robots.txt names the sitemap and keeps crawlers out of the signed-in areas (`/my/`, `/manage`, `/admin`, `/staff`, `/blog-admin`, the cart, checkout and booking pages). **It does not block `/api/`:** Google fetches the page's data from there when it runs the page, and link previews fetch photos from there.
  - CloudFront needs nothing new: after 9.4's change, the default behaviour sends both addresses to the server.

**13.1 as built** *(12/6/2026, honuware `a3fd7ef`, both apps pinned to it)*:
- **honuware:**
  - `GET /api/page_head?path=` is public, reads no session cookie and sets none, and is revalidated each time with an ETag. It refuses an address that doesn't start with `/` or that is under `/api/` (400).
  - `{site_name}` in a page's title or description is the studio's name. With no name, that text is dropped and the site's own is used.
  - `/robots.txt` and `/sitemap.xml` are served for every site, from the list an app registers. An app that registers nothing gets "allow everything" and an empty sitemap. **CommunityFinder** is in that state until it registers its own pages.
  - The three routes join the census's reviewed public list.
- **knottyyoga:**
  - the fixed pages' table;
  - product pages (`/shop/<id>` and `/shop/subscribe/<id>`, active products only) and provider pages get their own tags;
  - the sitemap list, and robots.txt's private areas;
  - `ng serve` now also sends `/robots.txt` and `/sitemap.xml` to the server, as CloudFront does.
- **The tab:**
  - a new `PageHeadService`, started at boot, asks after every page change and sets the title, description and preview tags;
  - Site Theme writes the site's title into the tab whenever the settings arrive; the service puts the page's title back after it;
  - when the **Browser tab title** itself changes, it asks again, since every page's title carries it.
- The memberships page reached from a member's renewal links (`/shop/subscriptions`) is titled **Memberships** too, but isn't in the sitemap: one listing of the same memberships is enough.

#### Testing Phase 13 locally
Phase 13 names each page in the browser tab. This walks through what you can see:
- each public page's name in the tab, signed out (13.1);
- signed in, the public pages keep their names and your own pages show the site's title (13.1);
- changing the site's **Browser tab title**, which every page's name follows (13.1).

Use one ordinary window. Each step says what the **tab** reads.

**Covered by the automated tests, not here:**
- What a link preview or a search engine reads: each page's title, description and picture in the page the server sends. Locally `ng serve` sends the pages, not the server, so you can't see it here. Part D shows it, run by Playwright against a server set up the way production is.
- `/robots.txt` and `/sitemap.xml`'s contents. Part D shows those too.
- The description and preview tags Angular writes as you move around. They aren't visible in a window.
- A class that's been made inactive, or a product that's been turned off, getting the site's title.

**Setting up**
1. **Stop the server** and close the test helper, since a program that's running can't be rebuilt.
2. **Server build.** In Visual Studio, choose the plain **x64-Debug** configuration and build. It's pinned to honuware **`a3fd7ef`**, which has 13.1.
3. **A blank database.** Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
4. **Start the server.** Then stop `ng serve` in `ui\` with Ctrl+C and start it again. It needs the restart this time: its proxy settings changed.

**Part A: page names, signed out (13.1).**
1. Open the site.
   - Expect the tab to read **Knotty Yoga Fitness Studio**: the home page has the site's title alone.
2. Click **Get Started**.
   - Expect **Get Started | Knotty Yoga Fitness Studio**.
3. Open the **About** menu and click **About Knotty Yoga**.
   - Expect **About Knotty Yoga | Knotty Yoga Fitness Studio**.
4. Open the **About** menu and click **Instructors**.
   - Expect **Instructors | Knotty Yoga Fitness Studio**.
5. Click **Caleb Ault**.
   - Expect **Caleb Ault | Knotty Yoga Fitness Studio**.
6. Click **All Classes**.
   - Expect **All Classes | Knotty Yoga Fitness Studio**.
7. Click **Beginner Knotty Yoga**.
   - Expect **Beginner Knotty Yoga | Knotty Yoga Fitness Studio**.
8. Press the browser's **Back** button.
   - Expect **All Classes | Knotty Yoga Fitness Studio** again.
9. Click **Services**, then **Events**, then **Blog**, then **Memberships**.
   - Expect **Services | …**, **Events | …**, **Blog | …** and **Memberships | Knotty Yoga Fitness Studio** in turn.
10. Click **Sign In**.
    - Expect **Sign In | Knotty Yoga Fitness Studio**.

**Part B: signed in (13.1).**
1. Sign in as yourself, password `pass`.
   - Expect **Knotty Yoga Fitness Studio**: you're back on the home page.
2. Click **Classes**.
   - Expect **Classes | Knotty Yoga Fitness Studio**.
3. Open your name's menu and click **Profile**.
   - Expect **Knotty Yoga Fitness Studio**: your own pages keep the site's title.

**Part C: the site's title (13.1).**
1. Open the **Admin** menu, click **Manage Products**, then **Site Theme**.
   - Expect **Knotty Yoga Fitness Studio**.
2. On **Brand basics**, change **Browser tab title** to `Knotty Yoga Studio` and click **Save this section**.
   - Expect "Saved. Your site is using these changes now.", and the tab to read **Knotty Yoga Studio** at once.
3. Click **Events**.
   - Expect **Events | Knotty Yoga Studio**.
4. Open the **Admin** menu, click **Manage Products**, then **Site Theme**. Change **Browser tab title** back to `Knotty Yoga Fitness Studio` and click **Save this section**.
   - Expect the tab to read **Knotty Yoga Fitness Studio** again.

**Part D: what search engines and link previews read (13.1).** *Shown by Playwright; nothing for you to do.* It runs the server on a blank database with `HONUWARE_SHELL_URL` set, so the server sends the pages, as in production. Then it opens:
- **a class page's source:** its `<title>` is "Beginner Knotty Yoga | Knotty Yoga Fitness Studio", with the class's description and `og:url`;
- **`/robots.txt`:** "Disallow:" lines for `/my/`, `/admin`, `/manage`, `/staff`, `/blog-admin` and the cart, checkout and booking pages; no `/api/`; and the sitemap's address;
- **`/sitemap.xml`:** the home page, the public pages, every class and every instructor, on the site's address.

### 13.2 Server rendering: later, in its own plan *(OQ-21, decided)*
- A server-rendered signed-out home page means a Node runtime next to the C++ server, or a pre-render step. The page's content comes from the database at run time, so a build-time pre-render goes stale.
- **Decided:** 13.1 now. A separate plan, **Server-rendered public pages.md**, gets written if Mason wants more after Phase 9's speed work and 11.1.
- Google and Bing run JavaScript. Most other crawlers, and link previews, read only the HTML. 13.1's tags reach them because 9.4 puts the tags in the HTML; the page's body text still doesn't.
- Public photos are cached at CloudFront's edge in 9.8, which answers the image-cache half of OQ-21.

---

# Phase 14 — Verification

**Decided 12/6/2026 (Mason): no migration work.**
- Mason's words: "I deployed the first beta with the square sandbox and have no intention of migrating it's database to the new deployment… don't waste / spend time worrying about migration at this point."
- Every release from here starts from a new database:
  - the second beta, on the Square sandbox;
  - then the real release, on live Square.
- So 14.2's `--migrate` check of a sandbox.15-era copy is dropped.
- The migrations' own tests still run in every gate, and the reinstall's "record the migrations" step stays: it's part of a fresh install (Phase 15).

### 14.1 Build and test (Claude, both platforms, reported per platform)
- [x] server_components: Windows, Linux.
- [x] knottyyoga: Windows, Linux, pinned; same test names on both.
- [x] CommunityFinder at the new pin: Windows, Linux.
- [x] Angular: Windows, Linux (`ng test` as CI runs it); `ng build`; lint.
- [x] Playwright: layout specs at all sizes (including 8.6's attendance control), the mobile audit with the hand-started :4300 server, 2.6's double-pay spec, 10.11's Back/Forward spec.
- [x] `@honuware/ui`: specs, lint, build.

#### 14.1 as built (12/6/2026)
Everything at honuware **`b4da168`** (14.2's `Vary` fix), pinned in both apps; neither app is committed.

| Suite | Windows | Linux |
|---|---|---|
| honuware (server_components) | 2122 | 2122 |
| knottyyoga, pinned; all four programs built | 6352 | 6352 |
| CommunityFinder, pinned; all four programs built | 2877 | 2877 |
| Angular `ui/` (`ng test`) | 5345 | 5345 |
| `@honuware/ui` 0.7.0 specs | 631 | 631 |

- `ng build` and `ng lint` are clean for `ui/`, and `@honuware/ui`'s lint and build are clean on both platforms.
- knottyyoga went from 6347 to 6352: 14.2's decline fix added two tests and honuware's `Vary` fix three. Angular went from 5344 to 5345 (below).
- **The mobile audit, everything:** every route at all 7 sizes plus every layout spec, including 8.6's attendance control, `pay-once` (2.6) and `navigation` (10.11's Back and Forward), against a hand-started :4300 server. **1501 passed, 2 failed, 681 skipped**; the self-test and the typecheck pass.
  - The 2 failures are the staff tables at phone width in `pagination.spec` ("staff-sessions", "manage-events": a 358 px table in a 324 px card). They've been known since v0.17.6 and are in the committed code.
  - **Found and fixed:** the first run failed 30 more: Manage Data's pages at every size, and the admin table view at phone sizes. Phase 12 put Manage Data behind `manage_data`, and the audit's stand-in admin never got it, so the guard sent it home. The stand-in admin now holds the Developer role and `manage_data`, as the blank database's admin does, with a spec. Rerun: those 30 pass.

### 14.2 End to end
- [x] A throwaway database with `--install_schema`, then the scripted checks:
  - signed-out writes refused
  - a second membership refused without the tick, allowed with it
  - a declined card leaves nothing
  - an invitation with a link registers and takes the seat
  - that seat is still there after the billing run renews the membership (P14)
  - `site_info` with a cache hit and a 304
  - a public photo with its long-lived cache header
  - a page address served with the site's font links and a class page's own tags (9.4)
  - each start choice's charge and dates, with the billing run driven forward to the 1st (2.3)
  - one booking cancelled from a two-item cart refunds only its share, and matches the cancel preview (2.9, 10.13)
- [x] A throwaway database with `--install_schema --force` followed by the `set_secret` block, exactly as Phase 15 runs it.
- ~~A copy of a sandbox.15-era database with `--migrate`~~ Dropped 12/6: every release starts from a new database (Decided, above).

#### 14.2 as built (12/6/2026)
**The scripted checks: 82 of 82 pass**, against the real Windows server on a blank `--install_schema` database, paying the Square sandbox. Billing runs go through the test helper, as the scheduler would. Mail goes to a local catcher on the same machine, so registration's activation email and the invitation are really sent and nothing leaves the machine. What each check proves:
- **Signed-out writes:** seven writes (cards, subscriptions, an order, the cart, Manage Data's add, an invite, a sharing request) are refused with 403 by CSRF. With a forged CSRF cookie and header, which a script can send, each is refused with 401 by the sign-in check. Nothing is written.
- **A second membership:** refused (409, "This person already has a membership") without the tick and nothing written; with it, bought.
- **A declined card:** a membership on the sandbox's declining card, and a cart order paid with Square's declining card, each leave no membership, no entitlement and no completed payment. The order stays unpaid and can be cancelled, which frees its time.
- **An invitation:** inviting an address with no account answers `invitation_sent`; registering turns it into a request for that seat; accepting seats them.
- **The seat after renewal (P14):** after the billing run charges the next month, the invitee is still on the membership, on the new month's entitlement.
- **`site_info`:** a minute's cache, `Vary` naming the site, and 304 on a matching ETag. The cache hit is shown by what it serves. The test helper, a separate program the server isn't told about, changes the hero headline. A plain ask still gets the old headline and ETag; a `no-cache` ask gets the new ones.
- **A public photo:** the plain address redirects to the `?v=` one, which is an image kept for a year, `immutable`.
- **A page address (9.4):** the home page and a class page come from the server with the site's Google font links. The class page has its own title, description and `og:url`.
- **Start choices (2.3):** **Start today** charges exactly the shown part-month amount and bills next on the 1st at studio midnight; **Start on the 1st** charges nothing, grants nothing, and the billing run on the 1st charges the full price and grants the month from the 1st; staff's **rest of this month free** charges the full price now and next on the 1st of the month after; staff's **later month** charges nothing until that 1st; a member sending a staff choice gets 400.
- **One booking from a two-item cart (2.9, 10.13):** the cancel preview's refund is that booking's line times the policy's percent; cancelling refunds exactly that, Square is asked for that share only, the order reads partially refunded, and the other booking stays confirmed.

**Two bugs found, both fixed with tests:**
- **A card Square declines with its general code answered 500.** Paying an order with the sandbox's declining card got "An unexpected error occurred" instead of the decline. The pay endpoint knew three of Square's decline codes, and the sandbox (like many real cards) answers `GENERIC_DECLINE`. `PayWithCard` now marks every decline as one, whatever Square's code, and the endpoint answers 400 with Square's reason, as a declined membership already did. App-only: `payment_helper.h/.cpp`, `purchase_pay_card.cpp`, plus a helper test and an endpoint test.
- **`Vary: X-Honuware-Site` never reached a client** (honuware `b4da168`, both apps pinned to it). The security-headers middleware replaced every response's `Vary` with `Origin`, so `site_info`, page addresses, robots.txt and the sitemap lost the header that keeps one site's answer from being served for another. Unit tests call the routes without the middleware, so only a running server shows it. It now adds `Origin` to the endpoint's own value. Three honuware tests.

**The reinstall rehearsal, exactly as Phase 15 runs it** (Finishing website 19.2 steps 3–6), on Linux with the Release programs from the pinned build, into a throwaway database that already held a site:
- `--install_schema --force` without `HONUWARE_ALLOW_DESTRUCTIVE` is refused (exit 1); with it, it finishes: `install_schema_done` once, **36** `seed_image_added`, and nothing from the problems search.
  - 19.2 step 3 says to expect **34**. The seed has 36 pictures now, so that line needs updating before Phase 15.
- `--migrate`: `[migrate] event=success applied=28 skipped=0`.
- The eight `set_secret` lines (dummy values) each print `Secret '<name>' set to '<value>'.`
- The server starts; health answers `{"db":"ok","status":"ok",…}`; `/robots.txt` and `/sitemap.xml` carry `website_address_login`'s address; the scheduler helper logs `login_success` and `event_loop_starting`.

### 14.3 Hand-testing walkthrough
- [x] One walkthrough across all phases, from a blank database, with exact menu and field labels, no URLs. Each phase's own walkthrough is folded in.

#### Testing everything locally (14.3)
One sitting, one blank database, every phase's headline behaviours in the order a studio would meet them. Each step names the phase item it checks, such as "(2.3)". The parts are journeys, and later parts lean on what earlier ones made, so run them top to bottom. It walks through:
- a visitor finding their way, signed out: the home page, Get Started, intro workshops, classes, Services, Memberships and the page names (Phases 5, 7, 8, 9, 10, 13);
- Kit signed in without a membership, and the newcomer link (Phases 3, 5, 8);
- Manage Products before any sale: the overview, the tiles, Studio Settings, prices, Site Theme and Page Content (Phases 2, 5, 8, 10, 11, 12, 13);
- your own membership, a second one, and an invitation you call off (Phases 2, 3, 4);
- Kit's membership: a declined card, a declined upgrade, an upgrade, a seat shared and a switch to fewer seats called off (Phases 2, 3, 4);
- sharing a seat by invitation, and the billing run carrying the seat into next month (Phases 2, 3, 4);
- a service booked through its provider, a cart, and cancelling one booking of it (Phases 2, 7, 10);
- product listings shared between sizes (Phase 7);
- planning the week, the calendar and the late window (Phase 8);
- classes, pictures, workshops, pricing, the revenue chart and staff changing a membership (Phases 1, 3, 8, 9, 11);
- cancelling a membership, Manage Data as a developer's tool, and Change Password (Phases 1, 3, 6, 7, 10, 12).

Use two windows: an ordinary one for you, and a private one for a visitor who becomes Kit. Part G borrows your window for Mason2 for a while, and Part O borrows the private one for Caleb. Each charge goes to Square's sandbox, so no real money moves.

Money amounts and dates depend on the day you run it. Each step says how they're worked out. **Start today** and an upgrade charge by the day, today included, in the studio's months. Where a source gave the figures for December 5, they're quoted as an example.

**Covered by the automated tests, not here:**
- Phase 1's refusals: a signed-out visitor's or a member's add, update or delete (401 or 403), reading the five private tables signed out, GET on `delete_item` (405), and CommunityFinder's public tables. Also someone with `manage_products` who isn't an admin (OQ-32).
- The billing run on the 1st for a membership waiting to start, a switch's first charge, and a declined renewal; the **Past due** badge; and a member sending a staff-only start choice (400).
- The **Already bought** dialog (2.5, 2.6): no seeded product reaches it by hand. `e2e/mobile-audit/layout/pay-once.spec.ts` runs Thomas's pay, Back, Pay.
- Coupon-discounted shares, guest pairs, a 50% policy window, the studio cancelling one session of a cart, a cart paid partly by store credit, and cancelling your own unpaid order (2.9, 10.13).
- The seats changing between opening a confirm and pressing **Confirm**, and naming the wrong people (3.1).
- Months the clocks change, a studio east of UTC, and an evening between 4 PM and midnight Pacific (3.6). *Testing 3.6 locally* is the hand test for the evening.
- More than ten people you share with, and paging on **Sharing**, My Membership and **Shared with you**.
- A brand-new person registering from an emailed invitation and taking the saved seat, and that seat surviving a renewal (4.3, 4.5, 4.9): an automated end-to-end check.
- Migrations on a database you keep (Phases 6, 7, 8 and 12's Part A steps): this walkthrough starts from a blank one.
- 9.4's page head and 13.1's link previews, `/robots.txt` and `/sitemap.xml`: locally `ng serve` sends the pages, not the server. Phase 13's Part D shows them with Playwright.
- 9.8's photo headers and addresses, 9.1 and 9.5's query counts, 9.3's boot order and 9.6's requests in parallel.
- 10.11's Back and Forward journeys at phone and desktop widths, 10.1's footer at 390 px, and the iPhone home-screen icon (10.2).
- A service with more than three providers (10.16, 10.17), and **Register** reading **Registering…** (10.15).
- 11.3, the login prompt; 11.2's tiles for someone who isn't an admin; **Change membership**'s "choose who comes off" from the staff page (11.9).
- 11.8's **Who's Teaching What** and **Membership Revenue** numbers, and fill percentages once classes have a capacity (OQ-58).
- 12.2's fixes: the thirteen routes that now take `manage_products`, the permissions table's names, booking a series for someone else, and the route census.
- `get_db_schema` refusing an admin without `manage_data`.
- 5.11's email subjects, calendar text and the studio's font in emails (`every_mail_template_test.cpp`), and the site with no settings at all.

**Setting up**
1. **Stop the server** and close the test helper, since a program that's running can't be rebuilt.
2. **Server build.** In Visual Studio, choose the plain **x64-Debug** configuration and build. It's pinned to honuware **`b4da168`**. Parts F and H also use **knottyyoga_test_helper.exe** from the same build.
3. **`@honuware/ui`.** Nothing to do: 0.7.0 is installed in `ui\`, and step 6's restart of `ng serve` picks it up.
4. **A blank database.** Run **knottyyoga_database_helper.exe** from Visual Studio. Its launch settings pass `--recreate_database`.
5. **Mail (optional).** Nothing in this walkthrough needs it. Mail works locally once the database helper's launch settings have the Gmail app password (`server/SERVER.md`, *Gmail app password for outgoing mail*); a made-up one lets the server start and sends nothing. If mail is set up locally, booking a massage (Part I) emails its provider, Caleb, at their real address, and the "If mail is set up locally" lines can be checked. Without it, skip those lines.
6. **Start the server.** Then stop `ng serve` in `ui\` with Ctrl+C and start it again, so it serves this build.

**Part A: a visitor, signed out (5.1, 5.2, 5.3, 5.11, 7.3, 8.3–8.5, 8.9, 9.8, 10.1, 10.2, 10.4–10.6, 10.13, 13.1).** The private window.
1. Open the site. (10.2, 10.4, 10.5, 5.5, 5.1, 9.8, 13.1)
   - Expect the tab to read **Knotty Yoga Fitness Studio**: the home page has the site's title alone.
   - Expect: the browser tab's icon is the figure hanging in the red fabric, in white, on a dark rounded square.
   - Expect: under the headline "GET INTO THE BEST SHAPE OF YOUR LIFE, THE RIGHT WAY.", a red **Show me how** button.
   - Expect: the header reads **Get Started**, **About**, **All Classes**, **Services**, **Events**, **Blog**, **Memberships**, **Sign In**.
   - Expect: no **Upcoming classes** row; the page opens on the big photo.
   - Further down, the **Get Started** band: "The Get Started guide walks through your first visit, memberships and how classes work.", **Show me how**, and under it "New here? **Try an intro workshop**".
   - Expect every picture showing: the big photo at the top, the safe-space badge, the three studio photos in the carousel, the **Get Started** banner, the pictures beside **Why Knotty Yoga**, **Types of classes** and **Additional health services**, and the **Come join the fun!** banner near the bottom.
2. Click **Show me how**. (10.1, 10.5, 13.1)
   - Expect: **Get Started**, at the top of the page.
   - Expect **Get Started | Knotty Yoga Fitness Studio**.
3. Click the browser's **Back** button. (10.1)
   - Expect: the home page, at the top.
4. Scroll to the very bottom of the page. (5.11, 10.13)
   - Expect: the footer, ending in a **Cancellation policy** link and the copyright line, "© Copyright Knotty Yoga 2026 all rights reserved".
   - **Address:** and **Email:** with the studio's address and email.
5. Click **Cancellation policy**. (10.13)
   - Expect: **Cancellation Policy**, at the top of the page, with three policies, each with its description and then its refunds in bold:
     - **Class bookings**: "Class bookings aren't refunded. If something comes up, contact the studio; staff may give a voucher." **No refund at any time.**
     - **Massage and other services**: "Your provider sets this time aside for you. Cancel at least 24 hours ahead for a full refund." **Full refund up to 24 hours before. No refund after that.**
     - **Workshops and events**: "Workshops are planned around who's coming. Cancel a week ahead for a full refund." **Full refund up to 7 days before. 50% refund up to 2 days before. No refund after that.**
6. Click the browser's **Back** button. (10.1)
   - Expect: the home page, still scrolled to the bottom, with the footer showing.
7. Click the browser's **Forward** button. (10.1)
   - Expect: **Cancellation Policy** again, at the top.
8. Click **Get Started** in the header. (5.3)
   - Expect six numbered steps, in this order, each with its button:
     1. **What to expect**, with **See All Classes**
     2. **Try an intro workshop**, with **See intro workshops**
     3. **Find the classes for you**, with **See the class schedule**
     4. **Meet the instructors**, with **Meet the instructors**
     5. **Pick a membership**, with **Compare memberships**
     6. **Create your account and plan your week**, with **Plan my week**
   - Step 1 has three headings: **Is Knotty Yoga right for me?**, **What to wear** and **What to bring**, each over your text. "contact us", in the first, is a link.
   - Step 6 ends: "Classes in your membership need no booking: come to the studio and staff check you in at the door. Workshops and series are booked on their own pages, and My Account ▸ Notifications sets up a weekly digest and a calendar feed."
   - At the bottom of the page: "Still not sure where to start? Ask us. Our email address is at the bottom of every page." No mention of intro workshops, and no link.
9. Click **contact us**. (5.3)
   - Expect: an email to the studio's contact address (Site Theme's **Contact email**). Close it without sending.
10. Click **See intro workshops**. (5.1, 5.9)
    - Expect: the heading **Intro Workshop** (the product's name), with **See all events** beside it, and no **Series & workshops coming up**.
    - "No Intro Workshop is on the calendar right now. **Email us** and we'll set one up." A blank database schedules none.
11. Click **See all events**. (10.4, 13.1)
    - Expect: **Events**, with "No upcoming events at this time.", and no **See all events**.
    - Expect **Events | Knotty Yoga Fitness Studio**.
12. Open the **About** menu. (10.4)
    - Expect: **About Knotty Yoga**, **Instructors**, **Gallery**, **Location** and **Providers**.
13. Click **About Knotty Yoga**. Find the block that ends "Please come to our next intro workshop." (5.1, 13.1)
    - Expect **About Knotty Yoga | Knotty Yoga Fitness Studio**.
    - Expect: its button reads **Find an intro workshop**. Clicking it opens **Intro Workshop**.
14. Open the **About** menu and click **Instructors**, then **Caleb Ault**. (13.1)
    - Expect **Instructors | Knotty Yoga Fitness Studio**, then **Caleb Ault | Knotty Yoga Fitness Studio**.
15. Click **All Classes** in the header. (9.8, 13.1)
    - Expect: **All Classes**, with a picture on each of the six tiles.
    - Expect **All Classes | Knotty Yoga Fitness Studio**.
16. Click **Weekly schedule**, at the top of **All Classes**. (8.3)
    - Expect: **Classes**, the rest of this week from today, with no view choice above it. Every class shows a lock: "Requires a membership", except **Handstands**, **Aerial Rope** and **Intermediate Partner Acro**, which read "Prerequisite needed".
17. Click **Next week**, then **Beginner Knotty Yoga** on the next Sunday. (8.4, 8.5, 8.9, 10.4, 13.1)
    - Expect **Beginner Knotty Yoga | Knotty Yoga Fitness Studio**.
    - Expect: the class page, starting with **‹ All classes** above the name.
    - Expect: **Start here** under the title, and "**Leads to:** Beginner Partner Acro, Knotty Yoga". **Pricing** reads "Members only: Silver or Gold membership", with "Silver or Gold membership" a link.
    - **When it runs:** "Sundays, 10:00–11:00 AM", "Mondays, Wednesdays & Thursdays, 5:00–6:00 PM" and "Tuesdays, 6:00–7:00 PM".
18. Click **Silver or Gold membership**. (8.9)
    - Expect: **Memberships**, with the tiers. Go back.
19. Click **Services** in the header. (10.6, 13.1)
    - Expect **Services | Knotty Yoga Fitness Studio**.
    - Expect: the **Massage** card, with "With **Caleb Ault**" above **Book Now**.
20. Click **Caleb Ault**. (10.6)
    - Expect: Caleb's page: **Caleb Ault**, "Massage Therapist", their bio, and a **Book with Caleb** button.
21. Click **Memberships** in the header. (5.2, 7.3, 13.1)
    - Expect **Memberships | Knotty Yoga Fitness Studio**.
    - Expect: two cards, **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**. Each has a plain laurel at the top, with no people in it. Silver's text begins "Our introductory membership", and Gold's "More advanced classes".
    - Silver: **Just me** at \$160/month, already chosen, and **Couple** at \$240/month, with "\$120 each, save \$40 a person". Beside each, a small laurel with one or two people.
    - Gold: **Just me** at \$200/month; **Couple** at \$300/month, with "\$150 each, save \$50 a person"; **Family (3)** at \$400/month, with "\$133.33 each, save \$66.67 a person". One, two and three people in their laurels.
    - No "Browse bookable services →".
22. On the Gold card, choose **Couple**, then **Family (3)**. (7.3)
    - Expect: the heading, the text and the picture stay as they are. Only the chosen size changes.
23. Under the cards, **What each membership includes**. (5.2, 5.7, 7.3)
    - Expect: the columns headed **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**.
    - **Beginner Knotty Yoga** and **Beginner Partner Acro**: ✓ under both.
    - **Knotty Yoga**: — under Silver, ✓ under Gold.
    - **Handstands**, **Aerial Rope** and **Intermediate Partner Acro**: — under Silver, and ✓ "with approval" under Gold.
    - Under the table: "With approval: an instructor approves you for the class first."
24. On the Gold card, choose **Couple**, then click **Subscribe**. (5.2, 7.3, 2.3)
    - Expect: **Subscribe to Knotty Yoga Gold Couple's Membership**. Under **Membership Details**: \$300.00/mo, **Option** **Couple**, and Gold's text.
    - Under **When to Start**: **Start today**, with today's part-month amount then "\$300.00 on the 1st of each month", and **Start on** the 1st of next month, with "Nothing today."
    - Then "Sign in or create an account to continue", with **Sign in** and **Create an account**. There's no **Payment Method** and no subscribe button.
25. Choose **Start on** (the 1st), then click **Sign in**. Sign in as Kit, password `kit`. (5.2, 4.5)
    - Expect: back on **Subscribe to Knotty Yoga Gold Couple's Membership**, with **Option** still **Couple** and **Start on** still chosen.
    - **Payment Method** shows now, and the button reads **Subscribe**, since nothing is charged today. Don't press it.

**Part B: Kit, signed in, without a membership (3.3, 3.7, 4.6, 5.4, 5.5, 5.17, 8.3).** The private window, as Kit.
1. Open the menu under your name. (3.3)
   - Expect: **My Membership**, where **My Subscriptions** was.
2. Click **Profile**. (5.4, 4.6, 3.3)
   - Expect, under **Welcome, Kit**: a card saying "You don't have a membership yet", with **Choose a membership** and **Try an intro workshop**.
   - Then the tiles in four groups, each under its heading:
     - **Classes**: My Weekly Plan, Today's Classes, My Bookings, Workshops & Series, Attendance History
     - **Membership & payments**: My Membership, Purchase History, Saved Cards, Vouchers & Credits
     - **People**: Sharing, Favorite Instructors ("Instructors you follow and their next classes")
     - **Profile & settings**: User Information, Change Password, Notifications, My Skills
   - There's no **My Schedule** tile. **My Membership** reads "See your membership and change it", and **Sharing** "The people you share memberships and class packs with".
3. Click **Try an intro workshop**, then go back. Click **Choose a membership**, then go back. (5.4)
   - Expect: **Intro Workshop**, then **Memberships**.
4. Click **My Weekly Plan**. (5.5)
   - Expect: the page heading **My Weekly Plan**. Under the **My Weekly Plan** tab, no classes; instead, "You need a membership to plan classes", with **Choose a membership** and **Try an intro workshop**.
5. Click the **Upcoming** tab. (5.5)
   - Expect: the same block.
6. Open the menu under your name and click **My Membership**. (3.3, 5.17)
   - Expect: the page is titled **My Membership**, with "You don't have a membership yet. Choose one to start:".
   - Under that, as wide as the Memberships page: the same two cards with **Subscribe**, and **What each membership includes** under them. There's no **Browse Memberships** button.
   - Under the cards: "Not sure yet? **Try an intro workshop**".
7. Click **Try an intro workshop**. (5.9)
   - Expect: **Intro Workshop**.
8. Click **Classes** in the header. (8.3)
   - Expect: three choices above the week, **On my plan**, **Classes I can take** and **Full schedule**, with **Full schedule** chosen. While the week loads, none of the three is chosen; that may be too quick to see.
9. Click **Next week**. On the next Sunday's **Beginner Knotty Yoga**, click "Requires a membership". (8.3)
   - Expect: **Memberships**.
10. Go to the home page. (5.5)
    - Expect: still no **Upcoming classes** row. The **Get Started** band now reads "Not sure what to do next? The Get Started guide walks through booking, memberships and planning your week.", with **Show me how** and "New here? **Try an intro workshop**".
11. Open the menu under your name, click **Profile**, then **Saved Cards**. Click **Add a Card**, enter Square's decline card `4000 0000 0000 0002` with any future date, CVV and ZIP, and click **Save Card**. (3.7)
    - Expect: a red message giving Square's reason, and no new card. The sandbox won't save this card at all. Click **Cancel**.

**Part C: you, before any sales (2.8, 8.2, 8.3, 8.4, 9.2, 9.5, 10.4, 10.9, 10.13, 10.15, 11.1, 11.2, 12.1, 13.1).** Your window.
1. Open the site and click **Sign In**. (13.1)
   - Expect **Sign In | Knotty Yoga Fitness Studio**.
2. Sign in as yourself, password `pass`, and click the **Sign in** button. (10.15, 10.4, 13.1)
   - Expect: for a second or two, the button reads **Signing in…** with a spinner, and can't be clicked.
   - Expect: then the header's class link reads **Classes**, and the tab **Knotty Yoga Fitness Studio**: you're back on the home page.
3. Click **Classes**. (8.3, 13.1)
   - Expect **Classes | Knotty Yoga Fitness Studio**.
   - Expect: three choices above the week, **On my plan**, **Classes I can take** and **Full schedule**, with **Full schedule** chosen. "My Schedule" is gone.
4. Click **Browse all classes**. (8.4, 10.4)
   - Expect: **All Classes**, in the seed's order, not A to Z: Beginner Knotty Yoga, Beginner Partner Acro, Knotty Yoga, Handstands, Aerial Rope, Intermediate Partner Acro.
5. Click **Your Calendar** in the header, then **Full schedule** above the month. (9.5)
   - Expect: "Loading the schedule…" goes away within about a second each time.
   - Expect: this month. From today on, **Knotty Yoga** at 6:00 PM on every Monday and Wednesday, and at 10:00 AM on every Saturday. Every class has a lock, since you have no membership on a blank database.
6. Click the arrow to the right of the month's name. (9.5)
   - Expect: next month, within about a second, with Knotty Yoga on the same days and times all month.
7. Open your name's menu and click **Profile**. (13.1)
   - Expect **Knotty Yoga Fitness Studio**: your own pages keep the site's title.
8. Open the **Admin** menu. (12.1)
   - Expect **Manage Data**, **Manage Products** and **Blog Posts**.
9. Click **Manage Products**. (11.1)
   - Expect, under **Manage Products**, **Business Overview** with five figures:
     - **Members**: 0, "Same as last month"
     - **Monthly memberships**: \$0.00, "What the memberships in force bill each month"
     - **Revenue**: \$0.00, "This month so far", "Last month: \$0.00"
     - **Next month**: \$0.00, "Memberships due to bill, less cancellations"
     - **Classes**: **—**, "No class has a capacity yet, so there's nothing to fill. Set a class's Default capacity under Class Schedules." (OQ-58)
   - Expect, under them, **Revenue by month** with twelve month names and no bars, then **Often under 40% full** and **Often full**, each reading "Shown once a class has a capacity."
10. Scroll down. (11.2)
    - Expect six headed groups, in this order, each group's tiles in alphabetical order:
      - **Classes & scheduling**: Attendance Templates, Class Schedules, Class Tags, Close Classes, Locations, Room Schedules, Schedule Grid, Scheduling Exceptions, Skills
      - **Staff**: Instructors, Roles, Service Providers, Shift Requests, Time Off Requests, Who's Teaching What
      - **Memberships & sales**: Bundles, Cancellation Policies, Entitlements, Event Sessions, Membership Tiers, Memberships, New Workshop, Price Schedules, Pricing Overview, Products
      - **Discounts & credits**: Comps, Coupons, Refund Effectiveness, Vouchers
      - **Reports**: Enrollment Trends, Membership Revenue, Open-Seat Heatmap, Room Occupancy
      - **Website**: Fonts, Page Content, Site Theme, Studio Settings
11. Click **Cancellation Policies**. (10.13)
    - Expect: the same three policies as the visitor's page, each with **Edit**. Under each, **Used by:** **Class Drop-In**, **Massage** and **Intro Workshop**.
12. Open the **Admin** menu, click **Manage Products**, then **Studio Settings**. (2.8, 8.2)
    - Expect: **Duplicate orders**, and "Ask before charging for the same order again within **10** minutes." with "0 turns this off." under it.
    - Expect: **Late sign-up**: "Keep a class open for sign-up and attendance until **120** minutes after it ends." and "Late arrivals and walk-ins can still be marked until then. 0 closes a class as it ends."
13. In the duplicate-order field, type `1441` and click **Save**. (2.8)
    - Expect: "The duplicate-order window must be a whole number of minutes, from 0 to 1440". Nothing is saved.
14. Type `0` and click **Save**, then reload the page. (2.8)
    - Expect: "Saved. The studio is using these now.", and after the reload the field still reads `0`.
15. Set it back to `10` and click **Save**. (2.8)
16. Open the **Admin** menu, click **Manage Products**, then **Price Schedules**, then **2026 Standard Pricing**. (12.1)
    - Expect **Product Prices**: "To change a price, open the product.", then the columns **PRODUCT**, **TIER**, **OPTION** and **PRICE**. It's a plain list, with no **New Item** and nothing to edit.
    - Nine prices, all **Standard**, by product. Each product's name is a link, in the link colour:
      - **Intro Workshop** \$9.00
      - **Knotty Yoga Gold Couple's Membership** \$300.00
      - **Knotty Yoga Gold Family Membership** \$400.00
      - **Knotty Yoga Gold Membership** \$200.00
      - **Knotty Yoga Silver Couple's Membership** \$240.00
      - **Knotty Yoga Silver Membership** \$160.00
      - **Massage**, in its own order: **60-Minute Massage** \$160.00, **90-Minute Massage** \$220.00, **120-Minute Massage** \$300.00
17. Click **Massage** in the list. (12.1)
    - Expect **Massage**'s own page, marked **Bookable Service**, with its **Pricing** card, where prices are edited.
18. Open the **Admin** menu, click **Manage Products**, then **Site Theme**. (13.1, 9.2)
    - Expect **Knotty Yoga Fitness Studio**, and the **Brand basics** tab, with **Browser tab title** "Knotty Yoga Fitness Studio".
19. On **Brand basics**, change **Browser tab title** to `Knotty Yoga Studio` and click **Save this section**. (13.1, 9.2)
    - Expect "Saved. Your site is using these changes now.", and the tab to read **Knotty Yoga Studio** at once.
20. In Kit's window, go to the home page and reload. (9.2)
    - Expect: the tab is called "Knotty Yoga Studio". A visitor's browser keeps the site's settings for a minute, so if this window last loaded a page less than a minute ago, it's still "Knotty Yoga Fitness Studio"; wait until the minute is up and reload again.
21. In your window, click **Events**. (13.1)
    - Expect **Events | Knotty Yoga Studio**.
22. Open the **Admin** menu, click **Manage Products**, then **Site Theme**. Change **Browser tab title** back to `Knotty Yoga Fitness Studio` and click **Save this section**. (13.1)
    - Expect the tab to read **Knotty Yoga Fitness Studio** again.
23. Click the **Copy** tab. (10.9)
    - Expect: under **About page heading**, a hint ending "Type it exactly as you want it to read.", and under **Hero subline**, "Not shown on the site yet."

**Part D: the newcomer link, and an intro workshop on the calendar (5.1, 5.9, 5.10, 5.14).** You, then Kit (still without a membership).
1. You: open the **Admin** menu, click **Manage Products**, then **Page Content**. Under **Home sections**, click the pencil beside **Get Started banner**. (5.9)
   - Expect: **Link route** `/events?product=intro-workshop`, with the hint "Also shown on My Account, My Membership and My Weekly Plan to people without a membership. Leave either blank for no link.", and **Link label** "Try an intro workshop". No **Body** field: the band writes its own words.
2. Change **Link route** to `/shop` and **Link label** to `See our memberships`. Click **Save**. (5.9)
3. Kit: wait a minute, then reload the page, then open the menu under your name and click **Profile**. (5.9, 9.2)
   - Kit's browser keeps the site's settings for up to a minute, so a reload sooner can still show **Try an intro workshop**.
   - Expect: **Choose a membership** and **See our memberships**. Clicking **See our memberships** opens **Memberships**.
   - **My Weekly Plan** shows the same two buttons, and the home page's band ends "New here? **See our memberships**".
4. You: open **Get Started banner** again, clear **Link label**, and click **Save**. Kit: wait a minute, then reload **Profile**. (5.9, 9.2)
   - Expect: only **Choose a membership**. The home page's band has no "New here?" line.
5. You: put it back. **Link route** `/events?product=intro-workshop`, **Link label** `Try an intro workshop`, **Save**. (5.9)
6. You: open the **Admin** menu, click **Manage Products**, then **Event Sessions**. Click **Create Event Session**. For **Product**, choose **Intro Workshop**. (5.1)
7. Under **Time & Scheduling**, click the clock at the end of **Start Time**. (5.10, 5.14)
   - Expect: a list of times a quarter hour apart, not a box to type in. Choose **6:00 PM**.
   - Expect: **End Time** changes from 11:00 AM to **7:00 PM** by itself, an hour after the start.
8. Click the clock at the end of **End Time**. (5.10)
   - Expect: the list starts at **6:15 PM**, so you can still pick a shorter or longer session. Choose **7:00 PM**.
9. Pick a **Date** in the next week. Leave the rest as it is and click **Create Session**. (5.1)
   - Expect: back on **Event Sessions**, with the new session listed.
10. Kit: reload the home page, and click **Try an intro workshop**. (5.1)
    - Expect: under **Intro Workshop**, a card for **Intro Workshop** on the day you chose, at 6:00 PM. The "No Intro Workshop…" line is gone.
11. Click **See all events**. (5.1, 10.4)
    - Expect: the same card under **Events**.

**Part E: your membership, and a second one (2.2, 2.3, 2.4, 2.6, 3.6, 4.3, 4.6, 4.9, 4.10; OQ-56).** Your window.

*This makes the database's first membership, which Part H's billing run charges as membership 1. Don't skip it or buy another first.*
1. Click **Memberships**. On the Gold card, choose **Couple**, then click **Subscribe**. (2.3, 3.6)
   - Expect: **Subscribe to Knotty Yoga Gold Couple's Membership**, with **Start today** chosen under **When to Start**, and two choices:
     - **Start today**: "*X* today for the rest of December, then \$300.00 on the 1st of each month." *X* is \$300.00 times the days left in the month, today included, over the days in the month: on December 10, "\$212.90 today for the rest of December". On December 1 it's "\$300.00 today for December, then …".
     - **Start on January 1**: "Nothing today. \$300.00 on January 1, then on the 1st of each month."
2. Leave **Start today** chosen. Under **Payment Method** there's no **Card** list yet: a new card's fields are already open, with **Card nickname (optional)** and **Save Card**. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Type `Good` in **Card nickname (optional)** and click **Save Card**. Click **Subscribe & pay**. (2.3, 2.6, 4.6)
   - Expect: while it works, the button shows its spinner and **Processing...** on one line (T23).
   - Expect: **Membership Created!**, "Your first payment of *X* has been processed.", and under it **Assign Your Seats** with "1/2 seats assigned".
   - The one seat reads **You**, with no email beside it. There's no **Assign to myself** button.
   - "Invite someone by email", an **Email address** field and an **Invite** button, then **See everyone you share with**.
   - If mail is set up locally: exactly one email, **Welcome to Knotty Yoga Gold Couple's Membership!**, saying "You've been charged *X* for December *D*–31. Your next charge is \$300.00 on January 1." There's no separate payment receipt (2.4).
3. Press the browser's **Back**, then **Forward**. (2.6)
   - Expect: **Membership Created!** again, not a fresh form.
4. Type `kit` in **Email address** and click **Invite**. (4.3)
   - Expect, in amber: "Enter an email address, like name@example.com." The field keeps `kit`. Clear it.
5. Click **View My Membership**. (3.3, 3.6)
   - Expect: **Knotty Yoga Gold Couple's Membership**, **Active**, **Gold member**.
     - **This period**: from today to Dec 31, 2026
     - **Next charge**: Jan 1, 2027 · \$300.00
     - **Card on file**: VISA ••••1111
     - **Seats (1 of 2)**: your name
6. Click **Memberships**. On the Silver card, click **Buy another membership**, the small link under **Switch to this**. (2.2, 2.6)
   - Expect, above **Payment Method**: "You already have a **Gold Couple's** membership. Subscribing adds another membership, billed separately.", with **I want an additional membership** and **Change my membership instead**.
   - **Subscribe & pay** is greyed out.
7. Tick **I want an additional membership**. Leave **Start today**, choose **Good (VISA ...1111)** in **Card**, and click **Subscribe & pay**. (2.2, 4.6)
   - Expect: **Membership Created!** and "0/1 seats assigned". You aren't on it: you already have a seat on Gold Couple's.
   - Under it, "**Who is this membership for?**", then a **Me** button, then "Invite someone by email" with **Email address** and **Invite**, then **See everyone you share with**.
8. Type your own address with `+shar1` added before the "@", as if you'd mistyped it, in **Email address**, and stop typing for a moment. (4.9, 4.10)
   - Expect, under the field: "No one has an account with that address yet. Invite emails them a link to join." No name button.
9. Click **Invite**. (4.9, 4.10)
   - Expect, in green: "We've saved *that address* a seat on your Knotty Yoga Silver Membership and emailed them. It's theirs once they create an account and accept."
   - The count reads "0/1 seats assigned · 1 saved". A row shows only the address, with a blue **Invited** and a **✕** (pointing at it reads **Free this seat**).
   - "**Who is this membership for?**", **Me** and the email field are gone: the one seat is saved.
10. Open your name's menu, click **Profile**, then **Sharing**. (4.6, 4.10; OQ-56)
    - Expect the page titled **Sharing**. Under **People you share with**, a row with only the address, "A seat saved on your Knotty Yoga Silver Membership", a blue **Invited**, and **Remove**.
    - Then **Add a person**, with **Email address** and **Invite**.
11. Beside the address, click **Remove**. (4.10; OQ-56)
    - Expect a box, **Cancel the invitation?**: "Cancel the invitation to *that address*? The seat saved for them is free again.", with **Remove** and **Cancel**.
12. Click **Remove** in the box. (4.10)
    - Expect: the row is gone.
13. Open your name's menu and click **My Membership**. On **Knotty Yoga Silver Membership**, click **Details**. (4.9)
    - Expect: "0/1 seats assigned", no "saved", and "**Who is this membership for?**", **Me** and "Invite someone by email" with the email field back.

**Part F: Kit's own membership: a declined card, a declined upgrade, an upgrade (2.1, 2.2, 2.6, 2.7, 3.1, 3.3, 3.7, 5.4).** The private window, as Kit.
1. Open the menu under your name and click **My Membership**. On the Silver card, leave **Just me** chosen and click **Subscribe**. (2.3)
   - Expect **Subscribe to Knotty Yoga Silver Membership**, with **Start today**: "*X* today for the rest of December, then \$160.00 on the 1st of each month." *X* is \$160.00 times the days left in the month, today included, over the days in the month. On December 5 it's \$139.35.
2. Under **Payment Method** there's no **Card** list yet: a new card's fields are already open, with **Card nickname (optional)** and **Save Card**. Enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP. Type `Good` in **Card nickname (optional)** and click **Save Card**. Click **Subscribe & pay** *X*. (2.3, 3.3)
   - Expect: **Membership Created!**, "Your first payment of *X* has been processed.", with **View My Membership**.
3. Click **View My Membership**. (3.3, 3.6)
   - Expect one card, **Knotty Yoga Silver Membership**, with a green **Active** badge and a **Silver member** badge. It says **Silver member**, not `silver_member` (T24).
   - **This period**: from today to the month's last day (in December, "– Dec 31, 2026")
   - **Next charge**: the 1st of next month · \$160.00
   - **Card on file**: VISA ••••1111
   - **Seats (1 of 1)**: Kit Williams
   - Buttons **Change membership** and **Details**.
4. Click **Details**, the grey button beside the red **Change membership**. (3.3)
   - Expect: the membership's page, with **Silver member** in words, and a back link that reads "← Back to My Membership". Click it.
5. Open the menu under your name, click **Profile**, then **User Information**. (3.3, 3.7)
   - Expect: **Memberships:** **Silver member** (T24).
6. Click **Memberships**. (2.7)
   - Expect, above the cards: "You're a **Silver** member", with **Change membership**.
   - The Silver card reads **Your membership**, with **Manage**. The Gold card reads **Switch to this**.
   - Every card has a smaller **Buy another membership**.
7. **Give Kit a card that declines.** Run **knottyyoga_test_helper.exe**. Press **:** for **Command mode**, type `add_declining_card --email=` followed by Kit's address, and press Enter. (3.7)
   - Expect: "Added VISA ending 0002 (Decline) for Kit Williams. Square's sandbox declines every charge to it."
   - Type `quit` and press Enter.
8. Kit: on the Gold card, leave **Just me** chosen and click **Buy another membership**. (2.2)
   - Expect, above **Payment Method**: "You already have a **Silver** membership. Subscribing adds another membership, billed separately."
   - **Subscribe & pay** is greyed out.
9. Tick **I want an additional membership**. Leave **Start today**, choose **Decline (VISA ...0002)** in **Card**, and click **Subscribe & pay**. (2.1, 2.6)
   - Expect: while it works, the button shows its spinner and **Processing...** on one line (T23).
   - Then a red message that the card was declined, with the form still there.
10. Click **Subscribe & pay** twice more, as the testers did. (2.1)
    - Expect: the same message each time.
11. Click **Change my membership instead**. (2.1, 2.6)
    - Expect: **My Membership**, with only **Knotty Yoga Silver Membership**, **Active**. No second membership and no **Past memberships**: a declined first charge leaves nothing behind.
12. Click **Details**, then **Change Payment Method**. In **Payment method**, choose **VISA ••••0002 (Decline)** and click **Save**. Click **Back to My Membership**. (3.1)
    - Expect: **Card on file** reads VISA ••••0002.
13. Click **Change membership**. (3.1, 3.3)
    - Expect: a **Change membership** panel inside the card, with the four other tiers, each with its monthly price. Silver itself isn't offered. Each says what today costs: the price difference times the same fraction of the month as in step 1. On December 5:
      - **Knotty Yoga Silver Couple's Membership**: "**Upgrade** — \$69.68 today, then \$240.00 a month"
      - **Knotty Yoga Gold Membership**: "**Upgrade** — \$34.84 today, then \$200.00 a month"
      - **Knotty Yoga Gold Couple's Membership**: "**Upgrade** — \$121.94 today, then \$300.00 a month"
      - **Knotty Yoga Gold Family Membership**: "**Upgrade** — \$209.03 today, then \$400.00 a month"
    - Each has **Choose**, and the panel ends with **Never mind**.
14. On Gold, click **Choose**. Call its amount *U*. (3.1, 3.3)
    - Expect: **Upgrade to Knotty Yoga Gold Membership**, and "We'll charge *U* to VISA ••••0002 today for the *N* days left in this month, and you move to Knotty Yoga Gold Membership now. From" the 1st of next month "it's \$200.00 a month." *N* counts today.
    - Buttons **Confirm** and **Back**. Nothing has been charged yet.
15. Click **Confirm**. (3.1)
    - Expect: **Confirming...** with a spinner, then a red message under the text that starts "Upgrade charge failed:", gives Square's reason, and ends "Nothing has changed." The sandbox's reason for this card is "Authorization error: 'GENERIC_DECLINE'".
    - The confirm stays open.
16. Reload the page. (3.1)
    - Expect: still **Knotty Yoga Silver Membership**, **Active**, **Silver member**, with Kit's seat and the same period and next charge. No **Past memberships**.
17. Put the good card back: **Details** ▸ **Change Payment Method**, choose **VISA ••••1111 (Good)**, click **Save**, and click **Back to My Membership**. (3.1)
18. Click **Memberships**. On the Gold card, choose **Couple**, then click **Switch to this**. (3.3)
    - Expect: **My Membership**, with the panel already open at **Upgrade to Knotty Yoga Gold Couple's Membership**: "We'll charge" the Gold Couple's amount from step 13 "to VISA ••••1111 today for the *N* days left in this month, and you move to Knotty Yoga Gold Couple's Membership now. From" the 1st of next month "it's \$300.00 a month."
19. Click **Back**. (3.3)
    - Expect: the four tiers again. Click **Never mind**: the panel closes and **Change membership** comes back.
20. Click **Change membership**, then **Choose** on Gold Couple's, then **Confirm**. (3.1, 3.3)
    - Expect, in green at the top: "You're now on Knotty Yoga Gold Couple's Membership. We charged" that amount.
    - The card now reads **Knotty Yoga Gold Couple's Membership**, **Active**, **Gold member**.
      - **This period**: the same as before
      - **Next charge**: the 1st of next month · \$300.00
      - **Seats (1 of 2)**: Kit Williams. The seat moved over.
    - Under **Past memberships**: **Knotty Yoga Silver Membership**, "*today* – ended *today*", "Upgraded to Knotty Yoga Gold Couple's Membership".
    - If mail is set up locally: exactly one email to Kit, headed **Membership Updated**, with **Prorated Charge** and **Next Billing Date**. There's no separate receipt.
21. Open the menu under your name and click **Profile**. (5.4)
    - Expect, under **Welcome, Kit**: **Knotty Yoga Gold Couple's Membership**, a green **Active**, and its dates, from today to the month's last day (in December, ending "Dec 31, 2026"). Then **Manage membership**.
    - Click **Manage membership**. Expect: **My Membership**.

**Part G: Kit shares a seat, switches to fewer seats, then keeps it (3.1, 3.3, 3.7, 4.3, 4.6, 4.9; OQ-48).** Kit, and Mason2 in your window.
1. Kit: on **Knotty Yoga Gold Couple's Membership**, click **Details**. In **Seat Assignments**, type Mason2's address in **Email address**, and click the **Mason2 Bendixen** button that appears. (4.9, 4.10)
   - Expect: "We've saved Mason2 Bendixen a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they accept."
2. Your window: open your name's menu, click **Sign Out**, and confirm with **Log Out**. Sign in as Mason2, password `mason`. (4.6)
   - Expect, at the top of the home page: "**Kit Williams** is sharing their **Knotty Yoga Gold Couple's Membership** with you. Accept to start using it.", with **Accept** and **Decline**.
3. Click **Accept**. (4.3, 4.6)
   - Expect, in green: "You're on Kit's Knotty Yoga Gold Couple's Membership now.", with **See My Membership**.
4. Click **See My Membership**. (3.3, 3.7)
   - Expect: no membership card and no tier cards. Under **Shared with you**: **Knotty Yoga Gold Couple's Membership** with a **Gold member** badge, and "Shared by Kit Williams".
5. Open your name's menu, click **Profile**, then **User Information**. (3.7)
   - Expect: **Memberships:** **Gold member**.
6. Kit: click **Back to My Membership**. (3.3)
   - Expect: **Seats (2 of 2)**: Kit Williams and Mason2 Bendixen, in either order.
7. Kit: click **Change membership**. (3.1, 3.3)
   - Expect:
     - **Knotty Yoga Silver Membership**: "**Switch** on" the 1st of next month ", then \$160.00 a month"
     - **Knotty Yoga Silver Couple's Membership**: "**Switch** on" the 1st ", then \$240.00 a month"
     - **Knotty Yoga Gold Membership**: "**Switch** on" the 1st ", then \$200.00 a month"
     - **Knotty Yoga Gold Family Membership**: "**Upgrade** —" the difference for the days left "today, then \$400.00 a month"
8. On Gold, click **Choose**. (3.1, 3.3; OQ-3)
   - Expect: **Switch to Knotty Yoga Gold Membership**, and "You keep Knotty Yoga Gold Couple's Membership until" the month's last day ". Knotty Yoga Gold Membership starts" the 1st of next month "at \$200.00 a month. Nothing is charged today."
   - A box: "Knotty Yoga Gold Membership has 1 seat. Choose who comes off on" the 1st ":", with a check box for **Kit Williams** and one for **Mason2 Bendixen**.
   - **Confirm** is greyed out.
9. Tick **Mason2 Bendixen**. (3.3)
   - Expect: **Confirm** turns on, and Kit's box greys out.
10. Untick it. (3.3)
    - Expect: **Confirm** greys out again. Tick **Mason2 Bendixen** again.
11. Click **Confirm**. (3.1, 3.3, 11.9)
    - Expect, in green: "You're switching to Knotty Yoga Gold Membership on" the 1st ". Mason2 Bendixen keeps a seat until then."
    - The card still reads **Knotty Yoga Gold Couple's Membership** and **Active**. Under the title, one sentence: "Changing to Knotty Yoga Gold Membership from" the 1st, everything after "Changing to" in bold, and the full stop, not bold, right after the date.
    - **Next charge**: the 1st · \$200.00 (Knotty Yoga Gold Membership)
    - **Seats (2 of 2)**: Kit Williams and Mason2 Bendixen, in either order, with Mason2 Bendixen marked **until** the month's last day.
    - **Past memberships** still lists only Silver.
12. Mason2: reload **My Membership**. (3.1)
    - Expect: **Shared with you** still lists Gold Couple's. The seat lasts until the 1st.
13. Kit: click **Details**. In **Seat Assignments** (2/2 seats assigned), click the **✕** beside Mason2 Bendixen (pointing at it reads **Remove**). (4.3, 4.6; OQ-48)
    - Expect: "1/2 seats assigned", and in place of the buttons and the email field: "You're switching to Knotty Yoga Gold Membership on" the 1st of next month, written out ", which has 1 seat, so no one new can join before then." (In December: "on January 1, 2027, which has 1 seat, …".)
14. Click **Back to My Membership**, then **Change membership**. (3.1)
    - Expect: **Knotty Yoga Gold Couple's Membership**, "**Keep** Knotty Yoga Gold Couple's Membership — calls off the switch to Knotty Yoga Gold Membership". Gold isn't offered, since it's the switch already waiting. Silver, Silver Couple's and Gold Family are offered as in step 7.
15. On **Knotty Yoga Silver Couple's Membership**, click **Choose**. (3.1)
    - Expect: the confirm ends "This replaces your switch to Knotty Yoga Gold Membership." Silver Couple's has 2 seats, so no one is asked to come off. Click **Back**.
16. On Gold Couple's (**Keep**), click **Choose**. (3.1)
    - Expect: **Keep Knotty Yoga Gold Couple's Membership**, and "You stay on Knotty Yoga Gold Couple's Membership, and the switch to Knotty Yoga Gold Membership is called off."
17. Click **Confirm**. (3.1)
    - Expect, in green: "You're staying on Knotty Yoga Gold Couple's Membership. The switch to Knotty Yoga Gold Membership is off."
    - No "Changing to" line. **Next charge**: the 1st · \$300.00.
    - **Past memberships** still lists only Silver. The called-off Gold never ran, so it isn't there.
18. Click **Details** again. (4.3, 4.6)
    - Expect: the sentence is gone. "1/2 seats assigned", a **Mason2 Bendixen** button under **People you share with**, and "Or invite someone new" with the email field are back.
19. Your window: sign Mason2 out (**Sign Out**, then **Log Out**) and sign in as yourself, password `pass`.

**Part H: you share with Kit by invitation, and the billing run (2.2, 3.5, 4.3, 4.6, 4.8, 4.10; OQ-55, OQ-57; P14).** Your window, then Kit, then the test helper.
1. You: open your name's menu and click **My Membership**. On **Knotty Yoga Gold Couple's Membership**, click **Details**. (4.6)
   - Expect, in **Seat Assignments**: "1/2 seats assigned", **You**, and "Invite someone by email" with the **Email address** field.
2. Type Kit's address with some capitals in it (for example a capital at the start of each part). Don't press anything; stop typing for a moment. (4.8, 4.10; OQ-57)
   - Expect, under the field: a **Kit Williams** button, and "Choose them to save them a seat. It's theirs once they accept."
   - Type one more letter: the button goes, and the line under the field reads "No one has an account with that address yet. Invite emails them a link to join." Delete it: the button comes back.
3. Click **Kit Williams**. (4.9, 4.10)
   - Expect, in green: "We've saved Kit Williams a seat on your Knotty Yoga Gold Couple's Membership and emailed them. It's theirs once they accept." The field empties.
   - "1/2 seats assigned · 1 saved". Under **You**, a row for Kit Williams, with Kit's address in lower case, an amber **Waiting for them** and a **✕** (pointing at it reads **Free this seat**).
   - The email field is gone: one seat is yours and the other is saved for Kit.
4. Click **See everyone you share with**. (4.6, 4.10)
   - Expect the page titled **Sharing**. Under **People you share with**: Kit Williams, "A seat saved on your Knotty Yoga Gold Couple's Membership", an amber **Waiting for them**, and **Remove**.
5. Kit: open the menu under your name, click **Sign Out**, and confirm with **Log Out**. Sign in again, typing Kit's address with capitals, password `kit`. (4.8, 4.6; OQ-57)
   - Expect, at the top of the home page: "**Mason Bendixen** is sharing their **Knotty Yoga Gold Couple's Membership** with you. Accept to start using it.", with **Accept** and **Decline**.
6. Open the menu under your name and click **Profile**. (4.6)
   - Expect: the same request under **Welcome, Kit**.
7. Click **Accept**. (4.3, 4.6, 5.4)
   - Expect, in green: "You're on Mason's Knotty Yoga Gold Couple's Membership now.", with **See My Membership**. The request is gone.
   - Under **Welcome, Kit**, below Kit's own membership, without a reload: **Knotty Yoga Gold Couple's Membership**, a green **Active**, and "Shared by Mason Bendixen", with no dates.
8. Click **See My Membership**. (3.3, 4.6)
   - Expect: Kit's own card, then under **Shared with you**, **Knotty Yoga Gold Couple's Membership** and "Shared by Mason Bendixen".
9. Open the menu under your name, click **Profile**, then **Sharing**. (4.6)
   - Expect: no **Waiting for you**. Under **Shared with you**: **Knotty Yoga Gold Couple's Membership**, "From Mason Bendixen", and "Through" this month's last day (in December, "Through Dec 31, 2026").
   - Under **People who share with you**: Mason Bendixen, with **Remove**.
10. You: reload **Details**. (4.6)
    - Expect, in **Seat Assignments**: "2/2 seats assigned", **You** and Kit Williams, in either order. No invite field, since both seats are taken. **See everyone you share with** is still there.
11. Run **knottyyoga_test_helper.exe**. Its launch settings pass nothing, so it opens on **Knotty Yoga Test Helper**'s menu. Press **:** for **Command mode**. (3.5, 3.9)
12. Type `advance_subscription_billing --subscription_id=1` and press Enter. Do this **once**: each pass of this step and the next charges for one more month. (3.9)
    - Expect: "Subscription 1 next_billing set to 1 hour ago. Its next charge is for January 1, 2027 to January 31, 2027."
    - Then: "Run 'run_billing' to charge it. Each advance_subscription_billing and run_billing charges one more month."
13. Type `run_billing` and press Enter. (3.5, 3.9)
    - Expect: **Billing complete.**, **Total due: 1**, **Charged: 1**, and "Sub 1: charged \$300.00 for January 1, 2027 to January 31, 2027". Square's sandbox has charged VISA ••••1111.
14. Type `quit` and press Enter. (3.9)
15. You: open your name's menu and click **My Membership**. (2.2, 3.5; P14)
    - Expect: **Knotty Yoga Gold Couple's Membership**, **Active**, **Gold member**.
      - **This period**: Jan 1, 2027 – Jan 31, 2027
      - **Next charge**: Feb 1, 2027 · \$300.00
      - **Seats (2 of 2)**: your name and Kit Williams, in either order. Kit's seat carried over to January.
    - If mail is set up locally: **exactly one** new email, "Knotty Yoga — Knotty Yoga Gold Couple's Membership Payment Confirmation", with **Billing Period:** January 1, 2027 – January 31, 2027 and **Next Billing Date:** February 1, 2027.
16. Kit: reload **Sharing**. (2.2; P14)
    - Expect: **Shared with you** still lists **Knotty Yoga Gold Couple's Membership**, "From Mason Bendixen", now "Through Jan 31, 2027".
17. You: open your name's menu, click **Profile**, then **Sharing**. Beside Kit Williams, click **Remove**. (4.10; OQ-55)
    - Expect a box, **Stop sharing?**: "Stop sharing with Kit Williams? They keep any seat they hold now. You can ask again later.", with **Remove** and **Cancel**.
18. Click **Cancel**. (4.10)
    - Expect: Kit Williams is still listed.
19. Click **Remove** again, then **Remove** in the box. (4.10)
    - Expect: Kit Williams is gone.

**Part I: Services: a provider, two massages, a cart, and cancelling one (2.5, 2.6, 2.9, 10.6, 10.8, 10.13, 10.16, 10.17).** The private window, as Kit.

*Pick every massage time at least two days from today, so a cancel is inside the 24-hour full refund.*
1. Click **Services**, then **Caleb Ault** on the **Massage** card, then **Book with Caleb**. (10.6, 10.17)
   - Expect: the **Massage** booking page: the week of days, and no **Provider** box, since Massage has only one provider.
2. Click an open day (red border) at least two days from today. If this week has none, use the arrow to the right of the week first. (10.17)
   - Expect: the day as a heading, and a **Caleb Ault** card with hours.
3. Click the first hour, then **60-Minute Massage**. (10.13)
   - Expect: **Booking Summary**, with **Total** **\$160.00**, and under it "Full refund up to 24 hours before. No refund after that." and a **Cancellation policy** link, its two words on one line.
4. Under **Payment Details**, **Card on File** is already chosen, showing **Good**, "VISA •••• 1111": Kit's default card, so there's nothing to pick. Click **Book and Pay \$160.00**. (2.5)
   - Expect: **Booking Confirmed!**
5. Click **Services**. Under **Massage**, click **Book Now**. (10.17)
   - Expect: the same **Massage** booking page as step 1: the week of days, and no **Provider** box.
6. Pick another time with **60-Minute Massage \$160.00**, such as the next one after step 3's. **Card on File** shows **Good** again: click **Book and Pay \$160.00**. (2.5; OQ-39)
   - Expect: no dialog, straight to **Booking Confirmed!**
7. Open the menu under your name and click **My Bookings**. (2.5, 10.8)
   - Expect: both massages under **Upcoming Bookings**, each **Confirmed**, each with **Cancel Booking**, and under them **Browse events →** and **Browse services →**.
8. On one of them, click **Cancel Booking**. (10.13)
   - Expect: "Cancel now and you get **\$160.00** back (full refund until 24 hours before). **Cancellation policy**", then **Yes, Cancel** and **No, Keep It**.
9. Click **No, Keep It**. (10.13)
   - Expect: the warning goes away, and the booking is still there.
10. Click **Browse services →**. (10.8)
    - Expect: **Services**, not Memberships.
11. Click **Book Now** under **Massage**. Pick a time and click **60-Minute Massage \$160.00**. Under **Booking Summary**, click **Add to Cart**. (2.9)
    - Expect: **Shopping Cart**, with the 60-minute massage.
12. Click **Services**, then **Book Now** under **Massage** again. Pick another time, click **120-Minute Massage \$300.00**, and click **Add to Cart**. (2.9)
    - Expect: both massages in **Shopping Cart**.
13. Under **Payment Details**, choose **Credit Card**, enter `4111 1111 1111 1111`, any future expiry date, any CVV and any ZIP, and click **Pay \$460.00**. (2.5, 2.6)
    - Expect: no dialog, since this order isn't the same as the earlier ones.
    - Expect: **Payment Complete!** with both lines, and **Purchase Details**.
14. Press the browser's **Back**, then **Forward**. (2.6)
    - Expect: **Payment Complete!** again, with no **Pay** button.
15. Open the menu under your name and click **My Bookings**. Under **Upcoming Bookings**, find step 11's 60-minute massage and click **Cancel Booking**. (2.9, 10.13)
    - Expect: "Cancel now and you get **\$160.00** back (full refund until 24 hours before)": only this massage's share of the cart.
16. Tick **Refund as store credit instead of card refund**, and click **Yes, Cancel**. (2.9)
    - Expect: "Booking cancelled. **\$160.00** was added to your store credit."
    - The 120-minute massage still reads **Confirmed**.
17. Open the menu under your name, click **Profile**, then **Vouchers & Credits**. (2.9)
    - Expect: one active credit of **\$160.00**.
18. Open the menu under your name and click **My Purchases**. (2.9)
    - Expect: the page headed **Purchase History**, where the cart's order reads **Partially Refunded**.
    - Opened: **Total** \$460.00 and **Paid** \$300.00.
19. Back on **My Bookings**, cancel the 120-minute massage, this time without ticking the box. (2.9)
    - Expect: "Booking cancelled. **\$300.00** will be refunded to your card."
    - **My Purchases**: the order reads **Refunded**.
    - **Vouchers & Credits**: still only the \$160.00.

**Part J: listings shared between sizes (7.1, 7.3, 7.5).** You, with Kit's window for the shop.
1. You: open the **Admin** menu, click **Manage Products**, then **Products**. (7.5)
   - Expect: **Listing** reads "Knotty Yoga Gold Membership (3)" on the three Gold sizes, "Knotty Yoga Silver Membership (2)" on the two Silver ones, and a dash on the rest.
2. Click the **Listing** heading. (7.5)
   - Expect: Gold's three rows first, then Silver's two, then the rest.
   - Click it again. Expect: Silver's two, then Gold's three, then the rest.
   - Click it a third time. Expect: the usual order back.
3. Click **Knotty Yoga Gold Couple's Membership**. (7.5)
   - Expect, in the **Listing** card: "Shared with Knotty Yoga Gold Family Membership, Knotty Yoga Gold Membership. A change shows on all of them." Each name is a link.
   - **Title** "Knotty Yoga Gold Membership", Gold's **Description**, **Option Label** "Couple", and under **Picture** the plain laurel.
   - The **Image** card below still shows this product's own two-person laurel, with "Beside this choice on the shared card. Square, with a transparent background."
4. Click **Knotty Yoga Gold Family Membership** in the "Shared with" line. (7.5)
   - Expect: that product's page, with **Option Label** "Family (3)". Go back.
5. Change **Title** to `Gold` and **Option Label** to `Two of us`. At the end of **Description**, add ` For two who train together.` Click **Save Listing**. (7.5)
   - Expect: "Saved" beside **Save Listing**.
6. Kit: click **Memberships**. (7.3)
   - Expect: Gold's card is headed **Gold**, its text ends "For two who train together.", and its sizes read **Just me**, **Two of us** and **Family (3)**. Under the cards, the second column is headed **Gold**.
7. You: click **Give this product its own listing**. (7.1, 7.5)
   - Expect: no question first, since nothing is lost. At the bottom of the window, "This product has its own listing now, a copy of the shared one."
   - The **Listing** card has no "Shared with" line and no **Option Label**. **Title** "Gold", the **Description** and the laurel **Picture** are the copy's.
8. Kit: reload **Memberships**. (7.3)
   - Expect: three cards. Silver; **Gold** with **Just me** and **Family (3)**; and a second **Gold**, with the same text and picture and a single price, \$300.00/mo. That's the copy.
9. You: click **Use another product's listing…**, choose **Knotty Yoga Gold Membership**, click **Use Its Listing**, then **Use Listing**. (7.1, 7.5)
   - Expect: "Shared with Knotty Yoga Gold Family Membership, Knotty Yoga Gold Membership." again, and **Option Label** still "Two of us". The copy is gone: nothing else used it.
10. You: put it back. **Title** `Knotty Yoga Gold Membership`, **Option Label** `Couple`, take the added sentence out of **Description**, and click **Save Listing**. Kit: reload **Memberships**. (7.3)
    - Expect: the two cards from Part A.

**Part K: Kit plans the week (8.1, 8.3, 8.6).** The private window, as Kit.

*The Expects give the dates from a Friday run. The steps say "the next Monday", "the next Sunday" and so on. Early in the week, some of those fall in this week, not next, so look one week earlier.*
1. Click **Classes**. (8.3, 8.6)
   - Expect: **Classes I can take** chosen now. Each class has a check box right after its name: an empty box, "Not planned", "Tap to plan".
2. Click **On my plan**. (8.3)
   - Expect: "Nothing on your plan this week." with **Show full schedule**.
3. Click **Plan your weekly schedule**. (8.1)
   - Expect: **My Weekly Plan**, the paragraph at the top ending with the link **Add your plan to your calendar**. The grid has every class Kit can take, none ticked: Sunday's Beginner Knotty Yoga 10:00 AM and Beginner Partner Acro 11:00 AM; Monday's Beginner Knotty Yoga 5:00 PM and Knotty Yoga 6:00 PM; Tuesday's Beginner Knotty Yoga 6:00 PM; Wednesday's Beginner Knotty Yoga 5:00 PM and Knotty Yoga 6:00 PM; Thursday's Beginner Knotty Yoga 5:00 PM and Beginner Partner Acro 6:00 PM; Saturday's Knotty Yoga 10:00 AM. Each shows its length after the time, as in "10:00 AM · 60 min": Saturday's Knotty Yoga is 120 min, the rest 60 min.
4. Quickly, one after another: tick Monday's **Knotty Yoga**, Wednesday's **Knotty Yoga** and Thursday's **Beginner Knotty Yoga**. (8.1)
   - Expect: each ticks the moment you tap it. No spinner, and the grid doesn't reload. Reload the page: all three are still ticked.
5. Click **Add your plan to your calendar**. (8.1)
   - Expect: **Notification Preferences**, scrolled to **Subscribe to your calendar**, with **Generate link**. Go back.
6. Click the **Upcoming** tab. (8.1, 8.6)
   - Expect: the coming classes by day. The next Monday's and Wednesday's **Knotty Yoga** and Thursday's **Beginner Knotty Yoga** read **Going**, "On your weekly plan", with a ticked box. The rest read **Not planned**, "Tap to plan".
7. Click the site's logo for the home page, and find **Upcoming classes**. On the next Monday's **Knotty Yoga** (Going), click its box. (8.6, 8.10)
   - **Upcoming classes** covers today and the next three days. On a Friday, that's five classes: Saturday's Knotty Yoga, Sunday's two, and Monday's two. It shows five at a time, so there's no **Next**, and Monday's **Knotty Yoga** is last. "The next Monday" is the first one after today, so from Monday to Thursday it isn't in it yet. Use **Classes** then (click **Next week** if that Monday is in next week), and do this step and the next from there.
   - Expect: **Can't make Knotty Yoga?** "Let the instructor know you won't be at **Knotty Yoga** (Mon, *that Monday's date*, 6:00 PM). They'll see your note before class.", for example "(Mon, Dec 14, 6:00 PM)". **Note for the instructor (optional)**, **Keep my spot**, and **I can't make it** in the studio's red.
8. Type `Dentist` and click **I can't make it**. (8.6)
   - Expect: **Knotty Yoga** struck through, the box crossed and orange, "Can't make it", and "Note: Dentist" under the class.
9. Go back to the home page's **Upcoming classes**. On the next Sunday's **Beginner Partner Acro**, click "Not planned". (8.6)
   - From Sunday to Wednesday the next Sunday isn't in **Upcoming classes** yet. Open the menu under your name, click **Profile**, then **My Weekly Plan**, click the **Upcoming** tab, and find it there (click **Next ›** under the list if it isn't on the first page).
   - Expect: **Going**, "Planned": a one-off, not on the weekly plan.
10. Click **Classes**. (8.3, 8.6)
    - Expect: **On my plan** chosen, as you left it in step 2. The page remembers your last choice.
    - Click **Next week**. Expect: Sunday's **Beginner Partner Acro**, "Going", "Planned"; Monday's **Knotty Yoga** struck through, "Can't make it", "Note: Dentist"; Wednesday's **Knotty Yoga** and Thursday's **Beginner Knotty Yoga**, "Going", "On your weekly plan". The other days read "No classes". (On a Sunday the next Monday is tomorrow, so it's in this week, before you click **Next week**; next week's Monday then reads "Going", "On your weekly plan".)
    - The box sits right after each name, the name centred beside it.
11. Click **Classes I can take**. (8.3)
    - Expect: every class Kit can take, with the same boxes on the planned ones and "Not planned" on the rest.
12. Click **Your Calendar**. (8.3)
    - Expect: while "Loading the schedule…" shows, none of the three choices is ticked. Then **Classes I can take**, with **My weekly plan** and **Facility** beside it.
13. Click **On my plan**. (8.3, 8.6)
    - Expect: only the planned classes, and Kit's two **Massage** bookings from Part I. Each class chip has a small ticked box, except the next Monday's **Knotty Yoga**, whose box is crossed. The massages are green, with a round tick and no box.
14. Click that Monday's date number. (8.6)
    - Expect: **Day View** for that Monday, with **Knotty Yoga**: "Can't make it" and "Note: Dentist".
15. Click its box. (8.6)
    - Expect, at once: **Going**, "On your weekly plan".
16. Click it again. (8.6)
    - Expect: the same **Can't make Knotty Yoga?** box as on the home page. Type `Dentist` and click **I can't make it**.
    - Expect: "Can't make it" and "Note: Dentist" again.

**Part L: staff: classes, pictures and the late window (1.2, 1.3, 8.2, 8.4, 9.8).** Your window, with Kit's for what members see.

*Do steps 12–19 between 3:00 AM and 10:00 PM, so both classes fall on today.*
1. Open the **Admin** menu, click **Manage Products**, then **Class Schedules**. (1.2)
2. Click **Add class**. In the **Add class** dialog, enter Name `Phase 1 test class` and Default capacity `10`, choose Kind **Recurring**, and click **Save**. (1.2)
   - Expect: `Phase 1 test class` is selected in **Class**, with no red banner. The details card under it shows `Phase 1 test class` as its heading, beside the photo.
3. Click **Edit class**. Change Name to `Phase 1 test class edited`, and click **Save**. (1.2)
   - Expect: **Class** and the details card's heading both show the new name.
4. In the **Requirements** card, type `Members` in **New group label** and click **Add group**. (1.2)
   - Expect: a `Members` group appears.
5. In that group's **Add a permission**, type `platinum` and pick **platinum_fitness — Knotty Yoga Platinum Fitness Membership.** (1.2)
   - Expect: a `platinum_fitness` chip.
6. Click the chip's **✕**, then the group's **Delete group** icon. (1.2, 1.3)
   - Expect: the chip is gone, then the card says **Open to everyone — no requirements.**
7. Click **Delete class**. (1.3)
   - Expect: `Deleted class "Phase 1 test class edited".`, and the class is gone from **Class**.
8. Under **Class**, choose **Knotty Yoga**, then click **Edit class**. (8.4, 9.8)
   - Expect: **Edit class**, with the side-planks picture under **Photo**, and **Sort order** 30. Scroll down in the box: **Prepares you for** lists Beginner Partner Acro, Handstands, Aerial Rope, with "Shown as "Leads to" on this class's page, and as "Build up to it in" on theirs."
9. Under the picture, click **choose file**. Pick `Handstand.jpg` from `server\knottyyoga_server\src\database_helper\img`. (9.8)
   - Expect: "Processing...", then a picture of people in handstands, each with a partner holding their hips.
10. Click **Save**. (9.8)
    - Expect: the handstands picture on the class's card at once.
11. Kit: click **Classes**, then **Browse all classes**, then **Knotty Yoga**. (9.8)
    - Expect: the handstands picture. If this window loaded the page less than a minute ago, it still shows the side planks; wait until the minute is up and reload again.
12. You: under **Class** (still **Knotty Yoga**), under **Class Instances**, click **Perpetual** to open it, then click **Default schedule** under it. (8.2)
13. Click **Add class schedule slot**. (8.2)
    - **Day**: today. **Start time**: the quarter hour 15 to 30 minutes ago. **Duration (min)** `60`. **Facility** **Knotty Yoga Studio**. **Room** **Main Gym**. Click **Save**.
14. Click **Add class schedule slot** again, for a class that's already over. The form starts with **Day** on "Mon" each time it opens, so set every field again. (8.2, 8.10)
    - **Day**: today. **Start time**: an hour and three quarters before the first. **Duration (min)** `60`. **Facility** **Knotty Yoga Studio**. **Room** **Main Gym**. Click **Save**.
    - Expect: both under **Class Schedule Slots**, both on today, for example "Fri · 2:45 AM" and "Fri · 4:30 AM". If one says "Mon", click its pencil, set **Day** to today and click **Save**.
15. Kit: open the menu under your name, click **Profile**, then **Today's Classes**. (8.2)
    - Expect, under **Earlier today**: the earlier **Knotty Yoga**, "**Ended** *its end* · You can still mark attendance until" two hours after its end; the later one, "**Started** *N* **minutes ago**". Each has a "Not planned" box. (The run, at 4:55 AM: "**Ended 3:45 AM** · You can still mark attendance until 5:45 AM" and "**Started 26 minutes ago**".)
    - The home page's **Upcoming classes** shows the same **Earlier today** group: first when nothing else is left today, otherwise after today's classes still to come.
16. You: open the **Admin** menu, click **Manage Products**, then **Studio Settings**. Change 120 to `30` and click **Save**. (8.2)
    - Expect: "Saved. The studio is using these now."
17. Kit: reload **Today's Classes**. (8.2)
    - Expect: only the later class. The one that ended is past its 30 minutes and gone.
18. You: set it back to `120` and **Save**. (8.2)
19. You: open **Class Schedules** again, choose **Knotty Yoga**, and open **Perpetual** ▸ **Default schedule**. Under **Class Schedule Slots**, on each of the two slots from steps 13 and 14 (go by the times; a seeded slot may share today's day), click the red bin at the end of its row; pointing at it reads **Delete slot**. (8.2)
    - Expect: each slot goes at once, with no question first. The week is back to the seed's.

**Part M: staff: a visiting teacher, pricing, plans, the overview and memberships (3.6, 11.1, 11.4, 11.5, 11.6, 11.9).** Your window.
1. Open the **Admin** menu, click **Manage Products**, then **Instructors**, then **Add instructor**. (11.5)
   - Expect **Add an instructor**, with **Someone new** chosen over **Someone with an account**, and under it: "A visiting teacher, say. If the email has no account, one is made and we email them a link to set a password."
   - Then **First name**, **Last name**, **Email**, **Bio**, **Photo**, and **Create**.
2. Type `Nadia` in **First name**, `Visitor` in **Last name**, and a made-up address at `example.com` in **Email**. Click **Create**. (11.5)
   - Expect, in green: "Added Nadia Visitor. We've emailed *that address* a link to set a password." **Nadia Visitor** is in the list.
3. Click **← Back to Manage Products**, then **New Workshop**. (11.5)
   - Expect **New Workshop** and "A one-off class with its own price. Saving puts it on sale and opens its page."
   - Under **Instructor**: "Visiting teacher? Add them under Instructors first."
   - Under the buttons: "Still needed: a title, a date, a room, an instructor and a price." **Save** is greyed out.
4. Fill it in: **Title** `Partner Acro Intensive`; **Description** `Two hours of partner acrobatics with a visiting teacher.`; **Date** a week from today; **Start time** `10:00 AM`; **Length** **2 hours**; **Room** **Main Gym**; **Instructor** **Nadia Visitor**; leave **Capacity** at 12; **Price** `45`. (11.5)
   - Expect: Nadia in the **Instructor** list, with the five seeded instructors.
   - Expect: the "Still needed" line is gone and **Save** can be clicked.
5. Click **Save**. (11.5)
   - Expect the workshop's own page, **Book Event**: **Partner Acro Intensive**, "Two hours of partner acrobatics with a visiting teacher.", the date with "10:00 AM - 12:00 PM", "Knotty Yoga Studio — Main Gym", "12 of 12 spots remaining" and **Total** \$45.00.
6. Click **Events** in the header. (11.5)
   - Expect **Partner Acro Intensive** with \$45.00 and **Book Now**.
7. Open the **Admin** menu, click **Manage Products**, then **Pricing Overview**. (11.6)
   - Expect **← Back to Manage Products** above the title, and under it: "Each column is a price for people holding that membership or role. **Standard** is what everyone else pays, and what a member pays when their column is blank."
   - The price columns read **Standard (everyone)**, **Gold member**, **Platinum fitness**, **Silver member**. **Partner Acro Intensive** is listed at \$45.00 under **Standard (everyone)**.
8. Click **By Schedule**. (11.6)
   - Expect the same intro, and the same four columns under **2026 Standard Pricing**.
9. Open the **Admin** menu, click **Manage Products**, then **Attendance Templates**. (11.4)
   - Expect "Members' weekly class plans. Find anyone by name or email, with a plan or without, and open them to see or change it." and a **Search by name or email** box.
10. Type `Kit Will` in **Search by name or email**. (11.4)
    - Expect **Kit Williams**: the search matches a whole name.
11. Clear the box and type `Nadia`. (11.4)
    - Expect **Nadia Visitor**, their address, "No plan yet".
12. Click **Nadia Visitor**. (11.4)
    - Expect their plan, open and empty: **Back to the list**, **Weekly classes** with "No membership or role lets Nadia Visitor plan a weekly class.", and **Exceptions**, "One-off changes Nadia Visitor made to a single class date.", then "None."
13. Click **Back to the list**. (11.4)
    - Expect the search still showing **Nadia Visitor**.
14. Open the **Admin** menu and click **Manage Products**. (11.1)
    - Expect, under **Business Overview**, **Revenue by month** with one bar, over this month (in December, **Dec**).
15. Click **Memberships**. (3.6)
    - Expect: **Year** reads this year and **Month** this month, the studio's month.
    - Kit's **Knotty Yoga Gold Couple's Membership** row: **Current Period** from the day Kit bought Silver to the month's last day, and **Next Billing** the 1st of next month.
16. In that row, click **Knotty Yoga Gold Couple's Membership**, not Kit's name, which opens Kit's record in Manage Data. (11.9)
    - Expect **Knotty Yoga Gold Couple's Membership**, **Active**, **Card on File** "VISA ••••1111", and a **Change membership** button.
17. Click **Change membership**. (11.9)
    - Expect **Change membership** with every other tier, and **Never mind**, as on Kit's own page in Part G step 7. Click **Never mind**.

**Part N: Kit cancels (3.3).** The private window, as Kit. Do this after Parts K and L, since it ends the membership at the month's end.
1. Open the menu under your name and click **My Membership**. On **Knotty Yoga Gold Couple's Membership**, click **Details**, then **Cancel Membership**, the grey button with red words beside **Change Payment Method**. (3.3)
   - Expect: a **Cancel Membership** card, "Your membership will remain active until the end of the current billing period.", an optional **Reason for cancellation**, and the buttons **Confirm Cancellation** and **Keep Membership**.
2. Click **Confirm Cancellation**, then **Back to My Membership**. (3.3)
   - Expect: a grey badge with **Ends** and the last day Kit has paid for, the month's last day (in December, **Ends Dec 31, 2026**). **Next charge**: None. No **Change membership**; **Details** is still there.
3. Open the menu under your name, click **Sign Out**, and confirm with **Log Out**.

**Part O: Manage Data and the Developer role (1.3, 6.1, 7.5, 12.1).** Your window, and Caleb in the private window.
1. You: open the **Admin** menu and click **Manage Data**. (12.1)
   - Expect **Admin Portal**, and under it an orange banner: "⚠ **Developer tool:** this edits the raw data, with no undo. Day-to-day work belongs in Manage Products." **Manage Products** is underlined: it's a link.
   - Under the banner, **Select Table**.
2. Open **Select Table** and choose **Listings**. (6.1, 7.5)
   - Expect: one row per listing, six in all, not one per product. The two shared listings have a **Title**: **Knotty Yoga Silver Membership** and **Knotty Yoga Gold Membership**. The other four have none; their **Description**s read "Introduction to partner acrobatics", "Relaxing therapeutic massage", "Per-session drop-in fee for recurring classes" and Part M's "Two hours of partner acrobatics with a visiting teacher." The last two columns are **Created** and **Updated**, not `created_us` and `updated_us`.
3. Choose **Products** the same way. (6.1, 7.5)
   - Expect: a **Listing** column and no **Description** column. **Provider Type** after **Booking Permission**. Under each product, a row of links to its tables, with **Product Booking Windows**.
   - The table is wider than the page. Scroll it to the right. Expect: **Option Label**, **Created** and **Updated** as the last columns, and **Service Sessions** in each row of links.
4. Choose **Roles**. Click **New Item**, enter Name `Throwaway` and Description `delete me`, and click **Create**. (1.3)
5. On the `Throwaway` row, click the **Delete** icon. In **Confirm Delete**, click **Delete**. (1.3)
   - Expect: the row is gone, and no **Failed to delete row**.
6. Click **Manage Products** in the banner. (12.1)
   - Expect **Manage Products**, with **Business Overview**.
7. Scroll to **Staff** and click **Roles**. (12.1)
   - Under **All roles**, expect **Developer**, "Develops the site: may open Manage Data, the raw table editor.", with **People** 1 and **What it allows** "Manage data".
8. Click **Developer**. (12.1)
   - Expect **Developer**, **What it allows:** **Manage data**, and **People with this role (1)**: you.
9. Private window: click **Sign In**, and sign in as Caleb, password `caleb`. Open the **Admin** menu. (12.1)
   - Expect **Manage Products** and **Blog Posts**, and no **Manage Data**.
10. You: on **Developer**, type `Caleb` in **Search for a person** under **Add a person**, then click **Caleb Ault**. (12.1)
    - Expect **People with this role (2)**, with **Caleb Ault** in it.
11. Caleb's window: reload the page, then open the **Admin** menu. Click **Manage Data**. (12.1)
    - Expect **Manage Data**, above **Manage Products**. The menu catches up when the site loads.
    - Expect **Admin Portal** and the same banner as in step 1.
12. You: on **Caleb Ault**'s row, click **Remove**, then **Confirm**. (12.1)
    - Expect **People with this role (1)**.
13. Caleb's window: reload the page, then open the **Admin** menu. (12.1)
    - Expect **Manage Products** and **Blog Posts**, and no **Manage Data**.

**Part P: Change Password (10.3, 10.15).** Your window. Last, since it changes your password.
1. Open your name's menu, click **Profile**, then the **Change Password** tile. (10.3)
   - Expect: **Change Password**, with **Current Password**, **New Password** and **Confirm New Password**.
2. Type `wrong` in **Current Password**, `pass2` in **New Password** and `pass2` in **Confirm New Password**. Click **Update**. (10.3)
   - Expect: after a second or two, "That current password isn't right." You stay on **Change Password**.
3. Change **Current Password** to `pass` and **Confirm New Password** to `pass3`. (10.3)
   - Expect: "The new passwords don't match." under **Confirm New Password**.
4. Change **Confirm New Password** to `pass2` and click **Update**. (10.3, 10.15)
   - Expect: for a few seconds, the button reads **Updating…** with a spinner.
   - Expect: then **User Information**. Your password is now `pass2`; a blank database sets it back to `pass`.

#### 14.3 as built (12/7/2026)
- **Run in Playwright, word for word:** every step above drives two real browser windows against a real server on a blank scratch database. All 972 checks assert each Expect's words exactly; 37 more lines about pictures and colours were screenshotted and looked at. The final run went 05:06–05:20 on 12/7, after the doc's last edit: **972 of 972 passed.** Review packet: `Claude\Review\2026-12-07 Beta feedback Phase 14.md`.
- **Found by the walkthrough and fixed, each with tests:**
  1. **Event and booking times had a leading zero** ("06:00 PM - 07:00 PM"). Event cards, My Bookings, the event-create preview and `formatTimestamp` now write "6:00 PM", like the rest of the site.
  2. **A card whose last four start with 0 lost the zeros** (Square's declining test card read "VISA ...2"). The JSON converter turns all-digit text into a number, so the card endpoints (`/api/cards` and the staff card endpoints) now send `last4` as text through `Payment::SavedCardInfoToJson`.
  3. **A seat holder's "Through" didn't follow a renewal.** Once next month was charged and the seat carried over, the payer's My Membership showed January but Kit's **Sharing** still read "Through Dec 31". **Shared with you** now follows the seat into a next month that's already charged, from the same payer.
  4. **Picking a permission in a class's requirements threw in the console** (the picked id landed in the search box). Nothing showed on the page; fixed anyway.
- **Gates after the fixes:**

  | Suite | Windows | Linux |
  |---|---|---|
  | knottyyoga, pinned `b4da168`; all four programs built | 6356 | 6356 |
  | Angular `ui/` | 5350 | 5350 |

  Lint and build are clean. The full mobile audit, rerun after the fixes (every route at all seven sizes, plus every layout spec): **1501 passed, 2 failed**, the same as 14.1. Both failures are 5.11's known staff-table bug on a phone. The harness self-test and typecheck passed.
- **5.11's staff-table bug, fixed (12/7, Mason asked):** on a phone, a session card's staff table (Staff ▸ My Sessions, Manage ▸ Event Sessions) ran about 34 px past the card. The fix is the one proposed under 5.11. Both of the card's tables now scroll sideways in the shared `.data-table-scroll` box, which keeps the first column in place. So the staff table's **Edit** and **Remove** buttons moved from the first column to the last, and the name now leads. 2 new tests in `event-session-card.component.spec.ts`.
  - **Gates:** Angular **5352** on Windows and 5352 on Linux. Lint and build clean. Full mobile audit: **1503 passed, none failed** (681 skipped by design), with its self-test and typecheck passing. The phone screenshot shows the table inside the card, scrolling.
- **GitLab's `test:backend` failed one test, and it's fixed (12/7).** `AppTenantResourcesTest.TheFixedTenantHasAPoolOfFour` (from 9.6) built the fixed tenant's full resources, which opens a real connection to the database named `knottyyoga`. Every local gate has that database, since it's Mason's; CI's empty Postgres doesn't. The test now checks the connection pool directly, without connecting.
  - Verified against a fresh `postgres:13.1` with no `knottyyoga` database.
  - Then knottyyoga C++ **6356** on Windows and 6356 on Linux, pinned `b4da168`.
- **Noticed, not changed:**
  - Manage Data's links row under **Products** lists "Product Add-Ons" twice.
  - One payment-confirmation subject arrived as raw UTF-8 rather than encoded (mailio). Mail clients show it fine; no check depends on it.

---

# Phase 15 — Release to production

**Decided 12/6/2026 (Mason): two releases, each on a new database.**
1. **A second beta** on the Square sandbox: the steps below. The students give it a short run.
2. **If nothing major is left, the real release** on live Square, with the database installed from scratch again: sandbox payments mean nothing to live Square.
   - Same reinstall, but the `set_secret` block takes the **production** Square token and `square_environment production`.
   - It ends with the switch to `knottyyoga.com`.
   - The testers' beta-2 accounts go too, so tell them again.
   - Every step is under *Later* at the end of 15.1.

- **The tag is `v1.0.0-sandbox.14`** (Mason, 12/7/2026). The last release was `sandbox.13`. Phases 1 and 2 never went out on their own as `.14` and `.15`; they ship in this release with everything else. Earlier mentions of `sandbox.14`, `.15` and `.16` in this document mean this one release.

## 15.1 The second beta, step by step *(written 12/7/2026; rewritten the same day so every step is here)*

**Everything you need is in this section.** Nothing here sends you to another document. Do the parts in order and tick each box as it's done.

- [ ] **Part A:** tell the testers, and add the photo cache in CloudFront (any day before)
- [ ] **Part B:** push, tag the release in GitLab, run the two deploy jobs
- [ ] **Part C:** replace production's database with a new one (on the EC2)
- [ ] **Part D:** CloudFront sends page addresses to the server
- [ ] **Part E:** your passwords, a look at the site, and the testers

**Have these open first**
- **AWS console:** https://957014951609.signin.aws.amazon.com/console. Sign in as your IAM user, not the root account. The account ID `957014951609` is already in that address.
  - For EC2, RDS, SES and Systems Manager, the region picker at the top right must say **US West (Oregon) us-west-2**.
  - CloudFront and Route 53 are global, so the region doesn't matter there.
- **GitLab:** https://gitlab.com/knotty-yoga/knottyyoga. The release runs here, not on GitHub.
- **Git Bash** on the laptop, not PowerShell.
- **Docker Desktop running.** Your workstation is GitLab's runner, so no pipeline job starts without it.
- **The SSH key** `~/.ssh/knottyyoga-ec2.pem`.
- **From the password manager:**
  - The SES SMTP **username** (it starts `AKIA`) and **password**, from the `ses-smtp-knottyyoga` credential `.csv`.
  - The Square **sandbox** access token.

**What it does to the live site**
- **Wiped:** every account, purchase, booking and setting is deleted. It's all sandbox test data.
- **Downtime:** the site is down from C2 to C8, about 10–15 minutes. UptimeRobot will email that it's down; that's expected.
- **Signed out:** everyone who is signed in is signed out.

### Part A — Before the release day *(any time)*

**A1. Tell the testers.** Tell them their accounts will be removed, and that they'll register again afterwards.

**A2. CloudFront: cache the public photos at the edge.** *(12/7/2026: done, then given up in D2. The plan allows only five behaviours, and Part D needs this one's place. Nothing more to do here; if you haven't made it yet, skip A2.)* The new UI asks for class, instructor and gallery pictures at `/api/public_photo/…?v=…`. This behaviour lets CloudFront keep a copy of each picture, so most requests never reach the EC2. The old site never asks for these addresses, so this is safe any time before Part B.

Sign in to the AWS console (the link at the top of 15.1). Type **CloudFront** in the search box at the top and open it. Under **Distributions**, click the ID of the one whose **Domain name** is `dv1tgxa9ok30f.cloudfront.net` (ID `E23TY4IAUHGM6H`).

**The distribution is on CloudFront's flat-rate plan** (found 12/7/2026). On that plan, a custom cache policy needs the Business plan: the form says *Custom cache policies … upgrade your plan*. So nothing is created here; the behaviour uses AWS's ready-made policies. The console shows them without the `Managed-` prefix, so `UseOriginCacheControlHeaders-QueryStrings` is the same thing as `Managed-UseOriginCacheControlHeaders-QueryStrings`.

1. *(No step 1. A custom policy isn't available on this plan.)*
2. **Create the behaviour.**
   1. Left sidebar → **Distributions** → the distribution → **Behaviors** tab.
   2. First, select **`api/*`** → **Edit**, and note its **Response headers policy**. It should be `SecurityHeadersPolicy`. Then click **Cancel**.
   3. **Create behavior**, and fill in:
      - **Path pattern:** `api/public_photo/*`
      - **Origin and origin groups:** the API origin, `ec2-34-215-204-200.us-west-2.compute.amazonaws.com`. It's the same one `api/*` uses, and it already adds the `X-Origin-Secret` header the server checks.
      - **Compress objects automatically:** Yes
      - **Viewer protocol policy:** Redirect HTTP to HTTPS
      - **Allowed HTTP methods:** GET, HEAD
      - **Restrict viewer access:** No
      - **Cache key and origin requests:** Cache policy and origin request policy
      - **Cache policy:** `UseOriginCacheControlHeaders-QueryStrings`. **Not** the one marked *Recommended for EC2* (`UseOriginCacheControlHeaders`, without `-QueryStrings`).
      - **Origin request policy:** `AllViewerExceptHostHeader`
      - **Response headers policy:** `SecurityHeadersPolicy`, the same one `api/*` has
   4. Click **Create behavior**.

   **Why that cache policy:**
   - **It keeps the query string in the key.** A replaced picture gets a new `?v=` address. If the key ignored the query string, the new address would get the old cached copy, and the unstamped address (which the server redirects to the stamped one) would share an entry with the stamped one.
   - **It keeps a picture as long as the server says,** through the server's own `Cache-Control` header.
   - **It also puts the visitor's cookies in the key.** Signed-in visitors each get their own cached copy, which is correct but saves less. Browsers still keep the pictures themselves.
   - **It leaves `X-Honuware-Site` out of the key, as intended.** This distribution serves one site. A key on a header that visitors control would let anyone split the cache, since every made-up value would miss and reach the server.
3. **Put it first.** On the **Behaviors** tab, select `api/public_photo/*` and click **Move up** until it sits above `api/*`. Click **Save** if the console asks. A request goes to the first pattern that matches, so below `api/*` it would never be used.
4. **Wait.** On the distribution's **General** tab, **Last modified** says *Deploying* for a few minutes, then a date. The photo check itself is the last bullet of D7, once the new server and UI are out.

**To undo A2:** on the **Behaviors** tab, select `api/public_photo/*` and click **Delete**. The photos then go through `api/*`, uncached, and still work.

### Part B — Release the server and the UI *(laptop, then browser)*

**B1. Push.** Everything is already committed. The last two commits are `Beta feedback Phase 14: verification fixes, pin honuware b4da168` and `Keep AppTenantResourcesTest off the real database`. In Git Bash:
```bash
cd /c/Users/mason/source/repos/knottyyoga
git status --short
git push origin master
git fetch origin --tags
git tag --list "v1.0.0-sandbox.*" --sort=-v:refname | head -1
```
- `git status --short` prints nothing.
- `git push` either sends the commits or says `Everything up-to-date`. Both are fine.
- The last line is the newest tag: `v1.0.0-sandbox.13`, which makes the new one `.14`. If it shows something newer, add one to that number and use it everywhere below instead of `.14`.

**B2. Wait for master's pipeline to go green.**
1. Open https://gitlab.com/knotty-yoga/knottyyoga/-/pipelines. You can also get there from the left sidebar: **Build** → **Pipelines**.
2. The top row is master's pipeline, for your last commit; its commit title is in the row. Click its status badge (*running*, *passed* or *failed*) to open it.
3. Wait until these six jobs are green: `build:server`, `test:backend`, `test:deploy-scripts`, `test:frontend`, `lint:frontend` and `build:frontend`. `test:backend`, which builds and runs the C++ tests, is the slow one.
- `image:builder` is a manual job (a grey ▶). Ignore it.
- "Stuck" or "no active runners" means Docker Desktop is off. Start it, and the jobs pick up on their own.
- **If a job is red:** click it to read its log. A one-off failure, such as a timeout or a network error, can be rerun with **Retry** at the top right of the job page. Anything else, paste me the end of the log.

**B3. Create the tag in GitLab.** Do this only once B2 is all green. The tag is what starts the release pipeline.
1. Open https://gitlab.com/knotty-yoga/knottyyoga/-/tags/new. From the left sidebar, that's **Code** → **Tags** → **New tag** (top right).
2. Fill in:
   - **Tag name:** `v1.0.0-sandbox.14`
   - **Create from:** `master`. Pick it from the list; it's the commit B2 just checked.
   - **Message:** `Beta feedback Phases 1-14: the second beta`. With a message, it's an annotated tag, like every earlier release.
   - **Release notes:** if the form has this box, leave it empty. The pipeline's `release:gitlab` job writes the release.
3. Click **Create tag**. The tag page opens.

*Or, from Git Bash instead of the web page (same result; don't do both):*
```bash
git tag -a v1.0.0-sandbox.14 -m "Beta feedback Phases 1-14: the second beta"
git push origin v1.0.0-sandbox.14
```

**B4. Wait for the tag pipeline.**
1. Open https://gitlab.com/knotty-yoga/knottyyoga/-/pipelines?scope=tags. From the pipelines page, that's the **Tags** tab.
2. The top row is `v1.0.0-sandbox.14`. Click its status badge to open it. The jobs are laid out in columns, one per stage.
3. Wait for these to be green:
   - `verify:green-commit`, which checks that master's pipeline passed for this commit
   - `test:deploy-scripts`
   - `package:server`, which builds the server image. It's the slow one and can take an hour or more.
   - `package:ui`, which builds the UI
   - `release:gitlab`, which writes the GitLab release
- **If `verify:green-commit` fails,** the tag was made before master's pipeline finished. Wait for B2 to go green, then open `verify:green-commit` and click **Retry**.
- The two deploy jobs, `deploy-manual:ec2` and `deploy-manual:ui`, show a grey ▶. Nothing deploys until you press it.

**B5. Deploy the server.** In the tag pipeline, in the last column, click the ▶ on **`deploy-manual:ec2`**. If GitLab shows a form of variables, leave it empty and click **Run job**. Then click the job's name to watch its log.
- The job sends the EC2 a command through AWS Systems Manager. The EC2 then:
  1. pulls the new image
  2. runs the migrations on the current database
  3. records the new version in `/etc/knottyyoga/version.env`
  4. restarts the server and the helper
  5. checks health
- The log ends with `[knottyyoga-deploy] event=deploy_done tag=v1.0.0-sandbox.14`, and the job turns green. For a few minutes, the new code runs on the old data. That's fine, since Part C replaces the data.
- **If it fails with an error between `event=migrate_starting` and `migrate_done`:** the old database didn't take a new migration. Nothing is broken. The old version keeps running, and the new image is already on the EC2. In that case:
  1. Do Part C, but in C1 type `TAG=v1.0.0-sandbox.14` instead of reading it from the file. Stop after C7, and don't start the site.
  2. Back in GitLab, open `deploy-manual:ec2` and click **Retry**. On the new database, its migrate finds nothing to do. It then records the version, starts the site and checks health.
  3. Then run C8's checks, followed by C9, C10 and B6.

**B6. Deploy the UI.** Click the ▶ on **`deploy-manual:ui`** and wait for it to turn green, which takes a minute or two.
- The job uploads the built UI to the S3 bucket `knottyyoga-ui-prod`.
- It also uploads `shell/index.html`, the page template the server will use, and asks CloudFront to drop its copies of the files whose names don't change.

**B7. Check both halves.** In Git Bash:
```bash
curl -sS -m 10 https://dv1tgxa9ok30f.cloudfront.net/api/health; echo
curl -sS -m 10 https://dv1tgxa9ok30f.cloudfront.net/VERSION; echo
curl -sS -m 10 https://dv1tgxa9ok30f.cloudfront.net/shell/index.html | grep -oE '<!-- /?site-head -->'
```
- The first command prints `{"db":"ok","status":"ok","version":"v1.0.0-sandbox.14"}`.
- The second prints `v1.0.0-sandbox.14`. If it still shows `.13`, wait a minute for the invalidation, then run it again.
- The third prints two lines: `<!-- site-head -->` and `<!-- /site-head -->`.

### Part C — Replace the database with a new one *(EC2)*

**What "a new database" means here.** The database server is the Amazon RDS instance `knottyyoga`. It stays as it is: you don't create a new RDS instance, and no connection setting changes. The steps are:
- **C3** deletes every table in the `knottyyoga` database on that server, and builds them all again from the seed: the studio's classes, memberships, pages and pictures.
- **C4** records the migrations as done.
- **C5** puts back the eight settings that aren't in the seed: mail, Square and the site address.

The programs that do this are inside the new server image that B5 put on the EC2, so everything runs there. The old data is sandbox test data and is thrown away, so there's no snapshot this time.

**Sign in to the EC2.** In Git Bash on the laptop:
```bash
ssh -i ~/.ssh/knottyyoga-ec2.pem ubuntu@34.215.204.200
```
You get a prompt like `ubuntu@ip-…:~$`. Everything in Part C is typed there.

**If `ssh` just hangs, with no error,** your home IP address has changed. The EC2 only accepts SSH from the address it was told about. Use either fix:
- **Allow your new address:** in the AWS console (region us-west-2), go to **EC2** → left sidebar **Network & Security** → **Security Groups** → click `knottyyoga-web` → **Inbound rules** tab → **Edit inbound rules**. On the **SSH** row (port 22), set **Source** to **My IP**, then click **Save rules**. Run the `ssh` line again.
- **Or skip SSH:** in the AWS console, go to **Systems Manager** → left sidebar **Session Manager** → **Start session**. Select `knottyyoga-server` and click **Start session**. A terminal opens in the browser; type `bash`, then `cd ~`. Everything below works there too.

Run each block on its own, and check its result before you go on to the next. If the session drops, sign in again and rerun C1 before carrying on.

**C1. Remember the tag.**
```bash
TAG=$(sudo sed -n 's/^KNOTTYYOGA_IMAGE_TAG=//p' /etc/knottyyoga/version.env); echo "$TAG"
```
It prints `v1.0.0-sandbox.14`.

**C2. Stop the site.** The downtime starts here.
```bash
sudo systemctl stop knottyyoga-helper knottyyoga-server
systemctl is-active knottyyoga-helper knottyyoga-server
```
It prints `inactive` twice.

**C3. Wipe and reinstall.** `HONUWARE_ALLOW_DESTRUCTIVE=1` applies to this one command only.
```bash
sudo docker run --rm \
    -v /etc/knottyyoga:/etc/knottyyoga:ro \
    --env-file /etc/knottyyoga/server.env \
    -e HONUWARE_ALLOW_DESTRUCTIVE=1 \
    --entrypoint knottyyoga_database_helper \
    "knottyyoga:$TAG" --install_schema --force 2>&1 | tee ~/install_schema.log
grep -c 'event=install_schema_done' ~/install_schema.log
grep -c 'event=seed_image_added' ~/install_schema.log
grep -E 'seed_image_(missing|failed)|seed_lookup_missing|_skipped|refused|install_schema failed|SQL error' ~/install_schema.log
```
- The first count is `1`: it finished.
- The second is `36`: every picture is attached.
- The last command prints **nothing**.
- If anything else shows, the site stays stopped. Read the error and run C3 again; it can be repeated.

**C4. Record the migrations.**
```bash
sudo docker run --rm \
    -v /etc/knottyyoga:/etc/knottyyoga:ro \
    --env-file /etc/knottyyoga/server.env \
    --entrypoint knottyyoga_database_helper \
    "knottyyoga:$TAG" --migrate 2>&1 | grep -E '\[migrate\] event='
```
It prints `[migrate] event=success applied=28 skipped=0`. The rehearsal had 28; any number with `skipped=0` is fine.

**C5. Put the settings back.** The new database has every setting at its default, so mail and Square are empty. The server won't start without a mail password. This is still the **sandbox** Square token.

First paste these three lines one at a time, replacing each `PASTE_…` with the value from your password manager:
- `SES_USER`: the SES SMTP username, from the `ses-smtp-knottyyoga` `.csv`. Use its **Smtp Username** column (20 characters, starting `AKIA`), not **IAM User Name**.
- `SES_PASS`: the **Smtp Password** column of the same `.csv`, about 44 characters. It's not the IAM user's console password.
- **No `.csv`?** AWS can't show the password again, so make a new pair. In the AWS console (us-west-2), go to **SES** → **SMTP settings** → **Create SMTP credentials** → **Create user** → **Download .csv file**, and use that file's two values. The old pair keeps working until you delete its IAM user.
- `SQUARE_TOKEN`: the Square **sandbox** access token

Keep the quotes. The leading space keeps them out of the shell history.
```bash
 SES_USER='PASTE_SES_SMTP_USERNAME'
 SES_PASS='PASTE_SES_SMTP_PASSWORD'
 SQUARE_TOKEN='PASTE_SQUARE_SANDBOX_TOKEN'
```
Then paste this as one block:
```bash
set_secret() {
  sudo docker run --rm \
      -v /etc/knottyyoga:/etc/knottyyoga:ro \
      --env-file /etc/knottyyoga/server.env \
      --entrypoint knottyyoga_test_helper "knottyyoga:$TAG" \
      --nosend_real_email --command=set_secret --key="$1" --value="$2"
}
set_secret mail_server_name      email-smtp.us-west-2.amazonaws.com
set_secret mail_server_port      465
set_secret mail_smtp_username    "$SES_USER"
set_secret mail_app_password     "$SES_PASS"
set_secret mail_sender_address   noreply@knottyyoga.com
set_secret square_access_token   "$SQUARE_TOKEN"
set_secret square_environment    sandbox
set_secret website_address_login https://dv1tgxa9ok30f.cloudfront.net/
unset SES_USER SES_PASS SQUARE_TOKEN
```
You get eight lines, each `Secret '…' set to '…'.`
- `website_address_login` is the start of every link in an email. It stays the `cloudfront.net` address until the real domain goes live.
- Leave `production_mode_on` and `website_address` alone; they change only at go-live, in *Later* below.
- If a line shows an error instead, fix the value and run just that one `set_secret` line again, after setting its variable again.

**C6. Back up `server.env`.**
```bash
sudo cp /etc/knottyyoga/server.env /etc/knottyyoga/server.env.before-sandbox14
```

**C7. Give the server its page template.** It's new in this release. With this line set, the server answers page addresses itself, using the `shell/index.html` that B6 uploaded. Part D then sends page addresses to it.
```bash
sudo grep -c '^HONUWARE_SHELL_URL=' /etc/knottyyoga/server.env
```
If that prints `0`, add the line:
```bash
echo 'HONUWARE_SHELL_URL=https://dv1tgxa9ok30f.cloudfront.net/shell/index.html' | sudo tee -a /etc/knottyyoga/server.env
```
If it printed `1`, the line is already there. Leave it.

**C8. Start the site.** The downtime ends here.
```bash
sudo systemctl start knottyyoga-server
for i in $(seq 1 15); do curl -fsS -m 5 http://localhost/api/health && break; sleep 2; done; echo
sudo journalctl -u knottyyoga-server --since "3 minutes ago" --no-pager | grep 'Page shell'
sudo systemctl start knottyyoga-helper
sleep 20
sudo journalctl -u knottyyoga-helper --since "2 minutes ago" --no-pager | grep -E 'login_(success|failure)|event_loop_starting'
systemctl is-active knottyyoga-server knottyyoga-helper
```
- Health prints `{"db":"ok","status":"ok","version":"v1.0.0-sandbox.14"}`.
- `Page shell:` ends with **`(fetched)`**.
  - If it ends with `(not yet reachable)`, the server can't reach CloudFront. **Don't do Part D**: switching pages to the server would take the site down. The site works without it, as it did before. Remove the line with `sudo cp /etc/knottyyoga/server.env.before-sandbox14 /etc/knottyyoga/server.env`, restart with `sudo systemctl restart knottyyoga-server`, and note it here.
- The helper prints `event=login_success` and `event=event_loop_starting`.
- The last command prints `active` twice.

- `event=login_failure` from the helper means the scheduler password in `server.env` doesn't match the one C3 stored. C3 read it from that same file minutes ago, so this shouldn't happen. If it does, run C3 to C5 again, and then C8.

**C9. Prove mail works.** Send yourself a test email:
```bash
sudo docker exec -it knottyyoga-server knottyyoga_test_helper --repl
```
At its prompt, type `send_test_email --to=` followed by your own address, then `quit`.
- It prints `Test email sent from noreply@knottyyoga.com to …`. The email arrives within a minute; if it isn't in the inbox, check spam and **All Mail**.
- **`Username rejection.`, `Password rejection.` or `Authentication rejection.`:** the SES username or password is wrong. Run C1, then the `set_secret` lines for `mail_smtp_username` and `mail_app_password` from C5 with the right values, then `sudo systemctl restart knottyyoga-server`, then C9 again.
- **`Mail message rejection.`:** SES accepted the sign-in but refused the email. In the AWS console, go to **SES** → **Configuration** → **Identities**. `knottyyoga.com` must say **Verified**. If the SES **Account dashboard** says the account is in the sandbox, your own address also needs a **Verified** row there.

**C10. Check from outside.** Back in Git Bash on the laptop, not on the EC2:
```bash
curl -sS -m 10 https://dv1tgxa9ok30f.cloudfront.net/api/health; echo
```
- It prints the same `{"db":"ok","status":"ok","version":"v1.0.0-sandbox.14"}` as C8.
- **A 403** means CloudFront's secret header no longer matches the server. On the EC2, `sudo grep ORIGIN_SECRET /etc/knottyyoga/server.env` shows the server's value. In CloudFront, go to the distribution → **Origins** tab → select the EC2 origin → **Edit** → **Add custom header**; `X-Origin-Secret` must have exactly that value. Fix CloudFront's value, save, and wait for *Deploying* to finish.

### Part D — CloudFront: pages from the server *(browser)*

**What this changes.** Today every page address (`/`, `/classes`, `/memberships`, …) is the same `index.html` from S3, so the browser shows the studio's fonts, title and link previews only after the app starts. After Part D, CloudFront sends page addresses to the server instead. The server answers with the same page, its head already filled in for the studio and the page. The built files (scripts, styles, pictures, icons) stay on S3.

Do this only after C8 printed `(fetched)`. In the AWS console, go to **CloudFront** → **Distributions** → `E23TY4IAUHGM6H` (`dv1tgxa9ok30f.cloudfront.net`). Every step below is on that distribution's tabs.

**D1. Note the current Default first.** It's how to undo the switch.
- **Behaviors** tab → select **Default (`*`)** → **Edit**. Write down its four settings. They should be:
  - **Origin:** the S3 origin, whose name starts `knottyyoga-ui-prod`
	  - knottyyoga-ui-prod.s3.us-west-2.amazonaws.com-mpbmqeuilyn
  - **Cache policy:** `Managed-CachingOptimized`
  - **Origin request policy:** none
  - **Response headers policy:** `Managed-SecurityHeadersPolicy`

  Then click **Cancel**.
- **Error pages** tab: there are two custom error responses, 403 and 404, each pointing to `/index.html` with response code 200.

**The plan allows five behaviours, Default included** (found 12/7/2026: *You've reached your plan's cache behavior limit*). So the built files stay on S3 under one pattern, `*.*`: every file whose name has a dot.
- **On S3:** the scripts, styles, fonts, icons, `shell/index.html` and `MANIFEST.txt`. Every built file has a dot in its name.
- **On the server:** page addresses, which never have a dot. Their ids are numbers.
- **Two exceptions:** `robots.txt` and `sitemap.xml` have dots but come from the server, so each gets its own behaviour above `*.*`.
- **The photo behaviour from A2 gives up its place.** Photos then go through `api/*` uncached at CloudFront. Browsers still keep each picture for a year, so the cost is only the first view per visitor.
- **`/VERSION` has no dot,** so after D5 it answers with the page. `/api/health` names the release instead.

The five, top to bottom: `api/*`, `robots.txt`, `sitemap.xml`, `*.*`, Default.

**D2. Rearrange the behaviours.** On the **Behaviors** tab:
1. **Turn `*.js` into `*.*`:** select `*.js` → **Edit**, change **Path pattern** to `*.*`, and click **Save changes**. Its other settings stay: the S3 origin, `CachingOptimized`, no origin request policy, `SecurityHeadersPolicy`.
2. **Delete `*.css`:** select it → **Delete** → confirm. `*.*` covers it now.
3. **Delete `api/public_photo/*`:** select it → **Delete** → confirm.
4. **Create `robots.txt`:** **Create behavior**, and fill in:
   - **Path pattern:** `robots.txt`
   - **Origin and origin groups:** the API origin, `ec2-34-215-204-200.us-west-2.compute.amazonaws.com`
   - **Compress objects automatically:** Yes
   - **Viewer protocol policy:** Redirect HTTP to HTTPS
   - **Allowed HTTP methods:** GET, HEAD
   - **Restrict viewer access:** No
   - **Cache policy:** `UseOriginCacheControlHeaders`. It keeps the file for the server's hour.
   - **Origin request policy:** `AllViewerExceptHostHeader`
   - **Response headers policy:** `SecurityHeadersPolicy`

   Click **Create behavior**.
5. **Create `sitemap.xml`:** the same as step 4, with **Path pattern** `sitemap.xml`.

**D3. Check the order.** On the **Behaviors** tab, top to bottom:
1. `api/*`
2. `robots.txt`
3. `sitemap.xml`
4. `*.*`
5. Default (`*`) last

Use **Move up** or **Move down** to fix it, then **Save** if asked. `api/*` has to come before `*.*` so that no API address with a dot ever goes to S3.

**D4. No page cache policy to create.** On the flat-rate plan, custom cache policies need the Business plan (see A2). D5 uses AWS's `CachingOptimized`, which suits pages:
- **No cookies or query strings in the key,** so every visitor shares one copy of each page. The page is the same for any query; the app reads the query in the browser, and the origin request policy still passes it to the server.
- **It keeps a page as long as the server says.** The server sends `s-maxage=60`, so CloudFront asks again after a minute.
- **Gzip and Brotli are on.**

**D5. Point Default at the server.**
1. **Behaviors** → select **Default (`*`)** → **Edit**. Fill in:
   - **Origin and origin groups:** the API origin, `ec2-34-215-204-200.us-west-2.compute.amazonaws.com`
   - **Allowed HTTP methods:** GET, HEAD
   - **Cache policy:** `CachingOptimized`, unchanged from today
   - **Origin request policy:** `AllViewerExceptHostHeader`
   - **Response headers policy:** unchanged (`SecurityHeadersPolicy`)
2. Click **Save changes**.

3. **Clear the Default root object.** Go to the **General** tab → **Settings** → **Edit**, empty **Default root object** (it says `index.html`), and click **Save changes**.
   - Otherwise `/` could become `/index.html`, which matches `*.*` and would come from S3 without the studio's head filled in.
   - With it empty, `/` reaches Default and the server answers it as the home page.

**D6. Remove the old fallback.**
1. **Error pages** tab: delete the 403 and the 404 custom error responses. The server now answers every page address itself.
2. **Invalidations** tab → **Create invalidation** → object path `/*` → **Create invalidation**.
3. Wait until **Last modified** on the **General** tab shows a date rather than *Deploying*.

**D7. Check it.** In Git Bash:
```bash
SITE=https://dv1tgxa9ok30f.cloudfront.net
curl -sS -m 10 -D - -o /dev/null "$SITE/" | grep -iE '^(HTTP|content-type|cache-control)'
curl -sS -m 10 "$SITE/" | grep -oE '<title>[^<]*</title>|fonts.googleapis.com/css2[^"]*' | head -3
for f in favicon.ico favicon.svg apple-touch-icon.png MANIFEST.txt; do curl -sS -m 10 -o /dev/null -w "$f %{http_code} %{content_type}\n" "$SITE/$f"; done
curl -sS -m 10 "$SITE/robots.txt"
curl -sS -m 10 "$SITE/sitemap.xml" | head -c 300; echo
```
- **The page:**
  - `HTTP/2 200`
  - `content-type: text/html…`
  - `cache-control: public, s-maxage=60, stale-if-error=86400`
- **The title and fonts:** a `<title>` with the studio's name, then the font address or addresses.
- **The four files:** each `200`, as `image/x-icon` (or `image/vnd.microsoft.icon`), `image/svg+xml`, `image/png` and `text/plain`. None of them is `text/html`, which would mean the file went to the server.
- **`robots.txt`:** ends with `Sitemap: https://dv1tgxa9ok30f.cloudfront.net/sitemap.xml`.
- **The sitemap:** starts with `<?xml`, and its addresses start with `https://dv1tgxa9ok30f.cloudfront.net/`.

Then in a browser:
- **A class page:** open one from **Classes**, then view its source (Ctrl+U). The `<title>` is the class's name, then the studio's.
- **A deep link:** in a private window, open `https://dv1tgxa9ok30f.cloudfront.net/memberships`. It loads the page, not an error.
- **The photos:** on a class page, the picture shows. Right-click it → **Open image in new tab**. The address contains `/api/public_photo/` and ends with `?v=` and a long number.
  - Open DevTools (F12) → **Network** tab, then reload the class page, not the picture's tab.
  - The picture's row says `(memory cache)` or `(disk cache)` in the **Size** column: the browser kept it.

**To undo Part D:**
1. Edit Default back to the origin and policies you noted in D1.
2. Put `index.html` back as the **Default root object** (General → Settings → Edit).
3. Re-create the two error responses: 403 and 404 → `/index.html`, response code 200.
4. Invalidate `/*`.

The `*.*`, `robots.txt` and `sitemap.xml` behaviours can stay. They're harmless with Default on S3.

### Part E — After *(browser)*

**E1. Change your own two passwords.** *(Browser, https://dv1tgxa9ok30f.cloudfront.net/)* The seeded passwords are in source control.

| Your account | Seeded password | The first-name menu reads |
|---|---|---|
| your Gmail address | `pass` | **Mason** |
| your Hotmail address | `mason` | **Mason2** |

For each account:
1. Click **Sign In**, then enter the address and its seeded password.
2. Click your first name in the header → **Profile** → the **Change Password** tile.
3. Fill in:
   - **Current Password:** the seeded one
   - **New Password:** your new one
   - **Confirm New Password:** your new one again
4. Click **Update**. The hash is deliberately slow, so it takes a second or two.
5. Click your first name → **Sign Out**.

- [ ] Gmail account
- [ ] Hotmail account

**E2. Give Caleb and Kit a temporary password.** *(EC2: sign in as at the start of Part C)* Their seeded passwords, `caleb` and `kit`, are in source control too. With a temporary password, each has to choose a new one at their first sign-in. Run one block per person, and hand them the password it prints, in person.
```bash
TEMP=$(openssl rand -base64 9 | tr -d '/+='); echo "Caleb's temporary password: $TEMP"
sudo docker exec -it knottyyoga-server knottyyoga_test_helper --nosend_real_email \
    --command=set_password --email=mr.calebault@gmail.com --password="$TEMP"
```
For Kit, replace `PASTE_KIT_EMAIL` with Kit's sign-in address first:
```bash
TEMP=$(openssl rand -base64 9 | tr -d '/+='); echo "Kit's temporary password: $TEMP"
sudo docker exec -it knottyyoga-server knottyyoga_test_helper --nosend_real_email \
    --command=set_password --email=PASTE_KIT_EMAIL --password="$TEMP"
```
Each one reports that the person must choose a new password at their next sign-in.
- [ ] Caleb
- [ ] Kit

**E3. Let Beth, Gifford and Tiana in.** They have no password yet. There are two ways to do it.
- **Forgot password,** if SES can send mail to anyone.
  - To check, go to the AWS console → **SES** → **Account dashboard**. If it says the account is **in the sandbox**, SES only delivers to verified addresses, so use the temporary password instead.
  - Otherwise, tell each of them: open https://dv1tgxa9ok30f.cloudfront.net/ → **Sign In** → **Forgot password?**, enter your email, and follow the link.
- **Temporary password,** the same as E2:
```bash
TEMP=$(openssl rand -base64 9 | tr -d '/+='); echo "Beth's temporary password: $TEMP"
sudo docker exec -it knottyyoga-server knottyyoga_test_helper --nosend_real_email \
    --command=set_password --email=bethismoving@gmail.com --password="$TEMP"
```
```bash
TEMP=$(openssl rand -base64 9 | tr -d '/+='); echo "Gifford's temporary password: $TEMP"
sudo docker exec -it knottyyoga-server knottyyoga_test_helper --nosend_real_email \
    --command=set_password --email=giffordcheung@gmail.com --password="$TEMP"
```
```bash
TEMP=$(openssl rand -base64 9 | tr -d '/+='); echo "Tiana's temporary password: $TEMP"
sudo docker exec -it knottyyoga-server knottyyoga_test_helper --nosend_real_email \
    --command=set_password --email=tianabun@hotmail.com --password="$TEMP"
```
- [ ] Beth
- [ ] Gifford
- [ ] Tiana

**E4. Look at the site signed out.** Use a private window, so you're signed out.
- The home page: the studio's fonts are there from the first paint, with no flash of a plain font.
- **Classes**, then a class page.
- **Memberships**.
- **About** → **Gallery**: two rows of photos.

If an old picture shows, reload with Ctrl+F5.

**E5. Tell the testers** (Thomas, Gifford, Jennifer and Ashley) to register again. Then ask me to probe production signed out. I'll write each tester a short list of what changed against their points.

**E6. Tick the boxes** at the top of 15.1.

### Later — the real release on live Square

The steps are the same as above, with the differences below. Parts A and D are done once and stay done. Do L1 to L3 before release day, and L4 to L7 on the day.

**L1. The UI needs the live Square IDs** *(a code change, before the tag)*. The card form in the browser has to know the production app.
1. Open https://developer.squareup.com/apps and sign in, then open the studio's app.
2. At the top of the page, switch from **Sandbox** to **Production**.
3. **Credentials** (left sidebar): copy the **Application ID** (it starts `sq0idp-`). Also copy the **Production access token** into the password manager, since L4 needs it.
4. **Locations** (left sidebar): copy the studio's **Location ID**.
5. Send me the application ID and the location ID. Both are public, since every visitor's browser gets them. I'll fill in `ui/src/environments/environment.prod-square-live.ts` and point `angular.json`'s production build at it. You commit and push it like any other change.

**L2. Email to anyone: take SES out of its sandbox.** While SES is in the sandbox, it only delivers to verified addresses, so a new customer would never get their activation email.
1. In the AWS console (us-west-2), go to **SES** → **Account dashboard**. If it doesn't say *sandbox*, skip the rest of L2.
2. Click **Request production access** and fill in:
   - **Mail type:** Transactional
   - **Website URL:** `https://knottyyoga.com`
   - **Use case description:** account activation, password resets, and booking and payment receipts for a yoga studio's members, sent only to people who registered on the site
3. Submit. AWS usually answers within a day, by email and on the same page.

**L3. The domain** *(once, any time before release day)*. This makes https://knottyyoga.com reach the same CloudFront distribution.
1. **The certificate.**
   1. In the AWS console, switch the region picker to **US East (N. Virginia) us-east-1**. CloudFront only uses certificates from there.
   2. Go to **Certificate Manager** → **List certificates**. If one covers `knottyyoga.com` and `www.knottyyoga.com` and says **Issued**, skip to step 2.
   3. Otherwise, click **Request** → **Request a public certificate** → **Next**, and fill in:
      - **Fully qualified domain name:** `knottyyoga.com`. Then click **Add another name to this certificate** and add `www.knottyyoga.com`.
      - **Validation method:** DNS validation
      - **Key algorithm:** RSA 2048
   4. Click **Request**, then open the new certificate. Click **Create records in Route 53** → **Create records**.
   5. Wait 5–30 minutes until its status says **Issued**.
   6. Switch the region picker back to **us-west-2**.
2. **CloudFront answers to the domain.** Go to CloudFront → the distribution → **General** tab → **Settings** → **Edit**, and fill in:
   - **Alternate domain names (CNAMEs):** **Add item** `knottyyoga.com`, then **Add item** `www.knottyyoga.com`
   - **Custom SSL certificate:** the certificate from step 1

   Click **Save changes**, and wait until **Last modified** shows a date rather than *Deploying*.
3. **DNS points at CloudFront.** Go to **Route 53** → **Hosted zones** → `knottyyoga.com` → **Create record**, and fill in:
   - **Record name:** leave it blank
   - **Record type:** `A`
   - **Alias:** on
   - **Route traffic to:** **Alias to CloudFront distribution**, then pick `dv1tgxa9ok30f.cloudfront.net`

   Click **Create records**. Repeat with **Record name** `www`. Then make the same two again with **Record type** `AAAA`, since the distribution serves IPv6 too.
4. **Check**, from Git Bash, a few minutes later:
   ```bash
   curl -sS -m 10 https://knottyyoga.com/api/health; echo
   ```
   It prints the same `{"db":"ok",…}` as the `cloudfront.net` address.

**L4. Release day: Parts B and C again,** with these differences:
- **The tag:** `v1.0.0`, with the message `The real release on live Square`. Any tag name starts the release pipeline.
- **Tell the testers first** that their beta-2 accounts will go too.
- **C5:** paste the **production** Square access token from L1 as `SQUARE_TOKEN`, and change the `square_environment` line to:
  ```bash
  set_secret square_environment    production
  ```
- **C6 and C7:** the `HONUWARE_SHELL_URL` line is already there; C7 prints `1`. It can stay on the `cloudfront.net` address.

**L5. Switch the site to its domain** *(EC2, straight after C5, before C8)*. In the same session, so `set_secret` and `$TAG` still exist:
```bash
set_secret website_address       knottyyoga.com
set_secret website_address_login https://knottyyoga.com/
set_secret production_mode_on    true
```
- Three lines, each `Secret '…' set to '…'.`
- `website_address_login` needs the trailing `/`, since email links are written as that address followed by `verify?…`.
- Production mode ties the sign-in cookie and the allowed origin to `knottyyoga.com`. From then on, signing in works only at https://knottyyoga.com, not at the `cloudfront.net` address.

Then carry on with C8 to C10. In C10, use `https://knottyyoga.com/api/health`.

**L6. Part E again,** at https://knottyyoga.com. Then smoke-test with a real card:
1. Register a new account and activate it from the email.
2. Buy the cheapest item.
3. In the **Square Dashboard** (production), refund that payment.

**L7. Tell Google about the site.** Do this only now, so Google learns the real domain.
1. Open https://search.google.com/search-console and click **Add property** → **Domain** → `knottyyoga.com` → **Continue**.
2. Google shows a `TXT` record. Copy it.
3. In **Route 53** → **Hosted zones** → `knottyyoga.com` → **Create record**, fill in:
   - **Record name:** blank
   - **Record type:** `TXT`
   - **Value:** the copied text, in quotes
4. Click **Create records**, then click **Verify** in Search Console. It can take a few minutes.
5. In Search Console, open **Sitemaps** (left sidebar), enter `sitemap.xml`, and click **Submit**.

Check first that `https://knottyyoga.com/robots.txt` ends with `Sitemap: https://knottyyoga.com/sitemap.xml`. It names the domain once L5 has changed `website_address_login`.

---

# Cross-references

- [[Finishing website]]: the plan this follows; its OQ-43 (a failed password change) is closed by 8.3. D13 there (what a password reset ends) is why D6 keeps server sessions.
- [[Subscriptions- Recurring billing and card management]] §6.4 "Subscription Upgrades": the server half of Phase 3, built without a member-facing page. Proration was dropped there; OQ-2 asks again.
- [[Customer user scenarios]]: scenarios 12 (multi-seat subscription), 31–33 (upgrade, downgrade, reactivate) are what Phases 3–4 make reachable.
- [[Security Review]]: Phase 1 and 12.2 extend it; the CSRF design (8.x there) is kept, with `delete_item` moved off GET.
- [[Deploying to AWS]]: the reinstall Phase 15 uses (5.1 step 4), the CloudFront behaviours that 9.4, 9.7 and 9.8 change, and the RDS point-in-time backups that stand in for Manage Data's rollback (OQ-20).
- [[Tenant Theming and Branding]]: `site_info` and the runtime fonts that 9.2–9.4 change.
- [[Componentizing the frontend]] and [[Splitting the server up into components]]: where the honuware halves of 1.2, 4.5, 9.2, 11.3 and Phase 12 live.

---

# Open questions

*Mason's answers are kept as written. "→ Plan" says what changed; "→ Explained" answers a question you asked back. Anything still open has a default the plan is written against.*

### Still open

**OQ-7 — Mason's and Gifford's bios** *(10.10)*
- Thomas: lead with your own teaching and training, not Ana Forrest's name; Beth's is the model. He says Gifford's undersells him too.
- **Default:** wait for your text, and Gifford's. Claude doesn't invent experience.
- Paste them here when ready.
- → Plan: still waiting. They're seed text (10.10), so they can arrive any time before Phase 15's reinstall.
- → v0.3: still waiting, as you said. Nothing else depends on them.

**OQ-58 — None of your classes has a capacity** *(11.1, 11.8)*
- No class's **Default capacity** and no slot's **Capacity override** is set, on your database or a blank one. So nothing is ever "full", and anyone can plan any class.
- That hides three of Phase 11's numbers: the Business Overview's **Classes** figure and its two lists (11.1), and the **Open-Seat Heatmap** (11.8). Each measures planned seats against seats offered. They now say "Shown once a class has a capacity" (or **—**) instead of a misleading 0%. **Enrollment Trends** counts people, so it works without one (fixed 12/5).
- **Default:** leave the classes without capacities, and those three stay empty.
- Or give each class a capacity: the room's limit, or the most you'd teach at once? Tell me the numbers and I'll put them in the seed, so the reinstall (D8) has them; on the live site they're one field each under **Class Schedules**.

### Resolved 12/2/2026

*Your answers to v0.14.*

**OQ-55 — Remove on Sharing doesn't take them off a seat** *(4.6)*
- **Remove** on **Sharing** stops the sharing: you can't put them on anything new. A seat they already hold stays until you take them off it with the **✕** in **Seat Assignments**. It's also how today's **Purchase Sharing** works.
- So after Part E of *Testing Phase 4 locally*, someone you've "removed" can still book with your membership, until you clear their seat too.
- **Default:** as built, with the confirm saying so: "Stop sharing with Kit Williams? They keep any seat they hold now. You can ask again later." That's a one-line change.
- Or should **Remove** also take them off every seat you pay for (a small server change, with tests)?
- Mason- Let's go with the default.
- → Built in v0.15 (4.10). The confirm says it, word for word. Each kind of row now has its own confirm. A request or invitation that saved a seat says the seat is free again, and **Remove** on someone who shares with you says "You keep any seat you hold now." Part E checks the first.

**OQ-56 — An invitation can't be called off** *(4.6)*
- An **Invited** row on **Sharing** has no **Remove**, because the server has no way to cancel an invitation yet. It waits until someone registers with that address, and then it becomes a request they can decline.
- A mistyped address does no harm unless someone owns it. A right address you've changed your mind about still reaches them when they register.
- **Default:** leave it until someone asks. A cancel is about half a day: an endpoint, the button, and tests.
- Or add it before Phase 4 ships?
- Mason- We should be able to cancel a request. If someone mistypes an email, that should be recoverable.
- → Built in v0.15 (4.9, 4.10). An **Invited** row on **Sharing** has **Remove**, and the seat card has a **✕** on each saved seat. Either one cancels the invitation and frees the seat it saved. A request could already be withdrawn with **Remove**, and the card's **✕** does that too. Part D now mistypes an address and cancels it.

**OQ-57 — An account registered with capitals** *(4.3; honuware)*
- Sharing ignores capitals: it tries the address as typed, then lower-cased, and invitations are stored lower-cased. Accounts are different. Registration keeps the address as typed, and sign-in matches it exactly. That's honuware's code, not Phase 4's.
- So someone who registered as `Kit@Example.com` is found only if you type exactly that. Invite `kit@example.com`, and you get an invitation that never turns into a request, since they've already registered. Each seeded account is lower-case, so the walkthrough doesn't hit it.
- **Default:** fix it in honuware before Phase 15's reinstall: lower-case the address at registration and at sign-in, with tests. That's about half a day across the server and the library, and nothing needs migrating, since production is reinstalled (D8).
- Do it then, sooner, or leave it?
- Mason- email should not be case sensitive. Let's fix this to be lowercase normalized now.
- → Correction: the question was wrong. honuware's `people.email` is `CITEXT`, a type that compares without regard to capitals. Sign-in and every lookup already ignored them, and `Kit@Example.com` was found from `kit@example.com`. I described the code without checking the column's type.
- → Built in v0.15 (4.8) anyway, since you asked for lower-case storage. New and changed addresses are stored trimmed and lower-cased, and the migration `honuware/0004_lower_case_emails` lower-cases the ones already there. A booking's "for someone else" address is stored the same way. It's in `server_components`. You pushed it as `0512548` on 12/2, and both apps are pinned to it now.

### Resolved 12/1/2026

*Your answer to v0.12.*

**OQ-35 — Months are UTC months** *(2.3)*
- The planner, and the billing run before it, count months in UTC. In Pacific time, a month starts at 4 PM (5 PM in summer) on the last day of the month before. Bought at 6 PM on November 30, **Start today** charges December's full price. A membership "starting December 1" opens at 4 PM on November 30.
- The pages show their dates in UTC so they read "December 1", not "November 30".
- **Default:** leave it until the studio's time zone is a setting. The cost is a few evening hours of free access at each month's turn.
- Is that acceptable for now?
- Mason- This is probably acceptable but I also like the idea of a studio timezone that defaults to Pacific. Should we tackle that in a phase now?
- → Explained: the setting already exists. `default_studio_timezone` is seeded `America/Los_Angeles`, and the instructor digests read it. Only the membership code still counts UTC months, and the membership pages show their dates in UTC to match.
- → Plan: yes, as its own item: **3.6**, *Months in the studio's time zone*. It's written up, not built. It reaches the planner, signup, the billing run, five emails, the pages, and a migration that moves live memberships onto the studio's midnight. That's too much to fold into 3.5's email fix without asking.
- **Default:** build 3.6 next, before Phases 2 and 3 ship, so the first release with **Start today** and upgrades counts the studio's days (one to two days, with tests). Phase 4 starts after it.
- Build 3.6 next, or ship Phases 2 and 3 first and do it after?
- → v0.12: your Part H rerun hit this. At 10:46 PM on 11/30, **Start today** charged all of December, because in UTC it was already December 1. A member buying that evening would be charged the same way. 3.6 is what fixes it. Until then, Part H gives the evening rule up front.
- Mason (12/1), asking for 3.6 to be built: "Can we implement the remainin phase 3 items and instructions on how to manually test if your automated tests don't cover everything."
- → Built in v0.13 (3.6), before Phases 2 and 3 ship. Months now run midnight to midnight in `default_studio_timezone`, and a migration moves live memberships onto the studio's midnight. *Testing 3.6 locally* has the walkthrough, best run between 4 PM and midnight Pacific.

### Resolved 11/20/2026

*Your answers to v0.7 and v0.8. OQ-33 to OQ-47 came out of building Phase 2, and OQ-48 to OQ-54 out of Phase 3. OQ-35 was answered later, in Resolved 12/1/2026 above.*

**OQ-32 — Manage Products for someone who isn't an admin** *(1.1)*
- Building Phase 1 turned up about fifteen tables that Manage Products pages save but no permission grants. Among them are booking windows, instructors, the home page and About sections, and provider availability. 1.1 has the list.
- They work for admins, and today only admins use Manage Products. A non-admin given `manage_products`, such as a future Studio Manager, would see those pages refuse to save. Phase 1 didn't cause this, and it fixed the one page it would have broken (Class Schedules).
- Class Schedules is itself only half usable on `manage_products` alone. It lists a class's instances, schedules and slots through endpoints that require `manage_class_schedule` (`admin_class_instances_list.cpp:69`), so it shows "Failed to load class instances". The class and its requirements do save. But the Requirements card reads them through `GET /api/admin/class/<id>/requirements`, which also requires `manage_class_schedule` (`admin_class_requirements_list.cpp:64`). So the card shows "Failed to load requirements", and a group added there saves without ever appearing. Mason saw both banners on 11/19 while hand-testing Part C. The seeded Studio Manager role holds `manage_class_schedule` and not `manage_products`, so it never reaches the page through the Admin menu.
- **Default:** leave it until someone who isn't an admin needs Manage Products. Then grant every page's tables in one pass, with a test per page that signs in with only that permission and saves.
- The other way is to do that pass now, as part of Phase 11, which reworks Manage Products anyway (about half a day).
- Do you expect to give anyone `manage_products` without making them an admin before the final release?
- Mason- I'm not sure. Admin seems like a pretty big hammer though so we might need more granularity at some point but I think this is something we might want to tackle as needed and have a reason versus opening security holes theoretically.
- → Plan: as you say, grants when there's a reason. No pass now. When someone who isn't an admin needs Manage Products, each page's tables get their grants then, with a test per page that signs in with only that permission and saves.

**OQ-33 — Members can't start in a later month** *(2.3)*
- A member's **Subscribe** page offers **Start today** and **Start on December 1**. Later months are staff-only, on **Create Subscription**.
- **Default:** as built, since you described two choices (OQ-27).
- Should members keep a later-month choice?
- Mason- For users, I think that this is the right level of functionality.
- → Plan: as built. Nothing changes.

**OQ-34 — Staff lost the unticked "Prorate for remaining days"** *(2.3)*
- Before, unticking it charged the full price for a part month. **Start today** now always charges by the day. The nearest choice is **rest of this month free**, which charges a full month and runs to the end of next month.
- **Default:** gone.
- Do staff ever charge the full price for a part month?
- Mason- I can't think of a reason why this would be needed.
- → Plan: as built. Nothing changes.

**OQ-36 — Renewals still send two emails** *(2.4)*
- 2.4 made a signup send one email. A monthly renewal still sends the payment confirmation and the renewal notice.
- **Default:** leave it for Phase 3, which reworks the membership emails anyway.
- Fold the renewal into one email too, now or with Phase 3?
- Mason- Let's do it in phase 3. Which we are doing now since I didn't see this question until now...
- → Built in v0.9 as **3.5**: a renewal and a retry each send one email, the billing confirmation with the receipt. Building it also fixed the period's last day ("– December 31", not "– January 1") and the studio's name in both billing subjects. *Testing Phase 3 locally*, Part H, shows it.

**OQ-37 — A membership without a card can only start today** *(2.1, 2.3)*
- Staff can still create a membership with no card (cash, a comp), but only with **Start today**. Without a card, the other three choices are refused, since nothing could charge it on the 1st.
- **Default:** as built.
- Do staff set up cash-paid memberships that start later?
- Mason- I really don't want to deal with cash so I think that this is fine.
- → Plan: as built. Nothing changes.

**OQ-38 — Where "the same order twice" is checked** *(2.5)*
- The plan named `purchase_pay_card` and `cart_checkout`. The check is in `purchase_pay_card` only. The cart, checkout and the three booking pages all pay through it, so it covers every card payment.
- Orders paid entirely with store credit or a voucher aren't checked. Memberships use 2.2's warning instead.
- **Default:** as built.
- Should an order paid wholly with store credit ask too?
- Mason- Default is fine.
- → Plan: as built. An order paid wholly with store credit isn't asked.

**OQ-39 — Two separate bookings of the same service** *(2.5)* — *settled 11/20*
- **This OQ was wrong when written.** It said the check ignores booked times. The build compares them: each booking's session and person, as well as the products, variants and quantities. Booking a 60-minute massage, then another an hour earlier, goes straight through with no question.
- Mason found it hand-testing Part C, 11/20, and that's what he wants: "when I book massages I frequently book the next N".
- **What this means for the booking pages:** the question can't come up there. A taken massage time is no longer offered, and booking yourself into a class you're already in is refused as an overlap. The check matters for **Checkout** and **Shopping Cart**, for one-off products. The seed has none, so no hand test reaches it (*Testing Phase 2 locally*, Part C).
- Two tests added 11/20 pin it, one for a massage and one for a class. Before them, only "the same class for a friend" would have noticed the times being dropped from the check.
- Nothing to decide.

**OQ-40 — Staff payments skip the check** *(2.5)*
- Check-in walk-ins and the provider's upgrade charge send `confirm_duplicate: true`. At the desk, two charges in a row are usually two people, and a dialog would get in the way.
- **Default:** staff are never asked.
- Should staff be asked too?
- Mason- Default is good.
- → Plan: as built. Staff are never asked.

**OQ-41 — Changing a membership waits for Phase 3** *(2.2, 3.1)* — *settled 11/20 by Phase 3*
- Porting Phase 2's tests turned up four things in the change-membership path. Phase 2 doesn't touch that path, and none of the four is verified yet:
  - an upgrade credits the old tier's full price, whatever was paid. A prorated first month is over-credited.
  - a failed upgrade charge can shorten the member's access
  - the first month after a downgrade may never be billed
  - after a downgrade, the membership summary (2.2) lists the old and the new membership until the old one ends. So the D2 warning shows "Gold and Silver".
- **Default:** 3.1 verifies each with a test first, then fixes it.
- OK to leave them until Phase 3?
- → Phase 3: all four were real, and all four are fixed, each with a test (3.1's *As built*):
  - **Over-credit:** an upgrade now charges the price difference for the days left, by the same day count as **Start today**. Nothing is credited, so nothing can be over-credited (`ChangeProductUpgradeChargesTheProratedDifferenceFirst`, `…ProratesOnThe1stThe15thAndTheLastDay`).
  - **A failed charge:** the charge comes first, and a decline changes nothing (`ChangeProductDeclinedUpgradeLeavesEverythingIntact`, and the endpoint's `ChangeProductDeclinedUpgradeChangesNothing`).
  - **The skipped first month:** a downgrade's new tier waits as its own membership, and the billing run charges it on the 1st like a renewal (`ChangeProductSwitchCarriesSeatsThroughTheBillingRun`).
  - **"Gold and Silver":** the summary folds the waiting tier into the membership it replaces (`SubscriptionsTest.GetCurrentPaidByPersonFoldsAScheduledChangeIntoTheOldOne`). A member has one membership, with "Changing to Silver from Dec 1".
- Nothing to decide.

**OQ-42 — Cancelling a membership that hasn't started** *(2.3)*
- A **Start on December 1** membership cancelled before the 1st ends at once, and nothing is ever charged. It has no paid time to run out, so it doesn't read "ends December 1".
- **Default:** as built.
- Say if it should stay listed until the 1st.
- Mason- Default is fine.
- → Plan: as built.

**OQ-43 — Prices show cents** *(2.3, 2.6)*
- The plan's examples say "$160". The pages use the app's usual money format, so they show "$160.00" and "$74.67".
- **Default:** cents everywhere, matching the rest of the site.
- Should whole dollars drop the cents?
- Mason- Default is good.
- → Plan: as built.

**OQ-44 — A cart paid partly by store credit, partly by card** *(2.9)*
- The plan wanted a cancel to refund the store credit first, as credit, and then the card. `RefundBookingShare` refunds the booking's share against the purchase's first payment only. The total is still capped at what was paid, so it can never refund too much.
- **Default:** leave it. The testers' carts were all paid by card. 10.13 reworks refunds next.
- Fix it now, or with 10.13?
- Mason- We can wait until 8.13 *(now 10.13)*
- → Plan: 10.13 gains the item: a cancel refunds a cart's store-credit part first, as credit, then the card.

**OQ-45 — Bookings from before carts named their line** *(2.9)*
- A booking made before bookings recorded their cart line shares the whole purchase with the other bookings on it, evenly. The Phase 15 reinstall removes every such booking.
- **Default:** as built.
- Nothing to decide unless you want those old bookings fixed by hand.
- Mason- Default is fine.
- → Plan: as built.

**OQ-46 — The two-at-once signup test** *(2.2)*
- The plan asked for a test with two simultaneous first signups. Each test runs inside one transaction that's rolled back at the end, on one connection, so a second connection can't see its rows.
- The test checks the lock instead: during a signup, the person's row is held `FOR UPDATE`. A true two-connection test needs committed rows in a scratch database (about half a day).
- **Default:** write it with 9.6, which raises the connection count and makes the race possible.
- OK to wait for 9.6?
- Mason- Let's wait until 7.6 *(now 9.6)*
- → Plan: 9.6 gains the item: the two-connection signup test, on committed rows in a scratch database.

**OQ-47 — Cancel in "Buy it again?" leaves the new order pending** *(2.6)*
- On checkout and the cart, **Cancel** asks the server to cancel the new, unpaid order. There's no such endpoint: `cancelPurchase` in the UI calls `/api/purchase_cancel`, which the server has never had. The order stays **Pending** in **My Purchases**, with nothing charged.
- On the booking pages, **Cancel** leaves the booking unpaid, as a declined card does, and says "Nothing was charged".
- A cart that holds a booking is worse off. `cart_checkout` writes its bookings as confirmed, and its service sessions as scheduled, before anything is paid. `PurchaseHelper::CancelPurchase` only changes the order's status. So even with a cancel route, a cancelled cart would keep its time slots, and an unpaid one keeps them today. Opening **Shopping Cart** again without the order in the URL (after a decline, say) makes a second unpaid order with its own bookings.
- **Default:** leave it until 10.13, which reworks cancels and refunds. A pending order charges nothing, and the Phase 15 reinstall clears the testers'.
- The other way is now: a member-side cancel for your own unpaid order that also releases its bookings and sessions, and a cart that finds your unpaid order before making another (about a day, with tests). Now, or with 10.13?
- Mason- Let's go with the default.
- → Plan: 10.13 gains the item: cancelling your own unpaid order, which releases its bookings and time slots, and a cart that pays your unpaid order instead of making another.

**OQ-48 — Someone seated after a switch to fewer seats is booked** *(3.1)*
- Kit switches Gold Couple's to Gold on the 1st and names Ann to come off. Before the 1st, Kit takes Ann's seat away on **Seat Assignments** and gives it to Bri. Bri wasn't named, so on the 1st the carry-over seats Kit first, then fills what's left in order. Gold has one seat, so Bri is dropped, with no email.
- **Default:** leave it. It takes changing your mind twice inside one month. Phase 4 reworks the seat card and can refuse a new seat while a switch to fewer seats waits.
- Should that refusal come now?
- Mason- Go with default.
- → Plan: 4.3 gains the item: no new seat while a switch to fewer seats waits (`SWITCH_WAITING`), and 4.6's seat card says why.

**OQ-49 — Staff can't refund a membership while a change waits** *(3.1)*
- A membership with a switch waiting reads `cancelled` (it ends at period end), and **Cancel with Prorated Refund** on the admin page accepts only active or past-due ones. Staff can still refund the payment itself, or the member can call the switch off first.
- **Default:** leave it until someone needs it.
- Should the admin refund call off the waiting change itself, as the member's cancel does?
- Mason- Default
- → Plan: as built. Staff refund the payment, or the member calls the switch off first.

**OQ-50 — The first charge of a switch is declined** *(3.1)*
- On the 1st the waiting tier is charged like a renewal. If it's declined, it goes past due and gets the usual grace days, and the old month's seats keep their access through them. That includes the person who was named to come off.
- **Default:** as built (`ChangeProductSwitchFirstChargeDeclinedKeepsTheOldMonthThroughGrace`). Taking them off on the 1st, paid or not, would need its own rule in the billing run.
- Is a few days' grace for them acceptable?
- Mason- Default
- → Plan: as built.

**OQ-51 — "Try an intro workshop" opens every event** *(3.3, 5.1)*
- The link on My Membership opens **Upcoming Events**, since there's no intro-only view yet. 5.1 adds it, and the link then points there.
- **Default:** 5.1 fixes it. Nothing to decide.
- Mason- Why are you asking me something already decided. Please resolve this.
- → Resolved: you're right, it was already decided and shouldn't have been asked. 5.1's list of intro-workshop links now names My Membership's, so it's a checkbox there, not a question here.

**OQ-52 — Other shared purchases left My Membership** *(3.3)*
- The old page listed everything shared with you: memberships, and also class packs and the like, under **Shared With Me**. The new **Shared with you** lists memberships only, with the payer's name, since this page is about membership.
- A shared class pack still works, and still shows in **Purchase History**. It's just no longer on this page.
- **Default:** as built. Phase 4's **Sharing** page is the natural home for the rest.
- Should the others come back here meanwhile?
- Mason- Default
- → Plan: 4.6 gains the item: **Sharing** lists everything shared with you, class packs included, with the payer's name.

**OQ-53 — The seat email and the page date the same end differently** *(3.1, 3.3)*
- The page marks a seat coming off with its **last day**: "until Nov 30, 2026". The email to that person gives the **first day without it**: "Your seat on … ends December 1, 2026". The payer's email says "Coming off on December 1, 2026", matching the confirm's "Choose who comes off on Dec 1, 2026".
- Both are true, but "ends on December 1" can read as "through December 1".
- **Default:** leave it until 10.12 reworks the emails. Then the seat email says "Your seat ends after November 30".
- Or fix the wording now (a small server change)?
- Mason- Default
- → Plan: 10.12 gains the item: the seat email says "ends after November 30, 2026".

**OQ-54 — Staff can only upgrade from the admin page** *(3.2)*
- The admin subscription page's **Upgrade Subscription** still lists only the dearer tiers. The server takes any tier now, and a cheaper one waits for the period end, as for members. A change to fewer seats from there gets the server's "choose who comes off" message, since the page can't ask.
- **Default:** leave it for Phase 11, which reworks Manage Products. Staff can change a member's tier by signing in as them, or the member can.
- Should staff get the member's full **Change membership** panel now?
- Mason- Default
- → Plan: new **11.9**: the admin page gets the member's **Change membership** panel, shared rather than copied.

### Resolved 11/17/2026, fourth round

*Your answer to v0.4.*

**OQ-31 — The cancellation policy** *(10.13, Ashley)*
- Ashley asked for a link to the cancellation policy from the cancel warning. There's nothing to link to yet:
  - No policy exists, so every cancellation refunds in full, even an hour before a massage (F24).
  - The warning says "Cancellation policy applies" anyway.
- **What a policy is in the data:** a name, a description, and refund windows such as "100% if cancelled 24 or more hours before, 0% after". Each product names its policy. Class bookings are already non-refundable (P-6), and a cancellation by the studio always refunds in full.
- **Default:** my proposal below. These are your business terms, so edit them freely.
  - **Massage and other services:** a full refund up to 24 hours before, and none after.
    - Description: "Your provider sets this time aside for you. Cancel at least 24 hours ahead for a full refund."
  - **Workshops and events:** a full refund up to 7 days before, half up to 48 hours before, and none after.
    - Description: "Workshops are planned around who's coming. Cancel a week ahead for a full refund."
  - The refund goes back to the card, or to store credit if the person ticks it, as today.
- **Say "use the default", or write your windows and descriptions here.** Nothing ships with a policy you haven't seen.
- Mason- These are just the initial things populated in the data, correct? It isn't hardcoded and I can go into product definitions for any of these and alter them in the products page, correct? I don't want hardcoded policy.
- → Explained: yes, with one exception in today's code, which the plan now removes.
  - **The policies are database rows.** A policy is a `cancellation_policies` row (name, description) with `cancellation_policy_windows` rows (hours before, refund percent). The cancel reads them when it happens (`refund_helper.cpp:51-85`). The seed writes the starting rows once at install (D8), and `--migrate` never rewrites them, so your edits stay.
  - **Which policy a product uses:** you can change it today, on the product's page in **Manage Products**, in the **Cancellation Policy** dropdown (`product-detail.component.html:105`). Its first choice is "No policy (full refund always)".
  - **A policy's own windows and wording:** today only Manage Data can edit them. 10.13 adds a **Cancellation Policies** page under Manage Products.
  - **A change applies to the next cancellation,** including bookings made before you changed it, because the cancel reads the windows at that moment.
  - **The exception: class bookings.** Their no-refund rule (P-6) is code, not data: `booking_helper.cpp:900-911` skips the refund for any session that belongs to a class, whatever its product's policy says. The pages also carry fixed sentences about it:
    - "Class bookings are non-refundable…" (`my-events.component.ts:248-253`, `:358-361`)
    - "Series purchases are non-refundable…" (`series-booking.component.html:76`, `class-detail.component.html:151`)
    - "Cancellation policy applies…" on the service booking page (`service-booking.component.ts:422-426`)
  - **Two rules stay in code, because they aren't policy:** a cancellation by the studio refunds in full, and so does leaving a waitlist, since there was never a seat.
- → Plan: 10.13 now makes every policy data.
  - The seed writes the two defaults above, plus a third, **Class bookings**: no refund at any time, with a description that points to the studio and its vouchers.
  - The P-6 branch is deleted. Classes refund nothing because their products use that row. Switch a class product to another policy and it refunds by that one; a test proves it.
  - Every page that describes a policy builds its text from the rows.
  - To start with different numbers, write them here before Phase 15's reinstall. After that, change them on the **Cancellation Policies** page.
  - Mason- Okay, this plan sounds good to me then.
- → Plan: confirmed. 10.13 is marked decided, and the seed writes the three policies above.

### Resolved 11/17/2026, third round

*Your answer to v0.3.*

**OQ-22 — One font address** *(9.4, D7)*
- The fonts are fetched twice: the fixed weights in `index.html`, then the seeded variable weights (`wght@100..900`) after start-up.
- **Default (v0.3):** option D below: the server fills in the page head from the database. v0.2's default was A.
- **Alternative:** drop the `index.html` fonts and rely on the runtime ones from the cached site config (9.3).
- Mason- What are the pros and cons of the two options?
- → Explained: the site's fonts (Roboto and Barlow) come from Google Fonts.
  - `index.html` links one Google address in its head.
  - After the app starts, the site config links a *different* address for the same fonts. That config comes from the database, so a studio can change fonts in **Site Theme**.
  - The browser downloads both, which is Thomas's "fonts start late".
  - **Option A (default): `index.html` uses the same address as the database.**
    - Pro: the download starts in the first few milliseconds, before any JavaScript, so text draws in the right font sooner and doesn't jump. The second link is then a cache hit, not a download.
    - Con: the address is written into `index.html` when the site is built. If you change fonts in **Site Theme**, visitors download the old fonts first (wasted, not broken) until the next deploy updates `index.html`. A test catches the seed and `index.html` drifting apart.
  - **Option B: drop the fonts from `index.html` and load only the database's.**
    - Pro: one source of truth, and a font change in **Site Theme** is the only download.
    - Con: on a first visit the fonts start only after the app has booted and fetched the site config. 9.3 caches the config, so repeat visits are quicker, but they still wait for the JavaScript. Text appears in a fallback font and then swaps: the flash Thomas noticed.
  - **Recommendation: A.** Fonts change rarely, and first paint happens on every visit.
  - Mason- I'm on the fence about this. I want this to be a generic server and want this to be configurable. Is there a way to let users change these fonts in the database but have something get updated so that first paint is fast? Maybe index.html could be generated based on something that gets updated by the timer process?
- → Explained (v0.3): yes. The timer can do it, but there's a better way that needs no timer.
  - **Why it's hard today.** `index.html` is a static file on S3, written by the UI deploy. CloudFront sends that same file to every visitor of every site. The fonts are in the database, so only code that reads the database can put them in the page head: either when the page is requested, or by rewriting the file whenever they change.
  - **Option C: the timer process rewrites `index.html` on S3** when the fonts change.
    - Pro: the page stays a static file, so first paint is as fast as A.
    - Con: the server box would need permission to write the UI bucket and invalidate CloudFront, as CI's deploy key does today.
    - Con: every UI deploy overwrites the file with the build's version, so the timer has to notice and redo it. Until it does, visitors get the build's fonts.
    - Con: there's one `index.html` for the whole distribution, so two studios on one deployment can't each have their own.
  - **Option D (new default): the C++ server fills in the page head when a page is requested,** and caches it (9.4).
    - The UI build's `index.html` becomes a template with one marked block in its head. The server keeps a copy, refreshed within a minute of a UI deploy.
    - For each page address, it fills in the site's font links, title, description and theme colour from the database. Its cache lasts 60 seconds and is cleared when Site Theme saves. With CloudFront's own minute (next point), a font change shows within a minute, with no deploy and no timer.
    - CloudFront keeps each filled-in page for 60 seconds too, so most visits never reach the server. If the server is down, CloudFront keeps serving the last good copy for a day.
    - Pros:
      - fully configurable from the database
      - per site, which fits honuware's many-studios model
      - first paint about as fast as A, since CloudFront caches the page
      - **it also fixes link previews.** The same block carries each page's own title, description and preview image, which Slack, Messages and Facebook read from the HTML. That's the correction to 13.1 (see the v0.3 revision notes).
    - Cons:
      - it's the largest item in Phase 9, about twice the size of 9.8
      - every page address now goes through the server, though cached, instead of straight from S3
      - a CloudFront change, made in a set order at release (Phase 15)
  - **A middle way, if D is more than you want now:** A, plus a few lines of script in `index.html` that remember the last font address in the browser and apply it before anything else loads. Repeat visitors then get a changed font at first paint. Only a first visit after a change sees the swap. Link previews stay generic.
  - **Recommendation: D.** It's the only option that is generic, per site and fast all at once, and it does 13.1's job too. The plan is written against it (9.4, 9.7, 13.1, Phase 15), and option A stays in 9.4 as a one-item fallback.
  - **Say D, A, or the middle way.**
  - Mason- Let's go with D.
- → Plan: 9.4 as written, now marked decided. Option A's fallback lines are gone from 9.4, 9.7 and 11.1. 9.4 keeps its order of release with the CloudFront change (Phase 15), and its own undo: point the default behaviour back at S3.

### Resolved 11/17/2026, second round

*Your second round, in number order.*

**OQ-9 — New copy you need to write or approve** *(5.2, 5.3, 8.4)*
- The new-student FAQ: physical requirements, what to wear and not wear, what to bring.
- Mason- Knotty Yoga is physically rigorous and students should be passably fit, free of substantial injury, and excessive extra weight will make classes challenging and hard to keep up with the group. Contact us for suggestions of one on one training if you do not meet this criteria. You do not need a yoga mat as we have padded, nice traction floors. Please wear fitted gym clothes that are not baggy to avoid getting caught in equipment. Generally tights, leggings, or sweat pants are good (preferably grippy cotton) and a fitted tshirt or tank top. Guys wear tight underwear that keeps things snug. No watches, metal, zippers, or jewelry. Water bottles strongly encouraged.
- Longer Silver and Gold descriptions.
- Mason-
	- Silver- This is our introductory option that features a selection of our more beginner friendly and accessible options. I would start here until instructors suggest you move on to gold and you feel ready. Part of doing acrobatics is learning terminology, body positions, and learning to move and organize yourself in a new way. These classes are foundational for things like aerial, partner acro, and handstand training.
	- Gold- These are more advanced classes that also feature elements from circus acrobatics. This tier also includes some specialty classes for handstands, aerial, and partner acrobatics.
- A line on each beginner class saying it prepares you for the others.
- **Default:** Claude drafts each from your class descriptions and the About page, marked **DRAFT** here for you to edit. Nothing ships until you've approved it.
- → Plan:
  - **The FAQ** is in 5.3 as a DRAFT under three headings: *Is Knotty Yoga right for me?*, *What to wear* and *What to bring*.
    - Every point you made is kept. The changes are punctuation, "Men:" for "Guys", and one softer phrase for a page strangers read first: "carrying a lot of extra weight makes classes hard to keep up with", for "excessive extra weight will make classes challenging".
    - **Say "approved", or "use mine as written".**
  - **Silver and Gold** are in 5.2, with light punctuation edits.
  - **"Prepares you for" in the descriptions:** no new copy is needed. The class page's **Leads to** line, built from your OQ-23 pairs, says it on every class that prepares for another. Beginner Partner Acro's description already says it leads to Intermediate. Say if you still want a sentence in the descriptions.
  - Mason- Approved
- → Plan: 5.2 and 5.3 use the text as written here, without the DRAFT mark. No sentence is added to the class descriptions; the **Leads to** line does that job (8.4).

**OQ-14 — See the subscribe page before signing in** *(5.2, Gifford)*
- **Default:** yes. A visitor sees the tier, price, start month and first charge, and signs in or registers at **Subscribe**, coming back to the same page.
- **Alternative:** keep sign-in first.
- Mason- I don't fully understand this item. Can you explain it more fully and what I am choosing between?
- → Explained:
  - **Today:** on **Memberships**, a visitor who isn't signed in presses **Subscribe** on a card and lands on **Log In**, because the subscribe page requires sign-in (`shop.routes.ts:20`). Someone with no account then registers. Registration loses where they were going (F11), so they end up on the home page with no membership.
  - **What they never saw:** the subscribe page is where the money details are. It shows the start month you pick, what you pay today (part of this month), and the monthly charge after that.
  - **Gifford's point:** show those details *before* asking someone to make an account, the way an airline shows the fare before you log in.
  - **Option A (default): show the page first.**
    - A visitor sees the tier, the start month, today's charge and the monthly charge.
    - Where the card form would be, they see **Sign in or create an account to continue**. After either, they come back to the same page with their choices kept.
    - It's small: the route's sign-in guard comes off, the page hides the card form when signed out, and its price preview must answer signed out (to verify).
  - **Option B: keep sign-in first.** Registration would still return to the subscribe page, because 4.5 fixes that either way.
  - **Recommendation: A.** Every screen before the price is a place where people leave (Thomas's funnel point).
  - Mason- Let's go with A
- → Plan: 5.2, as option A describes. The amounts on the signed-out page come from 2.3's new `start_options`, which answers signed out, so v0.2's "to verify" is settled.

**OQ-15 — One / Two / Family** *(5.2, Thomas)*
- **Default:** a toggle over the cards, starting on **One**, with "Couples save $X a person each month" on **Two** and **Family**.
- **Alternative:** keep all five cards on show, adding only the saving line.
- So there would just be a gold and silver option but have a Single, Couples, and Family options as what? Radio controls or separate buttons for each option that list the savings?
- → Explained: yes, two tiers (Silver and Gold) with the sizes as a choice. There are five membership products today, shown as five cards side by side:
  - Silver $160
  - Silver Couple's $240
  - Gold $200
  - Gold Couple's $300
  - Gold Family $400 (three people)

  Thomas's idea is to ask "how many people?" so the page shows fewer choices and can say out loud that the bigger sizes save money. There are three ways to lay it out.
  - **A (default): radio buttons inside each card.** Silver's card lists its two sizes and Gold's lists three, each with its price and the saving per person. You pick one and press **Subscribe**. Every price is visible at once, and nothing changes elsewhere on the page when you pick.

    ```
    ┌ Silver ───────────────────────┐  ┌ Gold ─────────────────────────┐
    │ Beginner-friendly classes     │  │ Every class on the schedule   │
    │                               │  │                               │
    │ ● Just me      $160/month     │  │ ● Just me      $200/month     │
    │ ○ Couple       $240/month     │  │ ○ Couple       $300/month     │
    │     $120 each · save $40 each │  │     $150 each · save $50 each │
    │                               │  │ ○ Family (3)   $400/month     │
    │                               │  │     $133 each · save $67 each │
    │                               │  │                               │
    │        [ Subscribe ]          │  │        [ Subscribe ]          │
    └───────────────────────────────┘  └───────────────────────────────┘
    ```

  - **B: one set of buttons above both cards.** Three joined buttons, **Just me | Couple | Family**, with one selected. Picking one changes the price on both cards, and the saving shows under the buttons. It's tidier, but you only see one size's prices at a time, and Silver has to say "Not offered for families" under Family.

    ```
              [ Just me |▐ Couple ▌| Family ]
          Couples save up to $50 a person each month

    ┌ Silver ──────────────┐  ┌ Gold ────────────────┐
    │ $240/month for two   │  │ $300/month for two   │
    │ $120 each            │  │ $150 each            │
    │    [ Subscribe ]     │  │    [ Subscribe ]     │
    └──────────────────────┘  └──────────────────────┘
    ```

  - **C: keep the five cards,** and add the saving line to the three shared ones.
  - **Recommendation: A.** It does what Thomas asked (fewer cards, the discount said out loud) without hiding any price.
  - Mason- Let's go with A
- → Plan: 5.2, as the sketch shows.

**OQ-19 — Product categories** *(11.7)*
- **Default:** group by the existing **kind** (Memberships, Classes & drop-ins, Events & workshops, Services), plus a search box. No new column.
- **Alternative:** a free category field you fill in for each product.
- Mason- I really don't understand the issue being addressed here. Can you let me know what your asking and why?
- → Explained: Gifford wrote, under *Admin > Manage Products*: "Categorize the products so that it's easier to manage the big collection of products." That can mean two different things:
  1. **The grid of tiles on Manage Products** (32 of them). That's the same point as Thomas's "gigantic grid", and 11.2's groups, which you approved, answer it.
  2. **The Products list** (**Manage Products** ▸ **Products**), every item you sell in one list. It holds eight seeded products today, and each new workshop or event adds one.
  - v0.1 read it as 2. It proposed sectioning that list by the kind each product already has (Memberships, Classes & drop-ins, Events & workshops, Services) plus a search box; the alternative was a category field you'd fill in yourself.
  - **Default now: reading 1.** 11.2 covers it, so 11.7 builds nothing. With eight products, the list isn't big yet.
  - Say if you'd still like the Products list sectioned (a small change), or ask Gifford which he meant.
  - Mason- Let's go with the default.
- → Plan: 11.7 builds nothing.

**OQ-20 — How far "restore" goes** *(Phase 12)*
- **Default:** every change made through Manage Data (and the pages that use the same generic endpoints) is recorded and can be restored one row at a time. Changes made by dedicated pages (subscriptions, bookings, payments) aren't, since they have their own records.
- **Alternative:** record those too: larger, and touches every helper.
- Mason- Can you explain what the issue we are trying to resolve here is? I'm on the fence about Manage Data. I feel like it started out as a way to manually create items in the database before we added bespoke UI to things. Now it is more of diagnostic / developer access tool. It's kind of beyond admin. Would it maybe make more sense to add a special permission for it? I think those same endpoints that they UI hits might be used for other features in the UI? How expensive is doing this rollback feature?
- → Explained:
  - **The issue.** Thomas, as an admin, could open Manage Data and edit any row of any table, with no explanation of the columns and no undo. A wrong edit (a price, a class's required permission, a foreign key) breaks the site and leaves no record of what the value was. He suggested help text, foreign-key previews, and history with rollback. v0.1 planned all three (its 12.1–12.4).
  - **Your instinct matches the code.** Manage Data began as the way to create rows before the dedicated pages existed. Today every workflow has its own page, so Manage Data is a developer's tool. The cheapest fix for "risky" is to let fewer people reach it.
  - **Do other pages use the same endpoints? Yes.** About twenty Manage Products pages call the generic add/update/delete endpoints. Among them: Products, Pricing Overview, Membership Tiers, Class Schedules, Instructors, Locations, Page Content and the event editors. No member page does.
    - So the endpoints stay. What changes is who can open the Manage Data *page*, and the schema behind it.
    - Separately, Phase 1 makes the endpoints check the caller's grants.
  - **What rollback would cost.** There are three pieces:
    - a change log that the four generic writes fill, in the same transaction
    - a history endpoint and a list on the page
    - a restore that writes the old row back

    The log on its own is modest. Restore is where the work is: putting back a deleted row with its old id, refusing when a foreign key no longer matches, and being able to undo a restore. With tests, the whole thing is roughly the size of the sharing rework (4.1–4.4). It would also record the twenty pages' edits, which is a plus, but it's a lot of work for a tool only you use.
  - **Default now:** a **Developer** role with its own `manage_data` permission, given only to you, plus a warning banner (12.1). The help text, previews, table list and history move to 12.3, deferred.
  - **Say if you'd rather build the history anyway.** It goes back in as 12.3's last item, at the size above.
  - Mason- I think we should do the developer role. Do you think this is a good idea or that we should do the rollback functionality? It seems like a lot of work for something kind of obscure.
- → Plan, and my view: **the Developer role, and no rollback.**
  - **The role is the right fix.** The problem Thomas hit is that any admin can reach a raw editor with no undo. 12.1 takes that editor away from everyone but you.
  - **Rollback isn't worth building now:**
    - After 12.1 you're the only person who can make the edits it would undo.
    - **The disaster case is already covered.** RDS keeps seven days of point-in-time backups, and the restore drill passed on 9/25 and 10/3 (Deploying to AWS, runbook §6a).
      - It's clumsy: you restore a copy of the database to just before the mistake, then copy the old rows back.
      - It's there, though, and it covers every table, not just the ones Manage Data writes.
    - **"Who changed this price, and when?"** If you ever want that, it belongs on the twenty Manage Products pages staff actually use. 12.3's change log would cover those too, and nothing in 12.1 needs redoing to add it later.
  - Phase 12 is no longer marked as a default. 12.3 stays deferred.

**OQ-21 — Server-rendered pages** *(Phase 13)*
- **Default:** titles, descriptions, link-preview tags and a sitemap now (13.1). Full server rendering becomes its own plan, if you want it after seeing 7's speed work.
- **Alternative:** plan server rendering now.
- Wasn't the server side rendering also for SEO? Would it make sense to possibly have an image cache in memory for the home page photos, gallery, and generally images that are there for every user versus the dynamically generated ones per user? I imagine there are C++ libraries for caches that do some kind of LRU removal.
- → Explained:
  - **Yes, server rendering is mostly for search engines and link previews,** plus a faster first paint. Today the server sends an empty page and the browser builds it with JavaScript.
    - Google and Bing run the JavaScript, though Google can take days to come back and render it.
    - Most other crawlers read only the HTML. So do the previews that Messages, Slack and Facebook draw for a shared link. They see a blank page titled "Knotty Yoga".
  - **13.1 (the default, small).** Each public page gets its own title, description and preview image in the page head, and the site gets a sitemap. That fixes link previews and gives every crawler something to read. It doesn't put the page's body text into the HTML.
  - **Full server rendering (large).** Angular runs on a Node server next to the C++ one. CloudFront sends page requests to Node, which calls the C++ API and returns finished HTML.
    - That's a second server to deploy, watch and keep in step, and every page has to be checked for browser-only code.
    - It's worth a plan of its own once 13.1 and Phase 9's speed work are in and you can see what's still missing. Google Search Console shows what Google actually indexed.
  - **The image cache: yes, but the best place for it is CloudFront, not the C++ server.**
    - Today every photo request goes through CloudFront to the server, because the `/api/*` behaviour caches nothing (F20). The server answers `no-cache` with an ETag, so a repeat view is still a round trip, and a first view is a database read.
    - If the public photos (home page, gallery, classes, instructors) get an address that changes whenever the photo changes, CloudFront can keep them at its edge for a year. The server never sees a repeat request, and a replaced photo shows at once because its address is new. People's own photos stay uncached. That's new item **9.8**.
    - An in-memory LRU cache in the server would save only the database read, and each server would have its own copy. It's the fallback if 9.1 shows that first views are slow.
  - **Default:** 13.1 and 9.8 now, with server rendering as its own plan later. Say if you want that plan written now instead.
  - Mason- Let's go with the default. Is the cloudfront image cache thing going to get a work item?
- → Plan: **yes, 9.8 is that work item.**
  - Public photos get an address that changes whenever the photo does, and CloudFront keeps them at its edge for a year.
  - The CloudFront behaviour for it is yours to add in the console, from steps written when 9.8 is built, before the UI goes out (Phase 15).
  - 13.2 records server rendering as a later, separate plan.
  - **One correction:** I wrote that 13.1's tags fix link previews. They do only once they're in the HTML the server sends, which OQ-22's new option D does.

**OQ-27 — Subscribing for a later month** *(2.3)*
- Today it's free that month (F4).
- **Default:** charge on the 1st of that month, as the page says, with nothing granted before then.
- **Alternative:** charge now for that month.
- Mason- I don't understand this. What is free today?
- → Explained: the subscribe page lets you pick when the membership starts, this month or a later one. Say it's November 16 and you pick **December**.
  - **What the page says:** you'll be charged on December 1.
  - **What actually happens:** nothing is charged when you subscribe, and you get December's access at $0. The first charge is on **January 1**. Nobody ever pays for December, so it's a free month (F4, `subscription_helper.cpp:289-314`).
  - **Option A (default): charge on December 1.**
    - Nothing is charged today, and nothing is granted until December. On the 1st the billing run charges the month and grants it, like any renewal. That's what the page already promises.
    - If the card fails on the 1st, the membership goes past due, as a failed renewal does.
    - Cancelling before the 1st costs nothing.
  - **Option B: charge for December today.**
    - The card is tested while the person is still on the page.
    - But they pay two weeks before they can use it, and cancelling before December means a refund.
  - Either way December stops being free. **Recommendation: A.**
  - Mason- I'd like a way to be able to have the option to have staff create a membership that they pay now for the next month but the rest of the current month is thrown in for free. But this is something that needs to be done by staff. For users, I would like them to be able to sign up for a membership and have the option to have the billing and membership become active the next month but also have the option to make a pro rated payment for the current month and then have full month billing start for the next month.
- → Plan: 2.3 is rewritten around named **start choices**. The server works out the dates and the amount from the choice; the page no longer sends dates.
  - **Members** get your two:
    - **Start today:** the rest of this month, by the day, now; then the full price on the 1st of each month.
    - **Start on December 1:** nothing now; access and the first full charge both start on the 1st, through the billing run.
  - **Staff, on Create Subscription,** get both of those, plus:
    - **Start today, rest of this month free:** next month's full price charged now, and access from today.
    - **Start on the 1st of a later month.**
  - **Your staff option half exists already.** **Create Subscription** has an **Include this month free** box, but with it nothing is charged until the 1st. 2.3 makes it charge now, as you described.
  - **Found while checking this (P13):** a member who picks the current month today pays the whole month's price, even on the 28th. **Start today** fixes that.
  - **One preview endpoint** (`start_options`) shows the same numbers that checkout will charge, signed in or out (OQ-14).
  - **Two calls I made that you should check:**
    - Members lose the later months, since you described two choices.
    - The staff page loses **Prorate for remaining days** unticked, which charged the full price for a part month.

    Say if either should stay.
    - Mason- I don't want the staff page to lose any options. I want staff to be able to choose between subscribe next month and get this month free OR prorate. Regardless, I don't want users to just get December for free. In general, I like that users can choose between prorating the rest of this month or starting next month.

**OQ-30 — Database connections per site** *(9.6)*
- **Default:** 4, so four requests run at once. The t3.small and the RDS instance have room; to confirm against RDS's connection limit.
- **Alternative:** 2.
- Mason- Can you explain the pros and cons of each choice. You haven't given me a lot to make a decision here :)
- → Explained: the server keeps a few open connections to the database, called the pool. Each request borrows one for as long as it runs.
  - **Today** every site has **one**. So the server answers one request at a time per site, and the browser queues its requests so it never sends two at once (F13). A page that needs three calls, as the calendar does, waits for all three one after another.
  - **What a bigger pool buys.** Requests run side by side. The calendar's three calls overlap, and so do the start-up calls, so a page waits for its slowest call instead of the sum of all of them. Two visitors stop waiting on each other, too.
  - **What it costs.**
    - *Database memory.* Each connection is a Postgres process using a few MB. The RDS `db.t3.micro` (1 GB) allows on the order of 80 connections, so one site at 4 is a small share.
    - *Correctness.* With one connection, two requests from the same person can never overlap, and that hides races such as a double-tapped **Subscribe**. With more, they can. So 2.2's row lock and 9.6's concurrency test go in first, and that work is the same for 2 or 4.
    - *Later, with many studios on one database,* the count is per site. That's why it's set in the app config, where it can come down.
  - **2 vs 4.** With 2, a page's main call and one background call overlap, but the calendar's three calls still queue. With 4, the busiest page's three calls all run at once, with one to spare. The memory difference is a few MB per extra connection.
  - **Recommendation: 4,** read from the app config so changing it is one line.
  - Mason- I'll go with your recommendation.
- → Plan: 9.6, as written: 4 connections, read from the app config.

### Resolved 11/16/2026

*Your first round, in number order.*

**OQ-1 — One membership per person?** *(D2, 2.2)*
- **Default:** a person can be the payer of only one current membership. "Current" includes one that's cancelled but running to the end of its month, and a change scheduled for next month. Someone who holds a seat on another person's membership is asked "You're already on Thomas's Gold Couple's membership. Buy your own anyway?" and may go ahead.
- **Alternatives:** refuse the seat holder outright; or allow two memberships if they're different tiers.
- Mason- I actually have had people who were paying for a poor friend's membership so I don't think that we should only allow a single person to just pay for one membership. However, I would like to have the UI explicitly warn them that they are already paying for a membership and have to acknowledge this before paying for a second.
- → Plan: D2 and 2.2 are rewritten.
  - A second membership is allowed once the buyer ticks **I want an additional membership**, on a warning that names what they already pay for or share. Without the tick, the server refuses (`ALREADY_HAS_A_MEMBERSHIP`), so a second tab or a script can't skip it.
  - A second membership doesn't give the buyer its first seat, so the friend's seat is free.
  - 2.6, 2.7, 3.3 and 4.6 follow from this.

**OQ-2 — What does an upgrade cost?** *(3.1)*
- Today the server charges the **whole** month's price difference, whatever the date.
- **Default:** prorate it by the days left, with the same rule the first month already uses. Silver → Gold on the 20th of a 30-day month costs a third of the difference.
- **Alternative:** keep the full difference.
- Mason- let's prorate.
- → Plan: 3.1 prorates, as the default had it.

**OQ-3 — Downgrading to fewer seats** *(3.1)*
- Gold Family (3 seats) → Gold Couple's (2): who loses their seat?
- **Default:** the payer keeps theirs, then seats are kept in the order they were given. Whoever's left off gets an email, and so does the payer. The confirm screen names them first.
- **Alternative:** the payer must remove someone before the downgrade can be scheduled.
- Mason- it would be good to prompt who to remove.
- → Plan: 3.1 and 3.3.
  - A downgrade to fewer seats makes the payer tick who comes off, and the server refuses the change without that choice (`CHOOSE_WHO_TO_REMOVE`).
  - The people named keep their seat to the end of the period, and each gets an email.

**OQ-4 — The "you just bought this" window** *(2.5)*
- **Default:** a paid order with the same items by the same person within **10 minutes** asks "Buy it again?".
- **Alternative:** a different window, or none (rely on 2.6's page changes alone).
- Mason- This sounds like a good idea but can we make it configurable in the admin UI but default to 10min?
- → Plan: 2.5 reads the window from a setting: 10 minutes by default, and 0 turns it off. New 2.8 is a **Studio Settings** page under Manage Products for changing it. There was no settings page to put it on (F21).

**OQ-5 — The testers' extra memberships on the live site** *(2.8)*
- They are sandbox charges, but the billing run will keep charging the duplicates every month.
- **Default:** before sandbox.15, Claude lists them and Mason cancels the extras under **Manage Products** ▸ **Subscriptions**.
- **Alternative:** leave them; or reinstall production (which also removes the testers' accounts).
- Mason- This is the Square sandbox and basically monopoly money that is all going to get thrown away so I don't care as long as we make it hard for them to get in this situation after we do these updates.
- → Plan: the clean-up item is gone. The reinstall (OQ-6) removes them, and Phase 2 is what stops it happening again.

**OQ-6 — Migrate or reinstall production?** *(D8, Phase 15)*
- Finishing website reinstalled production to get its content in. The testers now have accounts and history there.
- **Default:** migrate, and make the content changes by hand from a numbered list.
- **Alternative:** reinstall from the seed, and ask the testers to register again.
- We are going to fully reinstall from seed. This is extremely test data that needs to be thrown away.
- → Plan: D8 and Phase 15 are rewritten.
  - sandbox.16 reinstalls production from the seed (`--install_schema --force` plus the `set_secret` block), and the testers register again.
  - Every "production edit" step is gone. So are the migrations that only fixed data or wording: v0.1's admin hints, admin descriptions and invitation lower-casing.
  - Schema migrations stay, for local databases and for sandbox.14 and .15, which still migrate.

**OQ-8 — Getting Started's new order** *(5.3)*
- **Default:**
  1. What to expect
  2. Try an intro workshop
  3. Find the classes for you
  4. Meet the instructors
  5. Pick a membership
  6. Create your account and plan your week
- Say if you'd order or name them differently.
- Mason- This sounds fine.
- → Plan: 5.3 as written.

**OQ-10 — The "Our" rule** *(10.4)*
- **Default:** no "Our" in the menu, and each page's title matches its menu label (**Classes**, **Services**, **Instructors**, **Location**, **Providers**, **Events**).
- **Alternative:** "Our" on every page title and none in the menu; or "Our" everywhere.
- Mason- I like the dropping our idea.
- → Plan: 10.4 as written.

**OQ-11 — "Services" for massage** *(10.6)*
- Gifford wondered if people would look for massage under "Services".
- **Default:** keep **Services**, and list the providers on it. The home page already advertises massage.
- **Alternative:** rename it **Massage**, or **Massage & Bodywork**, while massage is the only service.
- Mason- We will soon offer more than massage so lets keep it as services.
- → Plan: 10.6 keeps **Services** and lists the providers on it.

**OQ-12 — Gallery in the top menu** *(10.4, Gifford)*
- **Default:** yes, next to **Blog**, and out of **About**. Gifford expects it to carry event photos over time, as the blog does.
- **Alternative:** keep it under **About**.
- Mason- There are already enough top level menu items. Let's keep it under about.
- → Plan: 10.4 no longer moves Gallery.

**OQ-13 — A Classes menu** *(10.4, Gifford)*
- **Default:** **Classes** opens **All Classes**, **Weekly Schedule** and **Calendar**. The buttons on All Classes stay as shortcuts.
- **Alternative:** keep a single **Classes** item and make the two buttons more prominent.
- Mason- I don't like making this a menu item. I think the issue is that if you have created an account but not bought a membership, the My Schedule view shows nothing, which is confusing. I think we should default to Full Schedule view if they don't have a membership and then they see the LOCK icon with Requires a membership for the upsell.
- → Plan: 10.4 drops the Classes menu.
  - You're right about the cause (F19). Our Classes starts every signed-in person on the eligible-only view, so an account with no membership sees "Your current filters hide everything."
  - New in 8.3: anyone without a membership starts on **Full Schedule**. Members' classes there already show the lock and "Requires a membership", which 8.3 links to **Memberships**. Members still start on the eligible view.

**OQ-16 — The Manage Products groups** *(11.2)*
- **Default:** the six groups in 11.2's table.
- Say if a tile belongs elsewhere, or you'd like fewer groups (Thomas suggested about five).
- Mason- I like this grouping.
- → Plan: 11.2 as written, plus the **Studio Settings** tile in **Website** (2.8).

**OQ-17 — What the business overview counts** *(11.1)*
- **Default:**
  - **Monthly recurring revenue:** the sum of current memberships' monthly prices.
  - **Next month's forecast:** that, less memberships cancelled before the 1st and plus scheduled changes.
  - **Last month's revenue:** completed payments less refunds, by payment date.
  - **Utilization:** check-ins ÷ capacity (past) and plans + bookings ÷ capacity (next 4 weeks).
  - **Underused / full:** a slot under 40% / at 100% in most of its weeks.
- Say if you track any of these differently.
- Mason- This all sounds great.
- → Plan: 11.1 as written.

**OQ-18 — A visiting teacher without an account** *(11.5)*
- **Default:** a **Led by** field: a name shown on the workshop, stored on the session (one new column). An instructor with an account is picked as today.
- **Alternative:** require an account (a quick account by staff), or put the name in the title.
- Mason- I want to require an account. It's not that hard to make.
- → Plan: 11.5's **Led by** column and its migration are gone.
  - The form picks an instructor, and a visiting teacher is added under **Instructors** first.
  - 11.5 checks that **Instructors** can add someone with no account, and adds that if it can't.

**OQ-23 — "Build up to it in…"** *(8.4)*
- Nothing in the data says which class prepares you for which. The default shows the **predecessor** class and the **required skills**, and names Beginner Knotty Yoga as the way to build up.
- **Default:** the "build up" class is a per-class setting (**Prepares you for**, a list of classes, one new table), so it isn't hard-coded. The seed's pairs are in 8.4; correct them if they're wrong.
- **Alternative:** leave it to each class's description (no schema change).
- Mason- 
	- Beginner Knotty Yoga prepares for: Knotty Yoga and Beginner Partner Acro
	- Knotty Yoga prepares for: Handstands, Aerial Rope, Beginner Partner Acro
	- Beginner Partner Acro prepares for: Intermediate Partner Acro
- → Plan: 8.4's seed uses your pairs. They also make the class pages say it, so the descriptions need no new sentence (OQ-9).

**OQ-24 — A site search** *(Gifford, "not a strong recommendation")*
- **Default:** not now. The site has about twenty public pages, and Phase 10's menus make them easier to find.
- **Alternative:** a search over classes, instructors, events and blog posts.
- Mason- Let's skip search for now.
- → Plan: no search.

**OQ-25 — The favicon** *(10.2)*
- **Default:** made from the logo in the brand red.
- **Alternative:** Ryan designs one; drop it in the Photos folder.
- Mason- Let's go with the SVG of the human hanging in the red fabric.
- → Plan: 10.2 crops the figure-in-fabric emblem out of the logo file (`KnottyYoga_logo_white.svg`). Its figure is white, so it sits on a dark rounded square to show up on light browser tabs. If you meant a different SVG, drop it in the Photos folder.

**OQ-26 — When does a class leave the sign-up lists?** *(8.2)*
- **Default:** when it starts. **Today's Classes** keeps it until it ends.
- **Alternative:** when it ends, everywhere.
- Mason- I'd like to leave or for two hours after the class ends. It's pretty common for people to show up for a class and not sign up and then show up a few minutes late. It's nice for staff to be able to note this after the class ends (or for the person to)
- → Plan: 8.2 is rewritten.
  - A class stays on the lists until two hours after it ends, and until then it can be signed up for and checked in, by staff or the member. The two hours is a setting on Studio Settings.
  - A class that has started sits under **Earlier today** with its end time, so it doesn't read as upcoming. That keeps Thomas's point about past classes in the list.

**OQ-28 — An email on every weekly-plan tap** *(8.1)*
- Adding a class to the weekly plan sends a confirmation email each time, so five taps make five emails.
- **Default:** stop it; the weekly digest lists the plan.
- **Alternative:** keep it.
- Let's just do the weekly digest. I don't want to spam emails. The only reason to generate an email per click is if it is sending an ICS entry to add to their calendar for each class (which is useful). If we do the alternative one email per click, it would be nice to be able to adjust this in their notification settings so they have control. It would be nice to have each email have a link to adjust these settings that takes them to their notification settings page on the site.
- → Plan:
  - **8.1 stops the per-tap email.**
  - **For calendar entries,** 8.1 makes sure the personal calendar feed includes weekly-plan classes, and links to it from My Weekly Plan. The feed is already offered on **Notifications**. One subscription keeps someone's calendar current as their plan changes, with no email per class.
  - **New 10.12:** every notification email ends with a link to **Notifications**.

**OQ-29 — Which control did Thomas tap on Our Classes?** *(8.3)*
- The **My Schedule** toggle there means "classes I can attend", not "my weekly plan". A planned class shows a small checkbox. It's unclear which one let him sign up again.
- **Default:** 8.3 fixes both readings. If you can ask him, his answer goes here.
- Mason- Can you explain the issue here and what the choices are.
- → Explained, and no decision is needed. Thomas wrote that Our Classes "lets me sign up for classes that are already in my weekly schedule — despite it showing under 'My Schedule'." Two things on that page could cause it:
  1. **The toggle's name.** On Our Classes, **My Schedule** means "classes I'm allowed to take". But **My Schedule** is also the My Account tile for the weekly-plan page. So the list read as "this is my plan", while every class on it still offered sign-up.
  2. **The class chips.** A class shows its plan state only if the page managed to load your plan. When that lookup fails, the page quietly treats nothing as planned and offers sign-up everywhere (`our-classes.component.ts:219-222`).
  - 8.3 fixes both:
    - the toggle becomes **Classes I can take**, and the tile becomes **My Weekly Plan** (5.4)
    - a planned class reads **On your weekly plan**, with no sign-up control
    - a failed lookup says so
  - Asking Thomas would only tell us which of the two he hit.