---
name: publish-gate
description: A single pre-publish check for any external-facing content you or your business produces (blog posts, social posts, website copy, marketing email, newsletters, pitch or press material). It runs your own public-disclosure check plus a set of quick screens for over-promising, internal jargon, and writing that sounds machine-generated, then returns one PASS or FAIL verdict with the exact failing lines. It reports only; it never edits your content and never publishes it. Trigger on "run the publish gate", "gate this", "pre-publish check", or "is this safe to publish", or when another content skill hands it something bound for the outside world.
---

# Publish Gate

One piece of content goes in; one verdict comes out. This skill exists because a confidentiality check is only useful if it runs every single time — not just when you happen to remember it. Wire it in as the last step before anything external is staged, and it becomes the one place your rules live, so you never end up with three slightly different copies drifting apart.

Two things this gate is not:

- **Not an editor.** It quotes the failing lines and stops. You (or the skill that called it) fix the content and run it again. A gate that silently rewrites your work is a second author — and its "fix" might change what you meant to say.
- **Not an approval.** Passing this gate is necessary, never sufficient. Your own explicit go on the specific piece is always the second gate. The machine clears the content of known landmines; you decide whether it actually goes out.

## Inputs

- `artifact`: the path to the file you want checked (required). Pass several paths and each is checked independently, one verdict each.
- `scope`: which disclosure list(s) to run, if you keep more than one (for example a separate list per business, or a personal list). Default to running every list you have — content that mixes contexts can leak from any of them.

## When NOT to run this gate

Internal content is exempt, and running the gate on it will produce false alarms by design — your disclosure list itself has to name the forbidden words in order to forbid them, so it fails its own check. Do not gate: private notes, drafts, task-manager content, internal email, or anything shared only inside a group you can name person by person. The test: if you can list every member of the audience by name or role, it is internal. When in doubt, treat it as external and run the gate.

## Step 0: Find your check script and refuse substitutes

Locate the one canonical copy of your public-disclosure check. Keep it in a fixed, known place — for example a `Scripts/` folder in your workspace — and point this gate at that path and only that path.

The public-disclosure check is a short script you write once and configure with your **own** list of words and phrases that must never appear in anything you publish: customer or client names, private financial figures, home or property addresses, the names of internal tools and systems, partner names under NDA, and anything else specific to your world that the public should not see. The script reads a file and returns pass (exit code 0) or fail (a non-zero code) with the offending lines. You maintain the list; the gate just runs it.

If the check script is missing, HALT with FAIL and say so. Never quietly substitute some other copy you found lying around — running a stale or different word list is worse than blocking, because it produces a confident PASS with a real leak behind it. A missing canonical script is itself a problem to fix, not a reason to improvise.

## Step 1: Public-disclosure check (hard gate)

Run your check script against the content:

```bash
python3 "<path-to-your-check-script>" <artifact_path>
```

Exit code 0 is required. On any non-zero exit: FAIL, and quote the script's findings word for word. If the caller asked for a fast fail, stop here; otherwise keep going through the remaining steps so the caller gets the complete list of problems in one pass instead of one at a time.

**A note on deliberate disclosures.** Sometimes a rule *requires* a phrase your list would otherwise flag — a legally mandated disclosure, an affiliation you are now obligated to state. If your only hit is a disclosure you are required to include, confirm against your own policy that it is currently required, and if so, let that one hit pass with a note. Every other hit still fails.

## Step 2: Over-promising screen (hard gate)

Grep the content, case-insensitive, for absolute guarantees you cannot actually back — the classic being a sweeping promise of a risk-free or fully-protected outcome. Build the pattern from the promises your own field over-claims; a generic starting set:

```
risk-free|guaranteed (return|outcome|result)|100% safe|cannot lose|no downside|fully protected|never fails
```

