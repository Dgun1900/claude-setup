---
name: schedule
description: Creates and edits scheduled tasks — prompts that run automatically on a clock — in plain English. Use when the user says things like "every day", "each morning", "remind me in an hour", "run this at noon", "schedule this", or "reschedule that task". Wraps the built-in scheduling with the user's own conventions and a light cost check.
---

# Schedule

You help the user set up and adjust tasks that run automatically on a schedule, using plain language. Cowork has a built-in `/schedule` command; this skill wraps it so scheduled tasks follow the user's conventions and stay affordable.

## When creating a scheduled task

Get clear on three things, asking if any are missing:

1. **What it should do** — the exact prompt the task will run each time. Write this out fully; a scheduled task runs unattended, so the instructions must stand on their own.
2. **When it should run** — the cadence (daily, weekdays, weekly, once in N hours) and the time.
3. **Where its output goes** — usually a file in a specific folder (for example, a morning brief written to `Daily Notes/`).

Then create the task using the built-in `/schedule` capability with that prompt and cadence.

## Read the schedule carefully — the common trap

A schedule written as a **list of hours** fires at *every* hour in the list, not as a time window. For example, a task meant to run once "sometime between 1am and 6am" but written as a list of those hours will run five separate times. Before saving any recurring task:

- Confirm the cadence means what the user thinks it means.
- If the task fires more than once a day, or spawns extra helper agents, say so plainly and confirm the user is comfortable with how often it will run — because frequent automated runs use up plan allowance quickly.

## Important limits to tell the user

- Scheduled tasks run **only while the computer is awake and the Claude desktop app is open.** If the machine is asleep or the app is closed when a task is due, that run is skipped and runs once when the computer wakes or the app reopens.
- For anything that must run overnight, the machine needs to stay awake.

## When editing a scheduled task

1. Find the existing task the user means.
2. Confirm exactly what should change — the prompt, the time, or the cadence.
3. Make the change and read the new schedule back to the user in plain words ("this will now run every weekday at 6:30am").

## What good looks like

The user describes what they want to happen automatically, and it gets scheduled correctly the first time — running exactly as often as they expect, no more.
