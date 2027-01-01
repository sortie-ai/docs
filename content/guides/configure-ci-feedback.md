---
title: "How to Configure CI Feedback"
linkTitle: "Configure CI Feedback"
description: "Configure CI feedback in Sortie: detect CI failures on agent branches, inject context into prompts, tune retries and log fetching, and set escalation."
author: Sortie AI
date: 2026-04-04
weight: 150
url: /guides/configure-ci-feedback/
---
CI feedback closes the loop between your CI pipeline and Sortie's agents. When a CI pipeline fails on a branch that an agent pushed, Sortie detects the failure, injects failure context into the agent's prompt, and dispatches a continuation run so the agent can fix the problem. If the agent can't fix it after repeated attempts, Sortie escalates to a human. This guide walks you through activating CI feedback, tuning its behavior, and verifying it works.

## Prerequisites

- Sortie running with the GitHub, Gitea, or GitLab tracker adapter (`tracker.kind: github`, `gitea`, or `gitlab`), see [Connect to GitHub](/guides/connect-to-github/), [Connect to Gitea](/guides/connect-to-gitea/), or [Connect to GitLab](/guides/connect-to-gitlab/)
- A branch-per-issue hook workflow that pushes commits, see [Setup workspace hooks](/guides/setup-workspace-hooks/)
- CI configured on the repository (GitHub Actions, Gitea Actions, GitLab CI/CD, or any system that reports through the forge's status API)
- An access token with the scope the CI provider needs for its status route: GitHub needs `repo`; see the [GitLab adapter reference](/reference/adapter-gitlab/#scm-and-ci-surface) and the [Gitea adapter reference](/reference/adapter-gitea/#scm-and-ci-surface) for their scopes
- A source-control adapter, resolved from `reactions.ci_failure.provider` when no other [PR reaction](/guides/setup-pr-reactions/) configures one; every active reaction's provider must then agree, or `sortie validate` reports a mismatch offline and Sortie exits at startup

## Activate CI feedback

CI feedback is disabled by default. Add a `reactions.ci_failure` block with a `provider` field to your WORKFLOW.md front matter to activate it:

```yaml
reactions:
  ci_failure:
    provider: github
```

There is no `enabled` flag. Presence of `provider` activates the feature; absence disables it.

Once activated, Sortie hooks into the worker exit path. After each normal worker exit where the agent pushed code and the workspace's `.sortie/scm.json` carries a pull request number, an owner, a repository, and a branch, the orchestrator records a pending CI watch for that pull request. On each reconcile tick, it resolves the pull request's current head and polls CI status for that head. The common outcomes are:

- **Passing.** CI is green. The CI-fix attempt counter resets to zero, a standing escalation ends, and Sortie keeps watching that pull request, so a commit pushed afterward is still observed.
- **Pending.** Checks are still running. Sortie re-checks on the next tick.
- **Failing.** At least one check failed. Sortie dispatches a continuation run with failure context injected into the prompt.

By default the issue moves to `tracker.handoff_state` when the run ends, while the checks may still be running. To pass it to reviewers after they finish, [wait for CI before review](/guides/wait-for-ci-before-review/). With that [handoff hold](/reference/reactions/#handoff-hold) on, a failed check starts a CI fix before the issue moves, and after the handoff only a required check starts one.

Sortie pauses the watch while its CI fix is queued or running and resumes it when the run ends. If the same commit is still red, another fix follows while tries remain. If the checks are red and no fix starts, see [why no fix starts](/guides/setup-pr-reactions/#a-check-is-red-or-a-comment-is-open-and-no-fix-starts).

The watch is bounded by `watch_window_ms` (default twenty-four hours), measured from the pull request's last recorded commit rather than from when the watch started (a [hold](/reference/reactions/#held-fix-reactions) or a dropped fix can move that start later). Reaching that age drops the entry with a log warning and no escalation, except while a handoff hold is on the issue, where `hold_timeout_ms` bounds the wait instead; a value of `0` removes the bound. An entry with a standing escalation is never dropped by the window.

If you don't see CI feedback triggering, check that your `after_run` hook writes `.sortie/scm.json` with `pr_number`, `owner`, `repo`, and `branch` all present. A workspace whose metadata carries a branch but no pull request identity logs `ci watch not seeded: workspace metadata missing pull request identity` at debug level; grep your logs for it to confirm this is the cause.

## Configure retry limits

```yaml
reactions:
  ci_failure:
    provider: github
    max_retries: 2  # default 2
```

`max_retries` controls how many CI-fix continuation dispatches Sortie attempts per issue before escalating. Default: 2. Set to 0 to escalate on the first CI failure without retrying.

Each CI failure that triggers a new dispatch increments the counter. If the agent fixes the issue and CI passes, the counter resets to zero. When the counter reaches `max_retries` and CI is still red, Sortie escalates via the configured strategy and releases its claim on the issue, unless a worker is running for it. The counter stops at `max_retries`.

Sortie keeps watching the pull request after it escalates, but applies the escalation once per commit: while the checks stay red on the same commit, a recheck repeats nothing, keeps the time the escalation began, and does not count as a session against `agent.max_sessions`. The escalation survives a restart, so a restart does not give the agent a second round of fixes or apply the label again.

The escalation ends when a check of the pull request passes (with the handoff hold on, when the required checks pass), a new commit lands on it, the pull request merges or closes, or you move the issue out of `tracker.handoff_state`. To give the agent more tries instead, raise `max_retries`: the CI reaction re-reads it on every tick, and a budget escalation ends at the next failing check, which dispatches the next fix. See [standing escalations](/reference/reactions/#standing-escalations) for every fact that ends one.

A commit landing on the pull request afterward restores the attempt budget when Sortie can establish that the commit is not its own work, so an agent cannot extend its own budget by pushing; applying the configured fix label re-arms an escalated pull request by hand.

## Configure log fetching

```yaml
reactions:
  ci_failure:
    provider: github
    max_log_lines: 50  # default 50; 0 = disable
```

`max_log_lines` sets how many log lines of the first failing check run go into the failure context. Default: 50. Set to 0 to disable log fetching.

The lines come from the step that failed, not from the end of the whole job. A step longer than the limit shows the command it ran and its last lines, with `[sortie]` lines marking what was left out. Raise the limit when the failures in your pipeline need more output than the last lines of a step to diagnose. Lower it to keep prompts small. The `[sortie]` lines do not count toward the limit.

When log fetching is disabled, the agent still receives structured failure data (which checks failed, their names, statuses, and details URLs). It won't receive the raw log output. Disabling is useful when CI logs contain sensitive data you don't want entering agent prompts, or when you're operating at scale and want to reduce API calls. On GitHub, each failing check costs two additional API requests: one for the job's step list and one for its log.

## Choose an escalation strategy

```yaml
reactions:
  ci_failure:
    provider: github
    escalation: label              # "label" (default) or "none"
    escalation_label: needs-human  # default "needs-human"
```

When CI-fix retries are exhausted, Sortie escalates with one of these strategies:

| Strategy | Behavior |
|---|---|
| `label` (default) | Adds `escalation_label` (default `needs-human`) to the issue. A label the tracker does not have yet is created. |
| `none` | Adds no label. |

Both strategies cancel any pending retry and release the claim on the issue, unless a worker is running for it; that worker's exit then decides the claim. The issue won't be re-dispatched until its tracker state changes.

Every escalation also emits the `escalation.ci_failure` event. To get a comment on the issue with failure details (how many CI-fix attempts were made, which checks failed, and links to their detail pages), list the event in a `tracker_comment` entry. The same event can go to Slack or a webhook:

```yaml
reactions:
  ci_failure:
    provider: github
    escalation: none

notifications:
  - kind: tracker_comment
    events: [escalation.ci_failure]
```

The older `escalation: comment` still works but is deprecated. See [how to route notifications](/guides/route-notifications/) for the full set of events.

`escalation_label` only applies when `escalation` is `label`. To choose the label's color and description, create it in advance with `gh`:

```bash
gh label create needs-human --repo myorg/myrepo --color "D93F0B"
```

## How Sortie finds the repository and branch

CI feedback needs credentials, a repository to query, and a ref to check. You don't need extra config for any of them.

**Credentials** come from the tracker adapter. When `reactions.ci_failure.provider` matches `tracker.kind`, CI feedback reuses the `api_key` and `endpoint` in the `tracker` block. No additional configuration needed.

**The repository and the pull request identity** come from `.sortie/scm.json` in the workspace. CI feedback reads the repository named by its `owner` and `repo`, never `tracker.project`, so issues can be tracked in one repository while pull requests open in another. Your `after_run` hook writes this file after pushing code and opening the pull request. CI feedback needs `pr_number`, `owner`, and `repo` alongside `branch`; all four fields must be present for Sortie to seed a CI watch, and `branch` and `sha` alone do not qualify:

```json
{"branch": "sortie/PROJ-123", "sha": "abc123def456", "pushed_at": "2026-04-10T12:00:00Z", "pr_number": 42, "owner": "myorg", "repo": "myrepo"}
```

Once the watch is seeded, the orchestrator resolves the pull request's current head itself, through the SCM adapter, on every poll, rather than reading a ref recorded once. The `pushed_at` timestamp is used only by startup recovery for handoff-stage issues. It determines whether a previously pushed branch is still fresh enough to re-poll after a restart. If absent, recovery falls back to the agent run's `completed_at` time. See [Recover work across restarts](/guides/resume-sessions-across-restarts/) for the recovery model.

Here's an `after_run` hook that pushes, opens a pull request, and writes the SCM metadata. It commits whatever the agent left uncommitted, then publishes the branch if it holds commits that `origin/main` lacks, including commits the agent made itself. If the push fails, or the pull request can be neither created nor found, the hook fails without writing the file, and Sortie logs `after_run hook failed`.

```bash
set -e
branch="sortie/${SORTIE_ISSUE_IDENTIFIER}"
git add -A
git diff --cached --quiet || git commit -m "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes"
ahead=$(git rev-list --count "origin/main..$branch")
[ "$ahead" -gt 0 ] || exit 0
git push origin "$branch" --force-with-lease

export GH_TOKEN="${SORTIE_GITHUB_TOKEN}"   # hooks do not inherit GH_TOKEN
SHA=$(git rev-parse "$branch")
PR_URL=$(gh pr create \
  --repo myorg/myrepo \
  --head "$branch" \
  --base main \
  --title "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes" \
  --body "Automated PR for ${SORTIE_ISSUE_IDENTIFIER}" \
  || gh pr view "$branch" \
  --repo myorg/myrepo --json url -q .url)
PR_NUMBER=$(echo "$PR_URL" | grep -oE '[0-9]+$')
PUSHED_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)

mkdir -p .sortie
cat > .sortie/scm.json <<EOF
{"branch":"sortie/${SORTIE_ISSUE_IDENTIFIER}","sha":"${SHA}","pushed_at":"${PUSHED_AT}","pr_number":${PR_NUMBER:-0},"owner":"myorg","repo":"myrepo"}
EOF
```

If `.sortie/scm.json` is absent, is missing the pull request identity, or fails Sortie's directory and symlink checks on the workspace, `.sortie`, or the file itself (rejected for security), CI feedback is skipped for that run.

## What the agent sees

On a CI-fix dispatch, Sortie injects failure context through the `{{ .ci_failure }}` template variable. The variable is set on every turn of the CI-fix run and is `nil` on normal dispatches and non-CI retries, so your template can conditionally render it.

The `ci_failure` object contains:

| Field | Type | Description |
|---|---|---|
| `status` | string | Always `"failing"` in this context. |
| `check_runs` | list | Individual check runs with `name`, `status`, `conclusion`, `details_url`. |
| `log_excerpt` | string | Output of the failing step of the first failing check, or the end of its job log when that step cannot be found. Empty when log fetching is disabled. |
| `failing_count` | integer | Number of failing checks. |
| `ref` | string | The git ref (branch or SHA) that was checked. |

A template needs no block to act on a failure: without one, Sortie sends a built-in prompt that lists the failing checks and the log excerpt and asks the agent to fix the cause and push to the branch the checks ran on. To write your own instructions, add a conditional block to your prompt template. A block replaces the built-in prompt:

````jinja
{{ if .ci_failure }}
## CI Failure

CI is failing on {{ .ci_failure.ref }}.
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

Diagnose the failure, fix the code, and push.
Do not modify CI configuration.
{{ end }}
````

On GitHub, the excerpt for a failing test step looks like this, with the step's last lines shortened here:

```
[sortie] Output of the failing step "Run tests"; output from the rest of the job is left out.
##[group]Run go test -count=1 ./...
go test -count=1 ./...
shell: /usr/bin/bash -e {0}
##[endgroup]
[sortie] 212 lines omitted.
--- FAIL: TestReconcile (0.02s)
    reconcile_test.go:88: got 2 running entries, want 1
FAIL
FAIL	example.com/app/internal/orchestrator	1.204s
##[error]Process completed with exit code 1.
```

The first line tells the agent whether it reads the failing step or only the end of the job log. The [excerpt format reference](/reference/reactions/#reactionsci_failure) lists every form of that line. Your template can print the excerpt as it is.

A block like this one renders again on every turn of the CI-fix run. To send the failure details once, put the block's text inside `{{ if not .run.is_continuation }}`. On later turns the template then renders the same text with and without the failure, and Sortie sends the short built-in resume text in place of the template, which points the agent back to its first-turn instructions. For the rule behind that choice, see [built-in reaction prompts](/reference/workflow-config/#built-in-reaction-prompts).

For more on template syntax, see [Write a prompt template](/guides/write-prompt-template/).

## Interaction with existing retry logic

CI-fix dispatches are distinct from error retries and continuation retries. They use a separate counter and apply independently.

| Trigger | Delay | Counter | Backoff |
|---|---|---|---|
| Agent error (crash, timeout) | Exponential backoff | `agent.max_sessions` | `agent.max_retry_backoff_ms` |
| Agent success, issue still active | 1 second | `agent.max_sessions` | None |
| CI failure on pushed branch | 1 second | `reactions.ci_failure.max_retries` | None |

Both `reactions.ci_failure.max_retries` and `agent.max_sessions` are evaluated independently. When `max_retries` is used up, the CI escalation fires. When `max_sessions` is used up, the issue is held, and a waiting CI fix needs [more room than one extra session](/reference/reactions/#failing-checks-and-agentmax_sessions) to start. CI-fix dispatches use a fixed 1-second delay, not exponential backoff, because CI failures are a signal to try fixing code, not a sign of transient infrastructure problems.

If the agent signals `blocked` via `.sortie/status` during a CI-fix run, the issue is [parked](/concepts/agent-communication/) with the escalation label rather than merely released, because a CI-fix continuation drives the issue's state like any normal dispatch. Sortie keeps reading the checks but [starts no fix](/reference/reactions/#held-fix-reactions) until you release the park. For details on the agent-to-orchestrator protocol, see the [agent extensions reference](/reference/agent-extensions/).

Self-review and CI feedback address different failure classes at different points in the pipeline. Self-review runs inside the worker before exit, catching local issues (test failures, lint errors) with verification commands you configure. CI feedback runs after the worker exits and the code is pushed, catching integration failures reported through the CI provider's status API.

Both features can be active simultaneously with independent counters. Self-review runs first; CI feedback runs later. If self-review passes but CI later fails, the CI feedback loop triggers normally. For self-review configuration, see [how to configure self-review](/guides/configure-self-review/).

Unattended CI recovery follows the pull request's head for as long as the watch window allows. A commit that lands on the pull request after a passing result is evaluated like any other.

## Complete example

A full WORKFLOW.md with CI feedback, GitHub Issues, branch-per-issue hooks, and a prompt template that renders CI failure context:

`before_run` runs before every attempt, including the follow-up that a CI failure triggers. It keeps the issue branch, creates it from `origin/main` only when neither the workspace nor the remote has it, and fast-forwards it to the remote copy. The follow-up starts from the code in the pull request. A branch reset to `origin/main` would lack that code, and the next push would drop its commits. When the workspace and the remote each hold commits that the other lacks, the hook fails the attempt and overwrites neither side.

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
      || gh pr view "$branch" \
      --repo myorg/myrepo --json url -q .url)
    PR_NUMBER=$(echo "$PR_URL" | grep -oE '[0-9]+$')
    PUSHED_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)

    mkdir -p .sortie
    printf '{"branch":"sortie/%s","sha":"%s","pushed_at":"%s","pr_number":%s,"owner":"myorg","repo":"myrepo"}' \
      "${SORTIE_ISSUE_IDENTIFIER}" "${SHA}" "${PUSHED_AT}" "${PR_NUMBER:-0}" > .sortie/scm.json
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

{{ if .run.is_continuation }}
Resuming turn {{ .run.turn_number }}/{{ .run.max_turns }}.
{{ end }}
````

## Disable log fetching for API cost control

Set `max_log_lines: 0` to skip log fetching entirely:

```yaml
reactions:
  ci_failure:
    provider: github
    max_log_lines: 0
```

The agent still receives check run names, conclusions, and details URLs. On GitHub, log fetching costs two additional API requests per failing check; disabling it saves those requests. Useful when operating under rate limits or when your CI logs are too verbose to be helpful in a prompt.

## Verify CI feedback

### Logs

Search for key messages that trace the CI feedback lifecycle:

```bash
# CI status polled and passing
grep "CI passing" sortie.log

# CI failure detected, fix dispatch scheduled
grep "CI failure detected" sortie.log

# CI fix dispatch queued
grep "scheduling CI fix dispatch" sortie.log

# Retries exhausted, escalation triggered
grep "CI fix retries exhausted" sortie.log
```

### Dashboard and status API

When the HTTP server is running (default on port 7678), and after you [set up sign-in](/guides/set-up-sign-in/) on a new installation, the web dashboard lists an issue with a CI fix waiting under the **Retry scheduled** chip on [Overview](/reference/dashboard/#overview), and the issue page shows that retry as started by "CI fix". Runs with the status **CI failed** in [History](/reference/dashboard/#history) indicate CI failures that were detected.

The status API shows the watch itself. The row with `kind` `ci` in the `pending_reactions` list of `GET /api/v1/state` names the pull request, the verdict and failing checks of the last check (`last_check`), the fixes dispatched against `max_retries` (`used_attempts` and `max_attempts`), and `escalated_at` once the reaction has escalated for the current commit. The call takes an [API token](/guides/create-api-tokens/#create-a-token). See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) for the fields.

### Prometheus metrics

These metrics are available when the HTTP server is running (default on port 7678). Once sign-in is on, [a scrape needs a token](/guides/monitor-with-prometheus/).

| Metric | Labels | Description |
|---|---|---|
| `sortie_ci_status_checks_total` | `result` (`passing`, `pending`, `failing`, `error`) | CI status poll outcomes. |
| `sortie_ci_escalations_total` | `action` (`label`, `comment`, `none`, `error`) | Escalation actions taken. |
| `sortie_retries_total` | `trigger` (`ci_fix`) | CI-fix dispatches scheduled. |

A healthy CI feedback setup shows `sortie_ci_status_checks_total{result="passing"}` incrementing on every poll for as long as the watch continues, since a passing result keeps the pull request under watch rather than ending it. Expect occasional `failing` bumps that correlate with `sortie_retries_total{trigger="ci_fix"}` increments. Persistent `error` results on the status check metric indicate a token or permissions problem. For the full metrics catalog, see [Prometheus metrics reference](/reference/prometheus-metrics/).

## Configuration reference

For the full `reactions.ci_failure` field list, including `watch_window_ms` and its reload behavior, see the [reactions reference](/reference/reactions/#reactionsci_failure).

## Related guides

- [Configure retry behavior](/guides/configure-retry-behavior/): `max_sessions`, backoff, stall detection
- [Connect to GitHub](/guides/connect-to-github/): GitHub adapter setup, token scopes
- [Setup workspace hooks](/guides/setup-workspace-hooks/): hook scripts, environment variables
- [Write a prompt template](/guides/write-prompt-template/): template syntax, `{{ .ci_failure }}` variable
- [Agent extensions reference](/reference/agent-extensions/): `.sortie/status` protocol
- [State machine reference](/reference/state-machine/): claim lifecycle, retry states
- [Prometheus metrics reference](/reference/prometheus-metrics/): CI-related metrics
- [Error reference](/reference/errors/): CI error kinds
