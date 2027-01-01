---
title: "How to Configure PR Review Feedback"
linkTitle: "Configure Review Feedback"
description: "Configure PR review feedback in Sortie: detect Request changes comments, route them to the agent, tune debounce and retries, and set escalation."
author: Sortie AI
date: 2026-04-10
weight: 160
url: /guides/configure-review-feedback/
---
Review feedback routing closes the outer loop of agent-driven development. When a human reviewer leaves inline comments on a Sortie-created PR and submits the review with the "Request changes" verdict in the forge's review UI, Sortie detects those comments, assembles structured context (file paths, line ranges, reviewer names, comment bodies), and dispatches a continuation turn so the agent can address the feedback and push fixes.

## Prerequisites

- Sortie running with the GitHub, Gitea, or GitLab tracker adapter, or a registered SCM provider of one of those kinds
- An agent adapter that creates PRs and writes `pr_number`, `owner`, `repo`, and `branch` to `.sortie/scm.json` (see [Setup workspace hooks](/guides/setup-workspace-hooks/))
- An access token with the scope the SCM adapter needs to read reviews: GitHub needs `repo`; see the [Gitea adapter reference](/reference/adapter-gitea/#scopes) and the [GitLab adapter reference](/reference/adapter-gitlab/#scopes) for theirs

## Activate review feedback

Review feedback is off by default. Add a `reactions.review_comments` block to your WORKFLOW.md front matter:

```yaml
reactions:
  review_comments:
    provider: github
```

There is no `enabled` flag. Presence of the `reactions.review_comments` block with a `provider` activates the feature; absence disables it.

Once activated, review polling kicks in after each normal worker exit where the workspace's `.sortie/scm.json` contains `pr_number`, `owner`, `repo`, and `branch`. Sortie only reacts to reviews submitted with the "Request changes" verdict in the forge's review UI, whatever each one calls that state internally. Reviews submitted as "Comment" or "Approve" are ignored. All of these `scm.json` fields are required. If any is missing or zero-valued, Sortie skips review polling for that workspace silently. Existing workspaces that predate the feature are unaffected.

Your `after_run` hook or agent workflow writes these fields. Here's what `.sortie/scm.json` looks like:

```json
{
  "branch": "feat/PROJ-123",
  "sha": "abc1234",
  "pushed_at": "2026-04-10T12:00:00Z",
  "pr_number": 42,
  "owner": "myorg",
  "repo": "myproject"
}
```

Review feedback and CI feedback (if configured) read the same file, and both need `pr_number`, `owner`, `repo`, and `branch`.

The optional `pushed_at` field is an ISO-8601/RFC3339 UTC timestamp of the last push. Sortie reads it on startup when it reconstructs handoff-stage pending reactions, so review polling for an open PR survives a restart instead of waiting for the next push or active-state transition. If `pushed_at` is missing, recovery falls back to the agent run's `completed_at` time.

At startup, Sortie does not restore the watch of a PR whose last activity is more than 30 days old. Write `pushed_at` from the same hook that pushes the branch, so that the age counts from the latest push and not from the agent run. See [Recover work across restarts](/guides/resume-sessions-across-restarts/) for the recovery model and bounds.

## Configure retry limits and escalation

```yaml
reactions:
  review_comments:
    provider: github
    escalation: label
    escalation_label: needs-human
```

| Field | Default | Description |
|---|---|---|
| `escalation` | `"label"` | Action when the retry budget is exhausted: `"label"`, `"none"`, or the deprecated `"comment"`. |
| `escalation_label` | `"needs-human"` | Label applied when `escalation` is `"label"`. Created on demand if the tracker does not already have it. |

The retry budget for this kind is `max_continuation_turns`, configured below, not `max_retries`: `review_comments` accepts `max_retries` for schema consistency with the other reaction kinds but does not consume it, so setting it here has no effect. `max_continuation_turns` counts continuation turns triggered specifically by review comments, independent of the agent's `max_sessions` budget and CI feedback's retry counter.

If the agent addresses all comments within this budget, the loop ends. If a new comment arrives after the budget is spent, Sortie escalates and releases its claim unless a worker is running for the issue. Comments an earlier run was given do not escalate on their own.

The escalation then stands: the reaction keeps watching the pull request and dispatches nothing, even across a restart. It ends when no comment is left that no run was given, when the pull request merges or closes, or when you move the issue out of `tracker.handoff_state`; the next run then starts with a fresh turn budget. A comment that arrives while the escalation stands joins it and applies no second label. See [standing escalations](/reference/reactions/#standing-escalations).

With `label`, Sortie adds the configured label to the issue. With `none`, it adds no label. Every escalation emits the `escalation.review_comments` event, and a `tracker_comment` entry that lists it posts a comment noting how many turns were attempted and that remaining comments need human attention; see [how to route notifications](/guides/route-notifications/). The deprecated `comment` value posts that comment without an entry. Every strategy cancels any pending retry and releases the claim, unless a worker is running for the issue; that worker's exit then decides the claim.

Create the label in advance if using label escalation:

```bash
gh label create needs-human --repo myorg/myrepo --color "D93F0B"
```

## Configure polling and debounce

```yaml
reactions:
  review_comments:
    provider: github
    poll_interval_ms: 120000
    debounce_ms: 60000
    max_continuation_turns: 3
```

| Field | Default | Description |
|---|---|---|
| `poll_interval_ms` | `120000` (2 min) | Minimum interval between review comment polls per issue. Minimum allowed: 30000. |
| `debounce_ms` | `60000` (60 sec) | Wait time after the newest detected comment before dispatching. |
| `max_continuation_turns` | `3` | Hard cap on review-triggered continuation turns per PR. |

Debounce prevents premature dispatch while a reviewer is still commenting. A reviewer posts 2 inline comments, Sortie detects them on the next poll, and starts a 60-second timer from the newest comment's timestamp. If the reviewer posts 2 more within that window, the timer resets. Once 60 seconds pass with no new comments, Sortie dispatches all comments in one batch.

`poll_interval_ms` limits how often Sortie asks the forge for the reviews of each tracked PR. The 2-minute default balances responsiveness and API rate budget. If you're tracking many PRs, consider raising it. The minimum is 30 seconds.

`max_continuation_turns` prevents infinite reviewer-agent ping-pong. Once the cap is spent, the next new comment makes Sortie escalate and a human takes over. If the last turn resolved the comments, nothing escalates. See [retry budgets](/reference/reactions/#retry-budgets) for the exact rule.

## How the review loop works

1. The agent completes coding and pushes a PR. The `after_run` hook writes `pr_number`, `owner`, `repo`, and `branch` to `.sortie/scm.json`.
2. On normal worker exit, the orchestrator reads this metadata and creates a pending review reaction. Polling begins on the next reconcile tick. Sortie pauses it while a review fix is queued or running, and resumes it when the run ends.
3. A reviewer requests changes and leaves inline comments. Each forge spells that state differently, and each adapter selects against its own spelling. Comment-only and approving reviews do not trigger the loop.
4. Sortie detects the comments on its next poll after the debounce window expires.
5. [Outdated comments](/reference/reactions/#outdated-comments) are dropped unless they can still need an answer, such as a reply written after the code changed. Comments whose author the forge marks as a bot account are dropped too. Gitea carries no bot marker, so nothing is excluded there; see the [Gitea adapter reference](/reference/adapter-gitea/#bot-classification).
6. Sortie builds a fingerprint from the remaining comment IDs. If this fingerprint was already dispatched and no fix run for it has ended since, it skips (deduplication).
7. Sortie checks whether the set holds a comment that no earlier run of the issue was given. If every comment was given before, for example because a fix made some of them outdated, no turn starts and no budget is spent.
8. Otherwise Sortie dispatches a continuation turn with all remaining review comments as structured prompt context.
9. The agent addresses the comments, commits, and pushes fixes.
10. If the reviewer approves, no new turn starts. If the reviewer requests more changes, the cycle repeats from step 3, up to `max_continuation_turns`.
11. If the turn cap is spent and a new comment arrives, Sortie escalates and releases the claim unless a worker is running for the issue.

## What the agent sees

The agent receives review comments through the `review_comments` template variable, set on every turn of a review-fix run. Without a block that uses it, Sortie sends a built-in prompt that lists every comment with its reviewer and location and asks the agent to address each one and push to the pull request's branch. To write your own instructions, add a conditional block to your prompt template. A block replaces the built-in prompt:

```
{{ if .review_comments }}
## Review Comments to Address

The following review comments were left on your PR. Address each one:

{{ range .review_comments }}
### {{ .reviewer }} on {{ .file }}{{ if .start_line }} (line {{ .start_line }}{{ if .end_line }}-{{ .end_line }}{{ end }}{{ if .outdated }} of an earlier version{{ end }}){{ end }}

{{ .body }}

{{ end }}
{{ end }}
```

The variable is `nil` on non-review turns, so the block renders only when review comments are present. PR-level comments (not attached to a specific file) have an empty `file` and zero line numbers.

Each comment exposes:

| Field | Type | Description |
|---|---|---|
| `id` | string | SCM platform comment ID. |
| `file` | string | Relative file path. Empty for PR-level comments. |
| `start_line` | int | First line of the commented range. `0` for PR-level comments. |
| `end_line` | int | Last line of the range. `0` for single-line or PR-level comments. |
| `reviewer` | string | Username of the comment author. |
| `body` | string | The comment text. |
| `outdated` | bool | `true` when the line numbers refer to an earlier version of the file. |

For template syntax details, see [Write a prompt template](/guides/write-prompt-template/).

### Choose between an added block and an exclusive branch

A review-fix run counts every comment it carries as given, whichever prompt it receives, and records that when the run exits normally. A run that fails, is cancelled, stops `blocked`, or has its handoff withheld records nothing for these comments, so they can start another turn. The shape of your template decides what else the run receives. An added block, like the one above, sends the work prompt and the comments, on every turn of the run. A branch in an exclusive `{{ if }}` / `{{ else }}` chain sends the comments without the work prompt. The rule is in [built-in reaction prompts](/reference/workflow-config/#built-in-reaction-prompts).

### Give a new run its pending review comments

A new run of an issue that already has a pull request, such as after you reopen the issue, receives the comments no earlier run was given on its first turn, through the same `review_comments` variable. No later poll then starts a turn that repeats them. To set it up:

- Leave the `triage` block off the reaction.
- Write the comments as an added section, like the `{{ if .review_comments }}` block above, with the rest of the prompt unchanged.

A template that swaps its main text when `review_comments` is set keeps its normal prompt on a new run, and the comments reach the agent through a later review turn instead.

If fetching the comments fails, Sortie starts the run without them and logs `fresh run not given review comments` at warn level. The same applies to `bot_review` with `bot_review_comments`. For the exact rules, see [comments already given](/reference/reactions/#comments-already-given).

## Interaction with CI feedback

Review feedback and CI feedback are independent reaction types. They have separate retry budgets, separate fingerprints, separate poll intervals, and separate escalation policies. Both can be active on the same issue simultaneously, and they do not interfere with each other.

CI feedback detects pipeline failures on pushed branches. Review feedback detects human reviewer comments on PRs. If both fire on the same issue (CI fails and a reviewer requests changes), each dispatches its own continuation turn with its own context. The agent receives `{{ .ci_failure }}` on CI-triggered turns and `{{ .review_comments }}` on review-triggered turns.

For CI feedback configuration, see [Configure CI feedback](/guides/configure-ci-feedback/).

## Interaction with self-review

Self-review and review feedback operate at different lifecycle phases. Self-review runs inside the worker before exit, catching local issues (test failures, lint errors) with verification commands you configure. Review feedback runs after the worker exits, during the orchestrator's reconcile loop, catching human feedback left on the PR.

They do not conflict. Self-review catches problems before the PR is opened; review feedback handles comments after. Both can be active at the same time.

For self-review configuration, see [Configure self-review](/guides/configure-self-review/).

## Complete example

A full WORKFLOW.md with review feedback, CI feedback, GitHub Issues, and a prompt template that handles both continuation types:

`before_run` runs before every attempt, including the follow-up that a review comment or a CI failure triggers. It keeps the issue branch, creates it from `origin/main` only when neither the workspace nor the remote has it, and fast-forwards it to the remote copy. The follow-up starts from the code in the pull request. A branch reset to `origin/main` would lack that code, and the next push would drop its commits. When the workspace and the remote each hold commits that the other lacks, the hook fails the attempt and overwrites neither side.

````yaml
---
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: myorg/myrepo
  active_states: [backlog, in-progress]
  terminal_states: [done, wontfix]
  handoff_state: review
  in_progress_state: in-progress

notifications:
  - kind: tracker_comment
    events: [session.started, session.completed, session.stopped, session.failed, budget.held]

agent:
  kind: claude-code
  command: claude
  max_turns: 5
  max_sessions: 3
  max_concurrent_agents: 2
  stall_timeout_ms: 300000

reactions:
  ci_failure:
    provider: github
    max_retries: 2
    max_log_lines: 50
    escalation: label
    escalation_label: needs-human
  review_comments:
    provider: github
    poll_interval_ms: 120000
    debounce_ms: 60000
    max_continuation_turns: 3
    escalation: label
    escalation_label: needs-human

hooks:
  after_create: |
    git clone --depth 1 --no-single-branch "https://${SORTIE_GITHUB_TOKEN}@github.com/myorg/myrepo.git" .
  before_run: |
    set -e
    git fetch origin
    branch="sortie/${SORTIE_ISSUE_IDENTIFIER}"
    git checkout "$branch" 2>/dev/null || git checkout -b "$branch" origin/main
    if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
      git merge --ff-only "origin/$branch"
    fi
  after_run: |
    set -e
    branch="sortie/${SORTIE_ISSUE_IDENTIFIER}"
    git add -A
    git diff --cached --quiet || git commit -m "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes"
    ahead=$(git rev-list --count "origin/main..$branch")
    [ "$ahead" -gt 0 ] || exit 0
    git push origin "$branch" --force-with-lease

    export GH_TOKEN="${SORTIE_GITHUB_TOKEN}"
    SHA=$(git rev-parse "$branch")
    PR_URL=$(gh pr create \
      --repo myorg/myrepo \
      --head "$branch" \
      --base main \
      --title "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes" \
      --body "Automated PR for ${SORTIE_ISSUE_IDENTIFIER}" \
      || gh pr view \
      --repo myorg/myrepo \
      "$branch" \
      --json url -q .url)
    PR_NUMBER=$(echo "$PR_URL" | grep -oE '[0-9]+$')

    mkdir -p .sortie
    cat > .sortie/scm.json <<EOF
    {
      "branch": "sortie/${SORTIE_ISSUE_IDENTIFIER}",
      "sha": "${SHA}",
      "pushed_at": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
      "pr_number": ${PR_NUMBER:-0},
      "owner": "myorg",
      "repo": "myrepo"
    }
    EOF
  timeout_ms: 120000

db_path: .sortie.db
---

You are a senior engineer working on {{ .issue.identifier }}.

## Task

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ if .issue.description }}
{{ .issue.description }}
{{ end }}

{{ if .ci_failure }}
## CI Failure

CI is failing on branch {{ .ci_failure.ref }}.
{{ .ci_failure.failing_count }} check(s) failed.

{{ if .ci_failure.log_excerpt }}
Failure log excerpt:
```
{{ .ci_failure.log_excerpt }}
```
{{ end }}

{{ range .ci_failure.check_runs }}{{ if eq .conclusion "failure" }}
- {{ .name }}: FAILED{{ if .details_url }} ({{ .details_url }}){{ end }}
{{ end }}{{ end }}

Diagnose the CI failure and fix the code. Do not modify CI workflow files.
{{ end }}

{{ if .review_comments }}
## Review Comments to Address

A human reviewer left feedback on your PR. Address each comment:

{{ range .review_comments }}
### {{ .reviewer }} on {{ .file }}{{ if .start_line }} (line {{ .start_line }}{{ if .end_line }}-{{ .end_line }}{{ end }}{{ if .outdated }} of an earlier version{{ end }}){{ end }}

{{ .body }}

{{ end }}

After addressing all comments, commit and push your changes.
{{ end }}

{{ if .run.is_continuation }}
Resuming turn {{ .run.turn_number }}/{{ .run.max_turns }}.
{{ end }}
````

When the branch holds commits that `origin/main` lacks, whether the agent or the hook made them, the `after_run` hook pushes it, creates a PR (or finds the existing one), extracts the PR number, and writes all required fields to `.sortie/scm.json`. A failed push fails the hook before it writes the file. This populates the data that both CI feedback and review feedback need.

## Verify review feedback

### Logs

Search for key messages that trace the review feedback lifecycle:

```bash
# Review comments detected and dispatch scheduled
grep "review comments detected" sortie.log

# Outdated comments judged to need no run (debug level)
grep "outdated comments reach no run" sortie.log

# Debounce active: comments within the window
grep "review comments within debounce window" sortie.log

# Comments already acted on, nothing to do (debug level)
grep "not acting on review comments for this fingerprint" sortie.log

# A park, a budget, or the issue's state holds the fix (debug level)
grep "issue on hold, deferring" sortie.log

# Turn cap spent and a new comment arrived, escalation triggered
grep "review fix continuation turns exhausted" sortie.log

# Changed set holds no comment an earlier run was given, nothing dispatched or escalated (debug level)
grep "comment set already handed off, not dispatching" sortie.log

# Set covered only by the turn that is still running, judged again after it exits (debug level)
grep "comment set held by a running turn, not dispatching" sortie.log

# New run started without its pending comments
grep "fresh run not given review comments" sortie.log
```

### Dashboard and status API

When the HTTP server is running, each issue with an active review watch has a row with `kind` `review` in the `pending_reactions` list of `GET /api/v1/state`. The row shows why the watch waits (`wait`, which reads `debounce` while the debounce window is open), when it checks next (`next_poll_at`), how many continuation turns it has used (`used_attempts` of `max_attempts`), and how many comments the last check found (`last_check`). The call takes an [API token](/guides/create-api-tokens/#create-a-token). A new installation serves neither it nor the dashboard until you [set up sign-in](/guides/set-up-sign-in/). See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) for the fields.

### Prometheus metrics

These metrics are available when the HTTP server is enabled. Once sign-in is on, [a scrape needs a token](/guides/monitor-with-prometheus/).

| Metric | Labels | Description |
|---|---|---|
| `sortie_review_checks_total` | `result` (`dispatched`, `error`, `skipped`) | Review comment poll outcomes. |
| `sortie_review_escalations_total` | `action` (`label`, `comment`, `none`, `error`) | Escalation events. |

A healthy setup shows `sortie_review_checks_total{result="dispatched"}` incrementing when review comments arrive, with `error` counts staying flat. Persistent errors on the poll metric indicate a token or permissions problem. For the full metrics catalog, see [Prometheus metrics reference](/reference/prometheus-metrics/).

### SQLite fingerprints

The `reaction_fingerprints` table tracks which comment sets have been dispatched. This is what prevents duplicate dispatches across reconcile ticks and process restarts. The database is `.sortie.db` beside WORKFLOW.md unless `db_path` names another file, and on Linux and macOS a new one is readable only by the account that runs Sortie:

```bash
sqlite3 .sortie.db "SELECT * FROM reaction_fingerprints WHERE kind='review'"
```

Each row shows the issue ID, the `review` kind, the SHA-256 fingerprint of comment IDs, and whether it has been dispatched.

The `reaction_handoffs` table records which comments each issue's runs were given. A changed comment set starts a turn only when it holds an ID missing from this table:

```bash
sqlite3 .sortie.db "SELECT comment_id FROM reaction_handoffs WHERE kind='review' AND issue_id='<issue id>'"
```

Rows are never deleted, and the table starts empty after an upgrade, so a comment given before the upgrade can be given once more.

## Troubleshooting

If a comment is waiting and no review turn starts, see [why no fix starts](/guides/setup-pr-reactions/#a-check-is-red-or-a-comment-is-open-and-no-fix-starts).

### A reply did not reach the agent

For a reply on a line that has since changed, check these:

- On GitHub, submit the reply as part of a review that requests changes. A plain reply does not reach `review_comments`.
- On GitLab, the reply must come from a reviewer whose state on the merge request is still "requested changes". A reply from anyone else does not reach `review_comments`.
- A reply written before a person's push, while no run of the issue was live, is [dropped on purpose](/reference/reactions/#outdated-comments). Reply again.
- A reply published before you upgraded to a Sortie release that delivers outdated comments, or before Sortie first ran with its current database, is not delivered. Reply again.

### The agent keeps reacting to its own replies

Give the agent its own account, one that is not a bot account, is not in `reactions.bot_review.bot_usernames`, and is not a reviewer requesting changes. See [outdated comments](/reference/reactions/#outdated-comments) for the loop this breaks.

## Configuration reference

All `reactions.review_comments` fields in one place:

| Field | Type | Default | Description |
|---|---|---|---|
| `provider` | string | _(required)_ | SCM adapter kind. One of `"github"`, `"gitea"`, or `"gitlab"`. Presence activates the feature. |
| `escalation` | string | `"label"` | Escalation strategy: `"label"`, `"none"`, or the deprecated `"comment"`. |
| `escalation_label` | string | `"needs-human"` | Label applied when `escalation` is `"label"`. Created on demand if the tracker does not already have it. |
| `poll_interval_ms` | integer | `120000` | Minimum ms between review polls per issue. Min: `30000`. |
| `debounce_ms` | integer | `60000` | Ms to wait after newest comment before dispatching. |
| `max_continuation_turns` | integer | `3` | Hard cap on review-triggered continuation turns before escalation. |
| `watch_window_ms` | integer | `1800000` | Ms a pending entry is kept, from its latest [watch restart](/reference/reactions/#retry-budgets), or from its creation when it has had none. Non-negative, not above `9223372036854`; `0` removes the bound. A standing escalation is never aged out. |

`max_retries` is also accepted, for schema consistency with the other reaction kinds, but `review_comments` does not consume it; the retry budget above is `max_continuation_turns`.

For the full WORKFLOW.md configuration reference including all sections, see [workflow config reference](/reference/workflow-config/).

## Related guides

- [Configure CI feedback](/guides/configure-ci-feedback/): CI pipeline failure detection and agent retry loop
- [Configure self-review](/guides/configure-self-review/): pre-PR agent review with verification commands
- [Configure retry behavior](/guides/configure-retry-behavior/): `max_sessions`, backoff, stall detection
- [Setup workspace hooks](/guides/setup-workspace-hooks/): hook scripts, `scm.json` population, environment variables
- [Write a prompt template](/guides/write-prompt-template/): template syntax, continuation context keys
- [Connect to GitHub](/guides/connect-to-github/): GitHub adapter setup, token scopes
- [Prometheus metrics reference](/reference/prometheus-metrics/): review and escalation metrics
- [Workflow config reference](/reference/workflow-config/): `reactions.review_comments` field reference
