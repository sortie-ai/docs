---
title: How to Use the File Adapter for Local Testing
linkTitle: "Use File Adapter for Testing"
description: "Test Sortie workflows without Jira: create a JSON fixture, configure the file adapter, iterate on prompts and hooks, then graduate to production."
author: Sortie AI
date: 2026-03-28
weight: 30
url: /guides/use-file-adapter-for-testing/
---
The file adapter replaces a live tracker with a local JSON file. Pair it with the mock agent and you can test your workflow (prompts, hooks, state transitions) without API credentials or token spend, and without a reachable tracker.

## Prerequisites

- Sortie installed and on your `PATH` ([installation guide](/getting-started/installation/))

{{% steps %}}

### Create a test fixture

Create `issues.json` with the fields your prompt template uses. Four fields are required; the rest are optional and default to empty or nil values:

```json {filename="issues.json"}
[
  {
    "id": "1",
    "identifier": "TEST-1",
    "title": "Validate login form inputs",
    "state": "To Do",
    "description": "The form accepts empty email addresses.",
    "priority": 1,
    "labels": ["bug", "auth"],
    "comments": [
      {
        "author": "reviewer",
        "body": "Check the regex pattern, not just length.",
        "created_at": "2026-03-15T09:00:00Z"
      }
    ]
  },
  {
    "id": "2",
    "identifier": "TEST-2",
    "title": "Add rate limiting to public API",
    "state": "To Do",
    "description": "",
    "labels": [],
    "blocked_by": [
      { "id": "1", "identifier": "TEST-1", "state": "To Do" }
    ]
  }
]
```

`TEST-1` has comments and labels. `TEST-2` has an empty description and a blocker. A `comments` value of `null` or `[]`, or no `comments` field, means the issue has no comments.

A comment needs an `author`, a `body`, and a `created_at` in RFC 3339 form. Its `id` is optional: a comment without one gets an identity Sortie derives from its author, time, and text, so the same comment keeps the same identity across reads and restarts. The author is also the comment's identity, because the file has no accounts.

