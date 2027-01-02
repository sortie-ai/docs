---
title: "How to Control Agent Costs"
linkTitle: "Control Agent Costs"
description: "Configure per-turn budgets, session limits, per-issue token and dollar budgets, a daily, weekly, or monthly spend limit for the whole instance, turn caps, concurrency, and model selection to keep agent API spending predictable."
author: Sortie AI
date: 2026-04-26
weight: 110
url: /guides/control-costs/
---
Set hard spending caps, limit retries, throttle concurrency, and pick the right model so your agent API bill stays predictable, even when Sortie runs unattended.

## Prerequisites

- A working Sortie setup ([quick start](/getting-started/quick-start/))
- An agent adapter configured (examples below use Claude Code, so adapt the extension block for your adapter)

## The cost levers

The limits on sessions, tokens, dollars per issue, dollars per day, week, or month, turns, and concurrency are `agent.*` settings that apply to every agent kind. The per-turn money cap and the model and effort level live in the extension block of your agent, and which of them exist depends on the kind.

## Set a per-turn budget

On Claude Code, cap what a single turn can cost with `claude-code.max_budget_usd`, in US dollars:

```yaml
# Claude Code adapter example
claude-code:
  max_budget_usd: 3
```

Sortie passes the amount to the Claude Code CLI for each turn, and the CLI stops the turn when its API cost reaches it. The turn ends as failed, and Sortie retries the run with backoff, like any other failed run. A [self-review](/guides/configure-self-review/) turn that hits the cap ends the review instead, without failing the run.

If the setting is absent or `0`, a turn has no money cap of its own. Set one in production, so that a runaway turn stops before it uses up the budget of the whole issue.

