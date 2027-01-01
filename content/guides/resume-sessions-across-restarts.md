---
title: "How to Recover Work Across Restarts"
linkTitle: "Recover Work Across Restarts"
description: "Understand what Sortie preserves across process restarts, how interrupted issues are picked up again, and how to verify that its state survives a shutdown or crash."
author: Sortie AI
date: 2026-03-29
weight: 100
url: /guides/resume-sessions-across-restarts/
---
Sortie keeps its state in a SQLite database, so a planned restart or a crash needs no recovery steps from you. Check below what comes back, and make your hooks safe to run again on an existing workspace.

## Prerequisites

- A [working Sortie setup](/getting-started/quick-start/) that has dispatched at least one issue

## What survives a restart

| State | After the restart |
|---|---|
| Pending retries | They keep their attempt number and scheduled time. |
| Run history | The `max_sessions` budget still counts every session an issue has used. |
| Token totals and the last session of each issue | Kept. |
| Parked issues | Stay parked. |
| [Held handoffs](/guides/wait-for-ci-before-review/) | Stay held, with their count of CI fixes. The limit includes the time Sortie was down. |
| Acknowledged [attention items](/reference/http-api/#post-apiv1attentionidacknowledge-acknowledge-an-attention-item) | Stay acknowledged while the item exists. |
| Escalated pull request reactions | Stay escalated. Sortie runs no second round of fixes and applies no second label. |
| Users, service accounts, API tokens, and sign-in sessions | Kept, so nobody has to sign in again unless their [session has expired](/reference/authentication/#sessions). |

The fix counters of pull request reactions that have not escalated, and that no held handoff keeps, are held in memory and start again. A CI, review comment, or merge conflict fix that a restart cut off starts again if its problem is still there. See [retry budgets](/reference/reactions/#retry-budgets) for when a restart starts no fix.

A setup link that nobody used does not carry over on a new installation. The next start replaces it, so use the newest one.

## What happens to in-flight sessions

How Sortie ended decides what happens to its agent processes.

**A stop.** On `Ctrl+C` or a termination signal, running agent processes receive a graceful shutdown signal, then are force-terminated once [`agent.stop_grace_ms`](/reference/workflow-config/#agent) elapses, five seconds by default. Collecting each agent's output and draining the workers outlasts that period by a fixed margin, so budget the stop timeout you give Sortie against the whole [shutdown sequence](/reference/cli/#signals) rather than against the grace period alone. Each interrupted run is recorded in run history with the status `cancelled`. The dashboard shows it as Cancelled. That status belongs to the one run that was stopped, not to the issue.

**A crash or `kill -9`.** Sortie gets no chance to stop its agents or to record their runs, so run history has no entry for them. On Linux and macOS, an agent process on Sortie's machine can keep running and working in its workspace. The next start does not stop it, and can dispatch a second agent for the same issue into the same workspace. Before you start Sortie by hand, look for leftover agent processes with `ps` and end them. A systemd service with the default `KillMode` ends them when Sortie dies, and so does a container that stops with Sortie. On Windows, agent processes end with Sortie.

In both cases, the issues those agents were working on are left in a recoverable state:

- Their tracker status hasn't changed (still "In Progress" or whatever your active state is)
- Their workspace directories remain on disk
- A run interrupted mid-work leaves no pending retry. An issue whose retry was already queued when Sortie ended keeps it

Sortie picks them up again at the next start:

1. Sortie loads the pending retries from the database. A retry whose time has passed fires at once.
2. The poll loop starts and fetches candidate issues from the tracker.
3. Previously in-flight issues appear as candidates: they're still in an active tracker state.
4. Sortie dispatches them again, reusing existing workspace directories.
5. The `before_run` hook runs in the existing workspace (for example, `git pull` to bring the workspace up to date).
6. The agent starts in that workspace with all previous work preserved on disk.

The agent's conversation does not survive. A run that was interrupted mid-work leaves no retry entry, so its issue is dispatched as a fresh attempt: a new agent session that receives the prompt again and knows only what the previous session wrote to the workspace. Only a continuation that was already queued when Sortie ended resumes its earlier session.

The workspace contains whatever files the agent wrote before it ended, unless a hook removes them. A `before_run` hook that runs `git reset --hard` discards every uncommitted change the previous session made.

## What happens to handoff-stage PRs

A handoff-stage issue has an open pull request and has moved to your `tracker.handoff_state` (for example, "In Review"), so it is no longer a dispatch candidate. If you configured CI or review reactions, Sortie resumes watching these issues at startup, using:

- The latest successful run of each issue in the run history.
- The current state of those issues in the tracker.
- The pull request recorded in the workspace file `.sortie/scm.json`.

Sortie then restores the escalations that stood when it stopped. A restored escalation keeps its start time and the tries it used, and it ends if a person has moved the issue out of the handoff state. An escalated issue is restored even when the limits below leave it out. A stored escalation ends if its reaction kind is no longer configured or its issue has no successful run. Review comments left while Sortie was down are picked up within one review poll interval.

Recovery is bounded so startup stays fast:

- It takes the most recent 200 issues with a successful run in the last 30 days.
- It skips an issue whose last push is older than 30 days. The push time is `pushed_at` in `.sortie/scm.json`, or else the time the run completed.
- To bring a skipped issue back, move it to an active state.

Write `pushed_at` from the `after_run` hook that pushes the pull request. See [Configure review feedback](/guides/configure-review-feedback/) and [Configure CI feedback](/guides/configure-ci-feedback/) for hook examples.

The startup log confirms what was recovered:

```
time=2026-05-14T10:00:01.500+00:00 level=INFO msg="pending reaction recovery completed" enabled=true candidates=3 cap_skipped=0 state_checked=3 review_recovered=2 ci_recovered=2 ... stale_skipped=0 skipped=1 success=true
time=2026-05-14T10:00:01.502+00:00 level=INFO msg="reaction escalation restore completed" applied=1 rebuilt=0 ended=0
```

`stale_skipped` counts issues that aged out, and `skipped` counts the ones left out for another reason, such as a terminal state or missing pull request details. `applied` and `rebuilt` count restored escalations, and `ended` counts the ones dropped. A `WARN` line `pending reaction recovery failed` or an `ERROR` line `reaction escalation restore failed` carries the cause in `error`, and startup continues.

## Design your hooks for restartability

Workspace paths are deterministic. Issue `PROJ-42` always maps to the same directory: `<workspace_root>/PROJ-42`. The first dispatch creates it; every subsequent dispatch reuses it, including dispatches after a restart.

This means your hooks need to handle both cases:

- **`after_create`** runs once, when the workspace directory is brand new. Use it for one-time setup like cloning a repository.
- **`before_run`** runs before every agent attempt, including post-restart dispatches. Use it to refresh the workspace.
- **`after_run`** runs after every agent attempt. Use it to preserve work.

These hooks keep the previous session's work, including changes it had not committed:

```yaml
# WORKFLOW.md (front matter excerpt)
workspace:
  root: /var/lib/sortie/workspaces
hooks:
  after_create: |
    git clone git@github.com:acme/backend.git .
  before_run: |
    set -e
    git fetch origin
    branch="sortie/$SORTIE_ISSUE_IDENTIFIER"
    git checkout "$branch" 2>/dev/null || git checkout -b "$branch" origin/main
    if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
      git merge --ff-only "origin/$branch"
    fi
  after_run: |
    git add -A
    git diff --cached --quiet || git commit -m "sortie: $SORTIE_ISSUE_IDENTIFIER"
    git push origin HEAD
```

After a restart the workspace exists, so `after_create` is skipped. `before_run` stays on the issue's branch and brings in commits that others pushed to it, and `after_run` commits and pushes what the session produced. If the workspace and the remote branch each hold commits the other lacks, `before_run` fails the attempt instead of discarding either side.

See [Set Up Workspace Hooks](/guides/setup-workspace-hooks/) for more patterns.

## Verify persistence is working

### Check the database file

The database is `.sortie.db` in the directory of your `WORKFLOW.md`, unless [`db_path`](/reference/workflow-config/#db_path) or `SORTIE_DB_PATH` names another file. In a container, keep it on a volume.

```bash
ls -l /etc/sortie/.sortie.db
```

On a new installation, only the account that runs Sortie can read it:

```
-rw------- 1 sortie sortie 352256 Mar 29 10:15 /etc/sortie/.sortie.db
```

An upgraded installation keeps the mode the database had, often one that lets every account on the machine read it:

```
-rw-r--r-- 1 sortie sortie 352256 Mar 29 10:15 /etc/sortie/.sortie.db
```

Sortie then logs a warning at each start that names the files. Restrict them with `chmod 600`, unless another account runs `sortie stats`.

### Read the startup logs

Sortie logs which database it opened:

```
time=2026-03-29T10:00:01.100+00:00 level=INFO msg="database path resolved" db_path=/etc/sortie/.sortie.db
```

### Use the dashboard

The [dashboard](/reference/dashboard/) shows run history and pending retries from the database. A new installation shows them after you [create the administrator](/guides/set-up-sign-in/) and sign in. An upgraded one shows them without sign-in until you [turn sign-in on](/guides/turn-on-sign-in/).

### Test it yourself

```bash
sortie ./WORKFLOW.md
# Wait for a dispatch in the log, then press Ctrl+C
sortie ./WORKFLOW.md
```

After the restart, check that:

- The issue is dispatched again, if it is still in an active state and within its budgets
- Its `workspace prepared` line names the same directory, and `after_create` does not run again
- A retry that was pending fires at its scheduled time

## Related guides

- [Configure Retry Behavior](/guides/configure-retry-behavior/) for backoff timing and session budgets
- [Set Up Workspace Hooks](/guides/setup-workspace-hooks/) for hook patterns
- [Run as a systemd Service](/guides/run-as-systemd-service/) for automatic restart on failure
- [Monitor with Logs](/guides/monitor-with-logs/) for filtering the log
