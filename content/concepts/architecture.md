---
title: "Architecture"
description: "Sortie architecture: single Go binary, adapter-based extensibility, SQLite persistence, and spec-first development as an agent orchestrator."
author: Sortie AI
date: 2026-03-29
weight: 10
---
Sortie orchestrates autonomous coding agents against issue trackers. This document explains the design decisions behind it: what trade-offs were made, what alternatives were rejected, and why the system works the way it does. If you're evaluating Sortie for your team or planning to contribute, this is where you build the mental model.

## One binary, no runtime dependencies

The single most consequential design choice in Sortie is the deployment model: one statically-linked binary, no runtime dependencies, no external services. You copy a file to a machine and run it. That's the entire deployment story. The constraint governs what an operator runs, not how Sortie is built: development and build tooling never ships in the binary.

This drove the choice of Go over Node.js, Python, Elixir, and Rust. Go produces a static binary with cross-compilation built in. Goroutines map naturally to the orchestrator's workload: one per agent session, coordinated through channels, with `context.Context` cancellation propagating through process trees. Fast startup matters because Sortie is a daemon: you want it running in seconds, not minutes.

The alternatives had real strengths. Elixir's OTP supervision trees are arguably the best fit for this workload. OpenAI's Symphony reference implementation uses Elixir for good reason. But the Elixir ecosystem is small, and LLM code generation quality for Elixir trails Go and TypeScript significantly. That matters when coding agents write and maintain the codebase.

Node.js has the strongest AI generation quality today, but its single-threaded event loop serializes all orchestration logic: heavy JSON parsing or token accounting would block stall detection and reconciliation. Rust offers superior safety guarantees but creates long iteration cycles for agent-written code. Go's uniformity (`gofmt`, one error-handling idiom, minimal stylistic variation) partially compensates for lower generation quality by reducing the space for inconsistent output.

The no-runtime-dependency constraint extends to persistence. Sortie stores its state in SQLite, an embedded library, so there is no database server, cache, or message queue to provision. Operators should not need to provision infrastructure to run an orchestration tool, and an orchestrator that requires a running database server would contradict the single-binary philosophy.

The specific SQLite library matters too. Sortie uses `modernc.org/sqlite`, a pure Go transpilation of the SQLite C source. The more popular `mattn/go-sqlite3` uses CGo, which breaks cross-compilation, complicates CI pipelines, and requires a C toolchain on the build host. The trade-off is slight performance overhead from the transpilation layer. For an orchestrator whose writes come from its own runs, that overhead is small enough to accept.

Sign-in adds no service either. Accounts live in that database, and Sortie can serve HTTPS itself with a certificate you give it, so protecting an instance does not require an identity provider or a reverse proxy. The `sortie admin` command for the person who runs the host is part of the same binary.

The consequence of these choices is that Sortie does not coordinate between instances. Each Sortie process writes to its own database through a single connection and keeps its own state. Sortie targets single-instance deployments where that serialization is not a bottleneck.

## Adapters all the way down

Sortie's orchestrator core knows nothing about Jira, GitHub Issues, Claude Code, or Copilot CLI. It works with the core Go interfaces `TrackerAdapter` (read issues, check states, transition tickets) and `AgentAdapter` (launch sessions, stream events, cancel runs). This is not a feature. It's a foundational design choice that shapes every package boundary in the codebase.

Further adapter families follow the same pattern: a CI status provider that reads pipeline status, an SCM adapter that reads pull-request reviews and, for auto-merge, merges approved pull requests and deletes their branches, and a notifier backend that carries operator notifications off the host. [The adapter model](/concepts/adapter-model/) covers each family.

The reason is stability. The tracker and agent landscapes are evolving fast. If Jira-specific field names or Claude Code CLI flags lived in orchestration logic, every new integration would require modifying the scheduler, the retry system, and the reconciliation loop. Instead, adapter packages translate between native APIs and domain types at the boundary. The orchestrator sees `Issue`, `Session`, and `Turn`, never tracker-specific or agent-specific names.

This extends to a strict naming rule: no `jira_*` or `claude_*` identifiers outside adapter packages. The domain layer uses generic vocabulary. The compiler accepts a violation, so tests in the repository do the checking: they fail when the orchestrator imports an adapter package or when an agent's name turns up in core code. Leaking integration-specific concepts into the core is how orchestrators turn into unmaintainable messes.

