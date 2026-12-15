---
title: How to Troubleshoot Common Failures
linkTitle: "Troubleshoot Common Failures"
description: "Diagnose common Sortie failures: agent won't start, tracker auth errors, template render failures, workspace permission issues, and stuck retries."
author: Sortie AI
date: 2026-03-28
weight: 230
url: /guides/troubleshoot-common-failures/
---
Each section below covers one failure: the log line you see, why it happens, and what to do. For the full error catalog with every error kind and retry formula, see the [error reference](/reference/errors/).

## Agent won't start

```
level=ERROR msg="worker run failed, non-retryable, releasing claim" error="agent: agent_not_found: agent command \"claude\" not found: exec: \"claude\": executable file not found in $PATH"
```

The agent binary isn't installed or isn't on `PATH`.

1. Check whether the binary exists:

    ```bash
    which claude
    ```

2. If it's installed under a different name or path, set `agent.command`:

    ```yaml
    agent:
      kind: claude-code
      command: /usr/local/bin/claude-code
    ```

3. For SSH workers, the binary must exist on every remote host. A host missing it fails differently: the run is retried, and its error reads `port_exit: the agent runtime exited before responding: exit status 127` followed by the remote shell's own message (see [agent exits before it responds](#agent-exits-before-it-responds)). Check the host directly:

    ```bash
    ssh build01.internal "which claude && echo ok"
    ```

4. Confirm the fix: `sortie validate ./WORKFLOW.md`

## Agent crashes on authentication

```
level=WARN msg="worker run failed, scheduling retry" error="agent session start: agent: credential_unverified: the agent runtime did not complete a credential verification request: Not logged in · Please run /login" next_attempt=1 delay_ms=10000
```

