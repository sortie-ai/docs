---
title: "Jira Adapter"
description: "Jira tracker adapter reference: configuration, authentication, API operations, field mapping, ADF flattening, pagination, rate limits, and error mapping. Covers both Jira Cloud (REST API v3) and Jira Server / Data Center (REST API v2)."
author: Sortie AI
date: 2026-03-28
weight: 120
url: /reference/adapter-jira/
---
The Jira adapter connects Sortie to Jira via the REST API. It supports two deployment modes, selected by the optional `tracker.api_version` field:

- **Cloud (default):** REST API v3, cursor-based search pagination, ADF body flattening, Basic auth with `email:token`.
- **Server / Data Center:** REST API v2, offset-based search pagination, raw wiki-markup bodies, Basic auth (`user:password`) or Bearer auth (Personal Access Token).

The adapter is registered under kind `"jira"`. Both modes implement the same tracker contract and normalize responses to the same [issue object](/reference/workflow-config/#issue) fields.

See also: [WORKFLOW.md configuration](/reference/workflow-config/) for the full tracker schema, [how to connect Sortie to Jira Cloud](/guides/connect-to-jira/) for setup instructions, [error reference](/reference/errors/) for all tracker error kinds, [environment variables](/reference/environment/) for `$VAR` expansion behavior.

---

## Configuration

The adapter reads its configuration from the `tracker` section of the [WORKFLOW.md front matter](/reference/workflow-config/). Four fields are required; the rest have defaults.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `kind` | string | Yes | - | Must be `"jira"`. |
| `endpoint` | string | Yes | - | Jira base URL (e.g., `https://yourcompany.atlassian.net` or `https://jira.internal.example.com`). |
| `api_key` | string | Yes | - | Authentication credential. See [authentication](#authentication) for format by mode. |
| `project` | string | Yes | - | Jira project key (e.g., `PLATFORM`). |
| `api_version` | string | No | `"3"` | REST API version. `"3"` for Jira Cloud; `"2"` for Jira Server / Data Center. Quote the value: `api_version: "2"`. |
| `active_states` | list of strings | Yes | - | Issue states eligible for dispatch. An empty list dispatches nothing. |
| `terminal_states` | list of strings | No | - | Issue states that trigger workspace cleanup. |
| `query_filter` | string | No | `""` | Raw JQL fragment appended to candidate and state-fetch queries. |
| `handoff_state` | string | No | _(absent)_ | Target state for orchestrator-initiated transitions after a successful run. Must appear in neither `active_states` nor `terminal_states`. |
| `in_progress_state` | string | No | _(absent)_ | Target state for dispatch-time transitions at the start of each worker attempt. |

### `endpoint`

The base URL of the Jira instance, without a trailing slash and without any `/rest/api/...` path. The adapter appends API paths internally.

Accepts [`$VAR` indirection](/reference/environment/#var-indirection-in-workflowmd) in its targeted form: the entire value must be a variable reference for expansion to apply.

```yaml
# Jira Cloud
endpoint: https://yourcompany.atlassian.net

# Jira Server or Data Center
endpoint: https://jira.internal.example.com

# Via environment variable
endpoint: $SORTIE_JIRA_ENDPOINT
```

The adapter rejects values that contain `/rest/api/` with a `tracker_payload_error`.

**Startup host/version guard:** A `.atlassian.net` endpoint combined with `api_version: "2"` is rejected at startup (`tracker_payload_error`), and [`sortie validate`](#offline-validation) reports the same rejection offline. A non-`.atlassian.net` endpoint combined with `api_version: "3"` emits a warning and proceeds (the combination will produce 404s on a real Server or Data Center instance because v3 does not exist there).

### `api_version`

Selects the Jira REST API version and, by extension, the deployment target:

| Value | Deployment | Base path | Search pagination | Body format | Auth |
|---|---|---|---|---|---|
| `"3"` (default) | Jira Cloud | `/rest/api/3` | Cursor (`nextPageToken`) | ADF flattened to text | Basic `email:token` |
| `"2"` | Jira Server / Data Center | `/rest/api/2` | Offset (`startAt`/`total`) | Raw string (wiki markup) | Basic `user:password` or Bearer PAT |

The value MUST be quoted in YAML to avoid a non-fatal validation advisory:

```yaml
tracker:
  api_version: "2"   # correct
  # api_version: 2   # draws a type_mismatch advisory from sortie validate
```

When absent or empty, the adapter defaults to `"3"`. Surrounding whitespace is trimmed before the value is read. A value other than `"2"` or `"3"` is rejected at startup, and [`sortie validate`](#offline-validation) reports the same rejection offline.

Accepts [`$VAR` indirection](/reference/environment/#var-indirection-in-workflowmd).

### `api_key`

Authentication credential. The format depends on the API version.

**Cloud (v3):** `email:token` format. The adapter splits on the first colon to extract the email and API token, then constructs a Base64-encoded Basic Auth header. Both sides of the colon must be non-empty; a missing colon or an empty side produces a `tracker_auth_error` when the adapter is built.

Generate a token at [Atlassian account settings: Security: API tokens](https://id.atlassian.com/manage-profile/security/api-tokens).

```yaml
api_key: you@company.com:your-api-token-here
api_key: $SORTIE_JIRA_API_KEY
```

**Server / Data Center (v2):** Two forms are accepted, selected by the presence of a colon:

- `user:password` (contains a colon): Basic auth. The adapter splits on the first colon. Both sides must be non-empty.
- A colon-free token string: Bearer auth (Personal Access Token). The adapter sends `Authorization: Bearer <token>`.

```yaml
# Basic auth (user:password)
api_key: jira-service-user:s3cr3t

# Bearer auth (PAT - no colon in the token)
api_key: $SORTIE_JIRA_PAT
```

Generate a PAT in your Jira instance under your user profile: Profile menu > Personal Access Tokens.

Accepts [`$VAR` indirection](/reference/environment/#var-indirection-in-workflowmd) in its full form: variable references are expanded anywhere in the string.

### `project`

The Jira project key, the prefix on issue identifiers (e.g., `PROJ` in `PROJ-42`). Used in all JQL queries to scope results to a single project.

Must be non-empty. A missing or empty value produces a `missing_tracker_project` error.

### `active_states`

List of Jira workflow status names that make issues eligible for dispatch. State names are compared case-insensitively against the Jira status. There is no default list: an empty `active_states` dispatches nothing, and an entry cannot be blank. Use the status names of the project's workflow scheme, for example:

```yaml
active_states:
  - Backlog
  - Selected for Development
  - In Progress
```

### `query_filter`

A raw JQL expression appended to the base candidate query inside `AND (...)`. The adapter does not validate or parse the fragment. It passes through to Jira unchanged.

```yaml
query_filter: "labels = 'agent-ready' AND component = 'Backend'"
```

Applies to the [candidate query](#candidate-query) and the [state fetch query](#state-fetch-query). Does **not** apply to the [key-based](#key-based-query) or [ID-based](#id-based-query) query, because those issues already passed filtering at dispatch time.

### `handoff_state`

Target Jira status for orchestrator-initiated transitions after a successful worker run. The adapter fetches available transitions for the issue and matches by target status name (case-insensitive). If no matching transition exists from the issue's current status, the adapter returns a `tracker_payload_error`.

Constraints enforced at startup:

- Must not appear in `active_states` (causes immediate re-dispatch loop).
- Must not appear in `terminal_states` (handoff is not a terminal outcome).

Handoff transitions require write permissions on the credential.

### `in_progress_state`

Target Jira status for dispatch-time transitions. When configured, the transition to this status runs as the first step before workspace preparation. The adapter uses the same transition mechanism as `handoff_state`: it fetches available transitions and matches by target status name (case-insensitive).

Transition failure is non-fatal: the worker logs a warning and continues to workspace preparation.

Constraints enforced at startup:

- Must appear in `active_states` (otherwise reconciliation would cancel the worker after the state change).
- Must not appear in `terminal_states`.
- Must not collide with `handoff_state`.

Requires the same write permissions as `handoff_state`.

---

## Offline validation

`sortie validate` runs the Jira-specific checks below without making network calls. Each reuses the rule enforced when the adapter is built, so the offline verdict does not drift from the startup verdict.

### Errors

| Check | Condition |
|---|---|
| `tracker.endpoint.missing` | `endpoint` is empty. |
| `tracker.endpoint.api_suffix` | `endpoint` carries a `/rest/api/` path. |
| `tracker.endpoint.invalid` | `endpoint` does not parse as a URL with a scheme and a host. |
| `tracker.api_version.invalid` | `api_version`, after trimming, is neither `"2"` nor `"3"`. |
| `tracker.api_version.cloud_conflict` | `api_version` is `"2"` and `endpoint` is an `.atlassian.net` host, which serves v3 only. |
| `tracker.api_key.jira_format` | `api_key` carries a colon at its first or last character, which can never form a `user:secret` pair. |
| `tracker.api_key.jira_cloud_format` | `api_key` has no colon and `endpoint` is an `.atlassian.net` host, which requires an `email:token` key. |
| `tracker.api_key.jira_v3_format` | `api_key` has no colon, `endpoint` is a classifiable non-Cloud host, and `api_version` resolves to `"3"`, the default when the field is unset. A Server or Data Center personal access token needs either an `email:token` key or `api_version: "2"`. |

The three endpoint checks are evaluated in that order and report the first fault that applies. An invalid `api_version` suppresses the Cloud-conflict check, because an already-rejected version never reaches the host/version guard. On a Cloud host, `tracker.api_key.jira_cloud_format` reports instead of `tracker.api_key.jira_v3_format`.

An empty `api_key` draws no adapter diagnostic: the generic preflight already reports it as a missing required field.

### Warnings

| Check | Condition |
|---|---|
| `tracker.active_states.untrimmed_element`, `tracker.terminal_states.untrimmed_element` | A state list element has leading or trailing whitespace. |
| `tracker.states.overlap` | A name appears in both `active_states` and `terminal_states`, compared case-insensitively. |

State collisions involving `handoff_state` or `in_progress_state` are not adapter diagnostics. The generic configuration layer rejects them before adapter validation runs, for every `tracker.kind`. See [startup and configuration errors](/reference/errors/#startup-and-configuration-errors).

---

## Authentication

The adapter selects an authentication mode from the `(api_version, api_key)` combination when it is built.

### Cloud (v3): Basic auth

Every request includes an `Authorization` header:

```
Authorization: Basic <base64(email:token)>
```

A value without a colon, or with an empty side, is rejected when the adapter is built, with `tracker_auth_error`.

### Server / Data Center (v2): Basic or Bearer

The adapter inspects the `api_key` value:

| `api_key` form | Auth header produced |
|---|---|
| Contains a colon (`user:password`) | `Authorization: Basic <base64(user:password)>` |
| No colon (colon-free PAT string) | `Authorization: Bearer <token>` |

A colon with an empty user (`":password"`) or empty secret (`"user:"`) is rejected when the adapter is built, with `tracker_auth_error`.

### Common headers

All requests set:

```
User-Agent: sortie/<version>
Accept: application/json
Content-Type: application/json
```

`user_agent` is not a Jira adapter config key an operator can set. Sortie sets the tracker role's value to its own version string (`sortie/<version>`), and `jira` fills no SCM or CI role, so a value supplied in a top-level `jira:` block is ignored.

### CAPTCHA lockout

After repeated failed authentication attempts, Jira triggers a CAPTCHA challenge and returns HTTP 401 with the header `X-Seraph-LoginReason: AUTHENTICATION_DENIED`. The adapter detects this header and produces a `tracker_auth_error` with a diagnostic message indicating the CAPTCHA must be resolved via browser login.

---

## API operations

The adapter implements every method of the tracker contract against Jira's search, issue, transition, and comment surfaces, composing JQL for the queries it runs. Which route serves which call, and what JQL each deployment accepts, is Atlassian's to document; see [external references](#external-references). Cloud and Data Center expose that surface differently, and `api_version` selects which of the two the adapter targets. What follows is the behaviour those calls produce.

### Candidate polling

The adapter composes a JQL query from the configured project, the active states, and `query_filter` when set, and asks for the fields it needs rather than the whole issue. Ordering is server-side, so the orchestrator receives candidates in a stable order and does no client-side re-sort.

### Batched state reads

Reconciling many issues at once is batched rather than sequential: IDs are grouped into batches of 40 to keep the request URI inside a safe length, and one query serves each batch.

Two consequences are worth knowing. `query_filter` is deliberately not applied to these reads, because reconciliation asks what became of an issue Sortie already claimed, not whether it still matches the filter. And an ID that is not a Jira numeric ID is skipped without an error, so a malformed ID disappears from the result rather than failing the batch.

An issue that has been deleted or moved out of the project is omitted from the result map rather than reported as an error.

### Writes

A transition resolves the available transitions for the issue and then applies the matching one, so a target state the workflow does not offer from the issue's current state fails as a payload error rather than silently doing nothing.

Comment bodies differ by API version: the newer surface takes a structured document, which the adapter builds around the orchestrator's text, while the older one takes the text verbatim. Reading works in the other direction, flattening a structured body back to plain text so a prompt template sees the same shape whichever deployment is behind it.

A comment that carries the agent's [stop statement](/reference/agent-extensions/#stop-statement) is written like any other comment: on version `"3"` each line of the text becomes an ADF paragraph, and on version `"2"` the text is sent as the wiki-markup body.

A comment failure is not fatal to the run. The orchestrator logs a warning and continues, so a token that can read but not comment degrades the run rather than ending it.

Adding a label sends a single `PUT` to the issue resource with an `update.labels` add operation naming the label as written; the adapter does not look the label up or create it first.

Removing a label reads the issue's `labels` field, collects every label that equals the name ignoring letter case, and removes them all in one `PUT` with an `update.labels` remove operation for each. An issue that carries no such label gets no write, so removing an absent label succeeds and changes nothing. Neither write replaces the label list, so a label someone adds between the read and the write stays on the issue.

Jira answers a label edit with an empty body, so the adapter reads the issue's labels after every add and every removal. An add that leaves the label missing, or a removal that leaves it in place, fails with `tracker_payload_error`. A label failure is not fatal to the run, the same as a comment failure. These two writes are also how a [stage label](/reference/workflow-config/#dispatch) moves on a Jira issue, so stage chains work on Jira.

Writes need a token that can update issues, add comments, and label issues; see [authentication](#authentication).

---

## Field mapping

The adapter normalizes Jira API responses to the [issue object](/reference/workflow-config/#issue) fields. This table shows the exact mapping.

| Template field | Jira source | Normalization |
|---|---|---|
| `.issue.id` | `id` | String, as-is. Jira's internal numeric ID. |
| `.issue.identifier` | `key` | String, as-is (e.g., `PROJ-123`). |
| `.issue.title` | `fields.summary` | String, as-is. |
| `.issue.description` | `fields.description` | v3: ADF JSON flattened to text. v2: raw string in wiki markup, preserved verbatim. |
| `.issue.priority` | `fields.priority.id` | Parsed as integer. `nil` when absent, empty, or non-numeric. |
| `.issue.priority_name` | `fields.priority.name` | String, as-is (for example `High`). Empty string when the issue has no priority. |
| `.issue.state` | `fields.status.name` | String with original casing preserved. |
| `.issue.branch_name` | _(not available)_ | Empty string. Not exposed via the REST API. |
| `.issue.url` | _(constructed)_ | `{endpoint}/browse/{key}`. A user name and password written into `endpoint` are left out of the link. |
| `.issue.labels` | `fields.labels` | Each label lowercased. Empty non-nil list when no labels exist. |
| `.issue.assignee` | `fields.assignee.displayName` | Empty string when assignee is absent. |
| `.issue.issue_type` | `fields.issuetype.name` | String, as-is (e.g., `Bug`, `Story`, `Task`). |
| `.issue.parent` | `fields.parent` | `{id, key}` -> `{.id, .identifier}`. `nil` when absent. |
| `.issue.comments` | Separate comment endpoint | v3: ADF bodies flattened to text. v2: raw wiki-markup bodies preserved verbatim. `nil` on search results; populated when the issue is read individually. |
| `.issue.blocked_by` | `fields.issuelinks[]` | Filtered for `type.name == "Blocks"` with non-nil `inwardIssue`. See [blocker extraction](#blocker-extraction). |
| `.issue.created_at` | `fields.created` | ISO-8601 timestamp string, as-is. |
| `.issue.updated_at` | `fields.updated` | ISO-8601 timestamp string, as-is. |

### Comment normalization

Each comment maps to the object fields documented under [`.issue.comments`](/reference/workflow-config/#issue):

| Template field | Jira source | Normalization |
|---|---|---|
| `.id` | `id` | String, as-is. |
| `.author` | `author.displayName` | Empty string when author is absent. |
| `.body` | `body` | v3: ADF JSON flattened to text. v2: raw string in wiki markup, preserved verbatim. |
| `.created_at` | `created` | ISO-8601 timestamp string, as-is. |

`.author` is always the display name. The [comment feed](/reference/workflow-config/#comment_feed) does not match on it.

#### Author identity for the comment feed

The feed matches `include_authors` and `exclude_authors` against a separate identity, and uses the author's kind to decide who counts as a member. Both come from the comment's author object:

| Deployment | Identity to list | Kind |
|---|---|---|
| Jira Cloud (v3) | The account ID, such as `5b10ac8d82e05b22cc7d4ef5` | From the account type: `atlassian` is a person, `app` is a bot, `customer` is an external account. |
| Jira Server / Data Center (v2) | The user name | Always a person, because Data Center sends no account type. Service-desk customers and automation users read as people too. |

A comment whose author object is missing has no identity. `members` never delivers it; `authors: all` does.

With `authors: members` (the default), the feed delivers the comments of every author the adapter reads as a person. Jira checks no further access, because commenting already requires access to the project; a project that lets many users comment widens `members` to match. Comments from Cloud apps and service-desk customers are delivered only when their account ID is listed in `include_authors`. On Data Center, list the user name of an automation or customer account in `exclude_authors` to keep its comments out. The rules for the keys are in the [`comment_feed` reference](/reference/workflow-config/#comment_feed).

### v2 wiki-markup bodies

When `api_version: "2"`, `.issue.description` and comment `.body` carry Jira wiki markup exactly as Jira returns it. The adapter reads these as raw JSON strings; it does not strip, translate, or flatten markup tokens. As a result, prompt templates and dispatched agents receive wiki markup (for example `h2. Heading`, `*bold text*`, `{code:java}...{code}`) rather than clean prose. This is expected behavior for v2 deployments. The adapter does not request `expand=renderedBody` and does not parse rendered HTML.

---

## ADF flattening

Applies to v3 only. Jira REST API v3 returns `description` and comment `body` fields in Atlassian Document Format (ADF), a JSON document tree. The adapter recursively walks the tree and extracts all `text` node values. Block-level nodes (`paragraph`, `heading`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `codeBlock`, `rule`, `table`, `tableRow`, `tableCell`, `tableHeader`, `panel`, `decisionList`, `decisionItem`, `taskList`, `taskItem`, `mediaSingle`, `mediaGroup`) receive a trailing newline. Trailing whitespace is trimmed from the final output.

**Input (ADF, v3):**

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [{"type": "text", "text": "Hello world"}]
    },
    {
      "type": "paragraph",
      "content": [{"type": "text", "text": "Second paragraph"}]
    }
  ]
}
```

**Output (text):**

```
Hello world
Second paragraph
```

`nil` or non-object input returns an empty string. Malformed JSON returns an empty string.

When `api_version: "2"`, ADF flattening does not run. The raw string body is decoded directly from the JSON string field and used as-is.

---

## Blocker extraction

Blocker relationships are derived from Jira issue links with `type.name == "Blocks"`. The adapter inspects the `inwardIssue` side of each link, the issue that blocks the current one. This data arrives on the same response as a candidate fetch, so resolving blockers costs no separate request, unlike the GitHub and Gitea adapters.

For each qualifying link, a [blocker entry](/reference/workflow-config/#issue) is produced:

| Field | Source |
|---|---|
| `.id` | `inwardIssue.id` |
| `.identifier` | `inwardIssue.key` |
| `.state` | `inwardIssue.fields.status.name` (empty when the linked issue's status is not included) |

When the blocker's state is empty, the orchestrator treats it as non-terminal (conservative assumption: the blocker may still be active).

The link type name `"Blocks"` is fixed by the adapter. Jira administrators can rename link types; if your instance uses a different name, the adapter does not detect blockers.

---

## JQL generation

The adapter constructs JQL queries for each operation. String values are sanitized by removing double-quote characters (JQL does not support backslash-escaping inside string literals).

### Candidate query

```
project = "<project>" AND status IN ("<state1>", "<state2>") AND (<query_filter>) ORDER BY priority DESC, created ASC
```

The `AND (<query_filter>)` clause is omitted when `query_filter` is empty.

Sortie takes the [priority order](/reference/workflow-config/#priority-conditions) from this listing, most urgent first, across all its pages. An ID says nothing about a priority's place once a site adds or reorders priorities, so Sortie doesn't compare IDs to order issues. Issues without a priority start last. The adapter reads no list of the site's priority names, so a priority name that Jira doesn't have matches nothing and draws no warning.

### State fetch query

```
project = "<project>" AND status IN ("<state1>", ...) AND (<query_filter>) ORDER BY created ASC
```

Used for startup terminal cleanup.

### Key-based query

```
key IN ("<key1>", "<key2>", ...) ORDER BY key ASC
```

Used to look up issue states by key. The `query_filter` is not applied.

### ID-based query

```
id IN (<id1>, <id2>, ...) ORDER BY key ASC
```

Used to look up issue states by ID. Non-numeric IDs are excluded. If no valid IDs remain, no request is sent. The `query_filter` is not applied.

---

## Pagination

Two pagination strategies are used, depending on the API version and endpoint.

### v3 search: cursor-based

The `GET /rest/api/3/search/jql` endpoint uses cursor-based pagination.

| Parameter | Value |
|---|---|
| `maxResults` | `50` (fixed page size) |
| `nextPageToken` | Omitted on first request; set to the value from the previous response on subsequent requests. |

Pagination stops when the response contains no `nextPageToken`. All pages are accumulated into a single result list.

### v2 search: offset-based

The `GET /rest/api/2/search` endpoint uses offset-based pagination.

| Parameter | Value |
|---|---|
| `maxResults` | `50` (fixed page size) |
| `startAt` | `0` on first request; incremented by the number of issues received per page. |

Pagination stops when `startAt + len(issues) >= total` or the response returns zero issues.

### Comments: offset-based (both versions)

The comment endpoint uses offset-based pagination for both v3 and v2.

| Parameter | Value |
|---|---|
| `maxResults` | `50` (fixed page size) |
| `startAt` | `0` on first request; incremented by the number of comments received. |
| `orderBy` | `created` |

Pagination stops when `startAt + len(comments) >= total` or the response returns zero comments.

#### Reads for the comment feed

With the [comment feed](/reference/workflow-config/#comment_feed) on, a turn reads the issue's comments through the same endpoint. The first read of an issue is the full read above. Later reads change two things:

- They order the pages newest first (`orderBy=-created`) and stop after the first page that holds a comment the previous read returned. When nothing is new, that is the first page, one request.
- They compare comments by content, because Jira has no filter by update time. A new comment, or an edit to a comment on the pages the read reaches, is seen. An edit to a comment older than every comment the read reaches is not seen.

The read does not use the issue's `updated` field to decide whether to read, because Sortie's own writes move it.

---

## Error mapping

The adapter maps Jira HTTP responses and network conditions to normalized error categories. The orchestrator uses these categories to decide retry, skip, or fail behavior. The mapping applies to both v3 and v2.

| HTTP status | Condition | Error kind | Retryable |
|---|---|---|---|
| 200-299 | Success | _(none)_ | - |
| 400 | Bad request (invalid JQL, malformed parameters) | `tracker_payload_error` | No |
| 401 | Invalid or expired credential | `tracker_auth_error` | No |
| 401 | CAPTCHA challenge (`X-Seraph-LoginReason: AUTHENTICATION_DENIED` header present) | `tracker_auth_error` | No |
| 403 | Insufficient permissions | `tracker_auth_error` | No |
| 404 | Issue or resource not found | `tracker_not_found` | No |
| 429 | Rate limited | `tracker_api_error` | Yes |
| 5xx | Jira server error | `tracker_transport_error` | Yes |
| - | Network unreachable or TCP/DNS timeout | `tracker_transport_error` | Yes |
| - | TLS handshake failure (e.g., untrusted certificate) | `tracker_transport_error` | Yes |
| 200 | JSON decode failure on success response | `tracker_payload_error` | No |
| Other | Unexpected status code | `tracker_api_error` | Depends |

The `Retry-After` header value from 429 responses is included in the error message for diagnostics. Sortie does not implement client-side rate limiting. It logs the error and waits for the next poll interval.

For the full error taxonomy and operator guidance, see the [error reference](/reference/errors/#tracker-errors).

### Error message format

Every tracker error message follows this format:

```
tracker: <kind>: <method> <path>: <detail>
```

Example:

```
tracker: tracker_auth_error: GET /rest/api/2/search: 401
```

Non-200 response bodies are read up to 512 bytes for diagnostic detail.

### TLS trust for Server / Data Center

Self-hosted Jira instances frequently use an internal CA or a self-signed certificate. A TLS handshake failure surfaces as `tracker_transport_error`. The adapter uses the system trust store; install your internal CA certificate at the OS level to resolve this. Sortie does not provide a TLS-skip option.

---

## Rate limits

Atlassian meters the API per tenant, and the current quotas are Atlassian's to publish; see [external references](#external-references).

What decides how much Sortie spends is the poll interval and the page size: each poll reads one page of candidates, and each candidate that reaches dispatch costs a further read. With the default poll interval and page size, a project with a few hundred open issues stays well inside a normal tenant's budget; a short interval across many projects does not.

With the [comment feed](/reference/workflow-config/#comment_feed) on, each turn adds one comment read: one request per page of 50 comments, so one request in the common case where nothing or little is new, and a request per 50 comments on the first read of a long issue. A first turn whose dispatch already read the comments reuses that read and makes none. Jira needs no access lookup for `members`, so the comment reads are the whole cost. They count under `fetch_comments` in the [metrics](#metrics). Set `comment_feed.enabled: false` to remove them.

Sortie does not throttle client-side. A throttled request fails as `tracker_api_error` and Sortie waits for the next poll. Raise `polling.interval_ms` or narrow `query_filter`.

## Network configuration

| Setting | Value |
|---|---|
| HTTP client timeout | 30 seconds |
| Error body read limit | 512 bytes |
| Transport | Default HTTP transport, with connection pooling |

Stopping a poll cycle or worker aborts any in-flight Jira request immediately.

---

## Metrics

When the HTTP server is [enabled](/reference/workflow-config/), the adapter increments the `sortie_tracker_requests_total` Prometheus counter for each API call.

| Label | Values |
|---|---|
| `operation` | `fetch_candidates`, `fetch_issue`, `fetch_by_states`, `fetch_states_by_ids`, `fetch_states_by_identifiers`, `fetch_comments`, `transition`, `comment`, `add_label`, `remove_label` |
| `result` | `success`, `error` |

When the HTTP server is disabled, metrics calls are no-ops. See [Prometheus metrics reference](/reference/prometheus-metrics/) for query examples.

---

## Jira permissions

The credential needs read access to the configured project for polling, and write access on top of that if the workflow transitions issues, posts comments, or adds and removes labels. Removing a label is the same issue edit as adding one and needs no further permission. Which scope or permission grants each of those differs between Cloud and Data Center, and both are Atlassian's to document; see [external references](#external-references).

The comment feed adds no permission. It reads comments with the same read access to the project that polling needs, and it makes no access lookup for the authors it delivers.

A credential that can read but not write does not fail at startup. It fails at the moment of the write: a transition returns `tracker_auth_error`, and so does a comment or a label. A failed comment or label is not fatal to the run, so a read-only credential produces a run that works and stays silent on the issue, which is the shape this misconfiguration usually takes.

---

## Example configuration

### Jira Cloud (v3, default)

```yaml
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PLATFORM
  active_states:
    - To Do
    - In Progress
  terminal_states:
    - Done
```

`endpoint` points to `https://yourcompany.atlassian.net`; `api_key` is `you@company.com:your-api-token`.

### Jira Server or Data Center (v2, Bearer/PAT)

```yaml
tracker:
  kind: jira
  endpoint: https://jira.internal.example.com
  api_key: $SORTIE_JIRA_PAT
  api_version: "2"
  project: PLATFORM
  active_states:
    - To Do
    - In Progress
  terminal_states:
    - Done
```

`api_key` is a colon-free Personal Access Token; the adapter sends `Authorization: Bearer <token>`.

### Jira Server or Data Center (v2, Basic auth)

```yaml
tracker:
  kind: jira
  endpoint: https://jira.internal.example.com
  api_key: $SORTIE_JIRA_CREDENTIALS
  api_version: "2"
  project: PLATFORM
```

`api_key` is `username:password`; the adapter sends `Authorization: Basic <base64(username:password)>`.

---

## External references

- [Jira Cloud REST API v3 introduction](https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/): base URL, authentication, and global request conventions
- [Jira Server REST API v2 reference](https://developer.atlassian.com/server/jira/platform/rest/v10000/): Server / Data Center API surface
- [Issue search and JQL endpoint (v3)](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/): the search API used for Cloud deployments
- [Jira personal access tokens (Server / DC)](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html): generate and manage PATs
- [Atlassian API tokens (Cloud)](https://id.atlassian.com/manage-profile/security/api-tokens): generate the token used in `email:token` format
- [JQL field reference](https://support.atlassian.com/jira-software-cloud/docs/jql-fields/): fields and operators valid in `tracker.query_filter`

---

## Related pages

- [How to connect Sortie to Jira](/guides/connect-to-jira/): setup instructions with authentication, state mapping, and troubleshooting
- [WORKFLOW.md configuration reference](/reference/workflow-config/): full schema for the `tracker` section and all other configuration
- [Error reference](/reference/errors/#tracker-errors): all tracker error kinds with retry behavior and operator actions
- [Environment variables reference](/reference/environment/): `$VAR` expansion modes and agent passthrough variables
- [Prometheus metrics reference](/reference/prometheus-metrics/): `sortie_tracker_requests_total` and related counters
- [How to steer agents with issue comments](/guides/steer-agents-with-issue-comments/): commenting on a Jira issue while the agent works, and choosing whose comments reach it
- [How to write a prompt template](/guides/write-prompt-template/): using `.issue` fields (populated by this adapter) in templates
- [Agent extensions reference](/reference/agent-extensions/): `tracker_api` tool that agents use to call back into the tracker
- [How to use the file adapter for local testing](/guides/use-file-adapter-for-testing/): test prompts and hooks without Jira API credentials
- [State machine reference](/reference/state-machine/): orchestration states, candidate eligibility, and how tracker state drives dispatch
- [Dashboard reference](/reference/dashboard/): live monitoring of issues fetched by this adapter
