---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/10/2026
Version: 0.1
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

*(Stub, created by Claude on 12/10/2026 at your request, from D19.4.4 of* Better using Claude for Agentic development*. Replace this line with your own words about what you want from analytics.)*

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Place plan here

## Where this came from
From the agentic-development plan's research (D19.4.4, *Real users' friction*):
- **The idea:** analytics on the live site, to see where real members give up: a signup never finished, a checkout abandoned, a booking started and dropped.
- **Why it wasn't a check there:** the site has no analytics today, and adding it is a product decision, not a test. The overnight checks find what a script or a persona can reach; only real visitors show where real people get stuck.
- **Your note (12/10):** "I don't want to drop this… a work item in this document to add some kind of auto validation of analytics as a recurring job."

## What it could tell us
- **Drop-off by step** on the paths that matter: newcomer signup, intro offer purchase, first booking, membership change.
- **Where phone visitors struggle more than desktop ones**, which the overnight phone captures can only guess at.
- **Which public pages bring people in**, and which they leave from.
- **Errors real visitors hit** that never showed up in a walkthrough.

## To decide first (draft open questions, not yet asked)
These are a starting list for when this plan is taken up, not questions waiting on you now.
- **Which tool:**
  - a privacy-friendly one that sets no cookies (Plausible or Umami, hosted or run on our own server);
  - Google Analytics 4, free, but it needs a cookie-consent banner;
  - or our own events, recorded by the server in the database.
- **Consent and privacy:** what the privacy policy must say, and whether a banner is needed. This depends on the tool.
- **Per studio:** it's a platform, so each studio needs its own numbers, and the setting must come from the studio's data, never hard-coded (the platform rule).
- **What counts as an event:** page views only, or named steps on the paths above.
- **Test traffic:** the overnight runs and walkthroughs must never count as real visitors.

## Phase 1 — Choose and add analytics *(a placeholder until the questions above are answered)*
### 1.1 The decision
- [ ] The questions above answered, and this phase written out in layer order.

**Done when**
- C1 *(you)* The tool, consent and per-studio approach are chosen, and this phase is planned in full: - [ ]

## Phase 2 — Check that analytics keeps working, every night *(your note: a recurring job)*
### 2.1 The recurring check
- [ ] A night check in the agentic workflow's *Night report* (its D18 §4 and Phase 6b.5), alongside the read-only live-site visit (its OQ-35):
  - the public pages load the analytics script, and it doesn't throw a console error;
  - on a slot's scratch site, a scripted visit through one path (say, the intro offer) produces the expected events, marked as test traffic;
  - test traffic is excluded from the real numbers;
  - **the numbers themselves look alive:** yesterday's real visits aren't zero, or far below the week's average. A sudden drop usually means the tracking broke, not that visitors vanished.
- [ ] A failure is a finding in the 9 AM summary.

**Done when**
- C1 *(command)* With the script removed from a page on a scratch site, the night check reports it.
- C2 *(command)* A scripted visit's events arrive, marked as test traffic, and don't appear in the real counts.
- C3 *(command)* With a day of zero visits planted in a test copy of the numbers, the check reports a likely tracking failure.

# Open questions
None yet. The draft list above becomes questions when this plan is taken up.

# Version history
- **0.1 (12/10/2026):** Stub from your Claude template, with the idea from D19.4.4 and a recurring-check phase, at your request.
