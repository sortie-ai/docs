---
title: "Linear Adapter"
description: "Linear tracker adapter reference: GraphQL configuration, API-key authentication, workflow-state mapping, identifiers and team scoping, query_filter, pagination, rate limits, and body-first error mapping."
author: Sortie AI
date: 2026-06-15
weight: 140
url: /reference/adapter-linear/
---
The Linear adapter connects Sortie to Linear over a single GraphQL endpoint, `POST https://api.linear.app/graphql`. It is registered under kind `"linear"`, fetches issues with Relay cursor pagination, and normalizes responses to the same [issue object](/reference/workflow-config/#issue) fields. Linear is a GraphQL API and reports application errors inside HTTP 200 bodies, so the adapter classifies a response by its top-level `errors` array before the HTTP status, unlike the REST trackers. The canonical API documentation is [Linear Developers: GraphQL](https://linear.app/developers/graphql).

See also: [WORKFLOW.md configuration](/reference/workflow-config/) for the full tracker schema, [how to connect Sortie to Linear](/guides/connect-to-linear/) for setup instructions, [error reference](/reference/errors/) for all tracker error kinds, [environment variables](/reference/environment/) for `$VAR` expansion behavior.

---

## Configuration

The adapter reads its configuration from the `tracker` section of the [WORKFLOW.md front matter](/reference/workflow-config/). Three fields are required; the rest have defaults.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `kind` | string | Yes | - | Must be `"linear"`. |
| `api_key` | string | Yes | - | Linear personal API key. Sent verbatim in the `Authorization` header, no `Bearer` prefix. See [authentication](#authentication). |
| `project` | string | Yes | - | Linear **team key** (e.g., `ENG`), the prefix on issue identifiers. Not a Linear project. See [identifiers and team scoping](#identifiers-and-team-scoping). |
| `endpoint` | string | No | `https://api.linear.app/graphql` | GraphQL endpoint URL. There is no self-hosted Linear; overriding serves tests and mocks. A present value must be an absolute http(s) URL with a hostname, or the adapter is rejected when it is built. |
| `active_states` | list of strings | Yes | - | Workflow-state names eligible for dispatch. An empty list dispatches nothing. See [state lists](#state-lists). |
| `terminal_states` | list of strings | No | - | Workflow-state names that trigger workspace cleanup. See [state lists](#state-lists). |
| `handoff_state` | string | No | _(absent)_ | Workflow-state name set after a successful agent run. Must appear in neither `active_states` nor `terminal_states`. Absent disables handoff. |
| `query_filter` | string | No | `""` | Raw Linear `IssueFilter` JSON fragment, ANDed with the team and state constraints. See [query filter](#query-filter). |

`user_agent` is not a Linear adapter config key an operator can set. Sortie sets the tracker role's value to its own version string, and `linear` fills no SCM or CI role, so a value supplied in a top-level `linear:` block is ignored.

`tracker.in_progress_state` is validated and executed by the orchestrator the same way for every tracker kind: it drives a dispatch-time transition by transitioning the issue, gated on dispatch posture rather than on tracker kind, so it works under `kind: linear` the same way it does under Jira or GitHub.

The one real difference is when each check runs. The Linear adapter reads `active_states`, `terminal_states`, and `handoff_state` when it is built and checks each against the team's workflow states (see [canonical-casing preflight](#canonical-casing-preflight)), but it never reads `in_progress_state` itself. A misconfigured `in_progress_state` therefore surfaces only at dispatch time, as a `tracker_payload_error` from the transition, rather than as a failure when the adapter is built.

State names are compared case-insensitively at startup and resolved to the team's canonical casing. `active_states` and `terminal_states` must not overlap, and `handoff_state` must appear in neither list. See [state model](#state-model).

`sortie validate` checks `endpoint`, `project`, and the state lists for this same shape without making network calls, reusing the rules enforced when the adapter is built. A malformed `endpoint` is reported as `tracker.endpoint.invalid`; an empty value is not, since the adapter substitutes the default host for it. Unlike the sibling forge adapters, there is no plain-`http` warning here, because Linear has no self-hosted deployment mode to make the distinction meaningful.

A `project` value containing whitespace is an error, and one containing a slash draws a warning that it looks like a GitHub-style `owner/repo` value rather than a Linear team key. A padded state name is an error here, not a warning as on the sibling forge adapters, because the adapter matches a configured name against the team's workflow states exactly; an overlap between `active_states` and `terminal_states` is also an error.

State collisions involving `handoff_state` or `in_progress_state` are rejected before Sortie starts, the same way for every tracker kind; see [startup and configuration errors](/reference/errors/#startup-and-configuration-errors).

```yaml
tracker:
  kind: linear
  api_key: $SORTIE_LINEAR_API_KEY
  project: ENG
  query_filter: '{"labels": {"some": {"name": {"eq": "agent-ready"}}}}'
  active_states:
    - Backlog
    - Todo
    - In Progress
  handoff_state: In Review
  terminal_states:
    - Done
    - Canceled
    - Duplicate
```

`api_key` accepts [`$VAR` indirection](/reference/environment/#var-indirection-in-workflowmd).

---

## Authentication

The adapter authenticates with a Linear personal API key. The key is sent **verbatim** in the `Authorization` header with **no `Bearer` prefix**:

```
Authorization: <api_key>
```

The adapter sends the key exactly as configured, so the value must be the bare key with no scheme and no surrounding whitespace; a `Bearer` prefix or stray whitespace becomes part of the credential and fails authentication. Personal keys carry the `lin_api_` prefix; `sortie validate` warns when a configured key lacks it or carries surrounding whitespace, and suggests `api_key: $SORTIE_LINEAR_API_KEY` when the field is empty but that variable is set.

Fixed headers on every request:

| Header | Value |
|---|---|
| `Authorization` | The `api_key` value, verbatim. |
| `Content-Type` | `application/json` |
| `User-Agent` | `sortie/<version>`, set by Sortie. |

The HTTP client has a 30-second per-request timeout. Context cancellation propagates; a cancelled context aborts the in-flight request.

### Startup preflight

The adapter runs the `viewer` query to classify the key before the first poll cycle. A valid key returns the acting user on HTTP 200. An invalid, missing, or revoked key fails the `viewer` query, which the adapter routes through the same [error model](#error-model) that classifies every other call, mapping it to `tracker_auth_error` and blocking Sortie from starting.

### OAuth

OAuth 2.0 is not supported. The orchestrator runs as a single headless principal with no interactive authorization flow and no user-facing callback, which an OAuth token exchange requires and a personal API key does not.

---

## State model

Every Linear workflow state carries a `type` category defined by Linear; see [external references](#external-references) for the full enumeration. States are team-scoped: two teams can each have an "In Progress" state with different UUIDs, and a team can have several states of the same `type` (for example, "In Review" and "QA").

### Name-based mapping

The adapter maps issues by configured state **name**, not by `type`. `.issue.state` is `issue.state.name` with original casing preserved. The `type` category does not drive selection; it serves a startup tripwire that treats three categories, `completed`, `canceled`, and `duplicate`, as terminal. The tripwire emits a WARN when a configured `active_states` entry resolves to one of those three categories, or a `terminal_states` entry resolves to a category outside them.

### Canonical-casing preflight

Linear's `state.name.in` filter is case-sensitive. When the adapter is built, it fetches the team's states once, matches each configured name case-insensitively, and caches the team's exact casing. Fetch queries send the canonical names. A configured name that no state on the team matches is rejected when the adapter is built, with `tracker_payload_error` (`state "<name>" not found in team "<key>"`); an unknown team key is rejected the same way (`unknown team key "<key>"`). The same query reads the workspace's URL key, and the adapter builds the team's page address from it, `https://linear.app/<workspace URL key>/team/<team key>`. [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state) serves that address as `config.tracker.project_url`, and serves none when the response carries no workspace URL key.

### State lists

The adapter applies no default lists. Write `active_states` and `terminal_states` with the names of the team's workflow states, as in the example above. An empty `active_states` dispatches nothing, and an entry cannot be blank. Every configured name must exist in the team, or the adapter is rejected when it is built.

`handoff_state` is absent unless configured, and dispatch-time handoff is disabled without it.

---

## Identifiers and team scoping

Linear exposes three identifier-like values per issue.

| Value | Example | Properties |
|---|---|---|
| `issue.id` | `a7c4f8e2-1b9d-4e3a-8f2c-6d5e4a3b2c1f` | UUID. Stable, globally unique. |
| `issue.identifier` | `ENG-123` | Human-readable. Team key plus issue number. |
| `issue.number` | `123` | Numeric part. Unique only within a team. |

`.issue.id` maps to `issue.id`; `.issue.identifier` maps to `issue.identifier`. The `issue(id:)` query accepts either the UUID or the human identifier. The adapter passes the form it holds and never constructs one form from the other.

`tracker.project` selects the Linear **team key**, not a Linear project. Workflow states are team-scoped, so the state model is well-defined only relative to one team. The team key is also the identifier prefix, which mirrors the Jira adapter where `project` is the issue-key prefix. Linear projects are cross-team containers that do not own states or identifiers. The team filter is `team: { key: { eq: "<key>" } }`; no team UUID resolution is needed for reads.

---

## Field mapping

The adapter normalizes Linear GraphQL responses to [issue object](/reference/workflow-config/#issue) fields.

| Template field | Linear source | Normalization |
|---|---|---|
| `.issue.id` | `issue.id` | UUID string, as-is. |
| `.issue.identifier` | `issue.identifier` | String, as-is (e.g., `ENG-123`). |
| `.issue.title` | `issue.title` | String, as-is. |
| `.issue.description` | `issue.description` | Markdown. Null maps to empty string. |
| `.issue.priority` | `issue.priority` | `0` (No priority) maps to `nil`. `1` (Urgent), `2` (High), `3` (Medium), `4` (Low) map to a non-nil integer. |
| `.issue.priority_name` | `issue.priority` | `Urgent`, `High`, `Medium`, or `Low` for levels `1` to `4`. Empty string otherwise. |
| `.issue.state` | `issue.state.name` | String with original casing preserved. |
| `.issue.branch_name` | `issue.branchName` | Opaque string, as-is. The prefix is workspace-configurable; it is never parsed. |
| `.issue.url` | `issue.url` | String, as-is. Provided directly, not constructed. |
| `.issue.labels` | `issue.labels.nodes[].name` | Each label lowercased. Non-nil empty list when no labels. |
| `.issue.assignee` | `assignee.displayName` | Fallback to `name`, then `email`. Null assignee maps to empty string. |
| `.issue.issue_type` | _(not available)_ | Always empty. Linear has no native issue-type field. |
| `.issue.parent` | `issue.parent` | `{id, identifier}` to `{.id, .identifier}`. `nil` when absent. |
| `.issue.comments` | Separate connection | `nil` on candidate fetch. Populated when the issue is read individually. |
| `.issue.blocked_by` | `issue.inverseRelations.nodes` | Nodes where `type == "blocks"`. See [blocker extraction](#blocker-extraction). |
| `.issue.created_at` | `issue.createdAt` | ISO-8601 timestamp string, as-is. |
| `.issue.updated_at` | `issue.updatedAt` | ISO-8601 timestamp string, as-is. |

The adapter returns candidates in the order Linear serves them, and Sortie puts them in [dispatch order](/reference/state-machine/#dispatch-order), where a lower priority level comes first and issues with no priority come last. The `search_issues` agent operation returns the served order.

The nested `labels` connection returns the first 25 labels. For an issue that carries more, the adapter reads the rest with a separate paginated query, so `.issue.labels` holds every label of the issue on candidate polls, state queries, and single-issue reads.

The nested `inverseRelations` connection is capped at the first 25 nodes and is not paginated. An issue that exceeds that cap emits a WARN (`nested connection truncated`) and is held out of dispatch: its blockers are marked unresolved, so `.issue.blocked_by` renders as `nil` rather than a possibly incomplete list. See [candidate eligibility](/reference/state-machine/#candidate-eligibility) for the dispatch-side effect.

### Comment normalization

| Template field | Linear source | Normalization |
|---|---|---|
| `.id` | `comment.id` | String, as-is. |
| `.author` | `comment.user.displayName` | Fallback to `user.name`, then `botActor.name`, else empty string. A comment from an external person carries no name, so `.author` is empty for it unless a bot actor is also present. |
| `.body` | `comment.body` | Markdown pass-through. |
| `.created_at` | `comment.createdAt` | ISO-8601 timestamp string, as-is. |

Linear returns comments newest-first. The adapter re-sorts them ascending by creation time before returning.

### Comment feed

With the [comment feed](/reference/workflow-config/#comment_feed) on, the adapter reports who wrote each comment so the feed can decide whether to deliver it. The rules of the feed itself are on the linked page; this section covers what is specific to Linear.

The identity that `include_authors` and `exclude_authors` match is the Linear ID of the account that wrote the comment, never a display name. The adapter takes the first shape the comment carries:

| Comment carries | Identity | Treated as |
|---|---|---|
| `user` with `app: true` | `user.id` | Bot |
| `user` and `botActor` | `user.id` | App acting for a person |
| `user` only | `user.id` | Person |
| `externalUser` | `externalUser.id` | External person (a comment relayed by an integration) |
| `botActor` only | `botActor.id` | Bot |
| None of these | Empty | Unidentified |

With `authors: members`, a person is a member: commenting on a Linear issue already requires workspace access, so Sortie makes no access lookup and no extra request per author. Bots, apps, external persons and comments with no identifiable author are delivered only when their identity is in `include_authors`. The identity to list is the `id` of the `user`, `externalUser` or `botActor` object that Linear's API returns on the comment.

A comment Sortie posts to the issue is never delivered to the agent. Sortie recognizes it by the comment ID Linear returns when the comment is created.

The first read of a run lists every comment on the issue, 50 per page, oldest first. Later reads list only comments whose `updatedAt` is at or after the newest update time the previous read saw, minus 30 seconds. The margin covers a comment that Linear stamped before it was committed. The filter runs on Linear's side, and it also catches an edit, because an edit moves `updatedAt`. A comment read twice because of the margin reaches the agent once, unless its text changed.

Sortie writes a comment as Markdown and sends the body to Linear as given. A comment that carries the agent's [stop statement](/reference/agent-extensions/#stop-statement) is written the same way.

### Blocker extraction

`.issue.blocked_by` is derived from the issue's `inverseRelations`. When issue A blocks issue B, the relation appears in B's `inverseRelations` as `{ type: "blocks", issue: A }`. For each node whose `type` equals `"blocks"` (compared case-insensitively after trimming), a blocker entry is produced:

| Field | Source |
|---|---|
| `.id` | `node.issue.id` |
| `.identifier` | `node.issue.identifier` |
| `.state` | `node.issue.state.name` |

This data arrives on the same response as a candidate fetch, so resolving blockers costs no separate request, unlike the GitHub and Gitea adapters.

---

## Query filter

`tracker.query_filter` is a raw Linear `IssueFilter` written as a JSON object. The adapter merges it with the team and state constraints it sets internally; Linear ANDs sibling `IssueFilter` fields, so the result selects issues in the configured team, in the configured states, and matching the fragment.

```yaml
# Issues carrying a label named "agent-ready"
query_filter: '{"labels": {"some": {"name": {"eq": "agent-ready"}}}}'

# Issues assigned to the API key's own user
query_filter: '{"assignee": {"isMe": {"eq": true}}}'
```

`team` and `state` are reserved keys. The adapter sets them from `tracker.project` and the configured state lists. A fragment containing either top-level key is rejected when the adapter is built, with `tracker_payload_error` (`tracker.query_filter must not contain a reserved key "team"`; `team` is checked before `state`). A fragment that is not valid JSON, or is not a JSON object, is rejected the same way. The adapter does not validate field names; an unknown `IssueFilter` field surfaces on the first poll as a Linear argument-validation error.

The filter applies to candidate polling and state-based lookups. It does not apply to looking up issue states by ID or by identifier, which use `id` and `number` connection filters; those issues already passed filtering at dispatch time.

---

## Labels

Linear attaches labels by id, not by name, so adding a label by name is a resolve-then-attach sequence. The adapter looks up the name case-insensitively and prefers a label scoped to the configured team over a workspace-scoped label of the same name.

When no label matches, the adapter creates one, always scoped to the configured team. If that create fails with a payload-class error, the adapter re-resolves once on the assumption a concurrent request already created the label, and returns the original create error only if that second resolution also finds nothing. A create refused for the team maps to `tracker_auth_error`.

The label is attached through `addedLabelIds`, so the issue's other labels stay, except in the single-select case below. The mutation's response carries the issue's labels and the adapter checks the new label there; when the response holds more than one page of labels, it reads the issue's labels instead. An add that leaves the label off the issue fails with `tracker_payload_error`. A label failure is not fatal to the run.

Removing a label reads every label on the issue together with its id, keeps the ones whose name equals the argument ignoring letter case, and detaches them by id through `removedLabelIds` in one mutation, so a team label and a workspace label of the same name both go.

An issue that carries no such label gets no mutation, and removing an absent label succeeds without a change. The result is checked the same way as an add: a label still on the issue afterwards fails with `tracker_payload_error`.

Linear can let a label inside a single-select label group (any group not set to multi-select) replace the group's other label on the issue. When the plain add leaves such a label off the issue, the adapter removes the group's other labels from the issue and adds the label again, so the add ends with the label attached whether Linear replaced, rejected, or dropped the first try. A request that fails between that removal and the second add leaves the issue with neither label.

[Stage labels](/reference/workflow-config/#dispatch) work on Linear through these writes. When a chain's stage labels share one single-select group, adding the next stage's label can displace the previous one, in which case the removal that follows finds nothing to do. If the second add fails after that removal, the hop is not made: the run ends on `tracker.handoff_state` and the issue carries no stage label from that group.

Label creation is also gated by a team-level permission setting that some workspaces restrict to team owners; a credential that can otherwise read and write can still be refused there. Removing a label never creates one, so that setting does not affect removal. See [Linear's own documentation](https://linear.app/developers/graphql) for what that setting is currently called and how to change it.

---

## Pagination

Linear uses Relay-style cursor connections. Every connection exposes `pageInfo { hasNextPage endCursor }`. The adapter requests with `after: null`, then `after: endCursor`, until `hasNextPage` is false.

| Property | Value |
|---|---|
| Page size (top-level connections) | 50 |
| Page size (nested `labels`) | 25; labels past the first 25 are read in pages of 50 |
| Page size (nested `inverseRelations`) | 25, not paginated |
| Page cap (top-level connections) | 200 pages; the walk logs a WARN and returns the items accumulated so far rather than continuing past it |
| Cursor | Opaque `endCursor` token, passed back verbatim. Never parsed or constructed. |

When a connection reports `hasNextPage: true` but an empty or absent `endCursor`, the adapter returns `tracker_missing_end_cursor` rather than treating pagination as complete. Silent truncation would be a data-loss bug.

---

## Rate limiting

Linear meters both a request budget and a query-complexity budget, and scales the request budget with the size of the workspace. The current quotas are Linear's to publish, and the adapter reads the remaining allowance from the response headers rather than assuming a figure.

With the [comment feed](/reference/workflow-config/#comment_feed) on, each turn adds one comment read: one request per page of 50 comments. On a quiet issue that is one request returning few or no comments, because later reads ask only for comments updated since the previous read. The first read of a long issue costs one request per 50 comments. A first turn whose dispatch already read the comments reuses that read and makes none. Linear needs no access lookup for `members`, so these reads are the whole cost. They count under the `fetch_comments` operation of `sortie_tracker_requests_total` (see the [metrics reference](/reference/prometheus-metrics/)). With `comment_feed.enabled: false` the adapter makes none of them.

Sortie does not throttle client-side. When the remaining allowance reaches zero the adapter logs a `rate limit exhausted` warning. A throttled response classifies as `tracker_api_error`; the orchestrator does not retry it with backoff, it logs the failure and waits for the next poll interval. Poll cadence is the control: raise `polling.interval_ms` or narrow `query_filter`.

## Error model

A Linear response is an error when its body carries a non-empty top-level `errors` array, even on HTTP 200, or when the HTTP layer itself fails. The adapter parses the body `errors` array first and falls back to the HTTP status only when no `errors` array is present. Classification keys on `extensions.type`; `extensions.code` is diagnostic only, with one exception for the rate-limit signal.

There is no dedicated not-found type or code. An error whose `message` begins with `entity not found` (case-insensitive) maps to `tracker_not_found`. This check runs first, before any type-based rule, because a missing entity arrives under the generic `invalid input` type.

### Body-level classification

| Signal | Error kind | Retryable |
|---|---|---|
| `message` begins with `entity not found` | `tracker_not_found` | No |
| `extensions.code == "RATELIMITED"` or `extensions.type == "ratelimited"` | `tracker_api_error` | Yes |
| `extensions.type == "authentication error"` | `tracker_auth_error` | No |
| `extensions.type == "forbidden"` or `"feature not accessible"` | `tracker_auth_error` | No |
| `extensions.type` in `"invalid input"`, `"user error"`, `"graphql error"`, or `userError: true` | `tracker_payload_error` | No |
| `extensions.type` in `"internal error"`, `"network error"`, `"lock timeout"`, `"bootstrap error"` | `tracker_transport_error` | Yes |
| Any other `errors` entry | `tracker_api_error` | Depends |

### HTTP-status fallback

Applied when a non-2xx response carries no `errors` array.

| HTTP status | Error kind | Retryable |
|---|---|---|
| 400 | `tracker_payload_error` | No |
| 401, 403 | `tracker_auth_error` | No |
| 429 | `tracker_api_error` | Yes |
| 5xx | `tracker_transport_error` | Yes |
| Other | `tracker_api_error` | Depends |

A transport failure (DNS, TCP, TLS, timeout, or body-read failure) maps to `tracker_transport_error`. The error message carries the first error's `userPresentableMessage`, falling back to its `message`, so operators see Linear's own wording.

For the full error taxonomy and operator guidance, see the [error reference](/reference/errors/#tracker-errors).

---

## Key differences from the Jira and GitHub adapters

| Aspect | Jira | GitHub | Linear |
|---|---|---|---|
| Protocol | REST, multiple endpoints | REST, multiple endpoints | GraphQL, single POST endpoint |
| Auth header | `Basic base64(email:token)` | `Bearer <token>` | `<api_key>` verbatim, no scheme prefix |
| Error transport | HTTP status codes | HTTP status codes | `errors[]` inside HTTP 200 bodies |
| State model | Workflow states + transition graph | open/closed + labels-as-states | Team-scoped named states + a `type` category |
| Identifier | `PROJ-123` (project key) | `299` (repo-scoped number) | `ENG-123` (team key + number), plus UUID |
| Pagination | `nextPageToken` / offset | `Link` header | Relay cursors (`pageInfo`, `endCursor`) |
| Rate-limit model | Per-tenant points quota | Separate REST and search budgets | Per-workspace request budget plus a query-complexity budget |

See the [Jira adapter reference](/reference/adapter-jira/) and the [GitHub adapter reference](/reference/adapter-github/).

---

## External references

- [Linear GraphQL API](https://linear.app/developers/graphql): schema, authentication, and the personal API key this adapter uses
- [Pagination](https://linear.app/developers/pagination): cursor conventions behind the adapter's page walking
- [Filtering](https://linear.app/developers/filtering): filter syntax valid in `tracker.query_filter`
- [Rate limiting](https://linear.app/developers/rate-limiting): current request and complexity budgets

---

## Related pages

- [How to connect Sortie to Linear](/guides/connect-to-linear/): setup instructions with authentication, state mapping, and verification
- [WORKFLOW.md configuration reference](/reference/workflow-config/): full schema for the `tracker` section and all other configuration
- [Error reference](/reference/errors/#tracker-errors): all tracker error kinds with retry behavior and operator actions
- [Environment variables reference](/reference/environment/): `$VAR` expansion modes and agent passthrough variables
- [Prometheus metrics reference](/reference/prometheus-metrics/): `sortie_tracker_requests_total` and related counters
- [How to write a prompt template](/guides/write-prompt-template/): using `.issue` fields (populated by this adapter) in templates
- [State machine reference](/reference/state-machine/): orchestration states, candidate eligibility, and how tracker state drives dispatch
- [How to use the file adapter for local testing](/guides/use-file-adapter-for-testing/): test prompts and hooks without Linear API credentials
- [Dashboard reference](/reference/dashboard/): live monitoring of issues fetched by this adapter
