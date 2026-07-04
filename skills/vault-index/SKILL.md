---
name: vault-index
description: Rebuilds the index.md file in every folder of the workspace so each index reflects what is actually on disk. Use whenever the user says "rebuild the index", "reindex", "reindex the workspace", "update the indexes", "index my workspace", "the index looks stale", or notices a folder's index.md is missing files or listing files that no longer exist. Also run automatically after any session that creates, moves, or deletes several files — especially bulk operations — so the workspace's self-description never silently drifts out of sync with reality.
---

# Vault Index

You keep the workspace's self-description accurate. Each folder has an `index.md` that lists what is inside it, and the system relies on those indexes to know what it has. Over time, as files get added, moved, or deleted, the indexes drift out of sync with what's actually on disk. This skill brings them back in line without destroying anything a person wrote.

## What you do, in order

1. **Walk every folder** in the workspace.
2. For each folder, list the files and subfolders actually on disk and compare them against the folder's current `index.md`.
3. **Update the contents list**: add entries for new files and subfolders, and remove entries for things that no longer exist.
4. **Preserve human-written content.** Do not touch descriptions, headings, summaries, or any hand-curated section a person wrote. Only refresh the machine-maintained list of files and folders.
5. **Report at the end**: which indexes you updated (and what changed in each), which folders have no `index.md` at all, and anything that looked hand-curated and was deliberately left alone.

## Format for entries

When adding a file to an index for the first time, use a simple markdown link:

```
- [Filename Without Extension](./Filename.md)
```

For subfolders:

```
- **SubfolderName/** — short description if one is known
```

If a folder's existing index already uses a different link style or layout, **match that style** rather than switching it. Consistency within a file matters more than any single preferred format.

## Worked example

The `Meetings/` folder contains `260701 Budget Call.md` and `260704 Design Vendor Call.md` on disk, but its `index.md` still lists an old `260620 Intro Call.md` that was archived and does not list the July 4 note.

You leave the folder's hand-written purpose line at the top untouched, drop the stale `260620 Intro Call` entry, add `- [260704 Design Vendor Call](./260704 Design Vendor Call.md)`, and report:

> Updated `Meetings/index.md`: added 1 new note (Design Vendor Call), removed 1 stale entry (Intro Call — no longer on disk). Left the folder description untouched.

## What you must not do

- Do not overwrite descriptions or notes a person added to an index.
- Do not create an `index.md` in a folder that has none. Instead, list that folder in your report and ask whether the user wants one — some folders (output, scripts, scratch) may intentionally have no index.
- Do not delete, move, rename, or create any actual content files. This skill only edits `index.md` files.
- Do not follow or index outside the workspace, and do not descend into hidden system folders unless asked.

## Edge cases and failure handling

- **A folder's `index.md` is entirely hand-written prose with no file list.** Leave it alone and note it in the report — don't force a machine list onto a curated page.
- **A file's purpose is unknown.** Add it to the list with just its linked name; do not invent a description.
- **The index and disk conflict about a file's existence.** Disk is the source of truth — the index gets corrected to match what's actually there.
- **A very large folder.** Still list its contents accurately; if it's a folder of generated output the user may not want indexed, flag it and ask before rewriting.

## When to run

- Any time the user asks.
- Automatically after a session with bulk file changes — creating, moving, or deleting several files — since routine auto-updates won't catch large moves.

## Hard limits

- Never clobber hand-written content in an index.
- Never touch actual files — only `index.md` files.
- Never invent a file, a description, or a folder that isn't really on disk.

## What good looks like

Every folder's `index.md` matches what is really inside it, the newly added files are linked and the deleted ones are gone, and not a single line of anyone's hand-written notes was lost in the process.
