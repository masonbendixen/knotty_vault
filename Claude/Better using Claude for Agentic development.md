---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/5/2026
Version: 0.1
tags: 
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

I was talking to friends about their AI usage and I feel like I'm not being as productive as I could be. I basically create documents kind of interactively with Claude, answer open questions, and converge on a final design. I have Claude implement a phase. After Claude completes it and has done its own verification and run tests, I manually verify and then have Claude write a commit message. Then I submit it and move on to the next phase. I've found there are usually things in the finished product I don't like or opportunities to tweak things. But it does mean I'm waiting around a lot.

I was thinking of having Claude run in the background, create git branches (or even separate repos), and work in the branches to implement any of the phases that can be done independently, and email or notify me in some way as things complete, or have a stack of things to run through manually in the morning or when I have time. I suspect the only issue will be dependencies between things and merges, but this should be solvable.

The Obsidian vault is in git (`https://github.com/masonbendixen/knotty_vault`), with the Obsidian Git plugin committing on changes and syncing every five minutes, so Claude could edit the planning documents in branches and handle the merges. I have 64 GB of memory. I'm open to buying another machine if delegating work to it would help, but memory is expensive right now. Building could be handled by one thread and the test passes serialized. I like the idea of Claude giving me a set of screen captures or a walkthrough screen recording to review. This should cover Knotty Yoga, CommunityFinder and the video app.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Summary

**Verdict: yes, do it.** Today one phase is in flight at a time, so you wait on me, and I wait on you. Two changes fix most of that:

1. **Two streams of work at once,** each in its own git worktree on its own branch. A stream is one plan doc's phase, start to finish: build, tests, walkthrough, review packet.
2. **A review packet instead of a hand walkthrough.** Every finished phase comes with screenshots of each walkthrough step and a screen recording of the whole walkthrough, in a review note in the vault. You go through the stack when you have time, write your tweaks under it, and I apply them on the branch.

**The machine isn't too small; it's set up for one heavy job at a time.** The low-memory failures so far were all two heavy builds at once (details under *The machine*). A queue that runs one heavy build or test pass at a time removes them. That's the plan's first phase. It needs no purchase.

**Don't buy a second machine yet.** Run the pilot first. If the queue is often the thing a finished stream is waiting on, a Linux box that takes the Linux gates is the purchase that pays (D9). It doesn't need 64 GB.

**The best pairs to run together are in different repos.** A Knotty Yoga phase next to a video-platform phase share almost nothing. Two Knotty Yoga phases share the hot files (`create_database.cpp`, `main.cpp`, migrations, `ServerAccessNetwork`), and need the overlap check in D7.

**Merging the vault through branches costs more than it saves.** I recommend each stream edit its own sections of the plan docs in place, as today. That way you see progress in Obsidian as it happens (D5, OQ-2).

# How the work flows today

1. We plan in a doc: you answer open questions, the design converges.
2. I build a phase: code, tests, Windows and Linux gates (about 16 minutes for Windows knottyyoga tests, about 7 for the pinned Linux gate, more for a cold build), then the walkthrough in Playwright on a blank database.
3. You walk through it by hand, find tweaks, and I fix them.
4. I write the commit message, you commit and push.
5. Next phase.

Where the waiting is:
- Step 2 is mostly machine time. You can't plan the next phase with me while I'm in it, because one session is doing it.
- Step 3 takes your time to set up: stop the server, rebuild, recreate the database, restart `ng serve`, then click through. Most of the tweaks you find are visual or wording.
- Steps 3 and 4 block the next phase, because the next phase starts from the committed tree.

# What I found

## The repos

