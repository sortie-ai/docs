---
title: "HTTP API"
description: "Complete reference for Sortie's embedded HTTP server: JSON API endpoints, required roles, API token and session authentication, request/response shapes, error codes, and curl examples."
author: Sortie AI
date: 2026-04-13
weight: 40
url: /reference/http-api/
---
Sortie embeds an HTTP server that exposes a JSON API, a stream of change signals and agent events, a [browser dashboard](/reference/dashboard/), health probes, and Prometheus metrics, all on a single port.

Each release publishes an [OpenAPI description of the JSON API](https://github.com/sortie-ai/sortie/releases/latest/download/openapi.json) for client generators and other tools.

## Server configuration

The HTTP server starts by default on `127.0.0.1:7678` with no flags required.

**Override the port**: pass `--port <N>` when launching Sortie:

```sh
sortie --port 9090 WORKFLOW.md
```

**Override the bind address**: pass `--host <ADDR>` for container deployments:

```sh
sortie --host 0.0.0.0 WORKFLOW.md
```

**Workflow config**: set `server.port` and `server.host` in the WORKFLOW.md front matter extensions:

```yaml
---
server:
  port: 9090
  host: "0.0.0.0"
  public_url: https://sortie.example.com
  trusted_proxies: ["10.42.0.0/16"]
# ... rest of config
---
```

In this example, a proxy in the `10.42.0.0/16` network serves HTTPS at `https://sortie.example.com`. A bind address beyond loopback opens the port to other machines, but Sortie [refuses a password or token](/reference/authentication/#credentials-and-https) that reaches it over plain HTTP from them. [How to open Sortie to other machines](/guides/open-sortie-to-other-machines/) compares the ways to serve HTTPS. With `server.tls`, the port speaks HTTPS alone, and a plain HTTP request gets `400` with a plain-text body.

CLI flags take precedence over extension keys. Port `0` disables the server entirely (no TCP listener, no Prometheus metrics). `--host` must be a parseable IP address; DNS hostnames are not accepted.

When the default port (7678) is already occupied and no port was explicitly requested, Sortie logs a warning and starts without the HTTP server. When an explicit port is in use, Sortie exits with code `1`.

The HTTP server is not started in [`--dry-run`](/reference/cli/#--dry-run) mode. Changing the port or host requires a restart: there is no hot-rebind.

For the full `server` extension schema, see [WORKFLOW.md configuration reference](/reference/workflow-config/#server). For Prometheus metric definitions, see [Prometheus metrics reference](/reference/prometheus-metrics/).

---

## Authentication

A request identifies its caller with one of these credentials:

| Credential | How the request carries it | Used by |
|---|---|---|
| [API token](/reference/authentication/#api-tokens), of a service account or a user | The header `Authorization: Bearer <token>` | Scripts, CI jobs, and other programs |
| [Session](/reference/authentication/#sessions) | The cookie that [sign-in](#post-apiv1authsign-in-sign-in) and the [link exchange](#post-apiv1authexchange-set-a-password-with-a-link) set. Its name is `sortie_session_<port>`, or `__Host-sortie_session_<port>` over HTTPS, where `<port>` is the port of the address the client opens. | The dashboard |

Sortie reads no credential from the query string. A bearer value that does not start with `sortie_sa_` or `sortie_pat_` is not a Sortie token, and Sortie ignores it. When a request carries a Sortie token and a session cookie, the token decides and the cookie is not read.

Each route on this page states the role it requires. [Roles](/reference/authentication/#roles) lists what each role may do, and [Callers without a credential](/reference/authentication/#callers-without-a-credential) says when Sortie serves a request that carries none.

The examples read an API token from the file `sortie-token` and pass the header to `curl` on standard input, so the token is not in the arguments of `curl`, which other accounts on the machine can see:

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/state
```

[Service account tokens](/guides/create-api-tokens/) and [personal tokens](/guides/create-personal-api-tokens/) each have a guide that shows how to get the file.

### How a request is checked

Sortie runs these checks in order and answers with the first one that fails. The status code tables of the routes leave these answers out, except where a route adds something to them.

| Order | Check | Status | `code` |
|---|---|---|---|
| 1 | The request does not come from a page on another origin. This applies to every path and to every method except `GET`, `HEAD`, and `OPTIONS`. See [cross-origin requests](#cross-origin-requests). | `403` | `cross_origin_request_rejected` |
| 2 | A credential in the request came over a [transport that Sortie accepts](/reference/authentication/#credentials-and-https). A password or link token in the body counts as a credential. Sortie does not check whether the credential is valid. | `403` | `insecure_transport` |
| 3 | A Sortie token in the request is valid, and there is only one. | `401` | `authentication_required` |
| 4 | Without a token, the session of a session cookie is still open, and there is only one such cookie. The refusal also clears the cookie. | `401` | `authentication_required` |
| 5 | A request that a session cookie identifies has a `Sec-Fetch-Site` or an `Origin` header. This applies to every method except `GET`, `HEAD`, and `OPTIONS`. | `403` | `origin_required` |
| 6 | Without a token or a session cookie, Sortie [serves callers without a credential](/reference/authentication/#callers-without-a-credential) on this route. | `401` | `authentication_required` |
| 7 | Such a caller names an [accepted host](/reference/authentication/#host-names) in the `Host` header. | `403` | `host_not_allowed` |
| 8 | The caller holds the role that the route requires. A [personal token route](#get-apiv1authtokens-list-your-api-tokens) requires a session instead, and a request with an API token fails here. | `403` | `insufficient_role`, or `session_required` on a personal token route |
| 9 | The path exists. The answer is plain text. | `404` | none |
| 10 | The route takes the method. See [method enforcement](#method-enforcement). | `405` | `method_not_allowed` |
| 11 | The query parameters or the [request body](#request-bodies) are well formed. | `400`, `413`, `415` | By route |

When Sortie cannot read its database during checks 3 to 6, it answers `503` with `authentication_unavailable`. The credential may be valid, so a client can send the same request again after a wait.

`/`, `/ui/`, `/favicon.ico`, `/livez`, `/readyz`, sign-in, and the link exchange serve every caller and skip checks 3 to 8, so a token or an ended session cookie does not make such a request fail. Of these routes, sign-in and the link exchange go through check 2, because their body carries a credential. With [`server.metrics_anonymous: true`](/reference/workflow-config/#server), a request for `/metrics` under an accepted host skips checks 2 to 8, and its token is not read.

A path that Sortie does not have requires the `viewer` role. So does a method other than `GET` and `HEAD` on `/`, `/ui/`, `/favicon.ico`, `/livez`, `/readyz`, and `/metrics`. A caller without that role gets the answer of an earlier check and not `404` or `405`.

Every `401` carries the header `WWW-Authenticate: Bearer realm="sortie"`. For the meaning and the remedy of each code, see [HTTP API errors](/reference/errors/#http-api-errors).

### Requests that do not extend a session

On a route that requires a role, a request with a session cookie [extends the session](/reference/authentication/#sessions), unless it carries the header `Sortie-Automatic`. The header counts with any value. A client that polls with a session sends it with each request that no person caused, so that an unattended client does not keep the session open. A request to [`GET /api/v1/events`](#get-apiv1events-change-signals-and-agent-events) does not extend the session with or without the header.

The header changes nothing else about the answer, and it has no effect on a request with an API token.

---

## Cross-origin requests

The server refuses a state-changing request that a browser sends from a page on another origin. This keeps a web page you happen to have open from driving Sortie's POST endpoints, even when Sortie listens only on `127.0.0.1`.

A request that is refused gets `403 Forbidden` with the error code `cross_origin_request_rejected` and the usual [error envelope](#error-envelope). Nothing changes. Sortie also logs a `WARN` line, `cross-origin request rejected`, with the attributes `method`, `path`, `origin`, `sec_fetch_site`, and `host`.

This is the first check of a request, and it runs on every path. A refused request therefore gets `403` where a [later check](#how-a-request-is-checked) or the route would have answered `401`, `404`, or `405`.

Sortie decides in this order, using the first rule that applies:

| Order | Condition | Result |
|---|---|---|
| 1 | The method is `GET`, `HEAD`, or `OPTIONS`. | Passed. |
| 2 | `Sec-Fetch-Site` is `same-origin` or `none`. | Passed. |
| 3 | `Sec-Fetch-Site` has any other value. | Refused, whatever `Origin` says. |
| 4 | There is no `Sec-Fetch-Site` header and no `Origin` header. | Passed. |
| 5 | There is no `Sec-Fetch-Site` header, and the host and port of `Origin` equal the `Host` header. | Passed. |
| 6 | There is no `Sec-Fetch-Site` header, and `Origin` differs from `Host`. | Refused. |

Requests from `curl`, scripts, and other tools that send neither `Origin` nor `Sec-Fetch-Site` pass this check. So do Prometheus scrapes and health probes, which use `GET`. A request with a session cookie that sends neither header passes here and is refused later with `origin_required`.

Sortie compares `Origin` with `Host` only for a browser that sends no `Sec-Fetch-Site` header. That comparison ignores the scheme and includes the port, so a reverse proxy in front of Sortie must pass on the `Host` header the browser sent, unchanged, port included. A proxy that rewrites it makes Sortie refuse the dashboard actions of such a browser.

The check separates browser pages from other clients and does not identify the caller. It does not cover DNS rebinding, against which Sortie checks the [host name](/reference/authentication/#host-names) of a request without a credential.

---

## GET /: Dashboard redirect

Requires no credential.

Redirects to the [dashboard](/reference/dashboard/).

```sh
curl -i http://localhost:7678/
```

Returns `302 Found` with `Location: /ui/` and no body. The redirect is temporary, so browsers do not cache it.

## GET /ui/: Dashboard

Requires no credential.

Serves the dashboard, a single-page application compiled into the Sortie binary. The [dashboard reference](/reference/dashboard/) describes what it shows.

```sh
curl -i http://localhost:7678/ui/
```

Every path under `/ui/` that is not a script or stylesheet returns the same HTML document, so a screen address such as `/ui/issues/MT-649` can be opened directly or bookmarked. The application reads its data from the JSON routes on this page and from the [event stream](#get-apiv1events-change-signals-and-agent-events).

| Path | Response |
|---|---|
| `/ui/` and any other path below it | `200 OK`, `text/html; charset=utf-8`, `Cache-Control: no-cache`, with an `ETag`. A request carrying a matching `If-None-Match` gets `304 Not Modified`. |
| `/ui/assets/<name>.js` and `/ui/assets/<name>.css` | `200 OK`, `text/javascript; charset=utf-8` or `text/css; charset=utf-8`, `Cache-Control: public, max-age=31536000, immutable`. File names carry a content hash. |
| `/ui/assets/` with any other extension or an unknown name | `404 Not Found`. |

Every response carries `X-Content-Type-Options: nosniff` and a `Content-Security-Policy` that allows only same-origin scripts, styles, and connections, and forbids framing.

The route accepts `GET` and `HEAD`. The page and its assets hold no data of the deployment. What the application shows and what its actions do depend on the role of the person who uses it, as the routes below check it.

---

## GET /api/v1/state: System state

Requires the [`viewer` role](/reference/authentication/#roles).

Returns a full runtime snapshot: running sessions, retry queue, budget-exhausted and parked issues, pending pull request reactions, held handoffs, issues between stages, the eligible issues the latest dispatch pass held back, one entry per active issue in a stable order, the list of what needs a person, aggregate totals, rate limits, the workflow configuration in effect, which names the tracker kind and project, the health of Sortie's own checks, the Sortie version, and the time the process started.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/state
```

{{% http-api route="GET /api/v1/state" %}}

### Field notes

#### `running[]` entries

| Field | Description |
|---|---|
| `display_identifier` | Human-facing identifier when the tracker distinguishes it from `issue_identifier`. Omitted when empty. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Always present. |
| `issue_title` | The tracker's title of the issue, as read when the session was dispatched and unchanged for the whole run. Omitted when the tracker returned none. |
| `issue_url` | The tracker's web link to the issue, as read at dispatch. Omitted when the tracker returned none. |
| `issue_labels` | The issue's labels as Sortie last read them for the session, from the same read as `state`, lowercase and in the tracker's order. Always present; `[]` when the issue has none. |
| `issue_type` | The tracker's issue type, as read at dispatch. Omitted when the tracker returned none. |
| `state` | The tracker state of the issue as Sortie last read it for the session. The dispatch read sets `state` and `issue_labels`. After Sortie moves the issue to `tracker.in_progress_state`, it records that state, with the labels from a read taken right after. Every poll tick reads both again. Until a read has shown the new state, a read that still shows the previous one leaves `state` as written. A read that would stop the run is never recorded here, and an older read never replaces a newer one. A failed read leaves both unchanged. |
| `ssh_host` | The [SSH host](/reference/workflow-config/#worker) the session runs on. Omitted for a session that runs on the machine running Sortie. |
| `workflow_file` | Base filename of the `WORKFLOW.md` in force at dispatch. Omitted when unset. |
| `agent_kind` | The agent kind the session runs, from the configuration in force at dispatch. Omitted when unset. |
| `reaction_kind` | Present when the session continues a pull request [reaction](/reference/reactions/): `ci`, `review`, `bot-review`, `merge-conflict`, `label-review`, or `label-fix`. A session that continues none carries none of `reaction_kind`, `reaction_config_key`, `reaction_attempt`, and `pull_request`. |
| `reaction_config_key` | Present exactly when `reaction_kind` is. The `reactions` key in `WORKFLOW.md` that configures the kind, by the mapping of the `retrying[]` entries' `reaction_config_key`. |
| `reaction_attempt` | Which try of its reaction the session is, counted as `used_attempts` counts it on a pending reaction row. Present for `ci`, `review`, `bot-review`, and `merge-conflict`. Omitted for `label-review` and `label-fix`, which count nothing. |
| `pull_request` | Present exactly when `reaction_kind` is. An object with `number` and `repository` (`owner/repo`, masked), named as in a pending reaction's `pull_request`. |
| `self_review_active` | `true` while the session is in its self-review phase. |
| `self_review_iteration` | Self-review iterations completed in the current phase: `0` while the first one runs, and whenever `self_review_active` is `false`. |
| `turn_count` | Number of turns this session has run: the coding turns plus any review and fix turns from self-review. Advances by one the instant a turn starts, the same way for every agent kind, and resets to `0` at the start of each attempt. [`agent.max_turns`](/reference/workflow-config/#agent) caps only the coding turns, so this figure can run higher once self-review is active. |
| `tokens` | Nested object with `input_tokens`, `output_tokens`, `total_tokens`, `cache_read_tokens`, and `cache_write_tokens` for this session. `total_tokens` is `input_tokens + output_tokens`; both cache counters are disjoint subsets of `input_tokens`, never additions to it. Each member is an integer or `null`, and all five are `null` together exactly when `tokens_measured` is `false`. |
| `uncached_tokens` | Integer or `null`. This session's tokens without cache reads: `tokens.total_tokens` less `tokens.cache_read_tokens`, floored at zero, so cache writes stay in it. It is the session's share of `used_tokens`. A sibling of `tokens`, not a member of it. `null` exactly when `tokens_measured` is `false`. |
| `tokens_measured` | `false` until the coding agent reports token usage for this session, including before the first turn begins; that is what makes the members of `tokens` `null` rather than `0`. `true` once any usage figure has been reported. Stays `false` for the life of a session whose `usage_arrival` is `"none"`, whatever its runtime sends. |
| `workspace_path` | Absolute filesystem path to the issue's workspace directory. |
| `model_name` | LLM model the runtime reported running. Omitted when unknown, and when `usage_arrival` is `"none"`. It can differ from `configured_model`; see [configured and reported model](#configured-and-reported-model). |
| `rule_name` | Name of the [dispatch rule](/reference/workflow-config/#dispatch) that routed this session. Omitted when no rule routed it. |
| `dispatched_at` | When Sortie dispatched the first run of the issue's current pass, in UTC. Always present and never `null` on a running row. It stays fixed while a retry, a reaction continuation, or the next stage of a hop continues the pass. For the exceptions and a restart, see [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `dispatch_id` | The ID Sortie gave this run when it dispatched it. Each run gets its own, never reused, across restarts too. Pass it to [`GET /api/v1/runs/{dispatch_id}/events`](#get-apiv1runsdispatch_idevents-run-events) to read the run's agent events, or in the `run` parameter of [`GET /api/v1/events`](#get-apiv1events-change-signals-and-agent-events) to receive them as the agent works. Always present, never empty. |
| `last_event` | The type of the session's latest agent event. |
| `last_message` | The message of the latest agent event that carried one, masked, `""` before any did. Events with no message leave it unchanged, so it holds the last thing the agent said, never a protocol marker. |
| `last_event_at` | When the session's latest agent event arrived, in UTC. Every event counts, those the run does not keep included, and an event Sortie has not yet applied to the run. `null` before the first event. |
| `quiet_at` | Half of [`agent.stall_timeout_ms`](/reference/workflow-config/#agent) after `last_event_at`, or after `started_at` before the first event, in UTC. `null` when stall detection is off. |
| `stall_at` | All of `agent.stall_timeout_ms` after the same instant, in UTC. The first poll tick after it stops the session as stalled. `null` when stall detection is off. |
| `stall_text`, `stall_text_full` | A short and a long sentence that state how long the agent has been silent and when Sortie stops it, for example `No events for 2m; Sortie stops it after 5m`. The silence is rounded down, so the sentence stays true until the next event. `null` until `generated_at` reaches `quiet_at`, and while stall detection is off. A client that shows the sentence refetches at `quiet_at` to get it. |
| `stall_off_text` | While stall detection is off, the sentence ``Stall detection is off; Sortie will not stop this session as stalled (`agent.stall_timeout_ms`).`` `null` while it is on, so it is a string exactly when `quiet_at` is `null`. |
| `stage_lineage` | Always present. `null` unless a [stage hop](/reference/state-machine/#stage-hop) reached the run, under the rule of the `retrying[]` entries. |
| `stage_position` | Always present. Where `rule_name` stands on its [stage chain](/reference/workflow-config/#stage-chains), or `null` when the rule is on no chain. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `configured_model` | The `model` this attempt's resolved settings carry, the model Sortie asked the agent to run. Omitted when none is configured, which leaves the choice to the runtime's own default. |
| `configured_effort` | The `effort` this attempt's resolved settings carry. Omitted when none is configured. |
| `api_request_count` | Count of LLM API requests, one per `token_usage` event received during this session. Integer or `null`, and `null` exactly when `api_requests_measured` is `false`. |
| `requests_by_model` | Breakdown of API requests per model. Omitted when `api_requests_measured` is `false`, when `usage_attribution` is anything other than `"per_model"`, or when the breakdown is empty. |
| `skills` | The session's skill calls so far, in completion order, as the elements of `skills` on a [run](#get-apiv1runs-run-history) are. Omitted until the run has completed a skill call, and for an agent that reports none. |
| `tool_time_percent` | Percentage of elapsed wall-clock time spent in tool execution. `null` when not yet computed. |
| `api_time_percent` | Percentage of elapsed wall-clock time spent waiting on API calls. `null` when not yet computed. |
| `usage_arrival` | When this session's token figures arrive, derived at dispatch from the usage sources the session's agent kind attaches and frozen for the session. It follows the kind, not the launch, so a session on an SSH worker has the value the same kind has locally. `"incremental"` (one figure per LLM API request, while the turn is still running), `"turn_end"` (at most one figure per turn, after the turn's work is over), `"none"` (no figure is ever produced), or `""` when the kind is not registered. |
| `usage_attribution` | What this session's token figures attribute to, derived and frozen alongside `usage_arrival`. `"per_model"` (a figure names the model that produced it), `"session_total"` (figures are session-level totals, not split by model), `"none"` (there is no figure to attribute), or `""` when the kind is not registered. Sessions of the `agent-client-protocol` kind report `"session_total"`, and their figures can still name a model. |
| `tokens_awaited` | `true` only when the session has recorded no token figure and the moment its `usage_arrival` names for one has not passed. `false` does not rule a figure out: unless `usage_arrival` is `"none"` or `""`, one can still arrive, and `tokens_measured` is `true` from then on. |
| `tokens_pending` | `true` only when `usage_arrival` is `"turn_end"`, `tokens_measured` is `true`, and the turn whose figure is still to settle has not ended. The counts in `tokens` then exclude the turn in progress rather than being final. |
| `api_requests_measured` | `true` exactly when `api_request_count` is non-null. It requires `usage_arrival` to be `"incremental"`, and then either a figure already counted or no turn yet begun. A `"turn_end"` session is never measured, because its counter settles at most once per turn rather than once per request; an `"incremental"` session with nothing counted is not measured either once its first turn has begun, whatever its agent kind declares. |
| `used_sessions` | Integer or `null`. The issue's completed sessions: the run-history count that [`agent.max_sessions`](/reference/workflow-config/#agent) is compared with, which leaves out runs recorded `usage_limited`. The running session is not counted, and a recorded CI result counts as a session, except that rechecking a head that already escalated records none. `null` when no read of the issue's run history has succeeded for this run. |
| `budget_sessions` | Integer or `null`. `agent.max_sessions` as of the latest poll tick. `null` when `agent.max_sessions` is `0`, never `0`. Dispatch stops once the completed count reaches this value, and `used_sessions` leaves out the running session, so the issue can still be dispatched `budget_sessions` minus `used_sessions` minus `1` more times after the running session ends. Undefined when either key is `null`. |
| `unmeasured_sessions` | Integer or `null`. Completed runs whose token usage was never recorded, which `issue_tokens_completed` and `used_tokens` leave out. It includes `usage_limited` runs, so it can be greater than `used_sessions`. `null` exactly when `used_sessions` is. |
| `issue_tokens_completed` | Integer or `null`. The summed tokens without cache reads of the issue's completed sessions (`total_tokens` less `cache_read_tokens`, floored at zero for each session). `null` when no read of the run history has succeeded, and when the sum is `0` while a completed session is unmeasured or recorded a turn no figure covered. |
| `used_tokens` | Integer or `null`. `issue_tokens_completed` plus this row's `tokens.total_tokens` less its `tokens.cache_read_tokens` (floored at zero), each counted as `0` when `null`. This is the sum [`agent.max_tokens`](/reference/workflow-config/#agent) is compared with, so it leaves out cache reads, and it advances with each usage figure of the session. `null` when the sum is `0` and `used_tokens_complete` is `false`, so unknown spend never reads as zero. |
| `used_tokens_complete` | Boolean. `true` exactly when `used_tokens` is the issue's whole spend: the completed sessions were read, none is unmeasured, none recorded a turn no figure covered, this session is measured, and it has recorded no such turn. When `false`, `used_tokens` is a lower bound. It ignores `tokens_pending`, which separately marks the turn in progress as not yet counted. |
| `budget_tokens` | Integer or `null`. `agent.max_tokens` as of the latest poll tick. `null` when `agent.max_tokens` is `0`, never `0`. Token headroom: `budget_tokens` minus `used_tokens`, undefined when either is `null`, and negative when the session overshot the ceiling. The API serves no headroom key. |
| `budget_usd` | Number or `null`. `agent.max_cost_usd` as of the latest poll tick. `null` when `agent.max_cost_usd` is `0`, never `0`. The ceiling compares it with the issue's estimated cost, the figure `issue_estimated_cost_usd` serves, which is a lower bound unless `issue_cost_status` is `"estimated"`. The API serves no money headroom key. |
| `estimated_cost_usd` | Number or `null`. Estimated cost of this session so far, from `tokens` and the rates in force for the session's models, unrounded: a [`token_rates`](/reference/workflow-config/#token_rates) entry, else the [price table](/reference/workflow-config/#price_table). Non-`null` exactly when `cost_status` is `"estimated"` or `"partial"`. |
| `cost_status` | String. `"estimated"` (a zero rate also gives this); `"partial"` when the estimate is a lower bound because a token class the session spent has no rate; `"unpriced"` when the session is measured and no rate prices its model (no price table lists it and no `token_rates` entry prices it), when a [kind entry](/reference/workflow-config/#kind-entries) of `agent_kind` lacks `input_per_mtok` or `output_per_mtok`, when no rate source is available, or when its spend so far arrived as a total with no split by token class; `"unmeasured"` when `tokens_measured` is `false`. |
| `issue_estimated_cost_usd` | Number or `null`. Estimated cost of the whole issue: the sum of the costs recorded with its completed sessions and the estimate of this one, over the parts that are priced. Unrounded. Non-`null` exactly when `issue_cost_status` is `"estimated"` or `"partial"`. |
| `issue_cost_status` | String. `"estimated"` when the estimate covers the issue's whole spend, which requires `used_tokens_complete` to be `true`. `"partial"` when it is a lower bound because a part that spent tokens is left out. `"unpriced"` when no priced part spent tokens and a part that did has no rate. `"unmeasured"` when `used_tokens` is `null`, and when no part is priced or unpriced. A session measured at zero tokens leaves nothing out, so a missing rate for its model does not make an otherwise complete issue `"partial"`. |

The issue-level keys are always present on a running row. A limit key (`budget_tokens`, `budget_usd`, `budget_sessions`) set to `null` means no limit is configured. A usage key (`used_sessions`, `unmeasured_sessions`, `issue_tokens_completed`, `used_tokens`) set to `null` means unknown. The [`cost_budget` tool](/reference/agent-extensions/#cost_budget) reports figures under some of the same names to the agent; there a limit that is not configured reads `0`.

The same row on a session that has measured nothing, showing only the fields that differ:

```json
{
  "tokens": {
    "input_tokens": null,
    "output_tokens": null,
    "total_tokens": null,
    "cache_read_tokens": null,
    "cache_write_tokens": null
  },
  "uncached_tokens": null,
  "api_request_count": null,
  "tokens_measured": false,
  "api_requests_measured": false,
  "used_tokens_complete": false,
  "estimated_cost_usd": null,
  "cost_status": "unmeasured"
}
```

`model_name` and `requests_by_model` are absent from that row rather than empty. A `null` figure is the absence of a measurement, not a measurement of zero: a consumer aggregating figures across rows must skip a `null` rather than add it as `0`.

A session that continues a CI fix adds these keys, and a session that continues no reaction has none of them:

```json
{
  "reaction_kind": "ci",
  "reaction_config_key": "ci_failure",
  "reaction_attempt": 1,
  "pull_request": {"number": 936, "repository": "acme/web"}
}
```

`issue_title`, `issue_url`, `issue_labels`, `issue_type`, and `state` pass through the same masking as the logs: a value Sortie knows to be a secret reads `[redacted]`. A Jira link carries no user name or password written into `tracker.endpoint`.

##### Configured and reported model

A running row carries two answers to "which model is this?". `configured_model` and `configured_effort` are what the attempt was asked to run. Sortie resolves them when the attempt starts: the agent kind's top-level block with the matching dispatch rule's block laid over it.

They stay fixed for the session, and the next attempt of the same issue resolves them again from the workflow in force at that moment, so a retry after an edit to `WORKFLOW.md` can show different values. `model_name` is what the runtime reported running, taken from its token usage events.

Nothing compares the two, and a reported model never replaces a configured one. They differ legitimately: a routing alias in `configured_model` resolves to a dated model name in `model_name`, and a runtime can fall back to another model when the configured one is unavailable. A mismatch is therefore not a fault by itself. Read `model_name` as what ran and `configured_model` as what the workflow asked for. The cost and quality of the work belong to the model that ran.

The dashboard shows both values. Completed runs keep all three; see [model and effort of a completed run](#model-and-effort-of-a-completed-run).

#### `retrying[]` entries

| Field | Description |
|---|---|
| `display_identifier` | Human-facing identifier when the tracker distinguishes it from `issue_identifier`. Omitted when empty. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Always present. |
| `issue_title` | The tracker's title of the issue. Omitted when empty, which on a retry means Sortie has not fetched the issue's title since the retry was restored. Masked like the running row's. |
| `issue_url` | The tracker's web link to the issue, under the same rule as `issue_title`. |
| `issue_type` | The tracker's issue type. Omitted when empty or unread. Masked like the running row's. |
| `issue_labels` | The issue's labels, lowercase and in the tracker's order. `[]` when the issue was read and carries none. Omitted while the retry holds no read of its labels, so an unread issue never reads as one without labels. Masked like the running row's. |
| `state` | The tracker state of the issue. Omitted when empty or unread. Masked like the running row's. |
| `due_at` | When the retry comes due, in UTC. Always present. A [request to run the retry now](#post-apiv1retriesidentifierrun-run-a-scheduled-retry-now) replaces a later value with the time Sortie takes the request. |
| `dispatched_at` | When Sortie dispatched the first run of the pass the retry continues, in UTC. Always present; `null` when the pass cannot be dated. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `trigger` | The `sortie_retries_total` label of the schedule that created the retry: `error`, `usage_limit`, `continuation`, `timer`, `stall`, or `ci_fix`. See the [metrics reference](/reference/prometheus-metrics/#counters). Omitted for a review, bot review, merge conflict, or label command continuation, which `reaction_kind` names instead, and for a retry restored from a row stored by an earlier release until it next comes due. |
| `reaction_kind` | The reaction behind the retry: `ci`, `review`, `bot-review`, `merge`, `merge-conflict`, `label-review`, `label-fix`, or `merge-completion`. Omitted when the retry carries none. An `error` or `stall` retry of a run that a reaction dispatched carries that run's kind, and a `timer` row keeps the kind of the retry it replaced. |
| `reaction_config_key` | The key under [`reactions`](/reference/reactions/) in `WORKFLOW.md` that configures `reaction_kind`: `ci_failure`, `review_comments`, `bot_review`, `auto_merge`, `merge_conflicts`, `label_commands` (for both `label-review` and `label-fix`), or `merge_completion`. Omitted whenever `reaction_kind` is. |
| `rule_name` | Name of the [dispatch rule](/reference/workflow-config/#dispatch) of the run the retry follows, frozen with the retry. Omitted when no rule routed that run. If the configuration in force no longer reaches that rule when the retry fires, the retry dispatches on another one. |
| `agent_kind` | The agent kind of the run the retry follows. Omitted when empty. |
| `configured_model` | The `model` that run's resolved settings carried. Omitted when none was set. |
| `stage_lineage` | Always present. `null` unless a [stage hop](/reference/state-machine/#stage-hop) reached the run the retry follows. Otherwise an object with `previous` (the rule whose hop reached the run), `previous_outcome` (`succeeded` or `no_change`), and `chain_id` (the [stage chain](/reference/workflow-config/#stage-chains) the run belongs to). Each member is omitted when empty. Running and budget-exhausted entries serve the key under the same rule. |
| `stage_position` | Always present. Where `rule_name` stands on its stage chain, or `null` when the rule is on no chain. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `paused` | Always present. `true` when the retry was last put back because its issue's state does not permit dispatching it, which is when `error` is `reaction retry paused by an open blocking issue` or `reaction retry paused by issue state`. |

A `usage_limit` retry follows a run that the agent provider refused because its usage limit is reached. Its `due_at` is the reset, or the end of the ordinary backoff when that is later.

When a retry comes due and cannot start, Sortie ends it or puts it back with `trigger` set to `timer`. A retry that a spend ceiling or a usage limit holds keeps its `error` and its attempt number, also when it then finds no free slot or SSH host. Otherwise `error` is set to the reason from the table below, and the error of the run before it stays in the logs and in that run's run history.

A retry that has not yet come due still carries the error of the run that scheduled it. That error, and `last_error` on the per-issue response, read as the plain sentence a run row's [`error`](#get-apiv1runs-run-history) carries for the same failure, not the text Sortie stored. The reschedule reasons below are served as written.

| `error` after a reschedule | Meaning | Attempt |
|---|---|---|
| `worker still running` | The issue's previous run has not finished stopping. | Unchanged |
| `issue without a state label` | The tracker read of the issue returned no state. The first such reading waits; a second consecutive one releases the retry. | Unchanged |
| `retry issue fetch failed` | The tracker read of the issue failed. | Advances |
| `reaction retry paused by an open blocking issue` | Another issue that is not yet in a terminal state blocks this one, so its reaction retry waits. | Advances |
| `reaction retry paused by issue state` | The issue is in a state that is neither active nor the handoff state, so its reaction retry waits. | Advances |
| `no available orchestrator slots` | No concurrency slot is free for the issue's state. | Unchanged |
| `no available SSH hosts` | Every SSH host is at its session limit. | Unchanged |
| `retry agent kind unavailable` | The adapter for the retry's agent kind failed to start. | Advances |
| `retry agent settings refused` | The agent settings in force for the retry fail an error-severity check. | Advances |

The table holds for a retry that fires at its own time. One that a [request](#what-happens-to-the-retry) made due keeps its attempt number in every row, and does not wait out a new backoff.

A retry that is rescheduled this way and advances its attempt waits the backoff delay of the new attempt number, per the [backoff formula](/reference/state-machine/#backoff-formula). A retry rescheduled for want of a slot or SSH host waits one `polling.interval_ms` instead, with no backoff step, and a worker exit that frees capacity makes it due at once; see [RetryQueued → Running](/reference/state-machine/#transition-details). A reaction retry that stays paused is eventually dropped; see the retry timer row of the [transition triggers](/reference/state-machine/#transition-triggers).

A retry keeps the title, link, type, labels, and state it was scheduled with. Sortie stores them with the retry and restores them at startup, so a restart serves what was served before it. A retry stored by an earlier release has none of them until the next poll whose candidates include its issue, or until the retry next fires. A read never replaces a title or link the retry already holds. The retry stores `configured_model` and `dispatched_at` the same way.

#### `budget_exhausted[]` entries

Issues held out of dispatch by a per-issue budget ceiling ([`agent.max_sessions`](/reference/workflow-config/#agent), [`agent.max_tokens`](/reference/workflow-config/#agent), or [`agent.max_cost_usd`](/reference/workflow-config/#agent)).

| Field | Description |
|---|---|
| `display_identifier` | Human-facing identifier when the tracker distinguishes it from `issue_identifier`. Omitted when empty. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Always present. |
| `issue_title`, `issue_url` | The tracker's title and web link, as read by the poll that last rebuilt the held set, or by the retry the hold was found on until the next poll. Each omitted when empty. Masked like the running row's. |
| `issue_type`, `issue_labels`, `state` | The issue's type, labels, and tracker state from the same read, under the rules of the `retrying[]` entries. Masked like the running row's. |
| `reason` | `session_budget`, `token_budget`, or `money_budget`: which ceiling stopped dispatch. An issue past several ceilings carries `money_budget` first, then `token_budget`, then `session_budget`. |
| `used_sessions`, `budget_sessions` | Completed sessions for the issue, without the runs recorded `usage_limited`, against the configured `agent.max_sessions`. `budget_sessions` is `null` when no session budget is set, as on a `running[]` entry. |
| `used_tokens`, `budget_tokens` | Measured cumulative tokens without cache reads against the configured `agent.max_tokens`. `budget_tokens` is `null` when no token ceiling is set, as on a `running[]` entry. `used_tokens` can be [`null` or a lower bound](#unknown-token-spend). |
| `used_usd`, `used_usd_complete`, `budget_usd` | The issue's estimated cost in US dollars against the configured `agent.max_cost_usd`. `used_usd_complete` is `false` exactly when `used_usd` is a lower bound, because a run is recorded unpriced or partial or part of the spend was not measured. `used_usd` and `used_usd_complete` are `null` while the money ceiling has not been evaluated for the issue (`agent.max_cost_usd` is `0`, or reading the issue's run history failed). `budget_usd` is `null` when no money ceiling is set, as `budget_tokens` is. |
| `unmeasured_sessions` | Count of the issue's runs whose agent reported no token usage, `usage_limited` runs included. `null` when the issue's spend was not read. |
| `stopped_in_flight` | Count of the issue's sessions that a budget ceiling stopped while they were running, recorded with status `budget_stopped`. `null` when the issue's spend was not read. |
| `exhausted_at` | When the hold began. |
| `rule_name`, `agent_kind`, `configured_model` | The dispatch rule, agent kind, and model of the dispatch the hold blocks. Each omitted when empty. |
| `stage_lineage`, `stage_position` | Always present. The lineage and chain position of the blocked dispatch, under the rules of the `retrying[]` entries and [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `dispatched_at` | When the first run of the blocked dispatch's pass was dispatched, in UTC. Always present; `null` when the hold has no dispatch context or its pass cannot be dated. |

##### Unknown token spend

`used_tokens` is `null` only on a `session_budget` entry, in these cases:

- The token ceiling has not been evaluated for the issue, because `agent.max_tokens` is `0` or reading the issue's token spend failed.
- The sum is `0` while a session reported no token usage or a turn went unaccounted for, so `0` would stand for spend Sortie does not know.

A non-zero sum is served as is and can still be a lower bound.

##### Dispatch context of a hold

A hold found on a retry carries the retry's dispatch context, and a later poll keeps it. A hold the poll finds first takes its context from the target rule of a stage hop still waiting for its next dispatch, resolved from the configuration in force, and otherwise from the issue's latest agent run in run history, never from the tracker.

A hold without a context is one for an issue with no agent run, or one whose run history read failed; it reads `null` for `dispatched_at`, `stage_lineage`, and `stage_position` and omits the other three keys until a later poll reads again.

#### `parked[]` entries

Issues held out of dispatch until a person acts on them. The list is always present, `[]` when no issue is parked, and sorted by `issue_identifier`, then `issue_id`. `counts.parked` equals its length. An issue appears in every list that holds it, so a parked issue that also has a reaction continuation queued is in `parked` and `retrying` both. For how a park is recorded and lifted, see [agent communication](/concepts/agent-communication/).

| Field | Description |
|---|---|
| `display_identifier` | Human-facing identifier when the tracker distinguishes it from `issue_identifier`. Omitted when empty. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Always present. |
| `issue_title`, `issue_url` | The tracker's title and web link, as read when the park was recorded. A park recorded or restored without a read takes one at the first poll tick on which the tracker answers for the issue, and a read already held is never replaced. Each omitted when empty. Masked like the running row's. |
| `reason` | `agent_blocked` (the agent reported itself blocked), `handoff_absence` (the consecutive handoff-absence ceiling was reached), `turn_token_limit` (a run stopped at a [token limit of the model](/reference/state-machine/#token-limit-parks)), `agent_refused` (the agent declined to continue), `input_required` (the agent asked for input), or `outcome_unknown` (Sortie could not read how the run ended). See [runs that wait for a person](/reference/state-machine/#runs-that-wait-for-a-person). |
| `issue_type` | The tracker's issue type, as read for the park. Omitted when empty or unread. Masked like the running row's. |
| `issue_labels` | The issue's labels as read for the park, lowercase and in the tracker's order, without the parking label itself. `[]` when the issue was read and carries no other label. Omitted while the park holds no read of the labels. Masked like the running row's. |
| `state` | The tracker state observed at the park. Always equal to `parked_state`, and omitted with it. |
| `parked_state` | The tracker state observed when the park was recorded, or at the first observation after a park recorded before any read. Omitted while unobserved. Masked. |
| `dispatched_at` | When Sortie dispatched the first run of the pass of the run the park follows, in UTC. It is when Sortie picked the issue up, never when the park was recorded; `parked_at` is that. Always present; `null` when the park follows no run or the pass cannot be dated. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `rule_name` | Name of the [dispatch rule](/reference/workflow-config/#dispatch) of the run the park follows. Omitted when no rule routed that run, and when the park follows no run. |
| `agent_kind` | The agent kind of the run the park follows. Omitted when the park follows no run. |
| `configured_model` | The `model` that run's resolved settings carried. Omitted when none was set, and when the park follows no run. |
| `stage_position` | Always present. Where `rule_name` stands on its [stage chain](/reference/workflow-config/#stage-chains), or `null` when the rule is on no chain or the park follows no run. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `label` | The parking label Sortie applied. |
| `label_applied` | `true` once a read showed the label on the issue. |
| `parked_at` | When the park was recorded, as an RFC 3339 timestamp in UTC. |

The run a park follows is the run whose exit or retry led to the park. When a poll tick parks an issue for reaching the handoff-absence ceiling, it is the issue's newest agent run. If Sortie cannot read that run, the issue is parked anyway and serves no run: `dispatched_at` and `stage_position` are `null`, and `rule_name`, `agent_kind`, and `configured_model` are omitted until the park is released.

Sortie stores the run, the issue type, and the labels with the park and restores them at startup, so a restart serves what was served before it.

A park stored by an earlier release takes its run from the issue's newest agent run that started at or before the park, when Sortie upgrades its database, and has no type or labels until a poll whose candidates include its issue supplies them. That poll makes no extra tracker call. For a park that already holds a title or link, it adds the type and labels and changes nothing else.

#### `handoff_holds[]` entries

Issues whose work is done and whose [handoff is held](/reference/reactions/#handoff-hold) until the checks of the pull request finish. The list is always present, `[]` when no handoff is held, and sorted by `issue_identifier`, then `issue_id`. `counts.handoff_holds` equals its length. An issue appears in every list that holds it, so a held issue usually has a `ci` row in `pending_reactions`, and one with a CI fix queued or running is in `retrying` or `running`.

| Field | Description |
|---|---|
| `issue_id`, `issue_identifier` | The tracker's internal issue ID and the human-readable key. Always present. |
| `display_identifier`, `issue_title`, `issue_url` | The qualified form of the key, the tracker's title, and the tracker's web link. Each omitted when empty. Masked like the running row's. |
| `pull_request` | The pull request whose checks the handoff waits for, with the keys of a pending reaction's [`pull_request`](#field-notes). `head_sha` equals `commit` and follows later pushes, and `url` is omitted until this process has read the pull request. |
| `commit` | The head commit last read, or the commit of the last run while no head has been read since. Omitted when neither is known. Masked. |
| `started_at` | When the hold began, in UTC. |
| `limit_seconds` | The longest the handoff waits, in seconds, from the `reactions.ci_failure` settings as of the latest poll tick. |
| `ends_at` | When the limit runs out, in UTC. `null` while the issue is parked, because the limit does not run then. |
| `used_fixes` | CI-fix continuations counted for the issue, as `used_attempts` counts them on a `ci` row. |
| `last_check` | Object or `null`. The latest reading of the checks, with the `ci` members of a pending reaction's `last_check`. `null` until this process has read the checks of the current head. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Both read as `` The handoff waits for the checks of commit `abc1234` ``, the full one with a final period, or name the pull request while no commit is known. Always present. |

#### `pending_reactions[]` entries

Pull request [reactions](/reference/reactions/) that Sortie keeps watching after a run hands off or while the handoff is held, one row per issue and reaction kind. The list is always present, `[]` when no reaction is pending, and sorted by `issue_identifier`, then `issue_id`, then `kind`. `counts.pending_reactions` equals its length.

An issue appears in every list that holds it, so an issue with a CI fix queued and a review check pending is in `retrying` and `pending_reactions` both. A `ci`, `review`, `bot-review`, or `merge-conflict` reaction [normally has no row](/reference/reactions/#fix-runs-and-the-watch) while its own fix run is queued or running. [`active`](#field-notes) lists each such issue once.

Pending reactions live in memory, except for a standing escalation, which Sortie stores. After a restart Sortie rebuilds the rows from run history and from the stored escalations, and a rebuilt row has no `wait` or `last_check`, no pull request `url` until a check reads one, and a `created_at` of the restart. A row with a standing escalation keeps its `escalated_at`, `escalation_trigger`, and `used_attempts`. It also holds the title and link only, with no `issue_type`, `issue_labels`, or `state`, because run history records none of them. Its `dispatched_at`, `rule_name`, `agent_kind`, and `configured_model` come from the run history row.

| Field | Description |
|---|---|
| `display_identifier` | Human-facing identifier when the tracker distinguishes it from `issue_identifier`. Omitted when empty. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Always present. |
| `issue_title`, `issue_url` | The tracker's title and web link, as read by the run that created the reaction, or as restored from run history after a restart. Each omitted when empty. Masked like the running row's. |
| `issue_type`, `issue_labels` | The issue's type and labels, as the run that created the reaction read them. Omitted when empty or unread; `issue_labels` is `[]` when the issue was read and carries none. Masked like the running row's. |
| `state` | The tracker state the reaction records. When the run's exit transitioned the issue, it is the state Sortie wrote, `tracker.handoff_state` or, for a run that declared no change, `tracker.no_change_state`, not the active state the agent read. After any other exit it is the state the run read. Omitted when empty or unread. Masked like the running row's. |
| `kind` | `ci`, `review`, `bot-review`, `merge`, `merge-conflict`, `label-review`, `label-fix`, or `merge-completion`. |
| `config_key` | The `reactions` key in `WORKFLOW.md` that configures the kind: `ci_failure`, `review_comments`, `bot_review`, `auto_merge`, `merge_conflicts`, `label_commands` (for both `label-review` and `label-fix`), or `merge_completion`. The kind's settings are at `config.reactions[config_key]` while the reaction is applied. |
| `pull_request` | The pull request the reaction watches. Always present; keys below. |
| `created_at` | When this process created the reaction, at the worker exit that seeded it or at the startup that rebuilt it, as an RFC 3339 timestamp in UTC. A wait for the retry slot does not change it. |
| `dispatched_at` | When Sortie dispatched the first run of the pass of the run the reaction follows, in UTC. Always present; `null` when the pass cannot be dated. After a restart it comes from the run history row the reaction is rebuilt from. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `next_poll_at` | When the next check is due, in UTC. The check runs on the first reconcile pass at or after it, so a value at or before `generated_at` means the next pass checks the reaction. A [request to check the reaction now](#post-apiv1reactionsidentifierkindcheck-check-a-pending-reaction-now) moves a later value to the time Sortie takes the request, and the check it brings forward gives the replaced value back when the reaction stays pending. |
| `wait` | Why the reaction waits for that check; see the table below. Omitted until a pass first returns the reaction to the pending set, because a reaction no pass has taken is due at once. |
| `used_attempts` | Integer or `null`. What the kind counts; see the table below. `null` for `label-review` and `label-fix`, which count nothing. |
| `max_attempts` | Integer or `null`. The budget the kind's pass applies, as of the latest poll tick. `null` when the pass applies none: for `label-review` and `label-fix`, and for `merge` when `max_retries` is `0`. |
| `escalated_at` | String or `null`. When the standing escalation of the reaction began, in UTC. Always present; `null` while none stands. Every kind that escalates stays pending while its escalation stands, and serves the time the escalation began, which a recheck does not move. The escalation survives a restart. What ends it depends on the kind; see [standing escalations](/reference/reactions/#standing-escalations). When `config.reactions[config_key].escalation` is `"label"`, the label an escalation applies is that block's `escalation_label`. |
| `escalation_trigger` | String or absent. Present exactly while `escalated_at` is non-null. Why the escalation began; see [escalation triggers](#escalation-triggers). |
| `watch_ends_at` | String or `null`. Always present. When the reaction stops watching the pull request unless its watch restarts first, in UTC. See [end of the watch](#end-of-the-watch). |
| `last_check` | Object or `null`. What the latest completed check observed; keys below. Always present. `null` before the first check completes, and always `null` for `merge`, `merge-completion`, `label-review`, and `label-fix`. A new result replaces the previous one. For `ci` it is cleared when the head changes. |
| `rule_name` | Name of the [dispatch rule](/reference/workflow-config/#dispatch) of the run the reaction follows. Omitted when no rule routed that run. |
| `agent_kind` | The agent kind of the run the reaction follows. Omitted when empty. |
| `configured_model` | The `model` that run's resolved settings carried. Omitted when none was set. |
| `stage_position` | Always present. Where `rule_name` stands on its [stage chain](/reference/workflow-config/#stage-chains), or `null` when the rule is on no chain. See [dispatch time and stage position](#dispatch-time-and-stage-position). |

`pull_request` keys:

| Field | Description |
|---|---|
| `number` | The pull request number. |
| `repository` | `owner/repo`, as the pull request record the run left in its workspace holds them. Masked. |
| `url` | The pull request's web page as the provider reported it on the latest read. Omitted until a read reports one. A `review` reaction that is awaiting approval reads the pull request on every due check, so the link follows the pull request for as long as the hold lasts. Masked. |
| `branch` | The head branch that record holds. Omitted for `label-review` and `merge-completion`, which keep none. Masked. |
| `head_sha` | The head commit that record holds. Omitted when none was recorded, and for `label-review`, `label-fix`, and `merge-completion`. Masked. A later push does not change it; `last_check.head_sha` reports the head a check read. |

`last_check` keys. The object is flat, and its members follow the kind:

| Field | Kinds | Description |
|---|---|---|
| `observed_at` | every kind that records a check | When the check completed, in UTC. |
| `head_sha` | `ci`, `merge-conflict` | The head commit the check read. Omitted when the provider reported none. Masked. |
| `status` | `ci` | The verdict the reaction acted on: `passing`, `pending`, or `failing`. |
| `failing_checks` | `ci` | Names of the check runs the verdict counts as failing, in the provider's order. `[]` when none. Masked. |
| `failing`, `pending`, `passing` | `ci` | The check runs by outcome. |
| `actionable_comments` | `review`, `bot-review` | The comments the check found actionable: those not outdated, plus the [outdated ones that still reach a run](/reference/reactions/#outdated-comments), and for `review` none by an account in `reactions.bot_review.bot_usernames`. A comment a run was already given counts only while it is not outdated. |
| `new_comments` | `review`, `bot-review` | Those of `actionable_comments` the reaction acts on next: no run was given them, the reaction has not already reported them, and the running turn does not carry them. |
| `handled` | `bot-review` | `true` while the newest [triage](/reference/reactions/#triage-command) answer Sortie recorded for the comment set the check found is `handled`, so Sortie starts no session for it. Omitted otherwise, never `false`. A comment set that differs from the answered one carries no `handled`. The answer survives a restart and returns with the first completed check. The row's `status_text` reads `Bot review of #<number> handled`. |
| `awaiting_approval` | `review` | `true` when the check found no comment to answer and the forge reports that a required approval is still missing. Omitted otherwise, never `false`, and never present on `bot-review`. A request for changes does not set it. A check that cannot read the review decision keeps the previous value, and each completed check replaces it. While it is `true`, Sortie holds the watch past `reactions.review_comments.watch_window_ms` and `watch_ends_at` is `null`. The row's `status_text` reads `Waiting on approval of #<number>`. |
| `mergeable` | `merge-conflict` | `false` when the provider reports merge conflicts, `true` when it reports none, `null` while the provider has not computed mergeability. A branch-protection block is not a conflict. |

A `review` row that waits on a required approval, showing only the fields that differ from the `review` row above:

```json
{
  "wait": "poll_interval",
  "watch_ends_at": null,
  "last_check": {
    "observed_at": "2026-03-26T14:29:58Z",
    "actionable_comments": 0,
    "new_comments": 0,
    "awaiting_approval": true
  },
  "status_text": "Waiting on approval of #931",
  "status_text_full": "Waiting on approval of PR #931; next check in 55s. Review fix runs used: 1 of 3."
}
```

`wait` values, set by the pass that last returned the reaction to the pending set:

| `wait` | Meaning |
|---|---|
| `poll_interval` | The check completed and the reaction keeps watching, because there was nothing to act on yet or it has already acted for this subject. The next check follows the kind's poll cadence. |
| `debounce` | `review` only. The check found actionable comments within `debounce_ms` of the newest one. `next_poll_at` ends the window, unless a request to check the reaction now moved it. |
| `backoff` | The check could not complete: a provider, tracker, or store call failed, or the provider answered without a value the check needs. The reaction retries with backoff. |
| `retry_slot` | The pass found work to dispatch while another retry holds the issue's retry slot. For `merge-completion`, the issue is claimed. For `label-review` and `label-fix`, also while a session of another kind runs for the issue: the confirmed command waits for it to end. |
| `parked` | `ci`, `review`, `bot-review`, and `merge-conflict` only. The pass found work to dispatch while the issue is parked, for any reason. See [held fix reactions](/reference/reactions/#held-fix-reactions). |
| `budget` | The same kinds. The pass found work to dispatch while the issue is not parked and a per-issue budget ceiling holds it. |
| `issue_state` | The same kinds. The tracker reads the issue in a non-terminal state other than `tracker.handoff_state` while Sortie neither runs, retries, claims, nor parks it. The check reads nothing from the forge. |
| `triage` | The reaction waits on its [triage command](/reference/reactions/#triage-command): a run for the current subject is in flight or was just started. |

`used_attempts` and `max_attempts` by kind:

| `kind` | `used_attempts` counts | `max_attempts` |
|---|---|---|
| `ci` | CI-fix continuations dispatched since a passing verdict, or a head change that Sortie establishes is not its own work, last reset the count. | `reactions.ci_failure.max_retries` |
| `review` | Review-fix continuations dispatched. | `reactions.review_comments.max_continuation_turns` |
| `bot-review` | Bot-review-fix continuations dispatched. | `reactions.bot_review.max_continuation_turns` |
| `merge-conflict` | Rebase continuations dispatched in the current conflict episode. | `reactions.merge_conflicts.max_retries` |
| `merge` | Merge calls made. | `reactions.auto_merge.max_retries`, `null` at `0` |
| `merge-completion` | Tracker transitions that failed. | `reactions.merge_completion.max_retries` |
| `label-review`, `label-fix` | `null` | `null` |

For `ci`, `review`, `bot-review`, and `merge-conflict`, a try counts from the time the fix is queued. Sortie gives it back when the fix leaves the queue without starting, and when its run stops `blocked`.

##### Escalation triggers

| `escalation_trigger` | Why the escalation began |
|---|---|
| `budget_exhausted` | The kind used up its tries. |
| `triage` | The kind's triage command asked for a person. |
| `handoff_hold` | A [handoff hold](/reference/reactions/#how-a-handoff-hold-ends) ended with the issue needing a person, for a reason that no other value here names. Set on `ci`. |
| `pull_request_closed` | The pull request of a held handoff was closed without a merge. Set on `ci`. |
| `refused` | The forge or the tracker answered a write with an authentication or payload error. Set on `merge` and `merge-completion`. |
| `missing_merge_commit` | The forge reports the pull request merged but gives no merge commit after the grace period. Set on `merge-completion`. |

##### End of the watch

`watch_ends_at` is the kind's `watch_window_ms`, as the process applies it, added to the instant the kind measures the window from.

| `kind` | The window is measured from | What restarts or moves it |
|---|---|---|
| `ci` | The last new head commit it recorded, or `created_at` while it has recorded none. | A new head. When later, the start is the [return of the watch](/reference/reactions/#fix-runs-and-the-watch) after a dropped fix, or the next check that a [hold](/reference/reactions/#held-fix-reactions) scheduled. A wait for the retry slot does not move it. |
| `review`, `bot-review`, `merge-conflict` | The latest watch restart, or `created_at` when there has been none. | A wait for the retry slot restarts the watch from the time of that wait. The return of the watch after a dropped fix restarts it. A hold restarts it from the next check the hold schedules. |
| `merge` | The latest watch restart, or `created_at` when there has been none. | With `tracker.handoff_state` set, a check that finds a run of the issue active restarts the watch from that time. A label review run does not. |

While the issue's handoff is held, each check of `review`, `bot-review`, `merge`, or `merge-conflict` restarts that watch.

The value is `null` in these cases:

- The kind is `merge-completion`, `label-review`, or `label-fix`, which have no watch window.
- `watch_window_ms` is `0`.
- An escalation stands, because no window ages out a standing escalation.
- The reaction is `ci` and the handoff is held.
- The reaction is `review` and its latest check has `awaiting_approval`, because Sortie holds that watch past its window.

The value does not show the [`workspace.retention_days` limit](/reference/reactions/#held-fix-reactions) on a held reaction.

#### `between_stages[]` entries

Issues that a [stage hop](/reference/state-machine/#stage-hop) moved to their next stage and that no run has picked up yet. The list is always present, `[]` when no issue is between stages, and sorted by `issue_identifier`, then `issue_id`. `counts.between_stages` equals its length.

An issue joins the list when its hop is made. It leaves when a run of the issue is dispatched, whichever way, or when a reset of the issue's hop count drops the hop.

An issue with a running session or a queued retry is never listed, so no issue is in `between_stages` and in `running` or `retrying` at once; an issue is in every other list that holds it.

The hop is stored in the database with its type, labels, and state, so a restart serves the rows it served before. A hop stored by an earlier release serves none of the three until its next stage is dispatched.

| Field | Description |
|---|---|
| `display_identifier` | Human-facing identifier when the tracker distinguishes it from `issue_identifier`. Omitted when empty. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). Always present. |
| `issue_title`, `issue_url` | The tracker's title and web link, as read by the run that made the hop. Each omitted when empty. Masked like the running row's. |
| `issue_type`, `state` | The issue's type and tracker state, as the run that made the hop read them. Each omitted when empty or unread. Masked like the running row's. |
| `issue_labels` | The issue's labels as the hop leaves them: the labels read when the hopping run was dispatched, without the stage labels the hop removed, and with `target_label` added. A label added to the issue during the run is not in this list. Omitted while the hop holds no read of the labels. Masked like the running row's. |
| `source_rule` | The rule whose run made the hop. |
| `target_rule` | The rule the hop targeted. |
| `target_label` | The stage label the hop added to the issue. |
| `hopped_at` | When the hop was made, in UTC. |
| `dispatched_at` | When Sortie dispatched the first run of the pass of the run that made the hop, in UTC. The next stage's run continues that pass. Always present; `null` when the pass cannot be dated. |
| `rule_name` | The rule the issue's next run dispatches on, which is `target_rule`. |
| `agent_kind`, `configured_model` | The agent kind and `model` a dispatch of `rule_name` resolves to under the configuration as of the latest poll tick. Each omitted when the configuration no longer names a rule with a stage label under that name, and `configured_model` also when the rule sets none. |
| `stage_position` | Always present. Where `rule_name` stands on its [stage chain](/reference/workflow-config/#stage-chains), or `null` when the rule is on no chain. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `hold` | Always present. The [hold object](#hold-object) the latest dispatch pass gave the issue, or `null` while the pass recorded no hold for it. A hop whose stage label no read has shown yet holds the issue with the reason `stage_hop_unconfirmed`. Every other member of the row is the same with or without `hold`. |

#### `active[]` entries

Every issue that `running`, `retrying`, `budget_exhausted`, `parked`, `handoff_holds`, `pending_reactions`, or `between_stages` holds, once per issue. A client that shows one line per issue reads this list and merges, chooses, and orders nothing itself. The list is always present, `[]` when no issue is active. The lists above and `counts` are unchanged, and `counts` has no `active` member: the length of `active` is the number of active issues.

An entry takes its values from the one row that decides the issue's `status`, as that row serves them, so a masked string stays masked. `status` is the name of that list and follows the precedence of [`GET /api/v1/{identifier}`](#get-apiv1identifier-issue-detail): `running`, else `retrying`, else `budget_exhausted`, else `parked`, else `handoff_held`, else `pending_reactions`, else `between_stages`.

`handoff_held` names the `handoff_holds` list. Such an entry takes its key, title, link, and sentences from that row, and `rule_name`, `agent_kind`, `configured_model`, `stage_position`, and `dispatched_at` from the issue's `ci` row in `pending_reactions`. While the issue has no such row, as can happen briefly after a restart, those strings are omitted and the other two are `null`. An entry never reads `history`.

For an issue in `pending_reactions`, the deciding row is the first of these:

1. The first row whose `escalated_at` is not `null`.
2. The `review` row whose `last_check.awaiting_approval` is `true`, when every other row reports nothing outstanding.
3. The first row.

Whether a row reports nothing outstanding depends on its kind:

| `kind` | Reports nothing outstanding when |
|---|---|
| `ci` | `last_check.status` is `passing` |
| `bot-review` | `last_check` holds no actionable comment or has `handled` |
| `merge-conflict` | `last_check.mergeable` is `true` |
| `merge`, `merge-completion`, `label-review`, `label-fix` | Always |

A client that needs the rest of the issue's data finds the deciding row by `issue_id` in the list `status` names, and in `pending_reactions` also by `kind` equal to `reaction_kind`.

| Field | Description |
|---|---|
| `issue_id`, `issue_identifier` | The tracker's internal issue ID and the human-readable key. Always present. |
| `display_identifier`, `issue_title`, `issue_url` | The qualified form of the key, the tracker's title, and the tracker's web link. Each omitted when the deciding row holds none. |
| `status` | The list the entry comes from, by the precedence above. Always present. |
| `rule_name`, `agent_kind`, `configured_model` | The dispatch rule, the agent kind, and the configured model of the deciding row. Each omitted when that row holds none. |
| `stage_position` | Always present. `null` when the deciding row serves `null`. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `dispatched_at` | Always present. `null` when the deciding row serves `null`. See [dispatch time and stage position](#dispatch-time-and-stage-position). |
| `reaction_kind` | The `kind` of the deciding row. Present exactly when `status` is `"pending_reactions"`, and omitted on every other entry. |
| `status_text`, `status_text_full` | The deciding row's [status sentences](#status-sentences), equal to the pair `GET /api/v1/{identifier}` serves for the issue. Always present. |
| `pr_loop` | Object or `null`. What each configured pull request reaction recorded in the entry's pass; see [pull request reaction history](#pull-request-reaction-history). Always present, and `null` when Sortie could not read reaction activity. |

The entries are ordered by the issue's place, then `issue_identifier`, then `issue_id`, each compared byte by byte. An issue's place is the earliest `dispatched_at` its rows carry when the issue enters the lists. An issue none of whose rows is dated is placed before every dated issue.

The place does not change when the issue moves from one list to another, when a new pass begins while the issue is listed, or when a `dispatched_at` of `null` becomes a time. An issue that no list held and that then returns takes a new place. The order can therefore differ from the order of the entries' `dispatched_at` values.

Sortie keeps the places in memory and serves them nowhere. A restart discards them, and each issue then takes its place from the earliest `dispatched_at` of its restored rows. A client that filters the list keeps the served order.

#### `held[]` entries

Eligible issues in an active state that the latest dispatch pass held back instead of dispatching. A dispatch pass is one run of the dispatch loop of a poll tick. The list is always present, `[]` when the pass held nothing, and in [dispatch order](/reference/state-machine/#dispatch-order), the order in which the pass went through the issues, whatever holds each one. `counts.held` equals its length.

An issue is listed here only when no other list shows it: not while it is running, scheduled for a retry, held by a budget, parked, waiting on a pending reaction, or between stages. An issue between stages serves its hold on its `between_stages[]` entry.

A held issue is not an active issue, so it is not an `active[]` entry and adds nothing to `counts.attention` or `attention[]`. The spend ceiling keeps its own `spend_ceiling_reached` attention items. [`GET /api/v1/{identifier}`](#get-apiv1identifier-issue-detail) serves a hold only as the `hold` of a `between_stages` entry: for an issue that only this list holds, it answers from run history, or `404` when the issue has none.

Sortie keeps the list in memory only. It is empty until a poll tick has run the dispatch loop and after a restart. A tick that ends before the loop, because its dispatch preflight or its candidate fetch failed, leaves the previous list in place.

| Field | Description |
|---|---|
| `issue_id`, `issue_identifier` | The tracker's internal issue ID and the human-readable key. Always present. |
| `display_identifier`, `issue_title`, `issue_url`, `issue_type`, `state` | The qualified form of the key, the title, the tracker link, the issue type, and the tracker state, as the pass read the issue. Each omitted when empty. Masked like the running row's `issue_title`. |
| `issue_labels` | The issue's labels as the pass read them. Always present; `[]` when the issue has none. Masked like the running row's. |
| `hold` | The [hold object](#hold-object). Always present. |
| `status_text`, `status_text_full` | The row's [status sentences](#status-sentences). `status_text` equals `hold.reason_text`. Always present. |

#### Hold object

The `hold` of a `held[]` entry and of a `between_stages[]` entry has these members.

| Field | Description |
|---|---|
| `reason` | Why the pass held the issue; one of the values below. A client that meets a value it does not know shows `reason_text` and `release_text`. |
| `held_since` | When a dispatch pass first held the issue, in UTC. Never `null`. It does not change while later passes keep the issue held, whatever their reasons, nor across a tick that ends before the loop. It is new when a pass that runs the loop does not hold the issue and a later pass does, and after a restart. |
| `blockers` | Non-null exactly for `blocked_by`: every blocker whose state is empty or not terminal, in the order the tracker returned them. Each has `issue_id`, `issue_identifier`, `display_identifier` (omitted when empty), and `state` (omitted when the tracker returned none; masked). |
| `slot` | Non-null exactly for `agent_slots_full`. `scope` is `global` or `state`. `state` is the issue's tracker state as the pass read it, present exactly for scope `state`, and masked. `used` is the number of sessions running against the limit, and `limit` is the limit. `used` can be lower than `limit` while a retry [keeps a slot](/reference/state-machine/#slots-kept-for-retries). `ahead` is the number of `held` entries that stand before the issue, whatever they wait for; on a `between_stages[]` entry, the number the pass went through before it. It counts neither retries nor `active` issues, so one of those can start first. |
| `resets_at` | Non-null exactly for the spend reasons and `usage_limit`: when the holding window or usage limit resets, in UTC. |
| `agent_kind` | Present exactly for `usage_limit`: the agent kind whose new sessions the hold stops. |
| `model_only` | Present and `true` for a `usage_limit` hold that stops the agent kind on one configured model alone. Absent when the hold stops every model of the kind. |
| `model` | The configured model a `model_only` hold stops. Absent for a hold on every model and for the runtime's default model. |
| `reason_text` | A short sentence that says why. It ends without a period. |
| `release_text` | One sentence that says what releases the hold, ending with a period. Empty for `agent_slots_full`, `ssh_hosts_full`, and `earlier_issue_unread`, where `reason_text` says it all; draw no line for an empty value. |

| `reason` | The pass held the issue because |
|---|---|
| `blocked_by` | A blocker has a non-terminal state or none. |
| `blockers_unresolved` | Reading the blockers failed, or an earlier failure ended blocker reads for the pass. |
| `blockers_not_read` | The pass had no [blocker read](/reference/state-machine/#blocker-resolution) left for the issue, or the current round already passes it over. |
| `blockers_incomplete` | The tracker declared the blocker list incomplete. |
| `earlier_issue_unread` | An issue ahead of this one has not had its blockers read. |
| `agent_slots_full` | The global agent slot limit, `agent.max_concurrent_agents`, or the limit of the issue's state, `agent.max_concurrent_agents_by_state`, is taken by running sessions and kept slots. |
| `ssh_hosts_full` | No SSH host has room under its per-host limit beyond the kept slots. |
| `daily_spend_ceiling`, `weekly_spend_ceiling`, `monthly_spend_ceiling` | A spend window holds dispatch. |
| `stage_hop_unconfirmed` | The read that should confirm the issue's stage move failed or did not show the hop's stage label. |
| `usage_limit` | The agent provider refused a session because the account's usage limit is reached, and Sortie starts no session of the issue's agent kind (on that model alone, for a hold with `model_only`) until it resets. A dispatch from a poll tick stays held for one poll interval past `resets_at`, so the hold can still be listed with a `resets_at` in the past. The refused issue's own retry fires at the reset. |
| `park_comments_unread` | A person released the issue's park, and the read of the comments the next run receives failed, or the read of the record of comments Sortie posted failed. The next poll reads them again. |

A hold has one reason. While a spend window holds, an issue that a full capacity limit stops shows the spend reason, because a freed slot or host would not dispatch it. When a full global slot limit or no free SSH host stops the pass, the pass reads no blockers for the issues it has not reached, so an issue that also has an open blocker shows the capacity reason. A per-state slot limit that is full holds only the issues of that state, and the pass reads no blockers for them either.

#### `attention[]` entries

Things that need a person. Sortie derives the list on each request from the rows above, the `health` block, and the state of the TLS certificate, and stores it nowhere, so an item exists exactly while its cause holds and disappears on the first request after the cause clears. The list is always present, `[]` when nothing needs a person, and `counts.attention` is the number of items whose `acknowledged_at` is `null`.

A person can [acknowledge an item](#post-apiv1attentionidacknowledge-acknowledge-an-attention-item) to record that it was seen. The item stays in the list, with `acknowledged_at` set, until its cause clears, and no longer counts. A client that shows the list needs no ordering, wording, or counting rules of its own: the order, the sentences, and the action come with each item.

| Field | Description |
|---|---|
| `id` | 32 lowercase hexadecimal characters. It stays the same while the cause holds, across requests and across a restart, and a recurrence of the cause gets a new one. Sortie stores an acknowledgement under it, and the acknowledge endpoint takes it in the path. See [item IDs](#attention-item-ids). |
| `kind` | What the item is about; see the table below. |
| `severity` | `critical` marks a cause under which poll ticks dispatch nothing for any issue. `warning` marks a cause about one issue, or a cause about the process that leaves dispatch running. The severity belongs to the kind and does not grow with age. |
| `since` | When the cause began, in UTC. `null` only for a park whose stored time cannot be read. |
| `acknowledged_at` | When a person first acknowledged the item, in UTC. `null` while nobody has. Always present. |
| `issue_id`, `issue_identifier` | The tracker-internal issue ID and the human-readable key, copied from the source row. Absent on an item about the process. |
| `display_identifier`, `issue_title`, `issue_url` | Copied from the source row as that row serves them. Each omitted when empty, and absent on an item about the process. |
| `group_text` | The heading of the item's kind, for a client that groups items. It equals `reason_text` without the pull request number, such as `CI escalated`. Always present. |
| `reason_text` | A short phrase that says what needs a person. It ends without a period. |
| `why_text` | One sentence that says why it needs a person. |
| `clears_text` | One sentence that says what clears the item. |
| `action` | The one action a client should offer. `kind` is `open_issue`, `open_pull_request`, or `acknowledge`. `url` is present exactly for `open_issue` (the issue's link) and `open_pull_request` (the pull request's link). `acknowledge` is the action of an item with nothing to open. Any current item can be acknowledged, whatever its `action.kind`. |
| `evidence` | The facts behind the item; members below. Always present, and `{}` when the kind carries none. |

`kind` values, with the cause that raises each:

| `kind` | Cause | `since` | `severity` | `action.kind` |
|---|---|---|---|---|
| `parked` | A row of `parked`. | `parked_at`, cut to whole seconds | `warning` | `open_issue`; `acknowledge` when the row has no `issue_url` |
| `budget_held` | A row of `budget_exhausted`. | `exhausted_at` | `warning` | `acknowledge` |
| `reaction_escalated` | A row of `pending_reactions` whose `escalated_at` is non-null, whatever its kind. | `escalated_at` | `warning` | For `merge-completion`: `open_issue`, else `acknowledge`. For every other kind: `open_pull_request`, else `open_issue`, else `acknowledge`. |
| `spend_ceiling_reached` | A `spend_ceiling` window whose `holds_dispatch` is `true`; one item per holding window. | When the hold began, as the first poll tick or retry check that found it; a restart resets it | `critical` | `acknowledge` |
| `workflow_reload_failed` | `health.workflow.consecutive_failures` above `0`. | `health.workflow.failing_since` | `critical` | `acknowledge` |
| `preflight_failed` | `health.preflight.consecutive_failures` above `0`, unless the latest failed preflight failed because the workflow file did not load. | `health.preflight.failing_since` | `critical` | `acknowledge` |
| `tls_certificate` | With `server.tls`, the certificate Sortie serves expires soon or has expired, or the certificate and key files cannot be loaded. At most one item. | For `expiring`, the end of the certificate minus 30 days or a fifth of its lifetime, whichever is shorter. For `load_failed`, when loading began to fail. | `warning` | `acknowledge` |

A preflight that fails because the workflow file did not load yields no `preflight_failed` item, because the `workflow_reload_failed` item already names the cause. A `preflight_failed` item's `since` is when the preflight began failing, which can be earlier than the item's first appearance when the failing streak began on a workflow load. The `workflow_reload_failed` and `preflight_failed` items are absent from a response that carries no `health` block.

A `reaction_escalated` item for a row rebuilt after a restart carries `open_issue` until a check reads the pull request's link, and then `open_pull_request`.

`evidence` members. A member is present exactly on the kinds named and absent on every other:

| Member | Kind | Value |
|---|---|---|
| `reason` | `parked`, `budget_held`, `spend_ceiling_reached`, `tls_certificate`, and a `reaction_escalated` item that the end of a handoff hold raised | For that `reaction_escalated` item, the [reason the hold ended](/reference/reactions/#how-a-handoff-hold-ends). For `tls_certificate`, `expiring` once the certificate nears its end, whether or not the files load, and `load_failed` when they do not load before that. Otherwise the row's `reason`: `agent_blocked`, `handoff_absence`, `turn_token_limit`, `agent_refused`, `input_required`, or `outcome_unknown`; `session_budget`, `token_budget`, or `money_budget`. For `spend_ceiling_reached`, `daily_spend_ceiling`, `weekly_spend_ceiling`, or `monthly_spend_ceiling`. |
| `label` | `parked` | The row's `label`. |
| `used_sessions`, `budget_sessions` | `budget_held` with `session_budget` | The row's values. |
| `used_tokens`, `used_tokens_complete`, `budget_tokens` | `budget_held` with `token_budget` | The row's `used_tokens` (omitted when the row's is `null`) and `budget_tokens`. `used_tokens_complete` is `false` exactly when `used_tokens` is a lower bound. |
| `used_usd`, `used_usd_complete`, `budget_usd` | `budget_held` with `money_budget`, `spend_ceiling_reached` | For `money_budget`, the row's `used_usd` (omitted when the row's is `null`), `used_usd_complete`, and `budget_usd`. For `spend_ceiling_reached`, the window's values from `spend_ceiling`, always present. `used_usd_complete` is `false` exactly when `used_usd` is a lower bound. |
| `resets_at` | `spend_ceiling_reached` | The window's `resets_at`. |
| `reaction_kind`, `pull_request`, `escalation_trigger` | `reaction_escalated` | The row's `kind`, `pull_request`, and `escalation_trigger`, in the shapes the row serves. |
| `config_key` | `reaction_escalated`, `spend_ceiling_reached` | For `reaction_escalated`, the row's `config_key`. For `spend_ceiling_reached`, `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd`, the setting that raises the ceiling. |
| `used_attempts`, `max_attempts` | `reaction_escalated` | The row's values, each omitted when `null`. |
| `last_check` | `reaction_escalated` | The row's `last_check`, omitted when `null`. |
| `file` | `workflow_reload_failed` | `health.workflow.file`. |
| `error` | `workflow_reload_failed`, `preflight_failed`, `tls_certificate` | For a failed check, its `error`, as `health` serves it. For `tls_certificate`, why the files do not load, without their paths, and omitted while they load. |

`reason_text`, `why_text`, and `clears_text` are English sentences that Sortie takes from the same table of wording as the [status sentences](#status-sentences), one template per park reason, per budget reason, per check, per certificate state, and per kind of escalating reaction.

They follow the same rules: each states only a fact Sortie records, is masked like `issue_title`, and carries no clock time or date. It carries no cost either, except that the `why_text` of a `money_budget` hold states the issue's estimated cost against its ceiling, and the `why_text` of a spend ceiling item states the window's estimated cost against its ceiling, each prefixed `at least` when the cost is a lower bound. A part that cannot be rendered reads `Status not available`, and the item stays, so the list and its count never drop a cause. The `reason_text` of each kind:

| `kind` | `reason_text` |
|---|---|
| `parked` | `Parked: the agent needs a person` for `agent_blocked`; `Parked: no evidence of work` for `handoff_absence`; `Parked: model token limit reached` for `turn_token_limit`; `Parked: the agent declined` for `agent_refused`; `Parked: the agent asked for input` for `input_required`; `Parked: unreadable run outcome` for `outcome_unknown`. |
| `budget_held` | `Money budget reached` for `money_budget`; `Token budget reached` for `token_budget`; `Session budget reached` for `session_budget`. |
| `reaction_escalated` | `CI escalated on #<number>`, `Review comments escalated on #<number>`, `Bot review escalated on #<number>`, `Merge conflict escalated on #<number>`, `Auto-merge escalated on #<number>`, or `Merge completion escalated on #<number>`, by reaction kind. `Handed off without passed checks` for a `ci` item that the end of a handoff hold raised. Its `why_text` says how the checks stood. |
| `workflow_reload_failed` | `<file> failed to load`. |
| `spend_ceiling_reached` | `Daily spend ceiling reached`, `Weekly spend ceiling reached`, or `Monthly spend ceiling reached`, by window. |
| `preflight_failed` | `Dispatch preflight failed`. |
| `tls_certificate` | `TLS certificate expires soon` or, after its end, `TLS certificate has expired` for `expiring`; `TLS certificate cannot be loaded` for `load_failed`. |

What clears each cause is the source's own rule, and `clears_text` words it. A park lifts when a person removes its label after Sortie has seen it there, or moves the issue to another tracker state. A hold leaves the set when a poll tick finds the issue no longer at a ceiling or among the candidates, for example after the ceiling is raised or removed. A held issue with a `ci`, `review`, `bot-review`, or `merge-conflict` reaction that does not wait as `issue_state` keeps its hold after it leaves the candidates, for as long as it stays at the ceiling.

A reaction escalation ends on the facts under [standing escalations](/reference/reactions/#standing-escalations). A reload failure ends with the next load that succeeds, and a preflight failure with the next preflight that passes. A certificate item clears when Sortie loads a renewed certificate or, for `load_failed`, when both files load.

Items are ordered by `severity` (`critical` before `warning`), then by `since` (`null` first, then ascending), then by `id` ascending. The order is total, so the same state serves the same list.

##### Attention item IDs

`id` is the lowercase hexadecimal form of the first 16 bytes of the SHA-256 hash of the JSON array `[kind, part, ...]`, written without whitespace. The parts depend on the kind, with times in UTC:

| `kind` | Parts |
|---|---|
| `parked` | The issue ID; the park time cut to whole seconds in RFC 3339, or `""` when the stored time cannot be read. |
| `budget_held` | The issue ID; the `reason`; the ceiling the reason names as a decimal number, `budget_usd` for `money_budget`, `budget_tokens` for `token_budget`, and `budget_sessions` for `session_budget`. |
| `reaction_escalated` | The issue ID; the row's `kind`; `escalated_at` in RFC 3339 with nanoseconds, trailing zeros dropped. |
| `workflow_reload_failed` | `failing_since` in RFC 3339 with nanoseconds, trailing zeros dropped. |
| `preflight_failed` | `failing_since` in RFC 3339 with nanoseconds, trailing zeros dropped. |
| `spend_ceiling_reached` | The window, `daily`, `weekly`, or `monthly`; the window's start in RFC 3339 UTC; the ceiling as a decimal number. |
| `tls_certificate` | The `reason`; `since` in RFC 3339 with nanoseconds, trailing zeros dropped; for `expiring` while the files do not load, also when loading began to fail, in the same form. |

- A park keeps its `id` and `since` across a restart, because Sortie stores the park at whole-second precision.
- A hold, a spend ceiling hold included, keeps its `id` across a restart, but its `since` becomes the first poll tick after the restart, because Sortie keeps the moment a hold began in memory only.
- A reaction escalation keeps its `id` and `since` across a restart, because the restored escalation carries its stored time.
- A reload or preflight failure cannot span a restart, because startup exits when the first load or the startup preflight fails.
- A `tls_certificate` item keeps its `id` across a restart while its `reason` is `expiring` and the files load. A `load_failed` item gets a new one.

A recurrence changes a part, so an acknowledgement, which Sortie keeps under `id`, never hides a new cause: a new park has a new time, a hold reached again after a raise or under an edited ceiling has a new ceiling, a spend ceiling reached in a new window has a new window start, a different budget reason is a new reason, an escalation that ended and began again has a new time, and a failure after a pass has a new `failing_since`.

Sortie stores an acknowledgement, so it survives a restart for as long as the item exists. A poll tick that has read the candidate issues from the tracker deletes the acknowledgement of every item that no longer exists. A tick whose candidate read fails deletes none.

#### Pull request reaction history

`pr_loop` says what each configured pull request reaction recorded in one pass of an issue, so a client can show a reaction that is no longer pending, or never was. The pass is the issue's work under one `chain_id`. `pr_loop` is on each `active` entry, on `GET /api/v1/{identifier}`, and on each run of `GET /api/v1/runs`.

- On an `active` entry, and on the per-issue response of an issue that is live, it is the pass of the row that `status` names. For `handoff_held` that is the issue's `ci` row. For `pending_reactions` that is the first row whose `escalated_at` is not `null`, else the first row.
- On the per-issue response of an issue that only run history knows, it is the pass of the issue's newest run.
- On a run of `GET /api/v1/runs`, it is the pass the run's own `chain_id` names.

The value is an object with one member for each key of `config.reactions`, named as in `WORKFLOW.md`, and `{}` when `config.reactions` is empty. The `label_commands` member covers the review and fix label commands together. Each member holds two keys:

| Field | Description |
|---|---|
| `result` | `escalated` when a kind of the reaction began an escalation in the pass, one that has since ended included. Otherwise `acted` when Sortie applied a triage verdict, merged the pull request, moved the issue after the merge, or scheduled a run for the reaction in the pass. Otherwise `quiet` when Sortie watched the pull request for the reaction and had nothing to act on. Otherwise `unrecorded`. |
| `continuations` | The runs Sortie scheduled for the reaction in the pass, `0` when none. A run that a budget hold kept from starting still counts, although `used_attempts` of the pending reaction gives that try back. |

`unrecorded` means Sortie has no record, which differs from `quiet`, where Sortie watched and found nothing to act on. Every member reads `unrecorded` for a pass with no `chain_id` or no `dispatched_at`, and for a pass that began before Sortie recorded reaction activity.

`pr_loop` is `null` when the server holds no run history or no workflow shape. The runs inside the groups of `GET /api/v1/runs/issues` and inside `history.runs` always serve `null`. When the read of reaction activity fails, `GET /api/v1/state` answers `200` with a `null` `pr_loop` on every entry, and `GET /api/v1/{identifier}` and `GET /api/v1/runs` answer `503` with `history_unavailable`.

#### Status sentences

Every row of `running`, `retrying`, `budget_exhausted`, `parked`, `handoff_holds`, `pending_reactions`, `between_stages`, and `held` carries a pair of sentences that say in plain English what the issue is doing, what it waits on, or how it ended. Every entry of [`active`](#field-notes) carries the pair of its deciding row. The `poll` check of [`health`](#field-notes) carries one further sentence, `summary_text`, that follows the rules below. The per-issue response of [`GET /api/v1/{identifier}`](#get-apiv1identifier-issue-detail) carries the same pair on its rows and once for the issue, and every [`issue_outcome`](#issue-outcome) carries a pair too.

| Field | Description |
|---|---|
| `status_text` | The short sentence, for a row or a lane. It ends without a period. |
| `status_text_full` | The long sentence, for an issue page. It ends with a period. |

- Both keys are always present and never empty. A sentence that cannot be rendered reads `Status not available`, and Sortie logs the failure.
- Sentences are English and are not translated.
- A sentence does not repeat what the response around it already shows. `status_text_full`, a [next outcome](#next-outcomes), and an attention item's `why_text` and `clears_text` never name the issue key: they say "the issue" or leave it implied. Only an operator action's `outcome_text`, which a client shows on its own, names the issue.
- Sortie renders a sentence on each request from the snapshot, the `config` this response serves, and run history. It stores none.
- A relative time such as `in 55s` is measured from the time the snapshot was generated, which `generated_at` serves on `GET /api/v1/state`. A sentence carries no clock time or date, and no cost.
- A figure Sortie does not have reads as `not measured`, never as `0`, and a token figure that is only a lower bound reads as `at least`.
- A running row names its stage only when its `stage_position` is not `null`.
- A sentence is masked like `issue_title`, so a value Sortie knows to be a secret reads `[redacted]`.
- A retry sentence that quotes the error of the run before it quotes the plain sentence the retry's `error` serves, not the stored text.
- The sentences are for display. Every field a sentence is built from stays in the response, so a client that needs data reads those fields and does not parse the text.

#### Dispatch time and stage position

`dispatched_at` is when Sortie dispatched the first run of the issue's current pass. `stage_position` is where the entry's rule stands on its [stage chain](/reference/workflow-config/#stage-chains). Entries of `running`, `retrying`, `budget_exhausted`, `parked`, `pending_reactions`, `between_stages`, and `active` always carry both keys, `null` when there is no value. Entries of `handoff_holds` and `held` carry neither. An issue with a held handoff has them on its `active` entry.

A pass is the runs of one issue that share a `chain_id`, in a workflow without stage chains too. `dispatched_at` keeps its value for the whole pass, while the `started_at` of a running row is the start of the session in flight.

| Event | Pass |
|---|---|
| A poll tick dispatches the issue | A new pass, unless the rule is the target of the issue's latest [stage hop](/reference/state-machine/#stage-hop). That run continues the pass of the hop. |
| A retry or a reaction continuation, such as a CI fix, starts | The same pass. A retry that is [routed again](/reference/workflow-config/#freeze-and-reload) to another rule follows the row for a poll tick. |
| Sortie restarts | Stored retries, hops, and parks keep their pass. A session that was running gets no retry, so the next dispatch of its issue follows the row for a poll tick. |

`dispatched_at` is `null` when Sortie cannot date the pass: for a park that follows no run, for a budget-exhausted entry without a [dispatch context](#dispatch-context-of-a-hold), and for some entries whose pass began under an earlier release.

`stage_position` is `null` when the entry has no rule or its rule is on no stage chain, so on every entry of a workflow without stage chains. Otherwise it is an object:

| Field | Description |
|---|---|
| `chain` | The rule names of the chain in `next` order, as in `config.dispatch.chains`. |
| `current` | The entry's `rule_name`. On the first rule of a chain, `stage_position` is an object although `stage_lineage` is `null`. |
| `hop_count` | The issue's consecutive automatic hops. `0` when the issue has no hop record. |
| `hop_ceiling` | The limit on consecutive hops, as in `config.dispatch.hop_ceiling`. |

When several chains hold the rule, `chain` is the first one that lists the previous rule directly before it, or else the first one that holds the rule. The previous rule is `stage_lineage.previous`. Parked and pending-reaction entries carry no `stage_lineage` and take it from the run they follow, and a between-stages entry from its `source_rule`.

`chain` and `hop_ceiling` follow the configuration as of the latest poll tick, so they can differ from `config` until the first tick after a reload. `rule_name` and `stage_lineage` stay as they were when the dispatch was selected, also when a reload takes the rule off every chain and `stage_position` becomes `null`.

#### `agent_totals`

Totals over all sessions since Sortie's database was created. A restart keeps them. `seconds_running` includes the elapsed time of running sessions. The five token counts leave out each session whose agent has reported no token usage. These fields count those sessions:

| Field | Description |
|---|---|
| `unmeasured_sessions` | Ended sessions whose token usage was never recorded. |
| `running_unreported` | Running sessions that wait for their first token figure. |
| `running_non_reporting` | Running sessions without a figure that Sortie no longer waits for. |

A running session without a figure is in one of the last two counts. It is in `running_non_reporting` when its `usage_arrival` is `"none"` or `""`, and otherwise once its first turn has started (`"incremental"`) or ended (`"turn_end"`). A figure that arrives takes it out of both.

An upgrade fills `unmeasured_sessions` from run history. Runs recorded before Sortie told measured and unmeasured runs apart are not in it, even when they reported nothing.

#### Cost of running sessions

| Field | Description |
|---|---|
| `active_estimated_cost_usd` | The estimated cost of the running sessions so far, in US dollars. Omitted when no rate source is available and when no running session is priced. |
| `cost_unpriced_running` | The number of `running` entries whose `cost_status` is `"unpriced"`, which the estimate leaves out. `0` when there are none. Omitted when no rate source is available. |

The estimate is the sum of `estimated_cost_usd` over the `running` entries whose `cost_status` is `"estimated"` or `"partial"`, so a session with no token figure yet is not in it. It uses the rates in force, [`token_rates`](/reference/workflow-config/#token_rates) entries over the [price table](/reference/workflow-config/#price_table), and for a model that no rate prices the US-dollar amount the agent reported. It is not the provider's billing data.

A rate source is available while a price table is in force, which is the default, or while `token_rates` holds an entry. Without one, a `running` entry can still have a cost from an amount its agent reported.

#### `spend_ceiling`

The spend of the whole instance against its ceilings, as of the latest poll tick or retry check. The key is omitted while none of the settings below is above `0`, and after a start, or a reload that sets the first ceiling, until the next of these checks. A member is `null` while its own setting is `0`.

| Member | Setting | Window, in UTC |
|---|---|---|
| `daily` | `agent.max_daily_cost_usd` | The current calendar day |
| `weekly` | `agent.max_weekly_cost_usd` | The current week, from Monday 00:00 |
| `monthly` | `agent.max_monthly_cost_usd` | The current calendar month |

Each member that is not `null` holds:

| Field | Description |
|---|---|
| `budget_usd` | The ceiling, in US dollars. |
| `used_usd` | The cost recorded with every run that ended in the window, plus the estimated cost so far of the sessions running now. |
| `used_usd_complete` | `false` when `used_usd` leaves spend out: a run was not fully priced or measured, or Sortie could not read the spend of a new window, which then shows `0`. |
| `holds_dispatch` | `true` while the spend has reached `budget_usd`. Sortie then starts no new agent session, and due retries wait. |
| `resets_at` | The end of the window: the next 00:00 UTC, the next Monday 00:00 UTC, or 00:00 UTC on the 1st of the next month. |

A running session that has not reported usage yet is not in `used_usd` and does not by itself make `used_usd_complete` `false`. Dispatch stays held until every window with `holds_dispatch` `true` has cleared. See [how to control agent costs](/guides/control-costs/#cap-what-the-whole-instance-spends).

#### `rate_limits`

The usage limits that agents report for the plan or account they run on, keyed by agent kind. A kind appears once it has reported a limit since Sortie started. Sortie keeps the limits in memory, so the object is `{}` after a restart. Each member holds:

| Field | Description |
|---|---|
| `reported_at` | When the kind last reported any limit, in UTC. A limit that has since reset counts too. |
| `windows` | The limits that have not reset, shortest first, those without a stated length last, then by `label`. `[]` when every reported limit has reset. |

Each element of `windows` holds the members below. A figure the agent did not report is `null`, never `0`.

| Field | Description |
|---|---|
| `label` | A display name that Sortie writes, such as `5-hour limit`, `Weekly Opus limit`, or `Monthly premium request limit`. |
| `used_percent` | The share of the limit used. It can exceed `100`. When the agent reports an amount and no share, Sortie derives it from `amount`. |
| `status` | `"allowed"` under the limit, `"warning"` near it, `"exhausted"` once it is used up until it resets. `null` when the agent reports none. |
| `resets_at` | When the limit resets, in UTC. `null` when the agent reports no time. |
| `reported_at` | When the agent reported this limit, in UTC. |
| `amount` | The use in the vendor's own unit, never converted: `used`, `limit`, and `unit`, a plural such as `credits`. `null` when the agent reports no amount. |

What an agent reports is on its reference page: [Claude Code](/reference/adapter-claude-code/#usage-limits), [Codex](/reference/adapter-codex/#usage-limits), or the [Agent Client Protocol](/reference/adapter-agent-client-protocol/#usage-limits) kind with the agents it runs.

#### `config`

The workflow configuration in effect: its stages, dispatch rules, and reactions, among others. Only this route serves it.

A member reports the `WORKFLOW.md` key of the same name, unless its description says that Sortie derives it. A setting that imposes no ceiling is `null`, never `0`. An optional string is omitted when unset. A list is `[]` when empty, except under `match`, where an empty key is omitted.

`config` holds no credential and none of these: the tracker endpoint and query filter, agent commands and settings blocks, hooks, workspace and database paths, and notification destinations. The strings it does hold, such as state names, labels, SSH host names, and bot usernames, are not masked.

Most members follow the last successful load of `WORKFLOW.md`. A reload that fails leaves them as they were. These members follow other rules:

| Member | Changes |
|---|---|
| `tracker.kind`, `tracker.project`, `tracker.project_url` | At a restart. |
| `reactions` | At a restart, which adds and removes members too. In `ci_failure`, `max_retries` and the escalation members follow a reload. |
| `token_rates` | At the first poll tick after a reload. An entry that the reload gives an invalid value keeps all its previous rates. |

#### `config`: tracker and polling

| Field | Description |
|---|---|
| `tracker.kind` | The tracker kind. |
| `tracker.project` | The project after environment resolution, in the [form of the tracker](/reference/workflow-config/#tracker): a Jira project key, `owner/repo`, a GitLab path or numeric ID, or a Linear team key. |
| `tracker.project_url` | The web page of the project, derived for the `github`, `gitea`, `gitlab`, `linear`, and `jira` trackers. It never holds credentials, a query, or a fragment. |
| `tracker.active_states`, `tracker.terminal_states` | The lists as written. |
| `tracker.in_progress_state` | The state Sortie writes at dispatch. |
| `tracker.handoff_state` | The state Sortie writes after a successful run. |
| `tracker.no_change_state` | The state Sortie writes after a successful run whose agent declared that nothing needed changing. |
| `polling.interval_ms` | The poll interval, in milliseconds. |

`tracker.project_url` is omitted when the tracker has no web page, as the `file` tracker, and when Sortie has no absolute `http` or `https` address for it.

#### `config`: agent and worker

| Field | Description |
|---|---|
| `agent.kind` | The workflow-wide agent kind, for issues that no dispatch rule and no `dispatch.default` selects. |
| `agent.usage_arrival` | When sessions of `agent.kind` report token usage: `"incremental"`, `"turn_end"`, or `"none"`. Derived from the kind; SSH hosts do not change it. |
| `agent.max_turns` | The most turns a session runs. `1` when the setting is negative, and the default, `20`, when it is `0` or absent. |
| `agent.stall_timeout_ms` | The stall timeout, in milliseconds. `null` when stall detection is off. |
| `agent.max_retry_backoff_ms` | The cap on retry backoff, in milliseconds. |
| `agent.max_sessions`, `agent.max_tokens`, `agent.max_cost_usd` | The per-issue budgets. `null` when the key is `0`, which means no limit. |
| `agent.max_concurrent_agents` | The global concurrency cap. |
| `agent.max_concurrent_agents_by_state` | The caps per state, keyed by lowercase state name. States with a cap of `0` or less are left out. `{}` when there are none. |
| `worker.ssh_hosts` | The SSH hosts in the order written, each once. `[]` when sessions run on the machine that runs Sortie. |
| `worker.max_concurrent_agents_per_host` | The cap per SSH host. `null` when no SSH host is configured or the cap is not positive. |

`usage_arrival` is `"none"` when sessions of the kind can carry no token figure and when the kind is not registered, where a running row reads `""`. See [usage reporting by agent kind](/reference/workflow-config/#usage-reporting-by-agent-kind).

After a reload, the `budget_sessions`, `budget_tokens`, and `budget_usd` of a running row follow these budgets from the next poll tick.

#### `config`: dispatch

| Field | Description |
|---|---|
| `dispatch.rules` | The [dispatch rules](/reference/workflow-config/#dispatch) in configuration order, which is the order match rules are tried. A rule selected by its stage label goes ahead of them. |
| `dispatch.default` | The `agent_kind` and `usage_arrival` of the `dispatch.default` block. `null` when the block names no agent and no template. |
| `dispatch.chains` | Derived: each [stage chain](/reference/workflow-config/#stage-chains), as rule names in `next` order. |
| `dispatch.max_consecutive_hops` | The value as written. `null` when the key is absent or has no value. |
| `dispatch.hop_ceiling` | Derived: the limit on consecutive automatic hops per issue. The written `max_consecutive_hops`, or else the larger of `10` and the hops in the longest chain. |

Each element of `dispatch.rules`:

| Field | Description |
|---|---|
| `name` | The rule's name. Omitted when it has none. |
| `selected_by` | Derived: `"stage"` for a rule with a `stage` label, `"catch_all"` for one with no or an empty `match` block, and `"match"` otherwise. |
| `stage` | The stage label as written. Present only when `selected_by` is `"stage"`. |
| `match` | The conditions of the rule. Present only when `selected_by` is `"match"`. |
| `next` | The rule that follows this one in a stage chain. Omitted when there is none. |
| `agent_kind` | Derived: the agent kind that a dispatch on the rule uses. |
| `usage_arrival` | `agent.usage_arrival` for the rule's `agent_kind`. The rule's settings block does not change it. |

`match` holds the keys the rule sets. `labels`, `issue_type`, `title`, `identifier`, and `assignee` are lists in the order written. A priority takes one of these forms:

| Priority in the rule | Member |
|---|---|
| `eq`, `lt`, `lte`, `gt`, or `gte` | `"priority": {"op": "lte", "value": 2}` |
| `in` | `"priority": {"op": "in", "values": [1, 2]}` |
| Names | `priority_names`, the names as written. `priority` is then absent. |

A catch-all rule takes every issue that no stage rule and no earlier match rule takes. While one is configured, neither `dispatch.default` nor the workflow-wide agent selects an issue.

A chain starts at a rule that carries `next` and that no `next` names, and it ends at a rule without `next`. The chains stand in the order of the rules that start them. Chains that share a tail list it in each.

A row with the `rule_name` `default` ran on `dispatch.default`, or on a rule of that name. A row without a `rule_name` ran on the workflow-wide agent, or on a rule without a name.

#### `config`: reactions

`reactions` has a member for each [reaction](/reference/reactions/) the process applies, keyed as in `WORKFLOW.md`. `{}` means that it applies none. After a reload that adds or removes a reaction, the member is missing or still present until the next restart.

| Field | Description |
|---|---|
| `ci_failure` | Present while the CI check runs, which needs a CI provider and a source control adapter. |
| `label_commands` | Present when the review or the fix command is configured. `review_label` and `fix_label` are each present while that command is, and both use `poll_interval_ms`. |
| `merge_conflicts.max_retries` | `0` escalates on the first detection. |
| `auto_merge.max_retries` | `null` when configured as `0`, which turns count-based escalation off. |
| `escalation` | In every reaction except `label_commands`: `"label"`, `"comment"`, or `"none"`. `"label"` when the block names no mode. |
| `escalation_label` | Present only when `escalation` is `"label"`. `needs-human` when the block names no label. |
| `triage` | `true` when a [triage command](/reference/reactions/#triage-command) runs before Sortie dispatches a fix. In `ci_failure`, `review_comments`, `bot_review`, and `merge_conflicts`. |

When a reload removes the `ci_failure` block, its `max_retries` reads `0` and its `escalation` `"none"` until the restart. Members not listed here report their [`reactions`](/reference/reactions/) setting.

#### `config`: token rates

`token_rates` has a member for each [`token_rates`](/reference/workflow-config/#token_rates) entry, keyed by agent kind or model name as written. It is `null` when there are no entries. The [price table](/reference/workflow-config/#price_table) can still price runs then.

| Field | Description |
|---|---|
| `input_per_mtok`, `output_per_mtok`, `cache_read_per_mtok`, `cache_write_per_mtok` | The configured rate. `null` when it is not set, or is invalid in an entry with no earlier rates. |
| `complete` | Derived: `true` when the entry prices on its own. A kind entry needs the input and output rates, a model entry all four. |
| `per_kind` | Derived: `true` when the key is a registered agent kind, so the entry prices every model of that kind alike. `false` for a model entry. |

A `null` rate does not mean that the tokens are free. In a kind entry, an unset cache rate takes the input rate. In a model entry, an unset rate comes from the price table that lists the model. `config` serves the `null`, not the rate that takes its place.

#### Rows that `config` no longer matches

A running, retry, or budget-exhausted row keeps the `rule_name` and `stage_lineage.previous` of its dispatch. A running or retry row keeps its `reaction_config_key`. `config` can therefore lack a rule or reaction that a row names:

- After a reload that renames or removes the rule.
- After a restart on an edited file, for a restored retry.
- Once `dispatch.default` is `null`, for a row whose `rule_name` is `default`.

Read such a row from its own fields.

#### `caller`, `sign_in_remedy`, and `exposure`

| Field | Description |
|---|---|
| `caller.role` | The role of this request. For an API token with a role of its own, the lower of that role and the role of its service account or user. |
| `caller.user_name` | The user's name, for a session or a personal token. `null` for a service account and for a caller without a credential. |
| `sign_in_remedy` | How to turn sign-in on from the machine that runs Sortie. `null` while sign-in is on. |
| `exposure` | An object under the conditions below, which mean that others may use Sortie without a credential. `null` otherwise. |
| `exposure.unlisted_hosts` | The unaccepted [host names](/reference/authentication/#host-names) under which Sortie has served a request without a credential since it started, at most 100, ascending. `[]` when there are none. |

`exposure` is an object while sign-in is off, Sortie serves callers without a credential, and at least one of these holds:

- Sortie listens beyond loopback.
- `server.allowed_hosts` or `server.public_url` holds a host name other than `localhost`.
- `unlisted_hosts` is not empty.

| `sign_in_remedy` | What turns sign-in on |
|---|---|
| `setup_link` | `sortie admin setup-link`, which prints a link that creates the first administrator. |
| `auth_on` | `sortie admin auth on`. An administrator exists. |
| `setup_file` | Setup with the token in the [setup file](/reference/authentication/#files-beside-the-database). `sortie admin` does not reach the running Sortie. |
| `stopped_setup_link` | `sortie admin setup-link` while Sortie is stopped. |
| `stopped_auth_on` | `sortie admin auth on` while Sortie is stopped. |

#### `version` and `started_at`

`version` is the Sortie version, as in `/readyz`. `started_at` is when the process started, in UTC.

#### `health`

The results of Sortie's own checks, such as a failed reload, a failed preflight, or a failing tracker. Each check has these fields:

| Field | Description |
|---|---|
| `status` | `fail` while `consecutive_failures` is above `0`, otherwise `pass`. A check that has not run yet reads `pass`. |
| `checked_at` | When the latest run ended, in UTC. `null` until the check has run. |
| `last_success_at` | When a run last passed, in UTC. `null` until one has. |
| `consecutive_failures` | The failed runs since `last_success_at`. `0` while the check passes. |
| `failing_since` | When the first of those runs ended, in UTC. `null` while the check passes. |
| `error` | The text of the latest failure, masked, with the workflow file's path cut to its base name. Absent while the check passes. |

| Check | What it reports |
|---|---|
| `database` | A ping of the database, once per poll tick. |
| `preflight` | The dispatch preflight of each poll tick. The preflight at startup is not recorded. |
| `workflow` | Each load of the workflow file, by the file watcher and by the reload that every poll tick makes before its preflight. |
| `poll` | Each poll tick, started by the timer or by `POST /api/v1/refresh`. |
| `scm` | The latest read from the pull request provider for [reactions](/reference/reactions/). `null` when no reaction uses a source control provider. |

**`preflight`.** `error` starts with `dispatch preflight failed:` and joins every failure found. Warnings neither fail the check nor appear in it.

**`workflow`.** `last_success_at` is the load that `config` serves, and `failing_since` the first failed load after it, normally the edit that broke the file. `file` is the base name of the workflow file, such as `WORKFLOW.md`.

**`scm`.** The reads are of reviews, review comments, the review decision, CI status, mergeability, label events, and the token scope for auto-merge. They cover all pull requests, so a failed read for one can be followed by a passing read for another. Writes, such as a merge, do not count. `provider` is the provider kind, such as `github`.

`poll` has these fields of its own:

| Field | Description |
|---|---|
| `outcome` | `succeeded`, `tracker_failed` when the read of candidate issues failed, or `preflight_failed` when the tick ended before that read. Omitted before the first poll. |
| `next_poll_at` | When the poll timer fires next, in UTC. At or before `generated_at`, a poll is due or running. A refresh does not move it. `null` during shutdown. |
| `summary_text` | The check in one English [status sentence](#status-sentences), without the error text. Always present. |

The `error` of `poll` is the latest failed read of candidate issues since the last successful poll. It can therefore stand beside the outcome `preflight_failed`, and it is absent when only preflights have failed.

Before the first poll, `summary_text` reads `Sortie has not polled the tracker yet.`, and while the check passes, `The latest poll read the tracker without an error.` While it fails, it says whether the latest poll stopped at the preflight or could not read the tracker, how many polls in a row failed when more than one did, and how long ago the last successful one was, or that none has succeeded since Sortie started.

#### A workflow file that fails to load

The previous configuration stays in effect, but poll ticks dispatch nothing until the file loads. A waiting retry that comes due can still start a session. `health.workflow` and `health.preflight` fail, the latter with `workflow file cannot be loaded:` in its `error`, and the `outcome` of `health.poll` is `preflight_failed`.

`/readyz` answers `503` for the failed preflight. Its `workflow` check has another meaning than `health.workflow` and still passes, because the file has loaded once since the start.

### Freshness

`GET /api/v1/state`, `GET /api/v1/runs/issues`, and `GET /api/v1/{identifier}` answer at once from the state as of the latest change Sortie applied, and none of them waits on a poll tick. While a tick waits on a call to the tracker, the source-control host, or the database, the answer holds the state as of the change before the tick, with these fields read at the moment of the request instead:

- `generated_at`, `agent_totals.seconds_running`, and the windows in `rate_limits`, which follow the clock.
- `last_event_at`, `quiet_at`, `stall_at`, and the stall sentences of each running row, which follow the newest agent event the session's worker sent, even when Sortie has not applied it yet.

### Status codes

| Code | Meaning |
|---|---|
| `200 OK` | Snapshot returned. |
| `503 Service Unavailable` | Sortie could not read its database to check the caller, to find the name of the signed-in user, or to fill `sign_in_remedy` and `exposure` (`authentication_unavailable`). |

---

## GET /api/v1/runs: Run history

Requires the [`viewer` role](/reference/authentication/#roles).

Returns finished runs from run history, newest first, one page at a time. Each filter narrows the result before the page is cut.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- 'http://localhost:7678/api/v1/runs?issue=MT-649&limit=20'
```

### Query parameters

Every parameter is optional. An empty value is the same as an absent one. Filters combine with AND and match exactly, case included.

| Parameter | Value | Selects |
|---|---|---|
| `issue` | An issue identifier | Runs whose `issue_identifier` equals it. |
| `issue_id` | A tracker issue ID | Runs whose `issue_id` equals it. |
| `rule` | A dispatch rule name, or `<none>` | Runs whose `rule_name` equals it. `<none>` selects the runs that record no rule name, which the response serves without `rule_name`. |
| `status` | A run status | Runs whose `status` equals it: one of `"succeeded"`, `"failed"`, `"cancelled"`, `"ci_failed"`, `"needs_person"`, `"budget_stopped"`, or `"usage_limited"`. |
| `stage` | A dispatch rule name | Runs whose exit reached a stage hop decision that targeted that rule, whatever its result. |
| `since` | An RFC 3339 timestamp | Runs completed at or after it. Any UTC offset is accepted. |
| `until` | An RFC 3339 timestamp | Runs completed before it. When both bounds are given, `since` must be before `until`. |
| `ended_since` | An RFC 3339 timestamp | Runs of issues whose [`issue_outcome`](#issue-outcome) was observed at or after it. Any UTC offset is accepted. |
| `ended_until` | An RFC 3339 timestamp | Runs of issues whose `issue_outcome` was observed before it. When both bounds are given, `ended_since` must be before `ended_until`. |
| `cursor` | A `next_cursor` value | Runs recorded before the run `cursor` names. An integer of at least `1`. |
| `limit` | An integer from `1` to `200` | The page size. Default: `50`. |

An issue with no `issue_outcome` matches neither ending bound, so a request that carries `ended_since` or `ended_until` returns no run of such an issue. The ending bounds select by the issue's ending, not by the run's completion: every run of a matching issue is returned, and the bounds combine with `since` and `until` by AND.

Sortie checks every parameter before it reads anything. A parameter outside this table, a parameter given more than once, and a value outside the ranges above answer `400`, so a misspelled filter never returns unfiltered rows.

{{% http-api route="GET /api/v1/runs" %}}

### Field notes

`runs` is `[]` when no run matches. Runs are ordered by descending `run_id`. Sortie records a run when it completes, so this is completion order.

`next_cursor` is `null` on the last page. Otherwise it is the `run_id` of the page's last run, as a string. Pass it back as `cursor` with the same filters to read the next page. A run recorded between two requests never moves a served run to another page.

A field that the schema does not mark as always present is omitted when the run has no value for it. An "older run" is one recorded before Sortie stored the field in question. "Masked" means that a value Sortie knows to be a secret reads `[redacted]`.

#### Run and issue fields

| Field | Description |
|---|---|
| `run_id` | The run's key in run history, and the paging key. |
| `issue_id` | The tracker's issue ID. |
| `issue_identifier` | The issue identifier the run was recorded under. |
| `display_identifier` | The qualified identifier, such as `"owner/repo#9"`, for trackers where the identifier alone is ambiguous. |
| `issue_title`, `issue_url` | The title recorded with the run, and the tracker's web link. Masked. |
| `attempt` | The attempt number, from `1`. |
| `started_at`, `completed_at` | Timestamps as recorded. |
| `dispatched_at` | The [dispatch time](#dispatch-time-and-stage-position) of the run's pass. `null` when the pass cannot be dated. |
| `turns_completed` | The agent turns the run completed. |
| `dispatch_id` | The ID to read the run's [agent events](#get-apiv1runsdispatch_idevents-run-events) with. `""` on a recorded CI result and `null` on an older run, which have no agent events. |
| `issue_outcome` | [How the issue ended](#issue-outcome), the same on each of its runs. `null` when Sortie has not seen it end. |

#### Result fields

| Field | Description |
|---|---|
| `status` | How the run ended, as Sortie recorded it. |
| `error` | The run's error message. `null` when it recorded none. Masked. |
| `declared_outcome` | The status the agent ended the run on: `"blocked"`, `"needs-human-review"`, or `"no-change-needed"`. `null` when it was none of these, and for an older run. |
| `agent_text` | The agent's statement with that status, after the [stop statement](/reference/agent-extensions/#stop-statement) cleanup. `null` when there is none. Masked. |
| `self_review` | `null` when the run recorded no self-review. `final_verdict` is `"none"` without a verdict, and masked. The iterations are not served. |
| `skills` | Every skill call in completion order, repeats included. A failed call has `tool_error` `true`. Omitted without a call, when the agent reports none, and for an older run. |

`skills` has no limit and stays complete when the run's oldest events are dropped. `tool_error` is absent on a call that did not fail.

| `status` | The run |
|---|---|
| `"succeeded"` | Ended without an error. |
| `"failed"` | Ended with an error, or Sortie withheld its handoff. |
| `"cancelled"` | Was stopped by Sortie, such as after a stall, a change of the issue's state, or at shutdown. |
| `"needs_person"` | Ended because the agent asked for input. |
| `"budget_stopped"` | Was stopped while running, at the issue's token or money budget. |
| `"usage_limited"` | Was refused by a provider usage limit with a reset time, and is known to have done no work. Any other refused run reads `"failed"`. |
| `"ci_failed"` | Is a recorded CI result, not an agent session. |

`declared_outcome` does not decide `status`. A `needs-human-review` run whose handoff Sortie withheld reads `"failed"`, and a run on which the agent declared `blocked` can read `"succeeded"`:

```json
{
  "status": "succeeded",
  "error": null,
  "declared_outcome": "blocked",
  "agent_text": "The ticket asks for both soft and hard delete of invoices.\nWhich one should the API expose?"
}
```

`error` is a plain sentence for the causes below. Any other error is served as stored.

- **An agent error, a worker stage error, a failed CI check, or a withheld handoff.** A session stopped in its first turn, for example, reads `Sortie stopped the session before the agent finished turn 1.` Most agent errors keep the agent's message after a colon, unless it only repeats the sentence.
- **A stall, a final or inactive state of the issue, or a shutdown.** A stall, for example, reads `The agent sent no event within the stall timeout, so Sortie stopped the run.`
- **A budget stop:** `Sortie stopped the run because the issue used 1.5M tokens, reaching its limit of 1M.` or `Sortie stopped the run because the issue's estimated cost, $12.40, reached its limit of $10.00.`

#### Agent and model fields

| Field | Description |
|---|---|
| `rule_name` | The [dispatch rule](/reference/workflow-config/#dispatch) that routed the run. Omitted also when the rule has no name. |
| `agent_kind` | The agent kind that ran the session. |
| `configured_model`, `configured_effort` | What the run was [asked to run](#configured-and-reported-model). |
| `model_name` | The model the runtime reported running. |
| `workflow_file` | The workflow file that drove the run. |
| `session_id` | The agent session of the run. `""` when it started none. Not masked. |
| `ssh_host` | The SSH worker the run executed on. `""` for a local run. |

#### Token fields

| Field | Description |
|---|---|
| `tokens` | The counts, as in a running row's `tokens`. Each is `null` when `usage_completeness` is `"unmeasured"`, and `0` for a measured zero. |
| `uncached_tokens` | `tokens.total_tokens` less `tokens.cache_read_tokens`, at least `0`, so cache writes stay in it. `null` when the `tokens` are. |
| `usage_completeness` | How much of the spend the counts cover. |
| `unmeasured_cause` | Why the run has no token figure. `null` unless `usage_completeness` is `"unmeasured"`. |
| `unmeasured_units` | For the cause `"amounts_only"`, the units the run reported, `USD` included, ascending. `[]` otherwise. |
| `usage_provenance` | The sources of the token figure. `[]` when no source settled one. `null` for an older run. |
| `vendor_amounts` | Amounts the agent reported in units other than US dollars, not converted. `[]` when there are none. `null` for an older run. |
| `model_usage` | The spend by model, ordered by `model`, as [elements](#model_usage-elements). `[]` for an older run, and for one that was unmeasured, spent nothing, or reported only a total. |

| `usage_completeness` | Meaning |
|---|---|
| `"complete"` | The counts cover every turn. |
| `"lower_bound"` | A turn spent tokens that no source counted, so the counts are lower bounds. |
| `"unmeasured"` | No token figure arrived. The spend is unknown, not zero. |

An older run gets the value its recorded figures imply. [Spend measurement](/concepts/spend-measurement/) explains how each agent kind reaches these values.

| `unmeasured_cause` | The run |
|---|---|
| `"amounts_only"` | Reported amounts, US dollars included, and no token figure. |
| `"ended_early"` | Did not succeed and ended without a usage report. |
| `"no_usage"` | Succeeded, and its agent sent no usage. |
| `"unknown"` | Was recorded before Sortie kept the sources of token figures. |

Each element of `usage_provenance` has a `source` and a `strategy`. The `"live"` elements come first, then the order is by `source` and `strategy`.

- **`source`:** `"protocol"` is the agent protocol's messages, `"output"` the runtime's own output format, and `"journal"` its session records on the host that ran it.
- **`strategy`:** `"live"` was read as the reports arrived, `"records"` from the session records when the turn ended.

Each element of `vendor_amounts` has a currency code or a vendor unit, such as `credits`, as its `unit`. `model` is `""` when the source named none, and `lower_bound` is `true` when the run may have spent more in that unit. The order is by `unit`, then `model`. US dollars are not listed, but can price a [model's part](#model_usage-elements).

#### Cost fields

`estimated_cost_usd` is the estimated cost in US dollars, unrounded, recorded when the run finished. It comes from `tokens` and the rates in force then: [`token_rates`](/reference/workflow-config/#token_rates) entries over the [price table](/reference/workflow-config/#price_table). A model that no rate prices takes the US-dollar amount the agent reported for it. A later change of the rates does not change a recorded cost. A run from a release that recorded no costs is [priced once](/reference/workflow-config/#recorded-costs), when a newer Sortie starts, at the rates of that moment.

| `cost_status` | `estimated_cost_usd` |
|---|---|
| `"estimated"` | The whole cost. `usage_completeness` is `"complete"`, and the run spent no tokens or had a price for every token class it spent. |
| `"partial"` | A lower bound. |
| `"unpriced"` | `null`. The run spent tokens and nothing priced any of them, or it reported only a total. |
| `"unmeasured"` | `null`. `usage_completeness` is `"unmeasured"`. |

A cost is `"partial"` in these cases:

- `usage_completeness` is `"lower_bound"`, and the run was priced or its counts are zero.
- A token class or a model's part that the run spent has no price, beside one that has.
- An agent-reported amount that priced a part is itself a lower bound.

#### Stage and origin fields

| Field | Description |
|---|---|
| `chain_id` | The ID of the run's [pass](#dispatch-time-and-stage-position). It does not name a stage chain. |
| `stage_previous`, `stage_previous_outcome` | The rule whose hop led to the run, and the outcome of the run that made it. |
| `stage_target`, `stage_result` | The rule the run's own hop decision targeted, and its result: `"advanced"`, `"partial"`, `"failed"`, or `"ceiling"`. Omitted when the run reached no decision. |
| `stage_chain` | The rule names of the rule's stage chain in `next` order. `null` when the run has no `rule_name` or the rule is on no chain. Not masked. |
| `origin_recorded` | `false` for an older run. `trigger`, `reaction_kind`, `reaction_config_key`, `session_id`, and `ssh_host` are then `null`. |
| `trigger` | What started the retry that dispatched the run: `"error"`, `"usage_limit"`, `"continuation"`, `"stall"`, or `"ci_fix"`. |
| `reaction_kind`, `reaction_config_key` | The reaction behind that retry and its key under `reactions` in `WORKFLOW.md`, as on a retrying entry. `""` when there is none. |
| `pr_loop` | The [pull request reaction history](#pull-request-reaction-history) of the run's pass. `null` on a run inside an issue group or `history.runs`. |

`stage_chain` follows the configuration in effect, so a reload that edits the chains changes it for earlier runs too. Among several chains it is the one [`stage_position.chain`](#dispatch-time-and-stage-position) serves for the same rule and `stage_previous`.

`trigger` is `""` for a dispatch from a poll tick, for a retry that a review, bot review, merge conflict, or label command reaction started, and for a recorded CI result. It is also `null` when the retry was queued before Sortie stored its cause. A retry of a run that a reaction dispatched keeps the `reaction_kind` of that run and has its own trigger.

#### `model_usage` elements

Each element is one model's part of the run's spend. It carries no price table version.

| Field | Description |
|---|---|
| `model` | The model the tokens were spent on, as the runtime named it. `""` when it named none. Not masked. |
| `tokens` | The five token members of a running row's `tokens`, for this model. No member is `null`, and `total_tokens` is `input_tokens` plus `output_tokens`. |
| `uncached_tokens` | `tokens.total_tokens` less `tokens.cache_read_tokens`, floored at zero. |
| `estimated_cost_usd` | The USD cost recorded for this model's part, unrounded and never priced again. Non-`null` exactly when `cost_status` is `"estimated"` or `"partial"`. |
| `cost_status` | `"estimated"`, `"partial"` when a token class the model spent has no rate or the agent-reported amount that priced the part is a lower bound, or `"unpriced"`. A part recorded without a price reads `"unpriced"` with a `null` cost. |
| `unrated_classes` | The token classes whose missing rate left the part `"partial"` or `"unpriced"`, from `input`, `output`, `cache_read`, and `cache_write`, in that order. `[]` when the part names none. `null` when the part records no classes, because it has no recorded price or was priced before the classes were kept; `null` never means `[]`. |
| `price_source` | What priced the part: `"operator"` (a [`token_rates`](/reference/workflow-config/#token_rates) entry or a [price table](/reference/workflow-config/#price_table) of your own), `"fetched"` (the shared price table Sortie downloads), `"embedded"` (the price table built into the binary), or `"agent"` (the US-dollar amount the agent reported for the model, used for a model no rate prices). `null` when the part has no recorded price, and for a part recorded before Sortie kept the source. |

A `status` of `"ci_failed"` marks a recorded CI result rather than an agent session: it has no `agent_kind`, and each origin member and `dispatch_id` is `""`.

#### Model and effort of a completed run

Each completed run also stores the settings it ran with, in three text columns of `run_history`: `configured_model` and `configured_effort` (what the attempt was asked to run) and `reported_model` (what the runtime reported running). [Configured and reported model](#configured-and-reported-model) explains how to read the pair. This route serves them as `configured_model`, `configured_effort`, and `model_name`, each omitted when empty:

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -s 'http://localhost:7678/api/v1/runs?limit=5' | jq '.runs[] | {issue_identifier, configured_model, configured_effort, model_name}'
```

The columns can also be read from the database directly:

```sh
sqlite3 .sortie.db "SELECT identifier, configured_model, configured_effort, reported_model FROM run_history ORDER BY started_at DESC LIMIT 5"
```

An unset value is an empty string, not `NULL`. All three columns are empty on runs recorded before Sortie stored them and on `ci_failed` rows. [`sortie stats`](/reference/cli/#model-breakdown) groups runs by the model they spent tokens on and, for a run with no spend by model, by the reported model, else the configured one; it does not read `configured_effort`.

### Issue outcome

`issue_outcome` records how the issue's latest work ended, with the time Sortie observed the ending. It belongs to the issue, not to a run; [result fields](#result-fields) say how a run ended. It is `null` while Sortie has not seen the issue end.

| Member | Description |
|---|---|
| `kind` | `"handed_off"`: Sortie moved the issue to its handoff state, or to another non-terminal target, for a person to take over. `"merged"`: Sortie observed the issue's pull request merged. `"terminal"`: Sortie read the issue in a terminal tracker state, or moved it to one. |
| `observed_at` | When Sortie observed the ending, in UTC. This is the time Sortie saw it, not the time the tracker or forge recorded it. |
| `state` | The tracker state the handoff wrote, or the terminal state Sortie read. Present for `"handed_off"` and `"terminal"`. Masked. |
| `merge_path` | The [reaction](/reference/reactions/) that observed the merge: `"auto_merge"` or `"merge_completion"`. Present for `"merged"`. |
| `pull_request` | The merged pull request: `number` and `repository` (`owner/repo`, masked). Present for `"merged"`. |
| `handoff_checks` | How the checks stood when a [handoff hold](/reference/reactions/#handoff-hold) ended; see [handoff checks](#handoff-checks). Absent when no hold ended. |
| `status_text`, `status_text_full` | The [status sentences](#status-sentences) of how the issue ended, worded from the outcome alone. Always present. When `handoff_checks` is present, `status_text_full` is its `text`. |

Sortie records the outcome when it observes the ending:

- A handoff transition succeeds, or a person moves an issue there while its handoff is held or, with `reactions.ci_failure.hold_handoff` on, while its run is still going and has left a pull request. The kind is `"terminal"` when the target state is itself terminal.
- Reconciliation, a retry timer, a handoff verification read, a stage hop check, or the release of a parked issue reads the issue in a terminal state. If the issue holds a pending `auto_merge` or `merge_completion` reaction, Sortie first reads that pull request once and records `"merged"` when the read reports it merged, so a forge that closes the issue on merge does not hide the pull request. A failed read records `"terminal"`.
- `auto_merge` merges the pull request, is told it is already merged, or finds it merged on a read. `merge_completion` reads it merged.

One outcome is kept per issue. A new observation replaces the stored outcome only as follows; otherwise the stored outcome and its `observed_at` stay.

| Stored `kind` | Replaced by a new observation of kind |
|---|---|
| `"handed_off"` | Any kind. |
| `"terminal"` | `"handed_off"` or `"merged"`. |
| `"merged"` | `"handed_off"` without `handoff_checks`. |

A poll tick that dispatches the issue again clears the outcome, so `issue_outcome` describes the latest ending only. A failed write is logged and does not affect the issue.

#### Handoff checks

| Member | Description |
|---|---|
| `reason` | Why the hold ended: `passed`, `no_checks`, `optional_not_passed`, `other_app_failed`, `other_apps_unreadable`, `merged`, `switched_off`, `moved`, `limit_reached`, `fixes_used_up`, `fix_refused`, `triage`, `merge_conflict`, `checks_unreadable`, `commit_missing`, or `pull_request_closed`. [How a handoff hold ends](/reference/reactions/#how-a-handoff-hold-ends) describes each. |
| `text` | The same fact in one or more English sentences. Masked. |
| `commit` | The commit that `text` is about. Omitted when `text` names none. Masked. |
| `checks` | Names of the checks behind the reason, masked. For `optional_not_passed`, the optional checks that failed or did not finish. For `limit_reached`, `fixes_used_up`, and `fix_refused`, the required checks that failed, did not finish, or never reported. For `triage`, the failed checks. `[]` for the other reasons and when no name is known. |
| `needs_person` | `true` when the issue was handed off and a person has to look at the checks or the pull request. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` | | Page returned. |
| `400 Bad Request` | `invalid_parameter` | Unknown or repeated parameter, a malformed or out-of-range value, `since` not before `until`, or `ended_since` not before `ended_until`. The message names the parameter and the rule, for example `parameter "limit" must be an integer from 1 to 200`. |
| `405 Method Not Allowed` | `method_not_allowed` | Any method other than `GET`. |
| `503 Service Unavailable` | `history_unavailable` | Run history or the issue outcomes could not be read. |

---

## GET /api/v1/runs/issues: Run history by issue

Requires the [`viewer` role](/reference/authentication/#roles).

Returns run history grouped by issue, one page of issues at a time. The issue with the newest matching run comes first, and each issue carries its newest runs, its totals, and the sentence that says what it is doing now or how it ended. [`GET /api/v1/runs`](#get-apiv1runs-run-history) lists runs, so one busy issue can fill a page; this route lists issues.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- 'http://localhost:7678/api/v1/runs/issues?status=failed&limit=10'
```

### Query parameters

Every parameter is optional. An empty value is the same as an absent one. Filters combine with AND and match exactly, case included. An issue is selected when at least one of its runs matches every filter.

| Parameter | Value | Selects |
|---|---|---|
| `issue` | An issue key | Issues with a run whose `issue_identifier` or `display_identifier` equals it, so `MT-649` and the qualified form `owner/repo#9` both work. |
| `rule` | A dispatch rule name, or `<none>` | Issues with a run whose `rule_name` equals it. `<none>` selects the runs that record no rule name. |
| `status` | A run status | Issues with a run whose `status` equals it: one of `"succeeded"`, `"failed"`, `"cancelled"`, `"ci_failed"`, `"needs_person"`, `"budget_stopped"`, or `"usage_limited"`. |
| `stage` | A dispatch rule name | Issues with a run whose exit reached a stage hop decision that targeted that rule, whatever its result. |
| `cursor` | A `next_cursor` value | Issues whose newest matching run was recorded before the run `cursor` names, and which have no matching run at or after it. An integer of at least `1`. |
| `limit` | An integer from `1` to `50` | The page size, in issues. Default: `20`. |

The parameters of `GET /api/v1/runs` that select by run id, completion time, or issue ending (`issue_id`, `since`, `until`, `ended_since`, `ended_until`) are not accepted here.

Sortie checks every parameter before it reads anything. A parameter outside this table, a parameter given more than once, and a value outside the ranges above answer `400`, so a misspelled filter never returns unfiltered issues.

{{% http-api route="GET /api/v1/runs/issues" %}}

### Field notes

`groups` is `[]` when no issue matches.

Groups are ordered by the `run_id` of each issue's newest matching run, descending. `next_cursor` is `null` on the last page. Otherwise it is that `run_id` for the page's last group, as a string; pass it back as `cursor` together with the same filters to read the next page. Every issue appears once in a traversal, and a run recorded between two requests never moves a served issue to another page.

**Group fields:**

| Field | Description |
|---|---|
| `issue_id` | The tracker's issue ID. |
| `issue_identifier` | The issue identifier of the issue's newest run. |
| `display_identifier` | The qualified form of the identifier for trackers where the identifier alone is ambiguous, such as `"owner/repo#9"`. Omitted when empty. |
| `issue_title` | The issue title recorded with the issue's newest run. Omitted when empty. Masked. |
| `issue_url` | The tracker's web link to the issue, from the same run. Omitted when empty. Masked. |
| `status` | What the issue is doing now: one of the live values of `status` in [`GET /api/v1/{identifier}`](#get-apiv1identifier-issue-detail), or `"history"` when the issue is not active and only run history knows it. |
| `status_text`, `status_text_full` | The issue's [status sentences](#status-sentences), the pair `GET /api/v1/{identifier}` serves for it. For `"history"` they word how the issue ended. |
| `issue_outcome` | How the issue ended, or `null` when Sortie has not seen it end. See [Issue outcome](#issue-outcome). |
| `runs` | The issue's newest matching runs, newest first, at most 5. Each has the shape of a run under [`GET /api/v1/runs`](#get-apiv1runs-run-history). None is newer than the issue's newest matching run. |
| `next_cursor` | `null` when `runs` holds every matching run of the issue. Otherwise the `run_id` of the last run in `runs`, as a string; pass it as `cursor` to `GET /api/v1/runs` with `issue_id` set to this group's `issue_id` and the same `rule`, `status`, and `stage` to read the rest. |
| `totals` | The issue's spend over all of its runs, whatever the filters select. It has the members of `totals` in the [history member](#history-member). |

The filters narrow `runs` to the matching runs, but `issue_identifier`, the title, the link, and `totals` describe the issue as a whole.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` | | Page returned. |
| `400 Bad Request` | `invalid_parameter` | Unknown or repeated parameter, or a malformed or out-of-range value. The message names the parameter and the rule, for example `parameter "limit" must be an integer from 1 to 50`. |
| `405 Method Not Allowed` | `method_not_allowed` | Any method other than `GET`. |
| `503 Service Unavailable` | `history_unavailable` | Run history or the issue outcomes could not be read. |

---

## GET /api/v1/runs/{dispatch_id}/events: Run events

Requires the [`viewer` role](/reference/authentication/#roles).

Returns the agent events Sortie kept for one run, oldest first, each with a plain English sentence. `{dispatch_id}` is the `dispatch_id` of a [running row](#running-entries) or of a [run](#get-apiv1runs-run-history), as one path segment. The route takes no parameters and ignores the query string. To receive the same events as they arrive, name the run in the `run` parameter of [`GET /api/v1/events`](#get-apiv1events-change-signals-and-agent-events).

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/runs/RLQFSIOFERWGDW2HZY45W55VXK/events
```

{{% http-api route="GET /api/v1/runs/{dispatch_id}/events" %}}

### Field notes

`first_seq` is the `seq` of the first event served. Above `1`, the run's earlier events were dropped while it ran. `events` holds the events, oldest first. It is `[]`, with `first_seq` `null`, only for a running run that has kept no event yet. `dispatch_id` is the ID from the path.

#### Event members

| Member | Present on | Description |
|---|---|---|
| `seq` | Every event | The event's number within the run, from `1`, rising by one per kept event. Dropping old events does not renumber the rest. |
| `at` | Every event | When the event arrived, in UTC. |
| `event` | Every event | The event type, with the same values for every agent kind. |
| `message` | Every event | The event's message, `""` when it carries none. |
| `text` | Every event | What happened, as an English sentence. |
| `session_id` | `session_started` | The agent session. `""` when the event carries none. |
| `usage` | The events that end a turn | The run's token totals after the event, as in a running row's `tokens`. `null` while the run has measured no usage. |

`event` is `session_started`, `startup_failed`, `tool_result`, `notification`, `other_message`, `malformed`, or an event that ends a turn: `turn_completed`, `turn_failed`, `turn_cancelled`, `turn_ended_with_error`, or `turn_input_required`.

`message` and `tool_argument` end in `…` after 999 characters when they are longer. Both, and `tool_name`, are masked when the event is kept and again when it is served, so a value registered as a secret later also reads `[redacted]`. `tool_line` and the `text` of a tool call are built from the masked values.

The `text` of a `notification` or `other_message` is the message itself. Every other type has a sentence of its own, for example:

- **`tool_result`:** `Ran <tool_line> in <duration>.`, without the duration when the event has none, and with `; it returned an error` before the period when the call failed.
- **`startup_failed`:** `The session failed to start: <error>.`

#### Tool call members

A `tool_result` event also has these members:

| Member | Description |
|---|---|
| `tool_name` | The runtime's name for the tool, or `{server}.{tool}` for an MCP or dynamic tool, such as `github.get_issue`. Never a command. Omitted when the runtime names none. |
| `tool_kind` | `shell`, `read`, `edit`, or `skill`. Omitted for any other tool. |
| `tool_argument` | The call's one main argument; no other is served. Omitted when it has none and when `tool_kind` is omitted. |
| `tool_line` | The call as one line: the command of a shell call, otherwise the tool's name and its `tool_argument`, such as `Read internal/foo.go`. |
| `duration_ms` | How long the call took, in milliseconds. Omitted when the adapter reported none. |
| `tool_error` | Whether the call returned an error. |

An event kept before Sortie recorded `tool_kind` and `tool_argument` has neither. By `tool_kind`, the argument is:

- **`shell`:** the command, without a `bash -lc`, `sh -c`, or `zsh -c` wrapper.
- **`read` and `edit`:** the path, or several joined by `, `. A path inside the workspace is relative to it. Any other is served as the runtime sent it, absolute paths included.
- **`skill`:** the skill name.

Control characters in it become spaces. Without a `tool_argument`, `tool_line` is the name alone. A tool without a name reads `Command`, `Read`, `Edit`, `Skill`, or `Tool` there, by `tool_kind`.

### What Sortie keeps

Sortie keeps every agent event of a run except these:

- a `notification` or `other_message` whose message is blank, which is how an agent shows it is alive and how an adapter reports a frame that has no text for a person;
- `token_usage`, whose totals appear in `usage` on the turn-ending events instead;
- a `notification`, `other_message`, or `malformed` event whose type and message equal those of the newest event Sortie kept for the run.

An event Sortie does not keep still moves the running row's `last_event_at`.

When a session fails to start and its agent reported no `startup_failed` event, Sortie adds one whose message is the start error. A start that Sortie itself stopped gets none.

| While | Where the events live | Limit |
|---|---|---|
| The run is running | Memory | The newest 1,000 events, within 256 KiB. The oldest are dropped first, which raises `first_seq`. |
| The run has ended | The database, written once with the run's run history record | All runs together keep at most 2 GiB, and the oldest go first, whatever their age. Writing later runs also removes the events of runs that completed more than 365 days ago. |

Sortie prunes stored events only when it writes a later run's events. Each write first removes the events of at most four runs that completed more than 365 days before the run being written, then removes whole runs, oldest first, until the stored events of every run fit in 2 GiB. It never removes the run it is writing. Events older than 365 days can therefore stay until later writes reach them. For what this means for the size of the database file, see [what Sortie persists](/concepts/persistence/#what-sortie-persists-and-why).

If the events of a finished run cannot be written, its run history record is stored without them. Sortie keeps the events in memory, at most 4 MiB across all such runs, dropping the oldest run's events first, and retries the write up to five times, waiting 4, 8, 16, 32, and 64 seconds before the successive tries. Events that the last try fails to write, or that are still waiting when Sortie stops, are lost, and Sortie logs `dropped run events` at `warn`. A crash loses the events of every run in flight, together with their run history records.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` | | Events returned. |
| `404 Not Found` | `run_events_not_retained` | Sortie has no events for the dispatch ID: no run carries it, the run kept no event, its events were pruned, not yet written or lost, or the run was recorded before Sortie stored dispatch IDs. |
| `405 Method Not Allowed` | `method_not_allowed` | Any method other than `GET`. |
| `503 Service Unavailable` | `history_unavailable` | The run is not running, and run history could not be read. |

---

## GET /api/v1/stats: Run statistics

Requires the [`viewer` role](/reference/authentication/#roles).

Returns the report that [`sortie stats --format json`](/reference/cli/#stats) prints, over the runs completed in a range:

- Run and issue counts, success rate, duration percentiles, token sums, and estimated cost.
- The tokens and the cost per UTC period, with each turn counted in the period it ended in.
- Breakdowns by outcome, coding agent, dispatch rule, prompt template, model, usage provenance, stage chain, retry trigger, and run origin.
- The skill calls and the self-review results of the runs.
- A [funnel](/reference/cli/#stage-funnels) for each stage chain. It also holds the passes that are running, queued for a retry, or held by a budget at the time of the request.

[Pricing and reload](#pricing-and-reload) says where the response can differ from the output of the command.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- 'http://localhost:7678/api/v1/stats?since=24h'
```

### Query parameters

Every parameter is optional. An empty value is the same as an absent one, and an absent bound is open, so a request without parameters covers every run on record.

| Parameter | Value | Selects |
|---|---|---|
| `since` | A range bound | Runs completed at or after it. |
| `until` | A range bound | Runs completed before it. When both bounds are given, `since` must be before `until`. |
| `period` | `five_minutes`, `quarter_hour`, `hour`, `day`, or `month` | The size of the `spend` buckets, in place of the size the server picks for the range. It needs `since`, and the range must not make `spend` list more than 336 buckets. |

A range bound is one of:

| Form | Example | Meaning |
|---|---|---|
| RFC 3339 timestamp, any UTC offset | `2026-07-01T00:00:00Z` | That instant. |
| Calendar date | `2026-07-01` | `00:00:00Z` on that date. |
| Positive Go duration | `24h`, `90m` | That long before the instant of the request. |

A timestamp without an offset, a zero or negative duration, a duration in days such as `7d`, and any other text are malformed. These are the values `sortie stats` takes for `--since` and `--until`; the `since` and `until` of [`GET /api/v1/runs`](#get-apiv1runs-run-history) accept RFC 3339 timestamps only.

Sortie checks every parameter before it reads anything, so a malformed request never returns an unbounded report in place of a bounded one.

{{% http-api route="GET /api/v1/stats" %}}

### Field notes

The body is compact JSON with the shape of the command's `--format json` output. [Output formats](/reference/cli/#output-formats-1) in the CLI reference defines every field, including `summary.issues`, `spend` (see [spend by period](/reference/cli/#spend-by-period) for how the server picks `spend.period` and which turns a bucket counts), `by_model`, `by_trigger`, `by_origin`, and `by_provenance`. `summary` also holds `failed`, `stopped`, and `cancelled`, the runs by outcome, which add up to `runs` with `succeeded`. Every `tokens` object carries `uncached`, `total` less `cache_read`, so `uncached` plus `cache_read` equals `total`.

`since` and `until` echo the resolved bounds in UTC, `null` when open. `generated_at` is the instant of the request, and a duration bound counts back from it.

### Pricing and reload

The route prices finished runs with nothing but the cost recorded with them, as `sortie stats` does, so the two report the same cost for the same range whatever the [rates](/reference/workflow-config/#token_rates) are now. The one difference is `spend` while a session runs. The route adds the turns that session has ended, priced under the rates in force as if the run ended now, and the command cannot read them. The `summary` and the breakdowns count finished runs only. `warnings` carries no `token_rates` advisory; `sortie validate` and the service log report those.

The route builds the funnels from the `dispatch` rules in force at the time of the request, so it follows a reload of the workflow. `sortie stats` reads the workflow file each time it runs, so after an edit of the `dispatch` section the command shows the new chains before the process has reloaded it.

Each request opens its own read-only connection to the database and closes it once the report is built. It never uses the connection the orchestrator holds, so a report over a long history does not delay the orchestrator's writes. The scan covers every run in the range, so a request without bounds on a long history takes longer than a bounded one.

### Exposure

The route applies no masking. The body holds no issue titles, error text, or agent output. It holds the host paths `workflow_path` and `db_path`, the issue identifier of each `by_chain` entry, and the rule, template, and model names your workflow defines. A template name can be a path. Every caller with the `viewer` role can read them.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` | | Report returned, including a report over a range that holds no runs. |
| `400 Bad Request` | `invalid_parameter` | A parameter other than `since`, `until`, and `period`, a parameter given more than once, a value that is not a range bound, `since` not before `until`, a `period` that is not a period name, a `period` without `since`, or a `period` that lists more than 336 buckets for the range. No run is read. |
| `405 Method Not Allowed` | `method_not_allowed` | Any method other than `GET`. |
| `503 Service Unavailable` | `history_unavailable` | The database could not be opened or read. |

The message of a `400` names the parameter and the rule:

```json
{"error": {"code": "invalid_parameter", "message": "parameter \"since\" must be an RFC 3339 timestamp, a date such as 2026-07-01, or a positive duration such as 24h"}}
```

A parameter that the route does not have reads `parameter "<name>" is not a parameter of this route`, a repeated one `parameter "<name>" is given more than once`, and a misordered pair `parameter "since" must be before until`. A `period` that lists too many buckets reads `parameter "period" lists <n> buckets for this range, over the limit of 336`, followed by the finest period that fits when there is one. The text differs from the error `sortie stats` prints for the same value. A client that disconnects during the read gets no response, and the read stops.

---

## GET /api/v1/stats/span: Sessions behind a stretch of spend

Requires the [`viewer` role](/reference/authentication/#roles).

Returns the totals of a window of time and the sessions that spent in it, each with its share of the window's cost and tokens. It lists what is behind any stretch of the [`spend`](/reference/cli/#spend-by-period) series of [`GET /api/v1/stats`](#get-apiv1stats-run-statistics). It counts turns, the turns of running sessions, and runs recorded without turn records by the same rules as that series. `sortie stats` has no counterpart.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- 'http://localhost:7678/api/v1/stats/span?since=2026-01-31T00:00:00Z&until=2026-02-01T00:00:00Z'
```

### Query parameters

| Parameter | Value | Selects |
|---|---|---|
| `since` | A range bound | Required. The turns that ended at or after it. |
| `until` | A range bound | Optional, open when absent. The turns that ended before it, and no later than the instant of the request. When both bounds are given, `since` must be before `until`. |

A range bound takes the forms listed for [`GET /api/v1/stats`](#get-apiv1stats-run-statistics). The window is exactly what you pass. The route never moves a bound to a bucket boundary, a duration included, so to list a stretch of the chart, pass the start of its first bucket as `since` and the end of its last as `until`. An empty value is the same as an absent one. Sortie checks every parameter before it reads anything.

{{% http-api route="GET /api/v1/stats/span" %}}

### Field notes

| Field | Description |
|---|---|
| `generated_at` | The instant of the request, RFC 3339 in UTC. |
| `since`, `until` | The resolved bounds in UTC. `until` is `null` when absent. |
| `period` | The bucket size `spend` takes for the same window, picked by the rule in [spend by period](/reference/cli/#spend-by-period). |
| `totals` | The members of a `spend` bucket, defined in [spend by period](/reference/cli/#spend-by-period), over the whole window, with `start` equal to `since`. Its run counts count each run once over the whole window, so they can be lower than the sum over the buckets that make up the window. `in_progress` is `true` while `until` is absent or later than the instant of the request. |
| `sessions` | Every run with a turn that ended in the window, or recorded without turn records and completed in it, listed once. `[]` when none. |

Each element of `sessions`:

| Field | Description |
|---|---|
| `identifier`, `issue_title`, `rule_name`, `agent_kind` | As recorded with the run. |
| `display_identifier` | The qualified form of the identifier. Absent when the identifier suffices. |
| `dispatch_id` | The run's dispatch ID. `null` when none was recorded. |
| `status` | The run's recorded status, or `running` for a session that is running. |
| `turns` | The session's turns that ended in the window. `null` for a run recorded without turn records. |
| `tokens` | The token sums of the session's measured turns in the window, as in a `spend` bucket. |
| `cost_usd` | The recorded cost of the session's priced turns in the window, as in a `spend` bucket. |
| `cost_unpriced` | `true` when a measured part of the session spent tokens and has no cost. |
| `cost_share` | The session's part of the sessions' `cost_usd` summed, from 0 to 1 and not rounded. `null` when the session has no cost or that sum is `0`. |
| `tokens_share` | The same share of `tokens.uncached`. |

A `tokens` of `null` means the session was not measured. A `cost_usd` of `null` with `cost_unpriced` `true` means it was not priced, and with `cost_unpriced` `false` and `tokens` set it means the session spent nothing priced. Sessions come ordered by descending `cost_share`, then `tokens_share`, then `turns`, with `null` after every value at each key, then by ascending `dispatch_id`.

### Exposure

The body holds no host paths and no error text. `issue_title` passes through the same masking as the logs: a value Sortie knows to be a secret reads `[redacted]`. It holds issue identifiers and the rule and agent kind names your workflow defines.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` | | Report returned, including one over a window that holds no activity. |
| `400 Bad Request` | `invalid_parameter` | A missing `since`, a parameter other than `since` and `until`, a parameter given more than once, a value that is not a range bound, or `since` not before `until`. No run is read. |
| `405 Method Not Allowed` | `method_not_allowed` | Any method other than `GET`. |
| `503 Service Unavailable` | `history_unavailable` | The database could not be opened or read. |

A missing `since` reads `parameter "since" is required`. The other messages read as those of [`GET /api/v1/stats`](#get-apiv1stats-run-statistics). A client that disconnects during the read gets no response, and the read stops.

---

## GET /api/v1/prices: Prices in force

Requires the [`viewer` role](/reference/authentication/#roles).

Returns the rates in force when the request is served, per agent kind and model, with the layer each rate comes from and the state of every price source. It is the data behind the [dashboard's Prices screen](/reference/dashboard/#prices). The route states rates and prices no run: a run keeps the cost recorded when it finished. See [`price_table`](/reference/workflow-config/#price_table) and [`token_rates`](/reference/workflow-config/#token_rates) for the layers.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/prices
```

The route ignores query parameters and writes nothing.

{{% http-api route="GET /api/v1/prices" %}}

### Field notes

Times are RFC 3339 in UTC.

| Field | Description |
|---|---|
| `generated_at` | The instant of the request. |
| `table_in_force` | The price table with the highest precedence: its `layer`, its date `as_of`, and `age_days`, the whole days from that date to `generated_at`. `null` while no price table is in force. |
| `token_rates` | The number of [`token_rates`](/reference/workflow-config/#token_rates) entries in force by kind and by model, and `version`, their digest. `version` is `null` when there are none. |
| `operator` | The [state](#price-sources) of your own table. `null` unless `price_table.replace_file` or `price_table.replace_url` is set. |
| `fetched` | The state of the shared table, downloaded from `price_table.fetch_url` or its default address. |
| `embedded` | The state of the table built into the binary. |
| `models` | The [model rows](#model-rows). `[]` when there are none. |

`table_in_force.layer` is `operator_table`, `fetched`, or `embedded`. A model takes its rates from the first table that lists it, so a lower table can price a model that this one lacks.

#### Price sources

| Field | Description |
|---|---|
| `status` | `off`, `failing`, `loaded`, or `not_loaded`. |
| `in_force` | `true` when the table is one of those that price runs. |
| `off_by` | On `fetched` while it is `off`: `SORTIE_PRICE_TABLE_FETCH` when that variable turned it off, else `price_table.fetch`. `null` otherwise. |
| `file` | On `operator`, `price_table.replace_file` as written, after `$VAR` resolution and with `~` unexpanded. `null` otherwise. |
| `address` | The scheme, host, and path of the download address, without credentials or query. `null` when there is none or the setting does not parse. |
| `version` | The pinned upstream revision of the built-in table, or a content digest of any other. |
| `as_of` | The date of the table's prices. |
| `models` | The number of models the table lists. |
| `next_try_at` | When the next download try is due. `null` while one is due or running, and for a source that is not downloaded. |
| `failures` | The failed download tries since the last accepted one. Stays `0` for `price_table.replace_file`. |
| `failed_at`, `error` | The end and the error of the latest failed try or load. `null` unless the source is `failing`. |

`version`, `as_of`, and `models` are `null` when the source holds no table. They are also `null` on `fetched` while it is `off`, because a kept copy then prices nothing. `embedded` has them on or off.

| `status` | The source |
|---|---|
| `off` | Is turned off: the shared download, or the built-in table by `price_table.embedded: false`. |
| `failing` | Has failed download tries, or the latest workflow load failed on `price_table.replace_file`. |
| `loaded` | Holds a table and is not failing. |
| `not_loaded` | Holds no table yet and is not failing. |

A `failing` source can still hold a table that prices runs. An address that does not parse fails with the error `invalid address`.

A `price_table.replace_file` table replaces the downloaded and built-in tables. A `price_table.replace_url` table does so once a download has passed validation, and they price until then.

`as_of` depends on the table:

- **Built-in:** the commit date of its upstream revision.
- **Downloaded:** the time of the download. After a restart, a kept copy that passed validation has its original time and `version`, as long as the address is the same. `failures` starts again at `0`.
- **`price_table.replace_file`:** when this process first loaded the file's current content. A reload of unchanged content keeps it.

A failure of `price_table.replace_file` shows here only while the configuration in effect names that setting. A workflow load that fails for another reason shows in [`health.workflow`](#health) of `GET /api/v1/state`.

#### Model rows

A model is listed under an agent kind when a recorded run of the kind spent tokens on it, or when the workflow in effect configures it for the kind: in the top-level `agent` settings, `dispatch.default`, or a dispatch rule. Rows with a recorded run come first, latest use first. Ties are ordered by `agent_kind`, then `model`, in byte order.

| Field | Description |
|---|---|
| `agent_kind` | The agent kind. One model under two kinds is two rows, because a kind entry of `token_rates` prices that kind's models first. |
| `model` | The model name. `""` for a run that reported none. |
| `table_key` | The model's key in the first price table that lists it. `null` when none does. |
| `layer` | What prices the model: `kind_entry`, `model_entry`, `operator_table`, `fetched`, or `embedded`. `null` when nothing does. |
| `entry_key` | The key of the `token_rates` entry that applies. `null` when none does. |
| `input`, `output`, `cache_read`, `cache_write` | The rate of each token class, described below the table. A `null` rate is a missing one, not a price of zero. |
| `cost_status` | The status of a run that spends tokens in every class under these rates. |
| `unrated_classes` | The token classes without a rate. `[]` when there are none. |
| `last_used_at` | When the latest recorded run completed. `null` for a model that only the workflow names. |
| `runs` | The recorded runs that spent tokens on the model under the kind, or `0`. |

In a token class, `per_mtok` is the rate in US dollars per million tokens, and `layer` what supplies it. Both are `null` when nothing rates the class. A rate that is set to zero reads `0`. Table rates are rounded to 10 significant digits. `from_input` is `true` when a kind entry leaves a cache rate unset, so that the class takes the input rate.

A `model_entry` can take some rates from a table, which the `layer` of the class then names. A recorded run does not tell `token_rates` and your own table apart.

`cost_status` is one of:

- **`estimated`:** every token class has a rate.
- **`partial`:** a class has no rate, beside classes that have one. A kind entry without an input or output rate is `unpriced` instead.
- **`unpriced`:** no class has a rate, or a kind entry lacks its input or output rate. Such an entry prices nothing, although the row shows the rates it sets. A run can still get a cost from a US-dollar amount the agent reports.

### Reload and exposure

The route reads the rates the workflow loader holds when the request is served and caches nothing, so a successful workflow load, a `token_rates` edit, a table that has just landed, and a failed download try show on the next request, without a restart.

The route serves an address as scheme, host, and path only and `file` as written, and it masks every `error` as the Health screen masks the error of the workflow check: the workflow file's path is cut to its file name and a held secret is replaced. The body holds no credential and no path Sortie resolved. It does hold the model names your runs and workflow use, the rates in force, and the digest of your `token_rates` entries. Every caller with the `viewer` role can read them.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` | | Rates and sources returned, including a body whose `models` is `[]`. |
| `405 Method Not Allowed` | `method_not_allowed` | Any method other than `GET`. |
| `503 Service Unavailable` | `history_unavailable` | Run history could not be read. |

A client that disconnects during the read gets no response.

---

## GET /api/v1/{identifier}: Issue detail

Requires the [`viewer` role](/reference/authentication/#roles).

Returns issue-specific runtime and debug details, and the issue's run history. The `{identifier}` path parameter is the issue identifier (e.g., `MT-649`), not the internal issue ID. An issue that is no longer active is answered from run history.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/MT-649
```

### Lookup by identifier

The path identifier is matched against live entries first. When none carries it, Sortie reads the newest run recorded under that identifier and takes the issue ID from it. If a live entry carries that issue ID, the response is that entry's live detail, with `issue_identifier` set to the identifier the entry carries now. This finds an issue the tracker renamed. `history` always covers the issue by its ID, so runs recorded under an earlier identifier stay in it.

The fixed paths `/api/v1/state`, `/api/v1/runs`, `/api/v1/stats`, `/api/v1/prices`, `/api/v1/events`, `/api/v1/refresh`, `/api/v1/users`, and `/api/v1/service-accounts` take precedence over this route, so an issue whose identifier is one of `state`, `runs`, `stats`, `prices`, `events`, `refresh`, `users`, or `service-accounts` cannot be read here.

Every `200` response carries `history`.

{{% http-api route="GET /api/v1/{identifier}" %}}

### Field notes

An issue can be in several sets at once. `status` names the first of these sets that holds it, in this order:

| `status` | The issue | Its entry |
|---|---|---|
| `"running"` | Has a running session. | `running` |
| `"retrying"` | Has a scheduled retry. | `retry` |
| `"budget_exhausted"` | Is held by a per-issue budget. | `budget_exhausted` |
| `"parked"` | Waits for a person. | `parked` |
| `"handoff_held"` | Has a handoff that waits for checks. | `handoff_hold` |
| `"pending_reactions"` | Has a pull request reaction that is pending. | `pending_reactions` |
| `"between_stages"` | Was moved to its next stage, and no run has started since. | `between_stages` |
| `"history"` | Is in none of these sets, but has a recorded run. | `history` |

Each entry of a live set is filled whenever that set holds the issue, whatever `status` reads. A retry queued beside a running session, for example, fills `running` and `retry`. An entry has the shape it has in [`GET /api/v1/state`](#get-apiv1state-system-state). When the set does not hold the issue, the member is `null`, or `[]` for `pending_reactions`, which lists the issue's rows in the order of that list.

| Field | Description |
|---|---|
| `status_text`, `status_text_full` | The [status sentences](#status-sentences) of the entry that decides `status`. For `"pending_reactions"`, those of the deciding row described under [`active` entries](#active-entries). |
| `next_outcomes` | What Sortie does next for the issue. `[]` when nothing applies. See [Next outcomes](#next-outcomes). |
| `issue` | The tracker's view of the issue, from the entry that decides `status`. |
| `workspace` | `path`, the workspace of the running session. `null` when no session runs or its path is not known. |
| `attempts.current_retry_attempt` | The `attempt` of the scheduled retry. `0` when no retry is scheduled, also while a retried run is in progress. The `running` entry carries no attempt number. |
| `attempts.restart_count` | `current_retry_attempt` minus one, at least `0`. |
| `recent_events` | The newest 50 agent events of one run, oldest first, as in [run events](#get-apiv1runsdispatch_idevents-run-events). `[]` when there is no such run or Sortie kept no events for it. |
| `last_error` | The `error` of the issue's `retry` entry, such as the reason it was rescheduled. `null` when no retry is scheduled or it has no error. |
| `pr_loop` | What each configured pull request reaction recorded in the pass of the entry that decides `status`. See [pull request reaction history](#pull-request-reaction-history). |
| `tracked` | Reserved, an empty object. The tracker project is `config.tracker.project` of [`GET /api/v1/state`](#get-apiv1state-system-state). |
| `history` | The issue's recorded runs. `null` when there are none. See [History member](#history-member). |

The run of `recent_events` is the one `running.dispatch_id` names while the issue runs. Otherwise it is the issue's newest recorded run with a `dispatch_id`, so a recorded CI result is passed over.

#### `issue` members

The members have the names of the [`.issue` template variable](/reference/workflow-config/#issue): `title`, `url`, `issue_type`, `labels`, and `state`. A member is omitted when the entry holds no value for it, so `issue` can be `{}`. `labels` is `[]` when the issue was read and has none, and omitted when its labels were not read. The values are masked like the running row's `issue_title`.

The deciding entry supplies them from `issue_title`, `issue_url`, `issue_type`, `issue_labels`, and `state`, except in these cases:

| `status` | Source |
|---|---|
| `"parked"` | `state` comes from `parked_state`. |
| `"handoff_held"` | `title` and `url` come from the hold, the others from the issue's `ci` row in `pending_reactions`. They are omitted while there is no such row. |
| `"pending_reactions"` | The issue's first row, which need not be the row that supplies the status sentences. |
| `"history"` | `title` and `url` come from the newest run. The others are omitted. |

#### Issues that only run history knows

With the `status` `"history"`, `workspace` and `last_error` are `null`, and both `attempts` are `0`. The status sentences say how the issue ended, from `history.issue_outcome` and the stage result of the newest run. After a hop with the `stage_result` `"failed"` or `"ceiling"`, a handoff names the stage the issue did not reach. Without an outcome, `status_text` is `Not active; no ending recorded`.

An issue that only the `held` list of `GET /api/v1/state` shows is answered this way too. When it has no recorded run, the answer is `404` with `issue_not_found`.

### Next outcomes

`next_outcomes` lists what can happen next to the issue, each as a condition and what Sortie then does. Every `200` response carries it. It is `[]` when nothing applies, as for each `"history"` response.

| Member | Description |
|---|---|
| `condition` | What leads to the outcome, such as `If the run fails`. It starts with a capital letter and ends without a period. |
| `text` | What Sortie then does, in one or two sentences that each end with a period. |

The list is not exhaustive. It leaves out, for example, a stop that the agent requests, most edits a person makes in the tracker or the pull request, a failed tracker, forge, or database call, a withheld handoff and the park it leads to, and a wait for a free agent slot.

#### Order of the outcomes

The list follows the workflow in effect and the reactions in [`config.reactions`](#config-reactions). Its entries come in this order:

1. For a held handoff: the checks of the pull request pass. Left out while the issue is parked.
2. For a running session: the run succeeds, the run fails, the issue reaches its money budget, and the issue reaches its token budget. Left out for a session that runs a reaction continuation or a label command.
3. Without a running session: the scheduled retry comes due, unless it is `paused`. Without a retry either, a poll tick reads the stage label of an issue between stages, as long as a dispatch rule still has that name and label.
4. For each pending reaction: a check finds its event, such as failing CI or a merge. The order is `ci`, `review`, `bot-review`, `merge-conflict`, `merge`, `merge-completion`, `label-review`, `label-fix`.

These rules apply to a running session:

- A budget outcome needs `agent.max_cost_usd` or `agent.max_tokens` and an agent that reports token usage.
- A retry queued beside the session removes the failure outcome. It removes the success outcome too when `tracker.handoff_state` is not set.
- With [`reactions.ci_failure.hold_handoff`](/reference/reactions/#handoff-hold) on, a success that leads to a handoff adds that the move waits for the checks of a pull request the run leaves.

#### Reactions without an outcome

A pending reaction has no outcome in cases such as these:

- Its `escalated_at` is not `null`.
- It has less than one second left to lead to the outcome.
- It is a `merge` reaction whose tries are used up.
- It is a `ci`, `review`, `bot-review`, or `merge-conflict` reaction, and the issue is parked or its `wait` is `issue_state` or `budget`. See [held fix reactions](/reference/reactions/#held-fix-reactions).

#### Wording of the outcomes

The sentences follow the rules of the [status sentences](#status-sentences), and name stages only in a workflow with stage chains. An outcome that cannot be rendered is left out.

- **Budgets.** When the money, token, or session budget would stop the session that an outcome starts, `text` names that hold instead. The first of the three in this order counts. The money budget is named by its setting, without an amount.
- **Fixes.** `text` says that the [triage command](/reference/reactions/#triage-command) runs when the reaction has one, and how Sortie escalates when the fixes are used up. When both apply, `ci` and `merge-conflict` name the command, `review` and `bot-review` the escalation.
- **Time left.** For a reaction with a `watch_ends_at`, `condition` can give the time until then, measured from when the snapshot was generated. For `review`, one `polling.interval_ms` is taken off, and `debounce_ms` too unless the comments already wait to settle.
- **Pull request.** It reads "the pull request", or its number, as in `PR #944`, when the pending reactions of the issue watch more than one.

### History member

Every `200` response carries `history`. It is `null` when the issue has no recorded run, and otherwise an object. A running issue with earlier runs serves its live detail and its `history` together.

| Member | Description |
|---|---|
| `runs` | The issue's newest runs, newest first, selected by `issue_id`. Each run has the shape described under [`GET /api/v1/runs`](#get-apiv1runs-run-history). A page holds at most 50 runs. |
| `next_cursor` | `null` when `runs` holds every run. Otherwise a cursor that continues the list on `GET /api/v1/runs?issue_id=<issue_id>&cursor=<next_cursor>`. |
| `totals` | The issue's spend over all of its runs, not only those in `runs`. |
| `hops` | The stage hop decisions of the runs in `runs`, in the same order. Runs that reached no decision add no entry. |
| `last_stage` | `null`, or an object with `chain`, the rule names of the stage chain in `next` order, and `rule`, the rule of the deciding run. The deciding run is the newest run in `runs` that no pull request reaction started and whose `rule_name` is set, so a reaction run and a recorded CI result never decide. `chain` is the chain `stage_position.chain` serves for that rule and the run's `stage_previous`, so it equals the deciding run's `stage_chain`. Always present. `null` when no run in `runs` decides, when the deciding rule is on no chain, and when the server holds no workflow shape. |
| `issue_outcome` | How the issue ended, or `null` when Sortie has not seen it end. The object each run in `runs` carries; see [Issue outcome](#issue-outcome). |

**`totals` members:**

| Member | Description |
|---|---|
| `run_count` | Every run of the issue, recorded CI results and `usage_limited` runs included, so it can be greater than `used_sessions`. |
| `unmeasured_runs` | Runs whose agent reported no token usage. |
| `tokens` | The five token members of a running row's `tokens`. Each is `null` when its sum is `0` and `tokens_complete` is `false`, so spend Sortie does not know never reads as zero. |
| `uncached_tokens` | Integer or `null`. The issue's tokens without cache reads over all of its runs: for each run, `total_tokens` less `cache_read_tokens`, floored at zero, summed. This is the count [`agent.max_tokens`](/reference/workflow-config/#agent) is compared with. `null` under the rule of the members of `tokens`. |
| `tokens_complete` | `true` when every run's `usage_completeness` is `"complete"`. When `false`, the figures in `tokens` and `uncached_tokens` are lower bounds. |
| `estimated_cost_usd` | Number or `null`. The sum of the costs recorded with the issue's runs, each priced under the rates in force when it finished. Unrounded. |
| `cost_status` | `"estimated"`, `"partial"`, `"unpriced"`, or `"unmeasured"`, with the meaning of `issue_cost_status` in the [`GET /api/v1/state` field notes](#field-notes). |
| `unmeasured_cause` | String or `null`. The `unmeasured_cause` the issue's unmeasured runs share, or `"mixed"` when they differ in cause or, for `"amounts_only"`, in the units they reported. `null` when no run is unmeasured. |
| `unmeasured_units` | The units the unmeasured runs reported, ascending, when `unmeasured_cause` is `"amounts_only"`. `[]` otherwise. |
| `vendor_amounts` | The amounts the issue's runs reported in units other than US dollars, summed per unit and never converted: one element per unit with `unit`, `amount`, and `lower_bound` (`true` when any summed amount is a lower bound). Ordered by `unit`. `[]` when there are none. |
| `agent_priced_usd` | Number or `null`. The part of `estimated_cost_usd` priced from US-dollar amounts the agent reported, the model parts whose `price_source` is `"agent"`. `null` when no part was priced that way. |
| `agent_priced_models` | The models of those parts, ascending and each listed once, `""` for a part that named no model. `[]` when there are none. |

**`hops` members:**

| Member | Description |
|---|---|
| `run_id` | The run that made the decision. |
| `chain_id` | The stage chain of that run. Omitted when empty. |
| `source_rule` | The dispatch rule of that run. |
| `target_rule` | The rule its hop decision targeted. |
| `result` | `"advanced"`, `"partial"`, `"failed"`, or `"ceiling"`. |
| `completed_at` | When the run completed. |

### Status codes

| Code | Meaning |
|---|---|
| `200 OK` | Issue found and returned. |
| `404 Not Found` | Neither the current state nor run history holds the identifier: it is not running, retrying, budget-exhausted, parked, holding a handoff, waiting on a pending reaction, or between stages, and no run was recorded under it. |
| `405 Method Not Allowed` | Any method other than `GET` (`method_not_allowed`). |
| `503 Service Unavailable` | Run history or the issue outcome could not be read (`history_unavailable`). A failed history read answers `503` for a live identifier too. |

---

## POST /api/v1/refresh: Trigger poll cycle

Requires the [`operator` role](/reference/authentication/#roles).

Queues an immediate poll and reconciliation cycle. Useful for CI integrations that push issues and want Sortie to pick them up without waiting for the next poll interval.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/refresh
```

{{% http-api route="POST /api/v1/refresh" %}}

### Field notes

`coalesced: true` means a refresh was already pending when your request arrived. The request was not lost. It merged with the existing pending signal. You don't need to retry.

`operations` lists what the request queued: `["poll", "reconcile"]` on `202`, whether or not it coalesced, and `[]` on `409`.

`outcome_text` is always present, on `202` and `409` alike. It is one sentence that states what the response confirms, and it states no effect still to come:

| Response | `outcome_text` |
|---|---|
| `202`, `coalesced` is `false` | `Tracker poll and reconciliation queued.` |
| `202`, `coalesced` is `true` | `A tracker poll and reconciliation was already queued; this request joined it.` |
| `409`, `queued` is `false` | `Nothing queued: Sortie is shutting down.` |

### Status codes

| Code | Meaning |
|---|---|
| `202 Accepted` | Refresh queued (or coalesced with a pending refresh). |
| `405 Method Not Allowed` | Used a method other than POST. |
| `409 Conflict` | Server is draining; refresh rejected. |

---

## POST /api/v1/retries/{identifier}/run: Run a scheduled retry now

Requires the [`operator` role](/reference/authentication/#roles).

Makes the scheduled retry of an issue due now. `{identifier}` is the `issue_identifier` of a `retrying` entry of [`GET /api/v1/state`](#get-apiv1state-system-state), one percent-encoded path segment, matched exactly. The route ignores the request body and the query string.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/retries/MT-650/run
```

Sortie first saves a record of the request. The new due time survives a restart, except for a retry of a pull request reaction, which Sortie does not store.

The response arrives once Sortie has taken the request: at once while Sortie is idle, otherwise at the end of the work in progress, without a fixed bound. A disconnect or a shutdown before that withdraws the request and changes nothing.

Each request that makes a retry due triggers a [change signal](#when-a-signal-arrives) and is logged at `info` as `retry made due on request`, with `principal_id`, `auth_method`, `attempt`, and the earlier due time, `replaced_due_at_ms`. A repeated request before the retry fires answers `202` and logs nothing.

{{% http-api route="POST /api/v1/retries/{identifier}/run" %}}

### What happens to the retry

The retry skips the wait for a provider's usage limit to reset, for this one firing. When something else puts it back, or Sortie restarts before it fires, the limit can hold it again. The other checks of a due retry apply, with a fresh read of the issue from the tracker.

A requested retry that is put back keeps its attempt number, also for the causes that [advance it](#retrying-entries) when a retry fires at its own time:

| Cause | The retry |
|---|---|
| No agent slot or SSH host is free | Is due again within one `polling.interval_ms`, or as soon as one is freed. |
| A spend ceiling is reached | Is due again after one `polling.interval_ms`, possibly later than before the request. Its `error` stays. |
| Another temporary cause, such as a failed tracker read or a paused reaction retry | Returns to its earlier due time, or is due at once when that has passed. |
| A reaction retry has been paused for 30 minutes or more | Ends. |
| A session, token, or money budget is used up | Ends. The issue is in `budget_exhausted`. |
| The issue rules out a run, for example because it is gone or in a terminal state | Ends. Unless a reaction started it, it also ends when the issue is parked, blocked, or not active. |

### Field notes

A `404` means that no retry is scheduled for the identifier: the issue is unknown, it has no queued retry, or its retry ran or was released before Sortie took the request.

A `409` means that Sortie is shutting down, or began to before it took the request. Nothing changes.

| Field | Description |
|---|---|
| `queued` | `true` on `202`, `false` on `409`. |
| `requested_at` | When Sortie received the request, UTC. |
| `issue_id` | The tracker's internal ID of the issue. `202` only. |
| `issue_identifier` | The identifier the retry carries. `202` only. |
| `display_identifier` | The issue's display identifier. Present on `202` only when the issue has one. |
| `attempt` | The retry's attempt number, unchanged by the request. `202` only. |
| `outcome_text` | One sentence that states what the response confirms. Always present on `202` and `409`. It states no effect still to come, because whether the retry starts is decided after the response. |

`outcome_text` names the issue by `display_identifier` when present, and by `issue_identifier` otherwise:

| Response | `outcome_text` |
|---|---|
| `202` | `Retry 3 of MT-650 is due now.` |
| `409` | `Nothing queued: Sortie is shutting down.` |

### Status codes

| Code | Meaning |
|---|---|
| `202 Accepted` | The retry is due now. |
| `404 Not Found` | No retry is scheduled for the identifier (`retry_not_found`). |
| `405 Method Not Allowed` | Used a method other than POST. |
| `409 Conflict` | Sortie is shutting down; nothing changed. |
| `500 Internal Server Error` | Sortie could not save the request; nothing changed (`retry_not_saved`). |
| `503 Service Unavailable` | Sortie did not take the request; nothing changed (`retry_now_unavailable`). |

---

## POST /api/v1/reactions/{identifier}/{kind}/check: Check a pending reaction now

Requires the [`operator` role](/reference/authentication/#roles).

Makes the next check of a pending pull request reaction due now, so the reaction checks its pull request on the next poll tick instead of at its scheduled time. `{identifier}` is the `issue_identifier` and `{kind}` is the `kind` of a row of `pending_reactions` in [`GET /api/v1/state`](#get-apiv1state-system-state), each one path segment that a client percent-encodes, matched exactly. The route takes `kind`, not `config_key`, because `label-review` and `label-fix` share one key. The route ignores the request body and the query string.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/reactions/MT-653/ci/check
```

The request moves `next_poll_at` of the row to the time Sortie takes the request when that time is later, and changes nothing else about the reaction. A reaction that is already due is left as it is, and the request still answers `202`. The request starts no agent and writes nothing to the tracker or the pull request.

Before it moves a check, Sortie saves a record of the request. When that save fails, the check keeps its time and the route answers `500` with `check_not_saved`. The reaction itself is kept in memory, so a restart drops the new time.

The check runs on the next poll tick, or on a refresh before it. The route runs no tick and dispatches no new issues. The check follows every rule of the reaction's kind, among them the review debounce, the retry slot, the triage command, the limit on tries and the escalation at it, and the watch window. What the check finds is handled as it is at the reaction's due time.

When the check keeps the reaction pending and starts before the time the request replaced, `next_poll_at` goes back to that time, and the backoff count goes back to the lower of the count the check leaves and the count before the request. A check that starts at or after the replaced time is one the reaction had without the request, so its own schedule stands. A request never leaves the next check later, or the backoff count higher, than without the request.

The response arrives once Sortie has taken the request: at once while Sortie is idle, and at the end of the work in progress otherwise. The wait has no fixed bound. A client that disconnects while it waits, or a shutdown that begins, withdraws the request and changes nothing. The answer is `202 Accepted` and not `200 OK`, because the check runs after the response is written.

Each request that moves a check forward is logged at `info` as `reaction check made due on request`, with the caller in `principal_id` and `auth_method`, the `reaction_kind`, and the `replaced_next_poll_at` the request replaced, and it triggers a [change signal](#get-apiv1events-change-signals-and-agent-events). A request for a reaction that is already due logs nothing and triggers no signal.

{{% http-api route="POST /api/v1/reactions/{identifier}/{kind}/check" %}}

### Field notes

No pending reaction of that kind exists for the identifier. The issue is unknown, `{kind}` is not a reaction kind, the issue has no reaction of that kind, or the reaction left the pending set before Sortie took the request. [`GET /api/v1/state`](#get-apiv1state-system-state) shows what became of it.

If Sortie is shutting down, or began to before it took the request, nothing changes.

| Field | Description |
|---|---|
| `queued` | `true` on `202`, `false` on `409`. |
| `requested_at` | When Sortie received the request, UTC. |
| `issue_id` | The tracker's internal ID of the issue. `202` only. |
| `issue_identifier` | The identifier the reaction carries. `202` only. |
| `display_identifier` | The issue's display identifier. Present on `202` only when the issue has one. |
| `kind` | The reaction's `kind`. `202` only. |
| `pull_request` | The pull request the reaction watches, with `number` and `repository` (`owner/repo`, masked as in `pending_reactions`). `202` only. |
| `outcome_text` | One sentence that states what the response confirms. Always present on `202` and `409`. It states no effect still to come, because what the check finds is decided after the response. |

`outcome_text` names the issue by `display_identifier` when present, and by `issue_identifier` otherwise. It names the kind in words: `CI`, `review comments`, `bot review`, `auto-merge`, `the merge conflict`, `merge completion`, `the review label command`, or `the fix label command`.

| Response | `outcome_text` |
|---|---|
| `202` | `MT-653: a check of PR #931 for CI is queued for the next poll tick.` |
| `409` | `Nothing queued: Sortie is shutting down.` |

### Status codes

| Code | Meaning |
|---|---|
| `202 Accepted` | The reaction's next check is due now. |
| `404 Not Found` | No pending reaction of that kind exists for the identifier (`reaction_not_found`). |
| `405 Method Not Allowed` | Used a method other than POST. |
| `409 Conflict` | Sortie is shutting down; nothing changed. |
| `500 Internal Server Error` | Sortie could not save the request; nothing changed (`check_not_saved`). |
| `503 Service Unavailable` | Sortie did not take the request; nothing changed (`check_now_unavailable`). |

---

## POST /api/v1/attention/{id}/acknowledge: Acknowledge an attention item

Requires the [`operator` role](/reference/authentication/#roles).

Records that a person has seen an item of the `attention` list of [`GET /api/v1/state`](#get-apiv1state-system-state). `{id}` is the `id` of a current item. The route ignores the request body and the query string.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/attention/9ee206201099385b431c9bb01911553f/acknowledge
```

Acknowledging changes the item and nothing else. The item stays in the list with `acknowledged_at` set, it stops counting in `counts.attention`, and the cause, the issue, and the agent are untouched. The item disappears when its cause clears, as any item does. A new cause, such as a later park of the same issue, is a different item with a different `id` and is not acknowledged.

Sortie saves the acknowledgement before it changes its state in memory, so a response of `200` means the acknowledgement survives a restart. A request for an item that is already acknowledged answers `200` with `already_acknowledged` set to `true`, keeps the first `acknowledged_at`, and saves nothing. A request for an item that does not exist, because its cause cleared or the `id` is wrong, writes nothing.

The response arrives once Sortie has taken the request: at once while Sortie is idle, and at the end of the work in progress otherwise. The wait has no fixed bound. A client that disconnects while it waits, or a shutdown that begins, withdraws the request and changes nothing.

Each request that records an acknowledgement is logged at `info` as `attention item acknowledged`, with the `item_id` and the `kind`, and it triggers a [change signal](#get-apiv1events-change-signals-and-agent-events).

{{% http-api route="POST /api/v1/attention/{id}/acknowledge" %}}

### Field notes

If Sortie is shutting down, or began to before it took the request, nothing changes.

| Field | Description |
|---|---|
| `acknowledged` | `true` on `200`, `false` on `409`. |
| `already_acknowledged` | `true` when the item was acknowledged before this request. |
| `requested_at` | When Sortie received the request, UTC. |
| `id`, `kind` | The item's `id` and `kind`. `200` only. |
| `issue_id`, `issue_identifier`, `display_identifier` | The issue the item names, as the item serves them. `200` only, each omitted when the item has none, which is every item about the process. |
| `acknowledged_at` | When the item was first acknowledged, UTC. On a repeat request it is the time of the first one. `200` only. |
| `outcome_text` | One sentence that states what the response confirms. Always present on `200` and `409`. |

`outcome_text` names the issue by `display_identifier` when present, and by `issue_identifier` otherwise. An item about the process carries no key, and its sentence reads `Acknowledged: <reason_text>. ...`. The `<reason_text>` is the item's `reason_text`.

| Response | `outcome_text` |
|---|---|
| `200`, `already_acknowledged` is `false` | `Acknowledged MT-652 (Parked: the agent needs a person). It comes back only if a new cause appears.` |
| `200`, `already_acknowledged` is `true` | `Already acknowledged MT-652 (Parked: the agent needs a person). It comes back only if a new cause appears.` |
| `409` | `Nothing acknowledged: Sortie is shutting down.` |

### Status codes

| Code | Meaning |
|---|---|
| `200 OK` | The item is acknowledged, now or before. |
| `404 Not Found` | No current item has the `id` (`attention_item_not_found`). |
| `405 Method Not Allowed` | Used a method other than POST. |
| `409 Conflict` | Sortie is shutting down; nothing changed. |
| `500 Internal Server Error` | Sortie could not save the acknowledgement; nothing changed (`acknowledgement_not_saved`). |
| `503 Service Unavailable` | Sortie did not take the request; nothing changed (`acknowledge_unavailable`). |

---

## GET /api/v1/events: Change signals and agent events

Requires the [`viewer` role](/reference/authentication/#roles).

Streams a signal each time something the JSON API serves changes, so a client can refetch what it shows instead of polling on a timer, and streams the agent events of each run the client names with `run`. The response is a [server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) stream that stays open until the client disconnects, the HTTP server shuts down, or the [access of its caller](#access-of-an-open-stream) ends or cannot be checked. A change signal carries no data: it names no issue and no agent message. An agent event carries what [`GET /api/v1/runs/{dispatch_id}/events`](#get-apiv1runsdispatch_idevents-run-events) serves for the same event.

A caller with the `viewer` role can read the agent events of every retained run.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -N 'http://localhost:7678/api/v1/events?run=RLQFSIOFERWGDW2HZY45W55VXK:40'
```

```text
id: 1792000000000000000;RLQFSIOFERWGDW2HZY45W55VXK:40
event: change
data: {}

id: 1792000000000000000;RLQFSIOFERWGDW2HZY45W55VXK:41
event: agent_event
data: {"dispatch_id":"RLQFSIOFERWGDW2HZY45W55VXK","seq":41,"at":"2026-03-26T14:29:31Z","event":"tool_result","message":"","tool_name":"Bash","tool_kind":"shell","tool_argument":"go test ./...","duration_ms":2400,"tool_error":false,"text":"Ran go test ./... in 2.4s.","tool_line":"go test ./..."}

id: 1792000000000000000;RLQFSIOFERWGDW2HZY45W55VXK:42
event: agent_event
data: {"dispatch_id":"RLQFSIOFERWGDW2HZY45W55VXK","seq":42,"at":"2026-03-26T14:29:59Z","event":"turn_completed","message":"Working on tests","usage":{"input_tokens":12500,"output_tokens":3200,"total_tokens":15700,"cache_read_tokens":8400,"cache_write_tokens":1200},"text":"Turn completed: Working on tests."}

id: 1792000000000000000;RLQFSIOFERWGDW2HZY45W55VXK:42
event: run_ended
data: {"dispatch_id":"RLQFSIOFERWGDW2HZY45W55VXK","last_seq":42}

id: 1792000000000000004;RLQFSIOFERWGDW2HZY45W55VXK:42
event: change
data: {}

```

The stream opens with a `change`, then writes the retained events after `seq` 40, then each new one. When the run ends, `run_ended` follows its last event. Without `run`, the stream carries change signals and heartbeats only.

### Query parameters

| Parameter | Value | Selects |
|---|---|---|
| `run` | `<dispatch_id>` or `<dispatch_id>:<seq>` | A run whose agent events the stream carries. The `dispatch_id` is the one a [running row](#field-notes) or a [run](#get-apiv1runs-run-history) carries. Without `<seq>` the stream starts with every retained event of the run; with it, the stream starts after that `seq`. A `seq` above the run's newest `seq` reads as the newest. Repeat the parameter once per run, up to 16 times. |

A dispatch ID has 1 to 64 characters, each from `A` to `Z` or `2` to `7`. A `seq` has 1 to 19 decimal digits and fits a signed 64-bit integer. An empty `run` value, a value in any other form, a dispatch ID named twice, and more than 16 `run` parameters answer `400` with `invalid_parameter` and open no stream. The message names the broken rule. Every other query parameter is ignored.

{{% http-api route="GET /api/v1/events" %}}

### Events

| Event | When |
|---|---|
| `change` | Something the API serves changed, or the stream opened and the client does not hold the [current revision](#reconnecting). |
| `heartbeat` | Every 15 seconds on every open stream, whether or not anything changed. |
| `agent_event` | One for each retained event of a subscribed run after its cursor, then one for each new event as Sortie keeps it, in `seq` order. |
| `run_ended` | The run has ended, and the stream has sent every retained event after the cursor. `last_seq` is the `seq` of the run's newest retained event. |
| `reset`, `reason` `cursor_expired` | The events between the cursor and `first_seq` are no longer retained. |
| `reset`, `reason` `not_retained` | Sortie has no events for the run. |

#### Frame IDs

The `id` of a frame is a revision, followed by `;<dispatch_id>:<seq>` for each run the stream carries, in the order of the `run` parameters.

- **Revision:** an opaque decimal number that rises with every change. Only a `change` moves it on a stream. Other frames repeat the one of the last `change` or, before any, of the `Last-Event-ID` the stream opened with. After a restart, an earlier revision no longer matches, unless the host's clock was set back.
- **`<seq>`:** the `seq` of the run's last `agent_event` on the stream, or before any, the cursor the subscription started from. [Agent events](#agent-events) gives its value after `run_ended` and a reset.

### Agent events

Agent event frames are not coalesced and are not held to one per second. Sortie writes a run's new events as soon as the stream wakes, which it does with the `change` that every agent event produces. A running run that has kept no event yet gets no frame until its first one.

After `run_ended` the run stays in the `id` with `last_seq` as its cursor, so a reconnect with that `id` and the same `run` parameters replays no event and gets `run_ended` again.

A `cursor_expired` reset is followed on the same stream by every retained event of the run, from `first_seq`, and its `id` carries `first_seq` minus one as the run's cursor. A subscription without a cursor to a run whose oldest retained event is above `seq` 1 starts with this reset. A stream that reads too slowly to keep up with a running run's [retention limit](#what-sortie-keeps) gets it too. Sortie no longer has the missing events.

```text
id: 1792000000000000000;RLQFSIOFERWGDW2HZY45W55VXK:200
event: reset
data: {"dispatch_id":"RLQFSIOFERWGDW2HZY45W55VXK","reason":"cursor_expired","first_seq":201}

```

A `not_retained` reset follows the rule of the [run events route's](#get-apiv1runsdispatch_idevents-run-events) `404`: no run carries the dispatch ID, the run kept no event, or its events were pruned, are still waiting to be written, or were lost. The run leaves the `id` and no other frame of it follows on that stream.

```text
id: 1792000000000000000
event: reset
data: {"dispatch_id":"RLQFSIOFERWGDW2HZY45W55VXK","reason":"not_retained"}

```

When the stored events of an ended run cannot be read, the stream writes nothing for that run, keeps its cursor in the `id`, and reads them again at the next heartbeat. The other runs and the change signals continue meanwhile. The run events route answers the same run `503`.

### When a signal arrives

A stream receives a `change` after each of these:

- A poll tick, a refresh, a worker exit, a retry, a request that makes a retry due, a request that makes a reaction check due, or a request that acknowledges an attention item.
- Every message from a running agent session, so token counts and the latest message reach a client within a second.
- The start of shutdown.
- Each time the file watcher loads `WORKFLOW.md`, whether the load succeeds or fails.

A stream carries at most one `change` per second. The first change after a quiet second arrives at once. Changes made during the following second arrive together as one signal when that second ends. Values that move with the clock alone, such as elapsed times computed from `started_at` and `agent_totals.seconds_running`, produce no signal.

### Reconnecting

A stream opens with a `200` and flushes its headers at once. Sortie then sends one `change` immediately, unless the request carries a `Last-Event-ID` header whose text before the first `;` equals the current revision. In that case Sortie sends no `change` until the next change. A missing header, a stale value, or a value from before a restart all get the immediate `change`, so a client refetches after any gap.

For each run the `run` parameters name, a cursor that `Last-Event-ID` carries replaces the cursor of the query, so the stream resumes after the last event the client received. The query alone decides which runs the stream carries: a cursor in the header for a run the query does not name is ignored. A header part that is not `<dispatch_id>:<seq>` is ignored, the first part for a run counts, and the header never causes a `400`.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -N -H @- \
  -H 'Last-Event-ID: 1792000000000000004;RLQFSIOFERWGDW2HZY45W55VXK:42' \
  'http://localhost:7678/api/v1/events?run=RLQFSIOFERWGDW2HZY45W55VXK'
```

A browser's `EventSource` sends `Last-Event-ID` and reconnects after a dropped connection on its own. A client that is not a browser echoes back the `id` of the last frame it received.

### Access of an open stream

Sortie checks the caller of an open stream again every 15 seconds, before it writes the heartbeat. It also checks at once after a request that can change access, such as a sign-out, a role change, a disabled account, or a revoked token, whether the request came through the API or from `sortie admin`. Each check asks what Sortie asked when the stream opened. A check does not extend a session, and it counts as a use of an API token.

Sortie closes the stream when the caller no longer has access and when it cannot read its database to find out. No event says which. The next request does:

| Answer to the next request | Cause | What the client does |
|---|---|---|
| `401` or `403` | Access has ended. | Stops until it has another credential or role. |
| `503` with `authentication_unavailable` | Sortie cannot check access at the moment. | Waits and opens the stream again. |
| `200` | The cause has passed, or the stream closed for another reason. | Continues. |

A stream keeps the credential it was opened with. After a token is replaced, the client opens a new stream with the new token before the old one is revoked or expires.

### Client guidance

Sortie does not enforce the following; it is how a consumer stays correct:

- Refetch on every `change`, and ignore `heartbeat` for data. Because signals are coalesced to one per second, a `change` means "something moved since your last fetch", not "one thing moved".
- Treat a stream that has delivered no event for 45 seconds, three heartbeat intervals, as dead. Close it and open a new one. A connection can die without the client being told, for example when a laptop wakes holding a socket the server dropped while it slept.
- After a failure that closes the stream for good, such as a non-`200` answer or a proxy `502`, wait before reopening and lengthen the wait while new attempts keep failing. A browser does not retry after a non-`200` answer, so the client has to. After `401` or `403`, another try with the same credential gets the same answer until an administrator changes something.
- A new stream opened after such a failure carries no `Last-Event-ID`. Write the last `seq` the client holds for each run into that run's `run` parameter, so no event arrives twice or goes missing.
- After a `cursor_expired` reset, keep the events already held and show the gap before `first_seq`.

### Shutdown and slow clients

When the HTTP server begins to shut down, Sortie ends every open stream, including one in the middle of writing agent events, before its next frame, so a connected client does not hold up the [shutdown sequence](/reference/cli/#signals). A stream opened during that window still answers `200` and ends at once.

Each frame has its own write deadline of 2 seconds. A client that stops reading is dropped once Sortie cannot write to it within 2 seconds, and it delays no other client and no agent. A client that keeps reading is never dropped, however long the retained events of its runs take to send. The server's 10-second write timeout does not apply to an open stream.

### Reverse proxies and browsers

The response carries `Cache-Control: no-cache` and `X-Accel-Buffering: no`, which nginx honors to stop buffering the stream. Set the proxy's read timeout above 15 seconds, or it closes a stream that the heartbeat would have kept alive.

Over plain HTTP/1.1 a browser allows about six connections per origin across all its tabs, and every open stream holds one. Share one stream across tabs rather than opening one per tab.

A browser's `EventSource` cannot send an `Authorization` header, so a page uses the session cookie. A program sends its token in the header, as on every other route.

### Status codes

| Code | Meaning |
|---|---|
| `200 OK` | The stream is open. Content type is `text/event-stream`. |
| `400 Bad Request` | A `run` parameter broke the rules for its value (`invalid_parameter`). No stream opens. |
| `405 Method Not Allowed` | Used a method other than GET. The answer is the usual JSON error envelope with `Allow: GET`. |
| `503 Service Unavailable` | Sortie could not read its database to check the caller (`authentication_unavailable`). No stream opens. |

---

## Sign-in, user, and token routes

| Route | Task |
|---|---|
| [`POST /api/v1/auth/sign-in`](#post-apiv1authsign-in-sign-in) | Sign in with a name and a password |
| [`POST /api/v1/auth/exchange`](#post-apiv1authexchange-set-a-password-with-a-link) | Set a password with a setup, invite, or reset link |
| [`POST /api/v1/auth/sign-out`](#post-apiv1authsign-out-sign-out) | End a session |
| [`GET /api/v1/auth/tokens`](#get-apiv1authtokens-list-your-api-tokens) | List your personal API tokens |
| [`POST /api/v1/auth/tokens`](#post-apiv1authtokens-create-your-api-token) | Create a personal API token |
| [`POST /api/v1/auth/tokens/{token_id}/revoke`](#post-apiv1authtokenstoken_idrevoke-revoke-your-api-token) | Revoke a personal API token |
| [`GET /api/v1/users`](#get-apiv1users-list-users) | List users |
| [`POST /api/v1/users`](#post-apiv1users-create-a-user) | Create a user |
| [`POST /api/v1/users/{id}/role`](#post-apiv1usersidrole-change-a-users-role) | Change a user's role |
| [`POST /api/v1/users/{id}/invite`](#post-apiv1usersidinvite-issue-an-invite-link) | Issue an invite link |
| [`POST /api/v1/users/{id}/reset`](#post-apiv1usersidreset-issue-a-reset-link) | Issue a reset link |
| [`POST /api/v1/users/{id}/disable`](#post-apiv1usersiddisable-disable-a-user) | Disable a user |
| [`GET /api/v1/service-accounts`](#get-apiv1service-accounts-list-service-accounts) | List service accounts |
| [`POST /api/v1/service-accounts`](#post-apiv1service-accounts-create-a-service-account) | Create a service account |
| [`POST /api/v1/service-accounts/{id}/role`](#post-apiv1service-accountsidrole-change-a-service-accounts-role) | Change a service account's role |
| [`POST /api/v1/service-accounts/{id}/disable`](#post-apiv1service-accountsiddisable-disable-a-service-account) | Disable a service account |
| [`GET /api/v1/service-accounts/{id}/tokens`](#get-apiv1service-accountsidtokens-list-api-tokens) | List API tokens |
| [`POST /api/v1/service-accounts/{id}/tokens`](#post-apiv1service-accountsidtokens-issue-an-api-token) | Issue an API token |
| [`POST /api/v1/service-accounts/{id}/tokens/{token_id}/revoke`](#post-apiv1service-accountsidtokenstoken_idrevoke-revoke-an-api-token) | Revoke an API token |

The user and service account routes, including the tokens of service accounts, require the `admin` role. While sign-in is off, a caller without a credential holds at most the `operator` role, so these routes need a credential then too. The routes under `/api/v1/auth/tokens` act on the signed-in user alone and require a session.

[`sortie admin`](/reference/cli/#admin) does the tasks of the user, service account, and token routes from the machine that runs Sortie, including the personal tokens of any user.

### Request bodies

A route that takes a request body checks it in this order. Every other route ignores the body.

| Order | Rule | Status | `code` |
|---|---|---|---|
| 1 | `Content-Type` is `application/json`. Parameters such as `charset` are ignored. | `415` | `unsupported_media_type` |
| 2 | The body is not larger than 8 KiB. | `413` | `body_too_large` |
| 3 | The body is one JSON object in UTF-8. Every value is a string, and every member is one that the route takes. | `400` | `invalid_body` |

A required member that is missing counts as an empty string and gets the refusal of an empty value, such as `invalid_role` for `role`. An optional member that is present and empty is refused by its own rule, so a client leaves out a member it does not need.

### Failed writes

When Sortie cannot use its database while it serves one of these routes, it answers `503` with `authentication_unavailable`. For a `POST` request, the message then says that the request may or may not have taken effect. The list routes show the state of users, service accounts, and tokens.

---

## POST /api/v1/auth/sign-in: Sign in

Requires no credential.

Starts a session for a user and sets the session cookie. When the request carries the cookie of an open session, that session ends. The dashboard signs in with this route. A program uses an API token.

```sh
curl -c cookies -H 'Content-Type: application/json' \
  -d @sign-in.json http://localhost:7678/api/v1/auth/sign-in
```

{{% http-api route="POST /api/v1/auth/sign-in" %}}

### Field notes

| Field | Description |
|---|---|
| `name` | The user name. Letter case does not distinguish names. |
| `password` | The password. |

A success has no body. Its `Set-Cookie` header holds the session cookie.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The session is open. |
| `401 Unauthorized` | `sign_in_refused` | The name and the password do not match, the user is disabled or has no password, or Sortie refuses every try for this user for a while after [several failures](/reference/authentication/#names-and-passwords). The answer does not say which. |
| `503 Service Unavailable` | `sign_in_busy` | Too many sign-ins run at once. The try does not count as a failure. The header `Retry-After: 5` gives the seconds to wait. |

---

## POST /api/v1/auth/exchange: Set a password with a link

Requires no credential.

Spends a [setup, invite, or reset link](/reference/authentication/#setup-invite-and-reset-links), sets the password of its user, ends the earlier sessions of that user, and starts a session. A link that replaces a password also [revokes the personal tokens](/reference/authentication/#limits-and-end) of that user. A setup link creates the first administrator and turns sign-in on.

```sh
curl -c cookies -H 'Content-Type: application/json' \
  -d @exchange.json http://localhost:7678/api/v1/auth/exchange
```

{{% http-api route="POST /api/v1/auth/exchange" %}}

### Field notes

| Field | Description |
|---|---|
| `token` | The part of the link after `#`. |
| `name` | The name of the first administrator, 1 to 254 characters under the [rules for names](/reference/authentication/#names-and-passwords). A setup link needs it. An invite or reset link has a user already and refuses a name. |
| `password` | The new password, [15 to 256 characters](/reference/authentication/#names-and-passwords). |

A success has no body. Its `Set-Cookie` header holds the session cookie.

Sortie checks the link first, then the name, then the password. An unused invite or reset link with an empty `password` therefore gets `invalid_password_length` with the name of its user in `user_name`, and the link still works.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The password is set and the session is open. |
| `400 Bad Request` | `invalid_body` | An invite or reset link came with a `name`, or the [body](#request-bodies) is malformed. The link still works. |
| `400 Bad Request` | `invalid_user_name` | The `name` for a setup link is missing or breaks the rules. The link still works. |
| `400 Bad Request` | `invalid_password_length` | The password is too short or too long. The link still works. |
| `401 Unauthorized` | `link_not_valid` | The link was used, was replaced, or has expired. |
| `409 Conflict` | `user_name_taken` | A user has the `name` already. The link still works. |
| `500 Internal Server Error` | `session_not_started` | The password is set and the link is spent, but no session started. Signing in with the new password starts one. |
| `503 Service Unavailable` | `sign_in_busy` | Too many sign-ins run at once. The link still works. The header `Retry-After: 5` gives the seconds to wait. |
| `503 Service Unavailable` | `authentication_unavailable` | Sortie could not use its database. The password may or may not have been set. |

---

## POST /api/v1/auth/sign-out: Sign out

Requires a credential, with any role.

Ends the session of the cookie that the request carries and clears the cookie. With an API token and no session cookie, the request succeeds and ends nothing.

```sh
curl -X POST -b cookies -c cookies \
  -H 'Origin: http://localhost:7678' http://localhost:7678/api/v1/auth/sign-out
```

{{% http-api route="POST /api/v1/auth/sign-out" %}}

### Field notes

The example sends an `Origin` header, because a session cookie alone does not pass the [`origin_required` check](#how-a-request-is-checked). A browser sends the header itself.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The session has ended. The body is empty. |

---

## GET /api/v1/auth/tokens: List your API tokens

Requires a [session](/reference/authentication/#sessions) of a signed-in user, with any role. An API token gets `403` with `session_required`.

Returns every personal token of the signed-in user, revoked and expired ones included, ordered by name without regard to letter case. It does not return the tokens themselves. The examples read the session from the file `cookies`, which [sign-in](#post-apiv1authsign-in-sign-in) writes.

```sh
curl -b cookies http://localhost:7678/api/v1/auth/tokens
```

{{% http-api route="GET /api/v1/auth/tokens" %}}

### Field notes

The members of each entry are those of a [service account token](#get-apiv1service-accountsidtokens-list-api-tokens). `revoked_at` is also set when a password reset or a disabled user ended the token.

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` |  | Tokens returned. |
| `403 Forbidden` | `session_required` | The request carried an API token. |

---

## POST /api/v1/auth/tokens: Create your API token

Requires a [session](/reference/authentication/#sessions) of a signed-in user, with any role. An API token gets `403` with `session_required`.

Creates a personal token, which acts as the signed-in user. The response is the one place where Sortie shows the token. Because the request changes something and carries a session cookie, it needs an `Origin` or `Sec-Fetch-Site` header.

```sh
curl -b cookies -H 'Origin: http://localhost:7678' -H 'Content-Type: application/json' \
  -d '{"name":"report","role":"viewer","expires_at":"2027-06-30T00:00:00Z"}' http://localhost:7678/api/v1/auth/tokens
```

{{% http-api route="POST /api/v1/auth/tokens" %}}

### Field notes

The [request body](#request-bodies) has the members of a [service account token](#post-apiv1service-accountsidtokens-issue-an-api-token) request. The one difference is that a `role` above the role of the user is refused.

```json
{"id":"<token ID>","name":"report","role":"viewer","created_at":"2027-01-01T21:30:05.482913Z","expires_at":"2027-06-30T00:00:00Z","last_used_at":null,"revoked_at":null,"declared":false,"token":"sortie_pat_<48 hexadecimal digits>"}
```

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `201 Created` |  | The token is created. |
| `400 Bad Request` | `invalid_token_name` | The `name` is missing or breaks the rules. |
| `400 Bad Request` | `invalid_role` | The `role` is not a role, or is above the role of the user. |
| `400 Bad Request` | `invalid_expiry` | The `expires_at` is present and is not an RFC 3339 time in the future. |
| `401 Unauthorized` | `authentication_required` | The session ended while Sortie served the request. No token was created. |
| `403 Forbidden` | `session_required` | The request carried an API token. |
| `409 Conflict` | `user_disabled` | The user was disabled while Sortie served the request. |

---

## POST /api/v1/auth/tokens/{token_id}/revoke: Revoke your API token

Requires a [session](/reference/authentication/#sessions) of a signed-in user, with any role. An API token gets `403` with `session_required`.

Revokes one personal token of the signed-in user. Sortie refuses it from the next request on, and an open event stream of the token closes. Revoking a revoked token succeeds and changes nothing. `{token_id}` is the `id` from the list, not the token itself. Because the request changes something and carries a session cookie, it needs an `Origin` or `Sec-Fetch-Site` header.

```sh
curl -X POST -b cookies -H 'Origin: http://localhost:7678' \
  http://localhost:7678/api/v1/auth/tokens/Y3L6JSDAFQALAOSYMLUFPWCUQH/revoke
```

{{% http-api route="POST /api/v1/auth/tokens/{token_id}/revoke" %}}

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The token is revoked. The body is empty. |
| `403 Forbidden` | `session_required` | The request carried an API token. |
| `404 Not Found` | `token_not_found` | The signed-in user has no token with the `token_id`. |

---

## GET /api/v1/users: List users

Requires the [`admin` role](/reference/authentication/#roles).

Returns every user, disabled ones included, ordered by name without regard to letter case.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/users
```

{{% http-api route="GET /api/v1/users" %}}

### Field notes

| Field | Description |
|---|---|
| `id` | The ID that the other user routes take in the path. It does not change. |
| `name` | The user name as it was written when the user was created. |
| `role` | `viewer`, `operator`, or `admin`. `null` for a user who holds none. |
| `disabled` | `true` once the user is disabled. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` |  | Users returned. |

---

## POST /api/v1/users: Create a user

Requires the [`admin` role](/reference/authentication/#roles).

Creates a user with a role and without a password. The user sets one with an [invite link](#post-apiv1usersidinvite-issue-an-invite-link).

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -H 'Content-Type: application/json' \
    -d '{"name":"bob","role":"operator"}' http://localhost:7678/api/v1/users
```

{{% http-api route="POST /api/v1/users" %}}

### Field notes

Request body:

| Field | Description |
|---|---|
| `name` | 1 to 254 characters under the [rules for names](/reference/authentication/#names-and-passwords). Letter case does not distinguish names, and a disabled user keeps its name. |
| `role` | `viewer`, `operator`, or `admin`, in lowercase. |

The response has the members of an entry of [`GET /api/v1/users`](#get-apiv1users-list-users).

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `201 Created` |  | The user exists. |
| `400 Bad Request` | `invalid_user_name` | The `name` is missing or breaks the rules. |
| `400 Bad Request` | `invalid_role` | The `role` is missing or is not a role. |
| `409 Conflict` | `user_name_taken` | A user has this name, in any letter case. |

---

## POST /api/v1/users/{id}/role: Change a user's role

Requires the [`admin` role](/reference/authentication/#roles).

Gives the user another role, which applies from the next request of that user. `{id}` is the `id` of a user.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -H 'Content-Type: application/json' \
    -d '{"role":"viewer"}' http://localhost:7678/api/v1/users/VCYRAWK3D7CCAMNNOO6OOFHA7I/role
```

{{% http-api route="POST /api/v1/users/{id}/role" %}}

### Field notes

| Field | Description |
|---|---|
| `role` | `viewer`, `operator`, or `admin`, in lowercase. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The user has the role. The body is empty. |
| `400 Bad Request` | `invalid_role` | The `role` is missing or is not a role. |
| `404 Not Found` | `user_not_found` | No user has the `id`. |
| `409 Conflict` | `user_disabled` | The user is disabled. |
| `409 Conflict` | `last_administrator` | The change would leave no administrator. |

---

## POST /api/v1/users/{id}/invite: Issue an invite link

Requires the [`admin` role](/reference/authentication/#roles).

Returns a link with which the user sets a password. The link works once and replaces the unused link of that user. Sortie does not send it. `{id}` is the `id` of a user.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/users/VCYRAWK3D7CCAMNNOO6OOFHA7I/invite
```

{{% http-api route="POST /api/v1/users/{id}/invite" %}}

### Field notes

| Field | Description |
|---|---|
| `link` | The link, which ends in `/ui/invite#<token>`. With `server.public_url`, it starts with the scheme and host of that address. Without it, `link` is a path, to which the client adds the address people use. |
| `expires_at` | When the link stops working, 24 hours after the request, in UTC. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `201 Created` |  | The link is issued. |
| `404 Not Found` | `user_not_found` | No user has the `id`. |
| `409 Conflict` | `user_disabled` | The user is disabled. |

---

## POST /api/v1/users/{id}/reset: Issue a reset link

Requires the [`admin` role](/reference/authentication/#roles).

Returns a link with which the user sets a new password. The old password, the open sessions, and the personal tokens work until the link is used. The link works once, also while failed sign-ins make the user wait, and replaces the unused link of that user. Sortie does not send it. `{id}` is the `id` of a user.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/users/VCYRAWK3D7CCAMNNOO6OOFHA7I/reset
```

{{% http-api route="POST /api/v1/users/{id}/reset" %}}

### Field notes

| Field | Description |
|---|---|
| `link` | The link, which ends in `/ui/reset#<token>`. With `server.public_url`, it starts with the scheme and host of that address. Without it, `link` is a path, to which the client adds the address people use. |
| `expires_at` | When the link stops working, 24 hours after the request, in UTC. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `201 Created` |  | The link is issued. |
| `404 Not Found` | `user_not_found` | No user has the `id`. |
| `409 Conflict` | `user_disabled` | The user is disabled. |

---

## POST /api/v1/users/{id}/disable: Disable a user

Requires the [`admin` role](/reference/authentication/#roles).

Disables the user for good and ends the sessions, the personal tokens, and the unused link of that user. No route enables a user again. Disabling a disabled user succeeds and changes nothing. `{id}` is the `id` of a user.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/users/VCYRAWK3D7CCAMNNOO6OOFHA7I/disable
```

{{% http-api route="POST /api/v1/users/{id}/disable" %}}

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The user is disabled. The body is empty. |
| `404 Not Found` | `user_not_found` | No user has the `id`. |
| `409 Conflict` | `last_administrator` | The user is the only administrator. |

---

## GET /api/v1/service-accounts: List service accounts

Requires the [`admin` role](/reference/authentication/#roles).

Returns every service account, disabled ones included, ordered by name without regard to letter case.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/service-accounts
```

{{% http-api route="GET /api/v1/service-accounts" %}}

### Field notes

| Field | Description |
|---|---|
| `id` | The ID that the other service account routes take in the path. It does not change. |
| `name` | The name as it was written when the account was created. |
| `role` | `viewer`, `operator`, or `admin`. `null` for an account that holds none. |
| `disabled` | `true` while the account is disabled. |
| `declared` | `true` once an [`access` block](/reference/workflow-config/#access) has named the account. It stays `true` after the entry is removed. |
| `last_used_at` | The latest use of any token of the account, in UTC. Sortie records the use of a token at most once a minute. `null` until the first use. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` |  | Service accounts returned. |

---

## POST /api/v1/service-accounts: Create a service account

Requires the [`admin` role](/reference/authentication/#roles).

Creates a service account with a role and without a token. The account calls Sortie with a token from [`POST /api/v1/service-accounts/{id}/tokens`](#post-apiv1service-accountsidtokens-issue-an-api-token).

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -H 'Content-Type: application/json' \
    -d '{"name":"dashboard-sync","role":"viewer"}' http://localhost:7678/api/v1/service-accounts
```

{{% http-api route="POST /api/v1/service-accounts" %}}

### Field notes

Request body:

| Field | Description |
|---|---|
| `name` | 1 to 254 characters under the [rules for names](/reference/authentication/#names-and-passwords). Letter case does not distinguish names, and a disabled service account keeps its name. A user can have the same name. |
| `role` | `viewer`, `operator`, or `admin`, in lowercase. |

The response has the members of an entry of [`GET /api/v1/service-accounts`](#get-apiv1service-accounts-list-service-accounts).

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `201 Created` |  | The service account exists. |
| `400 Bad Request` | `invalid_service_account_name` | The `name` is missing or breaks the rules. |
| `400 Bad Request` | `invalid_role` | The `role` is missing or is not a role. |
| `409 Conflict` | `service_account_name_taken` | A service account has this name, in any letter case. |

---

## POST /api/v1/service-accounts/{id}/role: Change a service account's role

Requires the [`admin` role](/reference/authentication/#roles).

Gives the account another role, which applies to its tokens from their next request. A token that was issued with a role of its own keeps that limit. `{id}` is the `id` of a service account.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -H 'Content-Type: application/json' \
    -d '{"role":"operator"}' http://localhost:7678/api/v1/service-accounts/TXPPV3VH4VFZN5WDMA2OLIYIYF/role
```

{{% http-api route="POST /api/v1/service-accounts/{id}/role" %}}

### Field notes

| Field | Description |
|---|---|
| `role` | `viewer`, `operator`, or `admin`, in lowercase. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The account has the role. The body is empty. |
| `400 Bad Request` | `invalid_role` | The `role` is missing or is not a role. |
| `404 Not Found` | `service_account_not_found` | No service account has the `id`. |
| `409 Conflict` | `service_account_disabled` | The service account is disabled. |
| `409 Conflict` | `declared_service_account` | An [`access` block](/reference/workflow-config/#access) manages the account. |
| `409 Conflict` | `last_administrator` | The change would leave no administrator. |

---

## POST /api/v1/service-accounts/{id}/disable: Disable a service account

Requires the [`admin` role](/reference/authentication/#roles).

Disables the account and revokes its tokens, which cannot be used again. No route enables an account. An [`access` block](/reference/workflow-config/#access) that names it does. Disabling a disabled account succeeds and changes nothing. `{id}` is the `id` of a service account.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/service-accounts/TXPPV3VH4VFZN5WDMA2OLIYIYF/disable
```

{{% http-api route="POST /api/v1/service-accounts/{id}/disable" %}}

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The account is disabled. The body is empty. |
| `404 Not Found` | `service_account_not_found` | No service account has the `id`. |
| `409 Conflict` | `last_administrator` | The account is the only administrator. |
| `409 Conflict` | `declared_service_account` | An [`access` block](/reference/workflow-config/#access) manages the account. |

---

## GET /api/v1/service-accounts/{id}/tokens: List API tokens

Requires the [`admin` role](/reference/authentication/#roles).

Returns every token of the account, revoked and expired ones included, ordered by name without regard to letter case. It does not return the tokens themselves. `{id}` is the `id` of a service account.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/api/v1/service-accounts/TXPPV3VH4VFZN5WDMA2OLIYIYF/tokens
```

{{% http-api route="GET /api/v1/service-accounts/{id}/tokens" %}}

### Field notes

| Field | Description |
|---|---|
| `id` | The ID of the token, which the revoke route takes in the path. It is not the token. |
| `name` | The name given at issue. Tokens of one account can share a name. |
| `role` | The most the token may do. A request gets the lower of this role and the role of the account. `null` when the token has no limit of its own. |
| `created_at` | When Sortie stored the token, in UTC. `null` when Sortie has no record of that. For a declared token, see [how the creation time is set](/reference/authentication/#limits-and-end). |
| `expires_at` | When the token stops working, in UTC. `null` when it does not expire. |
| `last_used_at` | The latest use, in UTC, recorded at most once a minute. `null` until the first use. |
| `revoked_at` | When the token was revoked or its account disabled, in UTC. `null` while neither has happened. |
| `declared` | `true` once an [`access` block](/reference/workflow-config/#access) has carried the token, also after it ended. |

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `200 OK` |  | Tokens returned. |
| `404 Not Found` | `service_account_not_found` | No service account has the `id`. |

---

## POST /api/v1/service-accounts/{id}/tokens: Issue an API token

Requires the [`admin` role](/reference/authentication/#roles).

Issues a token for the account. The response is the one place where Sortie shows the token. `{id}` is the `id` of a service account.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -H 'Content-Type: application/json' \
    -d '{"name":"main","role":"viewer","expires_at":"2027-06-30T00:00:00Z"}' http://localhost:7678/api/v1/service-accounts/TXPPV3VH4VFZN5WDMA2OLIYIYF/tokens
```

{{% http-api route="POST /api/v1/service-accounts/{id}/tokens" %}}

### Field notes

Request body:

| Field | Description |
|---|---|
| `name` | 1 to 254 characters under the [rules for names](/reference/authentication/#names-and-passwords). Tokens of one account can share a name. |
| `role` | The most the token may do, `viewer`, `operator`, or `admin`. A role above that of the account is accepted and adds nothing. Without it, the token follows the role of the account. |
| `expires_at` | An RFC 3339 time in the future, such as `2027-06-30T00:00:00Z`. Without it, the token does not expire. |

The response has the members of an entry of [`GET /api/v1/service-accounts/{id}/tokens`](#get-apiv1service-accountsidtokens-list-api-tokens) and `token`, the token itself. [API tokens](/reference/authentication/#api-tokens) describes its format.

```json
{"id":"XUU3VNU6RBMNR7JCCD6AXQ7P5F","name":"main","role":"viewer","created_at":"2027-01-01T21:28:40.105338Z","expires_at":"2027-06-30T00:00:00Z","last_used_at":null,"revoked_at":null,"declared":false,"token":"sortie_sa_<48 hexadecimal digits>"}
```

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `201 Created` |  | The token is issued. |
| `400 Bad Request` | `invalid_token_name` | The `name` is missing or breaks the rules. |
| `400 Bad Request` | `invalid_role` | The `role` is present and is not a role. |
| `400 Bad Request` | `invalid_expiry` | The `expires_at` is present and is not an RFC 3339 time in the future. |
| `404 Not Found` | `service_account_not_found` | No service account has the `id`. |
| `409 Conflict` | `service_account_disabled` | The service account is disabled. |
| `409 Conflict` | `declared_service_account` | An [`access` block](/reference/workflow-config/#access) manages the account. |

---

## POST /api/v1/service-accounts/{id}/tokens/{token_id}/revoke: Revoke an API token

Requires the [`admin` role](/reference/authentication/#roles).

Revokes the token, which Sortie refuses from the next request on. An open event stream of the token closes. Revoking a revoked token succeeds and changes nothing. This works on a [declared account](/reference/workflow-config/#what-applying-does) too. `{id}` is the `id` of a service account, and `{token_id}` is the `id` of one of its tokens. The token itself does not belong in the path, because a proxy can log it.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X POST http://localhost:7678/api/v1/service-accounts/TXPPV3VH4VFZN5WDMA2OLIYIYF/tokens/XUU3VNU6RBMNR7JCCD6AXQ7P5F/revoke
```

{{% http-api route="POST /api/v1/service-accounts/{id}/tokens/{token_id}/revoke" %}}

### Status codes

| Code | Error code | Meaning |
|---|---|---|
| `204 No Content` |  | The token is revoked. The body is empty. |
| `404 Not Found` | `service_account_not_found` | No service account has the `id`. |
| `404 Not Found` | `token_not_found` | The service account has no token with the `token_id`. |

---

## GET /livez: Liveness probe

Requires no credential.

Lightweight liveness check for container orchestrators. Returns `200` when the process is alive, `503` when draining.

```sh
curl http://localhost:7678/livez
```

{{% http-api route="GET /livez" %}}

## GET /readyz: Readiness probe

Requires no credential.

Deep readiness check that validates database connectivity, preflight configuration, and workflow loading. Use this for Kubernetes readiness probes or load balancer health checks.

```sh
curl http://localhost:7678/readyz
```

{{% http-api route="GET /readyz" %}}

### Field notes

Each check is independent. `status` is `"pass"` only when every individual check passes. `uptime_seconds` counts from the process start, the same instant as `started_at` in `GET /api/v1/state`.

| Check | What it validates |
|---|---|
| `database` | SQLite database is accessible and responds to a ping. |
| `preflight` | Dispatch preflight validation is passing (agent binary exists, workspace root is writable, etc.). |
| `workflow` | Workflow file has been successfully loaded at least once. It keeps passing when a later edit fails to load, because Sortie keeps running on the last configuration that loaded. `health.workflow` in `GET /api/v1/state` reports that failure. |

### Status codes

| Code | Meaning |
|---|---|
| `200 OK` | All checks pass. |
| `503 Service Unavailable` | One or more checks failed, or server is draining. |

---

{{% http-api part="other-routes" %}}

## GET /favicon.ico: Browser icon

Requires no credential.

Returns the icon that browsers request by default, as `image/x-icon`.

## GET /metrics: Prometheus metrics

Requires the [`viewer` role](/reference/authentication/#roles) while sign-in is on, and no credential while sign-in is off or with `server.metrics_anonymous: true`. [Who can read the metrics](/reference/prometheus-metrics/#who-can-read-the-metrics) has the details.

Standard Prometheus text exposition format. Available on the same port as all other endpoints when the HTTP server is enabled.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- http://localhost:7678/metrics
```

Returns `text/plain` with Prometheus metric families. For the full metric catalog (names, labels, types, PromQL examples, and cardinality model), see [Prometheus metrics reference](/reference/prometheus-metrics/).

---

## Error envelope

All JSON API errors use a consistent structure:

```json
{
  "error": {
    "code": "issue_not_found",
    "message": "issue identifier \"XYZ-999\" not found in current state or run history"
  }
}
```

| Member | Description |
|---|---|
| `code` | A stable code for programs. A client that meets a code it does not know goes by the HTTP status. |
| `message` | A sentence for people. Its text can change in any release. |
| `setup` | Present on an `authentication_required` refusal while the installation has no administrator and waits for setup. `command` when `sortie admin` reaches this Sortie, and `file` when setup uses the token in the [setup file](/reference/authentication/#files-beside-the-database). |
| `user_name` | Present when the [link exchange](#post-apiv1authexchange-set-a-password-with-a-link) refuses the password for an invite or reset link. The user the link belongs to. |

### Error codes

The codes that can answer a request to any route are under [How a request is checked](#how-a-request-is-checked), and those of the sign-in, user, and token routes are in the table of each route. [HTTP API errors](/reference/errors/#http-api-errors) has the remedy for each code.

| Code | HTTP Status | Meaning |
|---|---|---|
| `issue_not_found` | 404 | Neither the current state nor run history holds the requested issue identifier. |
| `retry_not_found` | 404 | `POST /api/v1/retries/{identifier}/run` found no scheduled retry for the identifier. |
| `reaction_not_found` | 404 | `POST /api/v1/reactions/{identifier}/{kind}/check` found no pending reaction of that kind for the identifier. |
| `retry_not_saved` | 500 | `POST /api/v1/retries/{identifier}/run` could not save the request; nothing changed. |
| `check_not_saved` | 500 | `POST /api/v1/reactions/{identifier}/{kind}/check` could not save the request; nothing changed. |
| `retry_now_unavailable` | 503 | `POST /api/v1/retries/{identifier}/run` was not taken; nothing changed. |
| `check_now_unavailable` | 503 | `POST /api/v1/reactions/{identifier}/{kind}/check` was not taken; nothing changed. |
| `invalid_parameter` | 400 | `GET /api/v1/runs`, `GET /api/v1/runs/issues`, `GET /api/v1/stats`, `GET /api/v1/stats/span`, or `GET /api/v1/events` rejected a query parameter, or a misordered pair of bounds. The message names the parameter and the rule. |
| `history_unavailable` | 503 | Run history or the issue outcomes could not be read, the database behind `GET /api/v1/stats` or `GET /api/v1/stats/span` could not be opened or read, or `GET /api/v1/prices` could not read the models run history records. |
| `attention_item_not_found` | 404 | `POST /api/v1/attention/{id}/acknowledge` found no current attention item with the `id`. |
| `run_events_not_retained` | 404 | `GET /api/v1/runs/{dispatch_id}/events` has no events for the dispatch ID. |
| `acknowledgement_not_saved` | 500 | `POST /api/v1/attention/{id}/acknowledge` could not save the acknowledgement; nothing changed. |
| `acknowledge_unavailable` | 503 | `POST /api/v1/attention/{id}/acknowledge` was not taken; nothing changed. |
| `cross_origin_request_rejected` | 403 | A browser sent a state-changing request from a page on another origin, or one Sortie could not confirm came from its own origin; nothing changed. See [cross-origin requests](#cross-origin-requests). |
| `method_not_allowed` | 405 | The HTTP method is not supported on this endpoint. |
| `internal_error` | 500 | Unexpected server error (e.g., JSON serialization failure). |

## Method enforcement

Every endpoint enforces its allowed HTTP method. A caller with the role that the route requires gets `405 Method Not Allowed` for any other method, with an `Allow` header that lists the allowed ones. The routes under `/api/v1/` answer with a JSON error envelope and take no `HEAD` request.

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl -H @- -X DELETE http://localhost:7678/api/v1/state
```

```json
{
  "error": {
    "code": "method_not_allowed",
    "message": "method DELETE is not allowed on this endpoint"
  }
}
```

The response includes the header `Allow: GET`. It is `Allow: POST` for a route that takes `POST`, and `Allow: GET, POST` for one that takes both.

`/`, `/ui/`, `/favicon.ico`, `/livez`, `/readyz`, and `/metrics` answer with `Allow: GET, HEAD` and the plain text `Method Not Allowed`.

The checks of the [caller](#how-a-request-is-checked) come first, so a caller that a route refuses gets `401` or `403` and not `405`.

## Endpoint summary

{{% http-api part="summary" %}}

The OpenAPI description does not list the routes below, which serve the dashboard, the favicon, and Prometheus metrics.

| Method | Path | Description | Content-Type |
|---|---|---|---|
| GET | `/` | Redirect to the dashboard (`302` to `/ui/`) | none |
| GET | `/ui/` | Dashboard application and its assets | `text/html`, `text/javascript`, `text/css` |
| GET | `/favicon.ico` | Icon for browsers that request it by default | `image/x-icon` |
| GET | `/metrics` | Prometheus metrics | `text/plain` |
