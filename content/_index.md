---
title: Sortie Documentation
description: "Documentation for Sortie: quick start, core concepts, WORKFLOW.md and CLI reference, tracker and agent adapter setup, and task-focused how-to guides."
author: Sortie AI
breadcrumbs: false
type: docs
cascade:
  type: docs
---

Sortie turns issue tracker tickets into autonomous coding agent sessions. Engineers manage work at the ticket level. Agents handle implementation. Single binary, no runtime dependencies, SQLite persistence.

Sortie assumes your coding agent already produces useful results when you run it manually. It handles scheduling, retry, isolation, and persistence around that agent. It does not improve the agent's output.

## The Problem

Autonomous coding agents can handle routine engineering tasks (bug fixes, dependency updates, test
coverage, feature work) when they have good system prompts, appropriate tool permissions,
and have been tested on representative issues. But running validated agents at scale
requires AI agent orchestration infrastructure. It has to give each issue an isolated workspace,
retry failed runs, keep its state reconciled with the tracker, and track what the agents cost.
A team that builds this for itself has to maintain all of it alongside its product.

Sortie is that infrastructure.

## How it works

1. You write a `WORKFLOW.md` that declares which tracker to poll, how to configure agent sessions, and what prompt to send.
2. Sortie polls the tracker for issues in active states, creates an isolated workspace per issue, and runs lifecycle hooks (clone, branch, commit).
3. The orchestrator dispatches coding agent sessions with bounded concurrency, rendering the prompt template with issue data.
4. Failed runs retry with exponential backoff. Stalled sessions are detected and terminated. State is reconciled with the tracker each poll cycle.
5. When an issue reaches a terminal state, Sortie cleans up the workspace, and an opt-in age bound covers the workspaces whose issues never get there. All session metadata, retry queues, and run history persist in SQLite across restarts.

## Minimal example

```yaml
# WORKFLOW.md (front matter)
---
tracker:
  kind: jira
  project: PLATFORM
  query_filter: "labels = 'agent-ready'"
  active_states: [To Do, In Progress]
  handoff_state: Human Review
  terminal_states: [Done, Won't Do]

agent:
  kind: claude-code
  max_concurrent_agents: 4
---

You are a senior engineer.

Your task: {{ .issue.title }} ({{ .issue.identifier }})

## Context

{{ .issue.description }}
```

The YAML front matter configures the tracker and agent. Everything after the closing `---` is a Go template rendered per issue.

Sortie watches this file, polls Jira for matching issues, creates an isolated workspace for each, and launches the configured coding agent with the rendered prompt. It handles the rest: stall detection, timeout enforcement, retries with backoff, state reconciliation with the tracker, and workspace cleanup when issues reach terminal states, plus an opt-in age bound for the workspaces that never do.

Swap `agent.kind: claude-code` for [`codex`](/reference/adapter-codex/) or the generic [`agent-client-protocol`](/reference/adapter-agent-client-protocol/) kind, which runs [Copilot CLI](/guides/run-copilot-cli-in-acp-mode/), [Kiro CLI](/guides/run-kiro-cli-in-acp-mode/) and [OpenCode](/guides/run-opencode-in-acp-mode/), and the rest of the file stays the same. Supported trackers: [GitHub Issues](/reference/adapter-github/), [GitLab Issues](/reference/adapter-gitlab/), [Gitea Issues](/reference/adapter-gitea/), [Linear](/reference/adapter-linear/) and [Jira](/reference/adapter-jira/). Changes to the workflow are applied without restart.

## Where to start

- New to Sortie? Follow the [Quick Start](/getting-started/quick-start/), which needs no tracker account.
- Before you use the dashboard or API of a new installation, [set up sign-in](/guides/set-up-sign-in/) or choose to skip it there.
- To upgrade an installation that is already in use, follow [how to turn on sign-in](/guides/turn-on-sign-in/).

## Links

- [Changelog](/changelog/): release history
- [GitHub](https://github.com/sortie-ai/sortie): source code
- [Contributing](https://github.com/sortie-ai/sortie/blob/main/CONTRIBUTING.md): how to contribute
- [Discord](https://discord.gg/KZJHXmZ5YA): Discord community
