---
title: "Run Copilot CLI on GitHub Issues, End to End"
linkTitle: "GitHub + Copilot End-to-End"
description: "Tutorial: connect Sortie to GitHub Issues and Copilot CLI, clone a repo, let the agent write code, push to a branch, and watch the issue move to review."
author: Sortie AI
date: 2026-03-31
weight: 60
---
In this tutorial, we will wire Sortie to GitHub Issues and the Copilot CLI, clone a repository, let the agent write and commit code, push the result to a branch, and move the issue to review. The entire stack is GitHub-native. No Jira, no Claude Code, no Anthropic API key.

The GitHub integration tutorial proved that Sortie can talk to your issue tracker. This tutorial adds a real agent (Copilot CLI), workspace hooks for git operations, and a prompt template that guides the agent through the task.

If you already have a Sortie configuration for Copilot CLI that you want to update, see [how to run Copilot CLI in ACP mode](/guides/run-copilot-cli-in-acp-mode/) instead.

## Prerequisites

- [GitHub integration tutorial](/getting-started/github-integration/) completed: Sortie connects to your GitHub repository and `SORTIE_GITHUB_TOKEN` is set
- Copilot CLI installed on your machine, with the `copilot` binary on your `PATH`:

    ```bash
    npm install -g @github/copilot
    copilot --version
    ```

    You should see a version string. If the command is not found, see the [Copilot CLI installation guide](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line).

- A GitHub credential for Copilot CLI. A login stored on the machine works, and so does a token in `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN`. If you have signed in to Copilot CLI here, you are set. A token has to be a fine-grained personal access token with the Copilot Requests permission, because Copilot CLI rejects a classic token (`ghp_`). The GitHub integration tutorial has you create a classic one, so with that token, sign in to Copilot CLI or create a separate fine-grained token. If your tracker token is fine-grained and has the permission, reuse it:

    ```bash
    export GITHUB_TOKEN="$SORTIE_GITHUB_TOKEN"
    ```

- A git repository on GitHub that you can push to, with SSH or HTTPS credentials configured:

    ```bash
    git ls-remote git@github.com:yourorg/yourrepo.git HEAD
    ```

    You should see a commit hash. If you get a permission error, fix your SSH or token setup before continuing.

No `ANTHROPIC_API_KEY` needed. That is the key difference from the [Claude Code end-to-end tutorial](/getting-started/jira-claude-end-to-end/): Copilot CLI authenticates through GitHub tokens, and a single token can serve both the tracker and the agent.

{{% steps %}}

### Create a GitHub issue

Create an issue with the `backlog` label. Pick a task that is concrete and verifiable. The agent reads the description as its primary instruction.

```bash
gh issue create --repo yourorg/yourrepo \
  --title "Create a health check endpoint" \
  --body "Add a /healthz endpoint that returns HTTP 200 with {\"status\": \"ok\"}. Create the handler file and a basic test." \
  --label backlog
```

Note the issue number in the output (e.g., `#5`). We will see it in the logs later.

Keep the `backlog` label on this issue: without an `active_states` label, Sortie never dispatches it, however well the task is written.

Vague descriptions like "improve the API" produce vague results. Concrete tasks (add a file, fix a specific bug, write a test) work best with any coding agent.

### Set up the project directory

Create a directory for this tutorial, separate from the GitHub integration work:

```bash
mkdir sortie-github-e2e && cd sortie-github-e2e
```

### Write the workflow file

Create `WORKFLOW.md` with the full configuration. Replace `yourorg/yourrepo` with your actual repository:

