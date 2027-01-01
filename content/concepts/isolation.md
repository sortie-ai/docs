---
title: "Workspace Isolation"
description: "How Sortie isolates concurrent agent sessions in per-issue directories: safety invariants, the hook-based model, and why containers were rejected."
author: Sortie AI
date: 2026-03-31
weight: 70
---
Sortie runs multiple coding agents in parallel, each working on a different issue. Each agent gets its own filesystem directory: its working directory, its git clone (if hooks set one up), its build cache, its scratch space. One directory per issue, nothing shared.

This sounds like the obvious approach, but the design space has real alternatives. Some orchestrators give agents a shared checkout with branch switching. Some use containers. Some use git worktrees off a shared bare repository. Sortie chose the simplest model and makes the operator responsible for what goes inside it. The reasoning behind that choice shapes everything from hook scripts to SSH worker support.

## The architectural constraint behind the choice

Sortie is agent-agnostic, tracker-agnostic, and VCS-agnostic. The orchestrator core knows nothing about git, Jira, Claude Code, or any particular development workflow. When you extend that principle to workspaces, the only model that doesn't violate it is a bare directory. A directory is the universal primitive: every VCS can populate one, every build system can work in one, every coding agent can accept one as its working directory.

Embedding git-specific workspace logic would mean the orchestrator treats git repositories differently from Perforce depots, SVN checkouts, or plain file trees. That's a crack in the abstraction. A small one at first, but cracks in abstractions widen under pressure. Next it's submodule handling, then sparse checkout configuration, then LFS filters. The workspace stops being a neutral isolation boundary and becomes a git management layer.

Instead, Sortie creates an empty directory and hands control to the operator through lifecycle hooks. For most teams that means git. But the core never assumes it.

## What Sortie guarantees

Three safety invariants are enforced unconditionally on every workspace operation. They are not configurable. There is no WORKFLOW.md field to relax them. They exist because directory creation from external input (issue identifiers controlled by whoever can file tickets) is the most common class of filesystem vulnerability in orchestration systems.

**Path containment enforces a flat workspace layout.** An issue identifier like `../../etc/shadow` must not create a workspace outside the configured root. Sortie resolves both the workspace root and the computed workspace path to absolute form with symlinks evaluated, then verifies that the workspace is a *direct child* of the root, not merely a descendant. The containment check rejects any relative path that contains a path separator, so nested structures like `team/project/issue-123` are flattened by sanitization rather than allowed as subdirectories.

This is a deliberate design decision: a flat layout means every workspace is one `ls` away from inspection, cleanup is a single `rm -rf` with no recursive discovery, and there is no ambiguity about which directory belongs to which issue.

The check uses path relationship analysis, not string prefix matching. Prefix matching is the naive approach that breaks when the root is `/workspaces` and an attacker crafts a path under `/workspaces-evil`.

**Name sanitization neutralizes shell injection.** Issue identifiers arrive from trackers as arbitrary strings. An identifier like `FIX/login; rm -rf /` becomes `FIX_login__rm_-rf__` before it touches the filesystem. Only `[A-Za-z0-9._-]` survive; everything else becomes underscore. The special names `.` and `..` are rejected outright. This is a hard boundary between tracker-controlled input and filesystem operations, not cosmetic filtering for display.

**Symlink rejection and atomic creation close race windows.** If a workspace path already exists as a symlink, Sortie rejects it rather than following it. This prevents an attacker who can write to the workspace root from planting a symlink that redirects workspace creation to an arbitrary location.

Directory creation itself uses atomic `os.Mkdir` rather than `os.MkdirAll`, so the "created now" signal is reliable even when external processes share the filesystem. There is no window between checking whether a directory exists and creating it.

Before launching any agent subprocess, Sortie re-resolves and re-validates the workspace path (confirms it is non-empty, resolves cleanly to absolute form, still exists, and is still a directory) and only then hands that freshly-checked path to the subprocess as its working directory. This check runs immediately before every launch that uses the workspace as its working directory, not just once at session start: every turn, every hook, the self-review verification command, and Sortie's own git inspection all re-check the path right before they start.

