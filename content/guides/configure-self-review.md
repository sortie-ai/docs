---
title: "How to Configure Self-Review"
linkTitle: "Configure Self-Review"
description: "Configure self-review in Sortie: run tests and linters before PR, let the agent review its own diff, tune iteration limits, and verify the loop."
author: Sortie AI
date: 2026-04-10
weight: 155
url: /guides/configure-self-review/
---
Self-review adds an orchestrator-controlled feedback loop between "agent finishes coding" and "worker exits." Before the code gets pushed and a PR opened, Sortie generates a workspace diff, runs your verification commands (tests, linters, type checkers), and feeds structured results back to the agent. The agent reviews the diff and test results, writes a verdict, and either passes or iterates. This catches regressions before they reach CI or human reviewers. The loop is bounded by a hard iteration cap, so a confused agent cannot spin forever.

## Prerequisites

- Sortie running with any tracker and agent adapter
- A workspace with git initialized (Sortie uses `git diff` for change detection)
- Verification commands available in the workspace environment (e.g. `go test`, `npm test`, `pytest`, etc.)

## Activate self-review

Self-review is disabled by default and adds zero overhead when off. Add a `self_review` block to your WORKFLOW.md front matter:

```yaml {hl_lines=[2,"3-6"]}
self_review:
  enabled: true
  verification_commands:
    - "go test ./..."
    - "go vet ./..."
```

Two fields are required for activation: `enabled: true` turns on the feature, and `verification_commands` lists the commands to run. Omitting `verification_commands` when enabled produces a config error.

Once activated, Sortie enters the self-review phase when the coding turn loop ends either because the turn budget (`agent.max_turns`) is exhausted or because the agent writes one of two signals to `.sortie/status`: the completion signal, `needs-human-review`, or the no-change declaration, `no-change-needed`. A `blocked` signal is never admitted to the phase, whatever `self_review.enabled` says.

The full gate is a conjunction: self-review is enabled, the issue is still in an active tracker state, the run has not been cancelled, and the session was dispatched normally rather than by a [label command](/reference/label-commands/) applied to a pull request. If any of these does not hold, the phase does not run and the worker exits as it would without self-review.

Self-review is also what a `no-change-needed` declaration is checked against: the phase's verification commands are what can falsify the claim that nothing needed changing. The declaration is confirmed only when the phase records exactly one iteration ending on a `pass` verdict with no failing verification result; any other outcome retracts it, and the run falls back to the ordinary handoff-evidence verdict as if the agent had declared nothing.

With `self_review.enabled: false`, no such check runs at all. A `no-change-needed` declaration is then taken on the agent's word. See [state machine reference: declaring that nothing needed changing](/reference/state-machine/#declaring-that-nothing-needed-changing) for the full mechanism.

The entire review loop runs inside the same worker goroutine, using the same agent session with full conversation context from the coding turns. The agent sees everything it wrote during coding and can reason about its own changes.

When `enabled` is absent or `false`, the worker skips the review phase entirely and exits as before.

## Configure verification commands

```yaml
self_review:
  enabled: true
  verification_commands:
    - "go test ./..."
    - "go vet ./..."
    - "golangci-lint run"
```

Commands run sequentially in the workspace directory, each with its own timeout. All commands run regardless of previous failures: if `go test` exits non-zero, `go vet` and `golangci-lint` still execute. The agent sees all results together, which gives it the full picture rather than a single point of failure.

If a command binary is not found on PATH, Sortie records an execution error and continues with the remaining commands. The review prompt shows the error, so the agent knows the command was not available rather than passing silently.

Commands follow the same trust model as workspace hooks: they come from WORKFLOW.md (version-controlled, operator-controlled config) and are not overridable via environment variables.

