---
title: "Reactions"
description: "Sortie's reaction framework: the poll, deduplicate, dispatch, escalate lifecycle, and every reaction kind with its fields, defaults, and safety rules."
author: Sortie AI
date: 2026-05-27
weight: 75
url: /reference/reactions/
---
Reactions are feedback loops that respond to events on a Sortie-created pull request after the initial agent run hands off. Each reaction kind watches one external signal (failing CI, requested review changes, automated review-bot comments, a merge conflict against the PR's base branch, a mergeable approved PR, or a merged pull request) and responds in one of three ways: it dispatches a continuation turn so the agent can respond, or, for auto-merge, performs the merge directly, or, for merge-completion, transitions the linked tracker issue.

Reactions are opt-in: a kind is inactive until its `provider` is set, and omitting the `reactions` block disables all of them. `ci_failure` can also [hold the handoff](#handoff-hold) until the pull request's checks finish.

---

## Reaction kinds at a glance

| Kind              | Watches                                   | Action                         | Budget field (default)         | Runtime kind |
| ----------------- | ----------------------------------------- | ------------------------------ | ------------------------------ | ------------ |
| `ci_failure`      | CI status on the PR branch                | Dispatches a continuation turn | `max_retries` (`2`)            | `ci`         |
| `review_comments` | Review comments from human reviewers requesting changes | Dispatches a continuation turn | `max_continuation_turns` (`3`) | `review`     |
| `bot_review`      | Automated review-bot comments             | Dispatches a continuation turn | `max_continuation_turns` (`5`) | `bot-review` |
| `merge_conflicts` | PR mergeability against the base          | Dispatches a rebase-and-resolve continuation turn | `max_retries` (`1`) | `merge-conflict` |
| `auto_merge`      | Merge preconditions on an approved PR     | Merges the PR directly         | `max_retries` (`2`)            | `merge`      |
| `merge_completion` | Merge state of a managed PR              | Transitions the linked issue to a terminal state | `max_retries` (`2`) | `merge-completion` |

---

## Reaction lifecycle

When a run exits normally, Sortie adds a *pending reaction* for each configured kind, provided that the workspace's `.sortie/scm.json` names the pull request. It adds none when the run made a [stage hop](/reference/state-machine/#stage-hop) or the issue is terminal. An ordinary run also adds none when it stopped `blocked`, or when the issue was outside the active states at its end. All kinds need `pr_number`, `owner`, `repo`, and `branch` in that file, except `merge_completion` and the review label command, which need no `branch`.

Pending reactions live in memory. After a restart, Sortie restores [standing escalations](#standing-escalations) and rebuilds the other entries under the conditions of [startup recovery](/reference/state-machine/#recovery-at-startup), for at most 200 issues.

`ci_failure`, `review_comments`, `bot_review`, and `merge_conflicts` are the *fix reactions*: they start agent runs, called fix runs, and accept a [triage command](#triage-command).

On each poll tick, after the tracker states are refreshed, Sortie checks the reactions that are due, in this order: `ci_failure`, `review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`, the [label commands](/reference/label-commands/), `merge_completion`. With [`--once`](/reference/cli/#--once), no reaction runs.

A check goes through these steps:

1. **Poll.** Sortie reads the signal from the forge, at the kind's [check interval](#check-intervals).
2. **Compare.** It stops here when the signal is [not new](#what-counts-as-new).
3. **Act.** It takes the [action of the kind](#actions-by-kind) and adds one to the kind's attempt counter for the issue. In a fix reaction with a `triage` block, the triage command runs first and can make the action unnecessary.
4. **Escalate.** When the [limit](#limits-by-kind) is used up, or for [another trigger](#standing-escalations), it applies the [`escalation` action](#escalation-actions) instead. The entry stays pending and keeps reading the pull request until [the escalation ends](#how-a-standing-escalation-ends).

```mermaid
flowchart TD
    EX[Normal run exit] --> PE[Pending reaction recorded]
    PE --> PL{Poll the forge}
    PL -->|signal not actionable| PL
    PL -->|actionable| FP{Something new to act on?}
    FP -->|no| PL
    FP -->|yes| BUD{Within the limit?}
    BUD -->|yes| DI[Act: fix run, merge, or issue move]
    DI -->|problem remains| PL
    BUD -->|no| ES[Escalate]
    ES -->|escalation ends| PL

    classDef start fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef action fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef escalation fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class EX,PE start
    class PL,FP,BUD decision
    class DI action
    class ES escalation
```

### Check intervals

| Kind | Time between checks | Wait after a failure |
| ---- | ------------------- | -------------------- |
| `ci_failure` | Twice `polling.interval_ms`, then doubling up to 5 minutes. A new head commit starts the sequence again. | The same sequence. |
| `review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`, `merge_completion` | The kind's `poll_interval_ms`. | 20 seconds, doubled with each failure of the same watch up to 5 minutes, but never less than `poll_interval_ms`. A successful check does not reset it. |

A failed read starts nothing and does not count as a try.

### What counts as new

Sortie stores a fingerprint of the signal and marks it once it has acted. A marked fingerprint starts nothing again, except that a fix reaction can start [another fix for the same problem](#another-fix-for-the-same-problem) after its fix run ends. A merge call or an issue move that failed leaves no mark, so Sortie tries it again, up to the [limit](#limits-by-kind).

| Kind | New when | Fingerprint |
| ---- | -------- | ----------- |
| `ci_failure` | The pull request has another head commit. | The head commit SHA. |
| `review_comments`, `bot_review` | The set of comments changed and holds one that [no run was given](#comments-already-given). | SHA-256 of the sorted comment IDs. |
| `merge_conflicts` | The pull request conflicts on another head commit, or again after a check read it without a conflict. | SHA-256 of the head commit SHA. |
| `auto_merge` | The head commit or the review decision changed. | SHA-256 of both. |
| `merge_completion` | The forge reports another merge commit. | The merge commit SHA. |

### Actions by kind

| Kind | Action | Waits while |
| ---- | ------ | ----------- |
| `ci_failure`, `review_comments`, `bot_review`, `merge_conflicts` | Queues a fix run whose prompt carries the signal. | A continuation or retry of the issue is queued, or, with `tracker.handoff_state` set, a run of it is active. |
| `auto_merge` | Merges the pull request in the same check. | With `tracker.handoff_state` set, a run that can push is active. |
| `merge_completion` | Moves the issue in the same check. | Sortie has the issue claimed, for a run or a retry. |

An issue has at most one queued continuation. A fix reaction that finds one leaves it in place, runs no triage command, uses no try, and does not escalate. A [hold](#held-fix-reactions) can delay it too. `auto_merge` does not look at the queue, so it can merge while a fix or a retry is queued.

Whether an escalation releases the issue's claim [depends on the kind](#cross-kind-isolation). While a run is active, the end of that run decides.

### Fix runs and the watch

With `tracker.handoff_state` set, a fix reaction queues no fix, runs no [triage command](#triage-command), uses no try, and begins no escalation while a run of the issue is active. It waits with the `wait` value `retry_slot`, and after the run ends it decides from what the forge shows then.

When a fix reaction queues a fix run, it normally stops checking the pull request until that run and any retry of it end. Meanwhile it has no row in `pending_reactions`. If another run of the issue ends while the fix is still queued, that run can add a row, which starts nothing and is removed when the fix starts.

The watch comes back in either case:

- The fix run ends, whatever its outcome, and no retry of it is queued.
- The queued fix is dropped before it starts. A park or a budget can cause this, and so can an issue state or an open blocker that keeps the fix paused for 30 minutes. A new run of the issue can cancel it too, and so can another run that stops `blocked`. A run that stops `needs-human-review` or `no-change-needed` cancels it when that run makes no handoff move, for example because its issue is already outside the active states, or when its handoff write fails. Sortie logs `watch restored after queued fix was dropped`.

The watch does not come back when the issue reaches a terminal state or the run moves the issue to its [next stage](/reference/state-machine/#stage-hop). It also ends when the tracker no longer returns the issue, or returns it without an ID, key, or title. When a fix run reports no workspace, or its `.sortie/scm.json` names no pull request, Sortie watches the pull request the fix was started for.

#### Another fix for the same problem

A fix run that ends does not show that the problem is gone. While the head commit or the comment set stays the same:

| Reaction | What happens next |
| -------- | ----------------- |
| `ci_failure`, `merge_conflicts` | Another fix starts while tries remain. After that the kind escalates. |
| `review_comments`, `bot_review` | Nothing starts for comments that [count as given](#comments-already-given). Comments that do not count, for example after a run that failed, was cancelled, or stopped at `agent.max_tokens` or `agent.max_cost_usd`, get another run while tries remain. After that the kind escalates under its own escalation rule. |

Sortie waits at least one minute after the latest run of the issue ended, so that the forge has time to show a new head, and it starts nothing of this kind while a run of the issue is in progress. A [triage command](#triage-command) runs again before such a fix, and a `handled` answer closes the subject.

Queuing a fix uses one try. The try comes back when the fix never starts, and when its run stops `blocked`. A passing check restarts the `ci_failure` count, and a check that finds no conflict restarts the `merge_conflicts` count. A check that turns red, green, and red again on one commit can therefore start new fixes each round. Across such rounds, only the per-issue ceilings `agent.max_sessions`, `agent.max_tokens`, and `agent.max_cost_usd` bound the total, and all of them are off by default.

A restart resets the try counts, except those stored with a [standing escalation](#standing-escalations) or a [handoff hold](#handoff-hold), but keeps the record of what each fix run was given. A restart also ends every fix run in flight, and Sortie treats each fix given before it as ended. So an interrupted fix starts again, and a problem that is still there gets [another fix](#another-fix-for-the-same-problem) under the rules above. A head that a [`handled`](#result-document) triage answer closed starts nothing, and neither does the commit of a handoff that ended as [`moved`](#how-a-handoff-hold-ends).

### Retry budgets

The attempt counter is tracked per issue and per kind. It is held in memory, so a restart clears it. Sortie stores two counters and restores them at startup, that of a kind with a standing escalation and the `ci_failure` counter of an issue under a [handoff hold](#handoff-hold).

The counter is also cleared in these cases:

- The issue reaches a terminal tracker state.
- A person returns the issue to work, which ends a standing escalation; see [how a standing escalation ends](#how-a-standing-escalation-ends).
- The entry is dropped at the end of its [watch window](#watch-window), or after it was [held too long](#held-fix-reactions). A spent `review_comments` or `bot_review` budget survives both (see below).
- `auto_merge` finds its pull request already merged (see [`reactions.auto_merge`](#reactionsauto_merge)).
- CI returns to `passing`, for `ci_failure`, whose entry keeps watching.

The budget field differs by kind: `ci_failure` and `auto_merge` use `max_retries` (default `2`), `review_comments` uses `max_continuation_turns` (default `3`) as its hard cap, and `bot_review` uses `max_continuation_turns` (default `5`) as its hard cap. `merge_conflicts` uses `max_retries` (default `1`), the lowest of the kinds, and its counter is episodic, resetting when the conflict clears.

A budget of `0` escalates `ci_failure` and `merge_conflicts` on the first actionable signal with no fix attempt. `auto_merge` is the exception: its escalation check requires `max_retries` greater than zero, so a budget of `0` turns count-based escalation off entirely instead of making it immediate.

#### Watch window

`ci_failure`, `review_comments`, `bot_review`, `merge_conflicts`, and `auto_merge` bound their polling with `watch_window_ms`, a shared and configurable field. Once it elapses, the orchestrator drops the entry and logs a warning instead of escalating, so the reaction goes silent with no tracker-visible signal. [`merge_completion`](#reactionsmerge_completion) and the label commands carry no expiry.

The window never drops these entries:

- An entry that holds a [standing escalation](#standing-escalations).
- A `review_comments` entry whose pull request is [waiting on a required approval](#waiting-on-a-required-approval).
- Any entry of an issue under a [handoff hold](#handoff-hold), which `hold_timeout_ms` bounds instead. Each check during the hold restarts the window.

| Kind | Default window | Measured from | What else restarts it |
| ---- | -------------- | ------------- | --------------------- |
| `ci_failure` | Twenty-four hours | The last recorded head change, or the entry's creation while it has recorded none. | The return of the watch after a dropped fix, or the next check a [hold](#held-fix-reactions) scheduled, counts instead when it is later. A wait for the retry slot does not restart it. |
| `review_comments`, `bot_review`, `merge_conflicts` | Thirty minutes | The entry's latest watch restart, or its creation when it has had none. | A wait for the issue's retry slot, from the time of that wait. The [return of a watch](#fix-runs-and-the-watch) after a dropped fix. A [hold](#held-fix-reactions), from the next check it schedules. |
| `auto_merge` | Thirty minutes | The entry's latest watch restart, or its creation when it has had none. | With `tracker.handoff_state` set, a check that finds an active run of the issue that can push. A label review run does not count. |

The value must be non-negative and must not exceed `9223372036854` (about 292 years); `0` removes the bound. A pending reaction's `watch_ends_at` in the [HTTP API](/reference/http-api/#field-notes) reports when its window ends.

#### Used-up budget

An authentication-class or payload-class merge error still escalates `auto_merge` immediately regardless of the budget. To get near-immediate escalation on a failed merge, set `auto_merge.max_retries: 1`, the lowest budget its count-based check honors, which escalates after the first failed attempt.

**Spent budget on `review_comments` and `bot_review`.** These two kinds judge a spent budget after the poll, the fingerprint check, and the retry-slot check, and before any triage command. A spent budget escalates only when the poll returns a comment that no earlier run of the issue was given; see [comments already given](#comments-already-given).

- `review_comments`: any new comment ID counts, including a review summary.
- `bot_review`: only a comment on the code counts, meaning one tied to a file. Items a bot posts only in its review summary, with no file attached, never escalate on their own and stay visible on the pull request.

A poll that finds only comments a run was already given, or finds the review resolved, does not escalate. The entry keeps polling at `poll_interval_ms` and logs a debug line, until a new comment arrives, `watch_window_ms` drops the entry (a pull request [waiting on a required approval](#waiting-on-a-required-approval) is held past it), or the issue reaches a terminal state. A spent counter survives the watch window dropping the entry, so an entry created later for the same issue starts with the budget still spent.

While turns remain, nothing changes: a summary-only bot re-review still dispatches a continuation turn, and a [triage command](#triage-command) that answers `handled` is the way to keep a re-review known to be clean from spending one.

#### Invalid window values

A `watch_window_ms` outside its bounds is not caught the same way for every kind. `reactions.ci_failure.watch_window_ms` is validated while `WORKFLOW.md` itself is loaded, so an out-of-range edit fails a dynamic reload outright: the previous configuration remains active, and the failure is logged.

`watch_window_ms` for `review_comments`, `bot_review`, `merge_conflicts`, and `auto_merge` is validated only when the orchestrator builds those reactions, which happens once at startup and is not repeated by a reload; an out-of-range edit to one of them is accepted by a reload with no error and simply has no effect, same as any other change to those blocks, until the next restart. At that restart, and in `sortie validate` run ahead of one, the same value fails at startup and the process exits `1`.

#### Kinds without a watch window

`merge_completion` uses `max_retries` (default `2`) to bound retryable transition failures, and a budget of `0` escalates on the first failed transition rather than turning the count-based check off, which is what the same value does for `auto_merge`.

Its pending entry carries no time-to-live at all. It is bounded instead by the issue leaving the configured handoff state, because a merge waits on human review for an unbounded time, and by a fixed 30-minute grace period that starts only once the forge reports the pull request merged without a merge commit identifier. `max_retries` does not bound that grace period.

A pending entry also keeps its issue's workspace from being swept, but only when the entry's kind carries an expiry. The kinds that carry an expiry pin the workspace: `ci`, `review`, `bot-review`, `merge`, and `merge-conflict`. The kinds that carry no expiry do not pin: `label-review`, `label-fix`, and `merge-completion`.

A kind that waits on a human gesture keeps its entry indefinitely, and an entry that never expires would exclude its workspace from every bound in the system. See the [`workspace` configuration](/reference/workflow-config/#workspace) for the age bound a pin defers.

### Comments already given

`review_comments` and `bot_review` start a continuation turn only when the pull request holds a comment that no earlier run of the issue was given. A changed set of comments is not enough: a fix can make some outdated, a reviewer can dismiss a review, or an earlier set can return. Such a check starts no turn, uses none of `max_continuation_turns`, and escalates nothing, and the entry keeps polling.

A comment that the agent received but did not address is not sent again on its own. It goes along with the next new comment, because a turn carries every remaining comment, except an [outdated](#outdated-comments) one that a run was already given.

#### When a comment counts as given

A comment counts as given once a run that was given it exits normally.

| Run | Comments it is given |
| --- | -------------------- |
| A `review_comments` or `bot_review` fix run | Every comment it carries, with a custom template or the [built-in prompt](/reference/workflow-config/#built-in-reaction-prompts). |
| A new run of the issue | The comments its first prompt shows. A template that never prints `review_comments` or `bot_review_comments` gives it none. |

These comments do not count as given, so they can start another turn while the limit allows:

- Those of a run that failed or was canceled. If it was a fix run, it has used its try.
- Those of a `review_comments` or `bot_review` fix run that stopped `blocked` or whose handoff was withheld. Only the comments of the run's own kind are affected.

Two more groups are not new:

- Comments that an active run carries. Sortie judges them again when that run ends.
- For `bot_review`, comments that Sortie already found while the limit was used up, or already reported in a triage escalation. Sortie forgets this when it clears the attempt counter, and at a restart.

The record of given comments survives a restart, an escalation, the end of the watch window, and a terminal issue. It starts empty when an upgrade adds it to a database, so a comment given before that upgrade can be given once more. When Sortie cannot read the record, it logs a warning, does nothing, and checks again after `poll_interval_ms`.

#### Comments in a new run

A new run of an issue that already has a pull request, such as a reopened issue, gets the comments on its first turn when all of these are true:

- The run starts from the regular poll for issues, not from a reaction or a retry.
- The kind is configured and has no [`triage` block](#triage-command).
- The workspace's `.sortie/scm.json` holds `pr_number` above zero and non-empty `owner`, `repo`, and `branch`.
- The pull request holds at least one comment that no run was given.

The prompt then carries every actionable comment in `review_comments` or `bot_review_comments`. The template may only add text for them, for example in an `if` block of its own. If it changes, drops, or reorders any line of the normal prompt, the run gets the normal prompt without the comments, and no comment counts as given. [Configure review feedback](/guides/configure-review-feedback/#what-the-agent-sees) shows such a template.

When Sortie cannot fetch the comments of a kind or read their record, it logs the warning `fresh run not given review comments` and starts the run without them. The check after the run handles them as usual.

### Outdated comments

GitHub and GitLab mark a whole review thread outdated when the code it is on changes, replies included. The mark does not say whether a comment is older than the change, so for `review_comments` and `bot_review` Sortie checks that. An outdated comment is actionable when no run has been given it and any of these holds:

- It is a reply written after the change.
- It was written before the change, and a run of the issue was live when the change was made.
- It is a reply, and the platform does not say when the change was made.

Every other outdated comment reaches no run. Examples are a comment written before a person's push while no run was live, and a new thread that a review bot opens on code that had already changed.

Both time checks allow one minute, because a platform can record a push late. A reply written up to a minute before the recorded change counts as written after it, and a run that ended less than a minute before the change counts as live. Once a run has been given an outdated comment, later prompts and `actionable_comments` leave it out.

The rule does not widen which authors and reviews a kind selects. On GitHub, a person's reply reaches `review_comments` only as part of a review that requests changes.

Sortie delivers no outdated comment published before its database was created or upgraded to support this rule. To send one to the agent, reply again.

Dating a change on GitHub needs [read access to repository contents](/reference/adapter-github/#review-comment-times). Gitea comments are never marked outdated, so the rule does not apply to them.

**Loops the rule allows.** An agent that writes in review threads can start its own next turn when its account is one the kind selects. For `review_comments`, that is a GitLab account that is a reviewer requesting changes. For `bot_review`, it is a bot account or a login in `bot_usernames`. A separate account for the agent, outside those, prevents this. A review bot can also cause another run by commenting between two pushes of one run, on lines the second push changes. Both loops end at `max_continuation_turns` with an [escalation](#retry-budgets), but a restart before then starts the count again.

### State eligibility

Reaction continuations dispatch even while the issue sits in the tracker's `handoff_state`, the state Sortie transitions to for human review after a successful run. This differs from fresh-work retries (stall recovery and transient agent errors), which dispatch only when the issue is in an `active_state`. When a person moves the issue to another non-terminal state, its fix reactions [wait](#held-fix-reactions).

When the tracker reports the issue in a terminal state, that release is immediate rather than deferred to the next retry: on the reconcile tick that observes it, every pending reaction entry and every attempt counter for that issue is dropped, its pending retry is cancelled, and its claim is released.

This happens whether or not a worker is still running for the issue, so the two [label-command kinds](/reference/label-commands/), which carry no expiry, stop polling the pull request's label journal as soon as the issue closes instead of continuing for the life of the process, and the issue is available for a fresh dispatch the moment it is reopened into an active state.

The stored escalation records of the issue are deleted with the entries. Fingerprint rows and the stored record of [comments already given](#comments-already-given) are not deleted by this path. See the [state machine reference](/reference/state-machine/) for the claim and retry model.

### Held fix reactions

<a id="token-limit-parks-hold-fix-reactions"></a>

A fix reaction starts no fix run while the issue is on hold. The reaction stays pending, and its [`wait`](/reference/http-api/#field-notes) value names the hold.

| `wait` | The fix waits while | The wait ends when |
| ------ | ------------------- | ------------------ |
| `parked` | The issue is [parked](/reference/state-machine/#candidate-eligibility), for any reason. | The park is released, for example when a person removes the parking label or moves the issue. |
| `budget` | The issue is not parked and `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd` holds it. | The ceiling is raised or removed. Failing checks need [extra room under `agent.max_sessions`](#failing-checks-and-agentmax_sessions). |
| `issue_state` | The tracker reads the issue in a non-terminal state other than `tracker.handoff_state` (any non-terminal state when that field is unset), and Sortie neither runs, retries, claims, nor parks it, and holds no [handoff](#handoff-hold) of it. | The issue returns to `tracker.handoff_state`. From an active state it gets an ordinary run once dispatch allows it, and that run's normal exit watches the pull request again. |

Under `parked` and `budget`, a check waits only when it finds something to start a run for. Under `issue_state`, the check reads nothing from the forge and comes due again after `polling.interval_ms`. A held check runs no [triage command](#triage-command), starts no fix, and escalates nothing, and it logs `issue on hold, deferring` at debug level. A [standing escalation](#standing-escalations) is judged as it is without a hold.

`auto_merge` and `merge_completion` are not held, so an approved, mergeable pull request of a parked issue can still merge. A park does not hold the [label commands](/reference/label-commands/), but a spent budget does. A handoff hold holds no reaction here. It keeps [watch windows from running out](#retry-budgets) and changes [how `ci_failure` is judged](#while-a-handoff-is-held).

**When the fix starts.** A held reaction does not start at the release. It starts on the first poll tick at or after its next check, the `next_poll_at` of its row. `ci_failure` checks back off, so that can be five minutes away. The other fix reactions under `parked` or `budget` check again after their `poll_interval_ms`. A [check reaction now request](/reference/http-api/#post-apiv1reactionsidentifierkindcheck-check-a-pending-reaction-now) brings the check forward.

**Whether the watch can expire.** It depends on the hold:

- Under `issue_state`, each due check restarts the watch window, so `watch_window_ms` does not run out.
- Under `parked` and `budget`, only a check that finds something to start a run for restarts the window. While checks find nothing, such as passing CI, no comment to answer, or no conflict, the window keeps running and can end the watch during the hold. A problem that appears later then reaches nobody, and releasing the hold does not by itself bring the watch back. A later run of the issue that exits normally does, and [startup recovery](/reference/state-machine/#recovery-at-startup) can after a restart. If parks can outlast the window, raise `watch_window_ms`, or set it to `0`.

[`workspace.retention_days`](/reference/workflow-config/#workspace) also limits a hold. When it is above `0` and a reaction stays held for longer than that many days, Sortie logs `reaction hold outlasted the workspace retention, dropping` and stops watching, because the workspace with the pull request's branch can be gone by then. It drops the try count too, except a `review_comments` or `bot_review` count that has reached `max_continuation_turns`.

**After a park.** When a fix run ends in a park, Sortie removes the record that the run was given the head or the comments, so the same problem gets a run after the release. A run that stopped `blocked` gets the same fix again while the problem remains.

A run that stopped at a model token limit has used its try, so the release starts the next one. The same is true of a fix run on an issue in an active state that ended in an `agent.max_consecutive_absences` park. For `merge_conflicts` at `max_retries: 1`, that next step is the escalation.

**Budget holds.** A `budget` wait is an ordinary budget hold. It emits `budget.held` and lists an attention item until the ceiling is raised or removed, the issue leaves both the active states and `tracker.handoff_state`, or, in the handoff state, no fix reaction of the issue is left.

**Restarts.** Pending reactions are held in memory. A restart during a park keeps the park, but brings a fix reaction back only as [startup recovery](/reference/state-machine/#recovery-at-startup) rebuilds any other, for an issue in `tracker.handoff_state`, or under a handoff hold, whose latest successful run, and the push recorded for it, fall within the last 30 days.

#### Failing checks and `agent.max_sessions`

Raising `agent.max_sessions` by one does not start a waiting CI fix. A failed check counts as a session when Sortie queues its fix, before the ceiling is checked again. Set the limit to at least two more than the sessions the issue has used, the `used_sessions` value of its budget hold. Raising it by one each time never starts the fix.

### Cross-kind isolation

Each kind owns its own pending entry, fingerprint row, and attempt counter. A successful auto-merge, or escalation of any one kind, scopes its cleanup to that kind alone and leaves the other kinds' state on the same issue intact.

Escalation scopes to its kind the same way. `review_comments` and `ci_failure` release the claim when they escalate, unless a worker is running for the issue, and `auto_merge`, `bot_review`, and `merge_conflicts` keep it. Every kind keeps its own pending entry while its escalation stands, and the escalation of one kind leaves the others on the same issue running.

`merge_completion` scopes its cleanup the same way and keeps the claim: a successful transition clears only its own pending entry and attempt counter, so the other kinds' state on that issue is untouched, and an escalation on any other kind leaves merge-completion tracking in place.

### Escalation actions

An escalation fires when a kind exhausts its budget, when a [triage command](#triage-command) answers `escalate`, when the forge refuses the merge call of `auto_merge` or the tracker refuses the issue move of `merge_completion` with an authentication or payload error, and when `merge_completion` gives up on a merge whose commit identifier never arrives. The `escalation` field chooses the action Sortie takes on the issue:

- `label` (default): adds `escalation_label` (default `needs-human`) to the tracker issue.
- `none`: applies no label and posts no comment of its own.
- `comment` (deprecated): posts a plain-text tracker comment naming the PR, the attempt count, and the outstanding signal. A deprecation warning names the replacement, `escalation: none` plus a subscription to the event.

Whatever the value, the escalation also emits one event: `escalation.ci_failure`, `escalation.review_comments`, `escalation.bot_review`, `escalation.merge_conflicts`, `escalation.auto_merge`, or `escalation.merge_completion`. Each entry in [`notifications`](/reference/workflow-config/#notifications) that lists the event receives it, so Slack or a webhook can hear about an escalation whether the reaction labels or not. A `tracker_comment` entry that lists the event posts the comment on the issue. To get a comment and no label, write `escalation: none` and list the event on a `tracker_comment` entry. To get both, keep `escalation: label` and list the event.

| `escalation` | Label | Comment on the issue |
|---|---|---|
| `label` (default) | Applied. | None, unless a `tracker_comment` entry lists the event. |
| `none` | None. | None, unless a `tracker_comment` entry lists the event. |
| `comment` (deprecated) | None. | Posted. |

The end of a [handoff hold](#how-a-handoff-hold-ends) that needs a person is an exception to the comment column. While `notifications` has no `tracker_comment` entry, it posts a comment under every posture.

A reaction block that omits `escalation` resolves to `label`, `auto_merge` included, and draws no warning. A comment on the issue, from `escalation: comment` or from a subscription, is posted each time an escalation applies its action, which is once for each [subject](#standing-escalations), while a label is applied idempotently.

The action runs asynchronously with a 30-second timeout. A failed escalation is logged and counted but does not block cleanup. Escalation outcomes are recorded by the per-kind escalation counters, such as `sortie_ci_escalations_total`; see the [Prometheus metrics reference](/reference/prometheus-metrics/).

### Standing escalations

An escalation stands from the moment a kind escalates until a fact Sortie observes ends it. While it stands, the entry stays pending and appears in `pending_reactions` with `escalated_at` and `escalation_trigger`, dispatches nothing, applies no second action, and keeps reading the pull request. No watch window ages it out. `ci_failure`, `review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`, and `merge_completion` escalate this way; the label commands never escalate.

Sortie stores each standing escalation with its trigger, its subject, the kind's attempt counter, and the pull request, so a restart restores it. The restart spends no second fix budget and applies no second action. A restored `merge_completion` escalation makes one transition call on its first pass: a success ends it, and a failure leaves it standing without a second action. An escalation that was standing when a database was upgraded to the release that stores escalations is not restored, and the next escalation of its kind records one.

Every escalation has a trigger, served as `escalation_trigger`:

| Trigger | Meaning | Kinds |
| ------- | ------- | ----- |
| `budget_exhausted` | The kind used up its tries. | Every kind that escalates |
| `triage` | The kind's [triage command](#triage-command) answered `escalate`. | `ci_failure`, `review_comments`, `bot_review`, `merge_conflicts` |
| `handoff_hold` | A [handoff hold](#handoff-hold) ended needing a person for a reason other than the other triggers here. | `ci_failure` |
| `pull_request_closed` | A handoff hold ended because its pull request was closed without a merge. | `ci_failure` |
| `refused` | The forge refused the merge call, or the tracker refused the issue move, with an authentication or payload error. | `auto_merge`, `merge_completion` |
| `missing_merge_commit` | The forge reports the pull request merged but gives no merge commit after the 30-minute grace period. | `merge_completion` |

The subject is what the escalation judged. An escalation applies its action once for each subject: when an escalation ends and one for the same subject begins again, Sortie records the new time and applies no second action, so a subject gets one label and one event however often its escalation ends and begins again. A triage escalation is not applied again for a subject already escalated.

| Kind | Subject |
| ---- | ------- |
| `ci_failure`, `merge_conflicts` | The pull request head. |
| `review_comments`, `bot_review` | The set of comments. |
| `auto_merge` | The merge call the forge refused. An escalation on an exhausted budget has no subject and applies its action every time it begins. |
| `merge_completion` | The merge commit, or the pull request for `missing_merge_commit`. |

### How a standing escalation ends

An escalation of any kind ends when one of these is true:

- **The pull request is over.** It was merged, was closed, or no longer exists. `merge_completion` ends only when the pull request no longer exists, and a `pull_request_closed` escalation does not end because the pull request is closed.
- **The issue is terminal.**
- **A person takes the issue back.** See [returning an escalated issue to work](#returning-an-escalated-issue-to-work).
- **The kind is gone at startup.** The reaction is no longer configured, or the issue has no successful run on record.

It also ends on a fact of its own kind:

| Kind | With any trigger | With `budget_exhausted` only |
| ---- | ---------------- | ---------------------------- |
| `ci_failure` | CI passes, or the pull request has a new head commit. A new [handoff hold](#handoff-hold), or the normal exit of a held run, ends it too. | CI still fails at the next check, and `max_retries` is now above the fixes used. A reload is enough. |
| `review_comments`, `bot_review` | No actionable comment is left. | Every remaining comment was given to a run (for `bot_review`, every comment on the code), or a restart finds `max_continuation_turns` above the turns used. |
| `merge_conflicts` | A check reads `clean`, `unstable`, or `blocked`, or finds the conflict on another head commit. | A restart finds `max_retries` above the rebases used. |
| `auto_merge` | None. | A restart finds `max_retries` above the merge calls made, or at `0`. |
| `merge_completion` | The one transition call after a restart succeeds, or finds that the issue no longer exists. | A restart finds `max_retries` at or above the failed transitions. |

Some triggers have their own rule:

- `triage` on `review_comments` and `bot_review` ends when the set of comments changes.
- `missing_merge_commit` ends when the forge reports the merge commit.
- `handoff_hold` with the reason `commit_missing` does not end when CI passes.
- `pull_request_closed` ends when the issue is deleted.

With `hold_handoff` on, CI passes when the [required checks](#which-checks-count) passed. A comment that arrives during a `budget_exhausted` escalation joins it and causes no second action.

When the escalation of `review_comments` ends, its attempt counter starts at zero. The counter of `bot_review` keeps its value, unless a person took the issue back. If it is still used up, the next bot comment on the code that no run was given escalates again without a fix, until the issue is terminal or Sortie restarts.

#### Returning an escalated issue to work

To answer an escalation, a person moves the issue out of `tracker.handoff_state` to a state that is not terminal. This ends every escalation of the issue and clears the attempt counters of those kinds, so the next run starts them with a full limit. Only an active state gets the issue an ordinary run.

Sortie acts on the move after a direct read of the issue confirms it, and only while it does not run, retry, claim, park, or [hold](#handoff-hold) the issue itself. An issue that the tracker returns without a state has to read that way twice in a row. Without `tracker.handoff_state` set, moving the issue to a state that is not terminal ends nothing.

The escalation label is only a notice: removing it ends nothing, and leaving it on does not block the move. Sortie does not remove it when the escalation ends, except for a label that a [handoff hold](#after-the-handoff) added.

A [parked](/reference/state-machine/#candidate-eligibility) issue is a different case with the same default label. Sortie parks an issue when its runs cannot go on, for example after one stopped `blocked`, and there the label does hold the issue.

| Aspect | Escalated reaction | Parked issue |
| --- | --- | --- |
| Shown in the [HTTP API](/reference/http-api/#field-notes) | `escalated_at` is set on a row of `pending_reactions`. | The issue's `parked` field is set. |
| Shown on the dashboard | The attention item names the reaction, such as ["CI escalated"](/reference/dashboard/#escalated-reactions). | The attention item starts with ["Parked:"](/reference/dashboard/#parked-issues). |
| Label name | `escalation_label` of the reaction. | `escalation_label` of `review_comments`, or `needs-human`. |
| Removing the label | Does nothing. | Releases the park, once Sortie has seen the label on the issue. |
| Moving the issue | Ends the escalation, as described here. | Releases the park. |

An issue can be both. Releasing its park ends the escalations only when Sortie then runs the issue from a state other than the handoff state.

## Common fields

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `provider` | string | _(none)_ | Turns the kind on and names its forge: `github`, `gitea`, or `gitlab`. Absent or empty leaves the kind off. |
| `max_retries` | integer | `2`, or `1` for `merge_conflicts` | The limit before escalation, [by kind](#limits-by-kind). `review_comments` and `bot_review` do not use it. Must be non-negative. |
| `escalation` | string | `label` | What an escalation does: `label`, `none`, or the deprecated `comment`. See [escalation actions](#escalation-actions). |
| `escalation_label` | string | `needs-human` | The label that `escalation: label` adds to the tracker issue, not to the pull request. |

The fix reactions also share the [`triage` block](#triage-command). Of the fields in the table, `label_commands` takes only `provider`. Every other field is listed under its kind.

An unknown `provider` stops Sortie at startup with exit code `1`. `sortie validate` reports it under `scm_adapter`, and for `ci_failure` also under `ci_provider`.

Without a `provider`, Sortie ignores the fields that only some kinds have, such as `watch_window_ms`. It still checks `max_retries`, `escalation`, `escalation_label`, and `triage`.

### Limits by kind

| Kind | Limit (default) | What counts | Escalates |
| ---- | --------------- | ----------- | --------- |
| `ci_failure` | `max_retries` (`2`) | Fix runs queued. | When another fix is due. At `0`, on the first failure. |
| `review_comments` | `max_continuation_turns` (`3`) | Fix runs queued. | When a comment is left that [no run was given](#comments-already-given). |
| `bot_review` | `max_continuation_turns` (`5`) | Fix runs queued. | When such a comment is left on the code. |
| `merge_conflicts` | `max_retries` (`1`) | Rebase runs queued. | When another rebase is due. At `0`, on the first conflict. |
| `auto_merge` | `max_retries` (`2`) | Merge calls made. | After that many calls. At `0`, never because of the count. |
| `merge_completion` | `max_retries` (`2`) | Failed issue moves. | On the failure after that many, by default the third. At `0`, on the first. |

What clears a count is under [retry budgets](#retry-budgets).

### When a change applies

Reaction settings come from `WORKFLOW.md`. No environment variable overrides them.

| Setting | A change applies |
| ------- | ---------------- |
| `provider`, `max_log_lines`, and `triage` of `ci_failure` | At the next restart. |
| Every other field of `ci_failure` | At the next poll tick after the reload. |
| Any field of another kind, and adding or removing its block | At the next restart. |

An invalid `max_retries`, `escalation`, `escalation_label`, or `triage` under any kind rejects the whole reload, and the previous configuration stays in force. So does any invalid field of an active `ci_failure`.

> [!WARNING]
> Removing `ci_failure`, or its `provider`, does not turn it off until the restart. Until then, the next failing check escalates without a fix and without a label.

---

## Triage command

`ci_failure`, `review_comments`, `bot_review`, and `merge_conflicts` accept an optional `triage` block. It names a command that runs in the issue workspace once the reaction has found a new subject and before the reaction dispatches a continuation turn for it. The command answers `handled`, `dispatch-agent`, or `escalate`, so work with a deterministic fix can be resolved without an agent session.

`auto_merge`, `merge_completion`, and `label_commands` do not accept the block. The first two dispatch no agent, so there is nothing for a pre-dispatch gate to gate, and the label commands carry no `escalation` field, so one of the three answers would have nothing to apply. A `triage` block under any of them, or under any other key of `reactions`, is a configuration error.

| Field        | Type    | Default   | Description                                                                                     |
| ------------ | ------- | --------- | ------------------------------------------------------------------------------------------------- |
| `script`     | string  | _(required)_ | Shell script body, run the same way a workspace hook is. Must be a non-blank string.          |
| `timeout_ms` | integer | `60000`   | Bounds one run. Must be between `1` and `600000`. The ceiling sits below the shortest default `watch_window_ms`, so an entry whose command hangs still ages out. |

Both fields are read once when the orchestrator starts, `ci_failure` included, so an edit to either takes effect on the next restart rather than on a dynamic reload.

```yaml
reactions:
  merge_conflicts:
    provider: github
    max_retries: 1
    escalation: label
    escalation_label: needs-human
    triage:
      script: |
        ./scripts/merge-conflict-triage.sh
      timeout_ms: 120000
```

### Execution environment

The command runs with the per-issue workspace directory as its working directory, through the same machinery as a [workspace hook](/guides/setup-workspace-hooks/): `sh -c` on POSIX and `cmd.exe /C` on Windows, the same restricted environment, and the same 8 KiB captured output tail. It receives the variables every hook receives, the [dispatch rule variables](/reference/environment/#dispatch-rule-variables) of the run the reaction follows, and the [triage command variables](/reference/environment/#reaction-triage-command-variables). See the [hook subprocess environment](/reference/environment/#hook-subprocess-environment) for the allowlist.

Sortie terminates every process still in the command's process group whenever the command ends: on a timeout, on a superseding fingerprint, when the episode ends, when Sortie shuts down, or when the command exits on its own with any status. A command that exits on its own and leaves such a process behind logs one INFO record, `leftover processes terminated after the command exited`, carrying `reaction_kind`. See [hook process lifetime](/reference/workflow-config/#hook-process-lifetime) for the routes a process meant to outlive the command can use instead.

Sortie never creates the workspace directory for a triage run. A directory that is absent, or a path that is not a directory, ends the run before any subprocess starts, and the reaction dispatches exactly as it would with no block.

### Input document

`SORTIE_REACTION_INPUT` names a JSON file describing the subject. Both that file and the result file live in a temporary directory created for the run and removed when it returns, outside the workspace, so a stale answer from an earlier run cannot be read as this one's and externally authored text stays out of the tree the agent reads. Review comment bodies, check names, and branch names reach the command only inside this document, never through an environment variable or a shell word.

```json
{
  "schema_version": 1,
  "reaction_kind": "merge-conflict",
  "issue": { "id": "10432", "identifier": "MT-649", "display_id": "MT-649" },
  "attempt": 3,
  "workspace": "/var/sortie/workspaces/MT-649",
  "fingerprint": "9f2c7d1a4b6e08c3f5a2d9b7e14c6083a5d2f9b1c7e340a86d5b2f9c1e7a4308",
  "attempts_used": 0,
  "max_attempts": 1,
  "subject": {
    "pr_number": 128,
    "branch": "sortie/MT-649",
    "head_sha": "5c1f0b7a9d3e46281af7c40b9e2d6538ca10b7f4",
    "base": "main"
  }
}
```

| Key              | Type    | Value                                                                                                  |
| ---------------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `schema_version` | integer | Version of this document's shape. `1` today. |
| `reaction_kind`  | string  | Runtime kind of the reaction: `ci`, `review`, `bot-review`, or `merge-conflict`. Same value as `SORTIE_REACTION_KIND`. |
| `issue`          | object  | `id`, `identifier`, and `display_id` for the tracker issue. |
| `attempt`        | integer | The issue's run attempt number, the same value as `SORTIE_ATTEMPT`. |
| `workspace`      | string  | Absolute path to the per-issue workspace, the same value as `SORTIE_WORKSPACE`. |
| `fingerprint`    | string  | The value this kind stores for the current subject. See [what counts as new](#what-counts-as-new). |
| `attempts_used`  | integer | The kind's attempt counter for this issue at the moment the run starts. |
| `max_attempts`   | integer | The kind's budget field: `max_continuation_turns` for `review_comments` and `bot_review`, `max_retries` for `ci_failure` and `merge_conflicts`. |
| `subject`        | object or array | The same value the continuation prompt template receives for this kind, so the command sees what the agent would have seen. |

`subject` is the `.ci_failure` map for `ci`, an array of `.review_comments` maps for `review`, an array of `.bot_review_comments` maps for `bot-review`, and the `.merge_conflict` map for `merge-conflict`. The [continuation context variables](/reference/workflow-config/#ci_failure) describe each of them.

### Result document

The command writes one JSON object to the path in `SORTIE_REACTION_RESULT`. The file does not exist when the command starts. Unknown keys are ignored, so a later field cannot break a script written today.

```json
{ "disposition": "handled" }
```

| Disposition      | Effect                                                                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `handled`        | The command resolved the subject. Sortie marks the reaction fingerprint dispatched and keeps watching, spending no attempt, scheduling no continuation, and writing nothing to the tracker. |
| `dispatch-agent` | The reaction proceeds to the continuation turn it would have scheduled anyway. Every counter, fingerprint, and entry is left as it would have been with no `triage` block. |
| `escalate`       | Sortie applies the kind's configured `escalation` immediately, with no attempt spent. A comment on the issue, from `escalation: comment` or from a `tracker_comment` subscription to the escalation event, carries copy naming the triage command as the reason rather than an exhausted budget. |

A `handled` answer marks the subject dispatched in the same durable row the reaction's own deduplication uses, so the reaction takes no further action on it until the fingerprint moves. Within the episode, a pass that recomputes an already-answered fingerprint replays the stored answer instead of running the command again, and a replayed `escalate` posts no second escalation.

Sortie also records every answer it applies, once per run, against the reaction kind and the subject the command answered. Sortie never replays a recorded answer; it only reads the record back to show what the newest answer for a subject was. A `bot_review` subject whose newest answer is `handled` reads as handled on the [issue page](/reference/dashboard/#issue-page), on [Pipeline](/reference/dashboard/#pipeline), and in the issue's status sentence, also after a restart, until the bot review's comments change. The `handled` member of the pending reaction's [`last_check`](/reference/http-api/#field-notes) serves the same fact.

### Fallback to `dispatch-agent`

Exit status 0 together with a result file naming one of the three dispositions is the only path to an answer other than `dispatch-agent`. Every other outcome writes one warning record naming the reason and falls back to `dispatch-agent`:

- The workspace directory is absent, or the path is not a directory.
- The subprocess fails to start.
- The command exceeds `timeout_ms`.
- The command exits non-zero. A non-zero exit is never honored, even when the result file holds a valid answer.
- The result file is missing, larger than 64 KiB, unreadable, or not valid JSON.
- `disposition` holds a value other than the three above.

A broken script therefore costs one warning record and one agent turn. It cannot strand a reaction.

### Timing and concurrency

The command runs off the reconcile pass. The pass that starts it re-enqueues its entry and makes no further provider call for that subject, and a later pass reads the answer, so a reaction carrying a `triage` block acts no sooner than one of that kind's `poll_interval_ms` after the subject is first seen. For `ci_failure`, which has no `poll_interval_ms`, the wait is the pending backoff already in force.

Runs in flight are capped at `agent.max_concurrent_agents`, and never below `1`, across every issue and kind. The cap adds to agent concurrency rather than sharing slots with it, so a host configured for four agents can run four agent processes and four triage commands at once. An entry that finds the cap reached starts nothing and is reconsidered on the next tick. Unlike the `triage` block itself, the cap follows a reloaded `agent.max_concurrent_agents`.

A run is killed, with its whole process group, when `timeout_ms` elapses, when a pass computes a different fingerprint for the subject, when the episode the run belongs to ends, and when the process shuts down. In each of those cases a fresh run follows for the next subject Sortie sees, so the same command can be invoked more than once for work it has already done.

A run in flight at restart is lost, and the subject is triaged again from scratch. The answers Sortie applied before the restart stay recorded, but a recorded answer is never replayed: a subject whose deduplication mark never landed is triaged again.

`review_comments` and `bot_review` test their continuation-turn cap before the command runs, so a subject arriving on a spent budget never invokes it: the reaction escalates when the subject carries a new comment (see [retry budgets](#retry-budgets)) and otherwise keeps polling. A set whose comments were all given to earlier runs never invokes it either, whatever the budget. `ci_failure` and `merge_conflicts` test their retry budget after, so the command runs first and the budget escalation follows only on a `dispatch-agent` answer.

---

## Normalized mergeability states

`merge_conflicts` and `auto_merge` both gate on a normalized mergeability classification rather than on a forge field. Each SCM adapter maps its own platform's mergeability signal onto these five values, and the reaction machinery reads only the normalized result.

| State      | Meaning                                                                                    |
| ---------- | ------------------------------------------------------------------------------------------ |
| `clean`    | Every required check passes and the pull request is ready to merge.                         |
| `unstable` | The pull request is mergeable, but some non-required checks are failing.                    |
| `blocked`  | A protection rule prevents the merge, such as a missing review, a stale base, or a draft.   |
| `dirty`    | The pull request has merge conflicts against its base.                                      |
| `unknown`  | No usable classification is available yet. Every consumer defers and re-reads on the next poll. |

No adapter is obliged to produce every state, and two of them do not. Which platform signal yields which state is documented per forge: [GitHub adapter reference](/reference/adapter-github/#mergeability), [Gitea adapter reference](/reference/adapter-gitea/#mergeability), and [GitLab adapter reference](/reference/adapter-gitlab/#mergeability).

| Provider | States it can report                               |
| -------- | -------------------------------------------------- |
| `github` | `clean`, `unstable`, `blocked`, `dirty`, `unknown` |
| `gitea`  | `clean`, `blocked`, `unknown`                      |
| `gitlab` | `clean`, `blocked`, `dirty`, `unknown`             |

`merge_conflicts` starts a rebase only on `dirty`, so it works on `github` and `gitlab` and never on `gitea`. `auto_merge` merges on `clean` or `unstable`. Only `github` reports `unstable`, so on `gitea` and `gitlab` the state must be `clean`.

---

## Reaction kinds

### `reactions.ci_failure`

Reads the CI status of the pull request's head commit and starts a fix run when a check fails.

**Fields** (beyond the [common fields](#common-fields)):

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `max_log_lines` | integer | `50` | Most log lines in the [failure excerpt](#failure-excerpt) of the prompt. `0` leaves the excerpt out. Must be non-negative. |
| `watch_window_ms` | integer | `86400000` | How long the watch goes on without a new head commit (twenty-four hours by default). `0` removes the bound. See [watch window](#watch-window). |
| `hold_handoff` | boolean | `false` | Holds the handoff until the pull request's checks finish. See [handoff hold](#handoff-hold). |
| `hold_timeout_ms` | integer | `7200000` | How long a handoff is held (two hours by default). See [time limit](#time-limit). |
| `ignore_checks` | list of strings | _(empty)_ | Checks that neither hold a handoff nor start a fix. Names match exactly, including case. `auto_merge` does not use the list. |

**Activation:** `provider` alone turns the kind on. It must match the `provider` of every other active SCM reaction (see [validation rules](#validation-rules)).

The agent or an `after_run` hook must write `pr_number` (above zero), `owner`, `repo`, and `branch` to `.sortie/scm.json` in the workspace. Without them Sortie starts no watch. When `branch` is there and another of them is missing, it logs the debug line `ci watch not seeded: workspace metadata missing pull request identity`. Sortie reads the checks of that `owner` and `repo`, not of `tracker.project`.

**Behavior:** each check at the [check interval](#check-intervals) ends in one of these results:

| CI status | When | Effect |
| --------- | ---- | ------ |
| Failing | A check concluded `failure` or `timed_out`. | A fix run starts. When `max_retries` fixes are used up, the reaction escalates instead. |
| Pending | No check failed, and one is unfinished or `cancelled`, or the commit has no checks. | None. |
| Passing | Every check finished, and none failed or was `cancelled`. | The attempt counter returns to zero, and a [standing escalation ends](#how-a-standing-escalation-ends), except after `commit_missing`. The watch goes on. |

With `hold_handoff` on, [other rules](#which-checks-count) decide. While the handoff is held, any failed check starts a fix. After the handoff, only a failed required check does. How a forge's own results map to these conclusions is in the [GitHub](/reference/adapter-github/#ci-status-provider), [GitLab](/reference/adapter-gitlab/#ci-status-provider), and [Gitea](/reference/adapter-gitea/#ci-status-provider) adapter references.

The prompt of the fix run gets the checks in the [`.ci_failure` template variable](/reference/workflow-config/#ci_failure).

**Count of fixes:** a new head commit ends a standing escalation, but normally keeps the count. The count starts again only when Sortie can tell that the commit is not its own work. For that, it must have seen the previous head commit arrive during this watch, no run of the issue may have finished since, and none may be active or queued.

After a fix run that pushed nothing, the next commit therefore keeps the count, also when a person pushed it, unless Sortie restarted during the escalation. During a handoff hold the count never starts again on a new commit.

Each fix, and each escalation on an exhausted budget outside a handoff hold, adds a `ci_failed` run that [counts against `agent.max_sessions`](#failing-checks-and-agentmax_sessions). A triage escalation adds none, and neither do later checks of an escalated commit, which also keep its `escalated_at`.

**End of the watch:** the watch ends when one of these happens:

- The pull request is merged, or the forge no longer has it.
- The pull request is closed without a merge, unless a `pull_request_closed` escalation stands.
- The watch window elapses. It does not end a watch with a standing escalation.
- A [hold](#held-fix-reactions) outlasts `workspace.retention_days`.
- The issue becomes terminal.

A new watch begins when a [CI fix run ends](#fix-runs-and-the-watch), when another run of the issue exits normally, or at [startup recovery](/guides/resume-sessions-across-restarts/#what-happens-to-handoff-stage-prs).

**Example:**

```yaml
reactions:
  ci_failure:
    provider: github
    max_retries: 2
    max_log_lines: 50
    watch_window_ms: 86400000   # optional; shown at its default (24h)
    escalation: label
    escalation_label: needs-human
```

#### Failure excerpt

`.ci_failure.log_excerpt` holds the output of the failing step, taken from the first failing check that has a job log. On GitHub that is a GitHub Actions job, and on GitLab a pipeline job. With `hold_handoff` on, required checks come first.

The excerpt is empty when `max_log_lines` is `0`, when no failing check has a job log, or when the log is empty or cannot be read. The fix run starts all the same.

An excerpt from a job log opens with a `[sortie]` line that says what follows. `<name>` is the name of the step on GitHub and of the runner stage on GitLab.

| Opening line | Case |
| --- | --- |
| `[sortie] Output of the failing step "<name>"; output from the rest of the job is left out.` | The step was found. |
| `[sortie] Output of the failing step "<name>", mixed with output from steps that ran at the same time; output from the rest of the job is left out.` | The step was found, and the lines of parallel steps are mixed in. GitHub only. |
| `[sortie] The failing step could not be located, so these are the last lines of the job log.` | The step was not found. |
| `[sortie] The failing step could not be located and the job log was not read to its end, so these are the last lines that were read.` | The step was not found, and the read stopped before the end of the log. |

A step longer than `max_log_lines` is shortened:

- Its opening lines, which carry the command, come first. They take at most one fifth of `max_log_lines`, rounded down, so a value below `5` shows none.
- Its last lines fill the rest. A step that ran at the same time as others has no opening lines and shows only these.
- `[sortie] N lines omitted.` or `[sortie] 1 line omitted.` replaces each part left out, at most twice.

`max_log_lines` does not count the `[sortie]` lines, so an excerpt has at most three lines more.

Before counting, Sortie removes escape sequences, control characters, and trailing spaces and tabs, and drops lines that are then empty. A line over 4096 bytes is cut and ends with `[sortie: line cut]`. Sortie reads at most 16 MiB of a log.

On Gitea, the excerpt is the description of the first failing status and its target URL on the next line, or the URL alone. It keeps the last `max_log_lines` lines and has no opening line.

[Configure CI feedback](/guides/configure-ci-feedback/#what-the-agent-sees) shows an example of what the agent receives.

### `reactions.review_comments`

Polls review comments left by human reviewers who have requested changes on Sortie-created PRs and dispatches a continuation turn so the agent can address the feedback. Each forge spells the changes-requested state differently, and each adapter selects against its own platform's spelling. This kind reads review state only; it does not create PRs, approve reviews, or resolve comments.

Bot-authored comments are excluded when the forge marks their author as a bot account. The `gitea` provider carries no such marker, so nothing is excluded there and a bot's changes-requested review reaches this kind alongside the human ones; see the [Gitea adapter reference](/reference/adapter-gitea/#bot-classification).

**Fields** (beyond the common fields):

| Field                    | Type    | Default  | Description                                                                                |
| ------------------------ | ------- | -------- | ------------------------------------------------------------------------------------------ |
| `poll_interval_ms`       | integer | `120000` | Minimum interval between review API polls per issue. Minimum: `30000`.                     |
| `debounce_ms`            | integer | `60000`  | Wait after the newest detected comment before dispatching. Must be non-negative.           |
| `max_continuation_turns` | integer | `3`      | Hard cap on review-triggered continuations per PR. Must be positive.                       |
| `watch_window_ms`        | integer | `1800000` | Milliseconds a pending entry is kept (thirty minutes by default), measured from the entry's latest [watch restart](#retry-budgets), or from its creation when it has had none. Must be non-negative and must not exceed `9223372036854` (about 292 years). `0` removes the bound. A standing escalation is never aged out, and neither is an entry [waiting on a required approval](#waiting-on-a-required-approval). |

**Activation:** active when `provider` names a registered SCM adapter. Pull requests are watched for review comments only while this block is present; another reaction kind alone does not start review polling. The agent or an `after_run` hook must write `pr_number` (positive integer), `owner`, `repo`, and `branch` (all non-empty) to `.sortie/scm.json` in the workspace. When any field is missing or zero, review polling is skipped for that workspace with no error.

**Behavior:** comments newer than `debounce_ms` defer dispatch until the reviewer's batch settles. The fingerprint is the SHA-256 of the sorted actionable comment IDs, which can include [outdated comments](#outdated-comments); a continuation starts only when the set holds a comment no earlier run was given (see [comments already given](#comments-already-given)). Dispatch injects the comments through the `.review_comments` template variable (a list of maps with keys `id`, `file`, `start_line`, `end_line`, `reviewer`, `body`, `outdated`).

Escalation fires when the attempt counter has reached `max_continuation_turns` and the pull request holds a comment that no earlier run was given; see [retry budgets](#retry-budgets). The entry then stays pending under a [standing escalation](#standing-escalations) and ends it when the review is resolved, as described there. See the [`.review_comments` template variable](/reference/workflow-config/#review_comments) for its schema.

**Example:**

```yaml
reactions:
  review_comments:
    provider: github
    escalation: label
    escalation_label: needs-human
    poll_interval_ms: 120000
    debounce_ms: 60000
    max_continuation_turns: 3
```

#### Waiting on a required approval

A `review_comments` entry is waiting on approval when a check finds no comment to answer and the forge reports that an approval the branch rules require is still missing. This is the state of a pull request that passed its checks and waits only for a person to approve it, as in a workflow that leaves the merge to people.

Each provider reports the missing approval from its own data:

| Provider | Reports a missing required approval when |
| -------- | ---------------------------------------- |
| `github` | GitHub's review decision for the pull request is `REVIEW_REQUIRED`. |
| `gitlab` | The merge request's approvals payload reports approvals left above zero. GitLab Community Edition omits that field, so a `gitlab` pull request there never waits on approval. |
| `gitea` | The base branch protection requires more approvals than the pull request holds. Only official approvals count, each reviewer counts by their latest review, and a dismissed review does not count. A base branch whose protection cannot be read (HTTP 404) requires none. |

A reviewer who is requested or assigned but not required by a rule does not put the entry in this state, and neither does a standing request for changes: its comments are answered under the usual rules.

While the entry waits on approval:

- `watch_window_ms` does not drop it. The window still applies to a check that has not recorded the wait: an entry whose window elapsed before a check found the approval missing is dropped as usual.
- Every check reads the pull request, its review comments, and the review decision at `poll_interval_ms`, for as long as the approval takes. A longer `poll_interval_ms` lowers the forge API cost.
- A check that cannot read the review decision keeps the previous reading.

The wait ends at the first check that finds any of these:

- The pull request merged, closed, or no longer exists. The entry is dropped and an info line is logged.
- The forge no longer reports the approval missing. The entry follows `watch_window_ms` again, and is dropped at that check when the window has already elapsed.
- A comment to answer. The entry handles it as it does any comment, except that a window that has already elapsed drops the entry instead, with the usual warning and no dispatch.

The tracker issue reaching a terminal state also ends the entry, as it does for every kind.

An operator sees the wait on the dashboard as the "waiting on approval" reading of the Human review station (see [status word and mark](/reference/dashboard/#status-word-and-mark)), and in the [HTTP API](/reference/http-api/#field-notes) as `last_check.awaiting_approval` on the `review` row of `pending_reactions`, with `watch_ends_at` `null` and a `status_text` of `Waiting on approval of #<number>`.

### `reactions.bot_review`

Reads the comments of automated review tools, such as linters, security scanners, and AI reviewers, and starts a fix run for them. Comments of people who request changes belong to [`review_comments`](#reactionsreview_comments). The runtime kind is `bot-review`.

**Fields** (beyond the [common fields](#common-fields)):

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `poll_interval_ms` | integer | `60000` | Shortest time between checks of an issue. Minimum: `30000`. |
| `max_continuation_turns` | integer | `5` | Fix runs per issue before escalation. Must be positive. [Retry budgets](#retry-budgets) lists what clears the count. |
| `bot_usernames` | list of strings | _(empty)_ | Logins to treat as bots, in addition to the accounts the forge marks as bots. Case does not matter. |
| `watch_window_ms` | integer | `1800000` | How long the watch goes on (thirty minutes by default). `0` removes the bound. See [watch window](#watch-window). |

**Activation:** `provider` alone turns the kind on. The agent or an `after_run` hook must write `pr_number` (above zero), `owner`, `repo`, and `branch` to `.sortie/scm.json` in the workspace. Without them Sortie starts no watch and reports no error.

**Selected comments:** the author decides, not the text or the review state. A comment is selected when the forge marks its author as a bot account or `bot_usernames` names the login. Sortie has no built-in list of bots. While `bot_review` is active, `review_comments` leaves out the logins in `bot_usernames`.

| Provider | Accounts marked as bots | Comments read |
| -------- | ----------------------- | ------------- |
| `github` | Accounts of type `Bot`. | Reviews and their code comments. An ordinary pull request comment is not read. |
| `gitlab` | Accounts with the bot flag. | Every note on the merge request, except system notes. |
| `gitea` | None. | Reviews that are not dismissed, and their code comments. An ordinary pull request comment is not read. |

> [!WARNING]
> On `gitea`, an empty `bot_usernames` selects nothing, and `sortie validate` does not report it. Name every bot account there and restart Sortie, because this block is read only at startup. The bot must comment as part of a review: its ordinary pull request comments are not read. See the [Gitea adapter reference](/reference/adapter-gitea/#bot-classification).

**Behavior:** a fix run starts when the pull request holds a comment that [no run was given](#comments-already-given). There is no `debounce_ms`: Sortie queues the run at the check that finds the comment, unless the kind [waits for another run](#actions-by-kind) or a [hold](#held-fix-reactions), or a triage command runs first. `review_comments` and `bot_review` keep separate counts, but one [waits](#actions-by-kind) while a fix of the other is queued.

The prompt gets the comments in the [`.bot_review_comments` template variable](/reference/workflow-config/#bot_review_comments), which has the same shape as `.review_comments`.

Merging or closing the pull request does not end the watch, unless an escalation stands. The watch ends with `watch_window_ms` or when the issue becomes terminal.

**Escalation:** with `max_continuation_turns` used up, a comment on the code that no run was given escalates. A comment without a file, such as a review summary, [does not](#used-up-budget). When an escalation ends and another set of comments escalates later, the action is applied again. On a long-lived pull request, `escalation: comment` or a `tracker_comment` subscription to `escalation.bot_review` can therefore post many comments, while `label` leaves one label.

The [Prometheus metrics reference](/reference/prometheus-metrics/#counters) lists the counters of this kind.

**Example:**

```yaml
reactions:
  bot_review:
    provider: github
    escalation: label
    escalation_label: needs-human
    poll_interval_ms: 60000
    max_continuation_turns: 5
    bot_usernames:            # only for review tools that comment under a user account, not a bot account
      - example-review-bot
```

### `reactions.merge_conflicts`

Reads whether the pull request conflicts with its base branch and starts a run that rebases and resolves the conflict. The runtime kind is `merge-conflict`, and the template variable is `.merge_conflict`.

**Fields** (beyond the [common fields](#common-fields)):

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `poll_interval_ms` | integer | `60000` | Shortest time between checks of an issue. Minimum: `30000`. |
| `watch_window_ms` | integer | `1800000` | How long the watch goes on (thirty minutes by default). `0` removes the bound. See [watch window](#watch-window). |

`max_retries` defaults to `1` here. `max_retries: 0` does not turn the kind off: it escalates on the first conflict without a rebase.

**Activation:** `provider` alone turns the kind on. The agent or an `after_run` hook must write `pr_number` (above zero), `owner`, `repo`, and `branch` to `.sortie/scm.json` in the workspace. Without them Sortie starts no watch and reports no error.

**Behavior:** the [normalized mergeability state](#normalized-mergeability-states) decides:

| State | Effect |
| ----- | ------ |
| `dirty` | A rebase run starts. When `max_retries` rebases are used up, the reaction escalates instead. |
| `clean`, `unstable`, `blocked` | The attempt counter returns to zero, and a standing escalation ends. |
| `unknown` | None. Sortie logs `merge conflict deferred: mergeability unknown` at debug level and checks again after `poll_interval_ms`. |

The run works in the existing workspace. It gets the base branch that the pull request has at that check, so a retargeted pull request is rebased on its new base. The [`.merge_conflict` template variable](/reference/workflow-config/#merge_conflict) carries it.

A check that finds no conflict does not extend the watch window. By default, a conflict that first appears more than thirty minutes after the watch began, or last restarted, starts nothing. Merging or closing the pull request does not end the watch, unless an escalation stands.

> [!WARNING]
> On `gitea`, this kind never starts a rebase. Gitea does not report conflicts, so a conflicted pull request reads `unknown` until `watch_window_ms` ends the watch with a warning in the log, no label, and no comment. `sortie validate` does not report it. Conflicts on Gitea need a person. See the [Gitea adapter reference](/reference/adapter-gitea/#mergeability).

**What uses up a try:** every rebase run that starts uses one, unless it stops `blocked`. That includes a run that:

- Resolved the conflict. If the pull request conflicts again before a check reads it without a conflict, the count goes on. By default that second conflict escalates, so a busy base branch can need a higher `max_retries`.
- Was cut off because someone moved the issue. At `max_retries: 1`, an issue that returns to `tracker.handoff_state` with the conflict still there is escalated.

A new head commit that still conflicts keeps the count, also when a person pushed it. The exception is a push after a `budget_exhausted` escalation, while no run of the issue is active or queued and none has finished since. It starts the count again, also after a restart.

The [Prometheus metrics reference](/reference/prometheus-metrics/#counters) lists the counters of this kind.

**Example:**

```yaml
reactions:
  merge_conflicts:
    provider: github
    max_retries: 1
    escalation: label
    escalation_label: needs-human
    poll_interval_ms: 60000
```

### `reactions.auto_merge`

Polls merge preconditions on Sortie-created PRs and merges directly through the SCM adapter once they hold. Auto-merge is off by default and activates only when `provider` is set. There is no separate `enabled` flag; the presence of `provider` is the activation key, matching the other reaction kinds. The runtime and persisted kind value for this reaction is `merge`, not `auto_merge`.

**Fields** (beyond the common fields):

| Field              | Type    | Default  | Description                                                                                          |
| ------------------ | ------- | -------- | ---------------------------------------------------------------------------------------------------- |
| `strategy`         | string  | `squash` | Merge strategy. One of `merge`, `squash`, or `rebase`.                                               |
| `require_ci`       | boolean | `true`   | When `true`, every CI check must pass before the merge. When `false`, CI is advisory only.           |
| `delete_branch`    | boolean | `true`   | When `true`, the PR head branch is deleted after a successful merge. A delete failure does not roll back the merge. |
| `poll_interval_ms` | integer | `60000`  | Minimum interval between precondition checks per issue. Minimum: `30000`.                            |
| `watch_window_ms`  | integer | `1800000` | Milliseconds a pending entry is kept (thirty minutes by default), measured from the entry's latest [watch restart](#retry-budgets), or from its creation when it has had none. Must be non-negative and must not exceed `9223372036854` (about 292 years). `0` removes the bound. A standing escalation is never aged out. |

**Activation:** active when `provider` names a registered SCM adapter. The agent or an `after_run` hook must write `pr_number`, `owner`, `repo`, and `branch` (all non-empty) to `.sortie/scm.json`.

`provider` must match the provider named by every other active SCM reaction; a mismatch or an unknown provider fails startup, and `sortie validate` reports the mismatch offline under the `reactions.scm_provider_conflict` check. At startup the orchestrator runs a one-shot token-scope preflight through the SCM adapter, asking whether the credential can reach the merge endpoint and, when `delete_branch` is `true`, the branch-delete endpoint.

The scope names and how much an adapter can verify differ by forge; see the [GitHub adapter reference](/reference/adapter-github/), the [Gitea adapter reference](/reference/adapter-gitea/#token-scope-for-merge-and-branch-operations), and the [GitLab adapter reference](/reference/adapter-gitlab/#token-scope-for-the-write-path).

An auth-class scope failure disables auto-merge for the process lifetime; a transport-class failure schedules one retry on the next tick before disabling. An adapter that cannot read the credential's scopes fails open, so auto-merge proceeds and a real gap surfaces instead as an auth failure on the first merge attempt.

**Merge preconditions:** the orchestrator merges only when all of the following hold. While any is unmet, the entry re-enqueues at the poll interval.

| Precondition   | Requirement for merge                                                              |
| -------------- | ---------------------------------------------------------------------------------- |
| Ownership      | The PR is Sortie-created, identified by `.sortie/scm.json`.                         |
| Draft state    | The PR is not a draft.                                                              |
| Mergeability   | The [normalized mergeability state](#normalized-mergeability-states) is `clean` or `unstable`. |
| Review         | The review decision is `APPROVED`, or reviews are not required (`NOT_REQUIRED`).    |
| CI             | The CI conclusion is `success` when `require_ci` is `true`; ignored when `false`.   |
| Agent          | With `tracker.handoff_state` set, no run of the issue that can push is active. A label review run does not count. |

Only `github` reports `unstable`, so on `gitea` and `gitlab` the state must be `clean`. An `unstable` state also does not decide the merge on its own: the CI precondition is evaluated separately from mergeability, so `require_ci: true` can still hold a merge that `unstable` let past. An `unknown` state defers the entry rather than failing it, and on `gitea` that is where a merge conflict lands as well.

**Behavior:** a read that finds the pull request already merged, whoever merged it, ends the watch at once: the entry is dropped without waiting for `watch_window_ms`, and the attempt counter and fingerprint are cleared. Sortie records the merge as the issue's [outcome](/reference/http-api/#issue-outcome). The drop posts no tracker comment and deletes no branch.

For a pull request not yet merged, the merge fingerprint is the SHA-256 of the PR head SHA combined with the review decision, and it is marked only after a successful merge. A failed merge call is therefore tried again on the same commit, up to the [limit](#limits-by-kind). The merge call is made with the expected head SHA to close the time-of-check to time-of-use window between the precondition read and the merge.

A rejection from the merge endpoint sends the adapter back to re-read the pull request, and only a re-read confirming the pull request merged is dispatched as success. No adapter matches the provider's rejection wording, so a reworded response does not change the outcome.

Escalation fires when the attempt counter reaches `max_retries`, but only when `max_retries` is greater than zero: a `max_retries` of `0` disables the count-based check instead of making it immediate. The entry then stays pending under a [standing escalation](#standing-escalations): it makes no further merge call and applies no second action, and it ends when the pull request merges, closes, or no longer exists, or on the other facts under [how a standing escalation ends](#how-a-standing-escalation-ends).

Without an escalation, the pending reaction expires after `watch_window_ms`, thirty minutes by default, configurable up to `9223372036854` milliseconds or removed with `0`. The time counts from the entry's latest [watch restart](#retry-budgets), or from its creation when it has had none. When the window elapses, the orchestrator drops the entry and logs a warning rather than escalating, so the reaction goes silent with no tracker-visible signal.

The window never drops an escalated entry, and an escalated entry keeps reading the pull request after the auto-merge preflight has failed.

An authentication-class or payload-class merge error still escalates immediately regardless of the budget, with the trigger `refused`.

**Safety:** auto-merge acts on Sortie-created PRs only and never merges a draft. The merge is performed directly rather than through an agent turn.

> [!WARNING]
> A merge is irreversible. Sortie does not roll back on tail-step failures such as branch deletion or the confirmation comment. Auto-merge stays off unless `reactions.auto_merge.provider` is set, and enabling it is a conscious opt-in.

**Example** (conservative opt-in):

```yaml
reactions:
  review_comments:
    provider: github          # SCM provider; must match auto_merge below
  auto_merge:
    provider: github          # activates auto-merge; no separate "enabled" flag
    strategy: squash          # squash | merge | rebase
    require_ci: true          # never merge on failing or pending CI
    delete_branch: true       # remove the head branch after a successful merge
    max_retries: 2            # merge attempts before escalation
    escalation: none          # no label; a tracker_comment entry listing escalation.auto_merge posts the comment
    poll_interval_ms: 60000   # 60s between precondition checks
```

### `reactions.merge_completion`

Moves the tracker issue to one configured terminal state after its pull request is merged. It writes only to the tracker: it does not merge, push, or start a run. The runtime kind is `merge-completion`.

The merge can come from a person, a forge automation, or [`auto_merge`](#reactionsauto_merge), which does not have to be configured. An issue without a pull request, or whose pull request is closed without a merge, stays in the handoff state.

**Fields** (beyond the [common fields](#common-fields)):

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `target_state` | string | _(required)_ | The state the issue moves to, passed to the tracker as written. Sortie does not derive it from `tracker.terminal_states`. |
| `poll_interval_ms` | integer | `60000` | Shortest time between checks of an issue. Minimum: `30000`. A lower value is an error and is not raised to the minimum. |

**Activation:** `provider` turns the kind on. Startup then also requires `target_state`, `tracker.handoff_state`, and a `tracker.terminal_states` list written in the front matter. `target_state` must be one of the terminal states and neither the handoff state nor an active state. `sortie validate` reports the first broken rule under `reactions.merge_completion`; see [validation rules](#validation-rules).

The agent or an `after_run` hook must write `pr_number` (above zero), `owner`, and `repo` to `.sortie/scm.json` in the workspace. `branch` is not needed. On GitHub, the token must also reach the GraphQL API, which provides the [merge commit](/reference/adapter-github/#merge-commit-identifier).

> [!WARNING]
> Sortie cannot undo the move, and on GitHub, GitLab, and Gitea trackers a terminal state closes the issue. `sortie validate` accepts any terminal state, so a `target_state` that means "abandoned" closes finished work under the wrong label. Nothing checks the tracker permission in advance. If it is missing, the first move fails with an authentication error and escalates.

**Behavior:** Sortie moves the issue once for each merge commit, also across restarts. A second pull request of the same issue that is merged later moves it once more. While Sortie still has the issue claimed for a run or a retry, the reaction waits with the `wait` value `retry_slot`.

The watch has no time limit. It ends when:

- The issue is moved, becomes terminal, leaves `tracker.handoff_state`, or, while no escalation stands, no longer exists.
- The forge no longer has the pull request.

A pull request closed without a merge does not end it.

**Example:**

```yaml
reactions:
  merge_completion:
    provider: github          # activates the kind; must match other active SCM reactions
    target_state: done        # required; a member of tracker.terminal_states
    poll_interval_ms: 60000   # 60s between merge-state polls; minimum 30000
    max_retries: 2            # retries after a first failed transition, before escalation
    escalation: label         # "label", "none", or deprecated "comment"
    escalation_label: needs-human
```

#### When the move fails

| Failure | What Sortie does |
| ------- | ---------------- |
| Transport error, API error, or an error of unknown type | Tries again with [growing waits](#check-intervals). Escalates when the failures exceed `max_retries`, by default on the third. |
| Authentication error | Escalates at once. |
| Payload error, such as a state the tracker does not accept | Escalates at once. |
| The issue does not exist | Stops without an escalation and logs the warning `merge_completion issue not found, stopping`. |

While the escalation stands, Sortie makes no further call, except [one after a restart](#standing-escalations). A comment on the issue names the number of tries, the target state, the pull request, and the repository.

#### Merged without a merge commit

A forge can report a pull request as merged without naming the merge commit. Sortie does not move the issue then. It waits 30 minutes from the first such check, a time that no setting changes and a restart does not reset. Meanwhile it checks with growing waits, never more often than `poll_interval_ms`, and logs a warning each time. When the commit appears, the issue moves as usual.

After 30 minutes Sortie begins a `missing_merge_commit` [standing escalation](#standing-escalations), logs an error, and keeps checking at `poll_interval_ms`. The issue stays in the handoff state until the forge reports the commit, which ends the escalation and moves the issue, or until a person moves it.

The comment for this escalation names the repository, the pull request, the time waited, the reason, and the target state. If the label cannot be written, or without `escalation: label` the comment, Sortie tries again only after a restart. In rare cases that posts the comment twice.

#### Changes to the tracker states

The fields of this block apply [at the next restart](#when-a-change-applies). `tracker.handoff_state` and `tracker.terminal_states` apply at a reload, but `target_state` is checked against them only at startup and by `sortie validate`.

When a reload takes `target_state` out of `tracker.terminal_states`, Sortie logs one warning with both values. What happens next depends on the tracker:

- **GitHub, GitLab, and Gitea** refuse a target that is no longer an active, terminal, or handoff state, so the next move escalates with the trigger `refused`.
- **Jira and Linear** do not look at these lists, so the move goes on. Sortie does not treat the workspaces of those issues as finished, and so does not remove them for that reason, until `tracker.terminal_states` names the state again.

#### Request cost

For each waiting issue, every `poll_interval_ms`, Sortie makes:

- One pull request read. On GitHub, a merged pull request takes one GraphQL request more.
- One read of the issue state. GitHub and Gitea trackers get one request for each issue, and GitLab gets one for a batch.

Apart from that, Sortie reads the tracker state of every issue with a pending reaction on each poll tick. A move on GitHub, GitLab, or Gitea takes a read of the issue and the requests that change its labels and close it.

When `provider` and `tracker.kind` name the same forge, all these requests use one credential. A longer `poll_interval_ms` lowers the cost when many issues wait.

---

## Handoff hold

With `reactions.ci_failure.hold_handoff: true`, Sortie moves an issue to `tracker.handoff_state` after the checks on its pull request finish, not when the agent's run ends. The run ends and frees its agent slot, the issue stays in its current state, and Sortie dispatches no new run of it until the hold ends. A hold survives a restart. [Wait for CI before review](/guides/wait-for-ci-before-review/) shows how to turn it on, and the [field reference](/reference/workflow-config/#reactionsci_failure) lists the settings.

### When a handoff is held

A run holds the handoff when all of these are true:

- The run would otherwise write `tracker.handoff_state`. It ended normally on an active issue, it was not a label command, it did not stop `blocked`, and its [handoff evidence](/reference/state-machine/#handoff-evidence) permits the write.
- The workspace's `.sortie/scm.json` names the pull request with `pr_number`, `owner`, `repo`, and `branch`.
- A CI status provider and an SCM adapter are configured, and Sortie is not running with [`--once`](/reference/cli/#--once).
- The run makes no [stage hop](/reference/state-machine/#stage-hop).
- The run is not a `no-change-needed` declaration that targets a separate `tracker.no_change_state`.

Otherwise the handoff is written as it is without the setting. A new hold logs `handoff held until the checks finish` and publishes [`handoff.held`](/reference/workflow-config/#event-catalog). A run that could have held and did not, for example because the workspace names no pull request, logs `handoff not held` with a `reason`.

Sortie takes the pushed commit from `sha` in `.sortie/scm.json`, or from the workspace's `HEAD` when `sha` is absent or stale, as after a failed push. A run that pushed nothing leaves the hold waiting on the commit it already expects. A later run of a held issue keeps the hold, even when its file names no pull request.

### While a handoff is held

| Area | Behavior |
| ---- | -------- |
| Tracker | No handoff write and no in-progress write. No `handed_off` outcome or handoff metric is recorded. |
| Dispatch | No new run starts. A queued retry is canceled unless it is a fix or a label command. |
| Failing checks | A CI fix starts within `max_retries`, without moving the issue. Another person's push does not renew that budget. |
| Other reactions | `review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`, and the label commands work as usual, and no [watch window](#retry-budgets) runs out. `merge_completion` starts after the handoff. |
| `no-change-needed` | A run that declares it does not move the issue to `tracker.no_change_state`, because the checks have not passed. |
| Ending without a handoff | A run that stops `blocked` (a label command excepted), an [`agent.max_consecutive_absences`](/reference/workflow-config/#agent) park, or a stage hop ends the hold and writes no handoff. Releasing the park of a held issue also ends it. |

### Which checks count

A hold waits for the checks on the pushed commit, or on a later commit of the pull request.

- The checks the base branch requires decide a pass. When it requires none, or the list cannot be read, every check is required.
- A check named in `ignore_checks` does not count. Naming a required check there does not make the others required.
- A canceled optional check counts as finished.
- A required check that has not reported yet keeps the handoff held.
- A check that failed or timed out starts a CI fix, required or not, while fixes remain. Only a failed required check ends the hold as [needing a person](#how-a-handoff-hold-ends).

What each forge reports as a check, and what it reports as required, is on the adapter pages for [GitHub](/reference/adapter-github/#checks-for-a-handoff-hold), [GitLab](/reference/adapter-gitlab/#checks-for-a-handoff-hold), and [Gitea](/reference/adapter-gitea/#checks-for-a-handoff-hold).

### Time limit

`hold_timeout_ms` (two hours by default) is wall-clock time, downtime included. It starts with the hold and starts again when a CI fix run pushes a new commit. It does not run out while the issue is [parked](/reference/state-machine/#candidate-eligibility). Sortie reads the checks before it applies the limit, and cancels a queued fix run when the limit runs out.

A required check that waits for a person, such as an approval, holds the issue until the limit unless `ignore_checks` names it. An expired forge token ends a hold with `limit_reached`, not `checks_unreadable`.

### How a handoff hold ends

A hold ends by writing `tracker.handoff_state`. It ends with no write when the issue is terminal or deleted, or when [a person moved it](#a-person-moves-the-issue). The reason is served as [`handoff_checks.reason`](/reference/http-api/#handoff-checks).

| Reason | Needs a person | When |
| ------ | -------------- | ---- |
| `passed` | No | Every check finished and none failed. |
| `no_checks` | No | No check reported on the commit, two minutes or more after Sortie first read it and with nothing running or failed on a second read of the forge where Sortie makes one, or when the limit ran out. |
| `optional_not_passed` | No | The required checks passed, and an optional check failed with no fix left or stayed unfinished until the limit. |
| `other_app_failed` | Unless the required checks passed | GitHub, with a token that [cannot read check runs](/reference/adapter-github/#checks-for-a-handoff-hold). The commit's combined state failed and no visible check did. |
| `other_apps_unreadable` | No | GitHub, with the same kind of token. The visible checks passed, or none is visible, and the other checks cannot be read or a required check is not among them. |
| `merged` | No | The pull request was merged. |
| `switched_off` | No | `hold_handoff` was turned off, the CI provider is gone, or Sortie runs with `--once`. Without `tracker.handoff_state`, the hold is dropped and nothing is written. |
| `moved` | No | A person moved the issue to the handoff state first. Sortie also records it for a run dispatched in another state that left a pull request and found the issue already moved there. |
| `limit_reached` | Yes | The checks did not pass, or could not be read, within `hold_timeout_ms`. |
| `fixes_used_up` | Yes | A required check still fails after `max_retries` CI fixes, or on a commit that an earlier fix already answered. |
| `fix_refused` | Yes | A required check fails, and a session, token, or cost limit allows no further CI fix. |
| `triage` | Yes | The [triage command](#triage-command) answered `escalate`. |
| `merge_conflict` | Yes | A merge conflict keeps the checks from starting, two minutes or more after the commit was first read, and no rebase is coming, for example because `merge_conflicts` is not configured or has escalated, or a budget holds the issue. Also when the conflict still stands as the limit runs out with no check reported. |
| `checks_unreadable` | Yes | The forge refused to report the checks twice in a row. |
| `commit_missing` | Yes | The pushed commit did not appear on the pull request within two minutes. |
| `pull_request_closed` | Yes | The pull request was closed without a merge. |

The comment on the issue, and the `handoff_checks` object, carry a sentence for the reason:

| Reason | Sentence |
| ------ | -------- |
| `passed` | Every required check passed on commit {commit}. |
| `no_checks` | No checks reported on commit {commit}. |
| `optional_not_passed` | The required checks passed on commit {commit}. {checks} did not pass. |
| `other_app_failed` | A check of another app failed or was canceled on commit {commit}. This token cannot show which one. |
| `other_apps_unreadable` | The visible checks passed on commit {commit}. This token cannot read the checks of other apps. |
| `merged` | The pull request was merged. |
| `switched_off` | The hold was switched off before the checks finished. |
| `moved` | Someone moved the issue before its checks passed. |
| `limit_reached` | {checks} did not pass within {limit} on commit {commit}. When the last read failed, "The checks could not be read within {limit}." |
| `fixes_used_up` | {checks} did not pass on commit {commit} after {count} CI fixes. |
| `fix_refused` | {checks} did not pass on commit {commit}, and a session, token, or cost limit allows no further CI fix. |
| `triage` | {checks} did not pass on commit {commit}, and the triage command asked for a person. |
| `merge_conflict` | A merge conflict keeps the checks from starting on commit {commit}. |
| `checks_unreadable` | Sortie cannot read the checks of this repository. The token needs {permission}. |
| `commit_missing` | Commit {commit} did not appear on the pull request. |
| `pull_request_closed` | The pull request was closed without a merge. |

`{commit}` is the first seven characters of the commit, `{checks}` names the checks behind the reason or reads "The checks", and `{limit}` reads like `2h`. A reason that needs a person adds "The list of required checks could not be read, so every check counts as required." when that happened.

When a reason needs a person, Sortie does the following once for the hold:

- Adds `escalation_label` under `escalation: label`, unless the issue already carries it.
- Publishes `escalation.ci_failure`.
- Posts a comment that reads `Handed off without passed checks.` followed by the sentence, while `notifications` has no `tracker_comment` entry, whatever `escalation` says. With such an entry, the entry's `events` decide.

If the tracker refuses the handoff write with an authentication or payload error, Sortie does the same, keeps the hold, and retries the write with backoff. The comment then opens with `The tracker refused to move this issue to <state>.` A failed write of any other kind is retried without a notice.

### A person moves the issue

Sortie reads the issue directly before it writes, and does not undo a move.

| Moved to | Effect |
| -------- | ------ |
| The handoff state | The handoff counts as made. No CI fix starts until the pull request's head differs from the run's commit. |
| Another active state | The hold ends, and the watches wait until the next run. |
| A state that is neither active nor the handoff state | The hold and the CI watch end. |

After a move to another active or inactive state, and after a person releases the park of a held issue, the issue has all its `max_retries` CI fixes again. A forge that shows the run's commit late can make a red head look new, and one more CI fix then moves the issue out of the handoff state.

### After the handoff

The CI watch continues. While `hold_handoff` is on, a CI fix or escalation needs a failed required check, so a failed optional check starts none. A reason that needed a person leaves a [standing escalation](#standing-escalations). Once the required checks pass, Sortie removes the label the hold added, unless a park or another escalation of the issue uses the same label, or the reason was `commit_missing` and the passing commit is the one the pull request showed then. This removal also happens after `hold_handoff` is turned off.

A CI fix that starts after the handoff moves the issue as it does without the setting. When the fix run moves the issue back into an active state, through [`tracker.in_progress_state`](/reference/workflow-config/#tracker), its exit holds the handoff again.

### One database

The hold is stored in the database of one Sortie. Another Sortie with its own database on the same project sees a held issue in an active state and starts it. If the database is lost, each held issue that is still eligible costs at least one more run.

---

## Validation rules

`sortie validate` reports a broken rule offline, before dispatch, at `error` severity, which fails validation and exits non-zero. At startup, the process exits `1` before its first poll.

- Reaction kind keys must match `[a-z][a-z0-9_-]*`. Invalid keys are rejected with a configuration error.
- `max_retries` must be non-negative for all kinds.
- `watch_window_ms` must be non-negative and must not exceed `9223372036854` (about 292 years) for `ci_failure`, `review_comments`, `bot_review`, `merge_conflicts`, and `auto_merge`.
- `escalation` must be `label`, `none`, or `comment` for all kinds. `comment` is deprecated.
- `poll_interval_ms` must be at least `30000` for `review_comments`.
- `poll_interval_ms` must be at least `30000` for `auto_merge`.
- `debounce_ms` must be non-negative, and `max_continuation_turns` must be positive, for `review_comments`.
- `poll_interval_ms` must be at least `30000` for `bot_review`.
- `max_continuation_turns` must be positive for `bot_review`.
- `bot_usernames` must be a list of strings for `bot_review`.
- `poll_interval_ms` must be at least `30000` for `merge_conflicts`.
- `strategy` for `auto_merge` must be `merge`, `squash`, or `rebase`.
- `hold_handoff` must be boolean, `hold_timeout_ms` must be an integer from `1` to `9223372036854`, and `ignore_checks` must be a list of non-blank strings, for `ci_failure` with a `provider`. `hold_handoff: true` also requires `tracker.handoff_state`.
- `triage` is accepted only under `ci_failure`, `review_comments`, `bot_review`, and `merge_conflicts`. Under any other key of `reactions`, including `auto_merge`, `merge_completion`, and `label_commands`, it is rejected.
- `triage` must be a map, `triage.script` must be a string that is not blank after trimming, and `triage.timeout_ms` must be an integer between `1` and `600000`.
- `require_ci` and `delete_branch` for `auto_merge` must be boolean.
- Every active SCM reaction must declare the same `provider`. The set spans `ci_failure`, `review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`, `merge_completion`, and the `label_commands` block, and any two of them naming different providers is reported under the `reactions.scm_provider_conflict` check.
- `poll_interval_ms` must be at least `30000` for `merge_completion`.
- `target_state` is required for `merge_completion`. Compared case-insensitively, it must not equal `tracker.handoff_state`, must not be a member of `tracker.active_states`, and must be a member of `tracker.terminal_states`, both as written.
- `tracker.handoff_state` must be non-empty and `tracker.terminal_states` must be written out in front matter whenever `reactions.merge_completion.provider` is set. Each missing field is its own configuration error.

At startup, an invalid field that belongs to `review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`, or `merge_completion` is logged as an error such as `invalid review reaction config`, which names the field. An invalid `ci_failure` field, `max_retries`, `escalation`, or `triage` is printed to stderr instead. See the [CLI reference](/reference/cli/) for the `validate` subcommand.