An issue can also have `url`, `assignee`, `issue_type`, `branch_name`, `created_at`, `updated_at`, and a `parent` object with an `id` and an `identifier`. They reach the template as the [`.issue` fields](/reference/workflow-config/#issue) of the same names. `priority` must be a whole number: Sortie reads any other value as no priority. It ignores fields it does not know.

### Configure the workflow

Set `tracker.kind` to `file` and point `file.path` at your fixture. Sortie reads a relative `file.path` from the directory you start it in, not from the directory of the workflow file:

```jinja {filename="WORKFLOW.md",hl_lines=[3,"8-9",20,24,30]}
---
tracker:
  kind: file
  active_states: ["To Do"]
  handoff_state: In Review
  terminal_states: ["Done"]

file:
  path: ./issues.json

agent:
  kind: mock
  max_turns: 2

polling:
  interval_ms: 10000
---

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ if .issue.description }}
{{ .issue.description }}
{{ end }}

{{ if .issue.comments }}
## Feedback
{{ range .issue.comments }}
- {{ .author }}: {{ .body }}
{{ end }}
{{ end }}

{{ if .issue.blocked_by }}
## Blockers
{{ range .issue.blocked_by }}
- {{ .identifier }} ({{ .state }})
{{ end }}
{{ end }}
```

Run `sortie validate ./WORKFLOW.md` to catch syntax errors before starting. It also reports an `agent.kind.no_tool_channel` warning here, because the mock agent launches no process for Sortie's tools to reach. The configuration stays valid and the exit code stays `0`, but it marks the edge of this rig: a prompt that calls a Sortie tool is the one thing the file adapter and the mock agent cannot exercise together. See the [`validate` command reference](/reference/cli/#validate) for the check.

### Run and observe

```bash
sortie ./WORKFLOW.md
```

Sortie reads your JSON file, runs two mock turns on `TEST-1`, and moves it to `In Review`. `TEST-2` waits, because the `blocked_by` entry says its blocker is still in `To Do`. To run it too, change that entry's `state` to `Done`. State changes live in memory, so `issues.json` stays as you wrote it.

On a new installation the terminal also prints a setup link. The test runs without it. To watch in the dashboard, open the link and [create the administrator](/guides/set-up-sign-in/#create-the-administrator).

Press **Ctrl+C** to stop after the handoff.

The comment on `TEST-1` reaches the agent without any change to the template, which never mentions comments. Look for this line at the start of the first turn:

```text
level=INFO msg="issue comments delivered" issue_id=1 issue_identifier=TEST-1 session_id=mock-session-001 turn_number=1 new_comments=1 earlier_comments=0
```

The mock agent does not print the prompt, so this line is how you see a delivery. The second turn logs no such line, because the agent already holds the comment. The [`comment_feed` reference](/reference/workflow-config/#comment_feed) describes what the agent receives, and [Steer agents with issue comments](/guides/steer-agents-with-issue-comments/) covers it from the operator's side.

To run the fixture to completion and exit, with a status a script can check, start Sortie with [`--once`](/reference/cli/#--once) instead. It polls once, waits for the agents to finish, and exits `0` when every dispatched issue's last run succeeded. A blocked issue is not dispatched and does not change the exit code. Add `--once-result result.json` to also get the outcome of each dispatched issue in a file; the [reference](/reference/cli/#--once-result) describes its contents.

### Rerun in a throwaway directory

A new directory gets a new database, so Sortie asks for setup again. If you only read the log or the exit status, serve no HTTP port. Then there is no dashboard, no setup link, and nothing to set up:

```bash
sortie --once --port 0 ./WORKFLOW.md
```

If you want the dashboard, keep the database outside the directory that you delete:

```bash
export SORTIE_DB_PATH="$HOME/sortie-test.db"
sortie ./WORKFLOW.md
```

Create the administrator once, and it stays for later runs on that database. Run history stays too. One database serves [one running Sortie at a time](/concepts/persistence/#one-sortie-per-database). Unset the variable before you start a real project from the same shell.

### Test edge cases

The file adapter re-reads the JSON on every operation, so you can edit `issues.json` while Sortie is running. Add a new issue, change a state, introduce a nil field. The next poll picks it up.

Scenarios worth testing:

- **Nil parent guard.** Add `"parent": null` and confirm your template handles it.
- **Empty description.** Set `"description": ""` and verify the `{{ if }}` block skips it.
- **Priority sorting.** Add issues with `"priority": 1`, `"priority": 3`, and `"priority": null` and confirm they start in that order. To try your own [start order](/guides/choose-which-issues-start-first/), add `dispatch.candidate_order` and run `sortie --dry-run`.
- **Blocker rendering.** Give `blocked_by` several entries with the state `Done`, so that the issue is dispatched and the template loop runs over them.
- **Tracker comments.** Add a `tracker_comment` entry that lists `session.started` under `notifications` and check the logs for "dispatch comment posted" messages. The file adapter keeps the comments Sortie posts in memory for the duration of the process and never writes them to `issues.json`. They follow the comments of the file in every read, and the feed never hands them to the agent.
- **A comment that arrives mid-run.** Add a comment to an issue's `comments` while its agent is between turns. The next turn logs `issue comments delivered` with the new comment. An edit to the text of a comment that has an `id` is delivered again, marked as replacing the earlier text. An edit to a comment without an `id` gives it a new identity, so it arrives as a new comment.
- **Who counts as a member.** By default the feed delivers a comment only when its author is a member of the project. On the file tracker every comment with a named `author` counts, and a comment with an empty `author` does not, so no line is logged for it. Set `comment_feed.authors` to `all` to deliver it, or `comment_feed.enabled` to `false` to deliver nothing.
- **Stage labels.** Put a [stage label](/reference/workflow-config/#dispatch) in an issue's `labels` to start it on that rule. Labels Sortie adds or removes live in memory too: the adapter keeps every label it adds, matches labels ignoring case, and never writes to `issues.json`. A label Sortie removed stays hidden even if you type it back into the file, until Sortie adds it again. Restart Sortie to return to the labels the file holds.

A misspelled field such as `{{ .issue.titel }}` does not render as an empty string. `sortie validate` warns about it, and at run time the attempt fails with an error that names the template line.

### Graduate to a real agent

Once your template renders correctly with the mock agent, swap `agent.kind` to `claude-code` and keep the file tracker. A real agent spends tokens. It works in a workspace that is empty unless your [hooks](/guides/setup-workspace-hooks/) fill it.

```yaml {hl_lines=[2]}
agent:
  kind: claude-code
  max_turns: 3
```

The agent works on your test fixture and touches no real tracker. When you're satisfied, [connect your tracker](/guides/connect-to-jira/). Your prompt and hooks stay, while the `tracker` settings and state names change.

{{% /steps %}}

## Troubleshooting

**"missing required config key: path"**: The `file:` block is absent or `path` is empty. Add `file.path` to your front matter.

**"failed to parse file"** in the log: The JSON is malformed. Validate it: `python3 -m json.tool issues.json > /dev/null`

**No issues dispatched**: `active_states` is empty, which dispatches nothing, or the `state` values in your JSON don't match it. The adapter lowercases both sides before comparing, so `"To do"` matches `"To Do"`, but a spelling difference such as `"ToDo"` does not.

**"issue comment feed read failed" in the log**: A comment in the issue has a `created_at` that is not an RFC 3339 timestamp, or two comments of the issue share an `id`. The turn runs without comments until you fix the file. The `created_at` value `2026-03-15T09:00:00Z` is valid; `yesterday` is not.

**A comment never reaches the agent**: Check that `comment_feed.enabled` is not `false`, that the comment has a non-empty `author`, and that the author is not in `comment_feed.exclude_authors`. A comment that Sortie posted itself is never delivered.

For the full configuration schema, see the [WORKFLOW.md reference](/reference/workflow-config/). For template syntax and available variables, see [How to write a prompt template](/guides/write-prompt-template/).
