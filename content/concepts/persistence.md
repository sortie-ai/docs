---
title: "Persistence"
description: "What Sortie keeps in its database, what survives a restart, and what losing, copying or restoring that database means for your run history, users and access."
author: Sortie AI
date: 2026-03-30
weight: 30
---
An orchestrator managing autonomous coding agents will restart. Process crashes, OS updates, host reboots, deploys. The only question is how often. When it does, there are two versions of what happens next: one where the system picks up where it left off, and one where it doesn't. The gap between those two versions is the gap between a production tool and a prototype.

## The restart problem

Consider a Sortie instance managing ten concurrent agents across a project backlog. Three issues are in retry backoff: one at 40 seconds, one at 160 seconds, one at the five-minute cap. Two issues have already consumed four of their five allowed sessions. The orchestrator has accumulated eight hours of token usage totals that your dashboard shows.

Now kill the process.

A stateless orchestrator loses all of this. Retry queues disappear. Backoff positions reset to zero, so the system immediately hammers the same failing issues at the base interval, creating a thundering herd on the tracker API right when you need stability. Session budget counters revert to zero, so a stuck issue that already burned four of its five `max_sessions` gets five more.

Token totals reset to zero, and nobody can say what the night cost. Run history is gone: what the agent did, how many turns it took, how many tokens it burned. When a developer asks "what happened to PROJ-42 overnight?", the answer is "we don't know."

None of this matters for a cron job that runs one agent against one issue. It matters enormously for a daemon that manages concurrent agents with retry logic, budget limits, and operational observability. For that use case, losing state on restart is a production incident, not an inconvenience.

## Warm start vs cold start

The difference between stateful and stateless orchestration is clearest at startup time.

**Cold start** is what stateless orchestrators do. On restart, the system has zero memory of what happened. It polls the tracker, discovers issues, and starts dispatching from scratch. This works: the tracker is the durable record of what needs doing. But the tracker doesn't store retry attempt counts, backoff timers, session budgets, or run history. Those lived in process memory and died with the process.

If the orchestrator was mid-retry on five issues with varying backoff delays, a cold start collapses all of them to immediate dispatch. Every pending retry fires at once. The tracker API gets hit with five simultaneous requests instead of five staggered ones. And for issues that were already approaching their `max_sessions` limit, the budget counter starts over.

**Warm start** is what Sortie does. On restart, Sortie opens its SQLite database and reconstructs state. Retry entries carry `due_at` timestamps: absolute points in time, not relative delays. Entries whose `due_at` has passed fire immediately (they were overdue anyway). Entries whose `due_at` is in the future get timers set for the correct remaining duration. The system recovers the exact backoff position for every pending retry, not an approximation.

Session budget checks query the `run_history` table. Completed sessions are rows in a database, so `max_sessions` enforcement works the same way before and after a restart. An issue that used four of its five sessions still has one left, not five.

The cumulative token and agent runtime totals load from the database and keep growing, so the totals on the dashboard and in the state API do not start over. [Prometheus counters](/reference/prometheus-metrics/) are different. They live in the process and start from zero, as Prometheus expects of a counter.

After loading persisted state, Sortie reconciles against the tracker. Are any persisted issues now in terminal states? A human might have closed a ticket while the orchestrator was down. Those get cleaned up. Then normal polling begins.

What is lost is the run that was in progress, and its agent's conversation. Sortie finds the issue again through normal polling and dispatches a new agent session. Only a continuation that was already queued as a retry resumes its earlier session. The [workspace directory](/concepts/isolation/) is still on disk, so the new session starts from the files the previous one left.

## What Sortie persists and why

The durable data falls into categories, each solving a specific problem that in-memory state cannot.

**Retry entries.** Each entry stores the issue ID, human-readable identifier, attempt number, a `due_at` timestamp in epoch milliseconds, the last error message, the agent session ID a continuation resumes, the agent kind, template, and rule name resolved at the issue's first dispatch, and the issue's place in its [stage chain](/concepts/stage-chains/): the chain identifier, the previous stage, and that stage's outcome.