If someone or something moved the directory, swapped it with a symlink, or removed it entirely between workspace creation and any one of those launches, that step fails instead of following the link or continuing as if nothing were wrong.

Workspaces persist across sessions for the same issue: a retry reuses the same directory, so agents can build on partial commits, cached dependencies, and compilation artifacts from earlier attempts. The [orchestration model](/concepts/orchestration/) explains how retries interact with workspace lifecycle.

A related protection covers the `.sortie` control directory once the workspace already exists. Every write, read, and removal Sortie performs there (the MCP tool-server configuration, worker state, the dispatch identity record, the status file, the SCM metadata) opens the workspace directory and then `.sortie` inside it as a pair of verified handles, re-confirming immediately after each open that what it opened still matches what it checked a moment before; a write also creates a fresh temporary file and renames it into place rather than opening the destination name directly.

The workspace directory or `.sortie` turning out to be a symlink, the wrong type, or swapped out at the exact moment Sortie opens it is refused instead of followed.

The write that generates `.sortie/mcp.json` runs before the agent session starts, so a workspace whose directory or `.sortie` fails that check at that point fails the run before any agent code executes. The other writes, reads, and removals happen over the course of the run and are not fatal the same way: a rejected operation there is logged and skipped, and the run continues.

These invariants are cheap to enforce, produce zero false positives, and work identically across Linux, macOS, and Windows. They represent the baseline that every Sortie deployment gets regardless of the operator's trust posture or infrastructure choices. The [workflow file reference](/reference/workflow-config/) documents `workspace.root`, hook fields, and timeout defaults; the [workspace management and safety specification](https://github.com/sortie-ai/sortie/blob/main/docs/architecture/09-workspace-management-and-safety.md) contains the full detail.

## What Sortie does not isolate

The workspace model provides filesystem safety, not process sandboxing. The distinction matters, and being clear about it is more useful than pretending it doesn't exist.

An agent that writes files using absolute paths can write anywhere the host user can write. Sortie sets the initial working directory; it does not restrict where the process goes from there.

An agent can reach any network endpoint the host can reach. One agent can consume all available CPU, memory, or disk unless the operator imposes OS-level limits. Agent A can read Agent B's workspace if it knows the path. There are no filesystem permission barriers between workspaces unless the operator creates them.

Why doesn't Sortie solve these? Because prescribing a single sandbox model would limit where Sortie can run. A developer laptop has different constraints than a locked-down CI server. Docker is not available everywhere. Each coding agent already has its own permission mechanism: Claude Code has `--allowedTools`, Copilot CLI has tool-scoping flags, Codex has a configurable `sandboxPolicy`. Sortie passes these through to the adapter rather than overriding them; see each agent's [reference page](/reference/) for the exact fields.

The trust model mirrors CI systems. Jenkins gives you workspaces, not containers. If you want containers, you configure them through your pipeline definition. If you want agents running under dedicated OS users with restricted filesystem permissions, you set that up at the deployment level. Sortie provides the workspace safety invariants as a foundation. The operator builds the walls appropriate to their environment. The [security model](/concepts/security/) document covers this split in detail, including hardening guidance for different deployment scenarios.

## Why not git worktrees

The team evaluated `git worktree` as an alternative to full clones. The appeal is real: one shared bare repository with `git worktree add` per issue. One `.git` directory instead of N. One fetch updates all worktrees.

Three considerations decided against it.

**SSH workers make worktrees impossible without shared storage.** Sortie's [SSH worker extension](/guides/scale-agents-with-ssh/) executes agents on remote hosts. Each host interprets `workspace.root` locally and operates autonomously: no shared filesystem, no network-mounted volumes. Git worktrees require all worktrees to reference one physical `.git` directory on one filesystem. Making this work across hosts requires NFS or similar shared storage, adding an infrastructure dependency that contradicts the no-runtime-dependency model. Worktrees work fine on a single machine. They fall apart the moment you distribute work across hosts.

