---
title: "How to Orchestrate Agents Across Multiple Repositories"
linkTitle: "Multi-Repo Orchestration"
description: "Run one Sortie per repo for cross-service features: per-repo git hooks, tracker filters for subtasks, and parent-issue coordination via blockers."
author: Sortie AI
date: 2026-03-30
weight: 90
url: /guides/orchestrate-across-repositories/
---
Run separate Sortie instances per repository so that cross-service features (frontend, backend, data layer) are handled in parallel, each agent working in the correct codebase, coordinated through your issue tracker.

## Prerequisites

- Sortie installed and on your `PATH` ([installation guide](/getting-started/installation/))
- Multiple workflows already working ([run multiple workflows](/guides/run-multiple-workflows/))
- Workspace hooks configured ([set up workspace hooks](/guides/setup-workspace-hooks/))
- A connected tracker: [GitHub Issues](/guides/connect-to-github/) or [Jira Cloud](/guides/connect-to-jira/)
- A cross-service feature decomposed into per-repo subtasks in your tracker
- `curl` and `jq`, to query the API

{{% steps %}}

### The pattern

One Sortie process per repository. One `WORKFLOW.md` per repository. Subtasks in the tracker link each piece of work to the right instance.

```
~/workspace/
├── frontend/
│   └── WORKFLOW.md   # tracker.query_filter scopes to frontend subtasks
├── backend-api/
│   └── WORKFLOW.md   # tracker.query_filter scopes to backend subtasks
├── data-service/
│   └── WORKFLOW.md   # tracker.query_filter scopes to data-service subtasks
└── start-all.sh      # launches all instances
```

Each instance polls its own filtered set of issues and clones its own repository. No instance knows the others exist, so the tracker coordinates them.

For what each instance needs of its own, and how concurrency adds up, see [run multiple workflows](/guides/run-multiple-workflows/).

### Set up the tracker

Make each instance pick up only the subtasks of its repository. Set `handoff_state` too, so that a finished subtask waits for review instead of being dispatched again.

#### Jira with subtasks

Create a parent story or epic, then subtasks per repo. Label each subtask with its target repository:

- Parent: `PLATFORM-100: Add HubSpot marketplace install flow`
- Subtask: `PLATFORM-101: Data proxy, raw code exchange` (label: `repo:data-proxy`)
- Subtask: `PLATFORM-102: Backend, forward marketplace params` (label: `repo:backend`)
- Subtask: `PLATFORM-103: Frontend, marketplace install button` (label: `repo:frontend`)

Each Sortie instance filters by its repo's label:

```yaml
# frontend/WORKFLOW.md
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PLATFORM
  query_filter: 'labels = "repo:frontend"'
  active_states: [To Do, In Progress]
  handoff_state: Human Review
  terminal_states: [Done]
```

See [connect to Jira](/guides/connect-to-jira/) for full JQL filter syntax.

#### GitHub Issues with labels

Two approaches depending on how your team tracks work.

**Centralized tracking**: all subtasks live in a single orchestration repo (or a monorepo). Each issue gets a component label. Every Sortie instance points at the same repo but filters by label:

```yaml
# frontend/WORKFLOW.md
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: acme-corp/platform-tasks
  query_filter: "label:component:frontend"
  active_states: [todo, in-progress]
  handoff_state: review
  terminal_states: [done]
```

**Distributed tracking**: each repository has its own issues. Each Sortie instance points at its own repo:

```yaml
# frontend/WORKFLOW.md
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: acme-corp/frontend
  active_states: [todo, in-progress]
  handoff_state: review
  terminal_states: [done]
```

Centralized tracking is easier to oversee: one backlog, one board. Distributed tracking is simpler per-instance but requires switching between repos to see the full picture. Pick the model your team already uses. See [connect to GitHub](/guides/connect-to-github/) for label and search syntax details.

### Configure per-repo hooks

Each repository needs its own clone and branch setup. These hooks build on [single-workflow hooks](/guides/setup-workspace-hooks/).