Add to this the absolute liability and risk disclaimers common in your industry — any phrasing that promises a party faces no legal or financial consequence at all. Tune the list to your own field. Any hit in external content is a FAIL with the line quoted. The fix to return with the failure: describe how the arrangement actually works — who the parties are and what that means in practice — rather than guaranteeing a result. An absolute promise is a claim you may have to defend; a plain description of the structure is not.

## Step 3: Internal-jargon screen

Grep for the internal shorthand, codenames, and tool names that make sense inside your operation but mean nothing (or reveal too much) outside it. Build this short list yourself from the names you use in daily work. Any hit: FAIL with the line quoted, and note the plain-English replacement to use instead. This overlaps with Step 1 on purpose — a second net here costs nothing and catches names you forgot to add to the main list.

## Step 4: Voice mechanical screen (hard rules only)

Fast grep-level checks against writing that reads as machine-generated or off-brand. Each hit is a FAIL with the line quoted. Adjust the specifics to your own voice; these are a starting set:

- Em dashes and en dashes in prose, if your voice avoids them.
- Exclamation marks. Flag every one; at most a single one should survive review, and only if it earns its place.
- Filler and buzzword phrases you never want to see: `circle back|thought leader|reach out|at the end of the day|move the needle|synergy|it is what it is`.
- The false-contrast construction: `not just|isn't just|don't just|doesn't just|not only` — a tic that reads as generated copy.
- The AI-vocabulary cluster: count hits from a list you keep of words that pile up in machine-written text (`delve, pivotal, crucial, meticulous, tapestry, testament, landscape, underscore, showcase, foster, vibrant, robust, comprehensive, transformative, seamless, boasts, nestled, groundbreaking, renowned, multifaceted, nuanced, invaluable`, and so on). One hit is a flag to judge in Step 5; two or more distinct hits is a FAIL on its own — the cluster is the tell, not any single word.

## Step 5: Structural pass (read, then judge)

Grep catches the mechanical stuff; this step needs you to actually read the piece end to end and judge it. If you keep a written voice or style profile, read it in full first. Then check:

1. **Signs of machine-written prose:** over-explained themes, mechanically even paragraph rhythm, generic stand-ins where a specific named thing belongs, and a flat, sameness register throughout. Each is a yes/no; a failure names the offending passage.
2. **Rule of three:** lists and examples that default to exactly three items for no real reason. One instance is a flag; a pattern of them is a FAIL.
3. **Empty flourish:** stacked short fragments for drama, preachy declarations, self-mythologizing, manufactured enthusiasm, long wind-ups before any point.
4. **Fabrication check:** any fact, quote, statistic, or detail that does not trace to source material you actually supplied. Invented specifics are a FAIL — if the real detail is unknown, the piece should say less, not make something up.
5. **Don't cry wolf.** If your voice profile explicitly *permits* something (functional lists in a how-to post, a sentence that opens with "But"), do not fail it. A gate that flags everything gets ignored, and an ignored gate is worse than no gate at all.

## Step 6: Verdict

Return exactly one block per piece of content:

```
PUBLISH GATE: [PASS | FAIL]
Artifact: <path>
Scope: <which lists ran>
1. Disclosure: [pass/fail/skipped] [detail]
2. Over-promising: [pass/fail] [detail]
3. Internal jargon: [pass/fail] [detail]
4. Voice mechanical: [pass/fail] [failing lines with line numbers]
5. Structural: [pass/fail] [named passages]
Fix list: [numbered, one line each, in the order they appear in the content. Omit on PASS.]
Reminder: PASS is not publication approval. Your explicit go on this specific piece is still required.
```

No edits are made and none are offered inline — the caller applies the fixes and runs the gate again. Don't log routine runs anywhere. But if the gate itself misfires — a false pass or a false fail you confirm by hand — that is worth recording, and worth improving this skill so it doesn't happen twice.

## Wiring it in

Call this gate as the last step of any skill or workflow that stages external content — right before a post publishes, before a newsletter note goes out, before a marketing email is queued. Until a given workflow is wired to call it automatically, running this gate by hand before you stage anything is the working procedure. The habit is the whole point: the check only protects you if it runs every time.
