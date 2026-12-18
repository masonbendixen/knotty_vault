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

**Status (12/17/2026, in progress):** the research is finished and is being matched against our code. Nothing below is ready to review yet.
- **Done:** nine web research notes on Mindbody (scheduling, sales and payments, clients and staff, marketing and the consumer app, reports and the API, prices and the company, what customers say, the competitors, and how studios move off it), plus six passes over our code and this vault.
- **Running now:** the research report, and five passes that match each Mindbody feature against our code and the VAMP plan.
- **What comes next in this document:** what Mindbody is and costs, everything it supports, what we already match, what we don't (leaving out everything the VAMP plan already covers), what we have that it doesn't, the decision list for you to mark up, the research on competing with it, and the open questions.
- **If this session stopped early:** the raw notes are in the session's temporary folder, `C:\Users\mason\AppData\Local\Temp\claude\s\769489157711\scratchpad` (`research_notes` and `inventory`). A reboot can clear that folder.