The alternative considered was Go's plugin system for dynamic loading. Plugins would let third parties add adapters without recompiling Sortie. It was rejected because Go plugins have fragile ABI coupling (the plugin and the host must be built with the same Go toolchain version), they complicate the single-binary deployment model, and their platform support is limited to Linux, FreeBSD, and macOS.

For the expected adapter count (a handful of trackers and a handful of agents), compile-time interfaces are the right abstraction. A contributor adding support for another tracker writes one package implementing the `TrackerAdapter` interface without modifying any existing orchestration code.

Import dependencies flow in one direction. The domain layer depends on nothing. Adapters and the workspace layer depend on domain types. The orchestrator depends on domain types and on Sortie's own services, such as configuration, persistence, and workspaces. It reaches adapters through interfaces and a registry, never through a concrete implementation. This layering is what makes additive extensibility possible: new adapters slot in without creating dependency cycles or touching core logic.

## The orchestrator owns the truth

Trackers have their own state models: Jira has workflow transitions, GitHub has project columns, Linear has statuses. These models differ in semantics, latency, consistency guarantees, and API behavior. Relying on tracker state for dispatch decisions would create race conditions and coupling. So the orchestrator maintains its own internal state: a set of orchestration states (`Unclaimed`, `Claimed`, `Running`, `RetryQueued`, `Released`) that are completely independent of whatever the tracker calls its statuses.

![Orchestration state machine](/img/orchestration-state-machine.svg)

The diagram above shows every path an issue can take through the orchestrator. What matters architecturally is not the full list of triggers (that belongs in the [state machine reference](/reference/state-machine/) and changes as reactions and budgets are added) but the shape every exit obeys.

Every worker exit resolves to exactly one disposition, evaluated in a fixed priority order: an agent-reported block outranks a tracker-observed terminal state, which outranks a handoff transition (or, for a rule that names a next [stage](/concepts/stage-chains/), a hop to that stage in its place), which outranks "still active, try again," which outranks "no longer active, release."

The first matching condition wins, and every disposition either releases the claim outright or schedules a retry with a well-defined delay: continuation retry at a fixed short interval when the issue is merely still active, exponential backoff when something failed. There is no path where an issue is silently forgotten, stuck between active and released with no timer to resolve it.

An issue holds at most one queued retry at a time, and that slot is arbitrated rather than overwritten. When an exit would schedule a retry for an issue whose slot another unit of work already owns (a CI fix, a review fix, a rebase after a merge conflict, a label command), the exit defers to whatever is already queued and keeps the claim so the loop cannot clear it out from under that work.

Nothing is discarded to make room, which is why work queued while a session was still running survives that session's exit. The same arbitration governs a claim that would otherwise be released: an incumbent retry keeps the claim alive even when the ordinary disposition for that exit would have let it go.

When the orchestrator decides whether to dispatch an issue, it checks its own claim state and slot availability, not the tracker. The tracker is a read source for candidate issues, not a state store for scheduling decisions.

All state mutations flow through a single goroutine: no concurrent map access, no distributed locks. The orchestrator serializes every claim, dispatch, retry, and release through one authority.

SQLite makes this state durable: retry queues, session metadata, and run history survive process restarts. When Sortie starts, it reconstructs timers from persisted timestamps and reconciles against the tracker before accepting new work. This is a key differentiator from Symphony, where all state lives in memory and a restart means a cold start from scratch.

The orchestrator reconciles its state against the tracker on every poll tick and handles failures with bounded retry strategies. See [Orchestration](/concepts/orchestration/) for the full model.

## Workspace isolation as a safety boundary

Every issue gets its own workspace directory: `<workspace_root>/<sanitized_identifier>/`. The agent process runs with its working directory set to this path. Before launching any agent, Sortie re-resolves and re-validates that path (still exists, still a directory) and only then hands it to the subprocess as its working directory. This is not a suggestion. It's a hard invariant enforced at the code level.

The safety model rests on invariants. First, the agent's working directory must equal the workspace path. Second, the workspace path must be a child of the workspace root (absolute path normalization, prefix check). Third, the workspace directory name uses only `[A-Za-z0-9._-]` characters. Everything else is replaced with underscore. Together, these prevent path traversal attacks and directory injection. An issue identifier crafted to include `../` or shell metacharacters cannot escape the workspace root.

