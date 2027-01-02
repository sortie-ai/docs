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

A value that breaks a rule in this table fails the load: Sortie does not start, and [`sortie validate`](/reference/cli/#validate) reports the error. A reload that breaks one keeps the previous configuration. State names are compared without regard to letter case.

| Field | Rule |
| --- | --- |
| `active_states`, `terminal_states` | At least one of the two lists is non-empty. No entry is empty or only white space. |
| `terminal_states` | Non-empty on `github`, `gitea`, and `gitlab`, where a closed issue reads as the first entry. |
| `handoff_state` | Not in `active_states`, where the issue would be dispatched again at once. Not in `terminal_states`, because a handoff is not a terminal outcome. |
| `no_change_state` | Equal to `handoff_state` or a member of `terminal_states`. Requires `handoff_state`, because a run with no handoff path performs no transition. |
| `in_progress_state` | In `active_states`; otherwise reconciliation would cancel the worker right after the transition. Not in `terminal_states`, and not equal to `handoff_state`. |
| `handoff_evidence` | `observed`, `strict`, or `off`. |

An empty `active_states` beside a non-empty `terminal_states` is valid. Sortie then dispatches nothing, and `sortie validate` warns with `tracker.active_states.empty`.

When an issue is already in `in_progress_state` at dispatch, Sortie makes no transition call and logs the skip at debug level. When the transition fails, the worker logs a warning and goes on to prepare the workspace.

Jira requires write permission on the API token for a transition to `handoff_state` or `in_progress_state`: the scope `write:jira-work` (classic) or `write:issue:jira` (granular).

#### Workspace cleanup for terminal issues

When Sortie removes the workspace of an issue that reached a terminal state depends on what is running:

- **A worker runs on the issue.** The poll tick that reads the terminal state stops the worker, and Sortie removes the workspace after the worker has exited.
- **No worker runs on it.** A periodic sweep removes the workspace. The sweep runs every 60 poll cycles, so within about 30 minutes at the default `polling.interval_ms` of 30 seconds, and within about 60 minutes at 60 seconds. It skips a [protected workspace](#protected-workspaces).
- **Sortie starts.** It asks the tracker for the state of each workspace directory it finds and removes those whose issue is terminal. When the directory listing or the tracker read fails, it removes nothing on that pass.

After its terminal check, the periodic sweep also applies [age-based retention](#age-based-retention) when that is enabled. The pass at startup does not.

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
| `retention_days` | integer | `0`                               | Days without recorded activity after which the periodic sweep removes a workspace. It also limits how long a [pull request fix can wait](/reference/reactions/#held-fix-reactions) while its issue is on hold. `0` disables both. |

`~` expands to the user's home directory. All `$VAR` and `${VAR}` references are expanded at any position. Issue identifiers are sanitized to `[A-Za-z0-9._-]` for subdirectory names; other characters become `_`.

### Age-based retention

`retention_days` limits how long a workspace stays on disk when its issue never reaches a terminal state. The [periodic sweep](#workspace-cleanup-for-terminal-issues) applies it to every workspace directory under `root` that is not [protected](#protected-workspaces). That includes the workspace of an issue that is:

- parked in the handoff state with nothing to move it on;
- in a state the configuration does not name;
- left in an active state after a permanent failure;
- deleted from the tracker, which then reports no state for it.

| Value | Effect |
| --- | --- |
| `0` | No age limit. |
| `30` or more | Limit in days. Every other duration in the file is in milliseconds. |
| `1` to `29` | Refused, not rounded: `config: workspace.retention_days: must be 0 to disable or at least 30 days` |
| Negative | Refused: `config: workspace.retention_days: must not be negative` |

A refused value fails the load, and `sortie validate` reports it offline as an error.

#### Workspace age

Age counts from the later of two recorded times:

- the latest run completion recorded for the workspace's issue identifier;
- `pushed_at` in the workspace's `.sortie/scm.json`.

The sweep removes a workspace when that time is older than the limit. The modification time of the directory does not count.

A workspace with neither time is kept. Examples are a run that never completed, and a directory that an operator, a hook, or another program created.

#### Protected workspaces

The sweep never removes these workspaces, whatever their age or size:

- The issue has a running session or a waiting retry.
- Sortie still watches the issue's pull request for a `ci_failure`, `review_comments`, `bot_review`, `auto_merge`, or `merge_conflicts` [reaction](/reference/reactions/). The protection lasts for the reaction's `watch_window_ms`, by default 24 hours for `ci_failure` and 30 minutes for the others. During a standing escalation, it lasts until the escalation ends.

`merge_completion` and `label_commands` protect no workspace, not even during an escalation. For where each window is counted from and what extends it, see [retry budgets](/reference/reactions/#retry-budgets).

#### Effects of a removal

Before it removes a workspace, the sweep runs the [`before_remove` hook](/guides/setup-workspace-hooks/). It writes nothing to the tracker or the source-control host and changes no reaction.

Workspaces with activity inside the limit stay until their issue reaches a terminal state, so the disk has to hold all of them.

A changed `retention_days` applies without a restart, from the next sweep. A [held fix reaction](/reference/reactions/#held-fix-reactions), which stops watching its pull request once it has been held for longer than this many days, uses the new value at its next check.

> [!WARNING]
> Removal by `retention_days` cannot be undone. It deletes the source checkout, any uncommitted work, and `.sortie/scm.json`. Without a handoff hold or a standing escalation, that file is the only lasting record of the pull request's number, repository, and branch. A workspace kept aside for inspection is removed too once it passes the limit.

> [!WARNING]
> After `workspace.root` changes and Sortie restarts, the workspaces under the old root stay on disk. Cleanup scans only the configured root, so the old directories have to be removed by hand.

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

Coding agent adapter, concurrency limits, budgets, timeouts, and retry delays. Settings that belong to one adapter go in its [pass-through block](#adapter-pass-through-configuration).

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | string | `claude-code` | Agent adapter. See [`agent.kind`](#agentkind). |
| `command` | string or list of strings | the kind's default command | Command that launches the agent. See [`agent.command`](#agentcommand). |
| `max_turns` | integer | `20` | Most turns in one worker session. Sortie reads the issue's tracker state again after each turn. |
| `max_sessions` | integer | `0` (unlimited) | Most completed sessions per issue. See [`agent.max_sessions`](#agentmax_sessions). |
| `max_tokens` | integer | `0` (unlimited) | Most tokens per issue, without prompt-cache reads. See [`agent.max_tokens`](#agentmax_tokens). |
| `max_cost_usd` | number | `0` (unlimited) | Highest estimated cost per issue, in US dollars. See [`agent.max_cost_usd`](#agentmax_cost_usd). |
| `max_daily_cost_usd` | number | `0` (no ceiling) | Highest estimated cost of all issues per UTC day, in US dollars. See [instance spend ceilings](#instance-spend-ceilings). |
| `max_weekly_cost_usd` | number | `0` (no ceiling) | The same per UTC week. |
| `max_monthly_cost_usd` | number | `0` (no ceiling) | The same per UTC month. |
| `token_warning_percent` | integer | `0` (off) | Percentage of `max_tokens` at which Sortie warns. See [`agent.token_warning_percent`](#agenttoken_warning_percent). |
| `max_consecutive_absences` | integer | `3` | Runs in a row without evidence of work before the issue is parked. A run with evidence resets the count. Must be `1` or more; `0` is not unlimited here. |
| `max_concurrent_agents` | integer | `10` | Most agents running at once, across all issues. |
| `max_concurrent_agents_by_state` | map | `{}` | Most agents running at once per tracker state. See [per-state limits](#per-state-limits). |
| `turn_timeout_ms` | integer | `3600000` (1h) | Longest time for one agent turn. See [`agent.turn_timeout_ms`](#agentturn_timeout_ms). |
| `read_timeout_ms` | integer | `5000` (5s) | Timeout for startup and synchronous operations. The wait for the `initialize` response of `agent-client-protocol` is at least 60 seconds. |
| `stall_timeout_ms` | integer | `300000` (5m) | Longest silence of a running session. See [`agent.stall_timeout_ms`](#agentstall_timeout_ms). |
| `stop_grace_ms` | integer | `5000` (5s) | Time an agent gets to exit before it is killed. See [`agent.stop_grace_ms`](#agentstop_grace_ms). |
| `max_retry_backoff_ms` | integer | `300000` (5m) | Longest exponential backoff delay before a retry. A usage limit that reports its reset time is waited out past this cap, for at most 7 days. |

For `max_turns`, `max_concurrent_agents`, `read_timeout_ms`, and `max_retry_backoff_ms`, `0` selects the default.

Every key except `max_concurrent_agents_by_state` has an [environment override](/reference/environment/#configuration-overrides), named `SORTIE_AGENT_` and the key in upper case, such as `SORTIE_AGENT_MAX_COST_USD`. When a changed value takes effect is listed under [dynamic reload](#dynamic-reload-1).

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

### `agent.kind`

| Kind | Runs | Default command |
| --- | --- | --- |
| `claude-code` | Claude Code | `claude` |
| `codex` | Codex | `codex app-server` |
| `agent-client-protocol` | Any runtime that speaks the [Agent Client Protocol](/reference/adapter-agent-client-protocol/), named by `command` | None; `command` is required |
| `mock` | A simulated session for local testing, with no process | Not applicable |

With any other name, Sortie does not start and `sortie validate` reports an error. When a reload brings in such a name, every poll logs `dispatch preflight failed` and Sortie dispatches nothing until the name is corrected. In a `dispatch` rule or `dispatch.default`, such a name fails the load.

### `agent.command`

The command launches the default kind: `dispatch.default.agent` when set, otherwise `agent.kind`. Any other kind that a [`dispatch` rule](#dispatch) selects launches its own default command and never reads this key. A kind that starts no local process, such as `mock`, ignores it.

For `agent-client-protocol`, the command includes the flag or subcommand that puts the runtime into protocol mode, such as `acp` in `opencode acp`.

| Form | Local launch | Launch over SSH ([`worker.ssh_hosts`](#worker)) |
| --- | --- | --- |
| String | Split on white space and run without a shell. Shell syntax, `~`, and `$VAR` are not interpreted. | Reaches the remote shell whole, and that shell interprets any syntax in it. |
| List | The first element is the program and each later one is an argument. Nothing is split or expanded. | Each element reaches the remote shell as one word. |

A program path or an argument that contains a space needs the list form. A list must not be empty, and each element must be a non-empty string. Over SSH, a string that ends in `&` cuts the agent off from Sortie's input, and the session cannot work. `SORTIE_AGENT_COMMAND` sets the string form and replaces a list written in the file.

### Per-issue budgets

`max_sessions`, `max_tokens`, and `max_cost_usd` are independent budgets of one issue, and the first one reached applies. Each must be `0` or more.

- **Next run.** Sortie does not dispatch an issue that has reached a budget. The hold ends on the next poll tick after the setting is raised above what the issue has used, or is removed.
- **Running session.** `max_tokens` and `max_cost_usd` also stop a running session, as soon as a usage figure brings the issue to the budget. The run is recorded with the status `budget_stopped` and counted in `sortie_runs_stopped_by_budget_total` with the reason `token_budget` or `money_budget`.
- **Hold reason.** The reasons are `money_budget`, `token_budget`, and `session_budget`. When an issue has reached several budgets, the first of these in that order is recorded.
- **Failed read of run history.** The unread budget does not hold a retry, and Sortie logs a warning. A poll tick keeps the issues already held for that budget. A running session goes on unless its own usage alone has reached the budget.

Reaching a budget sends one `budget.held` event. It names the budget, the usage, the setting that raises it, and the number of sessions stopped in flight, if any. By default the event becomes a comment on the issue; once a [`tracker_comment` entry](#the-tracker_comment-destination) exists, that entry has to list `budget.held`. For an issue under a [handoff hold](/reference/reactions/#handoff-hold), Sortie sends no such event to any destination.

An agent can read its remaining budget with the [`cost_budget` tool](/reference/agent-extensions/#cost_budget). To choose values, see [how to control agent costs](/guides/control-costs/).

#### `agent.max_sessions`

Every completed session of the issue counts. So does a failed CI check for which Sortie queues a fix, which affects [how far to raise the setting](/reference/reactions/#failing-checks-and-agentmax_sessions) for a waiting fix.

A run that a provider usage limit refused does not count when all of these hold:

- The provider reported a reset time in the future.
- The run produced no output tokens.
- No turn made a model request that lacks a token figure.
- The run has a token figure, or its runtime is known to show every model request. OpenCode is such a runtime while Sortie has its [session titles off](/reference/adapter-agent-client-protocol/#token-accounting).

#### `agent.max_tokens`

The count is the sum over the issue's completed sessions plus the running one. Each session contributes `total_tokens` less `cache_read_tokens`, and never less than zero. Cache writes count. The dashboard, the JSON API, and the `cost_budget` tool report the same number. A counter that includes prompt-cache reads, as an agent's own may, shows a higher one.

The rule is the same for every agent kind, so a kind that reports no cache reads counts its full `total_tokens`. A run that reported no token usage adds nothing. While the count is below the budget, Sortie then dispatches the issue and warns that the count is incomplete.

#### `agent.max_cost_usd`

The figure is the cost recorded with each finished run of the issue plus the live estimate of the running session. Only the live estimate follows the rates in force; a finished run keeps its recorded cost. Prices come from [`token_rates`](#token_rates) and [`price_table`](#price_table). The figure counts prompt-cache reads, and it can differ from the provider's bill and from a cost the runtime reports.

The value is a finite number, and may be quoted.

**Overshoot.** A session stops at the first usage figure after the spend. The issue can therefore pass the limit by about one model request for a kind with `incremental` [usage reporting](#usage-reporting-by-agent-kind), and by a whole turn for a kind with `turn_end`.

**Incomplete cost.** The figure is a lower bound when a run's usage was not fully reported, or when its model or a token class it spent has no [price](#price_table). The limit counts only what was priced. While that is below the limit, Sortie dispatches and logs `money budget cannot be fully evaluated, allowing dispatch`. A comment about a reached budget shows such a cost as `at least` the amount, or as `unknown` when nothing was priced.

**Stop message.** The error stored for a stopped run reads `money ceiling reached: used $12.40 of $10.00`. Sortie displays it as `Sortie stopped the run because the issue's estimated cost, $12.40, reached its limit of $10.00.`

`sortie validate` reports two cases in which the limit cannot work as intended. Neither blocks dispatch, and the running service does not log these checks. It logs the message under **Incomplete cost** once a finished run of an issue has no full cost:

- `agent.max_cost_usd.no_usage_reporting`: sessions of the agent kind report no token usage, so they never reach the limit.
- `agent.max_cost_usd.no_rate_source`: no price source is configured, so no rate prices a new run. Costs already recorded still count and can hold an issue.

### Instance spend ceilings

`max_daily_cost_usd`, `max_weekly_cost_usd`, and `max_monthly_cost_usd` limit the estimated cost of all issues together within a UTC window. Each value is a finite number of `0` or more, and may be quoted.

| Setting | Window | Hold reason |
| --- | --- | --- |
| `max_daily_cost_usd` | Calendar day, from 00:00 UTC | `daily_spend_ceiling` |
| `max_weekly_cost_usd` | Monday 00:00 UTC to the next Monday 00:00 UTC, across month and year boundaries | `weekly_spend_ceiling` |
| `max_monthly_cost_usd` | Calendar month, from 00:00 UTC on the first | `monthly_spend_ceiling` |

The spend of a window is the recorded cost of every run that ended in it plus the live estimates of the sessions running now. A run that starts on Sunday and ends after midnight counts in the new week. The estimate follows the same rules as [`agent.max_cost_usd`](#agentmax_cost_usd).

#### While a ceiling is reached

Any one ceiling whose spend is at or above its value holds the whole instance:

- No new session starts. Each candidate that could otherwise start increments `sortie_candidate_holds_total` with the hold reason.
- Running sessions are not stopped, so the spend can pass the ceiling by what they use.
- A retry, continuation, or pull request reaction that comes due is kept with its attempt number and error, and checked again after `polling.interval_ms`. Under `--once`, Sortie drops its claim on the issue instead.
- Nothing counts against the [budgets of an issue](#per-issue-budgets).

Each reached window ends its hold when the window ends, or when its own ceiling is raised above the spend or removed. Dispatch resumes on the first poll tick or retry check after every reached window has cleared. While several hold, the recorded reason is that of the window that resets last, and on a tie that of the longer window.

The hold is visible as one `spend_ceiling_reached` attention item per window, in the **Budget** card of the **Usage** section on the dashboard's **Overview**, and in `spend_ceiling` of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state).

#### Spend that cannot be read or priced

- **Incomplete cost.** A run that is not fully priced or reported makes the spend a lower bound. While that is below the ceiling, Sortie dispatches and logs `spend ceiling cannot be fully evaluated, allowing dispatch` once per window.
- **Failed read of run history.** Sortie keeps the last result of the same window and logs `spend ceiling check failed, keeping the last result`. Without an earlier result, the window does not hold.
- **Warnings.** `sortie validate` reports `agent.<setting>.no_usage_reporting` for a kind whose spend the ceiling cannot count, and `agent.<setting>.no_rate_source` when no price source is configured. Here `<setting>` is the name of the ceiling, such as `max_daily_cost_usd`. Neither blocks dispatch.

### `agent.token_warning_percent`

A value from `1` to `99` sets a warning threshold at that percentage of `max_tokens`, rounded up to a whole token. `0` turns the warning off, and any other value fails the load. The setting does not apply to `max_cost_usd`.

Sortie compares the threshold with the [`agent.max_tokens`](#agentmax_tokens) count when it dispatches a run and at each usage figure after that. When the count reaches the threshold, Sortie logs one warning for the run, and `warning_reached` in the `cost_budget` tool becomes `true`. The agent can then finish or hand off before the budget stops it.

While `max_tokens` is `0`, the setting has no effect: `cost_budget` omits `warning_tokens` and `warning_reached`, and `sortie validate` warns with `ineffective_setting`.

### Per-state limits

The keys of `max_concurrent_agents_by_state` are state names in any letter case. An entry that is not a positive number is ignored; Sortie logs nothing, but `sortie validate` warns with `type_mismatch`. A number too large or too small to be stored as an integer fails the load.

### `agent.turn_timeout_ms`

When the time is up, Sortie cancels the turn and the attempt fails as `turn_timeout`. A turn that completed or failed by itself keeps its own outcome, even if it finished after the deadline. The value must be positive, so this timeout cannot be turned off.

### `agent.stall_timeout_ms`

On each poll tick, Sortie stops a session that has sent no agent event for longer than this value, and schedules a retry with exponential backoff. Silence counts from the latest event the worker sent, or from the start of the session before its first event. `0` or a negative value turns the check off.

### `agent.stop_grace_ms`

After a graceful termination signal, the adapter waits this long for the agent to exit, then kills its process group. On an SSH host the period starts when the [SSH connection closes](#remote-agent-shutdown) and is rounded up to whole seconds. A kind that launches no process, such as `mock`, has no such period.

The value must be from `1` to `9223372036854` (about 292 years); any other value fails the load.

Stopping one session may take this value plus 15 seconds, which is 20 seconds at the default. An `agent-client-protocol` session whose processes are slow to end can take up to 2 seconds more. Raising the value raises that limit and the [shutdown worker-drain ceiling](/reference/cli/#signals) by the same amount.

### Converted agent kinds

A retired agent kind has no adapter, but Sortie converts it onto a replacement kind at load instead of refusing it. The list of retired kinds is empty: every unregistered name is refused, as described under [`agent.kind`](#agentkind).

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

The agent kind decides when the token figures of a session reach Sortie and what they describe. The kind's settings block, the runtime that `command` starts, and a launch over SSH do not change either.

| Agent kind | `usage_arrival` | `usage_attribution` | Source of the figure |
|---|---|---|---|
| `claude-code` | `incremental` | `per_model` | Streamed events and the session journal. See [token accounting](/reference/adapter-claude-code/#token-accounting). |
| `codex` | `incremental` | `per_model` | Token-usage notifications and the thread's rollout file. See [token accounting](/reference/adapter-codex/#token-accounting). |
| `agent-client-protocol` | `turn_end` | `session_total` | The prompt result, the runtime's own records, or both. See [token accounting](/reference/adapter-agent-client-protocol/#token-accounting). |
| `mock` | `incremental` | `session_total` | Canned figures. `mock.report_token_usage` decides whether a session sends any, and `mock.model_name` which model they name. |

- **`incremental`**: a figure arrives after each model request, while the turn runs.
- **`turn_end`**: at most one figure arrives per turn, when its work is over.
- **`per_model`**: a figure names the model it belongs to.
- **`session_total`**: a figure counts for the session, and the kind does not guarantee that it names a model. On `agent-client-protocol`, a turn whose records name the serving model is still split by that model.

The [JSON API](/reference/http-api/#get-apiv1state-system-state) reports both values. The dashboard's [**Workflow**](/reference/dashboard/#workflow) screen shows the arrival under **Usage reporting**: `<kind>: reports tokens` for `incremental` and `turn_end`, `reports none` for `none`, and `not declared` for anything else. No kind in the table declares `none`.

Only an `incremental` session has an API request count. `api_request_count` is a number before the first turn begins and again once a figure has arrived, and `null` otherwise.

#### Sessions without a token figure

A session can end without a figure although its kind reports usage:

- a [Kiro CLI session](/reference/agent-client-protocol-kiro/#spend-in-credits), which reports credits;
- a session of another `agent-client-protocol` runtime that sends no `usage` member and keeps no records Sortie can read;
- a `mock` session with `report_token_usage: false`.

Sortie records such a run as unmeasured, and no cost is estimated for it. The run adds nothing to [`agent.max_tokens`](#agentmax_tokens), and with that budget set Sortie logs `run reported no token usage, token ceiling could not bound it` when the run ends. It can reach the `token_warning_percent` threshold only through the issue's completed sessions. `agent.turn_timeout_ms` still limits each of its turns.

`sortie validate` does not warn about such a session. Its checks `agent.kind.no_usage_reporting`, `agent.kind.no_cost_estimate`, and `agent.<setting>.no_usage_reporting`, where `<setting>` is `max_cost_usd` or an [instance spend ceiling](#instance-spend-ceilings), cover a kind that can never report a figure, which is none of the kinds in the table.

For the source and completeness recorded with each run, see [spend measurement](/concepts/spend-measurement/).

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

`dispatch.partials` names the files whose `define` blocks the prompt templates of a workflow share. Those templates are the body of WORKFLOW.md, the `dispatch.default.template` file, and each rule `template` file. A template calls a block with `{{ template "name" . }}`; see [define blocks and calls](#define-blocks-and-calls).

#### Partial file selection

Each entry of the list is a path relative to the WORKFLOW.md directory and follows the rules of [template paths](#template-paths). `$VAR` is not expanded.

- **Path.** An entry without a pattern character names one file, which can be a dot file.
- **Pattern.** An entry that contains `*`, `?`, `[`, or, outside Windows, `\` selects every matching file. It skips a file whose name starts with `.`, such as the editor lock file `.#shared.md`, unless the last element of the entry starts with `.` too.

In a pattern:

- `*` and `?` match within one path element, never `/`.
- `**` is not recursive and matches as `*` does. `partials/**/*.md` selects the `.md` files exactly one directory below `partials`, and none directly in it.
- `/` separates path elements on every OS. On Windows `\` is a separator too; elsewhere it escapes the next character.
- A pattern character in the path of the WORKFLOW.md directory itself has no effect.

Files load in list order, and in lexical order within one pattern. A file that several entries select loads once, at its first position. An entry that selects no file fails the load, and so does one that selects a directory, such as `partials/*` beside a subdirectory.

#### Blocks in a partial

A partial holds `define` blocks. Only white space and comments can stand outside them; front matter, other text, or a `{{ block }}` action there fails the load. A file that begins with `---` counts as having front matter.

- **Visibility.** Every prompt template sees every block of every partial, in whatever order the files load. A block that a prompt template defines is visible to that template only, so two prompt templates can define the same name.
- **Calls.** A block can call any block visible to the template that reaches it, including one that only that template defines.
- **Names.** Within one template, a name comes from one file. The load fails when two partials define the same name, or when a prompt template defines a name from a partial, with `define` or with `block`. A template therefore cannot override a partial. The load order decides only which of two partials the error names as the earlier one. The name `prompt` is reserved.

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

An edited partial applies as described under [freeze and reload](#freeze-and-reload). The message for each fault is in [startup and configuration errors](/reference/errors/#startup-and-configuration-errors), and `sortie validate` also [warns](/reference/cli/#advisory-warnings) about a block that no template calls.

### Freeze and reload

An issue keeps its agent kind, template, and rule until its claim is released. What the selection contains is read from WORKFLOW.md at the start of every attempt: the first dispatch, each retry, and each reaction continuation.

That covers the settings block (the rule's block laid over the top-level block of the kind, as in [Rule settings blocks](#rule-settings-blocks)), the template text, the `stage` label that hooks receive as `SORTIE_STAGE`, and the `agent.*` timeouts except `agent.stall_timeout_ms`. A change to a settings block, in a rule or at the top level, therefore applies from the next attempt without a restart, including for a claim that is already held. A running session keeps the settings and the template text that its attempt started with. The exceptions, such as `agent.stall_timeout_ms` and `agent.max_tokens`, are in the [dynamic reload](#dynamic-reload-1) table.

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
| `provider`         | string          | _(required)_    | CI status provider (`github`, `gitea`, or `gitlab`). Without it the reaction is off, but `max_retries`, `escalation`, `escalation_label`, and `triage` are still checked. |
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
| `max_retries`      | integer | `2`             | Retries after a first failed transition, before escalation. `0` escalates on the first failure. |
| `escalation`       | string  | `"label"`       | Action on escalation: `"label"`, `"none"`, or the deprecated `"comment"`. See [escalation actions](/reference/reactions/#escalation-actions). |
| `escalation_label` | string  | `"needs-human"` | Label applied when `escalation` is `"label"`.                                                    |

Two `tracker` fields are required whenever `provider` is set, each reported as its own configuration error when absent: `tracker.handoff_state` must be non-empty, and `tracker.terminal_states` must be written out in front matter. `target_state` is required, and compared case-insensitively it must not equal `tracker.handoff_state`, must not be a member of `tracker.active_states`, and must be a member of `tracker.terminal_states`, both as written. `poll_interval_ms` below `30000` is rejected, not clamped. `sortie validate` reports all of these offline, before a run.

Every field here, `target_state` included, is captured once when the orchestrator starts, as the other reaction kinds are; changing any of them requires a restart. A change to `tracker.handoff_state` or `tracker.terminal_states` applies on reload, but `target_state` is checked against them only at startup and by `sortie validate`. Review feedback's `.sortie/scm.json` requirements apply with one exception: this kind reads `pr_number`, `owner`, and `repo`, and needs no `branch`, because it performs no checkout.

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
    max_retries: 2                      # retries after a first failed transition, before escalation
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

The destinations for Sortie's outbound messages. The value is a list, and each entry is one destination, so a second channel is a second entry. The `events` of an entry name the event types it receives. The agent produces `agent.message` through the [`notify_operator` tool](/reference/agent-extensions/#notify_operator), and Sortie produces every other event in the [catalog](#event-catalog).

The configuration and the event alone decide where a message goes; the agent never chooses a destination. A [`tracker_comment` destination](#the-tracker_comment-destination) can also receive events that no entry lists.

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

To choose events for a deployment, see [how to route Sortie's events to the issue, Slack, or a webhook](/guides/route-notifications/).

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | string | _(required)_ | Destination type: `webhook`, `slack`, `telegram`, `discord`, or `tracker_comment`. |
| `events` | list of strings | `[agent.message]`; _(required)_ for `tracker_comment` | Event types the entry receives. See [events of an entry](#events-of-an-entry). |
| `max_per_session` | integer | `20` | Cap on the agent's own messages in one run. See [message cap](#message-cap). |
| `templates` | map | _(none)_ | Text for an event in place of Sortie's. See [where templates go](/reference/notification-templates/#where-templates-go). |
| `locale` | string | `en` | Language tag, such as `pt-BR`, that selects the plural forms in `templates`. |

`slack`, `telegram`, `discord`, and `tracker_comment` accept `templates` and `locale`; `webhook` rejects them. `$VAR` references are not resolved in either.

A `tracker_comment` entry takes `kind`, `events`, `templates`, and `locale`, and rejects any other key. The other kinds also take [backend settings](#backend-settings).

No environment variable overrides a key of this section. A value from the environment reaches a backend only through a `$VAR` reference in its entry.

### Events of an entry

Each name must be in the [catalog](#event-catalog) and may appear once. There is no wildcard.

| `events` | `webhook`, `slack`, `telegram`, `discord` | `tracker_comment` |
| --- | --- | --- |
| Absent or `null` | The entry receives `agent.message`. This form is [deprecated](#deprecated-forms). | The load fails. |
| `[]` | The entry receives nothing. | The entry receives only the events that [deprecated settings](#deprecated-forms) enable. |

### Backend settings

| `kind` | Field | Required | Value |
| --- | --- | --- | --- |
| `webhook` | `url` | Yes | Endpoint that receives the notification as a JSON object. |
| `slack` | `webhook_url` | Yes | Slack incoming webhook URL. |
| `telegram` | `bot_token` | Yes | Token of the bot. |
| `telegram` | `chat_id` | Yes | An integer or a string of digits, negative for a group, or the `@username` of a public channel or supergroup. |
| `discord` | `webhook_url` | Yes | Discord channel webhook URL. |
| `discord` | `allowed_mentions` | No | Map with the optional lists `users` and `roles`. Without it, no message pings anyone. See [Discord mentions](#discord-mentions). |

String values in these fields resolve `$VAR` and `${VAR}` references, as in [adapter pass-through blocks](#adapter-pass-through-configuration).

A backend has no other settings, so there is no key for headers, authentication, a Slack channel, a message format, or a timeout. Sortie ignores any other key in the entry, and `sortie validate` does not warn about it. Inside `allowed_mentions`, an unknown key is an error.

Every send is a JSON POST with a timeout of 10 seconds. `telegram` sends to `https://api.telegram.org` with the bot token in the request path. An endpoint that needs credentials takes them in the URL: `https://user:password@host/path` sends HTTP Basic authentication.

Sortie masks every endpoint URL and the `bot_token` in its logs. A failed send is reported by category, such as `unauthorized (HTTP 403)`, `rate limited (HTTP 429)`, or `timeout`, without the URL or the response body. See [secrets and credential handling](/concepts/security/#secrets-and-credential-handling).

> [!WARNING]
> In an entry that receives `agent.message`, a secret has to be a reference to a variable with the `SORTIE_` prefix (`$SORTIE_NAME` or `${SORTIE_NAME}`). The `notify_operator` tool runs in a separate `sortie mcp-server` process that receives only variables with that prefix. Any other reference, or one to an unset variable, is empty there, and the tool server fails when the session starts.
>
> An entry that receives only events Sortie produces works without the prefix, until `agent.message` is added to it.

### Message cap

`max_per_session` counts the agent's `notify_operator` calls over a whole run, all turns together. A retry, or a new run that resumes the session, starts a new count. It must be `0` or more, and `0` selects the default, not an unlimited number. The setting has no effect on an entry that does not receive `agent.message`.

When several entries receive `agent.message`, the highest value written in them applies to all. An entry with `0` or without the key is left out of the comparison, and the cap is `20` when no entry sets a value above `0`. Events Sortie produces do not count against the cap, and an entry that lists them still receives them once the cap is used up. For the details of counting, see [how `notify_operator` works](/reference/agent-extensions/#how-it-works-3).

### What `sortie validate` checks in `notifications`

For every entry, the command checks the shape of the list, `kind`, `events`, `max_per_session`, `templates`, `locale`, and the `tracker_comment` rules.

For an entry that receives an event Sortie produces, it also builds the destination. That finds an unknown `kind`, a required value that is missing or resolved to an empty string, and a malformed `allowed_mentions`. For an entry that receives only `agent.message`, these faults stay unreported until the tool server starts. An unknown `kind` is the exception when the entry has `templates` or `locale`.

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

No comment carries the agent session ID, the agent kind, or the error text. The cause of a failure is in the log, the run history, and the dashboard. The stop statement is the agent's own text: Sortie masks the secrets it knows in it and removes control characters, and the comment carries the rest as written. Other comments can contain text that the agent influences, such as the branch in a review escalation and the check names in a CI escalation, and Sortie prints these without masking. Every other destination receives the full notification, including session and dispatch identity.

Comment failures are non-fatal. A failed comment logs WARN and never blocks dispatch, completion, retry, or handoff.

The destination follows these rules:

- At most one entry has this kind, and it requires a configured `tracker.kind`.
- It requires `events`, and `agent.message` is rejected there: messages from the agent never reach the issue.
- It receives the events its entry lists, the events that the deprecated [`tracker.comments`](#tracker-comments) flags and `escalation: comment` enable, and, while no `tracker_comment` entry exists, `auto_merge.merged`, `budget.held`, and the `escalation.ci_failure` that a handoff hold sends. Writing the new form never withdraws a comment an old setting enabled. One event is delivered at most once to a destination however many of these select it, so keeping `tracker.comments.on_completion: true` and also listing `session.completed` on the entry gives one comment per completion, not two.

**An explicit entry is authoritative for the comments without a setting.** The auto-merge success comment, the budget-hold comment, and the comment a handoff hold posts have no setting of their own. They post whenever a tracker is configured and their feature is on. They keep posting only while no `tracker_comment` entry exists. Once you write an entry, it posts `auto_merge.merged`, `budget.held`, and the hold's `escalation.ci_failure` only when it lists them, so an entry that omits them stops those comments. With no `tracker.kind` there is no issue to comment on and nothing posts.

### What each destination receives

For an event Sortie produces, the message has these parts:

- **Title**: `<issue key>: <event type>`. Where the key alone is ambiguous, it is the qualified form, such as `owner/repo#9`.
- **Severity**: the one in the [catalog](#event-catalog).
- **Body**: the text of the [tracker comment](#the-tracker_comment-destination), without the agent's stop statement.
- **Stop statement**: the agent's own text, when the event carries one.

On `slack`, `telegram`, `discord`, and `tracker_comment`, a [template](/reference/notification-templates/#where-templates-go) replaces the text of the event it names. The `webhook` payload takes no template.

#### Slack, Telegram, and Discord text

These backends send the same text: the severity in uppercase and the title on one line, then the body, then the stop statement after a blank line. A `slack` message looks like this:

```json
{"text": "[WARNING] PROJ-42: session.stopped\nSortie session completed (agent signaled: blocked).\nDuration: 12m4s\nTurns: 7\n\nThe ticket asks for both soft and hard delete of invoices.\nWhich one should the API expose?"}
```

| Backend | Field that holds the text | Longest text |
| --- | --- | --- |
| `slack` | `text` | Sortie cuts nothing. |
| `telegram` | `text`, beside `chat_id`, in the Bot API method `sendMessage` | 4096 characters |
| `discord` | `content` | 2000 characters |

A longer text is cut at the limit between two characters. It is not split into several messages, and no marker shows the cut. Both limits count UTF-16 code units: most emoji, and any other character outside the Basic Multilingual Plane, count as two.

Telegram receives plain text with no parse mode and shows formatting characters literally.

#### Discord mentions

`allowed_mentions` decides whom a `discord` message can ping, in Sortie's text and in a template's.

- **Absent, or with no ids**: nobody. That includes `@everyone` and `@here`.
- **With ids**: only the listed users and roles, wherever the text contains `<@id>` for a user or `<@&id>` for a role. `@everyone` and `@here` still ping nobody.

Each list holds at most 100 ids. An id is a non-negative integer or a string of ASCII digits. An empty list, such as `users: []`, allows nobody of that type.

#### Webhook payload

The `webhook` backend cuts nothing. It posts the JSON object of an [`agent.message`](/reference/agent-extensions/#what-each-backend-delivers), without `category` and with these additions:

- `event_type`: the catalog name. An `agent.message` does not have this key.
- `agent_text`: the stop statement, present only when the event carries one.
- `stage`: details of a [stage hop](#stage-chains), present only on a stage event.

```json
{
  "notification_id": "K7QW2ZL5RM3TBX4VHN6YDJAEUC",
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

`notification_id` is a random string of 26 letters and digits. An `agent.message` has a UUID there.

Some events have no agent session to name:

- Events from reactions, the budget hold, and a handoff hold carry empty strings in `dispatch_id`, `session_id`, and `agent`, and `null` in `attempt`.
- `session.started` carries an empty `session_id`, because it is sent before the session exists.

A stage event names the run whose exit led to the hop decision, and never has `agent_text`. Its `stage` object holds:

| Key | Type | Value |
|---|---|---|
| `stage.source_rule` | string | The rule whose run reached the decision. |
| `stage.target_rule` | string | The rule `next` names. |
| `stage.chain_id` | string | The chain identifier. |
| `stage.hop_count` | integer | The issue's consecutive hop count once the decision applies: the new count after a hop, the unchanged count otherwise. |
| `stage.reason` | string | `failed` or `ceiling` on `stage.not_advanced`. Absent on `stage.advanced`. |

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

When the token cannot ask the question, Sortie logs the error `comment author access lookup refused` once per process. The message carries the `tracker_kind`, the error the tracker returned, and a `hint` that `comment_feed.include_authors` or `comment_feed.authors: all` delivers comments without the lookup. The run makes no further lookup, and each later comment that needs one is not delivered by that run. The next run asks again, so access added to the same token needs no restart of Sortie. A new value of `tracker.api_key` [does](#dynamic-reload-1). A comment stays undelivered until a later run finds the access, the author is listed in `include_authors`, or `authors: all` is set.

A lookup that fails for another reason, such as a network error, withholds the comment that needed it. Sortie logs the warning `issue comments withheld after author lookup failed` with the `count` and the `error`, and considers the comment again on the next turn.

### What the agent receives

At the start of every turn, Sortie gives the agent the comments that are from an [author in scope](#who-counts-as-a-member) and that the agent's conversation does not hold yet. This applies to the first turn of any run, whatever started it, to every continuation turn, and to the review and fix turns of [self-review](#self_review).

A comment never arrives inside a running turn. One written during a turn reaches the agent at the start of the next turn, in the same run or a later one. A comment does not start a run.

- **Repeats.** A comment the conversation holds is not sent again, also after a restart of Sortie.
- **New sessions.** A session without its predecessor's history is a new conversation, including one that the runtime opened in place of a resume. It also receives, as a separate group, the comments that earlier sessions on the issue were given, with their current text.
- **Edits.** A comment whose text changed is sent once more in full. It is marked as a replacement when the conversation holds the earlier version. A change to line endings or to the white space around the text does not count.
- **Deletions.** The agent is not told that a comment was deleted. A retraction reaches it only as an edit or a new comment.
- **Comments Sortie posts.** The feed leaves out those whose ID is stored in the database. One without a stored ID can come back if its author is in scope, such as a comment from a release before 1.32.0, one recorded in another database, or one whose ID Sortie could not store, which it logs as the error `failed to record posted tracker comment`.
- **Comments the agent posts.** A comment the agent writes with its own tracker tools comes back as a new comment when the account it uses is in author scope. Listing that account in `exclude_authors` prevents this, and hides the comments of a person who uses the same account.
- **Failed reads.** The turn goes out without comments, and Sortie logs the warning `issue comment feed read failed` with `turn_number` and `error`. The next turn reads again.

A turn that delivers comments logs `issue comments delivered` with `turn_number`, `new_comments`, and `earlier_comments`.

### Where the comments go in the prompt

When comments are pending, a template can place them itself; otherwise Sortie appends [the built-in block](#the-built-in-block). To find out which applies, Sortie renders the template twice, once with empty `comment_feed` lists and once with the pending comments, and compares the results:

| Result | What Sortie sends |
| ------ | ----------------- |
| The renders differ | The render with comments, without the block |
| The renders are identical, or the render with comments is blank | The render with comments, then the block |
| A built-in prompt took the place of the render, such as the default continuation prompt or a reaction prompt | The built-in prompt, then the block |

Self-review prompts use no template, so they always get the block. On the first turn of a run, the tool advertisement and the status instructions that Sortie adds come after the block.

In every case, all pending comments count as given to this conversation. That has these effects on a template:

- **One list rendered.** When both lists hold comments and the template renders only `.comment_feed.new`, the earlier comments count as given and the agent does not see them. A later new session receives them again. When only earlier comments are pending, the renders are identical, and Sortie appends the block.
- **Some turns only.** A template that renders the comments only while `.run.is_continuation` is false places them on those turns. On the others, Sortie appends the block.
- **Something else in their place.** A template that prints other text when comments are pending keeps the comments out of the prompt. It has to test both lists, because Sortie appends the block when only the untested one holds comments. See [how to leave the comments out](/guides/write-prompt-template/#leave-the-comments-out-on-purpose). `enabled: false` turns the feed off instead.
- **`.issue.comments`.** This list is the same in both renders, so it does not place the comments. A template that renders it and neither `comment_feed` list nor `.park.comments` gets the block too, and a comment can appear twice.
- **`.park.comments`.** On the first turn after a [park release](#park), this list holds the pending comments, and rendering it places them.

A template that fails to render with the pending comments, for example because it reads an unknown field of a comment, ends the run with an error.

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
| `model` | string | _(Codex default)_ | Model, sent unchanged. Codex decides which names it accepts. |
| `effort` | string | _(Codex default)_ | [Reasoning effort](#adapter-pass-through-configuration). The names Codex accepts depend on the model. |
| `approval_policy` | string | `never` | Approval policy. Sortie accepts only `never`. |
| `thread_sandbox` | string | `workspaceWrite` | Sandbox mode. The default allows writes in the workspace only and no network access. |
| `personality` | string | _(none)_ | Personality preset. |
| `turn_sandbox_policy` | map | _(none)_ | Sandbox policy of each turn, laid over the default policy key by key. Keys include `networkAccess` and `writableRoots`. |
| `mcp_config` | string | _(none)_ | Path to an MCP server configuration file. A relative path starts at the WORKFLOW.md directory. |

A value of the wrong type has one of two effects:

- In `model`, `effort`, `approval_policy`, `thread_sandbox`, or `personality`, it is the error `codex.<key>.wrong_type`, and no session starts.
- In `turn_sandbox_policy`, it is ignored without a message, and the default policy applies.

**Approval policy.** An unattended run has nobody to answer an approval request. Sortie therefore refuses `untrusted`, `on-request`, and every other string with the error `codex.approval_policy.interactive`, before a run starts. The object form that Codex offers, a `granular` member with a boolean for each approval category, is refused as a wrong type. For a request that arrives anyway, see [approval policy and sandbox](/reference/adapter-codex/#approval-policy-and-sandbox).

**Sandbox.** `thread_sandbox` accepts either spelling of a Codex mode, such as `workspaceWrite` or `workspace-write`, and Sortie sends the one each request needs. Other values pass unchanged. A `writableRoots` in `turn_sandbox_policy` replaces the workspace entry instead of adding to it.

**MCP servers.** Sortie merges the servers of `mcp_config` into a generated copy that also holds its own tool server, and never changes the original file. A file that already declares `sortie-tools` fails the attempt. Over SSH, only the HTTP servers in the file are delivered; see [delivery by agent kind](/reference/agent-extensions/#delivery-by-agent-kind).

> [!WARNING]
> Under `approval_policy: never`, Codex runs any command the sandbox permits without asking.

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

For the session lifecycle, see the [Codex adapter reference](/reference/adapter-codex/).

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
| `token_rates.<key>.cache_read_per_mtok` | number | _(not set)_ | USD per million cache-read tokens. What an unset rate means differs between [kind entries](#kind-entries) and [model entries](#model-entries). |
| `token_rates.<key>.cache_write_per_mtok` | number | _(not set)_ | USD per million cache-write tokens, unset under the same rule as `cache_read_per_mtok`. |

A zero rate is valid. Sortie prices fresh input, cache reads, cache writes, and output as disjoint buckets. Fresh input is `input_tokens - cache_read_tokens - cache_write_tokens`, floored at zero. This prevents cache tokens, which are already included in `input_tokens`, from being charged twice.

#### Kind entries

A kind entry prices every model of its agent kind alike, and takes precedence over every price table and every model entry for that kind. It must set both `input_per_mtok` and `output_per_mtok`; an entry that lacks either prices nothing, and the price tables are not consulted for a kind that has an entry. Its runs are then priced only from US-dollar amounts the agent reported, and read as unpriced without them. Cache rates are optional: an omitted cache-read or cache-write rate falls back to `input_per_mtok`.

A kind entry turns off per-model pricing for its kind, so [`sortie validate`](/reference/cli/#validate) warns about it under the check `token_rates.per_kind`. Use a model entry to price one model without giving up per-model pricing for the rest.

Every agent kind Sortie ships can carry a token figure on a local launch and over SSH alike, so a kind entry prices its kind's runs wherever they run; see [usage reporting by agent kind](#usage-reporting-by-agent-kind). A session that reports no token figure has nothing for the entry to price; the dashboard shows such a finished run's cost as N/A with its reason, see [N/A and its reason](/reference/dashboard/#na-and-its-reason).

#### Model entries

A model entry prices one model. It applies to a model name that:

1. equals the key of the entry;
2. maps to the same price table entry as the key does, so `anthropic/claude-sonnet-4-5` takes the entry keyed `claude-sonnet-4-5`; or
3. is in no price table in force, and equals the key when letter case is ignored and a dot and a hyphen between two digits count as equal. `My-Local-Model` takes the entry keyed `my-local-model`.

When two entries match a name only by the second or third rule, neither applies. A name that is only the beginning of a key never matches.

For a model that a table in force lists, the entry can set any of the four rates, and the unset ones come from the table. For any other model, the entry needs all four rates, because an unset one leaves its token class without a price.

A run's cost is the sum over its models. When the run spent tokens in a class without a rate, no other rate takes its place: the class adds nothing, and the cost is recorded as partial, a lower bound.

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

#### Rate checks

A fault in `token_rates` draws a warning and never fails the load:

| Fault | Effect |
| --- | --- |
| `token_rates` is not a map | No entry applies. |
| An entry is not a map | The entry prices nothing. |
| A rate is not a finite number of `0` or more, or is quoted | The rate counts as not set. |
| An unknown key in an entry | The key is ignored. |
| A kind entry without `input_per_mtok` or `output_per_mtok` | The entry prices nothing. |
| An empty string as the key of an entry | The entry is dropped. |

On a reload, a `token_rates` that is not a map keeps every entry in force. An entry that is not a map or holds an invalid rate keeps all its earlier rates; one that the reload adds is read as at startup.

These warnings have the check name `token_rates`. There are also:

- `token_rates.per_kind` reports a [kind entry](#kind-entries).
- `token_rates.model_incomplete` names the unset rates of an entry for an unlisted model. It looks only in `price_table.replace_file` or, without that file, in the built-in table while `price_table.embedded` is `true`, so it also reports a model that only a download lists.

They appear in a dry run and in `sortie validate`, without changing `valid` or the exit status. The running service logs each one when a configuration first draws it.

#### Recorded costs

Sortie prices a finished run once, when it records the run, under the rates in force then. An edit to `token_rates` or a restart does not change that cost in the dashboard, the JSON API, or `sortie stats`.

With the cost, Sortie stores the version of the rates and the price source of each model's share:

- `operator`: `token_rates`, or a [price table](#price_table) of your own
- `fetched`: the downloaded shared table
- `embedded`: the built-in table
- `agent`: the US-dollar amount the agent reported, for a model that no rate prices

Runs from a release that stored no costs are priced once, at the first start of a release that does, under the rates in force then. If that fails, Sortie logs the error and starts anyway, and a later start prices them. Until then they read as unpriced.

`token_rates` reloads without a restart. New rates apply to every run that finishes after the reload, to the estimates of running sessions from the next poll tick, and to `config.token_rates` of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state).

To monitor costs, see [how to control agent costs](/guides/control-costs/).

### `price_table`

Selects the price tables behind the cost estimates. The binary contains one: a snapshot of the public LiteLLM list `model_prices_and_context_window.json`, with input, output, cache-read, and cache-write rates per model. It works offline and without configuration. By default, Sortie also downloads the current copy of that list, the shared table, while it runs.

| Field | Type | Default | Description |
|---|---|---|---|
| `price_table.embedded` | boolean | `true` | `false` stops using the built-in table. |
| `price_table.fetch` | boolean | `true` | `false` stops the [download](#runtime-download) of the shared table. Overridden by [`SORTIE_PRICE_TABLE_FETCH`](/reference/environment/#configuration-overrides). |
| `price_table.fetch_url` | string | the LiteLLM list on GitHub | Address of the shared table. An empty value selects the default. |
| `price_table.replace_file` | path | _(not set)_ | File with a table of your own. `~` and `$VAR` expand. A relative path starts at the WORKFLOW.md directory. |
| `price_table.replace_url` | string | _(not set)_ | Address of a table of your own. It is downloaded whatever `price_table.fetch` says. |

The default of `fetch_url` is `https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json`. At most one of `replace_file` and `replace_url` can be set.

#### Price sources

A [kind entry](#kind-entries) in `token_rates` for the run's agent kind prices the whole run, if it sets both required rates. An incomplete one leaves only the amounts of the third source. Without a kind entry, Sortie splits the run's tokens by model and takes each model's rates in this order:

1. The rates that a [model entry](#model-entries) in `token_rates` sets.
2. The first table in force that lists the model.
3. For a model that no rate prices, the US-dollar amount the agent itself reported for it.

Which tables are in force depends on whether you name your own:

| Setting | Tables in force |
| --- | --- |
| Neither `replace_file` nor `replace_url` | The shared table once a download is accepted and while `fetch` is on, then the built-in table while `embedded` is `true`. |
| `replace_file` | Your file alone, from its first load. |
| `replace_url` | Your table alone, once a download is accepted or a copy kept from an earlier run is loaded. Before that, the tables of the first row. |

A model missing from your own table is not looked up in the shared or built-in one.

A model without any source is unpriced. A model whose source has no rate for a token class the run spent is priced for the other classes, and its cost is recorded as partial, a lower bound. A model entry supplies the missing rates.

The dashboard's [**Prices** screen](/reference/dashboard/#prices) shows the source of each model's price and the state of each download.

#### Limits of the estimate

The estimate uses four flat rates per model and can differ from the provider's bill. It does not account for:

- long-context price tiers;
- the separate price of one-hour cache writes;
- batch, flex, and priority service tiers;
- data-residency surcharges;
- negotiated discounts and subscription plans;
- fees for tools such as web search.

#### Price table format

A table is a JSON object keyed by model name, in the format of the LiteLLM list. Each entry is an object, and each of its fields is optional. Rates are in USD per token, not per million.

| Entry field | Meaning |
|---|---|
| `input_cost_per_token` | Rate for fresh input tokens. |
| `output_cost_per_token` | Rate for output tokens. |
| `cache_read_input_token_cost` | Rate for cache-read tokens. |
| `cache_creation_input_token_cost` | Rate for cache-write tokens. |
| `litellm_provider` | Provider of the model, used to match names of the form `provider/model`. |

Sortie matches a model name to a key in this order:

1. The two are equal.
2. They are equal when letter case is ignored and a dot and a hyphen between two digits count as equal, so `claude-opus-4.6` matches `claude-opus-4-6`.
3. The name has the form `provider/model`, and exactly one entry lists `model` under that provider.

A name that matches two keys by the second or third rule matches none. Neither does a name that is only the beginning of a key, or a placeholder in angle brackets.

#### Price table checks

These faults fail the load. Sortie then does not start; on a reload it keeps the previous configuration and rates, and the workflow health in [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state) reports the failure.

- A value of the wrong type. A `price_table` that is not a map is accepted only when `SORTIE_PRICE_TABLE_FETCH` is set, which replaces the section and draws the warning `env_override.section_replaced`.
- `replace_file` and `replace_url` both set (`price_table.replace_conflict`).
- A `replace_file`, `fetch_url`, or `replace_url` whose `$VAR` resolves to an empty string (`price_table.<field>`).
- A `replace_file` that cannot be read, is not a JSON object, holds a rate that is not a finite number of `0` or more, or holds no rate at all (`price_table.replace_file`).

The load does not check whether `fetch_url` and `replace_url` are usable addresses. A download from an unusable one fails each time with a warning in the log.

#### No price source

No rate is available when `token_rates` has no entry and no table is in force. That is the case with `embedded: false` and no `replace_file` until the first download is accepted or a kept copy is loaded, and for good when `fetch` is `false` and no `replace_url` is set.

The dashboard then shows no cost, and its **History** and **Analytics** screens show tokens without the [**Tokens** and **Cost** switch](/reference/dashboard/#tokens-and-cost-switch). `GET /api/v1/state` omits `active_estimated_cost_usd` and `cost_unpriced_running`. A finished run that spent tokens is recorded as unpriced, unless its agent reported a US-dollar amount.

#### Price table reload

`price_table` reloads without a restart. Sortie reads `replace_file` again on every load, so an edit to the file applies at the next poll tick. A changed `fetch`, `fetch_url`, or `replace_url` starts the download of a newly named address at once and stops one that is no longer named. [Recorded costs](#recorded-costs) do not change.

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

The Markdown body after the closing `---` is the workflow's default prompt template, a Go `text/template`. A [dispatch rule](#dispatch) can name another file. An undefined variable fails the render (`missingkey=error`), and an undefined function fails the load of the workflow.

| Variables | Value |
| --- | --- |
| `.issue`, `.attempt`, `.run`, `.stage`, `.comment_feed` | Set on every render. |
| `.park` | `nil`, except on the first turn after a [park release](#park). |
| `.ci_failure`, `.review_comments`, `.bot_review_comments`, `.merge_conflict`, `.label_review`, `.label_fix` | `nil`, except in a run of the matching reaction. |

`.review_comments` and `.bot_review_comments` can also be set on the first turn of a new run. A template can test a `nil` variable even when its reaction is not configured.

### `.issue`

The issue, in the same form for every tracker. All fields are always present.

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
| `.issue.comments`    | list or nil     | Comments, oldest first, each with `.id`, `.author`, `.body`, and `.created_at`. `nil` means not fetched; an empty list means none exist. See [when the list is filled](#issue-comments). |
| `.issue.blocked_by`  | list of objects | Blockers, each with `.id`, `.identifier`, `.state`, and `.display_id`. Non-nil empty list when none. See [blockers](#issue-blockers). |
| `.issue.created_at`  | string          | ISO-8601 creation timestamp. Empty string when absent.                             |
| `.issue.updated_at`  | string          | ISO-8601 last-update timestamp. Empty string when absent.                          |

#### Issue comments

Sortie fills `.issue.comments` in a retry, a continuation run, a reaction run, and the first run after a person releases a [parked issue](#park). In any other run that a poll tick starts, the list is `nil`.

The list holds the comments of every author, Sortie's own included, whether or not the [comment feed](#comment_feed) delivers them. Rendering it does not [place the feed's comments](#where-the-comments-go-in-the-prompt), so a comment can appear twice.

#### Issue blockers

Sortie dispatches an issue only after it has resolved `.issue.blocked_by`, so the list is complete when the session starts. `.display_id` is the qualified form of an identifier that is ambiguous alone, such as `owner/repo#5` for the GitHub issue `5`, and otherwise empty.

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

Describes a park that a person released, by removing the parking label or by moving the issue to another tracker state. It is set on the first turn of the first run after the release.

On every other turn and run it is `nil`, including retries, reaction runs, and a run after a park that Sortie lifted because an earlier run produced observable work. `{{ .park }}` and `{{ if .park }}` work in every template.

With the [comment feed](#comment_feed) off, Sortie adds no comments to the prompt by itself. The template then has to print `.park.comments`, or the person's answer is missing from the prompt.

| Field | Type | Description |
| --- | --- | --- |
| `.park.reason` | string | Why the issue was parked. See [park reasons](#park-reasons). |
| `.park.statement` | string | Stop statement of the run the park follows. Empty when that run gave none. |
| `.park.parked_at` | string | When the park was recorded: RFC 3339, UTC, whole seconds. |
| `.park.released_at` | string | When Sortie observed the release, in the same form. |
| `.park.gesture` | string | `label_removed` or `state_changed`. |
| `.park.comments` | list | Comments for the agent, each with `.id`, `.author`, `.body`, and `.created_at`. Empty list when none. See [park comments](#park-comments). |

```
{{ if .park }}A person released this issue ({{ .park.gesture }}), parked as {{ .park.reason }}.
{{ if .park.statement }}You stopped earlier: {{ .park.statement }}{{ end }}
{{ range .park.comments }}{{ .author }}: {{ .body }}
{{ end }}{{ end }}
```

#### Park reasons

| Reason | Cause |
| --- | --- |
| `agent_blocked` | The agent wrote `blocked`. |
| `handoff_absence` | `agent.max_consecutive_absences` runs in a row showed no evidence of work. |
| `turn_token_limit` | A run stopped at a token limit of the model. |
| `agent_refused`, `input_required`, `outcome_unknown` | A run [waits for a person](/reference/state-machine/#runs-that-wait-for-a-person). |

In the last two rows, the run ends before the agent can declare a stop, so `.park.statement` is empty and the reason alone names the cause.

#### Park comments

The [comment feed](#comment_feed) decides what `.park.comments` holds.

**Feed on.** The list holds the comments from authors in scope that the agent's conversation has not been given. In a new session, the comments that earlier sessions were given come first, then the new ones; each group is oldest first. Only `.comment_feed.earlier` and `.comment_feed.new` show which group a comment is in, and whether it is an edit that replaces a version the agent was given. A template that renders `.park.comments` [places the comments](#where-the-comments-go-in-the-prompt).

**Feed off.** The list holds the comments written since the parked run sent its last prompt, oldest first:

- The list starts with the second in which that prompt was sent, so it includes comments written during the last turn. When no prompt time was recorded, it starts with the second of the park.
- A comment whose time Sortie cannot read is included. Without any start time, every comment is.
- Comments Sortie posted are left out, its stop comment included, so the statement reaches the run only through `.park.statement`.
- Comments the agent posted with its own tracker tools are included.

#### The run after a release

The run continues the agent's earlier session when all of these hold; otherwise it starts a new one:

- The agent kind supports resuming.
- The parked run was not a reaction run, and it ended normally. A run that wrote `blocked`, or whose handoff was withheld for lack of evidence, counts as normal. A run parked for `turn_token_limit`, `agent_refused`, `input_required`, or `outcome_unknown` does not.
- The dispatch selects the same agent kind and prompt template.

With the feed on or off, Sortie reads the issue's comments and its own record of posted comments before the run. When either read fails, no run starts. The issue is listed under **Not dispatched** with the reason `park_comments_unread`, and the next poll tries again.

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
| `workspace.retention_days`             | Next periodic sweep; for a held fix reaction, its next check. |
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

An in-flight issue keeps the agent kind and the prompt template selected at its first dispatch. The text of that template and the settings are read when an attempt starts and stay the same until it ends, except for the settings that the table applies to running sessions. Exit-time behavior is another exception: the destinations of the session events a worker exit produces, including those enabled by `tracker.comments.on_completion` and `tracker.comments.on_failure`, are selected against the active configuration when the worker exits, so a reload during a session can change whether it posts a completion or failure comment.
