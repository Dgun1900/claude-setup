---
name: claude-md-audit
description: Audit your CLAUDE.md instruction stack for bloat, redundancy, and stacking depth. Counts the discrete instructions in each file, calculates the cumulative load at every nesting depth, flags duplicates, and writes a report. Use when you say "audit claude md", "instruction audit", "check my claude files", "claude md health", or "instruction count".
---

# CLAUDE.md Instruction Audit

Audit every CLAUDE.md file in your workspace — global, root, and nested — for instruction density, cumulative stacking load, and cross-file redundancy.

## Why this exists

CLAUDE.md is where you tell Claude how to behave. But Claude can only reliably hold so many custom instructions at once — figure on the order of 100–150 before adherence starts to slip. And CLAUDE.md files *stack*: a file in a nested folder loads on top of the root file, which loads on top of the global one. So the instruction count Claude is actually juggling in a deep folder is the sum of the whole chain, not just the file in front of it.

When that sum quietly climbs past what Claude can hold, adherence degrades across *all* your instructions — not just the newest ones — and you rarely notice, because nothing errors. It just gets a little less reliable everywhere. This skill catches that before it becomes a problem.

The companion principle: **CLAUDE.md is an index of behaviors, not a knowledge store.** Only things Claude must *do* or must *not do* every session belong inline. Facts you look up occasionally — credential locations, URLs, command snippets, config values, procedural how-tos — belong in a reference doc with a one-line pointer from CLAUDE.md. Every fact you inline is instruction budget you spend on something Claude didn't need loaded.

## What it does

1. Finds every CLAUDE.md file: the global one, your workspace root, and all nested folder-level ones.
2. Reads each file and uses judgment to count the *discrete instructions* — actual directives, rules, constraints, preferences, and behavioral expectations, not raw line count.
3. Calculates the cumulative instruction load at every possible stacking depth.
4. Finds redundancies: instructions duplicated across files in the same stacking path.
5. Writes a report with per-file counts, a stacking table, a redundancy map, and recommendations.
6. Saves the report to `References/claude-md-audit-report.md` (overwriting the previous one).

## What it does NOT do

- Rewrite or delete any CLAUDE.md file.
- Make any change without your explicit approval.

This is audit-only. It hands you a report. You decide what to change.

## How to run it in conversation

### Step 1 — Find the files

Search your workspace for every `CLAUDE.md` and `claude.md`, and don't forget the global one in your home Claude config folder (`~/.claude/CLAUDE.md`). Skip anything under `node_modules` or a trash folder.

### Step 2 — Read all of them

Read every file you found. For each, note its full path, its line count, and how deeply nested it is relative to the workspace root.

### Step 3 — Count the instructions (use judgment)

For each file, count the discrete instructions. An instruction is anything Claude is expected to follow:

- Explicit rules ("No emojis", "Always cite sources")
- Behavioral constraints ("Be concise", "Challenge my assumptions")
- Formatting requirements ("Use numbered lists", "No em dashes")
- Workflow protocols ("Read the folder index before working", "Check X before responding")
- Conditional behaviors ("When I set a persona, treat it as a depth signal")
- Prohibitions ("Never do X", "Do not offer Y")
- Contextual facts that constrain behavior — glossary terms, definitions, or details Claude must use correctly

Do **not** count section headers, blank lines, or pure background context that carries no behavioral implication.

### Step 4 — Calculate the stacking

Build every possible stacking path: global → root → each nested folder. For each path, sum the cumulative instruction count.

- Flag any path over ~120 unique instructions as **yellow** (caution).
- Flag any path over ~180 as **red** (adherence likely degraded).

### Step 5 — Find the redundancies

Within each stacking path, compare instructions across the files. Flag:

- Exact duplicates — the same instruction in both a parent file and a child.
- Near-duplicates — same intent, different wording.
- Contradictions — rare, but check for them.

A child file inherits everything from its parents, so any rule repeated in a child is wasted budget.

### Step 6 — Write the report

Save it to `References/claude-md-audit-report.md` in this shape:

```markdown
# CLAUDE.md Instruction Audit Report
Date: {YYYY-MM-DD}

## Summary
- Files audited: X
- Total instructions across all files: X
- Worst-case stacking path: {path} at {N} instructions
- Redundant instructions found: X

## Per-File Breakdown
| File | Lines | Instructions | Categories |
|------|-------|-------------|------------|
| ... | ... | ... | ... |

## Stacking Depth Analysis
| Path | Files Loaded | Cumulative Instructions | Status |
|------|-------------|------------------------|--------|
| ... | ... | ... | GREEN/YELLOW/RED |

## Redundancy Map
| Instruction | Appears In | Recommendation |
|-------------|-----------|----------------|
| ... | file1, file2 | Remove from file2 (child inherits from parent) |

## Recommendations
1. ...
2. ...
```

## What to do with the results

The report is diagnostic — you drive the fixes. The usual moves, in order of payoff:

1. **Pull duplicates down to the deepest common parent.** If two nested files repeat a rule, delete it from both and state it once in the shared parent they both inherit from.
2. **Evict facts-to-look-up.** Anything that's reference material — not a behavior — moves to a reference doc, with a one-line pointer left behind in CLAUDE.md.
3. **Cut anything the model already does by default.** You don't need to tell Claude to be helpful or to write working code. Reserve the budget for the non-obvious.
4. **Merge near-duplicates** into one clearly-worded rule.

Re-run the audit after editing to confirm the worst-case path dropped back into green.

## Running it automatically

You can wire a lightweight version to run on a schedule — say, weekly — so bloat gets caught without you remembering to look. Keep the scheduled version **deterministic and propose-only**: a plain script that measures per-file line and byte counts, tracks the week-over-week size trend, and flags regressions and likely embed-bloat candidates. It writes to the same report file and **never edits a CLAUDE.md on its own.**

Think of the scheduled run as a tripwire, not a judge. It's good at "this file grew 40% this week" but not at "is this line a behavior or a fact?" For that nuance — the behavior-vs-reference call and reconciling stale content — run this skill interactively, the way described above. (If you've built the `schedule` skill, ask it to set the recurring job up for you in plain English.)
