---
title: "Dashboard"
description: "Reference for the web dashboard of Sortie, an orchestrator for autonomous coding agents: sign-in and setup screens, actions by role, issue peek, attention items, live updates, keyboard shortcuts, and how token and cost figures are worded."
author: Sortie AI
date: 2026-04-26
weight: 50
url: /reference/dashboard/
---
The dashboard shows what Sortie is doing now and what it did before: which issues need a person, which agents run, how each issue moves toward a merged pull request, what finished runs used and cost, and whether Sortie itself is healthy. It is a web application built into the Sortie binary. It needs nothing else installed and loads nothing from other hosts.

## Opening the dashboard

Sortie serves the dashboard whenever its HTTP server runs, on the same port as the [JSON API](/reference/http-api/) and the [Prometheus metrics](/reference/prometheus-metrics/). The default address is `http://127.0.0.1:7678/`, which redirects (`302 Found`) to `/ui/`. With a certificate in [`server.tls`](/reference/workflow-config/#server), the port serves HTTPS only, and the address starts with `https://`.

| Setting | Default | Effect |
|---|---|---|
| [`--port`](/reference/cli/#--port), `server.port` | `7678` | TCP port. `0` turns the whole HTTP server off: no dashboard, no JSON API, no metrics. |
| [`--host`](/reference/cli/#--host), `server.host` | `127.0.0.1` | Bind address. Must be an IP address. The default admits only the machine Sortie runs on, and `0.0.0.0` listens on every interface. |

A flag overrides the matching [`server`](/reference/workflow-config/#server) key in WORKFLOW.md, and a change to either needs a restart. When no port is set and `7678` is taken, Sortie logs a warning and runs without the HTTP server. When a port that was set is taken, Sortie exits.

### Screen addresses

Every screen has its own address, which also carries the filters and choices in the table, so a filtered view can be bookmarked and shared.

| Screen | Address | Carried in the address |
|---|---|---|
| Overview | `/ui/` | `phase` and `rule` filters, the open peek (`peek`) |
| Pipeline | `/ui/pipeline` | `phase` and `rule` filters, the open peek (`peek`) |
| Issue page | `/ui/issues/<identifier>` | None |
| Session view | `/ui/issues/<identifier>/sessions/<dispatch ID>` | None |
| History | `/ui/history` | `issue`, `rule`, `status`, and `stage` filters, [units](#tokens-and-cost-switch) (`units`) |
| Analytics | `/ui/analytics` | `range`, [selection](#chart-selection) (`at`, `to`), [zoom](#chart-zoom) (`zoom`), the sort of each breakdown table, [units](#tokens-and-cost-switch) (`units`) |
| Health | `/ui/health` | None |
| Workflow | `/ui/workflow` | None |
| Prices | `/ui/prices` | The sort of the **Models** table (`sort`) |
| [Setup, invite, and reset](#setup-invite-and-reset-screens) | `/ui/setup#<token>`, `/ui/invite#<token>`, `/ui/reset#<token>` | The token of the link |

The browser's Back button returns to the previous screen. It does not step back through filters, ranges, chart selections, zooms, sorts, or units, because changing one replaces the browser's history entry. Opening a [peek](#issue-peek) adds an entry, so Back closes it.

The sign-in screen, the first screen of a new installation, and the screen for an address that is not allowed appear at whatever dashboard address was opened. An address under `/ui/` that names no screen shows "This page does not exist".

## Sign-in and setup

Sortie decides who the visitor is before the dashboard shows any data. Until it lets the visitor in, one of these screens takes the place of the dashboard.

| Title on the screen | Address | Appears when |
|---|---|---|
| **Sortie is not set up yet** | Any dashboard address | The installation is new, no administrator exists, and `server.trust_network` is not `true`. |
| **Create the first administrator** | `/ui/setup#<token>` | A setup link that works is opened. |
| **Set your password** | `/ui/invite#<token>` | An invite link that works is opened. |
| **Set a new password** | `/ui/reset#<token>` | A reset link that works is opened. |
| **Sign in** | Any dashboard address | Sortie asks this visitor to sign in. [Security](#security) lists when. |
| **This setup link no longer works**, **This link no longer works** | The address of the link | The link was used, was replaced by a newer one, or has expired. |
| **This address is not allowed yet** | Any dashboard address | Sortie serves visitors without an account, but not under the host name in the address. |

Where the browser gives the page no access to the clipboard, as over plain HTTP from another machine, a **Copy** button selects the text instead of copying it.

### First screen of a new installation

**Sortie is not set up yet** offers setup with sign-in and without it. Both need access to the server.

- **With sign-in** gives the command `sortie admin setup-link`, which prints the link that creates the first administrator.
- **Without sign-in** gives the configuration lines that set `server.trust_network: true`.

When `sortie admin` cannot reach the running Sortie, as on Windows, **With sign-in** names the [`.setup-token` file](/reference/authentication/#files-beside-the-database) in the `.sortie` folder next to the database instead of the command. The token from the file completes the setup address on the screen. Over plain HTTP from another machine that address names `localhost`, where Sortie accepts the token.

See [how to set up sign-in](/guides/set-up-sign-in/).

### Setup, invite, and reset screens

![Create the first administrator screen with the Sortie logo above a form of a Name field, a Password field with a Show button and the note "15 to 256 characters", and the Create administrator button](/img/dashboard/setup.webp)

Each of these screens sets a password, and then signs the person in and opens **Overview**. A name or password that breaks [a rule](/reference/authentication/#names-and-passwords) is refused, and the link stays usable. If Sortie saved the password but could not start the session, the screen reads **Your password is set** and has a **Sign in** button.

Opening a link does not use it up. The token leaves the address bar once Sortie has checked it, so reloading the page after that does not bring the form back, and opening the link again does. An address without a token, such as `/ui/setup`, leads to **Overview**, or to the screen that stands in for it.

| Message | Means |
|---|---|
| "Sortie did not answer, so the link could not be checked." | The check got no answer. |
| "Sortie could not read its accounts. Try again. If this goes on, look in the Sortie log." | Sortie cannot read its database. |

### Links that no longer work

**This setup link no longer works** links to the sign-in screen, for an installation that already has an administrator, and shows how to get a new link for one that has none. The new link comes from `sortie admin setup-link`. Where that command cannot reach the running Sortie, the screen says to stop Sortie first on an upgraded installation, and gives the setup file and its address on a new one.

**This link no longer works** is for invite and reset links, which an administrator issues again. How long each link lasts is under [setup, invite, and reset links](/reference/authentication/#setup-invite-and-reset-links).

### Sign-in screen

After sign-in, the dashboard opens at the address that was asked for, filters included.

![Sign in screen with the Sortie logo above a form of a Name field, a Password field with a Show button, and the Sign in button](/img/dashboard/sign-in.webp)

| Message | Means |
|---|---|
| "Your session ended." | The person was signed in, and the [session is over](#end-of-a-session). |
| "Check the name and the password." and the lines after it | The name or password is wrong, the user is disabled, or the user has to wait after [failed sign-ins](/reference/authentication/#failed-sign-ins). The message does not say which. |
| "Too many sign-ins at once. Try again in a few seconds." | Sortie is busy checking other passwords. |
| "Sortie accepts a password only over a secure connection." and the line after it | See [connection without HTTPS](#connection-without-https). |
| "Sortie could not read its accounts." and the lines after it | Sortie cannot read or write its database. |
| "Sortie did not answer. Try again." | The request got no answer from Sortie. |

### Address that is not allowed

**This address is not allowed yet** shows the `server.allowed_hosts` lines that add the host name in the address to the configuration. The new lines need a restart. The screen concerns only visitors without an account, while Sortie serves them. With sign-in on, the sign-in screen appears under any host name. [Host names](/reference/authentication/#host-names) lists the names that are accepted.

### Connection without HTTPS

At a plain HTTP address of another machine, such as `http://192.168.1.5:7678`, the sign-in screen appears, but **Sign in** answers "Sortie accepts a password only over a secure connection." The password is not sent. A setup, invite, or reset link shows the same message in place of its fields, and stays usable at an HTTPS address or at `localhost`.

The message also appears behind an HTTPS proxy that Sortie [does not trust](/reference/authentication/#credentials-and-https). On the sign-in screen, the browser has then already sent the password to the proxy.

With `server.allow_insecure_transport: true`, the screens work over plain HTTP. See [how to open Sortie to other machines](/guides/open-sortie-to-other-machines/).

### Signing out

**Sign out** is in the menu of the **Account** button in the top bar, which also shows the role (**Administrator**, **Operator**, or **Viewer**), and in the [command palette](#command-palette), the only way to it on [narrow screens](#narrow-screens). It has no keyboard shortcut. A visitor without an account sees neither.

Signing out ends the session in this browser and opens the sign-in screen, and the browser's other tabs show that screen too, with "Your session ended." Where Sortie also serves visitors without an account, reloading the page opens the dashboard without signing in. When the sign-out fails, the dashboard stays open.

### End of a session

[Sessions](/reference/authentication/#sessions) lists the time limits and the events that end a session. When one ends:

- The sign-in screen with "Your session ended." replaces the open screen in every tab of the browser, within about 15 seconds while live updates are connected. The data is gone from the page.
- The address stays, so after sign-in the same screen opens, with its filters and peek. The other tabs follow without another sign-in.
- When a different user signs in, a tab that still shows the first user's dashboard reloads.

A dashboard that is open but not used keeps updating, and these updates do not extend the session. A request extends it when the page sends it on loading, or within 5 seconds after a key press, a click, a touch, or the browser's Back or Forward button. Moving the pointer and scrolling do not count.

After a change of role, buttons appear or disappear with the next update of the page.

## Security

Who can open the dashboard depends on the installation. The page itself loads for every visitor, without data.

| Installation | A visitor without an account |
|---|---|
| Sign-in is on | Sees the [sign-in screen](#sign-in-screen). |
| New, no administrator, `server.trust_network` not set | Sees [the first screen](#first-screen-of-a-new-installation), which offers setup. |
| New, sign-in off, `server.trust_network: true` | Opens the dashboard as an `operator`, at an IP address, at `localhost`, or under a listed host name. |
| New, with an administrator, sign-in turned off, `server.trust_network` not set | Sees the sign-in screen. |
| Upgraded from a release without sign-in, sign-in off | Opens the dashboard as an `operator`. Every host name works until `server.allowed_hosts` is set. |

The reasons are under [why new and upgraded installations differ before sign-in is on](/concepts/security/#before-sign-in-is-on).

{{< callout type="warning" >}}
**A visitor served as an `operator` can read and act.** That visitor sees every issue Sortie handles, its tracker and pull request links, its run history, the agent events of every retained run, and the workflow configuration in effect, and can use every [action](#actions). Managing users, service accounts, and their tokens needs an administrator.
{{< /callout >}}

A signed-in person has the role of their account, also where visitors without one are served. See [roles](/reference/authentication/#roles) and [callers without a credential](/reference/authentication/#callers-without-a-credential).

The server refuses a dashboard action that a browser sends from a page on another origin. What this asks of a reverse proxy is under [cross-origin requests](/reference/http-api/#cross-origin-requests).

## Exposure banner

While people on other machines may be able to use Sortie without signing in, every dashboard screen carries the banner "Anyone who can reach this address can use Sortie without signing in." It appears while sign-in is off, Sortie serves visitors without an account, and at least one of these is true:

- Sortie listens on an address other than a loopback one, such as `0.0.0.0`.
- `server.public_url` or `server.allowed_hosts` contains a host name other than `localhost`. An IP address there does not count.
- Since its start, Sortie has served a visitor without an account under a host name that is not listed. This happens on an upgraded installation before `server.allowed_hosts` is set.

**How to fix** shows how to turn sign-in on for this installation:

| Installation | `sortie admin` reaches the running Sortie | It does not, as on Windows |
|---|---|---|
| New, no administrator | `sortie admin setup-link`, then the link it prints | The token from the setup file, then the setup address |
| Upgraded, no administrator | `sortie admin setup-link`, then the link it prints | The same command while Sortie is stopped, then a start and the link |
| With an administrator | `sortie admin auth on` | The same command while Sortie is stopped, then a start |

When Sortie has served unlisted host names, a second part lists them as `server.allowed_hosts` lines to copy. With these lines, after a restart, Sortie answers visitors without an account only under the [accepted host names](/reference/authentication/#host-names).

Every visitor sees the banner, whatever the role, and can close it with **Dismiss**. The dismissal applies to this browser at this address and has no time limit. The banner comes back in these cases:

- Sortie serves a visitor under an unlisted host name that was not in the banner when it was dismissed.
- The browser's stored data is cleared.
- The page reloads in a browser that refuses to store the dismissal.

Once sign-in is on, the banner goes away for everyone.

## Layout

### Side rail

The rail shows the Sortie version beside the name. Under it stands the project the workflow tracks, the value of [`tracker.project`](/reference/workflow-config/#tracker), such as `sortie-ai/sortie` or a Jira project key. The line is absent while the workflow sets no project. The project links to its web address while the [state API](/reference/http-api/#get-apiv1state-system-state) serves one as `config.tracker.project_url`. The project also shows on [**Workflow**](#workflow) and in the title of the [browser tab](#browser-tab), so the tabs of different Sortie instances can be told apart.

The badge on **Overview** counts the unacknowledged [attention items](#attention-items). It is amber, and red while one of them is critical.

### Status card

The status card in the rail shows the first of these conditions that applies:

| Headline | Applies when |
|---|---|
| **Degraded** | A [health check](#health) fails. |
| **N items need attention** | No check fails, and at least one attention item is unacknowledged. |
| **N acknowledged** | No check fails, every attention item is acknowledged, and at least one still stands. |
| **All clear** | None of these. |

Acknowledging an item takes it out of the count, but does not clear **Degraded**, which follows the failing check itself.

The bar under the headline has one segment for each agent that [`agent.max_concurrent_agents`](/reference/workflow-config/#agent) allows, filled while an agent runs.

### Health banner

While a [health check](#health) fails, a banner under the top bar names the check, the time it began failing, and its error. The checks are the WORKFLOW.md reload, the dispatch preflight, the tracker poll, the database check, and, when a source control provider is configured, the reads from that provider.

### Time zones

Clock times use the browser's time zone. These use UTC:

- The [**Analytics** chart](#chart-over-time), its selection, and its zoom.
- The spend windows, the limit resets, and the "Reported" times in [**Usage**](#usage-on-overview) on **Overview**.

### Tokens and Cost switch

**History** and **Analytics** show either tokens or estimated cost, one at a time. The switch chooses between **Tokens** and **Cost**, the default. The choice is stored in the browser and holds for both screens. The other screens show tokens and cost side by side.

An address with `units=tokens` or `units=cost` opens the screen in that view without changing the stored choice, and links inside the dashboard carry `units` along. While no [rate source](#how-the-screens-follow-the-workflow) is available, the switch is absent and both screens show tokens.

### Browser tab

The tab title and icon carry the same condition as the [status card](#status-card). The number of items that need attention stands in parentheses in front, also while Sortie is degraded.

| Status card | Title | Dot on the icon |
|---|---|---|
| **Degraded** | "Degraded" | Red |
| **N items need attention** | "Needs attention" | Yellow |
| **N acknowledged** | "Waiting on a person" | None |
| **All clear** | "All clear" | None |

While live updates are paused, the title and icon stay as they were.

### Narrow screens

Below 1024 px wide, the top bar leaves out the number of running agents against the concurrency limit, such as "Agents 2/4". Below 768 px, the rail and the top bar give way to a bar with the condition of the status card and a **Menu** button. The button opens the [command palette](#command-palette), which reaches every screen and holds the theme, pause, and sign-out commands. The live indicator and the station header of **Pipeline** are hidden. Keyboard shortcuts stay available, including `P` to pause.

### Themes

**System** follows the operating system. `T` moves through **System**, **Light**, and **Dark** in that order. The choice is stored in the browser.

### Loading and failure states

The page is empty until Sortie has said whether it serves the visitor.

| Text | Means |
|---|---|
| "Sortie is not answering. The dashboard keeps trying." | Sortie does not answer, or cannot read its database to check the visitor. |
| "This screen could not be shown" | The screen failed to load, which happens in a tab opened before an upgrade. |

A screen that already shows data keeps it when updates stop, and the [live indicator](#live-indicator) says that it is not up to date.

### Code in messages

In Sortie's own sentences, a code block of more than three lines, any JSON block, and inline JSON longer than 80 characters fold to one line. A click opens the full text.

## Overview

**Overview** shows whether anything needs a person right now, and what Sortie is doing meanwhile. In its lists, an issue title opens the [issue page](#issue-page), and a click elsewhere on the row opens the [peek](#issue-peek), except under **Not dispatched**.

![Overview with the line "2 items need attention." and what else is handled, the Needs attention list grouped by kind of problem with Acknowledge, Issue, and PR buttons, the Usage section with a Budget card of daily and weekly spend meters and a plan limits card for each agent, and the Active list with its lifecycle chips and the Rule menu](/img/dashboard/overview.webp)

The first row that applies gives the headline.

| Headline | Shown when |
|---|---|
| "Sortie is picking up its first issues." | No run is on record, an agent runs, and nothing needs attention or waits on a person. |
| "Sortie is degraded, and N more items need attention.", or "nothing else needs attention" | A health check fails, or a critical item is unacknowledged. N leaves out the critical items. |
| "N items need attention." | At least one item is unacknowledged. |
| "N acknowledged items wait on a person." | Every item is acknowledged, and at least one still stands. |
| "Nothing needs attention." | None of these. |

The line after the headline counts running agents, pull requests watched for a reaction, scheduled retries, issues between stages, and acknowledged items, in that order. While Sortie is degraded, it leaves out the issues between stages and the acknowledged items. It also leaves out the acknowledged items when the headline counts them.

### Needs attention

**Needs attention** lists the unacknowledged [attention items](#attention-items), grouped by kind of problem. Groups with critical items come first, then the group with the oldest item. The oldest item leads within a group. An item that belongs to no issue opens no peek.

### Tiles

While nothing needs attention, tiles take the place of the list. They stay away while a health check fails and before the first run. Each links to the screen that explains its figure.

| Tile | Shows |
|---|---|
| **Agents running** | The running agents, how many more could start under [`agent.max_concurrent_agents`](/reference/workflow-config/#agent), and the longest running time. |
| **Ended today** | The issues that ended today, split into merged, handed off, and done. With two or more [`tracker.terminal_states`](/reference/workflow-config/#tracker), "closed" replaces "done". |
| **Last one ended** | The newest ending and its issue. |
| **Runs finished today** | The runs that finished today, with the succeeded and the failed ones. Stopped and cancelled runs count only in the total. |

The sentence "Nothing is parked, escalated, stopped or waiting on a person, and Sortie is healthy." joins the tiles only when no acknowledged item stands either.

### Usage on Overview

The **Usage** section appears while a spend ceiling is set, or while an agent kind has a reported usage limit that has not reset. It holds a **Budget** card for the ceilings and a card for each agent kind with such a limit.

#### Budget card

**Daily spend**, **Weekly spend**, and **Monthly spend** each measure the instance's estimated cost against its ceiling. The windows are UTC days, UTC weeks, which start on Monday at 00:00 UTC, and UTC months. **Ended today** and **Runs finished today** count the day in the browser's time zone instead.

The bar turns the warning color once the spend reaches the ceiling, and not before. "Holding dispatch" means that the window stops new sessions. When several windows have reached their ceiling, dispatch stays held until every one of them clears. "Estimated at API prices" shows beside an agent card, because these figures are Sortie's estimate and not the plan the agent bills against.

See [how to cap what the whole instance spends](/guides/control-costs/#cap-what-the-whole-instance-spends).

#### Agent limit cards

A card shows the usage limits that an agent kind reported, such as "5-hour limit", for a kind the workflow can dispatch to.

- A limit without an amount or a share reads "Under the limit", "Near the limit", or "Usage limit reached".
- A meter turns the warning color when it is full, or while the agent reports the limit as near.
- A limit disappears once its reset time has passed. A card disappears with its last limit.
- "Reported" with a time marks a report that is an hour old or older, on the card or on a single limit whose report differs from the card's.

Sortie holds the limits in memory, so after a restart none shows until the agent reports again. They are the `rate_limits` member of [`GET /api/v1/state`](/reference/http-api/#get-apiv1state-system-state).

### Active

**Active** lists every issue Sortie is working on or waiting for, in the order Sortie picked them up. The chips filter it by lifecycle:

| Chip | Issues in it |
|---|---|
| **Agent running** | An agent session is running. |
| **Waiting on PR** | Sortie watches the pull request for a reaction and none has escalated, or the [handoff is held](/reference/reactions/#handoff-hold) until the checks finish. |
| **Between stages** | A stage hop moved the issue to the next stage, and that stage has not started. |
| **Retry scheduled** | A retry waits for its due time. |
| **Needs attention** | The issue is parked, held by a budget, or has an escalated reaction, acknowledged or not. |

Chips show while the list holds more than one lifecycle or while one is chosen. A chip without issues is absent, except the chosen one. The **Rule** menu filters by dispatch rule or stage, and shows only when the workflow has [dispatch rules](/reference/workflow-config/#dispatch).

The time in a row counts down to the due time of a retry. In every other row it counts up from the start of the current state. A row can add a reason:

- An issue between stages gives the recorded reason for its wait, such as "Waiting to confirm the stage move".
- An issue with a held handoff names the commit whose checks it waits for, unless the issue is parked.

### Not dispatched

**Not dispatched** lists the issues Sortie could start but holds back, in [dispatch order](/reference/state-machine/#dispatch-order), whatever holds each one. It shows only while at least one issue is held, and it is empty after a restart until the first poll tick has run. Each item gives the reason, what releases the hold when the reason does not say it, and how long ago the hold began, as a time of day from one hour on. A click opens no peek.

These hold an issue back:

- An open blocker, named with its key and state.
- Blockers that Sortie could not read, has not read yet, or got only in part.
- An issue ahead whose blockers are not read yet.
- A full agent slot limit, with the number of issues ahead.
- No free SSH host.
- A spend ceiling, until the window resets or the ceiling is raised above the spend or removed.
- An agent provider's usage limit, until it resets. A limit on one model names the model, and issues routed to other agents or models keep dispatching.
- Comments that Sortie could not yet read, for an issue a person released from a park.

The [HTTP API reference](/reference/http-api/#hold-object) lists every reason and its cause.

An issue listed here is not in **Active**, has no mark, and adds nothing to the headline or the attention items. A spend ceiling has an item of its own under **Needs attention**. The status word [**Held**](#status-word-and-mark) is about acknowledged attention items, never about these issues.

### Ended today

**Ended today** lists the issues that ended today and that Sortie no longer holds. A bold title marks an ending that is [not read yet](#unread-markers).

The line beside the heading sums up the day's endings and finished runs. Stopped and cancelled counts appear when there are any, and an estimated cost when a [rate source](#how-the-screens-follow-the-workflow) is available. The line is absent before the first run, and while the panel reads "Run history is not available."

### Status word and mark

One word says where an issue stands, in **Active**, on the lanes of **Pipeline**, in the issue headers of **History**, and in the **Issues** group of the command palette. All but the palette draw the mark too; on a lane it stands at the issue's station.

| Word | Mark | The issue |
|---|---|---|
| **Running** | Filled circle | Has an agent session running. |
| **Waiting** | Dashed circle | Waits on a pull request reaction or for the checks of a held handoff, or sits between stages. |
| **Approval** | Dashed circle | Has a pull request that waits only on a required approval. |
| **Retry** | Heavy empty circle | Has a retry scheduled. |
| **Attention** | Circle with an exclamation point | Has an attention item that nobody acknowledged. |
| **Held** | Dashed circle | Has attention items, and all are acknowledged. |
| "Merged", or a tracker state such as "Done" | Circle with a dot inside | Ended without a handoff to a person. |
| The state Sortie moved the issue to, such as "In Review" | Right arrow | Ended with a handoff to a person. |
| "Ended" | None | Ended, and Sortie did not record how. |

Tracker states read as the workflow spells them. **Ended today** uses the word of the ending.

**Attention** outranks **Held**, and both outrank the state the issue is in.

**Held** itself stops nothing; the cause does. For a parked issue, or one at its budget, Sortie starts no run or pull request fix on its own. An issue with an escalated reaction can still get fixes from its other reactions. Issues that wait for dispatch are under [**Not dispatched**](#not-dispatched) and have no status word.

**Approval** needs all of this. Otherwise the issue reads **Waiting**, or, once a reaction has escalated, **Attention** or **Held**:

- The review reaction found no comment to answer, and the forge reports that a required approval is missing.
- The last checks of the other watched reactions found CI passing, no bot comment to answer, and no merge conflict.
- No reaction has escalated.

### Run outcome words

A finished run carries one word wherever it is listed: on the issue page, in the peek, in the session view, in **History**, and in the command palette. The word is the recorded status of the run:

- **Succeeded**, with a check mark
- **Failed** and **CI failed**, with a cross
- **Needed input**, **Stopped at a budget**, and **Usage limit reached**, with a paused circle
- **Cancelled**, with a slashed circle

A run recorded as succeeded reads differently when its agent declared an outcome in the [`.sortie/status` file](/reference/agent-extensions/#sortiestatus-file-protocol):

| Word | The agent declared |
|---|---|
| **Action required** | `blocked`: it cannot go on without a person. |
| **Ready for human review** | `needs-human-review`: its work waits for a person to look at it. |
| **No change needed** | `no-change-needed`: the requested outcome already held, so there was nothing to change. |

Any other recorded status keeps its own word, so a `needs-human-review` run whose handoff Sortie withheld reads **Failed**. A run recorded before Sortie kept declared outcomes reads **Succeeded**.

The **Run status** filter of **History** and the success figures of **Analytics** follow the recorded status, so a run that reads **Action required** counts as succeeded there. Only the [stage chain tables](#stage-chain-tables) count it as needing a person.

The sentence the agent wrote with its outcome shows in curly quotes in the run card of the issue page and in the **Outcome** panel of the session view, and on hover in the **Status** column of **History**. The [HTTP API](/reference/http-api/#get-apiv1runs-run-history) serves the outcome and the sentence with each run.

## Pipeline

**Pipeline** shows where each issue stands on its way from the tracker to the end of its pull request. It lists the issues of [**Active**](#active), with the same chips and **Rule** menu, and the issues that ended today. Each is a lane across the stations of the workflow.

![Pipeline with the two issues that need attention linked under the title, lifecycle chips, and a lane for each issue across the stations of the workflow, from Tracker and Agent through the pull request reaction stations under a PR loop bracket to Terminal, with the stage named under the Agent station](/img/dashboard/pipeline.webp)

An issue title opens the issue page, and a click elsewhere on the lane opens the peek.

### Stations

The configuration fixes the stations, never an issue. The number over a station counts the lanes that stand there.

| Station | Present when | Detail under the name |
|---|---|---|
| **Tracker** | Always | The first of `tracker.active_states` that is not `tracker.in_progress_state` |
| **Agent** | Always | `tracker.in_progress_state` |
| **Handoff** | `tracker.handoff_state` is set | That state |
| **CI** | `ci_failure` is configured | "failures" |
| **Bot review** | `bot_review` is configured | "comments" |
| **Human review** | `review_comments` is configured | "comments" |
| **Merge** | `merge_conflicts` is configured | "conflicts" |
| **Auto-merge** | `auto_merge` is configured | "when ready" |
| **Merge completion** | `merge_completion` is configured | Its target state |
| **Label commands** | `label_commands` is configured | "labels" |
| **Terminal** | Any [reaction](/reference/reactions/) is configured | The target state of `merge_completion`, else the only terminal state, else "varies" |

The only terminal state counts when `tracker.terminal_states` has one entry and no `auto_merge` reaction is configured. Where the detail reads "varies" or the workflow has two or more terminal states, the lane of an ended issue gives the state the issue reached, or "merged", instead: on the issue page under the station, and on **Pipeline** in the hover of the mark.

### Where an issue stands

An active issue stands at **Agent**, whichever stage it is on, unless one of these applies:

- **Pull request reaction.** While the issue waits on a reaction, it stands at the station of that reaction. So does a session or a retry that the reaction started, such as a CI fix at **CI**.
- **Held handoff.** While the handoff waits for the checks and nothing else is under way, the issue stands at **Handoff**.
- **Handled bot review.** When the `triage` command answered `handled`, the issue stands at **Handoff**, or at **Agent** when the workflow has no handoff state. It stays there, also after a restart, until the bot review's comments change. It reads **Waiting**, and **Bot review** reads "Sortie acted".
- **Missing approval.** A pull request that waits only on a required approval stands at **Human review** and reads **Approval**. A workflow without the `review_comments` reaction never shows this.

An ended issue stands at **Handoff** when it was handed to a person, and at **Terminal** when it was merged or reached a terminal state. Without that station, it stands at the last one. An ending that Sortie did not record has no mark on the lane.

Under **Agent**, an issue in a stage chain shows its stage and place while it stands there, such as "implement (2 of 3)". Elsewhere it shows how many stages are done, such as "2 of 3 stages", or "3 stages" for all. The pull request number stands under **Handoff** once the issue has reached that station.

The heavy line of the track runs to the station where the issue stands, or on to the last reaction station that reads "Sortie acted", "nothing to act on", "escalated", or "needs attention".

### Station marks

A reaction station where the issue does not stand shows what the reaction did during the issue's current pass. The hover gives the reading.

| Hover | Mark | Meaning |
|---|---|---|
| "waiting" | Dashed circle | A reaction is pending there. **CI** also reads this while the [handoff is held](/reference/reactions/#handoff-hold). |
| "waiting on approval" | Dashed circle | The review found no comment to answer, and the pull request still needs a required approval. |
| "needs attention" | Circle in the attention color | A reaction is pending there with an escalation standing. |
| "Sortie acted" | Filled circle | The reaction started work, merged the pull request, or moved the issue, or its triage handled the comments. |
| "nothing to act on" | Filled circle | Sortie watched the reaction and found nothing to act on. |
| "escalated" | Filled circle | The reaction escalated during the pass, and no escalation stands now. |
| None | Empty circle | Sortie has no record of the reaction in this pass. The reaction may still have run. |

Under a station that acted, a count says how often, such as "2 fixes", or "2 runs" for label commands. **Auto-merge** and **Merge completion** have no count. While the handoff is held and the issue stands elsewhere, **Handoff** draws the dashed circle too, without a hover.

### Dense lanes

With more than 24 lanes, counted before any filter, the lanes leave out times, counts, stage notes, and pull request numbers. They group by station while no chip or rule is chosen, and **Show lanes** opens a group.

## Issue peek

The peek shows one issue over **Overview** or **Pipeline** without leaving the list. It opens from a click on a row or lane, or with `Space`, and has its own address, so it can be shared. While it is open, the list holds still and the [live indicator](#live-indicator) reads **Holding**. `J` and `K` move it to the neighboring issue. `Esc`, `Space`, and the browser's Back button close it.

![The peek drawer open over Overview for an issue that was merged, with its title, Sortie's sentence, its lane, the Last session and Issue buttons, the Route, Agent, Sessions, Spent, and Pull request facts under Details, and the runs under What happened so far](/img/dashboard/issue-peek.webp)

The peek has one **Acknowledge** button for each unacknowledged item. **Open live session** stands there while a session runs, and **Last session** otherwise. **Issue** opens the tracker page, and **PR** the pull request.

**Details** holds these facts, each while it applies:

| Fact | Meaning |
|---|---|
| **Route** | The stage and its place in the chain. Absent for an issue outside a stage chain. |
| **This session** | The turn, tokens, and estimated cost of the running session. |
| **Sessions** | The sessions so far, against the limit when one applies. |
| **Tokens** or **Spent** | **Spent** gives the cost and the tokens, with the cost against `agent.max_cost_usd` when that is set. **Tokens** stands in for it without a rate source or a token figure. |
| **Waiting since**, or **Handoff** | When the [handoff hold](/reference/reactions/#handoff-hold) began. It reads **Handoff** while the issue is doing something else. |
| **Handoff limit** | The length of the hold and the time it ends. |
| **CI fixes** | The fixes used during the hold. Absent while a session runs. |
| **Checks** | The latest reading of the checks during the hold. |

**What happens next** says what Sortie does under each condition, such as "When retry 7 comes due". **What happened so far** lists the last 4 runs with their [outcome words](#run-outcome-words) and closes on the current sentence about the issue. Once the issue has ended, that line carries the time it ended.

An issue Sortie no longer knows reads "Sortie no longer knows" and its key.

## Issue page

The issue page shows what happened to one issue, what happens next, and what it has cost. It opens from an issue title on **Overview**, **Pipeline**, and **History**, from the peek, and from the command palette. `Esc` returns to the screen it was opened from.

![Issue page of a finished issue with its breadcrumb, title, and sentence, a Pipeline panel with every station passed, folded stage chapters, a PR loop chapter with a run card, and the Budget and cost, Route, and Issue panels in the margin](/img/dashboard/issue-page.webp)

A notice appears once the agent of a running issue has sent no event for half of its stall timeout. The **Pipeline** panel draws the issue's [lane](#pipeline). "Run history could not be read." over the story means that the runs are missing from the page.

### Story

The story is the issue's history in chapters, newest at the bottom. It opens with the newest 50 runs, and **Show older runs** loads more.

- **A stage name** heads each stage of a chain. "again" marks a stage that ran again.
- **PR loop** holds the work on the pull request, such as CI fixes and review fixes.
- **Work** holds the work outside a stage chain.

In a stage chain, each chapter but the current one starts folded to one line, and a click opens it. Outside a chain, chapters stay open. The folded line gives the [outcome word](#run-outcome-words) of the last run, or the hop that run made or missed.

An issue in a stage chain also gets a summary of the stages done, the current stage with its place, and the stages ahead. **All stages** lists each stage with its time span. A hop that was made reads, for example, "moved to review". One that was not reads "hop to review not made", with the reason: the next stage's label could not be added, or the limit on automatic hops in a row was reached.

Each run is a card. It says what started the run, such as "CI fix" or "Retry after an error", unless a poll or a stage hop did. An error shows when the run recorded one. The tokens and cost read as in the columns of [**History**](#history), and the cost needs a [rate source](#how-the-screens-follow-the-workflow). The cost of a running session stays out until its agent reports usage. A CI failure that Sortie recorded is a line, "CI checks failed", and not a card, since no agent ran.

The story closes on Sortie's current sentence about the issue. It carries the current time while the issue is active, and the time the issue ended after that. A sentence about the handoff carries the time of the handoff, also while Sortie still watches the pull request.

### Attention and retry panels

Each [attention item](#attention-items) of the issue has a card, acknowledged ones included. It is the only place on the dashboard that shows what clears the item.

**Retry N** shows while the issue waits for a retry: when it is **Due**, what it was **Started by**, and the **Error**. A retry that waits for a provider's usage limit shows **Waiting for** "the usage limit to reset" in place of the last two. [**Retry now**](#actions) makes it due at once.

**What happens next** lists what Sortie does under each condition.

### Pull request panel

**Pull request #N** has one line for each watched reaction, with its state, the fixes used of its limit for a reaction that counts them, the time of its next check, and [**Check now**](#actions). The head commit is left out when a sentence or card on the page names it.

| State | Means |
|---|---|
| "fixing" | A session that the reaction started is running. |
| "checks failing", "checks passing" | The last reading of the checks. |
| "comments arriving" | New comments are still coming in, so the reaction waits. |
| "handled" | The `triage` command of a bot review answered `handled` for the current comments, so Sortie starts no session for them. |
| "comments to answer" | The last check found comments the reaction has yet to act on. |
| "waiting on approval" | The human review found no comment to answer, and the pull request still needs a required approval. |
| "conflict" | The pull request has a merge conflict. |
| "waiting" | The reaction waits for its next check. |
| "escalated" | The reaction escalated and needs a person. |

"Handled" outranks "comments to answer", and that outranks "waiting on approval".

While the [handoff is held](/reference/reactions/#handoff-hold) and the issue is not parked, the **CI** line adds the latest reading of the checks. If a CI fix is queued or running during the hold, the **CI** line reads "waiting" or "fixing" and has no **Check now**. A **Handoff limit** meter shows the time left, when the waiting began, and when the limit ends.

### Budget panel

The panel is titled **Budget and cost** when a cost is available, and **Budget** otherwise. It is always there.

| Figure | Meaning |
|---|---|
| **Sessions** | A meter against `agent.max_sessions`, or the count and "no budget". |
| **Tokens** | A meter against `agent.max_tokens`, or the figure and "no budget". |
| **Split** | The tokens by kind, over the finished runs and the running session together. The hover adds **Cache read**. Absent while one of them did not report the kinds. |
| **Cache hit rate** | The share of the input tokens read from the prompt cache. Absent while no input was read from it. |
| **Estimated cost** | The cost so far, with a rate source. Without a running session it reads as in the issue's **History** header. |
| **Cost** | A meter that replaces **Estimated cost** while `agent.max_cost_usd` is set and the cost is known. |

Runs that stopped at a provider's usage limit do not count toward `agent.max_sessions`. **Sessions** leaves them out while the issue runs or is held at its budget, and includes them otherwise.

When the runs of an issue fall into two or more shares, a line under **Tokens** and one under the cost split the figure. The shares are "PR fixes" and the stage runs, or, outside a stage chain, "PR fixes" and each rule. The shares cover the finished runs among the newest 50, so they can add up to less than the figure.

| Share | Tokens | Cost |
|---|---|---|
| "not measured" | No run in it was measured. | No run in it was measured. |
| "unpriced" | Not applicable | Its runs were measured, but no rate priced them. |
| [Lower bound](#lower-bounds-and-hints) | A run in it was not measured or not fully counted. | A run in it was unpriced, not measured, or not fully counted. |

### Route and Issue panels

**Route** gives the **Entry rule** and the **Stage** with its place in the chain, or one **Rule** row outside a stage chain. An issue without a rule has the title **Agent** instead. **Model** reads "agent default" when the configuration names none, and **Effort** shows when the agent takes one.

**Status** and **Labels** of a running issue follow the tracker. They change right after Sortie moves the issue to `tracker.in_progress_state`, and again on every poll tick, so a label added during the run shows within one tick. The state in the head of the [peek](#issue-peek) does the same.

## Session view

The session view shows one agent session of one issue, live while it runs and from the stored events once it has ended. It opens from a run card, from **Open live session** and **Last session**, with `O`, from the [session table](#chart-selection) of **Analytics**, and from the command palette. `Esc` returns to the issue page.

![Session view of a finished session with its facts line, an Outcome panel, an Events pane with turns and folded tool calls, and the Sessions, Usage, Skills, and Details panels](/img/dashboard/agent-session.webp)

The facts under the title name the reaction that started the session when a pull request fix did, and the SSH host when one is used. The number of turns is left out while no turn is complete. These notices and panels depend on the session:

- **A stall notice** shows while a running session has sent no event for half of its stall timeout.
- **A notice that stall detection is off** shows for a running session without a stall timeout.
- **Outcome** shows for a finished session with an error, a sentence its agent wrote, or, on the issue's newest session while nothing runs, Sortie's current sentence about the issue. It is absent when there is none of these.

### Events

**Events** has a line for each event, and masks secrets in tool calls.

| Call | The line shows |
|---|---|
| Shell command | The command. |
| File read or edit | The tool and the file, with the path relative to the workspace. |
| Skill | The tool and the name of the skill. |
| Any other tool | The tool's name. An MCP tool reads as its server and tool, such as "github.get_issue". |

Hovering a line that is cut shows the whole text. Consecutive tool calls fold into one line, which counts them by kind in the order the kinds first appear, and adds up the durations the agent reported. A skill call never folds and ends the fold before it.

The pane holds the newest 1,000 events of the run, or fewer when they are large. A line counts the events not retained, and a run with none left reads "No events retained". The [HTTP API](/reference/http-api/#get-apiv1runsdispatch_idevents-run-events) describes which events Sortie keeps and for how long.

When a failed turn closes a finished session, its line carries the [outcome word](#run-outcome-words) and mark of the run, so a session that stopped at a usage limit shows no cross.

A live session follows its newest event until the reader scrolls up, and follows again once the pane is back at the bottom. Pausing live updates holds the pane still, and the foot line reads "Paused".

### Tokens per turn

Tokens per completed turn, without cache reads. The panel appears once two completed turns have a token figure.

- **Input**, **Output**, and **Cache write** stack into the bar. A turn whose kinds are not known has a plain bar.
- **In progress** is the turn under way, for an agent that reports usage as it happens.
- **Cache read** is a plot of its own under the bars, with its own scale. It is absent while no turn has cache reads.

A turn that ended without usage is listed in **Events** but has no bar. Hovering or focusing a bar names the turn and gives its duration and the tokens of each kind, **Cache read** included, with the **Cache hit rate** while there is one. A plain bar and the turn in progress give one **Tokens** figure instead, and the turn in progress has no duration.

### Sessions panel

**Sessions** lists every session of the issue, newest first, when there is more than one. Each links to its view, except the one on screen. Recorded CI failures are listed too, without a link.

### Usage panel

| Figure | Meaning |
|---|---|
| **Cache hit rate** | Shows while the session has input read from the cache. |
| **Tokens** | The total without cache reads, as a full number. |
| **Est. cost** | The cost in US dollars only, worded as in [**History**](#history). Amounts in the agent's own unit never stand in for it. |
| **Priced from** | The price source of a finished session that used one model, as under [cost per model](#cost-per-model). |
| **Measured from** | How Sortie measured a finished run: "Live protocol", "Live output", or "Saved session files". |
| **Agent reported** | The amounts a finished run's agent reported in its own unit, such as "7.08 credits". |

Without a token figure, **Tokens** stands alone in place of the kinds. It reads "not measured" while a live session has reported no usage, and ["N/A"](#na-and-its-reason) for a finished session.

### Cost per model

The panel has a block for each model that a finished session spent tokens on, when it used more than one. It is absent on a live session, and on a finished one that recorded no spend by model. Each block gives the token figures of that model, then **Est. cost** and **Priced from**:

- **Custom prices**, **Downloaded prices**, and **Built-in prices** are the tables on [**Prices**](#prices).
- **Agent-reported** means that no price table lists the model, and Sortie used the US dollar amount the agent reported.

**Priced from** is absent for a model with no cost. When one of the model's token classes had no rate, its cost is a [lower bound](#lower-bounds-and-hints), and the hover names the classes.

### Skills

**Skills** lists every skill call of the run in the order the calls finished, repeats included, while the session runs and after it ends. It covers the whole run, even when the oldest events are no longer held. The panel is absent in these cases:

- The run has called no skill.
- The agent reports none. Claude Code and Copilot CLI in ACP mode report them.
- The run was recorded before Sortie kept the list.

### Details panel

| Fact | Meaning |
|---|---|
| **Configured** | The configured model, or "agent default". |
| **Reported model** | The model the agent named, or "not reported". |
| **Effort** | The configured effort, when the agent takes one. |
| **Host** | The SSH host, when one is used. |
| **Workspace** | The folder of the workspace while the session is live. The hover gives the full path. |
| **Session ID** | The first 8 characters. The hover gives the full ID. |
| **Stall timeout** | The timeout while the session is live and stall detection is on. |

An address that names no session reads "No such session".

## History

**History** lists finished runs grouped by issue, 20 issues at a time. The issue with the newest finished run comes first. Filters count: with one set, the newest run that matches decides the order.

![History grouped by issue, with a Tokens and Cost switch, the Issue key field, and the Rule, Run status, and Hop to filters above a table of runs with their status, rule, agent and model, skills, duration, turns, estimated cost, and finish time](/img/dashboard/history.webp)

Each filter is part of the address.

| Filter | Matches |
|---|---|
| **Issue key** | An issue whose whole identifier or display key equals the text, case included. Enter applies it. |
| **Rule** | Runs of one dispatch rule, of `dispatch.default`, or of no rule. Shown when the workflow has dispatch rules. |
| **Run status** | The recorded status: **Succeeded**, **Failed**, **CI failed**, **Needed input**, **Stopped at a budget**, **Usage limit reached**, or **Cancelled**. |
| **Hop to** | Runs whose hop to one stage was due, made or not. Shown when the workflow has stage chains. |

### Issue headers

Each issue has a header row, with its newest runs beneath it. The title opens the issue page. An issue that is no longer active shows when it ended.

The run count, tokens, and cost cover all runs of the issue, whatever the filters list. In **Cost**, the amounts the agents reported in their own unit follow the estimated cost, one for each unit. Hovering the tokens lists their kinds.

### Run columns

| Column | Shows |
|---|---|
| **Status** | The [outcome word](#run-outcome-words). The hover gives the sentence the agent wrote with its outcome, else the recorded error. |
| **Rule** | The dispatch rule, and the hop the run made or missed. Shown when the workflow has rules. |
| **Agent** | The agent kind and the model. The hover names the configured model when the agent reported another. |
| **Skills** | The skills the run called, in call order, repeats included. The hover marks failed calls with "(failed)". |
| **Duration**, **Turns**, **Finished** | The time from start to end, the completed turns, and when the run ended. |
| **Tokens** | The tokens without cache reads. Shown in **Tokens**. |
| **Est. cost** | The estimated cost in US dollars. Shown in **Cost**. |

**Skills** is empty for a run that called no skill, and for a run recorded before Sortie kept skill calls.

The hover of **Tokens** lists **Input**, **Output**, **Cache write**, and **Cache read**, and the **Cache hit rate** while the run read input from the cache. Then it says how Sortie measured the run. A run whose kinds are not known has only that second part.

**Est. cost** depends on what is known about the run:

| Known | Cell | Hover |
|---|---|---|
| A dollar figure | The dollar figure | When the agent reported amounts in its own unit: the exact dollar amount and those amounts |
| Tokens, but no price for the model | "unpriced" | The model, and amounts in the agent's own unit |
| No tokens, but amounts in the agent's own unit | The amounts, such as "7.08 cr" for credits or "3 req" for premium requests | The amounts in full, and the agent |
| None of these | ["N/A"](#na-and-its-reason) | The reason |

"Run history is not available." means that Sortie has no run history, or could not read it. "Run history could not be read." means that the request failed in another way, such as with no answer.

## Analytics

**Analytics** shows how finished runs went over a range of time, and what they spent. The range menu offers **Last 24 hours**, **Last 7 days** (the default), **Last 30 days**, **Last 90 days**, and **All time**. Hovering it gives the start of the range, except for **All time**. Warnings about the data in the report precede the figures.

![Analytics over the last 7 days with a Tokens and Cost switch, the success rate and summary figures, the Outcomes bar, the Spend chart split by token kind, a stage chain funnel table, and the By rule breakdown table](/img/dashboard/analytics.webp)

The [**Tokens** and **Cost** switch](#tokens-and-cost-switch) chooses between the figures marked with either view. A range without a finished run reads "No run finished in this range.", or "No run has finished yet." for **All time**, and shows no chart, even while a running session has already spent in it.

### Summary

| Figure | Meaning | Shown |
|---|---|---|
| **Runs** | Finished runs. | Always |
| **Issues** | Issues with a run in the range, each counted once. | Always |
| **Duration** | The median duration of succeeded runs. | Once a run succeeded |
| **Turns** | The mean turns per succeeded run. | Once a run succeeded |
| **Cache write**, **Cache read** | The cache writes and cache reads of the runs. | In **Tokens**, once the range holds cache reads |
| **Cache hit rate** | The share of all input tokens that was read from the prompt cache. | In **Tokens**, once the range holds cache reads |
| **Tokens** | Tokens without cache reads. | In **Tokens** |
| **Estimated cost** | The cost of all runs in the range. | In **Cost** |
| **Cost per run** | The cost of all runs, failed ones included, divided by the succeeded runs that reported usage. | In **Cost**, once a run succeeded |

**Estimated cost** is a [lower bound](#lower-bounds-and-hints) while a run in the range is unpriced, priced only in part, or without a token figure. Without an amount it reads "unpriced" when a run is unpriced, ["N/A"](#na-and-its-reason) when the runs were not measured, and "none" when no run could spend, as for recorded CI results. **Cost per run** is worded the same, and reads "N/A" when there is a cost but no succeeded run has a token figure.

### Change from the previous range

The line under each figure compares it with the previous range, which has the same length and ends where the range starts. **Last 7 days** compares with the 7 days before them. While the chart is zoomed, the same holds for the zoomed window.

| Figure | Change reads |
|---|---|
| A count, a duration, an amount, or tokens | A signed whole percent, such as "+18%", or a multiple, such as "2.7x", from double the previous figure on. |
| The success rate and **Cache hit rate** | Whole percentage points of the unrounded rates, such as "+3 pts". Two rates that both read "99%" can differ by a point. |

Hovering a change gives the previous figure, except for the success rate. The hover does not mark a previous figure that is a [lower bound](#lower-bounds-and-hints). Lower bounds compare by their full amount, not by the cut one shown.

The line is empty in these cases:

- **All time** is chosen and the chart is not zoomed.
- The previous range has no runs, is still loading, or could not be read.
- One of the ranges has no value for the figure.
- The previous figure is 0 and the change would be a percent or a multiple.

### Outcomes

One bar divides the runs by how they ended. Outcomes without runs are left out.

- **Succeeded**: runs recorded as succeeded, whatever [outcome](#run-outcome-words) the agent declared.
- **Stopped**: runs that needed a person, stopped at a budget, or reached a usage limit.
- **Cancelled**: cancelled runs.
- **Failed**: all others, CI failures included.

### Chart over time

Estimated cost (**Spend**) or tokens without cache reads (**Tokens per** the size of a bar) for each period, over the turns of finished and running sessions. A turn counts in the period it ended in, so a long run spreads over several bars, and a turn of a running session counts as soon as it ends. All dates and times are in UTC.

| Range | Bar size |
|---|---|
| **Last 24 hours** | 15 minutes |
| **Last 7 days** | 1 hour |
| **Last 30 days**, **Last 90 days** | 1 day |
| **All time** | 1 month |

A bar stacks the token kinds:

- **Input**: input tokens neither read from nor written to the prompt cache
- **Output**: output tokens
- **Cache write**: input tokens written to the cache
- **Cache read**: input tokens read from the cache. **Spend** stacks their cost. The tokens chart draws them in a plot of their own under the bars, with its own scale, while a period has any.

The first bar is always a whole period: a range starts at the first period boundary at or after its start, and **All time** starts with the period of the earliest activity. The last bar is the period under way, unless a zoomed window ends in the past.

The sums of the chart need not equal **Summary**, which counts the runs that finished in the range. A spend ceiling differs too: it counts a finished run whole in the window it ended in, and adds the cost so far of running sessions. The [JSON report](/reference/cli/#spend-by-period) has the same periods, without the turns of running sessions.

#### Bars without a full figure

| Bar | In **Spend** | In the tokens chart |
|---|---|---|
| Diagonal hatch | A run of the period is unpriced, priced in part, or without usage, so the real cost is higher. | A run was not measured or not fully counted, so the real figure is higher. |
| Thin line | The cost is unknown, because no run could be priced or measured. | No run has a token figure. The note reads "not measured". |
| One plain fill | A run recorded before Sortie kept turn records counts in the period, so the kinds are not known. | Not applicable |
| No bar | No activity, or no spend. | No activity, or no tokens. |

A run recorded before Sortie kept turn records counts whole in the period it finished in.

Hovering a bar, or moving the keyboard focus to it, opens a note with its figures. A period without activity reads "No agent turns in this period." A period without a cost reads "Cost unknown. The runs could not be priced or measured.", also when its turns used no tokens.

#### Average, peak, and scale

The average and the peak leave out the period under way. The average, drawn as a dashed line, counts every other period, empty ones included. The peak is the earliest period with the highest figure. Both count a period without a known figure as 0.

The top of the scale is the smallest 1, 2, or 5 times a power of ten that holds the highest bar plus a fifth of it, the period under way included.

### Chart selection

A press on a bar selects its period, and a drag across bars selects a stretch. A press on the only selected bar clears the selection. The [chart keys](#analytics-chart-shortcuts) do the same.

The block under the chart describes the selected span:

| Figure | Meaning |
|---|---|
| **Estimated cost** or **Tokens** | The total of the span. Hovering it lists the token kinds, when they are known. |
| **Previous hour**, and so on | The change from the stretch of as many periods before the span, worded as in [**Summary**](#change-from-the-previous-range). |
| **Prior 24 hours average**, and so on | For one period, its figure as a multiple of the average period before it. |
| **Average per hour**, and so on | For several periods, the total divided by their number. |
| **Turns**, **Tool calls**, **Errors** | What the sessions did in the span. Runs recorded before Sortie kept turn records add nothing. |

The stretch for the prior average depends on the bar size: the hour before for bars of 5 or 15 minutes, 24 hours for hours, 7 days for days, and 3 months for months. While the span holds the period under way, its figures so far are compared with whole periods.

A span without activity reads zero. An unknown cost reads "unknown", and unmeasured tokens read "not measured". Any other figure without a value reads "–", such as a change from 0.

A table lists the sessions that ran in the span, the largest **Share** of the total first, then the most turns. Its turns, cost, and tokens are the part of the session inside the span. **Status** is the recorded status. A row opens the [session view](#session-view), unless the session has no dispatch ID. "Run statistics could not be read." stands in place of the table when the read failed. The data comes from [`GET /api/v1/stats/span`](/reference/http-api/#get-apiv1statsspan-sessions-behind-a-stretch-of-spend).

The address keeps the selection as `at`, the start of its first period, and `to`, the start of its last. Both are UTC minutes, such as `2026-10-28T15:30`, and `to` is absent for one period. A selection that matches no bar on screen draws nothing. The units switch keeps the selection. Choosing a range or zooming clears it.

### Chart zoom

**Zoom in** narrows the whole screen to the selected span: every figure and table then reports the runs that finished in it, and the chart the turns that ended in it. The line under the title still names the range, and the range menu names the window in UTC.

**Zoom in** shows for a span longer than 5 minutes that leaves out part of the chart or would change the bar size. The length of the window sets that size:

| Window up to | Bar size |
|---|---|
| 14 hours | 5 minutes |
| 42 hours | 15 minutes |
| 7 days | 1 hour |
| 168 days | 1 day |
| Longer | 1 month |

Zooms nest. **Zoom out** removes the innermost one, and **Reset zoom** removes all. Choosing a range clears the zoom too, also when it is the range already shown. A zoomed window without a finished run reads "No run finished in this range." over the chart.

The address keeps each level in `zoom` as `from/to` in UTC minutes, joined by commas, the innermost last. A reload or a shared link opens the same range, zoom, and selection. The browser's Back button leaves the screen instead of undoing a zoom or a selection, because both replace the browser's history entry.

### Stage chain tables

Each [stage chain](/concepts/stage-chains/) gets a table with a row for each stage. Chains that share a stage share a table.

| Column | Counts |
|---|---|
| **Runs** | Finished runs of the rule, retries and pull request fixes included. |
| **Entered** | Passes through the stage, each counted once, also those going on now. |
| **By label** | Passes that arrived by a stage label a person put on the issue. |
| **Advanced** | Passes that hopped to the next stage. On the last stage, passes that succeeded without needing a person. |
| **Ceiling** | Hops refused by `dispatch.max_consecutive_hops`. |
| **Hop failed** | Hops that could not add the next stage's label. |
| **No hop** | Passes that ended without a hop being due. The hover names the reasons. |
| **In stage** | Passes whose run is going or retrying now. 0 in a zoomed window that ends in the past. |
| **Median** | The median run time of a pass. Waits between retries and pull request fixes are left out. |

### Breakdown tables

Each table groups the runs of the range. A column header sorts it, except **Split**, and values that are not known sort last.

| Table | Groups runs by | Shown |
|---|---|---|
| **By rule** | Dispatch rule | When the workflow has rules and a run used one |
| **By model** | Model, with the tokens and cost of that model | When the range has runs |
| **By agent** | Agent kind | When the range has runs |
| **By run status** | Recorded status | When the range has runs |
| **By retry trigger** | What caused a retry, or "Not a retry" | When the range has runs |
| **Why runs started** | A poll, a retry, a continuation, a stage hop, or a pull request reaction. "CI result" is a recorded CI failure, and "Not recorded" a run without a known cause. | When the range has runs |
| **By skill** | Skill name | When a run called a skill |

A run that used two models counts in both rows of **By model**, so the rows can add up to more than the runs of the range. A run without spend by model counts under the model the agent reported, else the configured one, else "Not reported".

| Column | Meaning |
|---|---|
| **Success** | The share of the group's runs that succeeded. **By run status** has **Share** instead, the group's part of all runs. |
| **Duration** | The median to the 95th percentile, over every run of the group. |
| **Split** | The tokens by **Input**, **Output**, and **Cache write**. The hover adds **Cache read**. Empty for a row without tokens. |
| **Cache hit rate** | The share of the row's input tokens read from the prompt cache. Empty without cache reads. |
| **Per run** | The cost of the group's runs, divided by its succeeded runs that reported usage. "N/A" when the group has a cost but no succeeded run has a token figure. |

**Tokens**, **Est. cost**, and **Per run** are worded like the figures of [**Summary**](#summary).

#### By skill

**Runs** counts the runs that called the skill, once each, and **Calls** counts every call. **Failed calls** counts the calls that ended in a tool error. The table starts with the most runs first, then by name.

Runs recorded before Sortie kept skill calls have none on record. While the range holds such a run, the counts are lower bounds, and their hover reads "At least this many. It leaves out runs Sortie recorded before it kept skill calls." The same counts are the `skill_calls` member of the [run statistics report](/reference/cli/#skill-calls).

## Health

**Health** shows whether Sortie itself works, with a row for each check.

![Health with the Database, Dispatch preflight, WORKFLOW.md, Tracker poll, and GitHub checks, and the Poll loop and Process panels beside them](/img/dashboard/health.webp)

| Check | Shows |
|---|---|
| **Database** | Whether the SQLite state database is reachable. |
| **Dispatch preflight** | Whether the last poll tick passed preflight. While it fails, no new issue starts. |
| The workflow file, by its name | When the file loaded last. On failure, how many reloads in a row failed and which load is still in effect. |
| **Tracker poll** | The result of the last poll. |
| **GitHub**, **GitLab**, or **Gitea** | Whether Sortie's reads from the provider succeed. Shown when a source control provider is configured. |

A failed check also shows its error, when it has one. The times of the last load, here and in **Config loaded** under **Process**, move with every good poll tick, which reloads the file. They are not the time of the last edit.

The TLS certificate has no row. A certificate that ends soon or does not load is an [attention item](#attention-items).

## Workflow

**Workflow** shows the configuration in effect: the last WORKFLOW.md that loaded. "Configuration as of" gives the time of that load, which every good poll tick renews. While a newer edit fails to load, the line adds "no new issue starts until the newer edit loads."

![Workflow with the Dispatch panel showing one stage chain, the Reactions table, and the Tracker, Agent, and Token rates panels](/img/dashboard/workflow.webp)

Some values are those Sortie started with, and an edit changes them only after a restart: **Kind** and **Project** under **Tracker**, and every reaction setting except the limit and escalation of `ci_failure`.

| Panel | Contents |
|---|---|
| **Dispatch** | The rules outside any chain, then each [stage chain](/concepts/stage-chains/) with its stages in order, up to the handoff state or the chain it joins. |
| **Reactions** | The configured [reactions](/reference/reactions/) with their limit and escalation. |
| **Tracker** | The tracker, its states, and the poll interval. |
| **Agent** | The agent settings and the budgets of an issue. |
| **Token rates** | The [`token_rates`](/reference/workflow-config/#token_rates) entries, per million tokens. |

With a stage chain, **Dispatch** also gives the limit on automatic hops in a row.

**Limit** under **Reactions** depends on the kind:

| Kind | Limit |
|---|---|
| `ci_failure`, `merge_conflicts` | Fixes |
| `review_comments`, `bot_review` | Fix runs |
| `auto_merge` | The merge strategy |
| `merge_completion` | The target state |
| `label_commands` | The review and fix labels |

**Usage reporting** under **Agent** says for each agent kind in use whether it "reports tokens" or "reports none". "not declared" means that Sortie does not know. See the [usage reporting table](/reference/workflow-config/#usage-reporting-by-agent-kind).

| Text under **Token rates** | Means |
|---|---|
| "Not priced without `input_per_mtok` and `output_per_mtok`." | The entry for an agent kind lacks one of these rates, so it prices nothing. |
| "Not set: costs come from the price table." | There is no entry, and a price table is in force. |
| "Not set: no cost is shown." | There is no entry and no price table. |

## Prices

**Prices** shows which rate prices each model and where that rate comes from. It shows no cost. The data comes from [`GET /api/v1/prices`](/reference/http-api/#get-apiv1prices-prices-in-force).

![Prices with the Prices in force, Token rates, Downloaded prices, and Built-in prices panels, and a Models table giving each model's agent, the source that prices it, its input, output, cache read, and cache write rates per million tokens, when it was last used, and its runs](/img/dashboard/prices.webp)

### Price sources

| Panel | Contents |
|---|---|
| **Prices in force** | The price table with the highest precedence, the date of its prices, and their age in whole days. An old date raises no warning. |
| **Token rates** | The [`token_rates`](/reference/workflow-config/#token_rates) entries in force, which win over every table. |
| **Custom prices** | The table of [`price_table.replace_file`](/reference/workflow-config/#price_table) or `price_table.replace_url`. Shown only while one of them is set. |
| **Downloaded prices** | The shared table that Sortie downloads from `price_table.fetch_url`. |
| **Built-in prices** | The table built into the binary. |

**In force** can read "Yes" for both **Downloaded prices** and **Built-in prices**. The built-in table then prices the models that the downloaded one lacks.

| Status | Means |
|---|---|
| **Loaded**, or **On** for the built-in table | The source holds a table. |
| **Not loaded yet** | No download has delivered a table, and none has failed. The tables of lower precedence price runs. |
| **Failing** | The latest download failed, or the latest load of WORKFLOW.md failed on `price_table.replace_file`. |
| **Off by** a setting | `price_table.fetch` or [`SORTIE_PRICE_TABLE_FETCH`](/reference/environment/#price-table-variables) turns the download off. A source that is off never reads as failing. |
| **Off** | `price_table.embedded` is `false`. |

After a failed download, the table from an earlier one stays in force. Without one, the tables of lower precedence price runs.

These facts of a panel need more than their label:

- **Version** is the first 12 characters of a content digest, after `sha256:`. For **Built-in prices** it is the upstream revision, and **Version date** is the date of that revision. The hover gives the whole value.
- **Loaded**, for a custom file, is the time Sortie first read the file's current content. A custom address has the download times instead, as **Downloaded prices** does.

### Models table

The table has a row for each agent kind and model that run history records with token usage, and for each model the workflow configures: in the `agent` settings, in the dispatch default, or in a dispatch rule. The same model under two agent kinds has two rows. The latest use comes first until a column is sorted, and the address keeps the sort.

| Column | Shows |
|---|---|
| **Model** | The model, or "Model not reported" for runs that named none. |
| **Priced by** | **Kind entry**, **Model entry**, **Custom prices**, **Downloaded prices**, or **Built-in prices**. Empty while nothing prices the model. |
| **Input**, **Output**, **Cache read**, **Cache write** | The rate in US dollars per million tokens. When the rates of a row have different sources, the hover names the source. |
| **Last used** | When the latest recorded run of the model finished. Empty for a model that only the workflow names. |
| **Runs** | The recorded runs that used the model. |

"Model entry and Downloaded prices" under **Priced by** means that the entry takes some rates from that table.

| Rate | Means |
|---|---|
| "not set" | No source gives a rate for these tokens. |
| `$0.00` | A source sets the rate to zero. |
| "input rate (not set)" | A [kind entry](/reference/workflow-config/#kind-entries) leaves the cache rate out, so its input rate applies. |

**Search models** keeps the models whose name contains the text, ignoring case. `Esc` empties it.

Without run history the whole screen, sources included, reads "Run history is not available."

## Attention items

An attention item is one problem that needs a person. Sortie derives the items from its own state, so an item exists exactly while its cause does.

| Items | Severity | Buttons |
|---|---|---|
| [Parked issues](#parked-issues) | Warning | **Acknowledge**, **Issue** |
| [Handoff without passed checks](#handoff-without-passed-checks) | Warning | **Acknowledge**, **PR** |
| [Issue budgets](#issue-budgets) | Warning | **Acknowledge** |
| [Escalated reactions](#escalated-reactions) | Warning | **Acknowledge**, **PR**, or **Issue** for merge completion |
| [Spend ceilings](#spend-ceilings) | Critical | **Acknowledge** |
| [Configuration that does not load](#configuration-that-does-not-load) | Critical | **Acknowledge** |
| [TLS certificate](#tls-certificate) | Warning | **Acknowledge** |

**Issue** and **PR** appear only when Sortie knows the address. Without a pull request address, **Issue** takes the place of **PR**.

Spend ceilings, configuration, and the certificate belong to no issue, so their items open no peek. What clears an item shows only on the [issue page](#issue-page), and for these items nowhere on the dashboard.

A file that failed to load and a failed preflight are failing [health checks](#health), so the status card reads **Degraded** until the check passes. A spend ceiling and the certificate are not health checks, and the card counts them as items that need attention.

### Acknowledged items

**Acknowledge** tells Sortie that a person has seen the item. It fixes nothing. The item leaves **Needs attention** and every count of items that need attention: in the rail, the status card, the browser tab, and the headline of **Overview**.

The issue stays in **Active** and reads **Held** once all its items are acknowledged. Its page shows each item with the time it was acknowledged. An acknowledged item without an issue remains only in the counts of acknowledged items.

Sortie stores the acknowledgement, so it survives a restart, and it ends together with its cause. A new cause, such as a second park of the same issue, makes a new, unacknowledged item.

### Parked issues

Sortie parked the issue under a label, after one of these causes:

| Reason | Cause |
|---|---|
| "Parked: the agent needs a person" | The agent stopped because it cannot go on without a person. |
| "Parked: no evidence of work" | Runs ended without evidence of work as many times in a row as `agent.max_consecutive_absences` allows. |
| "Parked: model token limit reached" | The prompt, the conversation, or an answer of a run reached a token limit of the model. |
| "Parked: the agent declined" | The agent declined to continue a run. |
| "Parked: the agent asked for input" | A run stopped because the agent asked for input. |
| "Parked: unreadable run outcome" | A run ended with an outcome Sortie could not read. |

The item names the label, which is `reactions.review_comments.escalation_label`, or `needs-human` without that setting. It clears when a poll tick finds the label removed, or finds that the issue left the state it was parked in. The removal counts only after Sortie has seen the label on the issue. Once the item has cleared, Sortie can start the issue again like any other issue in an active state. See [runs that wait for a person](/reference/state-machine/#runs-that-wait-for-a-person).

### Handoff without passed checks

"Handed off without passed checks" means that a [handoff hold](/reference/reactions/#how-a-handoff-hold-ends) ended and the issue needs a person. The explanation says how the checks stood.

The item clears when the issue reaches a terminal state or leaves the handoff state. Unless the pull request was closed, a passing check, a new commit, a merge, or a close clears it too.

### Issue budgets

"Session budget reached", "Token budget reached", and "Money budget reached" mean that the issue used up `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd`. "at least" before the tokens or the cost marks a [lower bound](#lower-bounds-and-hints).

The item clears on the next poll tick after the limit is raised above what the issue has used, or removed. It also clears when the issue leaves the active tracker states and, while its pull request is watched, the handoff state.

### Escalated reactions

"CI escalated", "Review comments escalated", "Bot review escalated", "Merge conflict escalated", "Auto-merge escalated", and "Merge completion escalated", each "on #N", mean that a [pull request reaction](/reference/reactions/) escalated. The item's text on the issue page states every way to clear it, such as raising the reaction's limit.

The item clears when the cause is resolved, when the pull request merges or closes, or when the issue reaches a terminal state or leaves the handoff state. The pull request of a merge completion has already merged, so that item clears with the state of the issue, or when a missing merge commit is reported.

### Spend ceilings

"Daily spend ceiling reached", "Weekly spend ceiling reached", and "Monthly spend ceiling reached" mean that the estimated cost of the whole instance reached `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd`. Sortie then starts no agent session for any issue. Sessions already running finish. "at least" before the spend marks a [lower bound](#lower-bounds-and-hints).

The item clears when the UTC day, week, or month ends, or on the next poll tick after the ceiling is raised above the spend or removed. A UTC week ends at the start of Monday. Dispatch resumes once [every reached window](#budget-card) has cleared.

### Configuration that does not load

| Reason | Cause | Clears when |
|---|---|---|
| "&lt;file&gt; failed to load" | An edit of WORKFLOW.md did not load. The configuration that last loaded stays in effect. | The file loads. Sortie tries on every save and every poll tick. |
| "Dispatch preflight failed" | The last poll tick did not pass the preflight. | A poll tick passes the preflight. |

While either item stands, poll ticks dispatch nothing.

### TLS certificate

| Reason | Cause | Clears when |
|---|---|---|
| "TLS certificate expires soon" | The certificate in `server.tls` is in the last 30 days of its life, or in the last fifth when that is shorter. | Sortie loads a renewed certificate. |
| "TLS certificate has expired" | The certificate has ended, and browsers and scripts refuse to connect. | Sortie loads a renewed certificate. |
| "TLS certificate cannot be loaded" | The files in `server.tls` do not load. Sortie goes on serving the earlier certificate. Without one, every HTTPS connection fails. | Both files load. |

Sortie looks for a renewed certificate every minute. A container that mounts the files one by one can keep the old ones until it restarts. An item about the end of the certificate also gives the error when the replacement files do not load.

### Unread markers

A bold title under **Ended today** marks an ending that nobody has opened in this browser. It counts as read once the issue is shown in the peek or on its page. **Mark everything read** marks every ending loaded for today. Attention items carry no such marker.

Read state belongs to the browser, so another browser starts unread.

## Actions

These actions change what Sortie does. Each answers with a short message that states the result.

| Action | Where | What it changes |
|---|---|---|
| **Acknowledge** | Each unacknowledged item on **Overview**, in the peek, and on the issue page | Records that [a person saw the item](#acknowledged-items). |
| **Retry now** | The **Retry N** panel of the issue page. Disabled once the retry is due. | Makes the scheduled retry due at once. |
| **Check now** | Each watched reaction on the issue page | Moves the reaction's next check to the next poll tick. It does not run the check on the spot. |
| **Refresh now** | The command palette and `R` | Asks Sortie to poll the tracker now. |

**Retry now** skips the wait for a provider's usage limit, for this one firing. All other checks of a retry still apply: a free agent slot and SSH host, the spend ceilings, the issue's session, token, and money budgets, and its tracker state. A retry that fails one is released, or put back at the same attempt number, where the usage limit can hold it again. [After Retry now](/reference/state-machine/#operator-requests) says when it is due.

The HTTP API documents the routes: [acknowledge](/reference/http-api/#post-apiv1attentionidacknowledge-acknowledge-an-attention-item), [retry](/reference/http-api/#post-apiv1retriesidentifierrun-run-a-scheduled-retry-now), and [check](/reference/http-api/#post-apiv1reactionsidentifierkindcheck-check-a-pending-reaction-now).

### Messages when nothing changed

| Message | Means |
|---|---|
| "Sortie did not answer. Nothing changed." | The request got no answer. |
| "Nothing queued: Sortie is shutting down.", "Nothing acknowledged: Sortie is shutting down." | Sortie is stopping. |
| "Sortie could not save the request; nothing changed", "Sortie could not save the acknowledgement; nothing changed" | Sortie cannot write to its database. The Sortie log has the cause, and the button can be pressed again. |
| "This item cleared before it was acknowledged." | The cause ended in the meantime. |
| "This action needs the operator role." | The person lost the role while the button was on the screen. |
| "Sortie could not read its authentication state, so it did not serve the request." | Sortie cannot read its database, so it cannot check the person's access. |

### Actions by role

The actions need the role `operator` or `admin`, and the dashboard shows both roles the same buttons. A visitor whom Sortie serves [without an account](#security) is an `operator`.

A viewer sees everything else: each item with its reason and its **Issue** or **PR** button, when it was acknowledged, the **Retry N** panel, and the state and next check of each reaction. For a viewer:

- The buttons are absent, and the palette does not list **Refresh now**.
- `R` and `E` do nothing and are not on the shortcut sheet.
- `A` does nothing on an item without a tracker or pull request button.

Pausing live updates, marking endings as read, and choosing a theme work for every role, because they change only this browser.

## Live updates

The dashboard holds a connection to Sortie's [change stream](/reference/http-api/#get-apiv1events-change-signals-and-agent-events), and rereads what the open screen shows when Sortie reports a change. No timer reloads the page. A session view receives the events of its session over the same connection.

| Screen | Rereads |
|---|---|
| **History** | At most once every 5 seconds |
| **Analytics** | At most once every 30 seconds |
| **Prices** | Only when it opens and when the browser window regains focus |
| All others | On each change |

A reload of WORKFLOW.md or a finished download therefore shows on **Prices** only after the screen is reopened or the window is focused again.

**Refresh now** answers "Tracker poll and reconciliation queued.", or says that its request joined a poll that was already queued.

### Pause

`P`, the palette, and a press on the live indicator pause this tab. The screens hold still, a session view adds no events, and the title and icon of the tab stay as they were. Resuming applies what changed in the meantime. Reloading the page ends the pause.

### Live indicator

The indicator in the top bar says how fresh the screen is. The first row that applies wins.

| Indicator | Means |
|---|---|
| **Paused** | Live updates are paused. |
| **Holding** | A [peek](#issue-peek) is open over **Overview** or **Pipeline**, and the list holds still. |
| **Reconnecting** | The change stream is not open. The dashboard tries again after growing delays of up to 30 seconds, and also after 45 seconds of silence. |
| **Not updating** | The dashboard could not read Sortie's state. The hover gives the time of the last update. |
| **Poll failing** | The stream is open, but the last tracker poll failed. The hover gives the time of the next try. |
| **Live** | The stream is open, and the last poll did not fail. The hover gives the time to the next poll, when one is scheduled. |

### Lost access

Sortie checks at least every 15 seconds whether each open connection may still receive updates, and closes it when it may not:

- **Access has ended**, because the session is over or sign-in was turned on. The [sign-in screen](#sign-in-screen) appears.
- **Access cannot be verified**, because Sortie cannot read its database. The screen keeps what it last read, the indicator reads **Reconnecting**, and the dashboard tries again until Sortie answers.

### New version

When the version of the running Sortie differs from the one this tab first saw, a message with a **Reload** button says so and stays until it is dismissed.

## How the screens follow the workflow

Much of the dashboard depends on WORKFLOW.md. A part that is missing from a screen is usually not configured.

| Configured | Appears |
|---|---|
| [Dispatch rules](#dispatch-rules-and-stage-chains) | The **Rule** menus, filters, and columns |
| [Stage chains](#dispatch-rules-and-stage-chains) | Stages on rows, lanes, and the issue page, and chain tables in **Analytics** |
| [Pull request reactions](#reactions-and-stations) | Reaction stations, and the **Pull request** panel |
| [A rate source](#rate-sources) | Costs outside the session view, and the **Tokens** and **Cost** switch |
| An agent kind that [reports no usage](#agents-without-token-usage) | Stand-ins for token figures |
| A [budget or ceiling](#budgets-and-ceilings) | Meters and attention items |

### Dispatch rules and stage chains

Without [dispatch rules](/reference/workflow-config/#dispatch), issues run on the default agent. With them, these appear:

- The **Rule** menu on **Overview** and **Pipeline**, and the rule on each row and run
- The **Rule** filter and column in **History**
- **By rule** in **Analytics**, once a run used a rule other than the default

[Stage chains](/concepts/stage-chains/) add these:

- The chains as groups in the **Rule** menu, and the chains under **Dispatch** in **Workflow**
- The stage and its place on rows, such as "implement, 2 of 3", the stage note on lanes, and "stages done" in the legend of **Pipeline**
- The stage summary and the stage chapters on the issue page
- The **Hop to** filter in **History**, and the [stage chain tables](#stage-chain-tables) in **Analytics**

### Reactions and stations

Each configured [reaction](/reference/reactions/) has a station on **Pipeline** and the issue page. Reactions also bring the **Waiting on PR** chip, the **PR loop** chapters, the **Pull request** panel with **Check now**, and escalations as attention items. Without reactions, the lane ends at the handoff state.

### Rate sources

A rate source is the built-in price table, a downloaded table, a [`price_table.replace_file`](/reference/workflow-config/#price_table) table, or a [`token_rates`](/reference/workflow-config/#token_rates) entry. [**Prices**](#prices) shows which are in force. With one, costs appear in run cards, the peek, the **Budget and cost** panel, and the **Ended today** line, and **History** and **Analytics** get their **Cost** view.

The built-in table is on by default. Costs disappear only when `price_table.embedded` is `false` and no replacement file, accepted download, or `token_rates` entry is in force. **History** and **Analytics** then show tokens. For a session with measured tokens, the session view still has **Est. cost**, which gives the US dollar amount the agent reported, or reads "unpriced".

### Agents without token usage

For an agent kind that [reports no token usage](/reference/workflow-config/#usage-reporting-by-agent-kind), a running session reads "not measured" in place of its tokens. A finished run reads ["N/A"](#na-and-its-reason) in place of its tokens and its cost, or gives the amounts in the agent's own unit as its cost. **Usage reporting** in **Workflow** reads "reports none".

### Budgets and ceilings

| Setting | Appears |
|---|---|
| `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, `agent.max_monthly_cost_usd` | The [**Budget** card](#budget-card) on **Overview**, and the [spend ceiling items](#spend-ceilings) |
| `agent.max_sessions`, `agent.max_tokens`, `agent.max_cost_usd` | The meters of the [budget panel](#budget-panel), and the [issue budget items](#issue-budgets). The **Cost** meter also needs a rate source. |

See [how to control agent costs](/guides/control-costs/).

## How figures are written

Costs are estimates, built from the rates in force. A model that no rate prices counts at the US dollar amount its agent reported, if it reported one. A finished run keeps the cost recorded when it finished, whatever the rates say now.

Token figures leave out cache reads, which show separately where the dashboard has them. `agent.max_tokens` leaves them out too, so the **Tokens** meter counts the same figure. Estimated costs include cache reads, and so does the **Cost** meter.

| Figure | Written as |
|---|---|
| Tokens | "830K" or "48.03M". In full under 1,000, and in the session view under **Usage**, under **Cost per model**, and in the notes of **Tokens per turn**. |
| Cost | "$0.00" only for a cost of zero. A cost between zero and one cent reads "under $0.01". |
| Duration | At most two units, such as "1h 17m". Under one second it reads "< 1s". |
| Share | A share between 0 and 100 percent never rounds to either end. |

A figure Sortie does not have is never written as zero. How Sortie measures a run, and what makes a figure a lower bound, is explained in [spend measurement](/concepts/spend-measurement/).

### Lower bounds and hints

A dotted underline marks a figure with a note, which hovering or tapping opens. The note says what the figure leaves out, or where it comes from.

A lower bound is a figure whose real value is higher. Most are cut, never rounded up, so that the text does not exceed the known amount. The figure itself carries no "at least", which only [some sentences](#wording) use.

| Lower bound | Cut to |
|---|---|
| Tokens | The digits shown: 1,699,999 reads "1.69M" |
| Cost | Two decimals, or the first digit that is not zero under one cent: "$0.004" |
| Amount in an agent's own unit | At most two decimals |

The session view writes the exact token count instead. In **Analytics**, the figures in the chart's notes and the token total of a selection are rounded instead of cut. The average, the peak, and the sessions of a selection carry no mark even when they are lower bounds.

| Lower bound of | Note |
|---|---|
| The tokens of a finished run | "Some turns were not fully counted, so the real figure is higher. It will not be corrected later." |
| The cost of a finished run, or its amount in the agent's own unit | The same, with "the real cost" or "the real amount". |
| The cost of a finished run with a token class that has no price | "&lt;model&gt; has no price for &lt;classes&gt;, so the real cost is higher. A price you add counts for future runs only." |
| The cost of a running session | "Some turns were not fully counted, so the real cost is higher." |
| A token total | "Some runs were not measured or not fully counted, so the real figure is higher." |
| A cost total | "Some runs could not be fully priced or measured, so the real cost is higher." |

Totals are the figures of the **Ended today** line, the **History** headers, **Analytics**, the budget panel and its shares, and the peek. The **Budget** card is a cost total too.

A complete figure can carry a note as well. The tokens of a finished run say how Sortie measured it, as in "Measured from live protocol." A cost that holds an amount the agent reported gives the exact cost and that share, as in "$4.20. $1.10 of it is the amount the agent reported for acme-coder-1, which no price table lists."

### N/A and its reason

A finished run with no token figure reads "N/A" for its tokens and its cost. So do the totals of such runs in the **Ended today** line, the **History** headers, and the summary and tables of **Analytics**. A figure that is missing when a run finishes never comes later. The note gives the reason.

| Note | Reason |
|---|---|
| "The run ended before the agent reported any usage." | The run ended before the first usage report. |
| "The agent sent no usage for this run." | The run succeeded, but the agent reported no usage. |
| "The agent reports its spend only in credits, not in tokens." | The agent counts in its own unit. The cost of the run gives those amounts instead, such as "7.08 cr". |
| "Sortie recorded this run before it kept where a figure came from." | An older release of Sortie recorded the run. |
| "These runs have no token figure, for more than one reason. Each session says why." | The runs of a total have different reasons. |

A total whose runs share one reason has a note only when that reason is the agent's own unit.

### Wording

| Wording | Means |
|---|---|
| "not measured" | No token figure for a running session so far, an issue in the peek, a budget share, or a chart period. Also the cost of such a session or share. |
| "unpriced" | The tokens are known, but no rate prices the model, or none did when the run finished. A price added later does not change a finished run. |
| "not recorded" | Run history has no value for the figure, such as **Mean turns** without a turn count, or the source of a run recorded before Sortie kept it. |
| "not reported" | The agent named no model. Under **Tokens** in the [budget panel](#budget-panel), it reported no tokens. |
| "none" | No run of an **Analytics** group could spend, as for recorded CI results. |
| "at least" | A lower bound in a sentence: in [budget and ceiling items](#attention-items), for an issue held at its token budget, and in the hovers of [**By skill**](#by-skill). |
| "unknown" | A time, duration, or cost that the dashboard cannot state. |

"unpriced" on a total has the note "The configured rates leave these runs unpriced." On a finished run, the note names the model. In the summary of **Analytics**, the note "Counts every run, since every run reported its tokens." on the **Tokens** label means that the figure is complete.

## Keyboard shortcuts and command palette

`?` opens the shortcut sheet. Keys are ignored while the cursor is in a text field and while `Ctrl`, `Alt`, or `Cmd` is held, except for the palette key. A key that activates a focused button or link keeps that job.

### Global shortcuts

| Keys | Action |
|---|---|
| `R` | Refresh now, for [operators and administrators](#actions-by-role) |
| `P` | Pause or resume live updates |
| `Shift` `U` | Mark everything read |
| `T` | Next theme |
| `G`, then `O`, `P`, `H`, `A`, `E`, `W`, or `R` | Go to **Overview**, **Pipeline**, **History**, **Analytics**, **Health**, **Workflow**, or **Prices** |
| `?` | Keyboard shortcuts |
| `Ctrl` `K` or `Cmd` `K` | Command palette |
| `Esc` | Close, go back |

The letter after `G` must follow within 1.2 seconds.

`Esc` closes an open peek first. On **Analytics** it clears the selection of the chart. On an issue page it returns to the screen the page was opened from, and on a session view to the issue page.

### Overview and Pipeline shortcuts

| Keys | Action |
|---|---|
| `J`, `K` (or `Down`, `Up`) | Select the next or previous item or lane, or move an open peek |
| `Space` | Open or close the peek of the selected issue |
| `Enter` | Open the issue page |
| `O` | Open the latest session |
| `A` | Open the item's tracker or pull request page in a new tab, or acknowledge an item without such a button |
| `E` | Acknowledge the item, for [operators and administrators](#actions-by-role) |
| `L` | Switch between **Overview** and **Pipeline**, with the filters kept |

On **Overview**, the selection runs across **Needs attention**, **Active**, and **Ended today**, and `A` and `E` act on the selected item, or on the issue of an open peek. On **Pipeline**, `A` and `E` act only on the issue of an open peek.

The **Ended today** chip of **Pipeline** is dropped on the way to **Overview**, which has no such chip.

### Issue page shortcuts

| Keys | Action |
|---|---|
| `O` | Open the latest session |

On every screen, the latest session is the running one when there is one, and otherwise the issue's newest session.

### Analytics chart shortcuts

These keys act on a focused bar of the [chart](#chart-over-time), which `Tab` reaches. The shortcut sheet does not list them.

| Keys | Action |
|---|---|
| `Left`, `Right` | Focus the previous or next bar |
| `Enter`, `Space` | Select the bar, or clear the selection when it is the only selected bar |
| `Shift` `Left`, `Shift` `Right` | Select a stretch from the focused bar, or move the end of the selection that has the focus by one bar |
| `Esc` | Clear the selection, or close the palette or the shortcut sheet when one is open |

Arrow keys with `Ctrl`, `Alt`, or `Cmd` held stay with the browser.

### Command palette

![Command palette listing the go-to commands for each screen, Refresh now, Pause live updates, Mark everything read, the theme commands, and Keyboard shortcuts, each with its key, and Sign out](/img/dashboard/command-palette.webp)

The palette opens from any screen of the dashboard and lists the commands of the [global shortcuts](#global-shortcuts) with their keys. These commands have no key of their own:

- **Theme: System**, **Theme: Light**, and **Theme: Dark** set that theme. `T` moves to the next one instead.
- **Sign out** is there for a signed-in person.
- **Zoom in** is there on **Analytics** while a selection can be [zoomed](#chart-zoom), and **Zoom out** and **Reset zoom** while the chart is zoomed.

Typed text also finds issues and sessions:

- **Issues** lists up to 8 active issues whose key or title contains the text, then up to 5 finished issues from run history.
- **Sessions** lists the live sessions of the matching issues, as "key live session", then their finished ones, as "key session N". It holds up to 8 in all.

"Run history could not be read." means that finished issues and sessions are missing from the results.
