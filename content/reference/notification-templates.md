---
title: Notification Templates Reference
linkTitle: "Notification Templates"
description: "Rules for replacing the text of Sortie chat messages and tracker comments: template syntax, functions, the values each event offers, escaping, length limits, error messages, and what stays stable across releases."
author: Sortie AI
date: 2026-12-17
weight: 25
url: /reference/notification-templates/
---
A notification template replaces the text a destination sends for an event. This page lists what a template can contain, which values each event offers, how Sortie treats those values and the output, how a mistake is reported, and which parts of the list stay stable across releases. To set up a destination and write your first template, follow [route notifications](/guides/route-notifications/).

## Where templates go

`templates` and `locale` are keys of an entry in the [`notifications`](/reference/workflow-config/#notifications) list.

| Key | Type | Meaning |
| --- | ---- | ------- |
| `templates` | map | Event type to template. The value is a string, or for an event with cases a map from case name to a string. |
| `locale` | string | A BCP 47 language tag such as `en`, `de`, or `pt-BR`. Default `en`. It selects the plural rules `plural` applies and nothing else; Sortie's own text stays English. |

```yaml
notifications:
  - kind: slack
    webhook_url: $SORTIE_SLACK_WEBHOOK_URL
    events: [session.completed, escalation.ci_failure]
    locale: en
    templates:
      session.completed: '{{ .issue }} done in {{ duration .elapsed_seconds }}'
      escalation.ci_failure:
        exhausted: '{{ .issue }}: CI still fails on {{ .ref }}'
```

- The kinds `slack`, `telegram`, `discord`, and `tracker_comment` accept both keys. Any other kind, `webhook` included, rejects them.
- A key of `templates` must be an event type the entry receives, so it must appear in the entry's `events`.
- A template replaces the whole message. There is no separate title or body, so the title line and the severity tag are yours to write or drop.
- An event, or a case under a case map, without a template keeps Sortie's text, and so does an entry without `templates`.
- On `slack`, `telegram`, and `discord` a template replaces the operator text and sees the operator view of the event. On `tracker_comment` it replaces the public text and sees the public view.
- `$VAR` references are not resolved inside `templates` or `locale`.

An event whose facts take variant shapes has cases. Its template is either a map from case name to a string, or one string for every case. A string sees only `case` and the values every case offers; a case template sees the values of its own case. The cases of each event are listed under [event variables](#event-variables).

## Template syntax

A template is text with actions between `{{` and `}}`. Sortie accepts only the constructs below. Anything else fails the check.

| Construct | Form |
| --------- | ---- |
| Text | Any text outside an action. It is sent as written. |
| Comment | `{{/* note */}}` |
| Trim markers | `{{- ... -}}` remove the white space before or after an action. |
| Value | `{{ .issue }}`, `{{ .run.agent }}`, `{{ $.issue }}` |
| Condition | `{{ if .name }}...{{ else if .other }}...{{ else }}...{{ end }}` |
| Scoped condition | `{{ with .name }}...{{ else }}...{{ end }}` |
| Loop | `{{ range .list }}...{{ else }}...{{ end }}`, with `{{ break }}` and `{{ continue }}` inside |
| Logic | `and`, `or`, and `not` over bool values, inside a condition only, with parentheses only around them: `{{ if and .a (not .b) }}` |
| Default text | `{{ template "sortie.default" $ }}` |
| Function call | One of the [functions](#functions). |

### How names resolve

- A name starting with a dot is looked up in the current dot. At the top of a template the dot is the whole view, so `.issue` and `$.issue` are the same value.
- `$` is always the whole view, also inside `range` and `with`. Alone, it is valid only as the argument of `sortie.default`.
- Inside `range`, the dot is the current item. For a list of strings it is the string, printed with `{{ . }}`. For a list of objects its members are names of the dot: inside `range .checks`, write `.name`.
- Inside `with`, the dot is the tested value. The `else` branch keeps the outer dot.
- An object member is reached by path: `.run.attempt`. A name that is not offered for the event and destination is an error that lists the names on offer.

### Kinds and what a kind allows

| Kind | Print with `{{ }}` | Test in `if`, `with` | Other use |
| ---- | ------------------ | -------------------- | --------- |
| string | Yes | Yes, true when not empty | Argument of `select` and of `plural` forms |
| int | Yes | No | Argument of `plural` |
| float | Only through `duration` (unit seconds) or `usd` (unit usd) | No | |
| bool | No | Yes | Argument of `and`, `or`, `not` |
| list of string | No | Yes, true when not empty | `range`, `join` |
| list of object | No | Yes, true when not empty | `range` |
| object | No | No | Members by path |

An int cannot be tested, so the events offer `has_*` bools where a presence test makes sense.

### What the check rejects

- Comparisons and other built-in functions: `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `len`, `index`, `slice`, `printf`, `print`, `println`, `call`, `html`, `js`, `urlquery`. A template cannot compare two values.
- Number literals, bool literals, and `nil`.
- Variable declaration and assignment, and any variable other than `$`.
- The pipe operator.
- `define`, `block`, and any template name other than `sortie.default`.
- A function call as a condition, and `and`, `or`, `not` outside a condition.
- Printing a float, a bool, a list, or an object directly.
- A string literal where a name is required, and a name where `join`, `plural`, and `select` require a literal.
- A template that renders only white space under any sample.

## Functions

| Function | Output |
| -------- | ------ |
| `duration <float seconds>` | A seconds value, truncated to whole seconds, in hours, minutes, and seconds: `0s`, `59s`, `1m0s`, `1h2m3s`. Hours never roll into days. |
| `usd <float usd>` | A usd value rounded to cents with a dollar sign, comma-grouped thousands, and two decimals: `$3.20`, `$1,234.50`. |
| `join <list of string> <string literal>` | The elements in order with the separator between them, and nothing for an empty list. |
| `plural <int> (<category literal> <form>)...` | The form of the CLDR cardinal plural category the entry's `locale` selects for the count. |
| `select <string> (<key literal> <form>)... "other" <form>` | The form of the key equal to the value, else the `other` form. |

A form is a string literal or a string name.

`plural`:

- The categories are `zero`, `one`, `two`, `few`, `many`, and `other`. Each may appear once.
- `other` is required, and so is every category the `locale` selects for the whole numbers 0 through 1000. The check names the missing ones.
- A count whose category has no form prints the `other` form.
- The plural rules follow the CLDR version recorded in the [listing](#compatibility).

```text
{{ .turns }} {{ plural .turns "one" "turn" "other" "turns" }}
```

`select`:

- Keys are compared by code point, without case folding.
- The last key is always `other` and is the catch-all.
- When the value has a closed set, a key outside the set is an error. Because a later release can add a member to a closed set, the `other` form is the one that handles it.

```text
{{ select .stop_reason "blocked" "Blocked" "needs-human-review" "Needs review" "other" .stop_reason }}
```

### `sortie.default`

`{{ template "sortie.default" $ }}` inserts the text the destination would send for the event with no template: the operator text on `slack`, `telegram`, and `discord`, and the public text on `tracker_comment`. It is inserted as written and never escaped. A template wraps it or replaces it.

```text
<!here> {{ template "sortie.default" $ }}
```

Sortie's own text can change between releases. A template that wraps `sortie.default` follows the change; a template that replaces it does not. In a [preview](#previewing-output) the call shows as `[sortie.default]`.

## Variables

Every name of the view has one kind and, for a string, may have a closed set of values. A string marked "may be empty" is an empty string when it has nothing to say. No name is ever missing from a message: an absent number is `0`, an absent list is empty.

### Values every event offers

| Name | Kind | Values | Meaning |
| ---- | ---- | ------ | ------- |
| `event` | string | | The event type |
| `severity` | string | `info`, `warning`, `critical` | The severity of the event |
| `issue` | string | | The display form of the issue identifier |
| `case` | string | The case names of the event | Offered only by an event with cases |

### Operator-only values

The object `run` is offered on `slack`, `telegram`, and `discord`. It is never part of the `tracker_comment` view. The `title`, `body`, and `category` of `agent.message` are operator-only in the same way.

| Name | Kind | May be empty | Meaning |
| ---- | ---- | ------------ | ------- |
| `run.session_id` | string | yes | The session identifier, empty until one is accepted |
| `run.dispatch_id` | string | yes | The dispatch identifier, empty on an event no dispatch produced |
| `run.attempt` | int | | The retry or continuation attempt, 0 on the first run |
| `run.has_attempt` | bool | | Whether the notification carries an attempt |
| `run.agent` | string | yes | The agent kind frozen at dispatch, empty when none is resolved |
| `run.source` | string | yes | The Sortie instance, the host name by default, empty when the host name is unknown |
| `run.sent_at` | string | | The send time |
| `run.chain_id` | string | yes | The stage chain identifier, empty except on a stage event |

## Event variables

Each event offers the values every event offers, `run` on operator destinations, and the values in its own table. An event with cases has one table per case. A string template for such an event sees `case` and the values that every case offers under the same name and kind:

| Event | Values a string template sees besides the common ones |
| ----- | ----------------------------------------------------- |
| `escalation.ci_failure` | `ref` |
| `escalation.review_comments` | `pr_number` |
| `escalation.bot_review` | `pr_number` |
| `escalation.merge_conflicts` | `pr_number` |
| `escalation.merge_completion` | `owner`, `repo`, `pr_number`, `target_state` |

For when each event is sent and its severity, see the [event catalog](/reference/workflow-config/#event-catalog). In the tables, a kind written `float (seconds)` or `float (usd)` carries the unit `duration` or `usd` requires, and `list of object` names its item members on the lines that follow it, such as `checks.name`.

### `session.started`

The event offers no values beyond the common ones.

### `session.completed`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `elapsed_seconds` | float (seconds) |  |  | Run time |
| `turns` | int |  |  | Turns taken |
| `retry_scheduled` | bool |  |  | The issue is re-queued |

### `session.stopped`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `elapsed_seconds` | float (seconds) |  |  | Run time |
| `turns` | int |  |  | Turns taken |
| `stop_reason` | string | `blocked`, `needs-human-review`, `no-change-needed` |  | The soft stop the agent signaled |
| `agent_text` | string |  | yes | The agent's statement, masked of registered secrets, empty when the agent gave none |

### `session.failed`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `elapsed_seconds` | float (seconds) |  |  | Run time |
| `retry_scheduled` | bool |  |  | The issue is re-queued |
| `next_attempt` | int |  |  | The scheduled attempt, 0 when no retry is scheduled |

### `escalation.ci_failure`

#### Case `exhausted`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `ref` | string |  |  | The commit under test |
| `attempts` | int |  |  | CI-fix continuations run |
| `failing_count` | int |  |  | Failing checks |
| `has_failing_checks` | bool |  |  | `failing_count` is above zero |
| `checks` | list of object |  |  | Every check run, in result order |
| `checks.name` | string |  |  | The check name |
| `checks.conclusion` | string |  |  | The conclusion the forge reports, an open set |
| `checks.details_url` | string |  | yes | The details link, empty when none |
| `checks.failing` | bool |  |  | Whether the check failed |
| `failing_check_names` | list of string |  |  | The names of the failing checks |

#### Case `triage`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `ref` | string |  |  | The commit under test |

#### Case `handoff`

Sent about a [held handoff](/reference/reactions/#handoff-hold), at most once per hold, when the issue is handed off and needs a person, or when the tracker refuses the write.

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `ref` | string |  |  | The commit under test, or the pull request branch when no commit is known |
| `attempts` | int |  |  | CI-fix continuations run |
| `failing_count` | int |  |  | Failing checks |
| `has_failing_checks` | bool |  |  | `failing_count` is above zero |
| `checks` | list of object |  |  | Every check run of the latest reading, in result order, empty when none was read |
| `checks.name` | string |  |  | The check name |
| `checks.conclusion` | string |  |  | The conclusion the forge reports, an open set |
| `checks.details_url` | string |  | yes | The details link, empty when none |
| `checks.failing` | bool |  |  | Whether the check failed |
| `failing_check_names` | list of string |  |  | The names of the failing checks |
| `reason` | string | `limit_reached`, `fixes_used_up`, `fix_refused`, `triage`, `merge_conflict`, `checks_unreadable`, `other_app_failed`, `commit_missing`, `pull_request_closed`, `write_refused` |  | Why the handoff needs a person. `write_refused` means the tracker refused the move; the other values are [reasons a hold ends](/reference/reactions/#how-a-handoff-hold-ends) |

### `escalation.review_comments`

#### Case `exhausted`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |
| `branch` | string |  |  | The pull request branch |
| `turns` | int |  |  | Turns taken |

#### Case `triage`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |

### `escalation.bot_review`

#### Case `exhausted`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |
| `turns` | int |  |  | Turns taken |

#### Case `triage`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |

### `escalation.merge_conflicts`

#### Case `exhausted`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |
| `attempts` | int |  |  | Conflict observations that counted against the budget |
| `dispatched_turns` | int |  |  | Resolution turns actually dispatched, `attempts` less one |

#### Case `triage`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |

### `escalation.auto_merge`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `pr_number` | int |  |  | The pull request |
| `turns` | int |  |  | Merge tries made |

### `escalation.merge_completion`

#### Case `transition_failed`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `owner` | string |  |  | The repository owner |
| `repo` | string |  |  | The repository name |
| `pr_number` | int |  |  | The pull request |
| `target_state` | string |  |  | The tracker state the transition targeted |
| `attempts` | int |  |  | Transition calls made |

#### Case `missing_sha`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `owner` | string |  |  | The repository owner |
| `repo` | string |  |  | The repository name |
| `pr_number` | int |  |  | The pull request |
| `target_state` | string |  |  | The tracker state the transition targeted |
| `waited_seconds` | float (seconds) |  |  | Time waited for the merge commit |

### `auto_merge.merged`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `owner` | string |  |  | The repository owner |
| `repo` | string |  |  | The repository name |
| `pr_number` | int |  |  | The pull request |
| `strategy` | string | `merge`, `squash`, `rebase` |  | The merge strategy |
| `sha` | string |  | yes | The merge commit, empty when none was reported |

### `budget.held`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `reason` | string | `money_budget`, `token_budget`, `session_budget` |  | What bounded the issue |
| `ceiling_setting` | string |  | yes | The setting that bounds `reason`, empty when none is known |
| `exhausted_at` | string |  |  | When the hold was recorded |
| `used_sessions` | int |  |  | Sessions used |
| `budget_sessions` | int |  |  | The session ceiling |
| `has_session_budget` | bool |  |  | `budget_sessions` is above zero |
| `used_tokens` | int |  |  | Tokens used |
| `budget_tokens` | int |  |  | The token ceiling |
| `has_token_figure` | bool |  |  | The token ceiling is above zero and a token total was recorded |
| `used_tokens_complete` | bool |  |  | The token total is exact |
| `used_tokens_known` | bool |  |  | The token total is exact or a lower bound above zero |
| `used_usd` | float (usd) |  |  | Estimated cost |
| `budget_usd` | float (usd) |  |  | The cost ceiling |
| `has_money_figure` | bool |  |  | The cost ceiling is above zero and a cost was recorded |
| `used_usd_complete` | bool |  |  | The cost is exact |
| `used_usd_known` | bool |  |  | The cost is exact or a lower bound above zero |
| `stopped_in_flight` | int |  |  | Sessions stopped in flight |
| `has_stopped_in_flight` | bool |  |  | `stopped_in_flight` is above zero |

### `handoff.held`

Sent when a [handoff hold](/reference/reactions/#handoff-hold) begins.

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `ref` | string |  | yes | The commit under test, empty when it is not known |
| `pr_number` | int |  |  | The pull request |
| `limit_seconds` | float (seconds) |  |  | The longest the handoff waits |

### `stage.advanced`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `from_stage` | string |  |  | The source stage rule |
| `to_stage` | string |  |  | The target stage rule |
| `hop_count` | int |  |  | The hop count |
| `stage_reason` | string | `failed`, `ceiling` | yes | Why the issue was not advanced, empty on an advanced stage |

### `stage.not_advanced`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `from_stage` | string |  |  | The source stage rule |
| `to_stage` | string |  |  | The target stage rule |
| `hop_count` | int |  |  | The hop count |
| `stage_reason` | string | `failed`, `ceiling` | yes | Why the issue was not advanced, empty on an advanced stage |

### `agent.message`

| Name | Kind | Values | May be empty | Meaning |
| --- | --- | --- | --- | --- |
| `title` | string |  |  | The agent's title, operator view only |
| `body` | string |  |  | The agent's body, operator view only |
| `category` | string | `decision_needed`, `progress`, `blocked`, `completed`, `other` | yes | The agent's category, empty when none, operator view only |

## What a tracker comment never shows

A `tracker_comment` entry renders against the public view. The public view is the set of values every event offers, the event's own values, and `agent_text` on `session.stopped`. It never holds the operator-only values: the `run` object, and the `title`, `body`, and `category` of `agent.message`. A `tracker_comment` entry does not receive `agent.message`.

A template that names one of them fails the check, at startup, on reload, and in `sortie validate`:

```text
error: config.notifications[0].templates[session.failed]: line 1, column 12, "run" is operator-only: a tracker comment may be public, so it cannot print run identity or the agent's own text
```

The same template on a `slack`, `telegram`, or `discord` entry passes. Text written between actions appears in the comment as written, and `agent_text` appears as the agent wrote it, after Sortie masks the secrets it knows.

## Escaping and length

### What each destination does to a value

Escaping applies to the output of each action: names, ints, and the results of functions alike. It never applies to text written in the template, and never to `sortie.default`.

| Destination | Treatment of a value |
| ----------- | -------------------- |
| `slack` | `&` becomes `&amp;`, `<` becomes `&lt;`, and `>` becomes `&gt;`. |
| `telegram` | Printed as written. The message has no parse mode. |
| `discord` | Printed as written. For mention behavior see [what each destination receives](/reference/workflow-config/#what-each-destination-receives). |
| `tracker_comment` | Printed as written. |

### Output limits

- A template's output holds at most 16384 bytes. A longer output is cut at a character boundary with no marker.
- The destination's own limit applies to the result afterward. [What each destination receives](/reference/workflow-config/#what-each-destination-receives) lists the limits and how they are counted.

### Run-time fallback

A template that fails to render, or renders only white space, sends Sortie's own text for that message instead. Sortie logs one warning per template with the message `notification template fell back to built-in text`, and the fields `destination`, `event_type`, `case` (when the event has one), and either `error` or `fallback_reason` set to `empty`. The warning is logged again for a template when a reload accepts a `WORKFLOW.md` whose content differs from the one in force. Saving the same content again, or a reload that fails the check, does not log it again.

The check rejects a template that can render only white space under its samples, so the fallback covers what the check cannot see.

## Errors

### When the check runs

The check runs when Sortie starts, on every configuration reload, and in `sortie validate`. At startup a failure stops Sortie. On a reload the previous configuration stays in force and the failure is reported as the load error. `sortie validate` prints the error to stderr and exits with status 1.

The check runs in this order and reports the first failure:

1. The entry: the kind accepts `templates` and `locale`, and `locale` is a language tag.
2. Each event key, in sorted order: a known event, an event the entry receives, a string or a case map, and a known case.
3. Each template: syntax, names, kinds, and function calls against the values on offer.
4. Each template rendered against sample values with every value filled, with every value empty or zero, and with every closed-set value replaced by a value outside its set.

### Error shape

```text
error: <check>: [line N, column M, ]<message>
```

`<check>` is `config.notifications[<i>].templates[<event>]`, with `[<case>]` appended for a case template. Entry-level failures use `config.notifications[<i>].templates` or `config.notifications[<i>].locale`. A mistake at a place in the template text carries its line, and its column except for a syntax error. A message that lists names or cases lists the ones on offer. The wording of a message can change between releases.

```text
error: config.notifications[0].templates[session.failed]: line 1, column 4, unknown name "sesion_id"; names on offer are event, severity, issue, elapsed_seconds, retry_scheduled, next_attempt, and run
error: config.notifications[0].templates[session.failed]: line 1, syntax error: unclosed action
error: config.notifications[0].templates[session.failed]: line 1, column 4, a float cannot be printed directly; print it through duration or usd
error: config.notifications[0].templates[session.completed]: line 1, column 4, locale ru selects the plural categories many, one, and few for 0 through 1000, and plural lacks many and few
error: config.notifications[0].templates[escalation.ci_failure][oops]: unknown case; cases on offer are exhausted, triage, and handoff
error: config.notifications[0].templates[session.completed]: the entry does not receive this event; list it in events
error: config.notifications[0].templates: kind webhook takes no templates or locale
error: config.notifications[0].locale: locale "zz-notalang-!" is not a BCP 47 language tag: language: tag is not well-formed
```

A `session.stopped` template that prints neither `agent_text` nor `sortie.default` passes with a warning, and the verdict and exit status are unchanged:

```text
warning: notifications[0].templates[session.stopped].agent_text: notifications[0].templates[session.stopped] never shows the agent's statement; print agent_text or include sortie.default in the template
```

A template for `agent.message` is also compiled by the agent tool server. There a rejected template logs `notification template rejected` with the `destination` and the `error`, and the destination keeps Sortie's text.

### Previewing output

`sortie validate --render <event>[:<case>]` prints what each template for that event sends, once with every value filled and once with every value empty or zero. The values are samples, not data from a run. See the [`validate` command](/reference/cli/#validate) for the flag, and [errors](/reference/errors/) for the configuration error rows.

## Compatibility

The names, kinds, closed sets, cases, functions, constructs, and `sortie.default` are a public contract. A template that passes the check on one release keeps passing on later releases, with the exceptions stated here.

Every release carries `notification-templates.json`, the machine-readable listing of this contract. It records the view version, the CLDR version of the plural data, the entry keys, constructs, functions, and every event with its values, kinds, closed sets, and cases. CI compares the listing with the one of the latest release and fails on an incompatible difference.

Without notice, a release may:

- Add an event, a case, a value, a function, or a closed-set member.
- Reword an error message.
- Reword Sortie's own text, which is what `sortie.default` inserts.

Because a closed set can gain members, the check renders every template once with a value outside each closed set. A `select` therefore always ends in `other`.

Incompatible changes:

- Removing or renaming an event, a case, a value, a function, a construct, an entry key, or `sortie.default`.
- Changing the kind or unit of a value, or the signature of a function.
- Removing a member of a closed set, or closing an open set.
- Making a value possibly empty, or operator-only.
- Adding a case that lacks a value every earlier case offered.
- A different CLDR version or view version, as recorded in the listing.

An incompatible change ships in one of two ways:

- **Deprecation, then removal.** The release changelog names an element that is due for removal. The element stays unchanged for at least 60 days after that release. The removal then ships in any later release and is listed in its changelog.
- **Defect exception.** A change that fixes a security or correctness defect in the contract itself skips the notice period. The release notes announce it as a breaking change.