**frontend/WORKFLOW.md:**

```yaml
workspace:
  root: ~/workspace/frontend

hooks:
  after_create: |
    git clone git@github.com:acme-corp/frontend.git .
    npm ci
  before_run: |
    git fetch origin main
    git checkout "sortie/$SORTIE_ISSUE_IDENTIFIER" 2>/dev/null || git checkout -b "sortie/$SORTIE_ISSUE_IDENTIFIER" origin/main
    git rebase origin/main || git rebase --abort
    npm ci
```

`after_create` runs once when the workspace directory is first created. The `.` clones into the current directory (the workspace). `npm ci` installs dependencies so the agent can run tests immediately.

`before_run` runs before every agent attempt. It switches to the branch of the issue, creating it on the first attempt, and rebases it on the latest `main`. If the rebase hits conflicts, `--abort` rolls back and the agent works on the branch as it was. The `npm ci` after rebase picks up any dependency changes that landed on `main` since the last run.

**backend-api/WORKFLOW.md:**

```yaml
workspace:
  root: ~/workspace/backend-api

hooks:
  after_create: |
    git clone git@github.com:acme-corp/backend-api.git .
  before_run: |
    git fetch origin main
    git checkout "sortie/$SORTIE_ISSUE_IDENTIFIER" 2>/dev/null || git checkout -b "sortie/$SORTIE_ISSUE_IDENTIFIER" origin/main
    git rebase origin/main || git rebase --abort
  after_run: |
    git add -A
    git diff --cached --quiet || git commit -m "sortie: $SORTIE_ISSUE_IDENTIFIER"
    git push -u origin sortie/$SORTIE_ISSUE_IDENTIFIER --force-with-lease
```

The `after_run` hook commits and pushes after each agent run, whether or not the agent remembered to. `--force-with-lease` refuses to overwrite remote commits that the workspace has not seen. The commit needs `user.name` and `user.email` in the Git configuration of the account that runs Sortie. Leave the hook out if the agent handles Git itself.

Sortie sets `SORTIE_ISSUE_IDENTIFIER` for every hook, so each issue gets its own branch, such as `sortie/PLATFORM-102` with Jira or `sortie/47` with GitHub.

If cloning large repositories is slow, increase the hook timeout from the default 60 seconds:

```yaml
hooks:
  timeout_ms: 180000
  after_create: |
    git clone --depth 1 --no-single-branch git@github.com:acme-corp/data-service.git .
```

### Wire the prompt to the subtask

Each workflow's prompt template should tell the agent which repository it's in and what constraints apply. Here is a complete frontend example. Give the other workflow files their own `server.port`, such as `8642` for the backend and `8643` for the data service.

```jinja
---
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: acme-corp/platform-tasks
  query_filter: "label:component:frontend"
  active_states: [todo, in-progress]
  handoff_state: review
  terminal_states: [done]

agent:
  kind: claude-code
  command: claude
  max_turns: 5

workspace:
  root: ~/workspace/frontend

hooks:
  after_create: |
    git clone git@github.com:acme-corp/frontend.git .
    npm ci
  before_run: |
    git fetch origin main
    git checkout "sortie/$SORTIE_ISSUE_IDENTIFIER" 2>/dev/null || git checkout -b "sortie/$SORTIE_ISSUE_IDENTIFIER" origin/main
    git rebase origin/main || git rebase --abort
    npm ci

server:
  port: 8641
---

You are a senior engineer working on the **frontend** repository.

## Task

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ .issue.description }}

## Repository context

This is a Next.js application. Key directories:
- `src/pages/`: page routes
- `src/components/`: shared components
- `src/lib/`: API clients and utilities

## Constraints

- Do not modify files outside the `src/` directory.
- Run `npm test` before considering the task complete.
- If you need changes in another repository (backend, data service),
  note them in a comment on the issue but do not attempt cross-repo changes.
```

