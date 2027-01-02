---
title: "Agent Communication"
description: "Why Sortie splits agent communication into two channels: MCP tool calls for data and .sortie/status files for control signals. Rationale and trade-offs."
author: Sortie AI
date: 2026-04-03
weight: 50
---
Sortie gives agents two ways to talk back to the orchestrator during a session. Not one. Two. They look redundant until you understand what each one does and why neither can do the other's job.

The first channel is **MCP tool calls**: a request-response protocol where the agent asks for data and gets a structured answer back. "What comments are on this issue?" is a tool call. "What's my remaining turn budget?" is a tool call. The agent needs the response to continue working. This is the data plane.

The second channel is the **`.sortie/status` file**: a one-line file the agent writes to disk to advise the orchestrator about task feasibility. "I'm blocked, stop retrying me" is a status file. The agent doesn't need a response. It's sending a signal, not asking a question. This is the control plane.

These two channels are independent. They use different transports, operate at different times, serve different purposes, and fail in different ways. The rest of this document explains why that independence is the point.

There is also a third path, aimed elsewhere: the **`notify_operator` tool** sends a real-time notification to a human operator through channels the operator configured, such as a Slack webhook. It is a tool call by transport, but its audience is a person, not the orchestrator. The two channels to the orchestrator are still two; this one leaves the loop entirely. The same `notifications` list also carries messages that come from Sortie itself, such as a failed session, but those are not the agent talking.

