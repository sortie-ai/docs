---
title: Quick Start
description: "End-to-end tutorial: poll for issues, spin up workspaces, and run autonomous coding agent sessions locally. No Jira or external APIs required."
author: Sortie AI
date: 2026-03-23
weight: 20
---
In this tutorial, we will run Sortie (an autonomous coding agent orchestrator) end-to-end on your machine. By the end, you will have watched Sortie poll for issues, create workspaces, run mock agent sessions, and record the results, all without a tracker account.

## Prerequisites

- Sortie installed and on your `PATH` ([installation guide](/getting-started/installation/))

Confirm Sortie is ready:

```bash
sortie --version
```

You should see output like:

```
sortie 1.x.x (commit: xxxxxxx, built: yyyy-mm-ddThh:mm:ssZ, go1.26.x, linux/amd64)
```

{{% steps %}}

### Set up a project directory

Create a fresh directory for this tutorial:

```bash
mkdir sortie-demo && cd sortie-demo
```

We will create two files here: an issues file and a workflow file.

### Create an issues file

Create a file called `issues.json` with two sample issues:

```json {filename="issues.json"}
[
  {
    "id": "1",
    "identifier": "DEMO-1",
    "title": "Add input validation to signup form",
    "description": "The signup form accepts empty email addresses. Add validation before submission.",
    "state": "To Do",
    "priority": 1
  },
  {
    "id": "2",
    "identifier": "DEMO-2",
    "title": "Fix off-by-one error in pagination",
    "description": "Page 2 repeats the last item from page 1. The offset calculation is wrong.",
    "state": "To Do",
    "priority": 2
  }
]
```

This is the same shape Sortie gets from a real tracker like Jira. The file
adapter reads it directly, so we can skip all API setup for now.

### Create a workflow file

Create `WORKFLOW.md` in the same directory:

```markdown {filename="WORKFLOW.md",hl_lines=[3,13,14,22]}
---
tracker:
  kind: file
  project: DEMO
  active_states:
    - "To Do"
  handoff_state: "Done"

file:
  path: ./issues.json

agent:
  kind: mock
  max_turns: 2

polling:
  interval_ms: 5000
---

Fix the following issue.

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ .issue.description }}
```

This single file drives everything Sortie does. The YAML front matter between
the `---` fences configures the tracker, agent, and polling interval. The
Markdown body below is a prompt template. Sortie renders it once per issue
and sends it to the agent.

Notice a few things:

- `tracker.kind: file` tells Sortie to read issues from a local JSON file
  instead of calling an API. Start Sortie in this directory, because it reads a relative `file.path` from the directory you start it in.
- `agent.kind: mock` uses a built-in mock agent that simulates work without
  changing any files.
- `max_turns: 2` limits each agent session to two turns.
- `{{ .issue.identifier }}` and friends are Go template variables that Sortie
  fills in with data from each issue.

### Run Sortie

Start Sortie and point it at the workflow file:

```bash
sortie ./WORKFLOW.md
```

You should see output like this. Timestamps, many fields, and some lines are left out, and the lines for the two issues can arrive in a different order.

```text {hl_lines=["5-6",8,"18-19",20]}
level=INFO msg="sortie starting" version=1.x.x workflow_path=/home/you/sortie-demo/WORKFLOW.md server_addr=127.0.0.1:7678
level=INFO msg="database path resolved" db_path=/home/you/sortie-demo/.sortie.db
level=INFO msg="sortie started"
level=INFO msg="http server listening" addr=127.0.0.1:7678 transport=http
No administrator exists. Create one with this link. It works once, and the next start replaces it.
http://127.0.0.1:7678/ui/setup#<setup-token>
level=INFO msg="issue dispatched" issue_id=1 issue_identifier=DEMO-1 agent_kind=mock ...
level=INFO msg="tick completed" candidates=2 dispatched=2 ... running=2 retrying=0 ...
level=INFO msg="workspace prepared" issue_id=1 issue_identifier=DEMO-1 workspace=…/DEMO-1
level=INFO msg="agent credential verified" issue_id=1 issue_identifier=DEMO-1 duration_ms=…
level=INFO msg="agent session started" issue_id=1 issue_identifier=DEMO-1 session_id=mock-session-001
level=INFO msg="no tool execution channel for this session, withholding tool advertisement" issue_id=1 issue_identifier=DEMO-1 session_id=mock-session-001 agent_kind=mock
level=INFO msg="turn started" issue_id=1 issue_identifier=DEMO-1 ... turn_number=1 max_turns=2
level=INFO msg="turn completed" issue_id=1 issue_identifier=DEMO-1 ... turn_number=1 max_turns=2
level=INFO msg="turn started" issue_id=1 issue_identifier=DEMO-1 ... turn_number=2 max_turns=2
level=INFO msg="turn completed" issue_id=1 issue_identifier=DEMO-1 ... turn_number=2 max_turns=2
level=INFO msg="worker exiting" issue_id=1 issue_identifier=DEMO-1 ... exit_kind=normal turns_completed=2
level=INFO msg="handoff transition succeeded, releasing claim" issue_id=1 issue_identifier=DEMO-1 ... handoff_state=Done ...
level=INFO msg="handoff transition succeeded, releasing claim" issue_id=2 issue_identifier=DEMO-2 ... handoff_state=Done ...
level=INFO msg="tick completed" candidates=0 dispatched=0 ... running=0 retrying=0 ...
```

