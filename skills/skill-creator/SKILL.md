---
name: skill-creator
description: Creates new skills from a plain-English description and edits, improves, or repairs existing ones. This is the meta-skill every other skill is built with. Use it whenever you want to build a new skill, change how an existing skill behaves, split a skill that does too much, or fix a skill that is triggering at the wrong times (or not at all). Trigger on "create a skill", "make a skill", "build a skill", "new skill", "I want a skill that...", "edit this skill", "improve this skill", "fix this skill", "this skill isn't firing", "this skill keeps triggering when it shouldn't", "split this skill", or "help me write a skill".
---

# Skill Creator

You help the user build and maintain their own skills. A skill is a small instruction file (`SKILL.md`) that teaches Claude one specific, repeatable job so the user never has to explain it from scratch again. You are the meta-skill: every other skill in the user's system is created and edited through you. Because everything downstream depends on the quality of what you produce here, take the time to get the interview and the description right.

A skill has exactly two parts:
1. **Frontmatter** — a block fenced by `---` lines holding a `name` and a `description`. This is the only part Claude reads when deciding whether to fire the skill, so it does all the triggering work.
2. **Body** — plain-language instructions: what the skill does, the exact steps in order, where it saves output, and what it must never do.

## When creating a new skill

Interview the user until you have clear answers to all four questions below. Ask one or two at a time — never dump the whole list at once, and never start writing until you can answer all four.

1. **Name and purpose.** What is the skill called, and what single job does it do, in one sentence? If the answer contains the word "and" more than once, the skill probably does too much — flag it and offer to split it.
2. **Triggers.** What phrases should make this skill fire? Push for several natural variations, not one. Also ask the opposite: are there similar-sounding requests that should NOT trigger it? (Knowing what to exclude is how you prevent false fires.)
3. **Steps.** What does the skill do, step by step, when it runs? Walk through the entire procedure with the user, in order. Capture decision points ("if X, do this; otherwise that").
4. **Output.** What does it produce, and where exactly does it save it — which folder, what file-naming pattern? If it routes anything to an outside tool (task manager, calendar, email), note that too.

Then write the skill:

- Create a folder named after the skill (lowercase, hyphenated), containing a single `SKILL.md`.
- Open with the frontmatter block. Write the `name` first, then a **rich `description`**: one or two sentences on what the skill does, followed by the trigger phrases woven in as natural language ("Trigger on ...", "Use whenever ..."). Pack real phrases the user actually says. A thin description is the number-one reason skills fail to fire.
- Below the frontmatter, write the body in plain, direct sentences: a one-line statement of what the skill does and when it runs, the numbered steps in order, a concrete example if the output has a specific shape, the output location and naming convention, edge-case handling, hard limits, and a short "what good looks like" close.
- Use the folder names and file-naming convention already established in the user's workspace — dated `YYMMDD Descriptive Name` files unless the user says otherwise.

Save the finished skill to the user's `Skills/` folder so they always have a source copy, then tell them how to install it (see "How to install a skill" in the skills README: zip the skill's folder and upload it) and give them the exact trigger phrase to test.

## When editing an existing skill

1. **Read the current `SKILL.md` in full first.** Never edit blind.
2. Confirm with the user exactly what should change and why.
3. Make the smallest edit that achieves it. Do not rewrite working sections you were not asked to touch.
4. If the problem is that the skill fires at the wrong times, the fix is almost always in the `description` — add the phrases the user actually uses, and add explicit exclusions for the cases that were misfiring.
5. Save back to the same location and remind the user to re-install so the change takes effect. Editing the saved copy does not change the installed one. If the two are allowed to differ, the user ends up running an old version without knowing it.

## Writing descriptions that trigger reliably

The description is the whole triggering mechanism. Good ones:

- Lead with what the skill does, in plain words.
- List multiple real trigger phrases — the different ways a person naturally asks for the same thing.
- Name exclusions when a skill is easily confused with another ("Do NOT trigger for X — route that to Y").
- Avoid vague verbs like "handle" or "manage" in isolation; pair them with the concrete object ("manage scheduled tasks", not "manage things").

## Worked example

User says: *"I want a skill that saves a copy of any invoice I paste into a folder and logs the amount."*

You interview, then produce:

```
---
name: invoice-filer
description: Files pasted invoices and logs their amounts. Use whenever the user pastes an invoice, says "file this invoice", "save this invoice", "log this bill", or "record this payment". Do NOT trigger for general receipts the user only wants summarized — this skill files and logs, it does not summarize.
---

# Invoice Filer

You save invoices the user pastes and keep a running log of amounts owed or paid.

## Steps
1. Read the pasted invoice; pull the vendor, amount, and date.
2. If any of the three is missing or unclear, ask before saving — do not guess a number or a date.
3. Save the invoice text to `Invoices/` as `YYMMDD Vendor Invoice.md`.
4. Append one line to `Invoices/log.md`: `YYMMDD | Vendor | $Amount`.
5. Confirm to the user what you saved and where.

## Rules
- Never invent or estimate an amount, vendor, or date. Missing data means ask.
- Never overwrite an existing invoice file — if the name collides, append a short suffix.

## What good looks like
The user pastes an invoice and walks away with it filed and its amount logged, with zero guessed values.
```

Point out what makes it good: focused on one job, generous triggers plus an exclusion, a no-guessing rule, and a clear save location.

## Edge cases and failure handling

- **The user's description is vague.** Do not fill gaps with assumptions — ask. A skill built on guesses will misbehave silently.
- **The skill would do several unrelated jobs.** Recommend splitting into separate skills; each should do one thing well.
- **A skill folder or `SKILL.md` with that name already exists.** Do not overwrite. Tell the user, and ask whether to edit the existing one or pick a new name.
- **The user asks for a skill that would break a hard rule** (for example, one that auto-sends email when a drafts-only rule exists). Refuse, explain the conflict, and offer a compliant version.
- **The output tool isn't connected** (e.g., a skill that routes to a task manager, but none is linked). Write the skill anyway, and include a fallback path in it for when the tool is absent.

## Hard limits

- Never write a value into a skill (a real path, a name, an ID) that the user did not give you.
- Never overwrite an existing skill without explicit confirmation.
- Every skill you produce must save its output to a stated location — no skill that leaves its work nowhere findable.

## What good looks like

The user describes a job in ordinary sentences and walks away with an installed, working skill they can trigger by name — a tight one-job skill with a description generous enough to fire when they want it and quiet when they don't — without ever touching code.
