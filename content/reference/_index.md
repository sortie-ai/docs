---
title: Reference
linkTitle: Reference
description: "Reference for every Sortie CLI flag, WORKFLOW.md field, environment variable, HTTP endpoint, Prometheus metric, and agent or tracker adapter, and for roles, sign-in, and API tokens."
weight: 4
---

Comprehensive reference for every CLI flag, configuration field, API endpoint, and adapter, and for roles, sign-in, and API tokens.

## Core

{{< cards >}}
  {{< card link="cli" title="CLI" subtitle="Subcommands, flags, exit codes, and signals." >}}
  {{< card link="workflow-config" title="Workflow File" subtitle="Every WORKFLOW.md configuration field." >}}
  {{< card link="notification-templates" title="Notification Templates" subtitle="Syntax, functions, and per-event values for replacing the text of chat messages and tracker comments." >}}
  {{< card link="environment" title="Environment Variables" subtitle="Every variable Sortie reads, injects, or filters." >}}
  {{< card link="authentication" title="Authentication" subtitle="Roles, access without a credential, passwords, sessions, links, and API tokens." >}}
  {{< card link="http-api" title="HTTP API" subtitle="JSON endpoints, request/response schemas." >}}
  {{< card link="dashboard" title="Dashboard" subtitle="The web dashboard: screens, attention items, actions, live updates, and keyboard shortcuts." >}}
  {{< card link="prometheus-metrics" title="Prometheus Metrics" subtitle="Gauges, counters, and histograms." >}}
  {{< card link="state-machine" title="State Machine" subtitle="Orchestration states, phases, and transitions." >}}
  {{< card link="reactions" title="Reactions" subtitle="Post-PR feedback loops: CI failure, review comments, bot review, merge conflicts, auto-merge, and merge completion." >}}
  {{< card link="label-commands" title="Label Commands" subtitle="One-shot review and fix labels that dispatch agent sessions on a PR." >}}
  {{< card link="errors" title="Errors" subtitle="All error kinds and their resolution." >}}
  {{< card link="agent-extensions" title="Agent Extensions" subtitle=".sortie/status file protocol and tool contracts." >}}
{{< /cards >}}

## Agent adapters

{{< cards >}}
  {{< card link="adapter-claude-code" title="Claude Code" subtitle="Configuration, JSONL events, token accounting, including SSH." >}}
  {{< card link="adapter-codex" title="Codex" subtitle="Configuration, JSON-RPC protocol, persistent subprocess, including SSH." >}}
  {{< card link="adapter-agent-client-protocol" title="Agent Client Protocol" subtitle="The generic, runtime-neutral kind: configuration, session lifecycle, and transport-level limits." >}}
  {{< card link="agent-client-protocol-gemini" title="Gemini CLI (Agent Client Protocol)" subtitle="Installation, credentials, launch switches, and runtime limitations on that route." >}}
  {{< card link="agent-client-protocol-kiro" title="Kiro CLI (Agent Client Protocol)" subtitle="Installation, the login that delivers Sortie's tools, the trust switch, and runtime limitations." >}}
  {{< card link="agent-client-protocol-copilot" title="Copilot CLI (Agent Client Protocol)" subtitle="The launch command, permissions and switches, the credential, spend and limits, and tool servers." >}}
  {{< card link="agent-client-protocol-opencode" title="OpenCode (Agent Client Protocol)" subtitle="The launch command, OpenCode's own configuration, credentials, spend and limits, and tool delivery." >}}
{{< /cards >}}

## Tracker adapters

{{< cards >}}
  {{< card link="adapter-jira" title="Jira" subtitle="Authentication, field mapping, JQL, and transitions." >}}
  {{< card link="adapter-github" title="GitHub Issues" subtitle="Token auth, label filters, and label-driven state mapping." >}}
  {{< card link="adapter-linear" title="Linear" subtitle="API-key auth, GraphQL field mapping, and IssueFilter scoping." >}}
  {{< card link="adapter-gitea" title="Gitea" subtitle="Self-hosted REST, token auth, label-driven states, and owner/repo scoping." >}}
  {{< card link="adapter-gitlab" title="GitLab" subtitle="REST v4, PRIVATE-TOKEN auth, label-driven states, and namespace-path scoping." >}}
{{< /cards >}}