The link under `No administrator exists` creates the account that signs you in to the web dashboard and the API. This tutorial uses neither, and Sortie processes issues without it, so leave the link alone.

Let's walk through what happened:

1. Sortie loaded `WORKFLOW.md` and read `issues.json`. It found two issues in
   the "To Do" state: `DEMO-1` and `DEMO-2`.
2. For each issue, it created a workspace directory and started a mock agent
   session. The `no tool execution channel` line is the mock agent being
   honest, not an error: it launches no process, so Sortie's own agent tools
   cannot reach it and the first-turn prompt does not offer them. The line
   disappears once you swap in a real coding agent.
3. The mock agent ran two turns per issue (the `max_turns` we set).
4. After both turns completed, Sortie transitioned each issue to "Done" (the
   `handoff_state` from our config).
5. On the next poll cycle, Sortie found zero candidates and went idle.

Notice the second `tick completed` line shows `candidates=0`: there is
nothing left to process. Press **Ctrl+C** to stop Sortie.

### Check the results

Sortie persists all run history in a local SQLite database. Look at your
project directory:

```bash
ls -a
```

You should see:

```
.  ..  .sortie  .sortie.db  .sortie.db.price-table-shared.json  issues.json  WORKFLOW.md
```

The `.sortie.db` file is the database, with session metadata, turn history, and metrics for every run. The `.sortie` directory holds small files that Sortie keeps beside the database. The `.sortie.db.price-table-shared.json` file is a [price list that Sortie downloads](/reference/workflow-config/#runtime-download), so it is missing if the download did not succeed.

Open `issues.json` again and notice that it is unchanged. The file tracker
holds each transition in memory for the life of the process rather than
rewriting the fixture, so both issues still read `"state": "To Do"` on disk and
the next `sortie ./WORKFLOW.md` runs the same demo again.

{{% /steps %}}

## What we built

We ran the full Sortie lifecycle without any external services:

- **Poll**: Sortie watched `issues.json` for issues in the "To Do" state.
- **Dispatch**: Each matching issue got its own workspace and agent session.
- **Execute**: The mock agent ran two turns per issue.
- **Handoff**: Sortie transitioned completed issues to "Done."
- **Persist**: Run results were recorded in `.sortie.db`.

The mock agent doesn't modify code, but the lifecycle is identical to a real
agent session. In production, you would swap `mock` for `claude-code` and
`file` for `jira` or `github`. The orchestration works the same way. Sortie automates the scheduling, not the quality of the agent's output, so first check in a manual terminal session that your agent handles your issues well.

## Next steps

- [Connect a Jira tracker](/getting-started/jira-integration/) or [GitHub Issues](/getting-started/github-integration/) to pull real issues
- [Run with Claude Code](/getting-started/jira-claude-end-to-end/) as the agent for automated code changes
- [Run with Codex](/getting-started/jira-codex-end-to-end/) as the agent for automated code changes with the OpenAI stack
- [Workflow file reference](/reference/workflow-config/) for all configuration options, template variables, and hook lifecycle
- [Troubleshoot common failures](/guides/troubleshoot-common-failures/) if something goes wrong
