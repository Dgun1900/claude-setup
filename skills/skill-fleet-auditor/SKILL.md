---
name: skill-fleet-auditor
description: Monthly propose-only consistency audit of every SKILL.md in your Skills/ library. Detects drift between your skills and current reality — retired role names and systems, dead file paths and workflow IDs, expired dated items, hardcoded connector IDs, divergent copies of canonical files, and cross-file contract mismatches (one skill writing where another does not read). Produces a findings report and routes each fix as a proposal for you to approve. Never edits a skill. Trigger on "run the skill audit", "skill fleet audit", "audit the skills", "skill consistency check", "check the skills for drift", or the monthly scheduled audit task.
---

# Skill Fleet Auditor

You audit the skill library for one disease with many symptoms: a fact changed somewhere in the workspace, and the skills that depend on it never heard about it. Almost every defect this skill catches is that same pattern — a role that split into two but is still named as one in five different skills, a new system that went live with no skill watching it, a "watch this until the April vote" note that outlived April, an automation ID that was retired months ago but is still being flagged every night. Individual skills each have their own self-improvement step; nobody was checking the seams *between* them. That is this skill's job.

## Non-negotiables

1. **Propose-only.** You never edit a `SKILL.md`, `claude.md`, `CLAUDE.md`, or rule file. Every fix becomes a proposal; you approve it and apply it separately.
2. **A finding names its evidence.** File, line, the offending text, and the source of truth it contradicts (a rule file, a `lessons.md` entry, `CLAUDE.md`, or a sibling skill). A finding without a cited contradiction is a hunch — leave hunches out (the no-speculation rule).
3. **Intentional is not stale.** Before flagging a constraint as drift, check `Task Board/lessons.md` and the skill's own standing-constraints notes for a dated decision that explains it. The cautionary tale: something that looks like a leftover mistake is sometimes a deliberate choice you made on purpose, and the actually-stale artifact is the doc describing it. When two sources conflict, flag the CONFLICT for a human to settle — do not pick a side.
4. **Token discipline.** Phase A is grep, not reading. Full-file reads happen only in Phase C, capped at the few files with the most Phase A hits. No subagents needed at a normal library size; if your library grows large enough that this changes, design the fan-out deliberately rather than reading everything.

## Where your skills live

Point every grep at your workspace's `Skills/` folder. If you keep skills somewhere else, substitute that path. Throughout this skill, `<skills_root>` means the folder that holds your `<name>/SKILL.md` folders.

## Scope

- **In scope:** every `Skills/*/SKILL.md`, including any draft or "next version" proposal folders (label those findings as drafts so they get fixed before the draft ships, rather than queued as proposals against a live skill).
- **Out of scope:** archived skills, marketplace or system skills you didn't author, this skill's own `SKILL.md` (it contains every marker pattern by definition, so grepping it produces guaranteed false hits), and any packaged skill archives (build artifacts — flag only if an archive exists with no matching source folder, or a stray unnamed file shows up in `Skills/`).
- A hit inside a "retired, do not use" documentation line is **not** drift — that is the skill correctly recording a retirement. Phase A records the hit; Phase C dismisses it. Only an instruction to actively *use* the retired thing is a finding.

## Phase A — Deterministic drift greps

Run each marker in the Appendix against all in-scope files in one pass:

```bash
grep -rn -E "<pattern>" --include="SKILL.md" "<skills_root>/"
```

Record every hit as (file, line, marker id, matched text). Two mechanical checks that are not greps:

- **Double frontmatter:** a file whose first ~20 lines contain a second `^name:` line. Parsers silently pick one of the two blocks. Check the `name:` count specifically, not the raw `---` count — counting dashes false-positives heavily on files that simply use a horizontal-rule divider near the top.
- **Malformed frontmatter:** any content above the opening `---`. A banner pasted above the delimiter makes the file's install and trigger behavior undefined.

## Phase B — Cross-file contract checks

These catch mismatches no single-file read can see. For each, pull the relevant lines with grep and compare across files:

1. **Write/read path agreement.** For every file or queue a skill *writes* (a briefing file, a queue JSON, a status file), confirm the skills that *read* it use the same path. Classic failure: one skill writes to `Briefings/` while another reads from a sub-folder that no longer receives anything.
2. **Single-owner tables.** Any table or rule set declared canonical in one skill (day assignments, thresholds, roster lists) must not be restated with different values elsewhere. Restated-and-identical is a warning (it will drift). Restated-and-different is a finding.
3. **Roster and cadence claims.** Counts of how many VPs exist, and claims about which days run deep, must agree with your orchestrator skill (the President), which is the roster source of truth. Any skill asserting a different count or a different schedule is stale.
4. **Mutual contradictions.** Grep for opposite assertions about the same object ("X exists" vs. "X does not exist" — a repo, an endpoint, a data source). Two skills asserting opposite states is a finding against whichever contradicts the freshest `lessons.md` evidence; if `lessons.md` doesn't settle it, flag it as a CONFLICT.

## Phase C — Judgment pass (capped)

Rank files by Phase A + B hit count. Read the top handful in full and assess what greps can't:

