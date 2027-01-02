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

Session budget checks query the `run_history` table. Completed sessions are rows in a database, so `max_sessions` still counts them after a restart. An issue with four of its five sessions on record has one left, not five. A session that a crash or a kill cut off [is not on record](#run-history).

The cumulative token and agent runtime totals load from the database and keep growing, so the totals on the dashboard and in the state API do not start over. [Prometheus counters](/reference/prometheus-metrics/) are different. They live in the process and start from zero, as Prometheus expects of a counter.

After loading persisted state, Sortie reconciles against the tracker. Are any persisted issues now in terminal states? A human might have closed a ticket while the orchestrator was down. Those get cleaned up. Then normal polling begins.

What is lost is the run that was in progress, and its agent's conversation. Sortie finds the issue again through normal polling and dispatches a new agent session. Only a continuation that was already queued as a retry resumes its earlier session. The [workspace directory](/concepts/isolation/) is still on disk, so the new session starts from the files the previous one left.

## What Sortie persists and why

Sortie stores what it would otherwise repeat or misreport after a restart: the work that is waiting, what each run did and spent, and the decisions it has already acted on. It also stores [who may use the installation](#accounts-and-access).

### Pending retries

A retry entry holds the time the retry is due, so a restart does not begin the delay again. Restart Sortie three minutes into a five-minute backoff, and the retry still fires two minutes later. The entry also keeps the attempt number, the last error, and, for a continuation, the earlier agent session to resume. Sortie deletes it when the retry starts, so if that run is then interrupted, the issue begins again as a first attempt.

Routing is stored as well: the agent, prompt template, and dispatch rule chosen at the issue's first dispatch, and its place in its [stage chain](/concepts/stage-chains/), so a later edit of the rules does not by itself reroute the retry. Only if the workflow file no longer has that agent or template does Sortie route the issue again. The template's text and the settings come from the file in force when the retry fires.

Fixes for a pull request are not stored as retries. At startup, Sortie watches the pull request again with the routing of the issue's latest successful run, within [the limits of that recovery](/guides/resume-sessions-across-restarts/#what-happens-to-handoff-stage-prs). A fix that was cut off can start again if its problem is still there.

### Run history

Each agent run that ends gets [a record](/reference/http-api/#get-apiv1runs-run-history) of what ran, how it ended, and what it used. These records are what `max_sessions` counts. A failed CI check that Sortie acts on adds a record that counts too, although no agent ran, so [allow for it in the limit](/reference/reactions/#failing-checks-and-agentmax_sessions). A run that a provider's usage limit stopped is left out only when Sortie knows that it did no work.

**How Sortie ends decides whether a running session is counted.** A clean stop waits for running agents to end and records the runs it interrupts as `cancelled`, and each uses up a session. After a crash or a kill, the run in progress has no record, so it counts against no session, token, or cost budget, and its spend is in no total. The same happens to a run that outlasts the [time limit of a stop](/reference/cli/#signals), or that you abandon with a second stop signal.

A record also says how far to trust it. It keeps the model and reasoning level you configured beside the model the agent reported, and it marks whether the token counts are a measurement and how complete the estimated cost is. A total that includes an unmeasured run, or a turn without a usage figure, is [a lower bound](/concepts/spend-measurement/#completeness-and-provenance).

### Agent events

Run history says how a run ended, and agent events say how it got there: the session it started, the tools it used and how long each took, the turns that finished or failed, and the messages the agent sent, each cut to 1,000 characters. A turn's end carries the token totals so far if usage was measured. Without events, a failure leaves you an error message and whatever logs you kept.

Events stay in memory during the run. Sortie writes them when it ends, together with its run history record, so a crash loses the events of each run in progress.

They also decide how large the database gets. Sortie keeps all stored events within 2 GiB by removing those of the oldest runs first, and it removes events of runs that completed more than 365 days ago [as it writes newer ones](/reference/http-api/#get-apiv1runsdispatch_idevents-run-events). Run history is never pruned. The cap leaves out indexes and SQLite's own overhead, and a database at the cap measured 3.8 GB with events averaging 250 bytes, so plan for about 4 GB, and more as run history grows. The file does not shrink by itself, because SQLite reuses freed space until you compact it with `VACUUM`.

### Decisions already acted on

Some records keep a restart from repeating work you have paid for or a message already sent.

- **Escalations.** A [pull request reaction](/reference/reactions/) acts on events such as failing checks, for example by starting a fix run. When it hands an issue to a person instead, Sortie stores that with the tries it used. Otherwise a restart would start more fixes on a pull request it had given up on, then post the label and comment again. A restart can still end an escalation, for example when its reaction is no longer configured. See [standing escalations](/reference/reactions/#standing-escalations).
- **Handoff holds.** A [handoff hold](/reference/reactions/#handoff-hold) keeps a finished issue in its active state until the checks on its pull request finish. Sortie stores when the wait began and the CI fixes used. Without that record, the issue looks like work to do. If you lose the database, each held issue that is still eligible costs at least one more run.
- **Progress and notices.** Sortie stores why an issue is waiting for a person, how far it has moved through its stages, and which provider usage limits are in force. It also remembers events it has reacted to, budget holds it has announced, and attention items somebody has acknowledged.
- **Comments.** Sortie records the tracker comments it posted and those it gave to each agent conversation. The [comment feed](/reference/workflow-config/#comment_feed) then leaves out Sortie's own comments and does not repeat an unchanged one in the same conversation. An edited comment is given again, and a new conversation also gets the earlier ones.

A reaction that has not escalated gets its full limit of fixes again after a restart, because its count is not stored. The CI fixes of a held handoff are the exception.

If Sortie cannot read the pending retries, it does not start. If it cannot read other parts of this state, it logs the problem and [starts without them](/reference/state-machine/#recovery-at-startup).

### Totals and statistics

The cumulative token and runtime totals are saved each time a session ends, with a count of the sessions whose usage was never recorded. That count shows when a total is incomplete. Usage and cost per turn and per model feed [`sortie stats`](/reference/cli/#stats) and the dashboard's spend figures. How issues ended and what reactions did appear with the runs and issues they belong to.

A few records describe work in progress, for programs that run beside Sortie. The [agent tools](/reference/agent-extensions/#cost_budget) add the running session's spend to the issue's budget, and `sortie stats` counts stages that have not finished.

## Accounts and access

The database also holds users and service accounts with their roles, sign-in sessions, API tokens, setup, invite, and reset links, and the [record of operator actions](#run-history-and-the-record-of-operator-actions). So losing, leaking, or restoring it changes who can get in.

### If you lose the database

The next start creates an empty database, as on a new installation. Somebody has to [create the first administrator](/guides/set-up-sign-in/), add the users, and issue the tokens again. An [`access` block](/reference/workflow-config/#access) in the workflow file brings back its service accounts with the same token values. Run history goes too, so session, token, and cost budgets start over.

A container that keeps its database outside a volume loses it each time it is replaced. If the lost one came from a release without sign-in, it may have served callers without a credential. A new one [refuses them](/reference/authentication/#callers-without-a-credential) unless `server.trust_network` is `true`.

### If somebody gets a copy

**A copy is sensitive, although no password is in it.** Sortie stores hashes of passwords, API tokens, sessions, and links. Whoever has a copy can guess at a password hash without limit, so a weak password can fall. [Reset the password](/guides/manage-users/#reset-a-password) of each user. The old one works until the reset link is used, which also revokes the user's personal API tokens, so their scripts need new ones.

API tokens, session IDs, and invite and reset links are long random values that cannot be guessed from a hash, and Sortie does not accept a hash in their place. The exception is a setup token you chose with [`SORTIE_SETUP_TOKEN`](/reference/environment/#setup-variables). If it is guessable and there is no administrator yet, replace it with a random value, or somebody can use it to become the administrator.

A copy also names your users, says who did what, and holds issue titles, error messages, and text the agents wrote, so protect it like the live file. On Linux and macOS, only the account that runs Sortie can read a new database. An existing file keeps its permissions, and Sortie warns at startup if every local account can read it. On Windows, the folder's permissions decide. Write access to the live file is [control of its accounts](/concepts/security/#who-can-control-sortie).

### If you restore an old copy

Whatever you changed about access after the copy was taken is undone:

- Disabled users can sign in again.
- API tokens in the copy that you revoked since work again until they expire, including those revoked by a password reset or by disabling a user or service account.
- Roles and passwords revert. The old password works and the new one is refused.
- An ended session can work again for whoever still holds its cookie, within the [session limits](/reference/authentication/#sessions) counted from the times in the copy.
- A used invite or reset link works again until it expires.
- Users and tokens created since are gone, so a script with a newer token is refused.

A copy from before the first administrator existed brings back an installation without one. If it was upgraded from a release without sign-in, sign-in is off again and callers without a credential are served.

An [`access` block](/reference/workflow-config/#access) repairs its own part. The next start disables or revokes again what you removed from the block, and creates declared tokens that the copy lacks. Its [`revision`](/reference/workflow-config/#access-revision), which orders versions of the block, must not be lower than the one in the copy. Changes made with `sortie admin` or the API stay undone.

So a restore is a security event: disable those users and revoke those tokens again. The record of operator actions goes back too and cannot show you what to redo. Keep the newer database, or your own note.

Before you put the copy in place, stop Sortie and move the newer database away with its `-wal` and `-shm` files, which do not belong to the copy. The commands in [Go back to the previous version](/guides/turn-on-sign-in/#go-back-to-the-previous-version) delete these files instead.

Old work comes back as well. Retries, parked issues, holds, and escalations return to the time of the copy, and runs recorded since then no longer count against a budget.

## One Sortie per database

One Sortie runs on a database at a time. Each process keeps its running issues in memory, so two on one file would both dispatch the same issue, and each would overwrite the state the other relies on after a restart.

Sortie therefore takes a lock before it opens the database. A second start waits a few seconds, in case the first is stopping, and then gives up with a message that says who holds the database, or that it is probably a `sortie admin` command. A crash leaves no lock to clean up, because the operating system releases it when the process ends. On Linux and macOS, though, [agents can outlive a crash](/guides/resume-sessions-across-restarts/#what-happens-to-in-flight-sessions).

The lock guards against accidents, and it has edges. A copy of the database has its own lock, so two Sorties that select the same issues both run them. The lock can also miss a Sortie on another host or one from an old release. The [state machine reference](/reference/state-machine/#one-sortie-per-database) lists the exact cases.

Reading is another matter. [`sortie stats`](/reference/cli/#stats) and the agent tools open the same file read-only, without the lock, beside a running Sortie.

## Run history and the record of operator actions

**Run history is about what agents did.** Look there to find out why a run failed or where the budget went, through the dashboard, the HTTP API, or `sortie stats`. Read it with its limits: the messages are the agent's own account of its work, token figures can be a lower bound, and a run in progress when Sortie was killed [leaves no record](#run-history).

**The record of operator actions is about what people and programs did to Sortie.** It notes:

- accounts created, disabled, or enabled again, and roles changed
- sign-ins and sign-outs, and sign-in turned on or off
- API tokens issued and revoked
- links issued and used; for the setup link that Sortie makes at a start, only its use
- requests to run a retry or check a reaction at once, and acknowledged attention items

Each entry says when, who, and what it concerned. It is written together with the change and stays after its subject is gone. One entry can cover more than one effect: disabling an account also revokes its tokens, and using the setup link also turns sign-in on.

The record names accounts by internal ID, not by user name, and holds no password or token. It attributes an action taken with [`sortie admin`](/reference/cli/#admin) to the host, not to a person on that machine, a change by an `access` block to the system, and a request served without a credential to the network.

Refused sign-ins, refused requests, what somebody looked at, edits to the workflow file, and what people do in the tracker are not recorded. Sortie does not edit or delete entries, but whoever can write to the database file can. This release has no command, page, or API request that shows it.

## SQLite as the right tool for this job

Sortie is one binary that you copy and run, and a database server beside it would contradict that. SQLite is a library inside the binary. The reasons are in the [SQLite persistence decision record](https://github.com/sortie-ai/sortie/blob/main/docs/decisions/0002-use-sqlite-for-persistence.md).

**Zero ops.** There is no connection string, no database password, and no network port. The data is in one main file, `.sortie.db` beside your workflow file unless you set [`db_path`](/reference/workflow-config/#db_path), with companion files whose names start the same way. SQLite's write-ahead log lets another process, such as `sortie stats`, read while Sortie writes. Each committed change is flushed to disk, so a power loss does not bring back a token you revoked.

**The trade-off is real.** With [one process per database](#one-sortie-per-database), you cannot add a second replica on the same file for capacity or failover.

### Upgrades

**An upgrade goes one way.** At startup, Sortie updates the database schema itself, with no migration tool and no manual steps. An earlier release refuses to start on a database with a newer schema, so going back takes a copy from before the upgrade and [loses what was recorded since](/guides/turn-on-sign-in/#go-back-to-the-previous-version).

An upgrade cannot recover what was never recorded, so some blanks in older records look like answers:

- **Usage.** Early releases did not tell unreported usage from zero, so their runs read as measured and are missing from the count of unmeasured sessions. Until Sortie counted turns without a usage figure, it stored runs as if fully accounted. Until it counted cache writes separately, it stored none.
- **Outcome.** Until Sortie flagged runs whose agent reported itself blocked, such a run could be stored like a plain success, and it still reads as one. Runs from before agent events were kept have no events.
- **Cost.** A measured run without a recorded cost gets one at the first start after the upgrade if a rate covers it, at the rates of that start and not of the day it ran.
- **Stages.** For older work in a stage chain, statistics take the first run in a stage, for each pass of an issue through the chain, as the one that the move into it started. The time Sortie picked up the work is the start of the pass's first recorded run, or is empty.
- **Escalations.** An escalation that was standing during the upgrade that introduced stored escalations is not restored.

### Backups

**A backup is a copy, with one condition.** Recent changes sit in a second file, `.sortie.db-wal`, until SQLite folds them into the main file. A copy of the main file alone, taken while Sortie runs, can miss recent work or even the tables.

So stop Sortie, then copy every file whose name starts with the database name, as [Turn on sign-in](/guides/turn-on-sign-in/#copy-the-database) shows. A clean stop folds the changes in, unless a reader such as `sortie stats` is still open, and after a crash the second file can remain. To back up without stopping, use the backup command of SQLite's own `sqlite3` tool, which produces a consistent copy.

The `.sortie/` directory beside the database needs no backup. Moving to another host is the same copy, made after a stop. The files in the [workspaces](/concepts/isolation/) are not in the database.

## What durable state makes possible

The dashboard's history, the HTTP API, `sortie stats`, and the agent tools answer questions about past work from this database, so a restart does not empty them.

**Agents reading their own history.** With the [`workspace_history` tool](/reference/agent-extensions/#workspace_history), an agent can find out which error the last run of its issue hit, without you writing that into the prompt. [`cost_budget`](/reference/agent-extensions/#cost_budget) reads the same records to report how much of the issue's budget is spent.

**Cost attribution.** Sortie prices a run when it writes the record, per model, at the rates in force then, and stores the cost with the source and version of those rates. For a model that no rate covers, it stores the US dollar amount the agent reported, if any. A later edit of [`token_rates`](/reference/workflow-config/#token_rates) prices the work that follows and leaves the past as it was. [`sortie stats`](/reference/cli/#stats) breaks the spend down by outcome, coding agent, dispatch rule, and other dimensions, and the dashboard shows the same stored figures.

## Further reading

- [Architecture overview](/concepts/architecture/) for the single-binary, no-runtime-dependency design rationale
- [Orchestration](/concepts/orchestration/) for retry strategies, reconciliation, and the turn model
- [Workflow file reference](/reference/workflow-config/) for database path and retry-related config fields
- [Recover work across restarts](/guides/resume-sessions-across-restarts/) for the practical how-to
- [Security model](/concepts/security/) for who is trusted and where sign-in stops
- [Authentication reference](/reference/authentication/) for roles, sessions, links, and tokens
- [HTTP API reference](/reference/http-api/) for querying run history and session data
