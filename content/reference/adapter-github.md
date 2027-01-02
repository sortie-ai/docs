---
title: "GitHub Adapter"
description: "GitHub Issues tracker adapter reference: configuration, auth, API operations, field mapping, label-based state, pagination, rate limits, and errors."
author: Sortie AI
date: 2026-03-30
weight: 130
url: /reference/adapter-github/
---
The GitHub adapter connects Sortie to **GitHub Issues** via the GitHub REST API. It fetches candidate issues from the issues list endpoint (or the search endpoint when `query_filter` is configured), derives Sortie states from issue labels, normalizes responses to the domain issue model, paginates using `Link` header navigation, and maps HTTP errors to Sortie's normalized error categories. Registered under kind `"github"`.

GitHub Enterprise Server is supported. Set `endpoint` to your GHES REST API root, which ends in `/api/v3`. The sub-issue (`parent`) and dependency (`blocked_by`) endpoints are available on all GitHub plans. A 404 on the parent endpoint degrades gracefully to `nil`, since there is legitimately no parent. A 404 on the dependency endpoint is treated as a failure instead: see [blocker extraction](#blocker-extraction).

See also: [WORKFLOW.md configuration](/reference/workflow-config/) for the full tracker schema, [error reference](/reference/errors/) for all tracker error kinds, [environment variables](/reference/environment/) for `$VAR` expansion behavior.

---

## Configuration

The adapter reads its configuration from the `tracker` section of the [WORKFLOW.md front matter](/reference/workflow-config/). Four fields are required; the rest have defaults.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `kind` | string | Yes | - | Must be `"github"`. |
| `api_key` | string | Yes | - | GitHub personal access token. Plain token string, not `email:token` format. |
| `project` | string | Yes | - | Repository in `owner/repo` format. |
| `endpoint` | string | No | `https://api.github.com` | GitHub API base URL. Override for GitHub Enterprise Server. |
| `active_states` | list of strings | Yes | - | Issue label names that map to active Sortie states. An open issue is dispatched only when it carries one. Compared case-insensitively; stored lowercased. See [`active_states`](#active_states). |
| `terminal_states` | list of strings | Yes | - | Issue label names that map to terminal Sortie states. Must name at least one. Stored lowercased. See [`terminal_states`](#terminal_states). |
| `query_filter` | string | No | `""` | Raw GitHub search qualifier appended to the search query. When set, candidate polling uses the search endpoint instead of the issues list endpoint. |
| `handoff_state` | string | No | _(absent)_ | Target label name after a successful agent run. Must appear in neither `active_states` nor `terminal_states`. Created on demand if absent from the repository; see [Pre-creating labels](#pre-creating-labels). |
| `in_progress_state` | string | No | _(absent)_ | Target label name for dispatch-time transitions. Must appear in `active_states`. |
| `user_agent` | string | No | `sortie/<version>` | `User-Agent` header sent on all requests. Sortie sets the tracker role's value to its own version string, so only the SCM and CI roles honor an override, set in a top-level `github:` block. |

### `endpoint`

The GitHub API base URL. The default value is `https://api.github.com`. For GitHub Enterprise Server, set this to your instance's REST API root, including the `/api/v3` path (for example, `https://github.mycompany.com/api/v3`). Sortie does not append the path. Surrounding whitespace and trailing slashes are trimmed.

A present value must parse as an absolute `http` or `https` URL carrying a hostname, with neither a query nor a fragment; anything else is rejected before any client is built, rather than surfacing later as a network error. A port-only value such as `http://:80` has no hostname and is rejected for the same reason. An IPv6 literal must be bracketed (`http://[fd00::1]:3000`, not `http://fd00::1:3000`), since the unbracketed form cannot be told apart from a host with a trailing port.

Accepts [`$VAR` indirection](/reference/environment/#var-indirection-in-workflowmd) when the entire value is a variable reference.

### `api_key`

A GitHub personal access token (classic or fine-grained). This field is **not** in `email:token` format: the value is the token string alone.

Minimum required scopes for classic tokens: `repo` (reads issues, posts comments, manages labels).

Minimum required permissions for fine-grained tokens: **Issues** (read and write), **Metadata** (read). Review reactions also use **Contents** (read) to [date outdated comments](#review-comment-times). A [handoff hold](#checks-for-a-handoff-hold) also uses **Pull requests**, **Commit statuses**, **Actions**, and **Contents** (read).

Accepts [`$VAR` indirection](/reference/environment/#var-indirection-in-workflowmd) in its full form: variable references are expanded anywhere in the string.

```yaml
api_key: $SORTIE_GITHUB_TOKEN
api_key: $GITHUB_TOKEN
```

### `project`

Repository in `owner/repo` format, for example `myorg/myrepo`. The adapter splits on the `/` to extract the owner and repository name. A value with zero or more than one `/`, or with empty parts, produces a `tracker_payload_error` when the adapter is built.

```yaml
project: myorg/myrepo
project: $SORTIE_GITHUB_PROJECT
```

### `active_states`

Label names that map to active Sortie states. An open issue carrying one of these labels is eligible for dispatch; an open issue carrying none is left alone (see [unlabeled issues](#unlabeled-issues)). Values are compared case-insensitively and stored lowercased when the adapter is built.

There is no default list, and an empty list dispatches nothing. An entry cannot be blank. The labels must exist in the repository: GitHub has no built-in equivalents.

At the first poll, and again after a reload changes the list, the adapter reads the repository's labels and logs a warning, `configured active label missing from tracker labels`, naming each active label the repository does not have, so a mistyped label shows up at the first poll. `in_progress_state` is not checked, because Sortie writes that label itself. The same read checks the labels [`dispatch.candidate_order`](/reference/workflow-config/#candidate-order) names, patterns excepted, and logs `candidate order label missing from tracker labels` for each one missing.

### `terminal_states`

Label names that map to terminal Sortie states. Issues with one of these labels trigger workspace cleanup. Stored lowercased.

There is no default list, and an entry cannot be blank. The list must name at least one state, because a closed issue that carries no terminal label reads as the first entry. An empty list fails the workflow load; see [startup and configuration errors](/reference/errors/#startup-and-configuration-errors).

### `query_filter`

A raw GitHub search qualifier string. When this field is non-empty, candidate polling switches from the issues list endpoint to the search endpoint and appends this value to the base query `repo:{owner}/{repo} type:issue state:open`.

```yaml
query_filter: "label:agent-ready"
query_filter: "label:agent-ready milestone:v2"
```

Do not include `repo:` or `type:issue` in the value. They are added automatically.

### Pre-creating labels

The adapter never issues an explicit label-creation call. It does not need to: a transition adds the target label through GitHub's add-labels-to-an-issue endpoint, and that endpoint creates a label it does not recognize instead of rejecting it, returning `200` with the label applied. A transition to a label that does not exist yet therefore succeeds rather than producing a `tracker_payload_error`. GitHub does not document this behavior, so treat it as convenient rather than guaranteed.

Pre-creating the labels is still worth doing, for two reasons. An implicitly created label comes out in GitHub's default gray with no description, whereas a label you create yourself carries the color and wording you chose. More importantly, the labels in `active_states` gate dispatch: an issue can only carry a label that already exists, so a `query_filter` such as `label:agent-ready` matches nothing until someone has created `agent-ready` and applied it.

---

## Validate-time checks

When `tracker.kind` is `github`, the [`sortie validate`](/reference/cli/#validate) pipeline runs GitHub-specific config checks in addition to the generic preflight validation. These checks run without making network calls.

### Errors

| Check | Condition | Message |
|---|---|---|
| `tracker.endpoint.invalid` | A non-empty `tracker.endpoint` does not parse as an absolute http(s) URL with a hostname, or carries a query or a fragment | `tracker.endpoint must be an absolute http(s) URL with a host (e.g. "https://github.example.com/api/v3")` |
| `tracker.project.format` | `tracker.project` is non-empty but does not contain exactly one `/`, or either segment is empty after trimming | `tracker.project must be in owner/repo format (e.g. "sortie-ai/sortie")` |
| `tracker.project.format` | `owner` or `repo` segment contains whitespace | `tracker.project owner and repo must not contain whitespace` |

Empty `tracker.project` is caught by the generic preflight check (`tracker.project is required`) before adapter validation runs.

### Warnings

| Check | Condition | Message |
|---|---|---|
| `tracker.api_key.github_token_hint` | `tracker.api_key` is empty after env expansion, but `GITHUB_TOKEN` env var is set | `tracker.api_key is empty but GITHUB_TOKEN environment variable is set; consider using api_key: $GITHUB_TOKEN` |
| `tracker.api_key.github_token_missing` | `tracker.api_key` is empty and `GITHUB_TOKEN` is not set | `tracker.api_key is empty and GITHUB_TOKEN environment variable is not set` |
| `tracker.active_states.untrimmed_element` | An element in `active_states` has leading or trailing whitespace | `tracker.active_states[{i}]: state value has leading or trailing whitespace and never matches an issue state` |
| `tracker.terminal_states.untrimmed_element` | An element in `terminal_states` has leading or trailing whitespace | `tracker.terminal_states[{i}]: state value has leading or trailing whitespace and never matches an issue state` |
| `tracker.states.overlap` | A label appears in both `active_states` and `terminal_states` (case-insensitive) | `tracker.active_states and tracker.terminal_states overlap on "{label}"; an issue in state "{label}" would match both sets` |

An empty or whitespace-only entry in either list is not an adapter diagnostic: it fails the workflow load as a configuration error, as does an empty `terminal_states`. An empty `active_states` draws the generic preflight warning `tracker.active_states.empty`. See [`sortie validate`](/reference/cli/#validate).

The `api_key` warnings are supplementary hints. The generic preflight check already reports an **error** when `tracker.api_key` is empty. The adapter-specific warnings provide actionable remediation guidance alongside that error.

State collisions are not adapter diagnostics. A `handoff_state` that appears in `active_states` or `terminal_states`, and an `in_progress_state` that appears in `terminal_states`, is absent from `active_states`, or equals `handoff_state`, are all rejected by the generic configuration layer before adapter validation runs. They surface as errors under the `config.tracker.handoff_state` and `config.tracker.in_progress_state` fields, and they apply to every `tracker.kind`. See [startup and configuration errors](/reference/errors/#startup-and-configuration-errors).

---

## Authentication

Every request sets a `Bearer` authorization header:

```
Authorization: Bearer <token>
```

Additional fixed headers on all requests:

| Header | Value |
|---|---|
| `Accept` | `application/vnd.github+json` |
| `X-GitHub-Api-Version` | A REST API version the adapter pins. Sortie is therefore insulated from a newer API version's changes until the pin moves. |
| `User-Agent` | `sortie/<version>` on tracker requests; the configured `user_agent` value on SCM and CI requests, defaulting to `sortie/dev` |

The HTTP client has a 30-second per-request timeout. Cancelling the operation in progress aborts the in-flight request immediately.

### Token access for the comment feed

The [issue comment feed](/reference/workflow-config/#comment_feed) matches `include_authors` and `exclude_authors` entries against the account login of the comment's author, exactly and with letter case counted. A display name never matches.

With `comment_feed.authors: members`, Sortie asks GitHub what permission the author holds on the repository, using the token in `api_key`. GitHub answers that question only for a token whose account has push access to the repository, the Write role or above. A person counts as a member when their permission is `write` or `admin`; a maintainer is read as `write`, a triager as `read`. A collaborator with read access, an account that is not a collaborator, and a login GitHub does not know are not members, and none of them is an error.

Sortie remembers a grant for as long as the process runs, so an author whose access is revoked still counts until the next restart. A refusal holds for that one comment, so the author's next comment is checked again.

A token without push access gets a `403` for every login, and the adapter reports it as a `tracker_auth_error`. Sortie then makes no further lookups for the rest of that run and delivers no comment that needs one. The next run asks again, so push access granted to the account of the same token takes effect without a restart. A new token value needs a restart, because Sortie reads `api_key` at startup. Sortie logs the error `comment author access lookup refused` once per process, not once per run. A rate-limited `403` is not taken for this case; see [403 disambiguation](#403-disambiguation). The log entry names the options that deliver without the lookup: list the author in `include_authors`, or set `authors: all`. See the [feed reference](/reference/workflow-config/#comment_feed) for the rules.

Comments from bot and app accounts are never looked up. They count only when listed in `include_authors`; see [comment normalization](#comment-normalization).

---

## State derivation

GitHub issues have two native states: `open` and `closed`. Sortie states are derived from issue labels and the native state.

### Priority order

The adapter compares the issue's labels with the configured states in this order and takes the first state the issue carries:

1. **Terminal states, config order.**
2. **Handoff state,** when `handoff_state` is configured.
3. **Active states, config order.**

What happens when the issue carries none of them depends on its native state:

- A `closed` issue reads as the first entry of `terminal_states`, so it is terminal whatever its labels.
- An `open` issue reads as no state. Sortie does not dispatch it.

### Multi-label conflicts

When an open issue carries more than one configured state label, the first one in the priority order wins, so a terminal label outranks a handoff label, and a handoff label outranks an active one. Configuration order is deterministic; label display order on the issue is irrelevant. The adapter logs a warning, `issue carries more than one state label`, naming the issue and the matched labels, once for each distinct set of labels the issue carries.

### Handoff-labeled issues

An open issue carrying the `handoff_state` label, and no terminal label, reads as `handoff_state`. `handoff_state` is rejected at load time when it appears in `active_states` or `terminal_states`, so the label never matches another rule.

### Unlabeled issues

An open issue that carries no label from `active_states`, `terminal_states`, or `handoff_state` is in no state and is never dispatched. Labeling an issue with an active state is how you hand it to Sortie.

When a poll leaves out open issues for that reason, the adapter logs `skipped open issues without a state label` at INFO with the number skipped, and logs again only when the number changes. `sortie --dry-run` logs it too.

A running issue whose state label is removed keeps running through one poll that reads no state, because editing labels by hand can pass through a moment with none. At the second consecutive poll that reads none, Sortie stops the worker and keeps its workspace. A queued retry and a [stage](/reference/workflow-config/#dispatch) move wait for a second such poll in the same way.

### Case handling

All comparisons are case-insensitive. A label named `"In-Progress"` matches the configured value `"in-progress"`. All stored and compared values are lowercased when the adapter is built.

---

## API operations

The adapter implements every method of the tracker contract against GitHub's issues, search, and comments surfaces. Which route serves which call is GitHub's to document; see [external references](#external-references). What follows is the behaviour those calls produce, which is Sortie's.

### Candidate polling

Without `query_filter`, the adapter reads open issues and filters them by state label on the client. With `query_filter` set, it moves to the search surface and lets GitHub apply the filter, composing your expression with a repository and open-issue constraint. A filter that contains `field.` is sent with `advanced_search=true`, without which an issue field qualifier matches nothing. No other filter gets the flag, because it changes how several `repo`, `org`, or `user` qualifiers combine. That choice is the one with operational consequences: search is metered far more tightly, so a filter plus a short poll interval is what exhausts a budget. See [rate limits](#rate-limits).

Pull requests are removed from every response. GitHub's issues surface returns both, and Sortie drops the pull-request entries rather than dispatching an agent against one.

Paging is bounded. The adapter reads 50 records per page and stops at 200 pages, so a single poll sees at most 10,000 issues. On reaching that ceiling it logs a warning and returns what it has rather than failing, which means a repository larger than the ceiling is truncated at the tail. The search endpoint serves at most 1,000 results. When a search matches more, the adapter logs `github search truncated at its result limit`, once until a listing stays within the limit, and the newest issues are the ones missing. A search response that reports incomplete results also logs a warning and is used rather than discarded.

Comments are not fetched during candidate polling. They are `nil` on those issues and are read on demand.

### Comment reads for the feed

With the [comment feed](/reference/workflow-config/#comment_feed) on, a turn that has no comment read to reuse makes one read of the issue's comments, 100 per page. After the first read of a run, each page request carries the `ETag` GitHub gave for that page, so a page that has not changed answers `304 Not Modified` and contributes no comments. A page that changed, or a page that is new, is read in full. Sortie keeps the page `ETag` values between turns and sends the page after a full page every time, because an `ETag` follows the page body alone and a new comment can open the next page. A read stops at the first page shorter than 100 comments, or at 200 pages with a warning.

### Single-issue reads

Fetching one issue by ID issues several requests, because state, labels, and blocker relationships live on different surfaces. Naming a pull request number directly is an error rather than a silent miss.

Fetching the states of many issues sends one request per issue, at most 8 at a time, rather than one batched request: there is no bulk state endpoint, so the number of requests grows linearly with the number of issues in flight. An issue that has been deleted or moved is omitted from the result rather than failing the batch. GitHub answers a read of a deleted issue with `410`, which counts as a missing issue, here and when one issue is read by ID.

### Terminal-state reconciliation

At startup the adapter resolves terminal states through the search surface, one query per terminal-state label. Each of those queries draws on the search budget, so a workflow with many terminal states pays for them at every reconciliation.

### Writes

A transition sets the state label and removes the ones it replaces. A comment is appended rather than edited. Both require a token that can write to issues; see [authentication](#authentication).

A comment body is Markdown and is posted to GitHub as given, with no conversion; the [stop statement](/reference/agent-extensions/#stop-statement) travels in it as ordinary text.

Sortie reads the new comment's `id` from GitHub's response and records it, which is how the feed knows a comment is Sortie's own and does not deliver it back to the agent. A response without an `id` fails the write with `tracker_payload_error`.

### Label writes

Adding a label, such as an escalation label or a [stage label](/reference/workflow-config/#dispatch), sends `POST /repos/{owner}/{repo}/issues/{number}/labels` with that one name, which leaves the issue's other labels alone. A name the repository has no label for is created by GitHub rather than rejected; see [pre-creating labels](#pre-creating-labels). GitHub answers with the issue's label list, and the adapter checks the new label in it.

Removing a label first pages through the issue's labels and keeps every one whose name equals the argument ignoring letter case. Each match is deleted by name with its own `DELETE /repos/{owner}/{repo}/issues/{number}/labels/{name}`. An issue that carries no match gets no request, so removing an absent label succeeds and changes nothing.

A delete that GitHub answers as not found or invalid does not stop the others, and a fresh read of the issue's labels decides whether the removal stands. The replace-all form of the labels route is never used, so a label someone adds between the read and the write survives.

An add after which the issue does not carry the label, or a removal after which it still does, fails with `tracker_payload_error`. Removing needs the same token permission as adding: **Issues** write on a fine-grained token, `repo` on a classic one. Stage chains therefore run on GitHub with no extra setup.

## Field mapping

| Template field | GitHub source | Normalization |
|---|---|---|
| `.issue.id` | `number` | The issue number as a string. Same value as `.issue.identifier`. |
| `.issue.identifier` | `number` | The issue number as a string, for example `"42"`. |
| `.issue.title` | `title` | String, as-is. |
| `.issue.description` | `body` | `nil` → `""`. Markdown pass-through. |
| `.issue.priority` | _(not available)_ | Always `nil`. GitHub names a priority and gives it no number. |
| `.issue.priority_name` | `issue_field_values` | The option chosen in the [`Priority` issue field](#priority-field). Empty string when there is none. |
| `.issue.state` | `labels` + `state` | Derived via [state derivation algorithm](#state-derivation). |
| `.issue.branch_name` | _(not available)_ | Always `""`. Issues API does not expose branch metadata. |
| `.issue.url` | `html_url` | String, as-is. |
| `.issue.labels` | `labels[].name` | Each label lowercased. Non-nil empty list when no labels. |
| `.issue.assignee` | `assignees[0].login` | First assignee's login. Empty string when no assignees. |
| `.issue.issue_type` | `type.name` | String, as-is. Empty string when `type` is null (organization-level issue types not configured). |
| `.issue.parent` | `/issues/{id}/parent` | `nil` in list normalization; populated by a [single-issue read](#single-issue-reads). `nil` on 404. |
| `.issue.comments` | `/issues/{id}/comments` | `nil` in list normalization; populated by a [single-issue read](#single-issue-reads) or when comments are fetched on demand. |
| `.issue.blocked_by` | `/issues/{id}/dependencies/blocked_by` | Empty list in list normalization; populated by a [single-issue read](#single-issue-reads) or, for a candidate, by the [blocker extraction](#blocker-extraction) resolver. |
| `.issue.created_at` | `created_at` | ISO-8601 string, as-is. |
| `.issue.updated_at` | `updated_at` | ISO-8601 string, as-is. |

### ID and Identifier

Both `.issue.id` and `.issue.identifier` map to the GitHub issue number. The global integer `id` field returned by the API is not used as the adapter's ID: it cannot be used to look up issues via the REST API. As a result, looking up issue states by ID or by identifier is structurally equivalent for this adapter.

### Comment normalization

| Template field | GitHub source | Normalization |
|---|---|---|
| `.id` | `id` | The numeric ID as a string. |
| `.author` | `user.login` | String, as-is. |
| `.body` | `body` | Markdown pass-through. |
| `.created_at` | `created_at` | ISO-8601 string, as-is. |

The feed reads two more things from each comment. The first is the author's kind, which decides whether `authors: members` can count the comment:

| GitHub account | Kind | Counts as a member |
|---|---|---|
| `user.type` is `User`, comment not created through a GitHub App | Person | When the login has write or admin permission, or is in `include_authors` |
| `user.type` is `User`, comment created through a GitHub App (`performed_via_github_app` is set) | App | Only when the login is in `include_authors` |
| `user.type` is `Bot`, such as `dependabot[bot]` or an app's own `[bot]` account | Bot | Only when the login is in `include_authors` |
| Any other `user.type`, or none | Unknown | Not delivered under `members` |

`user.type` decides before the app does, so an app's own `[bot]` account is a bot. The second is `updated_at`, which the feed uses to see that a comment was edited. `authors: all` delivers every kind.

### Priority field

Sortie reads GitHub's own priority from the single-select issue field named `Priority`, ignoring letter case. The value arrives with the issue, so reading it costs no request. A field with another name or type, a renamed field, and a field the token can't see all read as no priority. Priority labels are ordinary labels.

Issues with a value start in the order of the options in the field's definition, ahead of issues without one. This applies without any configuration, so an issue marked `Low` starts before an issue whose field is empty. To change that, see [choose which issues start first](/guides/choose-which-issues-start-first/).

The option order comes from one extra GraphQL request after each candidate listing in which an issue has a value, including the listing behind the agent's `search_issues` operation. When that request fails or finds no such field, the listing still succeeds with the last order Sortie read, or by issue age before it has read one. It logs `priority field order not read` once until a read succeeds.

A [priority condition](/reference/workflow-config/#priority-conditions) on GitHub takes option names. A number predicate never matches.

### Blocker extraction

Candidate polling does not call the dependencies route. Every candidate is marked unresolved by default, and each candidate's blockers are resolved once the cheaper dispatch checks pass, bounded by a per-poll budget shared across every candidate that needs a read. A single-issue read still reads the route directly and resolves the candidate's list immediately.

Each candidate list response carries a per-issue dependency summary:

```json
{
  "issue_dependencies_summary": {
    "blocked_by": 0,
    "blocking": 0,
    "total_blocked_by": 2,
    "total_blocking": 0
  }
}
```

A candidate whose summary reports `total_blocked_by: 0` is resolved from that field alone, at no extra request. Every other shape, including a missing or null summary, needs the separate read. `blocked_by` in the summary counts only dependencies GitHub still considers open, which is not the question dispatch asks (a closed dependency can still sit in an active Sortie state), so the adapter reads `total_blocked_by` instead.

`GET /repos/{owner}/{repo}/issues/{issue_number}/dependencies/blocked_by` returns a JSON array of full issue objects blocking the queried one. Each becomes a blocker entry with `.id` and `.identifier` set to the blocker's issue number, `.display_id` set to the qualified `owner/repo#N` form, and `.state` derived from the blocker's own labels the same way the adapter derives any issue's state.

A 404, or any other non-2xx response, is a failure rather than an empty list: the route answers a genuinely empty blocker list with `200` and `[]`, so a 404 means the issue or the route itself is gone, which the adapter is not entitled to read as "no blockers."

A candidate whose read fails this way is held out of dispatch and retried on a later poll. See [candidate eligibility](/reference/state-machine/#candidate-eligibility) for the dispatch-side effect and the [Prometheus metrics reference](/reference/prometheus-metrics/#counters) for the `sortie_candidate_holds_total` counter this produces.

---

## Error mapping

| HTTP status | Condition | Error kind |
|---|---|---|
| 200–299 | Success | _(none)_ |
| 400 | Bad request | `tracker_payload_error` |
| 401 | Invalid or expired token | `tracker_auth_error` |
| 403 | Primary rate limit (`x-ratelimit-remaining: 0`) | `tracker_api_error` |
| 403 | Secondary rate limit (body contains `"rate limit"`) | `tracker_api_error` |
| 403 | Insufficient permissions | `tracker_auth_error` |
| 404 | Resource not found | `tracker_not_found` |
| 405 | Method not allowed | `tracker_api_error` |
| 409 | Conflict | `tracker_api_error` |
| 410 | Gone (for example, deleted repository) | `tracker_api_error`. A read of one issue or of its state treats it as a [missing issue](#single-issue-reads) instead. |
| 422 | Validation failed | `tracker_payload_error` |
| 429 | Rate limited | `tracker_api_error` |
| 5xx | GitHub server error | `tracker_transport_error` |
| - | Network or DNS failure | `tracker_transport_error` |
| - | JSON decode failure on success response | `tracker_payload_error` |
| other | Unexpected status code | `tracker_api_error` |

### 403 disambiguation

GitHub uses HTTP 403 for both permission errors and secondary rate limits. The adapter applies a three-step check in order:

1. If the `x-ratelimit-remaining` header equals `"0"` → `tracker_api_error` (primary rate limit).
2. If the response body (up to 512 bytes) contains `"rate limit"` (case-insensitive) → `tracker_api_error` (secondary rate limit).
3. Otherwise → `tracker_auth_error` (insufficient permissions).

The `Retry-After` header value from 429 responses is included in the error message for diagnostics.

For the full error taxonomy and operator guidance, see the [error reference](/reference/errors/#tracker-errors).

---

## Pagination

All list endpoints use Link header-based pagination.

| Parameter | Value |
|---|---|
| `per_page` | `50` (fixed page size) |
| Next page URL | Extracted from the `Link: <url>; rel="next"` response header. Absent when on the last page. |

The adapter follows `rel="next"` links directly and does not construct URLs manually. A maximum of 200 pages are fetched per operation. When the limit is reached, accumulated results are returned with a WARN log.

---

## Rate limits

GitHub meters the REST API and its search endpoint on separate budgets, and search is the tighter of the two. The current quotas are GitHub's to publish; see [external references](#external-references).

What decides how much of either budget Sortie spends is the poll interval and whether `query_filter` is set. Without a filter, candidate polling uses the issues endpoint. With one, it uses search, which is metered far more tightly, so a short `polling.interval_ms` combined with a filter is the configuration most likely to exhaust a budget. Terminal-state reconciliation at startup also uses search.

When issues carry a value in the [`Priority` field](#priority-field), each candidate listing adds one GraphQL request. GraphQL has a budget of its own.

With the comment feed on, a turn adds requests to the REST budget, not the search budget:

- One comment read, which costs one request per page of 100 comments. On a turn after the first it is usually one `304` per page, which GitHub does not count against the rate limit. A first turn that reuses the dispatch's read, such as a retry or the release of a parked issue, makes none.
- With `authors: members`, one collaborator-permission request per author until that author is granted, and one more for each new comment from an author who was refused. `authors: all`, `include_authors` matches, and bot and app comments make none.
- A run that uses self-review makes one more comment read for each review and fix turn.

Sortie does not throttle client-side. When a budget is exhausted the request fails as `tracker_api_error` and Sortie waits for the next poll. Raise `polling.interval_ms` or drop the filter.

## SCM and CI surface

The `github` kind also provides an SCM adapter and a CI status provider, so a GitHub-backed deployment drives the pull-request reactions: review-comment feedback, CI-failure escalation, auto-merge, branch cleanup, and post-merge issue closure. The reaction kinds and their lifecycle are provider-agnostic and documented in the [reactions reference](/reference/reactions/); `provider: github` on a reaction block activates this adapter, and [how to set up PR reactions](/guides/setup-pr-reactions/) covers the operator procedure. This section documents only the GitHub-specific behavior.

Both surfaces read `endpoint` from a top-level `github:` block first, the same [adapter pass-through configuration](/reference/workflow-config/#adapter-pass-through-configuration) mechanism the [`user_agent` field](#configuration) uses, and fall back to `tracker.endpoint` when the block omits it and `tracker.kind` is also `github`. Either way the resolved value is validated exactly like `tracker.endpoint`: a value that is not an absolute http(s) URL with a hostname is rejected when the adapter is built, before either one makes a request. `sortie validate` only inspects `tracker.endpoint`, so a `github:` block override that would fail this check is not caught offline.

### Mergeability

The pull request read supplies the draft flag, the head SHA (the CI ref), the head branch, the base branch, and the merged flag. Its `mergeable_state` string maps onto the [normalized mergeability states](/reference/reactions/#normalized-mergeability-states). The comparison ignores case and surrounding whitespace.

| `mergeable_state` | Mergeability |
|---|---|
| `clean` | `clean` |
| `unstable` | `unstable` |
| `blocked`, `behind`, `draft` | `blocked` |
| `dirty` | `dirty` |
| Any other value | `unknown` |

### Merge commit identifier

The merge commit identifier comes from a second read, `PullRequest.mergeCommit.oid` on the GraphQL API. The pinned REST API version no longer carries `merge_commit_sha` on the pull request payload. The GraphQL read is issued only for a pull request the REST payload reports as merged, and a pull request GitHub reports with no merge commit yields an empty identifier rather than an error.

The GraphQL endpoint is `/graphql` on the configured host, or `/api/graphql` when `endpoint` ends in the GitHub Enterprise Server `/api/v3` suffix. A deployment that configures the [`merge_completion` reaction](/reference/reactions/#reactionsmerge_completion) needs a credential that can reach it, since that kind latches on the merge commit identifier.

A failed GraphQL read surfaces as an error, and the reaction retries it with backoff. A successful read that reports no merge commit yields an empty identifier instead, which the reaction tolerates for 30 minutes before it escalates, without transitioning the issue, and keeps watching for the identifier.

### CI status provider

The CI status provider drives the [`ci_failure` reaction](/reference/reactions/#reactionsci_failure). Reading a ref's CI status (`GET /repos/{owner}/{repo}/commits/{ref}/check-runs`, paginated) reduces the check runs through the same aggregate rule every forge provider shares; neither the route's own `total_count` nor a platform-computed verdict is trusted. `{owner}/{repo}` is the repository the pull request lives in, taken from the pull request's `owner` and `repo`, never from `tracker.project`. The job and job-log reads below use the same repository.

Two of the conclusion mappings are Sortie's own policy rather than a pass-through of GitHub's check-run conclusion: a run reporting `action_required` maps to failing, because the agent cannot perform the manual UI action a check like this is waiting on, and a run reporting `stale` maps to pending, because the check run that superseded it carries the conclusion that actually matters. Every other recognized conclusion maps to its direct domain equivalent; an unrecognized value maps to pending.

On a failing verdict, the provider fetches a log excerpt only for a failing run whose `app.slug` is `github-actions`: a failing run from a third-party GitHub App check has no log to fetch through this route. GitHub Actions creates one check run per workflow job, so the check run ID doubles as the job ID for the Actions job-logs route.

The excerpt is the output of the job's failing step, built from two reads: the job (`GET /repos/{owner}/{repo}/actions/jobs/{job_id}`) for its step list, then the job log. A `max_log_lines` of zero omits it. The [excerpt format](/reference/reactions/#reactionsci_failure) is shared by every provider.

The failing step is the first step, by step number, that ran and concluded `failure` or `timed_out`. When none did, it is the first step that concluded `cancelled`, which is where a job that timed out or was cancelled spent its time. A skipped step is never chosen, and neither is a step that failed under `continue-on-error`, because GitHub reports it as successful.

The job log carries no step names, so the step is cut out of it by the step's start and completion times. Its output begins at the step's header line (`##[group]Run ...`, `Post job cleanup.`, or the line a background-step control step prints) and ends at the last `##[error]` line the step wrote.

The first step that ran prints no header and begins at its start time. Output that later steps wrote in the same second, such as an `if: failure()` upload or the post-job cleanup, stays out. Each line keeps its text and loses its leading timestamp.

A step whose time span overlaps another step's, as with background and `parallel:` steps, begins at its start time, has no header lines, and keeps the lines the other steps wrote in the meantime; the opening note says so.

The excerpt is the end of the job log, with the matching note, when the job's step list cannot be read, no step failed or was cancelled, the step's output holds no `##[error]` line, or the read of the log stops before the step is complete. A failed read of the log itself yields no excerpt, and a warning is logged.

#### Checks for a handoff hold

Under a [handoff hold](/reference/reactions/#handoff-hold), and on the CI watch after it while `hold_handoff` is on, the read covers more than check runs:

| Source | What counts as a check |
|---|---|
| Check runs | The latest try of each job. For an app other than GitHub Actions, the newest check run of each name. |
| Commit statuses | Each status, under its context name. |
| Actions workflow runs | A `push` or `pull_request` run that is not completed, or waits for approval, is one unfinished check under the workflow's name. A run that failed, timed out, or was canceled without reporting a job counts under that name too. |

The required checks are the names that the repository's rulesets and classic branch protection require on the base branch. Names match exactly.

A token that gets `403` on check runs reads the jobs of those workflow runs and the commit statuses instead, and learns the combined state of the commit from the GraphQL API. GitHub offers no check-run permission to a fine-grained personal access token. With such a token the following applies:

- The checks of other apps cannot be listed. `ignore_checks` cannot leave out one of them, and while an ignored check has not passed, a running or failed combined state counts as unreadable.
- Once everything visible passed, a required check that has still not reported two minutes after Sortie first read the commit stops holding the handoff.

Naming a GitHub Actions job in `ignore_checks` leaves the job out, but a workflow run that is unfinished or waits for approval is still a check under the workflow's name. Listing the workflow's name too removes it, and Sortie then no longer sees jobs of that workflow that have not started.

| Read | Fine-grained token permission |
|---|---|
| The pull request | **Pull requests** (read) |
| Commit statuses | **Commit statuses** (read) |
| Workflow runs, and jobs when check runs are refused | **Actions** (read) |
| Required checks from rulesets | **Metadata** (read) |
| Required checks from branch protection | **Contents** (read) |

A GitHub App also uses **Checks** (read) for check runs. Without access to the required list, every check is required. A refused commit status, workflow run, or job read ends the hold with the reason [`checks_unreadable`](/reference/reactions/#how-a-handoff-hold-ends) on the second refusal in a row, and the comment names the missing permission.

### SCM write operations

The write surface covers merging a pull request, deleting a branch, and removing a label. The supported merge strategies are `merge`, `squash`, and `rebase`, the same set the auto-merge [`strategy` field](/reference/reactions/#reactionsauto_merge) accepts; the value is sent as-is as the merge method.

Merging a pull request sends `PUT /repos/{owner}/{repo}/pulls/{number}/merge` carrying the commit title, the commit message, the merge method, and the expected head SHA as a stale-merge precondition.

| Merge outcome | GitHub response | Mapping |
|---|---|---|
| Merged | HTTP 200, `merged: true` | Success, carrying the merge commit SHA. |
| HTTP 200, `merged: false` | n/a | Conflict error directly, with no "already merged" marker. |
| Already merged, or the expected head SHA is stale | HTTP 405 or 409 | Conflict error. The adapter re-reads the pull request and attaches the "already merged" marker only when that re-read confirms it merged. |

The already-merged marker is never read from GitHub's rejection text: the adapter re-reads the pull request after any 405 or 409 and attaches the marker only when the re-read shows the merge landed.

Deleting a branch calls `DELETE /repos/{owner}/{repo}/git/refs/heads/{branch}`. An already-gone branch (HTTP 404) is a no-op.

Removing a label from a pull request takes the same path as the tracker's [label removal](#label-writes): a read of the pull request's labels, one `DELETE /repos/{owner}/{repo}/issues/{number}/labels/{label}` per case variant, and a check of the result. A blank label, a label the pull request does not carry, and a pull request that no longer exists are no-ops; any other failure surfaces as an error.

### Review comment times

An inline comment counts as written when its review is submitted, not when its draft was saved. The `review_comments` debounce window and the [outdated comment rule](/reference/reactions/#outdated-comments) both read that time.

To date the change that outdated a thread, Sortie reads the activity log of the pull request's head repository (`GET /repos/{owner}/{repo}/activity`), which is the fork for a pull request from a fork. The token needs read access to that repository's contents: **Contents** (read) on a fine-grained token or GitHub App. A classic `repo` token covers it.

Without that access, review feedback keeps working and Sortie logs no warning, but it cannot date any change. An outdated reply then reaches a run even if a person's push had already settled it, and the first comment of an outdated thread reaches none. The same happens when the log shows no push that moved the branch off the commented commit, as after a base branch change.

### Token scope for auto-merge

The auto-merge scope check calls `GET /rate_limit` and reads the `X-OAuth-Scopes` response header. Classic personal access tokens populate that header; fine-grained tokens and GitHub App installation tokens do not, and an absent or empty header is the "unable to verify" result. Sortie fails open and lets auto-merge proceed.

When the header is present, the legacy `repo` scope satisfies every requirement by itself; otherwise the check looks for `pull_requests:write` (required to merge a pull request) and, when the workflow's auto-merge configuration also deletes the branch, `contents:write` (required to delete the branch).

---

## External references

- [GitHub REST API documentation](https://docs.github.com/en/rest): entry point for all endpoints called by this adapter
- [Issues REST API](https://docs.github.com/en/rest/issues/issues): fetch, list, and comment endpoints used for candidate polling, state-based lookups, and posting comments
- [Search issues and pull requests](https://docs.github.com/en/rest/search/search#search-issues-and-pull-requests): the search API used when `query_filter` is configured
- [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api): Link header semantics this adapter follows for `rel="next"`
- [REST API rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api): primary and search bucket limits referenced above
- [Managing personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens): generate the token used in `GITHUB_TOKEN`
