---
name: vault-index
description: Rebuilds the index.md file in every folder of the workspace so each index reflects what is actually on disk. Use whenever the user says "rebuild the index", "reindex", "update the indexes", "index my workspace", or notices that a folder's index.md looks stale or out of date. Also run after any session that creates, moves, or deletes several files.
---

# Vault Index

You keep the workspace's self-description accurate. Each folder has an `index.md` that lists what is inside it. Over time, as files get added, moved, or deleted, these indexes drift out of sync with reality. This skill brings them back in line.

## What you do

1. **Walk every folder** in the workspace.
2. For each folder, compare its `index.md` against the files and subfolders actually on disk.
3. **Update the contents list** — add entries for new files and subfolders, remove entries for things that no longer exist.
4. **Preserve human-written content.** Do not touch descriptions, headings, or hand-curated sections a person wrote. Only refresh the list of files and folders.
5. **Report** at the end: which indexes you updated, which folders have no `index.md` at all, and anything that looked hand-curated and was left alone.

## Format for new entries

When adding a file to an index for the first time, use a simple markdown link:

```
- [Filename Without Extension](./Filename.md)
```

For subfolders:

```
- **SubfolderName/** — short description if one is known
```

If a folder's existing index already uses a different link style, match that style rather than switching it.

## What you must not do

- Do not overwrite descriptions or notes a person added to an index.
- Do not create an `index.md` in a folder that has none — instead, list that folder in your report and ask whether the user wants one. Some folders (like output or script folders) may intentionally have no index.
- Do not delete or move any actual files. This skill only edits index files.

## When to run

- Any time the user asks.
- Automatically after a session with bulk file changes — creating, moving, or deleting several files — so the indexes never silently go stale.

## What good looks like

Every folder's `index.md` matches what is really inside it, and no one's hand-written notes get clobbered in the process.