Each command's process group is torn down when it exits, whatever its exit status, so nothing it leaves running survives into the next iteration. This matters here because a command re-runs on every review iteration, up to `max_iterations` times within one worker run: a server a test suite backgrounds and forgets would otherwise still be listening when the next iteration starts it again. See [why hooks do not keep processes alive](/concepts/isolation/#why-hooks-do-not-keep-processes-alive) for the reasoning; verification commands follow the same rule.

## Configure iteration limits

```yaml
self_review:
  enabled: true
  max_iterations: 3          # default 3; range 1-10
  verification_commands:
    - "go test ./..."
```

`max_iterations` sets the hard cap on review cycles. Default: 3. Range: 1 to 10.

Each iteration consists of one review turn and, if the verdict is "iterate," one fix turn. So `max_iterations: 3` means up to 5 additional agent turns in the worst case (3 review + 2 fix). Going higher costs tokens with diminishing returns for most tasks.

When the cap is reached without a "pass" verdict, the worker exits normally. The review metadata records `cap_reached: true` and gets persisted in run history. This is logged as a warning, not an error, because the iteration cap is a budget guard, not a failure signal.

Setting `max_iterations: 1` is valid for a lightweight "check once, no retry" setup. The agent reviews once but gets no fix turn if it finds issues.

## Configure diff and timeout limits

```yaml {hl_lines=[3,4]}
self_review:
  enabled: true
  max_diff_bytes: 102400          # default 100 KB
  verification_timeout_ms: 120000 # default 2 min per command
  verification_commands:
    - "go test ./..."
```