```jinja {filename="WORKFLOW.md",hl_lines=[3,4,"38-39"]}
---
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: yourorg/yourrepo
  active_states:
    - backlog
    - in-progress
  handoff_state: review
  terminal_states:
    - done

polling:
  interval_ms: 30000

workspace:
  root: ./workspaces

hooks:
  after_create: |
    git clone --depth 1 --no-single-branch git@github.com:yourorg/yourrepo.git .
  before_run: |
    set -e
    git fetch origin
    branch="sortie/${SORTIE_ISSUE_IDENTIFIER}"
    git checkout "$branch" 2>/dev/null || git checkout -b "$branch" origin/main
    if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
      git merge --ff-only "origin/$branch"
    fi
  after_run: |
    git add -A
    git diff --cached --quiet || \
      git commit -m "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes"
    git push origin "sortie/${SORTIE_ISSUE_IDENTIFIER}" --force-with-lease
  timeout_ms: 120000

agent:
  kind: agent-client-protocol
  command: copilot --acp --allow-all --model gpt-4.1
  max_turns: 3
  turn_timeout_ms: 1800000
  max_concurrent_agents: 1
---

You are a senior engineer working in this repository.

## Task

**#{{ .issue.identifier }}**: {{ .issue.title }}
{{ if .issue.description }}

### Description

{{ .issue.description }}
{{ end }}
{{ if .issue.url }}

**Ticket:** {{ .issue.url }}
{{ end }}

## Rules

1. Read existing code before writing anything new.
2. Keep changes minimal. Implement exactly what the task requires.
3. Run any available lint and test commands before finishing.
{{ if not .run.is_continuation }}

## First run

Start by understanding the codebase structure. Check for existing patterns
(routing setup, test conventions) and follow them. Write the implementation,
add a test, and verify everything passes.
{{ end }}
{{ if .run.is_continuation }}

## Continuation (turn {{ .run.turn_number }}/{{ .run.max_turns }})

You are resuming. Run `git status` and check test output to understand the
current state. Continue from where the previous turn left off.
{{ end }}
{{ if and .attempt (not .run.is_continuation) }}

## Retry (attempt {{ .attempt }})

A previous attempt failed. Review workspace state and error output before
making changes. Do not repeat the same approach that failed.
{{ end }}
```

If you followed the [Claude Code end-to-end tutorial](/getting-started/jira-claude-end-to-end/), this file will look familiar. The hooks and prompt template are nearly identical. The differences are in the tracker and agent configuration.

### Tracker: GitHub instead of Jira

`tracker.kind: github` uses the GitHub adapter. The project field takes `owner/repo` format, and `api_key: $SORTIE_GITHUB_TOKEN` is a single Bearer token, with no `email:token` format like Jira. State is managed through labels: when Sortie transitions an issue, it removes the old state label, adds the new one, and closes the issue if the target state is terminal. No Jira workflow configuration required.

### Agent: Copilot CLI in ACP mode

`agent.kind: agent-client-protocol` tells Sortie to launch whatever `agent.command` names, keep that process alive for the whole session, and send each turn to it. The kind has no default binary and no model or permission settings of its own, so the runtime and its options live in one string:

| Part of `agent.command` | Effect |
|---|---|
| `copilot` | The Copilot CLI binary, found on your `PATH` at session start. |
| `--acp` | Starts Copilot CLI in ACP mode, the protocol interface Sortie drives, instead of its interactive chat. |
| `--allow-all` | Approves every tool request. Without an approval switch, Copilot CLI asks before each tool call, Sortie refuses because an unattended run has nobody to answer, and the turn ends. |
| `--model gpt-4.1` | Selects the model. Replace it with your preferred model, or drop the switch to use your account's default. |

Where the Claude Code tutorial sets `permission_mode: bypassPermissions`, this route carries the same decision in the command. With `--allow-all`, Copilot CLI runs any tool the model picks, its shell included, with your user account's permissions, and nobody reviews the call first. Point this first run at a repository you can afford to lose, and put the agent in a hardened sandbox before you use this setup for real work. The [Copilot CLI reference](/reference/agent-client-protocol-copilot/#the-permission-posture) covers narrower postures.

