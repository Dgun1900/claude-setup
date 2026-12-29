# Build Your Own AI Operating System — A Step-by-Step Playbook for Business Owners

**A cold-start guide: from an empty desktop to a fully operational AI executive team.**

Version 1.0 · Generalized build plan · No company-specific or personal data included

**Setup steps last checked against Anthropic's help pages: 2026-12-29.** Claude's desktop app changes often. See the Changelog at the end of this document for what changed and when. If a menu label or step does not match your screen, trust your screen and check the Changelog for a recent update.

---

## How to read this plan

This is the complete blueprint for building the kind of always-on AI operating system that runs a business behind the scenes: an executive "team" of AI roles that brief you each morning, triage your inbox, watch your market, draft your content, and improve themselves over time — all inside the Claude desktop app, with no coding required.

The plan is **tiered**. You do not build everything at once. You stand up a working foundation first, prove it, then layer on capability. Each tier is independently useful — you can stop at any tier and still have a system worth keeping. Most people should live at Tier 1 for a week or two before moving up.

Every phase follows the same shape: **Goal → What you build → Click-by-click steps → Verification (how you prove it works) → Dependencies.** Do not advance to the next phase until the verification step passes.

A note on terms: throughout this document, *skill* means a packaged instruction set Claude can trigger by name; *plugin* means a bundle of skills, connectors, and sub-agents; *connector* means a link to an outside tool (your email, calendar, task manager, etc.); *scheduled task* means a prompt that runs automatically on a clock; *workspace folder* means the single folder on your computer where the whole system lives and saves its work. This folder is the spine of everything — think of it as the system's filing cabinet and memory.

**Time and cost expectations.** Tier 0–1 is a single afternoon. The full build (Tiers 0–4) is realistically two to four weeks of part-time evenings, because you want to *live with* each tier before adding the next. Cowork requires a paid Claude plan (Pro, Max, Ultra, Team, or Enterprise as of this writing; on Enterprise an owner may need to turn features on — confirm current plan requirements in the Claude app before you start). Heavy use of scheduled tasks and sub-agents consumes usage allowance quickly; Tier 4 includes a cost-control discipline specifically for this.

---

## The architecture at a glance

You are building five layers. Higher layers depend on lower ones.

| Layer | What it is | Built in |
|---|---|---|
| **1. Foundation** | The app, the workspace folder, the master instruction file, connected tools | Tier 0 |
| **2. Memory & habits** | A self-improving knowledge loop, behavioral rules, naming conventions, core utility skills | Tier 1 |
| **3. Orchestration** | A "President" coordinator and your first VP roles, plus a daily briefing on a schedule | Tier 2 |
| **4. Domain depth** | Revenue and content engines (Sales, Marketing, Legal VPs + a content pipeline) | Tier 3 |
| **5. Hardening & scale** | Reliability gates, dashboards, backups, cost controls, deep-cycle briefings | Tier 4 |

The single most important idea: **the workspace folder is the system.** The skills are just instructions; the folder holds the context, the memory, the rules, and the output. Get the folder structure right early and everything else compounds. Get it wrong and you will be fighting the system forever.

---

# TIER 0 — Foundation (cold start)

**Goal:** A running Claude desktop app, in Cowork mode, pointed at a clean workspace folder, with a master instruction file and your essential tools connected.

**Estimated time:** 60–90 minutes.

## Phase 0.1 — Install and enable

What you build: a working Cowork environment.

Click-by-click:

