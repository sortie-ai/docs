---
title: "Agent Extensions"
description: "Reference for Sortie agent extensions: .sortie/status file protocol, tracker_api, sortie_status, workspace_history, cost_budget, and notify_operator tools with schemas and errors."
author: Sortie AI
date: 2026-03-26
weight: 90
url: /reference/agent-extensions/
---
Agents running inside a Sortie session have two extension surfaces beyond the codebase and rendered prompt: a **file-based signaling protocol** and **callable tools** delivered over MCP. The file protocol lets the agent influence orchestration flow by writing a single file. The tools give the agent structured access to tracker data, session metadata, run history, and the issue's token and money budgets, plus an outbound notification path to a human operator.

See also: [agent communication model](/concepts/agent-communication/) for why two channels exist, [environment variables reference](/reference/environment/#mcp-server-environment) for MCP server environment, [WORKFLOW.md configuration](/reference/workflow-config/) for the `agent` section.

---

## `.sortie/status` file protocol

The agent-to-orchestrator advisory signal. This is not a tool: it's an out-of-band file written by the agent to tell the orchestrator "stop dispatching me." No SDK, no network call, no runtime dependency. One shell command.

### Path

`.sortie/status` relative to the workspace root.

### Writing the file

```sh
mkdir -p .sortie && echo "blocked" > .sortie/status
```

To say why, write the reason on the lines after the value. See [stop statement](#stop-statement).

### Recognized values

| Value | Meaning |
|---|---|
| `blocked` | The agent cannot proceed without human intervention. |
| `needs-human-review` | Work is complete but requires human review before merging or closing. |
| `no-change-needed` | The requested outcome already held before the run started, and the agent made no change to reach it. |

All three values suppress continuation retry and eventually release the issue claim, but they diverge at three points in the run: whether the self-review phase runs (`blocked` never enters it; `needs-human-review` and `no-change-needed` do, when self-review is enabled and the issue is still active), what each value means if written again inside that phase, and what happens to the issue on exit.

`blocked` parks the issue where the dispatch drives issue state, or releases the claim otherwise; it performs no tracker transition. `needs-human-review` triggers a handoff transition to `tracker.handoff_state` when configured, the issue is still active, the dispatch drives issue state, and the [handoff-evidence verdict](/reference/state-machine/#handoff-evidence) permits it.

`no-change-needed` triggers the same handoff transition under the same configuration and activity conditions, but targets `tracker.no_change_state` where that field is set (falling back to `tracker.handoff_state` otherwise) and is never withheld by the handoff-evidence verdict: a declaration that survives self-review always counts as work observed.

On a dispatch rule that carries `next`, either value makes a [stage hop](/reference/state-machine/#stage-hop) in place of that transition: Sortie adds the next stage's label, writes no tracker state, and falls back to the transition only when the hop cannot be made. `blocked` never hops.

See [handoff evidence: declaring that nothing needed changing](/reference/state-machine/#declaring-that-nothing-needed-changing) for the full mechanism, including what self-review confirmation requires and what happens with self-review disabled.

### Orchestrator behavior

When Sortie detects a recognized value in `.sortie/status`, all three signals complete the current turn normally and break the turn loop: no further turns are attempted. From there they diverge.

**`blocked`:**

1. Exits the worker run. The signal is excluded from the self-review phase by name, whatever `self_review.enabled` says.
2. Performs no tracker transition.
3. Where the dispatch drives issue state, parks the issue and holds it out of dispatch. See [the parked-issue release rules](/concepts/agent-communication/) for how a park lifts. Where the dispatch does not drive issue state (a session started by a [label command](/reference/label-commands/)), releases the claim instead.
4. Does **not** schedule a continuation retry.

On an issue under a [handoff hold](/reference/reactions/#handoff-hold), a `blocked` run that drives issue state also ends the hold, and no handoff is written.

**`needs-human-review`:**

1. Where `self_review.enabled` and the issue is still active, enters the [self-review phase](/guides/configure-self-review/) before exiting. A pending completion signal is consumed on entry; the phase reports its own outcome there and can still convert the exit to the `blocked` disposition.
2. Exits the worker run.
3. When `tracker.handoff_state` is configured, the issue is still active, the dispatch drives issue state, no terminal observation intervenes, and the [handoff-evidence verdict](/reference/state-machine/#handoff-evidence) permits it, performs the handoff transition, or a [stage hop](/reference/state-machine/#stage-hop) in its place when the dispatch rule carries `next`. Under a [handoff hold](/reference/reactions/#handoff-hold), the transition waits for the pull request's checks.
4. Releases the issue claim.
5. Does **not** schedule a continuation retry.

If the handoff transition in step 3 fails (network error or permission denied), the orchestrator logs a warning and releases the claim without retry. The agent finished its work. Retrying would be wrong.

**`no-change-needed`:**

1. Where `self_review.enabled` and the issue is still active, enters the [self-review phase](/guides/configure-self-review/) before exiting, on the same admission terms as `needs-human-review`. If the phase does not confirm the declaration (anything other than exactly one iteration ending on a `pass` verdict, with no failing verification result), the declaration is retracted, and the run exits as an ordinary normal exit: the [handoff-evidence policy](/reference/state-machine/#handoff-evidence) inspects the workspace for the verdict exactly as it would for a run with no declaration at all. On a deployment with self-review disabled, no such check runs and the declaration stands unverified.
2. Exits the worker run.
3. A declaration that stands always counts as work observed and is never withheld: when `tracker.handoff_state` is configured, the issue is still active, the dispatch drives issue state, and no terminal observation intervenes, performs the handoff transition to `tracker.no_change_state` where that field is set, or to `tracker.handoff_state` otherwise. When the dispatch rule carries `next`, a [stage hop](/reference/state-machine/#stage-hop) takes the place of that transition. A run on an issue under a [handoff hold](/reference/reactions/#handoff-hold) does not move it to `tracker.no_change_state`.
4. Releases the issue claim, resets the consecutive handoff-absence count, and releases a park held for consecutive absences. Where `tracker.handoff_evidence` is `off`, no verdict is computed and neither the reset nor the park release happens; resolving the transition target is the declaration's only effect there.
5. Does **not** schedule a continuation retry.

A parked issue is released by one of three gestures: the tracker state changes to something other than the one it was parked in, the parking label is removed after Sortie has seen it on the issue, or a later run for the issue produces observable work. See [how a park ends](/reference/state-machine/#how-a-park-ends) for the full rules. A `needs-human-review` exit with no `tracker.handoff_state` configured performs no tracker write at all, so the issue is immediately eligible for re-dispatch on the next poll.

The full interaction between `.sortie/status` and `tracker.handoff_state` is documented in the [A2O protocol specification](https://github.com/sortie-ai/sortie/blob/main/docs/agent-to-orchestrator-protocol.md).

### Stop statement

The first line of `.sortie/status` is the value. Every line after it is an optional **stop statement**: the agent's reason for stopping. A file with one line has no statement and behaves as described above.

```sh
mkdir -p .sortie && printf '%s\n' "blocked" "The ticket asks for both soft and hard delete of invoices." "Which one should the API expose?" > .sortie/status
```

| Aspect | Behavior |
|---|---|
| Applies to | `blocked`, `needs-human-review`, and `no-change-needed`. Sortie takes the statement from the read that produced the signal, after a coding turn or inside the self-review phase. A `no-change-needed` declaration that self-review retracts takes its statement with it. |
| Read bound | The first 1024 bytes of the file, the value line included. A longer file is cut there, and the published statement ends with `…`. |
| Cleanup before publishing | Line endings become line feeds. Control characters other than tab and line feed are removed. Invalid UTF-8 is replaced with U+FFFD. Secrets Sortie knows are masked as `[redacted]`, including a trailing fragment of one that the read bound cut. Surrounding whitespace is trimmed, and a result longer than 1024 characters is cut there and ends with `…`. A statement that is empty after this is not published, and the stop is reported without it. |
| Where it appears | On the `session.stopped` event, and with the run itself. The tracker comment, Slack, Telegram, and Discord show it as plain text after the message, separated by a blank line, and the webhook carries it under `agent_text`. A `session.stopped` template on a `slack`, `telegram`, `discord`, or `tracker_comment` entry replaces that text, and the statement then appears only where the template prints `agent_text` or includes `sortie.default`; `sortie validate` warns about a template that does neither. The statement itself is unchanged by a template. Telegram and Discord cut the whole message at their length limit, so a long message can cut the statement. See [what each destination receives](/reference/workflow-config/#what-each-destination-receives). Every run that ended on a recognized status keeps that status and the statement in its run history, whatever the notification settings. The [HTTP API](/reference/http-api/#get-apiv1runs-run-history) serves both with each run, and the dashboard shows the statement beside the outcome (see [run outcome words](/reference/dashboard/#run-outcome-words)). |
| Who sees it | A destination receives it only when its `events` list names `session.stopped`, or, for the tracker comment, when the deprecated `tracker.comments.on_completion` is `true`. With neither, no notification carries it, but the run still does. |

The statement is the agent's own text, written for people who read the issue. Sortie masks only the secrets it knows, so the agent must not write credentials into it. The tracker comment never carries the agent kind, the session ID, or error text, but the statement can carry anything the agent writes. See [the security model](/concepts/security/#what-reaches-a-tracker-comment).

### Edge cases

| Condition | Behavior |
|---|---|
| File absent | Normal behavior: continue and retry as configured. |
| Unrecognized value | Ignored. Warning logged. Normal behavior continues. Lines after it are not read as a statement. |
| Read error | Treated as absent. Warning logged. Never fails the worker run. |
| Workspace directory, `.sortie/`, or `status` is a symbolic link, the wrong entry type, or was swapped while Sortie opened it | Rejected. Treated as absent. Warning logged. |

### Auto-injection

Sortie appends protocol instructions to the first-turn prompt automatically, after the rendered template and after the tool advertisement when one is written. The agent receives this text without any workflow author configuration. It opens with its own level-2 heading, so it is a separate section of the prompt:

```
## Report your status

If you determine that you cannot make further progress on this task without human
intervention, or if your work is complete and requires human review, or if you
determine that the requested outcome already held and you changed nothing, signal
the orchestrator by running the following, replacing STATUS with exactly one of
the three values below:

    mkdir -p .sortie && echo "STATUS" > .sortie/status

Use "blocked" when you cannot proceed. Use "needs-human-review" when your work is
complete and awaiting review. Use "no-change-needed" when the requested outcome
already held before you started and you made no change to reach it. Do not write
"no-change-needed" if you performed any work. Do not write this file during normal
productive work.

Give your reason on the lines after the value: for "blocked", what you need from a
person; for "no-change-needed", why nothing had to change; for
"needs-human-review", what the reviewer should check. For example:

    mkdir -p .sortie && printf '%s\n' "blocked" "The ticket asks for both soft and hard delete of invoices." "Which one should the API expose?" > .sortie/status

Sortie may publish the reason in its comment on the issue and in operator
notifications, so write it for the people who read the issue, name files by their
path in the repository, never include credentials or other secrets, and keep the
whole file under 1024 bytes.
```

The last paragraph asks for a reason but does not require one: a file with a value alone is valid. Continuation turns do not repeat the instructions. You can include your own instructions in prompt templates too. Duplicates are harmless.

During the self-review phase, a second injected instruction supersedes this one for the duration of the phase: it tells the agent to report through `.sortie/review_verdict.json` instead, that writing `needs-human-review` to `.sortie/status` there neither ends the phase nor substitutes for a verdict, and that `blocked` still ends the phase.

This second instruction names only those two values; it says nothing about `no-change-needed`. In the loop itself, though, only `blocked` is read for anything: any other value written during the phase, `no-change-needed` included, is inert there the same way an in-phase `needs-human-review` is.

### Cleanup and protection

Sortie deletes `.sortie/status` before each new dispatch, so a stale signal from a previous run cannot affect the new one.

Sortie deletes it again at these points in a run: when a completion signal admits the run to the [self-review phase](/guides/configure-self-review/), and after every review turn and every fix turn inside that phase. Which value was read makes no difference at those points; `blocked`, `needs-human-review`, and `no-change-needed` are all removed.

The read after a coding turn deletes nothing, so a recognized value written there stays on disk through teardown on a run that never enters the phase. Every deletion is best-effort and applies the same rejection as the read: a link or wrong-type entry at the workspace directory, `.sortie/`, or `status` leaves the file in place rather than following it; a deletion that fails is logged and changes nothing else about the run.

An absent or empty file therefore carries two meanings: the agent has written nothing, or Sortie has already acted on what it wrote. A value that an `after_run` hook or a later `cat` finds may be one that Sortie has already acted on, because the read after a coding turn leaves it in place.

Sortie writes `.sortie/.gitignore` (containing `*`) before any session data reaches disk. This prevents credentials in `.sortie/mcp.json` from being committed and blocked by GitHub Push Protection.

### Full specification

The complete normative spec lives in [agent-to-orchestrator-protocol.md](https://github.com/sortie-ai/sortie/blob/main/docs/agent-to-orchestrator-protocol.md) in the main repo.

---

## Execution channel

Sortie delivers tools to agents through an MCP server named `sortie-tools`, which is the `sortie mcp-server` subcommand. Whether a given session reaches it depends on the agent kind and on where the session runs.

Before each agent session, the worker generates `.sortie/mcp.json` inside the workspace directory. This file declares the `sortie-tools` MCP server entry with the absolute path to the `sortie` binary, the workflow path, and session environment variables. Sortie reads it for every session, and what each adapter hands the runtime differs; see [delivery by agent kind](#delivery-by-agent-kind).

The server reaches a runtime in one of these shapes:

| Shape | Who starts the server | Used for |
|---|---|---|
| stdio | The agent runtime spawns `sortie mcp-server` as its own child process. | A local launch of every kind that delivers tools, except an `agent-client-protocol` runtime that advertises HTTP MCP support. |
| HTTP | Sortie starts `sortie mcp-server --http` on the orchestrator host, one server per session, and the runtime connects to it over a loopback port. | Every SSH launch, and a local `agent-client-protocol` launch whose runtime advertises HTTP MCP support. |

Session context (issue ID, workspace path, database path, credentials) flows to the MCP server via the `env` block in `.sortie/mcp.json`. Credentials (`SORTIE_*` variables from the orchestrator process) are explicitly included in this block. They do not rely on process inheritance. An HTTP server is a child of the orchestrator rather than of the runtime, so it starts with the orchestrator's environment overlaid with that block. See [MCP server environment](/reference/environment/#mcp-server-environment) for the full variable table.

If the agent block belonging to the session's own agent kind specifies `mcp_config`, Sortie merges the file it names with the `sortie-tools` entry. The operator's config must not use the reserved server name `sortie-tools`. The merge happens before the session starts, so an unreadable path or a config declaring `sortie-tools` fails the attempt whether or not the adapter goes on to forward the result.

A server in the merged configuration whose `enabled` field is `false` reaches no agent kind.

Sortie also appends tool documentation to the first-turn prompt for discoverability alongside MCP `tools/list`. That advertisement is withheld from a session that Sortie knows to have no channel when it writes the prompt. If the agent calls an unrecognized tool name, the MCP server returns an error response and continues the session. It does not stall or crash.

### Delivery by agent kind

The worker writes `.sortie/mcp.json` for every agent kind. Getting its servers to the runtime is the adapter's part. Every kind that delivers tools reaches them on a local launch and on an SSH launch.

| Agent kind | Local launch | SSH launch |
|---|---|---|
| `claude-code` | A file derived from the generated one, `.sortie/claude-mcp.json`, on `--mcp-config`. See [Claude Code adapter reference](/reference/adapter-claude-code/#sorties-own-tools-and-the-mcp_config-field). | The same servers as an inline JSON document on `--mcp-config`. |
| `codex` | The runtime accepts no config path, so the servers are re-expressed as configuration overrides on the app-server command line. See [Codex adapter reference](/reference/adapter-codex/#mcp). | The same overrides, sent on the SSH session's standard input instead of the command line. |
| `agent-client-protocol` | The servers are declared on `session/new`. A runtime that advertises HTTP MCP support gets Sortie's server over HTTP; any other runtime gets the stdio entries and no HTTP server. See [Agent Client Protocol adapter reference](/reference/adapter-agent-client-protocol/#mcp). | The servers are declared on `session/new` over HTTP. A runtime that does not advertise HTTP MCP support gets none. |
| `mock` | None. The simulated session launches no process, so there is nothing to deliver to. | None. |

On an SSH launch only HTTP servers are delivered. Sortie's own server reaches the runtime over the reverse forward described under [delivery over SSH](#delivery-over-ssh). A server from `mcp_config` that runs as a local program (stdio) is withheld, because the program would have to run on the worker host. An HTTP server from `mcp_config` is delivered with its URL and headers.

A header value from `mcp_config` reaches `claude-code` and `codex` by reference. The configuration names an environment variable, `SORTIE_MCP_HEADER_<n>` with `<n>` numbered from 1 in byte order of server name and then header name, and Sortie sets that variable in the runtime's environment. The value never appears in a command line or in a configuration file. The `agent-client-protocol` kind has no reference form, so it carries the value inside the `session/new` request.

A session that Sortie knows to have no tools when it writes the first prompt receives no advertisement either, whichever row it falls in. A gap found later comes [after the advertisement](#when-a-session-runs-without-the-tools).

For a kind whose adapter delivers the configuration in no form at all, an `mcp_config` value in that kind's own block cannot reach the agent. The worker still reads that file and merges its servers into the generated copy, so an unreadable path or a file declaring a `sortie-tools` server still fails the attempt, and what the merge produces goes nowhere.

[`sortie validate`](/reference/cli/#validate) reports that combination as an `agent.mcp_config` warning naming the kind. Separately, it reports any kind with no channel as an `agent.kind.no_tool_channel` warning. Both leave the configuration valid, and the run proceeds.

### Delivery over SSH

An SSH launch keeps the server on the orchestrator host. The tracker credential and the rest of the `env` block stay there. A variable reaches the worker host only if you send it yourself, for example through [`worker.ssh_pass_env`](/reference/workflow-config/#worker).

1. Sortie starts `sortie mcp-server --http` for the session. The server listens on a loopback port of the orchestrator host and announces it on its standard output.
2. The `ssh` command that launches the agent adds `-R 127.0.0.1:0:127.0.0.1:<port>`. The worker host's `sshd` allocates a free loopback port and forwards connections on it to the server. Each launch gets its own remote port, so concurrent sessions on one worker host do not collide.
3. The runtime connects to `http://127.0.0.1:<remote port>/mcp`. Every request carries `Authorization: Bearer <token>`. The token is 32 random bytes, hex encoded, generated for the session. It reaches the runtime in `SORTIE_TOOL_SERVER_BEARER`, set through the SSH session's standard input, so it appears in no argument list. The `agent-client-protocol` kind has no such reference form and sends the token as the `Authorization` header of the server declaration in `session/new`.
4. The server rejects a request for another path, a request whose `Origin` header names a non-loopback host, and a request without the bearer.
5. The server exits when the session ends.

Because a forward is part of the launch's own SSH connection, the `claude-code` kind, which starts one process per turn, opens a new forward on every turn. The server lives for the whole session.

Each remote session start also opens one short extra SSH connection that runs `true` with the same forward, to learn whether the worker host accepts it before the agent launches. A forward the worker host refuses therefore declares its gap before the first prompt.

A launch with a forward needs the standard `dd` utility on the worker host, for every kind. The worker host's `sshd` must accept remote port forwarding for the session; with OpenSSH, `AllowTcpForwarding` set to `yes` or `remote`, and no `restrict` option on the key unless it is paired with `port-forwarding`. Sortie requests a port on the worker host's loopback interface, but the host's `sshd` decides: OpenSSH with `GatewayPorts yes` opens it on all interfaces. Another user of that host can reach the port but cannot use it without the bearer.

SSH options added to a launch that carries a forward:

| Option | Value | Purpose |
|---|---|---|
| `ExitOnForwardFailure` | `no` | A refused forward does not end the launch. The session starts and declares a gap. |
| `LogLevel` | `INFO` | Keeps the `Allocated port` line that reports the remote port visible, whatever `ssh_config` sets. |
| `-R` | `127.0.0.1:0:127.0.0.1:<port>` | The reverse forward. Remote port `0` lets `sshd` choose. |

Every remote launch sets `ControlPath=none`, so a forward always belongs to the launch's own connection and never to a multiplexing master from `ssh_config`. [Remote agent shutdown](/reference/workflow-config/#remote-agent-shutdown) gives the other reason.

### When a session runs without the tools

Sortie declares a gap when a session does not reach its own tool server. A gap is final for the session, only the first reason is recorded, and it never fails the session. Sortie logs the reason, and withholds the first-turn tool advertisement when it knows the gap before the prompt is written:

```
level=WARN msg="declared tool server gap for session" component=tool-relay reason=forward_refused
```

The session also emits one `notification` event per session: `this session started with a declared capability gap in: tool servers`. On the `agent-client-protocol` kind the same notice lists every capability then in the gap state, tool servers first. When it fires depends on whether the tool-server outcome is settled at the first `session_started` event:

| Case | Notice and advertisement |
|---|---|
| `codex` and `agent-client-protocol` | Session start waits for the runtime's first connection (`agent.read_timeout_ms`), so every outcome is settled. The notice follows the first `session_started` event and the advertisement is withheld on a gap. |
| Any kind, tool server not started or forward refused or unconfirmed | Settled before the first prompt. The notice follows the first `session_started` event and the advertisement is withheld. |
| A kind that starts one process per turn, forward allocated | Unsettled until the runtime connects. The notice is deferred to just before the first terminal event of the session. It is emitted only if a gap exists by then, which for `no_connection` means the first turn completed without a connection. The advertisement has already gone out. |
| Local launch with no relay | Settled at once. A withheld HTTP server alone (a runtime without HTTP support) emits the notice and keeps the advertisement. |

| `reason` | Meaning |
|---|---|
| `relay_unavailable` | The server process did not start, exited before announcing its port, or exited during the session. |
| `forward_refused` | The worker host refused the reverse forward. |
| `forward_unconfirmed` | `ssh` reported neither an allocated port nor a refusal. |
| `runtime_without_http` | The runtime does not accept HTTP MCP servers. |
| `accept_refused` | The server refused the runtime's first authorized request because its `Accept` header named neither `application/json` nor `text/event-stream`. |
| `no_connection` | No runtime connected before the deadline. `codex` and `agent-client-protocol` wait [`agent.read_timeout_ms`](/reference/workflow-config/#agent) (default `5000`) at session start; a kind that starts one process per turn declares it when the first turn completes without a connection. |

A successful connection logs `delivered tool server to session` at `INFO`.

A server from `mcp_config` that Sortie leaves out of an SSH session logs `withheld tool servers from remote session` at `WARN` with the server names in `servers`, and the session emits the same notice. A refused forward leaves `mcp_config` HTTP servers in place. If the server process itself does not start, an SSH session carries none of them.

---

## `tracker_api`

Read and write access to the configured issue tracker (Jira, GitHub Issues, file-based). The agent does not need its own API key. Sortie uses the tracker credentials from [WORKFLOW.md](/reference/workflow-config/). All operations are scoped to the configured `tracker.project`; the agent cannot access issues in other projects.

`tracker_api` is a **[Tier 2](/concepts/agent-tools/)** tool: it requires an external dependency (a tracker API with valid credentials and project). Sortie registers the tool only when a valid tracker configuration with credentials and project is present in WORKFLOW.md.

### Input schema

The tool accepts a JSON object with these fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `operation` | string | Always | One of: `fetch_issue`, `fetch_comments`, `search_issues`, `transition_issue` |
| `issue_id` | string | `fetch_issue`, `fetch_comments`, `transition_issue` | The tracker-internal issue ID |
| `target_state` | string | `transition_issue` | The target state name (e.g., `"In Review"`) |

No additional fields are accepted. Unknown fields produce an `invalid_input` error.

---

### Operations

#### `fetch_issue`

Retrieves a single issue by its tracker-internal ID. Returns the full issue record.

**Request:**

```json
{"operation": "fetch_issue", "issue_id": "abc123"}
```

**Response data:**

```json
{
  "id": "abc123",
  "identifier": "PROJ-42",
  "title": "Add retry logic to webhook handler",
  "description": "The webhook handler currently fails silently...",
  "state": "In Progress",
  "priority": 2,
  "priority_name": "High",
  "labels": ["backend", "reliability"],
  "assignee": "alice",
  "issue_type": "Bug",
  "url": "https://mytracker.example.com/browse/PROJ-42",
  "branch_name": "PROJ-42-retry-logic",
  "parent": {"id": "parent-1", "identifier": "PROJ-40"},
  "comments": [
    {
      "id": "c1",
      "author": "bob",
      "body": "Confirmed in prod.",
      "created_at": "2026-03-25T10:00:00Z"
    }
  ],
  "blocked_by": [],
  "created_at": "2026-03-20T09:00:00Z",
  "updated_at": "2026-03-25T14:30:00Z"
}
```

Fields that have no value in the tracker return `null` (for `priority`, `parent`, `comments`) or `""` (for string fields, `priority_name` included). The fields and their meaning are those of the [`.issue` template variable](/reference/workflow-config/#issue). `labels` and `blocked_by` return `[]` when empty.

---

#### `fetch_comments`

Retrieves comments for a specific issue.

**Request:**

```json
{"operation": "fetch_comments", "issue_id": "abc123"}
```

**Response data:**

```json
[
  {
    "id": "c1",
    "author": "alice",
    "body": "Looks good overall.",
    "created_at": "2026-03-25T10:00:00Z"
  },
  {
    "id": "c2",
    "author": "bob",
    "body": "Needs a test for the edge case.",
    "created_at": "2026-03-25T11:30:00Z"
  }
]
```

Each comment contains `id`, `author`, `body`, and `created_at` (ISO-8601 timestamp).

---

#### `search_issues`

Lists active-state issues in the configured project. No parameters beyond `operation`.

**Request:**

```json
{"operation": "search_issues"}
```

**Response data:**

```json
[
  {
    "id": "abc123",
    "identifier": "PROJ-42",
    "title": "Add retry logic",
    "state": "To Do",
    "...": "..."
  },
  {
    "id": "def456",
    "identifier": "PROJ-43",
    "title": "Fix flaky test",
    "state": "To Do",
    "...": "..."
  }
]
```

Each entry has the same shape as a `fetch_issue` response, with one exception: `blocked_by` can be `null` instead of `[]`.

This operation lists tracker candidates directly and does not run the per-issue blocker read the dispatch loop performs before starting a session, so on a tracker that cannot carry blockers with its candidate list, an issue whose dependencies have not been read yet reports `null` rather than an empty list. On Gitea, every `search_issues` entry reports `blocked_by: null`, because that read never happens on this path.

On GitHub, an entry reports `[]` when the tracker's own dependency count already proves the issue has no dependencies, and `null` otherwise. `fetch_issue` on the same issue always reads the dependencies route directly and returns `[]` or a populated array, never `null`.

Jira, Linear, and the file adapter are unaffected: their candidate lists already carry a resolved `blocked_by`. Only issues matching the configured `active_states` are returned: the candidates for dispatch, not every issue in the project.

---

#### `transition_issue`

Moves an issue to a new state.

**Request:**

```json
{
  "operation": "transition_issue",
  "issue_id": "abc123",
  "target_state": "In Review"
}
```

**Response data:**

```json
{"transitioned": true}
```

The `target_state` value must match a valid state name in the tracker. If the transition is not allowed by the tracker's workflow rules, the tool returns a `tracker_payload_error`.

---

### Response envelope

All `tracker_api` responses use a consistent JSON envelope. This is the same envelope every built-in tool returns; the per-tool sections below show each tool's `data` payload and its error kinds.

**Success:**

```json
{
  "success": true,
  "data": { "..." : "..." }
}
```

The `data` field contains the operation-specific payload shown in each operation section above.

**Failure:**

```json
{
  "success": false,
  "error": {
    "kind": "tracker_auth_error",
    "message": "authentication failed: invalid API key"
  }
}
```

The `kind` field is a machine-readable category. The `message` field is a human-readable description.

---

### Error kinds

| Kind | Meaning |
|---|---|
| `invalid_input` | Malformed request: missing required field, unknown field, or unparseable JSON. |
| `unsupported_operation` | The `operation` value is not one of the four recognized operations. |
| `project_scope_violation` | The requested issue belongs to a different project than the configured `tracker.project`. |
| `tracker_transport_error` | Network or connection failure reaching the tracker API. Also returned on request cancellation or deadline exceeded. |
| `tracker_auth_error` | Authentication failure (HTTP 401/403). The tracker API key is invalid or lacks permissions. |
| `tracker_api_error` | Tracker API error: rate limiting, 5xx server errors, or other non-200 responses. |
| `tracker_not_found` | The requested issue does not exist (HTTP 404). |
| `tracker_payload_error` | Malformed response from the tracker, or an invalid state transition. |
| `internal_error` | Unexpected internal failure. If you see this, [report a bug](https://github.com/sortie-ai/sortie/issues). |

For retry behavior and operator actions for each tracker error kind, see the [error reference](/reference/errors/).

---

### Project scoping

The tool enforces that all operations target issues within `tracker.project` from [WORKFLOW.md](/reference/workflow-config/). If the agent passes an issue ID that resolves to a different project, the tool returns a `project_scope_violation` error before performing any mutation.

This is a defense-in-depth measure. The primary access control is the tracker adapter's own API scoping: JQL project filter for Jira, repository scope for GitHub. The tool-level check catches edge cases where the API key happens to have cross-project access.

When `tracker.project` is empty (e.g., the file-based tracker), project scoping is disabled.

---

## `sortie_status`

Read-only session metadata. The agent calls this tool to check how many turns remain, how long the session has been running, and how many tokens have been consumed. It reads a local file only, with zero external calls.

`sortie_status` is a **Tier 1** tool: no external dependencies. Registered when `SORTIE_WORKSPACE` is set in the MCP server environment.

### Input schema

No parameters. The agent sends an empty JSON object:

```json
{}
```

### How it works

The tool reads `.sortie/state.json`, a file the worker writes at session start, at the start of each coding turn, and again whenever a measurement arrives: on a token usage event, on any event carrying a non-zero usage payload, or on a turn's result carrying a measurement. The tool validates the whole path before reading: the workspace directory, `.sortie/`, and the file itself must each be a real, unswapped entry of the expected type, and files larger than 4 KiB are refused.

Review and fix turns in the [self-review phase](/guides/configure-self-review/) write the file too, through that same measurement-arrival trigger, so `tokens` and `tokens_measured` can change after coding turns end. See the `turn_number` and `turns_remaining` rows for what self-review leaves unchanged.

### Response fields

The fields below are returned under `data` in the standard success envelope:

| Field | Type | Description |
|---|---|---|
| `turn_number` | integer | `0` before the first turn begins, then the coding turn currently in progress. Self-review's review and fix turns do not advance it: once that phase starts, the field holds the run's last coding turn. |
| `max_turns` | integer | Configured [`agent.max_turns`](/reference/workflow-config/). |
| `turns_remaining` | integer | `max_turns - turn_number`, clamped to `0`. Budgets only the coding turns: self-review's review and fix turns do not count against it and can still run after it reaches `0`. The [iteration limit](/guides/configure-self-review/#configure-iteration-limits) bounds those turns instead. |
| `attempt` | integer or null | Retry/continuation attempt number. `null` on first run. |
| `session_duration_seconds` | float | Wall-clock time since session started (millisecond precision). |
| `tokens` | object | Token usage counters for the current session. Its five members are integer or null, and they are null together exactly when `tokens_measured` is `false`. |
| `tokens_measured` | boolean | Whether the session's token figures are a measurement. `true` before the first turn begins and once a figure has reached the worker; `false` from the start of turn 1 until one does. Stays `false` for the life of a session whose agent kind reports no token usage, whatever its runtime sends. |

Token usage fields:

| Field | Type | Description |
|---|---|---|
| `input_tokens` | integer or null | Total input tokens consumed. |
| `output_tokens` | integer or null | Total output tokens generated. |
| `total_tokens` | integer or null | Sum of input and output tokens. |
| `cache_read_tokens` | integer or null | Tokens served from prompt cache. |
| `cache_write_tokens` | integer or null | Input tokens written to prompt cache. |

Zeros beside `tokens_measured: true` are themselves a measurement, and they arise two ways: a session that has not begun a turn, whose zeros are proven because nothing has run, and a runtime that measured the work and found it cost nothing. A state file that carries figures and no `tokens_measured` field reads as `tokens_measured: false`, and its figures are not reported.

### Example response

**Success:**

```json
{
  "success": true,
  "data": {
    "turn_number": 3,
    "max_turns": 20,
    "turns_remaining": 17,
    "attempt": null,
    "session_duration_seconds": 142.537,
    "tokens": {
      "input_tokens": 45000,
      "output_tokens": 12000,
      "total_tokens": 57000,
      "cache_read_tokens": 8000,
      "cache_write_tokens": 1200
    },
    "tokens_measured": true
  }
}
```

**Success, no measurement yet** (the `data` fields that differ):

```json
{
  "tokens": {
    "input_tokens": null,
    "output_tokens": null,
    "total_tokens": null,
    "cache_read_tokens": null,
    "cache_write_tokens": null
  },
  "tokens_measured": false
}
```

**Error** (state file not yet written):

```json
{
  "success": false,
  "error": {
    "kind": "state_unavailable",
    "message": "state file unavailable: open .sortie/state.json: no such file or directory"
  }
}
```

The failure shape is the same structured envelope every built-in tool uses.

### Error kinds

| Kind | Meaning |
|---|---|
| `state_unavailable` | The state file, its `.sortie/` directory, or the workspace directory is absent, a symbolic link or other unexpected entry type, oversized, or unreadable. |
| `state_malformed` | The state file is present but unparseable: malformed JSON or an invalid `started_at`. |

---

## `workspace_history`

Read-only access to prior run history for the current issue. The agent calls this tool to see what happened in previous attempts: whether they succeeded, failed, were cancelled, or failed CI. Useful for avoiding repeated mistakes on retry.

`workspace_history` is a **Tier 1** tool: queries the local SQLite database in read-only mode, no external calls. Registered when both `SORTIE_DB_PATH` and `SORTIE_ISSUE_ID` are set and the database can be opened in read-only mode. If the database open fails, the MCP server continues without this tool (non-fatal).

### Input schema

No parameters. The agent sends an empty JSON object:

```json
{}
```

### How it works

The tool opens the Sortie SQLite database (`SORTIE_DB_PATH`) with the `?mode=ro` URI parameter and queries the `run_history` table filtered by the current issue (`SORTIE_ISSUE_ID`). Returns up to 10 entries, newest first.

### Response fields

Returned under `data` in the standard success envelope:

| Field | Type | Description |
|---|---|---|
| `issue_id` | string | The issue ID this history belongs to. |
| `entries` | array | Up to 10 most recent completed run attempts, newest first. |

Per entry:

| Field | Type | Description |
|---|---|---|
| `attempt` | integer | Attempt number at time of run (1-based). |
| `agent_adapter` | string | Which agent adapter was used (e.g., `claude-code`). |
| `started_at` | string | ISO-8601 timestamp. |
| `completed_at` | string | ISO-8601 timestamp. |
| `status` | string | Terminal status: `succeeded`, `failed`, `cancelled`, `ci_failed`, `needs_person`, or `budget_stopped`. `needs_person` marks a run that stopped because the agent asked for a decision only a person could give; it is distinct from `failed` and takes no retry. `budget_stopped` marks a run the per-issue token or money ceiling stopped in flight; it is distinct from `cancelled`, which covers a stall, a terminal tracker state, and shutdown. |
| `error` | string or null | Error message if failed; `null` on success. |

### Example response

**Success with prior runs:**

```json
{
  "success": true,
  "data": {
    "issue_id": "42",
    "entries": [
      {
        "attempt": 2,
        "agent_adapter": "claude-code",
        "started_at": "2026-03-30T14:20:00Z",
        "completed_at": "2026-03-30T14:35:12Z",
        "status": "failed",
        "error": "agent turn 3: agent: turn_timeout: turn exceeded the configured 3600000 ms bound; the adapter's own report follows: context deadline exceeded"
      },
      {
        "attempt": 1,
        "agent_adapter": "claude-code",
        "started_at": "2026-03-30T13:00:00Z",
        "completed_at": "2026-03-30T13:45:30Z",
        "status": "succeeded",
        "error": null
      }
    ]
  }
}
```

**No prior runs:**

```json
{
  "success": true,
  "data": {
    "issue_id": "42",
    "entries": []
  }
}
```

**Error:**

```json
{
  "success": false,
  "error": {
    "kind": "query_failed",
    "message": "query failed: database is locked"
  }
}
```

The failure shape is the same structured envelope every built-in tool uses.

### Error kinds

| Kind | Meaning |
|---|---|
| `query_failed` | The history query failed. |

---

## `cost_budget`

Read-only token and cost accounting for the current issue. The agent calls this tool to check cumulative token spend across all of the issue's sessions and the remaining budget, then decide whether to skip an expensive step, return partial work, or hand off before the token ceiling or, when one is set, the money ceiling cancels the session it is running in or blocks the next one.

Where `sortie_status` reports token usage for the current session (read from `.sortie/state.json`), `cost_budget` reports cumulative spend across every session for the issue (read from SQLite) and compares it against the configured budget. When [`agent.token_warning_percent`](/reference/workflow-config/#agent) is set, the tool's own description also tells the agent to watch for `warning_reached` and wrap up before the ceiling stops the run.

`cost_budget` is a **Tier 1** tool: queries the local SQLite database in read-only mode, no external calls. Registered when both `SORTIE_DB_PATH` and `SORTIE_ISSUE_ID` are set and the database can be opened in read-only mode. That is the same condition as `workspace_history`, and the two share the same read-only connection. If the database open fails, the MCP server continues without both tools (non-fatal). When `SORTIE_DISPATCH_ID` is also set, the reading includes the running session's recorded spend; without it, only completed sessions count.

### Input schema

No parameters. The agent sends an empty JSON object:

```json
{}
```

### How it works

The tool counts tokens without prompt-cache reads, the count [`agent.max_tokens`](/reference/workflow-config/#agent) is compared with. For each of the issue's `run_history` rows (one per completed session) it takes `total_tokens` less `cache_read_tokens`, floored at zero, so cache writes still count. It sums those and adds the running session's recorded `total_tokens` less `cache_read_tokens` from `session_metadata`. The orchestrator updates `session_metadata` incrementally during the session, throttled to at most one write per issue every two seconds and driven by token usage events, so the running number stays current. That total is added only when the stored dispatch ID matches `SORTIE_DISPATCH_ID`, so a stale row from an earlier dispatch is never counted.

At session exit, Sortie clears the row's dispatch ID before recording the finished run in `run_history`, so a completed session's row is never mistaken for one still running.

While [`agent.max_cost_usd`](/reference/workflow-config/#agent) is above `0`, the tool also reports the issue's estimated cost in US dollars. It is the cost recorded with each of the issue's finished runs plus the running session's estimate from the same `session_metadata` row, folded by the rule the orchestrator enforces the money ceiling with. The running session's part counts only when the stored dispatch ID matches `SORTIE_DISPATCH_ID`. The tool reads the stored costs and never a rate. Cache reads are priced, so `used_usd` is not derived from `used_tokens`.

A session whose coding agent reported no token usage is recorded as unmeasured: its spend is unknown, not zero, so it adds nothing to `used_tokens` and `unmeasured_sessions` counts it.

A measured session can still leave spend out. When a turn reaches the model and the figure that arrives does not cover the whole of it, the difference reaches no counter: `used_tokens` omits it, and no response field counts it. `used_tokens_complete` is the only place it shows, which is why that field can read `false` while `unmeasured_sessions` is `0`. The flag is not permanent within a run: when a later turn of the same session reports the runtime's session total, that total takes in the turns before it that ended normally without a figure, and the field reads `true` again if nothing else is left out. Turns before one that was stopped or failed after producing output, or whose figure rests on an estimated starting point, stay unaccounted, and so do the turns of an earlier run.

Run-history rows written before the token columns existed (migration 011) read as zero, so spend recorded before the upgrade is invisible to the budget. Rows written before the measurement flag existed (migration 012) count as measured, because their provenance is not recoverable.

The row backing this reading updates on the throttle described above, except that two writes happen immediately, without waiting for the next throttled write: the write that carries the usage figure reaching the [`agent.token_warning_percent`](/reference/workflow-config/#agent) threshold, and the write that carries a newly reported unaccounted-turn count. A count reported before the row's first write waits for that write.

Because `warning_reached` is computed from this same response's own `used_tokens`, the two never disagree within one result: a reading taken before the threshold write lands still reports `used_tokens` below the threshold and `warning_reached: false`.

### Response fields

The fields below are returned under `data` in the standard success envelope:

| Field | Type | Description |
|---|---|---|
| `used_tokens` | integer | Cumulative tokens without cache reads across the issue's completed sessions, plus the running session's recorded spend counted the same way. It is lower than a token total your runtime reports, because cache reads are left out, so do not compare the two. |
| `budget_tokens` | integer | The configured [`agent.max_tokens`](/reference/workflow-config/#agent). `0` means unlimited. |
| `remaining_tokens` | integer or null | `budget_tokens - used_tokens`, floored at 0, so it is counted without cache reads too. `null` when the budget is unlimited, so the agent can tell "no limit" from "nothing left". |
| `used_sessions` | integer | Completed sessions for the issue that [`agent.max_sessions`](/reference/workflow-config/#agent) counts. The running session is not counted, and neither is a run recorded `usage_limited`. Unmeasured sessions still count, because the ceiling counts sessions rather than spend. |
| `budget_sessions` | integer | The configured [`agent.max_sessions`](/reference/workflow-config/#agent). `0` means unlimited. |
| `unmeasured_sessions` | integer | Completed runs whose coding agent reported no token usage, `usage_limited` runs included, so it can be greater than `used_sessions`. `used_tokens` excludes these runs rather than counting them as zero spend. |
| `used_tokens_complete` | boolean | `false` when `unmeasured_sessions` is above `0`, when a completed session or the running session left a turn's spend unaccounted for, when no dispatch ID was supplied, or when no session record matches the supplied dispatch ID. `true` otherwise. On `false`, treat `used_tokens` as a lower bound and `remaining_tokens` as an upper bound. |
| `warning_tokens` | integer | The configured [`agent.token_warning_percent`](/reference/workflow-config/#agent) threshold, in tokens. Present only while the tool server's own configuration sets that field above `0`; absent otherwise, together with `warning_reached`. |
| `warning_reached` | boolean | `true` once `used_tokens` has reached `warning_tokens`. Present under the same condition as `warning_tokens`. |
| `used_usd` | number | The issue's estimated cost in US dollars: the recorded cost of its completed sessions plus the running session's estimate. Present only while the tool server's own configuration sets [`agent.max_cost_usd`](/reference/workflow-config/#agent) above `0`; absent otherwise, together with the next three. It is Sortie's estimate from its price rates, not your provider's bill, and can differ from a cost your runtime reports, so do not compare the two. |
| `budget_usd` | number | The configured `agent.max_cost_usd`. |
| `remaining_usd` | number | `budget_usd - used_usd`, or `0` once `used_usd` reaches `budget_usd`. |
| `used_usd_complete` | boolean | `false` when part of the spend could not be priced or was not fully reported, because a run is recorded unpriced or partial, a session left a turn's spend unaccounted for, no dispatch ID was supplied, or no session record matches the supplied dispatch ID. On `false`, treat `used_usd` as a lower bound and `remaining_usd` as an upper bound. |

`used_tokens` includes the running session while `used_sessions` excludes it. The asymmetry is deliberate: a session is either finished or not, tokens accrue continuously, and a reading that ignored in-flight spend would be useless at exactly the moment the agent consults it.

`warning_tokens` and `warning_reached` appear together or not at all, so a deployment that never sets `agent.token_warning_percent` gets a result byte-identical to one from before the warning threshold existed. The four money fields follow the same rule for `agent.max_cost_usd`. `agent.token_warning_percent` applies to tokens only, so the tool serves no money warning.

The orchestrator enforces the same ceiling against a fresher figure than this one. `used_tokens` carries the running session's spend as last written to `session_metadata`, at most one write per issue every two seconds, while the check that stops a session in flight adds that session's live in-memory total instead. No timer starts a write: a usage figure that arrives within two seconds of the last write is normally stored with the next usage event. The reading an agent gets back can therefore trail the enforced figure until that event, which can take longer than the interval, and it does not lead it.

When the sum reaches a non-zero `budget_tokens`, or `used_usd` reaches `budget_usd`, the running session is cancelled and the next re-dispatch for the issue is blocked. See [how to control agent costs](/guides/control-costs/) for the enforcement behavior and budget strategy.

The [JSON API](/reference/http-api/#get-apiv1state-system-state) serves a running issue's spend under the same key names, taken from the orchestrator's live state rather than from the stored row. It differs from this tool: `budget_tokens` and `budget_sessions` are `null`, not `0`, when no limit is set, there is no `remaining_tokens`, and `budget_usd` is `null` when no money ceiling is set, where this tool omits the money fields.

### Example response

**Success with a configured budget:**

```json
{
  "success": true,
  "data": {
    "used_tokens": 384000,
    "budget_tokens": 1000000,
    "remaining_tokens": 616000,
    "used_sessions": 2,
    "budget_sessions": 5,
    "unmeasured_sessions": 0,
    "used_tokens_complete": true
  }
}
```

**Success with an unlimited budget:**

```json
{
  "success": true,
  "data": {
    "used_tokens": 384000,
    "budget_tokens": 0,
    "remaining_tokens": null,
    "used_sessions": 2,
    "budget_sessions": 5,
    "unmeasured_sessions": 0,
    "used_tokens_complete": true
  }
}
```

**Success with an incomplete reading:**

```json
{
  "success": true,
  "data": {
    "used_tokens": 384000,
    "budget_tokens": 1000000,
    "remaining_tokens": 616000,
    "used_sessions": 3,
    "budget_sessions": 5,
    "unmeasured_sessions": 1,
    "used_tokens_complete": false
  }
}
```

**Success with a money ceiling configured:**

```json
{
  "success": true,
  "data": {
    "used_tokens": 384000,
    "budget_tokens": 1000000,
    "remaining_tokens": 616000,
    "used_sessions": 2,
    "budget_sessions": 5,
    "unmeasured_sessions": 0,
    "used_tokens_complete": true,
    "used_usd": 8.42,
    "budget_usd": 25,
    "remaining_usd": 16.58,
    "used_usd_complete": true
  }
}
```

**Success with a warning threshold configured and reached:**

```json
{
  "success": true,
  "data": {
    "used_tokens": 812000,
    "budget_tokens": 1000000,
    "remaining_tokens": 188000,
    "used_sessions": 4,
    "budget_sessions": 5,
    "unmeasured_sessions": 0,
    "used_tokens_complete": true,
    "warning_tokens": 800000,
    "warning_reached": true
  }
}
```

**Error:**

```json
{
  "success": false,
  "error": {
    "kind": "query_failed",
    "message": "query failed: database is locked"
  }
}
```

The failure shape is the same structured envelope every built-in tool uses.

### Error kinds

| Kind | Meaning |
|---|---|
| `query_failed` | The budget query failed. |

---

## `notify_operator`

Real-time notification to the operator's configured channels, the entries in `notifications` that receive the `agent.message` event. The agent calls this tool to escalate a decision it should not make alone, report progress on a long task, or flag a blocker, without terminating the session. Sending a notification changes nothing in orchestration: no retry suppression, no tracker transition, no claim release. To tell the orchestrator to stop, the agent writes `.sortie/status`; see the [agent communication model](/concepts/agent-communication/) for how the two surfaces relate.

`notify_operator` is a **Tier 2** tool: it makes outbound HTTP POST calls to the destinations the operator configured. Sortie registers the tool only when at least one entry in the `notifications` list in [WORKFLOW.md](/reference/workflow-config/#notifications) receives `agent.message`.

A `webhook`, `slack`, `telegram`, or `discord` entry with no `events` key receives it by default, which is deprecated. A list that is empty, absent, or holds only entries for other events leaves the tool unregistered, so the agent is never offered a tool whose messages reach no destination.

An invalid entry among those that receive `agent.message` (an unknown kind, a missing required field such as the URL, bot token, or chat ID, or a secret that resolved to the empty string) is a fatal MCP server startup error, never a partial registration. A `tracker_comment` entry never receives `agent.message`: messages from the agent do not reach the issue.

### Input schema

The tool accepts a JSON object with these fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `severity` | string | Yes | One of: `info`, `warning`, `critical` |
| `title` | string | Yes | Non-empty short summary |
| `body` | string | Yes | Non-empty notification detail |
| `category` | string | No | One of: `decision_needed`, `progress`, `blocked`, `completed`, `other` |

No additional fields are accepted. Unknown fields, trailing content, out-of-enum values, and an empty `title` or `body` all produce an `invalid_input` error. The agent supplies only the message; every envelope field below is system-owned and absent from the schema.

### How it works

Each accepted call produces one notification with two layers. The agent supplies the message (`severity`, `title`, `body`, optional `category`). The tool fills the envelope from session context the agent cannot set or forge: a generated UUID `notification_id`, an RFC3339 UTC `timestamp`, a `source` identifying the Sortie instance (the hostname), the `issue_id` and `identifier`, a `dispatch_id`, a `session_id`, the `attempt` (`null` on the first run), and the dispatch-frozen `agent` kind from `SORTIE_SESSION_AGENT_KIND`.

`dispatch_id` and `session_id` come from different places and change on different schedules. `dispatch_id` arrives once, in the tool server's own environment (`SORTIE_DISPATCH_ID`), and stays fixed for every notification sent by that dispatch, including every retry and continuation of a resumed session.

`session_id` is not an environment variable: the worker writes the session id it has accepted from the agent runtime into a `.sortie/dispatch.json` record, and the tool re-reads that record on every call, accepting the value only when the record's `dispatch_id` matches its own.

Until the worker has accepted a session id, `session_id` is empty; an agent kind whose runtime never reports one leaves it empty for the whole dispatch. A record left behind by a different dispatch is rejected the same way a missing record is, so a tool server process that outlives its own dispatch never reports a session id that belongs to someone else.

Delivery goes to every entry that receives `agent.message`, in configuration order, and stops at the first one that fails, which yields a `send_failed` error. Partial delivery across backends is not reported in this version. Each backend call carries a 10-second timeout, so a slow endpoint cannot stall the turn indefinitely.

Calls are capped per agent run (dispatch), not per `sortie mcp-server` process. The effective cap is the highest non-zero `max_per_session` across the entries that receive `agent.message`, falling back to 20 when every one is `0` or unset; `0` selects the default, never unlimited.

Every turn and every tool server process the run spawns share one count, which Sortie keeps as files under the workspace's `.sortie/notification_slots/` directory rather than in a process's memory, so a runtime that starts a fresh tool server process for each turn still shares the run's count across every process it starts. A retry or a continuation of a resumed session mints a new dispatch ID, so it starts a new run and a new count; a `session_id` change on its own does not.

A call counts once at least one backend has accepted the notification. If the first configured backend fails, nothing was delivered and the call does not consume the cap; if a later backend then fails after an earlier one succeeded, the call still counts even though delivery was partial.

A call past the cap returns `rate_limited` and sends nothing. When the count cannot be established, the tool returns `state_unavailable` and sends nothing; see the error kinds table below for the exact conditions. This also covers a `sortie mcp-server` started by hand outside a dispatch: with no workspace path or dispatch ID in its environment, every `notify_operator` call it receives returns `state_unavailable`.

The backends never log or echo the endpoint URL, the request body, or the response body. Delivery failures surface as fixed categories (`timeout`, `connection failure`, `unauthorized (HTTP <code>)`, `rate limited (HTTP 429)`, `server error (HTTP <code>)`, `unexpected response (HTTP <code>)`) in the `send_failed` message, so a secret-bearing webhook URL never reaches a log or the agent.

### What each backend delivers

The `webhook` backend posts the notification as a single JSON object with generic field names. Any 2xx response counts as success:

```json
{
  "notification_id": "3f8a2c1d-9b4e-4f6a-8c2d-1e7b5a9d0c3f",
  "timestamp": "2026-06-11T14:03:05Z",
  "source": "build-host-01",
  "issue_id": "abc123",
  "identifier": "PROJ-42",
  "dispatch_id": "C5SHAUWY3XNYELVKFV46X6B2UP",
  "session_id": "session-abc-001",
  "attempt": 2,
  "agent": "claude-code",
  "severity": "critical",
  "title": "Decision needed: breaking schema change",
  "body": "Fixing this bug requires dropping a column other services may read. Need a human decision before proceeding.",
  "category": "decision_needed"
}
```

`attempt` is `null` on the first run and a number afterwards. `session_id` is `""` until the worker has accepted one from the agent runtime, and stays `""` for the whole dispatch when the agent kind never reports one. `category` is omitted when the agent did not set one. This outbound webhook backend is unrelated to tracker webhooks: Sortie has no inbound webhook receiver and discovers tracker state only by polling, so the word describes an outbound POST here and nothing else.

The `slack` backend posts a Slack incoming-webhook body whose `text` field renders the message with the severity uppercased:

```json
{"text": "[CRITICAL] Decision needed: breaking schema change\nFixing this bug requires dropping a column other services may read. Need a human decision before proceeding."}
```

The Slack rendering carries only the message. The envelope (issue key, dispatch ID, session ID) does not appear in the Slack text.

The `telegram` and `discord` backends post the same text as `slack`: the severity in uppercase and the title on one line, then the body, as plain text in a Telegram chat or a Discord channel. A message longer than the destination's limit is cut at the limit. See [what each destination receives](/reference/workflow-config/#what-each-destination-receives) for the bodies and [the notifications section](/reference/workflow-config/#notifications) for the limits.

An `agent.message` template on a `slack`, `telegram`, or `discord` entry replaces this text. The template can read the agent's `title`, `body`, and `category` plus the [values every event offers](/reference/notification-templates/#variables), and the agent still supplies its own values; the template changes the wording around them, not what the agent said. The `webhook` backend takes no template and keeps its JSON object. The tool server checks only the entry's `agent.message` template and `locale`. A template it rejects logs one warning, `notification template rejected`, naming the destination and the error, and that destination keeps the built-in text; the tool is still registered and the other entries are unaffected. A template that passes the check and then fails at send time, or renders to nothing but whitespace, sends the built-in text and logs `notification template fell back to built-in text` once per template. See [notification templates](/reference/notification-templates/).

An `agent.message` payload carries exactly the keys above. The same backends also receive events Sortie produces, which add `event_type` and `agent_text` to the webhook payload; see [what each destination receives](/reference/workflow-config/#what-each-destination-receives).

### Response envelope

**Success:**

```json
{
  "success": true,
  "data": {
    "delivered": 2,
    "notification_id": "3f8a2c1d-9b4e-4f6a-8c2d-1e7b5a9d0c3f"
  }
}
```

`data.delivered` is the number of backends that accepted the notification; on success it equals the number of entries that receive `agent.message`.

**Failure:**

```json
{
  "success": false,
  "error": {
    "kind": "send_failed",
    "message": "notification delivery failed: timeout"
  }
}
```

### Error kinds

| Kind | Meaning |
|---|---|
| `invalid_input` | Malformed request: unknown or trailing fields, an out-of-enum `severity` or `category`, or an empty `title` or `body`. |
| `rate_limited` | The dispatch's notification cap is reached. Nothing was sent. |
| `send_failed` | A backend returned a transport failure, a non-2xx response, or an unparseable response. The message is a redacted category and never echoes the URL, request body, or response body. |
| `backend_unavailable` | No backend could be resolved at execution time. Defensive: normal operation registers the tool only when a backend is configured. |
| `state_unavailable` | The notification count could not be established: the workspace path or the dispatch ID is missing, or the workspace directory, `.sortie`, or its `notification_slots` subdirectory is a symbolic link, not a directory, or was swapped while being opened. Nothing was sent. |

---

## Response format summary

Every tool uses the same response envelope; each tool's section above documents what goes in `data`. This table shows the shape at a glance:

| Tool | Success format | Error format |
|---|---|---|
| `tracker_api` | `{"success": true, "data": {...}}` | `{"success": false, "error": {"kind": "...", "message": "..."}}` |
| `sortie_status` | `{"success": true, "data": {...}}` | `{"success": false, "error": {"kind": "...", "message": "..."}}` |
| `workspace_history` | `{"success": true, "data": {...}}` | `{"success": false, "error": {"kind": "...", "message": "..."}}` |
| `cost_budget` | `{"success": true, "data": {...}}` | `{"success": false, "error": {"kind": "...", "message": "..."}}` |
| `notify_operator` | `{"success": true, "data": {...}}` | `{"success": false, "error": {"kind": "...", "message": "..."}}` |

All tools provide structured `error.kind` values for programmatic handling. The Tier 1 tools (`sortie_status`, `workspace_history`, `cost_budget`) share a small closed set (`state_unavailable`, `state_malformed`, `query_failed`) because their only failure mode is local state that is missing or unreadable. The Tier 2 tools (`tracker_api`, `notify_operator`) carry broader kind sets covering transport, auth, rate-limit, and input failures; `notify_operator` also returns `state_unavailable` when it cannot establish its own notification count, the same local-state failure mode the Tier 1 tools share.

---

## Using tools in prompt templates

Sortie appends tool documentation to the first-turn prompt automatically. You don't need to reproduce schemas or describe the tools' existence. Both the prompt text and MCP `tools/list` reach a session that has an execution channel, and neither reaches one that does not (see [delivery by agent kind](#delivery-by-agent-kind)). Task-specific guidance you write yourself is not gated that way: it renders into the prompt whatever kind the session runs, so phrase it conditionally if a workflow can dispatch to a kind with no channel.

You can add task-specific guidance about *when* to use tools in your prompt template. Write this in natural language:

```markdown
You have access to Sortie tools via MCP. Use them to:
- Check related issues with the tracker_api tool (search_issues operation)
- Check your remaining turns with the sortie_status tool
- Review prior run history with the workspace_history tool
- Check cumulative token spend and remaining budget with the cost_budget tool
- Escalate a decision to a human or report progress with the notify_operator tool (when a notifications entry receives agent.message)
- Transition the issue when done with the tracker_api tool (transition_issue operation)
```

Do not include JSON tool call syntax in prompt templates. An agent with an MCP client calls tools through it, not by writing JSON into the prompt. Natural language instructions are sufficient: the schemas travel with the advertisement.

For detailed patterns and worked examples, see [how to use agent tools in prompts](/guides/use-agent-tools-in-prompts/).

---

## See also

- [Agent communication model](/concepts/agent-communication/): why two channels (file protocol + MCP tools) exist
- [Agent tools concept](/concepts/agent-tools/): the tier model: what each tier guarantees and when each tool registers
- [Security model](/concepts/security/): trust boundaries for outbound notifications and agent-generated content
- [How to use agent tools in prompts](/guides/use-agent-tools-in-prompts/): task-specific tool guidance for workflow authors
- [How to write a custom agent tool](/guides/write-custom-agent-tool/): implementing a custom tool
- [Environment variables reference](/reference/environment/#mcp-server-environment): MCP server env vars
- [WORKFLOW.md configuration reference](/reference/workflow-config/): `agent` section, `agent.max_turns`
- [Error reference](/reference/errors/): tracker error kinds with retry behavior
- [State machine reference](/reference/state-machine/): orchestration states, retry suppression
- [Prometheus metrics reference](/reference/prometheus-metrics/): `sortie_tool_calls_total` counter
- [A2O protocol specification](https://github.com/sortie-ai/sortie/blob/main/docs/agent-to-orchestrator-protocol.md): full normative spec
