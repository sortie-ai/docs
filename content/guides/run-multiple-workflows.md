---
title: "How to Run Multiple Workflows"
linkTitle: "Run Multiple Workflows"
description: "Run separate Sortie processes for different projects, teams, or issue types using isolated workflow files, databases, and workspace roots."
author: Sortie AI
date: 2026-03-28
weight: 80
url: /guides/run-multiple-workflows/
---
Run independent Sortie instances, each with its own tracker, agent config, and database, so you can orchestrate multiple projects or teams from a single machine.

## Prerequisites

- A working Sortie setup ([quick start](/getting-started/quick-start/))
- At least one `WORKFLOW.md` you've already tested
- `curl` and `jq`, to query the API

## Why multiple workflows

Different projects need different configurations. Your billing team tracks issues in one Jira project with a small budget. Your platform team pulls from a different project, runs a different prompt, and allows 6 concurrent agents. A single `WORKFLOW.md` can't express both.

Sortie accepts exactly one workflow file per process. To run multiple workflows, run multiple Sortie processes. Each process polls and dispatches on its own, and has its own database, administrator, users, and API tokens. If you're wondering why Sortie works this way rather than accepting multiple workflow flags, the [orchestration concepts](/concepts/orchestration/#why-one-process-per-workflow-file) document explains the design reasoning.

## Name your workflow files

