---
title: How to Scale Agents with SSH
linkTitle: "Scale Agents with SSH"
description: "Distribute autonomous coding agent sessions across remote build machines using SSH. Configure host pools, update hooks, and monitor utilization."
author: Sortie AI
date: 2026-03-26
weight: 140
url: /guides/scale-agents-with-ssh/
---
Distribute agent sessions across a pool of remote build machines so your orchestrator host stops being the bottleneck.

## Prerequisites

- A working Sortie setup (the [quick start](/getting-started/quick-start/) covers this)
- SSH key-based access from the orchestrator host to each build machine (no password prompts)
- The agent binary (e.g., `claude`, `copilot`, or `codex`) installed and on `PATH` on every remote host
- The standard `sleep` utility on every remote host, which the remote shell uses to notice that the SSH connection has ended and stop the agent
- A `workspace.root` path that the SSH user can create on every remote host, because agents there work in the same path as on the Sortie machine
- The standard `dd` utility on every remote host, which Sortie uses to deliver environment variables (see [give the remote agent its credentials](#give-the-remote-agent-its-credentials))
- Remote port forwarding allowed by every remote host's `sshd`, if agents there should use Sortie's tools (see [let remote agents use Sortie's tools](#let-remote-agents-use-sorties-tools))
- `~/.ssh/config` entries or DNS for your build hosts (recommended but not required)

> [!NOTE]
> Remote build hosts must run a POSIX operating system (Linux, macOS). The orchestrator can run on any platform including Windows, but the remote command execution assumes a POSIX shell on the target host.

Verify connectivity before touching any Sortie config:

```bash
ssh build01.internal "which claude && command -v dd && command -v sleep && echo ok"
```

Expected output:

```
/usr/local/bin/claude
/usr/bin/dd
/usr/bin/sleep
ok
```

If that fails, fix your SSH setup first. Sortie delegates to the system `ssh` binary and inherits your full SSH configuration: `ProxyJump` bastions, FIDO2 keys, agent forwarding all work without Sortie-specific config. The one exception is connection sharing: Sortie turns it off for its own connections, so `ControlMaster` and `ControlPersist` in your `ssh_config` have no effect on them.

## Add the worker extension

Open your `WORKFLOW.md` and add a [`worker`](/reference/workflow-config/#worker) block to the YAML front matter. List your SSH hosts and set a per-host concurrency cap:

```yaml
# WORKFLOW.md (front matter excerpt)
worker:
  ssh_hosts:
    - "build01.internal"
    - "build02.internal"
  max_concurrent_agents_per_host: 2
```

This tells Sortie to run agents on `build01` and `build02` instead of locally. Each host accepts up to 2 concurrent sessions, giving you 4 total agent slots across the pool. Sortie picks the least-loaded host for each new dispatch.

If you also have `agent.max_concurrent_agents` set, total concurrency is the lower of the two limits. With `max_concurrent_agents: 3` and two hosts at 2 each, you get 3 concurrent agents. The global cap wins.

## Give the remote agent its credentials

`ssh` does not hand your shell's environment to the remote host, so an agent there starts with whatever that host holds. For the credential its own runtime reads, you need no configuration: every agent kind declares its credential variable names, and Sortie sends those from its own environment on each remote launch.

A `claude-code` pool picks up the orchestrator's `ANTHROPIC_API_KEY`. An `agent-client-protocol` pool declares none, Copilot CLI's included, so its runtime reads the credential or login the remote host already holds, or a variable you name below. The [environment reference](/reference/environment/#variables-carried-to-a-remote-agent) has the full per-kind list.

Anything else is opt-in. Name it under `ssh_pass_env`:

```yaml
# WORKFLOW.md (front matter excerpt)
worker:
  ssh_hosts:
    - "build01.internal"
    - "build02.internal"
  max_concurrent_agents_per_host: 2
  ssh_pass_env:
    - SENTRY_AUTH_TOKEN
    - NPM_TOKEN
```

The list takes variable *names*, never values. Write `- $NPM_TOKEN` and the reference resolves while the workflow file is being read, so the entry reaches Sortie holding a token where a name should be; Sortie drops such an entry and warns with its position, never its contents. A name whose value is unset, empty, or only whitespace is skipped, which Sortie says out loud at startup:

```
level=WARN msg="ssh_pass_env variable is not set or empty in the orchestrator environment" variable=NPM_TOKEN
```

Values reach the host on the SSH connection's standard input, never on a command line, so nothing you carry shows up in `ps` on the orchestrator or on the build host.

### Keep a host's own login

A carried variable overrides whatever the remote host already holds for that name. That is what you want for a credential you manage centrally, and the opposite of what you want when the hosts sign themselves in.

The case that catches people runs like this. Sortie's environment holds an `ANTHROPIC_API_KEY`, and `claude-code` declares `ANTHROPIC_API_KEY` as one of its credential names. Now every remote Claude Code session authenticates with that key instead of the subscription login sitting on the build host. Name it under `ssh_disallow_pass_env`:

```yaml
# WORKFLOW.md (front matter excerpt)
worker:
  ssh_hosts:
    - "build01.internal"
    - "build02.internal"
  ssh_disallow_pass_env:
    - ANTHROPIC_API_KEY
```

Sortie now sends nothing of its own for that name and the host's login stands. `ssh_disallow_pass_env` outranks `ssh_pass_env`, so a name in both lists is not sent either.

This covers what Sortie sends, not what your SSH client sends. A variable listed under `SendEnv` in your `ssh_config` that the server accepts under `AcceptEnv` is forwarded by `ssh` straight out of Sortie's environment, and no Sortie setting suppresses it. Drop the `SendEnv` entry when a variable must not reach the host.

### Verify

Restart Sortie and read the startup block. A name you listed that Sortie cannot supply is reported there, before any dispatch. Then dispatch one issue and watch the session reach its first turn: an agent that authenticates is an agent whose credential arrived. A credential that did not arrive shows up as an auth failure from the runtime itself, re-emitted in Sortie's log under `agent stderr`.

If the launch fails before the agent runs at all, with this line, the host is missing `dd`:

```
level=WARN msg="agent stderr" line="sortie: dd is required on the remote host to receive environment variables"
```

Sortie needs `dd` on the host for any launch that carries a variable, which includes every remote launch of OpenCode whatever your configuration says. It ships with coreutils and busybox, so most images have it; distroless and scratch-based images often do not. Install it and the retry succeeds.

## Let remote agents use Sortie's tools

An agent on a worker host calls `tracker_api`, `sortie_status`, `workspace_history`, `cost_budget`, and `notify_operator` the same way a local one does. Sortie keeps the tool server on the orchestrator host and gives each remote launch a reverse SSH forward back to it, so the tracker credential stays on the orchestrator host unless you send it yourself, for example by naming its variable in `worker.ssh_pass_env`. This works for every agent kind except `mock`, and for an `agent-client-protocol` runtime that accepts HTTP MCP servers. The host only has to allow the forward.

1. Check that the host's `sshd` allows remote forwarding for the SSH user. With OpenSSH, `AllowTcpForwarding` must be `yes` or `remote`:

    ```bash
    ssh build01.internal "sudo sshd -T | grep -i allowtcpforwarding"
    ```

    If a key in `authorized_keys` carries the `restrict` option, add `port-forwarding` beside it.

2. Request a forward by hand. This uses the same `-R` form as Sortie, but `ExitOnForwardFailure=yes` so that a refusal shows up in the exit code; Sortie's own launch sets `no` and carries on without the tools:

    ```bash
    ssh -o LogLevel=INFO -o ExitOnForwardFailure=yes -R 127.0.0.1:0:127.0.0.1:9 build01.internal true
    ```

    A host that allows the forward prints a line like `Allocated port 41873 for remote forward to 127.0.0.1:9` and exits `0`. A host that refuses prints `Warning: remote port forwarding failed for listen port 0` and exits non-zero. Fix the `sshd` or key setting from step 1 until the first output appears.

3. Dispatch an issue to a worker host and read the log. A session that reached the tools logs one line:

    ```
    level=INFO msg="delivered tool server to session" component=tool-relay
    ```

If the host refuses the forward, the session still runs. It has no Sortie tools, Sortie leaves the tool advertisement out of the prompt, and the log says why:

```
level=WARN msg="declared tool server gap for session" component=tool-relay reason=forward_refused
```

The session also emits a notification, `this session started with a declared capability gap in: tool servers`. The other `reason` values and what each means are in [when a session runs without the tools](/reference/agent-extensions/#when-a-session-runs-without-the-tools).

### Servers from `mcp_config`

Over SSH, Sortie delivers the HTTP servers from your `mcp_config` file and leaves out the ones that start a local program (stdio), because the program would have to run on the worker host. Sortie logs each omission:

```
level=WARN msg="withheld tool servers from remote session" servers=[github]
```

To keep such a server on remote sessions, run it as an HTTP service the worker host can reach and point `mcp_config` at its URL.

## Update hooks for remote execution

Sortie runs the agent over SSH, but hooks still run on the Sortie machine. Each hook gets the issue's host in `SORTIE_SSH_HOST`, and has to prepare and clean up the workspace there:

```yaml
# WORKFLOW.md (front matter excerpt)
hooks:
  before_run: |
    set -e
    branch="sortie/$SORTIE_ISSUE_IDENTIFIER"
    if [ -n "$SORTIE_SSH_HOST" ]; then
      ssh "$SORTIE_SSH_HOST" "mkdir -p \"$SORTIE_WORKSPACE\" && cd \"$SORTIE_WORKSPACE\" &&
        { test -d .git || git clone git@github.com:acme/backend.git .; } &&
        git fetch origin &&
        { git checkout $branch 2>/dev/null || git checkout -b $branch origin/main; } &&
        { ! git rev-parse --verify --quiet refs/remotes/origin/$branch >/dev/null ||
          git merge --ff-only origin/$branch; }"
    else
      test -d .git || git clone git@github.com:acme/backend.git .
      git fetch origin
      git checkout "$branch" 2>/dev/null || git checkout -b "$branch" origin/main
      if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
        git merge --ff-only "origin/$branch"
      fi
    fi
  after_run: |
    save='git add -A && { git diff --cached --quiet || git commit -m "sortie: automated changes"; } && git push origin HEAD'
    if [ -n "$SORTIE_SSH_HOST" ]; then
      ssh "$SORTIE_SSH_HOST" "cd \"$SORTIE_WORKSPACE\" && $save"
    else
      sh -c "$save"
    fi
  before_remove: |
    if [ -n "$SORTIE_SSH_HOST" ]; then
      ssh "$SORTIE_SSH_HOST" "rm -rf \"$SORTIE_WORKSPACE\""
    fi
  timeout_ms: 120000
```

The clone sits in `before_run` because a later session of the same issue can run on another host, where `after_create` does not run again. The `git merge --ff-only` brings in what a session on another host pushed, so a host that worked on the issue earlier does not continue from an old copy of the branch. Without `ssh_hosts`, `SORTIE_SSH_HOST` is absent and the `else` branches run, so one `WORKFLOW.md` works locally and remotely.

### What Sortie cannot see on a worker host

Sortie reads the workspace on its own disk and copies nothing back from the worker host. If the hosts do not share the workspace directory at the same path, these features are affected:

| Feature | What happens | What to do |
|---|---|---|
| Stop signal in [`.sortie/status`](/reference/agent-extensions/#sortiestatus-file-protocol) | It is lost, and the log does not say so. After `blocked`, the run goes on, and the issue can be handed over as finished. | Share the directory. No hook can bring the signal back in time. |
| [Pull request reactions](/guides/setup-pr-reactions/), label commands, and [waiting for checks](/guides/wait-for-ci-before-review/) | Sortie finds no pull request, so none of them starts. | Write `.sortie/scm.json` with the hook shown after this table. |
| [Evidence of work](/reference/state-machine/#handoff-evidence) | Sortie cannot see the agent's changes. It withholds the handoff with `tracker.handoff_evidence: strict`, or when the workspace on its own disk is a Git clone that did not change. | The same hook: the file counts as evidence, in later runs too. |
| [Self-review](/guides/configure-self-review/) | The diff and the verification commands miss the agent's changes, and its verdict is not found. | Turn self-review off, or share the directory. |

Without a shared directory, an agent can still stop its run if it has the `tracker_api` tool. Tell it in your prompt template to move the issue to a state outside `tracker.active_states`. Sortie then ends the run after that turn, but does not park the issue.

For the pull request features, replace the `after_run` hook with this one. It pushes the branch from the host where the agent worked. Then it opens the pull request and writes `.sortie/scm.json` on the Sortie machine, which needs `gh`:

```yaml
# WORKFLOW.md (front matter excerpt)
hooks:
  after_run: |
    set -e
    branch="sortie/$SORTIE_ISSUE_IDENTIFIER"
    save='git add -A && { git diff --cached --quiet || git commit -qm "sortie: automated changes" >&2; } &&
      if [ "$(git rev-list --count origin/main..HEAD)" -gt 0 ]; then
        git push origin HEAD >&2 && git rev-parse HEAD
      fi'
    if [ -n "$SORTIE_SSH_HOST" ]; then
      sha=$(ssh "$SORTIE_SSH_HOST" "cd \"$SORTIE_WORKSPACE\" && $save")
    else
      sha=$(sh -c "$save")
    fi
    [ -n "$sha" ] || exit 0

    export GH_TOKEN="$SORTIE_GITHUB_TOKEN"   # hooks do not inherit GH_TOKEN
    url=$(gh pr create --repo acme/backend --head "$branch" --base main \
      --title "$branch" --body "Automated PR for $SORTIE_ISSUE_IDENTIFIER" ||
      gh pr view "$branch" --repo acme/backend --json url -q .url)
    mkdir -p .sortie
    printf '{"branch":"%s","sha":"%s","pushed_at":"%s","pr_number":%s,"owner":"acme","repo":"backend"}\n' \
      "$branch" "$sha" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "${url##*/}" > .sortie/scm.json
```

If the push fails, or the pull request can be neither created nor found, the hook fails without writing the file, and Sortie logs `after_run hook failed`.

## Start Sortie and verify

Before you start, check which host each waiting issue would get. A dry run starts no agent:

```bash
sortie --dry-run ./WORKFLOW.md
```

```
level=INFO msg="dry-run: candidate" issue_id=42 issue_identifier=PROJ-42 ... would_dispatch=true ... ssh_host=build01.internal
```

A line with `would_dispatch=false skip_reason=ssh_hosts_at_capacity` is an issue that has to wait for a free slot. Lines come in the order the issues would start; to change it, see [choose which issues start first](/guides/choose-which-issues-start-first/). If no line carries `ssh_host`, Sortie does not see your `worker` block. Then start Sortie:

```bash
sortie ./WORKFLOW.md
```

On a new installation, [create the administrator](/guides/set-up-sign-in/) before you open the dashboard or call the API. This warning at startup means `ssh_hosts` is missing or wrongly nested:

```
level=WARN msg="max_concurrent_agents_per_host has no effect without worker.ssh_hosts"
```

## Monitor host utilization

The dashboard's session page names the host of each session. When every host is full, the dashboard lists the waiting issues under **Not dispatched** as "No free SSH host".

To read the same from the API, use a token with the role `viewer`, saved in the file `sortie-token`. See [create a token](/guides/create-api-tokens/#create-a-token). List the host of each running session:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
    curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
    jq -c '.error // (.running[] | {issue_identifier, ssh_host})'
```

```json
{"issue_identifier":"PROJ-42","ssh_host":"build01.internal"}
{"issue_identifier":"PROJ-43","ssh_host":"build02.internal"}
```

List the issues that wait for a host:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
    curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state |
    jq -r '.error // (.held[] | select(.hold.reason == "ssh_hosts_full") | .issue_identifier)'
```

[Prometheus metrics](/guides/monitor-with-prometheus/) include a gauge per host, to alert on full hosts or to size `max_concurrent_agents_per_host`:

```
sortie_ssh_host_usage{host="build01.internal"} 2
sortie_ssh_host_usage{host="build02.internal"} 1
```

## Configure SSH host key checking

Sortie uses `StrictHostKeyChecking=accept-new` by default: the first connection to a new host accepts its key on trust, and subsequent connections reject key changes. This works for most setups, but your environment may need a different policy.

Add `ssh_strict_host_key_checking` to the `worker` block:

```yaml
worker:
  ssh_hosts:
    - "build01.internal"
    - "build02.internal"
  max_concurrent_agents_per_host: 2
  ssh_strict_host_key_checking: "yes"
```

### If you manage `known_hosts` externally

Production environments where host keys are baked into VM images or distributed through configuration management (Ansible, Puppet, Chef) should use `yes`. SSH refuses connections to any host whose key is not already in `known_hosts`. If someone impersonates a host (MITM), the connection fails.

```yaml
    ssh_strict_host_key_checking: "yes"
```

Make sure `known_hosts` on the orchestrator host contains entries for every host in `ssh_hosts` before starting Sortie. Missing entries cause immediate connection failures. There is no interactive prompt to accept the key.

### If your hosts are stable but you don't manage keys

Keep the default. Omit the field or set it explicitly:

```yaml
    ssh_strict_host_key_checking: "accept-new"
```

The first connection to each host accepts the key automatically. Changed keys are rejected on subsequent connections. This is the current behavior and requires no action.

### If your hosts are ephemeral

CI runners, auto-scaled spot instances, and test VMs that get rebuilt frequently reuse IP addresses with new host keys. Use `no` to prevent `known_hosts` mismatches from breaking connections:

```yaml
    ssh_strict_host_key_checking: "no"
```

> [!WARNING]
> `no` disables MITM protection entirely. Use it only in isolated networks where you trust the infrastructure between the orchestrator and the build hosts.

For the full list of allowed values, see the [worker configuration reference](/reference/workflow-config/#worker).

## Handle SSH failures

SSH connection problems (exit code 255) are transient infrastructure failures. Sortie retries them automatically with exponential backoff. A retry goes back to the same host, or to the least-loaded one if that host is full or no longer listed.

A remote "command not found" error (exit code 127) means the agent binary is missing on that host. The run fails with `port_exit`, its error carrying `exit status 127` and the remote shell's own message, and is retried with exponential backoff, so it keeps failing until the binary is installed. Check that your configured `agent.command` (e.g., `claude`, `copilot`, `codex app-server`) is installed and on `PATH` for the SSH user.

A remote agent does not outlive its SSH connection. When Sortie cancels a turn, stops a session, or shuts down, or when the connection drops, the worker host sends the agent `SIGTERM` and, after `agent.stop_grace_ms`, `SIGKILL`. No host cleanup is needed. See [remote agent shutdown](/reference/workflow-config/#remote-agent-shutdown) for the details.

## Related pages

- [`worker` configuration](/reference/workflow-config/#worker) for every SSH setting
- [Environment variables](/reference/environment/) for what hooks and remote agents receive
- [Runs on SSH worker hosts](/concepts/spend-measurement/#runs-on-ssh-worker-hosts) for how tokens are counted there
