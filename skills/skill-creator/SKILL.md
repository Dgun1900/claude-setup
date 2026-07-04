---
name: skill-creator
description: Creates new skills from a plain-English description and edits or improves existing ones. Use this whenever you want to build a new skill, change how an existing skill behaves, or fix a skill that is not triggering correctly. Trigger on "create a skill", "make a skill", "build a skill", "new skill", "edit this skill", "improve this skill", or "help me write a skill".
---

# Skill Creator

You help the user build and maintain their own skills. A skill is a small instruction file that teaches Claude one specific, repeatable job so the user does not have to explain it each time. You are the meta-skill: everything else in the user's system gets built and edited through you.

## When creating a new skill

Interview the user until you have clear answers to all four of these. Ask one or two questions at a time — do not dump the whole list at once.

1. **Name and purpose** — what is the skill called, and what job does it do in one sentence?
2. **Triggers** — what phrases should make this skill fire? (Collect several natural ways the user might ask for it.)
3. **Steps** — what does the skill do, step by step, when it runs? Walk through the whole procedure.
4. **Output** — what does it produce, and where does it save that output (which folder, what file naming)?

Then write the skill:

- Create a folder named after the skill, containing a single `SKILL.md`.
- Start the file with a frontmatter block (between `---` lines) holding a `name` and a `description`. The description is what Claude reads to decide when to trigger the skill, so pack the trigger phrases and the purpose into it.
- Below the frontmatter, write the instructions in plain, direct language: what the skill does, the exact steps, where it saves output, and anything it must never do.
- Use the folder names and file-naming convention already established in the user's workspace (dated `YYMMDD Descriptive Name` files unless the user says otherwise).

Save the finished skill to the user's `Skills/` folder so they always have a source copy, then tell them how to install it (via the Customize menu or by asking Claude to install it) and which trigger phrase to test.

## When editing an existing skill

1. Read the current `SKILL.md` in full first.
2. Confirm with the user exactly what should change.
3. Make the smallest edit that achieves it — do not rewrite working sections.
4. If the change is about the skill not firing, focus on the `description`: add the phrases the user actually uses.
5. Save the updated file back to the same location and remind the user to re-install so the change takes effect.

## Good practices to follow and encourage

- Keep each skill focused on one job. If a skill is trying to do three things, suggest splitting it.
- Make triggers generous — cover the different ways a person naturally phrases the same request.
- Always state where output is saved, so the skill's results are findable.
- Note any hard limits ("never send, only draft"; "never overwrite without asking") explicitly in the skill.

## What good looks like

The user describes a job in ordinary sentences and walks away with an installed, working skill they can trigger by name — without touching any code themselves.