**Concurrent git operations on a shared repository can contend for its locks.** Each worktree has its own index and `HEAD`, so agents can stage and commit on separate branches without blocking each other. The refs, the configuration, and the shallow-clone boundary belong to the shared repository, and so do their locks: `packed-refs.lock` when a branch is deleted or refs are packed, `config.lock` when a branch gets an upstream, `shallow.lock` when a fetch changes the clone depth, and one lock for each ref that is being updated. Git holds these locks briefly, so a collision is rare, and a retry usually clears it. On its own, this would not rule worktrees out. Separate clones avoid it entirely.

**The architectural principle doesn't bend.** Embedding git worktree management as a first-class feature would be the first VCS-specific code in the orchestrator core. That's a precedent with consequences. If the core knows about worktrees, why not submodules? LFS? Sparse checkouts? The VCS-agnostic boundary exists to prevent this scope creep.

Implementing worktrees through hooks (which is technically possible) provides no advantage over clone-based hooks. You trade one set of git commands for another, except worktree commands have more fragile cleanup. `rm -rf` always works. `git worktree remove` requires the `.git` directory to be intact and the worktree to be properly registered.

Worktrees are a fine tool for human developers managing multiple branches. For an orchestrator managing autonomous agents at concurrency, the need for shared storage across hosts and the architectural cost weigh more than the disk space they save.

## Why not containers

Containers solve a different problem at a different layer. Workspace isolation is about giving each issue its own filesystem scope; container isolation is about sandboxing the process that runs inside it.

Sortie doesn't build in container support for the same reason it doesn't build in git support: it would add a runtime dependency (Docker daemon, Podman, a Linux VM on macOS) that contradicts the single-binary deployment model, and coding agent environments vary too widely across teams for a universal container image to exist.

Operators who want container isolation can launch one in `before_run` and tear it down in `after_run`, or run the entire Sortie process inside a container with restricted capabilities. The hook model composes with container tooling without requiring Sortie to contain container orchestration logic.

## Hooks as isolation policy

The four lifecycle hooks (`after_create`, `before_run`, `after_run`, `before_remove`) are the extension point for the isolation model. They turn a bare directory into whatever execution environment the operator needs.

A typical git-based deployment uses `after_create` for the initial clone and `before_run` for branch creation off a fresh `main`:

```yaml
hooks:
  after_create: |
    git clone --depth 1 "$REPO_URL" .
  before_run: |
    git fetch origin main
    git checkout -b "$SORTIE_ISSUE_IDENTIFIER" origin/main
```

But hooks serve a broader purpose than VCS setup. They are where any isolation policy the operator wants gets implemented: container launch and teardown, filesystem snapshots for hermetic builds, dependency cache warm-up, security scanning gates before an agent touches the code.

The cost of this flexibility is real. A production git workflow is not two lines. It handles edge cases: what if the branch already exists on the remote? What if `main` moved since the last clone? What if there are submodules?

Sortie documents recommended starter recipes for common setups, but the operator owns the complexity of their hook scripts. That complexity exists whether it lives in hooks, in a CI pipeline, or in a custom tool. Sortie provides the lifecycle events and environment variables (`SORTIE_ISSUE_ID`, `SORTIE_ISSUE_IDENTIFIER`, `SORTIE_WORKSPACE`, `SORTIE_ATTEMPT`) to write them against.

The alternative, built-in VCS support, would reduce hook complexity for git users while adding maintenance burden to Sortie's core and excluding non-git users. Given the agent-agnostic, tracker-agnostic, VCS-agnostic positioning, the hook model is the consistent choice. The complexity is in the right place: with the operator who understands their repository topology, not in the orchestrator core that doesn't.

## Why hooks do not keep processes alive

A hook, the reaction triage command, and a self-review verification command each run once, answer a question, and exit: clone a repository, decide whether an incident needs escalating, run a test suite. Sortie terminates whatever one leaves running in its process group (its Job Object on Windows) the moment it exits, whatever its exit status; the alternative, leaving those processes running until the end of the run, was on the table and was rejected.

Two things fall outside that reach: a process that already left the group itself, by starting its own session, on POSIX, and a Windows launch whose Job Object could not be created or assigned in the first place, a rare, logged fallback.