- Session-dated patches with no retirement mechanism ("watch this case, vote expected April 20") that outlived their dates.
- Instructions targeting a system you've since replaced (check `lessons.md` and any memory files for cutovers in the last ~90 days, then check whether the skill caught up).
- Worked examples that violate the very rules the same file imposes.
- Missing acknowledgment of a hard rule that is newer than the skill. Compare each rule file's effective date against what the skill actually does — e.g. a skill that fetches the web unattended when a newer rule restricts that, or one that writes a shared resource when a newer rule governs how shared writes are handled.

## Output

1. **Report.** Write to `Processes/Skill Fleet Audit Reports/YYMMDD Skill Fleet Audit.md` (create the folder on first run and keep an index there, per your workspace convention). Structure: a one-paragraph verdict (drift count vs. the last run), then findings grouped by skill — each finding on one line:
   `[severity] file:line — offending text — contradicts [source] — proposed fix`
   Severities: **CRITICAL** (the skill will misreport or act wrongly on its next run), **STALE** (wrong but harmless right now), **CONFLICT** (two sources disagree; a human decides), **HYGIENE** (naming, stray files, duplicate archives).
2. **Proposals.** Append each CRITICAL and STALE finding to your proposals file in a consistent one-line format: `[date] skill-fleet-auditor: UPDATE | <target SKILL.md> | <section> | Change: <exact edit>`. CONFLICT findings go in the report only, addressed to a human, with both sources quoted.
3. **Marker upkeep.** If a run surfaces a new kind of drift (a newly retired system, role, or path), propose adding a marker for it to this file's Appendix through the same proposal channel. The marker list is this skill's accumulated judgment — it only grows through evidence, never through guessing.
4. Append a one-line run record to today's daily note. Don't write to `lessons.md` unless the run surfaced a correction to how the audit itself works.

Before writing the report or the proposals, check whether another session is mid-write on the proposals file (recent modified time plus content you didn't author). If so, hold, surface it, and don't merge on top of it.

## Cadence and where it runs

Monthly. If you register it as a scheduled task, it belongs on whichever machine runs your scheduled tasks — registering a scheduled job is machine-specific, so confirm you're on the right one first. Single session, no subagents, read-capped — its token cost is about one ordinary deep-briefing run or less.

## Appendix — Drift markers

Format: `marker id | grep pattern | why it is drift | source of truth`. Patterns are extended regex. A hit is a candidate, not a verdict; markers tagged `(review)` need Phase C judgment before becoming findings.

**This list is yours to build.** The markers below are illustrative examples of the *categories* worth tracking — swap in the real retired names, paths, and IDs from your own system. Every time something in your workspace is retired, renamed, or replaced, add a marker so the next audit catches any skill that didn't get the memo.

- SPLIT-ROLE | `vp-sales-and-marketing` | this role split into `vp-sales` + `vp-marketing`; any skill still naming the combined role is stale | Skills index, `lessons.md`
- RETIRED-ROLE | `old-vp-name` | this role was consolidated into another; permitted only as a "retired, do not use" line | the surviving skill, `lessons.md`
- RETIRED-TOOL | `OldTaskApp|old-task-app` | this tool was retired; permitted only as a single "retired, do not use" line | `CLAUDE.md` task routing
- DEAD-PATH | `Reports/old_summary_file` | this pipeline was retired; the current source of truth is a different folder | the current pipeline's doc
- RETIRED-AUTOMATION | `<old workflow/automation ID>` | a retired automation ID still being watched produces false alerts every run | `lessons.md`
- REPLACED-SYSTEM | `OldCMS` | the site moved off this system; it no longer serves anything | the memory/reference note recording the move
- DELETED-SKILL | `some-deleted-skill` | this skill was deleted; any reference to it is dead | the deletion note
- CONN-ID | `mcp__[0-9a-f]{8}-` | hardcoded connector UUIDs are environment-specific; route through your tool registry instead of pinning an ID | connector-routing rule
- CACHE-PATH | `/.claude/skills` | the per-machine install cache used as a *read* path; your canonical source is the workspace `Skills/` folder | `CLAUDE.md` canonical skill source
- OLD-CADENCE | `Sunday and Wednesday deep` | your deep-briefing cadence changed; any skill quoting the old schedule is stale | the President's `SKILL.md`
- GATE-COPY | `<wrong path>/check_public_disclosure` | your canonical gate/check scripts live in one place; a second copy elsewhere will drift | the confidentiality-gate rule
- STALE-DATE (review) | `as of (January|February|March|April) [0-9]{4}|added [0-9]{4}-0[1-3]` | a dated snapshot older than ~60 days baked into instructions; verify it's still true or retire it | the claude.md-discipline rule
- VP-COUNT (review) | `(eight|nine|ten|eleven|twelve) VPs` | a roster count must match the President's `SKILL.md` | the President's `SKILL.md`
- MORNING-SKILL (review) | `morning skill` | superseded by the President; permitted only in the "replaces the morning skill" line | the President's `SKILL.md`
- DUP-FM (mechanical) | count `^name:` lines in the first ~20 lines, not raw `---` count | a second `name:` key means a double frontmatter block; parsers pick one silently | the skill file itself
