---
title: "Prometheus Metrics"
description: "Complete reference for all Prometheus metrics exposed by Sortie: gauges, counters, histograms, labels, PromQL examples, and Grafana dashboard."
author: Sortie AI
date: 2026-03-26
weight: 60
url: /reference/prometheus-metrics/
---
Sortie exposes a `/metrics` endpoint in Prometheus text exposition format on the same port as the JSON API and web dashboard. The HTTP server starts by default on port `7678`. See [CLI reference](/reference/cli/#--port) for port and host configuration. Whether a scrape needs an API token depends on the state of the installation, as [Who can read the metrics](#who-can-read-the-metrics) describes.

> [!NOTE]
> When the HTTP server is disabled (`--port 0`), the orchestrator uses a no-op metrics implementation. Metrics are not collected internally: they are discarded, not buffered.

## Who can read the metrics

Anyone who can read `/metrics` learns token use, the names of models, agent tools, dispatch rules, and SSH worker hosts, the version of Sortie, and the first 64 characters of each self-review verification command.

The table shows how Sortie answers a scrape that carries no API token. An accepted `Host` is `localhost`, an IP address, a name in [`server.allowed_hosts`](/reference/workflow-config/#server), or the host name of `server.public_url`. See [Host names](/reference/authentication/#host-names) for the full rule.

| State of the installation | Served under | Answer otherwise |
|---|---|---|
| New, sign-in off, set up or not | An accepted `Host` | `403` `host_not_allowed` |
| Upgraded from a version without sign-in, sign-in off, `server.allowed_hosts` not set | Any `Host` | - |
| Upgraded from a version without sign-in, sign-in off, `server.allowed_hosts` set | An accepted `Host` | `403` `host_not_allowed` |
| `server.trust_network: true`, sign-in off | The same as without the key | The same as without the key |
| Sign-in on | Not served without a token | `401` `authentication_required` under any `Host` |
| Sign-in on, `server.metrics_anonymous: true` | An accepted `Host` | `403` `host_not_allowed` |

With sign-in on, `server.trust_network` has no effect on `/metrics` either. While sign-in is off, the rows for that state also hold with `server.metrics_anonymous: true`.

### Scrapes with an API token

This applies to every state in the table, except where [`server.metrics_anonymous` serves the scrape](#scrapes-that-servermetrics_anonymous-serves).

- **Role.** `viewer` is enough. `operator` and `admin` include it. See [Roles](/reference/authentication/#roles).
- **Host.** A valid token is served under any `Host`, listed or not.
- **Invalid token.** A token that is wrong, revoked, or expired, or whose service account or user is disabled, gets `401` `authentication_required`. This holds with sign-in off too, where the same scrape without a token can be served.
- **Plain HTTP.** Sortie refuses a token over plain HTTP with `403` `insecure_transport`, whether the token is valid or not and whether sign-in is on or off. It accepts one over plain HTTP when the `Host` is `localhost` or a loopback address such as `127.0.0.1` and no listed proxy reports another scheme, when a proxy listed in `server.trusted_proxies` reports that the client used HTTPS, or when `server.allow_insecure_transport` is `true`. See [Credentials and HTTPS](/reference/authentication/#credentials-and-https).

A value in the `Authorization` header that does not start with `Bearer sortie_sa_` or `Bearer sortie_pat_`, such as the password of a proxy, is ignored. The scrape is then answered like one without a token. For the format, see [API tokens](/reference/authentication/#api-tokens).

The browser session of a signed-in user also opens `/metrics`.

### Scrapes that `server.metrics_anonymous` serves

While `server.metrics_anonymous` is `true` and the `Host` is accepted, Sortie serves the scrape without reading a token in it, with sign-in on or off. A wrong, revoked, or expired token therefore goes unnoticed, plain HTTP is not refused, and the scrape does not change the last use that `sortie admin token list` shows. A valid token sent this way over plain HTTP can be read on the network path, and it still works on the API.

Under a `Host` that is not accepted, Sortie reads the token and applies the rules for [scrapes with an API token](#scrapes-with-an-api-token). A valid token is served, an invalid one gets `401`, and any token over refused plain HTTP gets `403` `insecure_transport`.

### While the database cannot be read

| Scrape | Answer |
|---|---|
| `server.metrics_anonymous` is `true` and the `Host` is accepted | The metrics |
| No token, sign-in was off when Sortie started, and nobody has tried to turn it on since | The same as with a readable database |
| Any other scrape, with a token or without one | `503` `authentication_unavailable` |

A malformed token that starts with `sortie_sa_` or `sortie_pat_` still gets `401`, and a token over refused plain HTTP still gets `403`, because Sortie refuses both without the database.

See [HTTP API errors](/reference/errors/#http-api-errors) for the remedy of each code, and [Monitor with Prometheus](/guides/monitor-with-prometheus/) for the scrape configuration of each case.

## Gauges

Point-in-time values. Sortie updates these after every state mutation: dispatch, worker exit, retry, reconciliation.

| Name | Labels | Description | Producing layer |
|---|---|---|---|
| `sortie_sessions_running` | - | Currently running agent sessions. | Coordination |
| `sortie_sessions_retrying` | - | Issues awaiting retry. Includes error retries, continuation retries, and stall retries sitting in the timer queue. | Coordination |
| `sortie_slots_available` | - | Remaining dispatch slots: `max_concurrent_agents - running`. Reaches 0 when the orchestrator is at capacity. | Coordination |
| `sortie_active_sessions_elapsed_seconds` | - | Sum of wall-clock elapsed seconds across all running sessions. Recomputed from each session's `started_at` timestamp on every poll cycle. Use this to detect active work even when no sessions have recently completed (the runtime counter only increments on session end). | Coordination |
| `sortie_ssh_host_usage` | `host` | Active workers on a given SSH host. Only populated when [`extensions.worker.ssh_hosts`](/reference/workflow-config/) is configured. | Coordination |
| `sortie_budget_exhausted_issues` | `reason` | Issues currently held out of dispatch by a per-issue budget ceiling. `reason` is `session_budget`, `token_budget`, or `money_budget`. Recomputed on every poll tick; a reason that no longer holds any issue reports `0` rather than keeping its last value. | Coordination |

The `host` label on `sortie_ssh_host_usage` matches the values in your `ssh_hosts` list exactly (e.g., `host="build01.internal"`).

## Counters

Monotonically increasing. Apply `rate()` or `increase()` to extract per-second or per-interval throughput.

| Name | Labels | Description | Producing layer |
|---|---|---|---|
| `sortie_tokens_total` | `type`, `model` | Cumulative LLM tokens consumed. `type` is `input`, `output`, `cache_read`, or `cache_write`. The cache types are disjoint subsets of `input`, so summing every label value of `type` double-counts them. `model` is described in [the model label](#the-model-label); a run that spends tokens on several models counts each model's share under that model. A series for a model that has never recorded tokens reports `0`, and a session whose coding agent reported no token usage advances no series. | Coordination |
| `sortie_agent_runtime_seconds_total` | `model` | Cumulative agent runtime, per [model](#the-model-label). Incremented when a session ends, not while it runs. For live elapsed time, use the `sortie_active_sessions_elapsed_seconds` gauge. | Coordination |
| `sortie_dispatches_total` | `outcome` | Dispatch attempts. `outcome` is `success` (worker spawned) or `error` (dispatch abandoned before a worker spawned: the selected agent kind or template is unavailable, or the resolved agent settings fail an error-severity check). A retry that cannot start is not counted here; it counts in `sortie_retries_total{trigger="timer"}`. | Coordination |
| `sortie_worker_exits_total` | `exit_type`, `model` | Worker session completions, per [model](#the-model-label). `exit_type` is `normal` (agent finished), `error` (agent or infrastructure failure), `cancelled` (reconciliation or shutdown), or `soft_stop` (the agent wrote a recognized control-file signal; see the [agent extensions reference](/reference/agent-extensions/)). | Coordination |
| `sortie_retries_total` | `trigger` | Retry scheduling events. `trigger` is `error` (failed attempt, except one counted as `usage_limit`), `usage_limit` (attempt refused by a provider usage limit whose reset time is known and still ahead; the retry is scheduled no earlier than that reset, with the reset capped at 7 days ahead), `continuation` (successful turn, more work remains), `timer` (retry timer fired but the retry could not start and was put back), `stall` (stall timeout detected), or `ci_fix` (a CI failure scheduled a fix dispatch). A review, bot review, merge conflict, or label command continuation records no trigger. The same label appears as `trigger` on a [retrying row of the state API](/reference/http-api/#get-apiv1state-system-state). | Coordination |
| `sortie_reconciliation_actions_total` | `action` | Reconciliation outcomes per issue checked. `action` is `stop` (issue state no longer active), `cleanup` (terminal state, workspace removed), `keep` (still active, no action), `sweep_cleanup` (terminal state, workspace removed by the periodic sweep), or `sweep_expired` (workspace removed by the sweep's age-based retention bound). | Coordination |
| `sortie_poll_cycles_total` | `result` | Poll tick outcomes. `result` is `success` (fetched and dispatched), `error` (tracker fetch failed), or `skipped` (preflight validation failed, dispatch skipped). | Coordination |
| `sortie_tracker_requests_total` | `operation`, `result` | Tracker adapter API calls. Each adapter method increments this independently. The orchestrator never touches it. `operation` includes `fetch_candidates`, `fetch_issue`, `fetch_comments`, `fetch_blockers` (the per-candidate blocker read on GitHub and Gitea), `transition`, `comment`, `add_label`, and `remove_label`. `result` is `success` or `error`. | Integration |
| `sortie_handoff_transitions_total` | `result` | Handoff state transition outcomes. `result` is `success` (issue transitioned), `error` (transition API failed; a retry is scheduled as fallback, while a [held handoff](/reference/reactions/#handoff-hold) repeats the write without running an agent), `skipped` (a handoff state is configured but no transition was performed, for one of these reasons, which this label does not distinguish: the issue had already reached a terminal state, it had left the active set, or the run's evidence verdict withheld the handoff and the verification read taken before recording that outcome reported the issue terminal), or `withheld` (the evidence verdict withheld the handoff and that verification read did not report a terminal state, so the run is recorded as failed). A run that ends with its handoff held records nothing until the hold ends with a write, and a person's own move of a held issue records nothing. Never recorded when `handoff_state` is unset. | Coordination |
| `sortie_issue_parks_total` | `reason` | Issue park events. `reason` is `handoff_absence` (the consecutive handoff-absence ceiling was reached), `agent_blocked` (the agent reported itself blocked), `turn_token_limit` (a run stopped at a token limit of the model), `agent_refused` (the agent declined to continue), `input_required` (the agent asked for input), or `outcome_unknown` (Sortie could not read how the run ended). | Coordination |
| `sortie_budget_exhaustions_total` | `reason` | Issues entering the per-issue budget-exhausted set. `reason` is `session_budget`, `token_budget`, or `money_budget`. Incremented once per hold, by whichever lane (the poll-tick rebuild or the retry timer) discovers it. | Coordination |
| `sortie_runs_stopped_by_budget_total` | `reason` | Runs recorded `budget_stopped` are runs a token or money ceiling's cancellation ended, not runs it merely decided to stop. `reason` is `token_budget` or `money_budget`, the only values produced: a session is counted whole, so the session ceiling cannot be crossed part-way through one. Incremented once per run, at that run's exit rather than at the ceiling's decision. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue). | Coordination |
| `sortie_dispatch_transitions_total` | `result` | Dispatch-time in-progress transition outcomes. `result` is `success` (issue transitioned at dispatch), `error` (transition API failed; worker continues to workspace preparation), or `skipped` (issue was already in the target state). Only recorded when [`tracker.in_progress_state`](/reference/workflow-config/) is configured. | Coordination |
| `sortie_tracker_comments_total` | `lifecycle`, `result` | Attempts to post a session or budget-hold event as a comment on the issue, counted only when the [`tracker_comment` destination](/reference/workflow-config/#the-tracker_comment-destination) receives the event. `lifecycle` is `dispatch` (`session.started`), `completion` (`session.completed` and `session.stopped`), `failure` (`session.failed`), or `budget_hold` (`budget.held`, paced to at most ten notices per thirty-second window). Escalation comments and the auto-merge success comment are not counted here, and neither are sends to Slack or a webhook. `result` is `success` or `error`. Comment failures are non-fatal: they increment the `error` result but never block the orchestrator. | Coordination |
| `sortie_tool_calls_total` | `tool`, `result` | Agent tool call completions. `tool` is the tool name (e.g., `Bash`, `tracker_api`). `result` is `success` or `error`. | Coordination |
| `sortie_ci_status_checks_total` | `result` | CI status check outcomes. `result` is `passing`, `pending`, `failing`, or `error`. Only recorded when the CI reconciliation loop runs. | Coordination |
| `sortie_ci_escalations_total` | `action` | CI escalation actions, taken when checks remain non-passing beyond the configured threshold, when a [`triage` command](/reference/reactions/#triage-command) answers `escalate`, when a [handoff hold](/reference/reactions/#handoff-hold) ends with the issue needing a person, and when the tracker refuses the write of a held handoff. `action` is `label`, `comment`, `none`, or `error`. `none` means the escalation applied no label and no `tracker_comment` entry received it. | Coordination |
| `sortie_reactions_auto_merge_total` | `result` | Auto-merge reaction outcomes. `result` is `merged` (PR merged), `escalated` (retry budget exhausted, issue labeled or commented for a human), or `error` (a merge precondition or API call failed and the attempt is retried). Precondition-fail re-enqueues are not counted. Only recorded when [`reactions.auto_merge`](/reference/reactions/#reactionsauto_merge) is configured. | Coordination |
| `sortie_review_checks_total` | `result` | Review-comment check outcomes, one per reconciliation pass that acts. `result` is `dispatched` (actionable reviewer comments found, continuation turn dispatched) or `error` (the SCM review fetch failed and is retried with backoff). Passes with no actionable comments, a duplicate fingerprint, a set holding no comment an earlier run was given, or an active debounce window do not increment this counter. Only recorded when [`reactions.review_comments`](/reference/reactions/#reactionsreview_comments) is configured. | Coordination |
| `sortie_review_escalations_total` | `action` | Review escalation actions, taken when review-fix continuation turns are exhausted and a new comment arrives, and when a `triage` command answers `escalate`. `action` is `label`, `comment`, `none`, or `error`. `none` means the escalation applied no label and no `tracker_comment` entry received it. Only recorded when `reactions.review_comments` is configured. | Coordination |
| `sortie_bot_review_checks_total` | `result` | Bot-review check outcomes. `result` is `dispatched` (actionable bot comments found, continuation turn dispatched) or `error` (the SCM comment fetch failed and is retried). Only recorded when [`reactions.bot_review`](/reference/reactions/#reactionsbot_review) is configured. | Coordination |
| `sortie_bot_review_escalations_total` | `action` | Bot-review escalation actions, taken when bot-review continuation turns are exhausted and a new comment on the code arrives, and when a `triage` command answers `escalate`. `action` is `label`, `comment`, `none`, or `error`. `none` means the escalation applied no label and no `tracker_comment` entry received it. Only recorded when `reactions.bot_review` is configured. | Coordination |
| `sortie_merge_conflict_checks_total` | `result` | Merge-conflict reaction check outcomes. `result` is `dispatched` (a rebase continuation turn was dispatched), `clear` (the PR returned to a non-conflicted state), `unknown` (mergeability not yet computed; the entry defers), or `error` (the mergeability fetch failed). Only recorded when [`reactions.merge_conflicts`](/reference/reactions/#reactionsmerge_conflicts) is configured. | Coordination |
| `sortie_merge_conflict_escalations_total` | `action` | Merge-conflict escalation actions, taken when the episode's retry budget is exhausted and when a `triage` command answers `escalate`. `action` is `label`, `comment`, `none`, or `error`. `none` means the escalation applied no label and no `tracker_comment` entry received it. Only recorded when `reactions.merge_conflicts` is configured. | Coordination |
| `sortie_dispatch_rule_match_total` | `layer`, `rule` | Dispatch routing resolutions, one per dispatched issue. `layer` is `rule` (a named dispatch rule matched), `default` (the dispatch `default` block supplied the selection), or `fallback` (neither matched; the workflow-wide agent and body template were used). `rule` is the matched rule name, `default` when the default block fired, or `<none>` for the fallback layer. | Coordination |
| `sortie_candidate_holds_total` | `reason` | Candidates the dispatch loop held instead of starting. `reason` is `blocked_by` (a blocker has not reached a terminal state), `blockers_unresolved` (the blocker read for this candidate failed, or this poll had already given up on further reads after an earlier failure), `blockers_not_read` (the poll had no blocker read left for the candidate, or the current round already passes it over), `blockers_incomplete` (the blocker list was not authoritative and nothing was available to complete it), `earlier_issue_unread` (an issue ahead of the candidate has not had its blockers read), `daily_spend_ceiling`, `weekly_spend_ceiling`, or `monthly_spend_ceiling` (the instance's spend in the UTC day, the UTC week that starts on Monday at 00:00, or the UTC month has reached `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd`; dispatch stays held until every reached window clears, and when several hold, the reason is that of the window that resets latest, the longer window on a tie). Incremented once per held candidate; never incremented for a candidate rejected by a basic eligibility or capacity check. The [hold object](/reference/http-api/#hold-object) of the state endpoint uses a wider set of reasons, which adds `agent_slots_full`, `ssh_hosts_full`, `stage_hop_unconfirmed`, `usage_limit`, and `park_comments_unread`; this counter never receives those. See [candidate eligibility](/reference/state-machine/#candidate-eligibility). | Coordination |
| `sortie_self_review_iterations_total` | `verdict` | Self-review iterations by outcome. `verdict` is `pass` (verification succeeded), `iterate` (agent re-prompted for another attempt), or `none` (no verdict produced). Only recorded when [`self_review.enabled: true`](/reference/workflow-config/) is set. When self-review is disabled, this counter remains at zero. | Coordination |
| `sortie_self_review_sessions_total` | `final_verdict` | Self-review sessions by final outcome. `final_verdict` is `pass`, `iterate`, or `none`. One increment per completed self-review session. Only recorded when self-review is enabled. | Coordination |
| `sortie_self_review_cap_reached_total` | - | Self-review sessions that hit the iteration cap without passing. A sustained non-zero rate means verification commands are consistently failing. Check your `self_review.verify_commands` configuration. Only recorded when self-review is enabled. | Coordination |

### The model label

`sortie_tokens_total`, `sortie_agent_runtime_seconds_total`, and `sortie_worker_exits_total` carry a `model` label, so token use, runtime, and run outcomes can be split per model.

When the agent reports how many tokens each model spent, each named model's share of a usage sample counts under that model. A model's share is how much its count grew since Sortie last credited it, and the shares never add up to more than the sample. Claude Code and Codex report such counts, and so do Copilot CLI, OpenCode, and Gemini CLI over the Agent Client Protocol. A run that mixes models, such as a Claude Code run whose sub-agents use a different model, therefore feeds one series per model.

Whatever the counts leave unclaimed, and every sample from an agent that reports no per-model counts, counts under the first of these that names a model:

1. The model named by the usage report that the tokens arrived in.
2. The model the run last reported.
3. The `model` configured for the run's agent settings.
4. `<none>`, the placeholder `sortie stats` uses for a run with no model.

Tokens count as usage arrives, so tokens recorded before a run's first model report stay under the configured model (or `<none>`) and do not move when the report comes. A run whose agent switches model splits its tokens between the models. Runtime and exit samples are recorded when the session ends, so they carry the model that `sortie stats` groups the run under: reported, else configured, else `<none>`. They are not split per model.

**Existing panels and alerts.** Every sample of the three metrics carries `model`, so a query that plots or compares them without aggregating over `model` returns one series per model instead of one series. A threshold alert on such a query is evaluated for each model separately. A query that sums over `model`, or groups only by `type` or `exit_type`, returns the totals these metrics reported before the label existed. Sortie before 1.29.0 recorded these metrics without the `model` label. Those series stop receiving samples when a later version starts.

**Series that report `0`.** After every start, the three metrics report `0` for each model your workflow configures and each model an earlier run reported or spent tokens on. A reload of the workflow adds the models it newly configures. A query filtered to any other model returns no data until a run reports or spends tokens on that model, so an alert on such a model needs `or vector(0)`. A configured model name that the agent reports under a different, resolved name keeps its own series, usually a flat `0`, beside the series of the reported name. The same holds for a model only earlier runs used.

**First sample of a new model.** On a default Prometheus, `rate()` and `increase()` miss the first sample of a model that Sortie has never run before, because the series first appears with a non-zero value. Starting Prometheus with `--enable-feature=created-timestamp-zero-ingestion` closes the gap. The flag is experimental in Prometheus. It needs the protobuf scrape format, which `/metrics` serves with each series' creation time, so a scrape job that sets `scrape_protocols` must keep `PrometheusProto` in the list.

`sortie_worker_duration_seconds` has no `model` label. For the mean session duration per model, divide the runtime counter by the exit counter, each summed by `model`.

## Histograms

Distribution summaries with pre-defined buckets. Query percentiles with `histogram_quantile()`. Each histogram produces `_bucket`, `_sum`, and `_count` time series automatically.

| Name | Labels | Description | Buckets | Producing layer |
|---|---|---|---|---|
| `sortie_poll_duration_seconds` | - | Wall-clock time per complete poll cycle (tracker fetch through dispatch). | Exponential from 0.1s, factor 2, 10 buckets (0.1s → 51.2s) | Coordination |
| `sortie_worker_duration_seconds` | `exit_type` | Wall-clock time per worker session, from spawn to exit. `exit_type` takes the same values as `sortie_worker_exits_total`: `normal`, `error`, `cancelled`, or `soft_stop`. | Exponential from 10s, factor 2, 12 buckets (10s → ~5.7h) | Coordination |
| `sortie_self_review_verification_duration_seconds` | `command` | Wall-clock time per verification command execution during self-review. `command` is the first 64 characters of the shell command. Only recorded when self-review is enabled. | Exponential from 10s, factor 2, 12 buckets (10s → ~5.7h) | Coordination |

The poll duration histogram is tuned for O(seconds) cycles: tracker API latency plus dispatch overhead. The worker duration histogram covers the full range from quick failures (tens of seconds) to long-running agent sessions (hours).

Bucket boundaries for `sortie_poll_duration_seconds`: 0.1, 0.2, 0.4, 0.8, 1.6, 3.2, 6.4, 12.8, 25.6, 51.2 seconds.

Bucket boundaries for `sortie_worker_duration_seconds`: 10, 20, 40, 80, 160, 320, 640, 1280, 2560, 5120, 10240, 20480 seconds (~10s to ~5.7h).

The verification duration histogram shares the worker duration bucket boundaries. Verification commands range from fast linters (seconds) to full test suites (minutes).

Bucket boundaries for `sortie_self_review_verification_duration_seconds`: 10, 20, 40, 80, 160, 320, 640, 1280, 2560, 5120, 10240, 20480 seconds (~10s to ~5.7h).

## Info

Static metadata exposed as a gauge with constant value 1.

| Name | Labels | Description | Producing layer |
|---|---|---|---|
| `sortie_build_info` | `version`, `go_version` | Build metadata. Use to verify which Sortie version is running and to join with other metrics in Grafana dashboards. | Observability |

```promql
sortie_build_info
# => sortie_build_info{go_version="go1.24.1",version="0.5.0"} 1
```

## Cardinality model

You will not find `issue_id` or `issue_identifier` as Prometheus labels. This is deliberate.

Sortie's concurrency is O(10) agents, not O(10,000) microservice endpoints. Issue identifiers, though, are unbounded over time. Adding them as labels would create an ever-growing number of time series that degrades Prometheus storage and query performance for no operational benefit.

Prometheus answers aggregate questions: "How many sessions are running?", "What is the token burn rate?", "Are dispatches failing?" The [JSON API](/reference/http-api/) answers per-issue questions: "What is PROJ-42 doing right now?", "How many tokens has this session consumed?" Use both.

The `model` label is the one label whose values Sortie does not define. They are the models your workflow configures, the models earlier runs reported or spent tokens on, and any model an agent reports while running, passed through unchanged and not capped or normalized. The number of series is therefore set by how many distinct models your agents use, not by issues or runs. Each model adds one series per token type, one per exit type, and one runtime counter. See [the model label](#the-model-label).

None of the labels above name the Sortie instance itself: Sortie has no per-instance identifier to put in a metric. Prometheus adds that separation when it scrapes. By default, the `instance` label is the target as written in `targets`, with a port only if the target has one, and the `job` label is the `job_name` from `scrape_configs`. A `job` or `instance` label set on the target replaces the default. With several Sortie processes in one Prometheus, `instance` separates them, and a `job` value they share selects them all. See [how to aggregate metrics across instances](/guides/aggregate-metrics-across-instances/).

## PromQL examples

The windows in these queries are 5 minutes or longer, which fits a scrape interval of up to 1 minute, the Prometheus default. With a longer interval, widen them. A window should span at least 4 scrape intervals.

### Token burn rate

```promql
sum(rate(sortie_tokens_total[5m])) by (type) * 60
```

Tokens per minute, broken down by `input`, `output`, `cache_read`, and `cache_write`. Both cache series are subsets of `input`; don't sum all four series as total consumption.

### Token use and runtime per model

```promql
sum(rate(sortie_tokens_total{type=~"input|output"}[1h])) by (model) * 3600
```

Input plus output tokens per hour for each model. The `type` filter excludes `cache_read` and `cache_write`, which are already part of `input`. For the mean session duration per model:

```promql
sum(increase(sortie_agent_runtime_seconds_total[1h])) by (model)
/ sum(increase(sortie_worker_exits_total[1h])) by (model)
```

Runtime and exits are both recorded when a session ends, so the ratio is the average length of the sessions that finished in the window. A model with no exits in the window returns `NaN`.

### Dispatch throughput and error rate

```promql
sum(rate(sortie_dispatches_total[5m])) by (outcome)
```

Dispatches per second by outcome. A sustained non-zero `outcome="error"` rate means Sortie abandons dispatches before a worker starts, because the selected agent kind or template is unavailable or the agent settings are refused. The log has the cause at `ERROR`. A failure after the dispatch, such as in workspace preparation or agent start, counts in `sortie_worker_exits_total{exit_type="error"}` instead.

To get the error ratio as a percentage:

```promql
sum(rate(sortie_dispatches_total{outcome="error"}[5m]))
/ sum(rate(sortie_dispatches_total[5m]))
* 100
```

### Active sessions

```promql
sortie_sessions_running
```

Current running sessions. For capacity headroom:

```promql
sortie_slots_available / (sortie_sessions_running + sortie_slots_available) * 100
```

Percentage of dispatch capacity remaining. Alert when this stays below 10%: you are running near your concurrency ceiling.

### Worker duration percentiles

```promql
histogram_quantile(0.50, rate(sortie_worker_duration_seconds_bucket[30m]))
histogram_quantile(0.95, rate(sortie_worker_duration_seconds_bucket[30m]))
histogram_quantile(0.99, rate(sortie_worker_duration_seconds_bucket[30m]))
```

p50, p95, and p99 worker session duration over the last 30 minutes. Use a wider window (30m+) because worker sessions are long-lived: a 5-minute window may not contain enough completed sessions for meaningful percentiles.

### Retry rate by trigger

```promql
sum(rate(sortie_retries_total[5m])) by (trigger)
```

Retries per second by trigger type. A spike in `trigger="error"` retries signals systemic agent failures. A spike in `trigger="stall"` retries means agents are hanging. Check `agent.stall_timeout_ms` in your workflow config.

### Poll cycle duration trend

```promql
rate(sortie_poll_duration_seconds_sum[5m]) / rate(sortie_poll_duration_seconds_count[5m])
```

Average poll cycle duration over 5 minutes. This is dominated by tracker API latency. If it climbs steadily, your tracker is slowing down or returning larger result sets.

### Tool call error rate

```promql
sum(rate(sortie_tool_calls_total{result="error"}[5m])) by (tool)
/ on(tool) sum(rate(sortie_tool_calls_total[5m])) by (tool)
* 100
```

Error percentage per tool. A high error rate on `tracker_api` suggests credential or connectivity issues with your tracker. High error rates on other tools (e.g., `Bash`) are usually agent-side problems, not Sortie infrastructure issues.

### Self-review pass rate

```promql
rate(sortie_self_review_sessions_total{final_verdict="pass"}[30m])
/ on() sum(rate(sortie_self_review_sessions_total[30m]))
* 100
```

Percentage of self-review sessions that ended with a passing verdict over the last 30 minutes. A declining pass rate means agents are producing code that fails verification commands more often. Review your prompt templates and verify commands. Use a wider window (30m+) because self-review sessions complete infrequently.

For cap-hit monitoring:

```promql
rate(sortie_self_review_cap_reached_total[1h])
```

Sessions per second that exhausted all iterations without passing. Any sustained non-zero value warrants investigation. See [Configure self-review](/guides/configure-self-review/) for tuning iteration caps and verify commands.

### Auto-merge outcomes

```promql
sum(rate(sortie_reactions_auto_merge_total[30m])) by (result)
```

Auto-merge reactions per second by result over the last 30 minutes. A rising `escalated` series means PRs exhaust the merge retry budget and fall back to a human often enough to matter, usually because CI is failing, the branch has conflicts, or branch protection blocks the merge. A non-zero `error` rate points at SCM API or permission problems. Use a wide window because merges are infrequent.

### Dispatch rule fallback rate

```promql
sum(rate(sortie_dispatch_rule_match_total{layer="fallback"}[1h]))
/ on() sum(rate(sortie_dispatch_rule_match_total[1h]))
* 100
```

Percentage of dispatches that matched neither a named rule nor the `default` block. A high value means most issues bypass your dispatch rules and run on the workflow-wide agent and body template. To see which named rules are firing, keep both labels:

```promql
sum(rate(sortie_dispatch_rule_match_total[1h])) by (layer, rule)
```

### Candidate holds by reason

```promql
sum(rate(sortie_candidate_holds_total[1h])) by (reason)
```

Candidates held per second, broken down by reason. A sustained `blocked_by` rate reflects real open dependencies in the tracker. A sustained `blockers_unresolved`, `blockers_not_read`, or `earlier_issue_unread` rate on GitHub or Gitea points at a read problem instead (a token missing the dependency scope, a rate limit, or more candidates than the [4 blocker reads of a poll](/reference/state-machine/#blocker-resolution) cover), and is worth checking against `sortie_tracker_requests_total{operation="fetch_blockers"}`.

## Grafana dashboard

A reference Grafana dashboard JSON is available for import at [`grafana-dashboard.json`](/downloads/grafana-dashboard.json). It is tested against Grafana 10+ and uses the `sortie_` metrics documented on this page.

The dashboard organizes panels into collapsible rows. Each panel maps to one or more metrics from the tables above.

| Row | Panel | Metric(s) | Visualization |
|---|---|---|---|
| Overview | Build info | `sortie_build_info` | Stat (`version`, `go_version`) |
| Overview | Active sessions | `sortie_sessions_running`, `sortie_sessions_retrying`, `sortie_slots_available` | Stat + time series |
| Overview | Active sessions elapsed | `sortie_active_sessions_elapsed_seconds` | Stat |
| Overview | Budget Blocked | `sortie_budget_exhausted_issues` | Stat by `reason` |
| Throughput | Token consumption | `sortie_tokens_total` | Time series (rate), summed over `model`, by `type` |
| Throughput | Dispatch outcomes | `sortie_dispatches_total` | Time series (rate), `success` vs `error` |
| Throughput | Agent runtime | `sortie_agent_runtime_seconds_total` | Time series (rate) by `model` |
| Workers | Worker exits | `sortie_worker_exits_total` | Time series (rate), summed over `model`, by `exit_type` |
| Workers | Worker duration | `sortie_worker_duration_seconds` | Heatmap + p50/p95/p99 percentile lines |
| Reliability | Retry activity | `sortie_retries_total` | Time series (rate) by `trigger` |
| Reliability | Poll cycle health | `sortie_poll_cycles_total`, `sortie_poll_duration_seconds` | Count + duration overlay |
| Reliability | Reconciliation actions | `sortie_reconciliation_actions_total` | Time series (rate) by `action` |
| Reliability | Budget Exhaustions | `sortie_budget_exhaustions_total` | Stat (1h increase) by `reason` |
| Integration | Tracker API | `sortie_tracker_requests_total` | Time series (rate) by `operation` × `result` |
| Integration | Handoff transitions | `sortie_handoff_transitions_total` | Stat counters by `result` |
| Integration | Dispatch transitions | `sortie_dispatch_transitions_total` | Stat counters by `result` |
| Integration | Tracker comments | `sortie_tracker_comments_total` | Time series (rate) by `lifecycle` × `result` |
| CI Feedback | CI status checks | `sortie_ci_status_checks_total` | Time series (rate) by `result` |
| CI Feedback | CI escalations | `sortie_ci_escalations_total` | Time series (rate) by `action` |
| Agent | Tool calls | `sortie_tool_calls_total` | Time series (rate) by `tool` |
| Agent | SSH host utilization | `sortie_ssh_host_usage` | Bar gauge per `host` (hidden when no SSH hosts configured) |
| Self-Review | Self-Review Sessions | `sortie_self_review_sessions_total` | Time series (rate) by `final_verdict` |
| Self-Review | Self-Review Iterations | `sortie_self_review_iterations_total` | Time series (rate) by `verdict` |
| Self-Review | Self-Review Verification Duration | `sortie_self_review_verification_duration_seconds` | Time series, p95 by `command` |
| Self-Review | Self-Review Cap Reached | `sortie_self_review_cap_reached_total` | Time series (rate) |
| Reactions & Routing | Auto-merge reactions | `sortie_reactions_auto_merge_total` | Time series (rate) by `result` |
| Reactions & Routing | Review checks | `sortie_review_checks_total` | Time series (rate) by `result` |
| Reactions & Routing | Review escalations | `sortie_review_escalations_total` | Time series (rate) by `action` |
| Reactions & Routing | Dispatch rule matches | `sortie_dispatch_rule_match_total` | Time series (rate) by `layer` |
| Reactions & Routing | Candidate holds | `sortie_candidate_holds_total` | Time series (rate) by `reason` |
| Reactions & Routing | Runs Stopped In Flight | `sortie_runs_stopped_by_budget_total` | Stat by `reason` |

Import the JSON file in Grafana via **Dashboards → Import → Upload JSON file**. Set your Prometheus data source when prompted.

## Scrape configuration

This job in `prometheus.yml` fits a Prometheus on the same machine as Sortie, when Sortie uses plain HTTP and serves `/metrics` [without a token](/guides/monitor-with-prometheus/#scrape-without-a-token):

```yaml
scrape_configs:
  - job_name: sortie
    static_configs:
      - targets: ["localhost:7678"]
```

Replace `localhost:7678` with the host and port where Sortie's HTTP server is running. Sortie binds to `127.0.0.1` by default. For a Prometheus on another machine, see [Add Sortie as a Prometheus scrape target](/guides/monitor-with-prometheus/#add-sortie-as-a-prometheus-scrape-target) and [Open Sortie to other machines](/guides/open-sortie-to-other-machines/).

A scrape job sends one token to all of its targets, and each Sortie accepts only its own tokens, so instances scraped with a token need a job each. Instances that serve `/metrics` without a token can share one job. See [how to aggregate metrics across instances](/guides/aggregate-metrics-across-instances/) for the full multi-instance pattern and its limits.

The endpoint also serves `promhttp_metric_handler_requests_total` and `promhttp_metric_handler_errors_total` for scrape self-instrumentation, plus Go runtime metrics (`go_goroutines`, `go_memstats_*`, `process_*`) from the standard process and Go collectors.

For scraping with or without an API token, finding out why a target is down, importing the Grafana dashboard, and alert expressions, see [Monitor with Prometheus](/guides/monitor-with-prometheus/).
