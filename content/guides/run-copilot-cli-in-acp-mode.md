---
title: "How to Run Copilot CLI in ACP Mode"
linkTitle: "Run Copilot CLI in ACP Mode"
description: "Run GitHub Copilot CLI under Sortie over the Agent Client Protocol: the launch command, model and tool permission settings, the GitHub token on remote workers, a check of the first run, and the fix for a workflow whose agent kind Sortie does not recognize."
author: Sortie AI
date: 2026-11-04
weight: 157
url: /guides/run-copilot-cli-in-acp-mode/
---
ACP mode is GitHub Copilot CLI's own protocol interface. Sortie drives it as the generic `agent-client-protocol` kind, launching `copilot --acp` once per session and keeping that process open across turns.

This guide gives you a `WORKFLOW.md` that runs Copilot CLI. If you are setting it up for the first time, start from the sample workflow [`examples/WORKFLOW.agent-client-protocol.copilot.md`](https://github.com/sortie-ai/sortie/blob/main/examples/WORKFLOW.agent-client-protocol.copilot.md) and skip the next section. How Copilot CLI behaves under Sortie is described in [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/).

Prerequisites: Copilot CLI installed and on `PATH` (`npm install -g @github/copilot`), and a working `WORKFLOW.md`.

## When `copilot-cli` is an unknown agent kind

Sortie has no `copilot-cli` agent kind. A workflow that names it does not load: Sortie does not start, and `sortie validate` exits with status 1. The error depends on where the name, or its settings block, is:

```
# agent.kind, or the SORTIE_AGENT_KIND variable
error: agent_adapter: unknown agent adapter kind "copilot-cli"; registered: [agent-client-protocol, claude-code, codex, mock]

# dispatch.default.agent
error: config.dispatch.default.agent: unknown agent kind "copilot-cli"

# the agent of a dispatch rule
error: config.dispatch.rules[0].agent: unknown agent kind "copilot-cli"

# a copilot-cli block inside a dispatch rule
error: config.dispatch.rules[0].copilot-cli: unknown key
```

To fix it, [change the kind and the command](#change-the-kind-and-the-command), then [write each setting](#write-the-settings) of your `copilot-cli` block in its new place.

> [!WARNING]
> Changing the kind is not enough. A top-level `copilot-cli:` block that stays in the file is ignored, so its `denied_tools`, `available_tools`, and `excluded_tools` no longer restrict anything. An `allowed_tools` list narrows nothing either if the command carries `--allow-all-tools`, as the sample workflow's does. Sortie starts on such a file. Only `sortie validate` points at the block, with a warning that leaves the exit status at 0:
>
> ```
> warning: unknown_key: copilot-cli: unknown top-level key "copilot-cli"
> ```

## Check the credential

Copilot CLI authenticates with the login it stored on the host, or with a token in `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN`. The runtime reads that credential itself, so there is nothing to put in the workflow file for a local run. A token variable has to be in the environment of the Sortie process.

Sortie's qualification of this route ran under a stored login. If your host authenticates with a token alone, run the first dispatch and read the result before relying on it. [Authentication](/reference/agent-client-protocol-copilot/#authentication) on the route reference lists what each variable does.

## Change the kind and the command

`agent-client-protocol` has no default command, so `agent.command` is required:

```yaml
agent:
  kind: agent-client-protocol
  command: copilot --acp
```

`--acp` puts Copilot CLI on the protocol. If you launch `copilot` through a wrapper or by full path, keep that and put `--acp` after it. The switches that set the model and the tool policy go in `agent-client-protocol.args`, which the next section fills in.

The generic kind reads `agent.command` only when it is the default kind, so a [dispatch rule](/reference/workflow-config/#dispatch) cannot route to it beside a different default kind. Make it the default through `agent.kind` or `dispatch.default.agent`. Reaching it through `dispatch.default.agent` also needs a top-level `agent-client-protocol:` block, written as `agent-client-protocol: {}` when it has nothing to configure.

## Write the settings

Copilot CLI takes its model and tool policy as command-line switches. Put them in `agent-client-protocol.args`, each switch and each value as its own element, a value with a space included:

```yaml
agent:
  kind: agent-client-protocol
  command: copilot --acp
  max_turns: 15

agent-client-protocol:
  model: claude-haiku-4.5
  args: [--model, claude-haiku-4.5, --allow-all, --deny-tool, "shell(git push)"]
```

This is the by-hand form of the following `copilot-cli` configuration:

```yaml
agent:
  kind: copilot-cli
  command: copilot
  max_turns: 15

copilot-cli:
  model: claude-haiku-4.5
  denied_tools: shell(git push)
  max_autopilot_continues: 50
  no_custom_instructions: true
```

### Set the tool permissions

Decide this first. With no approval switch, Copilot CLI asks before a tool call that needs approval, Sortie refuses because nobody is there to approve, the turn still ends as completed, and the next turn continues the session.

To approve every tool, as a `copilot-cli` block without `allowed_tools` did, add `--allow-all` to `args`. To approve only some calls, name them with `--allow-tool` and leave out both `--allow-all` and `--allow-all-tools`, in `agent.command` as well as in `args`. The sample workflow carries `--allow-all-tools` in its command, so remove it there.

| `copilot-cli` setting | Where to write it in `agent-client-protocol.args` |
|---|---|
| `allowed_tools` absent or blank | `--allow-all`. |
| `allowed_tools` | `--allow-tool`, then the value, with no `--allow-all`. |
| `denied_tools` | `--deny-tool`, then the value. |
| `available_tools` | `--available-tools`, then the value. |
| `excluded_tools` | `--excluded-tools`, then the value. |
| `disable_builtin_mcps: true` | `--disable-builtin-mcps`. |

A configuration that allowed two kinds of calls and nothing else looks like this:

```yaml
agent-client-protocol:
  args: [--allow-tool, "shell(git status)", --allow-tool, write]
```

A call that no `--allow-tool` rule matches is refused and ends the turn. [The permission posture](/reference/agent-client-protocol-copilot/#the-permission-posture) compares the switches and records what Sortie's qualification observed for each.

### Set everything else

| `copilot-cli` setting | Where to write it |
|---|---|
| `model` | `--model <id>` in `agent-client-protocol.args`, and the same id in `agent-client-protocol.model`. |
| `effort` | `--reasoning-effort <level>` in `agent-client-protocol.args`, and the same level in `agent-client-protocol.effort`. |
| `agent` | `agent-client-protocol.config_options` with `agent: <name>`. Copilot CLI ignores `--agent` in ACP mode. See [naming an agent](/reference/agent-client-protocol-copilot/#naming-an-agent). |
| `experimental: true` | `--experimental` in `agent-client-protocol.args`. |
| `mcp_config` | Move the HTTP and SSE servers of that file to `agent-client-protocol.mcp_config`. Stdio servers need a different route, described under [tool servers](/reference/agent-client-protocol-copilot/#tool-servers). |
| `max_autopilot_continues` | Nowhere. No setting or switch caps autopilot steps within a turn. `agent.max_turns` limits the turns of a session. |
| `no_custom_instructions: true` | Nowhere. Copilot CLI loads the repository's instruction files in ACP mode, and `--no-custom-instructions` does not stop it. |
| `disable_builtin_mcps: false`, `experimental: false`, `no_custom_instructions: false` | Nothing to write. |

A switch in `args` or in `agent.command` rides every launch of a session, the [credential-verification](/reference/workflow-config/#credential-verification) request included. [The generic kind's settings](/reference/adapter-agent-client-protocol/) describes each `agent-client-protocol` key.

When the file is ready, delete the `copilot-cli` block and validate. A clean file prints nothing:

```bash
$ sortie validate ./WORKFLOW.md
$ echo $?
0
```

### Dispatch rules

In each [dispatch rule](/reference/workflow-config/#dispatch), replace `agent: copilot-cli` with `agent: agent-client-protocol`, and rename a `copilot-cli:` block to `agent-client-protocol:` with its settings written as above. A rule's block replaces a top-level key whole, so a rule that sets `args` lists every switch it needs, the approval and deny switches included.

A rule cannot route to `agent-client-protocol` beside a different default kind. If your default is another kind, make `agent-client-protocol` the default, as [described above](#change-the-kind-and-the-command), and route the other kind through a rule.

## Reach remote workers over SSH

Skip this if every worker runs locally.

The generic kind carries no credential variable to a remote host by itself, so name the ones you use. A `copilot-cli` workflow got `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, and `GITHUB_TOKEN` there without listing them.

```yaml
worker:
  ssh_hosts:
    - build01.internal
  ssh_pass_env:
    - GITHUB_TOKEN
```

A variable you list overrides the login the worker host holds, so leave out a `GITHUB_TOKEN` that Sortie holds only for the tracker. A stored login cannot travel this way, because only variable names do. It has to exist on the worker host. See [environment variables carried to a remote agent](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) for the mechanism, and [let remote agents use Sortie's tools](/guides/scale-agents-with-ssh/#let-remote-agents-use-sorties-tools) for the host-side requirement of Sortie's tool delivery.

## Verify the first run

Start Sortie and watch the first dispatch. The first turn of the first session logs:

```
level=INFO msg="agent credential verified" issue_identifier=PROJ-42 duration_ms=1204
level=INFO msg="agent session started" issue_identifier=PROJ-42
level=INFO msg="turn started" issue_identifier=PROJ-42 turn_number=1 max_turns=15
```

Then check these:

- **The model.** Compare the model the run reports, on the dashboard or in the log, with the one you set. Current releases fail the session start on an id the account does not offer, but an earlier release ran the account default without an error.
- **Warnings from the session.** A `config_options` entry, an `effort`, or a `model` the session does not apply draws a warning, and the run goes on with the current value.
- **Your tool policy.** A tool you denied does not run. A tool your switches approve does.
- **Sortie's tools.** Ask a first issue to call one of them, and confirm the call appears in the turn.
- **History.** Runs are recorded under `agent-client-protocol`, beside every other runtime that kind drives. Runs already recorded under `copilot-cli` keep that name in run history and `sortie stats`, as a group of their own.

For how spend, its provenance and its lower bounds are measured, see [spend measurement](/concepts/spend-measurement/).

## Related pages

- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/): launch switches, permission posture, credentials, tool servers, spend, and limits
- [Agent Client Protocol adapter](/reference/adapter-agent-client-protocol/): the generic kind's settings
- [How to scale agents with SSH](/guides/scale-agents-with-ssh/): remote workers
- [Spend measurement](/concepts/spend-measurement/): figures, provenance, and lower bounds
