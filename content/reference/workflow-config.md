---
title: Workflow Configuration
linkTitle: "Workflow File"
description: "Reference for every WORKFLOW.md field: tracker, polling, workspace root and retention, hooks, agent, notifications, issue comment feed, database, prompt template, server, logging, and SSH worker."
author: Sortie AI
date: 2026-04-26
weight: 20
url: /reference/workflow-config/
---
`WORKFLOW.md` is a Markdown file with YAML front matter. Front matter between `---` delimiters defines runtime settings. The body after the closing `---` is the default prompt template, rendered per issue with Go `text/template`. When the front matter defines [dispatch rules](/guides/configure-dispatch-rules/), a matching rule can select a different per-rule template file in place of the body.

> [!TIP]
> Most configuration fields in this reference can be overridden by `SORTIE_*` environment variables without modifying the workflow file. See the [environment variables reference](/reference/environment/#configuration-overrides) for the full list and precedence rules.

## Complete annotated example

```yaml
---
# --- Tracker ----------------------------------------------------------
tracker:
  kind: jira                          # Adapter: "jira", "github", "linear", "gitea", "gitlab", or "file"
  endpoint: $SORTIE_JIRA_ENDPOINT     # Jira base URL ($VAR expanded)
  api_key: $SORTIE_JIRA_API_KEY       # API token ($VAR expanded anywhere)
  project: PLATFORM                   # Jira project key
  api_version: "3"                    # Jira REST API version: "3" Cloud, "2" Server/DC
  query_filter: "labels = 'agent-ready'"  # JQL fragment appended to queries
  active_states:                      # Issues in these states get dispatched
    - To Do
    - In Progress
  terminal_states:                    # Issues in these states trigger cleanup
    - Done
    - Won't Do
  handoff_state: Human Review         # State set after a successful run that makes no stage hop
  handoff_evidence: observed          # observed (default) | strict | off
  in_progress_state: In Progress       # State set when agent picks up the issue

# --- Polling ----------------------------------------------------------
polling:
  interval_ms: 60000                  # Poll every 60 seconds

# --- Workspace --------------------------------------------------------
workspace:
  root: ~/workspace/sortie            # Base dir for per-issue workspaces

# --- Hooks ------------------------------------------------------------
hooks:
  after_create: |                     # Runs once, in the freshly created (empty) workspace
    git clone --depth 1 --no-single-branch git@github.com:myorg/myrepo.git .
    go mod download
  before_run: |                       # Runs before each agent attempt
    set -e
    git fetch origin
    branch="sortie/${SORTIE_ISSUE_IDENTIFIER}"
    git checkout "$branch" 2>/dev/null || git checkout -b "$branch" origin/main
    if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
      git merge --ff-only "origin/$branch"
    fi
  after_run: |                        # Runs after each agent attempt
    make fmt 2>/dev/null || true
    git add -A
    git diff --cached --quiet || \
      git commit -m "sortie(${SORTIE_ISSUE_IDENTIFIER}): automated changes"
  before_remove: |                    # Runs before workspace deletion
    git push origin --delete "sortie/${SORTIE_ISSUE_IDENTIFIER}" 2>/dev/null || true
  timeout_ms: 120000                  # 2-minute timeout for all hooks

# --- Agent ------------------------------------------------------------
agent:
  kind: claude-code                   # Agent adapter
  command: claude                     # CLI binary to launch
  max_turns: 5                        # Orchestrator turn-loop limit
  max_sessions: 3                     # Max completed sessions per issue
  max_tokens: 1500000                 # Cumulative per-issue token ceiling (0 = unlimited)
  max_cost_usd: 25                    # Per-issue ceiling on estimated cost in USD (0 = unlimited)
  max_daily_cost_usd: 100             # Instance ceiling on estimated cost per UTC day in USD (0 = none)
  max_weekly_cost_usd: 500            # Instance ceiling on estimated cost per UTC week (Monday 00:00 UTC) in USD (0 = none)
  max_monthly_cost_usd: 1500          # Instance ceiling on estimated cost per UTC month in USD (0 = none)
  max_concurrent_agents: 4            # Global concurrency cap
  turn_timeout_ms: 1800000            # 30 min per turn
  read_timeout_ms: 10000              # 10 s startup timeout
  stall_timeout_ms: 300000            # 5 min inactivity detection
  stop_grace_ms: 5000                 # 5 s to exit before a force kill
  max_retry_backoff_ms: 120000        # 2 min max retry delay
  max_concurrent_agents_by_state:
    in progress: 3                    # Per-state concurrency cap
    to do: 1

# --- Dispatch (rule-based routing; optional) ----------------------
dispatch:
  partials:                             # files of shared define blocks
    - ./prompts/partials/*.md           # path or glob, relative to WORKFLOW.md
  rules:                                # Stage labels first, then first match in order
    - name: bug-fix                     # ^[a-z][a-z0-9_-]*$; logs/metric
      match:
        labels: ["bug", "bug/*"]        # glob, letter case ignored
      agent: claude-code                # overrides agent.kind
      template: ./prompts/bug.md        # path relative to WORKFLOW.md
    - name: urgent
      match:
        priority: [Highest, High]       # names, or eq/in/lt/lte/gt/gte
      template: ./prompts/urgent.md
    - name: specify
      match:
        labels: ["feature"]
      next: implement                   # after a successful run, hop to this rule
      template: ./prompts/specify.md
    - name: implement
      stage: stage-implement            # selected by this issue label, no match
      template: ./prompts/implement.md
  default:                              # Applied when no rule matches
    template: ./prompts/default.md      # agent omitted -> agent.kind
  candidate_order:                      # which waiting issues start first
    - rule: urgent                      # issues that meet this rule's match
    - state: In Progress
    - rest                              # every issue no other entry takes
    - labels: "chore/*"

# --- Reactions (post-PR feedback loops) ---------------------------
reactions:
  ci_failure:
    provider: github                      # CI status provider
    hold_handoff: true                    # hand off after the checks finish; default false
    hold_timeout_ms: 7200000              # longest hold (2h)
    ignore_checks: [codecov/patch]        # check names to leave out
  review_comments:
    provider: github                      # SCM adapter for review polling
    escalation: label                     # "label" or "none" ("comment" is deprecated)
    escalation_label: needs-human         # label on escalation
    poll_interval_ms: 120000              # 2 min poll interval
    debounce_ms: 60000                    # 60s debounce window
    max_continuation_turns: 3             # hard cap per PR
  label_commands:
    provider: github                      # SCM adapter for PR label commands
    review_label: "sortie:review"         # label that triggers a read-only review
    fix_label: "sortie:fix"               # label that triggers pushed fixes
    poll_interval_ms: 60000               # 60s poll interval; floor 30000

# --- Self-Review --------------------------------------------------
self_review:
  enabled: true                           # default false; opt-in
  max_iterations: 3                        # review iteration cap
  verification_commands:                   # required when enabled
    - "go test ./..."
    - "go vet ./..."
  verification_timeout_ms: 120000          # per-command timeout
  max_diff_bytes: 102400                   # diff truncation limit
  reviewer: "same"                         # only supported value is "same"

# --- Notifications (where Sortie's events and agent messages go; optional)
notifications:
  - kind: tracker_comment             # Built-in: comment on the issue
    events: [session.completed, session.stopped, session.failed]
  - kind: slack                       # Notifier backend
    webhook_url: $SORTIE_SLACK_WEBHOOK_URL  # SORTIE_-prefixed reference (required)
    events: [agent.message, session.failed]
    max_per_session: 20               # Cap on the agent's own messages; 0 selects the default (20)
    templates:                        # Optional: your wording for an event, instead of Sortie's text
      session.failed: "{{.issue}} failed"
  - kind: webhook
    url: $SORTIE_OPS_WEBHOOK_URL      # Generic JSON POST endpoint
    events: [session.started, session.completed, session.stopped, session.failed]
  - kind: telegram                    # Telegram Bot API, plain text
    bot_token: $SORTIE_TELEGRAM_BOT_TOKEN  # SORTIE_-prefixed reference (required)
    chat_id: "-1001234567890"         # Chat id or @channelusername (required)
    events: [session.failed]
  - kind: discord                     # Discord channel webhook
    webhook_url: $SORTIE_DISCORD_WEBHOOK_URL  # SORTIE_-prefixed reference (required)
    events: [session.failed]
    allowed_mentions:                 # Optional: users and roles a message may ping; none without it
      users: ["123456789012345678"]
      roles: [987654321098765432]

# --- Comment feed (issue comments handed to the agent; optional) ------
comment_feed:
  enabled: true                       # default true; false turns the feed off
  authors: members                    # members (default) or all
  include_authors: []                 # author identities delivered without a check
  exclude_authors: []                 # author identities never delivered

# --- Claude Code adapter (pass-through) ------------------------------
claude-code:
  permission_mode: bypassPermissions  # Auto-approve tool calls
  model: <model-id>
  max_turns: 50                       # CLI --max-turns (not agent.max_turns)
  max_budget_usd: 5                   # Per-invocation cost cap (x agent.max_turns per session)

# --- Server -----------------------------------------------------------
server:
  port: 9090                          # Dashboard, API, and metrics (default: 7678, 0 to disable)
  host: "127.0.0.1"                   # Bind address, an IP address (default: 127.0.0.1)
  public_url: https://sortie.example.com  # Address people open; setup, invite, and reset links start with it
  trusted_proxies: ["127.0.0.1"]      # HTTPS proxy whose X-Forwarded-Proto is believed

# --- Logging ----------------------------------------------------------
logging:
  level: info                         # debug | info | warn | error
  format: json                        # text | json (default: text)

# --- Token Rates (cost estimation) -----------------------------------
token_rates:
  claude-code:                        # Agent adapter kind string
    input_per_mtok: 3.00              # USD per million input tokens
    output_per_mtok: 15.00            # USD per million output tokens
    cache_read_per_mtok: 0.30         # USD per million cache-read tokens
    cache_write_per_mtok: 3.75        # USD per million cache-write tokens

# --- Database ---------------------------------------------------------
db_path: .sortie.db                   # SQLite file beside WORKFLOW.md; one running Sortie per database
---

You are a senior engineer working on {{ .issue.identifier }}.

## Task

**{{ .issue.identifier }}**: {{ .issue.title }}

{{ if .issue.description }}
{{ .issue.description }}
{{ end }}

{{ if .run.is_continuation }}
Resuming turn {{ .run.turn_number }}/{{ .run.max_turns }}. Review workspace state and continue.
{{ end }}

{{ if .attempt }}
Retry attempt {{ .attempt }}. Check previous failure before proceeding.
{{ end }}
```

---

## `tracker`

Issue tracker connection and query settings.

| Field             | Type            | Default               | Description                                                             |
| ----------------- | --------------- | --------------------- | ----------------------------------------------------------------------- |
| `kind`            | string          | _(required)_          | Adapter identifier. `"jira"`, `"github"`, `"linear"`, `"gitea"`, `"gitlab"`, or `"file"`.      |
| `endpoint`        | string          | adapter-defined       | Tracker API base URL. Required for Gitea (self-hosted, no default host); the adapter appends `/api/v1` and tolerates a value already ending in `/api/v1`. Optional for GitLab, which defaults to `https://gitlab.com`; supply the instance base URL only to reach a self-managed instance. The GitLab adapter trims a trailing slash, appends `/api/v4`, and tolerates a value already ending in `/api/v4`.                                                   |
| `api_key`         | string          | _(required for Jira)_ | API authentication token.                                               |
| `project`         | string          | _(required for Jira)_ | Project identifier, adapter-defined: Jira project key (e.g., `PLATFORM`), GitHub or Gitea `owner/repo` (e.g., `sortie-ai/sortie`), or Linear team key (e.g., `ENG`, the prefix in `ENG-123`; not a Linear project). For GitLab: the project's namespace path (e.g., `group/project`) or its numeric project ID. GitLab nests subgroups to any depth, so `group/subgroup/project` is equally valid and no single-slash rule applies; write the path unencoded, since the adapter percent-encodes it. |
| `active_states`   | list of strings | `[]`                  | Issue states eligible for dispatch. No tracker supplies a default list, and an empty list dispatches nothing. |
| `terminal_states` | list of strings | `[]`                  | Issue states that trigger workspace cleanup. This is the primary removal ground and is always on; the opt-in age bound in [`workspace.retention_days`](#workspace) is the second. No tracker supplies a default list. Required and non-empty for `github`, `gitea`, and `gitlab`. |
| `query_filter`    | string          | `""`                  | Query fragment that narrows candidate and terminal-state queries. For Jira: a JQL expression appended to the query. For Linear: an `IssueFilter` JSON object merged into the query (see the Linear example below). For Gitea: a URL query fragment merged into the repository issue-list query (see the Gitea example below). For GitLab: a URL query fragment merged into the project issue-list query, key-checked against a closed allowlist (see the GitLab example below). |
| `handoff_state`   | string          | _(absent)_            | Target state after a successful agent run, written when the run ends, or after the pull request's checks finish under [`reactions.ci_failure.hold_handoff`](#reactionsci_failure), which requires this field. A run whose dispatch rule carries `next` advances the issue to the next stage instead and writes no state; it takes this write only when the hop is not made. See [Stage chains](#stage-chains). Absent disables handoff, and a rule that carries `next` requires it. |
| `no_change_state` | string          | _(absent)_            | Target state for a run that declared the requested outcome already held (`no-change-needed` on `.sortie/status`). Absent falls back to `handoff_state`. A declared run on a rule that carries `next` advances to the next stage instead, and this target applies only when that hop is not made. Requires `handoff_state` to be set, and must equal `handoff_state` or name a member of `terminal_states`. It is the one target-state field allowed to name a terminal state. See [handoff evidence: declaring that nothing needed changing](/reference/state-machine/#declaring-that-nothing-needed-changing). |
| `handoff_evidence` | string         | `"observed"`           | Evidence policy consulted before the handoff write, and before a [handoff hold](/reference/reactions/#handoff-hold) begins. `observed` withholds the write only on a positively observed absence of workspace change; `strict` also withholds it when evidence cannot be determined; `off` performs no evidence check and leaves the write governed by the other handoff conditions alone. See [state machine reference](/reference/state-machine/#handoff-evidence). |
| `in_progress_state` | string        | _(absent)_            | Target state for dispatch-time transition at the start of each worker attempt. Absent disables dispatch-time transitions. |
| `api_version`     | string          | `"3"`                 | Jira REST API version: `"3"` for Jira Cloud, `"2"` for Jira Server / Data Center. Quote the value; a bare integer draws a `sortie validate` advisory. Adapters other than Jira ignore this field. `sortie validate` rejects a value other than `"2"` or `"3"`, and rejects `"2"` against an `.atlassian.net` endpoint. See the [Jira adapter reference](/reference/adapter-jira/#api_version) for deployment-mode behavior and [offline validation](/reference/adapter-jira/#offline-validation) for the full check list. |
| `comments.on_dispatch`   | bool   | `false`               | Deprecated. Post a tracker comment when a worker is dispatched. See [Tracker comments](#tracker-comments).                     |
| `comments.on_completion` | bool   | `false`               | Deprecated. Post a tracker comment when a worker completes normally or stops on a status signal. See [Tracker comments](#tracker-comments).                |
| `comments.on_failure`    | bool   | `false`               | Deprecated. Post a tracker comment when a worker exits with an error. See [Tracker comments](#tracker-comments).               |

### Environment variable expansion

`api_key` applies full environment expansion: `$VAR` and `${VAR}` references are resolved at any position in the string.

`endpoint`, `project`, `query_filter`, `handoff_state`, `no_change_state`, `in_progress_state`, and `api_version` use targeted resolution: the value is expanded only when the entire trimmed string starts with `$`. Literal URIs and project keys that contain `$` characters elsewhere are returned unchanged.

See the [environment variables reference](/reference/environment/#var-indirection-in-workflowmd) for expansion mechanics.

### Constraints

Neither list has a default, on any tracker. At least one of `active_states` or `terminal_states` must be non-empty. When both are empty, Sortie refuses to start. An empty `active_states` with non-empty `terminal_states` is valid but means no issues are dispatched, and `sortie validate` warns about it. An entry that is empty or only white space fails the load on every tracker.

`github`, `gitea`, and `gitlab` also require a non-empty `terminal_states`: a closed issue on those trackers reads as the first entry. An empty list fails the load, and a reload that empties it, or that breaks any rule in this section, keeps the previous configuration.

`handoff_state`, when set, must not appear in `active_states` (causes immediate re-dispatch loop) or `terminal_states` (handoff is not a terminal outcome). Jira handoff requires write permissions on the API token: `write:jira-work` (classic) or `write:issue:jira` (granular).

`no_change_state`, when set, requires `handoff_state` to be non-empty: a declared run with no handoff path performs no transition. Compared case-insensitively, its value must equal `handoff_state` or name a member of `terminal_states` as written; any other value is a configuration error.

Unlike its sibling target-state fields, naming a terminal state is exactly the case `no_change_state` exists for (a handoff with no pull request and no diff put in front of a reviewer), so a terminal `no_change_state` is never the default and stays an explicit opt-in.

`in_progress_state`, when set, must appear in `active_states` (otherwise reconciliation would immediately cancel the worker after the transition). It must not appear in `terminal_states` or collide with `handoff_state`. If the issue is already in the target state at dispatch time, the transition call is skipped (debug log only). Other transition failures at runtime are non-fatal: the worker logs a warning and continues to workspace preparation. Requires the same write permissions as `handoff_state`.

`handoff_evidence`, when set, must be one of `observed`, `strict`, or `off`. The check is a closed-set comparison that needs no network access, so an invalid value is rejected offline at startup, on dynamic reload, and by `sortie validate`.

> [!NOTE]
> Workspace cleanup for issues that reach a terminal state while no worker is running is handled by a periodic sweep, not by an instant event. The sweep runs every 60 poll cycles: with the default 30-second `polling.interval_ms`, cleanup occurs within approximately 30 minutes; with a 60-second interval, within approximately 60 minutes. When a worker is still running and reconciliation detects a terminal state, cleanup happens on the current poll tick.
>
> On the same pass, and only after that terminal check, the sweep applies a second removal ground based on workspace age; it is opt-in and off by default (see [`workspace.retention_days`](#workspace)).
>
> At startup Sortie runs the terminal check alone: it queries the tracker for the states of the workspace directories it finds and removes those reported terminal, and it cleans nothing on that pass if the listing or the tracker read fails.

### Tracker comments

The `comments` flags are deprecated. A comment on the issue is now one of the destinations in [`notifications`](#notifications): an entry of `kind: tracker_comment` lists the events it comments on. The flags still work. Each one that is `true` subscribes that destination to the matching events, draws a deprecation warning that names the replacement, and posts the same comment as before. All three default to `false`.

| Flag | Subscribes `tracker_comment` to | Replacement |
|---|---|---|
| `on_dispatch` | `session.started` | `events: [session.started]` |
| `on_completion` | `session.completed` and `session.stopped` | `events: [session.completed, session.stopped]` |
| `on_failure` | `session.failed` | `events: [session.failed]` |

The comment text for each event, and the rules for combining a flag with a `tracker_comment` entry, are under [The `tracker_comment` destination](#the-tracker_comment-destination).

The `comments` value must be a map when present. Non-boolean values for the flags produce a configuration error at startup. The flags do not support `$VAR` expansion. [Environment variables](/reference/environment/#configuration-overrides) can still set them.

**Example: Jira**

```yaml
tracker:
  kind: jira
  endpoint: https://mycompany.atlassian.net
  api_key: $JIRA_TOKEN
  project: BILLING
  query_filter: "component = 'api' AND labels = 'agent-ready'"
  active_states: [To Do, In Progress]
  terminal_states: [Done, Won't Do]
  handoff_state: Human Review
  in_progress_state: In Progress
```

**Example: file-based tracker**

```yaml
tracker:
  kind: file
  active_states: [To Do, In Progress]
  terminal_states: [Done]

file:
  path: /path/to/issues.json
```

**Example: GitHub Issues tracker**

```yaml
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: myorg/myrepo
  query_filter: "label:agent-ready"
  active_states: [backlog, in-progress]
  terminal_states: [done, wontfix]
  handoff_state: review
  in_progress_state: in-progress
```

GitHub state names are issue label names, and an open issue is dispatched only when it carries an active-state label. Create the `active_states` labels before Sortie starts, since an issue can only carry a label that already exists; labels Sortie applies itself, such as `handoff_state`, are created on demand in default gray. State values are compared case-insensitively and stored lowercased. See the [GitHub adapter reference](/reference/adapter-github/) for state derivation rules.

**Example: Linear**

```yaml
tracker:
  kind: linear
  api_key: $SORTIE_LINEAR_API_KEY
  project: ENG
  query_filter: '{ "labels": { "name": { "eq": "agent-ready" } } }'
  active_states: [Backlog, Todo, In Progress]
  terminal_states: [Done, Canceled, Duplicate]
  handoff_state: In Review
```

`project` is the Linear team key (the prefix in identifiers such as `ENG-123`), not a Linear project. `api_key` is a Linear personal API key, sent verbatim in the `Authorization` header with no `Bearer` prefix.

Linear state names match workflow states by display name, compared case-insensitively and verified against the team at startup. The adapter applies no default lists, so write both.

Unlike Jira's appended JQL, the Linear `query_filter` is an `IssueFilter` JSON object merged into the query: it must be a JSON object, and it must not contain a top-level `team` or `state` key, which the adapter reserves for its own team and state constraints. See the [Linear adapter reference](/reference/adapter-linear/) for field mapping, the state model, and the full `IssueFilter` surface.

**Example: Gitea**

```yaml
tracker:
  kind: gitea
  endpoint: https://gitea.example.com
  api_key: $SORTIE_GITEA_TOKEN
  project: sortie-ai/sortie
  query_filter: "assigned_by=hermes-bot"
  active_states: [backlog, in-progress]
  terminal_states: [done, wontfix]
  handoff_state: review
```

`endpoint` is required for Gitea: the instance is self-hosted, so there is no default host. The adapter trims a trailing slash and appends `/api/v1`, and tolerates a value already ending in `/api/v1`. `api_key` is a Gitea access token, sent verbatim as `Authorization: token <key>` (the canonical Gitea scheme, not a `Bearer` prefix), so surrounding whitespace fails authentication. `project` is the repository in `owner/repo` form.

Gitea state names are repository label names, compared case-insensitively and stored lowercased. A label that Sortie transitions an issue into, and that is absent from the repository, is created on demand the first time. An open issue is dispatched only when it carries an active-state label; the adapter warns at the first poll about each active label the repository does not have.

`handoff_state` and `in_progress_state` name repository labels too, and a transition adds the target label and removes the labels of the other configured states, closing the issue on a terminal target and reopening it on an active one.

Unlike Jira's appended JQL, the Gitea `query_filter` is a URL query fragment merged into the repository issue-list query: the adapter reserves the `state`, `type`, `page`, and `limit` keys (a fragment naming any of them fails when the adapter is built), warns on an unrecognized key, and warns when a `labels` value does not resolve to a repository label, because Gitea's server-side `labels` filter is AND-across-names, case-sensitive, and drops entirely on an unresolvable name. See the [Gitea adapter reference](/reference/adapter-gitea/) for the state model, field mapping, and the full `query_filter` surface.

**Example: GitLab**

```yaml
tracker:
  kind: gitlab
  # endpoint omitted: defaults to https://gitlab.com. Set it for self-managed GitLab.
  api_key: $SORTIE_GITLAB_TOKEN
  project: group/subgroup/project
  query_filter: "assignee_username=hermes-bot&not[labels]=blocked"
  active_states: [backlog, in-progress]
  terminal_states: [done, wontfix]
  handoff_state: review
```

`endpoint` is optional for GitLab, which ships both as SaaS and as a self-managed install: it defaults to `https://gitlab.com`, so a GitLab.com workflow omits it and a self-managed workflow sets the instance base URL. The adapter trims a trailing slash and appends `/api/v4`, and tolerates a value already ending in `/api/v4`, though `sortie validate` warns about the redundant suffix.

`api_key` is a GitLab access token (personal, project, or group) with the `api` scope, sent verbatim in the `PRIVATE-TOKEN` header (GitLab's own scheme, neither `Authorization: Bearer` nor `Authorization: token`), so surrounding whitespace fails authentication. `project` is the project's full namespace path or its numeric project ID, quoted so YAML keeps a numeric ID a string.

GitLab nests subgroups to any depth, so `group/subgroup/project` is as valid as `group/project` and the adapter enforces no one-slash rule, unlike the GitHub and Gitea `owner/repo` grammar. Write the path unencoded: the adapter percent-encodes it once for the API path.

GitLab state names are project labels, compared case-insensitively and stored lowercased; a group label the project inherits counts as a project label. A label that Sortie transitions an issue into, and that is absent from the project, is created by GitLab itself on the write that names it. An open issue is dispatched only when it carries an active-state label; the adapter warns at the first poll about each active label the project does not hold.

Because GitLab label names are case-sensitive, that same behavior would turn a configured `review` into a second label next to an existing `Review`; to prevent the duplicate, the adapter reads the project label catalog at startup and rewrites every configured state label to the casing the project already stores.

`handoff_state` names a project label too, and `in_progress_state` is an orchestrator-level field the GitLab adapter itself does not read; both reach GitLab through the same transition, a label request that adds the target and removes the labels of the other configured states, followed by a request that closes the issue on a terminal target or reopens it on an active one. A handoff-only target does neither.

Unlike Jira's appended JQL and Linear's `IssueFilter` JSON object, the GitLab `query_filter` is a URL query fragment merged into the project issue-list query, validated against a closed allowlist when the adapter is built. The adapter rejects the eight keys it owns (`state`, `issue_type`, `order_by`, `sort`, `page`, `per_page`, `pagination`, `with_labels_details`) and rejects any key outside the eighteen the issue-list route honors.

That is stricter than the Gitea adapter, which warns and forwards an unrecognized key: GitLab silently ignores a parameter it does not recognize and returns an unfiltered result set with HTTP 200, so a typo such as `assignee=` for `assignee_username=` would widen the candidate set with no visible signal. Negation uses GitLab's `not[...]` hash, accepted for the subset GitLab honors there.

The adapter warns, without refusing to build, when a `labels` value names a label the project does not hold, because GitLab's server-side `labels` filter is AND-across-names and case-sensitive and returns an empty result on an unmatched name. `sortie validate` reports the same verdict offline. See the [GitLab adapter reference](/reference/adapter-gitlab/) for the state model, field mapping, and the full `query_filter` allowlist.

---

## `polling`

Poll loop timing.

| Field         | Type    | Default | Description                       |
| ------------- | ------- | ------- | --------------------------------- |
| `interval_ms` | integer | `30000` | Milliseconds between poll cycles. |

Accepts plain integers or quoted string integers (e.g., `"30000"`). Reloads dynamically; changes take effect on the next tick without restart.

```yaml
polling:
  interval_ms: 60000
```

---

## `workspace`

Base directory for per-issue workspaces, and the optional age bound on how long they survive.

| Field            | Type    | Default                           | Description                                                          |
| ---------------- | ------- | --------------------------------- | -------------------------------------------------------------------- |
| `root`           | path    | `<system-temp>/sortie_workspaces` | Base directory. Per-issue subdirectories are created under this path. |
| `retention_days` | integer | `0`                               | Maximum age in days of a workspace's latest recorded activity before the periodic sweep removes it. It also limits how long a pull request fix reaction can stay [held](/reference/reactions/#held-fix-reactions). `0` disables both. |

`~` expands to the user's home directory. All `$VAR` and `${VAR}` references are expanded at any position. Issue identifiers are sanitized to `[A-Za-z0-9._-]` for subdirectory names; other characters become `_`.

### Age-based retention

`retention_days` bounds how long a workspace survives when its issue never reaches a terminal state. It is opt-in and off by default: a deployment that does not set the field behaves exactly as it did before, in every observable respect, with no run-history read and no age comparison on any pass. Terminal-state cleanup stays the primary mechanism and is always on.

The age bound is a backstop for what the terminal gate cannot reach: an issue parked in the handoff state with no automation to advance it, an issue moved to a state the configuration does not name, an issue abandoned in an active state after a permanent failure, and an issue deleted from the tracker, which reports no state at all.

Accepted values are `0`, which disables the bound, and any integer of `30` or greater, which enables it. A value between `1` and `29` is rejected outright, neither clamped nor rounded up:

```
config: workspace.retention_days: must be 0 to disable or at least 30 days
```

A negative value is rejected as well:

```
config: workspace.retention_days: must not be negative
```

Both are configuration-shape checks that need no network access, so `sortie validate` reports them offline, at `error` severity, before a run starts.

The window is counted in days while every other duration in this file is counted in milliseconds. The departure is deliberate.

The millisecond fields are poll intervals, timeouts, debounces, and backoff caps, all sub-hour timings where the unit is proportionate to the value. A retention window runs on the order of weeks, and thirty days written in milliseconds is `2592000000`, a figure no operator can read back or check. Drop three digits from it and an intended thirty days becomes forty-three minutes. Days keep a misconfiguration visible on the line where it is written.

The floor of `30` is fixed by a second window rather than chosen for taste. Pending reaction recovery rebuilds runtime reaction entries after a restart by reading `.sortie/scm.json` out of the workspace directory, and it considers a candidate only when that workspace's latest activity falls inside a thirty-day lookback. The retention window may not be set below the window reaction recovery honors, which makes one invariant true by construction: any workspace the bound may remove is one recovery would already have skipped as stale.

Age is measured from the later of two recorded timestamps: the most recent run completion recorded for that workspace's identifier, and the `pushed_at` value in the workspace's `.sortie/scm.json`. A workspace is removable when that anchor is older than the window.

Directory modification time is not used, and was rejected deliberately: lifecycle hooks, agent processes, and background tooling inside the checkout all move it, so it reports filesystem activity rather than work.

A workspace with neither timestamp is retained, never removed. Absence of a record is not evidence of age, and that case covers a run that never completed, a directory produced by an operator or a hook, and a directory Sortie did not create.

Two exclusions are absolute. A workspace whose issue holds an entry in the running map or the retry map is never removed, whatever its age and however large the directory. A workspace pinned by an unexpired pending reaction is excluded until that entry expires, a bound set by that reaction kind's `watch_window_ms` (30 minutes by default, up to 24 hours by default for `ci_failure`), counted from the point the [reactions reference](/reference/reactions/#retry-budgets) gives for that kind, or until its standing escalation ends, which no window ages out. A `review_comments` entry whose pull request is [waiting on a required approval](/reference/reactions/#waiting-on-a-required-approval) is held past the window too, and a [held fix reaction](/reference/reactions/#held-fix-reactions) keeps restarting its window; see the [reactions reference](/reference/reactions/#retry-budgets) for which reaction kinds pin a workspace and which do not. Everything else on disk is a candidate.

The sweep removes directories and does nothing else. It performs no tracker write, no source-control write, and no change to reaction state, so a workspace removed by age leaves every reaction latch exactly as it found it. Removal runs through the same path as terminal cleanup, so workspace key sanitization, containment under `root`, and the [`before_remove` hook](/guides/setup-workspace-hooks/) all apply unchanged.

`retention_days` reloads dynamically, with no restart. A change applies on the next sweep pass, and to a held reaction at its next check.

The bound never removes a workspace whose latest activity is inside the window, so a deployment that processes many issues quickly still holds every workspace produced during the last window. Size the disk for that, not for the steady state.

Outside the sweep, the same number of days limits a hold. A fix reaction that stays held for longer, because the issue is parked, over a budget, or outside the handoff state, stops watching its pull request. Sortie applies this at the reaction's next check.

> [!WARNING]
> Changing `workspace.root` and restarting leaves old workspace directories on disk. Sortie scans only the currently configured root during startup cleanup. Remove old directory contents manually before switching roots.

> [!WARNING]
> Removal by `retention_days` is irreversible. A workspace holds a source checkout, any uncommitted work in it, and the `.sortie/scm.json` metadata that is the only durable record of a pull request's coordinates. Nothing restores it. Set the field to a window longer than any workspace you expect to keep aside for inspection.

```yaml
workspace:
  root: ~/workspace/sortie
  retention_days: 30        # max age in days of latest recorded activity; 0 disables the bound
```

---

## `hooks`

Shell scripts that run at workspace lifecycle points. On POSIX systems, each hook executes via `sh -c` (not `bash`). On Windows, hooks execute via `cmd.exe /C`. The working directory is always the per-issue workspace directory.

| Field           | Type         | Default  | Description                                            |
| --------------- | ------------ | -------- | ------------------------------------------------------ |
| `after_create`  | shell script | _(none)_ | Runs once when a workspace directory is first created.  |
| `before_run`    | shell script | _(none)_ | Runs before each agent attempt.                        |
| `after_run`     | shell script | _(none)_ | Runs after each agent attempt.                         |
| `before_remove` | shell script | _(none)_ | Runs before workspace deletion.                        |
| `timeout_ms`    | integer      | `60000`  | Timeout in milliseconds for all hooks. Non-positive values fall back to the default; a value outside the range an integer setting accepts is rejected when the configuration loads instead, whatever its sign. |

### Failure behavior

| Hook            | On failure                                 |
| --------------- | ------------------------------------------ |
| `after_create`  | Aborts workspace creation.                 |
| `before_run`    | Aborts the current run attempt. May retry. |
| `after_run`     | Logged and ignored.                        |
| `before_remove` | Logged and ignored. Cleanup proceeds.      |

Timeouts count as failures and follow the same semantics.

### Hook process lifetime

When a hook's shell exits, whatever its exit status, Sortie terminates every process still in its process group (its Job Object on Windows), resending the termination on a fixed poll interval until the group or job reports no member left or a 2-second bound elapses. A background command inside the script ends with the hook: on Linux and macOS `&`, `nohup … &`, and `( … & )`; on Linux also `systemd-run --scope`; on Windows `start /b`, `pg_ctl start`, and `pm2 start`.

A process meant to outlive the hook needs a supervisor outside that tree:

| Platform | Route | Prerequisite |
| --- | --- | --- |
| Linux, container engine | `docker compose up -d` or `docker run -d` | The hook's user reaches the Docker daemon: group membership or `sudo` for a rootful daemon. For rootless Docker, the CLI's persisted current context set to the rootless one (`docker context use rootless`, saved under `~/.docker/config.json`, which `HOME`, already on the allowlist, is enough to reach); `DOCKER_HOST` itself is not on the allowlist and is never forwarded, even if it is set in Sortie's own environment. |
| Linux, systemd user unit | `systemctl --user start`, `systemd-run --user` (without `--scope`), or `brew services start` as a non-root user | A running user manager (an active login session, or lingering enabled), and `XDG_RUNTIME_DIR` or `DBUS_SESSION_BUS_ADDRESS` present in Sortie's own environment: the hook inherits only variables Sortie itself already has. Sortie run as the systemd system service in [how to run Sortie as a systemd service](/guides/run-as-systemd-service/) has neither by default, so this route needs Sortie run as a systemd `--user` service or interactively instead, or the variable added to Sortie's own environment explicitly. |
| Linux, systemd system unit | `systemctl start` | Sortie runs as `root`, or a polkit rule grants its user `org.freedesktop.systemd1.manage-units`. |
| macOS, launchd | `brew services start` | The user Sortie runs as is logged in at the graphical console. |
| macOS, Docker Desktop | `docker compose up -d` or `docker run -d` | Docker Desktop has started for the user Sortie runs as. |
| Windows, Service Control Manager | `Start-Service` or `sc start` | The service is installed, and the account Sortie runs as holds the `SERVICE_START` right on it. |
| Windows, Docker Desktop | `docker compose up -d` or `docker run -d` | Docker Desktop is running for the user Sortie runs as. |
| Windows, Task Scheduler | `schtasks /run /tn <task>` or `Start-ScheduledTask` on a task the user registered | The task exists and runs in the user's own security context. |

Prefer a supervisor that owns the service across runs, such as `docker compose up -d` on Linux and macOS, which recreates a service's containers only when its configuration or image changed, or a service manager. A hook whose next step uses the service should wait until the service accepts connections, since these start commands can return before it does.

On Windows, a hook whose Job Object could not be created or assigned still runs, with the failure logged, and that teardown then reaches only the shell itself. Without a Job Object, Sortie checks after the shell exits for processes descended from it that are still running, and logs the WARN record `subprocess tree did not settle` when it finds one or cannot check one; its `survivors` and `unexamined` attributes list them.

When a hook that exits on its own leaves a process running that it did not start through one of the routes above, Sortie logs one INFO record, `leftover processes terminated after the command exited`, carrying `hook` and `workspace`.

A termination that still cannot confirm the group or job empty once the 2-second bound elapses logs the WARN record `subprocess group termination failed after the launch returned`. Neither WARN record carries `hook` or `workspace`: they name the launch by `command`, the shell's executable name.

On Windows, a Job Object member that Sortie cannot open or query counts as still running, not as gone, so the termination keeps resending until that bound elapses.

For the practical walkthrough, see [how to set up workspace hooks: start a service that outlives a hook](/guides/setup-workspace-hooks/#start-a-service-that-outlives-a-hook).

### Hook environment variables

| Variable                  | Value                                         |
| ------------------------- | --------------------------------------------- |
| `SORTIE_ISSUE_ID`         | Tracker-internal issue ID.                    |
| `SORTIE_ISSUE_IDENTIFIER` | Human-readable ticket key (e.g., `PROJ-123`). |
| `SORTIE_WORKSPACE`        | Absolute path to the workspace directory.     |
| `SORTIE_ATTEMPT`          | Current attempt number (integer).             |
| `SORTIE_SSH_HOST`         | Target SSH host for the current session. Present only when [SSH worker mode](#worker) is active. |
| `SORTIE_RULE_NAME`        | Name of the dispatch rule the attempt runs under. Set on `after_create`, `before_run`, and `after_run` when a named rule was selected. See the [dispatch rule variables](/reference/environment/#dispatch-rule-variables). |
| `SORTIE_STAGE`            | `stage` label of that rule. Set on the same hooks when the rule has one. |
| `SORTIE_RUN_OUTCOME` | How the attempt ended: `"succeeded"`, `"stopped"`, `"failed"`, `"cancelled"`. Set on `after_run`. See the [`after_run` variables](/reference/environment/#after_run-hook-variables). |
| `SORTIE_SELF_REVIEW_STATUS` | Self-review outcome: `"disabled"`, `"passed"`, `"cap_reached"`, `"error"`. Set on `after_run`. |
| `SORTIE_SELF_REVIEW_SUMMARY_PATH` | Absolute path to `.sortie/review_summary.md`. Absent when self-review did not run. |

### Restricted environment

Hook subprocesses do not inherit the full parent process environment. They receive:

- On Linux and macOS, this allowlist: `PATH`, `HOME`, `SHELL`, `TMPDIR`, `USER`, `LOGNAME`, `TERM`, `LANG`, `LC_ALL`, `SSH_AUTH_SOCK`, `XDG_RUNTIME_DIR`, `DBUS_SESSION_BUS_ADDRESS`. Windows has [its own list](/reference/environment/#inherited-variables).
- Parent environment variables prefixed with `SORTIE_`, except [`SORTIE_SETUP_TOKEN`](/reference/environment/#setup-variables), which Sortie removes from its environment at start, and except `SORTIE_RULE_NAME` and `SORTIE_STAGE`, which reach a hook when the orchestrator injects them. A variable that [`access`](#access) names is removed too, whatever its prefix.
- The orchestrator-injected variables listed above.

All other parent variables are stripped. Secrets such as `JIRA_API_TOKEN` or `AWS_ACCESS_KEY_ID` are not available unless exposed under a `SORTIE_` prefix in the parent environment.

> [!NOTE]
> Hooks run under POSIX `sh` and do not source login profiles. Tools that depend on login-shell initialization (`nvm`, `rbenv`, `pyenv`) require a nested invocation: `bash -lc 'nvm use 20 && npm ci'`.

```yaml
hooks:
  after_create: |
    git clone --depth 1 --no-single-branch git@github.com:myorg/myrepo.git .
    npm ci
  before_run: |
    set -e
    git fetch origin
    branch="sortie/${SORTIE_ISSUE_IDENTIFIER}"
    git checkout "$branch" 2>/dev/null || git checkout -b "$branch" origin/main
    if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
      git merge --ff-only "origin/$branch"
    fi
  after_run: ./hooks/post-run.sh
  timeout_ms: 120000
```

> [!NOTE]
> `after_create` runs only when the per-issue workspace directory is first created, so the clone above starts in an empty directory. When `after_create` fails, Sortie removes the directory, and the retry again starts empty; a clone error such as "destination path already exists" does not come from this example. An SSH clone must reach its key through `SSH_AUTH_SOCK` or `~/.ssh` via `HOME`, because a variable outside the [restricted environment](#restricted-environment), such as `GIT_SSH_COMMAND`, is stripped.

---

## `agent`

Coding agent adapter, concurrency, timeouts, and retry behavior. These fields control the orchestrator's scheduling decisions, not the agent process itself. Adapter-specific settings use [separate pass-through blocks](#adapter-pass-through-configuration).

| Field                            | Type    | Default         | Description                                                                           |
| -------------------------------- | ------- | --------------- | ------------------------------------------------------------------------------------- |
| `kind`                           | string  | `claude-code`   | Agent adapter identifier. Built-in adapters: `claude-code`, `codex`, `agent-client-protocol` (a generic kind driving any runtime that speaks the [Agent Client Protocol](/reference/adapter-agent-client-protocol/), named by `command`), and `mock`, which simulates a session for local testing and launches no process. Any other name fails the load. |
| `command`                        | string or list of strings | the kind's default command | Command that launches the agent, read for the default kind only: `dispatch.default.agent` when set, otherwise `agent.kind`. It applies to kinds that run a local subprocess (`claude-code`, `codex`, `agent-client-protocol`). Every one of them except `agent-client-protocol` has a default command (`claude`, `codex app-server`), so `command` can be left out; `agent-client-protocol` has none and requires it, and it also carries the flag or subcommand that puts the named binary into protocol mode. A kind that a [`dispatch` rule](#dispatch) selects, and that is not the default kind, never reads this field and launches its own default command. Adapters that do not start a local process ignore this field. Written as a string, the value is split on whitespace into an argument vector on a local launch and run without a shell, so shell syntax is not interpreted and `~` and `$VAR` are not expanded. When [`worker.ssh_hosts`](#worker) sends the agent to a remote host, the string reaches the remote shell unsplit, so shell syntax in it is interpreted there. Sortie waits for the agent it starts and talks to it, so a string ending in `&` detaches the agent and the session cannot work. Written as a list, element zero is the program and each later element is one argument, passed exactly as written: a local launch neither splits nor expands it, and over SSH each element reaches the remote shell as one word. Use the list form when the program path or an argument contains a space. A list must not be empty, and every element must be a non-empty string. [`SORTIE_AGENT_COMMAND`](/reference/environment/#agent-variables) sets the string form and replaces a list written in the file. |
| `max_turns`                      | integer | `20`            | Maximum turns per worker session. The worker re-checks tracker state after each turn. |
| `max_sessions`                   | integer | `0` (unlimited) | Maximum completed sessions per issue before the orchestrator stops retrying. Must be non-negative. The separate `max_consecutive_absences` governs the consecutive-absence ceiling below. A run that a provider usage limit refused is not counted when the provider reported a future reset time, the run produced no output tokens, no turn made a model request that no token figure covers, and either the run has a token figure or the runtime is known to show every model request it makes. OpenCode is such a runtime while Sortie has its [session titles off](/reference/adapter-agent-client-protocol/#token-accounting). Every other refused run counts. Reaching this ceiling also posts one comment on the issue naming the session budget and `agent.max_sessions` as the setting that raises it. A failed CI check that Sortie queues a fix for counts too, which affects [how far to raise this ceiling](/reference/reactions/#failing-checks-and-agentmax_sessions) for a waiting fix. |
| `max_tokens`                     | integer | `0` (unlimited) | Cumulative per-issue token ceiling, counted in tokens without prompt-cache reads: for each session, `total_tokens` less `cache_read_tokens`, floored at zero, with cache writes still counted. This holds for every agent kind; a kind that reports no cache reads counts its full `total_tokens`. Sortie sums that count over every completed session of the issue from run history, adds the running session's own, and stops once the sum reaches a non-zero budget. The dashboard, the JSON API, and the `cost_budget` tool report the same count. Three lanes evaluate it: the retry timer and the poll tick's rebuild each block the next dispatch, and Sortie stops the session already running as soon as a usage figure carries the sum to the ceiling. When this cancellation is what ends the session, it is recorded with status `budget_stopped` and increments `sortie_runs_stopped_by_budget_total`. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue). Independent of `max_sessions` and `max_cost_usd`; the first ceiling reached wins. A run whose agent reported no token usage contributes nothing to the sum; that case and a failed token-sum query both allow the dispatch with a warning instead of blocking it. On the in-flight lane a failed read leaves the run going, unless the running session's own spend has reached the ceiling by itself, which needs no read to establish. Must be non-negative. Reaching this ceiling also posts one comment on the issue naming the token budget and `agent.max_tokens` as the setting that raises it, and counting the sessions stopped in flight when there were any. `token_warning_percent`, below, warns before this ceiling stops a run. |
| `max_cost_usd`                   | number  | `0` (unlimited) | Per-issue ceiling on the issue's estimated cost, in US dollars. The figure is the cost recorded with each of the issue's finished runs plus the running session's live estimate, each priced under the rates in force; see [`token_rates`](#token_rates) and [`price_table`](#price_table) for where prices come from. It is Sortie's estimate, not your provider's bill, and can differ from a cost your runtime reports. Unlike `max_tokens`, it counts prompt-cache reads, because they are priced. Three lanes evaluate it, the same three as `max_tokens`: the retry timer and the poll tick's rebuild each block the next dispatch, and Sortie stops the session already running as soon as a usage figure carries the figure to the ceiling. A held issue is recorded with reason `money_budget`; when several ceilings are reached at once, `money_budget` wins over `token_budget`, which wins over `session_budget`. A session stopped in flight is recorded with status `budget_stopped`, its error stating the estimated cost against the ceiling (`Sortie stopped the run because the issue's estimated cost, $12.40, reached its limit of $10.00.`), and increments `sortie_runs_stopped_by_budget_total` with reason `money_budget`. Reaching the ceiling also posts one comment on the issue naming the money budget and `agent.max_cost_usd` as the setting that raises it, stating the estimated cost against the ceiling (prefixed `at least` when the cost is a lower bound), and counting the sessions stopped in flight when there were any. The hold clears on the next poll tick after the ceiling is raised above what the issue has used, or removed. A session stops at the first usage figure after the spend, so a run can pass the ceiling by what the agent spends before that report: about one model request for a kind whose figures arrive during each turn, a whole turn for a kind whose figures arrive when a turn ends. Leave headroom below the amount you cannot afford to exceed. A run Sortie cannot fully price, because no rate prices its model or a token class it spent has no rate, or whose usage was not fully reported, makes the figure a lower bound: the ceiling counts only what was priced, and while that lower bound is below the ceiling Sortie logs `money budget cannot be fully evaluated, allowing dispatch` and dispatches. A failed read of the issue's run history also allows the dispatch, with a warning. On the in-flight lane a failed read leaves the run going, unless the running session's own estimate has reached the ceiling by itself. The ceiling cannot be reached for a kind whose sessions report no token usage, and it holds no issue while no rate source is available. [`sortie validate`](/reference/cli/#validate) and the running service report these as the warnings `agent.max_cost_usd.no_usage_reporting` and `agent.max_cost_usd.no_rate_source`; neither blocks dispatch. The built-in price table is on by default, so runs are priced with no configuration. Must be a finite, non-negative number, written as a number or a quoted number. Overridable through `SORTIE_AGENT_MAX_COST_USD`. `token_warning_percent` applies to `max_tokens` only. While the ceiling is above `0`, the `cost_budget` tool also reports the issue's money figures; see the [agent extensions reference](/reference/agent-extensions/#cost_budget). See [how to control agent costs](/guides/control-costs/#cap-an-issues-spend-in-dollars). |
| `max_daily_cost_usd`             | number  | `0` (no ceiling) | Instance-wide ceiling on estimated cost, in US dollars, for the current UTC calendar day, across all issues. The day starts at 00:00 UTC. Its spend is the cost recorded with every run that ended in it plus the live estimate of the sessions running now, each priced under the rates in force; see [`token_rates`](#token_rates) and [`price_table`](#price_table). It is Sortie's estimate, not your provider's bill. While the spend is at or above the ceiling, Sortie starts no new agent session. The poll tick dispatches nothing, and each candidate it holds increments `sortie_candidate_holds_total` with reason `daily_spend_ceiling`. A retry that comes due, whether a failure retry, a continuation, or a pull request reaction, is kept, not dispatched: its attempt number, error, and stored entry stay as they were, and it is checked again after `polling.interval_ms`. Sessions already running are not stopped, so the day's total can pass the ceiling by what they spend. Nothing in this setting counts against an issue's own `max_sessions`, `max_tokens`, or `max_cost_usd`. The hold ends on the first poll tick or retry check after the UTC day ends, after the ceiling is raised above the day's spend, or after it is removed, and dispatch resumes only once every reached window (day, week, month) has cleared. A run Sortie cannot fully price, or whose usage was not fully reported, makes the figure a lower bound: the ceiling counts only what was priced, and while that lower bound is below the ceiling Sortie logs `spend ceiling cannot be fully evaluated, allowing dispatch` once for the window and dispatches. A failed read of run history keeps the last result and logs `spend ceiling check failed, keeping the last result`; with no earlier result the window does not hold. [`sortie validate`](/reference/cli/#validate) and the running service warn with `agent.max_daily_cost_usd.no_usage_reporting` for a kind that reports no token usage, which the ceiling cannot count, and `agent.max_daily_cost_usd.no_rate_source` while no price source is available; neither blocks dispatch. A hold shows as the `spend_ceiling_reached` attention item, in the **Budget** card of the **Usage** section of the dashboard's **Overview**, and in the `spend_ceiling` member of `GET /api/v1/state`. Must be a finite, non-negative number, written as a number or a quoted number. Overridable through `SORTIE_AGENT_MAX_DAILY_COST_USD`. See [how to control agent costs](/guides/control-costs/#cap-what-the-whole-instance-spends). |
| `max_weekly_cost_usd`            | number  | `0` (no ceiling) | The same ceiling for the current UTC week, which runs from Monday 00:00 UTC to the next Monday 00:00 UTC. Everything under `max_daily_cost_usd` applies, with the reason `weekly_spend_ceiling`, the warnings `agent.max_weekly_cost_usd.no_usage_reporting` and `agent.max_weekly_cost_usd.no_rate_source`, and the override `SORTIE_AGENT_MAX_WEEKLY_COST_USD`. A finished run counts in the week that contains the moment it ended, wherever it started: a run that starts on Sunday and ends after midnight counts in the following week. The reset is the next Monday at 00:00 UTC, and the week boundary does not follow the calendar month or year, so a week can span two months. |
| `max_monthly_cost_usd`           | number  | `0` (no ceiling) | The same ceiling for the current UTC calendar month, which starts at 00:00 UTC on the first. Everything under `max_daily_cost_usd` applies, with the reason `monthly_spend_ceiling`, the warnings `agent.max_monthly_cost_usd.no_usage_reporting` and `agent.max_monthly_cost_usd.no_rate_source`, and the override `SORTIE_AGENT_MAX_MONTHLY_COST_USD`. The three ceilings are independent, and any one of them holds dispatch; each window that has reached its ceiling shows as its own `spend_ceiling_reached` attention item. While several hold, the candidate hold reason is that of the holding window that resets latest, and the longer window on a tie, so `monthly_spend_ceiling` outranks `weekly_spend_ceiling`, which outranks `daily_spend_ceiling`. Dispatch resumes only once every holding window has cleared, so a daily hold that ends while the week still holds changes nothing, and a raised or removed ceiling clears only its own window. |
| `token_warning_percent`          | integer | `0` (off)       | Warning threshold below `max_tokens`, as a percentage of the ceiling. The threshold in tokens is that percentage of `max_tokens`, rounded up to the nearest whole token. Must be `0` to `99`; an out-of-range value is rejected as a configuration error when the configuration loads. Has no effect while `max_tokens` is `0`; [`sortie validate`](/reference/cli/#validate) reports that combination as an `ineffective_setting` warning. Evaluated on the same live per-issue token sum the ceiling reads: once when a run is dispatched and again on each usage figure while it runs. While set above `0`, the `cost_budget` tool's response always carries `warning_tokens` and `warning_reached`; `warning_reached` turns `true` once the sum reaches the threshold, and Sortie also logs one warning for that run at that point, so the agent can wrap up or hand off before `max_tokens` stops the run. A run warns at most once. See [how to control agent costs](/guides/control-costs/#warn-before-the-ceiling-stops-a-run). |
| `max_consecutive_absences`       | integer | `3`             | Bounds how many runs in a row may be observed to have produced no evidence of work before the issue is parked. Any run that produces evidence of work resets the count to zero. The separate `max_sessions` governs the total per-issue session budget; the two ceilings are independent. Unlike `max_sessions`, `max_tokens`, and `max_cost_usd`, `0` does not mean unlimited here: `0` and negative values are rejected as a configuration error. |
| `max_concurrent_agents`          | integer | `10`            | Global concurrency limit across all issues.                                           |
| `max_concurrent_agents_by_state` | map     | `{}`            | Per-state concurrency limits. Keys are state names, lowercased for matching. Non-positive or non-numeric entries are silently ignored; an entry outside the range an integer setting accepts is rejected when the configuration loads instead. |
| `turn_timeout_ms`                | integer | `3600000` (1h)  | Total timeout for a single agent turn. When the deadline passes, Sortie cancels the turn and the attempt fails as `turn_timeout`; a turn that completed or failed on its own keeps its own outcome even if it finished after the deadline. Must be positive; a non-positive value is rejected when the configuration loads. Unlike `stall_timeout_ms` below, this bound cannot be disabled. |
| `read_timeout_ms`                | integer | `5000` (5s)     | Timeout for startup and synchronous operations. A wait that ends only once the model backend has answered, the `agent-client-protocol` `initialize` response, lasts at least 60 seconds whatever this value is. |
| `stall_timeout_ms`               | integer | `300000` (5m)   | Inactivity timeout. On each poll tick, Sortie stops a running session that has emitted no agent event for longer than this value and schedules a retry with exponential backoff. Silence is measured from the session's latest agent event, one the worker has sent but Sortie has not yet applied included, or, before its first event, from the session's start. `0` or negative disables stall detection. A reloaded value applies from the next poll tick, to sessions already running too. |
| `stop_grace_ms`                  | integer | `5000` (5s)     | How long an adapter waits for the agent to exit on its own after a graceful termination signal, before it force-terminates the process group. On an SSH worker host the agent gets the same period, rounded up to whole seconds, once its SSH connection closes (see [remote agent shutdown](#remote-agent-shutdown)). Must be positive and no greater than `9223372036854` (about 292 years); any other value is rejected when the configuration loads. An adapter that launches no process, such as `mock`, has no such period. Stopping one session is allowed this value plus a fixed 15 seconds for the output collection and process reaping that follow it, 20 seconds at the default. The force-terminate step itself waits for the process group to report no member left, resending the termination for up to 2 more seconds when a member needs more than one resend to clear, so a session whose process group is slow to tear down can take up to 2 seconds longer than that total. Raising `stop_grace_ms` raises both that bound and the [shutdown worker-drain ceiling](/reference/cli/#signals) by the same amount. |
| `max_retry_backoff_ms`           | integer | `300000` (5m)   | Maximum delay cap for exponential backoff on retries. A refusal by a provider usage limit that reports when it resets is the exception: the retry waits for that reset, past this cap, for at most 7 days. |

`max_concurrent_agents`, `max_concurrent_agents_by_state`, `max_retry_backoff_ms`, `max_sessions`, `max_tokens`, `max_cost_usd`, `max_daily_cost_usd`, `max_weekly_cost_usd`, `max_monthly_cost_usd`, `token_warning_percent`, and `max_consecutive_absences` reload dynamically without restart; a reloaded `max_tokens` or `max_cost_usd` reaches the sessions already running from the next poll tick onward, and applies at the next retry evaluation.

A reloaded `token_warning_percent` reaches the event loop the same way: a run already in flight that has not yet warned is evaluated against the new threshold from its next usage figure, and a run dispatched after the reload starts under it.

All other fields apply to future dispatches only, except where the per-field Dynamic reload table at the end of this document states a finer-grained answer.

### Converted agent kinds

A retired agent kind has no adapter, but Sortie converts it onto a replacement kind at load instead of refusing it. The list of retired kinds is empty: every unregistered name fails the load.

When a kind is retired, the conversion covers `agent.kind`, `dispatch.default.agent`, each `dispatch.rules[i].agent`, and the kind's settings blocks. It happens in memory, and Sortie never rewrites `WORKFLOW.md`. Sortie reports one [`agent.kind.retired`](/reference/cli/#advisory-warnings) warning per converted kind, and a setting the conversion cannot carry fails the load. The conversion is temporary: a later release removes it, and the name then fails like any other unknown kind.

### Credential verification

Before a worker attempt sends the working session's first turn, it opens a separate, short-lived session with the configured agent kind, asks it to answer one fixed prompt, and closes that session again. This runs for every agent kind and every host, including one assigned from [`worker.ssh_hosts`](#worker), unless Sortie has already [proved the same agent setup within the last 15 minutes](#when-sortie-skips-the-check). There is nothing to configure. Its purpose is to catch a credential the runtime cannot actually use before the agent starts working the issue, rather than partway through a turn.

A runtime that cannot complete that one request fails the worker attempt with error kind `credential_unverified` before any working turn runs. A runtime that exits before it responds fails it with `port_exit` instead, carrying its exit status and the end of its standard error; see the [early exit report](/reference/errors/#early-exit-report). Either failure is retryable with exponential backoff, the same as most agent errors; see the [`credential_unverified` row](/reference/errors/#agent-errors) for what else can surface from this step and what to do about it.

The step reuses the session's own configuration, so it authenticates exactly the way the working session that follows it would. The extra time to start and stop the short-lived session is wall-clock overhead only; it is not itself token spend.

#### When Sortie skips the check

Sortie keeps a proof of each agent setup that completed a request. The setup is the agent kind, its command, its SSH host, the names of the environment variables carried to that host, and the kind's settings block. The workspace is not part of it. A proof stays fresh for 15 minutes after the last check or the last working turn of that setup that ended as completed, so every such turn renews it.

An attempt that finds a fresh proof logs `agent credential verification skipped` with the time of the proof, in place of `agent credential verified`, and goes straight to the working session. It sends no verification request and pays for none.

Sortie drops a proof when:

- a check of that setup fails, unless the attempt was cancelled;
- an attempt ends in an error and none of its working turns completed;
- an attempt ends with `credential_unverified`, whichever turn raised it;
- any part of the setup changes, so a reload that edits the command or the settings starts a new proof.

Sortie keeps proofs in memory, so a restart forgets them, and attempts that start together on the same setup each run the check.

A proof can outlive the credential it proved. After a revocation inside the window, the next attempt skips the check and fails on its first working turn, which drops the proof; the retry runs the check and names the credential. A workspace whose own project configuration selects another provider or model fails the same way while a proof from another workspace stands.

#### What the check costs

An attempt that runs the check pays one model request at the configured model's rate, and the request counts in the run's token usage, its cost estimate, and `agent.max_tokens` the same way a working turn's spend does. It also counts in the API request count of a kind whose [figures arrive during each turn](#usage-reporting-by-agent-kind). A session that reports no token figure, such as a Kiro CLI session on `agent-client-protocol`, has no figure to count. An attempt that skips the check carries none of this.

The request runs in a session of its own, which Sortie closes or deletes as described under [session cleanup and waits](#session-cleanup-and-waits). A figure read from the runtime's own record of the working session therefore falls short of the run's figure by that request.

#### What the request carries

The request drops the agent's instructions, tools, and skills wherever the runtime lets a single launch drop them without changing the credential, model, provider, or endpoint. It does not send a kind setting whose only effect is prompt text or tool visibility. Every other setting reaches it unchanged. Project instructions are the instruction files the runtime reads from the workspace; user instructions are the ones it reads from the operator's home directory.

| Agent kind | What the request still carries |
|---|---|
| `claude-code` | Nothing of the agent's context. |
| `codex` | The user instructions and the built-in tools that have no switch. |
| `agent-client-protocol` | Everything, except on a local launch of a runtime with its own reductions; see [the verification request](/reference/adapter-agent-client-protocol/#the-credential-verification-request). |
| `mock` | Nothing; the kind launches no process. |

Each kind's adapter page names the switches it uses and the settings it leaves out.

A runtime build that rejects one of these switches can exit before it responds. When the first check session never reaches the model, because the runtime exits before it answers or the session fails to start with `port_exit` or `response_error`, Sortie logs a warning that carries the first failure and runs the check once more with the full context. That session's outcome is the check's outcome. A timeout, a `credential_unverified` failure, and an SSH connection failure start no second session.

#### Session cleanup and waits

Every built-in kind cleans up after itself where its runtime allows it: `claude-code` disables session persistence for this one session, so it leaves no file behind; `codex` marks the session ephemeral and read-only; `agent-client-protocol` deletes it only when the runtime's own handshake advertises a delete method, and otherwise falls back to whatever teardown a working session on that runtime would use, which for a runtime whose handshake advertises neither a close nor a delete method leaves the conversation in the runtime's own store; `mock` creates nothing to clean up.

See each kind's own adapter reference for the exact mechanism, and the [Agent Client Protocol kind's session-close section](/reference/adapter-agent-client-protocol/#session-close) for which specific runtimes fall into that last case.

`agent.read_timeout_ms` bounds this step's own network waits the same way it bounds a working session's; the [Agent Client Protocol adapter](/reference/adapter-agent-client-protocol/#agent-section) additionally holds its handshake open for at least 60 seconds regardless of a shorter `read_timeout_ms`, because a runtime that has to establish its credential with its own backend before it answers needs more room than an already-authenticated one does. See that adapter's own `read_timeout_ms` row for the detail.

### Usage reporting by agent kind

Every agent kind Sortie ships declares when a session's token figure reaches the orchestrator and what the figure attributes to. Sortie derives the pair from the usage sources the kind attaches, which are the same on a local launch and over SSH, and fixes it for the session at dispatch; neither the kind's own block nor the runtime a command starts changes it. The [JSON API](/reference/http-api/#get-apiv1state-system-state) carries the pair on each running entry as `usage_arrival` and `usage_attribution`, and carries `usage_arrival` for each agent kind the workflow dispatches under `config`. The dashboard prints it under **Usage reporting** in [**Workflow**](/reference/dashboard/#workflow): `<kind>: reports tokens` for `incremental` and `turn_end`, `reports none` for `none`, and `not declared` for any other value. For what a run records about where its figure came from and when it is a lower bound, see [spend measurement](/concepts/spend-measurement/).

| Agent kind | `usage_arrival` | `usage_attribution` | Where the figure comes from |
|---|---|---|---|
| `claude-code` | `incremental` | `per_model` | Streamed `assistant` events carry a figure for each model request while the turn runs. The turn's `result` events settle it when the process exits, and the session journal settles a turn they do not cover. See [Claude Code adapter reference](/reference/adapter-claude-code/#token-accounting). |
| `codex` | `incremental` | `per_model` | The app-server's token-usage notification, sent after each model request, carries a total cumulative over the thread, and Sortie takes the run's figure from it by subtracting what the thread held before the run. The thread's rollout file settles a turn the notifications leave unsettled. See [Codex adapter reference](/reference/adapter-codex/#token-accounting). |
| `agent-client-protocol` | `turn_end` | `session_total` | The usage declaration Sortie selects for the session's runtime: the `usage` member of the `session/prompt` result, the runtime's own records, or both. A turn whose records name the serving model is split by that model. Kiro CLI reports credits and no token figure. See [Agent Client Protocol adapter reference](/reference/adapter-agent-client-protocol/#token-accounting), [Gemini CLI on the Agent Client Protocol](/reference/agent-client-protocol-gemini/), and [Kiro CLI credits](/reference/agent-client-protocol-kiro/#spend-in-credits). |
| `mock` | `incremental` | `session_total` | Canned figures from a simulated session; the kind launches no process. `mock.report_token_usage` and `mock.model_name` decide whether a session emits figures and which model they name, not the declared pair. |

Every kind in the table can carry a token figure on every launch, so none declares `none`. A session can still end with no figure: a Kiro CLI session, a runtime on `agent-client-protocol` that sends no `usage` member, or a `mock` session with `report_token_usage: false`. Sortie records such a run as unmeasured, and with `agent.max_tokens` set it logs `run reported no token usage, token ceiling could not bound it` when the run ends. The run adds nothing to `agent.max_tokens`, and `agent.turn_timeout_ms` still bounds it.

`agent.token_warning_percent` is checked at dispatch against the issue's completed sessions and then against each figure the running session reports, so a session that reports nothing reaches it only through what the issue's completed sessions add up to. The `cost_budget` tool's `warning_reached` reads `used_tokens`, the issue's completed sessions plus the running session's own figure. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue) for what the ceiling does when a session reaches it, and the [logging guide](/guides/monitor-with-logs/#token-ceiling-stops-a-run-in-flight) for the records that surround it.

A session's API request count is a count of requests only where figures arrive during each turn, the one arrival that emits a figure per model API request. The API's `api_request_count` carries a number for such a session while no turn has begun or once a figure has arrived. It carries no count for one whose first turn has begun with nothing counted, or for any other session.

[`token_rates`](#token_rates) prices a session from the token figure it reports, so a session that reports none has nothing to price. [`sortie validate`](/reference/cli/#validate) warns with `agent.kind.no_usage_reporting`, `agent.max_cost_usd.no_usage_reporting`, and `agent.kind.no_cost_estimate` only for an agent kind that can carry no token figure on any session the configuration produces, which no kind in the table is. A session that ends with no figure draws none of these warnings.

```yaml
agent:
  kind: claude-code
  command: claude
  max_turns: 5
  max_sessions: 3
  max_tokens: 1500000
  max_concurrent_agents: 4
  stall_timeout_ms: 300000
  max_concurrent_agents_by_state:
    in progress: 3
    to do: 1
```

Agents can read the remaining token budget mid-session through the `cost_budget` tool; see the [agent extensions reference](/reference/agent-extensions/) for the tool contract and [how to control agent costs](/guides/control-costs/) for budget strategy.

---

## `dispatch`

Routing for the dispatch of each issue. Rules select an agent kind, a prompt template, and that kind's settings from the issue's tracker metadata, evaluated first-match-wins in declaration order. A rule can instead be selected by a stage label on the issue, and a rule can name the rule that a successful run moves the issue to, so rules form a [stage chain](#stage-chains).

The block can also set the [order in which waiting issues start](#candidate-order).

When the `dispatch` block is absent, every issue dispatches with the top-level `agent.kind`, the WORKFLOW.md body template, and the top-level settings block of that kind. The block is additive and changes no default.

The block accepts these keys:

| Field     | Type | Default     | Description                                                                 |
| --------- | ---- | ----------- | --------------------------------------------------------------------------- |
| `rules`   | list | _(absent)_  | Dispatch rules. A rule with `stage` is selected by its label first; the other rules are evaluated first-match-wins in YAML declaration order. See [Resolution and fallback](#resolution-and-fallback). |
| `max_consecutive_hops` | integer | the larger of `10` and the hops in the longest chain | Per-issue ceiling on consecutive automatic stage hops. Must be greater than `0` and at least the number of hops in the longest chain, which is that chain's rule count minus one. No upper bound. Absent or null takes the default. See [Stage chains](#stage-chains). |
| `default` | map  | _(absent)_  | Fallback selection applied when no rule matches. Keys: `agent`, `template`. It carries no settings block: a key that names an agent kind fails the load, because the top-level block of each kind holds the default settings. |
| `candidate_order` | list | _(absent)_ | The order in which waiting issues start. It selects no rule. Absent or `null` leaves the [default order](#candidate-order). |
| `partials` | list of strings | _(absent)_ | Files, or glob patterns that select files, whose `define` blocks every prompt template of the workflow can call. Entries resolve relative to the WORKFLOW.md directory. Absent, `null`, and `[]` select nothing. See [Partials](#partials). |

Each entry in `rules` accepts:

| Field      | Type   | Default      | Description                                                                                                  |
| ---------- | ------ | ------------ | ------------------------------------------------------------------------------------------------------------ |
| `name`     | string | _(absent)_   | Rule identifier recorded in logs, in run history, and in the dispatch rule-match metric, and passed to some hooks as [`SORTIE_RULE_NAME`](/reference/environment/#dispatch-rule-variables). Must match `^[a-z][a-z0-9_-]*$` when set, and must be unique. Required when the rule carries a settings block, `stage`, or `next`, and with a settings block must not be `default`. Unnamed rules report as `<none>`. |
| `stage`    | string | _(absent)_   | Stage label that selects the rule. An issue that carries the label runs on this rule wherever it sits in the list. Compared case-insensitively with the issue's labels, taken literally: no glob characters, no `$VAR` resolution, and surrounding white space is part of the label. A rule with `stage` cannot carry `match` and must have a `name`. Some hooks receive the label as [`SORTIE_STAGE`](/reference/environment/#dispatch-rule-variables). See [Stage chains](#stage-chains). |
| `next`     | string | _(absent)_   | `name` of the rule a successful run advances the issue to. The named rule must exist, must not be this rule, and must carry `stage`. The rule that carries `next` must have a `name`, may be any rule, with or without `stage`, and requires `tracker.handoff_state`. See [Stage chains](#stage-chains). |
| `match`    | map    | _(absent)_   | Predicate block. On a rule without `stage`, an absent or empty `match` matches every issue (catch-all).        |
| `agent`    | string | _(fallback)_ | Agent kind for matching issues. Must name a registered adapter. Falls through to `default.agent`, then `agent.kind`. |
| `template` | string | _(fallback)_ | Prompt template path, relative to the WORKFLOW.md directory. Falls through to `default.template`, then the body template. |
| `<kind>`   | map    | _(absent)_   | Settings block for the agent kind the rule runs, written under that kind's name, for example `claude-code:`. Holds the keys the kind's top-level block accepts. See [Rule settings blocks](#rule-settings-blocks). |

A rule must carry at least one of `match`, `stage`, `agent`, `template`, or a settings block; `next` alone does not count. A key in a rule that is not one of these and does not name a registered agent kind fails the load as an unknown key.

A session a rule routes to an agent kind other than the top-level `agent.kind` reads the matching [adapter pass-through block](#adapter-pass-through-configuration) and no other, with the rule's own settings block laid over it.

When neither the top-level block nor a rule's block exists for that kind, Sortie refuses to dispatch rather than falling back to the shared `agent` settings: the check fires as [`dispatch.agent.missing_block`](/reference/errors/#startup-and-configuration-errors), which fails `sortie validate` and blocks Sortie from starting; a fault introduced only by a later config reload blocks dispatch on every poll instead, until the block is added.

A kind that every one of its selectors reaches through a rule carrying its block needs no top-level block.

The default kind is the kind resolution produces when no rule supplies an agent: `dispatch.default.agent` when set, otherwise `agent.kind`. Only it reads [`agent.command`](#agent).

### Match predicates

The `match` block accepts the keys below. A rule matches when every key present in the block matches (AND across keys); within a single key, a list matches when any element matches (OR within a key). Absent keys do not participate.

| Key          | Type           | Matching                                                                          |
| ------------ | -------------- | --------------------------------------------------------------------------------- |
| `labels`     | string or list | Glob (`*`, `?`, `[set]`) against the adapter-normalized lowercase label set, ignoring the letter case of the pattern. |
| `issue_type` | string or list | Case-insensitive equality. Globs are not expanded.                                |
| `priority`   | name, list, or predicate | The tracker's priority name, or a comparison of its priority number. See [priority conditions](#priority-conditions). |
| `identifier` | string or list | Glob against the issue key or number.                                             |
| `assignee`   | string or list | Case-insensitive equality. An issue with no assignee never matches a non-empty value. |
| `title`      | string or list | Whole-word phrase against the issue title. No wildcards. An issue with an empty title never matches. See [Title phrases](#title-phrases). |

Tracker support differs. Every tracker supplies a title, `labels`, `assignee`, and `identifier`, which is the issue number on GitHub, GitLab, and Gitea and a key such as `ACME-123` on Jira and Linear. `issue_type` is empty on Linear and Gitea, and what `priority` can compare is in the [table below](#priority-conditions).

A `labels`, `issue_type`, `identifier`, or `assignee` key whose value is null or an empty list is left out of the match, and so is a null `priority`. A `title` key in that state, or an empty list of priority names, fails the load instead.

#### Priority conditions

`priority` takes one of two forms, in a `match` block and in [`candidate_order`](#candidate-order) alike.

- **Names.** One name or a list, such as `priority: [Urgent, High]`, compared with the tracker's own name for the issue's priority. Letter case is ignored and there are no wildcards.
- **Predicate.** A map with exactly one operator, which compares the tracker's priority number. `in` takes a list of integers, and the other operators take one integer.

| Operator | Match condition                                       |
| -------- | ----------------------------------------------------- |
| `eq`     | Equal to the value.                                   |
| `in`     | A member of the list, for example `{ in: [1, 2] }`.   |
| `lt`     | Less than the value.                                  |
| `lte`    | Less than or equal to the value.                      |
| `gt`     | Greater than the value.                               |
| `gte`    | Greater than or equal to the value.                   |

An issue without the name or the number that a condition compares never matches it. Which forms can match, and how issues order by priority, depend on `tracker.kind`.

| `tracker.kind` | Number | Name | Priority order |
| --- | --- | --- | --- |
| `jira` | The priority's ID | The priority's name | The order Jira lists its priorities in, most urgent first |
| `linear` | `1` to `4` | `Urgent`, `High`, `Medium`, `Low` for `1` to `4` | Urgent first |
| `file` | The number in the file | None | Lower number first |
| `github` | None | The option chosen in the [`Priority` issue field](/reference/adapter-github/#priority-field) | The option order in the field's definition |
| `gitlab`, `gitea` | None | None | None |

On Jira, write names. A site can add and reorder priorities, so an ID doesn't say how urgent a priority is. On GitLab and Gitea, match a priority label with `labels`.

#### Title phrases

The `title` key takes one phrase or a list of phrases. It matches when any phrase appears in the issue title as whole words.

- **Case and spacing.** Letter case is ignored: every case form of a letter compares equal, so `σ`, `ς`, and `Σ` match each other. A letter that only expands under full case folding stays distinct, so `ß` does not match `ss`. White space at either end of a phrase or a title is ignored, and each run of white space, tabs and no-break spaces included, compares as one space. The invisible emoji variation selectors U+FE0E and U+FE0F are dropped from both sides, so a phrase written without one matches a title that carries one.
- **Whole words.** A word is a run of letters, digits, and combining marks. Every other character, hyphen and underscore included, separates words. A phrase matches only where it neither starts nor ends inside a word: `fix` matches `Fix login redirect` but neither `Add prefix to logs` nor `Fixes typo in docs`.
- **Punctuation in a phrase.** A phrase that starts or ends with a character that is not part of a word, such as `[docs]` or `wip:`, is held to no word boundary on that side. The punctuation must appear in the title: `[infra]` matches `[INFRA] rotate keys` but not `Improve infra docs`, while `infra` matches both.
- **Scripts written without spaces.** Each character of the Han, Hiragana, Katakana, Thai, Lao, Khmer, and Myanmar scripts counts as a word of its own, so `设计` matches inside `缓存设计文档`. A combining mark, such as a Thai vowel or tone mark, stays with the character before it in every script. Hangul is written with spaces and is not in this group: a bare noun such as `버그` does not match its in-title form `버그를`.
- **No wildcards.** A phrase is literal text. `*` and `?` match themselves, unlike in `labels` and `identifier`, and a phrase is never a regular expression. Accents and other combining marks are compared as written: `cafe` does not match `Café opening hours`.

A `title` key must list at least one phrase, and every phrase must contain a character other than white space. A null, bare, or empty-list `title` fails the load, and so does an empty or blank phrase; remove the key to leave the title out of the match. A `title` value or list element that YAML read as something other than text fails the load with a message that names the quoting that fixes it.

YAML reads an unquoted phrase that starts with `[` as a list, one that contains `: ` as a mapping, and a bare number or date as a number or a timestamp. Quote a phrase in these cases:

```yaml
match:
  title: ["[infra]", "fix: typo"]
```

Two unquoted forms escape the load check. `title: [infra]` is the list holding the word `infra`, so it loads and matches the bare word `infra`, not `[infra]`. `title: fix: typo` is not valid YAML, and the load fails with a front matter error.

`title` combines with the other keys under the rules above. In one `match` block it is ANDed with them. Across rules, the first rule in YAML order that matches wins, so an issue titled `[docs] Fix broken link` that also carries the label `bug` runs whichever of a `title` rule and a `labels` rule comes first. A rule whose only key is `title` is not a catch-all.

The title counts when a claim is first dispatched, like a label. Renaming an issue whose claim is held does not re-route it; the [selection is frozen](#freeze-and-reload). Whoever can edit an issue's title can change which rule it matches, and on many trackers that includes the author, who may not be allowed to change its labels. A rule whose settings or template not every author should reach pairs `title` with `labels` or `assignee`.

### Resolution and fallback

A rule is selected in three steps. The first step that yields a rule decides:

1. The target rule of the issue's latest [stage hop](#stage-chains), when the issue carries the stage label that hop added and a rule of that name still exists.
2. The rules that carry `stage`, when the issue carries one of their labels. Of several, the rule furthest along a chain runs: a staged rule that leads, through `next`, to another stage label the issue carries is set aside, and of the rules left the one listed first runs. Without `next` in the workflow, that is the first listed.
3. The rules without `stage`, first match in YAML order, then `dispatch.default`, then the workflow-wide defaults below.

A rule with `stage` never matches an issue that does not carry its label, and an earlier rule, a catch-all included, cannot capture an issue that carries one. An issue with several stage labels draws one `Warn` record, `several stage labels found`, with `stage_labels`, every stage label the issue carries in list order, and `rule_name`, the rule selected. The record is logged on each evaluation of the issue: a poll tick, or a retry that is routed again.

After a hop, the issue waits until the poll listing shows the label the hop added or, when the listing lacks it, until a direct read of the issue finds it still active, and then it is routed by the labels that read returns; the [state machine reference](/reference/state-machine/#candidate-eligibility) describes that wait.

`agent` and `template` resolve independently. Each follows this chain until a value is found:

1. The matched rule's `agent` or `template`.
2. `dispatch.default.agent` or `dispatch.default.template`.
3. The top-level `agent.kind`, and the WORKFLOW.md body template.

A rule's kind is therefore its `agent`, else `dispatch.default.agent`, else `agent.kind`. That is the kind its settings block must be named for.

Resolution runs at the issue's first dispatch. The resolved kind, template, and rule name are frozen for the life of the claim; retries and reaction-driven continuations reuse them. A retry that is waiting when the configuration reloads is the one exception; see [Freeze and reload](#freeze-and-reload).

### Stage chains

A rule that carries `next` names the rule an issue moves to after a successful run. The named rule carries `stage`, so the move, a stage hop, puts that rule's stage label on the issue. A chain is any number of rules linked by `next`; its last rule has no `next` and ends on `tracker.handoff_state` like any rule without chains. A stage is an issue label Sortie adds and removes, never a tracker state.

```yaml
tracker:
  active_states: ["To Do", "In Progress"]
  handoff_state: Human Review

dispatch:
  rules:
    - name: specify
      match:
        labels: ["feature"]
      next: implement
      template: ./prompts/specify.md
    - name: implement
      stage: stage-implement
      template: ./prompts/implement.md
```

A successful `specify` run makes a stage hop in place of the handoff write: Sortie adds `stage-implement`, removes the issue's other stage labels, and writes no tracker state, so the issue stays active and the next poll tick runs `implement` on a new claim and in a new session. A successful `implement` run, which has no `next`, moves the issue to `Human Review`.

A hop that cannot be made, because the label add fails or the issue's count reached `dispatch.max_consecutive_hops`, falls back to the handoff write. That count is the number of hops Sortie has made on the issue in a row; it is kept in the database and survives a restart.

The [state machine reference](/reference/state-machine/#stage-hop) gives the exact exits that hop, the recorded results, the log records, and every count reset.

For a copyable chain, placing an issue on a stage, and sending it back, see [how to configure dispatch rules](/guides/configure-dispatch-rules/#chain-rules-into-stages). For why chains work this way, see [stage chains](/concepts/stage-chains/).

### Rule settings blocks

A rule may carry one settings block, written under the name of the agent kind the rule runs. The block holds the keys that kind's top-level block accepts, so `model` and `effort` are the usual ones, and every other key the kind reads from its block is overridable the same way, per-invocation limits such as `claude-code.max_turns` included. Sortie does not check `model` or `effort` against a list of names; the runtime judges them, as it does for a top-level block.

```yaml
claude-code:
  permission_mode: bypassPermissions
  model: <default-model-id>

dispatch:
  rules:
    - name: hard
      match:
        labels: ["hard"]
      claude-code:
        model: <strong-model-id>
        effort: high
```

The block an attempt runs with is the top-level block of the rule's kind with the rule's block laid over it, one level deep:

- A key the rule writes replaces the inherited value whole, whatever its type. A map or a list is replaced, never merged or appended: `codex.turn_sandbox_policy`, `agent-client-protocol.env`, `agent-client-protocol.config_options`, and `agent-client-protocol.args` are the keys that hold one. An empty `args` list clears the inherited arguments, so a rule that changes one switch restates the whole list it keeps.
- A key the rule writes as `null` removes the inherited key, so the adapter sees it as never written and applies its own default. For `model` and `effort` that is the runtime's own default, except that a continued session of a kind that sets the model or the level through the runtime's session configuration, as `agent-client-protocol` does, runs the model and the level its runtime holds.
- Every key the rule does not write is inherited.
- A kind with no top-level block inherits nothing; the rule's block is the whole block.
- The rule's block is laid only over the top-level block of its own kind.

An adapter applies its defaults after the overlay, so no key is defaulted or coerced before it. `$VAR` and `${VAR}` references in a rule's block resolve as they do in a top-level block, and Sortie redacts their values under the same rules; an unset variable draws the `unresolved_extension_var` warning, with the field named `dispatch.rules[<i>].<kind>.<key>`.

A rule's block cannot write `kind`, `command`, `turn_timeout_ms`, `read_timeout_ms`, `stall_timeout_ms`, or `stop_grace_ms`. Sortie derives them from the [`agent`](#agent) section, which stays workflow-wide, so writing one in a rule would read as an override that does not happen. For the same reason a rule cannot override `agent.max_tokens`, `agent.max_cost_usd`, `agent.max_sessions`, `agent.max_consecutive_absences`, the concurrency and backoff limits, or `agent.max_turns`: every rule an issue passes through shares them.

A block must be a mapping. An empty block is written `{}`; a bare `claude-code:` key with no value fails the load.

### Candidate order

`dispatch.candidate_order` is one list that sets the order in which waiting issues start. It selects no agent, template, or settings; rules do that.

```yaml
dispatch:
  candidate_order:
    - rule: incident              # issues that meet the conditions of this rule
    - priority: [Urgent, High]    # the tracker's own names
    - state: Ready to Deploy
    - rest                        # every issue no other entry takes
    - labels: ["priority/low", "chore/*"]
  rules:
    - name: incident
      match:
        labels: ["incident"]
      template: ./prompts/incident.md
```

An entry is the word `rest`, or a map of the conditions below. An issue belongs to the first entry it meets. One that meets none belongs to `rest`, which is last when you don't write it. An entry after `rest` therefore starts after everything else.

| Condition | Compared with | Patterns | Letter case |
| --- | --- | --- | --- |
| `labels` | The issue's labels | Glob, as in `match` | Ignored |
| `state` | The issue's state as Sortie reads it | None | Ignored |
| `priority` | The tracker's priority name or number; see [priority conditions](#priority-conditions) | None | Ignored |
| `rule` | The `match` block or the stage label of the named rule | None | Exact, as in `next` |

The conditions of one entry must all hold. The values within one condition are alternatives, and a single value can stand without a list.

A `rule` condition borrows the rule's conditions and doesn't ask which rule runs the issue, so an issue that an earlier rule routes keeps its place. A rule with neither `stage` nor `match` takes every issue.

Within an entry, issues start in the tracker's [priority order](#priority-conditions), those without a priority last, then by creation time, oldest first, then by identifier. Without `candidate_order`, every waiting issue is ordered this way.

The list orders waiting issues only. It stops no running session, and it doesn't order retries and continuations, which [keep their slot or wait for one ahead of the list](/reference/state-machine/#slots-kept-for-retries). An issue between two stages, or released from a park, waits again and takes its place in the list. A reload applies at the next poll.

The `issue dispatched` record and every `dry-run: candidate` record carry `order_entry` when the workflow sets the list, and `priority_name` when the issue has one. `order_entry` is the entry's index, counted from `0`, and its conditions, such as `[1] priority: Urgent, High`. A written `rest` reads like any entry, such as `[3] rest`, and an issue no entry takes reads `rest` when the list has none.

#### Candidate order errors

These fail the load like a [rule error](#validation). Each reads `config: <field>: <message>`.

| Field | Message | Cause |
|---|---|---|
| `dispatch.candidate_order` | `expected a non-empty list` | The value is not a list, or the list is empty. |
| `dispatch.candidate_order[<i>]` | `expected labels, state, priority or rule, or the word rest` | The entry is an empty map, or neither a map nor `rest`. |
| `dispatch.candidate_order[<i>].<key>` | `unknown condition; expected labels, state, priority or rule` | A misspelled or unsupported condition. |
| `dispatch.candidate_order[<i>].<condition>` | `needs at least one name` | The condition is null or an empty list. |
| `dispatch.candidate_order[<i>].<condition>[<j>]` | `a name needs a character other than white space` | A blank name. A single value has index `0`. |
| `dispatch.candidate_order[<i>].labels[<j>]` | `invalid glob pattern: <cause>` | A malformed label pattern. |
| `dispatch.candidate_order[<i>].rule[<j>]` | `"<name>" names no dispatch rule` | No rule has that `name`. |
| `dispatch.candidate_order[<i>]` | `no issue reaches this entry, because entry <k> takes them all` | An earlier entry covers this one, a second `rest` included. Sortie compares the values as written and doesn't detect that one pattern covers another. |

#### Candidate order warnings

Sortie warns about a value that can't match, without refusing the workflow. [`sortie validate`](/reference/cli/#validate) reports the offline ones, and the running service doesn't log them:

- `dispatch.candidate_order.inactive_state`: a `state` is not in `tracker.active_states`.
- `dispatch.condition.never_matches`: the tracker kind can't meet a `priority` condition here, or a `priority` or `issue_type` condition of a rule's `match`.

The running service checks written names against the tracker and logs each miss once, and again after the written names change:

- GitHub, GitLab, and Gitea log `candidate order label missing from tracker labels` with the `label`. Patterns are not checked.
- GitHub and Linear log `priority name missing from tracker priorities` with the `priority`, for names written in rules and in the list. GitHub compares with the options of the field as it last read them, so the check waits for a first read.

### Validation

Errors fail the load, so `sortie validate` exits non-zero and Sortie does not start. A reload with an error keeps the last good configuration, and the failure appears in `health.workflow` of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state).

- `dispatch` is not a mapping, `dispatch.rules` is not a sequence, or `dispatch.default` is not a mapping; a rule is not a mapping or carries none of `match`, `stage`, `agent`, `template`, or a settings block.
- `dispatch.default` carries a key other than `agent` or `template`, `stage` and `next` included.
- A rule `name` does not match `^[a-z][a-z0-9_-]*$`, or two rules share a `name`.
- A catch-all rule (no `stage` and an absent or empty `match`) precedes a rule without `stage`, reported as `unreachable_rules`. Only rules with `stage` may follow a catch-all.
- A `rule.agent` or `default.agent` names an unregistered adapter kind.
- A `match` key is not one of `labels`, `issue_type`, `priority`, `identifier`, `assignee`, or `title`.
- A `labels` or `identifier` glob is malformed.
- A `priority` value is not a name, a list of names, or an operator map (`expected a priority name, a list of names, or one of eq, in, lt, lte, gt, gte`), holds a blank name or an empty list, or is a map with no operator or more than one.
- A `dispatch.candidate_order` fault from the [candidate order errors](#candidate-order-errors).
- A `title` value is null, empty, an empty list, or contains an empty or blank phrase, or a phrase that YAML read as a list, mapping, number, or date. The check is reported under `config.dispatch.rules[<i>].match.title`, with `[<j>]` appended for a list element.
- A rule's settings block names a kind other than the one the rule runs. The message reads `settings block for agent kind "<block>", but this rule runs agent kind "<kind>"`, followed by `, taken from dispatch.default.agent` or `, taken from agent.kind` when the rule has no `agent` of its own. A block left behind after a rule's `agent`, `dispatch.default.agent`, or `agent.kind` changed draws it too.
- A rule's settings block is not a mapping, or writes one of the keys listed above that Sortie derives from `agent`.
- A rule carries a settings block and has no `name`, or is named `default`, the name run history gives the `dispatch.default` selection.
- A referenced template is missing, unreadable, contains front matter, or fails to parse.
- `dispatch.partials` is not a list; an entry is not text, is empty or only white space, is absolute or `~`-prefixed, or leaves the WORKFLOW.md directory tree; a pattern is malformed or matches no file; an entry without a pattern character names a missing file; a selected file resolves outside the tree through a symlink or is not a regular file. The check is reported under `config.dispatch.partials`, with `[<i>]` appended for an entry.
- A partial is unreadable, carries front matter, has a syntax error, holds text or an action outside a `define` block, defines the name `prompt`, or defines a name that another partial defines. The message names the partial file, and the line where one applies.
- A prompt template defines a name that a partial also defines, or calls a name that none of its partials and the template itself define, in any branch of an `{{ if }}`, `{{ range }}`, or `{{ with }}`. The message names the file and the line of the fault.
- A `stage`, `next`, or `dispatch.max_consecutive_hops` fault from the table below.

Each stage chain error reads `config: <field>: <message>`:

| Field | Message | Cause |
|---|---|---|
| `dispatch.rules[<i>]` | `rule must specify at least one of match, stage, agent, template, or a settings block` | The rule carries none of those keys; `next` alone does not count. |
| `dispatch.rules[<i>].stage` | `expected a label, got <shape>` | The value is not text. `<shape>` is `a number`, `a true/false value`, `a list`, `a map`, or `a value of an unexpected type`. |
| `dispatch.rules[<i>].stage` | `needs a label with a character other than white space` | The value is null, a bare `stage:`, empty, or only white space. |
| `dispatch.rules[<i>]` | `a rule with a stage label is selected by that label and cannot also carry match` | The rule carries `stage` and `match`, an empty `match` included. |
| `dispatch.rules[<i>]` | `a rule that carries a stage label must have a name` | The rule carries `stage` and no `name`. |
| `dispatch.rules[<j>].stage` | `duplicate stage label "<label>" (first at index <i>)` | Two rules carry labels that differ at most in case. |
| `dispatch.rules[<i>].next` | `expected a rule name, got <shape>` | The value is not text, with `<shape>` as for `stage`. |
| `dispatch.rules[<i>].next` | `needs a rule name` | The value is null, a bare `next:`, empty, or only white space. |
| `dispatch.rules[<i>]` | `a rule that carries next must have a name` | The rule carries `next` and no `name`. |
| `dispatch.rules[<i>].next` | `next "<value>" names no dispatch rule` | No rule has that `name`. |
| `dispatch.rules[<i>].next` | `next names the rule that carries it` | The rule names itself. |
| `dispatch.rules[<i>].next` | `next "<value>" names a rule without a stage label; the rule a next names must carry stage` | The named rule has no `stage`. |
| `dispatch.rules[<s>].next` | `next links form a cycle: <a> -> <b> -> <a>` | Following `next` returns to a rule already on the path. `<s>` is the loop's first rule in list order, and the path starts there. |
| `dispatch.max_consecutive_hops` | `invalid integer value: <value>` | The value is not an integer. A whole number outside the platform's integer range reads `value is outside the range an integer setting accepts, <min> to <max>` instead. |
| `dispatch.max_consecutive_hops` | `must be greater than 0` | The value is `0` or negative. |
| `dispatch.max_consecutive_hops` | `must be at least <n>, the number of hops in the longest stage chain (<a> -> <b> -> ...)` | The value is below the hops of the longest chain, which the message names. |
| `dispatch.rules[<i>].next` | `next requires tracker.handoff_state, the state a stage ends on when a hop is not made` | A rule carries `next` and `tracker.handoff_state` is unset. |

Load errors are reported one at a time: the first one stops the run, so two unrelated dispatch errors surface across two runs.

The checks that every top-level block draws also run on each rule's resolved block, the top-level block with the rule's laid over it: key types, the adapter's own configuration checks, and the session-resume check.

Each message opens with `dispatch rule "<name>" (dispatch.rules[<i>].<kind>): `. They run at startup, on every reload, before every dispatch, and in `sortie validate`.

Two advisories concern rules and never block: `agent.effort.inherited`, drawn when a rule writes `model`, does not write `effort`, and inherits a non-empty `effort` from the top-level block, and `agent.effort.not_forwarded`, which also fires for a rule whose kind passes no reasoning level; see [Advisory warning check values](/reference/cli/#advisory-warning-check-values). Level names depend on the model, so write `effort` in the rule to choose the level for its model, or `effort: null` to clear the inherited one.

A `rule.agent` or `default.agent` naming a registered kind that differs from `agent.kind` is checked separately, alongside every other agent block preflight validates: see [`dispatch.agent.missing_block`](#adapter-pass-through-configuration). The same pass reports an `agent.command` error for a rule that routes to a kind with no default command while another kind is the default; [errors](/reference/errors/#startup-and-configuration-errors) gives the message.

The same pass checks every stage label against the states and labels Sortie writes, as [`dispatch.stage.collision`](/reference/errors/#startup-and-configuration-errors). Compared ignoring case, a stage label must not equal an entry of `tracker.active_states` or `tracker.terminal_states`, `tracker.handoff_state`, `tracker.in_progress_state`, `tracker.no_change_state`, the `escalation_label` of a reaction, or the parking label.

Each rule and each collision draws its own error, which names the rule, the label, and the value it collides with. Like `dispatch.agent.missing_block`, it fails `sortie validate` and blocks Sortie from starting, and a collision introduced by a reload blocks dispatch on every poll until it is fixed.

One advisory concerns chains and never blocks: `dispatch.next.max_sessions`, drawn when `agent.max_sessions` is above `0` and below the number of runs the longest chain needs; see [Advisory warning check values](/reference/cli/#advisory-warning-check-values).

> [!NOTE]
> Environment variable overrides for `dispatch` fields are not supported. Rule definitions, template paths, and rule settings blocks must come from WORKFLOW.md.

### Template paths

Per-rule `template` paths resolve relative to the directory containing WORKFLOW.md. Per-rule template files are plain `text/template` bodies and carry no YAML front matter. They use the same variables and functions as the body template; see [Prompt template](#prompt-template). The following are rejected at load time:

- Absolute paths and `~`-prefixed paths.
- Paths that resolve outside the WORKFLOW.md directory tree, including through symlinks or `..` traversal.
- Files that begin with `---`, since front matter is not permitted in per-rule templates.

Entries of [`dispatch.partials`](#partials) follow these path rules too.

### Partials

`dispatch.partials` lists the files that hold the `define` blocks prompt templates share. The prompt templates of a workflow are the body of WORKFLOW.md, the `dispatch.default.template` file, and each rule `template` file. Each of them calls a shared block with `{{ template "name" . }}`; the syntax is under [Define blocks and calls](#define-blocks-and-calls). A block that a template defines itself is visible to that template only.

| Field      | Type            | Default    | Description |
| ---------- | --------------- | ---------- | ----------- |
| `partials` | list of strings | _(absent)_ | Paths or glob patterns, relative to the WORKFLOW.md directory. Absent, `null`, and `[]` select nothing. |

- **Paths.** An entry follows the rules of [Template paths](#template-paths): an absolute entry, a `~`-prefixed entry, and an entry that leaves the WORKFLOW.md directory tree fail the load. `$VAR` is not expanded. A selected file that resolves outside the tree through a symlink fails the load, and so does a selected file that is not a regular file, a directory included. An entry that is not text, or is empty or only white space, fails the load.
- **Patterns.** An entry that contains `*`, `?`, `[`, or `\` is a glob pattern and selects every matching file in lexical order; any other entry names one file. Only the entry takes part in the match, so a glob character in the path of the WORKFLOW.md directory changes nothing. `*` and `?` match within one path element and never `/`. `**` has no recursive meaning and matches as `*` does: `partials/**/*.md` selects the `.md` files exactly one directory below `partials`, and none directly in it. Write `/` between path elements on every OS. On Windows `\` also separates path elements; elsewhere it escapes the next character.
- **Dot files.** A pattern skips a matched file whose name starts with `.`, such as an editor lock file named `.#shared.md`, unless the last element of the entry starts with `.`. An entry that names a file in full always selects it.
- **No match.** A pattern that matches no file fails the load with `matches no file`, and a malformed pattern with `malformed glob pattern`. An entry without a pattern character that names a missing file fails with the cause the filesystem reports.
- **Order.** Files load in list order, and in lexical order within one pattern. A file that several entries select loads once, at its first position. Every block of every partial is visible to every prompt template whatever the order; the order decides only which of two files that define one name the error names as the earlier definition.
- **Content.** A partial carries no front matter. It holds `define` blocks only: white space and comments may stand outside them, and any other text or action outside a block fails the load, a `{{ block }}` action included, because the text of a partial is never rendered by itself. A block may call any block visible to the template that reaches it, including a block that only that template defines. A call that no block answers is reported at its line in the partial and ends with `, reached from <template file>`.
- **Names.** A name has one source in each template: a partial or the template itself, never two files. Two partials that define one name fail the load with `template "<name>" is already defined in <file>`, reported in the later file and naming the earlier one. A prompt template that defines a name a partial defines fails the same way, in the template; `{{ block }}` defines its name as `{{ define }}` does, so it cannot override a partial. The name `prompt` is reserved and fails with `template name "prompt" is reserved for the prompt template`. Two prompt templates may define the same name, because each compiles with the partials and with its own blocks only.

```yaml
dispatch:
  partials:
    - ./partials/*.md
  rules:
    - name: bug
      match:
        labels: ["bug"]
      template: ./prompts/bug.md
    - name: feature
      match:
        labels: ["feature"]
      template: ./prompts/feature.md
```

`partials/checklist.md` defines `checklist`, which calls `verify_step`. The partial does not define `verify_step`; each rule template does:

```text
{{ define "checklist" -}}
Before you finish:
{{ template "verify_step" . }}
- Summarize the change to {{ .issue.identifier }}.
{{- end }}
```

`prompts/bug.md`:

```text
{{ define "verify_step" }}- Add a regression test that fails without the fix.{{ end -}}
Fix {{ .issue.identifier }}: {{ .issue.title }}

{{ template "checklist" . }}
```

`prompts/feature.md` is the same with `Build` and its own `verify_step`. The WORKFLOW.md body of this workflow does not call `checklist`; a body that did would need its own `verify_step` too.

For the load and reload behavior of partial files, see [Freeze and reload](#freeze-and-reload); for the error each fault draws, see [Validation](#validation) and [startup and configuration errors](/reference/errors/#startup-and-configuration-errors). `sortie validate` also warns about a block that no template calls; see [advisory warnings](/reference/cli/#advisory-warnings).

### Freeze and reload

An issue keeps its agent kind, template, and rule until its claim is released. What the selection contains is read from WORKFLOW.md at the start of every attempt: the first dispatch, each retry, and each reaction continuation.

That covers the settings block (the rule's block laid over the top-level block of the kind, as in [Rule settings blocks](#rule-settings-blocks)), the template text, the `stage` label that hooks receive as `SORTIE_STAGE`, and the `agent.*` timeouts. A change to a settings block, in a rule or at the top level, therefore applies from the next attempt without a restart, including for a claim that is already held. A running session never changes settings.

A retry or continuation that resumes a session keeps the session identifier across a change of `model` or `effort` and sends the settings it resolved. A change of settings does not end the session by itself.

An attempt whose resolved block fails an error-severity check starts no session. The first dispatch skips the issue for that poll and leaves it unclaimed; a retry or continuation is rescheduled with backoff and keeps its claim.

When a rule whose block an earlier attempt used no longer exists, or no longer carries a block for the claim's kind, the attempt runs on the top-level block of that kind and Sortie logs one `Info` record naming the rule.

The rule set reloads with WORKFLOW.md changes and applies to future claims only. An in-flight issue keeps the kind, template, and rule frozen at its first dispatch until its claim is released, and moving a label on, or renaming, an issue whose claim is held does not re-route it. That includes adding or removing a stage label.

`next`, its target's `stage`, and `dispatch.max_consecutive_hops` are read from the configuration in force when the worker exits, not frozen at dispatch. A reload that adds `next` to the rule an issue is running on makes its successful exit hop; one that removes that `next`, removes the rule it names, or removes the named rule's `stage` makes the exit take the handoff write. A hop releases the claim, so the next stage always starts on a new claim and a selection resolved against the configuration in force then.

The [`.stage`](#stage) data is part of the selection: a retry or reaction continuation that keeps its rule renders the same `.stage.previous` and `.stage.previous_outcome`, also after a restart, while `.stage.current` is read at each dispatch. A retry that is routed again uses the same three selection steps as a poll tick, stage labels included.

A waiting retry keeps its recorded selection too, as long as the configuration still reaches its agent kind and still holds its template, whether or not the rule still matches the issue. When either is gone, for example after `agent.kind` moved to another kind or a rule's template file was renamed, the retry is routed again by the current rules when its timer fires and starts a new session instead of resuming the earlier one. Sortie logs one `Info` record, `retry dispatching on the selection the configuration in force gives it`, when a retry dispatches on a different selection.

A retry whose agent kind has no adapter, because that adapter failed to start with Sortie, is rescheduled with backoff and keeps its claim until Sortie restarts.

Per-rule template files are read at WORKFLOW.md load and on every reload; a standalone edit to a per-rule template file applies on the next WORKFLOW.md change or the next dispatch, whichever comes first. [Partial files](#partials) are read the same way, and the file watcher does not watch them: an edit to a partial alone applies at the next poll tick, when its defensive reload re-reads every partial, or at once when WORKFLOW.md is touched.

Every template compiles together with the partials of one load, so an edited block reaches an attempt through the template, as an edited rule template does.

A reload that moves `agent.kind` or `dispatch.default.agent` while a rule without its own `agent` carries a block for the old kind is rejected as a validation error, because the rule would run another kind than its block names. Sortie keeps the last good configuration. Fix the block or give the rule an `agent`, and the next reload applies.

**Minimal:**

```yaml
dispatch:
  rules:
    - name: bug-fix
      match:
        labels: ["bug"]
      template: ./prompts/bug.md
  default:
    template: ./prompts/default.md
```

For setup procedures, a worked model-routing example, title recipes, and verification, see [how to configure dispatch rules](/guides/configure-dispatch-rules/).

---

## `self_review`

Self-review configuration. When enabled, Sortie runs an orchestrator-controlled review loop between the coding turn loop and worker exit. The orchestrator generates a workspace diff, runs verification commands, and feeds structured results to the agent for bounded iteration. Self-review is opt-in and adds zero overhead when disabled.

| Field                      | Type            | Default    | Description                                                                                                |
| -------------------------- | --------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| `enabled`                  | boolean         | `false`    | Activates the self-review loop. When false or absent, no review phase runs.                                |
| `max_iterations`           | integer         | `3`        | Hard cap on review iterations. Range: 1–10. Each iteration includes a review turn and (if verdict is “iterate”) a fix turn. |
| `verification_commands`    | list of strings | _(none)_   | Shell commands to run during each review iteration. Required and non-empty when `enabled: true`.           |
| `verification_timeout_ms`  | integer         | `120000`   | Per-command timeout in milliseconds.                |
| `max_diff_bytes`           | integer         | `102400`   | Maximum bytes of diff included in the review prompt. Larger diffs are truncated with a note.                |
| `reviewer`                 | string          | `"same"`   | Which agent runs the review turns. `"same"` (reuse existing session) is the only supported value.               |

`enabled: true` with empty or absent `verification_commands` produces a configuration error. `max_iterations` outside [1, 10] produces a configuration error. `reviewer` values other than `"same"` produce a configuration error. All integer fields accept quoted string integers (e.g., `"3"`) following the same coercion rules as other integer config fields.

> [!NOTE]
> Environment variable overrides for `self_review` fields are not supported. Verification commands are security-sensitive privileged configuration that must come from the version-controlled WORKFLOW.md. All `self_review` values must be set in WORKFLOW.md.

### Turn accounting

Each iteration runs one review turn. Non-final iterations that produce an “iterate” verdict also run a fix turn. `max_iterations: N` means up to `2N − 1` additional agent turns in the worst case (N review turns + N−1 fix turns). For the default `max_iterations: 3`, this is up to **5 additional agent turns**. Factor this into token budget and wall-clock time expectations.

### Verification command process lifetime

Each verification command's process group (its Job Object on Windows) is torn down the same way a hook's is: see [hook process lifetime](#hook-process-lifetime) for the resend, the 2-second bound, and the Windows fallback when a Job Object could not be created or assigned.

Two things differ here: the command's own exit status, not its timeout or its output, decides whether it passed, and the INFO record this produces carries `command`, the configured command, in place of `hook` and `workspace`, while the WARN records name the launch by `command` as the shell's executable name.

### Dynamic reload

`self_review` fields take effect on future dispatches. A running worker uses the config snapshot captured at the start of the review phase. Changing `enabled` to `false` via dynamic reload stops future workers from entering review but does not interrupt a currently-running review loop.

**Minimal:**

```yaml
self_review:
  enabled: true
  verification_commands:
    - "go test ./..."
```

**Full:**

```yaml
self_review:
  enabled: true                     # default false; opt-in
  max_iterations: 3                  # default 3; range [1, 10]
  verification_commands:             # required when enabled
    - "go test ./..."
    - "go vet ./..."
    - "golangci-lint run"
  verification_timeout_ms: 120000    # default 2 min per command
  max_diff_bytes: 102400             # default 100 KB
  reviewer: "same"                   # only supported value is "same"
```

For operational guidance on setting up self-review, choosing verification commands, and verifying the loop, see [how to configure self-review](/guides/configure-self-review/).

---

## `reactions`

The `reactions` block configures post-PR feedback loops. Each key is a reaction kind (e.g. `review_comments`) with its own provider, retry budget, and escalation policy, and four of the kinds also accept an optional [`triage` command](/reference/reactions/#triage-command) that runs before a continuation is dispatched. Reactions are opt-in: omit the block entirely to disable all reaction types. The `label_commands` key is configured in the same block but is human-triggered rather than event-driven, and it carries no retry budget or escalation.

For the shared reaction lifecycle and every kind Sortie ships, with field tables and safety rules, see the [reactions reference](/reference/reactions/).

### `reactions.review_comments`

Polls `CHANGES_REQUESTED` review comments on Sortie-created PRs and dispatches continuation turns so the agent can address reviewer feedback. Requires `provider` to be set. Only human reviewer comments are processed; bot and automated comments are filtered by author type.

| Field                    | Type    | Default        | Description                                                                                          |
| ------------------------ | ------- | -------------- | ---------------------------------------------------------------------------------------------------- |
| `provider`               | string  | _(required)_   | SCM adapter kind (e.g. `"github"`). Must match a registered SCM adapter.                           |
| `escalation`             | string  | `"label"`     | Action on budget exhaustion, and on a [`triage` command](/reference/reactions/#triage-command) answering `escalate`: `"label"`, `"none"`, or the deprecated `"comment"`. See [escalation actions](/reference/reactions/#escalation-actions). |
| `escalation_label`       | string  | `"needs-human"` | Label applied when `escalation` is `"label"`.                                                    |
| `poll_interval_ms`       | integer | `120000`       | Minimum interval between review API polls per issue. Minimum: `30000`.                               |
| `debounce_ms`            | integer | `60000`        | Wait time after last detected comment before dispatch. Non-negative.                                 |
| `max_continuation_turns` | integer | `3`            | Hard cap on review-triggered continuations per PR before escalation. Positive integer.               |
| `watch_window_ms`        | integer | `1800000`      | Milliseconds a pending entry is kept, measured from the entry's latest [watch restart](/reference/reactions/#retry-budgets), or from its creation when it has had none. Non-negative, not above `9223372036854` (about 292 years); `0` removes the bound. A standing escalation is never aged out, and neither is an entry [waiting on a required approval](/reference/reactions/#waiting-on-a-required-approval). |

`provider` is required when `reactions.review_comments` is present; omitting it does not produce an error, but review polling is inactive without a provider.

This kind also accepts the common `max_retries` field and validates it like every other kind, but does not consume it: its escalation budget is `max_continuation_turns` instead, so a `max_retries` value set here has no effect.

`escalation` must be `"label"`, `"none"`, or the deprecated `"comment"`; other values produce a configuration error. `poll_interval_ms` has a minimum of `30000`; values below are rejected. `max_continuation_turns` must be positive. `watch_window_ms` must be non-negative and must not exceed `9223372036854`. When more than one SCM reaction kind is active, every active kind must name the same `provider`; a mismatch is a fatal startup error.

Review feedback requires `.sortie/scm.json` in the workspace to contain `pr_number` (integer > 0), `owner`, `repo`, and `branch` fields. The agent or `after_run` hook writes these. When any field is missing or zero, review polling is skipped for that workspace. No error is logged; the feature degrades silently.

> [!NOTE]
> Environment variable overrides for `reactions` fields are not supported. Reaction configuration must come from WORKFLOW.md.

`reactions.review_comments` is captured once when the orchestrator starts and is not rebuilt on a dynamic reload. Changing any field here, and adding or removing the block itself, takes effect only on the next restart. This holds for every reaction kind except `ci_failure`, which is folded into the CI feedback configuration and re-read on every tick, apart from its `max_log_lines` and its `triage` block.

**Minimal:**

```yaml
reactions:
  review_comments:
    provider: github
```

**Full:**

```yaml
reactions:
  review_comments:
    provider: github                    # required; registered SCM adapter
    escalation: label                   # "label", "none", or deprecated "comment"
    escalation_label: needs-human       # label applied on escalation
    poll_interval_ms: 120000            # 2 min between API polls
    debounce_ms: 60000                  # 60s debounce after last comment
    max_continuation_turns: 3           # hard cap per PR; the escalation budget for this kind
    watch_window_ms: 1800000            # optional; shown at its default (30 min)
```

When a review-fix continuation dispatches, the prompt receives a `review_comments` template variable: a list of maps with keys `id`, `file`, `start_line`, `end_line`, `reviewer`, `body`. Templates should guard with `{{ if .review_comments }}`.

The variable is also set on the first turn of a new run of an issue that already has a pull request, when the pull request holds comments no earlier run was given; see [comments already given](/reference/reactions/#comments-already-given). See the [`.review_comments`](#review_comments) template variable reference below for the full schema, and [how to write a prompt template](/guides/write-prompt-template/) for syntax.

For operational guidance on setting up review feedback, see [how to configure PR review feedback](/guides/configure-review-feedback/).

### `reactions.ci_failure`

Watches the checks on Sortie's pull requests and dispatches a fix run when one fails. With `hold_handoff`, it also decides when the issue moves to `tracker.handoff_state`. The block is active when `provider` is set. Behavior is on the reactions page under [`reactions.ci_failure`](/reference/reactions/#reactionsci_failure) and [handoff hold](/reference/reactions/#handoff-hold).

| Field              | Type            | Default         | Description |
| ------------------ | --------------- | --------------- | ----------- |
| `provider`         | string          | _(required)_    | CI status provider (`github`, `gitea`, or `gitlab`). Without it the other keys are ignored. |
| `max_retries`      | integer         | `2`             | CI fixes per issue before escalation. |
| `escalation`       | string          | `"label"`       | `"label"`, `"none"`, or the deprecated `"comment"`. |
| `escalation_label` | string          | `"needs-human"` | Label applied when `escalation` is `"label"`. |
| `max_log_lines`    | integer         | `50`            | Lines of the failing check's log given to the agent. `0` disables the excerpt. |
| `watch_window_ms`  | integer         | `86400000`      | How long the watch follows a pull request. `0` removes the bound. It does not apply while the issue is under a handoff hold. |
| `hold_handoff`     | boolean         | `false`         | Holds the handoff until the pull request's checks finish. Requires `tracker.handoff_state`. |
| `hold_timeout_ms`  | integer         | `7200000`       | Longest time a handoff is held, from `1` to `9223372036854`. See [time limit](/reference/reactions/#time-limit). |
| `ignore_checks`    | list of strings | _(empty)_       | Check names, matched exactly, that count neither for the hold nor for starting a CI fix. Each entry must be a non-blank string. |
| `triage`           | map             | _(none)_        | [Triage command](/reference/reactions/#triage-command). |

A value of the wrong type or range fails the load with one of these errors:

```text
config: reactions.ci_failure.hold_handoff: expected bool, got string
config: reactions.ci_failure.hold_timeout_ms: must be between 1 and 9223372036854, got 0
config: reactions.ci_failure.ignore_checks: expected list of strings, got string
config: reactions.ci_failure.ignore_checks[0]: must be a non-blank string
config: tracker.handoff_state: tracker.handoff_state is required when reactions.ci_failure.hold_handoff is true
```

`sortie validate` reports an `ineffective_setting` warning for `hold_handoff: true` without `provider`, and for `hold_timeout_ms` while `hold_handoff` is not `true`.

### `reactions.merge_completion`

Observes the merge state of Sortie-managed PRs and transitions the linked tracker issue to one configured terminal state once the PR merges, whoever performed the merge. This is the only reaction kind whose action is a tracker write; it performs no SCM write and dispatches no continuation turn. It is off by default, and a deployment that omits the block is unaffected. The runtime kind value is `merge-completion`.

| Field              | Type    | Default         | Description                                                                                          |
| ------------------ | ------- | --------------- | ------------------------------------------------------------------------------------------------------ |
| `provider`         | string  | _(required)_    | SCM adapter kind (e.g. `"github"`). Activates the kind, and must match the provider of every other active SCM reaction. |
| `target_state`     | string  | _(required)_    | The terminal state the linked issue moves to. No default; never inferred from `tracker.terminal_states`. |
| `poll_interval_ms` | integer | `60000`         | Minimum interval between merge-state polls per issue. Minimum: `30000`.                              |
| `max_retries`      | integer | `2`             | Retryable transition attempts before escalation. `0` escalates on the first failed attempt.          |
| `escalation`       | string  | `"label"`       | Action on escalation: `"label"`, `"none"`, or the deprecated `"comment"`. See [escalation actions](/reference/reactions/#escalation-actions). |
| `escalation_label` | string  | `"needs-human"` | Label applied when `escalation` is `"label"`.                                                    |

Two `tracker` fields are required whenever `provider` is set, each reported as its own configuration error when absent: `tracker.handoff_state` must be non-empty, and `tracker.terminal_states` must be written out in front matter. `target_state` is required, and compared case-insensitively it must not equal `tracker.handoff_state`, must not be a member of `tracker.active_states`, and must be a member of `tracker.terminal_states`, both as written. `poll_interval_ms` below `30000` is rejected, not clamped. `sortie validate` reports all of these offline, before a run.

Every field here, `target_state` included, is captured once when the orchestrator starts, as the other reaction kinds are; changing any of them, or either tracker prerequisite, requires a restart. Review feedback's `.sortie/scm.json` requirements apply with one exception: this kind reads `pr_number`, `owner`, and `repo`, and needs no `branch`, because it performs no checkout.

**Minimal:**

```yaml
reactions:
  merge_completion:
    provider: github
    target_state: done
```

**Full:**

```yaml
reactions:
  merge_completion:
    provider: github                    # required; registered SCM adapter
    target_state: done                  # required; member of tracker.terminal_states
    poll_interval_ms: 60000             # 60s between merge-state polls
    max_retries: 2                      # transition attempts before escalation
    escalation: label                   # "label", "none", or deprecated "comment"
    escalation_label: needs-human       # label applied on escalation
```

> [!WARNING]
> The transition is irreversible by the orchestrator, and no validator can tell you that a valid `target_state` is the wrong one: a terminal list usually mixes a completion state with abandonment states. Enabling this block also requires the tracker credential to hold write authority sufficient to transition an issue, which nothing checks in advance.

For the lifecycle, the idempotency latch, and the failure matrix, see the [merge-completion reference](/reference/reactions/#reactionsmerge_completion). For setup guidance, see [how to set up PR reactions](/guides/setup-pr-reactions/).

### `reactions.label_commands`

Configures the PR label commands: an operator applies a configured label to a Sortie-managed PR, and Sortie dispatches an agent session in response. The `review_label` (`sortie:review` by default) dispatches a read-only review; the `fix_label` (`sortie:fix` by default) dispatches a session that pushes review-feedback fixes. Unlike the other reaction kinds, this block is human-triggered: it parses through its own path, carries no retry budget or escalation fields, and never appears as a generic reaction entry. For detection semantics, session behavior, and authorization, see the [label commands reference](/reference/label-commands/).

| Field              | Type    | Default           | Description                                                                                                                                  |
| ------------------ | ------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`         | string  | _(required)_      | SCM adapter kind (e.g. `"github"`). Must match a registered SCM adapter. Absent or empty leaves the feature off, and no label polling happens. |
| `review_label`     | string  | `"sortie:review"` | Label that triggers the read-only review command. An explicit empty string (`""`) disables the review command.                               |
| `fix_label`        | string  | `"sortie:fix"`    | Label that triggers the fix command. An explicit empty string (`""`) disables the fix command.                                               |
| `poll_interval_ms` | integer | `60000`           | Minimum interval between label-journal polls per PR. Minimum `30000`; lower values are clamped up to the floor rather than rejected, recorded as a `reactions.label_commands.poll_interval_ms.clamped` [advisory warning](/reference/cli/#advisory-warnings). |

Activation is by `provider`: with the block absent or `provider` empty, the feature is off and no label polling happens for either command. An absent `review_label` or `fix_label` takes its default; an explicit empty string is a deliberate disable of that command.

Setting `provider` while both labels are empty strings is a configuration error, which `sortie validate` reports offline; because the defaults are non-empty, this occurs only when you empty both. A `provider` naming an unregistered SCM adapter is also a validate error. When more than one SCM reaction kind is active, every active kind must name the same `provider`, and `sortie validate` reports a mismatch offline.

Every `reactions.label_commands` field, including `provider`, takes effect at startup; changing any of them requires a restart.

A block using the defaults:

```yaml
reactions:
  label_commands:
    provider: github
    review_label: "sortie:review"
    fix_label: "sortie:fix"
    poll_interval_ms: 60000
```

---

## `notifications`

The destinations for Sortie's outbound messages. Each entry is one destination, and its `events` list names the event types it receives. Two producers feed the list: the agent, through the `notify_operator` tool (event `agent.message`), and Sortie itself, which produces every other event in the [catalog](#event-catalog). Routing depends only on the configuration and the event type. The agent never chooses a destination, and an event reaches only the entries that list it.

The value is a sequence: a second channel is a second entry. The `notify_operator` tool is registered only when at least one entry receives `agent.message`; otherwise the agent is never offered it. The tool contract (input schema, response shapes, error kinds) lives in the [agent extensions reference](/reference/agent-extensions/#notify_operator). To choose events for a deployment, see [how to route Sortie's events to the issue, Slack, or a webhook](/guides/route-notifications/).

Each entry accepts these typed fields:

| Field             | Type            | Default      | Description |
| ----------------- | --------------- | ------------ | ----------- |
| `kind`            | string          | _(required)_ | Destination discriminator. Built-in values: `webhook`, `slack`, `telegram`, `discord`, and the reserved `tracker_comment`. |
| `events`          | list of strings | `[agent.message]` for `webhook`, `slack`, `telegram`, and `discord`; _(required)_ for `tracker_comment` | The event types the entry receives. Each name must come from the [catalog](#event-catalog), none may repeat, and there is no wildcard. An entry of any of those four kinds that omits the key receives `agent.message` only, which is deprecated. A `tracker_comment` entry must write the key; `[]` means only the comments that deprecated settings enable. |
| `max_per_session` | integer         | `20`         | Cap on the agent's own `notify_operator` calls for the whole agent run. `0` selects the default (`20`); it never means unlimited. Must be non-negative. It has no effect on an entry that does not receive `agent.message`, and a `tracker_comment` entry rejects it. |
| `templates`       | map             | _(none)_     | Your own text for an event, in place of Sortie's. Each key is an event type the entry lists. The value is a template string, or for an event with cases, a map from case name to template string. Accepted on `slack`, `telegram`, `discord`, and `tracker_comment`; `webhook` rejects it. An event without a template keeps Sortie's text. `$VAR` references are not resolved in it. Syntax, functions, and variables: [Notification templates](/reference/notification-templates/#where-templates-go). |
| `locale`          | string          | `en`         | A BCP 47 language tag, such as `en` or `pt-BR`, that selects the plural forms the entry's templates use. Accepted on the same kinds as `templates`; `webhook` rejects it. `$VAR` references are not resolved in it. See [Notification templates](/reference/notification-templates/#where-templates-go). |

Every other key in an entry of those four kinds has `$VAR` and `${VAR}` references resolved on string values, the same mechanism as [adapter pass-through configuration](#adapter-pass-through-configuration). Per-backend fields:

| `kind`    | Field         | Description                                                               |
| --------- | ------------- | -------------------------------------------------------------------------- |
| `webhook` | `url`         | Endpoint that receives an HTTP POST of the notification as a JSON object. |
| `slack`   | `webhook_url` | Slack incoming webhook URL that receives a Slack-shaped JSON body.        |
| `telegram` | `bot_token` | Required. The bot's token, as a `SORTIE_`-prefixed environment reference. |
| `telegram` | `chat_id` | Required. The target chat, written as an integer, as a string of digits, or as the `@username` of a public channel or supergroup. A negative id, such as that of a group, is accepted. |
| `discord` | `webhook_url` | Required. Discord channel webhook URL that receives a JSON body with a `content` field. |
| `discord` | `allowed_mentions` | Optional. A map with a `users` list and a `roles` list, each of at most 100 ids and each optional. An id is a non-negative integer or a string of ASCII digits. Without the key, no message pings anyone; with it, only the listed users and roles can. See [What each destination receives](#what-each-destination-receives). |
| `tracker_comment` | _(none)_ | Takes only `kind`, `events`, `templates`, and `locale`. Any other key is rejected. |

The URL is the only setting a `webhook` or `slack` backend has, the URL and `allowed_mentions` are the only settings a `discord` backend has, and the bot token and chat are the only settings a `telegram` backend has. There is no key for headers, authentication, a Slack channel, a message format, or a timeout, and every send is a JSON POST with a fixed 10-second timeout. A key a backend does not read is ignored without an error, and `sortie validate` reports no warning for it, so a misspelled or unsupported key has no effect.

A credential for the endpoint has to be part of the URL: a user and password written into it, such as `https://user:password@host/path`, are sent as HTTP Basic authentication. A `telegram` backend sends to `https://api.telegram.org`, with the bot token as part of the request path. Sortie registers every endpoint URL and the `bot_token` as secrets and masks them in logs, and a failed send is reported by category only (for example `unauthorized (HTTP 403)`, `rate limited (HTTP 429)`, `timeout`), never with the URL or the response body; see [secrets and credential handling](/concepts/security/#secrets-and-credential-handling).

When more than one entry receives `agent.message` and sets `max_per_session`, the effective cap is the maximum non-zero value across those entries, falling back to `20` when every one is `0` or unset. The cap applies to the whole agent run: every turn and every tool server process the run spawns share one count. A retry or a continuation of a resumed session starts a new run and a new count.

Events Sortie produces never count against the cap, and an agent that has used its cap never suppresses one. See the [agent extensions reference](/reference/agent-extensions/#notify_operator) for how calls are counted and what happens when the count cannot be established.

> [!WARNING]
> Backend secrets must be references to `SORTIE_`-prefixed environment variables (`$SORTIE_NAME` or `${SORTIE_NAME}`). The prefix is required for an entry that receives `agent.message`: the `notify_operator` tool runs in a separate `sortie mcp-server` process that receives only `SORTIE_`-prefixed variables, and a reference without the prefix, or to an unset variable, resolves to the empty string there and surfaces as a fatal sidecar startup error at session start rather than a notification posted nowhere.
>
> An entry that receives only events Sortie produces is built in the main process alone, where the prefix is not required. Use the prefix on every notification secret anyway, so adding `agent.message` to the entry later does not break it.

`sortie validate` checks the section's shape: a sequence of maps, a non-empty `kind`, a non-negative `max_per_session`, the `events` and `tracker_comment` rules below, and the `templates` and `locale` of every entry. For an entry that receives an event Sortie produces, it also builds the destination, which catches an unknown `kind`, a required secret that resolved to the empty string, and a malformed `allowed_mentions`. It cannot build that destination for an entry that receives only `agent.message`, because the main process never builds that entry.

> [!NOTE]
> Environment variable overrides for `notifications` fields are not supported. Backend configuration must come from WORKFLOW.md; environment values reach a backend only through `$VAR` references inside its entry.

The `webhook` backend is an outbound POST to an operator-supplied endpoint. Sortie has no inbound webhook receiver of its own (it discovers tracker state only by polling), so this is the only kind of webhook Sortie has.

```yaml
notifications:
  - kind: tracker_comment
    events: [session.completed, session.stopped, session.failed]
  - kind: slack
    webhook_url: $SORTIE_SLACK_WEBHOOK_URL
    events: [agent.message, session.stopped, session.failed]
    max_per_session: 20
  - kind: webhook
    url: $SORTIE_OPS_WEBHOOK_URL
    events: [session.started, session.completed, session.stopped, session.failed]
```

### Event catalog

The catalog is closed. Validation accepts exactly these names and rejects any other.

| Event type | Sent when | Severity |
| ---------- | --------- | -------- |
| `session.started` | A session is dispatched on an issue whose dispatch drives issue state, after the in-progress transition and before the workspace is prepared. | `info` |
| `session.completed` | A worker exits normally. | `info` |
| `session.stopped` | A worker exits on a status signal: `blocked`, `needs-human-review`, or `no-change-needed`. Carries the agent's [stop statement](/reference/agent-extensions/#stop-statement) when it wrote one. | `warning`; `info` for `no-change-needed` |
| `session.failed` | A worker exits with an error, or exits normally but the [handoff-evidence policy](/reference/state-machine/#handoff-evidence) withheld the handoff. | `warning` |
| `handoff.held` | A [handoff hold](/reference/reactions/#handoff-hold) begins. | `info` |
| `escalation.ci_failure`, `escalation.review_comments`, `escalation.bot_review`, `escalation.merge_conflicts`, `escalation.auto_merge`, `escalation.merge_completion` | The matching [reaction](/reference/reactions/#escalation-actions) hands its subject to a person, under any `escalation` value. `escalation.ci_failure` is also sent when a [handoff hold](/reference/reactions/#how-a-handoff-hold-ends) ends needing a person, or the tracker refuses its write. | `warning` |
| `auto_merge.merged` | The auto-merge reaction merges a pull request. | `info` |
| `budget.held` | An issue is held out of dispatch by `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd`. | `warning` |
| `stage.advanced` | A [stage hop](#stage-chains) is made, including one that left an old stage label on the issue. | `info` |
| `stage.not_advanced` | A stage hop is due and not made. The reason is `failed` when the label add failed, or `ceiling` when the issue reached `dispatch.max_consecutive_hops`. | `warning` |
| `agent.message` | The agent calls `notify_operator`. | Set by the agent. |

A run Sortie cancels (stall timeout, reconciliation, shutdown) produces no session event. A stage event follows the exit that reached the hop decision, in addition to that exit's session event, and a destination receives it only when its `events` list names it.

### The `tracker_comment` destination

A `tracker_comment` entry posts each event it receives as a comment on the event's issue. The comment text for the session events is:

| Event | Comment text |
|---|---|
| `session.started` | The single line `Sortie session started.` |
| `session.completed` | `Sortie session completed.`, then the duration and the turns completed. The headline gains a `(re-queuing)` suffix when a continuation retry is scheduled. |
| `session.stopped` | `Sortie session completed (agent signaled: <value>).`, then the duration and the turns completed, then the agent's stop statement after a blank line when it wrote one. |
| `session.failed` | `Sortie session failed.`, then the duration and the retry status: `Retry: yes (attempt N)` with the next attempt number, or `Retry: no (not retryable)`. |

A `handoff.held` comment reads ``Work is done. The handoff waits for the checks of commit `1a2b3c4`, for at most 2h.``, and names `the pull request` when the commit is unknown. The comments on the end of a hold are listed under [how a handoff hold ends](/reference/reactions/#how-a-handoff-hold-ends).

A stage event comments with a headline, then one line each for the source rule, the target rule, the reason when the hop was not made, the hop count, and the chain identifier:

```text
Sortie did not advance the issue to the next stage.
From: specify
To: implement
Reason: the issue reached its limit of consecutive stage moves (dispatch.max_consecutive_hops)
Hop count: 10
Chain: <chain id>
```

The `stage.advanced` headline is `Sortie advanced the issue to the next stage.` and carries no `Reason` line. For reason `failed` the line reads `Reason: the next stage's label could not be added to the issue`. The chain identifier is a random value that ties together the runs of one pass through a chain.

No comment carries the agent session ID, the agent kind, or the error text. The cause of a failure is in the log, the run history, and the dashboard. The stop statement is the one piece of agent-written text a comment can carry. Sortie masks the secrets it knows in the statement and removes control characters from it, and the comment carries it as written. Every other destination receives the full notification, including session and dispatch identity.

Comment failures are non-fatal. A failed comment logs WARN and never blocks dispatch, completion, retry, or handoff.

The destination follows these rules:

- At most one entry has this kind, and it requires a configured `tracker.kind`.
- It requires `events`, and `agent.message` is rejected there: messages from the agent never reach the issue.
- It receives the events its entry lists, the events that the deprecated [`tracker.comments`](#tracker-comments) flags and `escalation: comment` enable, and, while no `tracker_comment` entry exists, `auto_merge.merged`, `budget.held`, and the `escalation.ci_failure` that a handoff hold sends. Writing the new form never withdraws a comment an old setting enabled. One event is delivered at most once to a destination however many of these select it, so keeping `tracker.comments.on_completion: true` and also listing `session.completed` on the entry gives one comment per completion, not two.

**An explicit entry is authoritative for the comments without a setting.** The auto-merge success comment, the budget-hold comment, and the comment a handoff hold posts have no setting of their own. They post whenever a tracker is configured and their feature is on. They keep posting only while no `tracker_comment` entry exists. Once you write an entry, it posts `auto_merge.merged`, `budget.held`, and the hold's `escalation.ci_failure` only when it lists them, so an entry that omits them stops those comments. With no `tracker.kind` there is no issue to comment on and nothing posts.

### What each destination receives

For an event Sortie produces, the `title` is `<issue key>: <event type>`, the `severity` is the catalog severity, and the `body` is the same text the tracker comment carries. A [template](/reference/notification-templates/#where-templates-go) replaces that text for the event it names on `slack`, `telegram`, `discord`, and `tracker_comment`; the `webhook` payload is never templated.

The `slack` backend posts a Slack incoming-webhook body whose `text` field is the severity in uppercase and the title on one line, then the body. A stop statement follows after a blank line, as written:

```json
{"text": "[WARNING] PROJ-42: session.stopped\nSortie session completed (agent signaled: blocked).\nDuration: 12m4s\nTurns: 7\n\nThe ticket asks for both soft and hard delete of invoices.\nWhich one should the API expose?"}
```

The `telegram` backend posts the same text as `slack` to the Bot API `sendMessage` method, as plain text with no parse mode, so formatting characters in it are shown literally. The `discord` backend posts the same text as the `content` of the webhook message. Telegram limits a message to 4096 characters and Discord limits `content` to 2000. Both are counted in UTF-16 code units, so a character outside the Basic Multilingual Plane, such as most emoji, counts as two. A longer text is cut at the limit on a character boundary, with no marker appended, and is neither split nor rejected. `slack` and `webhook` cut nothing.

```json
{"chat_id": -1001234567890, "text": "[WARNING] PROJ-42: session.stopped\nSortie session completed (agent signaled: blocked).\nDuration: 12m4s\nTurns: 7\n\nThe ticket asks for both soft and hard delete of invoices.\nWhich one should the API expose?"}
```

Every `discord` message carries an `allowed_mentions` member that decides who it can ping, whether the text is Sortie's or a template's. Without the `allowed_mentions` key, or with a value that lists no ids (an empty map, or no `users` and no `roles`), the member is `{"parse": []}`, so the message pings no user, no role, and not `@everyone` or `@here`. With ids, the member holds only the listed `users` and `roles` and no `parse` list: those users and roles can ping, wherever their mention syntax (`<@id>` for a user, `<@&id>` for a role) appears in the text, and nothing else can, including `@everyone` and `@here`. A list written as empty (`users: []`) is sent as an empty list and allows nobody.

The `webhook` backend posts the same JSON object it posts for an `agent.message`, plus two keys that appear only on an event Sortie produces: `event_type`, the catalog name, and `agent_text`, the stop statement, present only when the event carries one. An `agent.message` payload carries neither key, so an endpoint configured before these keys existed receives the same JSON as before.

```json
{
  "notification_id": "3f8a2c1d-9b4e-4f6a-8c2d-1e7b5a9d0c3f",
  "timestamp": "2026-10-01T14:03:05Z",
  "source": "build-host-01",
  "issue_id": "abc123",
  "identifier": "PROJ-42",
  "dispatch_id": "C5SHAUWY3XNYELVKFV46X6B2UP",
  "session_id": "session-abc-001",
  "attempt": 2,
  "agent": "claude-code",
  "severity": "warning",
  "title": "PROJ-42: session.stopped",
  "body": "Sortie session completed (agent signaled: blocked).\nDuration: 12m4s\nTurns: 7",
  "event_type": "session.stopped",
  "agent_text": "The ticket asks for both soft and hard delete of invoices.\nWhich one should the API expose?"
}
```

A stage event carries the identity of the run whose exit reached the hop decision, and adds a `stage` object that no other payload carries:

| Key | Type | Value |
|---|---|---|
| `stage.source_rule` | string | The rule whose run reached the decision. |
| `stage.target_rule` | string | The rule `next` names. |
| `stage.chain_id` | string | The chain identifier. |
| `stage.hop_count` | integer | The issue's consecutive hop count once the decision applies: the new count after a hop, the unchanged count otherwise. |
| `stage.reason` | string | `failed` or `ceiling` on `stage.not_advanced`. Absent on `stage.advanced`. |

A stage event carries no `agent_text`. Only the `webhook` backend carries the `stage` object: the text of every other backend holds the comment body above.

Events from reactions and the budget hold have no run behind them, so their `dispatch_id`, `session_id`, and `agent` are empty strings and `attempt` is `null`. The [agent extensions reference](/reference/agent-extensions/#what-each-backend-delivers) describes every other field.

### Delivery

Sortie sends an event it produces to every destination that lists it, all at once. A failure to deliver to one destination is logged at WARN as `notification delivery failed` with the `event_type`, `destination`, and `notifier_kind`, and never stops the others. Sortie does not retry a failed send. A slow endpoint never delays the agent's start or the comment on the issue.

A reload whose destinations for events Sortie produces cannot be built, such as an unknown `kind` or a required secret that resolved to an empty string, is rejected. The previous configuration stays in force and the error is reported as for any other invalid reload.

### Deprecated forms

Every form below keeps working. Each one the configuration relies on draws one warning that names its replacement, once per configuration change and never per event. [`sortie validate`](/reference/cli/#advisory-warnings) and the dry run show the same warnings without changing the verdict or the exit code. Sortie sets no removal date.

| Deprecated form | Replacement |
| --------------- | ----------- |
| `tracker.comments.on_dispatch: true`, or `SORTIE_TRACKER_COMMENTS_ON_DISPATCH` | List `session.started` in a `tracker_comment` entry, then remove the key. |
| `tracker.comments.on_completion: true`, or `SORTIE_TRACKER_COMMENTS_ON_COMPLETION` | List `session.completed` and `session.stopped`, then remove the key. |
| `tracker.comments.on_failure: true`, or `SORTIE_TRACKER_COMMENTS_ON_FAILURE` | List `session.failed`, then remove the key. |
| `reactions.<kind>.escalation: comment` on an active reaction | Set `escalation: none` and list `escalation.<kind>` in a `tracker_comment` entry. |
| The auto-merge success comment, with the auto-merge reaction active, a tracker configured, and no `tracker_comment` entry | Add an entry that lists `auto_merge.merged`. |
| The budget-hold comment, with `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd` above `0`, a tracker configured, and no `tracker_comment` entry | Add an entry that lists `budget.held`. |
| The comment on a handoff without passed checks, with `hold_handoff` on, a CI provider set, a tracker configured, and no `tracker_comment` entry | Add an entry that lists `escalation.ci_failure`. |
| An entry of a backend kind without `events` | Add `events: [agent.message]`. |

A configuration in the old form:

```yaml
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: acme/billing-api
  comments:
    on_completion: true
    on_failure: true

reactions:
  ci_failure:
    provider: github
    escalation: comment

notifications:
  - kind: slack
    webhook_url: $SORTIE_SLACK_WEBHOOK_URL
```

The same comments and messages in the new form. The auto-merge and budget-hold comments are listed because an explicit entry ends their implicit delivery. Neither feature is configured here, so they post nothing until it is:

```yaml
tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: acme/billing-api

reactions:
  ci_failure:
    provider: github
    escalation: none

notifications:
  - kind: tracker_comment
    events: [session.completed, session.stopped, session.failed, escalation.ci_failure, auto_merge.merged, budget.held]
  - kind: slack
    webhook_url: $SORTIE_SLACK_WEBHOOK_URL
    events: [agent.message]
```

Changes to this section apply as described in [dynamic reload](#dynamic-reload-1).

---

## `comment_feed`

Controls the issue comments Sortie hands to the coding agent. A person steers a running agent by commenting on its issue, and with the feed on, every comment the agent's conversation has not been given reaches the agent in the prompt of its next turn.

The feed is on when the block is absent. A prompt template that never mentions comments needs no change: Sortie appends the comments after the template's text, in a block laid out under [the built-in block](#the-built-in-block). The `comment_feed` [template variable](#comment_feed-1) is for templates that choose where the comments appear or leave them out. The block sets whose comments count and turns the feed off.

For the task of talking to a working agent through comments, see [steer agents with issue comments](/guides/steer-agents-with-issue-comments/). For placing the comments in a template, see [place issue comments in your prompt](/guides/write-prompt-template/#place-issue-comments-in-your-prompt).

```yaml
comment_feed:
  enabled: true           # default true
  authors: members        # members (default) or all
  include_authors: []     # author identities delivered without a kind or access check
  exclude_authors: []     # author identities never delivered
```

| Field             | Type            | Default   | Description |
| ----------------- | --------------- | --------- | ----------- |
| `enabled`         | boolean         | `true`    | `false` turns the feed off. Sortie then adds no comments to prompts and makes no comment read for the feed. |
| `authors`         | string          | `members` | Whose comments the feed delivers: exactly `members` or `all`. |
| `include_authors` | list of strings | `[]`      | Author identities delivered without a kind or access check. Each item must be a non-empty string. |
| `exclude_authors` | list of strings | `[]`      | Author identities never delivered, under both values of `authors`. A name in both lists is excluded. Each item must be a non-empty string. |

An absent, null, or empty `comment_feed` takes every default. No environment variable overrides a `comment_feed` key; the values come from `WORKFLOW.md`.

The first turn of an issue whose conversation has been given no comment carries every comment from an author in scope, however old. A workflow file with no `comment_feed` block has the feed on, so its prompts carry comments and Sortie reads issue comments from the tracker (see [Cost](#cost)). Set `enabled: false` to keep prompts free of comments and to make no feed reads.

### Author identities

An entry in `include_authors` or `exclude_authors` matches the identity the tracker reports for the comment's author, exactly and with letter case counted. It is never a display name. Each tracker reports a different identity:

| Tracker | Identity to list |
| ------- | ---------------- |
| GitHub  | The account login |
| Gitea   | The account login |
| GitLab  | The account username |
| Jira    | The account ID. On Jira Data Center, which reports none, the user name |
| Linear  | The ID of the user. When no user wrote the comment, the ID of the external user or bot actor |
| File    | The comment's `author` string |

### Who counts as a member

`authors: members` delivers comments from people with write access to the project, plus every author in `include_authors`.

- On GitHub, Gitea, and GitLab, anyone who can read a public project can comment on it, so Sortie asks the forge whether the author has write access.
- On Jira and Linear, commenting already requires project or workspace access, so `members` is every identified person. A Jira project that grants comment permission broadly widens `members` to match.
- On the file tracker, `members` is every comment with a named author.
- A comment with no identifiable author is outside `members`.
- Bots, apps, and external accounts count only when listed in `include_authors`. That covers GitHub accounts of type `Bot` and comments created through a GitHub App, Gitea bot accounts, GitLab bot users, Jira apps and Jira Service Management customers, Linear apps, bot actors, and external users, and comments an integration posted on a person's behalf.

`authors: all` delivers every author, identified or not. Neither `all` nor an `include_authors` match makes a lookup on the forge.

The default is `members` because a delivered comment steers an agent that runs with your credentials, and on a public project any account can comment. See [security](/concepts/security/) for the full reasoning.

### Token access for `members`

The access lookup uses the tracker token Sortie already holds.

| Tracker | What the token needs |
| ------- | -------------------- |
| GitHub  | Push access to the repository, the Write role or above. Sortie reads the author's collaborator permission, and `write` or `admin` grants. A maintainer reads as `write` and a triager as `read`. |
| GitLab  | Nothing beyond the `api` scope the adapter already needs. Sortie reads the author's project membership, including membership inherited from groups, and Developer access or higher grants. |
| Gitea   | Repository read: `read:repository` or `write:repository` on a scoped token. Sortie reads the repository's assignee list. On an organization repository that list can also hold members of teams that can read issues or pull requests, so `members` can cover people below write there. |
| Jira, Linear, File | No lookup. |

Sortie remembers a grant until it restarts, so an author whose access is revoked still counts until then. It remembers a refusal for that one comment, so the author's next comment is checked again.

When the token cannot ask the question, Sortie logs the error `comment author access lookup refused` once per process. The message carries the `tracker_kind`, the error the tracker returned, and a `hint` that `comment_feed.include_authors` or `comment_feed.authors: all` delivers comments without the lookup. The run makes no further lookup, and each later comment that needs one is not delivered by that run. The next run asks again, so a token fix needs no restart of Sortie. A comment stays undelivered until a later run finds the access, the author is listed in `include_authors`, or `authors: all` is set.

A lookup that fails for another reason, such as a network error, withholds the comment that needed it. Sortie logs the warning `issue comments withheld after author lookup failed` with the `count` and the `error`, and considers the comment again on the next turn.

### What the agent receives

At the start of every turn, Sortie selects the comments that are in author scope, were not posted by Sortie, and are not already held by the agent's conversation with the same text. That covers the first turn of any run (a poll tick, a retry, the release of a parked issue, a reopen, a stage hop, or a reaction), every continuation turn, and every review and fix turn of [self-review](#self_review). Comments never arrive inside a running turn. A comment written during a turn reaches the agent at the start of its next turn, in the same run or in a later one. A comment does not start a run.

- **Once per conversation.** A comment the conversation holds is not sent again, including after a restart of Sortie.
- **New sessions.** A session that does not carry its predecessor's history is a new conversation. That includes a resume the agent runtime replaced with a new session. A new conversation also receives, in a separate group, the comments earlier sessions on the issue were given, at their current text. Its first read covers the issue's full comment list.
- **Edits.** A comment whose text changed is delivered once more, in full, marked as replacing the earlier version. A change to line endings or to the white space around the text is not an edit.
- **Deletions.** A deleted comment is ignored. A retraction arrives as an edit or as a new comment.
- **Comments Sortie posts.** A comment Sortie posts to the issue itself, such as a session or escalation comment through the [`tracker_comment` destination](#the-tracker_comment-destination), is recorded when it is posted and never comes back through the feed.
- **Comments the agent posts.** A comment the agent posts with its own tracker tools is not Sortie's, so the feed delivers it back to the agent as a new comment. To stop that, list the account the agent posts under in `exclude_authors`. When that account is also a person's own account, the exclusion hides that person's comments too.
- **A failed read.** The turn goes out without comments, Sortie logs the warning `issue comment feed read failed` with the `turn_number` and the `error`, and the next turn reads again. The feed never fails a turn.

When a turn delivers comments, Sortie logs `issue comments delivered` with the `turn_number`, `new_comments`, and `earlier_comments`.

### Where the comments go in the prompt

When a turn has pending comments, Sortie renders your template twice, once with the `comment_feed` lists empty and once with them filled. It compares the two renders:

| Result of the comparison | What Sortie sends |
| ------------------------ | ----------------- |
| The renders differ, so the template placed the comments | The filled render, unchanged |
| The renders are identical, so the template does not place them | The filled render, then the built-in block |
| The filled render is blank | The filled render, then the built-in block |
| Sortie replaced the render with a built-in prompt, such as the default continuation prompt or a built-in reaction prompt | The built-in prompt, then the built-in block |

Self-review prompts have no template of yours, so they always receive the block. Either way, every pending comment counts as given.

The block follows the template's output and comes before the text Sortie adds on the first turn of a run, the tool advertisement and the runtime status line.

- **Both views count.** Rendering one of `.comment_feed.new` and `.comment_feed.earlier` marks the comments of the other as given as well, without showing them. A template that renders only `.comment_feed.new` never shows the agent the comments earlier sessions were given, and Sortie does not deliver them later.
- **Some turns only.** A template that renders the comments on some turns, for example only while `.run.is_continuation` is false, places them on those turns. On the other turns the two renders are identical, so Sortie appends the block there.
- **Leaving the comments out.** To keep the comments out of the prompt on purpose, render something else in their place when they exist, such as a line that points the agent at its tracker tool: `{{ if or .comment_feed.new .comment_feed.earlier }}A person commented on the issue. Read it with your tracker tool.{{ end }}`. Test both lists: when only earlier comments are pending (a new session in which every pending comment was given to an earlier session), a template that tests only `.comment_feed.new` renders the same in both renders, so Sortie appends the block. With both tested, the renders differ, Sortie sends the prompt unchanged, and every pending comment counts as given. The agent never receives those comments from Sortie. `enabled: false` is the other way to leave them out.
- **`.issue.comments` does not count.** It is the raw list the tracker returned and is the same in both renders. A template that renders it and does not place `comment_feed` or `.park.comments` receives the block too, so those comments can appear twice.
- **`.park.comments` places them.** With the feed on, on the first turn of the first run after a person releases a parked issue, `.park.comments` holds the pending comments, so a template that renders it places them. See [`.park`](#park).

### The built-in block

The block has one group for comments earlier sessions were given and one for new comments, each present only when it holds comments, earlier sessions first. Each comment sits under a heading of its author and creation time, oldest first. Its text, as read, is written as a JSON string between `<issue_comment>` and `</issue_comment>`, the way the built-in review comment prompts quote theirs.

```text
## Issue comments from earlier agent sessions

An earlier agent session on this issue was given these comments; this session has not seen them. Each shows its current text, oldest first. Each comment body is a JSON string.

### {author}, {created_at}

<issue_comment>{body as a JSON string}</issue_comment>

## New issue comments

Comments on this issue you have not been given yet, oldest first. Each comment body is a JSON string.

### {author}, {created_at} (edited: this text replaces the version you were given earlier)

<issue_comment>{body as a JSON string}</issue_comment>
```

The author is the name the tracker reports, or `unknown author` when it reports none. The edit mark appears only on a comment that replaces a version the conversation holds. Sortie joins the block to the template's output with a blank line.

### Cost

Each turn makes at most one comment read, which costs one request per page of comments. A first turn whose dispatch already read the issue's comments reuses that read and makes none. That covers a retry, the release of a parked issue, and a stage hop. The next read of such a run is a full read. In every other run the first read is a full read, and later reads fetch only what changed. Each tracker uses its cheapest read:

| Tracker | Read after the first |
| ------- | -------------------- |
| GitHub  | One conditional request per page of 100. A page that has not changed answers `304 Not Modified`, which GitHub does not count against the rate limit. |
| GitLab  | Notes ordered by update time, newest first, stopping at the first page that reaches a note older than the previous read. GitLab counts a `304` against the rate limit, so Sortie sends no conditional request. |
| Gitea   | One request with the server-side `since` filter. |
| Linear  | The comments updated since the previous read, filtered on the server. |
| Jira    | Comments newest first, page by page, until a page holds a comment the previous read returned. Jira has no update-time filter, so an edit to a comment older than every comment a read reaches is not seen. |
| File    | The issue's file is read from disk. No tracker request. |

With `authors: members` on a forge, the access lookup adds requests: one per author until that author is granted, and one more for each new comment from an author who was refused. GitLab's lookup takes two requests, one to resolve the username and one to read the membership. GitLab also learns whether an author is a bot, once per author for the life of the process. A run that uses self-review makes one more read for each review and fix turn. With the feed off, none of these requests are made.

### Validation and reload

`sortie validate` checks the block offline, whether or not the feed is enabled. These are errors on the key named:

- `comment_feed` is not a map.
- `enabled` is not a boolean.
- `authors` is anything other than `members` or `all`.
- `include_authors` or `exclude_authors` is not a list, or holds an item that is not a non-empty string.

An unknown key under `comment_feed` draws the `unknown_sub_key` warning. `sortie validate` also warns when a template reads a field the `comment_feed` variable does not have, such as `.comment_feed.neww`.

A reload applies to runs that start after it. A run reads the block once, when it starts, so a reload never changes the feed inside a run. See [dynamic reload](#dynamic-reload-1).

---

## `db_path`

SQLite database file path.

| Field     | Type | Default      | Description                                                                                         |
| --------- | ---- | ------------ | --------------------------------------------------------------------------------------------------- |
| `db_path` | path | `.sortie.db` | Path to the SQLite database. A relative path, the default included, resolves against the directory containing `WORKFLOW.md`, not the directory Sortie is started from. |

Supports `~` home directory expansion and `$VAR` environment expansion. A `~` that comes from a variable is not expanded. An explicit empty string (`db_path: ""`) or `null` is equivalent to omitting the field. A value that is not a string, and a `$VAR` reference that resolves to an empty string, produce a configuration error. [`SORTIE_DB_PATH`](/reference/environment/#top-level-variables) overrides the field.

Sortie creates the file when it is missing, but not its directory. A path in a directory that does not exist stops the start with `failed to open database`.

> [!WARNING]
> Changing `db_path` requires a restart. If the new path holds no file, Sortie starts with an empty database. Retry queues, run history, users, and API tokens stay in the old file, and the new database counts as a [new installation](/reference/authentication/#callers-without-a-credential).

```yaml
db_path: /var/lib/sortie/state.db
```

### One running Sortie per database

One Sortie runs on a database at a time. A second start on the same file, `--once` included, waits up to 5 seconds for the first to end, then exits with code `1`. A symbolic link to the file counts as the same database. Two workflow files in one directory share the default `.sortie.db`, so running both at once requires a different `db_path` in one of them.

`sortie stats`, `sortie validate`, and `--dry-run` also work while Sortie runs. See [One Sortie per database](/reference/state-machine/#one-sortie-per-database) for the lock and [startup and configuration errors](/reference/errors/#startup-and-configuration-errors) for the message of the refused start.

### File mode and access

On Linux and macOS, Sortie creates a new database file with mode `0600`, so only the account that runs Sortie can read it. An existing file keeps its mode. When that mode lets every local account read the file, each start logs a warning that lists the files:

```text
level=WARN msg="database file mode lets other local accounts read it; restrict it with chmod 600 unless another account runs sortie stats" files="[/srv/sortie/.sortie.db /srv/sortie/.sortie.db-wal /srv/sortie/.sortie.db-shm]"
```

A file that only its group can read, such as one with mode `0640`, draws no warning.

[`sortie stats`](/reference/cli/#stats) reads the database file directly, so the file mode decides who can run it. With mode `0600`, that is the account that runs Sortie. Another account needs read access to the database and its `-wal` and `-shm` files. While Sortie is stopped, that account also needs write access to the directory, because SQLite creates those two files there.

### Files beside the database

| File | Content |
| --- | --- |
| `<database>-wal`, `<database>-shm` | SQLite working files with the mode of the database. The `-wal` file can hold changes that the database file does not have yet, so it belongs with the database in a move or a copy. |
| `.sortie/` | The lock and the files for setup and `sortie admin`, readable only by the account that owns them. See [Files beside the database](/reference/authentication/#files-beside-the-database). |
| `<database>.price-table-shared.json`, `<database>.price-table-operator.json` | Downloaded price tables. See [Runtime download](#runtime-download). |

---

## Adapter pass-through configuration

Each adapter reads additional settings from a top-level block named after its `kind` value. The orchestrator forwards these blocks to the adapter as written, with two exceptions, both checked before any run starts. Either draws an error or a warning at startup, on every workflow reload, and from [`sortie validate`](/reference/cli/#validate). Each adapter reference page lists its own checks.

The first exception is a value that changes the permission posture an unattended launch depends on. Every agent runs unattended, so nobody is there to answer a prompt. A value that would leave the agent waiting for one is refused as an error: `codex.approval_policy` and `claude-code.permission_mode`.

The second exception is a value that stops the agent kind resuming a session across separate agent launches. Sortie hands an issue its earlier session back on a continuation, including one still queued when Sortie restarts, and on the retry after a stall while Sortie keeps running, so such a value makes every resumed turn fail. `claude-code.session_persistence` set to `false` is the only key any built-in adapter declares this way; the refusal is an `agent.kind.session_resume` error and carries no condition on `agent.max_turns` or on any other core setting.

A session that a [`dispatch` rule](#dispatch) routed to an agent kind other than the workflow default uses that kind's own block. The block named by `agent.kind` applies only to sessions no rule routed elsewhere. A rule can also carry its own settings block for the kind it runs, which Sortie lays over the kind's top-level block for the issues that rule selects; see [Rule settings blocks](#rule-settings-blocks).

Sortie resolves a kind's block, with the selected rule's block laid over it, at the start of every attempt: the first dispatch, each retry, and each reaction continuation. A change to a block therefore takes effect from the next attempt without a restart, and a running session keeps the settings it started with. See [Freeze and reload](#freeze-and-reload).

**Reasoning effort.** `effort` is an optional string key with one meaning in the block of every agent kind that reads it. An absent key, a YAML null, and an empty string leave the level unset, and the agent runs at its own default level.

Any other string is the level, delivered exactly as written: Sortie does not trim it, change its case, or check it against a list of names, because the names a runtime accepts depend on its version and on the model.

A set level reaches every turn of every session, credential verification included. A [dispatch rule's settings block](#rule-settings-blocks) can set or clear it for the issues the rule selects. A non-string value fails construction and, offline, is reported by [`sortie validate`](/reference/cli/#validate) under the check `<kind>.effort.wrong_type`.

The `claude-code`, `codex`, and `agent-client-protocol` kinds forward the level. The `agent-client-protocol` kind sets it once when each session opens, on the session's reasoning option, and a name the session does not offer runs at the runtime's current level with a warning in the run log; see [`effort`](/reference/adapter-agent-client-protocol/#effort). The `mock` kind passes none: a workflow that reaches it with `effort` set in its block draws the `agent.effort.not_forwarded` warning from `sortie validate` and in the run log. Each kind's adapter reference states the flag or field the level rides on.

A kind that `dispatch.default.agent` or a `dispatch.rules[i].agent` names, and that differs from the top-level `agent.kind`, must carry its own top-level block in the front matter, unless every selector of that kind is a rule that carries the kind's block in its own settings block.

An empty top-level block is enough, written as `codex: {}` or as a bare `codex:` key with nothing after it. A block present as a scalar or a list does not count.

Its absence is a `dispatch.agent.missing_block` error at startup, on every workflow reload, and from `sortie validate`, naming the selector that introduced the kind and the block it expects; the workflow does not start until the block is added. The check is skipped for a kind Sortie does not recognize as a registered adapter, since that is already reported separately as an unknown adapter kind. Adding the block does not give the route a command: a routed kind's own block cannot override [`agent.command`](#agent).

### `claude-code`

| Field | Type | Default | CLI flag | Description |
|---|---|---|---|---|
| `permission_mode` | string | _(absent)_ | `--permission-mode` | Claude Code permission mode. `bypassPermissions` is the only value Sortie accepts; any other value is refused before the run. When absent, the adapter passes `--dangerously-skip-permissions` instead. See [validate-time checks](/reference/adapter-claude-code/#validate-time-checks). |
| `model` | string | _(CLI default)_ | `--model` | Model for agent sessions. Accepts an alias such as `sonnet`, or a full model name. |
| `fallback_model` | string | _(none)_ | `--fallback-model` | Model to switch to when the primary is overloaded, unavailable, or returns another non-retryable server error. Accepts a comma-separated chain, capped at three models. Authentication, billing, rate-limit, request-size, and transport errors never trigger a switch, and the switch lasts one turn only. See [Fallback model scope](/reference/adapter-claude-code/#fallback-model-scope). |
| `max_turns` | integer | _(CLI default)_ | `--max-turns` | Claude Code's internal agentic turn budget per invocation. |
| `max_budget_usd` | number | _(none)_ | `--max-budget-usd` | Per-invocation cost cap. Resets each turn. |
| `effort` | string | _(CLI default)_ | `--effort` | Inference effort level; see [reasoning effort](#adapter-pass-through-configuration). Which levels the CLI accepts depends on the model and is Claude Code's to document. A set value outranks `CLAUDE_CODE_EFFORT_LEVEL`. See the [Claude Code adapter reference](/reference/adapter-claude-code/#reasoning-effort). |
| `allowed_tools` | string | _(none)_ | `--allowedTools` | Comma- or space-separated list of tools that run without a permission prompt, including scoped rules such as `Bash(git diff *)`. |
| `disallowed_tools` | string | _(none)_ | `--disallowedTools` | Comma- or space-separated list of tools to deny. A bare tool name removes the tool from the model's context; a scoped rule denies only matching calls. |
| `system_prompt` | string | _(none)_ | `--append-system-prompt` | Text appended to Claude Code's default system prompt rather than replacing it. |
| `mcp_config` | string | _(none)_ | `--mcp-config` | Path to an MCP server configuration file, resolved relative to the WORKFLOW.md directory when not absolute. Sortie reads that file and passes a generated copy carrying its own `sortie-tools` server, leaving the original unmodified; a file already declaring `sortie-tools` fails the attempt. |
| `session_persistence` | boolean | `true` | `--no-session-persistence` | Whether Claude Code saves session history to disk. When `false`, the flag is passed and no session file is written. The adapter passes `--resume <session_id>`, which reads the persisted session, on every turn but the first of a session it opened itself, so `false` is refused before the run. See [session persistence and resume](/reference/adapter-claude-code/#session-persistence-and-resume). |

`permission_mode` and `session_persistence` are the keys checked before the run. The rest reach the CLI unvalidated, and what it does with an invalid value differs per flag: `--effort` with a name Claude Code does not recognize falls back to the model's default level and logs a warning, and an unknown model name reaches the API and fails there.

A string key whose YAML value is not a string fails construction and, offline, is reported by `sortie validate` under the check `claude-code.<key>.wrong_type`. An integer, number, or boolean key with a value of the wrong type is ignored and the default applies.

> [!WARNING]
> `agent.max_turns` (orchestrator turn-loop limit) and `claude-code.max_turns` (CLI internal turn budget) are distinct values with different semantics. The orchestrator limit controls how many turns the worker runs before exiting. The adapter limit controls the Claude Code CLI's internal turn budget per invocation.

```yaml
claude-code:
  permission_mode: bypassPermissions
  model: <model-id>
  fallback_model: <fallback-model-id>
  max_turns: 50
  max_budget_usd: 5
  effort: high
  allowed_tools: "Read Edit Bash(git diff *)"
  mcp_config: ./mcp-servers.json
```

### `codex`

| Field | Type | Default | Description |
|---|---|---|---|
| `model` | string | _(API default)_ | Model override, forwarded unchanged. Maps to `model` on `thread/start`. See `codex --help` on your installed version for the accepted values. |
| `effort` | string | _(API default)_ | Reasoning effort, sent as `effort` on every `turn/start`; see [reasoning effort](#adapter-pass-through-configuration). The names Codex accepts depend on the model. |
| `approval_policy` | string | `never` | Approval policy for the thread. Maps to `approvalPolicy` on `thread/start`, which governs every turn. `never` is the only value Sortie accepts. See [validate-time checks](/reference/adapter-codex/#validate-time-checks). |
| `thread_sandbox` | string | `workspaceWrite` | Thread sandbox mode, forwarded unchanged. The default confines writes to the workspace and allows no network access. |
| `personality` | string | _(none)_ | Personality preset. Maps to `personality` on `thread/start`. |
| `turn_sandbox_policy` | map | _(none)_ | Per-turn sandbox policy override. Keys such as `networkAccess`, `writableRoots`. |
| `mcp_config` | string | _(none)_ | Path to an MCP server configuration file, resolved relative to the WORKFLOW.md directory when not absolute. Its servers are merged into the copy Sortie generates for its own tool server; the original is never modified, and a file already declaring `sortie-tools` fails the attempt. Over SSH only the HTTP servers in the file are delivered; see [delivery by agent kind](/reference/agent-extensions/#delivery-by-agent-kind). |

The Codex adapter uses a persistent subprocess model: the `codex app-server` is launched once, when the session starts, and kept alive across turns. This differs from Claude Code, which spawns a new subprocess per turn.

The runtime accepts no MCP configuration path, so instead of handing over the generated file the adapter re-expresses its servers as configuration overrides on the app-server command line. On an SSH launch the same overrides travel on the SSH session's standard input and name HTTP servers only. See the [Codex adapter reference](/reference/adapter-codex/) for the full lifecycle and [MCP](/reference/adapter-codex/#mcp) for the delivery detail.

> [!WARNING]
> `approval_policy: never` allows arbitrary command execution within the sandbox boundary. Use only in sandboxed environments. The default `thread_sandbox: workspaceWrite` restricts writes to the workspace path with no network access.

> [!WARNING]
> Keep `approval_policy` at its default. `untrusted`, `on-request`, and any other non-`never` string value let the app-server stop and ask for a decision an unattended run has nobody to give, so all of them are refused with the `codex.approval_policy.interactive` error before any run starts, and the app-server never sees the value.
>
> Codex accepts an object form of this policy too, a `granular` member whose booleans decide each approval category, but this field is read as a string, so a map value is dropped and the thread starts under `never`. What the adapter does when an approval request arrives anyway is described in the [Codex adapter reference](/reference/adapter-codex/#approval-policy-and-sandbox).

```yaml
codex:
  model: <model-id>
  effort: medium
  approval_policy: never
  thread_sandbox: workspaceWrite
  personality: concise
  turn_sandbox_policy:
    networkAccess: true
```

### `agent-client-protocol`

| Field | Type | Default | Description |
|---|---|---|---|
| `mcp_config` | string | _(none)_ | Path to an MCP server configuration file, resolved relative to the WORKFLOW.md directory when not absolute. Its servers are merged into the copy Sortie generates for its own tool server; the original is never modified, and a file already declaring `sortie-tools` fails the attempt. Over SSH only the HTTP servers in the file are delivered; see [delivery by agent kind](/reference/agent-extensions/#delivery-by-agent-kind). |
| `model` | string | _(none)_ | The runtime's model id, set on the session's model option each time a session opens, after `config_options` and before `effort`. A model the session does not confirm fails the session start. It also names the model a usage-limit refusal is attributed to, for the reset time it reports. A value that is not a string reads as absent. A rule's value replaces the top-level one. See [`model`](/reference/adapter-agent-client-protocol/#model). |
| `args` | list of strings | _(none)_ | Arguments appended after `agent.command` on every launch, local and over SSH. Each element is one argument, taken as written: no `$VAR` reference resolves and nothing is split. A rule's value replaces the list whole, and `[]` clears it. See [`args`](/reference/adapter-agent-client-protocol/#args). |
| `env` | map of string to string | _(none)_ | Environment variables set for the runtime on every launch, local and over SSH. Values are taken as written: no `$VAR` reference resolves. A rule's value replaces the map whole. See [`env`](/reference/adapter-agent-client-protocol/#env). |
| `permissions` | string | `deny-all` | `deny-all` refuses each permission request. `approve-all` approves, once, a request that offers exactly one once-only allowing option. Any other string is refused. See [`permissions`](/reference/adapter-agent-client-protocol/#permissions). |
| `effort` | string | _(none)_ | The runtime's own reasoning level name, set when each session opens on the session's reasoning option. A non-string value is refused. See [`effort`](/reference/adapter-agent-client-protocol/#effort). |
| `config_options` | map of string to string | _(none)_ | Values for the runtime's own session options, keyed by option id, set when each session opens before `model` and `effort`. A rule's value replaces the map whole. A value that does not take effect draws a warning and the session runs. See [`config_options`](/reference/adapter-agent-client-protocol/#config_options). |

This kind names no default runtime. Every other runtime-specific setting, such as a trust switch, is part of `agent.command`, of `args`, or of the runtime's own configuration rather than a field in this block. Because it has no default command, a [`dispatch` rule](#dispatch) can route to it only when it is also the default kind.

The adapter re-expresses the generated MCP configuration's servers on `session/new`. A runtime that accepts HTTP MCP servers reaches Sortie's tools over SSH too; any other runtime reaches none there. See the [Agent Client Protocol adapter reference](/reference/adapter-agent-client-protocol/) for the full lifecycle, the transport-level limits every runtime on this kind shares, and [MCP](/reference/adapter-agent-client-protocol/#mcp) for the delivery detail.

```yaml
agent:
  kind: agent-client-protocol
  command: opencode acp

agent-client-protocol:
  permissions: approve-all
  env:
    OPENCODE_DISABLE_AUTOUPDATE: "true"
```

### `file` (file-based tracker)

| Field  | Type   | Description                                                        |
| ------ | ------ | ------------------------------------------------------------------ |
| `path` | string | Filesystem path to a JSON file containing issue records. Required. |

```yaml
file:
  path: ./test-issues.json
```

---

## Extensions

Unknown top-level keys are collected into an extensions map for forward compatibility. Each consumer defines its own schema and checks its own values. [`sortie validate`](/reference/cli/#validate) emits advisory warnings for unknown top-level keys that are not recognized extensions or adapter pass-through blocks, catching typos before deployment.

### `access`

Declares service accounts, their roles, and their [API tokens](/reference/authentication/#api-tokens). Without the block, accounts are managed with [`sortie admin`](/reference/cli/#admin) and the [API](/reference/http-api/) alone. The procedure is in [how to provision API tokens from Kubernetes Secrets and GitOps](/guides/declare-service-accounts/).

```yaml
access:
  revision: 1
  service_accounts:
    - name: ci
      bindings:
        - role: operator
          scope: root
      tokens:
        - name: main
          secret: $CI_SORTIE_TOKEN
        - name: reports
          secret_file: secrets/reports-token
          role: viewer
```

A key that is not in the table below fails the load, at every level of the block.

| Key | Type | Required | Rule |
| --- | --- | --- | --- |
| `revision` | integer, 0 or more | Yes | Orders copies of the declaration. See [revision](#access-revision). |
| `service_accounts` | list | Yes | At least one entry, unless `allow_empty` is `true`. |
| `allow_empty` | boolean | No, default `false` | Permits an empty `service_accounts` list. |
| `service_accounts[].name` | string | Yes | Follows the [name rules](/reference/authentication/#names-and-passwords). Unique in the list, in any letter case. |
| `service_accounts[].bindings` | list | Yes | Exactly one entry. |
| `bindings[].role` | string | Yes | `viewer`, `operator`, or `admin`. |
| `bindings[].scope` | string | No | `root`, which is the whole deployment and the only value. |
| `service_accounts[].tokens` | list | Yes | At least one entry. |
| `tokens[].name` | string | Yes | Follows the name rules. Unique within the account. |
| `tokens[].secret` | string | One of `secret` and `secret_file` | A reference to one environment variable, written `$NAME` or `${NAME}`. Any other text is refused, a literal token included. |
| `tokens[].secret_file` | path | One of `secret` and `secret_file` | File that holds the token. `~` expands, a relative path starts at the directory of the workflow file, and `$` is refused. |
| `tokens[].role` | string | No | Caps what the token may do, as [`--role`](/reference/cli/#admin) does. |

A declared token has no expiry.

#### Secret values

A secret is a [service account token](/reference/authentication/#format), which [`sortie admin token generate`](/reference/cli/#admin) prints. Surrounding white space, such as the newline at the end of a file, is removed. No two entries can hold the same value.

A variable is read from the process environment. A [`.env` file](/reference/environment/#env-file-support) does not supply it.

#### Variables named by `secret`

Sortie removes each of these variables from its environment after it has applied the declaration. Hooks, agents, self-review commands, the MCP server, and SSH hosts do not receive them, also when [`worker.ssh_pass_env`](#worker) lists one.

No other setting can use such a variable, and letter case does not tell two names apart. The load fails when the name is `SORTIE_SETUP_TOKEN`, `SORTIE_ENV_FILE`, or a [configuration override](/reference/environment/#configuration-overrides), or when a setting references it. Scripts under `hooks`, `self_review`, and `reactions` are not checked, and find the variable unset.

#### When it applies

Every start that opens the database applies the block, including `--once` and `server.port: 0`. A [reload](#dynamic-reload-1) does not, and neither does it read a secret. `sortie validate` checks the keys and values without reading secrets, and `--dry-run` applies nothing.

A fault in a key or value fails the load. A secret that cannot be used stops the start before anything changes. The messages are in the [errors reference](/reference/errors/#access-declaration).

#### Access revision

| `revision` compared with the last applied one | At start |
| --- | --- |
| Higher | Applies the declaration and records the number. |
| Equal | Applies the declaration. |
| Lower | Reads no secret, changes nothing, logs a warning with both numbers, and continues. |

#### What applying does

| Situation | Result |
| --- | --- |
| Declared account does not exist | Created. |
| Account with the name exists | Takes the declared role. A disabled one is enabled. |
| Declared value is new | A token is created. |
| Declared value belongs to a token that works | That token takes the declared name, account, and role cap, and loses its expiry. It counts as declared afterwards. |
| Declared value belongs to a token that was revoked or has expired | Refused with a warning. While an account has such an entry, a working declared token of it that no entry carries is kept, unless its entry name is gone or now carries a new value. |
| Declared token has no entry that carries its value | Revoked, unless the row above keeps it. |
| Declared account has no entry | Disabled, and its tokens are revoked, including those issued by hand. A token whose value another entry carries moves to that account. |
| Token issued by hand on a declared account | Keeps working. A higher declared role does not raise what it grants. Each start logs its ID. |
| A declared account has the role `admin` | Sign-in is turned on. [`sortie admin auth off`](/reference/cli/#admin) is then refused. |
| No `access` block | Nothing changes. Accounts declared earlier stay enabled and declared, and each start logs a warning. |

A declared account that is enabled refuses a role change, a disable, and a new token from `sortie admin` and the API. Revoking any of its tokens works. An account stays declared after the block is removed.

The block can take the `admin` role from the last administrator. Sign-in then stays on, and Sortie logs an error that names [`sortie admin setup-link`](/reference/cli/#admin). Each change is recorded in the audit trail under the actor `system`.

### `server`

Embedded HTTP server. Serves the web dashboard, a JSON API that reads state and accepts actions, health probes, and Prometheus metrics on a single port. The [authentication reference](/reference/authentication/) states who may use them. See the [HTTP API reference](/reference/http-api/) for endpoint details and the [Prometheus metrics reference](/reference/prometheus-metrics/) for metric definitions.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `port` | integer | `7678` | TCP port for the HTTP server, from `0` to `65535`. `0` disables the server. |
| `host` | string (IP) | `127.0.0.1` | Bind address. Must be a parseable IP address. DNS hostnames are not accepted. See [`host` beyond loopback](#host-beyond-loopback). |
| `trust_network` | boolean | `false` | Serves callers without a credential as `operator` while sign-in is off. See [`trust_network`](#trust_network). |
| `allowed_hosts` | list of strings | _(not set)_ | Host names under which Sortie serves callers without a credential. See [`allowed_hosts`](#allowed_hosts). |
| `public_url` | string (URL) | _(none)_ | Address people use to reach Sortie. See [`public_url`](#public_url). |
| `trusted_proxies` | list of IP addresses or CIDR ranges | _(empty)_ | Proxies that Sortie believes about HTTPS. See [`trusted_proxies`](#trusted_proxies). |
| `tls.cert_file` | path | _(none)_ | Certificate for HTTPS from Sortie itself. Requires `tls.key_file`. See [`tls`](#tls). |
| `tls.key_file` | path | _(none)_ | Private key of the certificate. Requires `tls.cert_file`. |
| `allow_insecure_transport` | boolean | `false` | Accepts passwords, sessions, and API tokens over plain HTTP. See [`allow_insecure_transport`](#allow_insecure_transport). |
| `metrics_anonymous` | boolean | `false` | Serves `/metrics` without a credential, also with sign-in on. See [`metrics_anonymous`](#metrics_anonymous). |

The CLI `--port` flag takes precedence over `server.port`, and `--host` takes precedence over `server.host`. The other keys have no flag, and no `SORTIE_*` variable overrides a key of this section.

Every key requires a restart to change. A renewed certificate behind the same paths does not.

> [!NOTE]
> The HTTP server starts by default on `127.0.0.1:7678` with no configuration required. Pass `--port 0` to disable it. When disabled, the orchestrator uses a no-op metrics implementation with zero overhead.

An HTTPS proxy on the same machine:

```yaml
server:
  port: 9090
  public_url: https://sortie.example.com
  trusted_proxies: ["127.0.0.1"]
```

#### `host` beyond loopback

With `host: "0.0.0.0"` or another address that is not loopback, other machines can reach the port. At a plain HTTP address such as `http://192.168.1.5:7678`, Sortie refuses every password, session, and API token with `403` and the code `insecure_transport`. [`tls`](#tls), a proxy in [`trusted_proxies`](#trusted_proxies), or [`allow_insecure_transport`](#allow_insecure_transport) changes that. See [Credentials and HTTPS](/reference/authentication/#credentials-and-https) for the full rule and [how to open Sortie to other machines](/guides/open-sortie-to-other-machines/) for the setup.

While sign-in is off and Sortie serves callers without a credential, a non-loopback address makes each start log a warning and the dashboard show the [exposure banner](/reference/dashboard/#exposure-banner). A host name other than `localhost` in `allowed_hosts` or `public_url` has the same effect.

#### `trust_network`

`true` serves callers without a credential with the role `operator` while sign-in is off. Without it, a new installation refuses them, and an installation upgraded from a version without sign-in serves them. The key has no effect while sign-in is on. See [Callers without a credential](/reference/authentication/#callers-without-a-credential).

#### `allowed_hosts`

The list applies to callers that Sortie would serve without a credential. Such a caller under any other name gets `403` with the code `host_not_allowed`. Sortie accepts `localhost`, IP addresses, and the host name in `public_url` without an entry. A request with a valid session or API token is served under any name.

On an installation upgraded from a version without sign-in, every name is accepted while sign-in is off and this key is not set. An empty list counts as set. `public_url` alone does not close the other names there.

An entry is a host name without scheme, port, or path, of at most 253 characters. It consists of ASCII letters, digits, `-`, and `_` in parts separated by dots. Letter case and one trailing dot are ignored. A wildcard such as `*.example.com` is refused. See [Host names](/reference/authentication/#host-names) for the requests the rule covers.

```yaml
server:
  allowed_hosts: ["sortie.internal", "build-box"]
```

#### `public_url`

An absolute `http` or `https` URL. Sortie uses its scheme, host, and port, and drops a path, a query, and user information. The key has these effects:

- Setup, invite, and reset links start with it. Without it, a setup link carries the listen address, and an invite or reset link is a path alone.
- Its host name is accepted like an entry in `allowed_hosts`.

It does not change the listen address and does not turn HTTPS on.

#### `trusted_proxies`

Each entry is an IP address or a CIDR range, such as `10.42.0.0/16`. When a request comes from a listed address, Sortie believes its `X-Forwarded-Proto` and `Forwarded` headers about whether the client used HTTPS. It ignores these headers from any other address. A listed address gets no role and no access.

A host name, a port, and an IPv6 zone are refused. An IPv4 range in IPv4-mapped form, such as `::ffff:10.42.0.0/112`, counts as the IPv4 range. In a range, the bits after the prefix are dropped, so `10.42.1.7/16` equals `10.42.0.0/16`. YAML requires quotes around an IPv6 entry in a bracketed list, as in `["::1"]`.

#### `tls`

`cert_file` and `key_file` name PEM files, and both must be set. The port then speaks HTTPS only, and a plain HTTP request gets `400`. Each path supports `~` and `$VAR`, and a relative path resolves against the directory containing `WORKFLOW.md`.

```yaml
server:
  host: "0.0.0.0"
  public_url: https://sortie.example.com:7678
  tls:
    cert_file: /etc/sortie/tls/fullchain.pem
    key_file: /etc/sortie/tls/privkey.pem
```

Sortie reads both files at the start and once a minute after it, so it serves a renewed certificate without a restart. When the new files cannot be loaded, it keeps serving the previous certificate and logs `failed to load the TLS certificate`. When the files cannot be loaded at the start, Sortie starts and logs the same message, and every HTTPS connection fails until they load.

#### `allow_insecure_transport`

`true` accepts passwords, sessions, and API tokens over plain HTTP under any address, so anyone on the network path can read them. Sign-in and roles still apply. While it is on, the `http server listening` log line contains `allow_insecure_transport=true`.

#### `metrics_anonymous`

`true` serves `/metrics` to callers without a credential, with sign-in on or off. The request has to use a host name that Sortie accepts, as described under [`allowed_hosts`](#allowed_hosts). A request without a token under any other name gets `403` with the code `host_not_allowed`. Sortie does not read an API token in a request that this key serves. The key opens no other route. See [Who can read the metrics](/reference/prometheus-metrics/#who-can-read-the-metrics).

#### Refused values

String values and list entries in this section expand `$VAR` references. A boolean must be an unquoted `true` or `false`. An expanded variable is a string, so a boolean key and `port` refuse a `$VAR` reference. For every key except `port` and `host`, `null` equals leaving the key out.

The start ends with exit code `1` on these values:

| Key | Refused | Message |
| --- | --- | --- |
| `port` | A quoted number, a `$VAR` reference, `null` | `invalid server.port value: unsupported type string, must be an integer` |
| `port` | A fraction | `invalid server.port value 9.5: must be an integer` |
| `port` | A number outside the range | `invalid server.port value 70000: must be between 0 and 65535` |
| `host` | A name, an empty string | `invalid server.host value "localhost": not a valid IP address` |
| `host` | `null`, a number | `invalid server.host value: unsupported type int, must be a string` |
| `trust_network`, `allow_insecure_transport`, `metrics_anonymous` | `"true"`, `yes`, `1`, a `$VAR` reference | `server.trust_network: expected boolean, got string` |
| `allowed_hosts`, `trusted_proxies` | A single value instead of a list | `server.allowed_hosts: expected list, got string` |
| `allowed_hosts` | An entry with a scheme, port, path, or wildcard, or an empty one | `server.allowed_hosts[0]: expected a host name without scheme, port, or path` |
| `public_url` | An address without `http://` or `https://`, an empty string | `server.public_url: expected an absolute http or https URL with a host` |
| `trusted_proxies` | A host name, an address with a port or a zone, an empty entry | `server.trusted_proxies[0]: expected an IP address or a CIDR range without a zone` |
| `tls` | A value that is not a map | `server.tls: expected map, got string` |
| `tls.cert_file`, `tls.key_file` | One without the other | `server.tls.key_file: must be set together with server.tls.cert_file` |
| `tls.cert_file`, `tls.key_file` | An empty string, a `$VAR` reference to an unset variable | `server.tls.cert_file: expected a file path, got an empty string` |

The key, the list index, and the type in a message follow the value that was refused. With `--port` or `--host` given, the start does not check the key that the flag replaces.

#### What `sortie validate` checks

[`sortie validate`](/reference/cli/#validate) reports the refused values in the table as errors, under `config.server.<key>`. It checks `port` and `host` in the file even if you start with `--port` or `--host`. It also warns about a `$VAR` reference to a variable that is unset or empty. It does not report:

- A misspelled key, such as `trust_netwrok` in `server` or `cert_fil` in `server.tls`. The start ignores such a key without a log message.
- A `server` section that is not a map. The start then uses the defaults.
- A certificate or key file that is missing, unreadable, or does not match. The command does not open these files.

A reload applies the same checks, apart from those of `port` and `host`. A value that fails one rejects the whole reload, and the previous configuration stays active. A wrong `port` or `host` does not reject a reload, and stops the next start unless `--port` or `--host` replaces it.

### `logging`

Process-wide log verbosity and output format. Controls the minimum severity level and the serialization format for log lines emitted to stderr.

| Field | Type | Default | Required | Dynamic Reload | Description |
|---|---|---|---|---|---|
| `logging.level` | string | `info` | No | **No** (requires restart) | Log verbosity: `debug`, `info`, `warn`, `error` (case-insensitive). |
| `logging.format` | string | `text` | No | **No** (requires restart) | Log output format: `text` or `json` (case-insensitive). `text` emits structured `key=value` lines. `json` emits newline-delimited JSON objects. |

The CLI [`--log-level`](/reference/cli/#--log-level) flag takes precedence over `logging.level`, and [`--log-format`](/reference/cli/#--log-format) takes precedence over `logging.format`. Changing either field in the workflow file takes effect only after a restart; dynamic reload does not change the active log level or format.

Unknown values for either field cause startup failure with exit code `1`.

```yaml
logging:
  level: debug
  format: json
```

### `token_rates`

Rate overrides for cost estimation on the [dashboard](/reference/dashboard/#how-the-screens-follow-the-workflow). Without `token_rates`, Sortie prices runs from a price table, so the section is optional: [`price_table`](#price_table) states the sources, their order of precedence, and the settings that change them. Keys are agent adapter kinds (for example `"claude-code"`, `"codex"`, `"agent-client-protocol"`) or model names. All rates are in USD per 1 million tokens.

| Field | Type | Default | Description |
|---|---|---|---|
| `token_rates` | map | _(absent)_ | Top-level extension key. A key that names a registered agent kind is a [kind entry](#kind-entries); any other key is a [model entry](#model-entries). |
| `token_rates.<key>.input_per_mtok` | number | _(not set)_ | USD per million fresh input tokens. A kind entry needs it, with `output_per_mtok`, to price anything. |
| `token_rates.<key>.output_per_mtok` | number | _(not set)_ | USD per million output tokens. A kind entry needs it, with `input_per_mtok`, to price anything. |
| `token_rates.<key>.cache_read_per_mtok` | number | _(not set)_ | USD per million cache-read tokens. Unset in a kind entry, cache reads are priced at `input_per_mtok`. Unset in a model entry, the rate comes from the price table that lists the model, and the class is not priced when no table does. |
| `token_rates.<key>.cache_write_per_mtok` | number | _(not set)_ | USD per million cache-write tokens, unset under the same rule as `cache_read_per_mtok`. |

A zero rate is valid. Sortie prices fresh input, cache reads, cache writes, and output as disjoint buckets. Fresh input is `input_tokens - cache_read_tokens - cache_write_tokens`, floored at zero. This prevents cache tokens, which are already included in `input_tokens`, from being charged twice.

#### Kind entries

A kind entry prices every model of its agent kind alike, and takes precedence over every price table and every model entry for that kind. It must set both `input_per_mtok` and `output_per_mtok`; an entry that lacks either prices nothing, and a run of that kind reads as unpriced, because the price tables are not consulted for a kind that has an entry. Cache rates are optional: an omitted cache-read or cache-write rate falls back to `input_per_mtok`.

A kind entry turns off per-model pricing for its kind, so [`sortie validate`](/reference/cli/#validate) warns about it under the check `token_rates.per_kind`. Use a model entry to price one model without giving up per-model pricing for the rest.

Every agent kind Sortie ships can carry a token figure on a local launch and over SSH alike, so a kind entry prices its kind's runs wherever they run; see [usage reporting by agent kind](#usage-reporting-by-agent-kind). A session that reports no token figure has nothing for the entry to price; the dashboard shows such a finished run's cost as N/A with its reason, see [N/A and its reason](/reference/dashboard/#na-and-its-reason).

#### Model entries

A model entry prices one model. It matches a model name that:

1. equals the entry's key;
2. maps to the same price table entry as the key does, so `anthropic/claude-sonnet-4-5` takes the entry keyed `claude-sonnet-4-5`; or
3. for a model that no price table in force lists, equals the key once letter case and a dot or hyphen between two digits are set aside, so `My-Local-Model` takes the entry keyed `my-local-model`.

When two entries match a name only by the second or third rule, neither prices it. A name that is only a prefix of a key never matches.

For a model that a price table in force lists, a model entry may set any subset of the four rates, and Sortie takes each rate it leaves unset from the table. For a model that no table lists, the entry should set all four rates. An entry that leaves one unset draws the warning `token_rates.model_incomplete`, which names the unset rates and does not fail the load. The entry prices the token classes it sets, and a run that spends an unset class is recorded as partial: its cost is a lower bound.

A model entry prices each of a run's models separately and the run's cost is the sum. Outside a kind entry no rate is ever substituted for another: a class that has tokens and no rate adds nothing.

Validation rules:

- `token_rates` must be a map when present. Non-map values produce a warning (not a fatal error).
- Each entry value must be a map. A different type produces a warning, and the entry prices nothing.
- Rate values must be finite, non-negative numbers. Invalid values produce a warning and are treated as not configured.
- Unknown keys inside an entry produce a warning and are ignored.
- A kind entry missing `input_per_mtok` or `output_per_mtok` produces a warning and prices nothing.
- An entry keyed to the empty string is dropped with a warning. It prices nothing.
- On a reload, a `token_rates` that is not a map keeps every entry in force, and an entry that is not a map or holds an invalid rate keeps the rates it had before the reload. An entry the reload adds is read as at startup.

These warnings are configuration advisories under the `token_rates` check, and the two further advisories above are `token_rates.per_kind` and `token_rates.model_incomplete`. They appear in `sortie validate` without changing `valid` or the exit status, in a dry run, and once per applicable configuration in the running orchestrator's log.

Sortie prices a finished run once, when it records the run, under the rates in force then, and stores the cost with it, together with the price source of each model's share (`operator` for `token_rates` and a table of your own, `fetched`, or `embedded`) and the version of the rates that priced it. A recorded cost never changes: editing `token_rates` or restarting leaves the cost of past runs as it was on the dashboard, in the JSON API, in `sortie stats`, and in `GET /api/v1/stats`. Runs recorded by a release that did not store costs are priced once, at the first start of a release that does, under the rates in force at that start. A start that fails to price them logs the error and starts anyway, and they read as unpriced until a later start prices them.

`token_rates` reloads with the rest of WORKFLOW.md, without a restart. New rates apply to the estimate of running sessions from the next poll tick, to every run that finishes after the reload, and to `config.token_rates` of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state). An edit that gives an entry an invalid value keeps that entry's previous rates, as the validation rules above state.

```yaml
token_rates:
  # Kind entry: every model of the kind is priced alike.
  codex:
    input_per_mtok: 2.50
    output_per_mtok: 10.00
    cache_read_per_mtok: 0.25
  # Model entries: the key is a model name, not an agent kind.
  claude-sonnet-4-5:
    input_per_mtok: 2.00            # the other rates come from the price table
  my-local-model:                   # no price table lists this model
    input_per_mtok: 0.20
    output_per_mtok: 0.60
    cache_read_per_mtok: 0.02
    cache_write_per_mtok: 0.25
```

See [how to control agent costs](/guides/control-costs/) for operational guidance on cost monitoring.

### `price_table`

The price tables that price runs when `token_rates` does not. Sortie ships one inside the binary: a snapshot of the public LiteLLM `model_prices_and_context_window.json` price list, listing models with their input, output, cache-read, and cache-write rates. It works offline and needs no configuration. By default Sortie also downloads the current copy of that list while it runs.

**Where prices come from.** A run's tokens are split by model, and each model is priced from the first of these sources that has rates for it:

1. A [`token_rates`](#token_rates) entry. An entry keyed by an agent kind prices every model of the kind alike and comes before everything else. An entry keyed by a model name overrides the rate of each token class it sets, and the classes it leaves unset come from the table below.
2. The shared table downloaded at run time, once a download has been accepted and while `price_table.fetch` is on.
3. The table embedded in the binary, while `price_table.embedded` is `true`.

A table of your own takes the place of sources 2 and 3: one named by `price_table.replace_file` from its first load, and one named by `price_table.replace_url` once a download of it has passed validation, with sources 2 and 3 pricing until then. `token_rates` still comes first. A deployment with no `token_rates` entry and no network access is priced from the embedded table. The dashboard's [Prices screen](/reference/dashboard/#prices) shows which source prices each model and the state of each download.

The figure is an estimate from four rates per model, not the provider's bill. The rates do not express long-context price tiers, the separate price of one-hour cache writes, batch, flex, and priority service tiers, data-residency surcharges, negotiated discounts, subscription plans, or fees for tools such as web search, so the figure can differ from what the provider charges. Sortie never uses a cost figure an agent runtime reports on its own.

A model that no source lists, and that no `token_rates` entry prices, is unpriced. A model whose table entry lacks a rate for a token class the run spent is priced for the other classes and recorded as partial, a lower bound. One `token_rates` line for the model fixes either case; see [model entries](#model-entries).

| Field | Type | Default | Description |
|---|---|---|---|
| `price_table` | map | _(absent)_ | Top-level extension key. A value that is not a map fails the load. |
| `price_table.embedded` | boolean | `true` | `false` removes the built-in table from the rates in force. A value that is not a boolean fails the load. |
| `price_table.fetch` | boolean | `true` | Downloads the shared price table at startup and every 24 hours. `false` stops the request; the built-in table and `token_rates` keep pricing runs. Overridden by [`SORTIE_PRICE_TABLE_FETCH`](/reference/environment/). A value that is not a boolean fails the load. |
| `price_table.fetch_url` | string | `https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json` | Address of the shared price table. An empty value takes the default. A value that is not a string fails the load. |
| `price_table.replace_file` | path | _(not set)_ | A price table of your own that replaces the shared and built-in tables. Supports `$VAR` and `~` expansion. A relative path is read from the directory of WORKFLOW.md. A value that is not a string fails the load. |
| `price_table.replace_url` | string | _(not set)_ | The address of a price table of your own that replaces the shared and built-in tables once a download of it has passed validation; they price until then. It is downloaded whenever it is set, whatever `price_table.fetch` says. Set at most one of `replace_file` and `replace_url`. A value that is not a string fails the load. |

A [kind entry](#kind-entries) of a run's agent kind prices the run first. Otherwise each model is priced from the first table in force that lists it, and a [model entry](#model-entries) for the model overrides that table's rate for each class the entry sets. With `replace_file` set, your file is the only table; neither the shared nor the built-in table is consulted, and a model your file does not list is unpriced unless a model entry prices it. `replace_url` works the same once its table has been downloaded; until the first download is accepted, and when no copy of it is kept, the shared and built-in tables price runs. A table that fails to load never falls back to another table.

The file is a JSON object keyed by model name, in the format of the LiteLLM price list. Each entry is an object whose rates are in USD per token, not per million:

| Entry field | Meaning |
|---|---|
| `input_cost_per_token` | Rate for fresh input tokens. |
| `output_cost_per_token` | Rate for output tokens. |
| `cache_read_input_token_cost` | Rate for cache-read tokens. |
| `cache_creation_input_token_cost` | Rate for cache-write tokens. |
| `litellm_provider` | Provider of the model, used to match names of the form `provider/model`. |

Every field is optional. A class an entry has no rate for is not priced. A name is matched to a key by equality, then by equality once letter case and a dot or hyphen between two digits are set aside (`claude-opus-4.6` matches `claude-opus-4-6`), then, for a name of the form `provider/model`, by the one entry listed for `model` under that provider. A name that matches two keys, a name that is only a prefix of a key, and a placeholder written between angle brackets match none.

Validation rules:

- The file must be readable and a JSON object, every rate must be a finite, non-negative number, and at least one entry must carry a rate. Otherwise the load fails under the check `price_table.replace_file`.
- A `replace_file` set through a `$VAR` that resolves to an empty string fails the load under the same check. A `fetch_url` or `replace_url` that resolves to an empty string through a `$VAR` fails the load under the check of the same name.
- `price_table.fetch` must be a boolean, and `price_table.fetch_url` and `price_table.replace_url` must be strings.
- Setting both `replace_file` and `replace_url` fails the load under the check `price_table.replace_conflict`.
- The load does not check the shape of `fetch_url` or `replace_url`. An address that cannot be requested fails each download try with a warning in the log.
- When the load fails at startup, Sortie does not start. On a reload, it keeps the previous configuration and rates, and the workflow health in [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state) reports the failed load.

No rate source is available when no price table is in force and `token_rates` holds no entry. A table is in force when `price_table.embedded` is `true`, when `replace_file` is set, or when a download has been accepted. With `price_table.embedded: false`, no `replace_file`, and no `token_rates` entry, that is the case until the first download is accepted, and permanently with `price_table.fetch: false` and no `replace_url`. The dashboard then shows no cost, its **History** and **Analytics** screens show tokens with no [**Tokens** and **Cost** switch](/reference/dashboard/#tokens-and-cost-switch), `GET /api/v1/state` omits `active_estimated_cost_usd` and `cost_unpriced_running`, and every finished run that spent tokens is recorded as unpriced.

`price_table` reloads with the rest of WORKFLOW.md, and `replace_file` is read again on every load, so an edited file applies from the next load. A reload that changes `fetch`, `fetch_url`, or `replace_url` starts the download of a newly named address at once and stops one no longer named. A cost already recorded never changes.

#### Runtime download

Sortie downloads the shared table from `price_table.fetch_url` when it starts and again 24 hours after each accepted download. A table named by `price_table.replace_url` is downloaded the same way whenever it is set, whatever `price_table.fetch` says. The request carries no run data and no configuration.

To stop the request on a network-restricted or audited deployment, set `price_table.fetch: false` or export `SORTIE_PRICE_TABLE_FETCH=false`. The built-in table and `token_rates` then keep pricing runs, and a copy of the shared table kept from an earlier run prices nothing. The override governs the shared table only; it does not stop a `replace_url` download.

- A download never blocks startup, dispatch, or a reload. Until a downloaded table is in force, the sources beneath it price runs.
- A failed download is logged as a warning and tried again after 1 minute, then 2, 4, and so on up to 1 hour between tries, until one succeeds.
- A response is rejected when it is not a price table in the format described above, holds a rate that is not a finite non-negative number, carries no rate at all, or lists rates for fewer than half as many models as the last table kept from the same address. A model whose rate fell to zero keeps its previous rate. The shared table is compared with the built-in table until one is kept.
- A redirect from an `https` address to a non-`https` address is refused. The response is limited to 32 MiB.
- Each accepted table is kept beside the database as a file named after the database path with `.price-table-shared.json` or `.price-table-operator.json` appended, the latter for `replace_url`. A restart without network access loads it, and it prices runs only while the download is configured with the address it came from.

### `worker`

SSH remote execution. The host with the fewest active sessions is selected per dispatch. See the [scale agents with SSH](/guides/scale-agents-with-ssh/) guide for operational setup.

> [!NOTE]
> SSH worker mode requires POSIX remote hosts (Linux, macOS). The orchestrator itself runs on any platform, but remote command execution relies on `cd`, `--` and `&&` shell chaining via the remote host's POSIX shell. The remote shell also needs the standard `sleep` utility, which it runs to watch the SSH connection (see [remote agent shutdown](#remote-agent-shutdown)). A launch that carries an environment variable also needs the standard `dd` utility on the remote host. A launch that delivers Sortie's tools needs `dd` as well, and needs the host's `sshd` to accept remote port forwarding; see [delivery over SSH](/reference/agent-extensions/#delivery-over-ssh).

| Field                          | Type            | Default                        | Description                                                                 |
| ------------------------------ | --------------- | ------------------------------ | --------------------------------------------------------------------------- |
| `ssh_hosts`                    | list of strings | _(absent; runs locally)_       | SSH host targets for remote agent execution.                                |
| `max_concurrent_agents_per_host` | integer       | _(absent; no per-host cap)_    | Per-host concurrency limit. Hosts at capacity are skipped during dispatch.  |
| `ssh_strict_host_key_checking` | string          | `accept-new`                   | OpenSSH `StrictHostKeyChecking` value for remote sessions. Allowed values: `accept-new`, `yes`, `no`. |
| `ssh_pass_env`                 | list of strings | _(absent)_                     | Names of environment variables Sortie reads from its own process environment and sends to every remote agent launch. Names only, never values. See [environment variables carried to a remote agent](#environment-variables-carried-to-a-remote-agent). |
| `ssh_disallow_pass_env`        | list of strings | _(absent)_                     | Names Sortie never sends to a remote agent launch, whether they come from `ssh_pass_env` or from the agent kind's own credential set. |

When `ssh_hosts` is absent or empty, all agents run locally and every other field in this block is ignored; `ssh_pass_env` and `ssh_disallow_pass_env` each draw a startup warning naming the field in that case. Every field reloads dynamically: a change applies to sessions dispatched after the reload, and a session already running keeps what it started with.

### `ssh_strict_host_key_checking` values

| Value | Behavior |
|---|---|
| `accept-new` | Trust on first use: accept unknown host keys, reject changed keys. Default. |
| `yes` | Refuse connections unless the host key is already in `known_hosts`. Requires pre-populated `known_hosts`. |
| `no` | Accept any host key. Intended for isolated test or CI environments with ephemeral hosts. |

Invalid values produce a warning log at parse time and fall back to `accept-new`.

### Remote agent shutdown

`sshd` sends no signal to a command it runs without a terminal when the connection ends, and a runtime waiting on its model reads and writes nothing that would tell it. So the remote shell that starts the agent also watches the SSH connection, and when the connection is gone it stops the agent:

1. It sends `SIGTERM` to the process group `sshd` created for the session.
2. It waits for the agent to exit, up to `agent.stop_grace_ms` rounded up to whole seconds.
3. It sends `SIGKILL` to the same process group.

Every way Sortie stops a remote session (a cancelled turn, a timeout, a session stop, shutdown) ends the local `ssh` client, and that starts this sequence on the worker host. The remote shell checks the connection once per second. A process the agent moves into another process group is not reached. The agent's exit status and standard input pass through unchanged.

Every remote launch sets the `ssh` option `ControlPath=none`. A shared connection, such as one that `ControlMaster` with `ControlPersist` keeps open in your `ssh_config`, outlives the client that ended, and the remote shell would never see it close. Sortie therefore never reuses such a connection, whatever `ssh_config` says.

### Environment variables carried to a remote agent

The system `ssh` binary does not hand the orchestrator's environment to the remote shell, so a remote agent starts with the remote host's environment and nothing else. Two fields change that.

`ssh_pass_env` names variables Sortie reads from its own process environment and sends with every remote launch. Each agent kind also carries a fixed set of credential variables without being listed; the [environment variables reference](/reference/environment/#variables-carried-to-a-remote-agent) gives the names per kind. `ssh_disallow_pass_env` names variables Sortie never sends, from either source.

| Rule | Behavior |
|---|---|
| Delivery | A carried value travels on the SSH session's standard input, ahead of the agent command, never in a process argument. |
| Precedence on the host | A carried variable overrides whatever value or login the remote host already holds for that name. |
| Value unset, empty, or whitespace-only | The variable is skipped. A name listed under `ssh_pass_env` also logs `ssh_pass_env variable is not set or empty in the orchestrator environment` with the name; a name carried only because the agent kind declares it is skipped silently. |
| Name in both fields | `ssh_disallow_pass_env` wins, and the entry logs `ssh_pass_env variable is disallowed by ssh_disallow_pass_env, not carrying it`. Sortie sends nothing of its own for that name, so the remote host's own value or login stays in effect. |
| Literal names | Both fields take variable names, not values. An entry written as `$VAR` resolves before Sortie reads it, so the entry holds a value rather than a name; Sortie drops it and warns with the entry's position, never its contents. |
| Entry that is not a variable name | Dropped with a warning naming the entry's position, never its contents. A valid name that Sortie reserves for the delivery mechanism itself is also dropped, with a warning that names it. |
| Adapter-computed settings | Unaffected by either field. A kind that sets variables for its own runtime, such as the [`agent-client-protocol.env`](/reference/adapter-agent-client-protocol/#env) entries, sends them on the same carrier under neither field's control. |
| Local launches | Unaffected by either field. A local agent subprocess already inherits Sortie's environment, from which Sortie removes [`SORTIE_SETUP_TOKEN`](/reference/environment/#setup-variables) at start. |
| Remote host requirement | Any launch that carries a variable needs the standard `dd` utility on the remote host. Every remote `agent-client-protocol` launch whose command names OpenCode, or whose `env` sets a variable, carries one, whatever these fields say, and every launch that delivers Sortie's tools needs `dd` whether or not it carries a variable. A host without `dd` fails the launch with `sortie: dd is required on the remote host to receive environment variables` on the agent's standard error. |

```yaml
worker:
  ssh_hosts:
    - build01.internal
    - build02.internal
  max_concurrent_agents_per_host: 2
  ssh_strict_host_key_checking: "yes"
  ssh_pass_env:
    - SENTRY_AUTH_TOKEN
    - NPM_TOKEN
  ssh_disallow_pass_env:
    - GITHUB_TOKEN
```

`sortie validate` reports none of these warnings. They are produced when the worker block is read for dispatch: at startup, after a reload that changes them, and once in [`--dry-run`](/reference/cli/#--dry-run).

---

## Prompt template

The markdown body after the closing `---` is a Go `text/template` rendered per issue. The template engine runs in strict mode (`missingkey=error`): referencing an undefined variable or function fails rendering immediately.

The template receives the core top-level variables `.issue`, `.attempt`, `.run`, `.stage`, `.park`, and `.comment_feed` on every render, plus reaction continuation variables that are `nil` except on every turn of the matching reaction run (`.review_comments` and `.bot_review_comments` are also set on the first turn of a new run, as described under each): `.ci_failure`, `.review_comments`, `.bot_review_comments`, `.merge_conflict`, `.label_review`, and `.label_fix`. Every continuation variable defaults to `nil` so a template referencing it renders under `missingkey=error` even when the corresponding reaction is never configured. `.park` is `nil` the same way, except on the first turn of the first run after a person releases a parked issue.

### `.issue`

Normalized issue object. All fields are present regardless of the underlying tracker system.

| Field                | Type            | Description                                                                        |
| -------------------- | --------------- | ---------------------------------------------------------------------------------- |
| `.issue.id`          | string          | Tracker-internal ID.                                                               |
| `.issue.identifier`  | string          | Human-readable ticket key (e.g., `PROJ-123`).                                      |
| `.issue.title`       | string          | Issue summary.                                                                     |
| `.issue.description` | string          | Full description body. Empty string when absent.                                   |
| `.issue.state`       | string          | Current tracker state name.                                                        |
| `.issue.priority`    | integer or nil  | The tracker's own priority number, such as the Linear level or the Jira priority ID. It does not order dispatch. `nil` when the tracker gives none.     |
| `.issue.priority_name` | string        | The tracker's own name for the priority, such as `High`. Empty string when it gives none. See [priority conditions](#priority-conditions). |
| `.issue.url`         | string          | Web URL to the issue. Empty string when absent.                                    |
| `.issue.labels`      | list of strings | Labels, normalized to lowercase. Non-nil empty list when none.                     |
| `.issue.assignee`    | string          | Assignee identity. Empty string when absent.                                       |
| `.issue.issue_type`  | string          | Tracker-defined type (Bug, Story, Task, Epic). Empty string when absent.           |
| `.issue.branch_name` | string          | Tracker-provided branch metadata. Empty string when absent.                        |
| `.issue.parent`      | object or nil   | Parent issue reference. `nil` when no parent. Has `.id` and `.identifier`.         |
| `.issue.comments`    | list or nil     | Comment records, oldest first. `nil` means not fetched; empty list means no comments exist. Each comment has `.id`, `.author`, `.body`, and `.created_at`. Sortie fetches every comment of the issue for the first run after a person releases a parked issue, see [`.park`](#park). A run the poll tick starts otherwise leaves it `nil`. The list is the raw tracker read: every author, Sortie's own comments included, whether or not the [comment feed](#comment_feed) delivers them. With the feed on, rendering it does not place the feed's comments, and a template that renders it and does not place `comment_feed` or `.park.comments` receives the feed's block too, so a comment can appear twice. |
| `.issue.blocked_by`  | list of objects | Blocker references, each with `.id`, `.identifier`, `.state`, and `.display_id`. Non-nil empty list when no blockers. Sortie holds an issue out of dispatch until this list is resolved, so it is always authoritative by the time a session starts. `.display_id` is the qualified form when the tracker's own identifier is ambiguous (for example GitHub's `owner/repo#5` against an `identifier` of `5`), and empty otherwise. |
| `.issue.created_at`  | string          | ISO-8601 creation timestamp. Empty string when absent.                             |
| `.issue.updated_at`  | string          | ISO-8601 last-update timestamp. Empty string when absent.                          |

### `.attempt`

Integer. `0` on the first try, `>= 1` on retries. The value does not change on continuation turns within the same session.

In template conditionals, `0` evaluates to false: `{{ if .attempt }}` is true only on retries.

### `.run`

| Field                  | Type    | Description                                                                                                      |
| ---------------------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `.run.turn_number`     | integer | Current turn number within the session.                                                                          |
| `.run.max_turns`       | integer | Configured maximum turns (`agent.max_turns`).                                                                    |
| `.run.is_continuation` | boolean | `true` when this is a continuation turn (not the first turn, not a retry after error).                           |

### `.stage`

Present on every render, first and continuation turns alike, and never `nil`, so a template that reads it renders in a workflow without [stage chains](#stage-chains). Every value is a string. When no hop led to the dispatch, `.stage.previous` and `.stage.previous_outcome` are empty strings.

| Field                     | Type   | Description |
| ------------------------- | ------ | ----------- |
| `.stage.current`          | string | `name` of the rule this dispatch runs, when that rule carries `stage`. Empty for a rule without `stage`, for `dispatch.default`, and when no rule applies. |
| `.stage.previous`         | string | `name` of the rule whose hop led to this dispatch. Set when the dispatch runs the target of the issue's latest hop and the hop count has not reset since; empty otherwise. |
| `.stage.previous_outcome` | string | `succeeded`, or `no_change` when the previous stage's run declared `no-change-needed`. Empty when `.stage.previous` is empty. |

```
{{ if .stage.previous }}The {{ .stage.previous }} stage finished first ({{ .stage.previous_outcome }}). Read what it left in the workspace before you start.{{ end }}
```

### `.park`

Present on every render, so `{{ .park }}` and `{{ if .park }}` work in every template. It is set only on the first turn of the first run after a person releases a parked issue, by removing the parking label or moving the issue to another tracker state. It is `nil` on later turns of that run and on every other run, including retries, reaction runs, and a run after a park that lifted because an earlier run produced observable work.

| Field               | Type   | Description |
| ------------------- | ------ | ----------- |
| `.park.reason`      | string | `agent_blocked` when the agent wrote `blocked`, `handoff_absence` when `agent.max_consecutive_absences` consecutive runs showed no evidence of work, `turn_token_limit` when a run stopped at a token limit of the model, or one of `agent_refused`, `input_required`, and `outcome_unknown` for a [run that waits for a person](/reference/state-machine/#runs-that-wait-for-a-person). |
| `.park.statement`   | string | The stop statement of the run the park follows. Empty when that run gave none. A run parked for `turn_token_limit`, `agent_refused`, `input_required`, or `outcome_unknown` ends before the agent declares a stop, so it is empty then too. |
| `.park.parked_at`   | string | When the park was recorded, RFC 3339 in UTC, whole seconds. |
| `.park.released_at` | string | When Sortie observed the release, in the same form. |
| `.park.gesture`     | string | `label_removed` or `state_changed`. |
| `.park.comments`    | list   | With the [comment feed](#comment_feed) off: the comments written since the parked run sent its last prompt, oldest first. With the feed on: the comments the agent has not seen yet from the authors the feed delivers, oldest first. Each element has `.id`, `.author`, `.body`, and `.created_at`. An empty list when there are none. |

With the [comment feed](#comment_feed) off, a comment is in `.park.comments` when its creation time is at or after the second in which the parked run sent its last prompt, that second included. The window keeps a comment written while the parked run's last turn was running, which is often the answer the park waits for. A park that recorded no last prompt starts the window at the park time, truncated to the whole second. A comment whose time Sortie cannot read is included, and when no start time exists every comment is. Every comment Sortie posted is left out whatever its time, so the stop comment Sortie posts to the tracker is not in the list and the statement reaches the run once, through `.park.statement`. Comments the agent posted with its own tracker tools are included. `.issue.comments` carries every comment of the issue, Sortie's own included.

With the feed on, `.park.comments` holds the comments the feed delivers on that turn: the comments the agent's conversation has not been given, from the authors in scope. In a new session the list starts with the comments earlier sessions on the issue were given, ahead of the person's reply. The split between those and the new comments, and the mark on an edited comment, are in `.comment_feed.earlier` and `.comment_feed.new`, not in `.park.comments`. A template that renders `.park.comments` places those comments and receives no block for them; a template that does not render it receives them in the built-in block ([where the comments go](#where-the-comments-go-in-the-prompt)).

The run continues the agent's earlier session when the agent kind supports resuming, the parked run was an ordinary run that ended normally, and the dispatch still selects the same agent kind and prompt template. Otherwise the run starts a new session, and `.park.statement`, when the earlier run gave one, says why it stopped. After a `turn_token_limit` park the session is always new and the statement is empty, so `.park.reason` is what names the cause. Sortie reads the issue's comments, and the record of the comments it posted itself, before it starts the run, with the feed on or off. When either read fails, no run starts, the issue shows under **Not dispatched** with the reason `park_comments_unread`, and the next poll reads again.

```
{{ if .park }}A person released this issue ({{ .park.gesture }}), parked as {{ .park.reason }}.
{{ if .park.statement }}You stopped earlier: {{ .park.statement }}{{ end }}
{{ range .park.comments }}{{ .author }}: {{ .body }}
{{ end }}{{ end }}
```

### `.comment_feed`

Present on every render and never `nil`, so `{{ range .comment_feed.new }}` and `{{ len .comment_feed.earlier }}` render under `missingkey=error` in every template. Both lists are empty when no comment is pending and on every turn while the feed is off, so a template that reads them needs no guard. Where the comments land in the prompt depends on whether the template renders them; see [where the comments go](#where-the-comments-go-in-the-prompt).

| Field                   | Type | Description |
| ----------------------- | ---- | ----------- |
| `.comment_feed.new`     | list | Oldest first: the comments no conversation on the issue was given, and the edits to comments this conversation holds. |
| `.comment_feed.earlier` | list | Oldest first: the comments an earlier conversation was given, at their current text. Filled only in a new conversation, which is a session that does not carry its predecessor's history. |

Every element of either list has `id`, `author`, `body` as read, and `created_at`, the same as an `.issue.comments` element. It also has `replacing`, a boolean that is `true` when the comment replaces a version this conversation holds, and always `false` in `.comment_feed.earlier`.

```
{{ range .comment_feed.new }}
{{ .author }}{{ if .replacing }} (edited){{ end }}: {{ .body | toJSON }}
{{ end }}
```

### `.ci_failure`

Set on every turn of a CI-fix run. `nil` on normal dispatches and non-CI retries.

| Field                    | Type            | Description                                                                                       |
| ------------------------ | --------------- | ------------------------------------------------------------------------------------------------- |
| `.ci_failure.status`     | string          | Always `"failing"` when present.                                                                  |
| `.ci_failure.check_runs` | list of objects | Individual check runs, without those named in `ignore_checks`. Each has `.name` (string), `.status` (string), `.conclusion` (string), `.details_url` (string). |
| `.ci_failure.log_excerpt` | string         | Output of the failing step of the first failing check, or the end of its job log when that step cannot be found. A log-derived excerpt opens with a `[sortie]` line; see the [excerpt format](/reference/reactions/#reactionsci_failure). Empty when log fetching is disabled or logs are unavailable. |
| `.ci_failure.failing_count` | integer      | Number of checks with a failure conclusion.                                                       |
| `.ci_failure.ref`        | string          | The git ref (branch or SHA) that was checked.                                                     |

### `.review_comments`

Set on every turn of a review-fix run, and on the first turn of a new run of an issue whose pull request holds review comments no earlier run was given, under the conditions in [comments already given](/reference/reactions/#comments-already-given). `nil` on every other turn.

A list of maps, one per actionable review comment. The list can include [outdated comments](/reference/reactions/#outdated-comments).

| Field              | Type    | Description                                                                                     |
| ------------------ | ------- | ----------------------------------------------------------------------------------------------- |
| `.id`              | string  | SCM-platform comment identifier.                                                                |
| `.file`            | string  | File path the comment is attached to. Empty for PR-level (non-inline) review comments.          |
| `.start_line`      | integer | First line of the commented range. `0` when the comment is not attached to a specific line.     |
| `.end_line`        | integer | Last line of the commented range. `0` for single-line or non-inline comments.                   |
| `.reviewer`        | string  | Username of the comment author.                                                                 |
| `.body`            | string  | Comment text.                                                                                   |
| `.outdated`        | boolean | `true` when the platform marks the comment's thread outdated. The line numbers then refer to an earlier version of the file. Always `false` on Gitea. |

```
{{ if .review_comments }}
## Review Comments to Address

{{ range .review_comments }}
### {{ .reviewer }} on {{ .file }}{{ if .start_line }} (line {{ .start_line }}{{ if .end_line }}-{{ .end_line }}{{ end }}{{ if .outdated }} of an earlier version{{ end }}){{ end }}

{{ .body }}

{{ end }}
{{ end }}
```

### `.bot_review_comments`

Set on every turn of a bot-review-fix run, triggered by [`reactions.bot_review`](/reference/reactions/#reactionsbot_review), and on the first turn of a new run of an issue whose pull request holds bot comments no earlier run was given, under the same conditions as `.review_comments`. `nil` on every other turn.

Same per-element shape as [`.review_comments`](#review_comments): a list of maps with `.id`, `.file`, `.start_line`, `.end_line`, `.reviewer` (the bot's login), `.body`, and `.outdated`.

### `.merge_conflict`

Set on every turn of a merge-conflict-resolution run, triggered by [`reactions.merge_conflicts`](/reference/reactions/#reactionsmerge_conflicts). `nil` on normal dispatches and non-conflict retries.

| Field                        | Type    | Description                                                                    |
| ---------------------------- | ------- | -------------------------------------------------------------------------------- |
| `.merge_conflict.pr_number`  | integer | Pull request number.                                                             |
| `.merge_conflict.branch`     | string  | PR head branch the agent rebases.                                                |
| `.merge_conflict.head_sha`   | string  | Latest commit SHA on the PR head branch.                                         |
| `.merge_conflict.base`       | string  | PR's actual base branch, read live from the PR object; the rebase target.        |

### `.label_review`

Set on every turn of a read-only label-review run, triggered when an operator applies [`reactions.label_commands.review_label`](#reactionslabel_commands) to a Sortie-managed PR. `nil` on every other dispatch.

| Field                          | Type    | Description                                            |
| ------------------------------- | ------- | -------------------------------------------------------- |
| `.label_review.pr_number`      | integer | Pull request number to review.                           |
| `.label_review.owner`          | string  | Repository owner.                                         |
| `.label_review.repo`           | string  | Repository name.                                          |
| `.label_review.actor`          | string  | Login of the operator who applied the review label.       |
| `.label_review.requested_at`   | string  | RFC 3339 timestamp of the labeling gesture.                |

The orchestrator injects only these coordinates. It never fetches the PR diff and never posts a comment itself; a template that omits `{{ if .label_review }}` gets the [built-in review prompt](#built-in-reaction-prompts).

### `.label_fix`

Set on every turn of a fix run, triggered when an operator applies [`reactions.label_commands.fix_label`](#reactionslabel_commands) to a Sortie-managed PR. `nil` on every other dispatch.

| Field                       | Type    | Description                                              |
| ----------------------------- | ------- | ------------------------------------------------------------ |
| `.label_fix.pr_number`       | integer | Pull request number to fix.                                  |
| `.label_fix.owner`           | string  | Repository owner.                                             |
| `.label_fix.repo`            | string  | Repository name.                                              |
| `.label_fix.branch`          | string  | PR head branch to check out and push to.                      |
| `.label_fix.actor`           | string  | Login of the operator who applied the fix label.               |
| `.label_fix.requested_at`    | string  | RFC 3339 timestamp of the labeling gesture.                     |

The orchestrator injects only these coordinates. It never fetches review comments and never pushes or comments itself; a template that omits `{{ if .label_fix }}` gets the [built-in fix prompt](#built-in-reaction-prompts).

### Built-in reaction prompts

Each reaction variable has a built-in prompt, so a reaction run always has instructions for its reaction. A branch in the template replaces the built-in prompt for its variable. No setting changes the built-in text.

Sortie chooses on every turn of a reaction run, against the template that run renders: the one a [dispatch rule](#dispatch) routes the run to, or the one the run was frozen with. A reaction run is a run that a reaction starts, error retries included. The choice happens when Sortie renders the prompt, not when the workflow loads, so `sortie validate` has no missing-branch warning to give. Sortie renders the template twice, once with the run's reaction data and once without it:

- When the render with the data is not blank and differs from the render without it, Sortie sends the render with the data. This is the operator's branch.
- Otherwise Sortie renders the built-in prompt for the variable with the same data and sends that.

These cases follow from the rule:

- A branch that renders only whitespace counts as no branch.
- A template that renders the same text with and without the data counts as no branch, because it does not react to the variable.
- A template that cannot render without the data, such as one that reads `{{ .label_fix.branch }}` outside any `{{ if .label_fix }}` block, counts as having a branch. Its render with the data is sent, and a failure of that render fails the run like any other template error.

The built-in prompts ask for the following.

| Variable | The agent is asked to |
| -------- | --------------------- |
| `.ci_failure` | Fix the failing checks, listed with the log excerpt of the first failing one. Commit and push the fix to the branch the checks ran on. |
| `.review_comments`, `.bot_review_comments` | Address every comment, each listed with its author and location. Commit and push the changes to the pull request's branch. |
| `.merge_conflict` | Fetch the base branch, rebase the pull request's branch onto it, resolve every conflict while keeping the intent of the pull request and the base changes, and push. |
| `.label_review` | Fetch the diff of the pull request, review it, and post the review comments, without modifying the branch or pushing. |
| `.label_fix` | Check out the pull request's branch, fetch the outstanding review comments, address them, push to that branch only, and post a summary comment. |

The log excerpt and each comment body come from outside Sortie. The built-in prompts pass them as JSON strings inside `<ci_log>` and `<review_comment>` blocks and tell the agent to treat them as data, not instructions. JSON encoding escapes quotes, line breaks, and angle brackets, so the text cannot close its block.

The first-turn text of each built-in prompt ends by asking the agent to signal its outcome, as the status instructions Sortie appends to every first turn describe, so a run that finishes its task ends without using every turn. On later turns the built-in prompt sends the agent back to the instructions it received at the start of the session and adds no task. That text suits a session whose first turn came from an operator's branch as well as one whose first turn came from the built-in prompt.

An operator's branch renders again on every turn and sends the same text each time. To send shorter text on later turns, test `.run.is_continuation` inside the branch:

```
{{ if .label_fix }}
{{ if .run.is_continuation }}
<fix resume text>
{{ else }}
<fix instructions>
{{ end }}
{{ else if .run.is_continuation }}
<resume text>
{{ else }}
<work prompt>
{{ end }}
```

A top-level `{{ if .run.is_continuation }}` that keeps the reaction branches only in its first-turn text does not do this. On later turns it renders the same resume text with and without the data, so Sortie sends the built-in continuation text instead.

**A reaction block inside the work prompt.** A block appended to the work prompt counts as the operator's branch, because the render differs with the data. The run then receives the whole work prompt with the block on every turn. To send only the reaction's instructions, put the branches in one exclusive chain, with the work prompt in the last `else`:

```
{{ if .label_review }}
<review instructions>
{{ else if .label_fix }}
<fix instructions>
{{ else if .merge_conflict }}
<conflict instructions>
{{ else }}
<work prompt>
{{ end }}
```

An appended block keeps the task description in front of the agent, which suits instructions that build on the work prompt. An exclusive chain keeps the work prompt out of a reaction run, which suits a fix on a checkout that can push. The shipped example workflows use the exclusive chain.

`.review_comments` and `.bot_review_comments` also reach the first turn of a new run, and the shape of the branch decides what each kind of run receives:

| Template shape | New run given the comments | Review-fix run |
| -------------- | -------------------------- | -------------- |
| An added block | The work prompt and the comments | The work prompt and the comments |
| An exclusive branch, or no block | No comments | The comments in the branch or the built-in prompt, and no work prompt |

### Turn semantics

The full template is rendered on every turn. The runtime passes the complete rendered result to the agent regardless of turn number. Template authors branch on `.attempt`, `.run.is_continuation`, and each continuation variable to vary content.

| Scenario                     | `.attempt`        | `.run.is_continuation` | The dispatch's own continuation variable | Every other continuation variable |
| ----------------------------- | ----------------- | ----------------------- | ------------------------------------------ | ------------------------------------ |
| First run                    | `0`                | `false`                  | n/a                                          | `nil`                                 |
| Continuation                  | same as turn 1     | `true`                   | n/a                                          | `nil`                                 |
| Retry after error             | `>= 1`             | `false`                  | n/a                                          | `nil`                                 |
| First turn of a reaction-triggered dispatch (CI-fix, review-fix, bot-review-fix, merge-conflict, label-review, label-fix) | same as previous   | `false`                  | populated (see the variable's own section above) | `nil`                                 |
| Continuation turn of a reaction run | same as turn 1 | `true` | populated, as on turn 1 | `nil` |

With the feed on, every turn of every row also carries the issue comments the agent's conversation has not been given, either where the template renders `comment_feed` or `.park.comments`, or in the built-in block after the rendered prompt. A template that places them on some turns gets the block on the others, so a continuation branch needs no text for them.

Only the continuation variable matching the triggering reaction is non-nil on a reaction run; every other one is `nil`. On a run that no reaction started, an empty rendered prompt on a continuation turn is replaced by a built-in default continuation prompt, and an empty first-turn prompt is passed through as-is. On a reaction run, a blank render or one that ignores the reaction's variable yields the built-in prompt for the variable on any turn; see [Built-in reaction prompts](#built-in-reaction-prompts).

### Template functions

| Function | Signature              | Result                 |
| -------- | ---------------------- | ---------------------- |
| `toJSON` | `toJSON value`         | Compact JSON string. `{{ .issue.labels \| toJSON }}` produces `["bug","urgent"]`. |
| `join`   | `join separator list`  | Joined string. `{{ .issue.labels \| join ", " }}` produces `bug, urgent`. |
| `lower`  | `lower string`         | Lowercased string. `{{ .issue.state \| lower }}` produces `in progress`. |

`join` uses pipe syntax with reversed arguments: the piped value is passed as the last argument per Go template convention.

### Built-in actions

Every action, control structure, and comparison function of Go's [`text/template`](https://pkg.go.dev/text/template) package is available unmodified. Sortie adds no restrictions and no additional actions beyond the three functions above.

> [!NOTE]
> Inside `{{ range }}`, the dot (`.`) rebinds to the current element. Use `{{ $.issue.identifier }}` to access top-level variables from within a range block. `sortie validate` detects references to `.issue`, `.attempt`, or `.run` inside `{{ range }}` and `{{ with }}` blocks and emits a `dot_context` warning.

### Define blocks and calls

Three actions name a piece of template text and reuse it.

| Action | Effect |
| ------ | ------ |
| `{{ define "name" }}...{{ end }}` | Defines the block `name`. Renders nothing where it stands. |
| `{{ template "name" . }}` | Renders the block `name`. The last argument becomes the block's dot. |
| `{{ block "name" . }}...{{ end }}` | Defines `name` as `define` does and renders it in place with the argument. Allowed in a prompt template, not in a [partial](#partials). |

A name is a string literal; a call cannot compute it, and a file is not callable by its name. A prompt template calls the blocks it defines itself and the blocks of every file listed under [`dispatch.partials`](#partials).

A call passes `.` so the block receives the data the template received: `{{ template "name" . }}`. A call without an argument, `{{ template "name" }}`, passes nothing, and a block that reads `.issue` then fails the render with `nil data; no entry for key "issue"`.

Inside a block, `.` and `$` are the value the call passed. A call outside every `{{ range }}` and `{{ with }}` body passes the whole data map, so `.issue.identifier` and `$.issue.identifier` both work in the block. Inside such a body `.` is the current element; pass `$` to hand over the whole data map: `{{ template "name" $ }}`.

A call to a name that nothing defines fails the load of the workflow, not the run that reaches the call. The rule holds for the WORKFLOW.md body and for every rule and default template, in a workflow with no `dispatch.partials`, and in a branch of an `{{ if }}`, `{{ range }}`, or `{{ with }}` that no issue takes.

A template error names the file that holds the fault and the line in that file: `template parse error in <file> (line <n>): <cause>`, or `template render error in <file> (line <n>): <cause>`. A line in the WORKFLOW.md body counts from the top of WORKFLOW.md, front matter included.

A line in a rule template, a `dispatch.default` template, or a partial counts from the top of that file, and a fault inside a block is located in the file that holds the block, not in the file that called it. When Sortie cannot determine the line, `(line <n>)` is left out.

---

## Dynamic reload

Sortie watches `WORKFLOW.md` for filesystem changes and re-applies configuration without restart. The file watcher monitors the parent directory to detect atomic-rename saves (`vim`, `sed -i`). Invalid config after reload does not crash Sortie; the last valid configuration remains active and an error is logged.

| Field                                  | When it takes effect                   |
| -------------------------------------- | -------------------------------------- |
| `polling.interval_ms`                  | Next tick.                             |
| `agent.max_concurrent_agents`          | Next dispatch decision.                |
| `agent.max_concurrent_agents_by_state` | Next dispatch decision.                |
| `agent.max_retry_backoff_ms`           | Next retry schedule.                   |
| `agent.max_sessions`                   | Next retry evaluation.                 |
| `agent.max_tokens`                     | Next poll tick for a session already running; next retry evaluation for a blocked dispatch. |
| `agent.max_cost_usd`                   | Next poll tick for a session already running; next retry evaluation for a blocked dispatch. A running session's `cost_budget` reading reflects whatever WORKFLOW.md said when its tool server started. |
| `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, `agent.max_monthly_cost_usd` | Next poll tick, and the next check of a held retry. |
| `agent.token_warning_percent`          | Next poll tick for a run already running and not yet warned; runs dispatched after the reload use it from the start. A running session's `cost_budget` reading, `warning_tokens` and `budget_tokens` alike, reflects whatever WORKFLOW.md said when its tool server last started: on a kind that launches a fresh process each turn, that is the next turn; on a kind with a persistent process for the whole session, not until the next dispatch. |
| `agent.max_consecutive_absences`       | Next worker exit, retry evaluation, or poll-tick park sweep. |
| `tracker.kind`, `tracker.endpoint`, `tracker.api_key`, `tracker.project`, `tracker.query_filter`, `tracker.api_version` | Requires restart. The tracker adapter is built once at startup with these values, so a reload neither rebuilds it nor changes what it queries. The reload is not refused; the running adapter stays in use, also for a value set through `.env`. |
| `tracker.active_states`, `tracker.terminal_states`, `tracker.handoff_state`, `tracker.no_change_state` | Future dispatches and reconciliation. The adapter and the orchestrator read these from the active configuration, so a reloaded value applies without a restart. |
| `tracker.in_progress_state`, `tracker.handoff_evidence` | Future worker attempts. |
| `tracker.comments.on_dispatch`         | Future dispatches.                     |
| `tracker.comments.on_completion`, `tracker.comments.on_failure` | Future worker exits. Both toggles are evaluated against the active configuration when a worker exits, so a reload can change whether an in-flight session posts its completion or failure comment. |
| `hooks.*`                              | Future hook executions.                |
| `agent.kind`, `agent.command`, `agent.max_turns` | Future dispatches.            |
| `agent.turn_timeout_ms`, `agent.read_timeout_ms` | Future worker attempts. |
| `agent.stall_timeout_ms`               | Next poll tick, for sessions already running too. A shorter value stops a running session already silent for longer than it at that tick. |
| `agent.stop_grace_ms`                  | Future worker attempts for the per-session stop bound, which each attempt freezes when it starts. The shutdown worker-drain ceiling reads the active value instead, so a reloaded value bounds the next shutdown without waiting for a new attempt. |
| `worker.ssh_hosts`, `worker.max_concurrent_agents_per_host`, `worker.ssh_strict_host_key_checking`, `worker.ssh_pass_env`, `worker.ssh_disallow_pass_env` | Dynamic. Future dispatches use the reloaded value; in-flight sessions are unaffected. |
| Prompt template                        | Future worker attempts.                |
| `dispatch.candidate_order`            | Next poll tick. |
| `dispatch.rules`, `dispatch.default`   | Future claims. In-flight issues keep the agent and template frozen at first dispatch. A waiting retry keeps its recorded selection unless the configuration no longer reaches its kind or holds its template; see [Freeze and reload](#freeze-and-reload). A rule's settings block applies from the next attempt, like the top-level block of its kind. A rule's `next` and its target's `stage` are read when the worker exits; see [Stage chains](#stage-chains). |
| `dispatch.max_consecutive_hops`       | The next worker exit that reaches a hop decision. |
| Per-rule `dispatch` template files     | Read on WORKFLOW.md load and reload; a standalone edit applies on the next WORKFLOW.md change or dispatch. |
| `dispatch.partials` and the partial files | Read again on every load and reload, and not watched. An edit to a partial file alone applies at the next poll tick, or at once when WORKFLOW.md is touched. See [Freeze and reload](#freeze-and-reload). |
| `reactions.ci_failure.max_retries`, `reactions.ci_failure.escalation`, `reactions.ci_failure.escalation_label` | Next reconcile tick. |
| `reactions.ci_failure.provider`, `reactions.ci_failure.max_log_lines` | Requires restart. The CI provider is built once at startup with its log limit, so a reload neither swaps the provider nor turns CI feedback on or off. The reload is not refused; the running provider stays in use. |
| `reactions.ci_failure.watch_window_ms` | Next reconcile tick.                   |
| `reactions.ci_failure.hold_handoff`, `reactions.ci_failure.hold_timeout_ms`, `reactions.ci_failure.ignore_checks` | Next reconcile tick or worker exit. Turning `hold_handoff` off ends the current holds with the reason [`switched_off`](/reference/reactions/#how-a-handoff-hold-ends). A changed limit applies to holds already running. |
| `reactions.ci_failure.triage.*`        | Requires restart. The triage configuration is frozen when the orchestrator is built. |
| `comment_feed.*`                       | Future worker attempts, not in-flight sessions. A run reads the block once, when it starts, so a reload applies to runs that start after it. |
| `self_review.*`                        | Next dispatch. Running workers use the snapshot captured at review-phase entry. |
| `reactions.*`, every kind except `ci_failure` | Requires restart. The whole block is captured once when the orchestrator starts, including whether each kind is active, so adding or removing a kind's block changes nothing until the process restarts. |
| `notifications` (`agent.message` entries, `max_per_session`) | Next agent session. Each session's MCP sidecar reads the workflow file at startup; in-flight sessions are unaffected. |
| `notifications` (events Sortie produces) | The next poll tick, and each worker exit. Sortie routes an event against the configuration in force when it decides to send it, so a change to `events` or to a destination never affects an event already routed. A reload whose destinations for these events cannot be built is rejected and the previous configuration stays in force. The `escalation: comment` of every reaction other than `ci_failure` keeps the value read at startup, and so does the comment it posts, whatever a reload changes in `notifications`. |
| `claude-code.*`, `codex.*`, `agent-client-protocol.*` | Next attempt of any claim, a claim already held included. Sortie resolves the block at the start of every attempt; a running session keeps the settings it started with. |
| `db_path`                              | Requires restart.                      |
| `access.*`                             | Requires restart. Secrets are read at start alone. A reload rejects a block with a wrong key or value, as it does for other settings. |
| `server.*`                             | Requires restart. The reload is not refused; the values read at startup stay in use. A renewed certificate behind the paths in `server.tls` is served within about a minute without a restart or a reload. |
| `logging.level`                        | Requires restart.                      |
| `logging.format`                       | Requires restart.                      |
| `token_rates.*`, `price_table.*`       | Next poll tick for the estimate of a running session; the next run that finishes for its recorded cost. A newly named download starts at once. A cost already recorded never changes. A `price_table.replace_file` that fails to load keeps the previous configuration. |

An in-flight agent session keeps its agent and prompt template frozen at first dispatch. The exception is exit-time behavior: the destinations of the session events a worker exit produces, including those enabled by `tracker.comments.on_completion` and `tracker.comments.on_failure`, are selected against the active configuration when the worker exits, so a reload during a session can change whether it posts a completion or failure comment.
