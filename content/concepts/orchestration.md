---
title: "Orchestration"
description: "How Sortie's poll-dispatch-reconcile loop runs agent sessions: candidate selection, retry, state reconciliation, persistence, and self-review."
author: Sortie AI
date: 2026-03-29
weight: 40
---
Between "issue appears in your tracker" and "autonomous coding agent finishes work," a lot happens inside Sortie. This document explains the orchestration model: the design choices that determine when agents run, what happens when they fail, and how state stays consistent across restarts. You don't need this to use Sortie, but you need it to reason about Sortie under failure, tune its behavior with confidence, or contribute to its internals.

## The poll-dispatch-reconcile loop

Every `polling.interval_ms` milliseconds, Sortie executes one tick. The tick is a fixed sequence of operations, always in the same order, always on a single goroutine. Understanding this sequence is understanding the heartbeat of the system.

**Reconcile first.** Before looking for new work, Sortie checks that everything already running is still valid. It cross-references its internal state against the tracker: are the running issues still in active states? Has a human moved a ticket to "Done" while the agent was mid-task? If so, Sortie catches it here and stops the agent.

Reconciliation happens first because dispatch decisions depend on accurate slot counts. If Sortie dispatched before reconciling, it might believe three slots are occupied when one of those agents is working on an issue a human already resolved. It would allocate fewer slots than available, or worse, dispatch work on stale assumptions.

**Validate config.** If the workflow config is invalid (missing tracker credentials, a bad state name, an unparseable template), Sortie skips dispatch for this tick but keeps reconciling. The service stays alive. This matters because config errors are transient: an operator will fix them, and when they do, Sortie picks up the fix without a restart. Crashing on config errors would kill all in-flight agent sessions, which is a far worse outcome than skipping one poll cycle.

**Fetch and sort candidates.** Sortie queries the tracker for issues in active states, then filters: already claimed? already running? blocked by a non-terminal issue? What survives is the dispatch-eligible candidate list. Sortie sorts it by the tracker's own priority order, then by creation date, oldest first, then by identifier as a tiebreaker, so that an urgent old issue doesn't starve behind newer, less urgent ones. The priority order is the tracker's rather than a number Sortie compares, because only the tracker knows what its levels mean. A team whose idea of urgency differs can put its own [candidate order](/reference/workflow-config/#candidate-order) in front of all that.

The order applies to waiting issues. An issue that has started keeps its turn: its next session, once due, comes before every waiting issue, so a multi-session issue isn't left half done while newer work takes its slot.

The blocker check follows the same conservative default as the rest of the state machine: an unresolved or unknown state is never assumed safe. Jira and Linear return each issue's blockers together with the candidate list, so the check costs nothing extra.

GitHub and Gitea do not, so Sortie reads each candidate's blockers separately, within a small budget for each poll, and holds a candidate whose list hasn't been read yet rather than guess that it has none. It also keeps later issues from overtaking that one, because a budget shouldn't decide the order. [Blocker resolution](/reference/state-machine/#blocker-resolution) gives the exact rules.