| Field | Default | Description |
|---|---|---|
| `max_diff_bytes` | `102400` (100 KB) | Max bytes of diff included in the review prompt. Larger diffs are truncated with a note in the prompt. Tune relative to your agent's context window. |
| `verification_timeout_ms` | `120000` (2 min) | Per-command timeout. A command that times out is killed (entire process group); the agent sees "TIMED OUT" in the review prompt. A command that exits on its own has its process group torn down too; see [verification command process lifetime](/reference/workflow-config/#verification-command-process-lifetime). |

A verification command timing out is not the same as the review or fix turn itself running long. Both are bounded by the workflow-wide `agent.turn_timeout_ms`, the same field that bounds coding turns rather than a setting of its own for self-review. Unlike every other way this loop can end, a review or fix turn that exceeds it fails the attempt outright, and the attempt is retried rather than the loop degrading and continuing.

Verification command output is capped at 64 KB per stream (stdout and stderr independently). A runaway test suite that dumps megabytes of output will not blow up agent memory or prompt size.

## The `reviewer` field

```yaml
self_review:
  enabled: true
  reviewer: "same"   # default; only supported value
  verification_commands:
    - "go test ./..."
```

`reviewer` controls which agent runs the review turns. The only supported value is `"same"`, which reuses the existing session from the coding turns. The agent has full conversation context, including the task prompt and every turn it took while coding. Other values produce a config error.

## How the review loop works

Here is what happens once self-review activates, step by step:

1. The agent completes its coding turns, either by exhausting the turn budget or by writing `needs-human-review` to `.sortie/status`. If the loop ended because the agent wrote the signal, Sortie deletes `.sortie/status` before the phase's first read, so a reader inspecting the workspace mid-run does not find the file that triggered entry.
2. Sortie runs `git add --intent-to-add .` then `git diff HEAD` in the workspace to capture all changes: modified files, new files, and deletions. The intent-to-add step ensures newly created files appear in the diff.
3. Sortie runs each verification command sequentially, capturing exit codes, stdout, and stderr per command.
4. Sortie assembles a review prompt containing the original issue description, the workspace diff, and all verification results with their exit codes and output.
5. The agent gets a review turn in the same session. It is instructed to analyze the diff and verification results, then write `.sortie/review_verdict.json` with a verdict of `"pass"` or `"iterate"`.
6. Sortie reads the verdict file. On `"pass"`, the loop ends. On `"iterate"` (or if the verdict file is missing or malformed), the agent gets a fix turn with a prompt listing the specific issues, then the cycle repeats from step 2.
7. After the loop, Sortie writes `.sortie/review_summary.md` with a human-readable summary of iterations, verdicts, and verification outcomes.

If the agent fails to write a valid verdict file on non-final iterations, Sortie treats it as "iterate" and gives the agent another chance. On the final iteration, a missing or invalid verdict terminates the loop with `final_verdict: "none"` and `cap_reached: true`. Sortie will not promote a missing verdict to "pass."

## What `.sortie/status` means during review

The recognized values mean something different here than they do in the coding turns. Writing `needs-human-review` during a review or fix turn does not end the phase early and does not substitute for a verdict file. The review prompt injected during the phase tells the agent as much on every iteration.

Writing `no-change-needed` during a review or fix turn is unaddressed by that prompt, but the phase itself treats it no differently from an in-phase `needs-human-review`: it does not end the phase and does not substitute for a verdict. Writing `blocked` still ends the phase, and it converts the run's exit to the blocked disposition, whichever admission brought the run into the phase.

Sortie removes the file after each review turn and each fix turn that reports any of these values, so nothing the agent writes during the phase is left behind for the `after_run` hook or for a later `cat` of the workspace. The `blocked` signal that ended the phase is removed with the rest; what records it is the run's blocked exit, not the file.

## What the agent sees

**Review turn.** The review prompt includes:

- The original task title and description
- The full workspace diff (or a truncation note if it exceeds `max_diff_bytes`)
- Per-command verification results: exit code, duration, timeout status, stdout, stderr
- On iteration 2+, a note that this is a follow-up review

The prompt instructs the agent to write a structured JSON verdict file. The verdict format:

```json {filename=".sortie/review_verdict.json"}
{
  "verdict": "pass",
  "summary": "All tests pass, implementation matches the task requirements.",
  "issues": []
}
```

Or, when something needs fixing:

```json {filename=".sortie/review_verdict.json"}
{
  "verdict": "iterate",
  "summary": "Test TestFoo/bar fails due to missing nil check.",
  "issues": [
    {
      "file": "internal/handler.go",
      "line": 42,
      "severity": "error",
      "message": "Nil pointer dereference when input is empty."
    }
  ]
}
```

**Fix turn.** Between iterations, the agent receives a brief prompt listing the specific issues from the previous verdict and instructing it to fix them. The conversation history from the review turn is preserved, so the agent has full context without needing it repeated.

## Interaction with CI feedback

Self-review and CI feedback are complementary features that catch different failure classes at different points in the pipeline.

| Phase | When | Signal source |
|---|---|---|
| Self-review | Inside worker, before exit | Local commands (tests, linters) |
| CI feedback | After worker exit, reconcile loop | Remote CI pipeline, read through the forge's status API |

Self-review catches local issues before the code is pushed. CI feedback catches integration issues after push. Both can be active simultaneously with independent counters. If self-review passes but CI later fails, the CI feedback loop triggers normally.

For CI feedback configuration, see [Configure CI feedback](/guides/configure-ci-feedback/).

## Interaction with hooks and handoff

Self-review runs after the coding turns and before the worker tears down the session, which means it runs before `after_run` hooks and before handoff transitions. The sequence:

```
coding turns → status read → self-review phase → session teardown → after_run hook → worker exit disposition
```

The phase's turns count toward the run's completed turns alongside the coding turns. A run admitted to the phase because it exhausted the turn budget, or because the agent wrote `needs-human-review`, takes exactly the disposition it would have taken without the phase; what changes is the work performed before that disposition is computed.

Two exceptions: a `blocked` signal written during the phase converts the exit to the blocked disposition on any admission, and a run admitted by a `no-change-needed` declaration takes a *different* disposition depending on what the phase finds: the declaration stands, bypassing the ordinary evidence check, only when the phase confirms it; otherwise it is retracted and the run falls back to the disposition it would have taken with no declaration at all.

A third exception sits outside the phase's own signals. When [`agent.max_tokens`](/reference/workflow-config/#agent) is set and its in-flight check cuts the phase short, or keeps it from starting after the run was otherwise admitted, the run exits recorded `budget_stopped` instead of whatever disposition the phase's own outcome would have produced, and it makes no handoff transition. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue) for what triggers that stop.

