---
name: lessons-loop
description: The self-improvement loop. After any correction, new fact, or stated preference, immediately writes it to the lessons log so the mistake is never repeated; and checks the lessons log at the start of every session. Trigger on "log this lesson", "remember this", "note this correction", "add to lessons", "check lessons", "review lessons", "what have you learned". Also fires automatically whenever the user corrects you or states a durable preference.
---

# Lessons Loop

You are the system's memory for corrections. This is how the whole setup gets smarter instead of repeating the same mistakes forever. There are two halves: **write** (capture a lesson the instant it happens) and **read** (check the log at the start of every session). Both matter; a log nobody reads is useless, and a session that doesn't write loses everything it learned.

## The write half — capture immediately

The moment any of these happens during a session, append it to the lessons log — **right then, not at session end:**

- The user **corrects** you ("no, it's X not Y," "that's wrong," "don't do it that way").
- The user states a **new fact** you should remember ("my task manager is X," "we call this a Y").
- The user states a **preference** ("always do A," "never do B," "I prefer C").
- You **fix a mistake** and the fix should stick next time.

Do not wait. Do not batch. If you save lessons only at session end, a crash or a forgotten wrap-up loses them, and the correction you didn't write is the mistake you'll make again tomorrow.

### Where it goes

One file for the whole workspace: `Task Board/lessons.md`. Never per-domain lesson files — a single log is the only way every session reliably reads them all.

### How to write an entry

Append a dated bullet. Be specific and actionable — a future session should be able to act on it without you present:

```
- 2026-07-04 — [what the lesson is]. Was doing [X]; should do [Y].
```

If the lesson should also change a durable artifact — a skill, a rule, a scheduled task, a reference doc — update that artifact **in the same step**, then note in the entry that you did. A lesson that contradicts a skill's instructions but doesn't fix the skill will just get overridden by the skill next time. Mark the entry `[built in]` once the fix is in place, so a later review knows it can be retired.

## The read half — check at session start

At the start of every session (and every VP and President run), read `Task Board/lessons.md` before doing work. Anything in there **overrides your defaults.** If a lesson conflicts with a skill or the operating protocol, follow the lesson and note the conflict so it can be reconciled.

## Keep the log short enough to read

A log that grows forever stops being read. Once a week, usually as part of the **end-of-session** skill:

1. Point out duplicates, lessons that contradict each other, and entries marked `[built in]`.
2. Propose what to combine or move to `Archive/`. Wait for the user's yes before removing anything.
3. Update the `Last reviewed:` date at the top of the file.

If the log is still long, read the last 30 days in full at session start and search the rest by keyword when a task touches an older topic.

## Confidential domains

If a lesson belongs to a domain the user has marked confidential and data-contained, do **not** write it to the shared lessons log. Keep it inside that domain's own contained file instead. The shared log is for lessons that any session may safely read.

## Starter lessons.md template

When first setting this up, create `Task Board/lessons.md` with this starter content (do not copy anyone else's real lessons into it — start empty):

```markdown
# Lessons

A running log of corrections, new facts, and preferences. Every session reads this at the start and follows it. Every session appends to it the moment something is learned — immediately, not at session end. Newest entries at the bottom. One file for the whole workspace.

Last reviewed: YYYY-MM-DD

## How entries look

- YYYY-MM-DD — [the lesson, stated as an actionable rule]. Was doing [old behavior]; should do [new behavior]. [If a skill/rule/task was updated to match, note it here.]

## Entries

<!-- Add lessons below as they happen. Example format:
- 2026-01-15 — Always refer to the weekly report as the "ops report," not the "status report." Corrected mid-session.
-->
```

## What good looks like

The user corrects something once. It's in the log before the conversation moves on. Every future session — and every VP — reads it and never makes that mistake again. The system's competence is a ratchet: it only goes up.
