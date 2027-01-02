---
title: How to Troubleshoot Common Failures
linkTitle: "Troubleshoot Common Failures"
description: "Fix common Sortie failures such as agent and tracker errors, stuck issues, 401 or 403 answers, refused sign-ins and links, a second Sortie, and a Prometheus target that is down."
author: Sortie AI
date: 2026-03-28
weight: 230
url: /guides/troubleshoot-common-failures/
---
Each section below covers one failure: the log line you see, why it happens, and what to do. For the full error catalog with every error kind and retry formula, see the [error reference](/reference/errors/).

## Agent won't start

```
level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: agent_not_found: agent command \"claude\" not found: exec: \"claude\": executable file not found in $PATH" next_attempt=1 delay_ms=10000
```

The agent binary isn't installed or isn't on `PATH`. Sortie retries on a growing delay until the binary is there. Each try counts toward `agent.max_sessions`.

1. Check whether the binary exists:

    ```bash
    which claude
    ```

2. If it's installed under a different name or path, set `agent.command`:

    ```yaml
    agent:
      kind: claude-code
      command: /usr/local/bin/claude
    ```

3. For SSH workers, the binary must exist on every remote host. A host missing it fails differently: the run is retried, and its error reads `port_exit: the agent runtime exited before responding: exit status 127` followed by the remote shell's own message (see [agent exits before it responds](#agent-exits-before-it-responds)). Check the host directly:

    ```bash
    ssh build01.internal "which claude && echo ok"
    ```