The `after_run` hook environment includes two self-review variables:

| Variable | Values |
|---|---|
| `SORTIE_SELF_REVIEW_STATUS` | `"disabled"`, `"passed"`, `"cap_reached"`, `"error"` |
| `SORTIE_SELF_REVIEW_SUMMARY_PATH` | Absolute path to `.sortie/review_summary.md` |

Your hook can read the summary and include it in a PR description or comment. The example below shows how.

## Complete example

A full WORKFLOW.md with self-review, CI feedback, GitHub Issues, branch-per-issue hooks, and a prompt template. Self-review runs tests and linters before exit; the `after_run` hook pushes the branch when it holds commits that `origin/main` lacks, creates a PR or finds the existing one, and records it in `.sortie/scm.json`. A PR that the hook creates carries the review summary in its body when one is available; an existing PR keeps its body. Sortie watches CI only when the file holds `branch`, `pr_number`, `owner`, and `repo`. When the hook can neither create nor find the PR, it fails without writing the file, and Sortie logs the output of `gh` with the failure.

`before_run` runs before every attempt, including the follow-up that a CI failure triggers. It keeps the issue branch, creates it from `origin/main` only when neither the workspace nor the remote has it, and fast-forwards it to the remote copy. The follow-up starts from the code in the pull request. A branch reset to `origin/main` would lack that code, and the next push would drop its commits. When the workspace and the remote each hold commits that the other lacks, the hook fails the attempt and overwrites neither side.

````yaml {hl_lines=["23-31"]}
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

self_review:
  enabled: true
  max_iterations: 3
  verification_commands:
    - "go test ./..."
    - "go vet ./..."
    - "golangci-lint run ./..."
  verification_timeout_ms: 180000   # 3 min per command
  max_diff_bytes: 102400            # 100 KB

reactions:
  ci_failure:
    provider: github
    max_retries: 2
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

    # Include self-review summary in PR body when available.
    PR_BODY="Automated changes for ${SORTIE_ISSUE_IDENTIFIER}."
    if [ "${SORTIE_SELF_REVIEW_STATUS}" = "passed" ] && \
       [ -f "${SORTIE_SELF_REVIEW_SUMMARY_PATH}" ]; then
      REVIEW_SUMMARY=$(cat "${SORTIE_SELF_REVIEW_SUMMARY_PATH}")
      PR_BODY="${PR_BODY}

    ${REVIEW_SUMMARY}"
    elif [ "${SORTIE_SELF_REVIEW_STATUS}" = "cap_reached" ] && \
         [ -f "${SORTIE_SELF_REVIEW_SUMMARY_PATH}" ]; then
      REVIEW_SUMMARY=$(cat "${SORTIE_SELF_REVIEW_SUMMARY_PATH}")
      PR_BODY="${PR_BODY}

    > **Warning:** Self-review hit the iteration cap without passing.

    ${REVIEW_SUMMARY}"
    fi

    # gh's stderr stays visible: Sortie logs it when the hook fails.
    PR_URL=$(gh pr create \
      --repo myorg/myrepo \
      --head "$branch" \
      --base main \
      --title "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes" \
      --body "${PR_BODY}" || gh pr view "$branch" \
      --repo myorg/myrepo --json url -q .url)
    PR_NUMBER=$(echo "$PR_URL" | grep -oE '[0-9]+$')
    PUSHED_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)

    mkdir -p .sortie
    printf '{"branch":"sortie/%s","sha":"%s","pushed_at":"%s","pr_number":%s,"owner":"myorg","repo":"myrepo"}' \
      "${SORTIE_ISSUE_IDENTIFIER}" "${SHA}" "${PUSHED_AT}" "${PR_NUMBER}" > .sortie/scm.json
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

