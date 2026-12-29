# Skills

A **skill** is a small instruction set that Claude can trigger by name. Think of it as teaching Claude one specific job — "log my day," "clean up these meeting notes," "run my morning briefing" — so you don't have to explain it every time.

This folder holds ready-made skills the playbook references. They are generic templates: clean, with no personal or company details. They come in two tiers. **Build them in order** — the ones lower down depend on the ones above.

---

## Tier 1 — Utility skills (build these first)

The everyday workhorses. Start with **skill-creator**; you'll use it to build and edit everything else.

| Skill | Purpose |
|---|---|
| **[skill-creator](./skill-creator/SKILL.md)** | Builds and edits all your other skills. Install this one first. |
| **[daily-log](./daily-log/SKILL.md)** | Keeps a running journal of what happened each day. |
| **[meeting-notes](./meeting-notes/SKILL.md)** | Turns rough notes or a transcript into clean notes, pulls out action items, and files them. |
| **[voice-prompt](./voice-prompt/SKILL.md)** | Learns how you write, from a short interview and a few samples, and makes every draft sound like you. |
| **[schedule](./schedule/SKILL.md)** | Helps you set up tasks that run automatically on a clock, in plain English. |
| **[vault-index](./vault-index/SKILL.md)** | Keeps each folder's index up to date so your system's "table of contents" never goes stale. |

---

## Tier 2 — Orchestration (the executive team)

Once the utilities are working and you've lived with them for a week or two, stand up the executive team: a **President** that coordinates specialized **VP** roles into one consolidated briefing. Build them in the order below — the President needs at least one VP and the operating protocol to exist first, and every VP leans on the VP of AI.

| Skill | Purpose |
|---|---|
| **[lessons-loop](./lessons-loop/SKILL.md)** | The self-improvement loop: captures every correction to `Task Board/lessons.md` the instant it happens, and reads it at session start. Set this up early. |
| **[end-of-session](./end-of-session/SKILL.md)** | Closes out a work session: decisions waiting on you, missed lessons, a weekly lessons review, proposals, the daily note, indexes, and a short report. Say "end of session". Set this up right after lessons-loop. |
| **[vp-ai](./vp-ai/SKILL.md)** | The dispatcher. Routes tasks, researches automation opportunities, maintains the skill library, reviews schedules for cost. Build this VP first. |
| **[vp-inbox-intelligence](./vp-inbox-intelligence/SKILL.md)** | Turns inbound email into tasks and a daily triage summary. Reads a pre-staged digest file — never live-fetches, never sends. |
| **[vp-strategy](./vp-strategy/SKILL.md)** | Monitors your market, competitors, regulation, and macro conditions; produces a standing intelligence brief. |
| **[vp-operations](./vp-operations/SKILL.md)** | Watches the health of your own system: are scheduled tasks firing, feeds fresh, dashboards current. |
| **[vp-it](./vp-it/SKILL.md)** | The technical owner: watches scheduled jobs, data feeds, dashboards, and integrations, tracks build progress, and owns incident response through to a verified fix. Goes deeper than Operations; reads code and systems read-only. |
| **[vp-data-security](./vp-data-security/SKILL.md)** | The standing owner of your security posture: permission-scope audits, secrets hygiene, a recurring security scan, and a risk screen on proposed changes before they go live. |
| **[vp-sales-marketing](./vp-sales-marketing/SKILL.md)** | Watches the pipeline, finds follow-ups and stalled deals, plans and drafts marketing. Sends nothing. |
| **[vp-finance](./vp-finance/SKILL.md)** | Works as your CFO: cash, a 13-week forecast, budget, what's owed, and big money decisions. Never moves money. |
| **[vp-legal](./vp-legal/SKILL.md)** | First read on contracts in plain English, contract dates, risky claims, and questions for your lawyer. Not a lawyer. |
| **[vp-ip](./vp-ip/SKILL.md)** | Tracks inventions, brand names and trade secrets, their deadlines, and what to ask your attorney before going public. Not a lawyer. |
| **[president](./president/SKILL.md)** | Orchestrates the VPs. Briefing mode runs each VP and writes one consolidated brief; task mode ("President, do X") routes a directive to the right VP(s). Build this last. |

### Two supporting pieces the executive team reads

The Tier 2 skills depend on two files that are **not** skills but live alongside them in the repo:

- **The VP Operating Protocol** — [`VP-OPERATING-PROTOCOL.md`](../VP-OPERATING-PROTOCOL.md) at the repo root. This is the shared rulebook every VP and the President reads first: brief format, when to escalate vs. act, response length, what "done" means. Copy it into your workspace at `Processes/VP Operating Protocol.md`.
- **The hard-stop rules** — the [`rules/`](../rules/) folder at the repo root. These non-negotiable rules override default behavior. **Copy them into a hidden `.claude/rules/` folder in your own workspace** — that's where Claude reads them automatically. See [rules/README.md](../rules/README.md) for the list and how they attach.

