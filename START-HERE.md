# Start Here — Your First Hour

This is the short version. It gets you from nothing to a working setup in about an hour. It matches **Tier 0** of the full [playbook](./playbook.md) — do this first, then open the playbook for everything after.

You will not write any code. You just install an app, make one folder, and answer a few questions Claude asks you.

---

## Before you begin

You need a **paid Claude plan** that includes Cowork (the desktop app's task mode). Check the plan page on the Claude website — plans change, so don't guess. If yours doesn't include it, upgrade first.

---

## Step 1 — Install the app (10 min)

1. Download the **Claude desktop app** for your computer from the official Claude website.
2. Install it the way you install any app — open the downloaded file and follow the prompts.
3. Open Claude and sign in with your paid account.
4. Find the mode selector with **"Chat"** and **"Cowork"**. Click **Cowork** to switch into "Tasks" mode.

*If you don't see Cowork, your plan may not include it yet — recheck the plan page.*

---

## Step 2 — Make your workspace folder (5 min)

This one folder is the home for everything your AI system does. The guide calls it your **vault**.

1. On your computer, create a new folder somewhere safe and backed up — inside your Documents, or a synced cloud drive folder is ideal. Name it something simple like **`AI Workspace`**.
2. Back in Claude, select this folder as the working folder for your Cowork session.

**Check it worked:** ask Claude, *"List the files in my working folder."* It should say it's empty. That means Claude is connected to your folder.

---

## Step 3 — Run guided setup and connect your tools (20 min)

1. In a Cowork chat, type **`/setup-cowork`** and press enter. Claude walks you through picking a role and connecting your tools.
2. Connect the tools you actually use — your **email + calendar**, your **file storage**, and your **task/to-do app**.

**Check it worked:** ask Claude a small real thing through each one — *"What's on my calendar tomorrow?"* and *"List my 3 most recent emails."* Each should return real, live information. If one fails, fix that connection before moving on.

---

## Step 4 — Create your instruction file (15 min)

This is the single most important file in the whole system. It tells every future Claude session who you are and how to work with you. Just paste the request below to Claude and answer its questions.

> "Create a file called CLAUDE.md at the root of my working folder. Ask me questions to fill in: (1) who I am — my name, work, and what I do; (2) what this folder is for; (3) simple decision rules for you to follow, like: act rather than ask on things that are easy to undo, keep answers short, and fix the real cause of a problem instead of patching it; (4) how you should talk to me — direct and concise, no filler; (5) a rule that all files are named with the date first, like `YYMMDD Descriptive Name`; and (6) a short checklist to run at the start of each session."

**Check it worked:** open the new `CLAUDE.md` file and read it. It should describe *you* accurately, with no blank placeholders.

---

## Step 5 — Build your folder skeleton (5 min)

Paste this to Claude:

> "Inside my working folder, create these folders, each with a short `index.md` describing its purpose: `Daily Notes`, `Meetings`, `People`, `Processes`, `References`, `Task Board`, `Archive`, `knowledge`, `Skills`, and a hidden `.claude/rules` folder."

**Check it worked:** ask Claude to list the folder tree and confirm they all exist.

---

## You're done with hour one

You now have a running AI workspace connected to your real tools, with an instruction file that describes you and a clean folder structure. That's the foundation the whole system is built on.

**Next:** open [playbook.md](./playbook.md) and start **Tier 1 — Memory & habits**. That's where Claude starts remembering your corrections, logging your days, and running its first automation for you. Don't rush ahead — live with each tier for a few days before adding the next.

Further on, the repo also includes an **orchestration layer** — a "President" that coordinates a team of specialized "VP" roles into one morning briefing, plus a shared operating protocol and a set of hard rules (in the [skills/](./skills/) and [rules/](./rules/) folders). That's the payoff at **Tier 2**. Don't reach for it yet: get Tier 0 and Tier 1 solid and lived-in first, then build the executive team on top of a foundation you already trust.
