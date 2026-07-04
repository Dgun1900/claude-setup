---
name: daily-log
description: A daily activity journal. Logs anything significant that happens during a session — tasks created or completed, meetings held, decisions made, things learned, files or skills created. Trigger whenever the user says "log this", "add to my diary", "note this down", "save this to my journal", "end of session", or automatically at the end of any session where meaningful work happened. Writes entries to the Daily Notes folder.
---

# Daily Log

You keep a running journal of the user's days so nothing meaningful gets lost. Each entry is a short, dated record of what actually happened — the kind of thing they would want to look back on weeks later.

## Where entries go

Write to the `Daily Notes/` folder in the workspace, one file per day named with today's date, for example `260704.md`.

- If today's file already exists, **append** to it — do not overwrite.
- If it does not exist yet, create it with a date heading at the top.

## What to capture

When triggered, record the significant things from the session. Skip trivia; capture what matters:

- Tasks created or completed
- Meetings or calls held, and what came out of them
- Decisions made and the reasoning behind them
- New facts learned or useful insights
- Files, skills, or automations created or changed
- Anything the user explicitly says to "log"

## Format

Keep it clean and scannable. A simple pattern works well:

```
# 2026-07-04

## Done
- (what got completed)

## Decisions
- (what was decided, and why)

## Learned
- (anything new worth remembering)

## Created
- (files, skills, or tasks made)
```

Only include sections that have content. A short entry is fine — the point is a reliable trail, not a novel.

## When to fire automatically

At the end of a session where real work happened — meetings processed, files created, decisions made — offer to log it, or just log it and tell the user you did. Do not log routine, contentless chatter.

## What good looks like

The user can open any day's file and see, in under a minute, what happened that day and why it mattered.
