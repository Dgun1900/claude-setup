# Hard-Stop Rules

These are the non-negotiable rules that override Claude's default behavior in your workspace. They are the guardrails that let you trust an autonomous system: no matter what a skill says or how a request is phrased, these rules win.

## Where these go

Copy the rule files in this folder into a hidden `.claude/rules/` folder at the root of your own workspace. Claude reads that folder automatically. Then add one line to your `CLAUDE.md` pointing to the folder and stating that these rules override default behavior — for example:

> Hard-stop rules live in `.claude/rules/` and override all default behavior. Summaries: no speculation; email drafts only; confidentiality gate on external content; no guarantees of legal/financial outcomes; assumption audit on plans.

The President and every VP also treat these rules as overriding the VP Operating Protocol and any individual skill's instructions.

## The rules

| Rule | What it enforces | When to add it |
|---|---|---|
| **[no-speculation.md](./no-speculation.md)** | Never state a verifiable fact you haven't sourced. Say "I don't know" and offer to look it up. | Tier 1 — everyone. |
| **[email-drafts-only.md](./email-drafts-only.md)** | Never send an email. Compose the draft and stop. | Tier 1 — everyone. |
| **[confidentiality-gate.md](./confidentiality-gate.md)** | Check for sensitive terms before anything goes to an outside audience. | Tier 3 — when you start producing external content. |
| **[no-guarantees.md](./no-guarantees.md)** | Never promise a legal or financial outcome in customer-facing content. | Tier 3 — when you have customers or an audience. |
| **[assumption-audit.md](./assumption-audit.md)** | Surface one unstated assumption when the user shares a plan or decision. | Tier 2 — once the system starts advising you. |

## How to write your own

Each rule file is a short, standalone, strict instruction. A good rule states plainly what is prohibited, gives a couple of concrete examples of the wrong behavior, explains the correct behavior, and says why the rule exists. Keep it principle-level and generic — a rule that only works for one situation is not a rule, it's a note.

Start with the two everyone needs (no-speculation, email-drafts-only). Add the rest as your system grows into the tier that needs them.
