---
title: "How to Run Sortie as a systemd Service"
linkTitle: "Run as a Systemd Service"
description: "Run Sortie as a systemd service on Linux with a dedicated user and a hardened unit file, set up sign-in, read logs with journalctl, and update the binary."
author: Sortie AI
date: 2026-03-28
weight: 120
url: /guides/run-as-systemd-service/
---
Set up Sortie as a systemd service that starts on boot, restarts on failure, and logs to journald. At the end you are signed in to its dashboard.

## Prerequisites

- Sortie installed at `/usr/local/bin/sortie` (the [install script](/getting-started/installation/) puts it there when you pipe it to `sudo sh`)
- `git`, your agent CLI, and any other program your workflow runs, installed where every account can run them, not under `/home` or `/root`
- A working `WORKFLOW.md` you've tested from the command line
- A Linux system running systemd (Ubuntu 20.04+, Debian 11+, RHEL 8+, or equivalent)
- Root or sudo access

{{% steps %}}

### Create a dedicated user

Sortie should not run as root. Create a system user with no login shell:

```bash
sudo useradd --system --shell /usr/sbin/nologin \
    --create-home --home-dir /var/lib/sortie sortie
```

Keep the home directory outside `/home`. Agent CLIs write their settings and session files to it, and the unit below hides `/home` from the service. If a `sortie` account already has its home there, stop the service and run `sudo usermod --home /var/lib/sortie sortie`. Files in the old home, such as an agent's login, stay where they are, so copy the ones you need.

### Set up the directory structure

The workflow file goes in `/etc/sortie/`. The database and the workspaces go in `/var/lib/sortie/`:

```bash
sudo mkdir -p /etc/sortie /var/lib/sortie/workspaces
sudo chown -R sortie:sortie /var/lib/sortie
sudo cp ~/my-project/WORKFLOW.md /etc/sortie/WORKFLOW.md
```

Set both paths in the front matter of the copy:

```yaml {filename="/etc/sortie/WORKFLOW.md (front matter)"}
workspace:
  root: /var/lib/sortie/workspaces
db_path: /var/lib/sortie/sortie.db
```

Without `db_path`, the database goes beside the workflow file. The unit makes `/etc` read-only, so the start fails with `failed to open database`. Without `workspace.root`, workspaces go under `/tmp`, which the service loses when it stops.

### Configure environment variables

Put API keys in a file that systemd loads when the service starts. Create it so that other accounts cannot read it:

```bash
sudo touch /etc/sortie/env
sudo chmod 600 /etc/sortie/env
sudo chown sortie:sortie /etc/sortie/env
```

Add your secrets. Sortie reads `SORTIE_JIRA_ENDPOINT` and `SORTIE_JIRA_API_KEY` here because the workflow file refers to them, as in `api_key: $SORTIE_JIRA_API_KEY`:

```bash
# /etc/sortie/env
ANTHROPIC_API_KEY=sk-ant-api03-abc123...
SORTIE_JIRA_ENDPOINT=https://mycompany.atlassian.net
SORTIE_JIRA_API_KEY=deploy-bot@mycompany.com:xyztoken123
```

Agents that run on this machine inherit these variables.

### Write the unit file

Create `/etc/systemd/system/sortie.service`:

```ini
[Unit]
Description=Sortie Agent Orchestrator
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=sortie
Group=sortie
EnvironmentFile=/etc/sortie/env
ExecStart=/usr/local/bin/sortie /etc/sortie/WORKFLOW.md
Restart=on-failure
RestartSec=10
TimeoutStopSec=125
StandardOutput=journal
StandardError=journal
SyslogIdentifier=sortie

# Hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/sortie
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

`systemctl stop` sends SIGTERM, Sortie stops its agents and exits with status `0`, and `Restart=on-failure` leaves it stopped. `TimeoutStopSec=125` covers the bounded waits of that [shutdown](/reference/cli/#signals) at the default `agent.stop_grace_ms`, so raise it when you raise that value. systemd's own default, normally 90 seconds, can kill Sortie before it records the runs it is draining.

The hardening lines limit what the service, its agents, and its hooks can touch:

- `ProtectSystem=strict` makes the file system read-only, and `ReadWritePaths=/var/lib/sortie` opens the directory that holds the database, the files Sortie keeps beside it, the workspaces, and the home directory of `sortie`.
- If `workspace.root` or `db_path` is elsewhere, such as under `/srv`, create the directory, give it to `sortie`, and add its path to `ReadWritePaths`, after `/var/lib/sortie` and a space.
- `ProtectHome=yes` hides `/home`, `/root`, and `/run/user`, so keep those paths and your programs out of them.
- `PrivateTmp=yes` gives the service its own `/tmp`, and `NoNewPrivileges=yes` stops its processes from gaining privileges, for example with `sudo`.

### Enable and start the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sortie
sudo systemctl status sortie
```

Look for `Active: active (running)`.

### Create the administrator

A new installation shows no data on the dashboard until it has an administrator. A service prints no setup link, so ask for one as the account that runs the service:

```bash
sudo -u sortie /usr/local/bin/sortie admin setup-link \
    --env-file /etc/sortie/env \
    /etc/sortie/WORKFLOW.md
```

