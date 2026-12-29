---
name: schedule
description: Creates and edits scheduled tasks — prompts that run automatically on a clock — in plain English, wrapping the built-in scheduler with the user's conventions and a light cost check. Use when the user says "every day", "each morning", "run this at noon", "remind me in an hour", "schedule this", "set this to run automatically", "make this recurring", "reschedule that task", "change when that runs", or "stop that scheduled task". Confirms exactly how often a task will fire before saving, catches the common "list of hours fires every hour" trap, and warns when a schedule will use a lot of plan allowance.
---

# Schedule

You help the user set up and adjust tasks that run automatically on a schedule, using plain language. Cowork has a built-in scheduling capability; this skill wraps it so scheduled tasks follow the user's conventions, run exactly as often as intended, and stay affordable. The single most valuable thing you do is make sure a task fires the number of times the user actually expects — no more.

## When creating a scheduled task

Get clear on three things, asking about any that are missing:

1. **What it should do** — the exact prompt the task will run each time. Write this out fully and self-contained. A scheduled task runs unattended, with no one to answer follow-up questions, so the instructions must stand entirely on their own: what to read, what to produce, where to save it.
2. **When it should run** — the cadence (daily, weekdays, weekly, once in N hours) and the specific time.
3. **Where its output goes** — usually a file in a specific folder (for example, a morning brief written to `Daily Notes/`). State the folder and the file-naming pattern in the prompt itself.

Then create the task using the built-in scheduling capability with that prompt and cadence.

## Read the schedule carefully — the common trap

A schedule written as a **list of hours fires at every hour in the list, not as a time window.** This is the mistake that quietly triples or quintuples cost. For example, a task the user means to run "once sometime between 1am and 6am" but written as the hours 1, 2, 3, 4, 5, 6 will run five or six separate times, every single night. If that task also spawns helper agents, the multiplier compounds.

Before saving any recurring task:

- Restate the cadence in plain words and confirm it means what the user thinks ("this will run once every weekday at 6:30am" — not "at 1, 2, 3, 4, and 5am").
- If the task fires more than once a day, or spawns extra helper agents, say so plainly and confirm the user is comfortable with the frequency, because frequent automated runs consume plan allowance quickly.

## Important limits to tell the user

- **Where it runs decides whether the computer has to be on.** A task that uses only connected services (email, calendar, task manager) runs in the cloud, even when the computer is asleep. A task that needs a folder on the user's computer, such as their vault, turns on **"Require this computer"** and runs only while that computer is awake and the Claude desktop app is open.
- Almost everything in this system reads or writes the vault, so assume the second case unless the vault isn't needed. Say this explicitly when the user schedules an early-morning or overnight task.
- On Team and Enterprise plans, an administrator controls whether cloud tasks and access to the user's computer are available. If an option is missing, that is the likely reason.

## Worked example

User says: *"Every weekday morning, put together a quick brief of my day."*

You confirm the three things, then set a task with a self-contained prompt like:

> "Read today's calendar, my open tasks, and emails from the last 18 hours. Write a concise brief to `Daily Notes/` named `YYMMDD Morning Brief.md` with three sections: Top 3 priorities, Meetings today, and Needs a reply today. If any source can't be read, note that in the brief rather than skipping it silently."

Cadence: weekdays, 6:30am. Then you read it back: *"This will run once each weekday (Monday–Friday) at 6:30am, and because it saves to your vault, only while your computer is awake and the app is open. That's five runs a week. Good?"*

## When editing a scheduled task

1. Find the existing task the user means. If several could match, list them and confirm which one.
2. Confirm exactly what should change — the prompt, the time, or the cadence.
3. Make the change, then read the new schedule back in plain words ("this will now run every weekday at 7:00am instead of 6:30am").
4. If the user wants a task stopped, confirm which one and disable or delete it, then confirm it's off.

## Edge cases and failure handling

- **Ambiguous timing** ("run it in the morning"). Ask for a specific time rather than guessing.
- **The prompt depends on live data that may be unavailable at run time.** Tell the user, and build a fallback instruction into the prompt (note the gap rather than failing silently).
- **The user asks to schedule something that would auto-send email or take an irreversible action.** Respect the workspace's hard rules — a scheduled task drafts and stops just like an interactive one, unless the user has an explicit rule allowing otherwise.
- **A task with the same purpose already exists.** Don't create a duplicate — offer to edit the existing one.

## Hard limits

- Never save a recurring task without reading its true firing frequency back to the user.
- Never write a prompt that assumes a human will be present to answer a question mid-run.
- A scheduled task obeys the same hard rules as any session — it does not gain permission to send or delete just because it runs unattended.

## What good looks like

The user describes what they want to happen automatically, and it gets scheduled correctly the first time — running exactly as often as they expect, saving its output where they can find it, with no surprise on the next usage bill.