Workspaces persist across sessions. If an agent fails and Sortie retries the issue, the retry runs in the same directory. This lets agents build on previous work (partial commits, cached dependencies, compilation artifacts) without starting from scratch. Workspace lifecycle hooks (`after_create`, `before_run`, `after_run`, `before_remove`) let operators customize the setup without modifying Sortie's code. The common pattern is `after_create` cloning a repository and `before_run` pulling the latest changes.

Sortie does not sandbox the agent. This is a deliberate design choice, not an oversight. Prescribing a single sandbox model (containers, VMs, restricted users, seccomp profiles) would limit the environments where Sortie can run. A developer's laptop has different constraints than a locked-down CI server.

Sortie provides [workspace isolation](/concepts/isolation/) and path validation as baseline controls. Stronger sandboxing is deployment-specific, left to the operator who understands their threat model. The [security model](/concepts/security/) covers hardening guidance for operators who need stronger guarantees.

## The spec is the product

Sortie is developed spec-first. The architecture document defines every entity, state machine, algorithm, and validation rule. Any code that drifts from the spec is a bug, not a creative interpretation.

This is unusual for open-source projects but essential for an orchestrator. State machine correctness in Sortie is a safety concern, not an aesthetic preference. A bug in the retry logic could mean an agent retrying the same destructive operation indefinitely. A flaw in reconciliation could mean agents running against issues that humans already resolved.

When you manage autonomous agents touching production codebases, you need the kind of rigor that comes from writing the spec first and coding against it, rather than evolving behavior through ad-hoc commits.

Every non-trivial design change goes through a formal Architecture Decision Record. The ADR documents context, decision, alternatives considered, and consequences.

The foundational ones settled Go as the runtime, SQLite for persistence, adapter interfaces for extensibility, YAML front matter for workflow files, Go `text/template` for prompt rendering, `fsnotify` for file watching, orchestrator-initiated handoff transitions, and the observability model; later records cover each capability added since, from dispatch rules and auto-merge through operator notifications and workspace retention.

Each ADR names the rejected alternatives and explains why. This transparency is the project's institutional memory. When a future contributor asks why a past choice was made, the answer is written down with full reasoning, not buried in a Slack thread.

The trade-off is speed. Spec-first development is slower for shipping features. You write the behavior down before you write the code, then you verify the code matches the behavior. For a CRUD app, that's overkill. For a system that dispatches autonomous agents with retry logic and concurrent state management, it's the cost of correctness.

## What Sortie does not do

The clearest way to understand a system's architecture is to understand its boundaries. Sortie has explicit non-goals that shape every design decision.

**Not an agent quality tool.** The quality of an agent's output (whether it writes correct code, follows style conventions, produces meaningful commit messages) is a function of the agent's system prompt, tool permissions, model capabilities, and the repository-level configuration files (`CLAUDE.md`, `AGENTS.md`, agent skills) that the team maintains. Sortie renders the WORKFLOW.md prompt template and adds what the agent needs to work under an orchestrator, such as the list of Sortie's tools, how to report that it is blocked, and [issue comments](/concepts/security/#issue-comments-reach-the-agent-unasked) it has not seen. It does not judge the quality of the code the agent writes.

If your agent produces poor results when you run it manually in a terminal, Sortie will automate that poor result at scale. The right sequence is to validate that your agent produces satisfactory work on representative issues first, then let Sortie handle scheduling and lifecycle. This is the same separation of concerns as every other infrastructure tool: a CI system does not fix your tests, a container orchestrator does not fix your application, and Sortie does not fix your agent.

