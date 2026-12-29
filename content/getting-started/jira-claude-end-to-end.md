---
title: Run the Full Cycle with Claude Code
linkTitle: "Jira + Claude End-to-End"
description: "Tutorial: connect Sortie to Jira and Claude Code, clone a repo, let the agent write code, push to a branch, and watch the issue move to In Review."
author: Sortie AI
date: 2026-03-23
weight: 50
---
In this tutorial, we will wire Sortie to a real coding agent. By the end, you will have watched Sortie pick up a Jira issue, clone your repository, launch Claude Code, let it write and commit code, push the result to a branch, and transition the issue to In Review. Hands off.

The Jira integration tutorial proved that Sortie can talk to your tracker. This tutorial completes the Claude Code automation setup with three new pieces: a real agent, workspace hooks for git operations, and a prompt template that guides the agent through the task.

> **Jira Server and Data Center:** This tutorial uses Jira Cloud. If you are connecting to a self-hosted Jira Server or Data Center instance, see the [Jira adapter reference](/reference/adapter-jira/#api_version) for the `api_version: "2"` field and Server / Data Center configuration before continuing.

## Prerequisites

- [Jira integration tutorial](/getting-started/jira-integration/) completed: Sortie connects to your Jira project, and the environment variables `SORTIE_JIRA_ENDPOINT` and `SORTIE_JIRA_API_KEY` are set
- Claude Code installed on your machine:

    ```bash
    claude --version
    ```

    You should see a version string like `1.x.x`. If the command is not found, follow the [Claude Code installation guide](https://docs.anthropic.com/en/docs/claude-code/overview).

- `ANTHROPIC_API_KEY` set in your environment:

    ```bash
    export ANTHROPIC_API_KEY="sk-ant-..."
    ```

- A git repository on GitHub or GitLab that you can push to
- SSH key or HTTPS token configured for `git push` from your machine. Test it:

    ```bash
    git ls-remote git@github.com:yourorg/yourrepo.git HEAD
    ```

    You should see a commit hash. If you get a permission error, fix your SSH or token setup before continuing.

{{% steps %}}

### Create a Jira issue

Open your Jira project and create an issue that a coding agent can complete without human judgment. We need a task with a clear, verifiable outcome.

Create the issue with these details:

- **Summary:** Create a health check endpoint
- **Description:**

    > Add a `/healthz` endpoint to the project that returns HTTP 200 with the JSON body `{"status": "ok"}`. Create the file `healthz.go` (or the equivalent for the project's language) with a handler function and register the route. Include a basic test.

- **Status:** To Do
- **Label:** `agent-ready`

Write down the issue identifier (e.g., `PROJ-55`). We will see it in the logs later.

The description matters. A real agent reads it as its primary instruction. Vague descriptions like "improve the API" produce vague results. Concrete, verifiable tasks (add a file, fix a specific bug, write a test) work best.

### Set up the project directory

Create a directory for this tutorial. We will keep it separate from the Jira integration work:

```bash
mkdir sortie-e2e && cd sortie-e2e
```

### Write the workflow file

Create `WORKFLOW.md` with the full configuration. Replace `PROJ` with your Jira project key and the git clone URL with your repository:

```jinja {filename="WORKFLOW.md",hl_lines=[17,"19-21","25-29",33,"39-42"]}
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PROJ
  query_filter: "labels = 'agent-ready'"
  active_states:
    - To Do
  handoff_state: In Review
  terminal_states:
    - Done

polling:
  interval_ms: 30000

workspace:
  root: ./workspaces

hooks:
  after_create: |
    git clone --depth 1 --no-single-branch git@github.com:yourorg/yourrepo.git .
  before_run: |
    git fetch origin main
    git checkout -B "sortie/${SORTIE_ISSUE_IDENTIFIER}" origin/main
  after_run: |
    git add -A
    git diff --cached --quiet || \
      git commit -m "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes"
    git push origin "sortie/${SORTIE_ISSUE_IDENTIFIER}" --force-with-lease
  timeout_ms: 120000

agent:
  kind: claude-code
  command: claude
  max_turns: 3
  turn_timeout_ms: 1800000
  max_concurrent_agents: 1

claude-code:
  permission_mode: bypassPermissions
  model: claude-sonnet-4-5
  max_turns: 30
---

You are a senior engineer working in this repository.

## Task

**{{ .issue.identifier }}**: {{ .issue.title }}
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

This is a lot of configuration in one file. Let's walk through the new pieces, the parts that were not in the Jira integration tutorial.

> [!WARNING]
> The `tracker` section is the one you already validated, so `In Review` should exist in your workflow and be reachable from `To Do`. If you changed projects since then, check **Project settings → Workflows** again. A handoff target that Jira cannot reach leaves the issue where it is and Sortie retries the transition on every poll cycle.

### Workspace and hooks

`workspace.root: ./workspaces` tells Sortie to create per-issue workspace directories under `./workspaces/` relative to your `WORKFLOW.md`. Each issue gets its own subdirectory named after the issue identifier (e.g., `workspaces/PROJ-55/`).

Three hooks automate git operations at different lifecycle points:

**`after_create`** runs once, when the workspace directory is first created. We clone the repository into it. The `.` at the end of `git clone` tells git to clone into the current directory, which is the workspace. `--depth 1` fetches only the latest commit of each branch for speed. `--no-single-branch` makes git track every branch, not only `main`. Without it, git rejects the second push from the same workspace.

**`before_run`** runs before every agent attempt. It fetches the latest code from `main` and creates (or resets) a branch named `sortie/PROJ-55`. On the first run, this creates the branch. On a retry, it resets the branch to a clean state.

**`after_run`** runs after every agent attempt. It stages all changes, commits them if there are any, and pushes the branch. `--force-with-lease` is safe for automation: it pushes only if nobody else modified the remote branch.

Hooks receive environment variables from the orchestrator. This workflow only needs `SORTIE_ISSUE_IDENTIFIER`, to name the branch, but every hook also gets `SORTIE_ISSUE_ID`, `SORTIE_WORKSPACE`, and `SORTIE_ATTEMPT`. See the [environment variable reference](/reference/environment/#hook-subprocess-environment) for the complete set, including the SSH-only variable that appears when a workflow uses [SSH worker mode](/guides/scale-agents-with-ssh/).

`timeout_ms: 120000` gives hooks two minutes to finish. The default is 60 seconds, but cloning a large repository can take longer.

### Agent configuration

Two sections control the agent, and they have different scopes:

The **`agent`** section configures the orchestrator's scheduling behavior:

- `kind: claude-code`: use the Claude Code adapter.
- `command: claude`: the CLI binary to launch.
- `max_turns: 3`: Sortie runs up to three turns per session. After each turn, Sortie re-checks the issue state in Jira. If the issue moved to a terminal state, the session ends. We use a small number here because this is a tutorial.
- `turn_timeout_ms: 1800000`: each turn has a 30-minute timeout.
- `max_concurrent_agents: 1`: one agent at a time. We have one issue, so this is fine.

The **`claude-code`** section is a pass-through to the Claude Code CLI:

- `permission_mode: bypassPermissions`: auto-approve all tool calls. This is the value to use for unattended operation, and the only one Sortie accepts. Leaving the field out does not make the session interactive: the adapter falls back to the deprecated `--dangerously-skip-permissions`, which bypasses the same checks. Every other mode, `default` included, can stop and prompt, and an unattended run has nobody to answer, so Sortie refuses it before the run starts rather than letting the session reach the prompt.
- `model: claude-sonnet-4-5`: the model Claude Code uses. `model` is a pass-through string Sortie forwards to the CLI without checking it, so replace this with whatever model identifier your Claude Code installation currently supports.
- `max_turns: 30`: Claude Code's internal turn budget. This is how many steps Claude Code takes *within a single Sortie turn*. The agent might read files, write code, run tests, and fix errors. Each step counts as one Claude Code turn.

The distinction matters: `agent.max_turns` is how many times Sortie invokes the agent. `claude-code.max_turns` is how many internal steps the agent takes per invocation. Three Sortie turns with 30 internal turns each gives the agent up to 90 total steps to complete the task.

### Prompt template

The body after the closing `---` is a Go `text/template` rendered per issue. Template variables like `{{ .issue.identifier }}` are filled with data from Jira.

The prompt branches on three conditions:

- **First run** (`not .run.is_continuation`): tells the agent to read the codebase first, then implement.
- **Continuation** (`.run.is_continuation`): the agent is resuming in the same session. It should check workspace state and continue.
- **Retry** (`.attempt` is nonzero and not a continuation): a previous attempt failed. The agent should diagnose before acting.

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

You should see output similar to this (timestamps and IDs will differ, and the `tick completed` lines carry more fields than shown here):

```
level=INFO msg="sortie starting" version=0.x.x workflow_path=/home/you/sortie-e2e/WORKFLOW.md
level=INFO msg="database path resolved" db_path=/home/you/sortie-e2e/.sortie.db
level=INFO msg="http server listening" addr=127.0.0.1:7678
level=INFO msg="sortie started"
level=INFO msg="tick completed" candidates=1 dispatched=1 ... running=1 retrying=0 ...
level=INFO msg="running hook" issue_id=10042 issue_identifier=PROJ-55 hook=after_create workspace=…/workspaces/PROJ-55
level=INFO msg="running hook" issue_id=10042 issue_identifier=PROJ-55 hook=before_run workspace=…/workspaces/PROJ-55
level=INFO msg="workspace prepared" issue_id=10042 issue_identifier=PROJ-55 workspace=…/workspaces/PROJ-55
level=INFO msg="agent credential verified" issue_id=10042 issue_identifier=PROJ-55 duration_ms=…
level=INFO msg="agent session started" issue_id=10042 issue_identifier=PROJ-55 session_id=…
level=INFO msg="turn started" issue_id=10042 issue_identifier=PROJ-55 turn_number=1 max_turns=3
```

The agent is now working. This is the part where you wait. A real agent session typically takes 5–15 minutes depending on the task complexity, the model, and your internet connection. The agent reads files, writes code, runs commands, and fixes errors. Each action appears as events in the log at `debug` level.

When the agent finishes a turn, you will see:

```
level=INFO msg="turn completed" issue_id=10042 issue_identifier=PROJ-55 turn_number=1 max_turns=3
level=INFO msg="running hook" issue_id=10042 issue_identifier=PROJ-55 hook=after_run workspace=…/workspaces/PROJ-55
level=INFO msg="worker exiting" issue_id=10042 issue_identifier=PROJ-55 exit_kind=normal turns_completed=1
level=INFO msg="handoff transition succeeded, releasing claim" issue_id=10042 issue_identifier=PROJ-55 handoff_state="In Review"
level=INFO msg="tick completed" candidates=0 dispatched=0 ... running=0 retrying=0 ...
```

Here is the full lifecycle, step by step:

1. Sortie polled Jira and found `PROJ-55` in "To Do" with the `agent-ready` label.
2. `after_create` cloned the repository into `workspaces/PROJ-55/`.
3. `before_run` created the branch `sortie/PROJ-55` from `origin/main`.
4. Claude Code started a session and worked on the task.
5. The agent completed the turn and exited.
6. `after_run` committed the changes and pushed the branch.
7. Sortie transitioned the Jira issue from "To Do" to "In Review."
8. The next poll found zero candidates and went idle.

Press **Ctrl+C** to stop Sortie.

### Verify the results

Three things should be visible now: the code in the workspace, the branch in your remote, and the issue state in Jira.

### Check the workspace

Look at the git log in the workspace directory:

```bash
cd workspaces/PROJ-55
git log --oneline -5
```

You should see the agent's commit at the top:

```
a1b2c3d sortie(PROJ-55): automated changes
f4e5d6c (origin/main) Initial commit
```

Check what the agent produced:

```bash
git diff HEAD~1 --stat
```

This shows the files the agent created or modified.

### Check the remote branch

Back in any directory, verify the branch exists on your remote:

```bash
git ls-remote git@github.com:yourorg/yourrepo.git "refs/heads/sortie/PROJ-55"
```

You should see a commit hash. Open your repository on GitHub or GitLab. The `sortie/PROJ-55` branch is there, ready for a pull request.

### Check Jira

Open the issue in your browser. The status should read "In Review." If you use a board view, the card has moved to the In Review column. The issue stays open, waiting for you to read the branch and decide what happens next.

If the status did not change and you see a handoff warning in the logs, the Jira workflow does not allow a direct transition from "To Do" to "In Review." Check the [Jira integration tutorial](/getting-started/jira-integration/#verify-in-jira) troubleshooting section for how to resolve this.

### Check the dashboard

Open `http://127.0.0.1:7678/` in a browser. Sortie serves the dashboard there by default, with no configuration required, and the address opens [Overview](/reference/dashboard/#overview). You will see:

- **Ended today** lists `PROJ-55` with the ending "In Review" and the time of the handoff.
- **History**, in the side rail, lists the finished run under `PROJ-55` with its status, turns, duration, and tokens. See [History](/reference/dashboard/#history).

The dashboard updates by itself while Sortie works, which helps during longer runs when you want to monitor multiple agents. For this tutorial with a single issue, the logs tell the same story.

{{% /steps %}}

## What we built

We ran the complete Sortie lifecycle with a real agent:

- **Poll**: Sortie watched Jira for issues matching the `agent-ready` label.
- **Clone**: The `after_create` hook cloned the repository into a per-issue workspace.
- **Branch**: The `before_run` hook created a clean feature branch.
- **Code**: Claude Code read the codebase, wrote an implementation, and ran tests.
- **Push**: The `after_run` hook committed and pushed the changes.
- **Handoff**: Sortie transitioned the Jira issue to In Review.

This is the same loop that runs in production. Increase `agent.max_turns` and `max_concurrent_agents`, point at more issues, and Sortie scales the pattern across your backlog. Swapping the agent is a config change. The same hooks, prompt template, and orchestration flow work with any supported adapter. To see this loop with a different agent, try the [Codex tutorial](/getting-started/jira-codex-end-to-end/) or the [Copilot CLI tutorial](/getting-started/github-copilot-end-to-end/).

Where to go next:

- [Write a prompt template](/guides/write-prompt-template/): use conditionals, iteration, and template functions to build production prompts
- [WORKFLOW.md configuration reference](/reference/workflow-config/): every field, every default, every constraint
- [Monitor with logs](/guides/monitor-with-logs/): understand the structured log output during long-running sessions
- [Monitor with Prometheus](/guides/monitor-with-prometheus/): collect token usage, session counts, and retry rates as time-series metrics
- [Use sub-agents with Sortie](/guides/use-subagents-with-sortie/): delegate work to specialized agents within a session
- [Claude Code adapter reference](/reference/adapter-claude-code/): CLI flags, event stream, and pass-through configuration
