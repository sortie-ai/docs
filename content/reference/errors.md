---
title: "Errors"
description: "Reference for all Sortie errors: startup, tracker, agent, and workspace errors, worker exit types, HTTP API error codes with sign-in and API tokens, retry behavior, and operator actions."
author: Sortie AI
date: 2026-03-26
weight: 80
url: /reference/errors/
---
Every error Sortie produces falls into one of these categories: startup failures, tracker errors, agent errors, workspace errors, worker exit outcomes, and HTTP API errors. This page documents each: what it means, whether Sortie retries it, and what you should do.

Error kind strings appear in logs exactly as shown below. Search this page for the string you see in your output. For step-by-step diagnosis of the most common failures, see [How to troubleshoot common failures](/guides/troubleshoot-common-failures/).

---

## Startup and configuration errors

Except where an entry says otherwise, these errors prevent Sortie from starting. They appear on launch and cause exit code `1`. None are retryable. Sortie exits. Fix the cause and restart.

| Check | Log output | Action |
|---|---|---|
| `workflow_load` | `workflow file cannot be loaded: <details>` | Provide the correct path as argument, or create `./WORKFLOW.md`. If the file exists, fix YAML front matter syntax. |
| `tracker.kind` | `tracker.kind is required` | Add `tracker.kind` to your WORKFLOW.md front matter. |
| `tracker_adapter` | `unknown tracker adapter kind "<kind>"; registered: [<list>]` | Set `tracker.kind` to one of the kinds the message lists. |
| `tracker.api_key` | `tracker.api_key is required for tracker kind "<kind>" (value may be empty after environment variable expansion)` | Set the environment variable referenced by `tracker.api_key` (e.g., `$SORTIE_JIRA_API_KEY`). |
| `tracker.project` | `tracker.project is required for tracker kind "<kind>"` | Add the `project` field to the `tracker` section. |
| `tracker.project.format` | `tracker.project must be in owner/repo format (e.g. "sortie-ai/sortie")` | Use `owner/repo` format with exactly one `/` and no whitespace in either segment. Raised by the `github` and `gitea` adapters; `gitlab` validates its project field separately. |
| `agent.kind` | `agent.kind is required` | Add `agent.kind` to your WORKFLOW.md front matter. |
| `agent_adapter` | `unknown agent adapter kind "<kind>"; registered: [<list>]` | Set `agent.kind` to one of the kinds the message lists. |
| `agent.command` | `agent.command is required for agent kind "<kind>"` | The default kind launches a process, has no default command, and `agent.command` is unset. Set `agent.command`; `agent-client-protocol` always needs it. |
| `agent.command` | `<selector> selects agent kind "<kind>", which has no default command and launches agent.command only as the default agent kind (dispatch.default.agent, else agent.kind)` | A `dispatch` rule routes to a kind that has no default command while another kind is the default. Make that kind the default kind, or point the rule at a kind with a default command. `<selector>` names the field or rule that introduced the kind. |
| `config.agent.command` | `config: agent.command: expected string or list, got <type>` / `config: agent.command: must not be an empty list` | Write `agent.command` as a string or as a non-empty list of strings, or remove the key to take the kind's default command. |
| `config.agent.command` | `config: agent.command[<i>]: expected string, got <type>` / `config: agent.command[<i>]: must not be empty` | Element `<i>` of the list is not a string or is empty; element `0`, the program, may not be only whitespace either. Write every element as a non-empty string. |
| `agent.turn_timeout_ms` | `config: agent.turn_timeout_ms: must be greater than 0` | Set `agent.turn_timeout_ms` to a positive number of milliseconds, or remove the field to use the default. |
| `agent.max_cost_usd` | `config: agent.max_cost_usd: must be non-negative` / `config: agent.max_cost_usd: must be a finite number` / `config: agent.max_cost_usd: invalid number value: <value>` | Set `agent.max_cost_usd` to a finite number of US dollars that is not negative, written as a number or a quoted number, or remove the field to leave the money ceiling off. |
| `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, `agent.max_monthly_cost_usd` | `config: <field>: must be non-negative` / `config: <field>: must be a finite number` / `config: <field>: invalid number value: <value>`, where `<field>` is the setting's full name | Set the setting to a finite number of US dollars that is not negative, written as a number or a quoted number, or remove it to leave that instance spend ceiling off. |
| `config.<field>` (e.g. `config.polling.interval_ms`, `config.agent.turn_timeout_ms`) | `config: <field>: value is outside the range an integer setting accepts, -9223372036854775808 to 9223372036854775807`, with ` (from SORTIE_<VAR>)` appended when the value came from a `SORTIE_*` override | Set the field, or the environment variable, to a value within the range. The field's own value checks still apply once the value is in range. |
| `reactions.<kind>` (`review_comments`, `bot_review`, `auto_merge`, `merge_conflicts`, `merge_completion`) | `invalid <field>: value is outside the range an integer setting accepts, -9223372036854775808 to 9223372036854775807`, where `<field>` is `poll_interval_ms` for any of the five kinds, `debounce_ms` for `review_comments` only, `watch_window_ms` for `review_comments`, `bot_review`, `auto_merge`, or `merge_conflicts`, and `max_continuation_turns` for `review_comments` or `bot_review` | Set the named kind's field to a value within the range. See the [reactions reference](/reference/reactions/#common-fields) for when a reaction-configuration change takes effect. |
| `reactions.ci_failure.watch_window_ms` | `config: reactions.ci_failure.watch_window_ms: must be non-negative, got <val>` / `config: reactions.ci_failure.watch_window_ms: must not exceed 9223372036854 (about 292 years); use 0 for no time limit, got <val>` | Set `watch_window_ms` to a non-negative number of milliseconds no greater than `9223372036854`, or `0` to remove the bound. |
| `reactions.<kind>` (`review_comments`, `bot_review`, `merge_conflicts`, `auto_merge`) | `watch_window_ms must be non-negative, got <val>` / `watch_window_ms must not exceed 9223372036854 (about 292 years); use 0 for no time limit, got <val>` | Same fix as above, applied to the named kind's `watch_window_ms`. Unlike the `ci_failure` row, this diagnostic carries no `config:` prefix and no field path; `sortie validate` reports it under the check name `reactions.<kind>`. |
| `tracker.handoff_state` | `tracker.handoff_state: "<val>" collides with active state "<state>"` / `collides with terminal state "<state>"` | Use a state that appears in neither `active_states` nor `terminal_states`. A handoff parks the issue for a person, so it is neither dispatchable nor terminal. Applies to every `tracker.kind`. |
| `tracker.no_change_state` | `tracker.no_change_state: requires tracker.handoff_state; a declared run performs no transition where no handoff path applies` / `tracker.no_change_state: "<val>" must equal tracker.handoff_state or name a member of tracker.terminal_states` | Set `tracker.handoff_state` before setting `no_change_state`, and give `no_change_state` the same value as `handoff_state` or a value listed in `terminal_states`. See [state machine reference](/reference/state-machine/#declaring-that-nothing-needed-changing). |
| `config.reactions.ci_failure.hold_handoff`, `hold_timeout_ms`, `ignore_checks` | `config: reactions.ci_failure.hold_handoff: expected bool, got <type>` / `config: reactions.ci_failure.hold_timeout_ms: must be between 1 and 9223372036854, got <val>` / `config: reactions.ci_failure.ignore_checks: expected list of strings, got <type>` / `config: reactions.ci_failure.ignore_checks[<i>]: must be a non-blank string` | Fix the value, or remove the key to take its default. See [`reactions.ci_failure`](/reference/workflow-config/#reactionsci_failure). |
| `config.tracker.handoff_state` | `config: tracker.handoff_state: tracker.handoff_state is required when reactions.ci_failure.hold_handoff is true` | Set `tracker.handoff_state`, or turn `hold_handoff` off. |
| `config.tracker.terminal_states` | `config: tracker.terminal_states: must name at least one state for tracker kind "<kind>": a closed issue reads as its first entry` | `tracker.kind` is `github`, `gitea`, or `gitlab` and `terminal_states` is empty. Name at least one terminal state. A reload that empties the list keeps the previous configuration. |
| `config.tracker.active_states[<i>]` | `config: tracker.active_states[<i>]: needs a state name with a character other than white space` | An entry of `active_states` is empty or only white space, on any tracker kind. Remove the entry or write a state name. The same rule and message shape apply to `terminal_states[<i>]`. |
| `tracker.handoff_evidence` | `tracker.handoff_evidence: must be one of observed, strict, or off` | Set the field to `observed`, `strict`, or `off`, or leave it unset for the default `observed`. |
| `tracker.in_progress_state` | `tracker.in_progress_state: "<val>" is not in active_states` / `collides with terminal state` / `collides with handoff_state` | `in_progress_state` must be in `active_states`, must not be in `terminal_states`, and must not equal `handoff_state`. |
| `tracker.comments` | `tracker.comments: expected map, got <type>` | The `comments` value must be a YAML map, not a scalar or list. |
| `tracker.comments.on_dispatch` | `tracker.comments.on_dispatch: expected bool, got <type>` | Use `true` or `false`. Quoted strings like `"true"` are not accepted. Same applies to `on_completion` and `on_failure`. |
| `config.reactions.<kind>.escalation` | `config: reactions.<kind>.escalation: must be "label", "comment", or "none", got "<value>"` | Use `label`, `none`, or the deprecated `comment`. See [escalation actions](/reference/reactions/#escalation-actions). |
| `config.notifications[<i>].events` | `config: notifications[<i>].events: expected sequence, got <type>` / `config: notifications[<i>].events[<j>]: expected string, got <type>` | Write `events` as a list of event names, such as `events: [session.failed]`. |
| `config.notifications[<i>].events[<j>]` | `config: notifications[<i>].events[<j>]: unknown event type "<value>"; valid: <catalog>` | Use one of the names the message lists. See the [event catalog](/reference/workflow-config/#event-catalog). |
| `config.notifications[<i>].events[<j>]` | `config: notifications[<i>].events[<j>]: event type "<value>" is listed more than once` | Remove the repeat. |
| `config.notifications[<i>].events[<j>]` | `config: notifications[<i>].events[<j>]: agent.message cannot be posted as a tracker comment` | Remove `agent.message` from the `tracker_comment` entry. Messages from the agent never reach the issue. |
| `config.notifications[<i>].events` | `config: notifications[<i>].events: a tracker_comment entry must list its events; write [] to post only what the deprecated settings enable` | Add `events` to the entry. `events: []` posts only the comments that the deprecated [`tracker.comments`](/reference/workflow-config/#tracker-comments) flags and `escalation: comment` enable. |
| `config.notifications[<i>].kind` | `config: notifications[<i>].kind: only one notifications entry may have kind tracker_comment` | Merge the entries into one. |
| `config.notifications[<i>].kind` | `config: notifications[<i>].kind: kind tracker_comment requires a configured tracker` | Set `tracker.kind`, or remove the entry. |
| `config.notifications[<i>].<key>` | `config: notifications[<i>].<key>: kind tracker_comment takes only kind, events, templates, and locale` | Remove the key from the `tracker_comment` entry. This includes `max_per_session`. The message names the first offending key in alphabetical order. |
| `config.notifications[<i>].templates` or `config.notifications[<i>].locale` | `config: notifications[<i>].templates: kind <kind> takes no templates or locale` / `config: notifications[<i>].locale: kind <kind> takes no templates or locale` | The entry's `kind` does not send text, as `webhook` does not, and it carries `templates` or `locale`. The message names `templates` when the entry has that key, else `locale`. Remove the key, or move the wording change to a `slack`, `telegram`, `discord`, or `tracker_comment` entry. Applies to every entry with the key, whichever events it lists. |
| `config.notifications[<i>].templates[<event>]` | `config: notifications[<i>].templates[<event>]: unknown event type; events on offer are <catalog>` / `config: notifications[<i>].templates[<event>]: the entry does not receive this event; list it in events` | Use an event name from the catalog the message lists, and list that event in the entry's `events`. The check runs on every entry that carries `templates`, including one that lists only `agent.message`. See the [event catalog](/reference/workflow-config/#event-catalog). |
| `config.notifications[<i>].templates[<event>][<case>]` | `config: notifications[<i>].templates[<event>]: event <event> has no cases, so its template is a string` / `config: notifications[<i>].templates[<event>][<case>]: unknown case; cases on offer are <cases>` | Write the template for an event without cases as a string. For an event with cases, key the map by one of the cases the message lists. |
| `config.notifications[<i>].templates`, `config.notifications[<i>].templates[<event>]`, `config.notifications[<i>].templates[<event>][<case>]` | `config: notifications[<i>].templates: templates must be a map from event type to a template` / `config: notifications[<i>].templates[<event>]: a template is a string, or a map of case templates on an event with cases` / `config: notifications[<i>].templates[<event>][<case>]: a case template is a string` | Write `templates` as a map from event name to a string, or to a map from case name to a string on an event with cases. A number, a list, or a boolean in any of those places fails. |
| `config.notifications[<i>].locale` | `config: notifications[<i>].locale: locale must be a string holding a BCP 47 language tag such as en or pt-BR` / `config: notifications[<i>].locale: locale "<value>" is not a BCP 47 language tag: <reason>` | Write `locale` as a quoted language tag such as `en`, `de`, or `pt-BR`, or remove the key. The check reads `locale` before `templates`, so a bad `locale` is reported first. |
| `config.notifications[<i>].templates[<event>]` or `config.notifications[<i>].templates[<event>][<case>]` | `config: notifications[<i>].templates[<event>]: <reason>` / `config: notifications[<i>].templates[<event>][<case>]: <reason>` | The template text fails the template check. The reason says what is wrong and names the line, and the column except for a syntax error, for example `line 1, column 8, "run" is operator-only: a tracker comment may be public, so it cannot print run identity or the agent's own text`. A template that renders only white space fails too. Fix the template; the rule behind each reason is in [template errors](/reference/notification-templates/#errors). The check runs on every entry that carries `templates`, and a reload that fails it keeps the previous configuration. |
| `config.notifications[<i>].kind` | `config: notifications[<i>].kind: <reason>` | The entry receives an event Sortie produces and its `kind` is not a registered backend. The reason reads `unknown notifier adapter kind "<kind>"; registered: [discord, slack, telegram, webhook]`. Use `webhook`, `slack`, `telegram`, `discord`, or `tracker_comment`. |
| `config.notifications[<i>]` | `config: notifications[<i>]: <reason>` | The entry receives an event Sortie produces and its backend cannot be built, for example because a required secret resolved to the empty string. Fix the field the reason names. |
| `config.notifications[<i>]` | `config: notifications[<i>]: telegram notifier: bot_token is required` / `config: notifications[<i>]: telegram notifier: chat_id is required` | A `telegram` entry that receives an event Sortie produces has no `bot_token` or `chat_id`, or the value is blank, including a variable that is unset. Set the field. |
| `config.notifications[<i>]` | `config: notifications[<i>]: telegram notifier: bot_token: expected string, got <type>` / `config: notifications[<i>]: telegram notifier: chat_id: expected string or integer, got <type>` | A `telegram` entry that receives an event Sortie produces has a `bot_token` that is not a string, or a `chat_id` that is neither a string nor an integer. Fix the value. |
| `config.notifications[<i>]` | `config: notifications[<i>]: discord notifier: webhook_url is required` / `config: notifications[<i>]: discord notifier: webhook_url: expected string, got <type>` | A `discord` entry that receives an event Sortie produces has no `webhook_url`, a blank one (including a variable that is unset), or one that is not a string. Set the field to the webhook address as a string. |
| `config.notifications[<i>]` | `config: notifications[<i>]: discord notifier: allowed_mentions: expected mapping, got <type>` / `config: notifications[<i>]: discord notifier: allowed_mentions: unknown key "<key>"; valid: users, roles` | A `discord` entry that receives an event Sortie produces writes `allowed_mentions` as something other than a map, or adds a key other than `users` and `roles`. Write a map with `users`, `roles`, or both. An empty map is accepted. See [`notifications`](/reference/workflow-config/#notifications). |
| `config.notifications[<i>]` | `config: notifications[<i>]: discord notifier: allowed_mentions.<list>: expected sequence, got <type>` / `config: notifications[<i>]: discord notifier: allowed_mentions.<list>: at most 100 ids are allowed` / `config: notifications[<i>]: discord notifier: allowed_mentions.<list>[<j>]: <reason>`, where `<list>` is `users` or `roles` | A `discord` entry that receives an event Sortie produces has a list that is not a sequence, holds more than 100 ids, or holds an id that is not valid. The reason reads `an id must be one or more ASCII digits`, `an id must not be negative`, or `expected string or integer, got <type>`. Write each id as a string of digits or as an integer. The message names the list and the position, never the id. |
| none (`sortie validate` reports nothing) | `failed to build session tool registry` with `error="notifier \"<kind>\": <kind> notifier: <field> is required"`, printed to stderr by `sortie mcp-server`, which then exits with code 1 | A `telegram` or `discord` entry (the same applies to `slack` and `webhook`) that lists `agent.message` but no event Sortie produces is built only when the agent session starts its `sortie mcp-server` process, so `sortie validate` and startup pass. The process stops and the agent gets no `notify_operator` tool. The field messages are the ones in the rows above, `allowed_mentions` messages included, with the type form `<field>: expected string, got <type>`. Set the field the message names. |
| `config.price_table` | `config: price_table: expected map, got <type>` | Write `price_table` as a map, or remove it. |
| `config.price_table.embedded` | `config: price_table.embedded: expected boolean, got <type>` | Write `true` or `false`. |
| `config.price_table.fetch` | `config: price_table.fetch: expected boolean, got <type>` | Write `true` or `false`. |
| `config.price_table.fetch_url` | `config: price_table.fetch_url: expected string, got <type>` | Write the address as a string, or remove the key to take the default address. |
| `config.price_table.replace_url` | `config: price_table.replace_url: expected string, got <type>` | Write the address as a string, or remove the key. |
| `price_table.fetch_url` | `config: price_table.fetch_url: resolved to empty (check environment variable)` | Set the environment variable the address references, or remove the key. |
| `price_table.replace_url` | `config: price_table.replace_url: resolved to empty (check environment variable)` | Set the environment variable the address references, or remove the key. |
| `price_table.replace_conflict` | `config: price_table: replace_file and replace_url are mutually exclusive` | Keep one of `price_table.replace_file` and `price_table.replace_url`. See [`price_table`](/reference/workflow-config/#price_table). |
| `price_table.replace_file` | `config: price_table.replace_file: expected string, got <type>` / `config: price_table.replace_file: resolved to empty (check environment variable)` / `config: price_table.replace_file: <reason>` | Write the path as a string, set the environment variable it references, or fix the path or the file. `<reason>` is a read error or says the file is not a valid price table: it is not a JSON object, a rate is not a finite non-negative number, or no entry carries a rate. Sortie does not price from the built-in table instead. See [`price_table`](/reference/workflow-config/#price_table). |
| `codex.approval_policy.interactive` | `codex.approval_policy is set to a value that lets the agent stop and ask for approval, and an unattended run has no one to answer; only "never" is supported` | Set `codex.approval_policy: never`, or remove the field. See [Codex validate-time checks](/reference/adapter-codex/#validate-time-checks). |
| `claude-code.permission_mode.interactive` | `claude-code.permission_mode is set to a value that lets the agent stop and ask for approval, and an unattended run has no one to answer; only "bypassPermissions" is supported` | Set `claude-code.permission_mode: bypassPermissions`, or remove the field. See [Claude Code validate-time checks](/reference/adapter-claude-code/#validate-time-checks). |
| `agent-client-protocol.args.wrong_type`, `agent-client-protocol.args.empty_element` | `args` is not a list, an element is not a string, or an element is empty. A message names the key and the element's index, never a value. | Write `args` as a list of non-empty strings. See [`args`](/reference/adapter-agent-client-protocol/#args). |
| `agent-client-protocol.env.wrong_type`, `agent-client-protocol.env.invalid_name` | `env` is not a mapping, an entry is not a string, or a name is not a usable environment variable name | Write `env` as a mapping of valid variable names to string values. See [`env`](/reference/adapter-agent-client-protocol/#env). |
| `agent-client-protocol.permissions.wrong_type`, `agent-client-protocol.permissions.invalid_value` | `permissions: accepted values are "deny-all" and "approve-all"`, or a type fault naming the key | Write `deny-all` or `approve-all`, or remove the key. See [`permissions`](/reference/adapter-agent-client-protocol/#permissions). |
| `agent-client-protocol.effort.wrong_type`, `agent-client-protocol.mcp_config.wrong_type` | A type fault naming the key | Write the value as a string. See [validate-time checks](/reference/adapter-agent-client-protocol/#validate-time-checks). |
| `agent-client-protocol.config_options.wrong_type` | `agent-client-protocol.config_options must be a mapping of session option ids to values` / `agent-client-protocol.config_options.<id> must be a string` | Write `config_options` as a mapping of option ids to string value ids. See [`config_options`](/reference/adapter-agent-client-protocol/#config_options). |
| `dispatch.agent.missing_block` | `<selector> selects agent kind "<kind>", but the workflow front matter carries no "<kind>" settings block; add a top-level "<kind>:" block for that kind, or write "<kind>: {}"` / `<selector> selects agent kind "<kind>", but the "<kind>" key in the workflow front matter holds <found> where a block of settings was expected; write the kind's settings as keys under "<kind>:", or write "<kind>: {}"` | Add a top-level block for the named kind, or turn the existing value into a mapping. `<kind>: {}` or a bare `<kind>:` key is enough. Fires only when `dispatch.default.agent` or a `dispatch.rules[i].agent` names a registered kind that differs from the top-level `agent.kind`. The first message is skipped when every selector of that kind is a rule that carries its own `<kind>` settings block, since no attempt reads the top-level block alone; the second fires whenever the top-level key holds a value that is not a mapping. An unregistered kind is reported separately as `agent_adapter`, and `agent.kind` itself is never covered. |
| `dispatch.stage.collision` | `dispatch rule "<name>" (dispatch.rules[<i>].stage): stage label "<label>" collides with <source>; a stage label must not equal a tracker state or a label Sortie applies to issues` | Rename the rule's `stage` label so that it differs, ignoring case, from the value `<source>` names: an active or terminal state (the tracker adapter's fallback list counts when `tracker.active_states` or `tracker.terminal_states` is empty), `tracker.handoff_state`, `tracker.in_progress_state`, `tracker.no_change_state`, a `reactions.<kind>.escalation_label`, or the parking label (`reactions.review_comments.escalation_label`, else `needs-human`). One line is reported for each staged rule and each value it equals. See [`dispatch`](/reference/workflow-config/#dispatch). |
| `config.dispatch.candidate_order` and below | `config: dispatch.candidate_order<...>: <message>` | Fix the entry the field names. See [candidate order errors](/reference/workflow-config/#candidate-order-errors). |
| `config.dispatch.rules[<i>].match.priority` | `config: dispatch.rules[<i>].match.priority: expected a priority name, a list of names, or one of eq, in, lt, lte, gt, gte` | Write a priority name, a list of names, or a map with one operator. See [priority conditions](/reference/workflow-config/#priority-conditions). |
| `config.dispatch.partials` | `config: dispatch.partials: expected a list of paths, got <type>` | Write `dispatch.partials` as a list of paths, or remove the key. See [partials](/reference/workflow-config/#partials). |
| `config.dispatch.partials[<i>]` | `config: dispatch.partials[<i>]: expected a path, got <type>` / `config: dispatch.partials[<i>]: expected a path, got no value` / `config: dispatch.partials[<i>]: needs a path` | Write entry `<i>` as a non-empty string: a file path or a glob pattern. |
| `config.dispatch.partials[<i>]` | `config: dispatch.partials[<i>]: partial path must be relative to WORKFLOW.md` / `config: dispatch.partials[<i>]: partial path escapes the workflow directory tree` / `config: dispatch.partials[<i>]: partial <path> escapes the workflow directory tree` | Write the entry as a path relative to the directory that holds `WORKFLOW.md`, without a leading `/` or `~`, and keep it inside that directory. The last form means a file the entry selects is a symlink whose target lies outside the directory. Point the link at a file inside it. See [partials](/reference/workflow-config/#partials). |
| `config.dispatch.partials[<i>]` | `config: dispatch.partials[<i>]: matches no file` / `config: dispatch.partials[<i>]: malformed glob pattern: <details>` | Correct the pattern so it selects at least one file. Files whose names start with a dot are skipped unless the last path segment of the pattern starts with one. |
| `config.dispatch.partials[<i>]` | `config: dispatch.partials[<i>]: cannot read partial <path>: <details>` / `config: dispatch.partials[<i>]: partial <path> must be a regular file` | Create the missing file or fix its permissions, or remove a directory or other special file from the selection. |
| `template_parse` | `template parse error in <file>: read partial: <details>` / `template parse error in <file>: partials must not carry front matter` | Make the file readable, or remove the `---` front matter block from the partial. A partial holds only `define` blocks. A pattern that selects `WORKFLOW.md` raises the front matter error, so narrow the pattern. See [partials](/reference/workflow-config/#partials). |
| `template_parse` | `template parse error in <file> (line <n>): only define blocks, white space, and comments may appear outside a define block` | Move the text or action in the partial into a `define` block. A `dispatch.partials` pattern that selects a prompt template file raises this error too, so narrow the pattern. |
| `template_parse` | `template parse error in <file> (line <n>): template "<name>" is already defined in <file>` / `template parse error in <file> (line <n>): template name "prompt" is reserved for the prompt template` | Keep one definition of `<name>` across the partials and the template, and do not name a block in a partial `prompt`. `<file>` in the first position holds the later definition. |
| `template_parse` | `template parse error in <file> (line <n>): calls template "<name>", which is not defined` / `template parse error in <file> (line <n>): calls template "<name>", which is not defined, reached from <file>` | Define `<name>` in a partial or in the template, or correct the name in the call. Every branch is checked, including one no issue takes. The first `<file>` holds the call, and the second names the template that reaches it. See [partials](/reference/workflow-config/#partials). |
| `template_parse` | `template parse error in <file> (line <n>): template: <name>:<n>: <details>` | The template text is not valid: an unclosed action, a mismatched delimiter, or an unknown function. Open `<file>` at the line the message gives. The `(line <n>)` part is absent when the line is unknown. See [how to write a prompt template](/guides/write-prompt-template/). |
| `agent.kind.session_resume` | `<kind>.<key> stops this agent kind from resuming a session across separate agent launches, but Sortie resumes an issue's earlier session on a continuation, including one queued before a restart, and on the retry after a stall while Sortie keeps running, and every such turn fails. Change <kind>.<key>, or use an agent kind that can resume a session.` | Change the named key, or select an agent kind that resumes sessions. `claude-code.session_persistence: false` is the only value any built-in adapter declares this way; remove it or set it to `true`. See [Claude Code validate-time checks](/reference/adapter-claude-code/#validate-time-checks). |

Preflight validation reports all failures at once in a single `dispatch preflight failed: ...` line.

The [`sortie validate`](/reference/cli/#validate) subcommand runs the checks named in the first column without starting the orchestrator, and additionally emits [advisory warnings](/reference/cli/#advisory-warnings) for front matter issues (unknown keys, sub-keys, type mismatches), template problems (dot-context misuse in `{{ range }}`/`{{ with }}`, unknown variables, unknown sub-fields), and a configuration value that cannot reach the agent it is written for. Use it in CI pipelines or pre-commit hooks to catch configuration errors, typos, and template mistakes before deployment.

### Server settings

Accepted values of each key are in [`server`](/reference/workflow-config/#server). A reload that fails a check named here, other than `config.server.port` and `config.server.host`, keeps the previous configuration and logs `workflow reload rejected by validation`.

| Check | Log output | Action |
|---|---|---|
| `config.server.trust_network`, `config.server.allow_insecure_transport`, `config.server.metrics_anonymous` | `config: server.<key>: expected boolean, got <type>` | Write `true` or `false` without quotes, or remove the key. |
| `config.server.allowed_hosts` | `config: server.allowed_hosts: expected list, got <type>` | Write the names as a list, such as `allowed_hosts: [sortie.internal]`. |
| `config.server.allowed_hosts[<i>]` | `config: server.allowed_hosts[<i>]: expected a host name without scheme, port, or path` | Reduce entry `<i>` to the host name, `sortie.internal` rather than `https://sortie.internal:7678/`. |
| `config.server.public_url` | `config: server.public_url: expected an absolute http or https URL with a host` | Write the whole address, scheme included, such as `https://sortie.example.com`. |
| `config.server.trusted_proxies` | `config: server.trusted_proxies: expected list, got <type>` | Write the addresses as a list, such as `trusted_proxies: ["10.0.0.0/8"]`. |
| `config.server.trusted_proxies[<i>]` | `config: server.trusted_proxies[<i>]: expected an IP address or a CIDR range without a zone` | Replace entry `<i>` with an IP address or a range. A host name is not accepted, nor is an IPv6 address with a `%` zone. |
| `config.server.tls` | `config: server.tls: expected map, got <type>` | Write `tls` as a map with `cert_file` and `key_file`. |
| `config.server.tls.cert_file`, `config.server.tls.key_file` | `config: server.tls.cert_file: must be set together with server.tls.key_file` / `config: server.tls.key_file: must be set together with server.tls.cert_file` | Add the key that the message names first, or remove both. |
| `config.server.tls.cert_file`, `config.server.tls.key_file` | `config: server.tls.<key>: expected string, got <type>` / `config: server.tls.<key>: expected a file path, got an empty string` | Write the path as a string. An unset environment variable in the value also reads as an empty string. |
| `config.server.port` | `server port configuration error` with `error="invalid server.port value <n>: must be between 0 and 65535"`, `error="invalid server.port value: unsupported type <type>, must be an integer"`, or `error="invalid --port value <n>: must be between 0 and 65535"` | Set the port to an integer from `0` to `65535`, without quotes. `0` turns the HTTP server off. |
| `config.server.host` | `server host configuration error` with `error="invalid server.host value \"<value>\": not a valid IP address"`, `error="invalid server.host value: unsupported type <type>, must be a string"`, or `error="invalid --host value \"<value>\": not a valid IP address"` | Set the address to an IP address such as `127.0.0.1` or `0.0.0.0`. A name is refused, `localhost` included. |
| none (`sortie validate` reports nothing) | `http server listen failed` with `addr` and `error`, for example `error="listen tcp 127.0.0.1:7678: bind: address already in use"` | Free the port or set another with `server.port` or `--port`. This stops the start when the port is set explicitly. On the default port, Sortie logs `http server listen failed; running without HTTP server` and runs without the dashboard and the API. |

### TLS certificate files

`failed to load the TLS certificate` does not stop a start. Sortie runs, but every HTTPS connection fails until both files load. Sortie reads the files again every minute, so the fix needs no restart. When a certificate was loaded before (`serving_previous=true`), Sortie keeps serving that one. The `error` attribute holds the reason:

| `error` | Action |
|---|---|
| `server.tls.cert_file: no such file or directory` / `server.tls.key_file: no such file or directory` | Correct the path. A relative path starts at the directory of the workflow file. |
| `server.tls.cert_file: permission denied` / `server.tls.key_file: permission denied` | Let the account that runs Sortie read the file. |
| `tls: private key does not match public key` | Set `key_file` to the key that belongs to the certificate. |
| `tls: failed to find any PEM data in certificate input` | Provide the certificate in PEM format. Any other message without a key name also means that the content of a file is not usable. |

### Database already in use

One running Sortie uses a [database](/reference/state-machine/#one-sortie-per-database) at a time. A second one waits up to 5 seconds, then prints the refusal to stderr and exits. With JSON logs, the refusal is one `ERROR` record whose `msg` holds the same sentences. `sortie validate` does not check this.

| Message | Meaning | Action |
|---|---|---|
| `Another project is using this database, so this one did not start.` | The running Sortie has another tracker kind or `tracker.project`, or neither workflow sets `tracker.project` and the workflow files differ. The lines `Used by:` and `This one:` name both workflow files, and the process and machine of the running one. | Give this project its own database with [`db_path`](/reference/workflow-config/#db_path), or with [`SORTIE_DB_PATH`](/reference/environment/) if that variable is set. The message suggests a file name. |
| `This project is already running, so this second Sortie did not start.` | The running Sortie works on the same project, from the same workflow file or another one. | To replace the running one, stop it and wait until it has ended, which can take about two minutes. If both select different issues, give this one its own database as the message describes. |
| `Another Sortie is using this database, so this one did not start. It is probably a sortie admin command.` | The process that holds the database left no description of itself, as a [`sortie admin`](/reference/cli/#admin) command does while it works on a stopped Sortie. | Start again when the other process has finished. |
| `Sortie did not start, because it could not lock <path>.lock: <reason>.` followed by `Sortie needs a real directory there that its account can write to, on a disk that supports file locks.` | Sortie could not find out whether the database is in use. `<reason>` is, for example, `permission denied`, `is a symbolic link`, `is not a directory`, or `is not a plain file`. | Make `.sortie` beside the database an ordinary directory that the account running Sortie can write to, and give that account the lock file. If the disk does not support file locks, move the database to one that does. |

See [a second Sortie won't start](/guides/troubleshoot-common-failures/#a-second-sortie-wont-start) for the usual causes.

### Database, setup, and authentication state

`sortie validate` reports none of these.

| Log output | Meaning | Action |
|---|---|---|
| `failed to open database` with `error` | The database file cannot be created or opened. The error ends with the reason, such as `no such file or directory`, `permission denied`, or `file is not a database (26)`. | Create the missing directory, give the account that runs Sortie access to it, or point `db_path` at a Sortie database. |
| `failed to migrate database` with `error="database has migration <n>, but this binary only knows up to <m>` and `refusing to run against a newer schema` | A newer release of Sortie has opened this database, and this older one cannot use it. | Start the newer release, or restore the copy from before the upgrade as in [go back to the previous version](/guides/turn-on-sign-in/#go-back-to-the-previous-version). |
| `failed to migrate database` with any other `error` | The database could not be brought to the format of this release. | Fix the cause in `error`, such as a full disk or a file the account that runs Sortie cannot write to, then start again. |
| `failed to prepare setup` with `error="SORTIE_SETUP_TOKEN needs 32 to 256 characters from A-Z, a-z, 0-9, and -._+/="` | The variable holds a malformed setup token. The check runs on a new installation that serves an HTTP port and has no administrator. | Set [`SORTIE_SETUP_TOKEN`](/reference/environment/#setup-variables) to a value of that form, for example the output of `openssl rand -hex 32`, or unset it. |
| `failed to prepare setup` with an `error` that starts with `start setup:` | The setup token could not be saved in the database. | Fix the cause in `error`, such as a full disk or another program that holds the database, then start again. |
| `failed to read authentication state` or `failed to open database for authentication`, with `error` | Sortie cannot tell whether sign-in is on, so it does not start. | Fix the cause in `error`. If the file is damaged, restore a copy of the database. |

### Access declaration

A wrong key or value in the [`access` block](/reference/workflow-config/#access) fails the load, and `sortie validate` reports it. The message names the key, as in `access.service_accounts[0].tokens[0].secret: expected a variable reference written as $NAME or ${NAME}`. It does not repeat the value.

A fault in a secret shows at start alone. The log record is `failed to apply the access declaration`, and its `error` lists every faulty entry by its key. Nothing is changed.

| `error` contains | Meaning | Action |
|---|---|---|
| `variable NAME is not set` | The process environment lacks the variable. A `.env` file does not supply it. | Give the variable to the Sortie process. |
| `read secret file:` | The file is missing or cannot be read. | Correct the path, mount the file, or give the Sortie account read access. |
| `is empty` | The variable or file holds nothing but white space. | Deliver the token. |
| `does not hold a service account token` | The value is not a complete service account token, for example a truncated one or a personal token. | Deliver a value that [`sortie admin token generate`](/reference/cli/#admin) printed. |
| `hold the same value` | Two entries resolve to one token. | Generate a separate token for each entry. |

### `sortie admin` and `sortie stats`

These messages follow `sortie admin: ` or `sortie stats: `, and the command exits with status `1`. A `sortie admin` message about the database also says `so nothing changed`.

| Message contains | Meaning | Action |
|---|---|---|
| `env file "<path>" does not exist, so nothing changed.` | `sortie admin` got an `--env-file` that is empty or names a missing file. | Correct the path, or leave the flag out. |
| `there is no database at <file>` | The settings lead to a path without a database. | Give the command the settings of the running Sortie. If Sortie has not started yet, start it once. |
| `no permission to read <file>` | The account cannot read the database or, on Linux and macOS, its `-wal` or `-shm` file. | Run the command as the account that runs Sortie, or as `root`. |
| `SQLite has to create a file beside the database to read it, and this account may not` | The account cannot write to the directory of the database. | Run the command as the account that runs Sortie. |
| `The account may have been created or may still be created` | `user create` or `service-account create` got no answer. | Repeat it. If the name is taken, the first try may have worked, so check with `sortie admin user list` or `sortie admin service-account list`. |
| `The token may have been issued or may still be issued` | `token create` or `personal-token create` got no answer. | Run the matching `list` command first, and revoke a token that you did not receive. |

---

## Tracker errors

Errors from tracker adapter API calls. They appear in logs with the format `tracker: <kind>: <message>`.

Three are configuration errors (before any API calls). Six occur at runtime during polling, state transitions, or issue fetches.

### Configuration errors

| Error kind | Description | Retryable | Operator action |
|---|---|---|---|
| `unsupported_tracker_kind` | The `tracker.kind` value has no registered adapter. | No | Set `tracker.kind` to a registered kind. The startup error names every kind the binary registers. |
| `missing_tracker_api_key` | The `tracker.api_key` field resolved to empty after environment variable expansion. | No | Set the environment variable (e.g., `SORTIE_JIRA_API_KEY`). |
| `missing_tracker_project` | The `tracker.project` field is absent and the adapter requires it. | No | Add `project` to the `tracker` section in WORKFLOW.md. |

### Runtime errors

| Error kind | Description | Retryable | Backoff | Operator action |
|---|---|---|---|---|
| `tracker_transport_error` | Network or connection failure (DNS, TCP timeout, TLS). | Yes | Exponential | Check network connectivity to the tracker endpoint. |
| `tracker_auth_error` | Authentication or authorization failure (HTTP 401/403). | No | - | Verify API key or token and check account permissions. |
| `tracker_api_error` | Non-200 HTTP response from the tracker, including rate limiting and 5xx server errors. | Yes | Exponential | Check tracker service status. Usually self-resolves; investigate if persistent. |
| `tracker_not_found` | The requested resource does not exist (HTTP 404). | No | - | Verify the project key and issue identifiers in your configuration. |
| `tracker_payload_error` | Malformed or unexpected response body from the tracker. | No | - | Check tracker API version compatibility. |
| `tracker_missing_end_cursor` | Pagination integrity error: expected cursor missing from response. | Yes | Exponential | Usually transient. If persistent, [report a bug](https://github.com/sortie-ai/sortie/issues). |

---

## Agent errors

Errors from agent adapter sessions. They appear in logs with the format `agent: <kind>: <message>`.

| Error kind | Description | Retryable | Backoff | Operator action |
|---|---|---|---|---|
| `agent_not_found` | Agent command or binary not found in `PATH`. An exit code `127` reports this kind only once the agent has written output; an agent that exits `127` before it responds, a remote binary missing from `PATH` included, reports the [early exit report](#early-exit-report) under `port_exit` instead. | Yes | Exponential | Sortie [retries with backoff](#retry-behavior), so the issue starts again once the host is fixed. Install the agent binary, or set `agent.command` in WORKFLOW.md. For SSH workers, install the agent on the remote host. A malformed `agent-client-protocol` setting also reports this kind, with the text of the matching check in the [startup and configuration errors](#startup-and-configuration-errors) table. |
| `invalid_workspace_cwd` | The workspace path does not exist, is not a directory, or has become a symbolic link. Sortie re-checks the path under this error kind immediately before every agent subprocess launch: session start, every turn, and auxiliary commands such as credential verification. Hooks re-check the same path but report through the separate [`hook validate`](#hook-errors) error instead. | Yes | Exponential | Sortie retries with backoff. Check `workspace.root` permissions and available disk space. If the path is a symbolic link, find what replaced the directory (a hook script, a cleanup job, a manual `ln -s`) and remove the link. |
| `response_timeout` | Startup or synchronous communication timed out before the agent responded. On `agent-client-protocol`, this includes the request that sets a configured `model`. | Yes | Exponential | Increase [`agent.read_timeout_ms`](/reference/workflow-config/) if persistent. |
| `turn_timeout` | A turn, including a self-review turn, exceeded the configured [`agent.turn_timeout_ms`](/reference/workflow-config/) and the adapter reported it cancelled. A turn that completed or failed on its own keeps its own outcome, even when it finished after the deadline. | Yes | Exponential | Increase the timeout, or simplify the task so the agent finishes faster. |
| `port_exit` | Agent subprocess exited unexpectedly (non-zero exit code, pipe failure, crash, or death by a signal Sortie did not send, in which case the message names the signal), or the runtime reported no turn outcome and the adapter had no per-turn process exit to observe. An agent that exits before it responds, whatever its exit status, reports the [early exit report](#early-exit-report): its exit status and the end of what it wrote to standard error. | Yes | Exponential | Read the message. An early exit report quotes the agent's own explanation, such as a switch in `agent.command` it does not accept, a credential it rejects, or an interpreter it cannot find. For SSH workers, exit code `255` indicates an SSH connection failure. Check connectivity and verify the host is in `worker.ssh_hosts`. |
| `response_error` | Agent returned a protocol-level error response. On `agent-client-protocol`, also a configured `model` that the session does not offer, the runtime refuses, or the session does not report as current. | Yes | Exponential | Check agent version compatibility with Sortie. For a `model` failure, the message names the model and says which of these happened; see [`model`](/reference/adapter-agent-client-protocol/#model). |
| `turn_failed` | Agent turn completed with a failure status (the agent reported its own failure), or the agent exited with code `0` after writing output, without reporting a turn outcome and without producing evidence that the model did any work this turn. | Yes | Exponential | Review the agent output in Sortie's logs for failure details. For no-output failures, check WARN-level logs for the agent's stderr content. Common causes include MCP config parse errors and missing model configuration. |
| `turn_cancelled` | Turn was cancelled (reconciliation kill, stall detection, the [`agent.max_tokens`](/reference/workflow-config/#agent) or [`agent.max_cost_usd`](/reference/workflow-config/#agent) in-flight check, or shutdown). The adapter sees one cancellation signal in every case and cannot tell them apart; the run's recorded status can. Also reported when that cancellation ends a `codex` or `agent-client-protocol` session start before its agent runtime began running. | No | - | Expected during reconciliation. No action needed unless frequent outside of shutdown. A run recorded `budget_stopped` was the token or money ceiling, not reconciliation. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue). |
| `turn_refused` | The runtime declined to continue the turn and reported so through its own protocol; everything from the declined point onward is excluded from what a later attempt sees, so a retry resumes a different conversation rather than the same one. Reported by the [Agent Client Protocol adapter](/reference/adapter-agent-client-protocol/#turn-disposition). | No | - | Sortie releases the claim and, for an ordinary run, [parks the issue](/reference/state-machine/#runs-that-wait-for-a-person) until a person releases it. Read the run's own output for what the runtime declined and why; narrow the task or the prompt so the same input does not draw the same refusal. |
| `turn_token_limit` | A turn ended because the prompt, the conversation, or an answer reached a token limit of the model. Reported by the [Claude Code](/reference/adapter-claude-code/#turn-outcome), [Codex](/reference/adapter-codex/#error-category-mapping), and [Agent Client Protocol](/reference/adapter-agent-client-protocol/#token-limits) adapters, each for the endings its reference lists. Any other ending keeps the outcome it would otherwise have. | No | - | Sortie [parks the issue](/reference/state-machine/#token-limit-parks) until a person releases it; see [what to do](/guides/troubleshoot-common-failures/#an-issue-is-parked-at-a-model-token-limit). A label command run releases the claim instead, and so does a run whose issue is in a terminal state. A [self-review](/guides/configure-self-review/) turn that reports it ends the review phase and does not park the issue. |
| `usage_limit` | The agent provider refused the work because an account allowance is used up. This is a limit on the account, not on the size of one conversation. Reported by the Claude Code, Codex, and Agent Client Protocol adapters, the last for the runtimes whose refusal it recognizes. | Yes | Waits for the reported reset; exponential when none is reported | None when a reset is reported; see [wait for a provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit). |
| `turn_request_limit` | The runtime ended the turn because its own request or turn budget within the session was exhausted. Reported by the [Agent Client Protocol adapter](/reference/adapter-agent-client-protocol/#turn-disposition). | Yes | Exponential | A fresh turn starts a new budget on the runtime's side; if this recurs, the task likely needs more turns than the runtime allows per session. |
| `turn_outcome_unknown` | The runtime ended the turn reporting an outcome this client could not interpret: an unrecognized stop reason, a `cancelled` outcome neither side asked for, or a line exceeding the connection's own bound. Reported by the [Agent Client Protocol adapter](/reference/adapter-agent-client-protocol/#turn-disposition). | No | - | Sortie releases the claim and, for an ordinary run, [parks the issue](/reference/state-machine/#runs-that-wait-for-a-person) until a person releases it. Check the agent's own logs for what it reported; this is the runtime producing something the adapter does not yet recognize, not necessarily a failed turn. |
| `turn_input_required` | The agent asked for a decision only a person could give: a genuine question, or a permission the adapter had no way to refuse and let the turn continue. Sortie refuses rather than answering on a person's behalf, and ends the attempt instead of waiting. The claim is released, an ordinary run [parks the issue](/reference/state-machine/#runs-that-wait-for-a-person), and the run is recorded with status `needs_person` rather than `failed`. | No | - | Read the `notification` event that precedes it: it names what the agent asked for. Then either satisfy the request outside the run (widen the sandbox, supply the missing decision in the issue or the prompt template) or narrow the task so the agent does not need it. Reconfiguring the agent does not remove this ending; every runtime is already launched non-interactively. |
| `turn_incomplete` | The runtime ended the turn with a clean exit but without the task-completion report its own protocol defines, so the turn stopped short of the work it was given. No built-in kind that launches a runtime reports it; the `mock` kind reports it for a simulated turn whose canned outcome is `incomplete`. | Yes | Exponential | No action needed: the outcome is simulated. |
| `credential_unverified` | Either the credential check failed, or the runtime refused its credential during a working turn. Before the working session's first turn, a worker attempt that holds no fresh proof of its agent setup sends one fixed request through a short-lived session of its own; the runtime refused it, never answered it, or otherwise failed to complete it. During a working turn, Claude Code, Codex, and `agent-client-protocol` runtimes that report an authentication failure in their own structured form end the turn with this kind and a message that reads `the agent runtime refused its credential:` followed by the runtime's own text. See [credential verification](/reference/workflow-config/#credential-verification) for what runs and when. | Yes | Exponential | Read the message: it names why the request failed. A stored login or API key that has expired or been revoked needs refreshing; see the [environment variables reference](/reference/environment/#agent-runtime-variables) for what each kind reads. |

This same check can also fail under an error kind of its own instead of `credential_unverified`. A failure that keeps the check from even starting its session, a missing agent binary (`agent_not_found`) or an invalid workspace path (`invalid_workspace_cwd`) most commonly, reports that kind unchanged, because the problem has nothing to do with the credential.

An agent that exits before it responds reports the [early exit report](#early-exit-report) under `port_exit`, including one that rejects its credential only by printing a message and exiting: the message it printed is the diagnosis.

And once the check's one request is running, a cancelled turn (`turn_cancelled`), a usage-limit refusal (`usage_limit`), or an SSH connection failure (`port_exit`) also keeps that kind, because it already says something more specific than a credential failure would. A token limit, a refusal, a request for input, or an unreadable outcome is the exception. The check sends nothing of the issue, so these come from the host's setup, and the check reports `credential_unverified`, which is retried.

Every other way the request can fail to complete becomes `credential_unverified`: a retryable failure of a different kind, and, regardless of what else was happening, the request simply taking too long to answer.

Failure text is uniform across coding agents. A turn that exits `0` having written output, but no evidence that the model did any work, reports `agent exited without producing output`, followed by the signals the adapter looked for and did not find.

An adapter that reads both model-authored content and tool-call activity reports `agent exited without producing output: no message from the agent and no tool call`, which covers `claude-code`. A non-zero exit after the agent wrote output reports `exit code N`, except exit code `127`, which reports `agent_not_found`.

A runtime that reported no turn outcome and gave the adapter no process exit to observe reports `runtime reported no turn outcome`. A `turn_incomplete` turn reports `agent stopped without reporting the task complete`, followed by the adapter's own detail when it has one.

### Early exit report

An agent that exits before it responds is reported the same way on every agent kind, on the credential check and on a working turn alike. The error kind is `port_exit`, retried with exponential backoff, and the message reads `the agent runtime exited before responding: <status>`. `<status>` is `exit status N`, or `signal: <name>` for a process ended by a signal Sortie did not send. The rest of the error text is the end of what the agent wrote to standard error:

```
agent: port_exit: the agent runtime exited before responding: exit status 2: error: unknown option '--sortie-unknown-switch'
```

| Property | Value |
|---|---|
| Line separator | A pipe with a space on either side, between the standard-error lines, which are joined into one line |
| Size bound | The last 8 KiB of that line |
| Cut marker | A leading `[earlier output omitted]` when the bound, or the collector's own line limit, dropped earlier output |
| Nothing readable | `no standard-error output` in place of the text |
| Cleaning | Escape sequences and control characters removed; known credentials shown as `[redacted]` (see [secrets and credential handling](/concepts/security/#secrets-and-credential-handling)) |
| SSH connection failure | A remote launch whose `ssh` exits `255` reports the SSH connection failure instead |

What counts as responding depends on how the agent kind runs its runtime. A kind that starts a new process for every turn has responded once it writes a line on standard output that its adapter accepts as a response: a line the adapter's decoder parses as a protocol message (`claude-code`).

A line the decoder rejects is not a response, so a turn whose process exits before an accepted line takes this report whatever its exit status, `0` and `127` included, even if it wrote other, unreadable output first.

A kind that keeps one process for the whole session has responded once its startup handshake completes, so a runtime that exits during the handshake takes this report. Each agent adapter reference names its kind's subprocess model and output format. A process Sortie stopped itself, on cancellation, a timeout, or shutdown, is never reported this way.

---

## Workspace errors

Errors during workspace preparation, hook execution, and the control-file writes that follow.

### Path errors

Format: `workspace <op>: <details>`

Occur when Sortie prepares the per-issue workspace directory.

| Operation | Meaning | Operator action |
|---|---|---|
| `sanitize` | Issue identifier contains characters invalid for a directory name. | Check that your tracker returns clean identifiers. |
| `resolve` | Workspace root path resolution failed (e.g., `~` expansion). | Verify `workspace.root` is a valid, absolute-resolvable path. |
| `containment` | The computed workspace path escapes the workspace root. This is a security violation. An identifier like `../../etc` was used. | Investigate the issue identifier in your tracker. This should not happen with legitimate data. |
| `create` | Directory creation failed (permission denied, disk full). | Check filesystem permissions and available disk space on `workspace.root`. |
| `stat` | Filesystem stat failed on the workspace path. | Check that the path exists and is accessible. |
| `conflict` | Directory already exists when Sortie expected to create a fresh workspace. | A previous run may not have cleaned up. Remove the conflicting directory manually, or check `before_remove` hook behavior. |

### Hook errors

Format: `hook <op>: <details>`

Occur when lifecycle hook scripts (`after_create`, `before_run`, `after_run`, `before_remove`) execute.

| Operation | Meaning | Operator action |
|---|---|---|
| `validate` | Empty script body, invalid timeout (non-positive `hooks.timeout_ms`), or the workspace directory fails re-verification immediately before the hook starts (missing, not a directory, or replaced with a symbolic link). | Fix your hook script or set a valid `hooks.timeout_ms`. For a failed workspace re-verification, find what replaced or removed the directory between workspace preparation and the hook's start. |
| `start` | Failed to spawn the hook subprocess (missing shell, permission denied), or, on Windows, to resume it after Sortie assigned it to its Job Object. | On POSIX, check that `/bin/sh` exists and is executable. On Windows, check that `cmd.exe` is available. |
| `run` | Script exited with non-zero exit code. The failure WARN record carries the script's combined stdout and stderr under `hook_output` (the last 8 KiB). | Read `hook_output` on the WARN record to diagnose the script failure. |
| `timeout` | Script exceeded [`hooks.timeout_ms`](/reference/workflow-config/), or the run it belongs to was cancelled, whether before the script began executing or while it ran. | Increase `hooks.timeout_ms`, or make the hook script faster. |

Hook errors in `after_create` prevent the worker from starting. The error is retryable. Hook errors in `before_remove` are logged but ignored; workspace cleanup still proceeds.

### Control-file errors

Format: `mcp config generation: <details>`

Occur while the worker writes the MCP tool-server configuration (`.sortie/mcp.json` and `.sortie/.gitignore`), after the workspace is ready but before the agent session starts.

| Detail | Meaning | Operator action |
|---|---|---|
| `<workspace path>: is a symbolic link` | The workspace directory itself was replaced with a symbolic link after Sortie prepared it. Sortie refuses to write `.sortie/mcp.json` through it. | Find and remove whatever replaced the workspace directory with a symlink (a hook script, a prior agent action), then retry. |
| `<workspace path>: is not a directory` | The workspace path exists as a regular file or other non-directory entry. | Remove whatever occupies the workspace path so Sortie can use it as a directory again. |
| `<workspace path>: lstat <workspace path>: no such file or directory` | The workspace directory was removed after Sortie prepared it. | Find what removed the workspace directory between hook execution and this write, then retry. |
| `<workspace path>: changed while being opened` | The workspace directory was replaced between the check and the write (a race, not a stable misconfiguration). | Retry. If it recurs, find what is swapping the workspace directory concurrently with Sortie. |
| `.sortie: is a symbolic link` | `.sortie` in the workspace is a symbolic link rather than an ordinary directory. Sortie refuses to write through it. | Find and remove whatever replaced `.sortie` with a symlink (a hook script, a prior agent action), then retry. |
| `.sortie: is not a directory` | `.sortie` exists as a regular file, not a directory. | Remove the file so Sortie can create `.sortie` as a directory. |
| `.sortie: changed while being opened` | `.sortie` was replaced between the check and the write (a race, not a stable misconfiguration). | Retry. If it recurs, find what is rewriting `.sortie` concurrently with Sortie. |

Every detail above appears after an `open .sortie directory: ` prefix in the full message. This error is retryable with exponential backoff. A run blocked this way never reaches the agent session.

Workspace preparation on the next attempt recreates a workspace directory that is missing (`after_create` runs again if configured), so that specific cause usually clears on its own; a workspace path still occupied by a symbolic link or another non-directory entry is rejected there instead, as a `workspace conflict` error (see [Path errors](#path-errors) above), so retries continue failing, under that different error, until the entry is removed by hand.

---

## Worker exit kinds

Not errors per se, but essential for understanding session outcomes. Appear in logs as `worker exiting exit_kind=<kind>`.

| Exit kind | Meaning | What happens next |
|---|---|---|
| `normal` | Turn loop completed without error. | If the tracker reports the issue in a terminal state: handoff suppressed, claim released. If [`handoff_state`](/reference/workflow-config/) configured and issue still active: transition attempt, claim released on success, continuation retry on failure. With a [handoff hold](/reference/reactions/#handoff-hold), the transition waits for the pull request's checks and the claim is released. Where the run's [dispatch rule](/reference/workflow-config/#dispatch) carries `next`, that exit adds the stage label of the rule `next` names instead: no tracker state write, claim released and queued retry cancelled, the other stage labels the issue carried at dispatch removed, and the next stage dispatched once a read shows the added label. It takes the handoff transition after all when the label add fails or the issue's hop count has reached `dispatch.max_consecutive_hops`; see the [state machine reference](/reference/state-machine/) for every path. If issue still active with no handoff state configured: continuation retry (1s delay). If issue no longer active: claim released. A [`.sortie/status`](/reference/agent-extensions/) soft stop suppresses the continuation retry in every case; `blocked` also suppresses the handoff transition and, where the dispatch drives issue state, parks the issue with the escalation label and holds it out of dispatch. A run whose [handoff-evidence verdict](/reference/state-machine/#handoff-evidence) withholds the handoff makes no tracker write; Sortie reads the issue state once more before recording that outcome, and unless that read reports a terminal state the run is recorded as failed rather than succeeded and takes exponential backoff instead of the one-second continuation retry. A terminal result there gives the terminal outcome above instead: handoff suppressed, claim released, no failure record and no retry. A `no-change-needed` declaration that stood through self-review is exempt from that verdict entirely (it always counts as work observed) and targets [`tracker.no_change_state`](/reference/workflow-config/#tracker) instead of `handoff_state` where that field is set and no stage hop is made; see [declaring that nothing needed changing](/reference/state-machine/#declaring-that-nothing-needed-changing). |
| `error` | Fatal error during session. | If the error is retryable: exponential backoff retry. If not: claim released immediately. A `turn_token_limit` error [parks the issue](/reference/state-machine/#token-limit-parks), and a `turn_refused`, `turn_input_required`, or `turn_outcome_unknown` error on an ordinary run [parks it too](/reference/state-machine/#runs-that-wait-for-a-person). Otherwise the issue becomes re-dispatchable on the next poll cycle. |
| `cancelled` | Cancelled (reconciliation kill, stall detection, the [`agent.max_tokens`](/reference/workflow-config/#agent) or [`agent.max_cost_usd`](/reference/workflow-config/#agent) in-flight check, or shutdown). | Claim released unless reconciliation pre-scheduled a retry. No automatic retry: reconciliation handles re-dispatch. The run is recorded `cancelled`, except when the token or money ceiling's own cancellation ends it, which is recorded `budget_stopped` with the tokens used and the ceiling, or the cost and the ceiling, in its error text. A run recorded `cancelled` carries the reason Sortie cancelled it in its error: stall detection, the issue reaching a final state or leaving the active states, or shutdown. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue). |

The logs and the run history database keep the error text as Sortie recorded it, such as `handoff withheld: absence of work observed under observed policy` or `agent turn 1: agent: turn_cancelled: turn cancelled: context canceled`. The `error` of a run and of a retry in the [HTTP API](/reference/http-api/#get-apiv1runs-run-history), and the retry's `last_error`, serve a plain sentence for a withheld handoff, an agent error, a worker stage error, a failed CI check, a budget stop, and the reason a cancelled run was cancelled, such as `Sortie stopped the session before the agent finished turn 1.` or `The agent sent no event within the stall timeout, so Sortie stopped the run.` Any other error is served as recorded.

---

## SSH worker errors

When [`extensions.worker.ssh_hosts`](/reference/workflow-config/) is configured, two exit codes carry special meaning.

| Exit code | Error kind | Meaning | Retryable | Operator action |
|---|---|---|---|---|
| `255` | `port_exit` | SSH connection failure (refused, timeout, host unreachable). | Yes (exponential) | Check SSH connectivity. Verify host is in `worker.ssh_hosts`. Retry prefers the same host but falls back to the least-loaded alternative. |
| `127` | `port_exit` | Remote agent binary not found in `PATH`, reported as the [early exit report](#early-exit-report): `exit status 127` followed by the remote shell's own message. | Yes (exponential) | Install the agent on the remote host. Verify `PATH` for the SSH user. |

---

## HTTP API errors

The JSON API returns errors in a standard envelope:

```json
{
  "error": {
    "code": "issue_not_found",
    "message": "issue identifier \"FOO-999\" not found in current state or run history"
  }
}
```

Some errors carry another member beside `code` and `message`:

| Member | Present on | Value |
|---|---|---|
| `setup` | `authentication_required`, while a new installation waits for its first administrator | How to get the setup link. `command` means `sortie admin setup-link` on the machine that runs Sortie. `file` means that the command cannot reach this Sortie, as on Windows, so the token is in the [setup file](/reference/authentication/#files-beside-the-database). |
| `user_name` | `invalid_password_length`, for an invite or reset link | Name of the user the link belongs to. |

These answers carry no `error` object:

- `404` with the text `404 page not found`, for a path that is no route.
- `400` with `Client sent an HTTP request to an HTTPS server.`, for an `http://` address while Sortie serves HTTPS itself. Use `https://`.
- `409` from the refresh, retry, check, and acknowledge requests while Sortie shuts down. Nothing changed.

### Access

These answers concern the caller and are not tied to one route. The order of the checks is in [how a request is checked](/reference/http-api/#how-a-request-is-checked), and step-by-step diagnosis is in [Sortie answers 401, 403, or 503](/guides/troubleshoot-common-failures/#sortie-answers-401-403-or-503).

| Code | HTTP status | Meaning | Operator action |
|---|---|---|---|
| `authentication_required` | `401` | The caller has no valid credential. The message tells the cases apart, as listed below. | See the messages below. |
| `insufficient_role` | `403` | The credential is valid, but the role of the user, service account, or token is too low. The message names the role, as in `This action needs the operator role.` A [caller served without a credential](/reference/authentication/#callers-without-a-credential) gets it on the routes that need the `admin` role. | Have an administrator raise the [role](/reference/authentication/#roles), or issue a token without the lower role limit. You can create a [personal token](/guides/create-personal-api-tokens/) yourself, up to your own role. For `This action is open only to sortie admin on the host that runs Sortie.`, use [`sortie admin`](/reference/cli/#admin). |
| `session_required` | `403` | An API token, of either kind and any role, called a [personal token route](/reference/http-api/#get-apiv1authtokens-list-your-api-tokens). The message is `An API token cannot manage personal tokens. Sign in with your name and password first.` | [Sign in and send the session cookie](/guides/create-personal-api-tokens/#sign-in), or run `sortie admin personal-token` on the machine that runs Sortie. |
| `host_not_allowed` | `403` | A request without a credential used a [host name](/reference/authentication/#host-names) that Sortie does not serve. The log names it in `request host is outside the allowlist`. | Add the name to `server.allowed_hosts` and restart, or send a credential. |
| `insecure_transport` | `403` | The request carried a password, link, API token, or session cookie, and Sortie could not tell that it was sent over HTTPS. Sortie did not use it. | Use an `https://` address, or `localhost` on the machine that runs Sortie. Behind a proxy, list its address range in `server.trusted_proxies` and have it send `X-Forwarded-Proto: https`. The `remedy` in the log record `credential refused over insecure transport` says which applies. See [credentials and HTTPS](/reference/authentication/#credentials-and-https). |
| `origin_required` | `403` | A state-changing request carried a session cookie but neither an `Origin` nor a `Sec-Fetch-Site` header. Nothing changed. | In a script, send an `Origin` header with the address the script calls, or send an API token instead of the cookie. In a browser, find the proxy or extension that removes the header. |
| `cross_origin_request_rejected` | `403` | A browser sent a state-changing request from a page on another origin, or one Sortie could not confirm came from its own origin. Nothing changed. | Make a reverse proxy pass on the `Host` header the browser sent, port included. The rules are in [cross-origin requests](/reference/http-api/#cross-origin-requests). |
| `authentication_unavailable` | `503` | Sortie could not read or write users, sessions, or tokens in its database. With `Sortie could not read its authentication state, so it did not serve the request.`, nothing changed. With `The request may or may not have taken effect.`, a change may have been saved. | Read `error` in the log record `failed to read authentication state` or `failed to serve identity request`. Check the disk and whether another program holds the database, then try again. After the second message, check first whether the change took effect. |

Messages of `authentication_required`:

| The message contains | Meaning | Operator action |
|---|---|---|
| `until setup is complete` | A new installation has no administrator yet. | [Set up sign-in](/guides/set-up-sign-in/), or set `server.trust_network: true` and restart. A container that shows this after every restart has no volume for its database. |
| `This request needs a valid credential. Sign in on the dashboard` | The request has no credential, or its session has ended. | Sign in, or send an API token as `Authorization: Bearer <token>`. |
| `because this store does not serve callers without one` | Sign-in is off, and the installation does not serve [callers without a credential](/reference/authentication/#callers-without-a-credential). | Send a credential, or set `server.trust_network: true` and restart. |
| `This API token is not known here, was revoked, or has expired, or its owner is disabled.` | The token is not valid on this Sortie. A password reset revokes the personal tokens of the user. A request that carries more than one API token gets this too. | [Create a new personal token](/guides/create-personal-api-tokens/), or ask an administrator for a new [service account token](/guides/create-api-tokens/). |
| `Your session ended before the token was created` | The session ended while `POST /api/v1/auth/tokens` was being served, so no token was created. | Sign in again and repeat the request. |

### Request form

| Code | HTTP status | Meaning | Operator action |
|---|---|---|---|
| `method_not_allowed` | `405` | Wrong HTTP method for the endpoint (e.g., `POST` to a `GET`-only route). | Use a method from the `Allow` header. |
| `invalid_parameter` | `400` | `GET /api/v1/runs`, `GET /api/v1/runs/issues`, `GET /api/v1/stats`, `GET /api/v1/stats/span`, or `GET /api/v1/events` rejected a query parameter: unknown, repeated, malformed, out of range, or a misordered pair of bounds. | Fix the parameter. The message names it and the rule. |
| `unsupported_media_type` | `415` | The route reads a request body, and `Content-Type` is not `application/json`. | Send `Content-Type: application/json`. |
| `body_too_large` | `413` | The request body is larger than 8 KiB. | Send only the members the route takes. |
| `invalid_body` | `400` | The request body is not one JSON object in UTF-8, has a member the route does not take, or has a value that is not a string, `null` included. An invite or reset link answers this when the body has a `name`. | Compare the body with the route in the [HTTP API reference](/reference/http-api/). Leave out optional members instead of sending `null`. |
| `internal_error` | `500` | Sortie could not encode the answer as JSON. | Read `failed to marshal JSON response` in the log, and report it as a bug. |

### Issues, runs, and dashboard actions

| Code | HTTP status | Meaning | Operator action |
|---|---|---|---|
| `issue_not_found` | `404` | Neither the current runtime state nor run history holds the issue identifier. | Check the identifier. |
| `run_events_not_retained` | `404` | `GET /api/v1/runs/{dispatch_id}/events` has no events for the run: no run carries the dispatch ID, or its events were never kept, pruned, or lost. | None for a run whose events are gone. Otherwise check the dispatch ID. |
| `history_unavailable` | `503` | Run history, statistics, or issue outcomes could not be read from the database. | Read `error` in the log record `run history request failed`. Retry after a short delay. |
| `retry_not_found` | `404` | `POST /api/v1/retries/{identifier}/run` found no scheduled retry for the identifier. | Read the current state. The retry may have started already. |
| `reaction_not_found` | `404` | `POST /api/v1/reactions/{identifier}/{kind}/check` found no pending reaction of that kind for the identifier. | Read the current state. The reaction may have ended. |
| `attention_item_not_found` | `404` | `POST /api/v1/attention/{id}/acknowledge` found no current attention item with the `id`. | Read the current state. The item may have cleared. |
| `retry_not_saved` | `500` | **Retry now**, or `POST /api/v1/retries/{identifier}/run`, could not record the request in the database. The message is `Sortie could not save the request; nothing changed`, and the retry keeps its schedule. | Read `error` in the log record `failed to record retry request`. Close a program that holds the database, or fix the disk space or file permissions, then try again. |
| `check_not_saved` | `500` | **Check now**, or `POST /api/v1/reactions/{identifier}/{kind}/check`, could not record the request in the database. The message is the same, and the check keeps its schedule. | As for `retry_not_saved`. The log record is `failed to record reaction check request`. |
| `acknowledgement_not_saved` | `500` | `POST /api/v1/attention/{id}/acknowledge` could not save the acknowledgement. Nothing changed. | As for `retry_not_saved`. The log record is `failed to persist attention acknowledgement`. |
| `retry_now_unavailable` | `503` | `POST /api/v1/retries/{identifier}/run` was not taken. Nothing changed. | Send the request again. |
| `check_now_unavailable` | `503` | `POST /api/v1/reactions/{identifier}/{kind}/check` was not taken. Nothing changed. | Send the request again. |
| `acknowledge_unavailable` | `503` | `POST /api/v1/attention/{id}/acknowledge` was not taken. Nothing changed. | Send the request again. |

### Sign-in and links

| Code | HTTP status | Meaning | Operator action |
|---|---|---|---|
| `sign_in_refused` | `401` | The name or the password is wrong, the user is disabled or has no password yet, or Sortie is making the user wait after [failed sign-ins](/reference/authentication/#names-and-passwords). The answer does not say which. | Wait 5 minutes and try once more, or have an administrator issue a [reset link](/guides/manage-users/#reset-a-password). |
| `sign_in_busy` | `503` | Too many passwords were being checked or set at once, so this request waited 5 seconds without a turn. The `Retry-After` header is `5`. A link stays usable. | Try again after a few seconds. |
| `link_not_valid` | `401` | The [setup, invite, or reset link](/reference/authentication/#setup-invite-and-reset-links) was used, was replaced by a newer one, or has expired. | Get a new link from an administrator. Without an administrator, run `sortie admin setup-link` or read the setup file. |
| `invalid_password_length` | `400` | The new password is shorter than 15 or longer than 256 characters. The link still works. | Choose a password of 15 to 256 characters. |
| `session_not_started` | `500` | The password is set and the link is used up, but Sortie could not start a session. | Sign in with the new password. If that fails too, read `failed to serve identity request` in the log. |

### Users, service accounts, and tokens

| Code | HTTP status | Meaning | Operator action |
|---|---|---|---|
| `invalid_user_name`, `invalid_service_account_name`, `invalid_token_name` | `400` | The name breaks the [name rule](/reference/authentication/#names-and-passwords) or is reserved. A token without a name gets the last code. | Choose a name that the message allows. |
| `user_name_taken`, `service_account_name_taken` | `409` | An account of the same type has this name. Letter case does not matter, and a disabled account keeps its name. | Choose another name. |
| `invalid_role` | `400` | The role is not `viewer`, `operator`, or `admin`, or the role of a personal token is above the role of its user. | Write one of these in lower case. For a personal token, stay at or below the role of the user. |
| `invalid_expiry` | `400` | `expires_at` of a token is not an RFC 3339 time, or is not in the future. | Send a time such as `2027-06-30T00:00:00Z`, or leave the member out. |
| `user_not_found`, `service_account_not_found` | `404` | No account of this type has the ID in the path. A name in place of the ID gets this too. | Take the `id` from `GET /api/v1/users` or `GET /api/v1/service-accounts`. |
| `token_not_found` | `404` | The account has no token with this ID. | Take the `id` from `GET /api/v1/service-accounts/{id}/tokens`, or from `GET /api/v1/auth/tokens` for your own tokens. |
| `user_disabled`, `service_account_disabled` | `409` | The account is disabled, so its role cannot change and it gets no link or token. | Create another account under a new name. A service account can also be enabled by naming it in the [`access` block](/reference/workflow-config/#access). |
| `declared_service_account` | `409` | The [`access` block](/reference/workflow-config/#access) manages the service account, so its role cannot change, it cannot be disabled, and it gets no token. | Change the declaration and restart Sortie. Revoking a token of the account still works. |
| `last_administrator` | `409` | The request would disable the only administrator or lower its role. | Give another user or service account the `admin` role first. |

### Setup and the sign-in switch

`sortie admin` meets these conditions and prints the message without the code. Its other messages are in the [CLI reference](/reference/cli/#admin).

| Code | HTTP status | Meaning | Operator action |
|---|---|---|---|
| `setup_required` | `409` | `No administrator exists.` Sign-in cannot be turned on, and no account can be given the `admin` role, before setup. | Open the link that `sortie admin setup-link` prints. |
| `declared_administrator` | `409` | You run `auth off` while the [`access` block](/reference/workflow-config/#access) makes a service account an administrator. | Give the account another role or remove its entry, raise `revision`, and restart Sortie. If the file no longer has the block, declare an empty `service_accounts` list with `allow_empty: true` and a `revision` that is not below the last applied one. |
| `setup_complete` | `409` | `An administrator exists.` A setup link is no longer available. | Run `sortie admin user reset NAME` for a person who cannot sign in. When only a service account is an administrator, see [how to recover access](/guides/recover-access/#only-a-service-account-is-an-administrator). |
| `invalid_setup_token` | `400` | `SORTIE_SETUP_TOKEN` in the environment of the command is malformed. | Set 32 to 256 characters from `A-Z`, `a-z`, `0-9`, and `-._+/=`, or unset the variable. |
| `no_link_address` | `409` | `Sortie serves no HTTP port now, so nobody could open the link.` | Start Sortie on a free port, with `server.port` or `--port` if the default one is taken. On a new database, that start makes a new link. It prints the link in a terminal, and its log names the file that holds the token unless the log level is `warn` or `error`. On Linux and macOS you can also run the command again while Sortie serves the port. |

For full endpoint documentation, request/response shapes, and curl examples, see [HTTP API reference](/reference/http-api/).

---

## Retry behavior

**Exponential backoff** applies to retryable errors. The next attempt is scheduled with:

```
delay = min(10000ms × 2^(attempt-1), max_retry_backoff_ms)
```

With the default `max_retry_backoff_ms` of 300,000 (5 minutes), the progression is: 10s → 20s → 40s → 80s → 160s → 300s → 300s → ...

A refusal by a provider usage limit that reports when it resets is the exception: the retry waits for that reset, past the cap, for at most 7 days.

**Non-retryable errors** release the claim immediately. The issue becomes dispatchable again on the next poll cycle if it's still in an active tracker state. The exceptions park the issue, which holds it until a person releases it. A [`turn_token_limit`](/reference/state-machine/#token-limit-parks) error parks it, and so does a [refusal, a request for input, or an unreadable outcome](/reference/state-machine/#runs-that-wait-for-a-person) of an ordinary run.

**Launch failures**, `agent_not_found` and `invalid_workspace_cwd`, are retried with the same backoff, so work resumes once the host is fixed. Under [`--once`](/reference/cli/#--once), the claim is released instead.

**Continuation retries** fire after a normal worker exit when `max_turns` was reached but the issue remains active. These use a fixed 1-second delay with no exponential backoff.

The backoff cap is configurable via [`agent.max_retry_backoff_ms`](/reference/workflow-config/) in WORKFLOW.md.
