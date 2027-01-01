---
title: "Agent Client Protocol Adapter"
description: "Reference for the agent-client-protocol adapter: a generic, runtime-neutral kind that drives any Agent Client Protocol runtime named by agent.command, its session lifecycle, capability handling, permission refusal, and the transport-level limits every runtime on it shares."
author: Sortie AI
date: 2026-09-09
weight: 145
url: /reference/adapter-agent-client-protocol/
---
The Agent Client Protocol adapter connects Sortie to any runtime that speaks the [Agent Client Protocol](https://agentclientprotocol.com/), a newline-delimited JSON-RPC 2.0 protocol several coding-agent CLIs implement. It launches the runtime named by `agent.command` as a persistent subprocess, local or over SSH, performs an `initialize` handshake, and drives a session that survives across turns. Registered under kind `"agent-client-protocol"`.

Unlike every other agent kind, this one names no default runtime. `claude-code` launches `claude` and `codex` launches `codex app-server` unless `agent.command` names another program; this kind launches whatever `agent.command` names, together with the flag or subcommand that puts that binary into protocol mode.

One operator build of this adapter can therefore drive several different vendor runtimes, and this page describes only what the protocol and the adapter guarantee across all of them. What one specific runtime does with a capability the protocol leaves optional, and the launch switches that runtime needs, are covered on that runtime's own page. These runtimes have one:

- [Gemini CLI on the Agent Client Protocol](/reference/agent-client-protocol-gemini/)
- [Kiro CLI on the Agent Client Protocol](/reference/agent-client-protocol-kiro/)
- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/)
- [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/)

Session start launches the subprocess once and keeps it alive for the whole session; each turn sends one `session/prompt` request on that same session rather than spawning a new process.

