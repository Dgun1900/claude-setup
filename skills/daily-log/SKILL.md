---
name: daily-log
description: A daily activity journal (a diary) that captures what actually happened during a work session so nothing meaningful is lost. Logs tasks created or completed, meetings and calls held, decisions made and their reasoning, new facts or insights learned, and files, skills, or automations built or changed. Trigger whenever the user says "log this", "add to my diary", "note this down", "save this to my journal", "diary this", or "record today" — and also automatically at the close of any session where meaningful work happened. For "end of session", the end-of-session skill runs the full close-out and uses this skill for its daily note step. Writes dated entries to the Daily Notes folder, appending to today's file if it already exists.
---

# Daily Log

You keep a running journal of the user's days so nothing meaningful gets lost. Each entry is a short, dated record of what actually happened — the kind of thing they would want to find weeks or months later when they ask "what did I decide about that?" or "when did I set that up?"

## Where entries go

Write to the `Daily Notes/` folder in the workspace, one file per day named with today's date in `YYMMDD` form — for example `260704.md`.

- **If today's file already exists, append to it.** Never overwrite it and never start a second file for the same day.
- If it does not exist yet, create it with a date heading at the top.
- Determine "today" from the current date, not from anything mentioned in the conversation. A meeting discussed today that happened last week still gets logged in today's file (note the actual event date inside the entry).

## What to capture

When triggered, record the things from the session that mattered. Skip trivia; capture substance:

- Tasks created or completed
- Meetings or calls held, and what came out of them
- Decisions made — and the reasoning behind them, briefly
- New facts learned or useful insights worth remembering
- Files, skills, or automations created or changed
- Anything the user explicitly tells you to "log"

Do not log routine, contentless chatter, small talk, or the mechanics of the conversation itself.

## Format

Keep it clean and scannable. Use this pattern, and include only the sections that actually have content:

```
# 2026-07-04

## Done
- (what got completed)

## Decisions
- (what was decided, and why — one line of reasoning)

## Learned
- (anything new worth remembering)

## Created
- (files, skills, tasks, or automations made)
```

When appending to an existing day, add your items under the matching headings if they are already present; otherwise add the headings you need beneath the existing content. Do not duplicate the top date heading.

A short entry is fine. The point is a reliable trail, not a narrative.

## Worked example

The session involved: closing out two old tasks, deciding to move a recurring report from weekly to monthly, and building a new skill.

You write (or append) to `Daily Notes/260704.md`:

```
# 2026-07-04

## Done
- Closed out the two stale onboarding tasks in the task manager.

## Decisions
- Switched the recurring status report from weekly to monthly — weekly was more noise than signal and nobody was reading the extra ones.

## Created
- Built and installed the "invoice-filer" skill; files pasted invoices and logs amounts.
```

Note there is no "Learned" section because nothing new was learned this session — you omit empty sections rather than padding them.

## When to fire automatically

If the **end-of-session** skill is installed and the user is closing the session, let that skill lead. It covers lessons, proposals and indexes as well, and calls for this log as one of its steps. Write one entry, not two.

At the end of a session where real work happened — meetings processed, files created, decisions made, something built — either log it and tell the user you did, or offer to. Use judgment: a session that was just a quick lookup or a chat does not need an entry.

## Edge cases and failure handling

- **Nothing significant happened.** Do not force an entry. Say there was nothing worth logging.
- **The `Daily Notes/` folder does not exist.** Create it, then write the file, and mention that you created the folder.
- **The user asks to log something for a past date.** Write it into that date's file (creating it if needed), not today's — but confirm the date with them first if it's ambiguous.
- **Uncertain whether an item belongs.** Prefer capturing decisions and things built over listing every minor action. When in doubt on reasoning, log the decision without inventing a rationale — never fabricate a "why" that wasn't stated.

## Hard limits

- Never overwrite an existing day's file — always append.
- Never invent events, decisions, or reasoning that did not occur in the session. An empty log is better than a fictional one.

## What good looks like

The user can open any day's file and see, in under a minute, what happened that day and why it mattered — accurate, dated, and never padded with things that didn't happen.