All of this is the agent talking to Sortie or to a person. People talk to the agent too, by commenting on the issue, and that direction has its own path: Sortie reads the comments and puts the ones the agent has not been given into its next prompt. [Comments reach the agent in its prompt](#comments-reach-the-agent-in-its-prompt) explains how that path relates to the `tracker_api` tool.

## Both channels in one session

Imagine Sortie dispatches an agent to work on PROJ-42, a bug fix. The agent calls `tracker_api` to read the discussion on the issue, an MCP tool call that travels to the `sortie mcp-server` process, hits the tracker adapter, and returns JSON. The agent finds a comment: "Blocked on API key from the infra team. Don't start until we have credentials."

The agent can't proceed. It writes one word to `.sortie/status`:

```
blocked
```

The turn completes. Sortie reads the file, sees `blocked`, and stops scheduling retries for PROJ-42. The issue sits, marked with a label, until a human resolves the dependency.

The agent can also say why. Lines after the first one in the file are a stop statement, and Sortie can publish it with the stop: in a comment on the issue, in Slack, or to a webhook, depending on which events the operator routed where. A bare `blocked` tells the orchestrator what to do. The statement tells the person who finds the parked issue what they need to do.

The first action was data access: the agent needed information to decide. The second was a control signal: the agent communicated a decision. Data flowed through MCP. The signal flowed through the filesystem. Different transports, different times, different purposes.

## Why not one channel?

The obvious design question: why not make `blocked` a tool call? The agent already has an MCP connection. Add a `set_status` tool, let it call `set_status("blocked")`, and eliminate the file entirely. One protocol, one transport, one thing to learn.

The answer is the agent-agnostic principle. Sortie supports any coding agent: Claude Code, GitHub Copilot, future runtimes, or a shell script that runs `grep` and `sed`. MCP tool calls require the agent runtime to have an MCP client. Shell scripts don't. Narrow-purpose agents may skip MCP entirely. An agent whose MCP server crashes mid-session loses tool access for the rest of the turn.

The control signal, "I'm blocked, stop retrying me," is too important to gate behind MCP support. Any process that can write a file in the workspace on Sortie's disk can send it:

```bash
mkdir -p .sortie && echo "blocked" > .sortie/status
```

No SDK, no protocol stack, no runtime dependency. If an agent can't do MCP, it doesn't get `tracker_api`, and that's fine. It can still write code, still signal when it's stuck. Graceful degradation, not all-or-nothing.

The [agent-to-orchestrator protocol specification](https://github.com/sortie-ai/sortie/blob/main/docs/agent-to-orchestrator-protocol.md) evaluated six alternative signaling mechanisms: tracker-mediated writes, MCP sidecar calls, A2A protocol messages, Unix sockets, environment variables, and exit codes. File-based signaling was the only approach that satisfied all six design requirements simultaneously: agent-agnostic, fail-safe, advisory, zero-dependency, forward-compatible, and inspectable.

## Data plane: MCP tool calls

Tools let the agent ask a question and wait for the answer: it reads the issue's comments before it writes code, or checks its remaining turns before a large refactor. Sortie offers them through one MCP server, `sortie mcp-server`, because runtimes such as Claude Code and Copilot CLI already speak MCP. Which tools it offers [depends on your configuration](/concepts/agent-tools/#built-in-tools-by-tier): `tracker_api` needs a tracker project, for example.

### Where the tool server runs

The server uses the tracker credential, the workflow file, and the database, so it runs on the orchestrator host even when the agent does not.

On a local launch, the agent runtime starts the server as a child process and talks to it over a stdio pipe, which needs no port, URL, or firewall rule. Its settings come from `.sortie/mcp.json` in the workspace, and they include a tracker credential if Sortie holds it in a `SORTIE_*` variable. An Agent Client Protocol runtime that accepts HTTP tool servers is the exception: Sortie starts the server, and the runtime connects over a loopback port.

For an agent on an SSH worker host, Sortie starts the server too. The SSH connection that launches the agent carries a tunnel back to it: the agent connects to its own `127.0.0.1` and presents a token made for the session. The worker host gets this URL and token instead of the tracker credential, and both stop working when the session ends. The token stays off the `ssh` command line, where other users of the orchestrator host could read it.

The agent kind's own credential variables, those you name in `worker.ssh_pass_env`, and the URL and headers of an HTTP server from `mcp_config`, do reach the worker host. See [delivery by agent kind](/reference/agent-extensions/#delivery-by-agent-kind) and [delivery over SSH](/reference/agent-extensions/#delivery-over-ssh).

### When a session has no tools

A session can run without Sortie's tools. The `mock` kind has none. A worker host's `sshd` can refuse the tunnel, a remote runtime can accept no HTTP servers, or a runtime can fail to connect. Kiro CLI did the last when tested with an API key, but [not under a stored device login](/reference/agent-client-protocol-kiro/#which-login-delivers-sorties-tools).

When Sortie finds its server out of reach, it logs a [warning with the reason](/reference/agent-extensions/#when-a-session-runs-without-the-tools), and the session goes on. Over SSH, an `mcp_config` server that runs as a local program is left out as well. The HTTP ones still go through, unless the runtime accepts none or Sortie's own server did not start.

The first prompt of a run describes Sortie's tools. Sortie leaves the description out when it knows beforehand that the session has none. It does not always know:

- Codex over SSH, and Agent Client Protocol runtimes served over HTTP, get `agent.read_timeout_ms` at session start to connect. If they do not, Sortie leaves the description out. Claude Code over SSH connects during its first turn, so Sortie misses a failure until that turn completes.
- On a local stdio launch, Sortie does not learn whether the runtime connected.
- A runtime can connect and then refuse a call under its own approval policy. On the Agent Client Protocol, Sortie logs a warning about a refused permission request, but the description has already gone out.

Your own template is sent as written, so word an instruction to call `tracker_api` as a condition.

### When the server crashes

Tool calls then fail, and Sortie does not restart the server, but the crash alone does not fail the turn. Sortie logs the crash if it started the server itself, and does not notice it otherwise. If the agent then fails too, the usual retry rules apply.

## Comments reach the agent in its prompt

The agent can pull comments with `tracker_api`, but only if it thinks to ask. A person who writes "stop, use the v2 endpoint" on the issue cannot tell whether it will look.

So Sortie also pushes. At the start of every turn, self-review turns included, it reads the issue's comments and puts into the prompt the ones this conversation has not been given. Only authors in scope count, by default [members of the project](/reference/workflow-config/#who-counts-as-a-member): on GitHub, GitLab, and Gitea, people with write access. The feed is on unless you [turn it off](/reference/workflow-config/#comment_feed), and your template needs no change: Sortie appends the comments when the template does not place them. [Steer a running agent with issue comments](/guides/steer-agents-with-issue-comments/) shows it in use.

The push spares the agent a call it could forget to make, and it reaches an agent without an MCP client too. The pull remains for the full thread, for rereading, and for other tracker data. Sortie tracks only its own deliveries, so a comment the agent already pulled still arrives in the prompt.

### Why at prompt boundaries

A prompt is the one input that every agent kind accepts from Sortie. Sortie has no way to add text to a running turn that works for all of them, so a comment written mid-turn waits for the next prompt.

That can take longer than the turn under way. After the last turn of a run, a comment waits for the issue's next run, and it does not start one. In self-review, verification commands can run first. If Sortie cannot read the comments or check an author's access, the comment waits for a later turn or run.

### Why once per conversation

Repeating comments would grow every prompt by the whole thread. Sortie therefore records which comment, with which text, it gave to which conversation, and does not send it there again, even after a restart. A comment counts as given when the turn starts, even if that turn fails. A run that resumes the agent's earlier session continues the same conversation.

An edited comment is sent again in full, marked as replacing the earlier version, because the agent still holds the old text. Changes to line endings or surrounding white space do not count, and on Jira an edit to an older comment [can go unseen](/reference/workflow-config/#cost).

A deletion is not reported, because the agent cannot unlearn what it read. To withdraw an instruction, edit the comment or write a new one.

### Why a new session receives earlier comments again

A new session starts with no memory, so what earlier sessions were told is gone for the agent. Sortie gives it those comments again, with their current text, if their authors are still in scope. They form a group of their own, which comes first in the block that Sortie appends. Its heading says that an earlier session was given them, not that it acted on them.

This is why old comments can return after a retry: a run whose turn failed is retried in a new session. A session is also new when the runtime no longer has the old one, cannot continue sessions, or does not confirm in time.

### Why Sortie leaves its own comments out

Sortie posts comments to the tracker, such as the stop comment of a parked issue. Sortie records the identifier of each comment it posts and does not feed those back, unless it failed to store the identifier. Matching on author or text would also drop a person's comment that quotes one. A comment the agent posts with its own tracker tool is a different case: Sortie did not write it and cannot tell it from a person's comment when both come from the same account, so it is delivered like any other.

### Who is allowed to steer

A delivered comment becomes part of a prompt for an agent that holds the operator's credentials, so the feed does not accept text from everyone by default. On a public project any account can comment. [Security model](/concepts/security/) explains the trust boundary a comment crosses and why the default delivers only [members of the project](/reference/workflow-config/#who-counts-as-a-member).

A comment can also fail to arrive for a mundane reason: the tracker read failed, so the turn went out without comments and the next turn reads again. The feed never fails a turn.

## Control plane: the `.sortie/status` file

The agent ends its own work by writing `.sortie/status` in its workspace. The first line holds one lowercase value, and the lines after it can give a reason:

- `blocked`: the agent cannot continue without a person.
- `needs-human-review`: the work is finished, and a person should look at it.
- `no-change-needed`: the requested outcome already held, and the agent changed nothing.

Sortie reads the file after each coding turn (a turn outside self-review) that succeeds, once the turn has ended. After one of these values, no further coding turn starts. A coding turn that fails, times out, or is cancelled ends the run without a read.

**Over SSH, the signal arrives only if both hosts share the workspace directory.** The agent writes the file on the worker host, Sortie reads it on its own disk, and nothing copies it. Without a shared directory at the same path, the signal is lost, and the log does not say so: the run goes on, and the issue can be handed over as finished. The SSH guide lists [what else Sortie cannot see](/guides/scale-agents-with-ssh/#what-sortie-cannot-see-on-a-worker-host).

### A blocked issue is parked

After `blocked`, Sortie skips self-review, schedules no retry, and parks the issue: it holds the issue out of dispatch and labels it in the tracker. The label is `needs-human`, unless `reactions.review_comments.escalation_label` names another. The park also holds back fix runs for failing checks, review comments, and merge conflicts on the issue's pull request. It does not stop label commands or the merge of a ready pull request.

Sortie also parks an issue without a signal, for example when a run [was declined, asked for input, or ended with an unreadable outcome](/reference/state-machine/#runs-that-wait-for-a-person). A fix run that ends in one of these three ways parks nothing.

A session started by a [label command](/reference/label-commands/) drives no issue state, so `blocked` releases the issue there instead of parking it, and self-review does not run.

### How a park ends

A person ends a park by moving the issue to another state, or by removing the label after Sortie has seen it there. A label removed earlier can come back; `label_applied` in the HTTP API's [`parked` list](/reference/http-api/#parked-entries) shows whether Sortie has seen it. Both ways work even if a `tracker.query_filter` hides labeled issues, because Sortie then reads the parked issue directly. After a move, another run follows only if the new state is active.

Sortie can also end a park itself, when a run that is due for a handoff finishes with observable work and `tracker.handoff_evidence` is not `off`. That is an exception, because no ordinary run starts while the park holds. [How a park ends](/reference/state-machine/#how-a-park-ends) has the full rules.

The person's answer is an ordinary comment on the issue. Sortie reads the comments before the next run and holds the issue for a later poll if that fails. With the [comment feed](#comments-reach-the-agent-in-its-prompt) on, the first prompt carries the answer even if the template never mentions comments, as long as its author is in scope.

A template can show more through the [`park` variable](/reference/workflow-config/#park), such as the agent's own statement. The stop comment that Sortie recorded as [its own](#why-sortie-leaves-its-own-comments-out) is not among the comments, so the agent does not read that statement twice. [Hand the agent a person's answer after a park](/guides/write-prompt-template/#hand-the-agent-a-persons-answer-after-a-park) has an example. After a park that observed work ended, `park` is not set.

The next run resumes the agent's session if the runtime still has it, the agent kind and template are unchanged, and the parked run ended normally and was not a fix run. Otherwise, for example when an SSH run starts on another host, it starts a new session, which [gets the earlier comments too](#why-a-new-session-receives-earlier-comments-again).

### Finished work is checked, then handed over

With the other values, the agent says that it is done. [Self-review](/guides/configure-self-review/) runs first, if it is enabled and the issue is still active. Sortie reads the file after its turns too, but only `blocked` has an effect there: it ends the phase and parks the issue.

After `needs-human-review`, Sortie moves an issue that is still active to `tracker.handoff_state`, where the team finds it waiting for review. Without that setting, Sortie leaves the issue in its active state, so another run can pick it up. If Sortie finds [no evidence of work](/reference/state-machine/#handoff-evidence), it withholds the move and retries with backoff. After `agent.max_consecutive_absences` such runs in a row, it parks the issue. The move can also wait for the [pull request's checks](/reference/reactions/#handoff-hold), and in a [stage chain](/concepts/stage-chains/) with a stage left, the issue goes there instead.

`no-change-needed` is a claim that self-review can reject. It stands only if the first review iteration passes and no verification command fails; otherwise Sortie drops it and treats the run [like one without a signal](#when-there-is-no-usable-value), which can still be handed over. With self-review off, the claim stands unchecked. It needs no evidence of work, but the other conditions for a move apply, `tracker.handoff_state` included. The issue goes to `tracker.no_change_state`, if set, so that a run without a pull request or a diff need not ask a reviewer to look at nothing.

### When there is no usable value

With a missing or empty file, the remaining turns run, and then self-review, if it is enabled. When the run ends normally, Sortie moves the issue to `tracker.handoff_state` under the same conditions as after `needs-human-review`. Without that setting, it starts another run for an issue that is still active.

The same holds for an unknown value, an unreadable file, or a symbolic link in its place, each with a warning in the log. So a misspelled `blocked` is lost, and the issue can reach a reviewer as finished work.

### How long a signal lasts

After a coding turn, the signal stays on disk even when Sortie has acted on it, and `cat .sortie/status` in the workspace shows it. Self-review removes it on entry, and deletes each value it finds after its own turns, so the file can also be gone.

Sortie also deletes the file before each dispatch, so that an old signal does not end a new run. If that deletion fails, Sortie logs it, and the old value can still take effect. If Sortie restarts before it has read a signal, the next dispatch deletes that signal unread. On a worker host that does not share the directory, an old file stays.

A hook can write the file too. `before_run` runs after the deletion, so its value takes effect after the first successful turn. A value from `after_run` has no effect on that run, because the last read is over, and the next dispatch deletes it. [Cleanup and protection](/reference/agent-extensions/#cleanup-and-protection) has the details.

### What the signal cannot do

`blocked` parks the issue with no further check, but the file cannot start work or name a tracker state: the possible states come from your configuration. A faulty agent that writes `blocked` in every workspace stops its issues, and each waits under the label. Fix the agent before you end the parks.

## Agent to operator: notify_operator

The two channels above terminate at the orchestrator. The `notify_operator` tool is different: it rides the data plane's transport, an MCP tool call into the `sortie mcp-server` process, but the destination is outside the orchestration loop. The sidecar posts the notification to channels the operator configured in WORKFLOW.md, such as a Slack incoming webhook or a generic HTTP endpoint. The audience is a human.

Orchestration does not react. A notification suppresses no retry, performs no tracker transition, releases no claim. Sortie treats it as what it is: a message to a person who may act on it.

The agent supplies the content and never chooses where it goes: the operator's configuration decides which destinations receive agent messages, and none of them is the tracker issue. The tool exists only when at least one notifications entry receives agent messages; otherwise it is not registered and the agent never sees it.

Because it shares the MCP transport, it shares the data plane's failure mode: a crashed tool server takes notifications down with the tools. An agent that is blocked should therefore do both, in this order: call `notify_operator` so a human hears about it now, then write `.sortie/status` so the retries actually stop. The file survives an MCP crash, and it is the only signal the orchestrator acts on.

See the [agent extensions reference](/reference/agent-extensions/) for the tool schema and delivery behavior, and [how to route Sortie's events](/guides/route-notifications/) for choosing what each destination receives.

## Defense in depth

The independence of these two channels is a safety property, not an accident of implementation.

If the MCP server crashes, the agent loses tool access: no more `tracker_api` queries, no more `sortie_status` checks. But the agent can still write `.sortie/status` to disk. The control signal survives data plane failure.

If the workspace filesystem is read-only or the disk is full, the agent can't write `.sortie/status`. But MCP tool calls can still work, because they travel over a stdio pipe or an HTTP connection, not through the filesystem. Data access survives control plane failure.

Neither channel is a single point of failure for the other. This mirrors the separation in the architecture between the tool subsystem and the agent-authored workspace files. The boundary is deliberate and enforced: tool calls cannot write to `.sortie/status`, and the file protocol cannot trigger tool execution. No crosstalk, no shared failure modes.

How does this compare to other systems? Symphony, OpenAI's orchestrator for Codex, uses the Codex app-server's bidirectional JSON-RPC protocol for both data access (`linear_graphql` tool) and control flow (tracker state transitions via tool calls). Everything goes through one pipe. This works because Symphony controls both ends of the protocol: it built the agent runtime and the orchestrator, so it can guarantee the pipe is always available.

Sortie can't take this approach. It doesn't control the agent runtime. It doesn't control the protocol. An agent-agnostic orchestrator can't route critical control signals through a channel that depends on the agent's protocol implementation.

## When to use which

If you're writing workflow prompts or building a custom agent, the decision framework is straightforward:

| You want to... | Use | Why |
|---|---|---|
| Query tracker data | `tracker_api` tool | You need a structured response to act on |
| Learn what people commented since the agent last looked | Nothing to call: Sortie puts the comments in the prompt | The [comment feed](/reference/workflow-config/#comment_feed) pushes them at each turn, with no template change |
| Check remaining turn budget | `sortie_status` tool | You need the data during the turn to plan work |
| Review prior run outcomes | `workspace_history` tool | You need history to avoid repeating mistakes |
| Escalate a decision to a human mid-session | `notify_operator` tool | The human needs to know now; the orchestrator does not act on it |
| Report progress on a long task | `notify_operator` tool | Fire-and-forget to a configured channel |
| Signal "I'm blocked" | `.sortie/status` file | Parks the issue with a label; one-way advisory, survives MCP failure. Lines after the value can say why |
| Signal "ready for review" | `.sortie/status` file | Same file, but runs self-review first, then triggers [handoff transition](/reference/agent-extensions/) when configured, or moves the issue to the next [stage](/concepts/stage-chains/) when its rule has one |
| Signal "nothing needed changing" | `.sortie/status` file | Same file, runs self-review first (which can retract the claim), then targets `tracker.no_change_state` where configured instead of the ordinary handoff state, or moves the issue to the next stage like "ready for review" |

The rule of thumb: if the agent needs a response, use a tool. If the agent is sending a signal about its own state, use the file. If a human needs to know, use `notify_operator`.

Both channels exist because the design optimizes for resilience over simplicity. Two channels means two things to learn. That's a real cost. It's worth paying because the alternative is a single channel where a crashed MCP server means the agent can't say "I'm stuck," or where a full disk means the agent can't query its tracker. Independent failure modes keep the system functional when pieces break. And in a system that runs autonomous agents on production codebases, pieces will break.

## Further reading

- [Agent extensions reference](/reference/agent-extensions/) for tool schemas, file protocol values, and response formats
- [Use agent tools in prompts](/guides/use-agent-tools-in-prompts/) for practical prompt template patterns
- [Steer a running agent with issue comments](/guides/steer-agents-with-issue-comments/) for talking to the agent through the issue
- [Orchestration](/concepts/orchestration/) for retry strategies and reconciliation
- [Security model](/concepts/security/) for trust boundaries and prompt injection
- [Architecture overview](/concepts/architecture/) for the adapter-agnostic design principle
- [A2O protocol specification](https://github.com/sortie-ai/sortie/blob/main/docs/agent-to-orchestrator-protocol.md) for the full normative spec including design rationale and alternatives analysis
- [ADR-0009: MCP stdio sidecar](https://github.com/sortie-ai/sortie/blob/main/docs/decisions/0009-mcp-stdio-sidecar-for-tool-execution.md) for the execution channel design decision