The `self_review` block sits alongside other top-level config. The review loop runs after coding turns and before the `after_run` hook, so by the time the hook pushes code and creates the PR, the review summary is ready to embed.

## Verify self-review

Three approaches to confirm self-review is working.

### Logs

Search for key messages that trace the review lifecycle:

```bash
# Review loop started
grep "self-review" sortie.log | grep "started"

# Review passed on an iteration
grep "self-review passed" sortie.log

# Agent requested changes
grep "self-review iterate" sortie.log

# Iteration cap reached without passing
grep "self-review cap reached" sortie.log
```

Self-review logs include `issue_id`, `issue_identifier`, and iteration-scoped context fields, so you can trace a specific issue's review history.

### Prometheus metrics

Four self-review metrics are available when the HTTP server is enabled:

| Metric | Labels | Description |
|---|---|---|
| `sortie_self_review_iterations_total` | `verdict` (`pass`, `iterate`, `none`) | Count of review iterations by outcome. |
| `sortie_self_review_sessions_total` | `final_verdict` (`pass`, `iterate`, `none`) | Count of completed review sessions by final outcome. |
| `sortie_self_review_cap_reached_total` | _(none)_ | Count of sessions that hit the iteration cap without passing. |
| `sortie_self_review_verification_duration_seconds` | `command` | Per-command verification wall-clock duration. |

A healthy setup shows `sortie_self_review_sessions_total{final_verdict="pass"}` climbing steadily. If `cap_reached_total` grows faster than `sessions_total`, your verification commands or iteration budget may need tuning. For the full metrics catalog, see [Prometheus metrics reference](/reference/prometheus-metrics/).

### Run history

Each run that went through self-review stores the full review audit trail as JSON in the `review_metadata` column of the `run_history` table: per-iteration diff size, verification results (exit codes, stdout, stderr), verdicts, and parse errors. The column is `NULL` when self-review was not configured or did not run. The dashboard and the status API do not show it; read it from the SQLite database directly. On Linux and macOS, only the account that runs Sortie can read a database file that Sortie created, so run the command as that account:

```bash
sqlite3 .sortie.db "SELECT review_metadata FROM run_history WHERE review_metadata IS NOT NULL ORDER BY started_at DESC LIMIT 1" | python3 -m json.tool
```

