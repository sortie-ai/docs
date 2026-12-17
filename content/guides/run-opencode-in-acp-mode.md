---
title: "How to Run OpenCode in ACP Mode"
linkTitle: "Run OpenCode in ACP Mode"
description: "Run OpenCode under Sortie over the Agent Client Protocol: name the launch command, write each OpenCode setting, carry the provider credential to remote workers, check the first run, and end the conversion warning on a workflow that names OpenCode as its agent kind."
author: Sortie AI
date: 2026-11-04
weight: 158
url: /guides/run-opencode-in-acp-mode/
---
ACP mode is OpenCode's own protocol interface. Sortie drives it as the generic `agent-client-protocol` kind, launching `opencode acp` once per session and keeping that process open across turns.

Sortie has no `opencode` agent kind. A `WORKFLOW.md` that names it loads [converted onto `agent-client-protocol`](/reference/workflow-config/#converted-agent-kinds), and Sortie warns about it until the file changes. This guide turns such a workflow into one that names `agent-client-protocol` itself, which ends the warning. If you start from nothing, skip the conversion table and use the result as a template. How OpenCode behaves under Sortie is described in [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/).

## Check the credential

OpenCode reads its own provider credential, either a stored login from `opencode auth login` or the environment variable of your provider. A converted workflow reads the same credential, so the edit below changes nothing about it.

Sortie's qualification of OpenCode ran under a stored provider login. If your host authenticates another way, a key in the environment for instance, run the first dispatch and read the result before relying on it.

## Change the kind and the command

`agent-client-protocol` has no default command, so `agent.command` is required:

```yaml
agent:
  kind: agent-client-protocol
  command: opencode acp
```

`opencode acp` takes no switch for a model, an agent or a permission setting. The model goes in `agent-client-protocol.model`. OpenCode reads the agent and the permission setting from its own configuration document, which the next section writes into `agent-client-protocol.env`.

The generic kind reads `agent.command` only when it is the default kind, so a [dispatch rule](/reference/workflow-config/#dispatch) cannot route to it beside a different default kind. Make it the default through `agent.kind` or `dispatch.default.agent`.

## Convert the settings

Here is a workflow that names `opencode`, trimmed to its agent configuration:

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

`sortie validate` reports the file as valid and prints one warning, check `agent.kind.retired`, that spells out what Sortie runs in its place:

```
warning: agent.kind.retired: agent kind "opencode" was removed, so this configuration was converted to agent kind "agent-client-protocol" (agent.kind); its sessions launch agent.command with the arguments acp with agent-client-protocol.effort set to "high", agent-client-protocol.env.OPENCODE_CONFIG_CONTENT set to "{\"model\":\"anthropic/claude-sonnet-4-6\",\"permission\":{\"bash\":\"allow\",\"codesearch\":\"deny\",\"doom_loop\":\"deny\",\"edit\":\"allow\",\"external_directory\":\"deny\",\"glob\":\"allow\",\"grep\":\"allow\",\"list\":\"deny\",\"lsp\":\"deny\",\"opencode_list_mcp_resources\":\"deny\",\"opencode_models\":\"deny\",\"opencode_read_mcp_resource\":\"deny\",\"opencode_session_move\":\"deny\",\"opencode_session_rename\":\"deny\",\"question\":\"deny\",\"read\":\"allow\",\"skill\":\"deny\",\"task\":\"deny\",\"todowrite\":\"deny\",\"webfetch\":\"deny\",\"websearch\":\"deny\"},\"share\":\"disabled\",\"compaction\":{\"auto\":false},\"agent\":{\"title\":{\"disable\":true}}}", agent-client-protocol.env.OPENCODE_DISABLE_AUTOUPDATE set to "true", agent-client-protocol.model set to "anthropic/claude-sonnet-4-6", agent-client-protocol.permissions set to "approve-all". This conversion is temporary and will be removed in a later release: name agent kind "agent-client-protocol" where the workflow names "opencode" and give it this invocation in agent.command and the settings above
```

The parenthesis lists every field that names `opencode`. After it come the launch command and each setting the conversion wrote. A setting it could not carry follows `not carried:`. A running Sortie writes the same text to its log, in the `detail` attribute of a `WARN` record. [Advisory warnings](/reference/cli/#advisory-warnings) describes that record and how often it repeats.

Written into the file, the same configuration reads:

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

`OPENCODE_CONFIG_CONTENT` carries OpenCode's own configuration document as a JSON string. Sortie keeps every member you write there and adds its own switch that turns off OpenCode's session-title request, so the `agent` member of the document in the warning needs no copying. The `opencode` block disappears; every setting in it lands in one of the places below.

| `opencode` setting | Where to write it |
|---|---|
| `model` | `agent-client-protocol.model`, which Sortie sets on OpenCode's `model` option each time a session opens and which scopes a usage-limit hold to that model. An id the option does not offer fails the session start. The conversion also writes the id into the document's `model` member, where OpenCode runs its default model when it cannot resolve the id, and prints nothing to say so. |
| `agent` | The document's `default_agent` member, for example `"default_agent": "plan"`. |
| `effort`, `variant` | `agent-client-protocol.effort`, set on the model's reasoning option when each session opens. Drop any `#level` suffix from the document's `model`, because `opencode acp` does not read it. A `variant` key in the `agent-client-protocol` block has no effect. |
| `thinking` | Nothing to set. OpenCode streams its reasoning in ACP mode whatever any setting says. |
| `dangerously_skip_permissions: true`, or the key left out | `agent-client-protocol.permissions: approve-all`. Without it, a request OpenCode asks about is refused, OpenCode ends the turn, and Sortie records it as failed. |
| `dangerously_skip_permissions: false` | A `"*": "deny"` rule in the document's `permission` member, with `permissions` left unset. |
| `allowed_tools`, `denied_tools` | The document's `permission` member, with `allow` for each allowed key and `deny` for each denied one. An allowlist also denies every other tool key the conversion knows, and the example above spells that policy out. Copy the member from the warning. |
| `disable_autocompact: true`, or the key left out | The document's `compaction` member with `auto` set to `false`. |
| `mcp_config` | `agent-client-protocol.mcp_config`, same file and same meaning. Check that your servers appear in the first run. |
| `pure: true` | Nowhere. The conversion does not carry it, and the warning lists it after `not carried:`. |

The conversion also writes two settings that no `opencode` key asks for. Keep both. The document's `"share": "disabled"` member turns session sharing off, and the `env` entry `OPENCODE_DISABLE_AUTOUPDATE: "true"` stops OpenCode from updating itself.

[Where each setting goes](/reference/agent-client-protocol-opencode/#where-each-setting-goes) records what Sortie's qualification of OpenCode observed for each of these settings, and what it did not.

A dispatch rule that sets `env` replaces the top-level map whole, so it restates every entry it keeps, `OPENCODE_CONFIG_CONTENT` included. A rule that only runs another model writes `model` in its own `agent-client-protocol` block and restates no `env`. See [the generic kind's settings](/reference/adapter-agent-client-protocol/) for what each `agent-client-protocol` key does and which validate checks guard it.

Keep provider keys out of the workflow file. OpenCode reads them from its own login or from Sortie's environment, and substitutes `{env:NAME}` references inside its configuration document.

Validate the edited file. It prints no warning:

```bash
$ sortie validate ./WORKFLOW.md
$ echo $?
0
```

### When a dispatch rule names `opencode`

A [dispatch rule](/reference/workflow-config/#dispatch) cannot route to `agent-client-protocol` beside a different default kind. The conversion launches `opencode acp` for such a rule all the same, and its warning ends with `agent kind "agent-client-protocol" launches this invocation only as the default agent kind`. Make `agent-client-protocol` the default kind, as [described above](#change-the-kind-and-the-command), and route the other kind through a rule.

When `agent-client-protocol` is already the default kind and a rule names `opencode`, the conversion writes nothing. The warning says that the rule's sessions keep `agent.command` and carry none of the `opencode` settings. Name `agent-client-protocol` in that rule, and write the settings the rule needs in the rule's own `agent-client-protocol` block.

### Configurations that do not convert

These fail the load instead of drawing the warning. Sortie does not start on them, and a running Sortie keeps the last configuration that loaded:

- a tool named in both `opencode.allowed_tools` and `opencode.denied_tools`
- `opencode.effort` and `opencode.variant` set together
- an `opencode.model`, `opencode.agent`, `opencode.effort`, or `opencode.variant` that is not a string

`sortie validate` reports each one under `config.opencode.<key>`, or under `config.dispatch.rules[<i>].opencode.<key>` for a rule's block. [Startup and configuration errors](/reference/errors/#startup-and-configuration-errors) lists the messages. Correct the `opencode` block, or write the `agent-client-protocol` configuration from the table above.

## Reach remote workers over SSH

Skip this if every worker runs locally.

Sortie carries no credential variable to a remote OpenCode by itself, for a converted workflow or an edited one, so a provider key reaches an SSH worker only when `worker.ssh_pass_env` names it:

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

- **The model.** Read the model name in the by-model table of `sortie stats`. It must be the model you wrote. A mistyped id runs OpenCode's default model, and nothing in the output marks it.
- **Permissions.** A tool call OpenCode asks about completes. If a turn fails with `agent reported a cancelled stop reason without a cancellation on either side` right after a notice that a permission request was refused, `permissions: approve-all` is missing.
- **Reasoning level.** If you set `effort` and the log carries a `reasoning level not applied by the agent` warning, the model does not offer that level and the session runs at the current one. Pick a name the model lists.
- **Your tool policy.** A tool you denied does not run. A tool you allowed does.
- **Your own MCP servers.** If you set `mcp_config`, confirm the agent can call them.
- **History.** Runs are recorded under `agent-client-protocol`, beside every other runtime that kind drives, whether the workflow is converted or edited. A run recorded under `opencode` keeps that name in run history and `sortie stats`, as a group of its own. The by-model figures name the model OpenCode reports.

For how spend, its provenance and its lower bounds are measured, see [spend measurement](/concepts/spend-measurement/).