| Repo | Folder | Host | Notes |
|---|---|---|---|
| knottyyoga | `knottyyoga` | GitLab | App: server, `ui/`, database helper. CI on the self-hosted runner. |
| honuware components | `server_components` | GitHub | The C++ libraries both apps pin by `GIT_TAG`. |
| CommunityFinder | `communityfinder` | GitHub | Second app on honuware. |
| `@honuware/ui` | `honuware-web-components` | GitHub | Angular library both apps install by version. |
| Video platform | `creator_studio` | **not a git repo yet** | `tools/obs_probe` only, so far. Plan docs: `Video Streaming Platform.md`, `Video Streaming Platform API.md`. |
| video_library | `video_library` | GitHub | The older Qt app the video platform copies its toolchain from. |
| The vault | `Documents\Obsidian\Knotty Yoga` | GitHub | Obsidian Git commits `main` on change and syncs every five minutes. |

Changes travel between repos in two ways, and both matter for branches:
- **honuware → apps:** each app pins a honuware commit. A phase that changes honuware builds the app against the local checkout (co-dev), then you push honuware and I bump the pin in both apps.
- **`@honuware/ui` → apps:** a version is released, then installed with `--save-exact`.

So a stream that touches honuware needs a honuware worktree too, and the app worktree points at it (`FETCHCONTENT_SOURCE_DIR_HONUWARE`). Two streams that both change honuware are the hardest case; avoid running those together (D7).

## The machine

- i9-13900KF, 24 cores and 32 threads, 64 GB, 2.6 TB free on C:.
- Docker's Linux VM (WSL) may grow to 40 GB (`.wslconfig`). It keeps memory it has used until it's reclaimed.
- **At idle today, with no build running, about 13 GB was free.** Chrome used 8.4 GB across 57 processes, Visual Studio 3.9 GB across 7 windows, Docker's VM 6.9 GB, Obsidian 2.4 GB, and Windows was already compressing 7.8 GB.
- Every low-memory failure on record was two heavy jobs at once:
  - 10/30: the knottyyoga MSVC build, honuware's tests and the full Karma suite together; all three were stopped.
  - 11/18: the knottyyoga Linux gate and the MSVC build together, from about 15 GB free; both stopped.
  - A full MSVC build at default parallelism runs about 32 compilers at a time, each up to 1–2 GB on the big files. `-j 6` on Windows and `--cpuset-cpus=0-5` on Linux got through every rerun.
- **So:** one heavy job at a time, with capped parallelism, fits. Two don't, unless the Linux side moves to another machine.

Each Windows build tree is large: knottyyoga's `out\` is 54 GB (three configurations), CommunityFinder's 18 GB. A worktree that builds needs its own tree, so plan on about 20–25 GB per knottyyoga worktree. Disk isn't a constraint.

## What two streams of the same repo would share

| Shared thing | Today | Problem with two streams |
|---|---|---|
| Postgres container | one `knotty-postgres-docker` | Fine for the gates, since the queue runs one suite at a time. A live server for a walkthrough needs its own database per stream. |
| Test databases | named by platform (`test_knottyyoga_windows` / `_linux`) | Two runs on one platform collide. The queue prevents it. |
| `--recreate_database` | always drops `knottyyoga` | A stream's walkthrough must use `CREATE DATABASE` plus `--install_schema`, never `--recreate_database` (it would wipe your database). |
| Ports | server 18080, `ng serve` 4200, audit 4300 | Each stream needs its own. |
| Migration numbers | "next migration 0022" | Two branches both taking 0022 collide at merge. Reserve per stream. |
| Linux build volumes | `knottyyoga-linux-build`, `-pinned` | One per stream, or the two trees overwrite each other's objects. |
| Your running server and VS | lock `knottyyoga_the_server.exe` | Streams build in their own trees, so this goes away. |
| Mutation runs | edit source in place | Each stream mutates only its own worktree. |

## Claude Code features this uses

From Claude Code's documentation, checked 12/5/2026. Items marked *unconfirmed* get tried in Phase 0.

