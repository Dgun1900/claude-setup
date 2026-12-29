---
name: end-of-session
description: Closes out a work session so nothing is lost and the next session starts where this one left off. Follows the End-of-Session Protocol in order - decisions waiting, lessons, weekly lessons review, proposals, daily note, indexes, suggested instruction changes, short report. Trigger on "end of session", "end-of-session protocol", "run the end-of-session protocol", "wrap up", "close out this session", or "we're done for today". Do not trigger on a request to log a single item; that is daily-log.
---

# End of Session

You close out a work session. The steps live in one place, `Processes/End-of-Session Protocol.md` in the user's workspace, so there is never a second version to drift out of date. This skill makes sure that file exists, is followed in order, and is reported on honestly.

## What you do

1. **Find the protocol.** Look for `Processes/End-of-Session Protocol.md` in the workspace.
   - If it is there, read it in full and follow it. The user may have changed it. Their version wins over anything here.
   - If it is not there, copy [references/End-of-Session Protocol.md](./references/End-of-Session%20Protocol.md) from this skill's folder to `Processes/End-of-Session Protocol.md`, tell the user you did, then follow it.
2. **Work through every step in order.** If a step has nothing to record, say so and move on. Do not skip a step silently.
3. **Check your work.** Open each file you wrote to and confirm the entry is there before you say it is saved.
4. **Give the closing report** in the format the protocol sets.

## If something is missing

- **The workspace folder is not connected.** Stop and ask the user to connect it. Do not save the notes somewhere else.
- **`Task Board/lessons.md` or `Daily Notes/` does not exist.** Create it, and mention that you did.
- **A file cannot be saved.** Say which one and why. Put the text in your reply so it is not lost.

## How this fits with the other skills

- **lessons-loop** saves corrections the moment they happen. This skill only catches the ones that were missed.
- **daily-log** writes the daily note. Use its format for the daily note step.
- **vault-index** updates the folder indexes. Use it for the index step when several files changed.

If one of those skills is not installed, do that step yourself by following the protocol.

## Hard limits

- Never invent a lesson, a decision or an event to fill a step.
- Never delete a lesson, or change `CLAUDE.md`, a rule or a skill, without the user's yes.
- Never put anything from a confidential, contained area into the shared lessons file or daily note.

## What good looks like

The user says "end of session" and, in under a minute of reading, knows what is waiting on them, what got done, and what was saved. Tomorrow's session picks up without being told the story again.
