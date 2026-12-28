---
title: "How to Run Copilot CLI in ACP Mode"
linkTitle: "Run Copilot CLI in ACP Mode"
description: "Run GitHub Copilot CLI under Sortie over the Agent Client Protocol: write the launch command, move each Copilot CLI setting, carry the GitHub token to remote workers, check the first run, and end the conversion warning on a workflow that names Copilot CLI as its agent kind."
author: Sortie AI
date: 2026-11-04
weight: 157
url: /guides/run-copilot-cli-in-acp-mode/
---
ACP mode is GitHub Copilot CLI's own protocol interface. Sortie drives it as the generic `agent-client-protocol` kind, launching `copilot --acp` once per session and keeping that process open across turns.

Sortie has no `copilot-cli` agent kind. A `WORKFLOW.md` that names it loads [converted onto `agent-client-protocol`](/reference/workflow-config/#converted-agent-kinds), and Sortie warns about it until the file changes. This guide turns such a workflow into one that names `agent-client-protocol` itself, which ends the warning. If you start from nothing, skip the conversion table and use the result as a template, or start from the sample workflow [`examples/WORKFLOW.agent-client-protocol.copilot.md`](https://github.com/sortie-ai/sortie/blob/main/examples/WORKFLOW.agent-client-protocol.copilot.md). How Copilot CLI behaves under Sortie is described in [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/).

Prerequisites: Copilot CLI installed and on `PATH` (`npm install -g @github/copilot`), and a working `WORKFLOW.md`.

## Check the credential

Copilot CLI authenticates with the login it stored on the host, or with a token in `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN`. The runtime reads that credential itself, so a converted workflow and an edited one use the same credential, and the edit below changes nothing about it. A token variable has to be in the environment of the Sortie process.

Sortie's qualification of this route ran under a stored login. If your host authenticates with a token alone, run the first dispatch and read the result before relying on it. [Authentication](/reference/agent-client-protocol-copilot/) on the route reference lists what each variable does.

## Change the kind and the command

`agent-client-protocol` has no default command, so `agent.command` is required:

```yaml
agent:
  kind: agent-client-protocol
  command: copilot --acp
```

`--acp` puts Copilot CLI on the protocol. Keep the rest of `agent.command` as the conversion warning prints it: a launcher or a path to the `copilot` binary stays in front of `--acp`. The switches that set the model and the tool policy go in `agent-client-protocol.args`, which the next section fills in.

The generic kind reads `agent.command` only when it is the default kind, so a [dispatch rule](/reference/workflow-config/#dispatch) cannot route to it beside a different default kind. Make it the default through `agent.kind` or `dispatch.default.agent`. Reaching it through `dispatch.default.agent` also needs a top-level `agent-client-protocol:` block, written as `agent-client-protocol: {}` when it has nothing to configure.

## Convert the settings

Here is a workflow that names `copilot-cli`, trimmed to its agent configuration:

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

`sortie validate` reports the file as valid and prints one warning, check `agent.kind.retired`, that spells out what Sortie runs in its place:

```
warning: agent.kind.retired: agent kind "copilot-cli" was removed, so this configuration was converted to agent kind "agent-client-protocol" (agent.kind); its sessions launch agent.command with the arguments --acp with agent-client-protocol.args set to ["--model", "claude-haiku-4.5", "--allow-all", "--deny-tool", "shell(git push)"], agent-client-protocol.model set to "claude-haiku-4.5"; not carried: copilot-cli.max_autopilot_continues (use agent.max_turns), copilot-cli.no_custom_instructions. This conversion is temporary and will be removed in a later release: name agent kind "agent-client-protocol" where the workflow names "copilot-cli" and give it this invocation in agent.command and the settings above
```

The parenthesis lists every field that names `copilot-cli`. After it come the launch and each setting the conversion wrote. A workflow without `agent.command` launches `"copilot --acp"`. Each setting the conversion could not carry follows `not carried:`, with the key to use in its place where one exists. A running Sortie writes the same text to its log, in the `detail` attribute of a `WARN` record. [Advisory warnings](/reference/cli/#advisory-warnings) describes that record and how often it repeats.

Written into the file, the same configuration reads:

```yaml
agent:
  kind: agent-client-protocol
  command: copilot --acp
  max_turns: 15

agent-client-protocol:
  model: claude-haiku-4.5
  args: [--model, claude-haiku-4.5, --allow-all, --deny-tool, "shell(git push)"]
```

The `copilot-cli` block disappears. Every setting in it lands in one of the places below, and each switch goes in `args` as its own element, a value with a space included.

| `copilot-cli` setting | Where to write it |
|---|---|
| `model` | `--model <id>` in `agent-client-protocol.args`, and the same id in `agent-client-protocol.model`. |
| `effort` | `--reasoning-effort <level>` in `agent-client-protocol.args`, and the same level in `agent-client-protocol.effort`. |
| `agent` | `agent-client-protocol.config_options` with `agent: <name>`. Copilot CLI ignores `--agent` in ACP mode. See [naming an agent](/reference/agent-client-protocol-copilot/) for the names a session accepts. |
| `allowed_tools` | `--allow-tool <rule>` in `agent-client-protocol.args`, without `--allow-all`. |
| `allowed_tools` left out | `--allow-all` in `agent-client-protocol.args`, which approves every tool request. The removed kind passed it on every such launch. |
| `denied_tools` | `--deny-tool <rule>` in `agent-client-protocol.args`. |
| `available_tools` | `--available-tools <list>` in `agent-client-protocol.args`. |
| `excluded_tools` | `--excluded-tools <list>` in `agent-client-protocol.args`. |
| `disable_builtin_mcps: true` | `--disable-builtin-mcps` in `agent-client-protocol.args`. |
| `experimental: true` | `--experimental` in `agent-client-protocol.args`. |
| `mcp_config` naming a file | Nothing is converted, and the warning lists the key after `not carried:`. Move the HTTP and SSE servers of that file to `agent-client-protocol.mcp_config`. The [route reference](/reference/agent-client-protocol-copilot/) lists which server types reach Copilot CLI and how to pass a stdio server. |
| `max_autopilot_continues` | Nowhere. No setting or switch carries the ceiling on autopilot steps within a turn. The warning names `agent.max_turns`, Sortie's limit on turns per session, as the setting that bounds a run. |
| `no_custom_instructions: true` | Nowhere. The conversion passes no switch for it, and the warning lists it after `not carried:`. Copilot CLI loads the repository's instruction files in ACP mode. |
| `no_custom_instructions: false`, `disable_builtin_mcps: false`, `experimental: false` | Nothing to write. |

The permission posture changes with the switch. `--allow-all` grants more than the `--allow-all-tools` switch of the sample workflow, and a call outside an `--allow-tool` rule behaves differently from the removed kind. [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/) compares the postures and records what Sortie's qualification observed for each switch. See [the generic kind's settings](/reference/adapter-agent-client-protocol/) for what each `agent-client-protocol` key does.

A switch in `args` or in `agent.command` rides every launch of a session, the [credential-verification](/reference/workflow-config/#credential-verification) request included.

Validate the edited file. It prints no warning:

```bash
$ sortie validate ./WORKFLOW.md
$ echo $?
0
```

### When a dispatch rule names `copilot-cli`

A dispatch rule's own `copilot-cli` block converts into that rule's `agent-client-protocol` block, after the rule's block is laid over the top-level one. The rule's `args` holds its full switch list, because a key a rule writes replaces the top-level value whole. The warning names each rule setting that differs from the top-level one, for example:

```
dispatch.rules[0].agent-client-protocol.args set to ["--model", "gpt-5", "--allow-all", "--deny-tool", "shell(git push)"], dispatch.rules[0].agent-client-protocol.model set to "gpt-5"
```

Copy each of these into the rule's own `agent-client-protocol` block. A rule that changes only the model writes `model` and its full `args` list there. A rule setting the conversion cannot carry follows `not carried:` as `dispatch.rules[<i>].copilot-cli.<key>`.

A rule that names `copilot-cli` beside a different default kind cannot route to `agent-client-protocol` once the file is edited. The conversion launches `copilot --acp` for such a rule all the same, and its warning ends with `agent kind "agent-client-protocol" launches this invocation only as the default agent kind`. Make `agent-client-protocol` the default kind, as [described above](#change-the-kind-and-the-command), and route the other kind through a rule.

When `agent-client-protocol` is already the default kind and a rule names `copilot-cli`, the conversion writes nothing. The warning says that the rule's sessions keep `agent.command` and carry none of the `copilot-cli` settings. Name `agent-client-protocol` in that rule, and write the settings the rule needs in the rule's own `agent-client-protocol` block.

### Configurations that do not convert

A `copilot-cli` setting that expects a string and holds another value fails the load instead of drawing the warning: `model`, `effort`, `agent`, `allowed_tools`, `denied_tools`, `available_tools`, `excluded_tools`, or `mcp_config`. Sortie does not start on such a file, and a running Sortie keeps the last configuration that loaded. `sortie validate` reports it under `config.copilot-cli.<key>`, or under `config.dispatch.rules[<i>].copilot-cli.<key>` for a rule's block:

```
error: config.copilot-cli.model: agent kind "copilot-cli" was removed and this configuration cannot be converted to agent kind "agent-client-protocol": model: expected string, got integer
```

[Startup and configuration errors](/reference/errors/#startup-and-configuration-errors) lists the messages. Correct the `copilot-cli` block, or write the `agent-client-protocol` configuration from the table above.

## Reach remote workers over SSH

Skip this if every worker runs locally.

A converted workflow carries `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, and `GITHUB_TOKEN` to a remote host, and its warning says so. The edited workflow carries none of them by itself, so name the ones you use:

```yaml
worker:
  ssh_hosts:
    - build01.internal
  ssh_pass_env:
    - GITHUB_TOKEN
```

A stored login cannot travel this way, because only variable names do. It has to exist on the worker host. See [environment variables carried to a remote agent](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) for the mechanism, and [let remote agents use Sortie's tools](/guides/scale-agents-with-ssh/#let-remote-agents-use-sorties-tools) for the host-side requirement of Sortie's tool delivery.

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
- **History.** Runs are recorded under `agent-client-protocol`, beside every other runtime that kind drives, whether the workflow is converted or edited. A run recorded under `copilot-cli` keeps that name in run history and `sortie stats`, as a group of its own.

For how spend, its provenance and its lower bounds are measured, see [spend measurement](/concepts/spend-measurement/).

## Related pages

- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/): launch switches, permission posture, credentials, tool servers, spend, and limits
- [Agent Client Protocol adapter](/reference/adapter-agent-client-protocol/): the generic kind's settings
- [Converted agent kinds](/reference/workflow-config/#converted-agent-kinds): how a workflow naming a removed kind loads
- [How to scale agents with SSH](/guides/scale-agents-with-ssh/): remote workers
- [Spend measurement](/concepts/spend-measurement/): figures, provenance, and lower bounds
