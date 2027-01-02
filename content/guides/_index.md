---
title: Guides
linkTitle: Guides
description: "Step-by-step guides for configuring, operating, and extending Sortie: tracker setup, retries, CI feedback, observability, Docker, Kubernetes, and more."
weight: 2
---

Step-by-step instructions for configuring, operating, and extending Sortie.

## Setup & configuration

{{< cards >}}
  {{< card link="connect-to-jira" title="Connect to Jira" subtitle="API authentication, state mapping, and JQL filters." >}}
  {{< card link="connect-to-github" title="Connect to GitHub" subtitle="Token setup, label filters, and state mapping." >}}
  {{< card link="schedule-agent-work" title="Schedule Agent Work" subtitle="Create recurring work through GitHub Actions or Jira Automation." >}}
  {{< card link="run-sortie-in-github-actions" title="Run Sortie in GitHub Actions" subtitle="Fix failing Dependabot updates, sync documentation, or open pull requests from a GitHub Actions workflow." >}}
  {{< card link="connect-to-linear" title="Connect to Linear" subtitle="API-key authentication, state mapping, and IssueFilter scoping." >}}
  {{< card link="connect-to-gitea" title="Connect to Gitea" subtitle="Token setup, self-hosted endpoint, and label-driven state mapping." >}}
  {{< card link="connect-to-gitlab" title="Connect to GitLab" subtitle="Token setup, namespace-path scoping, and label-driven state mapping." >}}
  {{< card link="use-file-adapter-for-testing" title="File Adapter for Testing" subtitle="Test workflows without a real tracker." >}}
  {{< card link="write-prompt-template" title="Write a Prompt Template" subtitle="Go text/template with issue fields and helpers." >}}
  {{< card link="setup-workspace-hooks" title="Workspace Hooks" subtitle="Run scripts before and after agent sessions." >}}
  {{< card link="configure-retry-behavior" title="Configure Retry" subtitle="Session budgets, backoff, and skip rules." >}}
  {{< card link="configure-self-review" title="Self-Review" subtitle="Run tests and let the agent review its own diff before opening a PR." >}}
  {{< card link="integrate-security-scanning" title="Security Scanning" subtitle="Run gitleaks, semgrep, and govulncheck." >}}
  {{< card link="run-multiple-workflows" title="Multiple Workflows" subtitle="Separate processes for different projects." >}}
  {{< card link="orchestrate-across-repositories" title="Multi-Repo Orchestration" subtitle="One Sortie instance per repository." >}}
  {{< card link="configure-dispatch-rules" title="Dispatch Rules" subtitle="Route issues to agents and templates by label, type, or priority." >}}
  {{< card link="choose-which-issues-start-first" title="Choose Which Issues Start First" subtitle="When work piles up, start urgent and nearly finished issues before the rest." >}}
  {{< card link="check-issue-readiness" title="Check Issue Readiness" subtitle="Stop vague issues before an agent spends a full session on them." >}}
  {{< card link="run-kiro-cli-in-acp-mode" title="Kiro CLI ACP Mode" subtitle="Connect Kiro CLI to Sortie over ACP." >}}
  {{< card link="run-copilot-cli-in-acp-mode" title="Copilot CLI ACP Mode" subtitle="Run Copilot CLI under Sortie over ACP." >}}
  {{< card link="run-opencode-in-acp-mode" title="OpenCode ACP Mode" subtitle="Run OpenCode under Sortie over ACP." >}}
{{< /cards >}}

## Users and sign-in

{{< cards >}}
  {{< card link="set-up-sign-in" title="Set Up Sign-In" subtitle="Create the first administrator in a terminal, service, container, cluster, or over SSH." >}}
  {{< card link="turn-on-sign-in" title="Turn On Sign-In" subtitle="Upgrade an installation that is already in use and require sign-in without cutting off your scripts or colleagues." >}}
  {{< card link="manage-users" title="Manage Users" subtitle="Add people, choose their roles, send invite links, and reset passwords." >}}
  {{< card link="recover-access" title="Recover Access" subtitle="Get back in after a lost link, a forgotten password, or a disabled administrator." >}}
  {{< card link="create-api-tokens" title="API Tokens" subtitle="Give a script, a CI job, or Prometheus its own token, and replace or revoke it later." >}}
  {{< card link="declare-service-accounts" title="API Tokens as Code" subtitle="Create CI tokens at deployment from a Kubernetes Secret, file, or variable, then rotate and revoke them." >}}
  {{< card link="create-personal-api-tokens" title="Personal API Tokens" subtitle="Let your own scripts act as you, without sharing your password." >}}
  {{< card link="open-sortie-to-other-machines" title="Access from Other Machines" subtitle="Use an SSH tunnel, put a proxy in front of Sortie, or let Sortie serve HTTPS." >}}
{{< /cards >}}

