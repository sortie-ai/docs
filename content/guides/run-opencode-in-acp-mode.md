---
title: "How to Run OpenCode in ACP Mode"
linkTitle: "Run OpenCode in ACP Mode"
description: "Run OpenCode under Sortie over the Agent Client Protocol: the launch command, model and tool permission settings, the provider credential on remote workers, a check of the first run, and the fix for a workflow whose agent kind Sortie does not recognize."
author: Sortie AI
date: 2026-11-04
weight: 158
url: /guides/run-opencode-in-acp-mode/
---
ACP mode is OpenCode's own protocol interface. Sortie drives it as the generic `agent-client-protocol` kind, launching `opencode acp` once per session and keeping that process open across turns.

This guide gives you a `WORKFLOW.md` that runs OpenCode. If you are setting it up for the first time, start from the sample workflow [`examples/WORKFLOW.agent-client-protocol.opencode.md`](https://github.com/sortie-ai/sortie/blob/main/examples/WORKFLOW.agent-client-protocol.opencode.md) and skip the next section. How OpenCode behaves under Sortie is described in [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/).

Prerequisites: OpenCode installed and on `PATH` (`npm install -g @opencode/cli`), and a working `WORKFLOW.md`.

## When `opencode` is an unknown agent kind

Sortie has no `opencode` agent kind. A workflow that names it does not load: Sortie does not start, and `sortie validate` exits with status 1. The error depends on where the name, or its settings block, is:

```
# agent.kind, or the SORTIE_AGENT_KIND variable
error: agent_adapter: unknown agent adapter kind "opencode"; registered: [agent-client-protocol, claude-code, codex, mock]

# dispatch.default.agent
error: config.dispatch.default.agent: unknown agent kind "opencode"

# the agent of a dispatch rule
error: config.dispatch.rules[0].agent: unknown agent kind "opencode"

# an opencode block inside a dispatch rule
error: config.dispatch.rules[0].opencode: unknown key
```

To fix it, [change the kind and the command](#change-the-kind-and-the-command), then [write each setting](#write-the-settings) of your `opencode` block in its new place.

> [!WARNING]
> Changing the kind is not enough, and stopping there can widen what the agent may do. A top-level `opencode:` block that stays in the file is ignored, so its `allowed_tools`, `denied_tools`, and `dangerously_skip_permissions: false` no longer restrict anything, and OpenCode's own rules allow almost every tool. Sortie starts on such a file. Only `sortie validate` points at the block, with a warning that leaves the exit status at 0:
>
> ```
> warning: unknown_key: opencode: unknown top-level key "opencode"
> ```

## Check the credential

OpenCode reads its own provider credential, either a stored login from `opencode auth login` or the environment variable of your provider. There is nothing to put in the workflow file for a local run.

Sortie's qualification of OpenCode ran under a stored provider login. If your host authenticates another way, a key in the environment for instance, run the first dispatch and read the result before relying on it.

## Change the kind and the command

`agent-client-protocol` has no default command, so `agent.command` is required:

```yaml
agent:
  kind: agent-client-protocol
  command: opencode acp
```

If you launch `opencode` through a wrapper or by full path, keep that and put `acp` after it. `opencode acp` takes no switch for a model, an agent or a permission setting. The model goes in `agent-client-protocol.model`. OpenCode reads the agent and the permission setting from its own configuration document, which the next section writes into `agent-client-protocol.env`.

The generic kind reads `agent.command` only when it is the default kind, so a [dispatch rule](/reference/workflow-config/#dispatch) cannot route to it beside a different default kind. Make it the default through `agent.kind` or `dispatch.default.agent`.

## Write the settings

The settings go in the `agent-client-protocol` block. This example pins a model and a reasoning level, and allows the agent to read, search, edit, and run shell commands:

```yaml
agent:
  kind: agent-client-protocol
  command: opencode acp
  max_turns: 15

agent-client-protocol:
  model: anthropic/claude-sonnet-4-6
  effort: high
  permissions: approve-all
  env:
    OPENCODE_DISABLE_AUTOUPDATE: "true"
    OPENCODE_CONFIG_CONTENT: |-
      {
        "model": "anthropic/claude-sonnet-4-6",
        "share": "disabled",
        "compaction": { "auto": false },
        "permission": {
          "read": "allow", "glob": "allow", "grep": "allow", "edit": "allow", "bash": "allow",
          "codesearch": "deny", "doom_loop": "deny", "external_directory": "deny",
          "list": "deny", "lsp": "deny", "question": "deny", "skill": "deny",
          "task": "deny", "todowrite": "deny", "webfetch": "deny", "websearch": "deny",
          "opencode_list_mcp_resources": "deny", "opencode_models": "deny",
          "opencode_read_mcp_resource": "deny", "opencode_session_move": "deny",
          "opencode_session_rename": "deny"
        }
      }
```

It is the by-hand form of the following `opencode` configuration:

```yaml
agent:
  kind: opencode
  command: opencode
  max_turns: 15

opencode:
  model: anthropic/claude-sonnet-4-6
  effort: high
  dangerously_skip_permissions: true
  disable_autocompact: true
  allowed_tools:
    - read
    - glob
    - grep
    - edit
    - bash
```

`OPENCODE_CONFIG_CONTENT` carries OpenCode's own configuration document as a JSON string. Sortie keeps every member you write there and adds its own switch that turns off OpenCode's session-title request. The document's `"share": "disabled"` member turns session sharing off, and the `env` entry `OPENCODE_DISABLE_AUTOUPDATE: "true"` stops OpenCode from updating itself. An `opencode` block did both without being asked, so keep them.

### Set the tool permissions

Two settings decide what the agent may do. `agent-client-protocol.permissions: approve-all` answers yes when OpenCode asks about a tool call. The document's `permission` member says which tools OpenCode allows, denies, or asks about. A tool that the document does not name keeps OpenCode's own default, which allows almost every tool without asking.

Find your case by what the `opencode` block set:

| `opencode` settings | What to write |
|---|---|
| No tool list, and `dangerously_skip_permissions` absent or `true` | `permissions: approve-all`, and no `permission` member. |
| `denied_tools` only | `permissions: approve-all`, and `"deny"` for each listed tool in `permission`. |
| `allowed_tools`, with or without `denied_tools` | `permissions: approve-all`, `"allow"` for each allowed tool, `"deny"` for each denied one, and `"deny"` for every other tool key in the example above. |
| `dangerously_skip_permissions: false` | No `permissions` key. Start `permission` with `"*": "deny"`, then add `"allow"` for each allowed tool and `"deny"` for each denied one. |

For the last case, keep `"*"` first, because OpenCode applies the last rule that matches:

```yaml
agent-client-protocol:
  env:
    OPENCODE_DISABLE_AUTOUPDATE: "true"
    OPENCODE_CONFIG_CONTENT: '{"share":"disabled","compaction":{"auto":false},"permission":{"*":"deny","read":"allow","grep":"allow"}}'
```

The `"*": "deny"` rule also denies the tools of Sortie and of your MCP servers. With an `allowed_tools` list and no `"*"` rule, tools outside the keys in the example, those of MCP servers among them, stay allowed, as they did under the `opencode` block.

### Set everything else

| `opencode` setting | Where to write it |
|---|---|
| `model` | `agent-client-protocol.model`, which Sortie sets on OpenCode's `model` option each time a session opens and which scopes a usage-limit hold to that model. An id the option does not offer fails the session start. You can write the same id in the document's `model` member, as the example does. |
| `agent` | The document's `default_agent` member, for example `"default_agent": "plan"`. |
| `effort`, `variant`, or a `#level` suffix on `model` | `agent-client-protocol.effort`, set on the model's reasoning option when each session opens. Where the block set `effort` or `variant` beside a suffix, the setting is the level to keep. Drop the suffix from the model id, because `opencode acp` does not read it. A `variant` key in the `agent-client-protocol` block has no effect. |
| `disable_autocompact` absent or `true` | The document's `compaction` member with `auto` set to `false`. |
| `disable_autocompact: false` | Nothing to write. |
| `mcp_config` | `agent-client-protocol.mcp_config`, same file. Check that your servers appear in the first run. |
| `thinking` | Nothing to set. OpenCode streams its reasoning in ACP mode whatever any setting says. |
| `pure: true` | Nowhere. No setting carries it. |

[Where each setting goes](/reference/agent-client-protocol-opencode/#where-each-setting-goes) records what Sortie's qualification of OpenCode observed for these settings, and what it did not. [The generic kind's settings](/reference/adapter-agent-client-protocol/) describes each `agent-client-protocol` key and the validate checks that guard it.

Keep provider keys out of the workflow file. OpenCode reads them from its own login or from Sortie's environment, and substitutes `{env:NAME}` references inside its configuration document.

When the file is ready, delete the `opencode` block and validate. A clean file prints nothing:

```bash
$ sortie validate ./WORKFLOW.md
$ echo $?
0
```

### Dispatch rules

In each [dispatch rule](/reference/workflow-config/#dispatch), replace `agent: opencode` with `agent: agent-client-protocol`, and rename an `opencode:` block to `agent-client-protocol:` with its settings written as above. A rule that only runs another model writes `model` there. A rule that sets `env` replaces the top-level map whole, so it restates every entry it keeps, `OPENCODE_CONFIG_CONTENT` and its `permission` member included.

A rule cannot route to `agent-client-protocol` beside a different default kind. If your default is another kind, make `agent-client-protocol` the default, as [described above](#change-the-kind-and-the-command), and route the other kind through a rule.

## Reach remote workers over SSH

Skip this if every worker runs locally.

Sortie carries no credential variable to a remote OpenCode by itself, so a provider key reaches an SSH worker only when `worker.ssh_pass_env` names it:

```yaml
worker:
  ssh_hosts:
    - build01.internal
  ssh_pass_env:
    - ANTHROPIC_API_KEY
```

Name the variable your provider reads. A stored login cannot travel this way, because only variable names do: run `opencode auth login` on the worker host instead. The `agent-client-protocol.env` entries, the configuration document included, travel to the worker on their own and need no listing. See [environment variables carried to a remote agent](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) for the full mechanism, and [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/#credentials) for how OpenCode's credential is handled.

## Verify the first run

Start Sortie and watch the first dispatch. The first session logs:

```
level=INFO msg="agent session started" issue_identifier=PROJ-42
level=INFO msg="turn started" issue_identifier=PROJ-42 turn_number=1 max_turns=15
```

Then check these:

- **The model.** Read the model name in the by-model table of `sortie stats`. It must be the model you wrote. A mistyped id in the document's `model` member, with no `agent-client-protocol.model`, runs OpenCode's default model, and nothing in the output marks it.
- **Permissions.** A tool call OpenCode asks about completes. If a turn fails with `agent reported a cancelled stop reason without a cancellation on either side` right after a notice that a permission request was refused, `permissions: approve-all` is missing.
- **Reasoning level.** If you set `effort` and the log carries a `reasoning level not applied by the agent` warning, the model does not offer that level and the session runs at the current one. Pick a name the model lists.
- **Your tool policy.** A tool you denied does not run. A tool you allowed does.
- **Your own MCP servers.** If you set `mcp_config`, confirm the agent can call them.
- **History.** Runs are recorded under `agent-client-protocol`, beside every other runtime that kind drives. Runs already recorded under `opencode` keep that name in run history and `sortie stats`, as a group of their own. The by-model figures name the model OpenCode reports.

For how spend, its provenance and its lower bounds are measured, see [spend measurement](/concepts/spend-measurement/).