`agent.max_turns: 3` caps the Sortie turns in a session, and `agent.turn_timeout_ms: 1800000` gives each turn 30 minutes.

### Authentication: one token, two jobs

`SORTIE_GITHUB_TOKEN` authenticates Sortie to the GitHub API. `GITHUB_TOKEN` (or `GH_TOKEN`, or `COPILOT_GITHUB_TOKEN`) authenticates Copilot CLI. They can be the same token when it is a fine-grained one.

Before it starts work on an issue, Sortie opens a short-lived session and sends one request through Copilot CLI. A missing or rejected credential stops the run there, with Copilot CLI's own message. See [credential verification](/reference/workflow-config/#credential-verification).

### Workspace and hooks

The hooks work the same way as in the Claude Code tutorial: `after_create` clones the repo, `before_run` switches to the issue's branch, creating it from `origin/main` on the first run, and `after_run` commits and pushes. For a detailed walkthrough of the hook lifecycle and environment variables, see the [hooks section in the Claude Code tutorial](/getting-started/jira-claude-end-to-end/#workspace-and-hooks).

### Prompt template

The template body is a Go `text/template` rendered per issue. It branches on first run, continuation, and retry. The `#{{ .issue.identifier }}` prefix uses the `#` convention because GitHub Issues are referenced as `#5`, not `PROJ-55`.

### Validate the configuration

Check for syntax errors before running:

```bash
sortie validate ./WORKFLOW.md
```

No output means no errors. Confirm with:

```bash
echo $?
```

This should print `0`.

### Run Sortie

Start Sortie:

```bash
sortie ./WORKFLOW.md
```

You should see output similar to this. Timestamps, IDs, and paths will differ, and some lines and fields are left out:

```
level=INFO msg="sortie starting" version=1.x.x workflow_path=/home/you/sortie-github-e2e/WORKFLOW.md server_addr=127.0.0.1:7678
level=INFO msg="database path resolved" db_path=/home/you/sortie-github-e2e/.sortie.db
level=INFO msg="sortie started"
level=INFO msg="http server listening" addr=127.0.0.1:7678 transport=http
No administrator exists. Create one with this link. It works once, and the next start replaces it.
http://127.0.0.1:7678/ui/setup#<setup-token>
level=INFO msg="tick completed" candidates=1 dispatched=1 ... running=1 retrying=0 ...
level=INFO msg="running hook" issue_id=5 issue_identifier=5 hook=after_create workspace=…/workspaces/5
level=INFO msg="running hook" issue_id=5 issue_identifier=5 hook=before_run workspace=…/workspaces/5
level=INFO msg="workspace prepared" issue_id=5 issue_identifier=5 workspace=…/workspaces/5
level=INFO msg="agent credential verified" issue_id=5 issue_identifier=5 duration_ms=…
level=INFO msg="agent session started" issue_id=5 issue_identifier=5 session_id=…
level=INFO msg="turn started" issue_id=5 issue_identifier=5 session_id=… turn_number=1 max_turns=3
```

`agent credential verified` means your GitHub credential works. The agent is now working, which typically takes 3 to 10 minutes.

### Create the administrator

The GitHub integration tutorial did not need the setup link. This one opens the dashboard, so use the link now, while the agent works. Your new directory has a new database, and it has no administrator yet.

