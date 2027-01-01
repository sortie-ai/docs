---
title: "Claude Code Adapter"
description: "Claude Code agent adapter reference: configuration, session lifecycle, JSONL event stream, token accounting, errors, SSH remote execution, and auth."
author: Sortie AI
date: 2026-04-26
weight: 100
url: /reference/adapter-claude-code/
---
The Claude Code adapter connects Sortie to the [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) via subprocess management. It launches Claude Code in headless mode with `--output-format stream-json`, reads newline-delimited JSON (JSONL) from stdout, and normalizes events into Sortie's own event vocabulary. Registered under kind `"claude-code"`.

Each turn spawns an independent subprocess.

See also: [WORKFLOW.md configuration](/reference/workflow-config/) for the full `agent` schema, [environment variables](/reference/environment/#agent-runtime-variables) for `ANTHROPIC_API_KEY` and provider routing, [error reference](/reference/errors/#agent-errors) for all agent error kinds, [how to write a prompt template](/guides/write-prompt-template/) for template authoring.

---

## Configuration

The adapter reads from two configuration sections in [WORKFLOW.md front matter](/reference/workflow-config/): the generic `agent` block (shared by all adapters) and the `claude-code` extension block (pass-through to the Claude Code CLI).

### `agent` section

These fields control the orchestrator's scheduling behavior. They are not passed to the Claude Code CLI.

| Field | Type | Default | Description |
|---|---|---|---|
| `kind` | string | `claude-code` | Must be `"claude-code"` to select this adapter. |
| `command` | string or list | `claude` | Path or name of the Claude Code binary, resolved from `PATH` at session start. Read only when this kind is the default kind: a dispatch rule that routes to `claude-code` while another kind is the default launches `claude`, not that kind's `agent.command`. See [`agent.command`](/reference/workflow-config/#agent) for the list form. |
| `max_turns` | integer | `20` | Maximum Sortie turns per worker session. The orchestrator runs up to this many turns, re-checking tracker state after each one. |
| `max_sessions` | integer | `0` (unlimited) | Maximum completed worker sessions per issue before the orchestrator stops retrying. `0` disables the budget. |
| `max_concurrent_agents` | integer | `10` | Global concurrency limit across all issues. |
| `turn_timeout_ms` | integer | `3600000` (1 hour) | Total timeout for a single turn. The orchestrator cancels the turn when exceeded. |
| `read_timeout_ms` | integer | `5000` (5 seconds) | Timeout for startup and synchronous operations. |
| `stall_timeout_ms` | integer | `300000` (5 minutes) | Maximum time between consecutive events before the orchestrator treats the session as stalled. `0` or negative disables stall detection. |
| `stop_grace_ms` | integer | `5000` (5 seconds) | How long the adapter waits for the subprocess to exit on its own after a graceful termination signal, before it force-terminates the process group. Must be positive. |
| `max_retry_backoff_ms` | integer | `300000` (5 minutes) | Maximum delay cap for exponential backoff between retry attempts. |

```yaml
agent:
  kind: claude-code
  command: claude
  max_turns: 5
  max_sessions: 3
  max_concurrent_agents: 4
  stall_timeout_ms: 300000
```

### `claude-code` extension section

These fields are adapter-specific, and each maps to a Claude Code CLI flag. `permission_mode` and `session_persistence` are checked before any run starts; see [validate-time checks](#validate-time-checks). Every other value reaches the CLI as written and unvalidated by Sortie, except `mcp_config`, which the generated configuration supersedes; see [Sortie's own tools and the mcp_config field](#sorties-own-tools-and-the-mcp_config-field). Consult `claude --help` on your installed version for what each flag accepts and how the CLI reacts to an invalid value.

| Field | CLI flag | Type | Default | Description |
|---|---|---|---|---|
| `permission_mode` | `--permission-mode` | string | _(see below)_ | Permission behavior for tool calls. `bypassPermissions` is the only value Sortie accepts. See [Permission mode](#permission-mode). |
| `model` | `--model` | string | _(CLI default)_ | LLM model identifier (e.g., `<model-id>`). |
| `fallback_model` | `--fallback-model` | string | _(none)_ | Alternate model identifier, forwarded unchanged. See [Fallback model scope](#fallback-model-scope). |
| `max_turns` | `--max-turns` | integer | _(CLI default)_ | Claude Code's internal agentic turn budget per invocation. Forwarded only when greater than `0`. |
| `max_budget_usd` | `--max-budget-usd` | number | _(none)_ | Cost cap in USD, forwarded only when greater than `0`. The adapter spawns one CLI invocation per turn, so the flag reaches the CLI once per turn with the same value. What the CLI does with it is Claude Code's to document. |
| `effort` | `--effort` | string | _(CLI default)_ | Inference effort level, forwarded to the CLI on every turn and unvalidated by Sortie. See `claude --help` for the accepted values on your installed version, and [Reasoning effort](#reasoning-effort) for the interaction with `CLAUDE_CODE_EFFORT_LEVEL`. |
| `allowed_tools` | `--allowedTools` | string | _(none)_ | Tool allowlist, forwarded verbatim as a single argument. Sortie neither parses nor validates the value. |
| `disallowed_tools` | `--disallowedTools` | string | _(none)_ | Tool denylist, forwarded verbatim as a single argument. Sortie neither parses nor validates the value. |
| `system_prompt` | `--append-system-prompt` | string | _(none)_ | Additional text appended to Claude Code's system prompt. |
| `mcp_config` | `--mcp-config` | string | _(none)_ | Path to an operator-supplied MCP server configuration file. Sortie does not forward this path unchanged; see [Sortie's own tools and the mcp_config field](#sorties-own-tools-and-the-mcp_config-field). |
| `session_persistence` | `--no-session-persistence` | boolean | `true` | Whether Claude Code persists session history to disk. `false` is refused before any run starts, because the adapter resumes a session from the file that flag suppresses. See [Session persistence and resume](#session-persistence-and-resume). |

```yaml
claude-code:
  permission_mode: bypassPermissions
  model: <model-id>
  fallback_model: <fallback-model-id>
  max_turns: 50
  max_budget_usd: 5
  effort: high
  allowed_tools: "Edit,Write,Bash"
  mcp_config: ./mcp-servers.json
```

### `agent.max_turns` vs. `claude-code.max_turns`

These two fields have the same name but control different systems.

| Field | Controls | Scope |
|---|---|---|
| `agent.max_turns` | Sortie's orchestrator turn loop | How many times the orchestrator runs a turn per worker session. |
| `claude-code.max_turns` | Claude Code's internal agentic loop | How many agentic steps Claude Code takes within a single turn. |

With `agent.max_turns: 5` and `claude-code.max_turns: 50`, the orchestrator runs up to 5 turns. Within each turn, Claude Code takes up to 50 agentic steps. The total agentic step budget per session is at most 250.

Setting `claude-code.max_turns` too low causes Claude Code to exit mid-task. Setting `agent.max_turns` too low causes the orchestrator to stop re-invoking the agent before the issue is resolved.

### Fallback model scope

The adapter forwards `fallback_model` to `--fallback-model` unchanged and does not validate or interpret it. The value may name a single model or a comma-separated list. Which failure classes Claude Code treats as fallback-eligible, and any limit on how many models a chain may name, are the CLI's own behavior; see the [external references](#external-references) for where to look it up.

Whatever the CLI decides applies only within the current invocation. The adapter spawns one CLI invocation per turn, and each turn starts that invocation with the configured primary model.

### Reasoning effort

The meaning of an unset, empty, and non-string `effort` is set out under [adapter pass-through configuration](/reference/workflow-config/#adapter-pass-through-configuration). This section covers what is specific to Claude Code.

Claude Code lets the `CLAUDE_CODE_EFFORT_LEVEL` environment variable outrank `--effort`. While `claude-code.effort` is set, every launch of the session withholds that variable, locally and over SSH: a local launch removes it from the subprocess environment, and a remote launch neither carries it nor lets the remote shell pass on the host's own value. While `effort` is unset, the variable keeps its effect.

When Claude Code does not recognize the `--effort` value, it runs at the model's default level and writes a standard-error line starting `Warning: Unknown --effort value`. On a turn that otherwise succeeds, the adapter logs the first such line once per session at `WARN`, with the message `reasoning level not applied by the agent` and the attributes `agent_kind`, `effort`, and `line`.

### Sortie's own tools and the `mcp_config` field

Sortie generates one MCP server configuration per session, declaring a `sortie-tools` stdio server that exposes Sortie's own tools to the agent. The adapter never passes the raw `claude-code.mcp_config` value to `--mcp-config`. It passes the generated servers in one of two forms.

On a local launch the adapter writes a derived file, `.sortie/claude-mcp.json`, and passes its path. Both forms mark the `sortie-tools` member `alwaysLoad` and name each operator HTTP header value by an environment variable, `${SORTIE_MCP_HEADER_<n>}`, instead of holding the value; Sortie sets those variables in the runtime's environment. The derived file keeps the `env` block, so it carries the same secrets as the generated one.

On an SSH launch no file is passed, because a host path names nothing on the worker host. The adapter passes the servers as an inline JSON document on `--mcp-config`. In it, `sortie-tools` is an HTTP server at the address of the launch's reverse forward, with an `Authorization` header that refers to `${SORTIE_TOOL_SERVER_BEARER}`. Operator HTTP servers appear with their URLs, and operator stdio servers are left out. See [delivery over SSH](/reference/agent-extensions/#delivery-over-ssh).

When `claude-code.mcp_config` names an operator-supplied file, Sortie reads it, parses its `mcpServers` object, and inserts the `sortie-tools` entry into it before writing the merged result. A relative path resolves against the directory containing `WORKFLOW.md`. If the operator's file already defines a server named `sortie-tools`, generation fails with a name-collision error rather than silently overwriting it. If the file is missing, unreadable, or not valid JSON, generation fails with the underlying error.

### Session persistence and resume

The adapter passes `--session-id <uuid>` on the first turn of a session that starts new. Every other turn carries `--resume <session_id>` instead: each later turn of that session, and the first turn of a session that continues one the orchestrator handed back from an earlier attempt. `--resume` reads the session file Claude Code wrote to disk.

`session_persistence: false` passes `--no-session-persistence`, and Claude Code then writes no session file for `--resume` to read. Sortie refuses that configuration before any run starts, as the `agent.kind.session_resume` error under [validate-time checks](#validate-time-checks).

The [credential-verification session](/reference/workflow-config/#credential-verification) a worker attempt opens before its working session always carries `--no-session-persistence` on top of whatever `claude-code.session_persistence` says, along with `--tools ""` and `--strict-mcp-config`, so that one extra session asks for no tools, reaches no MCP server, and writes no session file for the CLI to keep. It leaves no leftover conversation behind for this reason, unlike a kind whose runtime has no such flag and instead deletes the conversation explicitly.

The same session also carries `--safe-mode`, which leaves out the instruction files, plugins, skills, hooks, and MCP servers, and `--system-prompt` with a short fixed prompt in place of Claude Code's own. It does not send `claude-code.system_prompt`. The login, the model, and the `env` block of Claude Code's own settings still apply, so the request reaches the endpoint the working session uses. A Claude Code build that rejects one of these flags and exits before it responds is checked once more without them, after a warning in the log.

The refusal is unconditional. It does not depend on `agent.max_turns`, on the configured reactions, on the retry budgets, or on `tracker.handoff_state`, and a single-turn budget does not lift it.

Leaving `session_persistence` unset, or setting it to `true`, resumes normally. `agent.max_turns` defaults to `20`, so a session ordinarily runs more than one turn.

### When the earlier session is gone

Sortie hands an issue its earlier session back on a continuation, including one still queued when Sortie restarts, and on the retry after a stall while Sortie keeps running. Before it passes `--resume`, the adapter looks for that session's journal, `projects/<dir>/<session-id>.jsonl` under `$CLAUDE_CONFIG_DIR` or `~/.claude`, on the host that runs the session, over SSH for a remote session. [`agent.read_timeout_ms`](#agent-section) bounds the look.

When the journal is missing, because the session was deleted or expired or never existed, or when the look gets no answer within that bound, the session starts new instead of failing. The session takes a fresh ID, its first turn carries `--session-id` and no `--resume`, and the log carries one `WARN` line:

```text
session resume not continued, starting new session
```

The line carries `component` `claude-adapter`, `resume_id` with the ID that could not be continued, and `resume_verdict` `replaced` when the journal is missing or `unknown` when the look got no answer. A look that failed also carries `error` with the cause. The issue keeps working: the retry or continuation that asked for the session runs on a new one instead of failing again on every attempt.

The new session holds none of the earlier conversation. Its first prompt is the full prompt template, and the issue comments earlier sessions of the issue were given reach it again as the [comment feed](/reference/workflow-config/#comment_feed) describes. An SSH connection that fails during the look fails the session start with `port_exit` and no new session starts.

A journal that exists but whose history was damaged by hand counts as present, and the resume proceeds. The adapter runs no integrity check on it.

### Permission mode

Set `permission_mode: bypassPermissions`, or leave the field out. Those are the only two configurations that pass validation.

`bypassPermissions` approves every tool call without prompting. Every run is unattended, so a mode that can stop and prompt has nobody to answer it, and the `claude-code.permission_mode.interactive` error refuses any other value before the run rather than letting the session reach the prompt. The check is an allowlist rather than a list of known-asking modes, so a mode the CLI adds later is also refused until someone establishes what it does headless.

With the field absent the adapter passes `--dangerously-skip-permissions` instead, which bypasses the same checks. Which permission modes the CLI itself offers, and what each one does, is Claude Code's to document; see the [external references](#external-references).

### Runtime-denied tool calls

Under the launch flags Sortie passes, Claude Code exposes no route for answering a permission request: the runtime denies the call itself and carries on. The adapter recognizes that denial, reports it as a `notification` event, and takes one of two paths.

| Denied tool | Consequence |
|---|---|
| `AskUserQuestion` | A genuine question addressed to a person. The attempt ends at once with the [`turn_input_required`](/reference/errors/#agent-errors) error, is not retried, and is recorded with status `needs_person`. An ordinary run [parks its issue](/reference/state-machine/#runs-that-wait-for-a-person). |
| Any other tool | A request for consent to act, already denied by the runtime. The session continues, and the agent may reach the result another way. |

---

## Validate-time checks

When `agent.kind` is `claude-code`, the [`sortie validate`](/reference/cli/#validate) pipeline runs two checks over the `claude-code` block in addition to the generic preflight validation. Neither builds an adapter nor launches a subprocess, and both run at startup and on every workflow reload, so the verdict is identical in all three places. The first is declared by the adapter itself; the second is a generic preflight rule that reads the blocking key this adapter declares.

### Errors

| Check | Condition | Message |
|---|---|---|
| `claude-code.permission_mode.interactive` | `claude-code.permission_mode` is set to any value other than `bypassPermissions` | `claude-code.permission_mode is set to a value that lets the agent stop and ask for approval, and an unattended run has no one to answer; only "bypassPermissions" is supported` |
| `agent.kind.session_resume` | `claude-code.session_persistence` is the boolean `false` | `claude-code.session_persistence stops this agent kind from resuming a session across separate agent launches, but Sortie resumes an issue's earlier session on a continuation, including one queued before a restart, and on the retry after a stall while Sortie keeps running, and every such turn fails. Change claude-code.session_persistence, or use an agent kind that can resume a session.` |

An absent `permission_mode` draws nothing: the adapter passes `--dangerously-skip-permissions`, which bypasses the same checks.

An absent `session_persistence`, and the value `true`, draw nothing. So does a value whose YAML type is not a boolean, such as the quoted string `"false"`: the adapter reads a wrong-typed value as the default `true`, and the check reads it the same way, so the configuration validates and the flag is not passed. Both checks run for every agent kind the configuration can reach, so a `claude-code` block that only a [dispatch rule](/reference/workflow-config/#dispatch) routes to is checked as well.

---

## Session lifecycle

### Session start

Validates the workspace path and resolves the agent binary. No subprocess is spawned.

1. Validates that the workspace path is a non-empty absolute path pointing to an existing directory.
2. Resolves the `command` from `PATH`. In SSH mode, resolves the local `ssh` binary instead; the agent command resolves on the remote host.
3. When the orchestrator hands back a session ID from an earlier run, checks that the earlier session's journal exists under Claude Code's home on the host that runs the session. A journal that exists makes the session adopt that ID. Otherwise the session [starts new](#when-the-earlier-session-is-gone). A session with no earlier ID generates a v4 UUID.
4. The session records the workspace path, resolved binary, session ID, and SSH configuration for later turns to use.

**Errors:**

| Condition | Error kind |
|---|---|
| Empty or non-existent workspace path | `invalid_workspace_cwd` |
| Workspace path is not a directory | `invalid_workspace_cwd` |
| Agent binary not found in `PATH` | `agent_not_found` |
| SSH binary not found (SSH mode) | `agent_not_found` |
| SSH connection fails while the earlier session's journal is checked (SSH mode) | `port_exit` |

### Turn

Spawns a Claude Code subprocess, reads JSONL events from stdout, and delivers them to the orchestrator as they arrive.

1. Builds the CLI argument list from session state and pass-through configuration.
2. Spawns the subprocess in the workspace path, with the parent process environment (less `CLAUDE_CODE_EFFORT_LEVEL` while `effort` is set, see [Reasoning effort](#reasoning-effort)), and with the shutdown behavior described under [process shutdown](#process-shutdown).
3. Reads stdout one line at a time (64 KB initial buffer, 10 MB maximum line length); stderr is drained separately.
4. Parses each line as JSON. A line that fails to parse becomes a `malformed` event, and reading continues.
5. Reaps the subprocess as soon as it exits and terminates its process group. This does not cut short output collection, since the adapter still holds both pipe ends open. After the reap, stdout and then stderr each get a fixed five seconds to finish, so a descendant process that inherited an output handle and outlived the agent cannot hold the turn open. Stderr is re-emitted at WARN level on any failing turn.
6. Classifies the outcome, ending the turn with a recorded session ID, exit reason, and cumulative token usage.

**Session management flags:**

| Condition | CLI flag |
|---|---|
| First turn of a session that starts new, including one whose earlier session is gone | `--session-id <UUID>` |
| Subsequent turns, and the first turn of a session that continues an earlier one | `--resume <UUID>` |

Every invocation includes `--output-format stream-json` and `--verbose`.

### Session stop

Terminates a running subprocess. Safe to call when no subprocess is active.

1. Sends a graceful shutdown signal to the process group (POSIX: `SIGTERM`; Windows: `CTRL_BREAK_EVENT`).
2. Waits up to `stop_grace_ms` for the process to exit.
3. Force-terminates the process tree if still running (POSIX: `SIGKILL` to process group; Windows: `TerminateJobObject`).

---

## Process shutdown

By default, stopping a running subprocess sends an immediate kill signal, giving the agent process no chance to flush output buffers, close network connections, or emit final token-usage events. Sortie overrides that default: it sends a graceful shutdown signal instead (POSIX: `SIGTERM`; Windows: `CTRL_BREAK_EVENT` via the process group) and waits up to `stop_grace_ms` before force-killing the process (POSIX: `SIGKILL`; Windows: `TerminateJobObject`).

This applies whenever Sortie stops the subprocess, whether the orchestrator initiated it (a reconciliation kill, stall detection, or a turn timeout) or Sortie itself received a shutdown signal.

On all platforms, the subprocess runs in its own process group. On Windows, it is additionally assigned to a Job Object with `KILL_ON_JOB_CLOSE`, so the entire process tree (including MCP servers and other children) is terminated on shutdown or if Sortie crashes. The subprocess starts suspended and is resumed only after that assignment succeeds, so nothing it spawns can run before the job takes effect.

A failed assignment logs WARN `process group assignment failed` and the turn's subprocess runs without a job; a failed resume logs WARN `process resume failed` and ends that turn as `turn_failed` with error kind `port_exit`.

A turn whose context is already done when the resume is reached, by cancellation or by its deadline, is never resumed: Sortie terminates the subprocess before it runs, logs no resume warning, and the turn ends as `turn_cancelled`. Because Claude Code launches a fresh subprocess every turn, a resume that keeps failing fails each subsequent turn the same way rather than only the first.

Session stop follows the same shape: it sends the graceful signal, waits up to `stop_grace_ms`, and force-kills the process group if the wait elapses. If the stop request is itself interrupted before the grace period elapses, the process group is still force-killed and the interruption is reported as the error.

---

## Event stream

Claude Code emits one JSON object per line on stdout. The adapter parses each line and maps it onto Sortie's [normalized event vocabulary](/guides/write-custom-agent-adapter/), so what reaches the orchestrator, the logs, and the dashboard is the same set of events every adapter produces. The CLI's own message types and result payload are Claude Code's to define; see [external references](#external-references).

Two mappings carry consequences a user can act on. A tool call the runtime denies becomes a `notification`, and a denied question to the user also ends the attempt with `turn_input_required`; see [runtime-denied tool calls](#runtime-denied-tool-calls). A line that fails to parse becomes a `malformed` event, truncated, rather than failing the turn.

---

## Token accounting

Reported token counts are cumulative over the whole session the orchestrator opened, across every turn of it, and never decrease. Streamed `assistant` events supply a provisional figure while a turn runs. When the turn's process exits, the turn's `result` events settle its figure, and Claude Code's [session journal](#session-journal) settles a turn they do not cover. A run's `usage_provenance` names the stream as source `output` with strategy `live`, and the journal as source `journal` with strategy `records`. For this kind's declaration beside every other kind's, see the [usage reporting table](/reference/workflow-config/#usage-reporting-by-agent-kind); for what provenance, completeness, and a lower bound mean across kinds, see [spend measurement](/concepts/spend-measurement/).

### Accumulation logic

1. Each `assistant` event carrying a `usage` object contributes a provisional per-message figure, keyed by the message id. Claude Code repeats one message id across every streamed event of the same model request and grows the usage object as the response generates, so the adapter keeps the largest value seen per id rather than summing the repeats.
2. A `token_usage` event is emitted the first time a message id is seen, and not again for that id, so the count matches API requests rather than stream events.
3. When the process exits, the `model_usage_since_last_result` member of the turn's `result` events settles the turn's contribution to the run's total, replacing the provisional one. The member is a per-model figure for the requests the process made since its previous `result`, sub-agent requests included. A process can emit more than one `result`, for example when a background sub-agent finishes after the main reply, and the adapter combines the members of every `result` of the turn; an empty member adds nothing. The adapter keeps each model key, sub-agent models included, as a per-model count of its own (see [the model label](/reference/prometheus-metrics/#the-model-label)). The reported snapshot is raised against the highest snapshot already reported, so settling never lowers a figure the turn already published.
4. The adapter does not read the `result` event's top-level `usage`, `modelUsage`, or `total_cost_usd`. The top-level `usage` leaves out sub-agent requests, and the other two span every process of the session, earlier runs included. See [how to use sub-agents](/guides/use-subagents-with-sortie/#account-for-sub-agent-costs).
5. A `result` member that is absent or not an object, or a model entry missing a count, leaves the turn to the session journal.
6. `input_tokens` is the sum of the plain input count, cache-read tokens, and cache-creation tokens. `cache_read_tokens` and `cache_write_tokens` carry the two cache counts separately as disjoint subsets of input. `total_tokens` is computed as `input_tokens + output_tokens` rather than read from any vendor total.

### Reported amount

Each model entry of `model_usage_since_last_result` also carries `costUSD`, the US-dollar cost of that model's requests since the previous `result`. The adapter records it per model as an amount the agent reported, beside the token counts, and adds each turn's amount to the run's. A `costUSD` of `0` beside tokens, an entry without `costUSD`, and a turn the session journal settles add no amount for that model and mark its amount as a lower bound for the rest of the session; the journal carries no cost. How Sortie prices a run from this amount when its price table does not list the model is under [spend measurement](/concepts/spend-measurement/).

### Session journal

Claude Code writes one line to its session journal for each model request it completes. The journal lives under Claude Code's home on the host that ran the session, `$CLAUDE_CONFIG_DIR` when set and non-empty and `~/.claude` otherwise, at `projects/<dir>/<session-id>.jsonl`. A sub-agent writes its own journal at `projects/<dir>/<session-id>/subagents/agent-<id>.jsonl`, and the adapter reads the sub-agent journals that a `task_started` stream event or the session journal names. `<dir>` is derived from the working directory the latest `system/init` event reports, or from the workspace path before the first one.

The adapter reads the journal when a continued session starts and when a turn ends that the stream did not settle. [`agent.read_timeout_ms`](#agent-section) bounds each read. A missing session journal fails the read, and a missing sub-agent journal adds nothing. Any other failed read logs `session journal read failed` at debug level. A failed read counts nothing, and the turn keeps the figure it streamed.

### Continuing a session

Every turn is a new `claude` process, and a run can resume a session that earlier runs used. A resumed process replays no earlier message, and `model_usage_since_last_result` counts only that process's own requests, so the run's total counts only what the run added, whatever Claude Code release runs it.

When a continued session starts, the adapter reads the session journal and treats every request it already holds as history that no later read counts. When that read fails, or finds no session journal, the adapter reads the journal again at each turn end until a read completes. Turns the stream settles in the meantime still count exactly.

### Interrupted turns

A turn that reached the model and ends without a `result`, because the process was stopped, cancelled, killed, or crashed, or exited without one, settles from the session journal: the requests the journal holds that the run has not counted yet take the place of their provisional figures. The run's figure keeps, per token count, the larger of the journal's and the streamed one, because a reported figure never decreases. When the journal holds nothing uncounted, the streamed figure stands.

A request still in flight when the process ends has no journal line, and a kill right after a request completes can lose that request's line, so a turn settled this way is never complete. Its spend counts as unaccounted: the run's `usage_completeness` reads `lower_bound`, and `used_tokens_complete` on the [`cost_budget` tool](/reference/agent-extensions/#cost_budget) reads `false`. A turn whose `result` arrived but whose member could not be read also settles from the journal, and is complete when every journal line reads.

A turn whose process exited `0` after a message or tool call from the agent, with no `result`, stops counting as unaccounted when a later turn of the same session settles from the journal with every request of the session counted. A stopped, cancelled, killed, or crashed turn keeps counting, and so does a turn that ended in an error result.

### Model tracking

The `model` field from `assistant` events (e.g., `<model-id>`) is captured and included in `token_usage` events. It names the model for tokens no per-model count claims, such as the provisional figures streamed before the `result` event arrives.

### API timing

The adapter measures wall-clock time between events to estimate per-request API latency:

- A monotonic timer starts after `system/init` (first API call) and after each `user` event (subsequent API calls).
- The timer stops when the next `assistant` event with usage data arrives.
- The `token_usage` event reports this measured duration as how long the API request took.
- If per-request timing is available, the turn-level `duration_api_ms` from the `result` event is not re-emitted to avoid double-counting.

---

## Usage limits

The adapter reports the plan limits of a Claude subscription from the stream, with no request of its own. Every `rate_limit_event` the CLI emits names one limit, and the adapter reports it to the dashboard and to the `rate_limits` member of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state). A session on an API key sends no `rate_limit_event`, so it reports no limits.

| `rateLimitType` | Label |
|---|---|
| `five_hour` | `5-hour limit` |
| `seven_day`, `seven_day_overage_included` | `Weekly limit` |
| `seven_day_opus` | `Weekly Opus limit` |
| `seven_day_sonnet` | `Weekly Sonnet limit` |
| `overage` | `Extra usage limit` |

A `rate_limit_event` that names no type reports the limit as `Usage limit`. The event's `status` maps to the window status: `allowed` is `allowed`, `allowed_warning` is `warning`, and `rejected` is `exhausted`. The event's `utilization`, a fraction that can exceed 1, becomes the share used. An `allowed` event carries no `utilization`, so such a limit shows its status and its reset time and no share until the CLI warns. The reset time is the event's `resetsAt`.

A newer report of a limit replaces the older one, and a limit the stream stops mentioning stays until its reset time passes. How a limit that is reached ends a turn is under [turn outcome](#turn-outcome).

---

## Tool call tracking

The adapter observes tool execution by correlating `tool_use` and `tool_result` content blocks.

### Correlation

1. An `assistant` message containing a `tool_use` block records the tool's name, kind and main argument, and a start time, keyed by the block's `id`.
2. A `user` message containing a `tool_result` block looks up the matching `tool_use_id`.
3. On a match, the adapter emits a `tool_result` event carrying the tool's name, kind and main argument, how long the call took since that start time, and whether it errored (from the `is_error` field on the content block).

### Tool kind and argument

Six Claude Code tools report a kind and one main argument, read from a single member of the call's `input`:

| Tool | Kind | Argument |
| --- | --- | --- |
| `Bash` | `shell` | `command` |
| `Read` | `read` | `file_path` |
| `Write` | `edit` | `file_path` |
| `Edit` | `edit` | `file_path` |
| `NotebookEdit` | `edit` | `notebook_path` |
| `Skill` | `skill` | `skill` |

The adapter reads no other member of the input, so the event never carries a call's other inputs, such as the content written by `Write` or the `args` of a `Skill` call. A call has no argument when its input is not an object or the member is absent or not a string.

Every other built-in tool reports its name only, with no kind and no argument. An MCP tool, which Claude Code names `mcp__{server}__{tool}`, is reported as `{server}.{tool}`, such as `github.get_issue`, and also has no kind and no argument.

The [HTTP API reference](/reference/http-api/) lists the members that serve these values, and the [session view](/reference/dashboard/#session-view) shows how they appear.

### Tool error formatting

When a `tool_result` carries `is_error: true`, the adapter extracts the error text and applies three transformations:

1. **XML stripping:** If the text is wrapped in `<tool_use_error>...</tool_use_error>`, the envelope is removed.
2. **ANSI stripping:** VT100/ANSI SGR escape sequences (color codes, formatting) are removed for clean log output.
3. **Truncation:** Error text exceeding 2048 bytes is truncated to the first line plus the last bytes of the remaining output. This preserves both the exit-code header and CLI failure lines at the tail.

---

## Error handling

### Turn outcome

The outcome is not decided by the exit code alone. The shared decision table evaluates evidence in a fixed order and returns on the first match, so a `result` event outranks the process exit status, and a recognized request for human input outranks both.

| Evidence, in evaluation order | Exit reason | Error kind |
|---|---|---|
| A denied `AskUserQuestion` was observed during the turn | `turn_input_required` | `turn_input_required` |
| Orchestrator cancelled the turn while the process was still running | `turn_cancelled` | `turn_cancelled` |
| Exit code `127`, after writing output | `turn_failed` | `agent_not_found` |
| `result` event with subtype `success` and `is_error` false | `turn_completed` | _(none)_ |
| Failed `result` (`is_error`, or any other subtype) after an `assistant` event reporting `authentication_failed` | `turn_failed` | `credential_unverified` |
| Failed `result` with `api_error_status` 429 after a `rejected` `rate_limit_event` whose `overageStatus` is empty or `rejected` | `turn_failed` | `usage_limit` |
| Failed `result` that reports a [token limit](#token-limits) | `turn_failed` | `turn_token_limit` |
| Any other failed `result` | `turn_failed` | `turn_failed` |
| No `result` event, the process exited before writing a line the adapter decodes as an event, whatever its exit status | `turn_failed` | `port_exit`, as the [early exit report](/reference/errors/#early-exit-report) |
| No `result` event, non-zero exit, including death by a signal Sortie did not send | `turn_failed` | `port_exit` |
| No `result` event, exit `0`, no message from the agent and no tool call this turn | `turn_failed` | `turn_failed` |
| No `result` event, exit `0`, a message from the agent or a tool call this turn | `turn_completed` | _(none)_ |

The human-input, cancellation, and exit-`127` rows are decided before the adapter's own classifier runs; the exit-`127` row applies only once the process has written output, because an exit before that is the early-exit row. A cancellation counts only when the stop began while the process was still running: a process that had already exited on its own is classified by its own exit status, however long the wait for its output ran.

A process ended by a signal Sortie did not send, such as the kernel's out-of-memory killer, is a non-zero exit, and the error text names the signal, for example `signal: killed`.

The work test reads this turn's own stream rather than the run-cumulative token figure. A message from the agent is a `text` content block carrying text on an `assistant` message; a tool call is a `tool_use` or `tool_result` block. Stderr from a failing turn is re-emitted at WARN level.

### Token limits

A failed `result` with `is_error` true reports a token limit in these cases:

| `terminal_reason` | Reports a token limit |
|---|---|
| `rapid_refill_breaker` (the context fills again right after each compaction) | Yes |
| `prompt_too_long` or `blocking_limit` | Yes, unless the turn's newest compaction failed with a `compact_error` other than `exhausted` or `too_few_groups` |
| Any other | Only when the turn's newest `assistant` event carries the error `max_output_tokens` (an answer cut at the output limit or at a full window) |

The compaction condition keeps a healthy session out: a compaction that fails during a provider outage ends the same way, and the session works again once the provider is back.

These endings are not reported as a token limit:

| Ending | Outcome |
|---|---|
| A refused prompt after a compaction that failed for another cause | `turn_failed`, retried |
| A request too large for the API (`terminal_reason` `image_error`) | `turn_failed`, retried |
| A prompt above about 128 KiB on Linux, which fails before the CLI reads it, because it is passed on the command line | `port_exit`, retried |

### Stdout read failure

If output reading from stdout fails (buffer overflow, broken pipe), the adapter:

1. Sends a graceful shutdown signal to the process group.
2. Waits for exit.
3. Ends the turn as `turn_failed` with error kind `port_exit`.

---

## SSH remote execution

When the worker configuration includes `ssh_hosts`, the adapter launches Claude Code on a remote host via SSH instead of locally.

### How it works

1. Session start resolves the local `ssh` binary from `PATH`. The agent command is stored for remote execution rather than resolved locally.
2. Each turn builds an SSH command that wraps the remote Claude Code invocation.
3. The remote shell enters the workspace, exports the [environment variables the launch carries](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent), unsets `CLAUDE_CODE_EFFORT_LEVEL` when `claude-code.effort` is set, and only then runs the configured command with that turn's arguments. Each step is chained on the success of the one before it, so the agent never starts in the wrong directory or without the variables it was to receive. The workspace path and each argument are individually single-quoted; the agent command is inserted as configured, unquoted, so a multi-token or env-prefixed command (e.g. `FOO=bar claude`) still runs as intended.
4. This kind declares `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_API_KEY`, and `CLAUDE_CODE_OAUTH_TOKEN` as its credential variables, so a remote launch carries whichever of them Sortie's own environment sets. A carried value overrides whatever the host holds under the same name.
5. The [session journal](#session-journal) is read on the worker host, one SSH process per file, and the remote shell resolves `$CLAUDE_CONFIG_DIR` or `~/.claude` there. Token accounting, interrupted and continued turns included, follows the same rules as for a local session.

### SSH options

The adapter uses these SSH options. A launch that delivers Sortie's tools adds a reverse forward and the options that go with it; see [delivery over SSH](/reference/agent-extensions/#delivery-over-ssh).

| Option | Value | Purpose |
|---|---|---|
| `StrictHostKeyChecking` | Configurable (default: `accept-new`) | Host key verification policy. Set via [`worker.ssh_strict_host_key_checking`](/reference/workflow-config/#worker). |
| `BatchMode` | `yes` | Disables interactive prompts (password, passphrase). |
| `ConnectTimeout` | `30` | Connection timeout in seconds. |
| `ServerAliveInterval` | `15` | Keepalive interval in seconds. |
| `ServerAliveCountMax` | `3` | Number of missed keepalives before disconnect. |

### Shell quoting

The workspace path and each per-turn CLI argument are single-quoted with embedded single-quote escaping (the standard POSIX `'\''` pattern) before being placed in the remote command string. This prevents injection when SSH passes the remote command through the remote shell. A string agent command itself is not quoted this way, since it may legitimately be more than one shell token; each element of a list command is single-quoted.

### Exit codes

SSH exit code `255` indicates a connection failure (refused, timeout, unreachable) and maps to `port_exit`. Exit code `127` means the remote agent binary is not in `PATH`; the process wrote nothing to stdout, so the turn takes the [early exit report](/reference/errors/#early-exit-report) under `port_exit`, carrying `exit status 127` and the remote shell's own message.

---

## Authentication

Sortie does not manage Claude Code's API credentials. The adapter spawns the subprocess with the parent process environment, apart from the effort variable described under [Reasoning effort](#reasoning-effort), and Claude Code reads its authentication variables directly.

The adapter runs no credential preflight and reads no credential variable for itself: starting a session succeeds whether or not the environment can authenticate the CLI. Which variables authenticate a given backend (Anthropic's API, a cloud vendor's hosted models, or a gateway in front of either) is Claude Code's to document; see the [external references](#external-references) and the [environment variables reference](/reference/environment/#agent-runtime-variables).

The kind does declare three names, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_API_KEY`, and `CLAUDE_CODE_OAUTH_TOKEN`, and they serve one purpose: a remote launch carries whichever of them Sortie's own environment sets, so a build host needs no copy of its own. A local launch inherits all three with everything else, and the declaration changes nothing there.

A credential the CLI rejects therefore never surfaces as a session that refuses to start: it surfaces on the [credential-verification session](/reference/workflow-config/#credential-verification) a worker attempt opens first, as `credential_unverified` before any working turn, rather than on the working session itself. When Sortie skips that session because it proved the same setup recently, a credential revoked in between surfaces on the first working turn instead: an assistant event that reports `authentication_failed` ends the turn as `credential_unverified` with Claude Code's own text.

---

## External references

- [Claude Code overview](https://docs.anthropic.com/en/docs/claude-code): Anthropic's official product documentation
- [Claude Code CLI reference](https://docs.anthropic.com/en/docs/claude-code/cli-reference): every flag this adapter forwards (`--permission-mode`, `--output-format`, `--resume`, `--mcp-config`, etc.)
- [`anthropics/claude-code` on GitHub](https://github.com/anthropics/claude-code): source repository, releases, and issue tracker
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification): the MCP server protocol consumed via `--mcp-config`

---

## Related pages

- [WORKFLOW.md configuration reference](/reference/workflow-config/): full `agent` schema and `claude-code` extension block
- [Environment variables reference](/reference/environment/#agent-runtime-variables): `ANTHROPIC_API_KEY`, Bedrock, Vertex AI, and proxy variables
- [Error reference](/reference/errors/#agent-errors): all agent error kinds with retry behavior
- [How to control agent costs](/guides/control-costs/): per-turn budget, turn caps, session caps, and concurrency limits
- [How to write a prompt template](/guides/write-prompt-template/): template variables, conditionals, and built-in functions
- [How to scale agents with SSH](/guides/scale-agents-with-ssh/): remote execution setup and host pool configuration
- [State machine reference](/reference/state-machine/): orchestration states, turn lifecycle, and stall detection
