---
title: "How to Use Sortie in Docker"
linkTitle: "Use Sortie in Docker"
description: "Run Sortie in Docker: build an image for your coding agent, keep the database on a volume, create the administrator, and set up health checks and logs."
author: Sortie AI
date: 2026-04-26
weight: 180
url: /guides/use-sortie-in-docker/
---
Build a container image that pairs Sortie with your coding agent, run it with its database on a volume, and create the first administrator. The published Sortie image is [distroless](https://github.com/GoogleContainerTools/distroless) and holds the binary plus a `NOTICE` file with third-party attributions, so you copy the binary into an image that has what your agent needs.

## Prerequisites

- Docker 20.10+ with BuildKit enabled
- A `WORKFLOW.md` that works outside Docker ([quick start](/getting-started/quick-start/))
- API credentials for your agent and your tracker

## Use the maintained example Dockerfiles

The fastest way is to build one of the [example Dockerfiles](#example-dockerfiles) from the root of the [Sortie repository](https://github.com/sortie-ai/sortie). Pick the line for your agent:

```sh
docker build -f examples/docker/claude-code.Dockerfile -t sortie-claude .
docker build -f examples/docker/copilot.Dockerfile -t sortie-copilot .
docker build -f examples/docker/codex.Dockerfile -t sortie-codex .
docker build -f examples/docker/gemini.Dockerfile -t sortie-gemini .
docker build -f examples/docker/kiro.Dockerfile -t sortie-kiro .
docker build -f examples/docker/opencode.Dockerfile -t sortie-opencode .
```

Then [run the container](#run-the-container). To write your own Dockerfile, continue here.

## Install Sortie into your image

Sortie publishes a distroless image at `ghcr.io/sortie-ai/sortie`. The binary is `/usr/bin/sortie`, and the attributions are in `/usr/share/doc/sortie/NOTICE`. Copy the binary into your own Dockerfile using a multi-stage build:

```dockerfile
FROM ghcr.io/sortie-ai/sortie:latest AS sortie

FROM node:24-slim
COPY --from=sortie /usr/bin/sortie /usr/bin/sortie
```

Pin to a specific version for reproducible builds:

```dockerfile
FROM ghcr.io/sortie-ai/sortie:<version> AS sortie
```

## Build an agent image

Create `Dockerfile.agent`:

```dockerfile
FROM ghcr.io/sortie-ai/sortie:latest AS sortie

FROM node:24-slim

# The health check needs wget, which this base image lacks.
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates git wget && \
    rm -rf /var/lib/apt/lists/*

# Install your agent CLI here.

# node:24-slim ships a "node" user at UID 1000.
RUN userdel -r node 2>/dev/null; \
    useradd --create-home --shell /bin/bash --uid 1000 sortie

COPY --from=sortie /usr/bin/sortie /usr/bin/sortie

USER sortie
WORKDIR /home/sortie

# A new named volume takes the owner of this directory, else root.
RUN mkdir /home/sortie/data

# Wins over workspace.root, so workspaces land on the mounted directory.
ENV SORTIE_WORKSPACE_ROOT=/home/sortie/workspaces

EXPOSE 7678

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -qO /dev/null http://localhost:7678/readyz || exit 1

# --port wins over server.port, so the server listens where the health check probes.
ENTRYPOINT ["/usr/bin/sortie", "--host", "0.0.0.0", "--port", "7678", "--log-format", "json"]
```

Build the image:

```sh
docker build -f Dockerfile.agent -t sortie-agent .
```

Take the install step for your agent from its [example Dockerfile](#example-dockerfiles). Some agents also change the image around it:

| Agent | What changes |
|---|---|
| Claude Code | Its permission bypass refuses to run as root, so the non-root user is required. |
| Codex | Ships as a self-contained binary, so a plain Debian base is enough. |
| Gemini CLI | The example image records the API key sign-in in `.gemini/settings.json`, which resuming a session needs. |
| Kiro CLI | Sortie drives it in [ACP mode](/guides/run-kiro-cli-in-acp-mode/). The binary links against glibc, so use a base such as `debian:bookworm-slim`, not Alpine. |

## Run the container

On Linux, create the workspace directory first. Otherwise Docker creates it as `root`, and Sortie cannot write to it. If `id -u` prints something other than `1000`, give the directory to the container user with `sudo chown 1000:1000 workspaces`.

```sh
mkdir -p workspaces
```

Run this in the directory that holds `WORKFLOW.md`. It is the command for Claude Code with GitHub Issues:

```sh
docker run --rm --init --name sortie \
    --stop-timeout 125 \
    -e ANTHROPIC_API_KEY \
    -e SORTIE_GITHUB_TOKEN \
    -e SORTIE_GITHUB_PROJECT \
    -e SORTIE_DB_PATH=/home/sortie/data/.sortie.db \
    -v sortie-data:/home/sortie/data \
    -v "$(pwd)/workspaces:/home/sortie/workspaces" \
    -v "$(pwd)/WORKFLOW.md:/home/sortie/WORKFLOW.md:ro" \
    -p 127.0.0.1:7678:7678 \
    sortie-claude /home/sortie/WORKFLOW.md
```

To run it in the background, replace `--rm` with `-d`. The data stays on the `sortie-data` volume when the container is removed.

| Flag | Purpose |
|---|---|
| `--rm` | Remove the container on exit |
| `--init` | Run an init process that reaps orphaned processes |
| `--name sortie` | The name that `docker exec` uses |
| `--stop-timeout 125` | Give Sortie's [shutdown](/reference/cli/#signals) its bounded waits at the default `agent.stop_grace_ms` before `docker stop` kills the container, instead of Docker's 10 seconds for Linux containers. Raise it when you raise that value |
| `-e` | Pass a variable from your shell into the container |
| `-e SORTIE_DB_PATH` and `-v sortie-data:...` | [Keep the database](#persist-the-database) on a volume |
| `-v .../workspaces:...` | Mount the directory where agents work on issues |
| `-v .../WORKFLOW.md:...:ro` | Mount the workflow file read-only |
| `-p 127.0.0.1:7678:7678` | Publish the dashboard and API to this machine |

Keep the `127.0.0.1:` in `-p`. Without it Docker listens on every network interface, and its rules [bypass `ufw`](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw). The port speaks plain HTTP, and an upgraded installation without sign-in serves anyone who reaches it. Docker Engine older than 28.0.0 can still expose such a port to [hosts on the same network segment](https://docs.docker.com/engine/network/port-publishing/). For access from other machines, or from another container, see [how to open Sortie to other machines](/guides/open-sortie-to-other-machines/).

### Pass credentials

The container gets no variable from your shell unless you pass it with `-e`. In the command above, change the image name and the variables to match your setup.

| Agent | Variable |
|---|---|
| Claude Code | `ANTHROPIC_API_KEY` |
| Copilot | `GITHUB_TOKEN` (or `GH_TOKEN`, or `COPILOT_GITHUB_TOKEN`) |
| Codex | `CODEX_API_KEY` |
| Gemini CLI | `GEMINI_API_KEY` |
| Kiro CLI | `KIRO_API_KEY`, which delivers none of Sortie's tools. A stored login does (see [Kiro CLI on the Agent Client Protocol](/reference/agent-client-protocol-kiro/)). |
| OpenCode | The variables of your model's provider, such as `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `GOOGLE_API_KEY`. Vertex-backed runs typically also need `GOOGLE_APPLICATION_CREDENTIALS`, `GOOGLE_CLOUD_PROJECT`, and `VERTEX_LOCATION`. |

For the tracker and your hooks, pass each variable that `WORKFLOW.md` refers to with `$`. A Jira workflow typically uses `SORTIE_JIRA_API_KEY`, `SORTIE_JIRA_ENDPOINT`, and `SORTIE_JIRA_PROJECT` in place of the two GitHub variables. See how to connect to [GitHub Issues](/guides/connect-to-github/) or [Jira](/guides/connect-to-jira/).

## Create the administrator

A new installation asks for an administrator before the dashboard shows data or the API answers. Sortie works on issues in the meantime. While the container runs, issue a setup link from a second terminal:

```sh
docker exec sortie sortie admin setup-link
```

```text
Database: /home/sortie/data/.sortie.db (a running Sortie uses it)
...
It works once, and only while Sortie serves its HTTP port.
It replaces the setup link before it.
http://localhost:7678/ui/setup#<setup-token>
```

The link is the line that starts with `http`. Open it in a browser on the Docker host and [create the administrator](/guides/set-up-sign-in/#create-the-administrator). Keep using `localhost` afterwards, because `127.0.0.1` is a separate sign-in. If you publish another host port, add `--base-url http://localhost:<port>` to the command. If your workflow file is not `/home/sortie/WORKFLOW.md`, add its path at the end.

The same command works for a foreground and a background container. A container started with `-t` also prints a link in its log, where anyone who can read the log can use it before you do.

An upgraded database does not ask for setup. See [how to turn on sign-in](/guides/turn-on-sign-in/), which also covers what to stop and copy before an upgrade.

## Persist the database

The database holds the administrator, users, API tokens, and run history. By default it is `.sortie.db` in the directory of the workflow file, which here is inside the container and goes away with it. A container without a volume for the database asks for setup again each time you create it.

The `docker run` command above sets `SORTIE_DB_PATH` to a file in `/home/sortie/data` and mounts the `sortie-data` volume there. The two have to name the same directory. To confirm the file in use, find `db_path` in the `database path resolved` log line. If you already run a container that keeps its database, make sure the new command points at that same file.

To keep the database in a host directory instead, create it, give it to UID 1000 as you did for `workspaces`, and replace the volume line:

```sh
mkdir -p data
sudo chown 1000:1000 data
```

```sh
-v "$(pwd)/data:/home/sortie/data" \
```

## Handle process reaping

Agent subprocesses can outlive their parent, and an init process has to reap them. The `--init` flag does this by running [tini](https://github.com/krallin/tini) as PID 1. On Kubernetes, set `shareProcessNamespace: true` in the pod spec instead.

To build tini into the image, add it to your Dockerfile:

```dockerfile
USER root
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*
USER sortie
ENTRYPOINT ["tini", "--", "/usr/bin/sortie", "--host", "0.0.0.0", "--port", "7678", "--log-format", "json"]
```

## Run as non-root

Claude Code requires it, because `--dangerously-skip-permissions` exits with an error under UID 0. The other agents benefit too, as a matter of security. The example images run as `sortie` at UID 1000. On `node:*-slim` bases the `node` user already holds that UID, so remove it first with `userdel -r node`.

## Add a health check

| Endpoint | Purpose |
|---|---|
| `/readyz` | Readiness. Checks the database, preflight, and workflow, and returns HTTP 503 if one of them fails. |
| `/livez` | Liveness. Returns HTTP 200 unless Sortie is shutting down. |

Both answer without a password or token, before and after setup. Use `/readyz` in `HEALTHCHECK`, because it detects a broken database or workflow and not only a dead process:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -qO /dev/null http://localhost:7678/readyz || exit 1
```

Your image has to contain the tool that the check calls. The distroless Sortie image has no shell, so define the check in your own image. If Sortie serves HTTPS itself, [change the health check](/guides/open-sortie-to-other-machines/#health-checks).

## Emit JSON logs for aggregation

The `--log-format json` flag in the entrypoint writes one JSON object per line, which log pipelines such as Loki, Datadog, or CloudWatch can index:

```json
{"time":"2026-04-07T14:30:00.000Z","level":"INFO","msg":"tick completed","candidates":3,"dispatched":2,"dispatched_by_rule":0,"dispatched_by_default":2,"dispatched_by_fallback":0,"running":2,"retrying":0,"held_by_blockers":0,"blockers_unresolved":0,"blockers_not_read":0,"blockers_incomplete":0,"budget_exhausted":0}
```

To read logs directly with `docker logs`, remove the flag and its value from the entrypoint. Sortie then writes `key=value` lines.

## Build the distroless image locally

To build the Sortie image from source, run this in the repository root:

```sh
docker build -t sortie .
```

Inject a version string:

```sh
docker build --build-arg VERSION=<version> -t sortie .
```

Include the Git revision in OCI labels:

```sh
docker build \
    --build-arg VERSION=<version> \
    --build-arg REVISION=$(git rev-parse HEAD) \
    -t sortie .
```

Cross-compile for a different architecture:

```sh
docker build --platform linux/arm64 -t sortie:arm64 .
```

The builder stage runs on the host architecture and uses Go's native cross-compilation. No QEMU emulation is needed.

## Adapt for a different agent

An agent distributed as a Python package needs a Python base image and its own install step. The rest of the Dockerfile stays the same, apart from how that base creates users and installs packages. If Sortie [reaches the agent over SSH](/guides/scale-agents-with-ssh/), the image needs an `ssh` client and no agent runtime.

## Verify the setup

Check the image:

```sh
# The binary runs
docker run --rm --entrypoint /usr/bin/sortie sortie-claude --version
# Expected: sortie <version> (...)

# The container user is not root
docker run --rm --entrypoint /usr/bin/id sortie-claude
# Expected: uid=1000(sortie) gid=1000(sortie) ...
```

With the container running, check its health after about 30 seconds:

```sh
docker inspect --format='{{.State.Health.Status}}' sortie
# Expected: healthy
```

After you create the administrator, run `docker stop sortie`, then start the container again. If you started it with `--rm`, repeat the `docker run` command. If you started it with `-d`, the stopped container keeps its name, so run `docker start sortie`. The dashboard asks you to sign in, not to set up.

## Troubleshooting

**Sortie asks for setup again after the container is recreated:** The database is not on a volume. Compare `db_path` in the `database path resolved` log line with the directory you mounted. See [persist the database](#persist-the-database).

**The setup link is refused or lost:** Issue a new one with `docker exec sortie sortie admin setup-link`. For other causes, see [refused links](/guides/troubleshoot-common-failures/#a-setup-invite-or-reset-link-is-refused). For a forgotten password, see [how to recover access](/guides/recover-access/#container).

**`permission denied` for the database or `workspace.root`:** A mounted host directory is not writable by UID 1000. Run `sudo chown -R 1000:1000` on that directory.

**Claude Code reports `cannot be used with root/sudo privileges`:** The container runs as UID 0. Check that your Dockerfile has `USER sortie` and that `docker run` does not override it with `--user root`.

**`COPY --from` fails with "not found":** The tag in the `FROM ghcr.io/sortie-ai/sortie:...` line does not exist. Check the tags on the [GitHub Container Registry page](https://github.com/sortie-ai/sortie/pkgs/container/sortie) or use `:latest`.

**The health check reports unhealthy:** Read the answer of `/readyz`. It usually shows a workflow, preflight, or database problem:

```sh
docker exec sortie wget --content-on-error -qO- http://localhost:7678/readyz
```

**The browser cannot connect through the published port:** Sortie has to listen on `0.0.0.0` inside the container. Keep `--host 0.0.0.0` in the entrypoint. The health check passes without it, because it runs inside the container.

**A second container exits with "did not start" in its error:** Two containers use one database file, and one Sortie runs on a database at a time. The `holder_host` field of the error holds the ID of the first container. Give each container its own volume. See [a second Sortie won't start](/guides/troubleshoot-common-failures/#a-second-sortie-wont-start).

**Kiro CLI fails with authentication errors:** Kiro CLI reads `KIRO_API_KEY` or a stored login. A new container holds no stored login, so pass the key with `-e KIRO_API_KEY`. With no credential, the session fails at start with `You are not logged in, please log in with kiro-cli login`. With the key, turns run but none of Sortie's tools reach the agent. [Kiro CLI on the Agent Client Protocol](/reference/agent-client-protocol-kiro/) explains how to get them.

**OpenCode fails with provider authentication errors:** Pass the provider variables that match your OpenCode model. In SSH mode OpenCode carries no provider credential of its own, so those variables must already exist on the remote host or be named under [`worker.ssh_pass_env`](/reference/workflow-config/#environment-variables-carried-to-a-remote-agent).

## Example Dockerfiles

The repository maintains these:

| File | Agent | Base Image |
|---|---|---|
| [`claude-code.Dockerfile`](https://github.com/sortie-ai/sortie/blob/main/examples/docker/claude-code.Dockerfile) | Claude Code | `node:24-slim` |
| [`copilot.Dockerfile`](https://github.com/sortie-ai/sortie/blob/main/examples/docker/copilot.Dockerfile) | GitHub Copilot | `node:24-slim` |
| [`codex.Dockerfile`](https://github.com/sortie-ai/sortie/blob/main/examples/docker/codex.Dockerfile) | Codex | `debian:bookworm-slim` |
| [`gemini.Dockerfile`](https://github.com/sortie-ai/sortie/blob/main/examples/docker/gemini.Dockerfile) | Gemini CLI | `node:24-slim` |
| [`kiro.Dockerfile`](https://github.com/sortie-ai/sortie/blob/main/examples/docker/kiro.Dockerfile) | Kiro CLI | `debian:bookworm-slim` |
| [`opencode.Dockerfile`](https://github.com/sortie-ai/sortie/blob/main/examples/docker/opencode.Dockerfile) | OpenCode | `node:24-slim` |
