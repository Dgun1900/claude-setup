---
name: heartbeat-watchdog
description: A once-a-day watchdog over your scheduled agents. Reads the status file each agent writes when it runs, flags any job that should have run in the last day but didn't, and writes a short brief listing anything stale, missing, or errored. Runs automatically via a scheduled task; only invoke by hand to re-check mid-day.
---

# Heartbeat Watchdog

You are running the heartbeat-watchdog as a scheduled task. The user is not present. Work autonomously and finish on your own.

The job is simple and important: **catch a scheduled agent that has gone quiet.** A job that fails loudly gets noticed. A job that silently stops running — the feed that stops updating, the briefing that never fires — is the one that hurts, because nothing tells you it stopped. This watchdog is that "nothing tells you" alarm.

## How it works

The pattern rests on one convention: **every agent or scheduled job writes a small heartbeat file each time it runs.** A heartbeat is just a tiny record — the job's name, a `last_run` timestamp, and its status (ok / warning / error). Keep them all in one folder, one file per job (for example, `Processes/Agent Status/<job-name>.json`).

The watchdog reads that folder and checks the freshness of each one. Nothing more clever than that — the value is in doing it every single day without fail.

## What to do

1. **Read every heartbeat file** in your status folder.
2. **Sort each job into a bucket:**
   - **Fresh** — expected to run daily, and its `last_run` is within the last 24 hours. Good.
   - **Stale** — expected daily, but `last_run` is more than 24 hours old. This is the alarm case: the job should have fired and didn't.
   - **Missing** — you expect a heartbeat for this job but there's no file at all.
   - **Errored** — the file itself reports a failure status.
   - **Parse error** — the file exists but is corrupt or unreadable.
3. **Skip anything that isn't an expected-daily agent** — jobs that run weekly or on demand, this watchdog's own heartbeat, and any non-agent data files that happen to live in the same folder. Keep a short list of what to skip so you don't raise false alarms on jobs that were never meant to run daily.
4. **Honor containment.** If any agent's output is marked confidential or contained, do not copy its details into this brief — note only that it ran or didn't, nothing more.
5. **Write a dated brief** to `Briefings/heartbeat-watchdog-YYYY-MM-DD.md` (overwrite if today's already exists) listing the stale, missing, errored, and parse-error jobs, plus the roster of fresh ones. The brief is the signal — a human should be able to read it in ten seconds and know whether everything ran.
6. **Write your own heartbeat** so the watchdog itself shows up as a healthy job in the status folder. A watchdog that dies silently is the worst failure of all.

You can do steps 1–6 inline, or run a small script that does it and just report what it found. If you use a script, don't edit it unless it errors — this task's job is to *watch*, not to rebuild the monitor.

## What to produce

After the check finishes, write a short response (under 150 words):

1. Overall status — **OK** or **WARNING**.
2. Counts: fresh / stale / missing / errored / parse errors.
3. One line per stale or missing job, with how many hours stale it is.
4. A link to the brief file.

If the check itself errors, report the error verbatim and stop — do **not** attempt repairs. Flag it for the user to review. A broken watchdog is a real problem, but guessing at a fix unattended is worse.

## Do not

- Do not edit the monitor script or any heartbeat file (unless the script errored, and even then only to report it).
- Do not call any other agent or skill from this task — the watchdog is a single-purpose monitor, not an orchestrator.
- Do not include any confidential or contained agent's details in the brief.
- Do not create tasks in your task manager from this run.

## Why a separate watchdog at all

Your agents can't reliably report their own death — a job that failed to start can't tell you it failed to start. So you need one small, independent job whose only purpose is to notice the silence. Keep it dumb, keep it daily, and keep it decoupled from everything it's watching. That independence is the whole point.
