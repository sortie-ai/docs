---
title: How to connect Sortie to Jira
linkTitle: "Connect to Jira"
description: "Configure Sortie to poll a Jira project: set up API authentication, map workflow states, scope queries with JQL filters, and verify the connection. Covers Jira Cloud and Jira Server / Data Center."
author: Sortie AI
date: 2026-03-28
weight: 10
url: /guides/connect-to-jira/
---
This guide configures Sortie to poll issues from a Jira project, dispatch agents, and transition issues through your Jira workflow. By the end, you will have a working `WORKFLOW.md` that authenticates against your Jira instance, fetches the right issues, and reports back status changes.

For a guided walkthrough of this setup against a live project, see the [Jira integration tutorial](/getting-started/jira-integration/).

> **Jira Server and Data Center:** This guide walks through the Cloud setup (REST API v3, Basic auth with `email:token`). If you are connecting to a self-hosted Jira Server or Data Center instance, see the [Jira adapter reference](/reference/adapter-jira/#api_version) for v2 configuration, Bearer/PAT authentication, and the `api_version: "2"` field.

## Prerequisites

- Sortie installed and on your `PATH` ([installation guide](/getting-started/installation/))
- Quick start completed with the file adapter ([quick start](/getting-started/quick-start/))
- A Jira Cloud instance, or a Jira Server / Data Center instance (see note above)
- An API token from [Atlassian account settings: Security: API tokens](https://id.atlassian.com/manage-profile/security/api-tokens) (Cloud) or a Personal Access Token from your instance profile (Server / Data Center)
- Your Jira project key (the prefix on issue identifiers, `PROJ` in `PROJ-42`)
- The workflow status names used in your project (e.g., "To Do", "In Progress", "Done")
- A coding agent for the real run at the end, installed and signed in (the examples use [Claude Code](/reference/adapter-claude-code/))

## Create the API token

Generate a token in your Atlassian account settings. Sortie authenticates with Basic Auth for Cloud, which requires your **email address and the token joined by a colon**:

```
you@company.com:your-api-token-here
```

Both parts must be non-empty. Sortie validates this format at startup and rejects values without a colon or with an empty side.

Store the credentials in environment variables:

```bash
export SORTIE_JIRA_ENDPOINT="https://yourcompany.atlassian.net"
export SORTIE_JIRA_API_KEY="you@company.com:your-api-token-here"
```

The endpoint is the base URL of your Jira instance, no `/rest/api/...` suffix. Sortie rejects endpoints that include an API path.

## Write the minimum configuration

Replace the `tracker` section in your `WORKFLOW.md` front matter:

```jinja {filename="WORKFLOW.md",hl_lines=[4,5,6]}
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PROJ
  active_states: [To Do, In Progress]
  terminal_states: [Done]

agent:
  kind: claude-code
  command: claude
---

Fix {{ .issue.identifier }}: {{ .issue.title }}
```

The tracker needs these fields:

- **`endpoint`**: Jira Cloud base URL. Sortie strips trailing slashes.
- **`api_key`**: `email:token` format. Sent as a Base64-encoded Basic Auth header on every request.
- **`project`**: Jira project key. Must not be empty.

The `$VAR` syntax expands environment variables at config load time. `endpoint` and `project` expand only when the entire value is one variable reference (`$VAR` or `${VAR}`). `api_key` also expands variables inside a longer string.

Sortie has no default `active_states`, and an empty list dispatches nothing. Write the status names of your project's workflow. State names are compared **case-insensitively**; `"to do"` matches Jira's `"To Do"`.

## Scope issues with a query filter

By default, Sortie fetches all issues in `active_states` for the project. The `query_filter` field appends a raw JQL fragment to narrow the result:

```yaml
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PROJ
  query_filter: "labels = 'agent-ready'"
  active_states: [To Do, In Progress]
  terminal_states: [Done]
```

Sortie wraps your fragment in `AND (...)` and appends it to the base query. The resulting JQL for this example:

```
project = "PROJ" AND status IN ("To Do", "In Progress") AND (labels = 'agent-ready') ORDER BY priority DESC, created ASC
```

Sortie starts issues in the order Jira lists the priorities, most urgent first, including priorities your site added. To put your own order in front of that, see [choose which issues start first](/guides/choose-which-issues-start-first/).

Other useful filters:

```yaml
# Only backend issues
query_filter: "component = Backend"

# Only issues assigned to me
query_filter: "assignee = currentUser()"

# Combination
query_filter: "component = Backend AND assignee = currentUser()"
```

The filter applies to candidate fetches and state-change polls. It does **not** apply to reconciliation lookups (ID-based fetches of issues already dispatched) because those issues already passed filtering at dispatch time.

## Configure handoff state

When an agent completes its work, Sortie can transition the issue to a specific state (a review column, a QA queue, or any reachable status in your Jira workflow):

```yaml {hl_lines=[8]}
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PROJ
  active_states: [To Do, In Progress]
  handoff_state: Human Review
  terminal_states: [Done]
```

Sortie uses the Jira transitions API: it fetches available transitions for the issue, finds one whose target status matches `handoff_state` (case-insensitive), and executes it. If no matching transition exists (because the Jira workflow does not allow it from the current status), Sortie logs a warning:

```
level=WARN msg="handoff transition failed, scheduling continuation retry" handoff_state="Human Review" error="tracker: tracker_payload_error: no transition to state \"Human Review\" available for issue 10042"
```

The number at the end of the error is Jira's internal issue ID, not the issue key.

Constraints:

- `handoff_state` must not collide with any value in `terminal_states`. A handoff parks the issue for a person; it is not a close. Sortie rejects this at startup.
- `handoff_state` must not collide with any value in `active_states` either, or the issue would be dispatched again on the next poll. Sortie rejects this at startup too.
- The transition must be available from the issue's current Jira status. Check your Jira workflow diagram if transitions fail.

## Configure dispatch-time transitions

Sortie can also transition an issue when the agent picks it up, moving it to an "In Progress" column so your team sees work has started:

```yaml {hl_lines=[8]}
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PROJ
  active_states: [To Do, In Progress]
  in_progress_state: In Progress
  handoff_state: Human Review
  terminal_states: [Done]
```

`in_progress_state` must be a value in `active_states`. If the issue is already in that state at dispatch time, the transition is skipped (debug log only). If the transition fails for other reasons (for example, the Jira workflow does not allow it), Sortie logs a warning and continues. The agent session proceeds regardless.

Constraints:

- `in_progress_state` must appear in `active_states`. Otherwise reconciliation would cancel the worker after the state change.
- `in_progress_state` must not collide with `terminal_states` or `handoff_state`.
- The API token needs write permissions (same as `handoff_state`).

## Enable tracker comments

Sortie can post comments on Jira issues at session lifecycle points (dispatch, completion, and failure). This creates a visible audit trail in the ticket without leaving Jira. Add a `tracker_comment` entry to `notifications` and list the events you want:

```yaml
notifications:
  - kind: tracker_comment
    events: [session.started, session.completed, session.stopped, session.failed]
```

List only the events you care about. Nothing is posted by default. To send the same events to Slack or a webhook, or to move off the deprecated `tracker.comments` flags, see [how to route notifications](/guides/route-notifications/).

Comment failures are non-fatal. Sortie logs a warning and continues. The API token needs the same write access as `handoff_state`.

See the [workflow config reference](/reference/workflow-config/) for comment content details.

## Verify the connection

### Validate syntax

Check your configuration without making API calls:

```bash
sortie validate ./WORKFLOW.md
```

This parses front matter, compiles the prompt template, and runs preflight checks. It catches missing fields, bad `email:token` format, and env vars that resolve to empty strings. It also runs the offline Jira checks: an `endpoint` that carries a `/rest/api/` path or is not a URL with a scheme and host, an `api_version` outside `"2"` and `"3"`, `api_version: "2"` pointed at an `.atlassian.net` host, and a colon-free `api_key` where the effective version is `"3"`.

It does not contact Jira, so it cannot tell you whether the credential works or whether the project exists. See [offline validation](/reference/adapter-jira/#offline-validation) for the full list.

### Test connectivity

Run a single poll cycle without dispatching agents:

```bash
sortie --dry-run ./WORKFLOW.md
```

Watch the logs. A successful run prints one `dry-run: candidate` line per matching issue, followed by a summary:

```
level=INFO msg="dry-run: complete" candidates_fetched=3 would_dispatch=3 ineligible=0 max_concurrent_agents=10
```

`candidates_fetched=3` means Sortie found 3 issues in your active states (and matching your `query_filter`, if set). No agent starts in a dry run.

If `candidates_fetched=0` and you expected results, check that your `active_states` values match Jira's status names exactly (comparison is case-insensitive, but the names must otherwise match) and that your `query_filter` JQL is valid.

### Run Sortie

Add [`handoff_state`](#configure-handoff-state) before the first real run, or Sortie keeps sending the agent back to an issue that stays active. A real run starts your coding agent, which spends tokens.

```bash
sortie ./WORKFLOW.md
```

When the agent finishes, the issue moves to your handoff status in Jira. On a new installation, the terminal also prints a setup link; use it to [set up sign-in](/guides/set-up-sign-in/#create-the-administrator) before you look for the run in the dashboard.

## Troubleshoot authentication and API errors

### Wrong credentials or expired token

```
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_auth_error: GET /rest/api/3/search/jql: 401"
```

Verify your token is valid by testing it directly:

```bash
printf 'user = "%s"\n' "$SORTIE_JIRA_API_KEY" |
    curl --fail-with-body -sS -K - "$SORTIE_JIRA_ENDPOINT/rest/api/3/myself"
```

If this returns your user profile, the token works. If it returns 401, regenerate the token.

### CAPTCHA lockout

```
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_auth_error: GET /rest/api/3/search/jql: 401 (CAPTCHA challenge triggered — log in via browser to resolve)"
```

Jira locked the account after repeated failed attempts (this is a Jira Server / Data Center response; Jira Cloud does not send it). Log in to Jira through a browser, complete the CAPTCHA, then restart Sortie.

### Project not found

```
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_not_found: GET /rest/api/3/search/jql: not found"
```

The `project` key does not match any project in your Jira instance. Verify the key in Jira's project settings; it is the short prefix, not the project name.

### Rate limiting

```
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_api_error: GET /rest/api/3/search/jql: rate limited (retry after 30 seconds)"
```

Jira enforces rate limits on API calls. Sortie does not throttle client-side; it logs the response and waits for the next poll interval. If you hit this repeatedly, increase `polling.interval_ms` or narrow your `query_filter` to reduce result set size. Sortie paginates with a page size of 50, so large projects generate multiple API calls per poll.

### Unreachable handoff transition

```
level=WARN msg="handoff transition failed, scheduling continuation retry" handoff_state="Human Review" error="tracker: tracker_payload_error: no transition to state \"Human Review\" available for issue 10042"
```

The target state isn't reachable from the issue's current status in your Jira workflow. Open the Jira workflow editor and confirm that a transition exists from the expected source status to your `handoff_state`.

## Full production example

```jinja
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PLATFORM
  query_filter: "labels = 'agent-ready'"
  active_states:
    - To Do
    - In Progress
  in_progress_state: In Progress
  handoff_state: Human Review
  terminal_states:
    - Done
    - Won't Do

polling:
  interval_ms: 60000

workspace:
  root: ~/workspace/sortie

agent:
  kind: claude-code
  command: claude
  max_turns: 3
---

You are a senior engineer. Your work is tracked by Sortie.

## Task

**{{ .issue.identifier }}**: {{ .issue.title }}
{{ if .issue.description }}

### Description

{{ .issue.description }}
{{ end }}
{{ if .issue.labels }}
**Labels:** {{ .issue.labels | join ", " }}
{{ end }}
{{ if .issue.url }}
**Ticket:** {{ .issue.url }}
{{ end }}
```

This configuration polls every 60 seconds, picks up issues labeled `agent-ready` in "To Do" or "In Progress," runs up to 3 agent turns per issue, and moves completed issues to "Human Review." For the full set of configuration options, see the [WORKFLOW.md reference](/reference/workflow-config/). For prompt template syntax, see [How to write a prompt template](/guides/write-prompt-template/).