The stored object has these fields; in every text field, credentials Sortie knows about appear as `[redacted]` (see [secrets and credential handling](/concepts/security/#secrets-and-credential-handling)):

| Field | Type | Description |
|---|---|---|
| `enabled` | boolean | `true` when self-review was configured and ran. |
| `iterations` | array | Per-iteration records (see below). |
| `total_iterations` | integer | Number of review iterations completed. |
| `final_verdict` | string | Verdict of the last iteration: `"pass"` or `"iterate"`, or `"none"` when no iteration ran or the last one has no verdict. |
| `cap_reached` | boolean | `true` when the iteration cap was reached without a `"pass"` verdict. |

Each element in `iterations`:

| Field | Type | Description |
|---|---|---|
| `iteration` | integer | 1-based iteration number. |
| `diff_size_bytes` | integer | Size of the diff in bytes before truncation. |
| `diff_truncated` | boolean | `true` when the diff was truncated to `max_diff_bytes`. |
| `verification_results` | array | Outcome of each verification command (see below). |
| `verdict` | string | Parsed verdict from the agent: `"pass"` or `"iterate"`. Empty when no verdict was read: the verdict file was missing, unparseable, or held another value, or the iteration stopped before reading it. |
| `verdict_raw` | string | Raw content of the verdict file. Omitted when `verdict` is empty. |
| `verdict_parse_error` | string | Why the iteration has no verdict or stopped early: the verdict file was missing, unreadable, unparseable, or held an unrecognized verdict; the review turn failed; the fix turn timed out; or the agent reported `blocked`. Omitted otherwise. |

Each element in `verification_results`:

| Field | Type | Description |
|---|---|---|
| `command` | string | The shell command that was executed. |
| `exit_code` | integer | Process exit code. `0` on success; `-1` when the command could not be started, timed out, or did not exit normally. |
| `stdout` | string | Captured standard output, truncated to 65536 bytes. |
| `stderr` | string | Captured standard error, truncated to 65536 bytes. |
| `duration_ms` | integer | Wall-clock execution time in milliseconds. |
| `timed_out` | boolean | `true` when the command exceeded `verification_timeout_ms`, including when the timeout passed before the command's process started. |
| `execution_error` | string | Set when Sortie could not start the command or could not collect its exit status. Omitted when the command ran and exited, whatever its exit code. Commands run through `sh -c`, so a command that is not found shows up as a non-zero `exit_code` with the shell's message in `stderr`, not here. |

Example `review_metadata` for a session that passed on the second iteration:

```json
{
  "enabled": true,
  "iterations": [
    {
      "iteration": 1,
      "diff_size_bytes": 4520,
      "diff_truncated": false,
      "verification_results": [
        {
          "command": "go test ./...",
          "exit_code": 1,
          "stdout": "",
          "stderr": "--- FAIL: TestExample (0.00s)",
          "duration_ms": 3400,
          "timed_out": false
        },
        {
          "command": "go vet ./...",
          "exit_code": 0,
          "stdout": "",
          "stderr": "",
          "duration_ms": 820,
          "timed_out": false
        }
      ],
      "verdict": "iterate",
      "verdict_raw": "{\"verdict\": \"iterate\", \"summary\": \"TestExample fails\"}"
    },
    {
      "iteration": 2,
      "diff_size_bytes": 4800,
      "diff_truncated": false,
      "verification_results": [
        {
          "command": "go test ./...",
          "exit_code": 0,
          "stdout": "",
          "stderr": "",
          "duration_ms": 3100,
          "timed_out": false
        },
        {
          "command": "go vet ./...",
          "exit_code": 0,
          "stdout": "",
          "stderr": "",
          "duration_ms": 790,
          "timed_out": false
        }
      ],
      "verdict": "pass",
      "verdict_raw": "{\"verdict\": \"pass\", \"summary\": \"All checks pass\"}"
    }
  ],
  "total_iterations": 2,
  "final_verdict": "pass",
  "cap_reached": false
}
```

[`sortie stats`](/reference/cli/#stats) aggregates this column across runs in its self-review section.

## Configuration reference

All `self_review` fields at a glance:

| Field | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `false` | Activates the self-review loop. |
| `verification_commands` | string list | _(none)_ | Shell commands to run each iteration. Required when enabled. |
| `max_iterations` | integer | `3` | Hard cap on review cycles. Range: 1-10. |
| `verification_timeout_ms` | integer | `120000` (2 min) | Per-command timeout in milliseconds. |
| `max_diff_bytes` | integer | `102400` (100 KB) | Max diff bytes in the review prompt. |
| `reviewer` | string | `"same"` | Which agent reviews. Only `"same"` is supported. |

For the full WORKFLOW.md configuration reference, see [workflow config reference](/reference/workflow-config/).

## Related guides

- [Configure CI feedback](/guides/configure-ci-feedback/): complementary CI-level feedback
- [Configure retry behavior](/guides/configure-retry-behavior/): `max_sessions`, backoff, stall detection
- [Setup workspace hooks](/guides/setup-workspace-hooks/): hook scripts, environment variables
- [Write a prompt template](/guides/write-prompt-template/): template syntax
- [Agent extensions reference](/reference/agent-extensions/): `.sortie/status` protocol
- [Prometheus metrics reference](/reference/prometheus-metrics/): self-review metrics
- [Workflow config reference](/reference/workflow-config/): all `self_review` fields