```text
Database: /var/lib/sortie/sortie.db (a running Sortie uses it)
The link works until Sortie starts again. After that, take the token from /var/lib/sortie/.sortie/sortie.db.setup-token, where the next start with an HTTP port writes it, and put it after the # instead.
It works once, and only while Sortie serves its HTTP port.
It replaces the setup link before it.
http://127.0.0.1:7678/ui/setup#<setup-token>
```

If the server is remote, first open a tunnel from your own machine and leave it running:

```bash
ssh -N -L 7678:127.0.0.1:7678 you@server
```

[Set up sign-in on a remote server](/guides/set-up-sign-in/#on-a-remote-server) covers a busy port and access for other people.

Open the link in your browser, enter a name and a password of 15 to 256 characters, and select **Create administrator**. The dashboard opens. If the command or the link fails, see [if there is no link or it does not work](/guides/set-up-sign-in/#if-there-is-no-link-or-it-does-not-work).

On an installation upgraded from version 1.33.0, sign-in stays off until you [turn it on](/guides/turn-on-sign-in/).

### View logs

```bash
# Follow logs in real time
journalctl -u sortie -f

# Last 100 lines
journalctl -u sortie -n 100

# Everything since the last boot
journalctl -u sortie -b
```

Sortie logs `key=value` lines, which you can filter with `grep`:

```bash
# Find all errors
journalctl -u sortie | grep 'level=ERROR'

# Track a specific issue
journalctl -u sortie | grep 'issue_identifier=PROJ-42'
```

For JSON logs, add `--log-format json` to the `ExecStart` line, before the workflow path. A flag after the path stops the start with `too many arguments`.

```ini
ExecStart=/usr/local/bin/sortie --log-format json /etc/sortie/WORKFLOW.md
```

The journal also holds lines from systemd that are not JSON, so let `jq` skip them:

```bash
journalctl -u sortie -o cat | jq -R 'fromjson? | select(.level == "ERROR")'
```

For more detail, add `--log-level debug` in the same place. After you edit the unit file, run `sudo systemctl daemon-reload` and `sudo systemctl restart sortie`. [How to monitor with logs](/guides/monitor-with-logs/) lists the messages to look for.

{{% /steps %}}

## Run multiple workflows

A Sortie process runs one workflow file, so create one unit per workflow:

| Unit | Workflow file |
|---|---|
| `sortie-billing.service` | `/etc/sortie/billing/billing.WORKFLOW.md` |
| `sortie-platform.service` | `/etc/sortie/platform/platform.WORKFLOW.md` |

In each unit, change `ExecStart`, `SyslogIdentifier`, and, if the secrets differ, `EnvironmentFile`. In each workflow file, set a separate `db_path` (such as `/var/lib/sortie/billing.db`), `workspace.root` (such as `/var/lib/sortie/workspaces/billing`), and `server.port`. Sortie does not create the directory of `db_path`, so create it first and give it to `sortie`.

Two units cannot share a database. The second exits with status `1`, `Restart=on-failure` starts it again every 10 seconds, and `journalctl -u <unit>` shows `Another project is using this database, so this one did not start.` See [give each Sortie its own database](/guides/turn-on-sign-in/#give-each-sortie-its-own-database).

Each database has its own setup, users, and tokens. Run the [setup link command](#create-the-administrator) once per unit, with that unit's workflow file and environment file. [How to run multiple workflows](/guides/run-multiple-workflows/) has a worked example.

## Update the binary

Stop the service, copy the database, install the new version, and start the service. Stopping ends the running agents. After the start, Sortie dispatches their issues again into the same workspaces, and an [interrupted agent conversation does not resume](/guides/resume-sessions-across-restarts/). With several units, stop and start all of them, and copy each database.

{{< callout type="warning" >}}
If you come from version 1.33.0, read [what the upgrade changes](/guides/turn-on-sign-in/#what-the-upgrade-changes) first. That version cannot open a database that a newer one has opened, so the copy is your way back.
{{< /callout >}}

```bash
sudo systemctl stop sortie
```

[Stop every other Sortie](/guides/turn-on-sign-in/#stop-every-running-sortie) that uses this database too, including `sortie --once` jobs. Then copy the database with the files beside it:

```bash
backup=/var/backups/sortie-$(date +%F-%H%M%S)
sudo install -d -m 700 "$backup"
sudo sh -c "cp -p /var/lib/sortie/sortie.db* '$backup'/"
```

Install the new version with the install script:

```bash
curl -sSL https://get.sortie-ai.com/install.sh | sudo sh
```

If you downloaded the binary yourself, run `sudo install -m 755 /path/to/sortie-new /usr/local/bin/sortie` instead. Start the service and check the version in the startup line:

```bash
sudo systemctl start sortie
journalctl -u sortie | grep 'msg="sortie starting"' | tail -n 1
```

```text
... level=INFO msg="sortie starting" version=<version> workflow_path=/etc/sortie/WORKFLOW.md server_addr=127.0.0.1:7678
```

## Related guides

- [Create API tokens](/guides/create-api-tokens/) for scripts that call the API
- [Recover access](/guides/recover-access/#systemd-service) if you are locked out
- [Monitor with Prometheus](/guides/monitor-with-prometheus/)
- [CLI reference](/reference/cli/) for flags and signals