**On `codex` and `agent-client-protocol`**, there is no per-turn money cap. Set [`agent.max_tokens`](#cap-tokens-per-issue) or [`agent.max_cost_usd`](#cap-an-issues-spend-in-dollars) instead. Both count the whole issue, through the token figures its runs report. For a runtime that reports none, such as Kiro CLI, [limit runs, turns, and time](#bound-runs-the-token-and-money-ceilings-do-not-count). For OpenCode, see [how its runs are measured](/reference/agent-client-protocol-opencode/#spend-and-usage).

### Estimate the cost of an issue

The cap applies to each turn, not to the issue. A session runs up to `agent.max_turns` coding turns, and an issue gets up to `agent.max_sessions` sessions. Set it first, because its default, `0`, means no limit. Then multiply:

$$
\text{budget\_per\_turn} \times \text{agent.max\_turns} \times \text{agent.max\_sessions}
$$

With a $3 per-turn budget, `max_turns: 3`, and `max_sessions: 3`, that is **$27** for an issue. That is an approximation, not a maximum: [self-review](/guides/configure-self-review/) turns and the [credential check](#know-what-the-credential-check-adds) come on top, as [Calculate your worst case](#calculate-your-worst-case) shows.

## Cap sessions per issue

`agent.max_sessions` limits how many completed worker sessions the orchestrator runs for one issue before permanently giving up. The default is `0`, which means unlimited: a stuck issue retries forever. A separate setting, `agent.max_consecutive_absences`, bounds an issue whose runs produce no observable work at all, regardless of what `max_sessions` is set to. See [park issues stuck in a loop of empty runs](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs).

```yaml
agent:
  max_sessions: 3
```

With `max_sessions: 3`, Sortie runs up to three sessions for the issue. If the issue is still not resolved after the third, it stays in its current tracker state, and the dashboard's [History](/reference/dashboard/#history) shows the outcome of each session.

Set a real number in production. A value of `0` is fine for local testing.

## Cap tokens per issue

To limit what one issue consumes across all its sessions, set `agent.max_tokens`. The default, `0`, means unlimited.

```yaml
agent:
  max_tokens: 1500000
```

Sortie adds up the tokens of the issue's completed sessions and of the running one. When the sum reaches the ceiling, Sortie stops the running session and starts no further one, whether or not the agent has a budget setting of its own. The ceiling is independent of [`max_sessions`](#cap-sessions-per-issue) and [`max_cost_usd`](#cap-an-issues-spend-in-dollars): the first one reached applies.

An edit applies on the next poll tick without a restart, to running sessions too. If `SORTIE_AGENT_MAX_TOKENS` is set, it [overrides the file](/reference/environment/#configuration-overrides), so change it there. For validation, see the [`agent` section reference](/reference/workflow-config/#agent).

### Pick a token ceiling

The count leaves out prompt-cache reads and includes cache writes. If your agent's own token counter includes cache reads, it reads higher and can pass your ceiling before Sortie stops the session. Base your value on a figure that counts the same way:

- **Tokens** in the [budget panel](/reference/dashboard/#budget-panel) of the dashboard's issue page. It shows the issue's tokens even before you set a ceiling.
- `used_tokens` on a [running entry of the JSON API](#query-the-spend-of-one-issue).
- `used_tokens` from the `cost_budget` tool.

Don't use `tokens.total_tokens` or the `sortie_tokens_total` counter, which include cache reads too.

### What happens at the token ceiling

**Between sessions**, Sortie holds the issue. It releases the claim, drops the scheduled retry, and leaves the issue in its tracker state. **Needs attention** in the dashboard shows "Token budget reached", and the issue gets a comment, unless a `tracker_comment` entry in `notifications` leaves out `budget.held` or the [handoff is held](#what-you-see-when-the-ceiling-bites).

While `max_tokens`, `max_cost_usd`, or `max_sessions` holds an issue, its pull request gets no fix run for failing checks, review comments, or merge conflicts, and [label commands](/guides/use-label-commands/) wait. Raise the ceiling to release them. Under `max_sessions`, a fix for failing checks needs [a limit at least two above the sessions used](/reference/reactions/#failing-checks-and-agentmax_sessions). An issue whose handoff is held can [go to review without the fix](/guides/wait-for-ci-before-review/).

**During a session**, Sortie cancels the run as soon as a reported figure brings the issue to the ceiling. The run is recorded `budget_stopped`, the claim is released, and no retry is scheduled. The run's `error` in the dashboard and the JSON API reads like `Sortie stopped the run because the issue used 1.5M tokens, reaching its limit of 1M.`

Some runs end differently:

- A stall, a terminal tracker state, or a shutdown that cancels the run first leaves it recorded `cancelled`.
- A run that finishes by itself before the stop reaches it, with no self-review left to do, keeps its own outcome.
- A stop that cuts self-review short, or keeps it from starting, is recorded `budget_stopped` and skips the handoff transition.

### How far a session can pass the ceiling

A session stops at the first usage figure that reaches the ceiling, so the overshoot depends on when the agent kind reports:

| Agent kind | Reports tokens | Can pass the ceiling by |
|---|---|---|
| `claude-code`, `codex` | After each model request (`incremental`) | About one model request |
| `agent-client-protocol` | When a turn ends (`turn_end`) | Up to a whole turn |

On `agent-client-protocol`, the ceiling cannot act inside a turn. Lower `agent.turn_timeout_ms` to shorten the longest one. Other kinds are listed under [usage reporting by agent kind](/reference/workflow-config/#usage-reporting-by-agent-kind).

### When the token count is incomplete

A run without a token figure adds nothing to the sum, so [bound it in another way](#bound-runs-the-token-and-money-ceilings-do-not-count). A measured run can also have spent more than it shows, when a turn reached the model and no figure covered it.

While the known sum is below the ceiling, Sortie keeps dispatching and logs a warning. Once it reaches the ceiling, the hold applies. `used_tokens_complete` in the JSON API and the `cost_budget` tool says whether the sum is complete.

[`sortie validate`](/reference/cli/#validate) warns with `agent.kind.no_usage_reporting` when `max_tokens` is set for a kind that can never report tokens. No built-in kind draws the warning, not even `agent-client-protocol` with Kiro CLI, which reports only credits.

### Find token ceiling events in the log

```sh
grep -e 'token budget' -e 'token ceiling' -e 'budget ceiling' -e 'token warning' sortie.log
```

| Message | Meaning |
|---|---|
| `candidate held by budget ceiling` | A poll tick holds the issue. `reason=token_budget` marks this ceiling. |
| `token budget exhausted, blocking re-dispatch` | A retry came due and found the ceiling reached. |
| `run stopped by token ceiling` | The ceiling ended a running session. Logged when the run exits. |
| `token budget cannot be fully evaluated, allowing dispatch` | The sum is below the ceiling but incomplete. The record counts the gaps. |
| `run reported no token usage, token ceiling could not bound it` | A run ended without a token figure. |
| `token ceiling cannot bound this run` | A custom agent kind that never reports tokens started a session. |
| `token budget check failed, proceeding with dispatch` | The earlier spend could not be read, so a due retry starts anyway. |
| `token budget exhaustion query failed, retaining previous set` | A poll tick could not read the earlier spend. Issues already held stay held. |
| `prior token spend unknown, token ceiling bounds this session only` | The earlier spend could not be read when a session started. The session can spend the whole ceiling by itself. |
| `in-flight token ceiling check failed, run continues` | The earlier spend could not be read during a session. The session stops once a later check succeeds or its own spend reaches the ceiling. |

The [logging guide](/guides/monitor-with-logs/#token-budget-exhaustion) shows these records in full.

### Warn before the ceiling stops a run

`agent.token_warning_percent` sets a warning threshold below `max_tokens`, as a percentage of the ceiling. It changes nothing about when the ceiling stops a run; it only warns before that happens.

```yaml
agent:
  max_tokens: 1500000
  token_warning_percent: 90
```

With this config, the threshold is 90% of 1,500,000 tokens: 1,350,000 (rounded up to the nearest whole token when the percentage doesn't divide the ceiling evenly). From the start of the session, the `cost_budget` tool's response carries `warning_tokens` at that figure and `warning_reached` at `false`.

Once the issue's live token sum reaches the threshold, Sortie logs one `token warning threshold reached` warning for the run and `warning_reached` turns `true`, giving a well-prompted agent roughly 150,000 tokens of headroom to wrap up before the ceiling cuts it off. See [how to use agent tools in prompts](/guides/use-agent-tools-in-prompts/#guide-the-agent-to-watch-the-token-budget) for the prompt pattern.

The threshold has no effect while `max_tokens` is `0`: there is no ceiling to warn ahead of. [`sortie validate`](/reference/cli/#validate) flags that combination as an `ineffective_setting` warning. `token_warning_percent` accepts `0` to `99`; `0`, the default, disables the warning. A run warns at most once: after the first warning, later usage figures from the same run never repeat it.

See [token warning threshold](/guides/monitor-with-logs/#token-warning-threshold) for the log record and the [`cost_budget` tool](/reference/agent-extensions/#cost_budget) for the response fields.

## Cap an issue's spend in dollars

`agent.max_cost_usd` is a per-issue ceiling in US dollars on the issue's estimated cost. It works like `max_tokens`: Sortie adds up the cost recorded with each of the issue's finished runs, adds the running session's live estimate, and stops once the total reaches the ceiling. The default is `0`, which means unlimited.

Use it when you budget in dollars and not in tokens. Tokens from different models are not comparable, and a token count that leaves out cache reads says little about the bill, while the estimated cost is priced per model and per token class. Set it beside `max_tokens` rather than instead of it when you also want a bound that does not depend on prices: the two ceilings are independent, and whichever is reached first wins. An issue past several ceilings at once is reported with the money budget first.

```yaml
agent:
  max_tokens: 1500000
  max_cost_usd: 25
```

The figure differs from the token count in two ways:

- **Cache reads are priced.** `max_tokens` leaves them out, but the estimated cost includes them at the cache-read rate, so a long conversation raises the cost even when it raises no token count.
- **It is an estimate.** It is Sortie's figure from its price rates, not your provider's bill, and can differ from a cost your runtime reports.

To pick a value, read the figure the ceiling compares: the **Cost** meter in the **Budget and cost** panel of the dashboard's [issue page](/reference/dashboard/#issue-page), `issue_estimated_cost_usd` on a running entry of the JSON API (the call takes an [API token](/guides/create-api-tokens/#create-a-token)), or `used_usd` from the `cost_budget` tool. The meter appears once the ceiling is set and a rate source is available. Built-in prices cover common models with no configuration; [`token_rates`](/reference/workflow-config/#token_rates) and [`price_table`](/reference/workflow-config/#price_table) describe where prices come from and how to change them.

### What you see when the ceiling bites

The money ceiling acts at the same points as the [token ceiling](#what-happens-at-the-token-ceiling).

**Between sessions**, Sortie holds the issue, releases the claim, and drops the retry. You see:

- A "Money budget reached" item under **Needs attention** in the dashboard.
- A comment on the issue with a line such as `Estimated cost: $12.40 of $10.00`, posted by default.

No comment appears if `notifications` has a `tracker_comment` entry that does not [list `budget.held`](/guides/route-notifications/#comment-on-the-issue), or while the issue's [handoff waits for checks](/guides/wait-for-ci-before-review/).

To release the issue, raise `max_cost_usd` above what it has used, or remove the setting. The hold clears on the next poll tick without a restart, unless another ceiling also holds the issue. If `SORTIE_AGENT_MAX_COST_USD` is set, it [overrides the file](/reference/environment/#configuration-overrides), so change it there.

**During a session**, Sortie cancels the run at the first usage figure that brings the issue's cost to the ceiling:

- The run is recorded `budget_stopped`, with the [same exceptions as a token stop](#what-happens-at-the-token-ceiling), and is not retried.
- Its `error` in the dashboard and the JSON API reads like `Sortie stopped the run because the issue's estimated cost, $12.40, reached its limit of $10.00.`
- The log has `run stopped by money ceiling`, and `sortie_runs_stopped_by_budget_total` counts the run under reason `money_budget`.
- While the issue is in an active state, the next poll tick holds it as between sessions, comment included.

An issue can cost more than the ceiling, by what a run spends before that figure arrives: [about one model request](#how-far-a-session-can-pass-the-ceiling) on `claude-code` and `codex`, and up to a whole turn on `agent-client-protocol`. Leave headroom below the amount you cannot afford to exceed.

### When the cost cannot be fully priced

If no rate prices a model, Sortie uses the US dollar amount the agent reported for it, and that amount counts toward the ceiling. The issue's cost becomes a lower bound when:

- a model has neither a rate nor a reported dollar amount
- a token class has no rate
- a run's usage was not fully reported
- a run has no token figure

The ceiling counts the known part. While that is below the ceiling, Sortie dispatches and logs `money budget cannot be fully evaluated, allowing dispatch`. Once the known part reaches the ceiling, the hold applies, and the comment and the attention item say "at least" before the amount.

To close a gap in the prices:

1. Find the model without a rate:
   - **Before a run**, look for "not set" on [Prices](/reference/dashboard/#prices). It lists the models your workflow names and the ones already used.
   - **After a run**, open its session view. "unpriced" means no price at all. Hovering an underlined cost names one model and its token classes without a rate, or, if turns were also not fully counted, gives that reason. For a run with several models, check each under **Cost per model**.
2. Add a [`token_rates`](/reference/workflow-config/#token_rates) entry, or a price table that lists the model. The price counts for future runs. Runs already recorded keep the cost they have.

A rate does not help a run without a token figure. [Limit its runs, turns, and time](#bound-runs-the-token-and-money-ceilings-do-not-count) instead.

### Check the configuration

[`sortie validate`](/reference/cli/#validate) warns about two cases in which the ceiling cannot work as intended. Neither blocks dispatch, and `validate` still exits `0`. The running service does not log these warnings, so run `validate` after an edit:

- `agent.max_cost_usd.no_usage_reporting`: an agent kind the workflow dispatches can never report token usage, so its sessions never produce a figure to price. No built-in kind draws this warning, not even for a runtime such as Kiro CLI that reports only credits. The settings in [bound runs the token and money ceilings do not count](#bound-runs-the-token-and-money-ceilings-do-not-count) are what bound them.
- `agent.max_cost_usd.no_rate_source`: no price source is configured, so no rate prices a run. Costs already recorded, and US dollar amounts the agent reports, still count.

A model that the configured rates do not list draws no warning. [Find it on **Prices**](#when-the-cost-cannot-be-fully-priced) instead.

Agents can read the money figures themselves: while the ceiling is set, the `cost_budget` tool also returns `used_usd`, `budget_usd`, `remaining_usd`, and `used_usd_complete`. `token_warning_percent` does not apply to the money ceiling. Grep your logs for `money budget`, `money ceiling`, and `budget ceiling` to find its records; `candidate held by budget ceiling` belongs to this ceiling when its `reason` is `money_budget`. See the [`agent` section reference](/reference/workflow-config/#agent) for validation, the environment override, and reload behavior.

## Cap what the whole instance spends

Per-issue ceilings leave the total open to however many issues arrive. To limit the estimated cost of everything one Sortie instance runs, set a ceiling per day, week, or month, in US dollars:

```yaml
agent:
  max_daily_cost_usd: 100
  max_weekly_cost_usd: 400
  max_monthly_cost_usd: 1500
```

Set any one of them or a combination. Each defaults to `0`, which means no ceiling.

| Setting | Window | Use it when |
|---|---|---|
| `agent.max_daily_cost_usd` | UTC calendar day | You want to stop a runaway the same day. |
| `agent.max_weekly_cost_usd` | Monday 00:00 UTC to the next Monday 00:00 UTC | You budget by the week, or quiet days should offset busy ones and a month is too long to catch a runaway. |
| `agent.max_monthly_cost_usd` | UTC calendar month | You budget by the month. |

Windows reset at 00:00 UTC, whatever your time zone. The dashboard's own "today" figures follow your browser's time zone, so they can cover other hours than the daily window. Each setting has an [environment override](/reference/environment/#configuration-overrides), such as `SORTIE_AGENT_MAX_WEEKLY_COST_USD`.

A window's spend is the estimated cost of the runs that ended in it, plus the live estimate of the sessions running now. A run counts in full in the window it ended in: one that starts on Sunday at 23:00 UTC and ends on Monday at 01:00 UTC belongs to the new week. Prices come from the same sources as for [`max_cost_usd`](#cap-an-issues-spend-in-dollars), and the figure is an estimate too.

### What you see when a ceiling is reached

Once a window's spend reaches its ceiling, Sortie starts no new agent session for any issue. Issues stay in their tracker states, and scheduled retries stay scheduled; they wait.

- **Candidates.** The poll tick dispatches nothing. `sortie_candidate_holds_total` counts each candidate held, with reason `daily_spend_ceiling`, `weekly_spend_ceiling`, or `monthly_spend_ceiling`. When more than one window holds, the reason names the window that resets latest, and the longer window when two reset at the same instant.
- **Retries.** A retry that comes due is neither dispatched nor dropped. It keeps its attempt number and its error, and Sortie checks it again after one poll interval. The wait costs no backoff step and none of the issue's sessions. Continuations and pull request follow-ups wait the same way.
- **Running sessions.** They finish. The ceiling does not stop a session in progress, so a window's total can pass its ceiling by what the running sessions spend. Leave headroom below the amount you cannot afford to exceed, and lower `agent.max_concurrent_agents` if too many sessions can be running when the hold begins.

Sortie shows the hold in these places:

- **Needs attention** in the dashboard has a critical item: "Daily spend ceiling reached", "Weekly spend ceiling reached", or "Monthly spend ceiling reached".
- [Overview](/reference/dashboard/#overview) shows it on the **Budget** card under **Usage**. **Not dispatched** lists each eligible issue that waits, with the time the window resets.
- [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state) has it in `spend_ceiling` and `held`.
- The log has the [instance spend ceiling](/guides/monitor-with-logs/#instance-spend-ceiling) records.

A window's hold ends on the first poll tick or retry check after the window resets, after you raise its ceiling above its spend, or after you remove it. An edit to WORKFLOW.md applies on the same terms, unless an [environment variable](/reference/environment/#configuration-overrides) such as `SORTIE_AGENT_MAX_DAILY_COST_USD` overrides the setting. Dispatch stays held until every reached window has cleared. The held retries then dispatch with the attempt numbers they kept.

With the ceilings above, suppose Tuesday's spend reaches $100. The daily window holds and clears at 00:00 UTC on Wednesday. Suppose instead that the week's spend reaches $400 on Thursday while the day's spend is still $100. Both the daily and the weekly window hold, and the reason is `weekly_spend_ceiling`, because the week resets later. The daily window clears at 00:00 UTC on Friday, but dispatch stays held until the weekly window clears at 00:00 UTC on Monday, unless you raise `agent.max_weekly_cost_usd` above the week's spend first.

### When the spend cannot be fully priced

The [gaps that make an issue's cost incomplete](#when-the-cost-cannot-be-fully-priced) make a window's spend a lower bound too, and the ceiling counts the known part.

**Below the ceiling**, Sortie keeps dispatching and logs `spend ceiling cannot be fully evaluated, allowing dispatch`, normally once per window and again after a restart.

**At the ceiling**, the hold applies, and these places mark the amount as a lower bound:

- The item under **Needs attention** says "at least" before the amount.
- The **Budget** card on **Overview** shows the amount [cut and underlined](/reference/dashboard/#lower-bounds-and-hints).
- `used_usd_complete` is `false` for the window in the `spend_ceiling` member of `GET /api/v1/state`.

To close the gap, [add the missing rate](#when-the-cost-cannot-be-fully-priced). For runs without a token figure, [limit runs, turns, and time](#bound-runs-the-token-and-money-ceilings-do-not-count).

### Check the configuration

[`sortie validate`](/reference/cli/#validate) warns when an instance ceiling cannot work as intended. Neither warning blocks dispatch, and `validate` still exits `0`. The running service does not log them. Each warning names the ceiling it concerns, so `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, and `agent.max_monthly_cost_usd` warn separately:

- `agent.max_daily_cost_usd.no_usage_reporting`: an agent kind the workflow dispatches can never report token usage, so the ceiling counts none of that kind's spend. No built-in kind draws this warning. The weekly and monthly ceilings have the matching `agent.max_weekly_cost_usd.no_usage_reporting` and `agent.max_monthly_cost_usd.no_usage_reporting`.
- `agent.max_daily_cost_usd.no_rate_source`: no price source is configured, so no rate prices a run. Costs already recorded, and US dollar amounts the agent reports, still count. The weekly and monthly ceilings have the matching `agent.max_weekly_cost_usd.no_rate_source` and `agent.max_monthly_cost_usd.no_rate_source`.

See the [`agent` section reference](/reference/workflow-config/#agent) for validation, the environment overrides, and reload behavior.

## Bound runs the token and money ceilings do not count

`agent.max_tokens`, `agent.max_cost_usd`, and the instance spend ceilings count a run's token figure and the dollars priced from it. Some runs carry neither:

- **Spend only in a vendor unit.** Kiro CLI on `agent-client-protocol` reports each turn's spend in credits, and a runtime on that kind can report a cost in a unit other than US dollars. Sortie records the amount with the run, in its own unit, and never converts it to tokens or dollars. A US dollar amount on a run with no token figure is recorded the same way.
- **No figure at all.** The run ended before the agent reported any usage, or the agent sent none.

Such a run is recorded unmeasured, adds nothing to any of those ceilings, and makes every token or money total that includes it a lower bound, so dispatch goes on while the lower bound is below the ceiling. Which kinds and runtimes produce which figure, locally and over SSH, is in [How Sortie measures spend](/concepts/spend-measurement/).

Bound these runs with the settings that count runs, turns, and time. They apply to every run, whatever it reports:

```yaml
agent:
  max_sessions: 3
  max_turns: 5
  turn_timeout_ms: 1800000
  max_concurrent_agents: 2
```

- [`agent.max_sessions`](#cap-sessions-per-issue) caps the runs an issue gets. A run that a [provider usage limit refused](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) is left out of that count only when Sortie knows it did no work.
- [`agent.max_turns`](#limit-turns-per-session) caps the coding turns of each run, and `agent.turn_timeout_ms` caps the wall-clock time of each turn. Its default is `3600000` (one hour), and it cannot be turned off. With the values above, an issue gets at most 3 runs of 5 coding turns of 30 minutes each: 7.5 hours of agent time. [Self-review](/guides/configure-self-review/) turns, if you turn it on, come on top.
- `agent.stall_timeout_ms` stops a session that has gone silent, and `agent.max_consecutive_absences` parks an issue whose runs leave no evidence of work. See [catch stalled sessions](/guides/configure-retry-behavior/#catch-stalled-sessions) and [park issues stuck in a loop of empty runs](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs).
- [`agent.max_concurrent_agents`](#throttle-concurrency) caps how many such runs spend at the same time.

Sortie has no ceiling in a vendor unit, so a cap on credits themselves comes from the vendor's own plan.

To find these runs, look for:

- `unmeasured_cause` set to `amounts_only` on a run of the JSON API, with the units in `unmeasured_units` and the amounts in `vendor_amounts`. The call sends an [API token](/guides/create-api-tokens/#create-a-token) with the role `viewer` or higher from the file `sortie-token`, and a refused call prints its error code and message:

  ```sh
  printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
    curl --fail-with-body -sS -H @- 'http://127.0.0.1:7678/api/v1/runs?issue=MT-649' |
    jq '.error // (.runs[] | select(.unmeasured_cause == "amounts_only") | {run_id, unmeasured_units, vendor_amounts})'
  ```

- The **Agent reported** line of a finished run's [session view](/reference/dashboard/#session-view), which lists the amounts per unit, and its **Tokens**, which reads "N/A" with the reason on hover.
- The note of [`sortie stats`](/reference/cli/#stats) that names how many runs the token and cost figures skip because the coding agent reported no token usage.
- The log record `run reported no token usage, token ceiling could not bound it`, written when such a run ends while `agent.max_tokens` is set.

## Know what the credential check adds

A worker attempt that holds no recent proof of its agent setup sends one short request before its first turn, to confirm the credential works. The request is billed like any other and counts in the run's token usage, its estimated cost, and `agent.max_tokens`. Nothing configures it, and the request is kept small by leaving the agent's instructions and tools out wherever the runtime allows.

An attempt that starts within 15 minutes of a successful check or working turn on the same setup skips the request and pays nothing for it. Search the log for `agent credential verified` to find the attempts that paid, and for `agent credential verification skipped` to find the ones that did not. The cost is a fixed amount per paying attempt, so it weighs more on short runs than on long ones. Details are in [credential verification](/reference/workflow-config/#credential-verification).

## Limit turns per session

Each worker session runs a loop: run a turn, check the result, decide whether to continue. `agent.max_turns` caps how many iterations that loop gets.

```yaml
agent:
  max_turns: 3
```

The default is `20`. For cost-conscious setups, `3`–`5` is a good starting point. Most well-scoped issues resolve in one or two turns. Higher values help with complex multi-step work but increase the spending ceiling. [Self-review](/guides/configure-self-review/) turns run after this loop and do not count toward `agent.max_turns`.

Some adapters expose a second turn control. Claude Code, for example, has `claude-code.max_turns` which caps agentic steps *within* a single turn. When both are set, they multiply:

$$
\text{agent.max\_turns} \times \text{adapter\_max\_turns} = \text{total agentic step budget}
$$

With `agent.max_turns: 3` and `claude-code.max_turns: 50`, the agent gets up to 150 agentic steps per session, self-review aside. Setting the adapter's turn limit too low causes the agent to exit mid-task; too high gives it room to explore tangents. The per-turn budget cap acts as the financial backstop regardless of how many steps run.

Codex and the `agent-client-protocol` kind do not expose a second inner-turn cap in Sortie. One turn runs until the agent ends it or `turn_timeout_ms` fires, so orchestrator-level turn, session, and concurrency limits matter more.

## Throttle concurrency

Fewer concurrent agents means lower peak burn rate. These fields control this:

```yaml
agent:
  max_concurrent_agents: 2
  max_concurrent_agents_by_state:
    to do: 1
    in progress: 2
```

`max_concurrent_agents` is the global ceiling. Sortie never runs more than this many workers simultaneously, no matter how many issues are queued. The default is `10`.

`max_concurrent_agents_by_state` adds per-state limits. State keys are lowercased to match your tracker states. In the example above, at most 1 "to do" issue and 2 "in progress" issues run at once, and the combined total never exceeds the global cap of 2.

A conservative starting point: set the global cap to `2`. You can always raise it after watching a few cycles. Running 2 agents in parallel burns half the tokens-per-second of running 4, and gives you time to review results before the bill compounds.

## Choose your model and effort level

If your adapter supports model selection, this is the bluntest cost lever. Cheaper models burn fewer dollars per token, and most routine code tasks (bug fixes, small features, test generation) don't need the most expensive option.

`model` and `effort` live in the extension block of your agent kind. The `claude-code`, `codex`, and `agent-client-protocol` kinds all read `effort` under that name:

```yaml
# Claude Code adapter example
claude-code:
  model: <model-id>
  effort: medium
```

A cheaper model and a lower effort setting are the two bluntest levers you have, and they cost nothing to change. Both are pass-through keys: Sortie forwards the value and does not interpret it, so which models exist, which effort levels each one accepts, and what they cost are the provider's to publish. Check the provider's own model and pricing pages before choosing, because both change often. Leave `effort` out and the agent runs at its own default level.

On `agent-client-protocol`, `model` and `effort` take effect when the runtime's session lists a model option and a reasoning option. Sortie sets each when a session opens, and `sortie validate` raises no warning for either. A runtime that lists no such option draws a warning in the run log and runs its own default, so put the runtime's own switch in `agent-client-protocol.args` or `agent.command` for it. See the [reasoning effort reference](/reference/workflow-config/#adapter-pass-through-configuration) for how each kind reads the key.

If your issues mix routine and hard work, a dispatch rule can give each group its own model and effort level; see [Route issues to a cheaper or a stronger model](/guides/configure-dispatch-rules/#route-issues-to-a-cheaper-or-a-stronger-model). On `agent-client-protocol` a rule also changes the launch switches; see [Change the model and the launch switches on a protocol runtime](/guides/configure-dispatch-rules/#change-the-model-and-the-launch-switches-on-a-protocol-runtime).

Model pricing changes frequently. Check your provider's pricing page before making model decisions.

## Putting it all together

Here's a production WORKFLOW.md snippet that combines the levers above, using the Claude Code adapter as the example:

```yaml
# WORKFLOW.md (cost-conscious production config)
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PLATFORM
  active_states: [To Do, In Progress]
  terminal_states: [Done, Won't Do]
  handoff_state: Human Review

notifications:
  - kind: tracker_comment
    events: [budget.held]      # comment on the issue when a budget holds it

agent:
  kind: claude-code
  command: claude
  max_turns: 3
  max_sessions: 3
  max_tokens: 1500000
  max_cost_usd: 25
  max_daily_cost_usd: 200
  max_concurrent_agents: 2
  max_concurrent_agents_by_state:
    to do: 1
    in progress: 2

claude-code:
  permission_mode: bypassPermissions
  model: <model-id>
  effort: medium
  max_turns: 50
  max_budget_usd: 3

polling:
  interval_ms: 60000

workspace:
  root: /var/sortie/workspaces
---
```

## Calculate your worst case

With the config above, which leaves self-review off, the coding turns of an issue can spend about this much:

| Factor | Value | Source |
|---|---|---|
| Per-turn budget | $3.00 | `claude-code.max_budget_usd` |
| Turns per session | 3 | `agent.max_turns` |
| Sessions per issue | 3 | `agent.max_sessions` |
| **Worst case per issue** | **$27.00** | $3 × 3 × 3 |

The product leaves out some spend:

- **Self-review**, when enabled, adds up to `2 × self_review.max_iterations - 1` turns to each session. At the default of `3` iterations, that is 5 more turns, each with its own $3 budget: $3 × (3 + 5) × 3 = $72.
- **The [credential check](#know-what-the-credential-check-adds)** adds one short request to each attempt that runs it.
- **A turn** can end slightly over its budget.

The issues running at the same time can together spend about this much, if each reaches its worst case:

| Factor | Value | Source |
|---|---|---|
| Worst case per issue | $27.00 | Calculated above |
| Concurrent agents | 2 | `agent.max_concurrent_agents` |
| **Worst case at once** | **$54.00** | $27 × 2 |

`max_tokens` adds a second, independent bound on the same issue: with `max_tokens: 1500000`, cumulative spend across all of an issue's sessions, not counting cache reads, stops at roughly 1.5M tokens. The two bounds are complementary.

`max_cost_usd` bounds the same issue in dollars: with `max_cost_usd: 25`, the estimated cost across all of an issue's sessions stops at roughly $25, below the $27 product above, and it counts cache reads, which the token budget does not. The money check, like the token check, runs inside a session as well as between them.

`max_daily_cost_usd` bounds the whole instance rather than an issue: with `max_daily_cost_usd: 200`, Sortie starts no session once the UTC day's estimated cost reaches $200. At most two sessions run when that happens, because `max_concurrent_agents` is `2`, so the day's total can pass $200 by what those two spend before they finish.

The per-turn dollar cap bounds each turn; the token and dollar budgets bound the issue across sessions. The token check runs inside a session as well as between them, so the overshoot is one usage report rather than one whole session. On `agent-client-protocol`, which reports when a turn ends and has no per-turn budget, that can be a whole turn, and `agent.turn_timeout_ms` limits how long the turn runs.

Treat these figures as close estimates, not hard ceilings: self-review and credential check spend comes on top, and Claude Code decides where a turn stops, so a turn can end slightly over its budget. Real costs will be well below the table because most turns don't exhaust the budget, most sessions succeed early, and `max_budget_usd` is a ceiling, not a target.

## Monitor spending

Start from your question:

| Question | Where to look |
|---|---|
| What has this session or issue cost so far? | [Session view or issue page](#read-costs-on-the-dashboard) |
| How close is the instance to its spend ceiling? | **Budget** card on [Overview](/reference/dashboard/#budget-card) |
| What did each finished run or issue cost? | [History](/reference/dashboard/#history) |
| What caused a spike? | [Analytics](#find-what-caused-a-spike) |
| Which rule, model, or agent costs the most? | [Analytics](#find-what-caused-a-spike) or [`sortie stats`](#report-on-finished-runs) |
| Which prompt template costs the most? | [`sortie stats`](#report-on-finished-runs) |
| How much of an issue's budget is left, for a script? | [JSON API](#query-the-spend-of-one-issue) |
| Is token use rising, and can I get an alert? | [Prometheus](#watch-token-use-in-prometheus) |
| Did a ceiling hold or stop something? | [Logs](#find-ceiling-events-in-the-logs) |

Apart from Prometheus, none of this needs extra infrastructure. On a new installation, [set up sign-in](/guides/set-up-sign-in/) first: until then the dashboard and the API show no figures, unless you configured Sortie to trust the network. Sortie records costs and enforces the ceilings either way.

Costs are estimates at API prices, not your provider's bill. On a subscription, the provider's plan limit can stop an agent before Sortie's ceilings do. **Usage** on [Overview](/reference/dashboard/#usage-on-overview) shows the plan limits that an agent reports.

### Read costs on the dashboard

The dashboard runs by default on `http://localhost:7678`.

- **Session view**: **Est. cost** under **Usage**, while the session runs and after. A finished session adds **Cost per model** if it used more than one, and **Agent reported** for amounts in a vendor's own unit.
- **Issue page**: the cost on each run card, and the total in the **Budget and cost** panel.

Instead of a plain amount, a cost can read ([all wordings](/reference/dashboard/#how-figures-are-written)):

| Reading | Meaning |
|---|---|
| "unpriced" | No rate prices the model, and the agent reported no US dollar amount for it. |
| A cut, underlined amount | A [lower bound](/reference/dashboard/#lower-bounds-and-hints). The ceilings still count the known part. Hover it for the reason. |
| "not measured" | The running session has reported no token figure yet. |
| "N/A" | The finished run has no token figure. Hover it for the reason. |
| An amount such as "7.08 cr" | In **History** and on run cards, the agent's own unit in place of a missing cost. |

### Find what caused a spike

1. Open [Analytics](/reference/dashboard/#analytics) and choose a range. It totals the cost and charts it by when each agent turn ended, in bars of 5 minutes to a month.
2. Select the bar of the spike. The sessions behind it are listed under the chart, the largest share first.
3. Compare the breakdowns by rule, model, and agent.

**History** and **Analytics** open on cost until you choose tokens with the [**Tokens** and **Cost** switch](/reference/dashboard/#tokens-and-cost-switch).

### Set the prices

Common models need no setup. Sortie prices them from a table built into the binary, which works without network access, and refreshes it with a daily download.

Edit WORKFLOW.md before the runs you want priced: Sortie prices a run [once, when it finishes](/reference/workflow-config/#recorded-costs). An edit applies on the next poll tick without a restart, and past costs stay as they are.

#### Price a model the table does not list

Key an entry by the model name your agent reports, and set all four [rates](/reference/workflow-config/#token_rates) in USD per million tokens. The zeros are placeholders; left in, they price the model at $0.00:

```yaml
token_rates:
  my-local-model:
    input_per_mtok: 0.00
    output_per_mtok: 0.00
    cache_read_per_mtok: 0.00
    cache_write_per_mtok: 0.00
```

If you leave a rate out, [`sortie validate`](/reference/cli/#validate) warns with `token_rates.model_incomplete`, and a run that spends that token class gets a lower bound as its cost.

To check the entry, find the model's row on [Prices](/reference/dashboard/#prices) once the edit has loaded. **Priced by** reads "Model entry", and no rate reads "not set". The row appears once the workflow names the model as a `model` or a run has used it.

#### Override one rate of a listed model

Set the rate you want to change. Sortie takes the others from the table:

```yaml
token_rates:
  claude-sonnet-4-5:
    input_per_mtok: 0.00
```

Don't use an agent kind such as `claude-code` as the key, unless you want every model of that kind priced alike. `sortie validate` warns about such an entry with `token_rates.per_kind`.

#### Use your own price table

If you negotiated prices, or need figures that don't change with a release, name a file in the [LiteLLM price list format](/reference/workflow-config/#price-table-format):

```yaml
price_table:
  replace_file: ./prices.json
```

Your file replaces the built-in and downloaded tables, so a model it does not list stays unpriced, unless a `token_rates` entry covers it or the agent reports a US dollar amount for it. A relative path starts at the directory of WORKFLOW.md.

If the file cannot be loaded, Sortie refuses to start, or keeps the previous configuration on a reload. There is no fallback to the built-in table.

To keep the table on a server, set `price_table.replace_url` instead. Setting both is an error. Until the first download from that address has passed validation, the built-in and downloaded tables price runs. **In force** on **Prices** shows whether your table is in use.

#### Stop the price download

Sortie downloads the current price list at startup and once a day. On a restricted or audited network, set `price_table.fetch: false` or `SORTIE_PRICE_TABLE_FETCH=false`. The built-in table keeps pricing runs. See [runtime download](/reference/workflow-config/#runtime-download) for details.

#### Turn the built-in table off

Set [`price_table.embedded: false`](/reference/workflow-config/#price_table) to price runs from `token_rates`, the download, or your own table. With none of those available, **History** and **Analytics** show tokens, and the session view shows the US dollar amount the agent reported, or "unpriced".

### Query the spend of one issue

These calls read an [API token](/guides/create-api-tokens/#create-a-token) with the role `viewer` or higher from the file `sortie-token`. A refused call prints its error.

**While a session runs**, read the issue's running entry for its spend and what is left of its budget:

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/MT-649 |
  jq '.error // (.running | {
      used_tokens,
      tokens_left: (if .budget_tokens != null and .used_tokens != null then .budget_tokens - .used_tokens else null end),
      sessions_after_this: (if .budget_sessions != null and .used_sessions != null then .budget_sessions - .used_sessions - 1 else null end),
      used_tokens_complete,
      issue_estimated_cost_usd,
      issue_cost_status
    })'
```

With `max_tokens: 500000` and `max_sessions: 5`, an issue whose third session is running (two have finished) might print:

```json
{
  "used_tokens": 112300,
  "tokens_left": 387700,
  "sessions_after_this": 2,
  "used_tokens_complete": true,
  "issue_estimated_cost_usd": 0.49872,
  "issue_cost_status": "estimated"
}
```

| Field | How to read it |
|---|---|
| `used_tokens` | The count the ceiling compares: finished sessions plus the running one, without cache reads. |
| `tokens_left` | `null` without `max_tokens`, or while `used_tokens` is `null` because no spend is known yet. An upper bound while `used_tokens_complete` is `false`. |
| `sessions_after_this` | Sessions the issue can still get after the running one. `0` or less means this is the last. `null` without `max_sessions`. |
| `used_tokens_complete` | `false` when some spend went unrecorded, and until the running session reports its first figure. |
| `issue_estimated_cost_usd` | `null` when `issue_cost_status` is `unpriced` or `unmeasured`, and a lower bound when it is `partial`. |

If every value is `null`, the issue has no running session. When a ceiling holds it, `.budget_exhausted` has the `reason`, `used_tokens`, `budget_tokens`, `used_usd`, and `stopped_in_flight`. A figure Sortie did not read is `null`, such as `used_usd` without `max_cost_usd`.

To list every running issue, replace `/api/v1/MT-649` with `/api/v1/state` and `.running` with `.running[]`. The [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) defines each key.

**For the finished runs**, read `history.totals`, whether or not a session is running:

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/MT-649 |
  jq '.error // .history.totals'
```

The answer is `null` until the issue's first run finishes. An issue Sortie does not know prints an `issue_not_found` error.

When `tokens_complete` is `false`, the token figures are lower bounds, because a run has no token figure or a turn's usage was not fully reported. `unmeasured_runs` counts the runs without a token figure, `unmeasured_cause` says why, and `vendor_amounts` sums what the runs reported in units other than US dollars.

**To see which runs cost the most**, list them and sort by cost:

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- 'http://127.0.0.1:7678/api/v1/runs?issue=MT-649&limit=200' |
  jq '.error // ([.runs[] | {run_id, status, tokens: .uncached_tokens, estimated_cost_usd}]
      | sort_by(.estimated_cost_usd) | reverse | .[])'
```

Runs without a cost come last. The call covers the newest 200 runs; the [run history reference](/reference/http-api/#get-apiv1runs-run-history) explains paging and every field.

### Report on finished runs

`sortie stats` sums the recorded cost of finished runs from the local database, over a range you choose:

```sh
sortie stats --since 24h WORKFLOW.md
```

The report breaks the cost down by outcome, coding agent, dispatch rule, prompt template, and model, among others. Runs without a recorded cost show tokens and no dollars. For a script, add `--format json`, which also gives the spend per period, from 5 minutes to a month. The [`stats` reference](/reference/cli/#stats) has the flags, the range forms, and every field.

### Watch token use in Prometheus

`sortie_tokens_total` counts tokens, not dollars. Its `type` label is `input`, `output`, `cache_read`, or `cache_write`. Input already includes both cache types, so don't add up all four.

This query gives the average input tokens per second over the last hour, for each model. For tokens per hour, replace `rate` with `increase`:

```promql
sum(rate(sortie_tokens_total{type="input"}[1h])) by (model)
```

A run that used several models counts each model's tokens under [that model](/reference/prometheus-metrics/#the-model-label). For the scrape and for alerts on token use, see [monitor with Prometheus](/guides/monitor-with-prometheus/).

### Find ceiling events in the logs

The log records what ran, not what each run cost. The records of a hold, a stop, or an incomplete count also carry the spend and the limit:

- `used_tokens` and `budget_tokens` in the [token ceiling events](#find-token-ceiling-events-in-the-log)
- `used_usd` and `budget_usd` in the records of the [issue's money budget](/guides/monitor-with-logs/#money-budget) and of the [instance spend ceilings](/guides/monitor-with-logs/#instance-spend-ceiling)

### Let the agent watch its budget

An agent can call the `cost_budget` tool during a session to read its issue's spend and what is left. Tell it in the prompt to wrap up with room to spare, because the reading can lag behind the figure the ceiling compares. Sortie updates it when usage arrives, normally at most once every two seconds, and a figure that comes sooner waits for the next one.

See [how to use agent tools in prompts](/guides/use-agent-tools-in-prompts/#guide-the-agent-to-watch-the-token-budget) for the prompt pattern, and the [`cost_budget` reference](/reference/agent-extensions/#cost_budget) for the response.