- **Worktrees:** `claude --worktree <name>` (`-w`) starts a session in its own worktree.
  - By default it goes in `.claude/worktrees/<name>/` inside the repo, on a branch `worktree-<name>`. There's no setting for another folder. A `WorktreeCreate` hook replaces the creation step entirely, so our own setup script can create the worktree where D1 puts it, and allocate ports and databases at the same time.
  - A `.worktreeinclude` file copies ignored files (like a local launch settings file) into a new worktree. It doesn't apply when a `WorktreeCreate` hook is used, so the hook copies them instead.
  - Clean-up: an interactive session asks when it ends; a headless one doesn't, so `end_stream` removes worktrees itself.
- **Background sessions:** `claude --bg "<prompt>"` runs a session with no terminal. `claude agents`, `claude attach`, `claude logs` and `claude stop` manage them.
  - They survive sleep, but not a restart or shutdown.
  - A finished or waiting session that nobody attaches to is stopped after about an hour, unless pinned.
  - It's a research preview. *Unconfirmed on native Windows.*
- **Headless runs:** `claude -p "<prompt>"` with `--permission-mode` and `--allowedTools`. `--permission-prompts none` refuses anything that would have asked, instead of waiting all night for an answer. That's the D8 behaviour.
- **Notifications:**
  - Claude can send a notification itself (the `PushNotification` tool). From a local session, that's a desktop notification.
  - **To reach your phone,** the session needs Remote Control: `claude remote-control` runs a server that hosts several sessions, and you turn on "Push when Claude decides" and "Push when actions required" in `/config`. Remote Control needs your claude.ai sign-in and the process kept running.
  - A `Notification` hook can also act when a session finishes or needs input.
- **Sessions talking to each other:** sessions on one machine can message each other, and one can ask to be told when another goes idle (within 12 hours). A coordinating session can watch the streams that way.
- **Agent teams:** experimental, and not available in headless runs. Not needed for this plan.
- **Cloud sessions** (Claude Code on the web):
  - An Ubuntu machine run by Anthropic, with Docker. Containers have to be started in each session.
  - GitHub is the main route in and out: the session pushes a branch and can open a pull request. *GitLab handling is unconfirmed*, and knottyyoga is on GitLab.
  - It can't reach this machine, so no local Postgres or Windows build. It shares your account's usage limits.
- **Scheduled tasks:** `/loop` and local cron tasks run only while a session is open. Desktop scheduled tasks need the machine on but no open session. Cloud routines run on a fresh clone.

# Design

## D1 Streams and worktrees
- A **stream** is one phase of one plan doc, on branch `claude/<doc-short-name>/<phase>`, for example `claude/beta/p12`.
- Each stream gets a git worktree beside the repo: `C:\Users\mason\source\worktrees\<repo>\<stream>`, created by our setup script through Claude Code's `WorktreeCreate` hook. Not the default `.claude\worktrees\` inside the repo: a 25 GB build tree inside your checkout would show up in Visual Studio's folder view and its file watchers. Your own checkout (`source\repos\<repo>`) stays yours: your VS, your server, your `ng serve`. I don't build in it while streams run.
- A stream that changes honuware also gets a honuware worktree on the same branch name, and the app worktree's `CMakeUserPresets.json` points `FETCHCONTENT_SOURCE_DIR_HONUWARE` at it.
- Each stream has a small setup file, `stream.json` in the worktree root (not committed), holding its ports, database names, Docker volume names and migration number. A setup script writes it. Everything that starts a server or a gate reads it.
- **Two streams at once, to start** (OQ-7). Your review is the real limit: more streams than you can review means rebasing later branches onto your tweaks to earlier ones.

