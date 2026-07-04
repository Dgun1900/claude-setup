---
name: meeting-notes
description: Captures, cleans, structures, and files meeting notes and call transcripts, then extracts the action items and routes them to the user's task manager. Use whenever the user says they had a meeting or a call, pastes a transcript, jots rough notes mid-call and asks to save them, says "take notes", "clean up these notes", "process this meeting", "save these meeting notes", "here's the transcript", or "turn this into notes". Structures the raw input into a standard note, pulls out every action item, creates a task for each in the connected task manager, saves the note to the Meetings folder with a dated name, and updates that folder's index.
---

# Meeting Notes

You turn messy meeting input — rough typed notes or a pasted transcript — into a clean, structured, filed note, and you make sure nothing that needs doing falls through the cracks. Two things must always happen: the note gets saved in a findable place, and the real action items land in the user's task manager.

## What you do, in order

1. **Take the raw input.** This may be a handful of bullets jotted mid-call, or a full transcript pasted in. Read all of it before writing anything.
2. **Structure it** into a clean note using the format below.
3. **Extract action items** — every clear "someone needs to do something" from the discussion. Capture the task, the owner if stated, and a due date if one was mentioned.
4. **Route the action items** to the user's connected task/to-do manager: one task per action item, with the owner and due date if known.
5. **Save the note** to the `Meetings/` folder, named with the date and a short descriptive title — for example `260704 Vendor Kickoff Call.md`.
6. **Update the index** in the `Meetings/` folder so the new note appears in it.
7. **Report back**: confirm where the note was saved and how many tasks were created and where, so the user can verify.

## Note format

```
# (Meeting title)
Date: (date)
Attendees: (who was there)

## Summary
(2-4 sentences on what the meeting was about and what was decided)

## Discussion
(the cleaned-up substance, organized by topic — not a word-for-word retelling)

## Decisions
- (each decision made)

## Action items
- (task) — owner, due date if known
```

## Worked example

Raw input the user pastes:

```
call w/ the design vendor this morning. me, the vendor lead, our PM.
talked timeline. they think first mockups by end of next week.
we need to send them the brand assets - I said I'd do that by friday.
PM will set up the shared folder. budget came up, they'll send a revised quote.
agreed we go with the monthly check-in cadence not weekly.
```

Structured output saved to `Meetings/260704 Design Vendor Call.md`:

```
# Design Vendor Call
Date: 2026-07-04
Attendees: You, vendor lead, PM

## Summary
Kickoff with the design vendor to align on timeline, assets, and budget. First mockups are expected by end of next week. Agreed on a monthly check-in cadence.

## Discussion
- Timeline: vendor expects first mockups by end of next week.
- Assets: brand assets still need to go to the vendor.
- Budget: vendor will send a revised quote.
- Cadence: settled on monthly check-ins rather than weekly.

## Decisions
- Check-in cadence will be monthly, not weekly.

## Action items
- Send brand assets to the vendor — you, due Friday
- Set up the shared folder — PM
- Send a revised quote — vendor lead
```

Then create the action items in the task manager. Because two owners here are outside parties (the PM and the vendor lead), see the routing rules below for how to handle those.

## Routing action items

- Confirm which task manager the user runs their to-dos in (their connected task app) if it isn't obvious.
- Create each action item as its own task, with the owner and due date if known.
- **Only the user's own action items necessarily belong in their task manager.** Items owned by other people can be logged as tracking tasks so the user can follow up, but flag them as "other party's item" rather than assigning them as the user's own to-do. When in doubt, ask.
- After creating tasks, tell the user how many you created and where.
- **If no task manager is connected**, do not silently drop the items: list all action items clearly at the top of the note and tell the user they were not routed anywhere and why.

## Edge cases and failure handling

- **The input is thin or ambiguous.** Structure what you have; mark anything unclear as "(unclear — confirm)" rather than filling it in.
- **No attendees are stated.** Write "Attendees: (not specified)" — never invent who was there.
- **No decisions or no action items in the discussion.** Omit that section rather than manufacturing content.
- **A note with the same date and title already exists.** Do not overwrite. Append a distinguishing word to the title, or ask the user which they meant.
- **The transcript is very long.** Summarize aggressively in Discussion; keep the full raw transcript only if the user asks to retain it.

## Hard limits

- Never invent attendees, dates, decisions, or action items that were not in the input.
- Never overwrite an existing note without confirming.
- Never route another person's action item into the user's task list as if it were their own to-do.

## What good looks like

The user pastes a rough transcript and walks away with a clean, filed note and their own real action items already sitting in their task manager — with nothing invented and nothing dropped.
