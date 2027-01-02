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
level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: credential_unverified: the agent runtime refused its credential: Not logged in · Please run /login" next_attempt=1 delay_ms=10000
```

Before a run, unless the same agent setup worked in the last 15 minutes, Sortie [asks the agent for one answer](/reference/workflow-config/#credential-verification). Here the agent could not give it. No work has started, and Sortie retries on a growing delay.

The message ends with the agent's own text. Here Claude Code found no login, for example because `ANTHROPIC_API_KEY` is missing. `did not complete a credential verification request` instead means another failure, such as a timeout.

1. Check the variable in the shell or service environment that starts Sortie, without printing it:

    ```bash
    echo "${ANTHROPIC_API_KEY:+set}"
    ```

    You should see `set`. A blank line means unset or empty. For AWS Bedrock or Google Vertex AI, check every variable in the [environment reference](/reference/environment/#agent-runtime-variables). For a remote agent, see [the agent runs on an SSH host](#the-agent-runs-on-an-ssh-host) too.

2. Restart Sortie after you change a variable. A local agent inherits the environment Sortie started with, so an `export` in another terminal does not reach it.

3. If the variable is right, read the `agent stderr` warnings directly above the error. There may be none, because Claude Code reports a missing login on standard output. `--log-level debug` shows every line, also from turns that did not fail.

4. Confirm the fix. Wait for the retry or [run it now](/guides/configure-retry-behavior/#run-a-waiting-retry-now), and look for `agent credential verified` in the log.

If a run fails after that line with another error, the credential is fine. See [agent exits without producing output](#agent-exits-without-producing-output) or [a turn runs long and gets cut off](#a-turn-runs-long-and-gets-cut-off).

If `credential_unverified` follows `agent turn` and a number, the credential stopped working after the check, or the check was skipped (`agent credential verification skipped`). Follow the same steps; the retry checks again.

### The agent runs on an SSH host

Do step 1 on the machine that runs Sortie. The check runs on the host, but Sortie [carries variables there](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) from its own environment: the credential variables of the agent kind and the names in `worker.ssh_pass_env`, except those in `worker.ssh_disallow_pass_env`.

At startup and after a reload, Sortie warns about a name in `worker.ssh_pass_env` without a value. For a credential variable that is not listed there, it gives no warning, so list the variable to get one.

```
level=WARN msg="ssh_pass_env variable is not set or empty in the orchestrator environment" variable=ANTHROPIC_API_KEY
```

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

The agent asked for something an unattended run cannot give. Sortie ended the run with the status `needs_person`, added the parking label to the issue, `needs-human` by default, and starts no run for it until you release it.

1. Read what the agent asked for, after `only a person can make:`.

    | Text | What to do |
    |---|---|
    | `an answer to a question` | Answer in the issue, or in a comment by an author [whose comments count](#sortie-skipped-the-comment). If it concerns every issue, answer in the prompt template. |
    | `wider filesystem or network access` | Codex only. Widen `codex.thread_sandbox` or `codex.turn_sandbox_policy`; see [which requests end a run](/reference/adapter-codex/#approval-policy-and-sandbox). |
    | No text | An Agent Client Protocol runtime left no way to refuse a permission; see [permission handling](/reference/adapter-agent-client-protocol/#permission-handling). |

2. Then release the issue: remove the parking label, or move the issue to another active state. Removing the label works only once Sortie has seen it (`label_applied: true` in the `parked` list of `GET /api/v1/state`). See [how a park lifts](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs).

3. Check that the log has `issue unparked` and then `issue dispatched`.

If only a person can decide the issue, narrow it or move it out of `tracker.active_states`. Claude Code and Codex already run in a non-interactive mode. Sortie refuses a `claude-code.permission_mode` or `codex.approval_policy` that would let them ask.

Two other endings park the issue the same way, with the run status `failed`: `turn_refused` (reason `agent_refused`), when the agent declined, and `turn_outcome_unknown` (reason `outcome_unknown`), when Sortie could not read the result. A pull request fix that ends in any of these three ways does not park the issue.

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

If the log has this line, [the run changed nothing](#the-run-changed-nothing). If the runs end normally without it, [the issue is not moved after a good run](#the-issue-is-not-moved-after-a-good-run).

### The run changed nothing

By default (`tracker.handoff_evidence: observed`), Sortie does not hand off an issue whose run left the workspace as it found it. The issue stays active and is retried on a growing delay. After `agent.max_consecutive_absences` such runs in a row, 3 by default, Sortie [parks it](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs) under an escalation label.

Read the run's `error` in the [run history](/reference/http-api/#get-apiv1runs-run-history). For `The agent finished without changing anything, so Sortie did not hand the issue off.`, find your case:

- **The agent should have changed something.** Read its session, then fix the issue text or the prompt template.
- **The work was already done.** The agent has to write `no-change-needed` to `.sortie/status`, which Sortie asks for in each first prompt. The run then succeeds, and the issue moves to `tracker.no_change_state`, or to `tracker.handoff_state` without it. [Self-review](/guides/configure-self-review/), if on, has to confirm the [declaration](/reference/state-machine/#declaring-that-nothing-needed-changing). If the agent does not write the file, repeat the instruction in your prompt template.
- **The agent's whole job is a tracker write**, such as moving the issue with `tracker_api`. Set `tracker.handoff_evidence: off`, because the workspace does not show that work.

`Sortie could not tell whether the agent changed anything, so it did not hand the issue off.` appears only under `strict`, for example in a workspace that is not a Git work tree. Use `observed`, which hands off there. See [handoff evidence](/reference/state-machine/#handoff-evidence).

To confirm, check that the issue leaves its active state after the next run.

### The issue is not moved after a good run

- **`tracker.handoff_state` is not set.** An issue that is still active after a normal run then runs again one second later. Set the state; no restart is needed.
- **The log has `handoff transition failed`.** The tracker did not accept the move, and `error` says why. Check that the state exists there and that the token [may write to issues](#tracker-returns-401-or-403).

## A comment on the issue never reaches the agent

```
level=ERROR msg="comment author access lookup refused" tracker_kind=github hint="comment_feed.include_authors or comment_feed.authors: all delivers comments without the lookup" error="tracker: tracker_auth_error: GET /repos/acme/backend/collaborators/alice/permission: insufficient permissions"
level=WARN msg="issue comments withheld after author lookup failed" count=1 error="..."
level=WARN msg="issue comment feed read failed" turn_number=3 error="..."
```

A person commented on the issue, and the agent ignored it. First let the current turn end. Sortie [gives the agent new comments](/guides/steer-agents-with-issue-comments/) at the start of a turn. If no turn follows, the comment waits for the issue's next run, which needs the issue in an active state. Then look in the log:

| Log line | Go to |
|---|---|
| `comment author access lookup refused`, at any time since Sortie started | [The token cannot check the author](#the-token-cannot-check-the-author) |
| `issue comments withheld after author lookup failed` or `issue comment feed read failed` | [The comment is late](#the-comment-is-late) |
| `issue comments delivered` | [The comment was delivered](#the-comment-was-delivered) |
| None of these | [Sortie skipped the comment](#sortie-skipped-the-comment) |

### Sortie skipped the comment

Sortie logs nothing for a comment it leaves out on purpose. Check the workflow file that the process runs. A change applies to runs that start after the reload.

1. **The feed is off.** Remove `comment_feed.enabled: false`.

2. **The author is excluded.** `comment_feed.exclude_authors` wins over `include_authors` and `authors: all`.

3. **The author does not count.** The default, `authors: members`, skips people without write access on GitHub and GitLab, and people outside the repository's assignee list on Gitea. It also skips authors without an identity, and bots, apps, and external users where the tracker marks them as such, which Jira Data Center does not.

    If you gave the author write access after the comment, ask for a new comment. Sortie keeps refusing the old one, even after an edit, until it accepts another comment of that author or restarts.

    To let an author through without write access:

    ```yaml
    comment_feed:
      include_authors:
        - alice
    ```

    Use the [identity the tracker reports](/reference/workflow-config/#author-identities), in the same letter case: the login or username on a forge, the account ID on Jira Cloud (the user name on Data Center), or the user ID on Linear. A display name does not match. If you trust every commenter, set `authors: all`.

4. **The comment was edited or deleted.** An edit is delivered once more, marked as a replacement, unless only line endings or surrounding white space changed. On Jira, Sortie can miss an edit to an old comment. It ignores a deletion, so retract with an edit or a new comment.

5. **Sortie posted it.** Comments from a `tracker_comment` notifications entry never come back.

To confirm, look for `issue comments delivered` on the next turn.

### The token cannot check the author

On GitHub, GitLab, and Gitea, Sortie uses the tracker token to check the author. The forge answered 401 or 403, so the run skips each comment that needs the check.

- **The token lacks a permission.** Keep the token and add push access to the repository on GitHub, repository read on Gitea, or the `api` scope on GitLab. The next run asks the forge again, so no restart is needed.
- **The token is wrong or expired.** Replace it and restart Sortie, which reads the value at startup. See [Tracker returns 401 or 403](#tracker-returns-401-or-403).
- **You can't change the token.** Use `include_authors` or `authors: all`, which skip the check.

Sortie logs this error once per process, so its absence proves nothing. Look for `issue comments delivered` after a comment by an author who needs the check.

### The comment is late

Sortie tries again at the next turn, and no comment is lost. Either the author check failed on a network error, a rate limit, or a server error (`count` comments are held back), or Sortie could not read the comments and started the turn without them. If the line repeats, `error` names the problem with the tracker connection.

### The comment was delivered

The log line counts the comments in `new_comments` and `earlier_comments` for the turn in `turn_number`. It does not say which.

- **It was another comment.** Check whether [Sortie skipped yours](#sortie-skipped-the-comment).
- **The template replaces the comments.** Search it for `comment_feed` and `.park.comments`. If it prints something else in their place, such as a hint to use the tracker tool, the agent gets only that, and Sortie does not repeat the comments in that conversation. See [place issue comments in your prompt](/guides/write-prompt-template/#place-issue-comments-in-your-prompt).
- **The template does not replace them.** If yours was among them, the agent had it. Make the comment or the prompt more explicit.

Comments that the agent posts with its own tools are delivered like a person's. If it has its own account, list that account in `exclude_authors`.

## Tracker returns 401 or 403

```
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_auth_error: GET /rest/api/3/search/jql: 401"
```

Here the tracker refuses Sortie's token. If Sortie refuses a request of yours, from a browser, a script, or a scraper, see [Sortie answers 401, 403, or 503](#sortie-answers-401-403-or-503).

The API token is wrong, expired, or lacks required permissions. On Jira and GitHub, Sortie does not stop polling on this error. It logs it and retries on the next poll interval, so you will see it repeat until the token has the access. If you replace the token, restart Sortie, because it reads the value at startup. Gitea, GitLab, and Linear check the token at startup, so there Sortie does not start and logs `failed to construct tracker adapter` with `tracker_auth_error`.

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

Sortie runs, but an issue you expect does not start. Open **Overview** in the dashboard, or [ask from a shell](#find-the-reason-from-a-shell), and look for the issue in this order:

1. **Not dispatched** lists the issues that Sortie holds back, with the reason for each. Look it up in [reasons under Not dispatched](#reasons-under-not-dispatched). The block is absent when nothing is held, and after a restart until the first poll.
2. **Needs attention** can show that [WORKFLOW.md failed to load](#workflowmd-fails-to-load), which stops every new issue, that a [spend ceiling](#spend-ceiling) is reached, that [the issue is parked](#the-issue-is-parked), or that [its budget is reached](#the-issue-used-up-its-budget).
3. **Active** lists an issue that is running, between stages, or waiting for a retry or its pull request. A retry that is due can wait for a [spend ceiling](#spend-ceiling), a [usage limit](#usage-limit-of-a-provider), or a free slot, or [its settings are refused](#a-retry-is-refused-for-its-settings). If "Waiting to confirm the stage move" stays for several polls, check the tracker connection.
4. Nowhere: [the issue is not a candidate](#the-issue-is-not-a-candidate). `candidates=0` in the log line means the same for all issues. At the default log level the line appears only when its [numbers](/guides/monitor-with-logs/#poll-cycle) change; `--log-level debug` shows every poll.

Once the cause is gone, the issue starts on a later poll, and the log has `issue dispatched`.

### WORKFLOW.md fails to load

```
level=ERROR msg="dispatch preflight failed" error="dispatch preflight failed: workflow file cannot be loaded: config: agent.max_sessions: must be non-negative"
```

After an edit that does not load, Sortie keeps the previous configuration but starts no new issue. Running sessions go on and retries still start, so the stop is easy to miss. Look for this line on every poll, **WORKFLOW.md failed to load** under **Needs attention**, or `"preflight":"fail"` from `/readyz`. **Not dispatched** is out of date until the file loads.

If the line names another cause, the file loaded and is in force, but a setting fails a check. No new issue starts either, and **Needs attention** shows **Dispatch preflight failed**. See also [Sortie won't start at all](#sortie-wont-start-at-all).

1. Run `sortie validate ./WORKFLOW.md` and fix the error.
2. Save the file. Sortie loads it on save and on each poll, without a restart.
3. After the next poll, read both checks. With sign-in on, [set `$AUTH`](#find-the-reason-from-a-shell) first.

    ```bash
    curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // (.health | {workflow, preflight})'
    ```

    - Both have the `status` `pass`: fixed.
    - Only `preflight` has `fail`: the file loads, but a setting still fails a check.
    - Both have `fail`: the file still does not load.

    A failed check gives its `error`, the last success, and the number of failures since.

### Find the reason from a shell

With sign-in on, create an [API token](/guides/create-api-tokens/) on the machine that runs Sortie, as the account that runs it:

```bash
sortie admin service-account create --role viewer diagnostics ./WORKFLOW.md
AUTH="Authorization: Bearer $(sortie admin token create --name shell diagnostics ./WORKFLOW.md)"
```

With sign-in off, skip this; the commands work with an empty `$AUTH`. Run them in the same `bash` or `zsh` session. They pass the token on standard input, so other accounts can't read it in the process list.

```bash
curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // (.held[] | {issue_identifier, why: .hold.reason_text, release: .hold.release_text})'
```

This prints each held issue with its reason and what releases it, or nothing when none is held. If it prints an error object, see [Sortie answers 401, 403, or 503](#sortie-answers-401-403-or-503). For an issue that is not held, read `status` in `GET /api/v1/{identifier}`.

### Reasons under Not dispatched

| Reason | What to do |
|---|---|
| "3 of 3 agent slots taken, 2 issues ahead" | Wait for a session to end, or raise `agent.max_concurrent_agents`. |
| "2 of 2 In Progress slots taken, no issues ahead" | Wait, or raise `agent.max_concurrent_agents_by_state`. Other states are not affected. |
| "No free SSH host" | Wait, raise `worker.max_concurrent_agents_per_host`, or add an [SSH host](/guides/scale-agents-with-ssh/). |
| "Blocked by PROJ-12 (In Review)", or another reason about blockers | See [blockers](#blockers). |
| "Daily spend ceiling reached", "Weekly ...", "Monthly ..." | See [spend ceiling](#spend-ceiling). |
| "Usage limit reached for claude-code" | See [usage limit of a provider](#usage-limit-of-a-provider). |
| "Waiting to read the comments since the park" | See [comments after a park](#comments-after-a-park). |

A raised limit applies without a restart. A retry that is about to start [keeps a slot](/reference/state-machine/#slots-kept-for-retries), so `running` in the log can be below the limit. If the wrong issues wait, [change which start first](/guides/choose-which-issues-start-first/).

#### Blockers

In brackets is the `skip_reason` of a [dry run](#the-issue-is-not-a-candidate).

- **"Blocked by PROJ-12 (In Review)"** (`blocked_by`): move the blocker to a state in `tracker.terminal_states`. A blocker without a known state counts as open.
- **"Blockers not read on this poll"** (`blockers_not_read`) or **"Blockers of an issue ahead not read yet"** (`earlier_issue_unread`): wait. On GitHub and Gitea, Sortie reads the blockers of at most 4 issues per poll, so a long queue takes [several polls](/reference/state-machine/#blocker-resolution).
- **"Blockers not read: a tracker request failed"** (`blockers_unresolved`): a later poll tries again. If it stays, check the tracker connection.
- **"Blocker list incomplete"** (`blockers_incomplete`): the hold ends when the tracker returns the whole list and no blocker is open.

To watch these holds over time, use [`sortie_candidate_holds_total`](/reference/prometheus-metrics/#counters).

#### Spend ceiling

The estimated cost of the UTC day, week (from Monday 00:00), or month reached `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd`. Sortie starts no session for any issue. Running sessions finish, and retries wait and keep their attempt numbers.

Wait for the reset shown in the reason, or [raise or remove the ceiling](/guides/control-costs/#cap-what-the-whole-instance-spends). If more than one is reached, each has to clear: `spend_ceiling` in the state response has `holds_dispatch` and `resets_at` for each. The log has `spend ceiling reached`.

#### Usage limit of a provider

The provider refused a session and reported when the limit resets. Sortie holds the issues for that agent kind, or for one model of it if the reason names a model. Wait for the reset, or send the issues to another kind with a [dispatch rule](/guides/configure-dispatch-rules/). No setting lifts the hold. The refused issue itself waits in **Active** for its retry.

`claude-code`, `codex`, and the `agent-client-protocol` runtimes whose refusal Sortie [recognizes](/reference/adapter-agent-client-protocol/#usage-limits), such as Copilot CLI, can cause this hold. Other refusals, and those without a reset time, take the ordinary retry delay. See [wait for a provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit).

#### Comments after a park

After you release a parked issue, Sortie reads its comments before the next run, even with `comment_feed` off. That read failed (`park_comments_unread` in the API), and each poll tries again. If the reason stays, check the log:

- `park release comment read failed, holding issue`: check the tracker connection and [the token](#tracker-returns-401-or-403).
- `park release posted-comment record read failed, holding issue`: Sortie could not read its own database; see `error`.

### The issue is parked

Sortie skips a parked issue, although its state is active, until it is released. Its item under **Needs attention**, or the `parked` list of `GET /api/v1/state`, gives the reason and the parking label. [No fix starts on its pull request](/guides/setup-pr-reactions/#a-check-is-red-or-a-comment-is-open-and-no-fix-starts) either.

Fix the cause, then [release the issue](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs). See [a run that needs a person](#a-run-stops-because-it-needs-a-person) and [a model token limit](#an-issue-is-parked-at-a-model-token-limit).

### The issue used up its budget

**Session budget reached**, **Token budget reached**, or **Money budget reached** means that the issue reached `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd`. Sortie skips it, although its state is active, and [holds fixes on its pull request](/reference/reactions/#held-fix-reactions).

[Raise or remove the ceiling](/guides/control-costs/). The issue is free on the next poll, without a restart.

`GET /api/v1/{identifier}` shows `status: "budget_exhausted"`, and the log has `blocking re-dispatch` if the ceiling stopped a retry. Sortie also comments on the issue with the ceiling and the number of sessions it stopped in flight, unless your `tracker_comment` notifications entry leaves out [`budget.held`](/guides/route-notifications/).

### A retry is refused for its settings

The log repeats `retry agent settings refused`, usually after an edit to `WORKFLOW.md`. The settings of the agent kind, with those of the [dispatch rule](/guides/configure-dispatch-rules/) on top, fail a check. The [`check` and `diagnostic` fields](/guides/monitor-with-logs/#dispatch-and-agent-settings) name it, and the API shows the message as the retry's `error`.

Run `sortie validate ./WORKFLOW.md`, which makes the same check, and fix the setting. The next retry starts.

### The issue is not a candidate

Ask what Sortie gets from the tracker:

```bash
sortie --dry-run ./WORKFLOW.md
```

Each issue has a log line with `would_dispatch`, and the last line counts them in `candidates_fetched`. If the log has `failed to fetch candidate issues` instead, read its `error`. It can be wrong filter syntax on Jira or [a refused token](#tracker-returns-401-or-403).

**No line for the issue.** The tracker did not return it. Check:

1. **The state.** `tracker.active_states` has to match the tracker. Letter case does not matter, but spelling and spaces do: `"To Do"` and `"Todo"` are different states.
2. **The label, on GitHub, Gitea, and GitLab.** An open issue needs a label from `tracker.active_states`, and none from `tracker.terminal_states`, which wins. These log lines help:
    - `skipped open issues without a state label` has their number, and repeats when it changes.
    - `configured active label missing from tracker labels` names a label to create.
    - `organization labels not readable, checking configured labels against repository labels only` (Gitea): give the token `read:organization`.
3. **The filter.** A typo in `tracker.query_filter` can match nothing, and the log does not show the query. Change it and repeat the dry run. Then restart Sortie, because the running one keeps the old filter.

**`would_dispatch=false`.** Read `skip_reason`. It names a hold by [blockers](#blockers), or is `ssh_hosts_at_capacity` when no SSH host is free. Without one, check `global_slots_available` and `state_slots_available` for `0`.

**`would_dispatch=true`, but the issue does not start.** If you changed a tracker setting, [restart Sortie](#sortie-still-uses-old-settings). Otherwise look at **Overview**: a dry run does not know the sessions, parks, budgets, spend ceilings, and usage limits of the running Sortie.

For all conditions, see [candidate eligibility](/reference/state-machine/#candidate-eligibility).

### Sortie still uses old settings

Restart Sortie after a change to `tracker.kind`, `tracker.endpoint`, `tracker.api_key`, `tracker.project`, `tracker.query_filter`, `tracker.api_version`, or `tracker.issue_types`. It reads them at startup, and a reload reports no error. [Dynamic reload](/reference/workflow-config/#dynamic-reload-1) says when each other setting applies.

To see the active states and dispatch rules in use:

```bash
curl -s -H @- localhost:7678/api/v1/state <<<"$AUTH" | jq '.error // (.config.tracker.active_states, [.config.dispatch.rules[].name])'
```

If they are old, [WORKFLOW.md fails to load](#workflowmd-fails-to-load). The [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) lists the other members of `config` and `health`.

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