1. Confirm you hold a paid Claude plan that includes Cowork (check the Claude website's plan page — do not assume; plan tiers change). If not, upgrade before continuing.
2. Download the Claude desktop app for your operating system from the official Claude site and install it the way you install any app (open the downloaded file, follow the prompts).
3. Open the app and sign in with the account that holds your paid plan.
4. Look at the message box. If it offers "Chat" and "Cowork", choose "Cowork". If it offers no choice, you may have the newer version, where the two are combined, and there is nothing to switch.

Verification: describe a small task and have Claude do it. If you can't add a folder in the next phase, Cowork may not be turned on for you: recheck step 1, or ask whoever manages Claude at your company.

## Phase 0.2 — Create the workspace folder

What you build: the single home folder for the entire system.

Click-by-click:

1. On your computer, create one new folder somewhere stable and backed-up (for example, inside your documents or a synced cloud-drive folder). Name it something simple like `AI Workspace`. This is your **vault**.
2. Back in Claude, add this folder to your session from the message box. Claude can now read from and write to it. (Folder-specific instructions can be added later, and Claude can update them itself during a session.)

Verification: ask Claude, *"List the files in my working folder."* It should report the folder is empty (or nearly so). That confirms the connection.

## Phase 0.3 — Connect core tools

What you build: the connectors your work depends on.

Click-by-click:

1. Open the connectors page: **Customize → Connectors** in the app, or claude.ai/customize/connectors. In newer versions, look under **Plugins** in the left sidebar.
2. Connect your **core four**: find each one, select **Connect to Claude**, and sign in. On a company plan, **Request** in place of a connect button means an owner has to add it first. Tool-agnostic — connect whichever you actually use:
   - **Email + calendar** (e.g., a Google Workspace or Microsoft 365 account)
   - **File storage** (often the same account as above)
   - **Task/project manager** (whatever you run your to-dos in)
   - **Chat/comms** (your team messaging tool), if you have one
3. If you want to browse available add-ons, the same place holds plugins and skills as well.

Verification: ask Claude to do one tiny real thing through each connector — *"What's on my calendar tomorrow?"*, *"List my 3 most recent emails,"* *"Show my open tasks."* Each should return live data. If one fails, fix that connector before moving on.

## Phase 0.4 — Write the master instruction file (CLAUDE.md)

What you build: `CLAUDE.md` at the root of your vault — the constitution every Claude session reads first. This is the highest-leverage file in the entire system.

Click-by-click — ask Claude to create it, then review. Tell Claude:

> "Create a file called CLAUDE.md at the root of my working folder. Include these sections, and ask me questions to fill in anything you don't know:
> 1. **Who I am** — my name, business, role, location, what the business does.
> 2. **Workspace purpose** — that this folder is a mixed work hub and how it's organized.
> 3. **Folder structure** — a one-line description of each folder (we'll create them next).
> 4. **Decision rules** — tie-breakers for when two approaches conflict (e.g., act over ask on reversible things; simple over clever; concise over thorough; automate recurring work; fix root causes not symptoms).
> 5. **Behavioral rules** — tone (direct, concise, no filler), and any hard limits.
> 6. **File naming convention** — `YYMMDD Descriptive Name` for all documents.
> 7. **Session start checklist** — confirm the folder is connected; review the lessons log; load any needed connectors before first use."

Verification: open `CLAUDE.md` and read it end to end. It should describe *your* business accurately and contain no placeholder text. This file will grow over time — that's expected.

## Phase 0.5 — Build the folder skeleton

What you build: the standard folder structure the rest of the plan assumes.

Click-by-click — tell Claude:

> "Inside my working folder, create these folders, each with a short `index.md` describing its purpose: `Daily Notes`, `Meetings`, `People`, `Processes`, `References`, `Task Board`, `Archive`, `knowledge`, `Skills`, and a hidden `.claude/rules` folder for hard rules."

What each folder is for:

- **Daily Notes** — date-stamped journal of what happened each day.
- **Meetings** — cleaned meeting notes and transcripts.
- **People** — contact profiles and relationship notes.
- **Processes** — your repeatable workflows and reference docs (this plan lives here).
- **References** — general reference material, including your writing voice profile (Tier 3).
- **Task Board** — active priorities, a `todo.md`, and the all-important `lessons.md`.
- **Archive** — retired items kept for reference.
- **knowledge** — extracted domain knowledge, organized by subject.
- **Skills** — copies of the skills you build, so you have a source of truth.
- **.claude/rules** — non-negotiable hard-stop rules (Tier 1).

Verification: ask Claude to list the folder tree. Confirm every folder exists and each has an `index.md`.

**Tier 0 complete when:** the app runs in Cowork, the vault is connected, core connectors return live data, `CLAUDE.md` accurately describes your business, and the folder skeleton exists.

---

# TIER 1 — Memory & habits (single-operator productivity)

**Goal:** Claude stops being a goldfish. It remembers corrections, follows your rules without being reminded, logs your days, captures meetings, and runs one useful automation. This is the tier most people underrate and the one that makes everything above it trustworthy.

**Estimated time:** Half a day, then a week of daily use.

## Phase 1.1 — Hard-stop rules

What you build: a small set of non-negotiable rule files in `.claude/rules/` that override default behavior. These are the guardrails that let you trust an autonomous system.

The two everyone needs:

- **No-speculation rule.** When you ask for any verifiable fact — a price, date, number, name, statistic, citation — Claude must either give a value it just retrieved from a named source, or say "I don't know" and offer to look it up. No confident guesses dressed as facts. This single rule prevents the most dangerous failure mode of an AI assistant.
- **Drafts-only email rule.** Claude composes emails and stops. You press send. Always. Regardless of how a request is phrased.

Click-by-click — tell Claude:

> "Create two rule files in `.claude/rules/`: `no-speculation.md` and `email-drafts-only.md`. Write each as a strict, non-negotiable instruction. Then add a line to CLAUDE.md pointing to the `.claude/rules/` folder and stating these rules override default behavior."

Optional add-ons depending on your business: a **confidentiality gate** (a checklist or script that flags sensitive terms before anything goes external) and a **no-guarantees rule** (never promise legal/financial outcomes in customer-facing content). Add these in Tier 3 when you start producing external content.

Verification: ask Claude a factual question it cannot know without looking up (e.g., a current price). It should refuse to guess and offer to find out. Ask it to "send" a test email — it should draft and stop.

## Phase 1.2 — The self-improvement loop (lessons.md)

What you build: a single `lessons.md` file in `Task Board/`, plus a standing instruction that Claude writes to it the moment you correct it.

Why it matters: this is how the system gets smarter. Every correction becomes a permanent rule. Without it, you correct the same mistake forever.

Click-by-click — tell Claude:

> "Create `Task Board/lessons.md`. Add a rule to CLAUDE.md: after any correction, fix, new fact, or stated preference during a session, immediately append it to lessons.md with the date — not at session end, right then. One lessons file for the whole workspace. And add to the session-start checklist: review lessons.md before starting work."

Verification: correct Claude on something trivial ("actually, always call it X not Y"). Confirm it appends the lesson to `lessons.md` immediately, with a date.

## Phase 1.3 — Core utility skills

What you build — five small skills that pay for themselves daily. Build each by telling Claude what you want; the **skill-creator** (below) writes the skill file. Save each to your `Skills/` folder and install it.

1. **skill-creator** — the meta-skill that builds and edits other skills. Build this first. Tell Claude: *"I want a skill that helps me create new skills from a plain-English description, and edit existing ones. It should ask what triggers the skill, what it does step by step, and where it saves output."* Everything below gets built with this.
2. **daily-log (diary)** — logs significant events each day to `Daily Notes/`. Triggers on "log this," or automatically when meaningful work happened.
3. **meeting-notes** — cleans up rough notes or a pasted transcript, structures them, extracts action items, routes those items to your task manager, and files the notes in `Meetings/`.
4. **schedule** — a helper that creates and edits scheduled tasks in plain English. (Cowork has a built-in `/schedule`; this skill wraps it with your conventions.)
5. **vault-index** — rebuilds the `index.md` in every folder to reflect what's actually on disk. Run it after any session that creates or moves many files, so the system's self-description never goes stale.

Click-by-click for each: open a chat, invoke skill-creator, describe the skill, review the generated skill file, save it to `Skills/`, then install it by uploading a ZIP of its folder ([step-by-step here](./skills/README.md#how-to-install-a-skill-in-claude)). Test the trigger phrase.

Verification: trigger each skill by its phrase and confirm it does the right thing and saves output to the right folder. For meeting-notes, paste a fake transcript and confirm action items land in your task manager.

## Phase 1.4 — The end-of-session protocol

What you build: one habit that ties the last three phases together. You say "end of session," and Claude works through a fixed list: decisions waiting on you, any lessons it missed, a weekly review of the lessons file, ideas for improving the setup, a recap in your daily note, updated indexes, and a short report.

Why it matters: the next session starts by reading what this one saved. Skip it and you spend the first ten minutes of every session explaining what happened yesterday.

Click-by-click: install the **[end-of-session](./skills/end-of-session/SKILL.md)** skill. The first time you use it, it saves the steps to `Processes/End-of-Session Protocol.md`. That file is yours: change the steps there and Claude follows your version. Then tell Claude:

> "Add a line to CLAUDE.md: follow Processes/End-of-Session Protocol.md whenever I say 'end of session'."

Verification: do a small piece of real work, then say "end of session." Open today's file in `Daily Notes/` and confirm the recap is there and true.

## Phase 1.5 — Your first scheduled task: the simple morning brief

What you build: one scheduled task that, each weekday morning, reads your calendar, your open tasks, and your recent email, and writes a short "here's your day" note to `Daily Notes/`.

Click-by-click:

1. Open **Scheduled** in the left sidebar, choose **New task**, then **Create with Claude**. You can also type `/schedule`.
2. Give it a prompt like: *"Each weekday at 6:30am, read my calendar for today, my open tasks, and emails from the last 18 hours, and write a concise morning brief to Daily Notes with: top 3 priorities, meetings, and anything needing a reply today."*
3. Pick the cadence (weekdays, 6:30am).
4. Save. View it under **Scheduled** in the left sidebar.

Note: where a task runs decides whether your computer has to be on. A task that uses only connected services runs in the cloud, even while your computer sleeps. A task that uses a folder on your computer, as this one does when it saves to your vault, turns on **"Require this computer"** and runs only while the computer is awake and the Claude desktop app is open. Plan any overnight task that touches the vault around a machine that stays awake (Tier 4.6 covers this).

Verification: run the scheduled task on demand (don't wait for morning). Confirm a brief appears in `Daily Notes/` and is accurate against your real calendar and inbox.

**Tier 1 complete when:** Claude reliably follows your hard rules, logs corrections to lessons.md on its own, the five utility skills work, "end of session" leaves a true recap in your daily note, and a morning brief lands automatically. Live here for a week before Tier 2.

---

# TIER 2 — Orchestration (the executive team)

**Goal:** Replace the single morning brief with a coordinated executive system. A **President** skill that orchestrates specialized **VP** roles, a richer daily briefing, and a formal knowledge base. This is where it stops feeling like a chatbot and starts feeling like staff.

**Estimated time:** Several evenings, plus tuning.

## Phase 2.1 — The knowledge loop

What you build: a `knowledge/` structure that captures durable domain knowledge separately from daily noise. Each subject gets its own subfolder with three files.

Click-by-click — tell Claude:

> "In `knowledge/`, create an `index.md` explaining the structure. For each domain I name, create a subfolder with three files: `knowledge.md` (established facts), `hypotheses.md` (things we suspect but haven't confirmed), and `rules.md` (operating rules for that domain). Add a rule to CLAUDE.md: before and after every substantial task, check the relevant domain's knowledge files and update them."

Start with one or two domains you actually work in. Don't pre-build empty folders for domains you don't touch.

Verification: do a real task in one domain, then confirm Claude reads the domain's knowledge files first and writes back anything new it learned.

## Phase 2.2 — Build your first VPs

What you build — three to four VP skills. A VP is just a skill with a defined domain, a defined output (a brief), and trigger phrases. Build the ones that map to your real needs first. The generic roster:

- **VP of AI** — the dispatcher. Routes tasks, researches new automation opportunities, maintains the skill library, and coordinates the others. Build this one first; it's the backbone.
- **VP of Inbox Intelligence** — converts inbound email into structured output: tasks, contact updates, and a daily triage summary. Critically, it *reads* a pre-generated email digest rather than fetching mail live (see Phase 2.4). It never sends — drafts only.
- **VP of Strategy** — monitors your market: competitors, industry news, relevant regulation, macro indicators. Produces a standing intelligence brief.
- **VP of IT / Operations** — watches the health of your own system: are scheduled tasks running, are pipelines fresh, are dashboards current. Your system's mechanic.

Each VP skill should specify: its domain, its trigger phrases, what data it reads, what brief it produces and where it saves it, and the rule that it reads your operating protocol and lessons.md first.

Click-by-click: build each with skill-creator, save to `Skills/`, install, and test by invoking it directly ("run the strategy VP").

Verification: invoke each VP alone. Confirm it produces a coherent brief saved to the right place, using live data, with no invented facts.

## Phase 2.3 — The President orchestrator

What you build: the **President** skill — a coordinator that runs the VPs and synthesizes their briefs into one. Two modes:

- **Briefing mode** — triggered by "good morning," "start my day," or on a schedule. Runs a light pass daily and a deep pass on chosen days (see Tier 4). Produces one consolidated brief.
- **Task mode** — triggered by "President, [do X]." Routes the request to the right VP(s), gathers their output, and returns a synthesized answer with recommended actions.

Click-by-click — tell skill-creator:

> "Build a President skill that coordinates my VP skills. In briefing mode it runs each VP, collects their briefs, and writes one consolidated morning brief to Daily Notes with a short pulse from each domain and a clear 'what needs your decision today' section. In task mode, when I say 'President, [request],' it picks the right VP(s), runs them, and returns one synthesized answer. It must read my operating protocol and lessons.md first, and never include invented facts."

**Operating protocol.** Before building the President, create `Processes/VP Operating Protocol.md` — a shared rulebook every VP and the President reads first: how briefs are formatted, when to escalate to you versus act, response length, and what counts as "done." This keeps ten roles speaking one language.

Verification: say "President, give me a strategy read on [topic]" and confirm it routes to the Strategy VP and returns a synthesized answer. Then run briefing mode on demand and confirm it produces one consolidated brief, not four disconnected ones.

## Phase 2.4 — The data pipeline behind the inbox VP

What you build: a reliable way to get email into the system without the VP fetching it live every time (live fetching is slow, fragile, and hits authentication walls).

The principle: **a cloud-direct primary path, pre-staged on a clock.** A small scheduled task pulls recent email and writes a plain "digest" file to a folder; the Inbox VP simply reads the newest digest. This decouples "get the data" from "use the data" and makes the whole thing far more robust.

Click-by-click:

1. Create a scheduled task that, several times a day, reads recent email through your connected email account and writes a dated digest file to `References/Email Digest/` (subject, sender, one-line summary, and whether it needs a reply).
2. Point the Inbox VP at "the newest digest file by modification time" — never a fixed filename.

Verification: run the digest task on demand, confirm a digest file appears, then run the Inbox VP and confirm it reads that file (not the live mailbox) and produces triage output.

## Phase 2.5 — Advisory skills (decision support)

What you build — two skills that make *you* a better decision-maker:

- **council** — an advisory board of several named personas that debate a hard question across rounds (analyze → challenge → revise → recommend). For meaty strategic questions, not routine lookups.
- **honest-thinking-partner** — a single candid voice that stress-tests your reasoning: surfaces unstated assumptions, counter-arguments, blind spots, and renders a verdict. Triggers on "poke holes," "stress test this," "what am I missing," "push back."

Also add a lightweight always-on **assumption audit**: a rule in CLAUDE.md that whenever you share a plan or decision, Claude surfaces one unstated assumption before engaging. The skill catches the times you remember to ask; the rule catches the rest.

Verification: ask honest-thinking-partner to challenge a real decision you're weighing. Confirm it pushes back substantively rather than agreeing.

**Tier 2 complete when:** the President produces one coherent consolidated brief on schedule, each VP works standalone, the email digest pipeline feeds the Inbox VP, and the knowledge loop is updating itself. This is a genuinely powerful system — many people should stop here for a month before Tier 3.

---

# TIER 3 — Domain depth (revenue & content engine)

**Goal:** Turn the executive team toward growth: a sales/CRM VP, a marketing VP, a legal/compliance VP, and a full content pipeline that drafts, optimizes, and distributes your writing in your own voice.

**Estimated time:** One to two weeks, content pipeline being the bulk.

## Phase 3.1 — Capture your voice

What you build: a **voice profile** in `References/` — a detailed description of how you write, with rules and banned phrases ("zero tolerance for AI-sounding language"). Every content skill reads this first. Without it, everything sounds like a robot and readers can tell.

Click-by-click: install the **[voice-prompt](./skills/voice-prompt/SKILL.md)** skill and say "build my voice profile." You can do this as early as Tier 1; it helps with every email. Without the skill, tell Claude:

> "Interview me about my writing voice — sentence length, tone, words I never use, words I favor, how I open and close. Then write a voice profile to References/ and add a rule to CLAUDE.md: read the voice profile before writing anything in my voice — emails, posts, articles, proposals."

Verification: have Claude draft a short post, then a second draft after reading the voice profile. The difference should be obvious.

## Phase 3.2 — Revenue VPs

What you build:

- **VP of Sales** — owns your pipeline: reads your CRM, tracks deals and stages, watches the funnel, flags stalled deals and renewals, drafts (never sends) follow-ups. Connect your CRM as a connector first.
- **VP of Marketing** — owns content, website copy, SEO, and brand voice. Orchestrates the content sub-skills below.
- **VP of Finance** — works as your CFO: watches cash, keeps a 13-week forecast, explains the monthly numbers, and works through big money decisions with the arithmetic shown. Never moves money.
- **VP of Legal / Compliance** — reviews contracts, marketing copy, and any external content against your rules and relevant regulation. Functions as a careful first-pass reviewer, not a replacement for counsel.
- **VP of IP** — keeps a register of inventions, brand names and trade secrets, watches their deadlines, and warns you before something unprotected goes public. Prepares work for your attorney; doesn't replace one.

Click-by-click: install the starter versions, **[vp-sales-marketing](./skills/vp-sales-marketing/SKILL.md)** (both halves in one skill, which suits most small businesses), **[vp-finance](./skills/vp-finance/SKILL.md)**, **[vp-legal](./skills/vp-legal/SKILL.md)** and **[vp-ip](./skills/vp-ip/SKILL.md)**. Each interviews you the first time to fit your business. Connect the underlying tool (CRM for Sales, accounting software for Finance) and test each one alone. The President picks up whichever VPs you've installed.

Verification: ask the Sales VP for a pipeline read against live CRM data; confirm numbers are pulled live, not estimated. Ask Legal to review a sample of marketing copy against your no-guarantees rule.

## Phase 3.3 — The content pipeline

What you build: an **orchestrator** skill plus specialized sub-skills, so one command takes a piece of writing from blank page to published and distributed. Build the sub-skills first, then the orchestrator that chains them.

Sub-skills:

- **content-workflow (orchestrator)** — runs the whole pipeline in phases: draft → your review → publish → distribute.
- **SEO optimizer** — scores a draft, rewrites it for search, re-scores.
- **AEO/GEO optimizer** — makes content citable by AI answer engines (ChatGPT, Perplexity, Claude, AI Overviews), which is increasingly where discovery happens.
- **hook generator** — produces many opening-line variants for social posts.
- **note/short-post generator** — spins long-form into short social notes.
- **distribution drip** — schedules a sequence of short posts over several days from one article.
- **infographic generator** — produces a branded visual to accompany a post.

Click-by-click: build each sub-skill, then build the orchestrator and tell it the order to call them. Put a **confidentiality/voice gate** at the front: nothing gets drafted without reading the voice profile, and nothing goes external without passing your sensitive-terms check.

Verification: run the orchestrator end to end on a real topic. Confirm it drafts in your voice, optimizes, stops for your approval before publishing, and only then generates the distribution pieces.

## Phase 3.4 — A domain-specific operational VP (template)

What you build: one VP tailored to whatever your business actually *does* — the operational core competitors can't copy. This is deliberately a template, because it's the part only you can specify.

How to define yours, regardless of industry: name the single workflow that *is* your business — the recurring operational loop you'd hire a dedicated person to watch. Then answer four questions about it: what information comes in (reports, orders, tickets, filings, readings), how often it arrives, what decisions it should drive, and what you want out (a brief, a flag, a dashboard, a queue). Any operational core fits this shape — a steady inflow of data, a set of decisions it informs, and an output you act on. That description, not any prescribed template, is what you hand to skill-creator.

Click-by-click: describe your core operational workflow to skill-creator using the four questions above. Build the VP, wire its data feed using the same pre-staged pattern from Phase 2.4, and register it with the President.

Verification: feed it a real (or realistic sample) report and confirm the brief it produces would actually change a decision you make.

**Tier 3 complete when:** content flows through one orchestrated command in your voice, the revenue VPs pull live data, and your one domain-specific VP produces decision-grade output.

---

# TIER 4 — Hardening & scale (fully operational)

**Goal:** Make the system reliable enough to trust unattended, observable enough to debug, cheap enough to run daily, and resilient enough to survive a crash. This is the difference between a demo and an operating system.

**Estimated time:** A few evenings; mostly set-and-forget once done.

## Phase 4.1 — Deep vs light briefing cadence

What you build: two briefing depths. A **light** daily brief (fast pulse from each VP) runs every morning. A **deep** brief (full analytical cycle, every VP runs its complete process) runs on two chosen days — for example Sunday and Wednesday. This keeps daily cost low while still getting thorough analysis twice a week.

Click-by-click: update the President skill and its scheduled task so the cadence is light Monday–Saturday and deep on your two chosen days. Set the schedule to fire once, before you wake.

Verification: confirm the deep-day brief is materially more thorough than a light-day brief, and that each fires once at the right time.

## Phase 4.2 — Cost control discipline

What you build: a guardrail against runaway usage. Scheduled tasks that spawn sub-agents multiply cost fast.

The rule to adopt: **before scheduling any task that spawns sub-agents or fires more than once a day, have the VP of AI review the schedule and the sub-agent count for cost.** A common, expensive mistake: a cron-style schedule written as a list of hours fires at *every* listed hour, not as a window — a task you thought ran once can run seven times a night, each spawning several agents.

Click-by-click: add this review gate as a rule in CLAUDE.md and to the VP Operating Protocol. When you build a new scheduled task, run the proposed schedule past the VP of AI first.

Verification: ask the VP of AI to audit your current scheduled tasks and report the total agent-sessions per week. Confirm the number is one you're comfortable paying for.

## Phase 4.3 — A watchdog on the overnight run

What you build: a second, tiny scheduled task that fires after your main overnight briefing and checks whether it actually completed — and tells you if it crashed or never fired. Unattended automation that fails silently is worse than no automation.

Click-by-click: create a scheduled task ~30–60 minutes after the President's run that checks for a "completed" marker the President writes at the end of its run, and writes an alert to `Daily Notes/` (or messages you) if the marker is missing.

Verification: temporarily break the President's run (or just check the marker logic), confirm the watchdog reports the failure.

## Phase 4.4 — Dashboards

What you build: at-a-glance views of the things you check repeatedly. Two good options, no hosting required for the first:

- **Live artifacts** — a self-contained page Claude saves that pulls fresh data from your connectors each time you open it. Ideal for a personal status page (open tasks, pipeline, today's brief). Ask Claude: *"Make me a live artifact I can reopen each morning that shows my open tasks, this week's meetings, and pipeline summary."*
- **Hosted dashboard** — for something you want to share with a team or a client, Claude can build and deploy a simple web dashboard. This is more involved and optional.

Verification: open the artifact, hit reload, confirm the data refreshes from live sources.

## Phase 4.5 — Backups

What you build: an automatic copy of the entire vault somewhere off the machine. The vault is now your business's memory — losing it is unacceptable.

Click-by-click: point your vault folder at a synced cloud drive (so it's continuously backed up), and/or create a scheduled task that copies the vault to a separate backup location on a cadence. Confirm the backup is one-way (it never writes back into your working vault).

Verification: confirm a recent copy of the vault exists in the backup location and updates without your intervention.

## Phase 4.6 — Reliability model (advanced, optional)

What you build: if you run heavy automation, consider splitting work across two machines — one for time-critical, deterministic jobs (data staging, anything that must fire on an exact clock) and one for the token-intensive agent fleet — synced through a shared folder. This is genuinely advanced and unnecessary for most readers; note it here so you know the ceiling exists. A single always-on machine is fine for the great majority of businesses.

Verification (if attempted): confirm a skill edit made on one machine appears on the other through the sync, and that each machine only runs the jobs assigned to it.

**Tier 4 complete when:** briefings run unattended at two depths, a watchdog reports failures, you know your weekly cost and control it, the vault is backed up, and you have at least one live dashboard.

---

## Master inventory — everything you'll build

### Skills (generalized names)

| Skill | Tier | Purpose |
|---|---|---|
| skill-creator | 1 | Build and edit all other skills |
| daily-log (diary) | 1 | Journal significant daily events |
| meeting-notes | 1 | Structure notes/transcripts, extract & route actions |
| schedule | 1 | Create/edit scheduled tasks in plain English |
| voice-prompt | 1 | Learn how you write; keep every draft in your voice |
| vault-index | 1 | Rebuild folder indexes to match disk |
| end-of-session | 1 | Close out a session: lessons, proposals, daily note, indexes, report |
| VP of AI | 2 | Dispatcher, automation R&D, skill library |
| VP of Inbox Intelligence | 2 | Email → tasks + daily triage (reads digest) |
| VP of Strategy | 2 | Market, competitor, regulatory, macro intel |
| VP of IT / Operations | 2 | System health, pipelines, dashboards |
| President | 2 | Orchestrates VPs; briefing + task modes |
| council | 2 | Multi-persona debate for hard questions |
| honest-thinking-partner | 2 | Single-voice reasoning stress test |
| VP of Sales | 3 | CRM, pipeline, funnel, renewals (drafts only) |
| VP of Marketing | 3 | Content, SEO, brand, website |
| VP of Finance | 3 | CFO: cash, forecast, budget, money decisions |
| VP of Legal / Compliance | 3 | Contract & content review vs rules/regulation |
| VP of IP | 3 | Inventions, brands, trade secrets, deadlines |
| content-workflow | 3 | Orchestrates the content pipeline |
| SEO optimizer | 3 | Score → rewrite → re-score for search |
| AEO/GEO optimizer | 3 | Make content citable by AI answer engines |
| hook generator | 3 | Many opening-line variants |
| note/short-post generator | 3 | Long-form → short social notes |
| distribution drip | 3 | Schedule a multi-day post sequence |
| infographic generator | 3 | Branded visual per post |
| domain-operations VP | 3 | Your business's core workflow (template) |

### Scheduled tasks

| Task | Tier | Cadence | What it does |
|---|---|---|---|
| Simple morning brief | 1 | Weekday AM | Calendar + tasks + email → Daily Notes |
| Email digest | 2 | Several times/day | Pull email, write digest file for Inbox VP |
| President briefing (light) | 2→4 | Daily AM | Consolidated pulse brief |
| President briefing (deep) | 4 | 2 chosen days | Full analytical cycle, all VPs |
| Overnight watchdog | 4 | After briefing | Reports if the briefing crashed/didn't fire |
| Vault backup | 4 | Daily/weekly | One-way copy of vault off-machine |
| Content distribution drip | 3 | Per campaign | One short post/day from an article |

### Rules (in `.claude/rules/` and CLAUDE.md)

No-speculation · Drafts-only email · Confidentiality/sensitive-terms gate (if external content) · No-guarantees (no promised legal/financial outcomes) · Cloud-direct data feeds (no live-fetch dependence) · Scheduled-task cost-review gate · Assumption audit (always-on).

---

## Build order & dependency map

```
Tier 0  Install → Vault folder → Connect tools → CLAUDE.md → Folder skeleton
   │
Tier 1  Hard rules → lessons.md loop → skill-creator → utility skills → end-of-session → first scheduled brief
   │
Tier 2  Knowledge loop → VPs (AI first) → Operating Protocol → President → email digest pipeline → advisory skills
   │
Tier 3  Voice profile → Sales/Marketing/Legal VPs → content sub-skills → content orchestrator → domain-ops VP
   │
Tier 4  Light/deep cadence → cost gate → watchdog → dashboards → backups → (optional) two-machine
```

Hard dependencies to respect: skill-creator before any other skill; the Operating Protocol and at least one VP before the President; the email digest pipeline before relying on the Inbox VP; the voice profile before any content skill; the cost-review gate before adding heavy scheduled tasks.

---

## Common failure modes (learn from a system already built)

- **Skipping the voice profile.** Content reads as AI-written and undermines trust. Build it before any content skill.
- **Live-fetching email inside a VP.** Slow and fragile; it breaks on authentication. Always pre-stage data to a file on a clock and have the VP read the file.
- **Mis-written schedules.** A list of hours fires at every hour, not as a window. Always have the cost gate review a new schedule.
- **Silent overnight failures.** Without a watchdog you won't know the brief didn't run until you notice it's missing. Build the watchdog.
- **Letting indexes go stale.** After bulk file changes, run vault-index so the system's self-description stays accurate.
- **Building empty structure.** Don't pre-create knowledge folders or VPs for domains you don't actually work in. Build to real need.
- **Advancing tiers too fast.** Each tier should run for real for days before you add the next. The system compounds only if each layer is trustworthy.

---

## What "fully operational" looks like

When the build is complete, a normal morning looks like this: before you wake, a scheduled task has pulled your email into a digest and your President has run every VP and written one consolidated brief to your Daily Notes — top priorities, what needs your decision, a pulse from strategy, sales, marketing, operations, and your inbox. A watchdog has confirmed it all ran. You read one document over coffee. During the day you say "President, [do X]" and the right specialist handles it. When you correct something, the system remembers forever. When you write, it sounds like you. Twice a week you get a deep analytical pass. Your whole operating memory is backed up automatically. You built all of it in plain English, and you can hand the entire folder to someone else and they can run it.

That's the destination. Start at Tier 0 this afternoon.

---

*Sources for current setup mechanics: [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) · [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork) · [Browse skills, connectors, and plugins in one directory](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory) · [Claude Desktop changelog](https://claude.com/docs/cowork/changelog) · [Release notes](https://support.claude.com/en/articles/12138966-release-notes). Confirm current plan requirements and exact menu labels in the Claude app, as they change.*

---

## Changelog

Each entry records what changed, the date it was verified, and the source. Newest first. The "Last verified" date in the header reflects the most recent successful check, even when nothing changed.

| Date verified | Change | Type | Source |
|---|---|---|---|
| 2026-12-29 | Added four optional VPs: vp-sales-marketing, vp-finance, vp-legal and vp-ip. The President and the VP Operating Protocol now list who owns what. | addition | Not applicable |
| 2026-12-29 | Added the voice-prompt skill, which builds the voice profile from Phase 3.1 and keeps it current. | addition | Not applicable |
| 2026-12-29 | Scheduled tasks: replaced "run only while the computer is awake" with the current rule. Cloud tasks run on their own; a task that uses a local folder requires the computer. | fix | [Schedule recurring tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork) |
| 2026-12-29 | Installing skills: replaced the old menu steps with ZIP upload under Plugins or Customize, and added what an Enterprise owner has to turn on. | fix | [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| 2026-12-29 | Getting started: Chat and Cowork may now be combined; removed `/setup-cowork`, which the help page no longer mentions; connectors are connected one by one; added the Ultra plan. | fix | [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) |
| 2026-12-29 | Fixed the header of two skills that could be refused on upload: skill-fleet-auditor (could not be read) and honest-thinking-partner (description over 1,024 characters). | fix | [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| 2026-12-29 | Added the end-of-session skill and protocol (new Phase 1.4; the first scheduled task is now Phase 1.5). President: start and completed markers, reuse of today's brief, and carrying on when a source fails. | addition | Not applicable |
| 2026-06-30 | Corrected the Cowork entry flow in Phases 0.1-0.2: you enter via the Chat/Cowork mode selector and the "Cowork" tab (which switches to "Tasks" mode), not a "Work in a folder" option. Removed the stale "Work in a folder" label. | fix | [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) (fetched 2026-06-30) |
| 2026-06-29 | Corrected the Claude Desktop changelog source link to the current slug (docs/cowork/changelog); the previously listed docs/cowork/claude-desktop-changelog slug was wrong. | fix | https://claude.com/docs/cowork/changelog |
| 2026-06-29 | Re-verified plan tiers (Pro, Max, Team, Enterprise; macOS/Windows only), /setup-cowork, /schedule, the scheduled-task awake/app-open caveat, the Customize sidebar menu, and the browse-directory slug against the Cowork help center and Release notes. No changes. | verified -- no change | https://support.claude.com/en/articles/12138966-release-notes |
| 2026-06-28 | Added scheduled-task caveat to Phase 1.4: tasks run only while the computer is awake and the desktop app is open; a missed run fires once when the machine wakes or the app reopens. | fix | https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork |
| 2026-06-28 | Corrected the "Browse skills, connectors, and plugins" source link to the current slug (browse-skills-connectors-and-plugins-in-one-directory). | fix | https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory |
| 2026-06-28 | Added Anthropic's official Claude Desktop changelog and Release notes to the Sources line so readers can self-check between weekly verifications. | fix | https://claude.com/docs/cowork/changelog |
| 2026-06-28 | Initial publication. Setup steps verified against Anthropic's Cowork help center. | baseline | Claude help center (linked above) |

