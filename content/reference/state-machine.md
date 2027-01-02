---
title: "State Machine"
description: "Reference for Sortie's internal orchestration states, run attempt phases, transition triggers, retry backoff, and reconciliation behavior."
author: Sortie AI
date: 2026-03-28
weight: 70
url: /reference/state-machine/
---
Sortie maintains two layers of state for every issue it processes. The **orchestration state** tracks whether the orchestrator has claimed the issue and what it is doing with it. The **run attempt phase** tracks where a single agent invocation stands within its lifecycle. These are independent from tracker states (`To Do`, `In Progress`): they are Sortie's internal bookkeeping.

See also: [WORKFLOW.md configuration](/reference/workflow-config/) for `active_states`, `terminal_states`, `handoff_state`, and `in_progress_state`; [error reference](/reference/errors/) for error kinds that trigger retries; [CLI reference](/reference/cli/) for `--dry-run` mode that simulates dispatch without launching agents; [dashboard reference](/reference/dashboard/) for real-time visibility into orchestration state.

---

## Orchestration states

Every issue known to the orchestrator is in exactly one of five states. The orchestrator is the single authority for these transitions: no other component mutates scheduling state.

| State | Description |
|---|---|
| `Unclaimed` | The issue is not running and has no retry scheduled. Eligible for dispatch if it meets [candidate selection rules](#candidate-eligibility). An unclaimed issue can still be held out of dispatch by a park record, an exhausted effort budget, or a [handoff hold](/reference/reactions/#handoff-hold). These are dispatch gates rather than claim states. |
| `Claimed` | The orchestrator has reserved the issue to prevent duplicate dispatch. A claimed issue is always either `Running` or `RetryQueued`. |
| `Running` | A worker is running for this issue, moving through the [run attempt phases](#run-attempt-phases) below. |
| `RetryQueued` | No worker is running, but a retry timer exists. A retry of the issue's own run keeps the claim. A fix or label command can be queued without one. |
| `Released` | The claim has been removed. The issue is no longer tracked. This happens when the issue reaches a terminal tracker state, leaves the active state set, is missing from the tracker, or exhausts its retry path. |

```mermaid
flowchart TD
    UC([Unclaimed]) --> RN

    subgraph Claimed
        RN[Running] --> RQ[RetryQueued]
        RQ --> RN
    end

    Claimed --> RL([Released])
    RL --> UC

    classDef idle fill:#f0f0f4,stroke:#8b8fa3,color:#3a3d4a
    classDef active fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f,stroke-width:2px
    classDef waiting fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef released fill:#f0f0f4,stroke:#8b8fa3,color:#3a3d4a,stroke-dasharray:5 5

    class UC idle
    class RN active
    class RQ waiting
    class RL released

    style Claimed fill:none,stroke:#3b82f6,stroke-width:2px,rx:8,color:#3b82f6
```

### Transition details

#### Unclaimed → Claimed

A poll tick claims an issue that passes the [candidate eligibility](#candidate-eligibility) tests and starts its worker in the same step. An issue is claimed without a worker while a retry of its run waits in `RetryQueued`, which includes retries restored at startup. A fix or label command queued after the claim was released claims the issue only when its run starts.

#### Running → RetryQueued

| How the run ends | Retry |
|---|---|
| Normal exit on an active issue, `tracker.handoff_state` not set, not a label command | Continuation, 1 second later |
| Normal exit, and the handoff write fails | Continuation, 1 second later |
| Normal exit, and the [evidence policy](#handoff-evidence) withholds the handoff | After the [backoff delay](#backoff-formula) |
| Retryable error | After the backoff delay, or at the reset of a [provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) |
| Stall timeout | After the backoff delay |

After a soft stop, the first two outcomes release the claim instead. A withheld handoff after `needs-human-review` still gets its retry. At the limit of `agent.max_consecutive_absences`, a withheld handoff parks the issue.

[Reaction passes](#reaction-passes) queue retries too: a CI fix, a review response, a rebase, or a label command, due 1 second later. While `tracker.handoff_state` is set, a fix is queued only after the issue's current run has ended. Without it, a fix can be queued during the run.

An issue has at most one queued retry. An outcome in the table that finds one already queued schedules nothing. The queued retry keeps its own due time, and the issue stays claimed.

#### RetryQueued → Running

When the retry timer fires, Sortie tests the retry in this order and starts a worker when all tests pass. A retry that is *put back* stays queued.

| Test | If it fails |
|---|---|
| No run of the issue is still active. | Put back at the same attempt number, after the backoff delay of that number. |
| The issue is not [parked](#how-a-park-ends) or at its `agent.max_consecutive_absences` limit. Not tested for a fix or label command. | Claim released. At the limit, the issue is parked. |
| No [instance spend ceiling](/reference/workflow-config/#instance-spend-ceilings) is reached. | Put back unchanged for one `polling.interval_ms`. |
| The issue is below `agent.max_sessions`, `agent.max_tokens`, and `agent.max_cost_usd`, where set. | Claim released. |
| The tracker, read for this one issue, allows the run. | See [retries by origin](#retries-by-origin). |
| An agent slot is free, and an SSH host when `worker.ssh_hosts` is set. | Put back at the same attempt number for one `polling.interval_ms`. |
| No provider usage limit holds the agent kind or the configured model. | Put back unchanged until the limit resets. |
| The agent kind has an adapter, and the agent settings pass their checks. | Put back at the next attempt number, after its backoff delay. |

**Put back unchanged.** The retry keeps its attempt number, error, and stored row, and takes no backoff step. At a usage limit, the retry of the refused run is due at the reset, and any other retry one `polling.interval_ms` after it. Under [`--once`](/reference/cli/#--once), a spend ceiling or usage limit releases the claim instead.

**Waiting for a slot or host.** The retry's `error` becomes `no available orchestrator slots` or `no available SSH hosts`. A retry that a spend ceiling or usage limit had put back keeps its earlier `error`. Worker exits and poll ticks make waiting retries due at once, earliest due first, for as many slots as are free beyond running sessions and [kept slots](#slots-kept-for-retries).

**Agent kind and template.** The worker runs the kind and template recorded on the retry. If the current configuration no longer reaches that kind or holds that template, the dispatch rules route the issue again. A different kind or template means a new session instead of a resumed one. See [freeze and reload](/reference/workflow-config/#freeze-and-reload).

The [HTTP API reference](/reference/http-api/#retrying-entries) lists the `error` of each reason to put a retry back.

#### Retries by origin

What the tracker read does to a retry depends on what started it. A retry that follows a failed fix run or label command belongs in the last column.

| The read shows | Ordinary retry or continuation | Pull request fix or label command |
|---|---|---|
| Active state, no open blocker | Goes on | Goes on |
| Active state, open blocker or incomplete blocker list | Claim released; the issue waits as a candidate | Paused |
| The handoff state | Claim released | Goes on |
| Another state that is not terminal | Claim released | Paused |
| Terminal state | Claim released | Claim released |
| No issue, or one without an ID, key, or title | Claim released | Claim released |
| No state label, first reading | Put back at the same attempt number, after its backoff delay | Same |
| No state label, second reading in a row | Claim released | Claim released |
| Nothing, because the read failed | Put back at the next attempt number, after its backoff delay | Same |

*Paused* means put back at the next attempt number, after its backoff delay. A retry that is still paused when it fires, 30 minutes or more after the pause began, is dropped. A fix reaction then [watches the pull request again](/reference/reactions/#fix-runs-and-the-watch).

#### Claimed → Released

Sortie removes the claim and schedules no retry when:

- **A run ends and needs no retry.** The tables for a [normal exit](#normal-worker-exit), an [exit with an error](#worker-exit-with-an-error), and a [cancelled run](#cancelled-worker) show which outcomes release the claim and which park the issue.
- **A queued retry cannot go on.** See the tests under [RetryQueued → Running](#retryqueued--running).
- **Reconciliation reads a terminal state.** The claim, the queued retry, and the pending reactions go at once, before the worker has exited.
- **The issue leaves the active states during a run.** [Reconciliation](#tracker-state-refresh) cancels the run, except a fix or label command while the issue is in `tracker.handoff_state`. The claim goes when the worker exits, unless a retry is queued.

#### Released → Unclaimed

A released issue can start again on a later poll tick, once it passes the [candidate eligibility](#candidate-eligibility) tests. Its state need not have changed in between. A park, a [handoff hold](/reference/reactions/#handoff-hold), and a [stage hop](#stage-hop) record outlast the release and a restart, and can keep the issue waiting.

### Slots kept for retries

A retry that is about to fire keeps one agent slot, and a poll starts no waiting issue in it. The kept slot counts against `agent.max_concurrent_agents`, against the limit of the issue's state, and against SSH host capacity. These retries keep a slot:

- the continuation after a run, and a pull request fix or label command, each due 1 second after it is scheduled
- a retry that a freed slot, or a [retry now request](#transition-triggers), made due at once
- a retry already due when Sortie starts

A retry in backoff, one held by a spend ceiling or a usage limit, one paused because its issue is blocked or not active, and one waiting for a free slot keep nothing. The slot counts as free in `available_slots` and in the slots gauge, which count running sessions alone. So **Not dispatched** can report every slot taken while fewer sessions run than the limit.

### Token limit parks

A run that ends with `turn_token_limit` parks its issue when the run is not a label command and the issue is not observed in a terminal state. A first run, a retry, and a CI, review, bot review, or merge conflict fix run all qualify. Otherwise the claim is released.

The park records the reason `turn_token_limit`, adds the parking label (`reactions.review_comments.escalation_label`, or `needs-human`), cancels the queued retry, and releases the claim. A person lifts it by removing the label or by moving the issue to another state, as for any [park](#candidate-eligibility). The first run after that starts a new session. While the park holds, as under any park, [the fix reactions wait](/reference/reactions/#held-fix-reactions).

### Runs that wait for a person

A run that ends `turn_refused`, `turn_input_required`, or `turn_outcome_unknown` is not retried. An ordinary run, meaning a first run, a retry, or a continuation, parks its issue when the issue is not observed in a terminal state.

| Error kind | Park reason |
|---|---|
| `turn_refused` | `agent_refused` |
| `turn_input_required` | `input_required` |
| `turn_outcome_unknown` | `outcome_unknown` |

The park adds the same parking label as a token limit park, releases the claim, and is lifted the same way, by removing the label or moving the issue. The next run starts a new session. A fix run that ends this way parks nothing and has used one of the reaction's tries, and a label command run parks nothing either. The [credential check](/reference/workflow-config/#credential-verification) that ends this way parks nothing, because it sends nothing of the issue. It reports `credential_unverified` and is retried.

---

## Run attempt phases

Each worker attempt progresses through a linear sequence of phases. Terminal phases end the attempt and report the outcome to the orchestrator.

| Phase | Description |
|---|---|
| `DispatchTransition` | Optional. When [`tracker.in_progress_state`](/reference/workflow-config/) is configured and the dispatch drives issue state, the worker transitions the issue to that state before workspace preparation. If the issue is already in the target state, the call is skipped (debug log only). Failure is non-fatal: the worker logs a warning and continues. A dispatch that does not drive issue state, such as a label-command session, skips the phase entirely. |
| `DispatchComment` | Optional. When the dispatch drives issue state, the worker publishes the [`session.started` event](/reference/workflow-config/#event-catalog). If a `tracker_comment` entry in `notifications` lists it, or the deprecated [`tracker.comments.on_dispatch`](/reference/workflow-config/#tracker-comments) is `true`, the worker posts a tracker comment acknowledging that Sortie has claimed the issue. Other entries that list the event receive it without delaying the worker. Fires after the dispatch transition and before workspace preparation. Failure is non-fatal: the worker logs a warning and continues. |
| `PreparingWorkspace` | Workspace directory is created or reused. `after_create` and `before_run` hooks execute. |
| `BuildingPrompt` | The `text/template` prompt body is rendered with issue data, attempt number, and turn context. |
| `LaunchingAgentProcess` | Before the agent adapter starts the working session, the [credential-verification step](/reference/workflow-config/#credential-verification) opens a session of its own, sends one fixed request, and closes it again, on every agent kind and every host, including one from [`worker.ssh_hosts`](/reference/workflow-config/#worker), unless Sortie [proved the same agent setup within the last 15 minutes](/reference/workflow-config/#when-sortie-skips-the-check). A runtime that cannot complete that request ends the attempt here with error kind `credential_unverified`, or with `port_exit` when it exits before responding (the [early exit report](/reference/errors/#early-exit-report)), before the working session ever starts. Once that check passes or is skipped, the agent adapter starts the working session (subprocess or API call). |
| `InitializingSession` | Waiting for the `session_started` event from the agent adapter. |
| `StreamingTurn` | The agent is actively working. Token usage, tool calls, and status events stream in. |
| `SelfReviewing` | Optional. Entered only when [`self_review.enabled`](/reference/workflow-config/#self_review) is true and the coding turn loop finished successfully, not on turn failure. Runs review iterations until the turn budget is exhausted or the agent signals completion. |
| `Finishing` | The turn ended. `after_run` hooks execute. The worker checks whether to loop for another turn. |
| `Succeeded` | Terminal. The worker completed all turns without error. |
| `Failed` | Terminal. An error occurred during any earlier phase. |
| `TimedOut` | Terminal. The turn exceeded `agent.turn_timeout_ms`. |
| `Stalled` | Terminal. No agent event arrived within `agent.stall_timeout_ms`. Detected by reconciliation. |
| `CanceledByReconciliation` | Terminal. The worker was cancelled because the issue's tracker state became terminal or left the active set. |

```mermaid
flowchart TD
    DT[DispatchTransition] --> DC[DispatchComment]
    DC --> PW[PreparingWorkspace]
    PW --> BP[BuildingPrompt]
    BP --> LA[LaunchingAgent]
    LA --> IS[InitializingSession]
    IS --> ST[StreamingTurn]
    ST --> FN[Finishing]
    ST --> SR[SelfReviewing]
    SR --> FN

    FN --> ST
    FN --> OK([Succeeded])

    ST --> TO([TimedOut])
    SR --> TO
    ST --> SL([Stalled])
    ST --> CR([Canceled])

    classDef phase fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef active fill:#bfdbfe,stroke:#2563eb,color:#1e3a5f,stroke-width:2px
    classDef success fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef failure fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class DT,DC,PW,BP,LA,IS,SR,FN phase
    class ST active
    class OK success
    class TO,SL,CR failure
```

Any phase from `PreparingWorkspace` through `StreamingTurn` can also transition to **Failed** on error; `SelfReviewing` can also transition to **TimedOut**, but only when a review or fix turn exceeds `agent.turn_timeout_ms`.

### Multi-turn behavior

A single worker attempt can execute multiple agent turns. After each turn:

1. The worker checks the tracker for the issue's current state.
2. If the state is still active and the turn count has not reached [`agent.max_turns`](/reference/workflow-config/), the worker loops back to `StreamingTurn`.
3. The first turn uses the full rendered prompt. Continuation turns send only continuation guidance to the existing agent thread.

---

## Tracker writes the orchestrator makes

A write belongs in the table below when it decides where the issue goes next: it moves the issue to a single named state drawn from configuration, or, for a stage label, selects the dispatch rule that runs on the issue next. A stage label is a label, not a tracker state, and writing it leaves the issue's state unchanged.

| Write | Trigger | Configured by |
|---|---|---|
| In-progress state | At dispatch, before workspace preparation. | `tracker.in_progress_state` |
| Handoff state | On a normal worker exit, with the issue still in an active state, the dispatch driving issue state, not a blocked soft stop, not already reported terminal, not withheld by the [handoff-evidence verdict](#handoff-evidence), and not replaced by a [stage hop](#stage-hop). Under a [handoff hold](/reference/reactions/#handoff-hold), the write waits until the hold ends. | `tracker.handoff_state`, or `tracker.no_change_state` for a run that declared no change was needed |
| Stage label | In place of the handoff write, when the run's rule carries `next`. Adds the next stage's label and removes the issue's other stage labels. See [stage hop](#stage-hop). | `next` on a dispatch rule, naming a rule that carries `stage` |
| Terminal state | When a Sortie-managed pull request merges while the linked issue is still parked in the handoff state. | `reactions.merge_completion.target_state` |

Any other write the orchestrator makes decides nothing about where the issue goes: the dispatch comment, the completion and failure comments, the auto-merge success comment, and a reaction's escalation label or comment are not transitions.

The governing boundary is not between reading and writing, it is between a write that reports an event the orchestrator observed and a write that expresses a judgment about the work; the orchestrator makes only the first kind.

The stage-label write is of the first kind as well: it follows a successful exit the orchestrator observed, and the stage it selects is the one you named in `next`. A case that turns on judgment, such as choosing between a completion state and an abandonment state for a pull request closed unmerged, is left to you or to the coding agent.

The coding agent has a path of its own, separate from these writes: the [`tracker_api` tool](/reference/agent-extensions/#tracker_api) performs a `transition_issue` the agent asked for, within the configured project scope.

Each write stays off until its field is configured, and the stage-label write until a rule carries `next`. The terminal write needs `reactions.merge_completion.provider` on top of its target state; a deployment that does not configure it sees no terminal write from the orchestrator at all.

The handoff write carries one extra guard, because it is the write most likely to race a person. If you close or cancel an issue while its final turn is still finishing, the handoff write would otherwise overwrite your decision with `handoff_state`.

So the exit path tests the issue against `terminal_states` using the freshest observation it has, preferring one made by reconciliation, then one made by the worker's own per-turn refresh, then the state last recorded for the run. A terminal observation suppresses the write, releases the claim, and cancels any pending retry.

Because that observation can itself go stale while the worker tears down, Sortie performs one more state read immediately before the write and applies the same test. If that read fails, the write proceeds: an unreachable tracker is not evidence that the issue is closed.

The read is skipped entirely when `terminal_states` is empty, since with no terminal state configured no value could classify as one and the call would cost a tracker request without ever suppressing anything.

Only a terminal state suppresses. Any other state, including `handoff_state` itself when the agent already applied it through the `tracker_api` tool, leaves the write and everything downstream of it unchanged. A stage hop is decided only after this read, so a terminal result suppresses the hop as well.

### Handoff evidence

A handoff that is [due after a normal exit](#normal-worker-exit) has one further condition: the run's handoff-evidence verdict, governed by [`tracker.handoff_evidence`](/reference/workflow-config/#tracker) (default `observed`). Sortie inspects the workspace the run used and returns one of three verdicts: work was observed, absence of work was observed, or evidence was not determinable. Work observed never withholds the write. Absence observed always withholds it, unless the policy is `off`. Not determinable withholds it only under `strict`.

A run with a withheld handoff is recorded as failed, with the verdict as the reason, even though the agent process exited normally. The issue is then [retried or parked](#normal-worker-exit). Neither happens when the tracker reports the issue as terminal before the verdict takes effect.

| Policy | Work observed | Absence observed | Not determinable |
|---|---|---|---|
| `observed` (default) | Handoff proceeds | Withheld | Handoff proceeds |
| `strict` | Handoff proceeds | Withheld | Withheld |
| `off` | No verdict is computed; a due handoff proceeds | n/a | n/a |

The default withholds only on a positively observed absence. Where it cannot measure the workspace, the handoff proceeds. That is the case when the workspace is not a Git work tree, or when the inspection fails, for example because a process it started keeps its output open too long.

A deployment whose workspaces are never version-controlled trees sees no behavioral change under the default and configures nothing. `strict` has no partial form: in such a deployment it withholds every transition and stops the pipeline, which is the operator's own choice to make.

One legitimate configuration is misread by the default. A primary dispatch whose entire product is a write to the tracker presents a measurable workspace and no movement in it, so it reads as an absence. A write made through the [`tracker_api` tool](/reference/agent-extensions/#tracker_api) goes straight to the tracker, not to the workspace, so it is invisible to the inspection above and cannot rescue the case. That is the case `off` exists for.

The verdict describes what survived the run, not whether the agent acted: it can withhold a handoff write and it can never cause one, and it cannot see work that was produced and then reverted.

A verdict that withholds the handoff is checked against the tracker once before it takes effect, the same guard the handoff write itself carries. Immediately before recording anything, Sortie reads the issue's state and tests it against `terminal_states`. A terminal result discards the verdict and routes the exit into the terminal disposition instead: the claim is released, any pending retry is cancelled, no failed run is recorded, no failure comment is posted, no retry is scheduled, and the consecutive-absence count does not advance.

Any other state leaves the withheld outcome exactly as it was, and so does a read that fails, because an unreachable tracker is not evidence that the issue is closed. Like the write path's read, this one is skipped entirely when `terminal_states` is empty, since no value could then classify as terminal.

It is what keeps Sortie from reporting a failure and promising a retry on an issue that finished during the run (through the agent's own [`tracker_api` tool](/reference/agent-extensions/#tracker_api), through an `after_run` hook, or through a person moving it).

A withheld handoff that survives that check records the run as failed.

This bears on what a recorded run status of `succeeded` asserts on the handoff path. It means the worker exited without error and the evidence policy did not withhold the transition, or withheld it and the read above then found the issue terminal.

It does not assert that work was positively observed: an undeterminable verdict under `observed`, every normal exit under `off`, and a withheld verdict discarded by that read all record `succeeded`. So does a [no-change declaration](#declaring-that-nothing-needed-changing) that stood, which asserts a claim the agent made and self-review checked where enabled, not a positive workspace observation.

Rows written before the evidence policy took effect keep the older exit-kind-only meaning and are not rewritten, so a success rate computed across the whole history spans three definitions of `succeeded` rather than one.

### Declaring that nothing needed changing

A run can also state the verdict directly instead of leaving it to the workspace inspection above. Writing `no-change-needed` to [`.sortie/status`](/reference/agent-extensions/#sortiestatus-file-protocol) declares that the requested outcome already held and the agent changed nothing. The declaration is admitted to the [self-review phase](/guides/configure-self-review/) on the same terms as `needs-human-review`.

If that phase does not confirm it (anything other than exactly one iteration ending on a `pass` verdict, with no failing verification result), the declaration is retracted and the run falls back to the ordinary evidence-based verdict above, as if it had made no declaration. On a deployment with self-review disabled, no such check runs and the declaration stands unverified.

A declaration that stands always yields work observed, ahead of and bypassing the workspace inspection above entirely: it cannot be withheld and cannot be undeterminable. Under `observed` and `strict`, it resets the consecutive-absence count and releases a park held for consecutive absences.

Under `off`, no verdict is computed and neither the reset nor the park release happens; resolving the transition target is the declaration's only effect there. In every case, including `off`, the target is `tracker.no_change_state` where that field is configured, falling back to `tracker.handoff_state` otherwise; see [the `tracker.no_change_state` field](/reference/workflow-config/#tracker).

On a rule that carries `next`, that target applies only when no [stage hop](#stage-hop) is made. Where no handoff path applies (the dispatch does not drive issue state, or `tracker.handoff_state` is unset), the declaration changes no issue state.

A run that produces nothing and declares nothing keeps the ordinary absence outcome above in full: handoff withheld, failure recorded, consecutive-absence count advanced. An undeterminable run that declares nothing keeps its policy-dependent outcome: proceeds under `observed`, withheld under `strict`. A terminal state observed at exit is not a declaration and is tested first, so a declaration on an already-terminal issue changes nothing.

A continuation turn dispatched by a reaction runs as an ordinary agent session and so performs the same in-progress, handoff, and stage-label writes, while a session dispatched by a label command performs none of them.

### Stage hop

A rule that carries `next` makes a stage hop in place of the handoff write (see [dispatch configuration](/reference/workflow-config/#dispatch) for `stage`, `next`, and `dispatch.max_consecutive_hops`). A hop is due on exactly the exits that would otherwise take the handoff write, after the terminal tests and the evidence verdict above have let the exit through.

A `needs-human-review` soft stop and a `no-change-needed` declaration that stood both qualify. A blocked soft stop, a failed, timed-out, stalled, or cancelled run, a terminal exit, a withheld verdict, a label-command session, and an issue no longer in an active state never hop.

A hop that is made:

1. Adds the stage label of the rule `next` names.
2. Records the hop in the database and increments the issue's consecutive hop count.
3. Cancels the issue's queued retry, including its persisted entry, and its pending reactions, and releases the claim. The run that hopped seeds no new reaction.
4. Removes every other configured stage label the issue carried when the run was dispatched. A stage label added to the issue during the run is not removed.

The hop writes no tracker state. The issue stays in its active state, `tracker.handoff_state` and `tracker.no_change_state` are not written, and `sortie_handoff_transitions_total` is not incremented. The next stage's dispatch performs the in-progress write like any dispatch. From the hop until a run of the issue is dispatched, the [status API](/reference/http-api/#get-apiv1state-system-state) lists the issue under `between_stages`; the stored hop record keeps that listing across a restart.

The run that reaches a hop decision records the target rule and one of these results on its run history row:

| Result | Label add | Handoff write | Event |
|---|---|---|---|
| `advanced` | Succeeded, and every other stage label was removed. | Not made | `stage.advanced` |
| `partial` | Succeeded, but removing at least one other stage label failed; those labels stay on the issue. Logged as `stage hop made, stage labels left on the issue`. | Not made | `stage.advanced` |
| `failed` | Failed. Logged as `stage hop not made` with `reason=add_failed`. | Made | `stage.not_advanced` |
| `ceiling` | Not tried, because one more hop would take the count past `dispatch.max_consecutive_hops`. Logged as `stage hop not made` with `reason=ceiling`. | Made | `stage.not_advanced` |

A hop that is not made leaves the exit on the handoff write, which a [handoff hold](/reference/reactions/#handoff-hold) can delay. A failed write schedules a continuation retry, or releases the claim after a soft stop. When the configuration in force at the exit no longer holds the run's rule or no longer gives it a `next`, or the rule `next` names no longer exists or no longer carries `stage`, no hop is due: the exit takes the handoff write, records no result, and publishes no stage event.

The consecutive hop count is kept per issue and survives a restart. It resets when:

- an exit writes `tracker.handoff_state` or `tracker.no_change_state`, or finds the issue terminal or no longer in an active state;
- [reconciliation](#reconciliation), a retry timer's read, or the [stage-hop hold's](#candidate-eligibility) direct read finds the issue terminal or outside the active states;
- the issue is parked, or its park is released.

Each reset logs `stage hop count reset` with a `trigger` of `handoff`, `terminal`, `not_active`, `parked`, or `unparked`. Moving a stage label while the issue stays active does not reset the count, and neither does a failed handoff write, a withheld verdict, or a reload.

---

## Transition triggers

Sortie handles one event at a time.

| Trigger | What happens |
|---|---|
| **Poll tick** | Running issues are reconciled, then waiting issues start. See [poll tick](#poll-tick). |
| **Worker exit (normal)** | The issue is handed off, retried, parked, or released. See [normal worker exit](#normal-worker-exit). |
| **Worker exit (error)** | The run is retried, or the claim is released. See [worker exit with an error](#worker-exit-with-an-error). |
| **Worker exit (cancelled)** | The claim is released unless a retry is queued. See [cancelled worker](#cancelled-worker). |
| **Agent update event** | The session's figures and the agent kind's reported usage windows are updated. A token figure is also checked against the [budgets of the issue](#token-and-cost-checks-during-a-run). |
| **Retry timer fired** | The retry starts, is put back, or is released. See [RetryQueued → Running](#retryqueued--running) and, for the 30-minute limit of a paused retry, [retries by origin](#retries-by-origin). |
| **Reconciliation: tracker state refresh** | Runs of issues that are terminal or no longer active are cancelled. See [tracker state refresh](#tracker-state-refresh). |
| **Reaction reconcile passes** | A pass can queue a fix or label command, due 1 second later. The issue is claimed when that run starts, if it is not claimed already. |
| **Reaction: managed PR observed as merged** | With [`reactions.merge_completion`](/reference/reactions/#reactionsmerge_completion), the linked issue moves to the configured terminal state, once per merge commit. The workspace and the repository stay untouched. |
| **Retry now, Check reaction now, Acknowledge, Refresh** | See [operator requests](#operator-requests). |
| **Self-review progress** | The run is shown as self-reviewing. Claims and retries do not change. |

### Poll tick

A poll tick runs these steps in order:

1. Reload the workflow file and run the preflight check. The configuration applies even when the check fails. A file that does not load leaves the last good configuration in force.
2. [Reconcile](#reconciliation) running issues, and run the [workspace sweep](#workspace-sweep) when it is due.
3. End the tick here if the preflight check failed. No waiting issue starts, and no park is checked for release. Retries still start when their timers fire.
4. Read the candidates from the tracker and [sort them](#dispatch-order). If the read fails, the tick ends here.
5. Find the issues that are over a budget, and check parked issues for release. Parked issues missing from the candidates are read together in one request.
6. Make retries that wait for a slot due, as far as slots are free.
7. Start issues that pass the [candidate eligibility](#candidate-eligibility) tests.
8. Delete the stored acknowledgements of attention items that no longer exist.

### Normal worker exit

The first row that applies decides. A handoff is *due* when `tracker.handoff_state` is set, the issue is active, and the run was not a label command and did not stop `blocked`.

| Outcome | What Sortie does | A retry already queued |
|---|---|---|
| The agent stopped `blocked` | Releases the claim without a handoff. Parks the issue, unless the run was a label command. | Cancelled |
| The issue is terminal | Releases the claim without a handoff. Starts no pull request reaction. | Cancelled |
| Handoff due, withheld by the [evidence policy](#handoff-evidence) | Retries after the backoff delay, or parks the issue at `agent.max_consecutive_absences`. | Kept; cancelled by the park |
| Handoff due, [stage hop](#stage-hop) made | Releases the claim. The issue stays active for its next stage. | Cancelled |
| Handoff due, [handoff hold](/reference/reactions/#handoff-hold) applies | Releases the claim. The handoff waits for the checks. | Fix or label command kept with the claim; any other cancelled |
| Handoff due, write succeeds | Moves the issue to `tracker.handoff_state`, or to [`tracker.no_change_state`](#declaring-that-nothing-needed-changing), and releases the claim. | Kept with the claim |
| Handoff due, write fails | Queues a continuation. After `needs-human-review` or `no-change-needed`, releases the claim instead. | Kept; cancelled after either stop |
| `needs-human-review` or `no-change-needed`, no handoff due | Releases the claim. | Cancelled |
| Issue active, `tracker.handoff_state` not set, not a label command | Queues a continuation. | Kept |
| Any other normal exit, such as a label command or an issue no longer active | Releases the claim. | Kept with the claim |

Before it writes or withholds a due handoff, Sortie [reads the state once more](#tracker-writes-the-orchestrator-makes). A terminal answer takes the second row. Where a handoff hold can apply, an issue that is missing, already in the handoff state, or no longer active gets no write either, and the claim is released unless a fix or label command is queued. See [a person moves the issue](/reference/reactions/#a-person-moves-the-issue).

Sortie saves the run to the run history and adds its tokens to the totals. It publishes [`session.completed`](/reference/workflow-config/#event-catalog), or `session.stopped` when the agent stopped the run through `.sortie/status`. A run with a withheld handoff is recorded as `failed` and publishes `session.failed`. Where the [`tracker_comment` destination](/reference/workflow-config/#the-tracker_comment-destination) lists the event, it becomes a comment on the issue.

### Worker exit with an error

The [error reference](/reference/errors/) says which errors are retryable.

| Error | What Sortie does |
|---|---|
| Retryable | Retries after the [backoff delay](#backoff-formula). A retry already queued stays in its place. |
| Usage limit with a reset time still ahead | Retries at the reset, or at the end of the backoff delay when that is later. |
| `turn_token_limit` | Releases the claim, and can [park the issue](#token-limit-parks). |
| `turn_refused`, `turn_input_required`, or `turn_outcome_unknown` | Releases the claim, and can [park the issue for a person](#runs-that-wait-for-a-person). |
| Any other error that is not retryable | Releases the claim. |

Sortie saves the run and publishes `session.failed`. Where the `tracker_comment` destination lists the event, it becomes the failure comment. When the retry of a run refused by a usage limit is refused again, no second `session.failed` follows.

### Cancelled worker

Sortie cancels a run for these reasons:

- [Reconciliation](#tracker-state-refresh) finds the issue terminal or no longer active.
- The session [stalls](#stall-detection).
- The issue reaches `agent.max_tokens` or `agent.max_cost_usd` during the run.
- Sortie shuts down.

The run is recorded as `budget_stopped` when the budget check ended it, and as `cancelled` otherwise. The exit makes no handoff, schedules no retry, and publishes no session event. It releases the claim unless a retry is queued, such as the one that stall detection schedules.

### Token and cost checks during a run

Each token figure from the agent is checked against `agent.max_cost_usd`, then `agent.max_tokens`. Sortie cancels the run once the issue's cost or token count reaches its budget. During shutdown, these checks are off. See [per-issue budgets](/reference/workflow-config/#per-issue-budgets).

### Operator requests

| Request | On the dashboard | Effect | Code when the save fails |
|---|---|---|---|
| [`POST /api/v1/retries/{identifier}/run`](/reference/http-api/#post-apiv1retriesidentifierrun-run-a-scheduled-retry-now) | **Retry now** | The queued retry is due at once and takes the **Retry timer fired** path. | `retry_not_saved` |
| [`POST /api/v1/reactions/{identifier}/{kind}/check`](/reference/http-api/#post-apiv1reactionsidentifierkindcheck-check-a-pending-reaction-now) | **Check now** | The reaction is checked on the next poll tick or refresh. | `check_not_saved` |
| [`POST /api/v1/attention/{id}/acknowledge`](/reference/http-api/#post-apiv1attentionidacknowledge-acknowledge-an-attention-item) | **Acknowledge** | The attention item is marked as seen. | `acknowledgement_not_saved` |
| [`POST /api/v1/refresh`](/reference/http-api/#post-apiv1refresh-trigger-poll-cycle) | **Refresh now** | A full poll tick runs out of schedule. A request that arrives while another waits joins it. | Not applicable |

Except for a refresh, Sortie saves a request before it acts on it. A failed save changes nothing and answers `500`. A request that has nothing to change saves nothing: a repeated **Retry now** before the retry fires, a check of a reaction that is already due, or an acknowledgement of an item that is already acknowledged or does not exist.

During shutdown, each of these requests answers `409 Conflict`, and a waiting refresh is discarded.

**After Check now.** A reaction that the early check leaves pending gets its [earlier schedule](/reference/http-api/#post-apiv1reactionsidentifierkindcheck-check-a-pending-reaction-now) back.

**After Retry now.** The retry goes through the tests under [RetryQueued → Running](#retryqueued--running), except that a usage limit does not hold it, for this one firing. Once the retry is put back, the limit can hold it again. It can still fail a test, such as an open blocker, a full slot limit, a used-up issue budget, or a spend ceiling. Some failures release the claim and end the retry. The others put it back at the same attempt number, due:

- at its earlier due time, or at once if that has passed;
- after a full slot limit or full SSH hosts, no later than one `polling.interval_ms`;
- after a spend ceiling, in one `polling.interval_ms`, whatever the earlier due time was.

---

## Candidate eligibility

A waiting issue starts on a poll tick when it passes all the tests here. A queued retry has [tests of its own](#retryqueued--running).

A code such as `blocked_by` is the reason of a [hold](/reference/http-api/#hold-object), which the dashboard shows under [**Not dispatched**](/reference/dashboard/#not-dispatched). An issue between stages shows its hold in the `between_stages` list instead. The lists are members of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state).

The reason shown is not always the first test that failed. When a full slot limit or full SSH hosts stop an issue, a reached spend ceiling is shown instead, or else a usage limit that holds the issue.

### Tests that stop all waiting issues

Sortie applies these in order. It repeats the slot and host tests before each issue, and when one fails, no further issue starts on that tick. The spend ceiling comes later, after the blocker tests of an issue.

| Test | Where a failure shows |
|---|---|
| The [preflight check](#poll-tick) passes. | Log: `dispatch preflight failed`. The dashboard reads **Degraded**. |
| The tracker returns the candidates. | Log: `failed to fetch candidate issues` |
| Running sessions plus [kept slots](#slots-kept-for-retries) are fewer than `agent.max_concurrent_agents`. Kept slots still count as free in `available_slots`. | `agent_slots_full` |
| With `worker.ssh_hosts`, the hosts together have room beyond the kept slots. | `ssh_hosts_full` |
| No [instance spend ceiling](/reference/workflow-config/#while-a-ceiling-is-reached) is reached. | `daily_spend_ceiling`, `weekly_spend_ceiling`, or `monthly_spend_ceiling` |

### Tests of one issue

Sortie applies these in order, to one issue after another in [dispatch order](#dispatch-order).

| Test | Where a failure shows |
|---|---|
| After some [handoff holds](#after-a-handoff-hold), a direct read shows an active state. | Log, when the read fails: `tracker read after a handoff hold failed, not dispatching` |
| Running sessions plus kept slots in the issue's state are fewer than its `agent.max_concurrent_agents_by_state` entry, if it has one. | `agent_slots_full` |
| `id`, `identifier`, `title`, and `state` are not empty. | Not shown |
| `state` is in `tracker.active_states`, in any letter case. | Not shown |
| `state` is not in `tracker.terminal_states`, in any letter case. | Not shown |
| The issue is not running. | `running` list |
| The issue is not claimed. A queued fix or label command does not claim the issue by itself. | `retrying` list |
| The issue is not [parked](#how-a-park-ends). | `parked` list |
| The issue is below `agent.max_sessions`, `agent.max_tokens`, and `agent.max_cost_usd`, where set. | `budget_exhausted` list |
| The issue is not under a [handoff hold](/reference/reactions/#handoff-hold). | `handoff_holds` list |
| The issue's blocker list is [read](#blocker-resolution) and complete. | `blockers_not_read`, `blockers_unresolved`, or `blockers_incomplete` |
| Every entry in `blocked_by` has a state from `tracker.terminal_states`, in any letter case. An entry without a state counts as open. | `blocked_by` |
| The tick has not run out of [blocker reads](#blocker-resolution) for an earlier issue. | `earlier_issue_unread` |
| After a stage hop, [the new label is confirmed](#stage-label-after-a-hop). | `stage_hop_unconfirmed` |
| No [provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) holds the agent kind or configured model that the dispatch rules select. | `usage_limit` |
| The selected agent kind and prompt template are available. | Log: `agent kind unavailable` or `template id unavailable` |
| The agent settings pass their checks. | Log: `agent settings refused` |
| After a person releases a park, [the comments are readable](#how-a-park-ends). | `park_comments_unread` |

To find a failure marked "Not shown", see [the issue is not a candidate](/guides/troubleshoot-common-failures/#the-issue-is-not-a-candidate).

### How a park ends

A [parked](/reference/http-api/#parked-entries) issue waits until one of these happens:

- A person removes the parking label, after Sortie has seen it on the issue (`label_applied` in the `parked` list). If it is removed earlier, Sortie can add it again, and the next removal counts.
- A person moves the issue to another state.
- A run of the issue ends with [observed work](#handoff-evidence).
- A handoff hold of the issue ends and Sortie writes the handoff.

A person's action takes effect on the next poll tick that passes the [preflight check](#poll-tick), reads the tracker, and finds the change. When a listing shows a new state, Sortie reads the issue directly and decides by that answer. If the read fails, the park stays and the log shows `parked issue state confirmation failed, retaining park`.

Before the first run after a person's release, Sortie reads the issue's comments and its own record of the comments it posted. While either read fails, the issue waits with the reason `park_comments_unread`.

### After a handoff hold

A tracker listing can lag behind the end of a [handoff hold](/reference/reactions/#how-a-handoff-hold-ends). Sortie therefore reads the issue directly before it starts it again, when the hold ended in the handoff state, on a terminal or missing issue, or by a person's move out of the active states. A move to another active state needs no such read.

### Stage label after a hop

After a [stage hop](#stage-hop), the issue starts once the candidate list shows the label that the hop added. When the list lacks the label, Sortie reads the issue directly, once per tick:

| The read shows | Result |
|---|---|
| The label, on an active issue | The issue can start. |
| An active issue without the label | The issue can start, routed by the labels just read. Log: `stage hop target label absent, hold released` |
| A terminal state, or one that is not active | The issue does not start, and its hop count is reset. |
| No state | The issue waits for the next tick. Log: `stage hop target read showed no state, holding issue` |
| Nothing, because the read failed | The issue waits for the next tick. |

Once confirmed, the label is not checked again for that hop, also after a restart.

### Dispatch order

Waiting issues are considered in this order:

1. the first [`dispatch.candidate_order`](/reference/workflow-config/#candidate-order) entry the issue meets, when the workflow sets the list
2. the tracker's [priority order](/reference/workflow-config/#priority-conditions), issues without a priority last
3. `created_at`, oldest first, an empty value last
4. `identifier`, lexicographically

The order stops no running session and does not place retries, which [keep a slot](#slots-kept-for-retries) or wait for one ahead of every waiting issue.

### Blocker resolution

Jira and Linear return each issue's blockers together with the candidate list, so nothing extra is read. GitHub and Gitea do not: a candidate from either tracker is held until a separate per-issue read resolves its blocker list, and a poll tick makes at most 4 such reads, in [dispatch order](#dispatch-order). GitHub's candidate payload can prove an issue has zero dependencies without spending a read; Gitea's cannot, so every Gitea candidate needing resolution costs one.

Reads proceed in rounds, so that a long list is read through without a lower issue overtaking a higher one. A round can span several ticks. It ends with a tick that evaluated at least one issue and left none unread for lack of reads.

- An issue whose read finds it not ready (an open blocker, an incomplete list, or a failed read) is not read again until the round ends. Until then it is held with `blockers_not_read`, and it does not stop the issues behind it.
- A ready issue that a later check of its own holds, such as a usage limit on its agent or an unconfirmed stage hop, is not read again until the round ends either, so it doesn't use up every read. A spend ceiling hold does not do this.
- When the tick has no read left for an issue, that issue is held with `blockers_not_read`, and every later issue that is otherwise ready, one that needs no read included, is held with `earlier_issue_unread`.
- After a failure that the next read would repeat, such as a `401`, `403`, or `429`, the tick reads no more. The issues that need a read are held with `blockers_unresolved`, and later issues that need none can start.

GitLab declares that it has no blocking relation to read at all, so its issues carry an authoritative empty list from the candidate fetch and are never held for this reason. See the [GitHub](/reference/adapter-github/#blocker-extraction) and [Gitea](/reference/adapter-gitea/#blocker-extraction) adapter references for the read cost and how a failed read is handled.

A held candidate is not silent: it increments the `sortie_candidate_holds_total` counter with a `reason` label, and a candidate held by a blocker also logs one record. The reason is one of:

| Reason | Meaning |
|---|---|
| `blocked_by` | At least one blocker has a non-terminal or unknown state. |
| `blockers_unresolved` | The blocker read for this candidate was attempted and failed, or this poll already gave up on further reads after an earlier failure. Retried on a later poll. |
| `blockers_not_read` | The tick had no read left for this candidate, or the current round already passes it over. Retried on a later poll. |
| `blockers_incomplete` | The candidate's producer marked the list unresolved and nothing was available to complete it. |
| `earlier_issue_unread` | An issue ahead of this one in the dispatch order has not had its blockers read. Retried on a later poll. This candidate logs no per-issue record. |
| `daily_spend_ceiling` | The instance's spend in the UTC day has reached `agent.max_daily_cost_usd`. Logged once when the hold begins, not per candidate. |
| `weekly_spend_ceiling` | The instance's spend in the UTC week, which starts on Monday at 00:00 UTC, has reached `agent.max_weekly_cost_usd`. Logged once when the hold begins, not per candidate. |
| `monthly_spend_ceiling` | The instance's spend in the UTC month has reached `agent.max_monthly_cost_usd`. Logged once when the hold begins, not per candidate. |

`sortie --dry-run` reports the blocker reasons (`blocked_by`, `blockers_unresolved`, `blockers_not_read`, `blockers_incomplete`, and `earlier_issue_unread`) per candidate as `skip_reason` (see the [CLI reference](/reference/cli/#--dry-run)) and does not evaluate the spend ceiling, and the [Prometheus metrics reference](/reference/prometheus-metrics/#counters) documents the counter in full.

The dashboard's **Not dispatched** block and the `held` list of [`GET /api/v1/state`](/reference/http-api/#hold-object) show each held candidate with its reason and what releases it. They also cover holds the counter does not count: a full agent slot limit, no free SSH host, a provider usage limit, and unread comments after a park release. An issue between stages shows its hold, such as an unconfirmed stage hop, in the `between_stages` list instead.

---

## Backoff formula

Sortie uses two retry delay strategies depending on the exit type.

**Continuation retry** (normal worker exit on an active issue, when `tracker.handoff_state` is not set or the handoff write fails):

$$delay = 1000 \text{ ms}$$

**Error retry** (worker failure, stall timeout, handoff withheld by the [evidence policy](#handoff-evidence)):

$$delay = \min(10000 \times 2^{(attempt - 1)},\ \text{max\_retry\_backoff\_ms})$$

Default `max_retry_backoff_ms`: 300 000 (5 minutes). Configurable via [`agent.max_retry_backoff_ms`](/reference/workflow-config/).

| Attempt | Delay |
|---|---|
| 1 | 10 s |
| 2 | 20 s |
| 3 | 40 s |
| 4 | 80 s |
| 5 | 160 s |
| 6+ | 300 s (cap) |

A run that a provider usage limit refused with a reset time still ahead waits for that reset when it is later than the delay above, past the cap and for at most 7 days.

When a retry fires but no concurrency slot is available, the entry keeps its attempt number and is rechecked one `polling.interval_ms` later; it takes no backoff step. Its error becomes `no available orchestrator slots`, unless a spend ceiling or usage limit had [put it back](#retryqueued--running) before. A failed tracker read for the issue reschedules at the next attempt number, one backoff step longer.

---

## Reconciliation

Each poll tick reconciles before it starts new work, also when the [preflight check](#poll-tick) fails. The parts run in the order below.

### Overdue retries

A queued retry that is more than 60 seconds past its `due_at` is made due at once.

### Stall detection

Sortie cancels a run whose agent has sent no event for longer than [`agent.stall_timeout_ms`](/reference/workflow-config/#agentstall_timeout_ms), and schedules a retry after the [backoff delay](#backoff-formula). A retry that is already queued stays instead.

The time counts from the latest event, or from `started_at` before the first one. An event that Sortie has received but not yet processed counts too, so a long workspace hook that delays the tick does not make a busy session look stalled. Zero or a negative value turns the check off.

### Tracker state refresh

Sortie reads the states and labels of running issues, and of issues with a pending reaction, a [handoff hold](/reference/reactions/#handoff-hold), or a [stage hop](#stage-hop) record. For a running issue, the state decides:

| Tracker reports | Action |
|---|---|
| A state in `tracker.terminal_states`, which a closed issue can be in | Cancel the worker. Remove the workspace after the worker exits. |
| Active state | The worker continues. The state and labels become the run's current ones. |
| `tracker.handoff_state`, during a pull request fix or label command | The worker continues. |
| Any other state, neither active nor terminal | Cancel the worker and keep the workspace. The [sweep](#workspace-sweep) can remove it later. |
| No state, first reading | The worker continues. Log: `deferred stop for issue without a state label` |
| No state, second reading in a row | Cancel the worker and keep the workspace. |
| Nothing, because the read failed | All workers continue until the next tick. |

On GitHub, Gitea, and GitLab, an open issue without a state label reads as having no state. A person who swaps labels can cause that for a moment, which is why one reading is not enough.

The refresh also acts on issues that have no worker:

- **Terminal issue.** Its claim, queued retry, pending reactions, and stored escalations are dropped.
- **Standing escalation.** It ends when a person [takes the issue back](/reference/reactions/#returning-an-escalated-issue-to-work), which a direct read has to confirm. Sortie makes the same check right before it starts such an issue.
- **Handoff hold.** When the listing does not show the state the issue was held in, Sortie reads the issue directly. A terminal or missing issue ends the hold without a write. For other moves, see [a person moves the issue](/reference/reactions/#a-person-moves-the-issue).
- **Stage hop record.** A terminal or inactive state resets the hop count, as does a second reading in a row without a state.

### Reaction passes

Each reaction kind gets one pass, in this order: CI failure, review comments, bot review, merge conflicts, auto-merge, review label command, fix label command, merge completion. Under [`--once`](/reference/cli/#--once), no pass runs. See the [reactions reference](/reference/reactions/) for what each pass does.

### Workspace sweep

Once every 60 poll ticks, Sortie removes workspaces that are no longer needed. It skips [protected workspaces](/reference/workflow-config/#protected-workspaces), such as that of a running issue.

1. It asks the tracker for the state of each workspace's issue, and removes the workspaces of terminal issues.
2. It removes what is older than [`workspace.retention_days`](/reference/workflow-config/#age-based-retention), if that is set. This step needs no tracker and runs even when the read in step 1 failed.

---

## One Sortie per database

One running Sortie uses a database at a time, a [`sortie --once`](/reference/cli/#--once) run included. Before it opens the database, Sortie takes an exclusive lock on a lock file, and it holds the lock until it has closed the database at exit. No setting turns the lock off. The reason is [what two processes on one database would do to each other](/concepts/persistence/#one-sortie-per-database).

The lock file is `.sortie/<database file name>.lock` in the directory that holds the database, so `.sortie/.sortie.db.lock` for the default name. Symbolic links to the database are resolved first, so a link and its target share one lock. While Sortie runs, the file names its project, workflow file, process ID, and host.

| Situation | What happens |
|---|---|
| Another process holds the lock | Sortie keeps trying for 5 seconds. If the lock becomes free, the start continues. If not, Sortie exits with status `1` without opening the database or dispatching anything. The message names the holder, or says that it is probably a `sortie admin` command. A stop signal during the wait also ends the start with status `1`, without that message. The [error reference](/reference/errors/#startup-and-configuration-errors) lists the messages. |
| Sortie crashes or is killed | The operating system releases the lock when the process ends, and the next start takes it. The lock file stays and can still name the ended process. That blocks nothing and needs no cleanup. |
| The lock file cannot be created or locked | Sortie exits with status `1`. |
| Somebody deletes the lock file while Sortie runs | A second Sortie creates and locks a new file, and both run on one database. |

These commands do not take the lock and work beside a running Sortie: `sortie validate`, `sortie stats`, `sortie mcp-server`, and `sortie --dry-run`. On Linux and macOS, [`sortie admin`](/reference/cli/#admin) reaches a running Sortie through a socket. When no Sortie runs, and on Windows, it takes the lock itself, so a Sortie that starts at that moment waits for it.

The lock does not detect:

- **An older release that is still running.** Version 1.33.0 and earlier take no lock, so Sortie starts beside them. In the other order, version 1.33.0 refuses a database that a later release has upgraded.
- **A hard link to the database file.** It has a lock file of its own, although the data is the same.
- **A copy of the database file.** It is a separate database with a separate lock. Two Sorties that select the same issues then both run them.
- **A Sortie on another host, when the file system does not share file locks between hosts.** This depends on the network file system and how it is mounted. Windows and WSL on one database do not see each other's lock.

[Give each Sortie its own database](/guides/turn-on-sign-in/#give-each-sortie-its-own-database) covers running several projects, and [`db_path`](/reference/workflow-config/#db_path) names the file.

---

## Recovery at startup

When Sortie starts (or restarts after a crash), it reconstructs orchestration state from SQLite and the tracker.

1. Take [the lock on the database](#one-sortie-per-database), then open the SQLite database and apply schema migrations. A failure here ends the start.
2. Load persisted retry entries. Reconstruct retry timers from stored `due_at` timestamps. Each rehydrated entry marks its issue claimed, so the first poll tick cannot dispatch it a second time. A read failure here ends the start.
3. Load the cumulative token and runtime totals, the provider usage limits that hold agent kinds or models, the park records that hold issues out of dispatch, the [handoff holds](/reference/reactions/#handoff-hold), the [stage hop](#stage-hop) records, which restore each issue's hop count and whether its stage-hop hold has been released, the record of the budget holds already announced, and the acknowledgements of attention items. A read failure for any of these is logged, and startup continues without them.
4. Enumerate workspace directories on disk and map directory names to issue identifiers.
5. Query the tracker for the states of those identifiers and remove the workspace directories of issues reported terminal. Only keys whose state is both known and terminal are removed, so a workspace whose issue is missing from the response or sits in a non-active, non-terminal state survives the pass. No age-based removal runs at startup.
6. Rebuild the pending reaction set from recent run history, so a watch that was in flight when the process stopped is not lost. It covers issues in the handoff state and issues under a handoff hold. Runs whose recorded activity is older than the recovery lookback are skipped. A fix run that was in flight at the stop [counts as ended](/reference/reactions/#another-fix-for-the-same-problem), so a problem that is still there starts another fix. A failure here is logged as a warning and startup continues.
7. Restore the stored escalations onto the rebuilt entries, and rebuild an entry from its stored escalation for an issue that step 6 did not reach. A stored escalation whose reaction kind is not configured, or whose issue has no successful run, ends. A failure here is logged as an error and startup continues.
8. Begin the normal poll loop. The first tick fires immediately, and it is that tick, not a separate recovery step, that reads the tracker's active issues and reconciles them with the restored state.

If the workspace listing or the terminal-state query fails at startup, Sortie logs a warning, cleans nothing on that pass, and continues. For an issue with no running worker, terminal cleanup then waits for the [periodic sweep](#reconciliation), which is also where the opt-in age bound in [`workspace.retention_days`](/reference/workflow-config/#workspace) applies.
