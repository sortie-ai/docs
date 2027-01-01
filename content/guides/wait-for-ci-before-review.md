---
title: "How to Make Agent Pull Requests Wait for CI Before Review"
linkTitle: "Wait for CI Before Review"
description: "Stop reviewers from opening agent pull requests whose checks are still running or failing. Have Sortie wait for CI on GitHub, GitLab, Gitea, or Forgejo before review."
author: Sortie AI
date: 2027-01-01
weight: 152
url: /guides/wait-for-ci-before-review/
---
An agent finishes, the issue moves to review, and your reviewer opens a pull request whose tests are still running, or about to fail. A handoff hold closes that gap. The run ends and frees its agent slot, the issue stays where it is, and Sortie moves it to your review state after the checks have finished. A failing check starts a CI fix in the meantime.

## Prerequisites

- A Sortie setup on GitHub, GitLab, Gitea, or Forgejo that opens a pull request for each issue. Sortie needs `.sortie/scm.json` in the workspace to name it with `pr_number`, `owner`, `repo`, and `branch`. The [CI feedback guide](/guides/configure-ci-feedback/#complete-example) has a complete workflow with hooks that do this.
- A review state in `tracker.handoff_state`.
- Checks that run on the pull request's commits.
- The required checks marked as required on the base branch, on GitHub, Gitea, and Forgejo. See [make the right checks count](#make-the-right-checks-count).
- One Sortie for the project. Another Sortie with its own database sees a held issue as open work and starts it again.

## Turn on the hold

Add `hold_handoff` to your `reactions.ci_failure` block:

```yaml
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: myorg/myrepo
  active_states: [backlog, in-progress]
  terminal_states: [done, wontfix]
  handoff_state: review
  in_progress_state: in-progress

reactions:
  ci_failure:
    provider: github
    hold_handoff: true
    hold_timeout_ms: 7200000        # 2 hours, the default
    max_retries: 2                  # CI fixes before a person is asked
    escalation: label
    escalation_label: needs-human

notifications:
  - kind: tracker_comment
    events: [handoff.held, escalation.ci_failure]
```

For GitLab set `kind` and `provider` to `gitlab`. For Gitea and Forgejo set both to `gitea` and give `tracker.endpoint`.

The `handoff.held` comment tells people on the issue that the work is done and Sortie is waiting. A `tracker_comment` entry posts the events it lists, so if your workflow relies on the auto-merge or budget-hold comment, add `auto_merge.merged` or `budget.held` too. See [route notifications](/guides/route-notifications/).

Check the file, then start Sortie or let it reload:

```bash
sortie validate
```

A change to `hold_handoff`, `hold_timeout_ms`, or `ignore_checks` applies without a restart. Turning the hold off hands off the issues being held.

## Make the right checks count

Sortie waits for every check on the pushed commit. The checks your base branch requires decide whether they passed. When the branch requires none, or Sortie cannot read the list, every check is required.

- **GitHub.** Add required status checks in a ruleset or in branch protection.
- **Gitea and Forgejo.** Add status check patterns to the branch protection. `*` and `?` work as wildcards. A pattern with other glob syntax makes every check required.
- **GitLab.** Nothing to set. Every job without `allow_failure: true` is required, and a blocking manual job counts as unfinished until someone runs it.

A required check that has not reported yet keeps the handoff held, so marking your main checks as required is what makes Sortie wait for a pipeline that is slow to appear. Without that, a commit with no checks reported two minutes after Sortie first reads it is handed off. The [hold reference](/reference/reactions/#handoff-hold) lists the exceptions.

### Leave out checks that should not block

A check that waits for a person, such as a deployment approval, holds the issue until the limit runs out. So does a required check that a path filter keeps from running at all, or one that was canceled. List the names you don't want to wait for:

```yaml
reactions:
  ci_failure:
    provider: github
    hold_handoff: true
    ignore_checks: ["deploy-preview", "Deploy"]
```

Names are compared exactly, with the check's name or status context. An ignored check starts no CI fix either, with or without the hold, and `auto_merge` is not affected by the list. Removing a required check from the wait does not make the others required.

On GitHub Actions, a workflow that waits for approval shows up under the workflow's name, so list both the workflow name and the job name. Sortie then cannot tell that other jobs of that workflow have not started, and it can hand off before they run.

## Give the token the rights it needs

A classic GitHub token with `repo`, a GitLab token with `api`, or a Gitea token that can read the repository is enough.

A fine-grained GitHub token on a private repository needs these repository permissions on top of the issue and pull request access that [your hooks](/guides/setup-workspace-hooks/) and tracker already use:

| Permission | What the hold reads with it |
|---|---|
| Pull requests: read | The pull request's current commit |
| Commit statuses: read | Commit statuses |
| Actions: read | Workflow runs, jobs, and job logs |
| Contents: read and Metadata: read | The list of required checks |

GitHub offers fine-grained tokens no permission for check runs. Sortie reads workflow jobs and commit statuses instead, so it cannot see the individual check runs of other apps, and `ignore_checks` cannot leave them out. If a required check comes from such an app, use a classic token, or an identity that holds `Checks: read`.

## Choose the limit

`hold_timeout_ms` is the longest an issue waits, in wall-clock time, including time Sortie is not running. The default is two hours. Set it longer than your slowest full pipeline, plus the time its jobs queue for runners and any approval you expect someone to give.

The limit starts over when a CI fix pushes a new commit, so you don't need to budget for the fixes. It does not run while the issue is parked.

## See that it works

Give Sortie a small test issue and watch the log:

```bash
grep -E "handoff (held|not held|hold ended)" sortie.log
```

A working hold prints a pair of lines like these, with the CI run between them:

```
level=INFO msg="handoff held until the checks finish" issue_id=42 issue_identifier=42 session_id=session-abc-001 pr_number=57 handoff_state=review
level=INFO msg="handoff hold ended, handed off" issue_id=42 issue_identifier=42 reason=passed handoff_state=review
```

In between, the issue keeps its active label and carries the comment "Work is done. The handoff waits for the checks of commit `1a2b3c4`, for at most 2h." [Overview](/reference/dashboard/#overview) lists it, and its issue page shows the time it has left and the last reading of the checks. To read the same from a script, send an [API token](/guides/create-api-tokens/#create-a-token) from the file `sortie-token`:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
  jq '.error // (.handoff_holds[] | {issue_identifier, commit, ends_at, last_check})'
```

## When an issue reaches review without passed checks

Sortie does not keep an issue forever. When it gives up on a hold that needs a person, it moves the issue to review, adds `needs-human`, and comments with the reason:

```
Handed off without passed checks. `build` did not pass on commit `1a2b3c4` after 2 CI fixes.
```

A handoff where only an optional check failed has no label and no comment. The dashboard records what happened. [How a hold ends](/reference/reactions/#how-a-handoff-hold-ends) lists every reason and text.

Read the comment, open the pull request, and pick one:

- **Give the agent another try.** Move the issue back to an active state. The CI-fix count starts over, the agent runs again, and the next handoff is held again. A spent [session, token, or cost budget](/guides/control-costs/) can still stop the run.
- **Fix it yourself.** Push to the pull request's branch. When the required checks pass, Sortie removes `needs-human`. A commit of yours that fails a required check can start a CI fix, which moves the issue out of review while it runs.
- **Accept the result.** Review and merge as usual. If the cause is a check that should not block, add it to `ignore_checks` for the next issues.

You can also stop waiting at any time. Moving a held issue to the review state ends the hold, and Sortie does not undo your move.

## Troubleshooting

**The issue went to review right away.** Search for `handoff not held`, whose `reason` says why. `the workspace names no pull request` means `.sortie/scm.json` lacks `pr_number`, `owner`, `repo`, or `branch`, so check the hook that writes it. `the process holds no handoff` means Sortie runs with `--once`. With no such line at all, check that `ci_failure` has a `provider`. `sortie validate` warns when it does not.

**It went to review before CI finished.** Nothing required was outstanding. No check had been reported two minutes after Sortie first read the commit, or the checks reported so far had passed and a slower one had not appeared yet. Mark the slower checks as required. A token that cannot read check runs can also miss a check of another app.

**It stays held long after CI is green.** A required check has not reported, waits for a person, or was canceled. Read `last_check` with the command above, then fix the branch rule or add the name to `ignore_checks`.

**The comment says Sortie cannot read the checks.** The token lacks the permission the comment names. Add it. On GitLab the comment names `read_api`, and on Gitea and Forgejo `read:repository`.

**The comment says the checks could not be read within the limit.** The reads failed, which an expired token also does. Look for `held handoff checks read failed` or `held handoff pull request read failed` and its `error`.

**The comment says a commit did not appear on the pull request.** The push failed, or went to another branch. Check the `after_run` hook's output.

**The comment says a merge conflict keeps the checks from starting.** Resolve the conflict, or turn on the [merge conflict reaction](/reference/reactions/#reactionsmerge_conflicts) so the agent does.

## Related guides

- [Configure CI feedback](/guides/configure-ci-feedback/): how the agent fixes failing checks
- [Set up PR reactions](/guides/setup-pr-reactions/): review comments and auto-merge after the handoff
- [Reactions reference](/reference/reactions/#handoff-hold): the hold in full
- [Security model](/concepts/security/): what the token can reach