The GitLab adapter issues no blocker request at all and reports an empty list for every issue, so nothing is ever held out of dispatch for a GitLab blocker and no candidate pays that cost. See [candidate eligibility](/reference/state-machine/#candidate-eligibility) for the exact gate.

**Dispatch.** Eligible issues fill available slots. Each dispatch atomically claims the issue (preventing any other tick from dispatching it), optionally transitions it to an in-progress tracker state, publishes a `session.started` event (off by default; subscribe a destination to get the dispatch comment), [creates or reuses a workspace](/concepts/isolation/), renders the prompt, and launches an agent session.

The agent kind and prompt template are resolved per issue: when the workflow defines [dispatch rules](/guides/configure-dispatch-rules/), the orchestrator first honors the issue's stage labels (the stage its latest hop moved it to, then any rule whose stage label it carries), then uses the first rule whose match conditions fit the issue's metadata (see [resolution and fallback](/reference/workflow-config/#resolution-and-fallback)), and otherwise falls back to the configured `agent.kind` and the WORKFLOW.md body template.

The in-progress transition and comment are both off by default. When enabled, failures are logged but do not block dispatch.

Slots are bounded globally by `max_concurrent_agents` and optionally per tracker state by `max_concurrent_agents_by_state`. Per-state limits exist because different workflow stages have different resource profiles: a "Code Review" state that blocks on human feedback may need fewer concurrent agents than an "In Progress" state where agents work autonomously.

That resolution happens once. The chosen agent, template, and rule name are frozen for the life of the claim, recorded so that a continuation retry or a reaction-driven follow-up resumes the same agent session and prompt instead of re-evaluating the rules. Switching agent or template mid-claim would break the agent's conversation thread, so the rule set is consulted only on the initial dispatch and not again until the claim is released.

A reloaded WORKFLOW.md applies its new rules to future claims, never to issues already in flight. The settings of the frozen agent kind are the exception: Sortie reads them again at the start of every attempt, so a changed settings block reaches a claim already held (see [freeze and reload](/reference/workflow-config/#freeze-and-reload)).

One case overrides the freeze, because holding it would make the retry fail. If a reload removes the agent kind a waiting retry recorded, or the template it recorded, the retry cannot run as recorded: it would run an agent kind the workflow no longer reaches or fail on a prompt that no longer exists.

When its timer fires, Sortie routes that issue by the current rules instead and starts a fresh session, since the earlier conversation belongs to a different agent or prompt. A retry whose recorded selection is still valid is left alone.

The key design choice here is simplicity. One goroutine, one tick at a time, no parallel scheduling. All state mutations are serialized through a single authority. This makes the state machine auditable: you can reason about every transition without worrying about concurrent access or distributed coordination.

The trade-off is latency: dispatch speed is bounded by the poll interval, not by event speed. Sortie is a poller, not an event-driven system. This is deliberate. Trackers have unreliable or nonexistent webhook support, and polling works universally across every tracker adapter without requiring special infrastructure.

## Two kinds of state, and why they're separate

The most common source of confusion when reading Sortie's code or logs: tracker states and orchestration states are different things that serve different purposes.

**Tracker states** are what humans see in Jira, Linear, or GitHub Projects: names like "To Do," "In Progress," "Human Review," "Done." They represent workflow stages and are the human's primary control surface for managing issues.

**Orchestration states** are Sortie's internal scheduling states: `Unclaimed`, `Claimed`, `Running`, `RetryQueued`, `Released`. They represent dispatch decisions. A tech lead never sees these. They exist in Sortie's memory and its SQLite database.

Why separate them? The tracker is an external system with its own latency, consistency model, and failure modes. If Sortie relied on tracker state for dispatch decisions, a slow Jira API response during a tick could cause the same issue to be dispatched twice, once before the response and once after, both believing the issue was unclaimed. By maintaining its own `claimed` set, Sortie guarantees single-writer dispatch regardless of tracker speed or availability.

The separation also provides tracker-agnosticism. Jira has named statuses with workflow transitions. GitHub Projects v2 has custom single-select fields. Linear has labeled states. These models are structurally different, but the orchestration state machine works the same way regardless of what's behind the adapter. The orchestration layer never needs to know that Jira requires fetching available transitions before moving a ticket, or that Linear uses GraphQL mutations. Those details live in adapter packages.

The `claimed` set is the invariant that holds everything together. Once an issue is claimed, no other tick will dispatch it, even if the tracker still shows it as an active candidate. Claims are released when the issue reaches a terminal tracker state, the retry budget is exhausted, or the issue disappears from the tracker entirely.

## What happens when agents fail

Agents fail. Networks drop, APIs rate-limit, coding sessions stall, subprocesses hang. The orchestration design treats failure as a normal operating condition, not an exception.

Sortie uses two retry strategies because there are two fundamentally different failure scenarios.

**Continuation retry** handles the case where the agent finished its work normally, but the issue is still in an active tracker state. Maybe the agent made a partial fix and needs another session. Maybe it finished but nobody transitioned the ticket yet.

Continuation retry uses a fixed 1-second delay: it's not really backing off, it's checking again almost immediately. This is not an error recovery mechanism. It's the normal multi-session workflow: agent exits, orchestrator re-checks, and either dispatches again or releases the claim.

**Error retry** handles crashes, timeouts, and failures. The formula is `min(10s × 2^(attempt-1), max_retry_backoff_ms)`: attempt 1 waits 10 seconds, attempt 2 waits 20, attempt 3 waits 40, doubling up to the configured cap (5 minutes by default). Exponential backoff exists because transient failures (API rate limits, network blips, temporary resource exhaustion) often resolve themselves if you wait. Hammering the retry immediately makes the problem worse, especially for rate-limited APIs where aggressive retrying extends the throttling window.

Some errors stop retries immediately. A tracker that rejects the credential is one, because no amount of waiting repairs it.

A missing agent binary or an unusable workspace path needs an operator too, yet Sortie keeps retrying both. The repair happens on the host, where Sortie cannot watch for it, and a launch that fails spends no model tokens. Growing delays keep the noise low, and the work resumes once the host is fixed without anyone touching the issue. The tries still count toward `agent.max_sessions`, which bounds how long that patience lasts.

A token limit of the model also ends the retries, for another reason. A new run starts with an empty conversation, so it might fit, but Sortie cannot tell in advance. And releasing the claim would not stop anything: an issue still in an active state would be picked up at the next poll, with no backoff, and could overflow again each time. So Sortie [parks the issue](/reference/state-machine/#token-limit-parks), holds its pull request fixes, and leaves the choice to a person. A provider usage limit sounds similar and is a different problem. The account's allowance is used up, the conversation is fine, and time fixes it, so Sortie waits for the reset and asks nobody.

Other endings are decisions for a person. After a declined turn, a retry would resume a different conversation from the one that was refused. A request for input would come back on the next run. An outcome Sortie cannot read says nothing about whether the work is done. Each retry would pay for a run with no better odds, so Sortie [parks the issue](/reference/state-machine/#runs-that-wait-for-a-person). A fix run for a pull request that ends this way only uses up one of its tries, because the reaction's limit already bounds it.

**The handoff problem.** Without a feedback channel, continuation retry creates a loop: agent finishes → issue still active → retry → agent finds no work → exits normally → retry again, indefinitely. Sortie solves this with `tracker.handoff_state`: on normal exit, if the issue is still active, the orchestrator transitions it to a non-active state like "Human Review." The issue leaves the active set, and the continuation loop breaks.

A rule that names a next [stage](/concepts/stage-chains/) moves the issue to that stage's label instead and leaves it active, so the handoff that ends the chain's last stage is still what breaks the loop.

If the transition fails (permissions, network error, misconfigured state name), Sortie degrades gracefully to continuation retry, except after a soft stop, where it releases the claim without scheduling one. One case skips the transition entirely: if you closed or cancelled the issue while its last turn was still finishing, Sortie sees the terminal state, suppresses the handoff rather than overwriting your decision, and releases the claim.

The transition can also wait. With the [handoff hold](/reference/reactions/#handoff-hold) on, a run whose pull request has checks still to finish ends without it, and the issue stays active but out of dispatch until the checks are decided. The trade is time for the reviewer's attention: an issue arrives later, and it arrives with an answer about CI. The wait is bounded, so checks that never finish end in a handoff that names the reason. [Wait for CI before review](/guides/wait-for-ci-before-review/) sets it up.

A further case withholds the transition rather than skipping it: when the workspace is one Sortie can inspect and the run leaves it showing no change from how the run began, Sortie treats that as no work done and retries on backoff instead of handing off, rather than trusting the exit alone. See [workflow configuration](/reference/workflow-config/#tracker) for the field that governs this.

On completion or failure, Sortie can also post a brief comment to the issue summarizing the session outcome: duration, turns completed, whether a retry is scheduled. Those comments, and the other messages Sortie sends, are off until you subscribe a destination to the events, so success and failure exits are chosen independently. See [how to route Sortie's events](/guides/route-notifications/).

And `agent.max_sessions` provides a hard ceiling as defense-in-depth: after N completed sessions for the same issue, the orchestrator releases the claim regardless of what the tracker says. A run that ended on a provider usage limit does not count.

The token budget, `agent.max_tokens`, is its sibling, with one structural difference. A session ceiling can only be crossed between sessions, so checking it where the next dispatch is decided is enough.

A token ceiling is crossed inside a session, by the turn that spends past it, so a check that ran only at the dispatch decision would always arrive one session late, and the session that broke the budget would be the one session it could never stop. Sortie evaluates the token sum on the event loop instead, as each usage figure arrives, and cancels the run that carries it over. The money budget, `agent.max_cost_usd`, is checked at the same points and in the same way, against the issue's estimated cost. Whichever ceiling fills first releases the claim.

The design philosophy: every failure path has a bounded resolution. No failure mode leads to infinite resource consumption.

## Reconciliation: trust but verify

Reconciliation is not a convenience feature. It's a correctness requirement.

Two checks run every tick, before any dispatch happens.

**Stall detection.** For each running agent, Sortie computes how long it's been since the last event of any kind: a tool call, a token usage update, a turn completion. If that elapsed time exceeds `stall_timeout_ms`, Sortie kills the agent and queues a retry.

Without stall detection, a hung agent (waiting for user input that will never come, stuck in a deadlocked subprocess, leaked as a zombie process) holds a concurrency slot until the turn timeout catches it, up to an hour later rather than in minutes. One stuck agent per day means zero available slots within a week.

**Tracker state refresh.** Sortie fetches current tracker states for all running issues, then evaluates three possible outcomes:

- Issue is still active: keep the agent running, and take the state and labels the tick read as the run's current ones. Labels a person adds mid-run show up on the dashboard and in the state API within one tick. Stage-hop label removal still works from the labels the run was dispatched with, so a label added during the run is never stripped.
- Issue moved to a terminal state (like "Done" or "Won't Fix"): stop the agent, clean up the workspace.
- Issue moved to a non-active, non-terminal state (like "On Hold"): stop the agent, but keep the workspace intact for potential future work, indefinitely unless a retention window is configured to bound it.

This matters because the tracker is the human's control surface. When a tech lead moves a ticket to "Won't Fix," that decision must stop the agent immediately, on the current tick, not on the next retry cycle. Reconciliation closes the feedback loop between human decisions and agent execution.

What happens when the tracker API call itself fails? Sortie keeps all running agents alive and tries again next tick. This is a deliberate choice: false positives (stopping agents because you couldn't reach the tracker) are worse than running with stale state for one poll interval. A ten-second delay in recognizing a human's state change is acceptable. Killing a running agent session because Jira returned a 503 is not.

Both checks, stall detection and tracker state refresh, operate on the running set: issues with active worker processes. A gap remains. When a worker exits normally and releases its claim, the issue leaves the running set entirely. If a human then moves the ticket to "Done," no running entry exists for reconciliation to flag, and the workspace directory sits on disk with nobody watching it.

A separate sweep closes this gap by periodically scanning the workspace root for directories that don't belong to any in-flight entry, querying the tracker for their current states, and removing those that have reached terminal status. On the same pass, and only over what the terminal check left behind, the sweep applies a second removal ground: an [age limit on the workspace itself](/reference/workflow-config/#workspace), opt-in and off by default, for directories whose issues never reach a terminal state at all.

The sweep is intentionally throttled to every 60 poll ticks, not every tick, because enumerating workspaces and querying the tracker for each generates API load proportional to the number of leftover directories, not to the number of running agents. With a 30-second poll interval, this means cleanup within roughly 30 minutes of a terminal transition; with a 60-second interval, within an hour.

This is eventual consistency applied to a housekeeping operation that has no correctness impact on dispatch or agent execution: a stale workspace wastes disk space, but it never causes a wrong scheduling decision, so bounded API load matters more than instant cleanup.

On startup, before entering the poll loop, Sortie runs the terminal check alone: it removes the workspaces of issues the tracker reports terminal, and nothing else. What that guarantees is narrower than it sounds. If the tracker read fails, every directory stays in place; a workspace whose issue the tracker does not report on, or reports in some other state, survives; and no age-based pass runs at startup.

## Persistence: surviving restarts

Without persistence, a restart means losing everything: retry queues, backoff timers, session metadata, run history. The orchestrator would need to rediscover all state from the tracker on the next poll, which is possible but lossy. Retry attempt counts vanish, so backoff timers reset to zero. `max_sessions` budget checks break because completed session counts were in memory. An operator investigating a failure after restart has no record of what happened.

Sortie's SQLite database stores the state that must survive process boundaries. Retry entries with their `due_at` timestamps persist, so on restart Sortie reconstructs timers from stored times and resumes retries where they left off, not from scratch, but from the correct position in the backoff sequence.

Run history persists, so `max_sessions` budget checks work across restarts because completed sessions are in the database. Session metadata persists for debugging: an operator investigating a failure can see the last agent session's token counts, model name, and timing.

What does *not* survive restart: running agent processes and their conversations. Agent subprocesses are OS processes. They die when the parent dies. On restart, Sortie rediscovers these issues through normal polling and re-dispatches them in a new agent session. The workspace persists on disk, so the new session starts from the files the previous one left. Prior commits, cached dependencies, and partial work are all still there.

This is where Sortie diverges most sharply from stateless orchestrators like Symphony, where all state lives in Erlang process memory. A Symphony restart is a cold start. A Sortie restart is a warm start: retry state is durable, scheduling history is intact, and the only thing lost is the running agents and their conversations, whose issues are dispatched again automatically.

## The turn loop: sessions within sessions

The relationship between orchestrator turns and agent turns is the second most common source of confusion, after the two-state-model question.

An **orchestrator turn** is one call to `RunTurn` on the agent adapter. The orchestrator decides when to stop calling. The `agent.max_turns` config controls this: it's the coarse-grained knob.

An **agent turn** is internal to a single `RunTurn` invocation. For Claude Code, this might be dozens of tool calls, file reads, code edits, and shell commands, all within one orchestrator turn. The agent runtime decides when to stop executing. Agent-specific config (like Claude Code's `--max-turns` flag) controls this.

A worker session runs up to `max_turns` orchestrator turns. After each turn, the worker checks the tracker: is the issue still active? If yes and turns remain, it starts another turn in the same session. When turns are exhausted or the issue leaves active state, the worker exits. The orchestrator then decides: schedule a continuation retry (which resumes the same agent session), schedule an error retry (which starts a new one), or release the claim.

Why two levels? The orchestrator needs a control point for "how many times do I invoke the agent?" while the agent runtime needs a separate control point for "how many tool calls or LLM round-trips per invocation?" Conflating them would force the orchestrator to understand agent-internal behavior (how many tool calls Claude Code makes, how Copilot CLI structures its loops), and that breaks the adapter abstraction. The orchestrator manages sessions. The agent manages what happens inside them.

**First turns vs. continuation turns.** The first turn in a session sends the full rendered prompt: issue description, context, instructions, and (for a session whose agent kind and launch mode can actually reach Sortie's tools) the tool advertisement. Continuation turns within the same session send only a short continuation signal: the agent already has the full context in its conversation thread. This avoids wasting tokens by re-sending the entire task description every turn. The prompt template has access to `run.is_continuation` and `run.turn_number`, so workflow authors can customize what continuation prompts say.

## Self-review: verification before exit

After the turn loop completes and before the worker tears down the session, the orchestrator can enter an optional self-review phase. This phase runs inside the same worker goroutine, reusing the existing agent session. The agent retains its full conversation context from the coding turns. The sequence is coding turns, then review loop, then session teardown, then worker exit. No new process. No new session. The agent that wrote the code is the same agent that reviews it, with everything it learned during coding still in working memory.

Why does the orchestrator drive this loop instead of letting the agent decide to review its own work? Because an agent asked to re-read its own output with nothing but its own judgement to go on is a weak critic of it: self-correction driven by the model alone, with no external signal, is reported to leave reasoning accuracy no better and sometimes worse ([Huang et al., ICLR 2024](https://arxiv.org/abs/2310.01798)).

Code is one of the few domains where high-quality external feedback is cheap to obtain. Compilers produce structured error messages. Test suites produce pass/fail signals with stack traces. Linters produce line-level diagnostics. These are objective, machine-readable signals, not the agent's own opinion of its work.

So the orchestrator generates a workspace diff, executes the configured verification commands (tests, linters, type checkers), and feeds the structured results back to the agent as a review prompt. The agent is not asked to introspect; it is handed evidence. The general form of this pattern is tool-interactive critiquing ([Gou et al., ICLR 2024](https://arxiv.org/abs/2305.11738)).

The review loop is bounded by a configurable iteration cap, three iterations by default. Three is where the published evidence puts most of the payoff: Gou et al. report that the marginal benefit of further correction rounds falls away after roughly two to three, and for code specifically, [Chen et al., ICLR 2024](https://arxiv.org/abs/2304.05128) found that successful debugging runs mostly finished within three turns, with the largest single gain on the first.

Neither study measured a loop like Sortie's, so treat three as a defensible starting point rather than a tuned optimum, and raise it if your verification commands routinely need more rounds to converge.

If all verification commands pass on any iteration, the loop exits early with a "pass" verdict. If the cap is reached with failures still present, the worker exits normally and the orchestrator reports the review outcome: the code goes forward, but the metadata tells downstream consumers (CI, human reviewers, the tracker comment) that verification did not fully pass.

Self-review and CI feedback are complementary, not redundant. Self-review catches issues locally, inside the workspace, before the code leaves the agent's session. It addresses the class of problems the agent itself introduced: test regressions, lint violations, type errors. CI feedback catches a different class (integration failures, environment-specific issues, conflicts with other branches) after push. They operate with independent counters and independent retry budgets, addressing different failure modes at different points in the pipeline. For practical setup, see [configure self-review](/guides/configure-self-review/).

## Why one process per workflow file

Sortie dispatches exactly one workflow per process. Running multiple workflows means running multiple processes. The sections below explain why a process serves one workflow.

The core reason is state keying. Every running issue is tracked by its internal tracker ID: the claimed set, the retry queue, and the SQLite persistence layer all key on this identifier. A Jira issue has an internal ID like `10042`. If two workflows target different tracker projects, or different trackers, their internal issue IDs can collide.

When they do, dispatch for one issue silently suppresses dispatch for another, retry accounting crosses between unrelated tickets, and workspace cleanup can target the wrong directory. Preventing this correctly would require a composite key at every point where issue IDs appear: orchestration state, persistence, workspace names, prompt rendering, snapshot API. Sortie keys on the bare tracker ID at all of these points, so two workflows in one process could not tell colliding IDs apart.

Concurrency limits compound the problem. `max_concurrent_agents: 5` has clear meaning within one process: one slot pool, one scheduler, one resource budget. In a shared process hosting multiple workflows it becomes ambiguous: does each workflow get 5 slots, or is 5 the total?

Per-workflow limits let one workflow starve another. A shared total can't be expressed by each workflow's own configuration file. Neither answer is right without a global configuration surface (a cap separate from any workflow's own settings), which does not exist.

Configuration divergence closes the argument. Each workflow defines its own `active_states`, `terminal_states`, and `poll_interval_ms`. Reconciliation works by evaluating each running issue against these definitions to decide whether to keep the agent alive, stop it, or release the claim. In a shared process, reconciliation must associate every running issue with the workflow that claimed it and apply that workflow's definitions, not any other.

The failure mode when this goes wrong is silent: an issue evaluated against the wrong terminal states either keeps an agent running when it should have been stopped, or stops one that should be running. This class of bug does not surface in testing. It surfaces at 3 AM.

The multiple-process model sidesteps all of this. Process boundaries provide state, configuration, and concurrency isolation for free. Adding a workflow means starting a process, not reconfiguring a shared scheduler. For the practical setup, see [run multiple workflows](/guides/run-multiple-workflows/).

## Further reading

- [State machine reference](/reference/state-machine/) for the full state diagram and transition rules
- [Workflow file reference](/reference/workflow-config/) for all orchestration-related config fields
- [Configure retry behavior](/guides/configure-retry-behavior/) for practical retry tuning
- [Control agent costs](/guides/control-costs/) for budget-related settings
- [Configure self-review](/guides/configure-self-review/) for verification loop setup and tuning
- [Architecture overview](/concepts/architecture/) for why Sortie is a single binary with adapters and SQLite
- [Errors reference](/reference/errors/) for retryable vs. non-retryable error classification
