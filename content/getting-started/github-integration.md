---
title: Try Sortie with GitHub Issues and a Mock Agent
linkTitle: "GitHub Integration"
description: "Tutorial: a first Sortie trial run on a real GitHub repository with a mock agent. No coding agent needed; watch the issue's state label change."
author: Sortie AI
date: 2026-03-30
weight: 40
---
In this tutorial, we will connect Sortie to a GitHub repository, watch it discover issues by state labels, process them through a mock agent, and verify that GitHub reflects the state change, a label swap that moves the issue into a review column. By the end, you will have a working GitHub integration that polls for issues, dispatches an agent, and transitions states without any manual intervention.

We use the mock agent on purpose. The quick start taught you how Sortie works with local files. This tutorial isolates the next variable: a real issue tracker. Once GitHub works, swapping in a real agent is a one-line change.

## Prerequisites

- Sortie installed and on your `PATH` ([installation guide](/getting-started/installation/))
- [Quick start](/getting-started/quick-start/) completed
- A GitHub repository you control (personal or org)
- The [GitHub CLI](https://cli.github.com/) (`gh`), signed in, to create labels and an issue

{{% steps %}}

### Create a personal access token

Sortie authenticates with the GitHub API using a Bearer token. You need a personal access token (PAT): either a [classic token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic) or a [fine-grained token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token).

For a **classic token**, select the `repo` scope. For a **fine-grained token**, grant the Issues read and write permission on your target repository.

Copy the token. You cannot view it again after closing the page.

### Set environment variables

Export the token in your shell:

```bash
export SORTIE_GITHUB_TOKEN="ghp_your-token-here"
```

No endpoint variable is needed. Sortie defaults to `https://api.github.com`. If you use GitHub Enterprise Server, set `tracker.endpoint` in your workflow file to the instance's REST API root, which ends in `/api/v3` (for example, `https://github.mycompany.com/api/v3`).

We reference this variable from `WORKFLOW.md` using the `$SORTIE_GITHUB_TOKEN` syntax. Sortie resolves it from the environment at config load time, so the token never appears in the workflow file itself.

Verify the variable is set, without printing the token:

```bash
echo "${SORTIE_GITHUB_TOKEN:+set}"
```

You should see `set`. If the output is blank, run the `export` command again.

### Prepare state labels

GitHub Issues has only two native states: open and closed. Sortie maps richer workflow states through labels. Create these labels in your repository:

| Label | Purpose |
|---|---|
| `backlog` | Issues waiting for agent pickup |
| `in-progress` | Agent is working on the issue |
| `review` | Agent finished, waiting for human review |
| `done` | Completed (terminal state) |

Create them with the `gh` CLI (replace `owner/repo` with your repository):

```bash
gh label create backlog --repo owner/repo
gh label create in-progress --repo owner/repo
gh label create review --repo owner/repo
gh label create done --repo owner/repo
```

In the `WORKFLOW.md` we write next, `backlog` and `in-progress` are the active states, `review` is the handoff target, and `done` is the terminal state. You can use different names. Match them in `WORKFLOW.md` and Sortie will follow your naming.

### Create a test issue

Create one issue with the `backlog` label:

```bash
gh issue create --repo owner/repo --title "Test Sortie integration" --label backlog
```

Note the issue number in the output (e.g., `#1`). We will look for it in the next steps.

Remember this label: Sortie picks up an open issue only if it carries one of the `active_states` labels, here `backlog` or `in-progress`. If your repository already has other open issues, they stay untouched until someone labels them.

### Write the workflow file

Create a new directory and a `WORKFLOW.md` file inside it:

```bash
mkdir sortie-github && cd sortie-github
```

Create `WORKFLOW.md` with the following content. Replace `owner/repo` with your actual repository:

```jinja {filename="WORKFLOW.md",hl_lines=[3,"4-5","6-8",9,16]}
---
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: owner/repo
  active_states:
    - backlog
    - in-progress
  handoff_state: review
  terminal_states:
    - done

polling:
  interval_ms: 30000

agent:
  kind: mock
  max_turns: 1
---

You are working on #{{ .issue.identifier }}: {{ .issue.title }}
{{ if .issue.description }}

{{ .issue.description }}
{{ end }}
```

A few things to notice:

- `tracker.kind: github` tells Sortie to use the GitHub adapter instead of the local file adapter from the quick start.
- `tracker.project: owner/repo` identifies your repository. The format is `owner/repo`, not a Jira project key.
- `$SORTIE_GITHUB_TOKEN` resolves from the environment variable we set earlier. The token is a single string, with no `email:token` format like Jira.
- No `tracker.endpoint` is needed. Sortie defaults to `https://api.github.com`.
- `active_states` lists label names that qualify issues for dispatch. An open issue without one of these labels is never dispatched. Label comparison is case-insensitive, so `Backlog` and `backlog` both match.
- `terminal_states` lists the labels that mark an issue as finished. A GitHub workflow must list at least one, because Sortie has no default.
- `handoff_state: review` tells Sortie to move the issue to "review" after the agent finishes. Sortie removes the current state label, adds the `review` label, and leaves the issue open for a human to look at. A handoff state has to stay outside both `active_states` and `terminal_states`, which is why `review` is not in the active list here. (See the [state constraints reference](/reference/workflow-config/#constraints) for the rule.)
- `agent.kind: mock` uses the built-in mock agent. No subprocess, no file changes. It proves the tracker loop works.
- `max_turns: 1` limits each mock session to a single turn. Enough to prove the flow.
- `polling.interval_ms: 30000` polls GitHub every 30 seconds.

### Validate the configuration

Run the validate subcommand to check for syntax errors and misconfigured fields:

```bash
sortie validate ./WORKFLOW.md
```

You will see one advisory warning:

```
warning: agent.kind.no_tool_channel: agent kind "mock" has no tool execution channel: Sortie's tools are neither advertised nor callable for it
```

That is the mock agent being honest: it launches no process, so Sortie's own agent tools cannot reach it, and the first-turn prompt does not offer them. Nothing is wrong with your file. A warning leaves the configuration valid and the exit code `0`; it disappears once you swap in a real coding agent.

Confirm the exit code:

```bash
echo $?
```

This should print `0`.

If something is wrong, you get a diagnostic. For example, a missing slash in the project value produces:

```
error: tracker.project.format: tracker.project must be in owner/repo format (e.g. "sortie-ai/sortie")
```

Fix any reported errors before continuing.

### Test with dry-run

Dry-run mode connects to GitHub, runs one poll cycle, and reports what it found without dispatching agents or writing to the database:

```bash
sortie --dry-run ./WORKFLOW.md
```

You should see output similar to:

```
level=INFO msg="sortie dry-run starting" version=1.x.x workflow_path=/home/you/sortie-github/WORKFLOW.md
level=INFO msg="dry-run: candidate" issue_id=1 issue_identifier=1 title="Test Sortie integration" state=backlog would_dispatch=true global_slots_available=10 state_slots_available=10
level=INFO msg="dry-run: complete" candidates_fetched=1 would_dispatch=1 ineligible=0 max_concurrent_agents=10
```

Check these:

1. **`candidates_fetched=1`** confirms that Sortie reached GitHub and found your issue.
2. **`would_dispatch=true`** means the issue passes all dispatch filters.
3. **`issue_identifier=1`** should match the issue number you created.

If your repository has other open issues without an active-state label, Sortie also logs how many it skipped, for example `msg="skipped open issues without a state label" count=4`. Those issues stay untouched.

If `candidates_fetched=0`, check that:

- The issue has the `backlog` label (case-insensitive, but must exist on the repo). If the repository lacks an `active_states` label, Sortie logs a warning, `configured active label missing from tracker labels`, naming it.
- The issue is open.
- The `project` value in `WORKFLOW.md` is the correct `owner/repo`.

If the command fails with a 401 error, your token is invalid or expired. Test it directly:

```bash
printf 'Authorization: Bearer %s\n' "$SORTIE_GITHUB_TOKEN" |
    curl --fail-with-body -sS -H @- https://api.github.com/user
```

A successful response shows your GitHub username. A 401 means you need a new token.

### Run for real

Start Sortie:

```bash
sortie ./WORKFLOW.md
```

You should see output like this, with timestamps, many fields, and some lines left out. The last line arrives about 30 seconds after the first tick.

```
level=INFO msg="sortie starting" version=1.x.x workflow_path=/home/you/sortie-github/WORKFLOW.md server_addr=127.0.0.1:7678
level=INFO msg="database path resolved" db_path=/home/you/sortie-github/.sortie.db
level=INFO msg="sortie started"
level=INFO msg="http server listening" addr=127.0.0.1:7678 transport=http
No administrator exists. Create one with this link. It works once, and the next start replaces it.
http://127.0.0.1:7678/ui/setup#<setup-token>
level=INFO msg="issue dispatched" issue_id=1 issue_identifier=1 agent_kind=mock ...
level=INFO msg="tick completed" candidates=1 dispatched=1 ... running=1 retrying=0 ...
level=INFO msg="workspace prepared" issue_id=1 issue_identifier=1 workspace=…/1
level=INFO msg="agent credential verified" issue_id=1 issue_identifier=1 duration_ms=…
level=INFO msg="agent session started" issue_id=1 issue_identifier=1 session_id=mock-session-001
level=INFO msg="turn started" issue_id=1 issue_identifier=1 ... turn_number=1 max_turns=1
level=INFO msg="turn completed" issue_id=1 issue_identifier=1 ... turn_number=1 max_turns=1
level=INFO msg="worker exiting" issue_id=1 issue_identifier=1 ... exit_kind=normal turns_completed=1
level=INFO msg="handoff transition succeeded, releasing claim" issue_id=1 issue_identifier=1 ... handoff_state=review ...
level=INFO msg="tick completed" candidates=0 dispatched=0 ... running=0 retrying=0 ...
```

`No administrator exists` is expected on a first start. The link under it is where you would create your sign-in for the web dashboard and the API, and the labels change whether or not you open it.

Here is what happened, step by step:

1. Sortie loaded `WORKFLOW.md`, resolved the environment variable, and connected to GitHub.
2. The first poll fetched open issues, found one with a `backlog` label, and dispatched it.
3. Sortie created a workspace directory and started a mock agent session.
4. The mock agent ran one turn and exited normally.
5. Sortie removed the `backlog` label and added the `review` label via the GitHub API. The issue stayed open.
6. The next poll found zero candidates: `review` is not an active state, so the issue no longer qualifies for dispatch.

Notice the second `tick completed` line: `candidates=0`. Sortie has nothing left to process.

Press **Ctrl+C** to stop Sortie.

### Verify in GitHub

Open the issue in the browser, or check from the command line:

```bash
gh issue view 1 --repo owner/repo
```

Check that:

- The issue is still **open**.
- The `backlog` label is **gone**.
- The `review` label is **present**.

Notice that the issue did not close. Handoff parks the issue for a human instead of finishing it, so closing stays a decision someone makes after reading the work.

If the label did not change, look for errors in the Sortie log and confirm that your token can write issues.

{{% /steps %}}

## What we built

We connected Sortie to a live GitHub repository and ran the full orchestration cycle against a real issue. Sortie polled GitHub for open issues, matched one by its `backlog` label, dispatched a mock agent session, and handed the issue off to "review", removing the old label and adding the new one, with the issue left open for a human.

The key difference from Jira: GitHub has no native workflow states beyond open and closed, so Sortie manages state entirely through labels. More flexible, because there is no workflow to configure on the tracker side. The `active_states` labels still have to exist first, since an issue can only carry a label someone already created.

To run a real coding agent, replace `agent.kind: mock` with its kind, such as `claude-code`, and configure the agent section. The tracker section stays the same.

What happens next:

- [Run the full cycle with Copilot CLI](/getting-started/github-copilot-end-to-end/) or [Kiro CLI](/getting-started/github-kiro-end-to-end/) to swap in a real agent, set up workspace hooks, and push code to a branch.
- [Write a prompt template](/guides/write-prompt-template/) to give the agent detailed instructions using issue fields, conditionals, and template functions.
- Consult the [GitHub connection guide](/guides/connect-to-github/) for query filters, Enterprise Server setup, and advanced state configuration.
- Browse the [WORKFLOW.md configuration reference](/reference/workflow-config/) for every available field and its default value.
- Read the [GitHub adapter reference](/reference/adapter-github/) for field mapping, state derivation, and rate limiting details.