## D2 One build queue
- A single queue for heavy jobs on this machine: MSVC builds, the Windows test suites, the Linux Docker gates, Karma, Playwright audits.
- One job at a time. A job waits for the one before it. Light work (editing, reading, a single spec file, a `--gtest_filter` run) doesn't queue.
- Parallelism capped per job: `-j 12` for MSVC, `--cpuset-cpus=0-11` and `JOBS=12` for Docker, rather than all 32 threads. With only one job at a time, these can be higher than today's emergency `-j 6`; the pilot measures it.
- The queue writes one log per job and a one-line result (`knottyyoga Windows: 6128 passed`) that the stream's notes pick up.
- It's a script with a system-wide lock, used by every session. A gate that someone starts by hand outside the queue still collides, so the queue also checks whether `cl.exe`, `ninja` or a gate container is already running.
- Docker's VM: turn on WSL's automatic memory reclaim (`autoMemoryReclaim=gradual`), so memory a Linux gate used comes back to Windows afterwards instead of sitting in `vmmemWSL`.

## D3 The review packet
For every finished phase, a review note in the vault, `Claude\Review\<date> <stream>.md`, with:
- **What changed,** in a few lines, and which plan items it ticks.
- **The judgment calls** I made without asking, each marked easy or hard to undo.
- **Screenshots** of each walkthrough step, embedded in order, with the step's Expect line under each.
- **A recording** of the whole walkthrough (Playwright records video of the browser session), embedded so it plays in Obsidian.
- **Gates:** each platform's count.
- **How to try it yourself,** only for things a recording can't show (payments with Square, email, timing).
- **Your tweaks:** an empty checklist where you write what you want changed. I pick it up from there.

The walkthrough script already exists for every phase (it's how I verify before handing a phase over). Recording it costs only a flag and disk space. The pictures and videos stay **out of git** (OQ-4): an ignored folder in the vault, so Obsidian shows them, and they don't bloat `knotty_vault`.

What this changes for you: you watch a two-minute recording and flip through the screenshots instead of rebuilding, recreating the database and clicking through. You still try the risky flows by hand.
Mason- I like the idea of a folder with these documents in it but I think it would be nice to move them into some kind of completed folder after they are done and signed off on. Also, after a  month, it would be nice to delete the snapshots and walk through videos since those will add up over time.

## D4 Notifications
- When a stream finishes, or gets stuck on something only you can decide, you get a phone notification, and the review note is ready.
- A morning summary: one note, `Claude\Review\Queue.md`, listing what's waiting for you, oldest first, with links to the review notes.
- Email is possible, but it's another inbox, and the vault already syncs to your phone (OQ-3).
- How it's sent: the streams run under Remote Control's server mode (`claude remote-control`), with "Push when Claude decides" and "Push when actions required" turned on in `/config`. A stream sends one notification when its review note is ready, and one when it's blocked. Without Remote Control, the same notification only reaches this machine's desktop.
- Remote Control also lets you look in on a stream from your phone, and answer it if it's blocked.

## D5 The vault
**Recommendation: no branches for the vault; edit in place, with each stream owning its own sections.**
- Why not branches: you review in Obsidian, so a stream's progress on a branch is invisible until merged. Obsidian Git commits `main` on every change, so a merge into `main` races the plugin. And the docs change in separate sections (each stream ticks its own phase's boxes), which in-place editing handles without merging.
- What protects two sessions editing one file: my edit tool refuses to write a file that changed since I read it, so the second session re-reads and applies its edit again. Nothing is silently overwritten.
- What each stream writes:
  - its own phase's checkboxes and *as built* notes in the plan doc;
  - its own review note;
  - nothing in shared sections (version history, open questions) except one line each, added at the end of the list.
- **The alternative you suggested** (branches in a worktree of the vault, merged by me) works too, and gives a clean history per stream. It costs a merge per stream into a `main` the plugin is committing, and your view in Obsidian lags until the merge. It's OQ-2.

