---
title: "How to Set Up PR Reactions"
linkTitle: "Set Up PR Reactions"
description: "Set up Sortie's PR reaction framework: enable the reactions block, share PR metadata via .sortie/scm.json, configure auto-merge safely, and verify the loop."
author: Sortie AI
date: 2026-05-27
weight: 145
url: /guides/setup-pr-reactions/
---
Reactions are feedback loops that act on a Sortie-created pull request after the agent's first run hands off for human review. Each reaction kind watches one signal on the PR and responds: a CI failure or a "Request changes" review dispatches a fix continuation turn, and an approved, mergeable, green PR can be merged automatically.

This guide sets up the shared machinery every reaction needs (the `reactions` block, PR metadata, and a forge token), then walks through `auto_merge` in full, since it's the one kind that performs an irreversible action. For CI failures and review comments, it points you to their own guides.

## Prerequisites

- Sortie running with the GitHub, Gitea, or GitLab tracker adapter, or a registered SCM provider of one of those kinds, see [Connect to GitHub](/guides/connect-to-github/), [Connect to Gitea](/guides/connect-to-gitea/), or [Connect to GitLab](/guides/connect-to-gitlab/)
- A `handoff_state` configured on the tracker, so issues wait in a human-review state after the first run instead of going straight to terminal
- An agent or `after_run` hook that opens a PR and writes PR coordinates to `.sortie/scm.json`, see [Setup workspace hooks](/guides/setup-workspace-hooks/)
- A token the SCM adapter can write with: `repo` on GitHub, `write:repository` on Gitea, or `api` on GitLab (auto-merge needs more on a fine-grained GitHub token, covered below)

## Choose which reactions to enable

Reactions are opt-in. A kind stays inactive until you give it a `provider`, and omitting the `reactions` block disables every kind. Pick the kinds that match your workflow:

| Kind | Watches for | What Sortie does | Setup |
|---|---|---|---|
| `ci_failure` | A failing CI check on the pushed branch | Dispatches a fix continuation turn with the failure context | [Configure CI feedback](/guides/configure-ci-feedback/) |
| `review_comments` | A human "Request changes" review on the PR | Dispatches a fix continuation turn with the review comments | [Configure review feedback](/guides/configure-review-feedback/) |
| `auto_merge` | An approved, mergeable, CI-green PR | Merges the PR directly through the SCM adapter | This guide, below |
| `merge_completion` | A managed PR that has merged, whoever merged it | Moves the linked tracker issue to a terminal state | This guide, below |
| `bot_review` | Comments from review bots | Dispatches a fix continuation turn with the bot comments | [Reference](/reference/reactions/#reactionsbot_review) |
| `merge_conflicts` | A PR that conflicts with its base branch | Dispatches a turn that rebases and resolves the conflicts | [Reference](/reference/reactions/#reactionsmerge_conflicts) |

Labels that a person puts on a PR work through the same setup; see [Use PR label commands](/guides/use-label-commands/).

The kinds are independent. Each you enable has its own retry budget, escalation policy, and state. The rest of this guide covers the setup common to all kinds, then the `auto_merge` specifics.

## Enable the reactions block

Add a `reactions` block to your WORKFLOW.md front matter and give each kind you want a `provider`:

```yaml
reactions:
  ci_failure:
    provider: github
  review_comments:
    provider: github
  auto_merge:
    provider: github
```

The `provider` value names a registered adapter and is the activation key. There is no separate `enabled` flag. All active reactions that use a source-control adapter must name the same `provider`, otherwise startup fails.

Every kind shares these fields:

| Field | Default | Description |
|---|---|---|
| `provider` | _(required)_ | SCM or CI adapter that activates the kind. Absent or empty disables it. |
| `max_retries` | `2` | Fix or merge attempts per issue before escalation. Must be non-negative. |
| `escalation` | `"label"` | Action taken when the kind hands the issue to a person: `"label"`, `"none"`, or the deprecated `"comment"`. |
| `escalation_label` | `"needs-human"` | Label applied to the issue when `escalation` is `"label"`. Created on demand if the tracker does not already have it. |

When a kind exhausts its budget, Sortie applies the escalation action once and the kind keeps watching the pull request under a standing escalation: it dispatches nothing more until a fact it observes ends the escalation. Whether the escalation releases the claim depends on the kind, and `review_comments` and `bot_review` escalate on a spent budget only when a new comment arrives; see [retry budgets](/reference/reactions/#retry-budgets). A [triage command](/guides/triage-reactions-before-dispatch/) can also ask for the escalation directly, before any budget is spent.

With `label`, it adds `escalation_label` to the tracker issue. With `none`, it adds no label. Either way the escalation emits an `escalation.<kind>` event, and a `tracker_comment` entry that lists it posts a plain-text comment naming the PR, the attempt count, and the outstanding signal; see [how to route notifications](/guides/route-notifications/). The deprecated `comment` value posts that comment without an entry.

Create the label in advance if you use label escalation:

```bash
gh label create needs-human --repo myorg/myrepo --color "D93F0B"
```

Reaction configuration comes from WORKFLOW.md only. Environment variable overrides for `reactions` fields are not supported. The whole block is read once at startup: changing a field, or adding or removing a kind, takes effect on the next restart, not on a dynamic reload. The one exception is `ci_failure`, whose fields are re-read on every tick, apart from `max_log_lines` and `triage`. For the full field tables and validation rules, see the [reactions reference](/reference/reactions/).

## Provide PR metadata in `.sortie/scm.json`

Both `review_comments` and `auto_merge` act on a specific PR, so they need its coordinates. Sortie reads these from `.sortie/scm.json` in the workspace, written by your agent or `after_run` hook after it opens the PR:

```json
{
  "branch": "sortie/PROJ-123",
  "sha": "abc1234",
  "pushed_at": "2026-05-27T12:00:00Z",
  "pr_number": 42,
  "owner": "myorg",
  "repo": "myproject"
}
```

Which fields each kind reads:

- `ci_failure` uses `pr_number`, `owner`, `repo`, and `branch` to seed a CI watch. When any is missing or zero, no watch is seeded for that workspace. A missing pull request number, owner, or repository is logged at debug level when `branch` is present.
- `review_comments` uses `pr_number`, `owner`, `repo`, and `branch`. When any is missing or zero, review polling is skipped for that workspace with no error.
- `auto_merge` uses `pr_number`, `owner`, `repo`, and `branch`. The `branch` field is required because branch deletion after merge needs it.
- `merge_completion` uses `pr_number`, `owner`, and `repo`. It needs no `branch`, because it performs no checkout.

The optional `pushed_at` timestamp (RFC 3339 UTC) lets Sortie reconstruct pending reactions for an open PR after a restart, so feedback survives a process bounce instead of waiting for the next push. Write it from the same hook that pushes. See [Recover work across restarts](/guides/resume-sessions-across-restarts/) for the recovery model.

Here's an `after_run` hook that pushes, opens a PR, and writes every field. It commits whatever the agent left uncommitted, then publishes the branch if it holds commits that `origin/main` lacks, including commits the agent made itself. If the push fails, or the pull request can be neither created nor found, the hook fails without writing the file, and Sortie logs `after_run hook failed`.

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
```

If `.sortie/scm.json` is absent, has empty required fields, or fails Sortie's directory and symlink checks on the workspace, `.sortie`, or the file itself (rejected for security), the PR-scoped reactions skip that workspace silently.

## Set up auto-merge

Auto-merge polls a Sortie-created PR and merges it directly once a stable set of preconditions holds. It performs the merge through the SCM adapter, not through an agent turn, because no code change is needed.

> [!WARNING]
> A merge is irreversible. Sortie does not roll back on a tail-step failure such as branch deletion. Auto-merge stays off unless `reactions.auto_merge.provider` is set, and turning it on is a conscious opt-in. Read the precondition and branch-protection sections below before you enable it in a repository that matters.

### When a merge fires

Auto-merge merges only when all of these hold at the same time. While any one is unmet, Sortie re-checks at the poll interval and takes no action:

- **Ownership.** The PR is Sortie-created, identified by `.sortie/scm.json`.
- **Not a draft.** Draft PRs are never merged.
- **Mergeable.** The normalized mergeability state is `clean` or `unstable` (no conflicts). Only GitHub ever reports `unstable`, so on Gitea and GitLab this precondition is effectively `clean`. See [normalized mergeability states](/reference/reactions/#normalized-mergeability-states).
- **Review.** The review decision is `APPROVED`, or reviews are not required (`NOT_REQUIRED`).
- **CI.** The CI conclusion is `success` when `require_ci` is `true`. CI is ignored when `require_ci` is `false`.
- **No run can still push.** With `tracker.handoff_state` set, Sortie waits for a run working on the issue to end, unless it is a read-only review, so the run's latest commits are not left out of the merge.

### Require a human approval with branch protection

The review precondition has a sharp edge. Sortie reports the review decision as `NOT_REQUIRED` when the repository has no branch-protection rule requiring review. In that case auto-merge proceeds on mergeability and CI alone, with no human approval. That's the right behavior for a repo whose policy genuinely needs no review, and a surprise for one that assumed a human would always click merge.

Branch protection is the security boundary, not Sortie. If you want a person to approve before auto-merge acts, add a branch-protection rule on the base branch that requires at least one pull request review:

```bash
gh api -X PUT "repos/myorg/myrepo/branches/main/protection" \
  --input - <<'EOF'
{
  "required_pull_request_reviews": { "required_approving_review_count": 1 },
  "required_status_checks": null,
  "enforce_admins": true,
  "restrictions": null
}
EOF
```

With that rule in place, the review decision stays `REVIEW_REQUIRED` until a human approves, and auto-merge waits. GitHub does not let the author of a PR approve it, so when the agent's token opens the PR, the approval has to come from another account.

### Choose a merge strategy and cleanup

```yaml
reactions:
  auto_merge:
    provider: github
    strategy: squash        # squash (default) | merge | rebase
    require_ci: true         # never merge on failing or pending CI
    delete_branch: true      # remove the head branch after a successful merge
```

`strategy` controls how GitHub combines the commits. `require_ci: true` is the safe default: it holds the merge until every CI check passes. Set it to `false` only when CI is advisory for that repo. `delete_branch: true` removes the head branch after the merge; a delete failure is logged but does not roll back the merge. For the full field table and defaults, see the [auto-merge reference](/reference/reactions/#reactionsauto_merge).

### Grant the token the right scopes

Auto-merge needs more than read access. At startup Sortie runs a one-shot preflight against the token:

| Operation | Classic scope | Fine-grained permission |
|---|---|---|
| Merge the PR | `repo` | `pull_requests:write` |
| Delete the branch (`delete_branch: true`) | `repo` | `contents:write` |

A classic `repo` token covers both. Those names are GitHub's: Gitea has one coarse `write:repository` scope and GitLab has one coarse `api` scope covering the same two operations, and the three preflights differ in how much each can verify; see the [Gitea adapter reference](/reference/adapter-gitea/#token-scope-for-merge-and-branch-operations) and the [GitLab adapter reference](/reference/adapter-gitlab/#token-scope-for-the-write-path).

When the preflight reads the token's scopes and finds a required one missing (an auth-class failure), Sortie disables auto-merge for the lifetime of the process and logs the reason. A transport-class failure (network or rate limit) schedules one retry on the next tick before disabling.

When it cannot read the scopes at all, it logs `auto_merge preflight scope verification skipped` and proceeds, so a genuine gap surfaces only as an auth failure on the first merge. That is the common outcome for a fine-grained GitHub token, and the only possible one on Gitea, which exposes no way to read a token's scope. Confirm the token's permissions yourself in those cases. For token creation, see [Connect to GitHub](/guides/connect-to-github/).

### A conservative opt-in

Pair `auto_merge` with `review_comments` so reviewer feedback routes back to the agent before the PR is eligible to merge, and have a stuck merge leave a visible trail on the issue as a comment instead of a label:

```yaml
reactions:
  review_comments:
    provider: github          # must match auto_merge below
  auto_merge:
    provider: github          # activates auto-merge
    strategy: squash
    require_ci: true          # hold until CI is green
    delete_branch: true
    max_retries: 2            # merge attempts before escalation
    escalation: none          # no label; the comment comes from the entry below
    poll_interval_ms: 60000   # 60s between precondition checks

notifications:
  - kind: tracker_comment
    events: [escalation.auto_merge, auto_merge.merged]
```

Listing `auto_merge.merged` keeps the comment Sortie posts after a successful merge, which an explicit `tracker_comment` entry otherwise ends.

This relies on a branch-protection rule (above) to supply the human approval gate. With the rule in place, the sequence is: agent opens the PR, a reviewer requests changes (routed back through `review_comments`), the reviewer approves, CI goes green, and auto-merge merges and deletes the branch.

## Close the issue after merge

Auto-merge lands the PR but leaves the tracker issue sitting in `handoff_state`. The `merge_completion` kind closes that loop: it watches the merge state of a managed PR and, once the PR merges, transitions the linked issue to one terminal state you name. It is opt-in and off by default, and a deployment that omits the block is unaffected.

It fires for a merge by anyone. A person clicking merge in the GitHub UI, a forge automation rule, and Sortie's own auto-merge all reach the same transition, because the reaction reads the PR's merge state live rather than remembering a merge Sortie performed. That makes it useful in a deployment that never enables `auto_merge`.

### Configure the transition

The kind needs a provider, a target state, and two `tracker` fields it depends on:

```yaml
tracker:
  handoff_state: review        # required: the state a merge waits in
  terminal_states:             # required: written out, no tracker supplies a default
    - done
    - wontfix

reactions:
  merge_completion:
    provider: github
    target_state: done         # required: no default, never inferred
```

Both tracker fields are enforced offline, and each missing one is its own configuration error.

### Choose the target state carefully

`target_state` is applied verbatim. Sortie never picks it out of `terminal_states` for you, because a terminal list usually mixes a completion state with one or more abandonment states, as `done` and `wontfix` do above, and nothing in the ordering or the wording says which is which.

`sortie validate` checks that your value is not the handoff state, is not an active state, and is a member of `terminal_states`, all case-insensitively. It cannot check that you picked the right one. Naming `wontfix` where you meant `done` is valid configuration that closes finished work under the wrong label, and the orchestrator does not reverse the transition. Read the value back against your tracker's own vocabulary before you enable the block.

### Grant the tracker credential write authority

Enabling this block asks the tracker credential to do something it did not do before: move an issue to a terminal state. On the forges, that closes the native issue. A credential that was sufficient for reading issues and adding labels may not be sufficient for this.

Nothing checks it in advance. There is no startup preflight and no validator check for the tracker credential's scope, unlike the SCM token preflight auto-merge runs. An insufficient scope surfaces on the first real merge, as an authentication failure that escalates immediately with no earlier warning. If your first merged PR escalates instead of closing its issue, check the credential before anything else.

### Restart to apply

This block is read once at startup. A change to any of its fields takes effect only after you restart Sortie; a dynamic reload does not pick it up. A change to `tracker.handoff_state` or `tracker.terminal_states` does apply on reload, but Sortie checks `target_state` against them only at startup, so run `sortie validate` after you edit them.

### Confirm it worked

Merge a managed PR and look for two things. The transition log line names the target state and the merge commit:

```bash
grep "merge_completion transitioned issue to terminal state" sortie.log
```

And a row appears under the `merge-completion` kind. The database is `.sortie.db` beside WORKFLOW.md unless `db_path` names another file, and on Linux and macOS a new one is readable only by the account that runs Sortie:

```bash
sqlite3 .sortie.db "SELECT issue_id, kind, dispatched FROM reaction_fingerprints WHERE kind='merge-completion'"
```

A row with `dispatched` set means that merge has already been acted on. The row stays after a successful transition, which is what stops the next tick from treating the same merge as new. For the full field table, the failure matrix, and the idempotency rules, see the [merge-completion reference](/reference/reactions/#reactionsmerge_completion).

## Answer an escalation

An escalated pull request reaction stays escalated until what it escalated is resolved. Find the issues waiting on you in the [`attention` list](#dashboard-and-status-api): `reason_text` names the reaction and the pull request, and `clears_text` lists what ends it.

Either fix the cause, or hand the issue back to Sortie:

1. Resolve the cause on the pull request. Fix the failing check, answer the review comments, resolve the conflict, or merge or close the pull request. Sortie sees it on its next check and ends the escalation.
2. To start over without touching the pull request, move the issue out of `tracker.handoff_state`, for example back to an active state, or release its park. Sortie ends the escalation of every kind that stood on the issue, and the next run starts each of those reactions with a fresh budget. The move counts only while no run, retry, or park of Sortie's own holds the issue, and Sortie confirms the new state with its own read of the issue on the next poll tick. It needs `tracker.handoff_state` to be set.

A restart does not clear an escalation, so restarting Sortie is not a way to retry. Sortie does not remove the label an escalation applied (`needs-human` by default) when the escalation ends. See [standing escalations](/reference/reactions/#standing-escalations) for every fact that ends one.

## Check a reaction now

A pending reaction waits out its schedule, for example the `poll_interval_ms` of its kind. When the cause is known to have changed, for example CI just finished or a reviewer just posted, make the next check due now instead of waiting.

The requests send an [API token](/guides/create-api-tokens/#create-a-token) from the file `sortie-token`. Listing needs the role `viewer`, and asking for a check needs `operator`, so one `operator` token covers both.

1. List the pending reactions and pick the issue and `kind`:

   ```bash
   printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
     curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
     jq '.error // (.pending_reactions[] | {issue_identifier, kind, next_poll_at, wait})'
   ```

2. Make its next check due now:

   ```bash
   printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
     curl --fail-with-body -sS -X POST -H @- http://127.0.0.1:7678/api/v1/reactions/MT-653/ci/check
   ```

   The `202` response says what happened, for example `MT-653: a check of PR #931 for CI is queued for the next poll tick.`

3. Confirm the request took effect:

   ```bash
   grep "reaction check made due on request" sortie.log
   ```

A token with a lower role gets `403` with `insufficient_role`. On the dashboard, an operator or an administrator can press **Check now** beside the reaction in the **Pull request** panel of the issue page instead.

The check runs on the next poll tick, not inside the request, and it follows every rule of the reaction: the review debounce, the attempt limit and escalation, and the retry slot all still apply. The request starts no agent by itself. A reaction that stays pending after the check gets back the due time it had before your request, so asking never makes it wait longer. See the [HTTP API reference](/reference/http-api/#post-apiv1reactionsidentifierkindcheck-check-a-pending-reaction-now) for the response and error codes.

## Reactions run during handoff

Reactions are useful precisely because they fire while the issue waits for a human. After a successful first run, Sortie transitions the issue to your `handoff_state` (for example, `review`) and releases the worker. Reaction continuations dispatch even while the issue sits in `handoff_state`.

With the [handoff hold](/guides/wait-for-ci-before-review/) on, that move waits for the pull request's checks. Review, bot review, merge conflict, auto-merge, and label commands work during the wait, and `merge_completion` starts after the handoff.

This differs from fresh-work retries (stall recovery and transient agent errors), which dispatch only when the issue is in an `active_state`. When the issue reaches a terminal state, Sortie drops its reactions. When a person moves it to another non-terminal state, the fix reactions (CI, review, bot review, and merge conflict) wait. See the [state machine reference](/reference/state-machine/) for the claim and retry model, and the [reactions reference](/reference/reactions/#state-eligibility) for the eligibility rule.

Each kind keeps its own pending entry, fingerprint, and attempt counter. A successful auto-merge, or escalation of any single kind, cleans up only that kind's state and leaves the others on the same issue intact.

While a fix is queued or running, its reaction pauses its watch. When the run ends, Sortie checks the pull request again, and a problem that is still there gets [another try or goes to a person](/reference/reactions/#another-fix-for-the-same-problem). A parked issue gets no fix turn until you release it, although `auto_merge` can still merge its pull request.

## Verify the setup

Confirm reactions are wired correctly before trusting them in production.

### Validate the configuration

Catch configuration errors before dispatch:

```bash
sortie validate
```

This reports invalid reaction keys, a negative `max_retries`, a bad `escalation` value, a `poll_interval_ms` below `30000`, an invalid `strategy`, or a `provider` mismatch between `review_comments` and `auto_merge`. With `merge_completion` configured, it also reports a missing `target_state`, a `target_state` that is the handoff state, an active state, or absent from `terminal_states`, and a missing `tracker.handoff_state` or `tracker.terminal_states`. See the [CLI reference](/reference/cli/) for the `validate` subcommand.

### Logs

Search for the stable lifecycle messages. Auto-merge messages all carry the `auto_merge` prefix:

```bash
# Auto-merge completed a merge
grep "auto_merge merged PR" sortie.log

# Preconditions not yet met (raise log level to debug to see these)
grep "auto_merge deferred" sortie.log

# Preflight failed: token scope problem, auto-merge disabled
grep "auto_merge skipped: preflight failed" sortie.log

# Merge attempts exhausted, escalation fired
grep "auto_merge" sortie.log | grep -i "escalat"
```

The `auto_merge deferred:` messages name the unmet precondition, such as `review decision not approved`, `CI not green`, `CI pending`, or `PR not mergeable`. A draft logs `auto_merge skipped: PR is draft`. Raise the log level to `debug` to see them.

### Dashboard and status API

On a new installation, both show data only after you [set up sign-in](/guides/set-up-sign-in/).

While Sortie watches a pull request, the status API lists the watch under `pending_reactions` in `GET /api/v1/state`, and under `pending_reactions` of `GET /api/v1/{identifier}` for one issue. Each row names the kind, the `reactions` key that configures it (`config_key`), why it waits (`wait`), when it checks next (`next_poll_at`), the attempts used against the budget (`used_attempts` and `max_attempts`), what the last check saw (`last_check`), `escalated_at` with its `escalation_trigger`, and when the watch ends unless it restarts (`watch_ends_at`). For one issue, `next_outcomes` of `GET /api/v1/{identifier}` also says in plain English what Sortie does next, for example if a check finds CI failing on the pull request before the watch ends.

A fix reaction normally has no row while its own fix run is queued or running. An issue that only waits on a reaction answers `GET /api/v1/{identifier}` with `status` `"pending_reactions"`. The dashboard shows the watch as a station on [Pipeline](/reference/dashboard/#pipeline) and as a line of the **Pull request** panel on the [issue page](/reference/dashboard/#issue-page). See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) for the fields.

An escalated reaction is also listed in `attention`, together with everything else that needs a person. To read what is waiting on you, with an [API token](/guides/create-api-tokens/#create-a-token) that has the role `viewer` or higher:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
  jq '.error // (.attention[] | {issue_identifier, reason_text, why_text, clears_text})'
```

The dashboard lists the same items under **Needs attention** on [Overview](/reference/dashboard/#attention-items).

Once a reaction has been queued to run, it also appears in the retry queue. A CI fix, a review response, a bot review response, a merge conflict fix, or a label command waits in the retry queue until its timer fires, and the `retrying` list of `GET /api/v1/state` (and the `retry` object of `GET /api/v1/{identifier}`) names it: `reaction_kind` says which reaction, `reaction_config_key` says which `reactions` key in `WORKFLOW.md` configures it, and `attempt` and `error` are the retry's own.

If the issue's state does not permit dispatch, `paused` reads `true` and `error` says why. The **Retry** panel of the dashboard's [issue page](/reference/dashboard/#issue-page) shows when the retry is due, what started it, and the error. See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) for the fields.

When the continuation dispatches, the issue reappears as a running session for the duration of that turn, exactly like any other dispatch. Auto-merge and post-merge closure dispatch no turn at all, so they never appear as a running session or in the retry queue; for those, read their `pending_reactions` rows, the logs, the fingerprint rows below, or the metrics below.

A park, if the issue gets one, is listed under `parked` in the status API and shows on the dashboard as an [attention item](/reference/dashboard/#attention-items).

To confirm which reactions the running process applies, read the `config` object of the status API:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
  jq '.error // (.config.reactions | keys)'
```

```json
["auto_merge", "bot_review", "ci_failure"]
```

A kind you added or removed in `WORKFLOW.md` after startup does not change that list until the next restart, because every reaction except `ci_failure` is built once at startup. The [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) lists the settings each kind reports.

### Prometheus metrics

Auto-merge outcomes are counted while the HTTP server is enabled. A scrape of `/metrics` needs a token once sign-in is on; see [Monitor with Prometheus](/guides/monitor-with-prometheus/).

| Metric | Labels | Description |
|---|---|---|
| `sortie_reactions_auto_merge_total` | `result` (`merged`, `error`, `escalated`) | Auto-merge reaction outcomes by result. |

A healthy setup shows `result="merged"` climbing as PRs land, with `error` flat. A rising `error` count points to a token, permission, or mergeability problem. CI and review reactions expose their own metrics; see the [Prometheus metrics reference](/reference/prometheus-metrics/) for the full catalog.

### SQLite fingerprints

Every reaction kind stores a fingerprint so it can tell whether it already acted on a state, across ticks and restarts. Each row is keyed by issue and kind, and what the fingerprint holds differs per kind. Inspect the merge fingerprints:

```bash
sqlite3 .sortie.db "SELECT issue_id, kind, dispatched FROM reaction_fingerprints WHERE kind='merge'"
```

The merge fingerprint combines the PR head SHA and the review decision, so a new push or a change in review decision allows a fresh attempt.

`merge_completion` writes a row too, under kind `merge-completion`, holding the merge commit identifier. That row is retained after a successful transition rather than deleted, so do not expect it to disappear once the issue closes: keeping it is what prevents the same merge from being observed again on the next tick.

## Troubleshooting

### A check is red or a comment is open, and no fix starts

Read the reaction's row in `pending_reactions` (see [dashboard and status API](#dashboard-and-status-api)). Its `wait` value names most reasons:

| What you see | Why | What to do |
|---|---|---|
| No row, and a retry or a running session for the reaction | The fix is queued or running. | For a queued retry, read its `error`, which says what it waits for. |
| `wait` is `parked` | The issue is parked, for any reason. | Release the park so that the issue ends up in `tracker.handoff_state`. If it is there already, remove the parking label. If not, move it there. In another state the fix still does not start. A non-active state holds it as `issue_state`, and an active state starts a new agent run first. |
| `wait` is `budget` | A per-issue budget ceiling holds the issue. | Raise or remove the ceiling. For failing checks under `agent.max_sessions`, [raising it by one is not enough](/reference/reactions/#failing-checks-and-agentmax_sessions). |
| `wait` is `issue_state` | The issue is outside `tracker.handoff_state`. | Move it to `tracker.handoff_state`. In an active state it gets a new agent run instead, and that run's normal exit watches the pull request again. |
| `escalated_at` is set | The reaction handed the problem to you. | [Answer the escalation](#answer-an-escalation). |
| `wait` is `poll_interval` on a `review` or `bot-review` row that still counts comments | A run was already given them. | Add a new comment. For `review_comments`, put it in a review that requests changes. |

A held fix starts at its next check after the hold ends, which for CI can be five minutes away. [Check now](#check-a-reaction-now) brings it forward. A fix that is already waiting does not use up the watch window. But on a parked or over-budget issue whose pull request has nothing to fix, the window keeps running, and the watch can end before a problem appears. With `workspace.retention_days` above `0`, a hold that lasts longer than that many days also ends the watch. See [held fix reactions](/reference/reactions/#held-fix-reactions) for the exact conditions.

If there is no row and no run, check the logs for `watch window elapsed` or `reaction hold outlasted the workspace retention`. To have Sortie watch the pull request again, move the issue to an active state. This starts a new agent run, which costs money and can change the branch. The watch returns when that run exits normally.

### Other problems

**Auto-merge never merges, even with an approved green PR.** Check the preflight. A failed preflight disables auto-merge for the process; look for `auto_merge skipped: preflight failed`.

On GitHub it fails when the token's scopes lack `pull_requests:write` or `contents:write`, and a classic `repo` token covers both; on GitLab it fails when a classic token lacks `api`. On Gitea the preflight cannot read a token's scope at all, so it fails only when the token's user has no write access to the repository, and it names `write:repository` in that message even though the fix is the user's repository role.

If the preflight instead logged that it skipped the scope check, it could not classify the token and blocked nothing; confirm the token's permissions directly, and look for an auth failure on the first merge attempt.

**The PR merged without anyone approving it.** The repository has no branch-protection rule requiring review, so Sortie reported the review decision as `NOT_REQUIRED` and merged on CI and mergeability alone. Add a branch-protection rule requiring at least one approval (see [Require a human approval with branch protection](#require-a-human-approval-with-branch-protection)). The decision then stays `REVIEW_REQUIRED` until a human approves.

**Auto-merge is deferred forever.** Raise the log level to `debug` and read the `auto_merge deferred:` messages. They name the unmet precondition: CI is still pending or red, the review decision isn't `APPROVED`, or the PR is not in a mergeable state. A draft logs `auto_merge skipped: PR is draft`. Resolve the named condition and the next tick proceeds.

**A PR merged but its issue never left the handoff state.** The forge reported the merge without a merge commit identifier, which is the value `merge_completion` latches on. Sortie waits 30 minutes for it to appear, retrying with backoff, then applies your configured escalation without transitioning the issue and keeps watching the PR. Find the escalation:

```bash
grep "merge_completion escalated after merge commit identifier remained missing" sortie.log
```

The line names the repository, the PR number, and how long Sortie waited; the warnings logged before it carry the same context. If the forge starts reporting the merge commit, Sortie ends the escalation and transitions the issue on its own. Otherwise verify the merge in the forge and move the issue to your `target_state` yourself if the merge is genuine.

An API Sortie cannot reach produces a retried error instead of this escalation, so an escalation means the forge itself answered with no merge commit. The waiting observation is visible in SQLite while it lasts, and after the escalation:

```bash
sqlite3 .sortie.db "SELECT issue_id, fingerprint, dispatched, updated_at FROM reaction_fingerprints WHERE kind='merge-completion-missing-sha'"
```

`updated_at` is when the condition was first seen, not when the escalation began, and `dispatched` set to `1` means the escalation reached the tracker. A restart does not restart the 30-minute clock, because the row outlives the process.

**Startup fails with a provider mismatch.** Every active SCM reaction must declare the same `provider`, not just `review_comments` and `auto_merge`. Align them, or remove one. `sortie validate` catches this offline and names the disagreeing kinds.

**Review or merge reactions never start.** Confirm `.sortie/scm.json` carries the fields both kinds need: `pr_number`, `owner`, `repo`, and `branch`. A missing or zero-valued field skips the kind silently. Verify your `after_run` hook writes the file after opening the PR.

## Related guides

- [Configure CI feedback](/guides/configure-ci-feedback/): the `ci_failure` kind in full, with log fetching and prompt context
- [Configure review feedback](/guides/configure-review-feedback/): the `review_comments` kind, debounce, and the complete WORKFLOW.md example
- [Triage reactions before dispatch](/guides/triage-reactions-before-dispatch/): resolve a CI failure, a review comment, or a conflict with a script instead of an agent
- [Configure self-review](/guides/configure-self-review/): pre-PR verification that runs before any reaction
- [Connect to GitHub](/guides/connect-to-github/): adapter setup and token scopes
- [Setup workspace hooks](/guides/setup-workspace-hooks/): hook scripts and `.sortie/scm.json` population
- [Recover work across restarts](/guides/resume-sessions-across-restarts/): how pending reactions survive a restart
- [Reactions reference](/reference/reactions/): the shared lifecycle and every field, default, and safety rule
- [State machine reference](/reference/state-machine/): claims, retries, and the reconcile tick
- [Prometheus metrics reference](/reference/prometheus-metrics/): reaction and escalation metrics