The scripts run again, on a schedule the script itself does not control. `before_run` fires on every agent attempt, including retries. The triage command re-runs for the same subject when a fresh commit changes its fingerprint, when the run is cancelled, or when Sortie restarts. A self-review verification command re-runs on every review iteration, up to `max_iterations` times within one worker run.

A server a previous invocation backgrounded and forgot would still be holding its port when the next invocation tries to start its own copy: the bind fails, and a script that expected a clean start gets an unexplained startup error instead of a running service.

An orphaned process also has no owner. Once the script that started it exits, nothing in Sortie holds a reference to it, so nothing notices when it should stop either. It runs until something else on the host finds it: an operator, a reaper cron, a reboot.

The fix is not to keep hooks alive longer. `app &` inside a setup script starts a process with no restart policy and no health check, and ties its lifetime to a script that was never built to hold one.

A service meant to outlive a single hook invocation belongs to something built to run services: a container engine or a service manager, started from the hook and left to manage its own lifecycle from there. That is what the [hook process lifetime](/reference/workflow-config/#hook-process-lifetime) routes are for.

This is not process sandboxing in the sense the section above describes: it does not restrict what a running agent, or a service a hook starts, is allowed to do once it is up. It bounds how long a script's own process tree survives past the script itself, nothing more.

## Making the model scale

The current model has real costs at concurrency. Ten concurrent agents mean ten full git clones, which cost disk space, network bandwidth, and wall-clock time for the initial setup. For large repositories, this adds up. Acknowledging the cost is the first step toward addressing it.

Two optimizations work within the current architecture without changing the isolation model.

**`git clone --reference` creates a shared object store.** A single reference repository via git alternates lets each workspace share immutable git objects while remaining a fully independent git directory. Each workspace has its own index, its own HEAD, its own branches. No lock contention because there is no shared mutable state. Each workspace is still safe to `rm -rf`. On SSH worker hosts, you duplicate the reference repository on each host, one copy per host instead of one per workspace.

> [!WARNING]
> Git alternates create a live dependency on the reference repository's object store. If `git gc --prune` runs on the reference repo while workspaces still reference its objects, those workspaces can break. Either disable automatic gc on the reference repo, or use `git clone --reference --dissociate` to copy objects at clone time instead of linking them. `--dissociate` trades the disk savings for independence from the reference repo's lifecycle.

**Shallow clones with `--depth 1` reduce initial setup to seconds.** Most agent workflows don't need repository history. A depth-1 clone fetches one commit and its tree, orders of magnitude less data than a full clone. Combined with `--reference`, you get fast workspace creation with shared storage for the cases where history is needed.

Both optimizations live in hook scripts, not in Sortie's core. They are standard git features that operators can adopt incrementally. The N-clone cost is real for a naive setup but addressable through well-known git mechanisms without changing the architectural foundations.

## The design bet

The workspace isolation model is a bet on composability over completeness. Sortie provides a minimal, safe, VCS-agnostic workspace primitive and lets operators compose it with their existing tools: git, Docker, NFS, cgroups, whatever their environment demands. The alternative would be a more opinionated system that handles git natively, manages containers, and prescribes a sandbox policy. That system would be easier to set up for the common case and harder to adapt for everything else.

The bet pays off when your deployment doesn't match the common case: when you use Perforce instead of git, when Docker isn't available, when your agents run across SSH workers on heterogeneous hosts, when your security team requires a sandbox configuration that a built-in model can't express. It costs you when all you want is a git clone and a branch, because you'll write hook scripts instead of setting a config flag.

Whether that trade-off works for you depends on how much you value deployment flexibility versus out-of-the-box convenience. The [workspace hooks guide](/guides/setup-workspace-hooks/) has starter recipes that cover the common git setup in about ten lines. The [architecture overview](/concepts/architecture/) explains how this fits into the broader design. And the [security model](/concepts/security/) covers where workspace isolation ends and operator responsibility begins.

The isolation model does exactly what it claims to do: no more, no less.