**Not a multi-tenant control plane.** One Sortie instance manages one workflow against one project. It has users and [roles](/reference/authentication/#roles), and they belong to that instance. Each instance keeps its accounts in its own database, and sign-in is turned on for each one separately.

A role covers the whole instance. An instance runs one workflow, so there is no second project inside it to fence off, and a role says what a person may do rather than which issues they may do it to. Accounts control who can use an instance through its dashboard and API. They do not isolate tenants that share a machine, because [sign-in does not hold back agents and hooks](/concepts/security/#what-sign-in-does-not-protect) that run under the same operating system account.

There is no shared database. Each instance needs its own, and Sortie [guards against a second one](/concepts/persistence/#one-sortie-per-database) starting on the same file. If you need multiple workflows, you run multiple instances. This keeps the core simple and avoids the accidental complexity of multi-tenancy. Routing different issues within one project to different agents or prompt templates does not require a second instance: [dispatch rules](/guides/configure-dispatch-rules/) handle that inside a single WORKFLOW.md.

A team with several instances should expect to manage access several times. A person who works with several of them needs an account on each, and removing that person means disabling each account. In a browser, signing in to one instance does not sign you in to another, even when both run on one host on different ports. A script needs an [API token](/guides/create-api-tokens/) from every instance it calls that requires sign-in.

This does not mean cross-instance visibility is unavailable. It means that aggregation, if you want it, lives outside the orchestrator rather than inside it. Each instance exposes its own figures over its `/metrics` endpoint and the `sortie stats` command. A scraper reading several instances has to satisfy each of them. With sign-in on, it needs a token that the instance issued, sent over HTTPS or to a loopback address, unless you set `server.metrics_anonymous: true` to let callers without a token read the metrics under a host name it accepts. [Who can read the metrics](/reference/prometheus-metrics/#who-can-read-the-metrics) covers the other cases. `sortie stats` reads the database file on the host, so it needs access to that file rather than an account in Sortie. Either way you get a fleet-wide view without turning any instance into a multi-tenant server and without the orchestrator pushing anything anywhere.

See [how to aggregate metrics across instances](/guides/aggregate-metrics-across-instances/) for both mechanisms.

**Not a general workflow engine.** Sortie orchestrates coding agents against issue trackers. It does not run arbitrary DAGs, fan-out/fan-in pipelines, or approval chains. If you need Temporal or Airflow, use Temporal or Airflow. Sortie solves one problem well rather than solving many problems poorly.

**The orchestrator owns lifecycle transitions.** A common alternative, used by OpenAI's Symphony, is to ask the agent to transition issues itself via a prompt instruction like "move this to In Review when done." This is fragile. The agent might misinterpret the instruction, lack API access, ignore it under token pressure, or target a status that doesn't exist in the tracker's workflow. When that fails, the issue stays in an active state and gets dispatched again indefinitely.

Sortie avoids this by making lifecycle transitions the orchestrator's responsibility. The orchestrator calls the tracker API directly to move issues to in-progress on dispatch, to a handoff state (like "Human Review") on completion, and, opt-in and off by default, to a configured terminal state once a Sortie-managed pull request merges. See the [state machine reference](/reference/state-machine/) for the full set of tracker writes.

It can also post brief comments at dispatch, completion, or failure. All of these are off by default and controlled through configuration. The agent can also read and transition issues through the [`tracker_api` tool](/concepts/agent-tools/) when the tracker is configured for it, but the orchestrator's own transitions do not depend on the agent doing so.

**No built-in sandbox.** Sortie provides [workspace isolation](/concepts/isolation/) and path containment. It does not provide process sandboxing, network filtering, or resource limits. Those are deployment-specific concerns that the operator controls.

These boundaries are load-bearing. Every feature request that conflicts with them gets evaluated against the core design: a single binary, adapter-based, spec-first orchestrator for coding agents. If the answer is "that puts Jira field names in the scheduler," it doesn't belong in core.

## Further reading

- [State machine reference](/reference/state-machine/) for the full state diagram and transition table
- [Workflow file reference](/reference/workflow-config/) for all configuration fields and defaults
- [Jira adapter reference](/reference/adapter-jira/) for Jira tracker integration details
- [GitHub adapter reference](/reference/adapter-github/) for GitHub Issues integration details
- [Claude Code adapter reference](/reference/adapter-claude-code/) for agent integration details
- [Codex adapter reference](/reference/adapter-codex/) for agent integration details
- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/) for running Copilot CLI through the generic kind
- [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/) for running OpenCode through the generic kind
- [Security and operational safety](/concepts/security/) for who is trusted, what sign-in does not protect, and hardening guidance
- [Persistence](/concepts/persistence/) for what each instance's database holds
- [Authentication reference](/reference/authentication/) for roles, tokens, and host names
- [Run multiple workflows](/guides/run-multiple-workflows/) for operating several instances
- [Architecture Decision Records](https://github.com/sortie-ai/sortie/tree/main/docs/decisions) for detailed rationale behind each major design choice
