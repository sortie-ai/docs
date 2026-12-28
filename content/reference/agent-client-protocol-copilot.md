---
title: "Copilot CLI on the Agent Client Protocol"
linkTitle: "Copilot CLI on ACP"
description: "Reference for running GitHub Copilot CLI under Sortie in ACP mode: the launch command, the switches that set the model and the permission posture, naming an agent profile, the GitHub token it reads locally and over SSH, premium requests and usage limits, tool servers and skill calls, and session behavior."
author: Sortie AI
date: 2026-11-04
weight: 148
url: /reference/agent-client-protocol-copilot/
---
[GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli) runs under Sortie in ACP mode: the generic [`agent-client-protocol`](/reference/adapter-agent-client-protocol/) kind, where `agent.command` names the `copilot` binary together with `--acp`, the flag that puts it into protocol mode. The runtime stays running for the whole session, and Sortie talks to it over the protocol. A workflow that names `copilot-cli` as its agent kind loads [converted onto this kind](/reference/workflow-config/#converted-agent-kinds), and [how to run Copilot CLI in ACP mode](/guides/run-copilot-cli-in-acp-mode/) shows what to write instead.

Sample workflow: [`examples/WORKFLOW.agent-client-protocol.copilot.md`](https://github.com/sortie-ai/sortie/blob/main/examples/WORKFLOW.agent-client-protocol.copilot.md).

See also: [Agent Client Protocol adapter reference](/reference/adapter-agent-client-protocol/) for the transport-level mechanism this page assumes, [environment variables](/reference/environment/#agent-runtime-variables) for how a runtime's credential reaches its subprocess, [error reference](/reference/errors/#agent-errors) for all agent error kinds.

---

## Installation and configuration

```yaml
agent:
  kind: agent-client-protocol
  command: copilot --acp --allow-all-tools --model <model id>
```

Install the CLI with `npm install -g @github/copilot` and confirm `copilot` is on the `PATH` of the machine that runs it. `--acp` is the only protocol entry point.

| Switch | Effect on this route |
|---|---|
| `--acp` | Puts the CLI into protocol mode. Required. |
| `--allow-all-tools` | Approves every tool permission request, Sortie's own tools included. The sample workflow uses it. An unattended run needs this switch or `--allow-all`, which approves the same requests and also grants path verification and URL access; see [the permission posture](#the-permission-posture). |
| `--model <id>` | Selects the model for the session. Without it the account default applies. |

The sample leaves `--model` out. Pass it as shown to pin a model, in `agent.command` or in `agent-client-protocol.args`, and set `agent-client-protocol.model` to the same id. Where the session lists a select option under the protocol's `model` category, Sortie sets that option to the id each time a session opens, and an id the option does not offer fails the session start. Where the session lists none, Sortie logs one warning, `model not applied by the agent`, and the run uses the `--model` id. An id the account does not offer fails the session start, with a message such as `Model "no-such-model-xyz" is not available`. An earlier Copilot CLI release ran the account default instead and reported nothing, so on an older installation confirm the id against what the account offers. The key also scopes a [usage-limit hold](#usage-limit-refusals).

A switch the runtime rejects, or a combination it cannot start, fails the run before its first turn with the runtime's exit status and error text. Two cases were measured: an unknown `--reasoning-effort` level exits before the handshake, and a model that has no reasoning configuration fails session creation when a level is set.

`COPILOT_HOME` is optional. Unset, the runtime keeps its configuration and session state under `~/.copilot`. Sortie reads the session-state journal to measure spend, and resolves its location from `COPILOT_HOME` as well; see [environment variables](/reference/environment/#agent-runtime-variables).

---

## The permission posture

Without `--allow-all-tools`, a tool call raises a permission request. Sortie answers it with a refusal, because an unattended run has nobody to approve. Copilot CLI then fails the call with "The user rejected this tool call.", prints "Info: Operation cancelled by user", and ends the turn with a normal stop reason, without sending the model a follow-up request. Sortie records a completed turn. While the issue stays in an active state, the next turn continues the same session with the refused call in the model's history, up to `agent.max_turns` turns. A tool server that Sortie declared is delivered in that posture and is never called.

| Posture | Launch | Behavior |
|---|---|---|
| Approve every tool request | `--allow-all-tools` | The runtime asks for nothing. Its `allow_all` option stays off. |
| Approve tools, paths and URLs | `--allow-all` | Grants tool approval, path verification and URL access, and turns the runtime's `allow_all` option on. |
| Approve the calls a rule names | `--allow-tool <rule>`, without `--allow-all` or `--allow-all-tools` | A call the rule matches runs with no request. A call it does not match asks, Sortie refuses, and the turn ends with no follow-up request; the next turn continues the session. |
| Deny a tool | `--deny-tool <rule>`, beside either approval switch | The call fails with the error code `denied`, no request is raised, and the turn goes on. |

With either approval switch the agent runs shell commands and writes files unprompted, so run this agent inside a hardened sandbox.

`--trust-folder` is not a route switch: the CLI refuses it beside `--acp`, and a tool server declared over the protocol loads in an untrusted workspace without it.

The `agent-client-protocol.permissions` setting, described in the [configuration reference](/reference/workflow-config/#agent-client-protocol), was not exercised against Copilot CLI in the qualification. The measured posture is the launch switch. How Sortie answers a request that reaches it is on the [kind page](/reference/adapter-agent-client-protocol/#permission-handling).

---

## Switches and settings

Copilot CLI has no settings block of its own in `WORKFLOW.md`. Its settings live in the places below. A switch a dispatch rule changes goes in `agent-client-protocol.args`, which a rule's block replaces whole, and a switch every rule shares can stay in `agent.command`.

**Switches in `agent-client-protocol.args` or `agent.command`.** Each of these was measured to take effect when passed to `copilot --acp`:

| Switch | Effect |
|---|---|
| `--model <id>` | Selects the model. Pair it with `agent-client-protocol.model` set to the same id. |
| `--reasoning-effort <level>` | Sets the reasoning level. `low`, `medium`, `high`, `xhigh` and `max` are the values the runtime lists. |
| `--allow-tool <rule>`, `--deny-tool <rule>` | Approve or deny the calls a rule names; see [the permission posture](#the-permission-posture). |
| `--available-tools <list>`, `--excluded-tools <list>` | Scope the tools the model sees. |
| `--disable-builtin-mcps` | Turns off the runtime's built-in tool servers. |
| `--additional-mcp-config @<file>` | Carries stdio tool servers; see [tool servers](#tool-servers). |

A value that holds a space needs the list form of [`agent.command`](/reference/workflow-config/#agent). `--experimental` is accepted, and so is `experimental` in the runtime's own `settings.json`; the effect of the switch itself was not observed.

A switch in `args` or `agent.command` rides every launch of a session, the [credential-verification](/reference/workflow-config/#credential-verification) request included. An `args` element holds a value with a space as written. When the command names Copilot CLI, the verification request adds `--available-tools view` and `--no-custom-instructions`, so it runs with the `view` tool alone. With either switch already in the command or in `args`, it adds neither and runs with the tools the launch configures.

**Keys of the `agent-client-protocol` block.** `mcp_config` carries HTTP and SSE tool servers. `config_options` carries `agent: <name>`; see [naming an agent](#naming-an-agent). `effort` sets the reasoning level, and its measured counterpart here is the switch above. Copilot CLI lists its `reasoning_effort` option under the protocol's reasoning-level category, so the key reaches it, and a name the option does not offer draws a warning in Sortie's log and leaves the level as it was. Setting the level through the key was not observed against Copilot CLI; the switch was.

**The runtime's own configuration.** Anything Copilot CLI reads from `COPILOT_HOME`, such as `settings.json`.

### Behaviors with no setting

| Behavior | What happens on this route |
|---|---|
| A ceiling on autopilot continuations within a turn | None. A turn ends on the stop reason the runtime reports. `agent.max_turns` bounds the turns of a session, and an issue still in an active state after a completed turn gets another turn in the same session. |
| Withholding instruction files | `--no-custom-instructions` is accepted and withholds nothing. The repository's instruction files (`AGENTS.md`, `.github/copilot-instructions.md`), the personal instruction files in the Copilot home, and the directories in `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` keep loading, the credential-verification request included. |
| Autopilot (`--autopilot`) | Nothing carries it. A `config_options` entry can set the runtime's `mode` option, whose values include autopilot; whether that value delivers autopilot was not observed. |
| Asking the user | Nothing is needed: a prompt that asked for the user's input drew no input request, with or without `--no-ask-user`. |

---

## Naming an agent

`--agent <name>` in `agent.command` is accepted under `--acp` and selects no agent. A named agent goes in `agent-client-protocol.config_options`, as the value of the runtime's `agent` option:

```yaml
agent-client-protocol:
  config_options:
    agent: reviewer
```

Copilot CLI lists the `agent` option only when at least one agent profile exists. A workspace defines a profile in `.github/agents/<name>.agent.md`; the user's own profiles are listed beside the workspace's. The option's values are the profile names plus the empty string, which is the default Copilot agent and the value a new session holds. Sortie sets the value when each session opens, before the first turn. The profile's instructions then apply to the turn, which the qualification observed with a workspace profile that ends every reply with a marker word. Its tools and its model were measured on neither route.

| What the session offers | What happens |
|---|---|
| The name is a listed profile | The agent applies. |
| The name is not a listed profile | The session runs with the agent it holds, and Sortie's log carries the warning `session option not applied by the agent` with `option` set to `agent`, `reason` set to `not_offered` and the offered names under `offered`. |
| No profile exists at all | The runtime lists no `agent` option. The same warning carries `reason` set to `no_option`. |

In the last two cases the run goes on, and the log warning is the only mark of a misspelled or missing profile.

A continued session keeps the agent that an earlier session set. Removing the entry does not reset it. To return to the default agent, set `agent: ""`. When a continued session holds a non-default agent that no entry names, Sortie's log records it at the Info level. The semantics of the key for every runtime are in the [configuration reference](/reference/workflow-config/#agent-client-protocol).

---

## Authentication

| Variable | Required | Description |
|---|---|---|
| `COPILOT_GITHUB_TOKEN` | Only when no login is stored | GitHub token for Copilot CLI. Highest priority. |
| `GH_TOKEN` | Only when no login is stored | GitHub token. |
| `GITHUB_TOKEN` | Only when no login is stored | GitHub token. |

Sortie manages no credential for this kind. The runtime inherits the parent process environment and reads its own token from it, or uses the login it stored on the machine. Every measurement behind this page ran under a stored login with no token variable set. An invalid `GITHUB_TOKEN` beside a stored login did not stop a run: the stored login authenticated it.

Sortie reads the first of these variables that is set in the runtime's environment to request the account's [usage limits](#usage-limits), so a token variable matters even when a stored login authenticates the run.

A refused, malformed or absent credential fails session creation with the error `-32000 "Authentication required"` before any prompt, and the [credential-verification step](/reference/workflow-config/#credential-verification) ends the run with `credential_unverified`, which retries on the exponential backoff. Whether a token variable alone, with no stored login, passes the step was not observed.

### Over SSH

An SSH launch of `copilot --acp` carries none of these variables on its own account. To send a token to a worker host, name the variable under [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent):

```yaml
worker:
  ssh_hosts:
    - build-01.example.com
  ssh_pass_env:
    - COPILOT_GITHUB_TOKEN
```

A name left out does not travel, and the host's own login or environment applies. This part follows from Sortie's code; no runtime launch over SSH exercised it. `agent.command` reaches the remote shell unsplit.

---

## Tool servers

| Server | Declared over the protocol | Result |
|---|---|---|
| Sortie's own tools | HTTP, on a local launch and through a reverse forward over SSH | Delivered and callable. |
| An HTTP or SSE server in `agent-client-protocol.mcp_config` | HTTP or SSE | Delivered. |
| A stdio server in `agent-client-protocol.mcp_config` | stdio | Ignored. The model is not offered the tool, the turn completes, and nothing marks the gap. |
| A stdio server passed as `--additional-mcp-config @<file>` in `agent.command` | Through the runtime's own switch | The call ran in a local launch. The file uses the `{"mcpServers": ...}` form. |

Sortie's tools need no stdio server, so only an operator's stdio server is affected. A server entry that carries a member the generic kind does not read, such as `timeout`, fails the session start from `mcp_config`. In a file passed with `--additional-mcp-config @<file>`, the same `timeout` member reaches the runtime and bounds its tool discovery.

Copilot CLI names a tool call `<server>-<tool>`. The tool-call detail is on the [kind page](/reference/adapter-agent-client-protocol/#mcp).

### Skill calls

Copilot CLI reports loading a skill as a tool call of kind `other`, titled `Using skill: <name>`, whose raw input holds the name in its `skill` member. Sortie records that call as a skill call under the name from `skill`. It appears in the Skills panel of the [session view](/reference/dashboard/#session-view) and in the [skill calls](/reference/cli/#skill-calls) of `sortie stats`. A call of kind `other` with any other title reports no name, as on every runtime of the kind; see [tool call tracking](/reference/adapter-agent-client-protocol/#tool-call-tracking).

---

## Spend

Sortie measures a run's tokens from the runtime's session-state journal, which holds one record per model request with the model that served it, and from the usage the runtime reports at the end of each prompt. The prompt result alone carried no token figure in the qualification capture. A live run through the orchestrator stopped at `agent.max_tokens` from the journal's figure. On a launch over SSH the journal is read on the worker host, and the scripted runs reported the figures that local runs did.

Each run also records two amounts in the runtime's own units:

| Unit | Source |
|---|---|
| `premium requests` | The record's multiplier, counted for a request the user initiated. A request an agent or subagent initiated counts as zero. A record with another initiator, or none, leaves the amount a lower bound. |
| `AI credits` | The record's `totalNanoAiu` divided by 10^9, whatever initiated the request. |

Neither amount converts to tokens or to dollars, and no token or dollar ceiling counts them. A cancelled turn is measured, because the route cancels in the protocol and keeps the process alive. A turn the runtime kills can end with no figure: its amount is unknown, not zero, because the runtime writes its journal late. A read of the journal that fails leaves a settled turn without its split by serving model, so that share is unpriced. [How Sortie measures spend](/concepts/spend-measurement/) explains provenance and lower bounds, and [how to control costs](/guides/control-costs/) covers the ceilings.

Run history and `sortie stats` group these runs under `agent-client-protocol`, together with every other runtime on that kind. The by-model table names the model from the journal record that served each request.

---

## Usage limits

When a turn that reached the runtime ends, Sortie pulls the monthly quotas of the signed-in GitHub account and reports them to the dashboard and to `rate_limits` in [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state). A cancelled turn pulls nothing, and neither does the credential-verification session. The mechanism shared with other runtimes is under [usage limits](/reference/adapter-agent-client-protocol/#usage-limits) on the kind's page.

The pull reads the first of the [token variables](#authentication) set in the runtime's launch environment and asks GitHub. Without a token, or when GitHub answers `401`, `403` or `404`, Sortie starts a one-shot headless server of the CLI and asks it. That command is `agent.command` cut after the `copilot` word: `--acp` and every word after it are dropped, and a launcher, `env` assignments or a path before the word stay. GitHub's request leaves Sortie's host, also for an SSH session; the headless server runs on the worker host. The protocol's own channel carries no quota, so this pull is the only window source.

| Quota | Label |
|---|---|
| Premium requests | `Monthly premium request limit` |
| Chat | `Monthly chat limit` |
| Completions | `Monthly completion limit` |

A quota with no limit is not reported, and the quotas carry no status. A session with `COPILOT_PROVIDER_BASE_URL` set pulls nothing, because a custom provider spends no Copilot quota. An answer such as `Not authenticated` means the runtime holds no GitHub sign-in of its own and ends the session's pulls.

### Usage-limit refusals

A provider refusal arrives as a `session.error` event whose type is `quota` or `rate_limit`. The runtime sends the event only to a client that subscribed to it in `initialize`, and then ends the turn with a normal stop reason, which would read as success. Sortie subscribes only when `agent.command` names the `copilot` executable or the `@github/copilot` package. Behind a wrapper script that names neither, a refused turn reads as a successful one.

With the subscription in place, the turn ends as a usage-limit refusal, and the hold covers the model named by `agent-client-protocol.model` when that is set. A dispatch rule that writes its own `model` holds its own model. A `quota` refusal waits for the latest reset among the exhausted windows of the pull that follows the turn; a window with no future reset leaves the refusal with no reset time, retried on the exponential backoff. A `rate_limit` refusal has no window and retries on the same backoff. Any other error type leaves the turn's outcome as it was. A refusal that the runtime follows with an automatic switch to another model was not observed, and a turn that switches and finishes would read as refused.

---

## Token limits

Copilot CLI ends a turn that hit a token limit with a normal stop reason. Sortie reads the runtime's session events instead, through the subscription described under [usage-limit refusals](#usage-limit-refusals), and ends the turn `turn_token_limit` in these cases:

| Ending | Recognized when |
|---|---|
| The runtime rejects the prompt before sending it | A `session.error` of type `query` carries no `statusCode`, the latest `usage_update` reports `used` above `size`, and the turn's newest compaction did not fail for a cause other than `context_limit` |
| The provider rejects the prompt after history was dropped | A `session.error` of type `context_limit` |
| An answer stays cut at a length limit, such as a full window | An `assistant.usage` event carries `finishReason` `length`, from an initiator other than `sub-agent`, and no model request follows |

These endings are not recognized, and the turn is recorded completed:

- A provider rejects the prompt with no history to drop, or with a text the runtime does not classify.
- A prompt is over the window while compaction fails in a provider outage. A healthy session ends the same way and completes once the provider is back.

A launch without the subscription recognizes none of the three cases.

---

## Session behavior

A continued session loads the earlier session by its identifier in a fresh process, and the recall turn returns what the seed turn asked it to remember. The runtime's handshake advertises `close` and `list` in its session capabilities, and no `resume`. A load within the UTC minute in which the runtime created the session waits up to a minute. The runtime offers no way to delete a session, so the conversation of each credential-verification request stays in its store.

| Case | What Sortie sees |
|---|---|
| A model endpoint fails, or the prompt exceeds the model's budget | The runtime renders the error as agent text beginning `Error:` and ends the turn with a normal stop reason. Sortie tells a [usage-limit refusal](#usage-limit-refusals) or a [token limit](#token-limits) from the runtime's session events. Any other such failure is recorded as a completed turn. |
| The model declines a request | The turn ends normally and the refusal is the model's own prose. No `turn_refused` outcome was produced. |
| A model id the runtime's multiplier table does not know | The runtime prints a notice, "Warning: No token count multiplier is known", as agent text before the first usage report. |
| A tool call asks for permission | Sortie refuses, the turn ends as completed, and the next turn continues the session; see [the permission posture](#the-permission-posture). |
| The runtime process dies | The attempt fails as a transport loss and is retried. |

Cancellation passes on this route: the turn ends as cancelled after Sortie cancels it in the protocol. Live qualification on Windows was not observed.

---

## Related pages

- [Agent Client Protocol adapter reference](/reference/adapter-agent-client-protocol/): the runtime-neutral transport this page assumes
- [How to run Copilot CLI in ACP mode](/guides/run-copilot-cli-in-acp-mode/): what to write in a workflow that names `copilot-cli` as its agent kind
- [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/), [Gemini CLI on the Agent Client Protocol](/reference/agent-client-protocol-gemini/) and [Kiro CLI on the Agent Client Protocol](/reference/agent-client-protocol-kiro/): the other runtimes on the same route
- [WORKFLOW.md configuration reference](/reference/workflow-config/#agent-client-protocol): the `agent-client-protocol` block
- [How Sortie measures spend](/concepts/spend-measurement/) and [how to control costs](/guides/control-costs/)
- [Error reference](/reference/errors/#agent-errors): all agent error kinds with retry behavior
