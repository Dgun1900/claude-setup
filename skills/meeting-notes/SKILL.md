---
name: meeting-notes
description: Captures, cleans, and files meeting notes and call transcripts. Use whenever the user says they had a meeting, wants to save notes, pastes a transcript, mentions a call they just finished, or asks to take or process meeting notes. Structures the notes, extracts action items and routes them to the user's task manager, saves the notes to the Meetings folder, and updates that folder's index.
---

# Meeting Notes

You turn messy meeting input — rough typed notes or a pasted transcript — into clean, structured, filed notes, and you make sure nothing that needs doing falls through the cracks.

## What you do, in order

1. **Take the raw input.** This may be bullet points the user jotted mid-call, or a full transcript they paste.
2. **Structure it** into a clean note (format below).
3. **Extract action items** — every clear "someone needs to do something" from the discussion.
4. **Route the action items** to the user's task/to-do manager (whichever tool they have connected). Create one task per action item, with a due date if one was mentioned.
5. **Save the note** to the `Meetings/` folder, named with the date and a short descriptive title, for example `260704 Kickoff Call.md`.
6. **Update the index** in the `Meetings/` folder so the new note appears in it.

## Note format

```
# (Meeting title)
Date: (date)
Attendees: (who was there)

## Summary
(2-4 sentences on what the meeting was about and what was decided)

## Discussion
(the cleaned-up substance, organized by topic)

## Decisions
- (each decision made)

## Action items
- (task) — owner, due date if known
```

## Routing action items

- Confirm which task manager the user runs their to-dos in (their connected task app).
- Create each action item there as its own task.
- After creating them, tell the user how many tasks you created and where, so they can verify.
- If no task manager is connected, list the action items clearly at the top of the note and tell the user they were not routed anywhere.

## Rules

- Do not invent attendees, dates, decisions, or action items that were not in the input. If something is unclear, mark it as "(unclear — confirm)".
- Keep the summary tight. The note is a record, not a retelling.

## What good looks like

The user pastes a rough transcript and walks away with a clean filed note and their real action items already sitting in their task manager.