---

## Tier 3 — Maintenance and thinking tools

Optional additions once Tiers 1 and 2 are running and you've lived with them for a while. Two groups: keep-it-healthy utilities that watch the system you've already built, and thinking tools you invoke by hand when you want them. None of these are dependencies for anything above — add the ones that match a real need, skip the rest.

### Keep-it-healthy utilities

| Skill | Purpose |
|---|---|
| **[skill-fleet-auditor](./skill-fleet-auditor/SKILL.md)** | A monthly, propose-only audit of your whole `Skills/` library. Catches drift — a renamed role still referenced in five skills, a dead file path, a retired ID still being flagged. Never edits a skill; it hands you a list. |
| **[claude-md-audit](./claude-md-audit/SKILL.md)** | Audits your CLAUDE.md instruction files for bloat and cumulative overload, so adherence doesn't quietly degrade as the files grow. |
| **[heartbeat-watchdog](./heartbeat-watchdog/SKILL.md)** | A once-a-day watchdog that catches a scheduled job which silently stopped running — the failure nothing else tells you about. |
| **[vault-wiki-compiler](./vault-wiki-compiler/SKILL.md)** | Scans your notes for new facts, proposes where each belongs in a `knowledge/` base, and flags contradictions. Propose-only; you approve before anything files. |
| **[publish-gate](./publish-gate/SKILL.md)** | A single pre-publish check for anything going public. Runs your own confidentiality list plus screens for over-promising and machine-sounding copy, and returns one PASS/FAIL. Reports only; never edits or publishes. |

### Thinking tools

| Skill | Purpose |
|---|---|
| **[honest-thinking-partner](./honest-thinking-partner/SKILL.md)** | A single candid voice that pressure-tests your reasoning — assumptions, blind spots, what you're avoiding — and ends with an honest verdict. Fire it with "poke holes" or "am I wrong". |
| **[council](./council/SKILL.md)** | A six-advisor panel that debates a big question across three rounds (analysis, a Contrarian's pushback, revision) and delivers one synthesized recommendation. For weighty decisions, not quick lookups. |

---

## Recommended build order

```
Tier 1:  skill-creator → daily-log → meeting-notes → voice-prompt → schedule → vault-index
   │
Tier 2:  lessons-loop → end-of-session → VP Operating Protocol + rules → vp-ai → vp-inbox-intelligence
         → vp-strategy → vp-operations → president
```

Hard dependencies to respect: **skill-creator** before any other skill; the **operating protocol and at least one VP** before the President; a **pre-staged email digest** (a scheduled task) before relying on the Inbox VP. Don't build a VP for a domain you don't actually work in yet — build to real need.

**Which VPs to pick.** Start with vp-ai, vp-strategy and vp-operations. The others (vp-inbox-intelligence, vp-it, vp-data-security, vp-sales-marketing, vp-finance, vp-legal, vp-ip) are optional. Add one when you have real work for it, and install the President again only if you've changed it: it runs whichever VPs you have.

---

## How to install a skill in Claude

You need two things: the skill's folder, and a ZIP of it. Claude can make the ZIP for you.

### Step 1: Make the ZIP

1. Download this repo (green **Code** button, then **Download ZIP**), unzip it, and move it into your workspace folder.
2. In a session with your workspace folder connected, paste this, changing the name to the skill you want:

> "Find the `daily-log` skill in the claude-setup folder. Tell me in one sentence what it does. Copy its folder into my `Skills` folder, then make a ZIP of it with the skill folder itself at the top level. Tell me where the ZIP is."

### Step 2: Upload it

- **If you see "Plugins" in the left sidebar:** click **Plugins**, then **Add**, then **Upload plugin**, and choose the ZIP.
- **If you see "Customize" instead:** click **Customize**, then **Skills**, then the **+** button, then **Create skill**, then **Upload a skill**, and choose the ZIP.

### If it doesn't work

- **There is no upload option.** On a company (Enterprise) plan, an owner has to turn on **Skills** and **Code execution and file creation** in **Organization settings > Plugins & skills**, on the **Policy** tab. Send them that line.
- **The upload is refused.** The folder name has to match the `name` at the top of the skill's `SKILL.md`, and the ZIP has to contain the folder, not only the files inside it. Ask Claude to check both and make the ZIP again.

### After installing

Start a new session and type one of the skill's **trigger phrases** (listed at the top of each skill's file). For example, "log this" should fire daily-log. If it responds the way the skill describes, you're set.

**When you change a skill later, upload it again.** Editing the copy in your `Skills/` folder does not change the installed one.

---

## A tip on customizing

These templates use generic folder names like `Daily Notes/` and `Task Board/`, which match the folder skeleton the playbook has you build, and refer to your tools generically ("your task manager," "your connected email," "your CRM"). If you name things differently, just tell Claude to update the skill to match — the easiest way to edit any skill is to ask **skill-creator** to do it for you.