## Operations

{{< cards >}}
  {{< card link="resume-sessions-across-restarts" title="Recover Work Across Restarts" subtitle="What survives restarts and how recovery works." >}}
  {{< card link="control-costs" title="Control Costs" subtitle="Per-session budgets, turn caps, and concurrency." >}}
  {{< card link="run-as-systemd-service" title="Systemd Service" subtitle="Run as a persistent service on Linux." >}}
  {{< card link="run-as-launchctl-service" title="Launchctl Service" subtitle="Run as a persistent service on macOS." >}}
  {{< card link="scale-agents-with-ssh" title="Scale with SSH" subtitle="Distribute sessions across remote machines." >}}
  {{< card link="setup-pr-reactions" title="PR Reactions" subtitle="Enable post-PR feedback loops and auto-merge." >}}
  {{< card link="use-label-commands" title="PR Label Commands" subtitle="Request agent reviews and fixes by applying a label." >}}
  {{< card link="route-notifications" title="Route Notifications" subtitle="Choose which events reach the issue, Slack, Telegram, Discord, or a webhook, and move off the deprecated comment settings." >}}
  {{< card link="configure-ci-feedback" title="CI Feedback" subtitle="Detect CI failures and retry automatically." >}}
  {{< card link="wait-for-ci-before-review" title="Wait for CI Before Review" subtitle="Pass an issue to reviewers after its pull request's checks finish." >}}
  {{< card link="triage-reactions-before-dispatch" title="Triage Reactions" subtitle="Run your own script on a reaction and close it, escalate it, or hand it to the agent." >}}
  {{< card link="configure-review-feedback" title="Review Feedback" subtitle="Route PR review comments back to the agent as continuation context." >}}
  {{< card link="steer-agents-with-issue-comments" title="Steer Agents With Comments" subtitle="Answer or redirect a working agent by commenting on its issue, and choose whose comments it reads." >}}
{{< /cards >}}

## Observability

{{< cards >}}
  {{< card link="monitor-with-logs" title="Structured Logs" subtitle="Read, filter, and aggregate text or JSON logs." >}}
  {{< card link="monitor-with-prometheus" title="Prometheus & Grafana" subtitle="Scrape metrics with or without a token, import the dashboard, and add alerts." >}}
  {{< card link="aggregate-metrics-across-instances" title="Aggregate Across Instances" subtitle="Scrape all your Sortie instances with one Prometheus, or collect a usage report from each on a schedule." >}}
{{< /cards >}}

## Deployment

{{< cards >}}
  {{< card link="use-sortie-in-docker" title="Docker" subtitle="Build and run the distroless container image." >}}
  {{< card link="run-in-restricted-networks" title="Network-Restricted Environments" subtitle="Install offline and plan endpoints, proxies, certificates, and agent connectivity." >}}
  {{< card link="deploy-sortie-to-kubernetes" title="Kubernetes" subtitle="Deploy with Deployment, PVC, ConfigMap, and Service." >}}
{{< /cards >}}

## Advanced

{{< cards >}}
  {{< card link="use-agent-tools-in-prompts" title="Agent Tools in Prompts" subtitle="Use sortie_status and other tools in templates." >}}
  {{< card link="use-subagents-with-sortie" title="Sub-Agents" subtitle="Run coding agent sub-agents with zero config." >}}
  {{< card link="write-custom-agent-tool" title="Custom Agent Tool" subtitle="Implement the AgentTool interface step by step." >}}
  {{< card link="write-custom-agent-adapter" title="Custom Agent Adapter" subtitle="Implement the AgentAdapter interface for a new coding agent." >}}
{{< /cards >}}

## Troubleshooting

{{< cards >}}
  {{< card link="troubleshoot-common-failures" title="Common Failures" subtitle="Agent won't start, tracker errors, and more." >}}
{{< /cards >}}
