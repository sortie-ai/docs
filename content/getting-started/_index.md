---
title: Getting Started
linkTitle: Getting Started
description: "Install Sortie and run your first autonomous coding session: setup, Jira and GitHub integration tutorials, and end-to-end agent walkthroughs."
weight: 1
---

Install Sortie, try it with a mock agent, then connect your tracker and a coding agent.

Before you use the dashboard or API of a new installation, [set up sign-in](/guides/set-up-sign-in/) or choose to skip it there. To upgrade an installation that is already in use, follow [how to turn on sign-in](/guides/turn-on-sign-in/).

## Where to begin

{{< cards >}}
  {{< card link="installation" title="Installation" subtitle="Install or upgrade with a script, Homebrew, Go, Docker, or a release archive." >}}
  {{< card link="quick-start" title="Quick Start" subtitle="Run a mock agent on a local issues file, with no tracker account." >}}
{{< /cards >}}

## Tracker integration tutorials

Connect Sortie to your issue tracker and hand issues off with a mock agent:

{{< cards >}}
  {{< card link="jira-integration" title="Jira Integration" subtitle="Connect to Jira Cloud, map states, and process tickets." >}}
  {{< card link="github-integration" title="GitHub Integration" subtitle="Connect to GitHub Issues and process labeled issues." >}}
  {{< card link="linear-integration" title="Linear Integration" subtitle="Connect to a Linear team, map states, and process issues." >}}
  {{< card link="gitea-integration" title="Gitea Integration" subtitle="Run a local Gitea in a container, map states, and process issues." >}}
  {{< card link="gitlab-integration" title="GitLab Integration" subtitle="Connect to a GitLab project, map label states, and process issues." >}}
{{< /cards >}}

## End-to-end walkthroughs

Full tutorials that connect a tracker to an agent and run a complete session:

{{< cards >}}
  {{< card link="jira-claude-end-to-end" title="Jira + Claude Code" subtitle="Jira polling → Claude Code agent → commit and push." >}}
  {{< card link="github-copilot-end-to-end" title="GitHub + Copilot" subtitle="GitHub Issues → Copilot CLI agent → commit and push." >}}
  {{< card link="jira-codex-end-to-end" title="Jira + Codex" subtitle="Jira polling → Codex agent → commit and push." >}}
  {{< card link="jira-opencode-end-to-end" title="Jira + OpenCode" subtitle="Jira polling → OpenCode agent → commit and push." >}}
  {{< card link="github-kiro-end-to-end" title="GitHub + Kiro CLI" subtitle="GitHub Issues → Kiro CLI → commit and push." >}}
  {{< card link="linear-codex-end-to-end" title="Linear + Codex" subtitle="Linear polling → Codex agent → commit and push." >}}
  {{< card link="gitea-opencode-end-to-end" title="Gitea + OpenCode" subtitle="Gitea polling → OpenCode agent → commit and push, fully self-hosted." >}}
  {{< card link="gitlab-claude-end-to-end" title="GitLab + Claude Code" subtitle="GitLab polling → Claude Code agent → commit and push." >}}
  {{< card link="github-gemini-end-to-end" title="GitHub + Gemini CLI" subtitle="GitHub Issues → Gemini CLI over the Agent Client Protocol → commit and push." >}}
{{< /cards >}}