That last constraint matters. Each agent works in one repo. Cross-repo coordination happens through the tracker (comments, linked issues, blocker states), not through the agent reaching into other codebases.

{{% /steps %}}

## Launch all instances

Create `start-all.sh` in your `~/workspace/` directory:

```bash
#!/bin/bash
set -euo pipefail

BASE=~/workspace

echo "Starting Sortie instances..."

sortie "$BASE/frontend/WORKFLOW.md" 2>>"$BASE/frontend/sortie.log" &
echo "  frontend (PID $!)"

sortie "$BASE/backend-api/WORKFLOW.md" 2>>"$BASE/backend-api/sortie.log" &
echo "  backend-api (PID $!)"

sortie "$BASE/data-service/WORKFLOW.md" 2>>"$BASE/data-service/sortie.log" &
echo "  data-service (PID $!)"

echo "Logs in $BASE/*/sortie.log"
```

```bash
chmod +x ~/workspace/start-all.sh
~/workspace/start-all.sh
```

The script reports each process it launched, not whether it stayed up. Check that all are running:

```bash
pgrep -af 'sortie .*WORKFLOW\.md'
```

To stop them all:

```bash
pkill -f 'sortie .*/workspace/.*WORKFLOW\.md$'
```

For production, use one service per repository, as in [the systemd pattern](/guides/run-multiple-workflows/#production-pattern-systemd).

## Set up sign-in and tokens

Each new instance needs its own administrator. The script sends the logs to files, so print each setup link yourself:

```bash
for repo in frontend backend-api data-service; do
  sortie admin setup-link ~/workspace/$repo/WORKFLOW.md
done
```

Open each link and [create the administrator](/guides/set-up-sign-in/#create-the-administrator). Signing in to one dashboard does not sign you in to another, although they share a host name.

To read all instances from a script, you need a token with the role `viewer` from each. [Create a token](/guides/create-api-tokens/#create-a-token) per instance:

```bash
for repo in frontend backend-api data-service; do
  workflow=~/workspace/$repo/WORKFLOW.md
  sortie admin service-account create --role viewer status "$workflow"
  (umask 077; sortie admin token create --name main status "$workflow" > ~/workspace/$repo/sortie-token)
done
```

The token files sit beside the workflow files and outside the per-issue workspaces.

## Manage deployment order

Sortie dispatches work as soon as subtasks appear in active states. If your feature has deployment dependencies (backend must deploy before frontend), control the order in the tracker.

Three approaches:

- **Create subtasks in dependency order.** Only move downstream subtasks to an active state after their dependencies finish. The simplest option if a human manages the board.
- **Use blocker links.** Sortie holds an issue while a Jira "is blocked by" link or a GitHub issue dependency points to an issue that is not in a terminal state. A GitHub sub-issue relation alone holds nothing.
- **Use states as gates.** Keep downstream subtasks in a non-active state (like "blocked" or "waiting") until upstream work is merged. Move them to an active state to trigger dispatch.

The blocker approach is the most automated: link `PLATFORM-103` (frontend) as blocked by `PLATFORM-102` (backend), and Sortie holds the frontend subtask until the backend subtask reaches a terminal state. A subtask that waits in the handoff state still blocks. Use the same state names in every workflow file, because each instance judges a blocker by its own `terminal_states`.

## Monitor all instances

With the tokens in place, ask each port for its counts, using the token of that instance:

```bash
for instance in frontend:8641 backend-api:8642 data-service:8643; do
  repo=${instance%:*} port=${instance#*:}
  echo "=== $repo ==="
  printf 'Authorization: Bearer %s\n' "$(cat ~/workspace/$repo/sortie-token)" |
      curl --fail-with-body -sS -H @- "http://127.0.0.1:$port/api/v1/state" | jq '.error // (.counts)'
done
```

To see runs, tokens, and cost of all instances in one place, [aggregate their metrics](/guides/aggregate-metrics-across-instances/).

Follow all logs at once while you set things up:

```bash
tail -f ~/workspace/*/sortie.log
```
