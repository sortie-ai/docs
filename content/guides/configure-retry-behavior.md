---
title: "How to Configure Retry Behavior"
linkTitle: "Configure Retry Behavior"
description: "Control how Sortie retries failed agents with session budgets, backoff tuning, stall detection, and timeout settings for production reliability."
author: Sortie AI
date: 2026-03-28
weight: 60
url: /guides/configure-retry-behavior/
---
Make Sortie's retries match your operational needs: cap runaway loops, tune backoff timing, and catch stalled sessions before they waste slots.

## Prerequisites

- A working Sortie setup ([quick start](/getting-started/quick-start/))
- A `WORKFLOW.md` with an `agent` block configured
- Familiarity with running `sortie` and reading its logs

## Stop runaway retries on stuck issues

The most common retry problem: an agent fails on the same issue over and over, burning tokens and slots indefinitely. This happens because `agent.max_sessions` defaults to `0`, which means unlimited.

Set it to a real number:

```yaml
agent:
  kind: claude-code
  max_sessions: 3
```

With `max_sessions: 3`, Sortie runs up to three completed worker sessions for each issue. After the third session finishes without resolving the issue, Sortie releases the claim and the issue stays in its current tracker state for human review.

The distinction between sessions and turns matters here. `max_sessions` counts completed worker sessions (full invocations of the worker loop). `max_turns` (default: `20`) counts turns *within* a single session. A session that fails on turn 2 of 5 still counts as one completed session toward the budget. The two settings multiply to bound worst-case effort:

$$
\text{max\_sessions} \times \text{max\_turns} = \text{maximum total turns per issue}
$$

When the budget is exhausted, you'll see this in the logs:

```
level=WARN msg="effort budget exhausted, blocking re-dispatch" issue_id="PROJ-42" issue_identifier="PROJ-42" reason="session_budget" count=3 max_sessions=3
```