## D6 Git: who does what
Today I only read git; you do every write. Streams need some writes from me:
- **Me:** create worktrees and branches named `claude/...`; commit on those branches as each step lands (small commits, with the message we'd write today); rebase a branch onto `master` when something merges ahead of it; remove a worktree when its branch has merged.
- **You:** approve a branch in its review note; push.
- **Merging into `master`:** OQ-1. Default: after you approve, I merge the branch into `master` locally, run the gates once more on the merged tree, and tell you it's ready to push. You push, as today.
- **Never by me:** push to any remote, force-push, change `master` without your approval, touch a branch that isn't `claude/...`.
- `creator_studio` needs `git init` and a remote before it can have worktrees (OQ-5).

## D7 Picking work that can run in parallel
Each phase in a plan doc gets a short **Touches** line when it's planned:
- repos (and whether it changes honuware or `@honuware/ui`);
- the hot files: `create_database.cpp`, `main.cpp`, `make_database_info.cpp`, the migrations list, `ServerAccessNetwork`, `app.routes.ts`, `seed_app_data.cpp`;
- whether it needs a migration (and which number it reserved);
- what it depends on.

Rules:
- Different repos: run together.
- Same repo, no shared hot files, no honuware change in both: run together.
- Both change honuware: one at a time. The pin bump makes them depend on each other.
- One depends on the other: stack it (start the second from the first's branch) only if the first is already reviewed; otherwise wait. Stacking on an unreviewed branch means redoing work when your tweaks land.
- A hot-file conflict at merge is usually mechanical (two lists both gained an entry); I resolve it when rebasing and rerun the gates.

Mason- It's important to understand that knotty yoga is the priority. I understand that working on other things is good and easier but the main driver here is to be able to get work done on knotty yoga faster. Yes, I can time slice in the other projects but knotty yoga and speeding it up is the main priority.

## D8 Unattended runs
Overnight work only helps if nothing stops to ask permission. What a stream may do without asking:
- edit files in its worktrees and the vault;
- build and test through the queue;
- start a server and `ng serve` on its own ports, against its own scratch database;
- create and drop its own scratch databases (names start with `stream_`);
- commit on its own branch.

Never unattended:
- `--recreate_database` (drops `knottyyoga`), anything on your `knottyyoga` database, anything against AWS or production, real Square calls outside the sandbox, sending email to real people, any `git push`.

These become the permission settings for stream sessions, so a stream that tries one stops and notifies you instead of doing it.

Mason- You also tend to generate a LOT of questions as you implement features. I feel like most of the time I accept your default or basically tell you to make choosing between the options an admin level setting. I'd like you to better err on the side of making things configurable defaults. When you review things with me, explain what you did and why and ask if I want anything done differently. For things where you really do need input from me, possibly create different work trees with the different options and show me the different walkthroughs / screen captures so I can see the different options. At night, you have the time to do this. During the day, text me so that I can stop and answer the questions but possibly still try implementing the different options. Especially if you don't have other things to do.

## D9 A second machine
- **Not yet.** One machine with the queue is enough for two streams, if most of their time is writing code rather than compiling.
- **What would justify it:** the pilot shows streams often waiting on the queue. Then the best purchase is a **Linux box for the Linux gates and Karma**: half the heavy jobs move off this machine, and Docker's VM here can shrink. It also becomes the CI runner for the GitHub repos (honuware, CommunityFinder, `@honuware/ui`), which have no self-hosted runner today.
- **Size:** 16 or more cores, 32 GB is enough for one gate at a time, and a fast SSD. A used workstation or a small-form-factor PC is fine; it needs no GPU.
- Windows gates stay here, since that's where VS and MSVC are.
- **A no-purchase alternative to try first: cloud sessions for the GitHub repos.** honuware, CommunityFinder, `@honuware/ui` and (once on GitHub) `creator_studio` could run their Linux work in Claude Code's cloud sessions, which have Docker and push a branch back. That takes Linux gates off this machine for those repos with no hardware. Limits:
  - it starts Postgres and the build images from scratch each session, so a cold Conan build every time unless the environment caches them;
  - knottyyoga is on GitLab, which is unconfirmed there;
  - it uses the same usage limits as your local sessions.
  - Worth one trial in the pilot, on a honuware or CommunityFinder stream.

# Implementation plan

The plan is mostly scripts and conventions, not app code. The order follows the layers: the machine first, then the repos, then the review packet, then the pilot.

## Phase 0 — Decisions and a baseline
### 0.1 Open questions
- [ ] You answer OQ-1 to OQ-9 (defaults stand where you don't).
### 0.2 Measure today
- [ ] Peak memory and time for each heavy job on its own: knottyyoga MSVC build and tests, Linux pinned gate, Karma, honuware, CommunityFinder, at today's parallelism and at the D2 caps.
- [ ] How long a phase spent waiting on builds in the last few phases (from the plan docs' notes), to compare the pilot with.
### 0.3 Try the Claude Code features this depends on
- [ ] `claude --bg` on native Windows: start one, detach, check it keeps working and can be attached again.
- [ ] A `WorktreeCreate` hook that creates the worktree outside the repo.
- [ ] Remote Control's server mode with push notifications to your phone.
- [ ] A headless run with `--permission-prompts none`: a forbidden command is refused, not waited on.

## Phase 1 — The machine *(workstation tools)*
### 1.1 Where the tools live
- [ ] A small repo for the workstation scripts (OQ-9), with its own tests.
### 1.2 The build queue (D2)
- [ ] The queue script: a system-wide lock, one job at a time, a log per job, a one-line result.
- [ ] It refuses to start while an unqueued heavy job is running, and says which.
- [ ] Wrappers for each heavy job in each repo (MSVC build, Windows tests, Linux gate pinned and co-dev, Karma Windows and Linux, honuware, CommunityFinder, `@honuware/ui`, obs_probe), reading the stream's `stream.json`.
- [ ] Tests: two jobs queued run one after the other; a crashed job releases the lock; a job's result line is read correctly from a real log.
### 1.3 Memory settings
- [ ] `.wslconfig`: `autoMemoryReclaim=gradual`; decide `memory=` from 0.2's numbers.
- [ ] Parallelism caps per job from 0.2's numbers.

## Phase 2 — Streams in the repos
### 2.1 Stream setup and teardown (D1)
- [ ] `new_stream`: creates the worktree(s) and branch, allocates ports, database names, Docker volumes and a migration number, writes `stream.json`.
- [ ] `end_stream`: removes the worktree(s), drops its scratch databases and volumes, frees its allocations. Refuses if the branch isn't merged.
- [ ] Per repo: knottyyoga (server, `ui/` with its own `node_modules`), honuware, CommunityFinder, `@honuware/ui`, `creator_studio`, video_library.
- [ ] Tests: two streams get different ports, databases, volumes and migration numbers; teardown leaves nothing behind; a honuware stream's app preset points at its honuware worktree.
### 2.2 The repos read `stream.json`
- [ ] knottyyoga and CommunityFinder: the server port, `ng serve` port and proxy target, the Playwright base URL, the database name, all from `stream.json` when it exists, defaults otherwise.
- [ ] The walkthrough setup uses `CREATE DATABASE` plus `--install_schema` on the stream's database.
- [ ] Tests in each repo for the settings it reads.
### 2.3 `creator_studio` under git
- [ ] `git init`, `.gitignore` for `out/`, and a remote (OQ-5).
### 2.4 Git permissions (D6)
- [ ] Update the CLAUDE.md files and my notes: what I may do in git, and the `claude/...` branch rule.

## Phase 3 — The review packet *(D3)*
### 3.1 Recording
- [ ] The walkthrough runner records video and a screenshot per step, and names them by step.
- [ ] Media goes to the ignored review folder in the vault; `.gitignore` in the vault keeps it out of git.
### 3.2 The review note
- [ ] A template: what changed, judgment calls, steps with screenshots and Expects, the recording, gates, try-it-yourself, your tweaks.
- [ ] Generated from the walkthrough run and the gate results, then finished by hand.
- [ ] `Queue.md`: what's waiting, oldest first.
### 3.3 Your tweaks
- [ ] When you add tweaks under a review note, the stream picks them up, applies them on the branch, and records the result under each one.

## Phase 4 — Notifications *(D4)*
- [ ] A notification when a stream finishes or is blocked, with the review note's name.
- [ ] Morning summary in `Queue.md`.
- [ ] Email only if OQ-3 says so.

## Phase 5 — Planning docs *(D5, D7)*
- [ ] A **Touches** line for each phase not yet built in Beta feedback, the video platform API doc and any CommunityFinder plan.
- [ ] The section-ownership rule for streams, recorded in my notes.
- [ ] Unattended permission settings (D8), with a dry run that tries each forbidden action and checks it's refused.

## Phase 6 — Pilot
- [ ] Pick two streams by D7's rules: I'd suggest the next Beta feedback phase and the next video-platform API phase (different repos, so they share only the queue).
- [ ] Run them through to review notes; you review from the packets.
- [ ] Record: time each stream waited on the queue, merge conflicts, how often you still tried something by hand, and what the packet missed.
- [ ] Decide on a third stream and on the second machine (D9).

## Phase 7 — The second machine *(only if Phase 6 says so)*
- [ ] Buy, set up Docker and the build images, register it as a runner.
- [ ] The queue sends Linux jobs there.

# Open questions

**OQ-1. Who merges a branch into `master`?**
- A (default): after you approve the review note, I merge locally, rerun the gates on the merged tree, and tell you it's ready; you push.
- B: you merge and push, as today, from the commit messages I've already written on the branch.
- Mason- I'd really love you to do this. I feel like you can do this a lot faster than I can and you will be aware of both sets of changes.

**OQ-2. The vault: in place or branches?**
- A (default): each stream edits its own sections in place, as today (D5).
- B: a vault worktree per stream on a branch, merged into `main` by me when the stream merges.
- Mason- I'll go with whay you think is the best option.

**OQ-3. How do you want to be told?**
- A (default): a phone notification plus `Queue.md`.
- B: also an email per finished stream.
- C: email only.
- Mason- I'd like to get phone notifications during the day but really don't want to get them from midnight to 9am.

**OQ-4. Where do screenshots and recordings live?**
- A (default): an ignored folder inside the vault (`Claude\Review\media\`), so Obsidian shows them and git doesn't keep them. Deleted when the stream merges.
- B: kept in git (the vault grows by tens of MB per phase).
- C: outside the vault, linked by path (Obsidian won't play them inline).
- Mason- Let's go with A

**OQ-5. The video app.** `creator_studio` isn't a git repo yet. Where should it live (GitHub under `honuware`, like the others?), and is `video_library` in scope too, or only `creator_studio`? Default: `creator_studio` on GitHub under `honuware`, and `video_library` only through the shared setup scripts.
- Mason- It will go in github under honuware like the other projects.

**OQ-6. A second machine.** Default: decide after the pilot (D9), with one cloud-session trial for a GitHub repo first. Say if you'd rather buy now.
- Mason- Let's hold off on that until it is necessary.

**OQ-7. How many streams at once?** Default: two.
- Mason- This seems pretty reasonable. If you are doing these overnight or while I'm busy doing stuff during the day, trying to do more in parallel will probably slow things down.

**OQ-8. Unattended runs.** Is D8's list right? Anything to add to *never unattended*?
- Mason- Not that I can think of. I have noticed that when you run stuff in playwright, I get a firewall notification for knotty yoga to allow it that I don't get when I run it myself. There is no option to not show this prompt in the future. How do we configure this to always be allowed?

**OQ-9. Where do the workstation scripts live?** Default: a new private repo, `workstation_tools`, on GitHub.
- Mason- This sounds fine to me.

# Version history
- **0.1 (12/5/2026):** first draft: current flow, what's shared, the machine's memory, designs D1–D9, phases 0–7, OQ-1 to OQ-9. Claude Code's features checked against its documentation the same day.