Open the link from your terminal in a browser. Enter a name and a password of 15 to 256 characters, then select **Create administrator**. The dashboard opens, and the **Account** menu at the top shows your name. If the link does not work, see [how to get the setup link](/guides/set-up-sign-in/#get-the-setup-link).

### Watch the run finish

Leave Sortie running and go back to the terminal. When the agent finishes, you will see:

```
level=INFO msg="turn completed" issue_id=5 issue_identifier=5 session_id=… turn_number=1 max_turns=3
level=INFO msg="agent signaled status, exiting worker" issue_id=5 issue_identifier=5 session_id=… status=needs-human-review turns_completed=1
level=INFO msg="running hook" issue_id=5 issue_identifier=5 session_id=… hook=after_run workspace=…/workspaces/5
level=INFO msg="worker exiting" issue_id=5 issue_identifier=5 session_id=… exit_kind=normal turns_completed=1
level=INFO msg="handoff transition succeeded, releasing claim" issue_id=5 issue_identifier=5 session_id=… handoff_state=review target_state=review no_change_declared=false
level=INFO msg="tick completed" candidates=0 dispatched=0 ... running=0 retrying=0 ...
```

`agent signaled status` means the agent reported its work ready for review, so Sortie did not start another turn. Without that signal, you see more turns, up to three.

Here is the full lifecycle:

1. Sortie polled GitHub and found issue #5 with a `backlog` label.
2. `after_create` cloned the repository into `workspaces/5/`.
3. `before_run` created the branch `sortie/5` from `origin/main`.
4. Sortie verified the credential, then started Copilot CLI on the task.
5. The agent finished the work.
6. `after_run` committed the changes and pushed the branch.
7. Sortie removed the `backlog` label and added `review`, leaving the issue open for a human.
8. The next poll found nothing to do.

### Check the dashboard

Return to the browser tab. Keep `127.0.0.1` in the address, as in the link. [Overview](/reference/dashboard/#overview) lists issue `5` under **Ended today** with the ending "review". Its run, with turns, duration, and status, is on [History](/reference/dashboard/#history).

Press **Ctrl+C** in the terminal to stop Sortie.

### Verify the results

Now look at what the run left in the workspace, on the remote, and on GitHub.

### Check the workspace

Look at the git log in the workspace directory:

```bash
cd workspaces/5
git log --oneline -5
```

You should see the agent's commit at the top:

```
a1b2c3d (HEAD -> sortie/5, origin/sortie/5) sortie(5): automated changes
f4e5d6c (grafted, origin/main, origin/HEAD, main) Initial commit
```

Check what the agent produced:

```bash
git diff HEAD~1 --stat
```

This shows the files the agent created or modified.

### Check the remote branch

Back in any directory, verify the branch exists on your remote:

```bash
git ls-remote git@github.com:yourorg/yourrepo.git "refs/heads/sortie/5"
```

You should see a commit hash. The `sortie/5` branch is on GitHub, ready for a pull request.

### Check GitHub

Open the issue in the browser, or check from the command line:

```bash
gh issue view 5 --repo yourorg/yourrepo
```

The issue is still open, the `backlog` label is gone, and `review` is present. Closing it is your call after you read the branch.

If the label did not change, look for the error in the Sortie log and confirm that your token can write issues.

{{% /steps %}}

## What we built

We ran the complete Sortie lifecycle with Copilot CLI on GitHub Issues, entirely GitHub-native. One token authenticates both the tracker and the agent. Sortie polled GitHub, cloned the repository, launched Copilot CLI in ACP mode, let it write and test code, pushed the result to a branch, and moved the issue to review.

The same orchestration loop powers the [Claude Code end-to-end tutorial](/getting-started/jira-claude-end-to-end/) and the [Codex end-to-end tutorial](/getting-started/jira-codex-end-to-end/) with different agents and trackers. Sortie's adapter-agnostic design means swapping the agent is a config change. The prompt template, hooks, and overall flow carry over.

Where to go next:

- [Write a prompt template](/guides/write-prompt-template/): conditionals, iteration, and template functions for production prompts
- [WORKFLOW.md configuration reference](/reference/workflow-config/): every field, every default, every constraint
- [Monitor with Prometheus](/guides/monitor-with-prometheus/): token usage, session counts, and retry rates as time-series metrics
- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/): launch switches, credentials, permission posture, and limitations
- [GitHub adapter reference](/reference/adapter-github/): field mapping, state derivation, and rate limiting
- [Scale agents with SSH](/guides/scale-agents-with-ssh/): remote execution for production workloads