The issue now waits for a person. Its [page on the dashboard](/reference/dashboard/#issue-page) shows what each session did. Fixes for its pull request [wait too](/reference/reactions/#held-fix-reactions).

A second ceiling guards cost rather than attempts. When [`agent.max_tokens`](/reference/workflow-config/#agent) is set, Sortie also sums the tokens consumed across the issue's completed sessions before every re-dispatch and blocks the issue once the sum reaches the budget. The effect at that point is identical to session exhaustion: claim released, retry entry dropped, issue left for human review. [`agent.max_cost_usd`](/reference/workflow-config/#agent) does the same for the issue's estimated cost in dollars.

It differs in one way that matters here: this ceiling does not wait for a session boundary. Reaching it during a session cancels that session, and when that cancellation is what ends the attempt, it is recorded `budget_stopped` with no retry scheduled.

The two ceilings are independent and whichever fills first wins; when one evaluation finds both exhausted, the logged reason names the token budget (`token_budget`). If the token query fails, the pre-dispatch check fails open and dispatch proceeds. For choosing a budget and the cost math, see [how to control agent costs](/guides/control-costs/).

An instance-wide spend ceiling, `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd`, does not count against any issue. While the spend of the day, week, or month is at its ceiling, a retry that comes due is neither dispatched nor dropped: it keeps its attempt number and error, Sortie checks it again every poll interval, and no backoff step or session is spent on the wait. The day starts at 00:00 UTC, the week on Monday at 00:00 UTC, and the month on its 1st at 00:00 UTC; the retry stays held until every window at its ceiling has reset or been raised. See [cap what the whole instance spends](/guides/control-costs/#cap-what-the-whole-instance-spends).

```yaml
agent:
  max_tokens: 1500000
```

When the token ceiling fires:

```
level=WARN msg="token budget exhausted, blocking re-dispatch" issue_id="PROJ-42" issue_identifier="PROJ-42" reason="token_budget" used_tokens=1503417 budget_tokens=1500000 used_sessions=2 budget_sessions=3
```

### Park issues stuck in a loop of empty runs

Sortie distinguishes a run that produced nothing observable in the workspace from a run that failed outright. Under [`tracker.handoff_evidence`](/reference/workflow-config/#tracker) at its default, `observed` (and under `strict`), a run whose workspace shows no evidence of work does not advance the issue. It is retried on the same exponential backoff as an error, not the 1-second continuation delay below. See the [state machine reference](/reference/state-machine/#handoff-evidence) for the full three-verdict rule this follows.

Left alone, an issue stuck in that loop would retry forever. Sortie counts consecutive runs whose handoff was withheld this way and stops once the count reaches a ceiling: [`agent.max_consecutive_absences`](/reference/workflow-config/#agent), which defaults to `3` and is a separate setting from `agent.max_sessions`. Raising or lowering one does not move the other.

Unlike `max_sessions`, `0` does not mean unlimited here: `0` and negative values are rejected as a configuration error, because an unbounded absence sequence is exactly what this ceiling exists to prevent. With the default, an issue that never shows evidence of work gets the initial run plus two retries, then parks on the third absence.

```yaml
agent:
  max_consecutive_absences: 5   # Park after five consecutive absences instead of three
```

Parking:

- attaches an escalation label to the issue
- stops the retry sequence
- releases Sortie's claim on the issue
- holds the issue out of dispatch until you release it

While an issue is parked, for this or any other reason, Sortie starts no CI, review, bot review, or merge conflict fix on its pull request. See [held fix reactions](/reference/reactions/#held-fix-reactions).

The label is [`reactions.review_comments.escalation_label`](/reference/reactions/#reactionsreview_comments), falling back to `needs-human` when that block or value is absent. Only the label's name is borrowed: `reactions.review_comments` does not need to be active for this park to use it, and that reaction's own escalation action plays no part here.

You'll see both steps in the logs:

```
level=WARN msg="handoff withheld by evidence policy" issue_id="PROJ-42" issue_identifier="PROJ-42" policy="observed" verdict="absence of work observed" reason="workspace commit and working tree match the run baseline" turns_completed=2 consecutive_absences=3
level=WARN msg="issue parked" issue_id="PROJ-42" issue_identifier="PROJ-42" reason="handoff_absence" parked_state="In Progress" label="needs-human" consecutive_absences=3 absence_ceiling=3 ceiling_setting="agent.max_consecutive_absences"
```

Release a parked issue with any one of three gestures:

1. Move the issue to a tracker state different from the one it was parked in.
2. Remove the parking label, but only once Sortie has confirmed, on a later fetch, that the label actually reached the tracker. A label you see missing before that confirmation happened releases nothing.
3. Let a later run for the same issue produce a work-observed verdict; the park lifts on its own.

After the first two gestures, answer in an issue comment before you release the issue. Sortie reads the issue's comments when it starts the next run, so a comment written first is in that run's first prompt. The next run continues the agent's earlier session where the agent supports it, and a prompt template can show the agent its own stop statement through `.park`. The third gesture involves no person, so it hands nothing over.

How your answer reaches the run depends on the [comment feed](/reference/workflow-config/#comment_feed):

- **Feed on (the default).** Your answer is an issue comment the agent's conversation has not been given yet, so the run receives it if its author is one the feed delivers, which by default means a person with write access to the project. A template that never mentions comments still shows it, through the block Sortie appends. A template that renders `.park.comments` places it where you chose. See [place issue comments in your prompt](/guides/write-prompt-template/#place-issue-comments-in-your-prompt) and [hand the agent a person's answer after a park](/guides/write-prompt-template/#hand-the-agent-a-persons-answer-after-a-park).
- **Feed off.** `.park.comments` holds the comments written since the parked run sent its last prompt, without the ones Sortie posted, and a template that renders it shows them to the agent. `.issue.comments` holds every comment of the issue on that run, and the agent can read the issue with its tracker tool, but Sortie places nothing in the prompt for a template that renders neither.

The order matters little with the feed on: a comment written after the release is not lost, and reaches the agent at the start of a later turn or in the next run. With the feed off, a comment written after Sortie read the comments for the run is not in `.park.comments`.

To find out which issues are parked right now, read the `parked` list of `GET /api/v1/state`, or ask for one issue with `GET /api/v1/{identifier}`, which answers with `status` `parked`. Both calls take an [API token](/guides/create-api-tokens/#create-a-token). Each entry gives the title, link, reason, and parking label, plus the dispatch rule, agent, and model of the run that led to the park, so you can tell which stage got stuck. See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state).

A review-comment or CI continuation retry is never stopped by this ceiling; it runs on its own retry budget. The consecutive-absence count is neither kept nor consulted when `tracker.handoff_evidence` is `off`.

And a run that ends with no evidence verdict at all, such as an agent that reports itself blocked, leaves the count exactly where it stood: it neither advances it nor resets it. So does a run whose withheld verdict Sortie discarded because the issue had reached a terminal state by the time the outcome was recorded. A finished issue does not move toward the ceiling.

## Tune backoff timing

Sortie uses two different retry strategies depending on what happened, and they fire at different speeds.

### Continuation retries (1-second delay)

When an agent finishes its turns normally but the issue is still in an active tracker state, Sortie treats this as "keep going," not an error. It waits 1 second and dispatches the issue again, resuming the same agent session. This also applies when a handoff transition fails, but not when the handoff is withheld by the evidence policy: that outcome takes the exponential-backoff lane below, covered under [park issues stuck in a loop of empty runs](#park-issues-stuck-in-a-loop-of-empty-runs).

You don't configure this delay. It's fixed at 1,000 ms because the agent succeeded; there's no reason to wait. The issue [keeps its agent slot](/reference/state-machine/#slots-kept-for-retries) through that second, so a waiting issue can't take it.

### Error retries (exponential backoff)

When an agent crashes, times out, or stalls, Sortie backs off exponentially:

| Attempt | Delay | Formula |
|---------|-------|---------|
| 1 | 10 s | `min(10000 × 2⁰, cap)` |
| 2 | 20 s | `min(10000 × 2¹, cap)` |
| 3 | 40 s | `min(10000 × 2², cap)` |
| 4 | 80 s | `min(10000 × 2³, cap)` |
| 5 | 160 s | `min(10000 × 2⁴, cap)` |
| 6+ | capped | `cap` |

The cap is `agent.max_retry_backoff_ms`. Default: `300000` (5 minutes). Lower it if your failures are typically transient and you want faster recovery. Raise it if your tracker rate-limits you or you're paying per API call:

```yaml
agent:
  max_retry_backoff_ms: 120000  # 2 min cap for faster recovery
```

A refusal by the agent provider's usage limit that reports its reset time is the exception: that retry waits for the reset, past this cap. See [wait for a provider usage limit](#wait-for-a-provider-usage-limit).

### Wait for a provider usage limit

When a provider refuses work because the account's usage limit is reached, backing off every few minutes only starts sessions that fail at once. Claude Code, Codex, and the `agent-client-protocol` runtimes whose refusal Sortie recognizes can report when the limit resets, and Sortie waits for that time instead. A refusal with no reset time retries on the exponential backoff above. A conversation that outgrew the model is a [different limit](/guides/troubleshoot-common-failures/#an-issue-is-parked-at-a-model-token-limit).

Nothing needs configuring. When the reported reset is in the future, Sortie:

- holds new sessions of the refused agent kind until the reset, or until one poll interval after it for issues other than the refused one. A refusal for one configured model holds that model alone.
- schedules the refused issue's retry for the reset, or for the end of the ordinary backoff delay when that is later.
- keeps dispatching issues routed to other agent kinds and models.

The wait is capped at 7 days past the moment of the refusal. A refusal that reports no reset time, or one that is already past, takes the ordinary backoff and holds nothing.

A refused run does not use up `agent.max_sessions` when Sortie knows it did no work, and its history status then reads `usage_limited`. Any other refused run counts like a failed session. In particular, a refused Copilot CLI, Gemini CLI, or Kiro CLI run with no token figure counts, because those runtimes can spend without showing it. The [`agent.max_sessions` reference](/reference/workflow-config/#agent) lists the exact conditions.

The hold and the retry survive a restart. The hold lifts early when a run of the same agent kind that started after the hold began ends normally.

```
level=INFO msg="agent kind held by usage limit" agent_kind="claude-code" model_only=false model="" resets_at=2026-10-28T17:00:00Z
level=WARN msg="worker run refused by usage limit, retrying at reset" issue_id="PROJ-42" issue_identifier="PROJ-42" resets_at=2026-10-28T17:00:00Z next_attempt=1 model_only=false
```

To see the wait, open the [Overview](/reference/dashboard/#overview) or read the `held` list of `GET /api/v1/state`: every issue the hold stops appears with the reason `usage_limit` and the reset time. The refused issue sits in the `retrying` list with the trigger `usage_limit`. See the [HTTP API reference](/reference/http-api/#hold-object). To test before the reset whether the limit has reopened, [run the waiting retry now](#run-a-waiting-retry-now).

### A failed launch is retried until you repair the host

A missing agent binary (`agent_not_found`) or an unusable workspace path (`invalid_workspace_cwd`) needs you, but Sortie keeps retrying on the backoff above, so the issue resumes on its own once the host is fixed:

```
level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: agent_not_found: agent command \"claude\" not found: exec: \"claude\": executable file not found in $PATH" next_attempt=1 delay_ms=10000
```

Each failed launch counts toward `agent.max_sessions`, like any failed run. A long outage can spend that budget, and then you have to raise it to get the issue going again. Under `sortie --once`, Sortie releases the issue instead of retrying.

### Errors that stop retries

Retrying does not fix some failures. Sortie schedules nothing after them:

| Error | Meaning | What happens to the issue |
|-------|---------|---------------------------|
| `turn_cancelled` | Sortie cancelled the turn itself, for example because the issue reached a final state or left the active states, a token or money budget was reached, or Sortie is shutting down. A [stalled session](#stall-detection) is cancelled too, but it does get a retry. | Released |
| Tracker auth errors | 401/403 from your tracker | Released |
| `tracker_not_found` | 404: issue or resource doesn't exist | Released |
| `tracker_payload_error` | Malformed tracker response | Released |
| `turn_input_required` | Agent asked for human input | Parked |
| `turn_refused` | The agent runtime declined to continue the turn | Parked |
| `turn_outcome_unknown` | The runtime ended the turn with an outcome Sortie cannot interpret | Parked |
| `turn_token_limit` | The conversation outgrew the model | [Parked](/guides/troubleshoot-common-failures/#an-issue-is-parked-at-a-model-token-limit) |

A released issue that is still in an active state can be picked up again at the next poll tick. A new run at every poll would pay for the same ending again, so the [parked endings](/reference/state-machine/#runs-that-wait-for-a-person) wait for you. Release one the same way as [any park](#park-issues-stuck-in-a-loop-of-empty-runs). A failed fix run for a pull request is different: apart from a token limit, it uses up one of the reaction's tries and parks nothing.

For the full error catalog with every error kind and its retry classification, see the [error reference](/reference/errors/).

## Catch stalled sessions

A stalled session produces no events but holds a concurrency slot. Two timeouts address this.

### Stall detection

`agent.stall_timeout_ms` controls how long Sortie waits before killing a session that has gone silent. Default: `300000` (5 minutes). Set to `0` to disable stall detection entirely.

```yaml
agent:
  stall_timeout_ms: 300000  # kill silent sessions after 5 min
```

Sortie checks for stalls every poll tick. It measures time since the last agent event (or session start, whichever is more recent). If that exceeds `stall_timeout_ms`, the worker is cancelled and an exponential-backoff retry is scheduled. You'll see:

```
level=WARN msg="stall detected, cancelling worker" issue_id="PROJ-42" elapsed_ms=301000 stall_timeout_ms=300000
```

A changed `stall_timeout_ms` takes effect at the next poll tick without a restart, including for sessions already running. Lowering it stops any running session that is already silent for longer than the new value. See the [dynamic reload table](/reference/workflow-config/#dynamic-reload-1).

### Turn timeout

`agent.turn_timeout_ms` is the hard cap on total time for a single agent turn. Default: `3600000` (1 hour). This fires regardless of agent activity. Even a chatty agent gets killed when time's up.

Unlike `stall_timeout_ms`, this bound cannot be turned off. The value must be positive; a non-positive `turn_timeout_ms` stops the workflow from loading.

```yaml
agent:
  turn_timeout_ms: 1800000  # 30 min hard cap
```

Keep `stall_timeout_ms` shorter than `turn_timeout_ms`. Stall detection catches silent failures early; the turn timeout is the backstop for everything else. A practical ratio: 5-minute stall timeout, 30-minute turn timeout.

## Example: production retry config

Here's a conservative configuration that balances reliability with resource efficiency:

```yaml {hl_lines=["4-6","8-10"]}
# WORKFLOW.md: agent block
agent:
  kind: claude-code
  max_turns: 3
  max_sessions: 3
  max_tokens: 1500000
  max_concurrent_agents: 4
  turn_timeout_ms: 1800000      # 30 min per turn
  stall_timeout_ms: 300000       # 5 min stall detection
  max_retry_backoff_ms: 120000   # 2 min max backoff
```

What this means in practice: each issue gets up to 3 sessions. Each session runs up to 3 turns. An issue stops getting new sessions once its sessions have consumed 1.5M tokens in total. Stalled sessions are killed after 5 minutes of silence. Error retries cap at 2 minutes between attempts.

Worst case for a single issue: 3 sessions × 3 turns × 30 minutes = 4.5 hours of compute time, plus retry delays between sessions. In reality, most issues resolve in one session, and failed turns trigger backoff well before hitting the turn timeout.

If a retry fires and every concurrency slot or SSH host is busy, it waits in the queue with the issue's claim and its error reads `no available orchestrator slots` or `no available SSH hosts`. Its attempt number stays where it was, so the wait never stretches toward `agent.max_retry_backoff_ms`: Sortie looks again every `polling.interval_ms`. A free slot goes to these waiting retries, earliest due first, before a poll starts any new issue, as far as `agent.max_concurrent_agents_by_state` allows. They don't wait for the next look when a session ends.

## Run a waiting retry now

A retry waits out its delay, up to `max_retry_backoff_ms`. When the cause is gone before then, for example a rate limit has reset or a tracker outage is over, make the retry due now instead of waiting. Restarting Sortie is not needed.

The requests send an [API token](/guides/create-api-tokens/#create-a-token) from the file `sortie-token`. Its service account needs the role `operator`. A refused call prints its error code and message.

1. List the waiting retries and pick the issue:

   ```bash
   printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
     curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
     jq '.error // (.retrying[] | {issue_identifier, attempt, due_at, error})'
   ```

2. Make its retry due now:

   ```bash
   printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
     curl --fail-with-body -sS -X POST -H @- http://127.0.0.1:7678/api/v1/retries/MT-650/run
   ```

   The `202` response says what happened, for example `Retry 3 of MT-650 is due now.`

3. Confirm that the retry fired:

   ```bash
   grep -e "retry made due on request" -e "retried issue dispatched" sortie.log
   ```

On the dashboard, **Retry now** in the **Retry** panel of the issue page does the same as step 2, for a user with the role `operator` or `admin`.

The request skips one check, and for this one firing: the [usage-limit hold](#wait-for-a-provider-usage-limit), so a retry of a refused issue can start before the reset. Every other check applies. The retry still needs a free agent slot and room in the session and token budgets, and the issue must still be in an active tracker state.

A retry that cannot start is released, or goes back to waiting at the same attempt number, and the usage limit can hold it again. [After Retry now](/reference/state-machine/#operator-requests) says when it is due. Its `error` in the list from step 1 usually says why. A spend ceiling leaves the `error` as it was. A reaction retry the issue's state pauses stays paused, or is dropped once it has been paused for 30 minutes.

If the response is `404` with `retry_not_found`, the issue has no waiting retry: it already ran, or Sortie released it. If it is `403` with `insufficient_role`, the role of the token is lower than `operator`. For the response fields and every status code, see the [HTTP API reference](/reference/http-api/#post-apiv1retriesidentifierrun-run-a-scheduled-retry-now).

## Verify retry behavior

Confirm that your retry settings work.

**Dashboard.** Once you have [set up sign-in](/guides/set-up-sign-in/), which a new installation asks for, the web dashboard lists issues waiting on a retry under the **Retry scheduled** chip with a countdown to the due time, and the **Retry** panel of the issue page gives the attempt and the error. An issue that exhausted its session budget appears as an [attention item](/reference/dashboard/#attention-items), with all its session outcomes on the issue page and in [History](/reference/dashboard/#history).

**Logs.** Search for these key messages:

```bash
# Retry scheduled after error
grep "scheduling retry" sortie.log

# Retry timer fired and dispatched
grep "retried issue dispatched" sortie.log

# Session budget exhausted
grep "effort budget exhausted" sortie.log

# Token budget exhausted
grep "token budget exhausted" sortie.log

# Provider usage limit held an agent kind
grep "agent kind held by usage limit" sortie.log

# Stall killed a session
grep "stall detected" sortie.log

# Handoff withheld because no work was observed
grep "handoff withheld by evidence policy" sortie.log

# Issue parked after repeated absence of work
grep "issue parked" sortie.log
```

**Dry run.** `sortie --dry-run` runs a single poll tick and shows which issues are eligible for dispatch. It doesn't test retry behavior directly (retries happen over multiple ticks), but it confirms your config parses correctly and issues are visible.

## Related reference

For the full state machine and backoff formulas, see the [state machine reference](/reference/state-machine/). For all config field defaults in one place, see the [workflow config reference](/reference/workflow-config/). For budget and cost controls that complement retry settings, see [how to control agent costs](/guides/control-costs/).