See also: [WORKFLOW.md configuration](/reference/workflow-config/) for the full `agent` schema, [environment variables](/reference/environment/#agent-runtime-variables) for how a runtime's credential reaches its subprocess, [error reference](/reference/errors/#agent-errors) for all agent error kinds.

---

## Configuration

The adapter reads from two configuration sections in [WORKFLOW.md front matter](/reference/workflow-config/): the generic `agent` block (shared by all adapters) and the `agent-client-protocol` extension block.

### `agent` section

These fields control the orchestrator's scheduling behavior. None of them is a protocol parameter; `agent.command` is the one field this kind reads differently from its siblings.

| Field | Type | Default | Description |
|---|---|---|---|
| `kind` | string | - | Must be `"agent-client-protocol"` to select this adapter. |
| `command` | string or list | _(none)_ | The runtime binary together with whatever flag or subcommand puts it into protocol mode, for example `gemini --acp` or `kiro-cli acp -a`. Required: this kind has no default binary, so it reads `agent.command` only as the default kind and a `dispatch` rule can route to it only when it is also the default kind. See [`agent.command`](/reference/workflow-config/#agent) for the list form. Resolved from `PATH` at session start; in SSH mode the local `ssh` binary is resolved instead and this value travels to the remote host as the command to run there. |
| `max_turns` | integer | `20` | Maximum Sortie turns per worker session. The orchestrator runs a turn up to this many times, re-checking tracker state after each turn. |
| `max_sessions` | integer | `0` (unlimited) | Maximum completed worker sessions per issue before the orchestrator stops retrying. `0` disables the budget. |
| `max_concurrent_agents` | integer | `10` | Global concurrency limit across all issues. |
| `max_concurrent_agents_by_state` | map | `{}` | Per-state concurrency limits. Keys are state names, lowercased for matching. See [`agent.max_concurrent_agents_by_state`](/reference/workflow-config/#agent) for how an invalid entry is handled. |
| `turn_timeout_ms` | integer | `3600000` (1 hour) | Total timeout for a single turn. The orchestrator cancels the turn when exceeded. |
| `read_timeout_ms` | integer | `5000` (5 seconds) | Bounds every synchronous wait on the runtime: `session/new`, `session/load`, and `session/resume` responses, the negative-control probe that precedes a continuation attempt, the bounded wait for a replayed chunk after a `session/load` response, the wait for a `session/prompt` response after the adapter has sent `session/cancel`, the wait for a turn's own [usage measurement](#token-accounting) to resolve once its prompt response arrives or it ends without one, and, once any write to the runtime fails while a turn is active, the wait to see whether the connection's own end of stream arrives before the turn is finalized as a failed send instead. Falls back to 30 seconds when set to a non-positive value. The `initialize` handshake, on every session including [credential verification](/reference/workflow-config/#credential-verification), waits the larger of this value and 60 seconds instead, because a runtime may have to establish its own credential with its backend before it answers at all; a short `read_timeout_ms` therefore never shortens that one wait below 60 seconds. |
| `stall_timeout_ms` | integer | `300000` (5 minutes) | Maximum time between consecutive emitted events before the orchestrator treats the turn as stalled. `0` or negative disables stall detection. |
| `stop_grace_ms` | integer | `5000` (5 seconds) | How long teardown waits for the subprocess to exit on its own after a graceful termination signal, before it force-terminates the process group. Also bounds, at half its value, the `session/close` call teardown sends when the handshake advertised that capability, and the wait for the session to finish answering every request it had open before teardown continues. Must be positive. |
| `max_retry_backoff_ms` | integer | `300000` (5 minutes) | Maximum delay cap for exponential backoff between retry attempts. |

```yaml
agent:
  kind: agent-client-protocol
  command: gemini --acp
  max_turns: 15
  max_concurrent_agents: 4
  turn_timeout_ms: 1800000
  stall_timeout_ms: 300000
```

### `agent-client-protocol` extension section

The block holds the settings Sortie reads itself. Every other setting a specific runtime needs, such as a trust switch, is part of `agent.command`, of [`args`](#args), or of the runtime's own configuration, because those settings are the runtime's own and this kind has no runtime-specific schema.

| Field | Type | Default | Description |
|---|---|---|---|
| `mcp_config` | string | _(none)_ | Path to an operator-supplied MCP server configuration file, resolved relative to the WORKFLOW.md directory when not absolute. Its servers are merged into the generated configuration; the adapter re-expresses the merged result on `session/new`. See [MCP](#mcp). |
| `model` | string | _(none)_ | The runtime's model id, set when each session opens. See [`model`](#model). It also names the model a usage-limit refusal is attributed to: where each usage window meters one model, only the windows of this model, and the windows that name no model, set the refusal's reset. A value that is not a string reads as absent. |
| `args` | list of strings | _(none)_ | Arguments appended after `agent.command` on every launch. See [`args`](#args). |
| `env` | map of string to string | _(none)_ | Environment variables set for the runtime on every launch. See [`env`](#env). |
| `permissions` | string | `deny-all` | How Sortie answers a permission request. See [`permissions`](#permissions). |
| `effort` | string | _(none)_ | The runtime's own reasoning level name, set when each session opens. See [`effort`](#effort). |
| `config_options` | map of string to string | _(none)_ | Values for the runtime's own session options, set when each session opens. See [`config_options`](#config_options). |

```yaml
agent:
  kind: agent-client-protocol
  command: copilot --acp --allow-all-tools

agent-client-protocol:
  effort: high
  config_options:
    agent: reviewer
```

Sortie reads `mcp_config`, `model`, `args`, `env`, `permissions`, `effort`, and `config_options` from the block. A dispatch rule's settings block replaces each of these keys whole; a map or a list is replaced, never merged, so a rule that writes `env`, `config_options`, or `args` restates every entry it keeps. See [rule settings blocks](/reference/workflow-config/#rule-settings-blocks).

### `model`

The runtime's own model id, delivered exactly as written: Sortie does not trim it, change its case, or check it against a list. An absent key, a YAML null, an empty string, and a value that is not a string set nothing.

Sortie sets the model once when each session opens, new, continued, or credential-verification, before the first prompt. It sets the model after the [`config_options`](#config_options) entries, because a named agent an entry selects can carry a model of its own and the configured model is the one that runs, and before [`effort`](#effort), because a model change can change the levels the session offers. The target is the first select option the runtime lists under the protocol's `model` category, whatever its id. Sortie sends one request, and only when that option offers the exact id.

Unlike `effort` and a `config_options` entry, a model that does not take effect fails the session start, because a run on another model misstates its cost and the model a usage-limit hold names. The error carries what happened:

| Condition | Error kind | Message |
|---|---|---|
| The option does not offer the id. Sortie sends no request. | `response_error` | `agent-client-protocol.model "<model>" is not offered by the agent's model option "<option id>", which offers <values>` |
| The runtime answered the request with an error. | `response_error` | `agent-client-protocol.model "<model>" was refused by the agent with error <code>: <runtime text>` |
| The runtime did not answer within [`read_timeout_ms`](#agent-section). | `response_timeout` | `agent-client-protocol.model "<model>" got no answer from the agent within <ms> ms` |
| The runtime answered but reports another model as current. | `response_error` | `agent-client-protocol.model "<model>" was not applied, because the agent reports "<current>" as its current model` |
| The runtime's answer lists no model option, or lists it with no current value. | `response_error` | `agent-client-protocol.model "<model>" was not applied, because the agent's answer lists no current model` |

A long list of offered values is truncated in the message. A lost connection fails the start as it fails any start request.

A session that lists no select option under the `model` category starts and runs the model its launch selects. Sortie logs one warning, `model not applied by the agent`, with `agent_kind`, `model`, and `reason` set to `no_option`. A runtime that takes a model switch on its command line selects the model through [`args`](#args) in that case.

A continued session with no `model` runs the model its runtime holds, which an earlier session may have set. When the runtime lists a model option with a current value, Sortie's log carries `continued session keeps the agent's model` with `agent_kind`, `option`, and `current` when the session opens.

The same value names the model whose new sessions a [usage-limit hold](#usage-limits) stops.

### `args`

A list of strings Sortie appends after `agent.command` on every launch: local, over SSH, and for the [credential-verification](/reference/workflow-config/#credential-verification) session. An absent key, a YAML null, and an empty list add nothing. A dispatch rule cannot write `agent.command`, so `args` is how a rule changes the switches of a launch.

- Each element is one argument, taken as written. Sortie does not split it, expand `~`, or resolve a `$VAR` reference, so a value that holds a space or a `$` arrives intact. An element is never empty.
- A local launch runs the command's words, then each element. On a credential-verification session the switches Sortie adds for the runtime follow; see [the credential-verification request](#the-credential-verification-request).
- Over SSH each element reaches the remote shell as one word, whether `agent.command` is a string or a list.
- An element counts as part of the command line when Sortie decides whether a launch already sets a switch, for the credential-verification request.
- Sortie does not treat an element as a credential. A secret reaches the runtime through [`env`](#env), not through an argument.

A dispatch rule's `args` replaces the inherited list whole, and `[]` clears it, so a rule that changes one switch restates every element it keeps.

```yaml
agent-client-protocol:
  args: ["--model", "<model id>"]
```

### `env`

A mapping of environment variable names to string values. Sortie sets each variable in the runtime's environment on every launch: local, over SSH, and for the [credential-verification session](/reference/workflow-config/#credential-verification). An absent key, a YAML null, and an empty mapping set nothing.

- A name must consist of ASCII letters, digits, and underscores and must not start with a digit. The name `_sortie_complete`, which the SSH carrier uses for itself, is refused.
- A value must be a string; an empty string is allowed and is set as an empty value.
- Values are taken as written. No `$VAR` reference resolves under `env`, so a JSON document holding `$schema` arrives intact. A secret therefore does not belong in the workflow file: the runtime inherits it from Sortie's environment on a local launch, and [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) carries its name to an SSH worker.
- Sortie never logs a value; a fault message names the key and never a value.

On a local launch an entry replaces the inherited variable of the same name, whatever its letter case on Windows. The variables Sortie adds for the launch, such as the [measurement setting](#token-accounting) for OpenCode, apply after it. On an SSH worker the entries travel on the session's standard input, never on a command line, whatever `worker.ssh_pass_env` and `worker.ssh_disallow_pass_env` list, and an entry beats a variable `worker.ssh_pass_env` carries under the same name.

### `permissions`

How Sortie answers a `session/request_permission` request the runtime raises for a tool call.

| Value | Behavior |
|---|---|
| `deny-all` | Refuses each request. This is the behavior when the key is absent or null. See [permission handling](#permission-handling). |
| `approve-all` | Approves, once, a request that offers exactly one once-only allowing option, by that option and never by the runtime's remembered one. A request that offers no such option, or several, is refused as `deny-all` refuses it. |

Neither value changes a tool the runtime's own configuration denies, which raises no request and stays denied. Neither answers `elicitation/create`, a request for a person's input, which still ends the attempt.

### `effort`

The runtime's own name for a reasoning level, delivered exactly as written: Sortie does not trim it, change its case, or check it against a list. An absent key, a YAML null, and an empty string set nothing.

Sortie sets the level once when each session opens, new, continued, or credential-verification, before the first prompt, on the first select option the runtime lists under the protocol's reasoning-level category (`thought_level`). It sends the request only when that option offers the exact name.

A level that does not take effect never fails the session. Sortie logs one warning, `reasoning level not applied by the agent`, with `reason` set to one of:

| `reason` | Condition |
|---|---|
| `no_option` | The session lists no reasoning-level option. The warning also lists the option ids an entry of `config_options` can name. |
| `not_offered` | The option does not offer the name. The warning lists the names it offers. |
| `rejected` | The runtime answered the request with an error. |
| `no_answer` | The runtime did not answer within [`read_timeout_ms`](#agent-section). |
| `other_value` | The runtime answered but reports another level as current. |

The session then runs at the level the runtime reports. A lost connection fails the start as it fails any start request. A continued session with no `effort` runs at the level its runtime holds, which an earlier session may have set; when the runtime lists a reasoning option with a current value, Sortie's log names it when the session opens.

### `config_options`

A mapping of the runtime's session option ids to value ids, for settings that only a session option carries. Each key is an option id as the runtime lists it, each value is one of that option's value ids, and Sortie matches both exactly and holds no table of runtimes. An absent key, a YAML null, and an empty mapping set nothing. Copilot CLI's `agent` option, which selects a named agent, is an example: `agent: <name>`.

Sortie sets the entries when each session opens, new, continued, or credential-verification, after the session is created and before `model`, `effort`, and the first prompt.

- Entries are set in the order the runtime lists its options. Each answer's option list is the one the next entry is checked against, so an option that appears only after another is set can be named.
- An entry never reaches an option the runtime lists under the `model` or `thought_level` category; the model goes in `model` and the level in `effort`.
- Only select options are set.
- An option no entry names keeps the value its runtime holds, which on a continued session can be a value an earlier session set. Removing an entry does not reset its option; to return an option to its default, set the entry to the option's default value. When a continued session holds a value for an option of a runtime-specific category (a category name that begins with an underscore) that no entry names, Sortie's log names the option and its value when the session opens.
- A credential-verification session sets the entries too, in the same order.

An entry that does not take effect never fails the session. Sortie logs one warning per entry, `session option not applied by the agent`, with the `option`, `value`, and a `reason`:

| `reason` | Condition |
|---|---|
| `no_option` | The session lists no select option under that id. The warning lists the ids an entry can name. |
| `not_offered` | The option does not offer the value. The warning lists the values it offers. |
| `rejected` | The runtime answered the request with an error. |
| `no_answer` | The runtime did not answer within `read_timeout_ms`. |
| `other_value` | The runtime answered but reports another value as current. |

The session then runs at the value the runtime reports. A lost connection fails the start as it fails any start request.

### Settings refused at session start

A malformed value under `mcp_config`, `args`, `env`, `permissions`, `effort`, or `config_options` fails the session start with the [`agent_not_found`](/reference/errors/#agent-errors) error kind and the text `sortie validate` reports for it; see [validate-time checks](#validate-time-checks).

---

## Validate-time checks

When `agent.kind` is `agent-client-protocol`, the [`sortie validate`](/reference/cli/#validate) pipeline runs this kind's own config check in addition to the generic preflight validation. It builds no adapter and launches no subprocess, and the same check runs at startup and on every workflow reload, so the verdict is identical in all three places.

### Errors

| Check | Condition | Message |
|---|---|---|
| `agent-client-protocol.mcp_config.wrong_type` | `mcp_config` is present with a YAML type other than a string | Names the key and the type found. |
| `agent-client-protocol.effort.wrong_type` | `effort` is present with a YAML type other than a string | Names the key and the type found. |
| `agent-client-protocol.args.wrong_type` | `args` is not a list, or an element is not a string. The first fault in element order is reported. | Names the key (`args` or `args[<i>]`), the type wanted, and the type found. |
| `agent-client-protocol.args.empty_element` | An element of `args` is an empty string. | `args[<i>]: must not be empty` |
| `agent-client-protocol.env.wrong_type` | `env` is not a mapping, or an entry's value is not a string | Names the key (`env` or `env.<name>`), the type wanted, and the type found. |
| `agent-client-protocol.env.invalid_name` | An `env` name is not a valid environment variable name, or is the name the SSH carrier reserves. The first offending name in ascending order is reported. | `env: "<name>" is not a usable environment variable name` |
| `agent-client-protocol.permissions.wrong_type` | `permissions` is present with a YAML type other than a string | Names the key and the type found. |
| `agent-client-protocol.permissions.invalid_value` | `permissions` is a string other than `deny-all` or `approve-all` | `permissions: accepted values are "deny-all" and "approve-all"` |
| `agent-client-protocol.config_options.wrong_type` | `config_options` is not a mapping, or an entry's value is not a string | `agent-client-protocol.config_options must be a mapping of session option ids to values`, or `agent-client-protocol.config_options.<id> must be a string` |

Building the adapter reports the same fault with the same message, so the two paths can never disagree.

This kind declares no check that would leave the runtime waiting for a person: unlike `codex.approval_policy` or `claude-code.permission_mode`, no value of a key here puts the runtime into an interactive posture, because whatever posture the runtime takes is spelled inside `agent.command`, `args`, or the runtime's own configuration. `permissions` chooses how Sortie answers a request the runtime raises anyway; see [permission handling](#permission-handling).

---

## Session lifecycle

### Session start

Launches the subprocess, performs the `initialize` handshake, and creates or continues a session with `session/new`, `session/load`, or `session/resume`.

1. Resolves the launch target: validates that the workspace path is a non-empty absolute path pointing to an existing directory, and resolves `command` from `PATH` with no default to fall back to. In SSH mode, resolves the local `ssh` binary instead.
2. Resolves the session's tool delivery from the generated MCP configuration. A server whose `enabled` field is present and `false` is dropped here. On a remote launch the stdio servers are dropped too, because the protocol's stdio server declaration names an executable the remote host would have to resolve, and Sortie starts its HTTP tool server and opens one short extra SSH connection to learn whether the worker host accepts the reverse forward. See [MCP](#mcp).
3. Starts the subprocess with the full parent process environment, with the entries of [`env`](#env) laid over it, places it in its own process group, and wires stdin, stdout, and stderr. A launch whose `agent.command` names OpenCode also carries the setting that turns off its session titles; see [token accounting](#token-accounting).
4. Sends `initialize` with the pinned protocol version and no filesystem or terminal client capability. A response reporting any other protocol version ends the session, because the protocol defines no renegotiation and leaves the decision to disconnect to the client. The response's `agentInfo.name` selects the session's usage declaration; see [runtime identification](#runtime-identification).
5. Renders the MCP servers into the wire format `session/new` (or a continuation call) will carry. When the handshake's `mcpCapabilities.http` is `true`, Sortie's own server is an HTTP entry, served from the orchestrator host. Otherwise any HTTP server is omitted. A stdio server is never withheld by this step on a local launch; the protocol allows omitting a server type, not the whole channel.
6. Resolves the session: `session/new` alone when no session ID from a previous run is supplied, or the handshake advertises no continuation method; otherwise the advertised route, confirmed and falling back to `session/new` within this same call when not confirmed. See [session resume mechanism](#session-resume-mechanism).
7. Records the identifier to end through the protocol later, only when the handshake advertised a teardown method: a [credential-verification](/reference/workflow-config/#credential-verification) session records `session/delete` when the handshake advertises `sessionCapabilities.delete`, falling back to `session/close` when only that is advertised; every other session records `session/close` when advertised and nothing otherwise. See [session close](#session-close).
8. Sets the `config_options` entries, then `model`, then `effort`, before the session's first prompt, in a new, a continued, and a credential-verification session alike; see [`config_options`](#config_options), [`model`](#model), and [`effort`](#effort). An entry or a level that does not take effect draws a warning and the session goes on. A model that does not take effect fails the start.
9. The session records the identifier the runtime actually created as its session ID, and the subprocess PID as the agent's process ID.

**Errors:**

| Condition | Error kind |
|---|---|
| Empty or non-existent workspace path | `invalid_workspace_cwd` |
| Workspace path is not a directory | `invalid_workspace_cwd` |
| A malformed `mcp_config`, `args`, `env`, `permissions`, `effort`, or `config_options` value; see [validate-time checks](#validate-time-checks) | `agent_not_found` |
| A configured `model` the session does not confirm; see [`model`](#model) | `response_error`, or `response_timeout` when the runtime gives no answer |
| Agent command is empty | `agent_not_found` |
| Local runtime binary not found in `PATH` | `agent_not_found` |
| SSH binary not found (SSH mode) | `agent_not_found` |
| Generated MCP configuration unreadable or malformed | `response_error` |
| Subprocess failed to start, or a stdio pipe could not be created | `port_exit` |
| Session start's own context ended before the subprocess started running | `turn_cancelled` |
| The connection ends, including the subprocess exiting or the standard-output wait described under [process shutdown](#process-shutdown) giving up, before `session/new`, `session/load`, or `session/resume` receives a response | `port_exit` |
| The connection ends before `initialize` answers | `port_exit`, on a [credential-verification](/reference/workflow-config/#credential-verification) session and a working session alike |
| Either connection loss above, when the runtime process has itself exited | `port_exit`, as the [early exit report](/reference/errors/#early-exit-report) carrying the runtime's exit status and the end of its stderr; a connection that ends while the runtime stays alive reports `agent connection ended before responding` instead |
| The connection ends while a session option is being set | `port_exit`, as for any start request |
| `initialize` timed out | `response_timeout` |
| `initialize`, `session/new`, or `session/prompt` returned error code `-32000`, the protocol's own "authentication required" code | `credential_unverified`, on a [credential-verification](/reference/workflow-config/#credential-verification) session and a working turn alike |
| `initialize` returned any other protocol-level error, or reported a version other than the one this adapter is generated against | `response_error` |
| `session/new`, `session/load`, or `session/resume` returned a protocol-level error after continuation was not confirmed and the `session/new` fallback also failed, and the error was not code `-32000` | `response_error` |

### Turn

Sends one `session/prompt` request on the existing session and relays `session/update` notifications until the response arrives.

1. Submits the prompt to the session, then waits, bounded by `read_timeout_ms`, for it to accept or reject the request.
2. Sends `session/prompt` with the rendered text. Streams every recognized `session/update` notification as a normalized event for as long as the request is outstanding. See [event stream](#event-stream).
3. When the turn is cancelled, sends `session/cancel` once and keeps waiting, bounded by `read_timeout_ms`, for the runtime's own response to the prompt it already sent.
4. Ends the turn from the `session/prompt` response's `stopReason`, from a protocol-level error on that response, from the runtime's own cancellation acknowledgment, or from the bounded wait above elapsing. See [turn disposition](#turn-disposition).

Only one turn may be in flight per session. A second turn started while one is still active is refused with `response_error` before anything reaches the runtime.

### Session stop

Runs a fixed teardown order regardless of how far the session progressed, so a session that never finished starting is torn down the same way as one that ran turns: answer any request the session is still holding open, send `session/close` when the handshake advertised it, signal the process group to exit gracefully, close standard input, wait for the process to exit, force-terminate the process group unconditionally as a backstop, close standard output and the connection, collect stderr and reap, and release the pipes last. See [process shutdown](#process-shutdown).

---

## Process shutdown

| Step | What it does |
|---|---|
| Answer any open request | Answers any protocol request the session received but had not yet replied to, then waits, bounded the same way `session/close` is, both for that answer to finish being written and for it to actually reach the runtime. |
| Close the session | Sends `session/close` for the recorded session identifier, bounded by half of whatever remains of the graceful window, only when the handshake advertised `sessionCapabilities.close`. Does nothing otherwise. |
| Signal graceful termination | Sends a catchable termination signal to the launched process group. On a remote launch this reaches the local `ssh` relay's group, not the runtime itself. |
| Close standard input | Hands the runtime end-of-input immediately behind the signal, without waiting for that close to finish, so a close stuck at the OS level cannot delay the wait for exit or the force-terminate step that follows. |
| Wait for exit | Waits for the process to exit and be reaped, bounded by `stop_grace_ms` and by the orchestrator's own deadline, whichever is nearer. |
| Force-terminate the process group | Runs unconditionally after the wait, whatever it observed. This is the backstop for a descendant that escaped the direct child or a runtime that ignored every signal. |
| Close standard output and the connection | Releases the connection's own parked read and write. The standard-error read end stays open, because the drain below still needs it. |
| Drain stderr and reap | Collects diagnostics and reaps the process, bounded so this step never holds teardown open indefinitely. |
| Release the pipes | Closes both read ends the session owns. It runs last because the session owns them for its whole lifetime: closing either one earlier would cut off the stderr drain above while it is still reading buffered output, and a session that failed during startup reports its collected stderr after teardown finishes. |

On Unix, graceful termination is `SIGTERM` and force kill is `SIGKILL` to the process group. On Windows, graceful termination is `CTRL_BREAK_EVENT` to the process group, and the subprocess is assigned to a Job Object with `KILL_ON_JOB_CLOSE` so force termination kills the full descendant tree. The subprocess starts suspended and is resumed only after that assignment succeeds, so nothing it spawns can run before the job takes effect.

A failed assignment logs WARN `process group assignment failed` and the runtime subprocess runs without a job; a failed resume logs WARN `process resume failed` and fails session start with error kind `port_exit`, the same row the errors table above gives for any subprocess that fails to start.

A session start whose context is already done when the resume is reached, by cancellation or by its deadline, is never resumed: Sortie terminates the subprocess before it runs, logs no resume warning, and ends the start as `turn_cancelled`. Since this adapter launches the runtime once and keeps it alive for the whole session, a resume failure here means no turn for that session ever reaches the runtime.

A runtime that has already received its answer by the time the graceful signal reaches it can act on that answer and exit inside `stop_grace_ms` on its own, rather than still waiting on it once the force-terminate step runs. A runtime that never reads the answer still leaves teardown on schedule: the answer step completes within its own bound regardless, and the rest of the order runs as listed.

The runtime process can exit while a descendant it spawned still holds its standard-output handle open. Reaping the process does not close that handle, so a handshake call or a turn already waiting on the runtime's output keeps waiting; Sortie gives it up to five seconds past the reap, then stops waiting and closes standard output and the connection itself.

A turn ended this way reports `port_exit` with the message `the agent runtime exited before the session finished collecting its output`; a turn started after this has already happened is refused with the same message before it reaches the runtime. Sortie logs `agent stdout was not fully collected before the session ended` at WARN, with the five-second bound in its `drain_bound` attribute.

On a remote launch, the process watched for exit is the local `ssh` relay rather than the runtime on the far end. Stopping the session afterward still runs the fixed order above in full. Ending the relay also starts the [shutdown of the runtime on the worker host](/reference/workflow-config/#remote-agent-shutdown).

---

## Event stream

The Agent Client Protocol declares eleven `session/update` notification variants. The adapter maps each onto Sortie's [normalized event vocabulary](/guides/write-custom-agent-adapter/), so what reaches the orchestrator, the logs, and the dashboard is the same set of events every adapter produces.

| `session/update` variant | Normalized event |
|---|---|
| `agent_message_chunk` (text content) | `notification` with an empty message, at once. The text accumulates into one agent message, reported as a second `notification`; see [agent messages](#agent-messages). |
| `agent_message_chunk` (non-text content) | `malformed`, message `agent sent a message chunk this client does not render`, at once. The chunk belongs to the message being accumulated and does not end it. |
| `agent_thought_chunk` | `other_message` with an empty message |
| `user_message_chunk` | No event. This variant exists only as replay evidence for session continuation; the adapter observes it directly rather than through a normalized event. It ends the agent message being accumulated. |
| `tool_call` | No event yet; the call is recorded internally, keyed by its own identifier, until its terminal update arrives. |
| `tool_call_update`, status `completed` or `failed` | `tool_result`, carrying the tool name, the duration between the call's begin and end, the error flag set when the status is `failed`, and the update's own `title` as the message, truncated to 500 runes and empty when the update carries none. The name is the call's tool kind, and the kinds `other` and `switch_mode` report none, except Copilot CLI's skill call; see [tool call tracking](#tool-call-tracking). |
| `tool_call_update`, any other status | No event; the internal record is updated, nothing more. |
| `plan` | `other_message` with an empty message |
| `available_commands_update`, `current_mode_update`, `config_option_update`, `session_info_update`, `usage_update` | No event; logged at debug level only |
| Any other, or unrecognized, discriminator value | `malformed` |

### Agent messages

A runtime streams one reply as many `agent_message_chunk` updates. Chunks of one message share a `messageId`; a chunk with a different `messageId` starts a new message. Each text chunk produces a `notification` with an empty message, which resets the stall timer without replacing the last message shown for the running agent. The text itself accumulates, capped at 500 runes. A message cut at the cap ends with `…`.

The accumulated message is reported once as a `notification` carrying the whole text, when any of these happens:

- A chunk with a different `messageId` arrives.
- A `user_message_chunk` arrives.
- Any other update that maps to an event arrives, including a `tool_result`, an `other_message`, and a `malformed` event for an unrecognized update.
- A turn starts or ends, or the stream to the runtime ends.

Updates that produce no event, such as `usage_update`, do not end a message.

The reported message carries the time its last text chunk arrived. A reply that `session/load` replays between turns is therefore not dated into the next turn.

The last message shown for a running agent, including the `last_message` field of the [HTTP API](/reference/http-api/), is the latest completed message, subject to the same 500-rune cap.

A notification naming a session identifier other than the one this session is running is dropped rather than normalized, once the session's own identifier is known.

---

## Turn disposition

The `session/prompt` response's `stopReason` decides how the turn ends, unless the adapter itself induced a cancellation or the runtime asked for something only a person could answer, either of which overrides whatever `stopReason` the response goes on to carry. A usage-limit refusal or a [token limit](#token-limits) that the runtime reports outside the stop reason overrides it too.

| `stopReason` | Outcome | Error kind |
|---|---|---|
| `end_turn` | `turn_completed` | _(none)_ |
| `refusal` | `turn_failed` | `turn_refused` |
| `max_tokens` | `turn_failed` | `turn_token_limit` |
| `max_turn_requests` | `turn_failed` | `turn_request_limit` |
| `cancelled`, and this adapter or the orchestrator asked for the cancellation | `turn_cancelled` | `turn_cancelled` |
| `cancelled`, and neither side asked for it | `turn_failed` | `turn_failed`, message `agent reported a cancelled stop reason without a cancellation on either side` |
| Any other value | `turn_failed` | `turn_outcome_unknown` |

Whether a runtime's own implementation actually produces every one of these five values, and what each one means for that runtime specifically, is that runtime's to document; see the runtime-specific pages linked at the top of this page.

`refusal`, `max_tokens`, and an unrecognized value are not retried. A retry of a refusal would meet the same refusal, so after a refusal or an unrecognized value on an ordinary run Sortie [parks the issue for a person](/reference/state-machine/#runs-that-wait-for-a-person). After a token limit Sortie cannot know whether the next run fits, so it [parks the issue](/reference/state-machine/#token-limit-parks). `max_turn_requests` is retryable with exponential backoff, since a fresh turn starts a new request budget on the runtime's side.

Two conditions precede a `stopReason` read at all: a protocol-level error on the response reports `response_error`, except code `-32000`, which reports `credential_unverified`, and except an error Sortie reads as a usage limit or a [token limit](#token-limits); and a lost connection reports `port_exit`.

A lost connection covers the subprocess exiting, the stream ending, and a write to the runtime failing while a turn is active, when the connection's own end of stream does not follow within `read_timeout_ms` of that failure; a line exceeding the connection's bound reports `turn_outcome_unknown` instead, because it is a different failure from losing the process.

A lost connection also covers a runtime that exits while a descendant still holds its standard output open: rather than run until `stall_timeout_ms` or `turn_timeout_ms` catches it, this ends within a five-second bound; see [process shutdown](#process-shutdown) for the mechanism and message.

---

## Token accounting

The protocol defines no per-turn token counter, so what a session on this kind measures comes from the usage declaration it runs under. Sortie ships a declaration for some runtimes, and every other runtime runs under the default declaration. A declaration names the members of the runtime's protocol messages that carry spend and, where the runtime keeps them, the per-request records Sortie reads when a turn ends. It applies the same way locally and over SSH: on an SSH launch, Sortie reads the records on the worker host. How a run's spend is measured across every agent kind, and which ceilings reach a run, is on [spend measurement](/concepts/spend-measurement/).

| Runtime | Handshake name | Token figure from the protocol | Records read when a turn ends | Amounts recorded beside the tokens |
|---|---|---|---|---|
| Gemini CLI | `gemini-cli` | The `usage` member of the `session/prompt` result, as that turn's counts | The runtime's chat journal | None |
| Copilot CLI | `Copilot` | The `usage` member of the `session/prompt` result, as counts cumulative over the runtime process | The runtime's session-state journal | `premium requests` and `AI credits`, from the journal |
| OpenCode | `OpenCode` | The `usage` member of the `session/prompt` result, as that turn's counts | The session's export, and the export of every subagent session the turn started | US dollars, from the export |
| Kiro CLI | `Kiro CLI Agent`; none on `--agent-engine v3` | None | None | `credits`, per turn, from the runtime's credit notification |
| Any other runtime | Any other name | The `usage` member of the `session/prompt` result, always a lower bound | None | The `cost` member of a `usage_update`, in the unit its `currency` names |

The runtime-specific detail of Gemini CLI and Kiro CLI is on [Gemini CLI on the Agent Client Protocol](/reference/agent-client-protocol-gemini/) and [Kiro CLI credits](/reference/agent-client-protocol-kiro/#spend-in-credits).

The default declaration reads `inputTokens`, `outputTokens`, `cachedReadTokens`, and `cachedWriteTokens` from the prompt result's `usage` member, and never `thoughtTokens` or `totalTokens`. The protocol does not settle whether those counts are per turn or cumulative, and the declaration reads them so that neither reading counts a token twice. The figure is therefore exact for some runtimes and short for others, and Sortie always records it as a lower bound. A member that is absent, null, or not an integer is unknown, never zero.

How a turn settles:

- A turn the protocol figure settles keeps that figure. Where the runtime's records name the model that served each request, Sortie splits the figure by that model; otherwise the figure is a session total that names no model.
- A turn that ends without a prompt result, such as a cancelled or killed turn, is settled from the records when they can be read.
- A model request counts once in the run total, whichever source reports it.
- When a session is continued with `session/load` or `session/resume`, Sortie reads the records before the first prompt, and the requests already in them count as the session's history, not as this run's spend.
- A records read that fails, a dropped SSH connection, or a read that outlasts `agent.read_timeout_ms` is a failed read, never a complete one.
- A turn that reached the model and ends with no figure is recorded as spend that occurred with its amount unknown, never as zero.

Sortie records a turn's figure as a lower bound when the default declaration measured it, when no figure covered the turn, and in these runtime-specific cases:

- A Gemini CLI session whose current model is an automatic selector makes a model request no source records.
- An OpenCode subagent that fails, goes unnamed, or whose export cannot be read leaves its turn short.
- An OpenCode session titles itself with a model request no source records. Sortie turns that request off on every launch whose `agent.command` names OpenCode, locally and over SSH, by adding `agent.title.disable` to `OPENCODE_CONFIG_CONTENT` and keeping every member the operator set. An operator's own `agent.title.disable` other than `true`, a value that is not a JSON object, or a command that does not name OpenCode leaves the request on.

A prompt result may also carry a vendor-namespaced `_meta.quota.token_count` block. Sortie never records it as spend, because it leaves out cache-read and reasoning tokens; a non-zero count only tells the adapter that the turn reached the model.

The protocol's `usage_update` session update reports the tokens currently in context and the context window's size, and neither enters a figure. Under the default declaration, its optional `cost` member is read as a running total of the session's cost, `amount` in the unit `currency` names. A three-letter currency code is recorded uppercased, and any other unit, such as `credits`, is recorded as reported. An empty `currency`, or an absent or null `cost`, records nothing. An amount that is not a finite non-negative number is unknown in that unit and makes the recorded amount a lower bound. A created session counts the amount from zero, and the first reading of a continued session counts nothing and makes the amount a lower bound. A runtime with its own declaration has this member ignored.

Sortie keeps every amount in the unit it was reported in. An amount in a unit other than US dollars, such as Kiro CLI credits or Copilot CLI premium requests, is recorded with the run and enters no token or money total. A US dollar amount prices a model that no price table prices: an amount reported for a model prices that model's share, and an amount that names no model prices the run only when the run's figure is attributed to a single model.

A session that settles no token figure, such as every Kiro CLI session and a session whose runtime sends no `usage` member, emits no `token_usage` event, is recorded unmeasured, and contributes nothing to `agent.max_tokens`. With `agent.max_tokens` set, such a run closes with `run reported no token usage, token ceiling could not bound it`. [`sortie validate`](/reference/cli/#validate) reports no `agent.kind.no_usage_reporting` warning for this kind, local or over SSH, because a session on it can carry a figure. How a run with no figure, or with a figure marked as a lower bound, reads on each surface is on the [HTTP API](/reference/http-api/), [CLI](/reference/cli/), and [dashboard](/reference/dashboard/) references.

Whether a session measures tokens is visible in the capability record: the once-per-session notice names `token counts` when the declaration reads no token figure, and the entry is lowered when the first turn that reached the model ends with no figure while no earlier turn had one; see [capability tracking](#capability-tracking).

### Runtime identification

Sortie selects a session's declaration from the `agentInfo.name` of the `initialize` response:

- A name Sortie ships a declaration for selects that declaration.
- Any other name selects the default declaration.
- A response that carries no name selects the declaration of the runtime `agent.command` names, and the default declaration when it names none. `agent.command` names a runtime when one of its words is the runtime's executable or npm package; on an SSH launch Sortie reads the remote command, never the `ssh` executable.

Before the handshake, the command alone decides what the launch carries for measurement: the OpenCode title setting, and the `initialize` subscription that lets Sortie read a Copilot CLI usage-limit refusal or token limit.

When the handshake names a runtime other than the one `agent.command` names, the session runs under the handshake's declaration and logs one `Warn` record, with `component=clientprotocol-adapter`:

| Log message | Fields |
|---|---|
| `agent runtime differs from its configured command` | `configured_runtime`, the declaration the command named; `handshake_runtime`, the name the handshake reported; `usage_declaration`, the declaration the session runs under |

Sortie does not start the runtime again. A command that names no runtime Sortie ships a declaration for logs nothing.

---

## Token limits

A turn that a token limit of the model ended is reported as `turn_failed` with error kind `turn_token_limit`. The `max_tokens` stop reason does so for every runtime. Sortie also recognizes these runtime-specific shapes:

| Runtime | Also recognized |
|---|---|
| [Copilot CLI](/reference/agent-client-protocol-copilot/#token-limits) | Some rejected prompts and cut answers |
| [OpenCode](/reference/agent-client-protocol-opencode/#token-limits) | An answer still cut after the runtime's own continuations |
| [Kiro CLI](/reference/agent-client-protocol-kiro/#token-limits), `--agent-engine v3` | An overflow with auto-compaction off |
| [Gemini CLI](/reference/agent-client-protocol-gemini/#a-normal-looking-stop-reason-does-not-mean-the-turn-ended-cleanly) | Nothing else |
| Any other runtime | Nothing else |

Each runtime page also lists the endings Sortie misses. An ending Sortie does not recognize keeps the outcome it would otherwise have. When a turn reports more than one thing, a `cancelled` stop reason wins, then a usage-limit refusal, then the token limit. A token limit met by the [credential-verification request](#the-credential-verification-request) ends `credential_unverified` and is retried.

---

## Usage limits

The protocol carries no usage-limit report, so a session reports the limits of the plan or account behind the runtime only through a source Sortie ships for one specific runtime. The runtime is recognized from the name its handshake reports or, for Kiro CLI on one engine, from the launch command. A session whose runtime has no source reports no limits. A limit reaches the dashboard and the `rate_limits` member of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state) under the key `agent-client-protocol`.

| Runtime | How the limits are read | Reference |
|---|---|---|
| Copilot CLI | Pulled when a turn ends, from GitHub with the first GitHub token the runtime's environment carries, or, without one or when GitHub refuses it, by asking the runtime's own command on its host. | [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/) |
| Gemini CLI | Pulled when a turn ends, from the endpoint the runtime itself calls, with the runtime's Google sign-in. | [Gemini CLI usage limits](/reference/agent-client-protocol-gemini/#usage-limits) |
| Kiro CLI | Pulled when a turn ends, over the session's own connection. | [Kiro CLI usage limits](/reference/agent-client-protocol-kiro/#usage-limits) |
| OpenCode | Pulled when a turn ends, by running the runtime's own command on its host. | [OpenCode usage windows](/reference/agent-client-protocol-opencode/#usage-windows) |

A pull runs after a turn ends and not after a turn that was cancelled or timed out. The credential-verification session pulls nothing. A pull that fails reports nothing and leaves the limits already reported in place. A pull that finds the runtime cannot answer in this session, such as a Gemini CLI on an API key, stops the pulls for the rest of the session.

---

## Permission handling

[`permissions`](#permissions) sets how the adapter answers a `session/request_permission` request. With `deny-all`, the default, the adapter applies the refusal posture every agent adapter shares:

| What the request asks for | What the adapter does |
|---|---|
| Consent to act, selecting from a runtime-offered set of options, under `permissions: approve-all` and an offer with exactly one `allow_once` option | Selects that option, by kind and never by identifier, name, or position, and the call proceeds. It never selects `allow_always`: the runtime keeps that grant in its own store, where it outlives the declared posture. No notification is emitted. |
| Consent to act, selecting from a runtime-offered set of options, in every other case | Selects the first offered option whose own kind refuses (`reject_once`, or `reject_always` when no `reject_once` option is offered), emits a `notification`, and leaves the turn open. Whether the turn goes on is the runtime's choice: a runtime that then answers the prompt with the `cancelled` stop reason, as OpenCode does after a refused direct tool call, has the turn recorded as [`turn_failed`](/reference/errors/#agent-errors). |
| Consent to act, with no refusing option offered at all | Answers with the cancelled outcome, emits a `notification`, and ends the attempt with [`turn_input_required`](/reference/errors/#agent-errors); the option set gave the adapter no way to decline without granting something. |
| An answer only a person could give, `elicitation/create` | Answered `method not found` at the protocol level, emits a `notification`, and ends the attempt with `turn_input_required`. |
| Any other method this client does not implement | Answered `method not found`; the turn continues and a `malformed` event is recorded. |

A request arriving between turns is answered the same way, and an ending it produces is held until the next turn: that turn starts, delivers the notification, and ends immediately without sending a prompt. A request ending the attempt is not retried, the run is recorded with status `needs_person` rather than `failed`, and an ordinary run [parks the issue](/reference/state-machine/#runs-that-wait-for-a-person).

A session that delivered at least one declared tool server, and then meets a permission request answered by refusal, is told once per session that any tool gated the same way cannot be called: the adapter emits one `notification` and logs one `Warn` record.

`approve-all` leaves a tool the runtime's own configuration denies denied, and does not answer `elicitation/create`. A posture that never asks in the first place leaves no such signal on this path; see the runtime-specific pages for what each runtime's own configuration needs to reach that posture, and [what a delivered tool server needs to be callable](#tool-call-tracking).

---

## Tool call tracking

Sortie's tools reach the session as MCP servers declared on `session/new` (or a continuation call), and the runtime carries every call and result. The adapter observes rather than routes: it correlates a `tool_call` update with its own terminal `tool_call_update` by the call's own identifier and emits one `tool_result` event per completed or failed call, carrying the tool name, the duration between begin and end, the error flag, and the terminal update's own `title` as the message. The protocol's optional tool `name` is not read. The call is named by its kind, so the name is one of `read`, `edit`, `delete`, `move`, `search`, `execute`, `think`, `fetch`, and a call of kind `other`, `switch_mode`, an absent kind, or an unrecognized kind reports no name. A `read` call is classed as a read, `edit`, `delete`, and `move` calls as an edit, and an `execute` call as a shell call; the other kinds carry no class. The call's main argument is the path of its first reported location for a read, edit, delete, or move, and the call's title for an `execute`, because the protocol defines no command member. The other kinds carry none.

Copilot CLI's skill call is the exception for kind `other`, and for an absent or unrecognized kind, which reads as `other`. A call whose `title` begins `Using skill: ` is named `skill` and classed as a skill call, and its argument is the string under `skill` in the call's `rawInput`. Sortie records that argument as the skill name, which [`sortie stats`](/reference/cli/#skill-calls) and the dashboard count; a call with no such string is named and classed but records no skill. Sortie recognizes the call only when `agent.command` names Copilot CLI. The served members are listed in the [HTTP API reference](/reference/http-api/), and the [dashboard reference](/reference/dashboard/#session-view) shows how they read in the session view.

Every tool call's declared kind is normalized to a closed, ten-value set: `read`, `edit`, `delete`, `move`, `search`, `execute`, `think`, `fetch`, `switch_mode`, and `other`, substituting `other` for an absent or unrecognized value.

Delivery and discovery are not the same as callability. The session-creation request carries the declaration and the runtime launches the server and reads its tool list, but a runtime that asks for consent before invoking a tool meets this adapter's refusal, and the tool is never invoked.

The protocol's stdio server declaration carries no trust or pre-authorization field, so a declared server cannot be marked pre-authorized on the wire; the only lever is the runtime's own configuration, reached through `agent.command` and whatever configuration file that runtime reads. See the runtime-specific pages for what each runtime's own switches grant.

---

## MCP

The worker writes `.sortie/mcp.json` for every agent kind. Session start reads it and renders its servers into the wire shape `session/new` carries.

A runtime whose handshake reports `mcpCapabilities.http` as `true` receives Sortie's own tool server as an HTTP entry, on a local launch and on an SSH launch. Sortie starts the server on the orchestrator host. The entry carries the server's loopback address, which on an SSH launch is the remote end of the launch's reverse forward, and a per-session bearer as an `Authorization` header. The protocol has no reference form for a header value, so the bearer and every operator HTTP header value travel literally inside the `session/new` request, and a runtime that logs its requests can write them down. See [delivery over SSH](/reference/agent-extensions/#delivery-over-ssh).

A runtime that accepts only HTTP servers is why the HTTP route applies to local launches too: `copilot --acp` discards every stdio entry without an error or a notification, so Sortie's tools reach it only over HTTP, and an operator stdio server never does.

A runtime that does not report HTTP support receives the generated stdio entries on a local launch. On an SSH launch it receives no server, runs without Sortie's tools, and the session declares a gap. An operator HTTP server is omitted for such a runtime, and the tool-servers capability entry is lowered for the rest of the session (see [capability tracking](#capability-tracking)).

On an SSH launch, stdio servers from `mcp_config` are never sent. A server whose `enabled` field is explicitly `false` in the generated configuration is dropped before rendering, because the protocol carries no disabled state of its own.

After `session/new` returns, session start waits up to `read_timeout_ms` for the runtime to connect to Sortie's HTTP server. When none connects, the session declares the `no_connection` gap and its first-turn prompt carries no tool advertisement. This is the one signal Sortie has for a runtime that drops declared servers without saying so.

Whether a declared server's tools are actually reachable once the session starts depends on the runtime's own workspace-trust and approval configuration, not on delivery; see [tool call tracking](#tool-call-tracking).

### `mcp_config`

`agent-client-protocol.mcp_config` names an operator-supplied MCP server configuration file. The worker reads it, merges its servers with the `sortie-tools` entry into the generated copy, and this adapter renders the merged result the same way it renders the generated configuration on its own. A relative path resolves against the directory containing `WORKFLOW.md`. An unreadable path, a file that is not valid JSON, or a file already declaring a server named `sortie-tools` fails the attempt before the session starts.

---

## Capability tracking

Every session keeps a record of four capabilities this transport can deliver, each starting at a resolved state before the handshake and only ever lowering, never rising, within the session:

| Capability | Starts at | Lowered when |
|---|---|---|
| Tool servers | Delivered | Sortie withheld a server or never reached its own: the handshake did not advertise `mcpCapabilities.http`, the worker host refused the reverse forward, the tool server did not start, or the runtime never connected. SSH launches also lower it for operator stdio servers. See [when a session runs without the tools](/reference/agent-extensions/#when-a-session-runs-without-the-tools). |
| Token counts | Absent, unless the session's usage declaration reads a token figure | The first turn that reached the model ends with no figure while no earlier turn had one. See [token accounting](#token-accounting). |
| Session continuation | Delivered | The handshake advertises neither `session/load` nor `session/resume`, or an attempted continuation call is not confirmed. See [session resume mechanism](#session-resume-mechanism). |
| Agent version | Delivered | The handshake's `initialize` response carries no `agentInfo`. |

Once per session, the adapter emits one `notification` naming every entry then in the gap state, in this fixed order. It emits it right after the first turn's `session_started` event. Session start has already settled the tool-server outcome by then, on a local launch with a stdio runtime as on any other, because it waits up to `read_timeout_ms` for an HTTP runtime's first connection. The token counts entry starts there unless the session's usage declaration reads a token figure, so a Kiro CLI session carries this notice on that entry alone and reads `this session started with a declared capability gap in: token counts`.

A capability lowered afterward is logged at `Warn` instead of producing a second notice, so an unfamiliar line in the run log after that point is recognizable as a declared limit rather than as an unreported error.

---

## Session resume mechanism

Supplying a session ID saved from a previous run at session start attempts continuation; the route depends on what the handshake advertised, in this fixed order: `session/load` when the handshake advertises `loadSession: true`, otherwise `session/resume` when the handshake advertises `sessionCapabilities.resume`, otherwise no continuation is attempted and a fresh session is created with `session/new`.

Before either continuation call, the adapter sends one request naming a vendor-namespace method no protocol release can claim, and records the error code the runtime answers it with, if any. This negative control lets the adapter tell an unimplemented continuation method apart from a genuinely broken one by comparing that code against the one the continuation call returns, though both outcomes still lower the capability and fall back the same way.

`session/resume`'s own response is enough to confirm it: a successful response means the identifier resumed. `session/load` needs more: a successful response alone is not treated as confirmation, because a runtime can answer success while replaying nothing. The adapter also requires at least one replayed message chunk for the loaded identifier, observed either before the response arrives or within `read_timeout_ms` after it; without one, the load is treated as unconfirmed.

Whichever continuation route is attempted, an error response, a timeout on that call or on the negative control before it, or (for `session/load`) no observed replay lowers the session continuation capability entry and falls back to `session/new` within the same session-start call; none of these outcomes fails the session on their own account.

A `session/load` call for a session this adapter's own process created is held until the wall clock leaves the UTC minute in which that creation happened, bounded at one minute.

This spacing exists to protect against a class of runtime defect where a load issued too soon after a session's own creation destroys that session's resumability outright, including every later attempt to load it; a runtime with this defect is documented on its own page.

The wait is measured in process memory, so it does not cover a session created by a previous process, and on an SSH launch it is measured on the orchestrator host's clock rather than the runtime host's.

---

## Session close

`session/close` is sent during teardown when the handshake's `initialize` response advertises `sessionCapabilities.close`. A handshake advertising no `sessionCapabilities` object at all, or one that omits `close`, means this adapter never selects it: the session then ends only through process termination, described in [process shutdown](#process-shutdown). The call is bounded at half of whatever remains of the graceful teardown window, so it can never itself consume the whole window at the expense of the signal that follows it.

A [credential-verification](/reference/workflow-config/#credential-verification) session's own teardown sends `session/delete` in its place, on the same bound, when the handshake advertises `sessionCapabilities.delete`; a runtime that advertises `close` but not `delete` still gets an ordinary `session/close` for its verification session.

A failed delete is logged at Warn rather than Debug, since a failed close only means an already-going-away process is a little slower to notice, while a failed delete means the verification conversation is left stored on the runtime's side.

A runtime whose handshake advertises neither method leaves that conversation in its own store on every check that runs, whatever the outcome. Both documented runtimes on this kind are in that position: neither Gemini CLI nor Kiro CLI on this route advertises a close or delete method. [Gemini CLI's own page](/reference/agent-client-protocol-gemini/#sessions-are-not-closed-through-the-protocol) names where that leaves the conversation; no location is established for Kiro CLI on this route.

---

## SSH remote execution

When the worker configuration includes `ssh_hosts`, the adapter launches the local `ssh` binary and runs the configured command on the remote host instead of locally. The subprocess model stays persistent per session: one SSH invocation wraps the runtime for the session's whole lifetime, the same as a local launch keeps one subprocess alive across turns.

### SSH options

The adapter uses the shared `sshutil` transport defaults, the same ones every other SSH-capable adapter uses. A launch that delivers Sortie's tools adds a reverse forward and the options that go with it; see [delivery over SSH](/reference/agent-extensions/#delivery-over-ssh).

| Option | Value | Purpose |
|---|---|---|
| `StrictHostKeyChecking` | Configurable (default: `accept-new`) | Host key verification policy. Set via [`worker.ssh_strict_host_key_checking`](/reference/workflow-config/#worker). Allowed values: `accept-new`, `yes`, `no`. |
| `BatchMode` | `yes` | Disables interactive prompts. |
| `ConnectTimeout` | `30` | Connection timeout in seconds. |
| `ServerAliveInterval` | `15` | Keepalive interval in seconds. |
| `ServerAliveCountMax` | `3` | Number of missed keepalives before disconnect. |

### What an SSH launch does not carry

The remote runtime receives the entries of [`env`](#env), the OpenCode title setting described under [token accounting](#token-accounting), and what OpenSSH itself forwards, and nothing else of Sortie's environment unless [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) names it. The generated configuration's `env` block never leaves the orchestrator host; see [MCP](#mcp). A credential a specific runtime needs on the remote host has to already be present there, or forwarded by `env` or `worker.ssh_pass_env`; this kind manages none of its own.

### Exit codes

SSH exit code `255` (a connection failure) and exit code `127` (the remote binary not on `PATH`) both reach the session as the loss of its connection and report `port_exit`, whether the session was still starting or running a turn. A `127` during startup is the runtime exiting before its handshake completes, so session start reports the [early exit report](/reference/errors/#early-exit-report), carrying `exit status 127` and the remote shell's own message. A missing local `ssh` binary is the one launch failure reported as `agent_not_found`.

---

## The credential-verification request

The protocol's session creation carries no member that drops a runtime's instructions, tools, or skills, so the generic kind has no reduction of its own. A [credential-verification](/reference/workflow-config/#credential-verification) session on a local launch gets one only when the command line names a runtime Sortie has switches for: the executable, or its npm package, appears in `agent.command`. The switches are added after your command line, for that session only.

| Runtime | Switches added | The request still carries |
|---|---|---|
| Gemini CLI | `GEMINI_SYSTEM_MD`, naming a temporary file that holds a short fixed system prompt | All tools, project instructions, and user instructions |
| Copilot CLI | `--available-tools view` and `--no-custom-instructions` | The built-in system prompt, the read-only `view` tool, and both instruction sets, because the runtime loads its instruction files over the protocol whatever the switch says |
| OpenCode | `OPENCODE_CONFIG_CONTENT`, denying every tool | Project instructions, user instructions, and the built-in system prompt |
| Kiro CLI | `KIRO_AGENT_CONFIG_DIR` and `--agent`, selecting an agent with no tools that is defined in a temporary directory | Project instructions, user instructions, and the built-in system prompt |

Sortie creates the temporary file or directory on the launching host and removes it when the session ends. A launch carries everything in these cases:

- The launch is remote, because the command line is not visible there and a file Sortie writes exists only on the launching host.
- The command line names no runtime from the table, or names more than one.
- The command line, `args`, or Sortie's environment already sets one of the switches the runtime would get. Replacing your own setting could change the model, provider, or credential the runtime uses. The exception is a configuration document held in a variable, which Sortie adds its setting to instead of replacing; see the runtime's own page.
- The runtime is Kiro CLI and neither the command line nor `args` has `--model`. Selecting an agent replaces your default agent, which could carry the model, and the verification agent sets none.

A runtime that exits before it responds on the first check is checked once more with none of these switches; see [credential verification](/reference/workflow-config/#credential-verification).

---

## Authentication

Sortie manages no credential for this kind. A local subprocess inherits the full parent process environment, with the entries of [`env`](#env) laid over it, and whichever runtime `agent.command` names reads its own credential from it, exactly as every other agent adapter's subprocess does. There is no adapter-specific preflight, canary, or environment variable, because there is no fixed runtime to preflight.

Whether the credential actually works is still settled, like every kind, by the [credential-verification step](/reference/workflow-config/#credential-verification) unless Sortie proved the same setup recently: a runtime whose `initialize` or `session/new` answers `-32000` there fails the run with `credential_unverified` before any working turn, and one that exits before it answers fails it with the [early exit report](/reference/errors/#early-exit-report) under `port_exit`. See the [session start errors table](#session-start) for the exact mapping.

A remote session inherits the build host's environment instead. This kind declares no credential variable, so a remote launch carries nothing on its own account beyond the entries of `env`: put what the named runtime reads on the host, or name it under [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent).

See the pages for [Gemini CLI](/reference/agent-client-protocol-gemini/), [Kiro CLI](/reference/agent-client-protocol-kiro/), [Copilot CLI](/reference/agent-client-protocol-copilot/), and [OpenCode](/reference/agent-client-protocol-opencode/) on this route for what each runtime actually reads, and what a stored login versus an API-key credential changes about what the session can do.

---

## Key differences from other adapters

| Aspect | Claude Code | Codex | Agent Client Protocol |
|---|---|---|---|
| Kind | `claude-code` | `codex` | `agent-client-protocol` |
| Default command | `claude` | `codex app-server` | None; `agent.command` names both the runtime and its protocol-mode switch |
| Subprocess model | New process per turn | Persistent process across turns | Persistent process across turns |
| Protocol | CLI flags + JSONL stdout | JSON-RPC 2.0 over stdin/stdout | Agent Client Protocol: newline-delimited JSON-RPC 2.0 over stdio |
| Session ID source | UUID generated by adapter | Thread ID from `thread/start` response | `session/new` response, or the resumed identifier when continuation is confirmed |
| Resume mechanism | `--resume <UUID>` | `thread/resume` or automatic within session | `session/load` or `session/resume`, whichever the handshake advertises, confirmed by a negative control and, for load, by observed replay |
| Token accounting | The result event's `model_usage_since_last_result`, with the runtime's session journal settling what it leaves open | `thread/tokenUsage/updated` notification, with the thread's rollout file settling what it leaves open | The `session/prompt` result's `usage` member and the runtime's own records, read on the runtime's host, under the usage declaration the handshake selects; locally and over SSH alike |
| Model reporting | Per served model, from `model_usage_since_last_result` and the journal | From the thread-open response, updated on reroute | From the runtime's records, where they name the serving model; none otherwise |
| Permission control | `--permission-mode` or `--dangerously-skip-permissions` | `approvalPolicy` and sandbox policy | `session/request_permission`, refused with the turn left open (the runtime decides whether it goes on), approved once under `permissions: approve-all`, or the attempt ends when only a person could answer |
| Sortie's tools | Derived config file on `--mcp-config`, an inline document over SSH | Generated servers re-expressed as command-line overrides; over SSH they ride the session's standard input | Generated servers re-expressed on `session/new`; over SSH a runtime that accepts HTTP MCP servers reaches them, and any tool is callable only when the runtime's own configuration authorizes the call without asking |
| Authentication | `ANTHROPIC_API_KEY` (+ Bedrock, Vertex) | `CODEX_API_KEY` or cached Codex auth | None managed by Sortie; the named runtime authenticates itself |

---

## External references

- [Agent Client Protocol specification](https://agentclientprotocol.com/protocol/overview): the protocol's own reference for `initialize`, `session/new`, `session/prompt`, and every method this adapter drives
- [Agent Client Protocol schema](https://github.com/agentclientprotocol/agent-client-protocol): the versioned schema this adapter's generated wire types are pinned against
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification): wire format used over stdio
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification): the protocol behind a declared tool server's own tool calls

---

## Related pages

- [Gemini CLI on the Agent Client Protocol](/reference/agent-client-protocol-gemini/): the first runtime published on this route
- [Kiro CLI on the Agent Client Protocol](/reference/agent-client-protocol-kiro/): the second runtime published on this route
- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/): the Copilot CLI launch command, credential, and spend
- [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/): the OpenCode launch command, configuration, and spend
- [WORKFLOW.md configuration reference](/reference/workflow-config/): full `agent` schema and the `agent-client-protocol` extension block
- [Environment variables reference](/reference/environment/): how a runtime's own credential reaches its subprocess
- [Error reference](/reference/errors/#agent-errors): all agent error kinds with retry behavior
- [Adapter model](/concepts/adapter-model/): why adding a kind never changes the orchestration core
- [Run the full cycle with Gemini CLI](/getting-started/github-gemini-end-to-end/): a first run on this kind end to end, with Gemini CLI and GitHub Issues