4. Confirm the fix. The waiting retry picks the issue up (or [run it now](/guides/configure-retry-behavior/#run-a-waiting-retry-now)), and `agent credential verified` in the log shows that the agent started. `sortie validate` does not look for the program.

## Agent crashes on authentication

```
level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: credential_unverified: the agent runtime did not complete a credential verification request: Not logged in · Please run /login" next_attempt=1 delay_ms=10000
```

Workers never reach a real turn. Before it starts work on an issue, Sortie opens a short-lived session of its own and sends one request through the configured agent, to confirm the credential actually works; see [credential verification](/reference/workflow-config/#credential-verification). Sortie skips that session while it holds a proof of the same agent setup from the last 15 minutes, so a credential that fails right after a good run is refused on the first working turn instead, with the same error kind. What that gives you is the failure happening immediately, before any real work starts, under a name that says it is a credential problem (`credential_unverified`) rather than a puzzling stall or a working session that quietly fails partway through its first turn.

The message ends with what the agent itself reported, here Claude Code's answer to a missing `ANTHROPIC_API_KEY`, but it does not name the variable that is missing or wrong. The steps below find it.

1. Verify the variable is set, without printing it:

    ```bash
    echo "${ANTHROPIC_API_KEY:+set}"
    ```

    You should see `set`. A blank line means the variable is unset or empty.

2. For AWS Bedrock or Google Vertex AI, verify all required variables are set. See [environment variables reference](/reference/environment/) for the full list.

3. Read the `agent stderr` warnings immediately above the error. When a session or a turn fails, Sortie re-emits what the agent wrote to its standard error at WARN, so the runtime's own auth message is already in the default log. `--log-level debug` adds every stderr line as it is read, including from turns that did not fail.

4. For SSH workers, check what the launch carried. Credential verification runs against the remote host the same way it runs locally. A remote agent gets the build host's environment, plus its agent kind's credential variables and whatever [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) names, read from Sortie's own environment. A name Sortie cannot supply is reported at startup:

    ```
    level=WARN msg="ssh_pass_env variable is not set or empty in the orchestrator environment" variable=ANTHROPIC_API_KEY
    ```

No `agent credential verified` line precedes an error raised by the check; that line only appears once the check has actually passed. If you do see `agent credential verified` followed by a failure, the credential itself is fine and the problem is in the working turn instead: see [agent exits without producing output](#agent-exits-without-producing-output) or [a turn runs long and gets cut off](#a-turn-runs-long-and-gets-cut-off).

## A remote agent authenticates as the wrong account

The session starts and turns run, but the work lands under an identity nobody expected, such as a Claude Code session billed to an API key instead of the subscription the host signed in with.

A variable Sortie carries overrides the value or login the remote host holds under that name. The usual cause is one variable serving two purposes. `claude-code` declares `ANTHROPIC_API_KEY` as one of its credential variables, so when Sortie's environment holds that key for any reason, every remote Claude Code session signs in with it instead of the host's own login.

1. Check which names your agent kind carries by default in the [environment reference](/reference/environment/#variables-carried-to-a-remote-agent).

2. Stop Sortie sending the one that collides:

    ```yaml
    worker:
      ssh_hosts:
        - "build01.internal"
      ssh_disallow_pass_env:
        - ANTHROPIC_API_KEY
    ```

3. Save the file. The worker block reloads without a restart, and the next dispatch runs under whatever identity the host itself holds.

A variable your own `ssh_config` lists under `SendEnv` is forwarded by the SSH client itself, out of Sortie's environment, and `ssh_disallow_pass_env` does not stop it. Remove the `SendEnv` entry if that is the path it took.

## A remote launch fails before the agent runs

```
level=WARN msg="agent stderr" line="sortie: dd is required on the remote host to receive environment variables"
```

Sortie delivers environment variables to a remote agent on the SSH session's standard input, and the remote shell reads them with `dd`. A host without `dd` on `PATH` fails the launch, and Sortie retries it, so the same line repeats until the utility is there.

Every remote launch of OpenCode carries variables whatever your configuration says, because Sortie sends a setting of its own. So does every launch that delivers Sortie's tools, because the tool server's bearer travels the same way. Other launches carry variables whenever the kind's credential variables are set in Sortie's environment or `worker.ssh_pass_env` names something.

1. Check each host:

    ```bash
    ssh build01.internal "command -v dd && echo ok"
    ```

2. Install it where it is missing. It ships with coreutils and with busybox, so most base images have it; distroless and scratch-based images often do not.

## A remote agent runs without Sortie's tools

The agent on an SSH host never mentions `tracker_api` or the other tools, and the log has this line:

```
level=WARN msg="declared tool server gap for session" component=tool-relay reason=forward_refused
```

The session works, but without Sortie's tools. `reason` names the cause.

1. For `forward_refused`, the host's `sshd` refused the reverse forward Sortie requests. `forward_unconfirmed` means `ssh` reported neither an allocated port nor a refusal, and the same check applies. Run the hand check from [let remote agents use Sortie's tools](/guides/scale-agents-with-ssh/#let-remote-agents-use-sorties-tools). With OpenSSH, set `AllowTcpForwarding yes` or `remote` for the SSH user, or add `port-forwarding` beside `restrict` on the key in `authorized_keys`.
2. For `relay_unavailable`, the tool server process did not start on the orchestrator host. The log line carries an `error` or an `exit_code`. Run `sortie mcp-server --help` as the user running Sortie to confirm the binary starts.
3. For `runtime_without_http`, the runtime accepts no HTTP MCP servers, so it cannot use a tool server that lives on another host.
4. For `no_connection`, the runtime started but never connected within `read_timeout_ms`. The runtime may have dropped the declared server; for Kiro CLI, see [which login delivers Sortie's tools](/reference/agent-client-protocol-kiro/#which-login-delivers-sorties-tools).

Each remote session start also opens one short extra SSH connection to learn whether the host accepts the forward. A host that limits new connections per user or per source address sees that extra connection for every session start.

Every reason, and what Sortie does in each case, is in [when a session runs without the tools](/reference/agent-extensions/#when-a-session-runs-without-the-tools).

## Agent exits before it responds

```
level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: port_exit: the agent runtime exited before responding: exit status 2: error: unknown option '--sortie-unknown-switch'" next_attempt=1 delay_ms=10000
```

The agent process ended before it answered, and everything after the exit status is the end of what it wrote to standard error, with known credentials shown as `[redacted]`. A prefix of `agent session start:` means it happened before the first turn, on the credential check or while the working session started; `agent turn N:` means a working turn. The quoted output usually names the cause, so read it first. For the exact message format, see the [early exit report](/reference/errors/#early-exit-report).

1. **A switch the agent does not accept.** Remove or correct the flag in `agent.command`.

2. **A program that cannot start.** A wrapper script that starts its interpreter through `/usr/bin/env` on a host without that interpreter, or a remote host without the agent binary (`exit status 127`). Install what is missing, or point `agent.command` at a program that exists.

3. **Confirm the fix.** Run the configured command by hand, on the same host and in the workspace directory, and check it no longer prints the error. The run is retried with exponential backoff, so the fix takes effect on the next scheduled retry, and `agent credential verified` in the log shows the check has passed.

## Agent exits without producing output

```
level=WARN msg="agent exited without producing output, treating as failure"
level=WARN msg="worker run failed, scheduling retry" error="agent turn 1: agent: turn_failed: agent exited without producing output: no message from the agent and no tool call" next_attempt=1 delay_ms=10000
```

The agent subprocess wrote output and exited with code 0, but reported no turn outcome, and the adapter found no evidence the model produced anything. Evidence is a message from the agent or a tool call, read from that turn's own stream, and the error line names the signals the adapter looked for after a colon. Claude Code looks for both, so its line ends `no message from the agent and no tool call`.

Sortie treats every one of these as `turn_failed` and retries with exponential backoff. An agent that exited without writing anything to standard output fails as [agent exits before it responds](#agent-exits-before-it-responds) instead, with its own standard error in the message. Common causes:

1. **MCP config parsing failure.** The agent failed to parse `--mcp-config` and exited silently. Check the WARN-level log lines immediately above the error. Sortie emits the agent's stderr content, which contains the parse error. On `codex` and `agent-client-protocol` a bad MCP configuration fails differently: those adapters read it themselves before the agent starts, so the session ends with a `response_error` naming the file rather than a silent exit.

2. **Missing or invalid model configuration.** The agent started but the configured model was unavailable, causing an immediate exit before any LLM work.

3. **Rate limiting during initialization.** The agent hit an API rate limit before producing any output.

Run with `--log-level debug` to see the full subprocess stderr. Fix the root cause (correct the config path, set the right API key, wait for rate limits to clear) and Sortie's exponential backoff retries will succeed automatically.

## The agent is killed from outside

```
level=WARN msg="worker run failed, scheduling retry" issue_id="PROJ-42" issue_identifier="PROJ-42" session_id="session-abc-001" error="agent turn 3: agent: port_exit: exit code -1: signal: killed" next_attempt=1 delay_ms=10000
```

The agent process ended on a signal Sortie did not send, so the turn failed with `port_exit` and the error text names the signal. Sortie retries it on the usual exponential backoff.

A signal Sortie did send, from stall detection, reconciliation, or shutdown, reports `turn_cancelled` instead; what happens to the claim afterward is in the [worker exit kinds](/reference/errors/#worker-exit-kinds) table. An agent killed before it wrote anything takes the early exit report described in [agent exits before it responds](#agent-exits-before-it-responds), whose status reads `signal: killed`.

1. **Look for what else on the host sends signals.** On Linux, `signal: killed` with no one at the keyboard is most often the kernel's out-of-memory killer. Check `dmesg` or `journalctl -k` for an `Out of memory: Killed process` line near the failure time.

2. **Check container and service limits.** A memory limit on the container, or a cgroup limit on the systemd unit that runs Sortie, ends the agent the same way. See [how to run Sortie as a systemd service](/guides/run-as-systemd-service/) and [how to deploy Sortie to Kubernetes](/guides/deploy-sortie-to-kubernetes/).

3. **Rule out other tools.** A cleanup job or a process supervisor that terminates stray processes by name can match the agent binary.

## A turn runs long and gets cut off

```
level=WARN msg="turn timeout exceeded" issue_id="PROJ-42" issue_identifier="PROJ-42" session_id="session-abc-001" turn_timeout_ms=1800000 turn_number=2
level=WARN msg="worker run failed, scheduling retry" issue_id="PROJ-42" issue_identifier="PROJ-42" session_id="session-abc-001" error="agent turn 2: agent: turn_timeout: turn exceeded the configured 1800000 ms bound; the adapter's own report follows: agent: turn_cancelled: turn cancelled: context deadline exceeded" next_attempt=1 delay_ms=10000
```

The turn ran longer than `agent.turn_timeout_ms`. The attempt fails and is retried on the usual exponential backoff; it is not abandoned.

1. **Tell it apart from a stall.** A turn timeout reports `turn_timeout`; a stall reports `turn_cancelled` and fires on silence rather than duration, regardless of how long the turn has been running. See the [error reference](/reference/errors/#agent-errors) for both error kinds.

2. **Set a larger value if the task is genuinely long-running.** See [how to configure retry behavior](/guides/configure-retry-behavior/#turn-timeout) for the tradeoffs between a longer turn timeout and the stall-detection ratio.

## A run stops because it needs a person

```
level=WARN msg="agent asked for a decision only a person can make, ending the attempt"
level=ERROR msg="worker run failed, non-retryable, releasing claim" error="agent turn 2: agent: turn_input_required: agent asked for a decision only a person can make: an answer to a question"
level=WARN msg="issue parked" issue_id="PROJ-42" issue_identifier="PROJ-42" reason="input_required" parked_state="In Progress" label="needs-human"
```

The agent asked for something no unattended run can supply: an answer to a question, or a permission the runtime gave Sortie no way to refuse and still continue. Sortie refuses rather than consenting on your behalf, and ends the attempt rather than waiting. The run is recorded with status `needs_person` rather than `failed`, and Sortie parks the issue: it adds the parking label and starts nothing until you release it. A run the runtime declined (`turn_refused`, reason `agent_refused`) and one whose outcome Sortie could not read (`turn_outcome_unknown`, reason `outcome_unknown`) are parked the same way. A failed fix run for a pull request is not parked.

1. **Read the message tail, not just the error kind.** The text after `turn_input_required:` names what the agent asked for. `an answer to a question` and `wider filesystem or network access` are the tails in use today.

2. **Do not reconfigure the agent for non-interactive mode.** It already is. Every runtime is launched in a mode that cannot ask interactively, and a pass-through setting that would undo that is refused before the run starts. This ending happens on the paths that survive that launch posture.

3. **Give the agent what it lacked, outside the run.** If it wanted wider access, widen the sandbox: for Codex, `codex.thread_sandbox` and `codex.turn_sandbox_policy`. If it asked a question, the answer belongs in the issue or in the prompt template, so the next dispatch does not need to ask. See the [Codex adapter reference](/reference/adapter-codex/#approval-policy-and-sandbox) for which requests end an attempt and which ones the agent can work around.

4. **Release the issue.** Once the cause is gone, remove the parking label or move the issue to another state. See [how a park lifts](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs).

5. **Narrow the task if neither applies.** An issue whose resolution genuinely needs a human decision is not work an unattended agent can finish, so take it out of the dispatch set.

## A session is stopped in flight by the token budget

```
level=WARN msg="run stopped by token ceiling" issue_id="PROJ-42" issue_identifier="PROJ-42" session_id="session-abc-002" reason=token_budget used_tokens=1503417 budget_tokens=1500000 issue_tokens_completed=1481200 session_tokens=22217 sum_source=confirmed_read ceiling_setting=agent.max_tokens unmeasured_sessions=0 unaccounted_turns=0
```

The issue's cumulative token spend reached [`agent.max_tokens`](/reference/workflow-config/#agent) while a session was running, so Sortie cancelled the worker rather than let the session run to the end over budget. The attempt is recorded with status `budget_stopped`, the claim is released, and no retry is scheduled.

If the stop landed while the run was in self-review, or before that phase started, the run is recorded the same way and makes no handoff transition, even where the phase would otherwise have passed. At the next poll tick the issue enters the budget-exhausted set, and that is what posts the comment naming the ceiling on the tracker.

1. **Tell it apart from a stall or a reconciliation kill.** Those cancel the same worker context, so the agent reports the same `turn_cancelled` error either way. The recorded status is what separates them: only the token ceiling records `budget_stopped`. See the [worker exit kinds](/reference/errors/#worker-exit-kinds) table.

2. **Read `session_tokens` against `issue_tokens_completed` before changing anything.** `session_tokens` is what the cancelled session had spent; `issue_tokens_completed` is what the issue's earlier sessions had already banked. When the second figure sits just under the budget on its own, the session had almost no room from the start, and raising the ceiling buys the issue another attempt rather than a longer one. When `session_tokens` carries most of the total, one session is spending the whole budget and `agent.max_turns` or the adapter's own per-turn cap is the tighter lever.

3. **Raise the ceiling only if the work is worth it.** `agent.max_tokens` reloads from WORKFLOW.md without a restart, and the new value reaches the sessions already running from the next poll tick. See [how to control agent costs](/guides/control-costs/#cap-tokens-per-issue) for choosing a figure.

4. **Set a warning threshold so the agent wraps up next time instead of getting cut off.** `agent.token_warning_percent` logs `token warning threshold reached` and marks the `cost_budget` tool's `warning_reached` field before the ceiling stops a run, giving a well-prompted agent room to finish cleanly. See [how to control agent costs](/guides/control-costs/#warn-before-the-ceiling-stops-a-run).

## An issue is parked at a model token limit

```
level=ERROR msg="worker run failed, non-retryable, releasing claim" issue_id="PROJ-42" issue_identifier="PROJ-42" error="agent turn 2: agent: turn_token_limit: turn token limit reached"
level=WARN msg="issue parked" issue_id="PROJ-42" issue_identifier="PROJ-42" reason="turn_token_limit" parked_state="In Progress" label="needs-human"
```

The prompt, the conversation, or an answer outgrew what the model accepts. The issue carries the parking label, and the dashboard lists it as "Parked: model token limit reached". Sortie does not retry, because it cannot tell whether the next run fits. This is not a provider usage limit, which [waits for its reset](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit) on its own, and not `agent.max_tokens`, which is Sortie's own spend budget.

1. **Find out what overflowed.** Read the run's `error` in the log or in the [run history](/reference/http-api/#get-apiv1runs-run-history). The runtime's own message, when it has one, follows the error kind.

2. **Change something before you release the issue.** The next run starts a new session, so the long conversation is gone. A prompt that was too long by itself stops the run again unless you shorten the issue description, split the issue, trim the prompt template, or pick a model with a larger context window or output limit. If your runtime's automatic compaction is off, turn it on.

3. **Release the issue.** Remove the parking label, or move the issue to another state. The label rules are the same as for [other parks](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs). A [pull request fix the park held](/reference/reactions/#held-fix-reactions) starts at its next check, which for CI can be five minutes away. If Sortie restarted during the park and the held fix is gone, move the issue back to an active state to start a new run.

If a run clearly overflowed but was recorded as completed or retried, your runtime may report that ending in a way Sortie cannot recognize. Each agent reference lists what it recognizes: [Claude Code](/reference/adapter-claude-code/#token-limits), [Codex](/reference/adapter-codex/#error-category-mapping), and the [Agent Client Protocol runtimes](/reference/adapter-agent-client-protocol/#token-limits).

## Issue keeps re-running and never advances

```
level=WARN msg="handoff withheld by evidence policy" issue_id="PROJ-42" issue_identifier="PROJ-42" policy="observed" verdict="absence of work observed" reason="workspace commit and working tree match the run baseline" turns_completed=2 consecutive_absences=1
```

Sortie's default `tracker.handoff_evidence` policy withholds the handoff transition when a run leaves the workspace exactly as it found it. The issue stays in its active tracker state, and Sortie retries it on exponential backoff rather than failing silently or moving it forward on the strength of an exit code alone.

1. **Check what the agent actually did.** A withheld run states its verdict as the run's `error` in the [run history API](/reference/http-api/#get-apiv1runs-run-history): `The agent finished without changing anything, so Sortie did not hand the issue off.` when the workspace matched the baseline, or `Sortie could not tell whether the agent changed anything, so it did not hand the issue off.` when Sortie could not measure it. If the agent reported success but changed nothing in the workspace, that is exactly the case this policy exists to catch, unless the requested outcome had genuinely already held, which is the next case.

2. **A run that finds nothing to change should say so.** If the issue's outcome already held before the agent started, the agent can write `no-change-needed` to `.sortie/status` instead of leaving the workspace silently unchanged. Sortie appends this instruction to every first-turn prompt automatically, so no prompt template change is needed. A declaration that survives [self-review](/guides/configure-self-review/) (where enabled) is never withheld and does not count toward the ceiling in item 3 below. It records the run as succeeded and moves the issue to `tracker.no_change_state` if one is configured. See [state machine reference: declaring that nothing needed changing](/reference/state-machine/#declaring-that-nothing-needed-changing). A run that changes nothing and declares nothing keeps the withheld outcome described above.

3. **A dispatch whose only product is a tracker write is a known false positive.** If your agent's entire job is calling `tracker_api` to transition the issue itself, set `tracker.handoff_evidence: off`. See [workflow configuration](/reference/workflow-config/#tracker).

4. **Repeated absences park the issue.** After a bounded number of consecutive withheld runs, Sortie stops retrying and applies an escalation label instead of looping forever. See [park issues stuck in a loop of empty runs](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs).

5. **Not every workspace can be measured.** A workspace that is not a Git work tree changes nothing under the default policy. Only `strict` withholds there, and it withholds every transition. See the [state machine reference](/reference/state-machine/#handoff-evidence).

## A comment on the issue never reaches the agent

```
level=ERROR msg="comment author access lookup refused" tracker_kind=github hint="comment_feed.include_authors or comment_feed.authors: all delivers comments without the lookup" error="tracker: tracker_auth_error: GET /repos/acme/backend/collaborators/alice/permission: insufficient permissions"
level=WARN msg="issue comments withheld after author lookup failed" count=1 error="..."
level=WARN msg="issue comment feed read failed" turn_number=3 error="..."
```

A person wrote a comment on the issue and the agent acted as if it did not exist. Sortie hands the agent a comment at the start of a turn, so the comment waits for the next turn boundary, and a comment it deliberately skips leaves no log line. Start with the log of the run. Each delivery logs `issue comments delivered` at INFO with `turn_number`, `new_comments`, and `earlier_comments`. If the turn after you commented carries that line, the agent received the comment and the cause is in the prompt or the agent. If it does not, work through these causes. For how the feed works and what it delivers, see [steer agents with issue comments](/guides/steer-agents-with-issue-comments/) and the [`comment_feed` reference](/reference/workflow-config/#comment_feed).

1. **The turn in progress has not ended.** A comment never enters a turn that is already running. It arrives at the start of the next turn of that run. When the agent finishes without another turn, the comment arrives on the first turn of the issue's next run. Wait for the next `issue comments delivered` line.

2. **The feed is off.** `comment_feed.enabled: false` in `WORKFLOW.md` stops the reads and the deliveries, and no log line says so. Look for the setting in the file the process runs. A reload applies to runs that start after it, so a run already in progress keeps the setting it started with.

3. **The author is not a member and is not listed.** With the default `authors: members`, Sortie delivers a comment only from a person with write access to the project, plus every author in `include_authors`. A comment from anyone else, from a bot or app account, or from an author the tracker reports no identity for, is skipped without a log line. On GitHub, GitLab, and Gitea the check asks the forge for the author's access. Either grant the author write access, or add the author's identity to `comment_feed.include_authors`, or set `comment_feed.authors: all` if every commenter is trusted. The identity is the login or username on a forge, the account ID on Jira, and the user ID on Linear. It is never a display name, and letter case counts. The [`comment_feed` reference](/reference/workflow-config/#comment_feed) lists the identity each tracker reports.

    ```yaml
    comment_feed:
      include_authors:
        - alice
    ```

4. **The author is excluded.** `comment_feed.exclude_authors` blocks an author under both values of `authors`, and an author listed there and in `include_authors` is still blocked. Check the list for the identity the tracker reports, including an account that Sortie's own agent comments from.

5. **The token cannot check the author's access.** The `members` check uses the tracker token. When the forge refuses it with a 401 or 403, Sortie logs `comment author access lookup refused` at ERROR, once per process, with the tracker kind and the forge's error. After that line the run makes no further lookup, and every comment that would need one is skipped silently. The next run asks the forge again, but it logs no second error while the process lives, so a missing line does not mean the token works. GitHub needs push access to the repository, Gitea needs repository read, and GitLab needs the `api` scope. Fix the token and the next run picks it up without a restart; or add the author to `include_authors`, or set `authors: all`, which skip the lookup. For a wrong or expired token see [Tracker returns 401 or 403](#tracker-returns-401-or-403).

6. **The access check failed for another reason.** A network error, a rate limit, or a server error during the check logs `issue comments withheld after author lookup failed` at WARN with the number of comments held back. Sortie keeps those comments pending and asks again at the next turn, so the comment is late rather than lost. A check that keeps failing points at the tracker connection.

7. **The read of the comments failed.** `issue comment feed read failed` at WARN means the turn went out without comments. The next turn reads again, and the read point only moves after a delivery, so no comment is lost.

8. **The template leaves the comments out on purpose.** A template that renders `comment_feed` places the comments itself, and a template that renders something else in their place, such as a line that points the agent at its tracker tool, sends that text and not the comments. Sortie counts the comments as given anyway, so they never arrive later. Check the template for `comment_feed` and for `.park.comments`; see [place issue comments in your prompt](/guides/write-prompt-template/#place-issue-comments-in-your-prompt).

9. **The comment was edited or deleted.** An edit delivers the comment once more, marked as replacing the earlier version, but a change to line endings or surrounding white space is not an edit. On Jira, an edit to a comment older than every comment a read reaches goes unseen. Sortie ignores a deleted comment; a retraction reaches the agent as an edit or as a new comment.

10. **Sortie posted the comment.** A comment that Sortie posts through a `tracker_comment` notifications entry never comes back through the feed. Comments the agent posts with its own tracker tools are delivered like a person's. When the agent posts from an account of its own, listing that account in `exclude_authors` keeps them out.

## Tracker returns 401 or 403

```
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_auth_error: GET /rest/api/3/search/jql: 401"
```

Here the tracker refuses Sortie's token. If Sortie refuses a request of yours, from a browser, a script, or a scraper, see [Sortie answers 401, 403, or 503](#sortie-answers-401-403-or-503).

The API token is wrong, expired, or lacks required permissions. On Jira and GitHub, Sortie does not stop polling on this error. It logs it and retries on the next poll interval, so you will see it repeat until you fix the credential. Gitea, GitLab, and Linear check the token at startup, so there Sortie does not start and logs `failed to construct tracker adapter` with `tracker_auth_error`.

1. Verify the environment variable resolves to a non-empty value, without printing it:

    ```bash
    echo "${SORTIE_JIRA_API_KEY:+set}"
    ```

    You should see `set`. A blank line means the variable is unset or empty.

2. Test the token directly:

    ```bash
    curl -s -u "you@company.com:your-api-token" \
      "https://yourcompany.atlassian.net/rest/api/3/myself" | head -5
    ```

    That is the pairing Sortie sends for a key in `email:token` form. A Data Center personal access token carries no colon and goes out as a bearer credential instead.

3. If you use `handoff_state`, `in_progress_state`, or a `tracker_comment` notifications entry, the token needs to be able to write to issues, not only read them.

## Sortie won't start: endpoint is rejected

```
level=ERROR msg="dispatch preflight failed" error="dispatch preflight failed: tracker.endpoint must be an absolute http(s) URL with a host (e.g. \"https://gitea.example.com\")"
```

`endpoint` failed to parse as an absolute `http` or `https` URL carrying a hostname. This check applies to every adapter that reads an `endpoint` (GitHub, Gitea, GitLab, Linear). Sortie refuses to start rather than letting a bad value reach the HTTP client and fail later as a network error. The same check runs offline through `sortie validate`, except for a CI or SCM endpoint set through a top-level `github:`, `gitea:`, or `gitlab:` block, which validate does not inspect.

These shapes commonly trigger it:

- **A port with no host**, such as `http://:8080`. Give the hostname: `http://gitea.internal:8080`.
- **An unbracketed IPv6 address**, such as `http://fd00::1:3000`, the exact form an address prints as from `ip addr`. Add brackets around the address: `http://[fd00::1]:3000`.
- **A query string or fragment** appended to the base URL, such as `https://gitlab.example.com?insecure=1`. Remove it; the adapter appends its own API path and has nowhere to put one.

The error message does not include a username or password that the endpoint carries.

## Template render fails

```
level=WARN msg="worker run failed, scheduling retry" error="prompt render (turn 1): template render error in /path/to/WORKFLOW.md (line 16): template: prompt:1:9: executing \"prompt\" at <.issue.titel>: map has no entry for key \"titel\"" next_attempt=1 delay_ms=10000
```

Sortie runs templates in strict mode. Unknown variables are hard errors. Common causes:

- **Typo in a field name.** Check the name against the [variable table](/guides/write-prompt-template/#use-all-available-issue-fields). The error message names the exact field and line.

- **Unguarded nil field.** `.issue.parent` is `nil` when no parent exists. Wrap it: `{{ if .issue.parent }}{{ .issue.parent.identifier }}{{ end }}`

- **Dot rebinding inside `range`.** Inside `{{ range .issue.labels }}`, `.` is the current element. Use `{{ $.issue.identifier }}` to reach the root.

Run `sortie validate ./WORKFLOW.md` after every template edit to catch these before runtime.

## Workspace won't create

```
level=ERROR msg="dispatch preflight failed" error="dispatch preflight failed: workspace.root is not writable: /opt/sortie_workspaces: mkdir /opt/sortie_workspaces: permission denied"
```

Possible causes:

- **Permission denied.** The process user can't write to `workspace.root`. Fix permissions or change the root to a writable path like `~/sortie-workspaces`.

- **Containment violation** (`workspace path is not under root`). An issue identifier produced a path outside the workspace root (a security boundary). Investigate the identifiers in your tracker.

- **Disk full.** Check with `df -h /opt/sortie_workspaces`.

## Hook script fails

```
level=WARN msg="after_create hook failed, rolling back workspace" issue_id=abc123 issue_identifier=PROJ-42 workspace=/opt/sortie_workspaces/PROJ-42 error="hook run: exit_code=128: exit status 128" hook_output="Cloning into '.'...\nfatal: Could not read from remote repository."
```

A hook exited non-zero. `after_create` and `before_run` failures are fatal for the attempt; `after_run` and `before_remove` are logged but ignored. For a fatal hook the orchestrator follows up with a `worker run failed, scheduling retry` line carrying the same error after `workspace preparation:`.

1. Read the `hook_output` attribute on the WARN record. It holds the hook's combined stdout and stderr at every log level; no debug flag is needed. The value keeps the last 8 KiB of output and starts with a truncation marker when earlier output was dropped. A hook that printed nothing produces no `hook_output` attribute. Output of successful hooks appears only at `--log-level debug`, on `hook completed` records.

2. Test the hook manually:

    ```bash
    mkdir /tmp/test-ws && cd /tmp/test-ws
    git clone --depth 1 git@github.com:acme/backend.git .
    ```

    Common causes: SSH key not forwarded, wrong repo URL, missing dependencies. Hooks run with a restricted environment that strips variables like `GIT_SSH_COMMAND`; see the [environment reference](/reference/environment/#hook-subprocess-environment).

3. For timeout errors, increase `hooks.timeout_ms` in WORKFLOW.md.

## Workspace path is a symbolic link

```
level=WARN msg="worker run failed, scheduling retry" error="mcp config generation: open .sortie directory: /opt/sortie_workspaces/PROJ-42: is a symbolic link" next_attempt=1 delay_ms=10000
```

Something replaced the per-issue workspace directory with a symbolic link during workspace preparation, after Sortie confirmed the directory was real but before it wrote `.sortie/mcp.json`: an `after_create` or `before_run` hook script, or a process racing that window from outside Sortie. A symlink left behind by an earlier run's `after_run` or `before_remove` hook is caught earlier instead, as a workspace conflict when this attempt's workspace preparation starts; see step 2.

1. Find what replaced the directory. Check `after_create` and `before_run` first; a script that removes and relinks a shared directory is the most common cause. Also check for an outside process (a cleanup job, a manual `ln -s`) that could run during that same window.
2. Remove the symlink by hand. Workspace preparation on the next attempt only recreates a directory that is missing; a directory still occupied by a symlink is rejected instead, as a workspace conflict, so retries keep failing, under a different error, until the link is gone.
3. If the workspace directory disappears entirely instead of being swapped, at any point from a hook through a later turn, Sortie reports it as an agent error instead:

   ```
   level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: invalid_workspace_cwd: workspace path does not exist: /opt/sortie_workspaces/PROJ-42: lstat /opt/sortie_workspaces/PROJ-42: no such file or directory" next_attempt=1 delay_ms=10000
   ```

   Sortie retries, and the retry's workspace preparation recreates the missing directory from scratch.

A hook that starts after the same directory breaks fails with its own `hook validate` error instead of either of the above; see [hook errors](/reference/errors/#hook-errors) in the error reference. See [control-file errors](/reference/errors/#control-file-errors), [agent errors](/reference/errors/#agent-errors), and [path errors](/reference/errors/#path-errors) for the full set of detail strings these checks can report.

## Issues not being dispatched

```
level=INFO msg="tick completed" candidates=0 dispatched=0 ... running=0 retrying=0 ...
```

(the `tick completed` line carries more fields than shown here; see [How to monitor Sortie with logs](/guides/monitor-with-logs/) for the full field list)

Sortie is polling but finds nothing to dispatch. At the default log level this line appears only when its counters change, so an idle Sortie does not repeat it every poll. Run with `--log-level debug` to see every tick.

First check whether Sortie holds the issue back on purpose. Open **Overview** and read the **Not dispatched** block, or list the held issues from the state endpoint.

The API requests in this section need an [API token](/guides/create-api-tokens/). With sign-in on, create one on the machine that runs Sortie, as the account that runs it:

```bash
sortie admin service-account create --role viewer diagnostics ./WORKFLOW.md
AUTH="Authorization: Bearer $(sortie admin token create --name shell diagnostics ./WORKFLOW.md)"
```

The commands pass `$AUTH` to `curl` on standard input, so that other accounts on the machine can't read the token in the process list. Run them in the same `bash` or `zsh` session.

With sign-in off, skip this step. `$AUTH` is then empty, `curl` sends no `Authorization` header, and the commands work as written.

```bash
curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // (.held[] | {issue_identifier, why: .hold.reason_text, release: .hold.release_text})'
```

If Sortie refuses a request, the command prints the error object instead; see [Sortie answers 401, 403, or 503](#sortie-answers-401-403-or-503).

An issue listed there is eligible. Its entry says what holds it and what releases it, so the capacity, blocker, and spend ceiling steps below only explain the cause and the remedy. The list is empty after a restart until a poll tick has run. An issue that is not listed is either not a candidate, which the other steps below check, or already tracked elsewhere, such as running, retrying, parked, or between stages.

1. **State names must match.** Verify `tracker.active_states` matches your tracker. Letter case does not matter, but spelling and spaces do. `"To Do"` and `"Todo"` are different states.

2. **An open issue carries no state label (GitHub, Gitea, GitLab).** Sortie dispatches an open issue only when it carries a label from `tracker.active_states`. It logs `skipped open issues without a state label` at INFO with the number it left alone, and logs again only when that number changes. A label from `active_states` that the tracker does not have draws the warning `configured active label missing from tracker labels` at the first poll. On Gitea, a separate warning, `organization labels not readable, checking configured labels against repository labels only`, appears when the token lacks `read:organization`, and granting that scope lets Sortie see organization labels. An open issue that also carries a `terminal_states` label reads as terminal, because terminal labels outrank active ones.

3. **Use dry-run** to see what Sortie would dispatch:

    ```bash
    sortie --dry-run ./WORKFLOW.md
    ```

    Each candidate line in the log has a `would_dispatch` field, and a skipped one also has `skip_reason`.

4. **Concurrency cap reached.** If `running` equals `agent.max_concurrent_agents`, new issues wait, and **Not dispatched** shows them as, for example, "3 of 3 agent slots taken, 2 issues ahead". A limit from `agent.max_concurrent_agents_by_state` reads "2 of 2 In Progress slots taken, no issues ahead" and holds only issues in that state. `running` can be lower than the cap while a retry that is about to fire [keeps a slot](/reference/state-machine/#slots-kept-for-retries). With [SSH hosts](/guides/scale-agents-with-ssh/) configured, "No free SSH host" means every host runs as many sessions as `max_concurrent_agents_per_host` allows. Increase the cap or wait for a running agent to finish. If the wrong issues are waiting, [change which start first](/guides/choose-which-issues-start-first/).

5. **Query filter too narrow.** A typo in `tracker.query_filter` returns zero results, and the log does not show the query Sortie sends. After you change the filter, run `sortie --dry-run ./WORKFLOW.md` and read `candidates_fetched`.

6. **A blocker hasn't cleared, or its list couldn't be read.** **Not dispatched** reads "Blocked by PROJ-12 (In Review)" while a blocker is open, and "Blockers not read: a tracker request failed", "Blockers not read on this poll", "Blockers of an issue ahead not read yet", or "Blocker list incomplete" when Sortie could not check them. Dry-run output carries the same cause as a `skip_reason`: `blocked_by` means a listed blocker hasn't reached a terminal state yet. `blockers_unresolved` and `blockers_not_read` mean Sortie didn't get the blocker list this poll (a failed read, no read left, or an issue already read in the current [round](/reference/state-machine/#blocker-resolution)) and will retry on a later poll. An issue with `earlier_issue_unread` waits for one ahead of it to be read. This applies to GitHub and Gitea, which read dependencies separately from the candidate list. See [candidate eligibility](/reference/state-machine/#candidate-eligibility) for the full gate, and `sortie_candidate_holds_total` on the [Prometheus metrics reference](/reference/prometheus-metrics/#counters) to watch this over time instead of one poll at a time.

7. **A per-issue budget ceiling was reached.** An issue held by `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd` stays in its active tracker state and is skipped on every poll. Check `GET /api/v1/{identifier}` for `status: "budget_exhausted"`, the budget item under **Needs attention** on the dashboard's [Overview](/reference/dashboard/#attention-items), or grep your logs for `blocking re-dispatch`. Sortie also posts one comment on the issue naming the ceiling that stopped it, and that comment counts the issue's sessions a ceiling stopped in flight, if any. The ceiling also [holds fixes on its pull request](/reference/reactions/#held-fix-reactions). See [how to control agent costs](/guides/control-costs/).

8. **A retry keeps being rescheduled with `retry agent settings refused`.** The retry queue shows that text as the issue's error. The settings the retry would run with, a [dispatch rule's](/guides/configure-dispatch-rules/) block laid over the agent kind's block, fail a check that is an error, usually after an edit to `WORKFLOW.md`. Run `sortie validate` to see the same check, then fix the settings and the next retry starts. The `check` and `diagnostic` fields of the log record name the failure; see [dispatch and agent settings](/guides/monitor-with-logs/#dispatch-and-agent-settings).

9. **The issue is parked.** A parked issue stays in its active tracker state and is skipped on every poll until a person releases it. Check the `parked` list of `GET /api/v1/state`, or `GET /api/v1/{identifier}` for `status: "parked"`; the entry names the reason and the parking label. For `turn_token_limit`, see [an issue is parked at a model token limit](#an-issue-is-parked-at-a-model-token-limit). See [release a parked issue](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs) for how a park lifts. Until then, [no fix starts on its pull request](/guides/setup-pr-reactions/#a-check-is-red-or-a-comment-is-open-and-no-fix-starts).

10. **The running configuration is not the file you edited.** A reload that fails validation keeps the previous configuration in force. Sortie logs the failure and reports it in the `health` block of the state endpoint: `curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // .health.workflow'` prints the error, the time of the last successful load, and how many loads have failed since. A `status` of `fail` means the process still runs the older file; `/readyz` keeps passing in that case. Run `sortie validate` on the file, fix the error it reports, and the next reload clears the failure. To see what the process applies instead, run `curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // (.config.tracker.active_states, [.config.dispatch.rules[].name])'`. See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) for every `health` and `config` member.

11. **The instance spend ceiling was reached.** With `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd` set, Sortie starts no agent session for any issue once the estimated cost of the UTC day, the UTC week (which starts on Monday at 00:00 UTC), or the UTC month reaches that window's ceiling, and scheduled retries wait with their attempt numbers kept. Every eligible issue shows under **Not dispatched** with the reason "Daily spend ceiling reached", "Weekly spend ceiling reached", or "Monthly spend ceiling reached" and the time left until the window resets. Check the item of the same name under **Needs attention** on the dashboard, `curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // .spend_ceiling'` for `holds_dispatch` and `resets_at`, or grep your logs for `spend ceiling reached`. Dispatch stays held until every window that has reached its ceiling clears, either because the window resets or because you raise or remove its ceiling. See [how to control agent costs](/guides/control-costs/#cap-what-the-whole-instance-spends).

12. **An agent provider's usage limit is reached.** Only `claude-code`, `codex` and `agent-client-protocol` produce this hold, the last for a runtime whose refusal it [recognizes](/reference/adapter-agent-client-protocol/#usage-limits), such as Copilot CLI; any other refused session takes the ordinary retry backoff and no issue is held. When the provider refuses a session and reports when the limit resets, **Not dispatched** shows every issue routed to that kind with the reason "Usage limit reached for" the kind and the time left until the reset. A limit on one configured model reads "Usage limit reached for" that model "on" the kind, and issues routed to other agents or models keep dispatching. To confirm, list the entries with `usage_limit` as the reason:

    ```bash
    curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // (.held[] | select(.hold.reason == "usage_limit") | {issue_identifier, agent_kind: .hold.agent_kind, resets_at: .hold.resets_at})'
    ```

    The issue whose session the provider refused is not in that list; it waits in the retry queue. Nothing in `WORKFLOW.md` lifts the hold. Wait for `resets_at`, or route the issues to another agent kind with a [dispatch rule](/guides/configure-dispatch-rules/). How the wait works is in [wait for a provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit); the fields are in the [hold object](/reference/http-api/#hold-object).

13. **Sortie could not read the comments since a park.** After a person releases a parked issue, Sortie reads the issue's comments before it starts the next run, whether or not `comment_feed` is enabled. When that read fails, **Not dispatched** reads "Waiting to read the comments since the park", `hold.reason` is `park_comments_unread`, and the log carries `park release comment read failed, holding issue`. A failed read of the record of the comments Sortie itself posted holds the issue the same way and logs `park release posted-comment record read failed, holding issue`. The issue is no longer parked. The next poll reads again and dispatches the issue once the read succeeds. With the feed on, the run's first turn reuses that read instead of making its own, and the comments it receives are the ones the agent has not seen yet. A read that keeps failing points at the tracker connection; see [Tracker returns 401 or 403](#tracker-returns-401-or-403).

## Sortie won't start at all

```
level=ERROR msg="dispatch preflight failed" error="dispatch preflight failed: tracker.kind is required"
```

Sortie validates the config at startup and reports all failures at once. Run `sortie validate ./WORKFLOW.md` to see every problem, including advisory warnings for typos in YAML keys and type mismatches that would silently fall back to defaults at runtime. The most common missing fields:

| Field | Required by |
|---|---|
| `tracker.kind` | Always |
| `tracker.project` | Jira adapter |
| `tracker.api_key` | Jira adapter (after `$VAR` expansion) |
| `active_states` or `terminal_states` | At least one non-empty |
| `terminal_states` | GitHub, Gitea, and GitLab adapters: at least one entry |

If `$VAR` references aren't resolving, verify the variables are exported in the shell that runs Sortie:

```bash
env | grep SORTIE
```

See the [workflow configuration reference](/reference/workflow-config/) for every field, default, and constraint.

## Sortie won't start after a change to declared accounts

The log ends with one of these lines:

- `sortie: config: access.` followed by a key. The [`access` block](/reference/workflow-config/#access) has a wrong key or value. `sortie validate` shows the same fault, so fix it there.
- `failed to apply the access declaration`. A secret is missing, unreadable, or not a service account token. `sortie validate` does not read secrets and passes. The `error` names each entry at fault, and [the messages](/reference/errors/#access-declaration) say what to do.

Nothing in the database changed. In Kubernetes, read the log of the failed try with `kubectl logs deploy/sortie --previous`.

If Sortie starts but a client with a declared token gets `401`, look for `declared token value was refused` or `access declaration is older than the applied one` in the log. The first needs a [newly generated value](/guides/declare-service-accounts/#if-a-declared-token-leaks), and the second a [higher revision](/guides/declare-service-accounts/#roll-back).

## A second Sortie won't start

```
Another project is using this database, so this one did not start.
  Database: /srv/sortie/.sortie.db
  Used by:  file, /srv/sortie/WORKFLOW.md, process 3040765 on build01
  This one: file, /srv/sortie/two.md
```

The first line can instead read `This project is already running, so this second Sortie did not start.` With JSON logs, the refusal is one `ERROR` record.

One Sortie runs on a database at a time. The database is `.sortie.db` beside the workflow file unless `db_path` or `SORTIE_DB_PATH` names another file. So the refusal appears when two workflow files share a directory, when `SORTIE_DB_PATH` is exported in a shell that starts both, when you run `--once` beside a running service, or when a replacement starts before the old process has ended.

- If the new one replaces the running one, stop the old process and start the new one after it has exited.
- If both should run, [give each Sortie its own database](/guides/turn-on-sign-in/#give-each-sortie-its-own-database). The message itself suggests a file name.

For the commands that work beside a running Sortie, see [one Sortie per database](/reference/state-machine/#one-sortie-per-database).

Related refusals:

- `Another Sortie is using this database, so this one did not start. It is probably a sortie admin command.` Start again when that command has finished.
- `Sortie did not start, because it could not lock /srv/sortie/.sortie/.sortie.db.lock: permission denied.` Give the account that runs Sortie write access to the `.sortie` directory and the lock file. The disk has to support file locks.

## Sortie answers 401, 403, or 503

A refused request carries a JSON error object with a `code` and a `message`. The dashboard words some of these as screens of its own. To see the reason from a shell, print the body and the status, because a `jq` filter for the normal answer hides it:

```bash
curl -s -w '\n%{http_code}\n' localhost:7678/api/v1/state
```

```
{"error":{"code":"authentication_required","message":"This request needs a valid credential. Sign in on the dashboard, or send an API token in the Authorization header as a bearer token."}}
401
```

A refusal for plain HTTP, for an unlisted host name, or for a cross-origin request is logged at `WARN`. An unreadable database is logged at `ERROR`. Other refusals appear only at `--log-level debug`, as `request refused` with the `code`. For a code that is not listed here, see [HTTP API errors](/reference/errors/#http-api-errors).

### `authentication_required` (401)

Read the message:

| The message says | Cause and remedy |
|---|---|
| `...until setup is complete` | No administrator exists yet. [Set up sign-in](/guides/set-up-sign-in/), or, on a machine that only you use, [skip setup](/guides/set-up-sign-in/#skip-setup-on-a-machine-only-you-use). The dashboard shows **Sortie is not set up yet**. |
| `This request needs a valid credential.` | Sign in on the dashboard, or send `Authorization: Bearer <token>`. |
| `This API token is not known here, was revoked, or has expired, or its owner is disabled.` | For a token of your own, [create a new one](/guides/create-personal-api-tokens/). A password reset revokes all of them. For a service account, get a [new token](/guides/create-api-tokens/#create-a-token) from an administrator. Check also that you call the Sortie that issued it. |
| `...this store does not serve callers without one` | Sign-in is off, and this database does not serve callers without a credential. Set `server.trust_network: true` and restart, or [turn sign-in on](/guides/turn-on-sign-in/#turn-sign-in-off-and-on-again). |

### `host_not_allowed` (403)

Sortie received a request with no credential under a host name it does not serve. IP addresses and `localhost` pass this check. The log record `request host is outside the allowlist` names the host and the setting. The dashboard shows **This address is not allowed yet**. Add the name, without a port, and restart Sortie:

```yaml
server:
  allowed_hosts:
    - sortie.internal
```

### `insecure_transport` (403)

The request carried a password, a token, a session cookie, or a link, and Sortie could not tell that it arrived over HTTPS. Plain HTTP is accepted when the `Host` is `localhost` or a loopback address. The log names what to change:

```
level=WARN msg="credential refused over insecure transport" peer=127.0.0.1 listed=false x_forwarded_proto=none forwarded=none credential=api_token token_id=4DJJLAG773IT3WWV25RCX2ZC65 remedy="if your proxy sent this, add it with server.trusted_proxies: ['127.0.0.0/8'] and restart Sortie; let the proxy send X-Forwarded-Proto: https; any other client has to use HTTPS"
```

- **Behind a proxy that serves HTTPS**, [find the address of the proxy](/guides/open-sortie-to-other-machines/#find-the-address-of-the-proxy) and list its range in `server.trusted_proxies`, have the proxy send `X-Forwarded-Proto: https`, and restart Sortie. Until then, every sign-in through the proxy fails with this code.
- **Without a proxy**, use an `https://` address. Sortie can [serve HTTPS itself](/guides/open-sortie-to-other-machines/#serve-https-from-sortie) when `server.tls.cert_file` and `server.tls.key_file` are set.

A token or password that crossed a network over plain HTTP may have been read on the way, so replace the [service account token](/guides/create-api-tokens/#if-a-token-leaks) or [personal token](/guides/create-personal-api-tokens/#if-a-token-leaks), or [reset the password](/guides/manage-users/#reset-a-password).

### `insufficient_role` (403)

The message is `This action needs the operator role.` or names the `admin` role. Your user or service account is known but its role is too low. Ask an administrator to change the role of the [user](/guides/manage-users/#change-a-role) or of the [service account](/guides/create-api-tokens/#change-what-a-program-may-do). If the token was issued with a lower role than its account has, ask for another token instead. A personal token follows the role of its user, so create a new one if yours was capped too low.

### `origin_required` and `cross_origin_request_rejected` (403)

Sortie could not confirm that a change came from its own dashboard, and nothing changed. `origin_required` means a request with a session cookie had neither an `Origin` nor a `Sec-Fetch-Site` header, which a proxy or a browser extension may remove. A script has to send an `Origin` header with the address it calls, or use an API token. `cross_origin_request_rejected` means the origin does not match; a proxy has to pass on the `Host` header the browser sent, port included. [Check the proxy](/guides/open-sortie-to-other-machines/#check-the-proxy) shows how to see the name that Sortie receives.

### `session_required` (403)

The message is `An API token cannot manage personal tokens. Sign in with your name and password first.` Listing, creating, and revoking your personal tokens takes a signed-in session. [Sign in from the shell](/guides/create-personal-api-tokens/#sign-in) and send the session cookie without an `Authorization` header.

### `authentication_unavailable` (503)

`Sortie could not read its authentication state, so it did not serve the request.` The database could not be read. The log record `failed to read authentication state` carries the cause in `error`. Check the disk, the file's owner, and whether another program holds the database.

## A setup, invite, or reset link is refused

The page reads **This setup link no longer works** or **This link no longer works**, followed by `It was already used, was replaced by a newer one, or has expired.` The API answers `401` with `link_not_valid`.

A link works once. An invite or reset link expires after 24 hours, and so does a setup link issued for an upgraded installation. A setup link on a new installation stops working when Sortie restarts, unless the same `SORTIE_SETUP_TOKEN` is set again.

- **Setup link**: get a fresh one; see [the setup link is lost](/guides/recover-access/#the-setup-link-is-lost).
- **Invite or reset link**: if you already set your password, sign in. Otherwise ask an administrator for a [new link](/guides/manage-users/#reset-a-password).

If `sortie admin setup-link` answers `An administrator exists.`, setup is done, and the message names the command to use instead.

## Sign-in is refused although the password is right

```
Check the name and the password. After several failures Sortie refuses every try for up to 5 minutes. An administrator can issue a reset link.
```

The API code is `sign_in_refused`. After several failed tries in a row on one name, Sortie refuses every try on it, the right password included, for a wait that grows to 5 minutes. The answer is the same as for a wrong password, an unknown name, or a disabled user. Wait 5 minutes and try once, or ask an administrator for a [reset link](/guides/manage-users/#reset-a-password).

Other answers have other causes:

- `Sortie accepts a password only over a secure connection.` See [`insecure_transport`](#insecure_transport-403).
- `Too many sign-ins at once. Try again in a few seconds.` The code is `sign_in_busy`. Try again shortly.
- `This request needs a valid credential.` after you press **Sign in** means the browser did not send the session cookie back. Check that the browser accepts cookies for this address and that a proxy does not remove the `Cookie` or `Set-Cookie` header.

## Your session ended

The sign-in screen says `Your session ended.`, and API requests with the old cookie answer `401`. Sign in again.

A session ends after 12 hours without use, and 7 days after you signed in at the latest. An open dashboard that only refreshes itself does not count as use. It also ends when you sign out, when an administrator disables your user, or when a reset link sets a new password. For what counts as use of an open dashboard, see [end of a session](/reference/dashboard/#end-of-a-session).

## Sortie asks for setup after every container restart

```
level=INFO msg="no administrator exists; put the token from the setup file after the # of the setup page, or run sortie admin setup-link" setup_file=/home/sortie/.sortie/.sortie.db.setup-token setup_page=http://localhost:7678/ui/setup
```

The administrator is kept in the database. A new container starts with an empty database unless the database is on a volume. The `database path resolved` log line shows the file in `db_path`. Put that file's directory on a volume, then complete setup once more. See [persist the database](/guides/use-sortie-in-docker/#persist-the-database) for Docker and [handle restarts and persistence](/guides/deploy-sortie-to-kubernetes/#handle-restarts-and-persistence) for Kubernetes.

## `sortie admin` or `sortie stats` can't reach the database

Both commands find the database through the workflow file and environment you give them. Start by comparing the path in their message with `db_path` in the `database path resolved` line of the Sortie log.

- **Wrong database.** Both commands say `there is no database at` a path when your workflow file or `SORTIE_DB_PATH` differs from the service's. Pass the same ones.
- **Wrong account.** Both commands say `no permission to read` a file, and `sortie admin` can also say `no permission to reach the running Sortie`. Run it on the machine that runs Sortie, as that account or as `root`; see [who can run `sortie admin`](/guides/recover-access/#who-can-run-sortie-admin).
- **Sortie does not answer.** `another Sortie is using this database and does not answer commands` is what you get on Windows while Sortie runs, so stop it first. On Linux and macOS, Sortie may still be starting or stopping.

For what to do about the other refusals of `sortie admin`, see [the command is refused](/guides/recover-access/#the-command-is-refused).

## A Prometheus target is down

The **Targets** page of Prometheus shows the status of the answer.

| Status | Cause | Remedy |
|---|---|---|
| `401 Unauthorized` | The scrape sends a token that is not valid, or sends none while sign-in is on. | [Send a token](/guides/monitor-with-prometheus/#store-a-token-for-prometheus), or [open the metrics](/guides/monitor-with-prometheus/#scrape-without-a-token) to everyone who can reach the port. |
| `403 Forbidden` | A token was sent over plain HTTP to a name or address that is not loopback. | Scrape over HTTPS; see [`insecure_transport`](#insecure_transport-403). |
| `403 Forbidden` | The scrape has no token and uses a DNS name that is in neither `server.allowed_hosts` nor `server.public_url`. | Add the name to `server.allowed_hosts`, as in [`host_not_allowed`](#host_not_allowed-403). |

A container that lost its database counts as a new installation, which refuses an unlisted DNS name even if the old one served it.

For any other reason on that page, such as a refused connection or a certificate error, see [If the target is down](/guides/monitor-with-prometheus/#if-the-target-is-down). The [Prometheus guide](/guides/monitor-with-prometheus/#set-up-the-scrape) also has the scrape configurations and the permissions of the token file.

## Retry now or Check now answers with an error

The dashboard shows `Sortie could not save the request; nothing changed`. The API answers `500` with `retry_not_saved` or `check_not_saved`. The log has the cause:

```
level=ERROR msg="failed to record retry request" issue_id=1 issue_identifier=TEST-1 principal_id=network auth_method=network_trust error="save requested retry \"1\": save retry entry \"1\": database is locked (5) (SQLITE_BUSY)"
```

For **Check now** the message is `failed to record reaction check request`. Sortie has to record the request in its database before it acts. For `database is locked`, close the program that holds the database, such as a SQLite shell or a backup job. Otherwise check the free space on the disk and that Sortie's account can write to the database and its directory. Then try again.