Workers never reach a real turn. Before it starts work on an issue, Sortie opens a short-lived session of its own and sends one request through the configured agent, to confirm the credential actually works; see [credential verification](/reference/workflow-config/#credential-verification). Sortie skips that session while it holds a proof of the same agent setup from the last 15 minutes, so a credential that fails right after a good run is refused on the first working turn instead, with the same error kind. What that gives you is the failure happening immediately, before any real work starts, under a name that says it is a credential problem (`credential_unverified`) rather than a puzzling stall or a working session that quietly fails partway through its first turn.

The message ends with what the agent itself reported, here Claude Code's answer to a missing `ANTHROPIC_API_KEY`, but it does not name the variable that is missing or wrong. The steps below find it.

1. Verify the variable is set:

    ```bash
    echo "${ANTHROPIC_API_KEY:-(unset)}"
    ```

2. For AWS Bedrock or Google Vertex AI, verify all required variables are set. See [environment variables reference](/reference/environment/) for the full list.

3. Read the `agent stderr` warnings immediately above the error. When a session or a turn fails, Sortie re-emits what the agent wrote to its standard error at WARN, so the runtime's own auth message is already in the default log. `--log-level debug` adds every stderr line as it is read, including from turns that did not fail.

4. For SSH workers, check what the launch carried. Credential verification runs against the remote host the same way it runs locally. A remote agent gets the build host's environment, plus its agent kind's credential variables and whatever [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent) names, read from Sortie's own environment. A name Sortie cannot supply is reported at startup:

    ```
    level=WARN msg="ssh_pass_env variable is not set or empty in the orchestrator environment" variable=ANTHROPIC_API_KEY
    ```

5. On `copilot-cli`, a rejected credential can instead fail with `port_exit` and the CLI's own message, because that CLI refuses a credential by printing a message and exiting. That case is [agent exits before it responds](#agent-exits-before-it-responds); the fixes above still apply.

No `agent credential verified` line precedes an error raised by the check; that line only appears once the check has actually passed. If you do see `agent credential verified` followed by a failure, the credential itself is fine and the problem is in the working turn instead: see [agent exits without producing output](#agent-exits-without-producing-output) or [a turn runs long and gets cut off](#a-turn-runs-long-and-gets-cut-off).

## A remote agent authenticates as the wrong account

The session starts and turns run, but the work lands under an identity nobody expected: a pull request opened by the tracker's service account, or a Copilot session billed to the wrong seat.

A variable Sortie carries overrides the value or login the remote host holds under that name. The usual cause is one variable serving two purposes. `tracker.api_key: $GITHUB_TOKEN` puts `GITHUB_TOKEN` in Sortie's environment for the tracker; `copilot-cli` declares `GITHUB_TOKEN` as one of its credential variables; every remote session then signs in with the tracker's token instead of the host's own `copilot auth login`.

1. Check which names your agent kind carries by default in the [environment reference](/reference/environment/#variables-carried-to-a-remote-agent).

2. Stop Sortie sending the one that collides:

    ```yaml
    worker:
      ssh_hosts:
        - "build01.internal"
      ssh_disallow_pass_env:
        - GITHUB_TOKEN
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

1. **A switch the agent does not accept.** Remove or correct the flag in `agent.command`. On `copilot-cli`, a CLI older than 1.0.51 rejects the `--session-id` switch Sortie always passes; check `copilot --version` and upgrade. See [session identity](/reference/adapter-copilot/#session-identity).

2. **A rejected credential.** Copilot CLI can report a rejected credential this way rather than as `credential_unverified`. Fix it as described under [agent crashes on authentication](#agent-crashes-on-authentication).

3. **A program that cannot start.** A wrapper script that starts its interpreter through `/usr/bin/env` on a host without that interpreter, or a remote host without the agent binary (`exit status 127`). Install what is missing, or point `agent.command` at a program that exists. A local `copilot-cli` launch fails earlier instead, at its version check: the error reads `agent_not_found: copilot binary found but not functional; ensure Node.js 22+ is available`, and Sortie releases the claim rather than retrying. See [session start](/reference/adapter-copilot/#session-start).

4. **Confirm the fix.** Run the configured command by hand, on the same host and in the workspace directory, and check it no longer prints the error. The run is retried with exponential backoff, so the fix takes effect on the next scheduled retry, and `agent credential verified` in the log shows the check has passed.

## Agent exits without producing output

```
level=WARN msg="agent exited without producing output, treating as failure"
level=WARN msg="worker run failed, scheduling retry" error="agent turn 1: agent: turn_failed: agent exited without producing output: no message from the agent and no tool call" next_attempt=1 delay_ms=10000
```

The agent subprocess wrote output and exited with code 0, but reported no turn outcome, and the adapter found no evidence the model produced anything. Evidence is a message from the agent or a tool call, read from that turn's own stream, and the error line names the signals the adapter looked for after a colon. Claude Code and Copilot CLI look for both, so their line ends `no message from the agent and no tool call`.

Sortie treats every one of these as `turn_failed` and retries with exponential backoff. An agent that exited without writing anything to standard output fails as [agent exits before it responds](#agent-exits-before-it-responds) instead, with its own standard error in the message. Common causes:

1. **MCP config parsing failure.** The agent failed to parse `--additional-mcp-config` or `--mcp-config` and exited silently. Check the WARN-level log lines immediately above the error. Sortie emits the agent's stderr content, which contains the parse error. On `codex` and `agent-client-protocol` a bad MCP configuration fails differently: those adapters read it themselves before the agent starts, so the session ends with a `response_error` naming the file rather than a silent exit.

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

## Copilot CLI stops without finishing the task

```
level=WARN msg="copilot turn ended without a task-completion report" autopilot_continuations_observed=50 max_autopilot_continues=50
level=WARN msg="worker run failed, scheduling retry" error="agent turn 1: agent: turn_incomplete: agent stopped without reporting the task complete: raise copilot-cli.max_autopilot_continues if the turn needs more steps" next_attempt=1 delay_ms=10000
```

Copilot CLI exited cleanly, but the turn stopped before it produced a `session.task_complete` report: the `--max-autopilot-continues` ceiling was reached mid-task. Only the Copilot CLI adapter can report this; every other agent adapter still has no way to detect a turn cut off partway through.

1. **Raise `copilot-cli.max_autopilot_continues`** (default `50`) if the task genuinely needs more autopilot steps per turn. See [`agent.max_turns` vs. `copilot-cli.max_autopilot_continues`](/reference/adapter-copilot/#agentmax_turns-vs-copilot-climax_autopilot_continues) for how this budget relates to `agent.max_turns`.

2. **Let the retry run.** `turn_incomplete` is retried on the same exponential backoff as other transient turn failures, and the retry starts a new Copilot session over the same workspace, so the files the earlier session wrote are still there. Raising the ceiling is often enough on its own.

3. **Tell it apart from a stall or a genuine failure.** A stall reports `turn_cancelled`; an agent that reported its own failure, or exited with nothing to show for the turn, reports `turn_failed`. `turn_incomplete` means specifically that the turn's `result` event arrived and the exit was clean, but no `session.task_complete` report ever did.

## A turn runs long and gets cut off

```
level=WARN msg="turn timeout exceeded" issue_id="PROJ-42" issue_identifier="PROJ-42" session_id="session-abc-001" turn_timeout_ms=1800000 turn_number=2
level=WARN msg="worker run failed, scheduling retry" issue_id="PROJ-42" issue_identifier="PROJ-42" session_id="session-abc-001" error="agent turn 2: agent: turn_timeout: turn exceeded the configured 1800000 ms bound; the adapter's own report follows: context deadline exceeded" next_attempt=1 delay_ms=10000
```

The turn ran longer than `agent.turn_timeout_ms`. The attempt fails and is retried on the usual exponential backoff; it is not abandoned.

1. **Tell it apart from a stall.** A turn timeout reports `turn_timeout`; a stall reports `turn_cancelled` and fires on silence rather than duration, regardless of how long the turn has been running. See the [error reference](/reference/errors/#agent-errors) for both error kinds.

2. **Set a larger value if the task is genuinely long-running.** See [how to configure retry behavior](/guides/configure-retry-behavior/#turn-timeout) for the tradeoffs between a longer turn timeout and the stall-detection ratio.

## A run stops because it needs a person

```
level=WARN msg="agent asked for a decision only a person can make, ending the attempt"
level=ERROR msg="worker run failed, non-retryable, releasing claim" error="agent turn 2: agent: turn_input_required: agent asked for a decision only a person can make: an answer to a question"
```

The agent asked for something no unattended run can supply: an answer to a question, or a permission the runtime gave Sortie no way to refuse and still continue. Sortie refuses rather than consenting on your behalf, and ends the attempt rather than waiting. The claim is released, no retry is scheduled, and the run is recorded with status `needs_person` rather than `failed`.

1. **Read the message tail, not just the error kind.** The text after `turn_input_required:` names what the agent asked for. `an answer to a question` and `wider filesystem or network access` are the two tails in use today.

2. **Do not reconfigure the agent for non-interactive mode.** It already is. Every runtime is launched in a mode that cannot ask interactively, and a pass-through setting that would undo that is refused before the run starts. This ending happens on the paths that survive that launch posture.

3. **Give the agent what it lacked, outside the run.** If it wanted wider access, widen the sandbox: for Codex, `codex.thread_sandbox` and `codex.turn_sandbox_policy`. If it asked a question, the answer belongs in the issue or in the prompt template, so the next dispatch does not need to ask. See the [Codex adapter reference](/reference/adapter-codex/#approval-policy-and-sandbox) for which requests end an attempt and which ones the agent can work around.

4. **Narrow the task if neither applies.** An issue whose resolution genuinely needs a human decision is not work an unattended agent can finish, and repeated `needs_person` runs on the same issue are the signal to take it out of the dispatch set.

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
level=ERROR msg="comment author access lookup refused" tracker_kind=github hint="comment_feed.include_authors or comment_feed.authors: all delivers comments without the lookup" error="tracker: tracker_auth_error: HTTP 403: Forbidden"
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
level=ERROR msg="failed to fetch candidate issues" error="tracker: tracker_auth_error: HTTP 401: Unauthorized"
```

The API token is wrong, expired, or lacks required permissions. Sortie does not stop polling on this error. It logs it and retries on the next poll interval, so you will see it repeat until you fix the credential.

1. Verify the environment variable resolves to a non-empty value:

    ```bash
    echo "${SORTIE_JIRA_API_KEY:-(unset)}"
    ```

2. Test the token directly:

    ```bash
    curl -s -u "you@company.com:your-api-token" \
      "https://yourcompany.atlassian.net/rest/api/3/myself" | head -5
    ```

    That is the pairing Sortie sends for a key in `email:token` form. A Data Center personal access token carries no colon and goes out as a bearer credential instead.

3. If you use `handoff_state`, `in_progress_state`, or a `tracker_comment` notifications entry, the token needs to be able to write to issues, not only read them.

## Sortie won't start: endpoint is rejected

```
level=ERROR msg="failed to construct tracker adapter" error="tracker: tracker_payload_error: gitea: endpoint \"https://gitea.example.com:abc\" is not a valid absolute http(s) url"
```

`endpoint` failed to parse as an absolute `http` or `https` URL carrying a hostname. This is a construction-time failure on every adapter that reads an `endpoint` (GitHub, Gitea, GitLab, Linear). Sortie refuses to start rather than letting a bad value reach the HTTP client and fail later as a network error. The same check runs offline through `sortie validate`, except for a Gitea CI or SCM endpoint set through a top-level `gitea:` override, which validate does not inspect.

Three shapes commonly trigger this:

- **A port with no host**, such as `http://:8080`. Give the hostname: `http://gitea.internal:8080`.
- **An unbracketed IPv6 address**, such as `http://fd00::1:3000`, the exact form an address prints as from `ip addr`. Add brackets around the address: `http://[fd00::1]:3000`.
- **A query string or fragment** appended to the base URL, such as `https://gitlab.example.com?insecure=1`. Remove it; the adapter appends its own API path and has nowhere to put one.

If the endpoint carries a username or password, the error message masks it before printing, so a credential never appears in the log.

## Template render fails

```
level=ERROR msg="template render error in WORKFLOW.md (line 24): can't evaluate field titel in type map[string]any"
```

Sortie runs templates in strict mode. Unknown variables are hard errors. Three common causes:

- **Typo in a field name.** Check the name against the [variable table](/guides/write-prompt-template/#use-all-available-issue-fields). The error message names the exact field and line.

- **Unguarded nil field.** `.issue.parent` is `nil` when no parent exists. Wrap it: `{{ if .issue.parent }}{{ .issue.parent.identifier }}{{ end }}`

- **Dot rebinding inside `range`.** Inside `{{ range .issue.labels }}`, `.` is the current element. Use `{{ $.issue.identifier }}` to reach the root.

Run `sortie validate ./WORKFLOW.md` after every template edit to catch these before runtime.

## Workspace won't create

```
level=ERROR msg="workspace create: permission denied: /opt/sortie_workspaces/PROJ-42"
```

Three variants:

- **Permission denied.** The process user can't write to `workspace.root`. Fix permissions or change the root to a writable path like `~/sortie-workspaces`.

- **Containment violation** (`path escapes root`). An issue identifier produced a path outside the workspace root (a security boundary). Investigate the identifiers in your tracker.

- **Disk full.** Check with `df -h /opt/sortie_workspaces`.

## Hook script fails

```
level=WARN msg="after_create hook failed, rolling back workspace" issue_id=abc123 issue_identifier=PROJ-42 workspace=/opt/sortie_workspaces/PROJ-42 error="hook run: exit_code=128: exit status 128" hook_output="Cloning into '.'...\nfatal: Could not read from remote repository."
```

A hook exited non-zero. `after_create` and `before_run` failures are fatal for the attempt; `after_run` and `before_remove` are logged but ignored. For a fatal hook the orchestrator follows up with a `worker run failed, scheduling retry` line carrying the same error.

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
   level=ERROR msg="worker run failed, non-retryable, releasing claim" error="agent session start: agent: invalid_workspace_cwd: workspace path does not exist: /opt/sortie_workspaces/PROJ-42: lstat /opt/sortie_workspaces/PROJ-42: no such file or directory"
   ```

   This one releases the claim instead of retrying with backoff. The issue becomes dispatchable again on the next poll cycle, and that dispatch's own workspace preparation recreates the missing directory from scratch.

A hook that starts after the same directory breaks fails with its own `hook validate` error instead of either of the above; see [hook errors](/reference/errors/#hook-errors) in the error reference. See [control-file errors](/reference/errors/#control-file-errors), [agent errors](/reference/errors/#agent-errors), and [path errors](/reference/errors/#path-errors) for the full set of detail strings these checks can report.

## Issues not being dispatched

```
level=INFO msg="tick completed" candidates=0 dispatched=0 ... running=0 retrying=0 ...
```

(the `tick completed` line carries more fields than shown here; see [How to monitor Sortie with logs](/guides/monitor-with-logs/) for the full field list)

Sortie is polling but finds nothing to dispatch. At the default log level this line appears only when its counters change, so an idle Sortie does not repeat it every poll. Run with `--log-level debug` to see every tick.

First check whether Sortie holds the issue back on purpose. Open **Overview** and read the **Not dispatched** block, or list the held issues from the state endpoint:

```bash
curl -s localhost:7678/api/v1/state | jq '.held[] | {issue_identifier, why: .hold.reason_text, release: .hold.release_text}'
```

An issue listed there is eligible. Its entry says what holds it and what releases it, so the capacity, blocker, and spend ceiling steps below only explain the cause and the remedy. The list is empty after a restart until a poll tick has run. An issue that is not listed is either not a candidate, which the other steps below check, or already tracked elsewhere, such as running, retrying, parked, or between stages.

1. **State names must match exactly.** Verify `tracker.active_states` matches your tracker (case-sensitive). `"To Do"` and `"to do"` are different states.

2. **An open issue carries no state label (GitHub, Gitea, GitLab).** Sortie dispatches an open issue only when it carries a label from `tracker.active_states`. It logs `skipped open issues without a state label` at INFO with the number it left alone, and logs again only when that number changes. A label from `active_states` that the tracker does not have draws the warning `configured active label missing from tracker labels` at the first poll. On Gitea, a separate warning, `organization labels not readable, checking active labels against repository labels only`, appears when the token lacks `read:organization`, and granting that scope lets Sortie see organization labels. An open issue that also carries a `terminal_states` label reads as terminal, because terminal labels outrank active ones.

3. **Use dry-run** to see what Sortie would dispatch:

    ```bash
    sortie --dry-run ./WORKFLOW.md
    ```

    Each candidate gets a `would_dispatch` or `skip_reason` field in the log.

4. **Concurrency cap reached.** If `running` equals `agent.max_concurrent_agents`, new issues wait, and **Not dispatched** shows them as "No free agent slot: 3 of 3 running". A limit from `agent.max_concurrent_agents_by_state` reads "No free agent slot for In Progress: 2 of 2 running" and holds only issues in that state. With [SSH hosts](/guides/scale-agents-with-ssh/) configured, "No free SSH host" means every host runs as many sessions as `max_concurrent_agents_per_host` allows. Increase the cap or wait for a running agent to finish.

5. **Query filter too narrow.** A typo in `tracker.query_filter` returns zero results. Use `--dry-run --log-level debug` to see the full query.

6. **A blocker hasn't cleared, or its list couldn't be read.** **Not dispatched** reads "Blocked by PROJ-12 (In Review)" while a blocker is open, and "Blockers not read: a tracker request failed", "Blockers not read on this poll", or "Blocker list incomplete" when Sortie could not check them. Dry-run output carries the same cause as a `skip_reason`: `blocked_by` means a listed blocker hasn't reached a terminal state yet. `blockers_unresolved` and `blockers_not_read` mean Sortie couldn't read the blocker list this poll (a failed read, or the per-poll read budget was already spent on other candidates) and will retry on a later poll. This applies to GitHub and Gitea, which read dependencies separately from the candidate list. See [candidate eligibility](/reference/state-machine/#candidate-eligibility) for the full gate, and `sortie_candidate_holds_total` on the [Prometheus metrics reference](/reference/prometheus-metrics/#counters) to watch this over time instead of one poll at a time.

7. **A per-issue budget ceiling was reached.** An issue held by `agent.max_sessions`, `agent.max_tokens`, or `agent.max_cost_usd` stays in its active tracker state and is skipped on every poll. Check `GET /api/v1/{identifier}` for `status: "budget_exhausted"`, the budget item under **Needs attention** on the dashboard's [Overview](/reference/dashboard/#attention-items), or grep your logs for `blocking re-dispatch`. Sortie also posts one comment on the issue naming the ceiling that stopped it, and that comment counts the issue's sessions a ceiling stopped in flight, if any. See [how to control agent costs](/guides/control-costs/).

8. **A retry keeps being rescheduled with `retry agent settings refused`.** The retry queue shows that text as the issue's error. The settings the retry would run with, a [dispatch rule's](/guides/configure-dispatch-rules/) block laid over the agent kind's block, fail a check that is an error, usually after an edit to `WORKFLOW.md`. Run `sortie validate` to see the same check, then fix the settings and the next retry starts. The `check` and `diagnostic` fields of the log record name the failure; see [dispatch and agent settings](/guides/monitor-with-logs/#dispatch-and-agent-settings).

9. **The issue is parked.** A parked issue stays in its active tracker state and is skipped on every poll until a person releases it. Check the `parked` list of `GET /api/v1/state`, or `GET /api/v1/{identifier}` for `status: "parked"`; the entry names the reason and the parking label. See [release a parked issue](/guides/configure-retry-behavior/#park-issues-stuck-in-a-loop-of-empty-runs) for how a park lifts.

10. **The running configuration is not the file you edited.** A reload that fails validation keeps the previous configuration in force. Sortie logs the failure and reports it in the `health` block of the state endpoint: `curl -s localhost:7678/api/v1/state | jq '.health.workflow'` prints the error, the time of the last successful load, and how many loads have failed since. A `status` of `fail` means the process still runs the older file; `/readyz` keeps passing in that case. Run `sortie validate` on the file, fix the error it reports, and the next reload clears the failure. To see what the process applies instead, run `curl -s localhost:7678/api/v1/state | jq '.config.tracker.active_states, [.config.dispatch.rules[].name]'`. See the [HTTP API reference](/reference/http-api/#get-apiv1state-system-state) for every `health` and `config` member.

11. **The instance spend ceiling was reached.** With `agent.max_daily_cost_usd`, `agent.max_weekly_cost_usd`, or `agent.max_monthly_cost_usd` set, Sortie starts no agent session for any issue once the estimated cost of the UTC day, the UTC week (which starts on Monday at 00:00 UTC), or the UTC month reaches that window's ceiling, and scheduled retries wait with their attempt numbers kept. Every eligible issue shows under **Not dispatched** with the reason "Daily spend ceiling reached", "Weekly spend ceiling reached", or "Monthly spend ceiling reached" and the time left until the window resets. Check the item of the same name under **Needs attention** on the dashboard, `curl -s localhost:7678/api/v1/state | jq '.spend_ceiling'` for `holds_dispatch` and `resets_at`, or grep your logs for `spend ceiling reached`. Dispatch stays held until every window that has reached its ceiling clears, either because the window resets or because you raise or remove its ceiling. See [how to control agent costs](/guides/control-costs/#cap-what-the-whole-instance-spends).

12. **An agent provider's usage limit is reached.** Only `claude-code` and `codex` produce this hold; on any other agent kind a refused session takes the ordinary retry backoff and no issue is held. When the provider refuses a session and reports when the limit resets, **Not dispatched** shows every issue routed to that kind with the reason "Usage limit reached for" the kind and the time left until the reset. A limit on one configured model reads "Usage limit reached for" that model "on" the kind, and issues routed to other agents or models keep dispatching. To confirm, list the entries with `usage_limit` as the reason:

    ```bash
    curl -s localhost:7678/api/v1/state | jq '.held[] | select(.hold.reason == "usage_limit") | {issue_identifier, agent_kind: .hold.agent_kind, resets_at: .hold.resets_at}'
    ```

    The issue whose session the provider refused is not in that list; it waits in the retry queue. Nothing in `WORKFLOW.md` lifts the hold. Wait for `resets_at`, or route the issues to another agent kind with a [dispatch rule](/guides/configure-dispatch-rules/). How the wait works is in [wait for a provider usage limit](/guides/configure-retry-behavior/#wait-for-a-provider-usage-limit); the fields are in the [hold object](/reference/http-api/#hold-object).

13. **Sortie could not read the comments since a park.** After a person releases a parked issue, Sortie reads the issue's comments before it starts the next run, whether or not `comment_feed` is enabled. When that read fails, **Not dispatched** reads "Waiting to read the comments since the park", `hold.reason` is `park_comments_unread`, and the log carries `park release comment read failed, holding issue`. A failed read of the record of the comments Sortie itself posted holds the issue the same way and logs `park release posted-comment record read failed, holding issue`. The issue is no longer parked. The next poll reads again and dispatches the issue once the read succeeds. With the feed on, the run's first turn reuses that read instead of making its own, and the comments it receives are the ones the agent has not seen yet. A read that keeps failing points at the tracker connection; see [Tracker returns 401 or 403](#tracker-returns-401-or-403).

## Sortie won't start at all

```
dispatch preflight failed: tracker.kind is required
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
