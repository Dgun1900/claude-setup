# Starter Skills

A **skill** is a small instruction set that Claude can trigger by name. Think of it as teaching Claude one specific job — "log my day," "clean up these meeting notes," "build me a new skill" — so you don't have to explain it every time.

This folder holds five ready-made starter skills the playbook references. They are generic templates: clean, with no personal or company details. Install the ones you want, then customize them to fit how you work.

## The five starter skills

| Skill | What it does |
|---|---|
| **[skill-creator](./skill-creator/SKILL.md)** | Builds and edits all your other skills. Install this one first — you'll use it to make everything else. |
| **[daily-log](./daily-log/SKILL.md)** | Keeps a running journal of what happened each day. |
| **[meeting-notes](./meeting-notes/SKILL.md)** | Turns rough notes or a transcript into clean notes, pulls out action items, and files them. |
| **[schedule](./schedule/SKILL.md)** | Helps you set up tasks that run automatically on a clock, in plain English. |
| **[vault-index](./vault-index/SKILL.md)** | Keeps each folder's index up to date so your system's "table of contents" never goes stale. |

## How to install a skill in Claude

You have two easy options. Both work — pick whichever feels simpler.

### Option A — Let Claude install it (easiest)

1. Open a Cowork chat with your workspace folder connected.
2. Save the skill's folder (for example, the `skill-creator` folder) into your workspace's `Skills/` folder.
3. Ask Claude: *"Install the skill in my Skills/skill-creator folder."*
4. Claude walks you through it.

### Option B — Use the Customize menu

1. In the Claude desktop app, open the **Customize** menu in the left sidebar. This is where plugins, skills, and connectors all live in one place.
2. Choose **Skills**.
3. Add the skill from the folder where you saved it.

### After installing

Test it by typing one of its **trigger phrases** (listed at the top of each skill's file). For example, `log this` should fire the daily-log skill. If it responds the way the skill describes, you're set.

## A tip on customizing

These templates use generic folder names like `Daily Notes/` and `Meetings/`, which match the folder skeleton the playbook has you build. If you name your folders differently, just tell Claude to update the skill to match. The easiest way to edit any skill is to ask **skill-creator** to do it for you.
