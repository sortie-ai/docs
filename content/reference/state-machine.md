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
| `RetryQueued` | No worker is running, but a retry timer exists. The issue remains claimed until the timer fires and either re-dispatches or releases. |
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

**Unclaimed → Claimed.** Occurs during the dispatch phase of a poll tick. The issue must pass all [candidate eligibility](#candidate-eligibility) checks and a global or per-state concurrency slot must be available. Dispatch claims and launches in one step, so this path never leaves an issue claimed without a worker; `RetryQueued` and the retry entries rehydrated at startup are the two ways an issue is claimed with no worker running.

**Running → RetryQueued.** Five worker exit outcomes lead here (the first two do not apply when a soft-stop signal is active; see [Claimed → Released](#transition-details) below):

- *Normal exit, issue still active, no soft-stop:* continuation retry after 1 000 ms fixed delay.
- *Normal exit, handoff fails, no soft-stop:* continuation retry after 1 000 ms.
- *Normal exit, handoff withheld by the [evidence policy](#handoff-evidence), no soft-stop, and the issue not found terminal by the read that outcome performs:* exponential backoff retry (see [backoff formula](#backoff-formula)), the only one of these five outcomes that takes exponential backoff from a normal exit rather than the fixed continuation delay.
- *Error exit, retryable:* exponential backoff retry (see [backoff formula](#backoff-formula)). When a [provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) refused the run and reported a reset time still ahead, the retry waits for that reset instead, at most 7 days, or for the end of the backoff delay when that is later.
- *Stall timeout:* worker is killed; exponential backoff retry is scheduled.

A worker exit is not the only way an entry gets queued: a [reaction reconcile pass](#transition-triggers) writes one directly for an issue whose session has already ended, which is how a CI fix, a review response, or a rebase reaches the dispatch path.

An issue holds at most one queued retry. When any of these outcomes finds one already queued (a reaction continuation scheduled while the session was still running, for example), the queued entry is left in place and the claim is kept, rather than the queued work being replaced. The queued entry runs on its own timer, and the outcome that deferred to it takes no further action.

**RetryQueued → Running.** The retry timer fires. The orchestrator reads that one issue from the tracker by ID (not the candidate list), confirms it is still eligible, acquires a slot, and launches a new worker.

If no slot is available, the entry is rescheduled one `polling.interval_ms` ahead at the same attempt number, and its `error` becomes `no available orchestrator slots`. A full slot is not a failed attempt, so the recheck adds no backoff step and the run the retry finally starts keeps the attempt number the entry had. When a [retry now request](#transition-triggers) brought the fire forward, the recheck is due at the earlier of one poll interval and the due time the request replaced. The same holds when every SSH host is at its session limit, with `error` set to `no available SSH hosts`.

At each worker exit, and on each poll tick before any waiting issue is considered, Sortie makes due at once the entries that are rechecking for a slot or an SSH host, earliest due first. It wakes no more of them than the slots left after the running sessions and the [kept slots](#slots-kept-for-retries), both under the global limit and under `agent.max_concurrent_agents_by_state`. A woken entry that still finds no slot or host is rechecked one poll interval later, again at the same attempt number.

The worker runs the agent kind and template recorded on the entry, unless the configuration in force no longer reaches that kind or no longer holds that template; then the current dispatch rules route the issue again and the worker starts a new session instead of resuming the earlier one. An entry whose agent kind has no adapter is rescheduled with backoff and keeps its claim.

While an [instance spend ceiling](/reference/workflow-config/#agent) holds, the fire dispatches nothing and the entry is re-armed one `polling.interval_ms` ahead, unchanged: it keeps its attempt number, its error, and its stored row, and the wait adds no backoff step.

While a [provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) holds the run's agent kind or configured model, the fire dispatches nothing either. The entry keeps its attempt number and its error. The retry of the refused run is due again at the reset, and any other entry one `polling.interval_ms` after it. A fire that a [retry now request](#transition-triggers) brought forward is not held by the usage limit. Under [`--once`](/reference/cli/#--once), a held retry releases its claim instead of waiting.

**Claimed → Released.** The claim is removed and no retry is scheduled:

- Reconciliation detects the tracker state is terminal or no longer in `active_states`. On a label-modelled tracker, an issue that reads no state label counts only at the second consecutive reading.
- The retry timer fires and the per-issue tracker read reports the issue missing, terminal, or no longer in an active state. A reaction-kind entry is rescheduled instead of released.
- The `max_sessions` budget is reached.
- The `max_tokens` token budget is reached, either at a dispatch decision, or by the in-flight check when its cancellation is what ends the running session.
- The `max_cost_usd` money budget is reached, at the same two points as the token budget.
- The worker error is classified as non-retryable. A `turn_token_limit` error also [parks the issue](#token-limit-parks), and a refusal, a request for input, or an unreadable outcome can [park it for a person](#runs-that-wait-for-a-person).
- A [handoff hold](/reference/reactions/#handoff-hold) begins. The handoff is not written yet, and the issue is held out of dispatch. A queued fix or label command keeps the claim.
- A `handoff_state` transition succeeds (the tracker now owns the issue). A run that declared no change was needed targets `tracker.no_change_state` instead where that field is configured; see [handoff evidence](#handoff-evidence).
- Soft-stop `blocked`: worker exits normally, claim released. No handoff transition, no continuation retry. Where the dispatch drives issue state, the issue is also parked with the escalation label and held out of dispatch until a release gesture. Its [pull request fix reactions wait](/reference/reactions/#held-fix-reactions) too. See [the parked-issue release rules](/concepts/agent-communication/).
- Soft-stop `needs-human-review`, handoff succeeds: worker exits normally, handoff transition performed, claim released.
- Soft-stop `needs-human-review`, handoff fails: worker exits normally, handoff fails, claim released without retry.
- The consecutive handoff-absence ceiling is reached: the claim is released and the issue is held out of dispatch until a release gesture. See [park issues stuck in a loop of empty runs](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs) for the ceiling and the three release gestures.
- A [stage hop](#stage-hop) is made: the claim is released with no handoff transition, and the issue stays in its active state for the next stage.

Two of these release only when the issue has no retry already queued: a successful `handoff_state` transition, and a normal exit on an issue that has since left the active states. A queued retry keeps the claim in both cases, so work queued while the session was running is not stranded. A stage hop does the opposite: it cancels the queued retry and the issue's pending reactions along with the claim.

**Released → Unclaimed.** A released issue can be re-dispatched on a future poll tick if its tracker state returns to an active state. The orchestrator does not remember previous releases: each poll tick evaluates eligibility from scratch. The one exception is a stage hop record, which holds the issue until a read shows the label the hop added (see [candidate eligibility](#candidate-eligibility)).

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

The handoff write is subject to one further condition beyond those in the table above: the run's handoff-evidence verdict, governed by [`tracker.handoff_evidence`](/reference/workflow-config/#tracker) (default `observed`). Sortie inspects the workspace the run used and returns one of three verdicts: work was observed, absence of work was observed, or evidence was not determinable. Work observed never withholds the write. Absence observed always withholds it, unless the policy is `off`. Not determinable withholds it only under `strict`.

| Policy | Work observed | Absence observed | Not determinable |
|---|---|---|---|
| `observed` (default) | Handoff proceeds | Withheld | Handoff proceeds |
| `strict` | Handoff proceeds | Withheld | Withheld |
| `off` | No verdict is computed; the conditions in the table above stand | n/a | n/a |

The default withholds only on a positively observed absence and abstains everywhere it cannot measure the workspace: a workspace that is not a Git work tree, and a workspace inspection that itself fails, which includes one still waiting on output a descendant process kept open past a bounded wait.

A deployment whose workspaces are never version-controlled trees sees no behavioral change under the default and configures nothing. `strict` has no partial form: in such a deployment it withholds every transition and stops the pipeline, which is the operator's own choice to make.

One legitimate configuration is misread by the default. A primary dispatch whose entire product is a write to the tracker presents a measurable workspace and no movement in it, so it reads as an absence. A write made through the [`tracker_api` tool](/reference/agent-extensions/#tracker_api) goes straight to the tracker, not to the workspace, so it is invisible to the inspection above and cannot rescue the case. That is the case `off` exists for.

The verdict describes what survived the run, not whether the agent acted: it can withhold a handoff write and it can never cause one, and it cannot see work that was produced and then reverted.

A verdict that withholds the handoff is checked against the tracker once before it takes effect, the same guard the handoff write itself carries. Immediately before recording anything, Sortie reads the issue's state and tests it against `terminal_states`. A terminal result discards the verdict and routes the exit into the terminal disposition instead: the claim is released, any pending retry is cancelled, no failed run is recorded, no failure comment is posted, no retry is scheduled, and the consecutive-absence count does not advance.

Any other state leaves the withheld outcome exactly as it was, and so does a read that fails, because an unreachable tracker is not evidence that the issue is closed. Like the write path's read, this one is skipped entirely when `terminal_states` is empty, since no value could then classify as terminal.

It is what keeps Sortie from reporting a failure and promising a retry on an issue that finished during the run (through the agent's own [`tracker_api` tool](/reference/agent-extensions/#tracker_api), through an `after_run` hook, or through a person moving it).

A withheld handoff that survives that check records the run as failed, naming the verdict as the reason, even though the agent process exited normally.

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

These events drive state transitions. Each is processed in order, one at a time.

| Trigger | What happens |
|---|---|
| **Poll tick** | In this order: run preflight validation, which forces a defensive workflow reload, and apply the resulting config to runtime state whether or not it passed; [reconcile](#reconciliation) running issues; run the periodic workspace sweep when it is due. Dispatch is the only step gated on preflight success: a failed preflight returns here. Then fetch candidates, [sort them](#dispatch-order), rebuild the budget-exhausted and parked sets from the candidate list, wake the retries that wait for a free slot, and dispatch eligible issues until the slots not [kept for a retry](#slots-kept-for-retries) are exhausted, then delete the stored acknowledgement of every attention item that no longer exists. Dispatched workers perform the optional in-progress transition (via `tracker.in_progress_state`) and optional dispatch comment (when `session.started` reaches the `tracker_comment` destination) as their first steps. |
| **Worker exit (normal)** | Remove the issue's running-session entry. Persist run history to SQLite (a withheld handoff is recorded as `failed`, naming the verdict, unless its own verification read routed the exit into path 4 below). Update token totals. Outcome paths: (1) no soft-stop, issue active, dispatch drives issue state: schedule continuation retry or perform handoff transition (retry on handoff failure); (2) soft-stop `blocked`: release claim, no handoff, no retry, and park the issue with the escalation label where the dispatch drives issue state; (3) soft-stop `needs-human-review`, or a `no-change-needed` declaration that stood through self-review: perform handoff transition (if configured, issue active, and the dispatch drives issue state) to `tracker.handoff_state`, or to `tracker.no_change_state` for the declared case where that field is set, release claim (no retry on handoff failure); (4) issue already reported terminal: no handoff, release claim, no retry, no reactions enqueued; (5) handoff eligible but withheld by the [evidence policy](#handoff-evidence), with the read that outcome performs finding no terminal state: no handoff transition, exponential backoff retry, or the issue is parked once the consecutive-absence ceiling is reached; (6) none of the above, meaning the issue is no longer in an active state: cancel any pending retry and release the claim; (7) [stage hop](#stage-hop), when the run's rule carries `next` and the exit reaches the handoff transition of path 1 or path 3: add the next stage's label, remove the issue's other stage labels, cancel any queued retry and pending reactions, release the claim, no handoff transition, the issue stays active; when the label add fails, the hop count is at `dispatch.max_consecutive_hops`, or the configuration in force no longer links the rule to a stage through `next`, the exit takes the handoff transition of path 1 or path 3 instead. Path 4 is tested ahead of paths 1, 3, 5, and 7 and overrides them, and a withheld verdict whose own verification read reports a terminal state is routed into path 4 as well; path 5 is tested ahead of paths 1, 3, and 7 and overrides them, except a `no-change-needed` declaration that stood, whose verdict is always work observed and so is never diverted into path 5; path 7 is tested after the read immediately before the handoff transition finds no terminal state (a terminal result there ends in path 4) and ahead of the handoff transition of paths 1 and 3, which it replaces when the label add succeeds; path 2 is tested first of all; path 6 is the fallthrough and is tested last. Where a [handoff hold](/reference/reactions/#handoff-hold) applies, paths 1 and 3 hold the handoff instead of writing it, and release the claim. Publish the `session.completed` event, or `session.stopped` for a soft stop, to every destination that lists it, among them the `tracker_comment` destination, which posts the completion comment (asynchronous; does not block). A withheld handoff publishes `session.failed` instead. A made hop also publishes `stage.advanced`, and a due hop that is not made publishes `stage.not_advanced`. |
| **Worker exit (error)** | Remove the issue's running-session entry. Persist run history. Classify error. If retryable, schedule exponential backoff retry, or defer to the queued entry when one already holds the retry slot. If not retryable, release claim, and on `turn_token_limit` also [park the issue](#token-limit-parks). A refusal, a request for input, or an unreadable outcome of an ordinary run [parks it too](#runs-that-wait-for-a-person). Publish the `session.failed` event to every destination that lists it, among them the `tracker_comment` destination, which posts the failure comment (asynchronous; does not block). |
| **Worker exit (cancelled)** | The worker was cancelled by reconciliation, by stall detection, by the `agent.max_tokens` or `agent.max_cost_usd` in-flight check, or by shutdown. Remove the issue's running-session entry. Persist run history, under status `budget_stopped` when the token or money ceiling's own cancellation ends the run and `cancelled` otherwise. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue). Release the claim only when no retry is already queued: a retry pre-scheduled by stall detection keeps the claim so nothing else can dispatch the issue. No handoff transition, no new retry. |
| **Agent update event** | Update the issue's running-session entry: token counters, session ID, thread ID, agent PID, last activity timestamp. It also updates the agent kind's usage windows when the event carries them. This still applies to a run whose worker has already exited, as long as that exit has not yet been handled, so the event never lands on a later run of the same issue. An event carrying token usage evaluates the issue against `agent.max_cost_usd`, then `agent.max_tokens`, and cancels the worker once the cost or the sum reaches its ceiling, unless the event is still waiting when that issue's worker exit is taken up: then the usage reaches the next dispatch decision through the run's recorded total instead. During shutdown drain, no event is evaluated against the ceiling at all. |
| **Retry timer fired** | Read that one issue from the tracker by ID. If it is still eligible and slots are available, dispatch, re-selecting the agent kind and template first when the configuration in force no longer reaches the recorded ones. If the read fails, or the entry's agent kind has no adapter, reschedule at the next attempt number after the backoff delay of that number. If no slot or no SSH host is free, reschedule at the same attempt number one `polling.interval_ms` ahead, and a worker exit can make it due sooner (see [RetryQueued → Running](#transition-details)). A worker for the issue that is still running, or a read that returns no state label, reschedules at the same attempt number after the backoff delay of that number. Each of these reschedules records the reason as the entry's `error` and `timer` as its trigger. A reaction-kind entry whose issue is blocked or in a state that is neither active nor the handoff state is rescheduled at the next attempt number too, and is dropped once it has stayed paused for 30 minutes, after which the [reaction watches the pull request again](/reference/reactions/#fix-runs-and-the-watch). A spend ceiling or a provider usage limit that holds the run puts the entry back with its attempt number and `error` unchanged (see [RetryQueued → Running](#transition-details)). If the tracker reports the issue missing, terminal, or no longer active, release the claim and delete the persisted entry, except for a reaction-kind entry, which is rescheduled instead of released. Enforce the `agent.max_sessions`, `agent.max_tokens`, and `agent.max_cost_usd` budgets here: an exhausted budget releases the claim rather than dispatching. |
| **Reconciliation: tracker state refresh** | For each running issue: terminal state → cancel worker, clean workspace. Still active → record the state and labels the tick read as the run's current ones, with the exceptions listed under [reconciliation](#reconciliation). Neither active nor terminal → cancel worker, no cleanup here; the [periodic sweep](#reconciliation) may still remove that workspace later on age. |
| **Reaction reconcile passes** | Part of the same poll tick, after the tracker state refresh. Eight reaction kinds each get one pass in a fixed order: CI failure, review comments, bot review, merge conflicts, auto-merge, review label command, fix label command, merge completion. A pass can dispatch a continuation session for the issue, which claims it exactly as a primary dispatch does. See the [reactions reference](/reference/reactions/) for what each pass observes. |
| **Reaction: managed PR observed as merged** | The merge-completion pass. When [`reactions.merge_completion`](/reference/workflow-config/#reactionsmerge_completion) is configured, transition the linked issue to the configured terminal state, once per merge commit. No workspace or source-control side effect. |
| **Retry now request** | `POST /api/v1/retries/{identifier}/run`, the **Retry now** button. Sortie first saves the request to SQLite, together with the entry's new due time when the entry has a stored row; a reaction-kind entry has none. Only after the save does it re-arm the queued entry in place with a zero delay, so the timer fires at once and the entry takes the **Retry timer fired** path. When the save fails, the entry keeps its due time, no run starts, and the answer is `500` with the code `retry_not_saved`. A repeat request before that fire is handled saves nothing more. When that fire puts the entry back, it keeps its attempt number and the due time it had before the request, instead of the next attempt number and backoff step. An entry put back for want of a slot or SSH host is due at the earlier of that time and one `polling.interval_ms`. Answered `409 Conflict` during shutdown drain. |
| **Check reaction now request** | `POST /api/v1/reactions/{identifier}/{kind}/check`, the **Check now** button, moves the pending reaction's `next_poll_at` to the time Sortie takes the request, when `next_poll_at` is later than that, and changes nothing else about the reaction. Sortie saves the request to SQLite first and moves the time only after the save. When the save fails, `next_poll_at` stays as it was and the answer is `500` with the code `check_not_saved`. A reaction that is already due needs no change, so nothing is saved. The next poll tick or refresh then checks it under the rules of its kind. When that check keeps the reaction pending and starts before the due time the request replaced, the reaction gets that due time and its earlier backoff count back. Answered `409 Conflict` during shutdown drain. |
| **Acknowledge request** | `POST /api/v1/attention/{id}/acknowledge` matches the `id` against the attention items derived now. It saves the acknowledgement to SQLite first and records it in memory only when the save succeeds. A failed save changes nothing and is answered `500` with the code `acknowledgement_not_saved`. An unknown `id` changes nothing, and neither does a repeat request for an acknowledged item. Answered `409 Conflict` during shutdown drain. |
| **Refresh request** | `POST /api/v1/refresh` runs a full poll tick out of band, identical to a tick the timer fired. A request that arrives while another one waits joins it. The request itself is not saved, so it has no failed-save answer. Answered `409 Conflict` during shutdown drain, when a waiting request is discarded too. |
| **Self-review progress** | Marks the running entry as self-reviewing and records the iteration number, or clears both when the review loop ends. A progress message for a run whose worker has already exited is applied to that run before the exit is handled, so it never lands on a later run of the same issue. Live session bookkeeping only; no claim or retry transition. |

---

## Candidate eligibility

An issue is eligible for dispatch when all conditions are true:

| Condition | Details |
|---|---|
| Required fields present | `id`, `identifier`, `title`, and `state` must be non-empty. |
| State is active | `state` is in `tracker.active_states` (case-insensitive). |
| State is not terminal | `state` is not in `tracker.terminal_states`. |
| Not running | The issue is not already `Running`. |
| Not claimed | The issue is not already `Claimed`. |
| Not budget-exhausted | The issue is not already held by a per-issue `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd` ceiling, rebuilt each poll tick from run history. |
| Not parked | The issue is not already parked. A park holds the issue until a later poll tick observes a release gesture, and it [holds the pull request fix reactions](/reference/reactions/#held-fix-reactions) for the same time. When the candidate list or the batch read shows a state other than the one recorded at the park, Sortie reads that issue on its own and judges the release by the answer, so a tracker search that lags behind Sortie's own write releases nothing. A failed read keeps the park and logs `parked issue state confirmation failed, retaining park`. After a person's release, the issue's next dispatch reads its comments and the record of the comments Sortie posted, and holds the issue, with the reason `park_comments_unread`, while either read fails. |
| No handoff hold | The issue is not under a [handoff hold](/reference/reactions/#handoff-hold). After a hold ends, the issue is dispatched only once a read of that issue shows an active state, because a listing can trail the handoff write. |
| Stage hop label observed | After a [stage hop](#stage-hop), the issue dispatches on no rule until a read has shown the label the hop added. When the candidate list lacks that label, Sortie reads the issue once by ID that tick. A read that shows the label releases the hold. A read that shows the issue active without the label also releases it, logs `stage hop target label absent, hold released`, and routes the issue by the labels that read returned. A read that finds the issue terminal or outside the active states resets the hop count and dispatches nothing. A read that shows no state holds the issue for that tick and logs `stage hop target read showed no state, holding issue`; reconciliation resets the count at the second consecutive reading with no state. A failed read holds the issue until the next tick. A released hold stays released across a restart. |
| Instance spend ceiling not reached | The estimated cost of the current UTC day is below `agent.max_daily_cost_usd`, that of the current UTC week (Monday 00:00 UTC to the next Monday 00:00 UTC) is below `agent.max_weekly_cost_usd`, and that of the current UTC month is below `agent.max_monthly_cost_usd`, for each that is set. Dispatch stays held until every window that has reached its ceiling clears. A held candidate is counted under `daily_spend_ceiling`, `weekly_spend_ceiling`, or `monthly_spend_ceiling`: the reason of the holding window that resets latest, the longer window when two reset together. |
| No provider usage limit holds the run | No [provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) holds the agent kind, or the configured model, that the dispatch rules give the issue. A hold begins when a provider refuses a run and reports a reset time still ahead. It ends for a candidate one `polling.interval_ms` after the reset, or earlier when a run it covers, started after the hold began, ends normally. The reason is `usage_limit`. |
| Global slots available | Running sessions plus [kept slots](#slots-kept-for-retries) are fewer than `agent.max_concurrent_agents`. |
| Per-state slots available | Running sessions plus kept slots in this state are fewer than `agent.max_concurrent_agents_by_state[state]` (if configured). |
| No blocker is still active | Every entry in `blocked_by` has a non-empty state that is in `tracker.terminal_states`. An entry with an empty state, or a state outside `terminal_states`, holds the issue. |
| Blocker list is authoritative | The issue's `blocked_by` must be resolved, not merely absent of active blockers. On a tracker whose candidate fetch cannot carry blockers (currently GitHub and Gitea), each candidate's list is read separately, bounded by a small budget shared across the whole poll (see [blocker resolution](#blocker-resolution) below). A candidate whose read hasn't happened yet this poll, or whose read failed, is held rather than dispatched on an unread list. |
| No earlier issue left unread | No issue ahead of it in the [dispatch order](#dispatch-order) still waits for its blocker read. See [blocker resolution](#blocker-resolution). |

### Dispatch order

Waiting issues are considered in this order:

1. the first [`dispatch.candidate_order`](/reference/workflow-config/#candidate-order) entry the issue meets, when the workflow sets the list
2. the tracker's [priority order](/reference/workflow-config/#priority-conditions), issues without a priority last
3. `created_at`, oldest first, an empty value last
4. `identifier`, lexicographically

The order stops no running session and does not place retries, which [keep a slot](#slots-kept-for-retries) or wait for one ahead of every waiting issue.

### Blocker resolution

Jira and Linear return each issue's blockers together with the candidate list, so nothing extra is read. GitHub and Gitea do not: a candidate from either tracker is held until a separate per-issue read resolves its blocker list, and a poll tick makes at most 4 such reads, in [dispatch order](#dispatch-order). GitHub's candidate payload can prove an issue has zero dependencies without spending a read; Gitea's cannot, so every Gitea candidate needing resolution costs one.

Reads proceed in rounds, so that a long list is read through without a lower issue overtaking a higher one:

- An issue whose read finds it not ready (an open blocker, an incomplete list, or a failed read) is not read again until the round ends. Until then it is held with `blockers_not_read`, and it does not stop the issues behind it.
- A ready issue that a later check of its own holds, such as a usage limit on its agent or an unconfirmed stage hop, also sits out the rest of the round, so it doesn't use up every read. A spend ceiling hold does not do this.
- When the tick has no read left for an issue, that issue is held with `blockers_not_read`, and every later issue that is otherwise ready, one that needs no read included, is held with `earlier_issue_unread`.
- After a failure that the next read would repeat, such as a `401`, `403`, or `429`, the tick reads no more. The issues that need a read are held with `blockers_unresolved`, and later issues that need none can start.

A round ends with a tick that evaluated at least one issue and left none unread for lack of reads.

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

The dashboard's **Not dispatched** block and the `held` list of [`GET /api/v1/state`](/reference/http-api/#hold-object) show each held candidate with its reason and what releases it. They also cover holds the counter does not count: a full agent slot limit, no free SSH host, an unconfirmed stage hop, a provider usage limit, and unread comments after a park release.

---

## Backoff formula

Sortie uses two retry delay strategies depending on the exit type.

**Continuation retry** (normal worker exit, issue still active):

$$delay = 1000 \text{ ms}$$

**Error retry** (worker failure, stall timeout):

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

When a retry fires but no concurrency slot is available, the entry keeps its attempt number and is rechecked one `polling.interval_ms` later with error `no available orchestrator slots`; it takes no backoff step. A failed tracker read for the issue reschedules at the next attempt number, one backoff step longer.

---

## Reconciliation

Reconciliation runs at the start of every poll tick, before dispatch, as one fixed sequence.

**Part A: Overdue retry re-arm.** A retry timer event can be dropped if too many arrive at once. An entry whose `due_at` lags the current tick by more than 60 seconds is re-armed with a zero delay, so an undeliverable entry cannot hold the retry slot for the life of the process.

**Part B: Stall detection.** For each running issue, compute elapsed time since the session's latest agent event (or `started_at` if no event has arrived). An event the worker has sent that Sortie has not yet applied counts as the latest, so a session that keeps emitting events is not stopped as stalled while the poll tick is blocked, for example on a long workspace hook. If elapsed exceeds [`agent.stall_timeout_ms`](/reference/workflow-config/), the worker is killed and an exponential backoff retry is scheduled. Disabled when `stall_timeout_ms` is zero or negative.

**Part C: Tracker state refresh.** Fetch current tracker states and labels for all running issue IDs, for every issue carrying a pending reaction, for every issue under a [handoff hold](/reference/reactions/#handoff-hold), and for every issue holding a [stage hop](#stage-hop) record, running or not.

| Tracker reports | Action |
|---|---|
| Terminal state | Cancel worker. Mark workspace for cleanup after worker exits. |
| Still active | Record the state and labels this tick read as the run's current ones, unless a newer read is already recorded. After the run's own in-progress transition, a read that still shows the state from before it updates the labels only, until a read has shown the new state. Worker continues. |
| Neither active nor terminal | Cancel worker. No workspace cleanup here; the periodic sweep may remove that workspace later on age. |
| No state, first reading (GitHub, Gitea, GitLab: an open issue with no state label) | Keep the worker running and log `deferred stop for issue without a state label`. A person's label edit can pass through zero state labels for a moment. |
| No state, second consecutive reading | Treated as neither active nor terminal: cancel worker, no workspace cleanup. |
| Fetch fails | Keep all workers running. Retry on next tick. |

An issue with no worker whose pending reaction holds a [standing escalation](/reference/reactions/#standing-escalations) is also acted on when the tracker reports it outside `tracker.handoff_state` in a non-terminal state while Sortie does not run, retry, claim, or park it. A direct read of the issue confirms the state, and then every standing escalation of the issue ends and its entries and attempt counters drop. A reading with no state ends them at the second consecutive reading. The same read runs just before the dispatch of a poll candidate that holds a standing escalation. A terminal state releases the issue's escalation records with its pending reactions.

A held issue with no worker is read directly when the listing does not show it in the state it was held in. A terminal or missing issue ends the hold with no write, and [a person's move](/reference/reactions/#a-person-moves-the-issue) ends it as that section describes.

A terminal state, or one that is neither active nor terminal, also resets the hop count of an issue holding a stage hop record. A reading with no state resets it only at the second consecutive such reading. A queued retry whose per-issue read shows no state is likewise rescheduled at the first reading and released at the second.

**Part D: Reaction passes.** The eight reaction kinds each get one pass, in this order: CI failure, review comments, bot review, merge conflicts, auto-merge, review label command, fix label command, merge completion. The order is load-bearing in two places: merge-conflict detection runs before auto-merge so a fresh conflict is acted on before auto-merge re-confirms its deferral, and merge completion runs last so a merge performed earlier in the same tick is observed on the same pass. See the [reactions reference](/reference/reactions/) for what each pass does.

**Periodic workspace sweep.** Separately from the per-tick reconciliation above, a sweep runs once every 60 poll ticks and applies two grounds in one pass. The terminal check runs first: it asks the tracker for the state of every workspace key on disk that does not belong to in-flight work, and removes those reported terminal. Whatever it leaves is then evaluated against [`workspace.retention_days`](/reference/workflow-config/#workspace), an opt-in age bound that is off by default and needs no answer from the tracker, so it still removes on a pass where the tracker read failed.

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