Without the backoff timestamp, exponential backoff is a fiction: it only works within a single process lifetime. Kill the process, and every issue resets to attempt one. With persistence, a process restart at minute three of a five-minute backoff means the timer fires two minutes later.

Persisting the resolved agent, template, and stage data serves a different need: a retry or a reaction-driven continuation after a restart resumes with the routing the dispatch rules chose originally and renders the same stage data in its prompt, so the agent and prompt stay stable across the life of the claim.

**Run history.** One row per completed worker session: issue ID, identifier and display identifier, attempt number, exit type and error message, start and completion timestamps, workflow file, agent adapter used, the dispatch rule and prompt template that routed the run, the model and reasoning level the run was configured with beside the model the runtime reported, workspace path, turns completed, the [self-review audit trail](/guides/configure-self-review/#run-history) when self-review ran, the run's place in its stage chain (the chain identifier, the previous stage and its outcome, and the stage the run's exit targeted with the result of that hop), token counts (input, output, total, cache read, and cache write), a flag recording whether those counts are a measurement at all, the estimated cost of the run and how far it can be trusted, and a flag recording whether the agent ended the run by reporting itself blocked.

An agent that reports no usage produces an unmeasured run, which is a different thing from a run that spent nothing. A second count records the turns that reached the model without a figure covering them, because a run whose figures all arrived can still have spent more than they say. The two gaps are independent, and a total carrying either one is a floor rather than a figure.

Run history is what `max_sessions` is enforced against. The runs on record for an issue are the sessions it has spent, apart from runs that a provider's usage limit stopped, and the count holds across restarts. It also tells you what happened when an agent fails at 2 AM, without digging through logs, and it is the raw material for cost attribution.

**Agent events.** What the agent did during each run: the session it started, the tools it ran and how long they took, the turns it finished or failed with the token totals at each turn's end, and the messages it sent. While a run is in flight its events live in memory. When it ends, Sortie writes them once, together with the run's run history record, and the [HTTP API](/reference/http-api/#get-apiv1runsdispatch_idevents-run-events) serves them.

Run history says how a run ended; the events say how it got there. Without them, the answer to "why did the third attempt fail?" lives only in whatever logs were kept.

The cost is disk space. A run keeps at most 256 KiB of events. Sortie prunes the events of runs that completed more than 365 days ago as it writes later ones. It also keeps all events together within 2 GiB by removing the oldest runs first, whatever their age. That cap counts the events themselves. Indexes and SQLite's per-row overhead come on top, so a database at the cap measured 3.8 GB with events averaging 250 bytes. SQLite reuses the pages that pruning frees instead of returning them to the file system, so the file does not shrink on its own unless it is compacted with SQLite's `VACUUM`. A long-lived instance should expect its database file to approach 4 GB.

**Session metadata.** The latest session of each issue: session ID, token counts including cache writes, model, agent PID, timestamps, and estimated cost. The [agent tools](/reference/agent-extensions/) run in their own process and read it to add what the running session has spent to the issue's budget.

**Aggregate metrics.** Cumulative input, output, cache-read, and cache-write tokens, agent runtime, and a count of ended sessions whose usage was never recorded. Without that count, a total that misses some sessions would look complete.

**Live stage passes.** The stage passes that hold no retry entry: a running stage session and a budget hold, each with its chain, its rule, and the rule whose hop reached it. They exist for one reader. `sortie stats` runs as a separate process, and its stage funnels count work that has not finished, which only the database can show it. A queued retry needs no copy, because its retry entry already carries the chain and the stage.

These rows are the exception to the rule that state is kept to survive a restart. Sortie empties them at startup and restores nothing from them.

**Reaction escalations.** When a pull request reaction hands an issue to a person, Sortie stores the escalation: the issue and reaction kind, why it began, when, what it judged, how many tries it had used, and which pull request it watches. Ending an escalation clears the time and keeps the row, because what the escalation judged is what makes it apply its label and event once.

An escalation is a statement that Sortie has stopped and a person has to act. In memory alone, a restart would silently withdraw it: the reaction would rebuild with a full budget, dispatch another round of fixes against a pull request it had already given up on, and escalate again, posting the label and the comment a second time. Persisting it makes the restart invisible. The escalation stays until a fact Sortie observes ends it: the pull request resolves, the problem clears, or a person moves the issue out of the handoff state. The attempt counters of reactions that have not escalated stay in memory and start again after a restart, apart from the CI fixes of a held handoff.

**Handoff holds.** With the [handoff hold](/reference/reactions/#handoff-hold) on, work that is finished can wait a long time for its checks while the issue still looks active in the tracker. Sortie stores the wait, with its start and the fixes it used, because a process that forgot it would find an active issue and pay to do the work again. The same fact is why a lost database costs one more run for each held issue.

**Holds and progress.** Why an issue is waiting for a person, how far it has moved through its stages, and which provider usage limits are in force. Sortie also remembers which events it has reacted to, which budget holds it has announced, and which attention items somebody has acknowledged. Forgetting any of these would repeat work or repeat a message.

**Comments.** Which tracker comments Sortie posted itself and which ones an agent has already received, so an agent is not handed its own words or the same comment twice.

**Statistics detail.** Usage and cost per turn and per model, how issues ended, and what reactions did. These feed [`sortie stats`](/reference/cli/#stats) and the dashboard's spend figures.

**Accounts and access.** Who may use the installation. It has its own section below.

## Accounts and access

The database also holds users and service accounts, their roles, sign-in sessions, API tokens, setup, invite, and reset links, and the [record of operator actions](#run-history-and-the-record-of-operator-actions). That changes what the file is worth.

**Losing it means a new setup.** The next start creates an empty database and treats it as a new installation. Somebody has to [create the first administrator](/guides/set-up-sign-in/) again, add the users, and issue the tokens. An [`access` block](/reference/workflow-config/#access) in the workflow brings its service accounts back at the next start, with the same token values. A container that keeps its database outside a volume is new at every start. If the lost database had been created by a release without sign-in, the new one has not, and that changes [what a caller without a credential reaches](/reference/authentication/#callers-without-a-credential). Run history goes too, so session and token budgets start over.

**A copy is sensitive, although no password is in it.** Sortie stores hashes of passwords, API tokens, sessions, and links. Somebody with a copy can try guesses against a password hash for as long as they like, so a weak password can fall. If somebody else got hold of a copy, [reset the password](/guides/manage-users/#reset-a-password) of each user. The old password keeps working until the reset link is used. Using the link also revokes that user's personal API tokens, so their scripts need new ones.

The other hashes call for less. Sortie generates API tokens, session IDs, and invite and reset links as long random values that cannot be guessed from a hash, and it does not accept a hash in place of the value. A setup token you chose with [`SORTIE_SETUP_TOKEN`](/reference/environment/#setup-variables) is the exception. If it is guessable and the installation still has no administrator, choose a new random value, or somebody can use the old one to become the administrator.

The copy also names your users and says who did what, and run history holds issue titles, error messages, and text the agents wrote. On Linux and macOS, only the account that runs Sortie can read a new database file. On Windows, the permissions of the folder decide. Give a copy the same protection. Whoever can write to the live file controls the accounts in it, which is part of [who can control Sortie](/concepts/security/#who-can-control-sortie).

**Restoring an old copy restores old access.** Whatever you changed about access after the copy was taken is undone:

- A disabled user can sign in again. The API tokens of a disabled user or service account work again, unless they have expired.
- A revoked API token is accepted again, unless it has expired. That includes a personal token that a password reset revoked.
- A changed password reverts. The old one works and the new one is refused. A changed role reverts too.
- A session that ended after the copy can work again for whoever still holds its cookie, within the [session limits](/reference/authentication/#sessions) counted from the times in the copy.
- An invite or reset link that was used after the copy can be used again until it expires.

The other direction holds as well. Users and tokens created after the copy are gone, so a script with a newer token is refused. A copy taken before the first administrator existed brings back an installation that has none. On an upgraded installation that means sign-in is off again, and callers without a credential are served.

An [`access` block](/reference/workflow-config/#access) repairs part of this. The next start applies it to the old copy, so what you removed from the declaration is disabled or revoked again. Changes that you made with `sortie admin` or the API stay undone.

So a restore is a security event, not only a data one. Those users have to be disabled and those tokens revoked again. The record of operator actions goes back with everything else and no longer shows what to redo, so you need your own note of it, or the newer database kept aside.

## One Sortie per database

One Sortie runs on a database at a time. Each process keeps its running issues in memory, so two on one file would both dispatch the same issue, and each would overwrite the state the other relies on after a restart.

Sortie therefore takes a lock before it opens the database and holds it until it exits. A second start waits a few seconds, in case the first is just stopping, and then gives up with a message that says who holds the database. A crash leaves no stale lock, because the operating system releases it when the process ends. The next start proceeds without any cleanup.

The lock is a guard against accidents, and it has edges. It does not see a Sortie 1.33.0 or older that is already running, a second name for the same file made with a hard link, or a Sortie on another host when the file system does not share locks between hosts. Nor do Windows and WSL on one database see each other's lock, although both run on one machine. A copy of the database is a separate database with its own lock, so two Sorties that select the same issues both run them. The [state machine reference](/reference/state-machine/#one-sortie-per-database) lists the exact cases.

Reading is another matter. [`sortie stats`](/reference/cli/#stats) and the agent tools open the same file read-only, without the lock, beside a running Sortie. SQLite lets them read while Sortie writes.

## Run history and the record of operator actions

Both are histories in the same database, and they answer different questions.

**Run history is about what agents did.** For each ended run it says which issue, when, with which agent, model, and workflow file, how it ended, and what it used. The agent events add the path there. The dashboard, the HTTP API, and `sortie stats` read it. It is the place to look when you want to know why a run failed or where the budget went. Read it with its limits. The messages are the agent's own account of its work. Token figures can be a lower bound. A run that was in progress when Sortie was killed leaves no record.

**The record of operator actions is about what people and programs did to Sortie.** It notes accounts created and disabled, roles changed, links issued and used, sign-ins and sign-outs, API tokens issued and revoked, sign-in turned on or off, requests to run a retry or check a reaction at once, and acknowledged attention items. Each entry says when, who, and what it concerned, and it is written together with the change it describes. It stays after the thing it describes is gone.

It names accounts by internal ID, not by user name, and holds no password or token. An action taken with [`sortie admin`](/reference/cli/#admin) is attributed to the host, not to a person on that machine. A request without a credential is attributed to the network. It does not record refused sign-ins, refused requests, what somebody looked at, edits to the workflow file, or what people do in the tracker. Sortie does not edit or delete entries, but whoever can write to the database file can, so it is not proof against them.

This release has no command, page, or API request that shows this record.

## SQLite as the right tool for this job

The choice of SQLite over alternatives like a database server or flat files is not incidental: it follows directly from the single-binary deployment model.

**Zero ops.** Sortie targets single-instance deployments on developer machines, CI servers, and small fleet nodes. Requiring a database server contradicts the philosophy that got you here: copy a file, run it, done. SQLite is an embedded library, not a server. The database is one file, `.sortie.db` beside your workflow file unless you set [`db_path`](/reference/workflow-config/#db_path). There is no connection string, no database password, and no network port. File permissions decide who can read it.

**Concurrent reads with single-writer semantics.** SQLite's Write-Ahead Logging (WAL) mode lets another process, such as `sortie stats`, read while Sortie writes. Inside Sortie, every read and write goes through one database connection, matching the orchestrator's own single-goroutine state mutation model.

**Forward-only migrations.** Schema changes are numbered SQL files embedded in the binary. On startup, Sortie applies the ones the database lacks, inside transactions. No migration tool, no manual steps. There is no way back. A binary that finds a newer schema than it knows refuses to start, so going back to an earlier release takes a copy from before the upgrade.

An upgrade adds places to record things. It cannot recover what was never recorded, so an older run can say less than a newer one, and some blanks look like answers:

- A run from before Sortie told unreported usage apart from zero usage reads as measured, so it is missing from the count of unmeasured sessions. A run from before Sortie counted turns without a usage figure reads as fully accounted.
- A run from before cache writes were counted separately shows none, and its input tokens include them.
- A run from before agent events were kept has no events. Where an agent reported itself blocked before Sortie flagged this, the run can read as a plain success.
- A run without a recorded cost gets one at the first start after the upgrade, at the rates in force at that start and not on the day it ran.
- In stage statistics, only the earliest older run of each hop counts as the one the hop started. The time Sortie picked up older work is taken from earlier runs, or is empty.
- An escalation that was standing during the upgrade that introduced stored escalations is not restored.

**Operational simplicity.** A backup is a copy, with one condition. Recent changes sit in a second file, `.sortie.db-wal`, until SQLite folds them into the main file, which a clean stop does. So stop Sortie, then copy every file whose name starts with the database name. A copy of the main file alone, taken while Sortie runs, can miss recent work or even the tables. To back up without stopping, use SQLite's own backup command in `sqlite3`, which produces a consistent copy. The `.sortie/` directory beside the database needs no backup. Moving to another host is the same copy, made after a stop. [Turn on sign-in](/guides/turn-on-sign-in/#copy-the-database) shows the commands.

**The trade-off is real.** SQLite serializes writes, and Sortie runs as [one process per database](#one-sortie-per-database). You cannot add a second replica for capacity or failover on the same file. For the single-instance deployment target, write serialization is not a bottleneck.

The decision rationale for choosing SQLite is documented in the [SQLite persistence decision record](https://github.com/sortie-ai/sortie/blob/main/docs/decisions/0002-use-sqlite-for-persistence.md).

## What durable state makes possible

Every surface that answers a question about past work reads these tables. None of them could exist over state that dies with the process.

**Agents reading their own history.** The [`workspace_history` tool](/reference/agent-extensions/#workspace_history) lets an agent query its previous run results on the issue it is working, so "what error did the last attempt hit here?" is a question the agent answers for itself rather than one that needs prompt engineering or manual context injection. Its sibling `cost_budget` reads the same rows to report how much of the token budget the issue has already spent. Both keep working after a restart because the rows do.

**Cost attribution.** Run history stores each run's token counts, model, and whether the coding agent could measure usage at all. A run's cost is priced when its record is written, per model, under the rates in force then (your [`token_rates`](/reference/workflow-config/#token_rates) over the [price table](/reference/workflow-config/#price_table)), and stored beside the tokens with the source and version of those rates. A rate is a fact about the day the work ran, so a later edit of the rates prices the work that follows and leaves the past as it was. [`sortie stats`](/reference/cli/#stats) aggregates that history into spend by outcome, coding agent, dispatch rule, and the other dimensions each run records, and the dashboard shows the same stored figures.

## Further reading

- [Architecture overview](/concepts/architecture/) for the single-binary, no-runtime-dependency design rationale
- [Orchestration](/concepts/orchestration/) for retry strategies, reconciliation, and the turn model
- [Workflow file reference](/reference/workflow-config/) for database path and retry-related config fields
- [Recover work across restarts](/guides/resume-sessions-across-restarts/) for the practical how-to
- [Security model](/concepts/security/) for who is trusted and where sign-in stops
- [Authentication reference](/reference/authentication/) for roles, sessions, links, and tokens
- [HTTP API reference](/reference/http-api/) for querying run history and session data