The default filename is `WORKFLOW.md`, but Sortie accepts any path. When you run multiple instances, give each file a descriptive name. The [dashboard](/reference/dashboard/) displays the base filename on [Health](/reference/dashboard/#health) and in the **Workflow** line of each session. If every file is called `WORKFLOW.md`, you can't tell which session belongs to which project.

Create a directory per workflow with a named file:

```bash
mkdir -p ~/sortie/{billing,platform}
touch ~/sortie/billing/billing.WORKFLOW.md
touch ~/sortie/platform/platform.WORKFLOW.md
```

The resulting layout:

```
~/sortie/
├── billing/
│   └── billing.WORKFLOW.md
└── platform/
    └── platform.WORKFLOW.md
```

## Configure each workflow

Each workflow file sets its own tracker, workspace root, database, and server port. Give each one its own database, `workspace.root`, and `server.port`. The port defaults to `7678`.

**billing/billing.WORKFLOW.md:**

```yaml
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: BILLING
  active_states:
    - "To Do"
    - "In Progress"
  handoff_state: "Human Review"

agent:
  kind: claude-code
  command: claude
  max_concurrent_agents: 2
  max_turns: 3

workspace:
  root: ~/workspace/billing

server:
  port: 8642

polling:
  interval_ms: 30000
---

Fix the following issue.

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ .issue.description }}
```

**platform/platform.WORKFLOW.md:**

```yaml
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PLATFORM
  active_states:
    - "To Do"
    - "In Progress"
  handoff_state: "Human Review"

agent:
  kind: claude-code
  command: claude
  max_concurrent_agents: 6
  max_turns: 5

workspace:
  root: ~/workspace/platform

server:
  port: 8643

polling:
  interval_ms: 30000
---

Fix the following issue.

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ .issue.description }}
```

The dashboard shows `billing.WORKFLOW.md` and `platform.WORKFLOW.md` on Health and in each session's Workflow line.

Neither file sets `db_path`, so each database is `.sortie.db` beside its workflow file. Two workflow files in one directory would share it, and the second Sortie would not start. To name the file yourself, set:

```yaml
db_path: /var/lib/sortie/billing.db
```

See the [`db_path` reference](/reference/workflow-config/#db_path) for path expansion details.

## Launch both instances

Export the credentials that both files read, then start each process with its workflow file. Redirect each log to its own file:

```bash
export SORTIE_JIRA_ENDPOINT=https://yourcompany.atlassian.net
export SORTIE_JIRA_API_KEY=you@yourcompany.com:your-api-token

sortie ~/sortie/billing/billing.WORKFLOW.md 2>>~/sortie/billing/sortie.log &
sortie ~/sortie/platform/platform.WORKFLOW.md 2>>~/sortie/platform/sortie.log &
```

Check that both processes are alive:

```bash
pgrep -af sortie
```

```text
48201 sortie /home/you/sortie/billing/billing.WORKFLOW.md
48215 sortie /home/you/sortie/platform/platform.WORKFLOW.md
```

If one is missing, read the end of its log.

## Set up sign-in on each instance

A new instance works on issues at once, but its dashboard and API wait for an administrator. Because the logs go to files, no setup link appears in the terminal. Print one for each instance by naming its workflow file:

```bash
sortie admin setup-link ~/sortie/billing/billing.WORKFLOW.md
sortie admin setup-link ~/sortie/platform/platform.WORKFLOW.md
```

Each link carries the port of its instance. Open both and [create the administrator](/guides/set-up-sign-in/#create-the-administrator) on each. On Windows these commands give no first link, so [use the one from the start or the setup file](/guides/set-up-sign-in/#in-a-terminal).

The two dashboards share a host name but keep separate sign-ins, because each port has its own session cookie. Signing in or out on `8642` changes nothing on `8643`. Invite each colleague on every instance they use.

Run every `sortie admin` command with the workflow file of the instance you mean, and with the same `SORTIE_DB_PATH` if you set one for it. An instance upgraded from 1.33.0 serves callers without a token until you [turn sign-in on](/guides/turn-on-sign-in/) for it.

## Query each instance

A token works on the instance that issued it. A script that reads the state needs the role `viewer`, so [create a token](/guides/create-api-tokens/#create-a-token) on each instance:

```bash
for name in billing platform; do
  workflow=~/sortie/$name/$name.WORKFLOW.md
  sortie admin service-account create --role viewer status "$workflow"
  (umask 077; sortie admin token create --name main status "$workflow" > ~/sortie/$name/sortie-token)
done
```

Then send each port its own token:

```bash
for instance in billing:8642 platform:8643; do
  name=${instance%:*} port=${instance#*:}
  echo "=== $name ==="
  printf 'Authorization: Bearer %s\n' "$(cat ~/sortie/$name/sortie-token)" |
      curl --fail-with-body -sS -H @- "http://127.0.0.1:$port/api/v1/state" | jq '.error // (.counts)'
done
```

## Isolation rules

Keep these separate for each instance:

| Resource | What happens on collision | How to prevent it |
|---|---|---|
| **Database file** | The second Sortie does not start. It says that [this project is already running or that another project is using the database](/guides/troubleshoot-common-failures/#a-second-sortie-wont-start) | Keep each workflow file in its own directory, or set a different `db_path` in each |
| **Server port** | With `server.port` or `--port` set, the second Sortie exits with `http server listen failed`. With neither set, it runs without an HTTP server, so it has no dashboard and no setup link | Set a different `server.port` in each file |
| **Workspace root** | Issues with the same identifier share one directory, such as issue 42 of two GitHub repositories | Set a different `workspace.root` in each file |
| **Log file** | Lines from both processes mix | Redirect each process to its own file |

Environment variables reach every process started from the same shell. That suits a shared `ANTHROPIC_API_KEY`. A `SORTIE_*` [override](/reference/environment/) replaces the setting in every workflow file, so do not export one such as `SORTIE_DB_PATH`, which would point both instances at one database.

If the instances need different Jira keys, set the variable for each process:

```bash
SORTIE_JIRA_API_KEY="$BILLING_JIRA_KEY" sortie ~/sortie/billing/billing.WORKFLOW.md 2>>~/sortie/billing/sortie.log &
SORTIE_JIRA_API_KEY="$PLATFORM_JIRA_KEY" sortie ~/sortie/platform/platform.WORKFLOW.md 2>>~/sortie/platform/sortie.log &
```

## Concurrency accounting

`agent.max_concurrent_agents` is per-process. Two instances with `max_concurrent_agents: 4` each can run 8 agents at once. There is no global cap across processes.

Plan machine capacity accordingly. Watch CPU, memory, and disk during the first runs, and lower the limits if the machine saturates.

## Production pattern: systemd

For production, run one systemd service per workflow, such as `sortie-billing.service` and `sortie-platform.service`. Start from the unit file in [How to run as a systemd service](/guides/run-as-systemd-service/) and change `ExecStart`, `SyslogIdentifier`, and, if the secrets differ, `EnvironmentFile` in each.

That unit lets Sortie write under `/var/lib/sortie` and not under `/etc/sortie`, so put each database and workspace root there:

```yaml {filename="/etc/sortie/billing/billing.WORKFLOW.md (front matter)"}
db_path: /var/lib/sortie/billing.db
workspace:
  root: /var/lib/sortie/workspaces/billing
```

A service prints no setup link. Ask for one per instance as the service account, with that instance's files:

```bash
sudo -u sortie /usr/local/bin/sortie admin setup-link \
    --env-file /etc/sortie/billing/env \
    /etc/sortie/billing/billing.WORKFLOW.md
```
