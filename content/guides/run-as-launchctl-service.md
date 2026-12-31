---
title: "How to Run Sortie as a launchctl Service"
linkTitle: "Run as a Launchctl Service"
description: "Configure Sortie as a persistent launchd service on macOS with a property list, environment variables, log files, and automatic restarts."
author: Sortie AI
date: 2026-03-29
weight: 130
url: /guides/run-as-launchctl-service/
---
Set up Sortie as a managed launchd service on macOS so it starts on login (or boot), restarts on failure, and logs to disk, with no terminal session required.

## Prerequisites

- Sortie at `/usr/local/bin/sortie`. The [install script](/getting-started/installation/) puts it there when you run it with `sudo sh`, and in `~/.local/bin` otherwise.
- A working `WORKFLOW.md` you've tested from the command line
- macOS 13 (Ventura) or later
- For a system daemon, an account that can use `sudo`

{{% steps %}}

### Choose: user agent or system daemon

| Type | Runs when | Plist directory | Privileges |
|------|-----------|-----------------|------------|
| User agent | Your user session is active | `~/Library/LaunchAgents/` | Your user |
| System daemon | System is running (any user or none) | `/Library/LaunchDaemons/` | root (or a named user) |

Use a **user agent** on a Mac where you log in. It runs as your user, with your file permissions, and you manage it without `sudo`. It needs your login session, so a Mac that you reach only over SSH needs automatic login or a system daemon.

Use a [system daemon](#system-daemon-variant) when Sortie must run before anyone logs in. The steps below set up a user agent.

### Set up the directory structure

Create directories for Sortie's config, database, and workspaces:

```bash
mkdir -p ~/.config/sortie
mkdir -p ~/.local/share/sortie/workspaces
```

Copy your tested workflow file:

```bash
cp ~/my-project/WORKFLOW.md ~/.config/sortie/WORKFLOW.md
```

In the copy, set `workspace.root` and `db_path` to absolute paths:

```yaml
# ~/.config/sortie/WORKFLOW.md (front matter excerpt)
---
workspace:
  root: /Users/deploy/.local/share/sortie/workspaces
db_path: /Users/deploy/.local/share/sortie/sortie.db
# ... rest of your config
---
```

Replace `deploy` with your macOS username. Sortie creates the database at its first start.

### Configure environment variables

The agent takes its API key from the process environment, and every `$VAR` reference in your workflow file resolves from it too. launchd does not load variables from a file, so the plist in the next step starts Sortie through a one-line shell command that does.

Create the env file. It holds secrets, so make it readable by your user only before you write to it:

```bash
touch ~/.config/sortie/.env
chmod 600 ~/.config/sortie/.env
```

Add your credentials and a `PATH`:

```bash
# ~/.config/sortie/.env
ANTHROPIC_API_KEY='sk-ant-api03-abc123...'
SORTIE_JIRA_ENDPOINT='https://mycompany.atlassian.net'
SORTIE_JIRA_API_KEY='deploy-bot@mycompany.com:xyztoken123'
PATH='/Users/deploy/.local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin'
```

Put every value in single quotes. The shell reads this file, and without quotes it interprets characters such as `$`, `&`, and spaces.

A launchd service does not read your shell profile, so it does not get the `PATH` of your terminal. Sortie looks up the agent command in the `PATH` you set here, and the agent and your hooks look up tools such as `git` and `node` in it. To find the directories you need, run this in a terminal with the tools your agent uses:

```bash
which claude git node
```

The `PATH` value must contain the directory of each result. Write full paths, because `~` and `$HOME` do not expand inside single quotes.

Do not pass the file to the service with `--env-file` instead. That flag supplies only `SORTIE_*` [configuration overrides](/reference/environment/#configuration-overrides). The agent does not receive `ANTHROPIC_API_KEY` from it, and `$SORTIE_JIRA_API_KEY` in the workflow file stays empty.

### Write the plist (user agent)

Create `~/Library/LaunchAgents/com.sortie-ai.sortie.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.sortie-ai.sortie</string>

  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>-c</string>
    <string>set -ae; . "$0"; exec "$@"</string>
    <string>/Users/deploy/.config/sortie/.env</string>
    <string>/usr/local/bin/sortie</string>
    <string>/Users/deploy/.config/sortie/WORKFLOW.md</string>
  </array>

  <key>RunAtLoad</key>
  <true/>

  <key>KeepAlive</key>
  <dict>
    <key>SuccessfulExit</key>
    <false/>
  </dict>

  <key>ThrottleInterval</key>
  <integer>10</integer>

  <key>ExitTimeOut</key>
  <integer>125</integer>

  <key>WorkingDirectory</key>
  <string>/Users/deploy/.local/share/sortie</string>

  <key>StandardOutPath</key>
  <string>/Users/deploy/.local/share/sortie/sortie.stdout.log</string>

  <key>StandardErrorPath</key>
  <string>/Users/deploy/.local/share/sortie/sortie.stderr.log</string>

  <key>ProcessType</key>
  <string>Background</string>
</dict>
</plist>
```

Replace `deploy` with your macOS username throughout.

What the keys do:

**`ProgramArguments`**: The shell exports every variable in the env file, then replaces itself with Sortie, so launchd manages the Sortie process directly. If the file is missing or the shell cannot run a line in it, the service exits before Sortie starts and the reason is in `sortie.stderr.log`. Sortie flags go on their own lines between `/usr/local/bin/sortie` and the workflow path.

**`RunAtLoad`**: Starts Sortie when launchd loads the plist, at login or when you run `launchctl bootstrap`.

**`KeepAlive` with `SuccessfulExit` false**: launchd starts Sortie again after it crashes, is killed with `kill -9`, or exits with a non-zero status. A `SIGTERM` makes Sortie exit with status `0`, and `launchctl bootout` also removes the job, so neither restarts it. Agents can keep running after a crash, and the new Sortie can start a second agent in the same workspace. See [how to recover work across restarts](/guides/resume-sessions-across-restarts/).

**`ThrottleInterval`**: launchd starts the job at most once in this many seconds, so a start that keeps failing does not spin.

**`ExitTimeOut`**: How long launchd waits after `SIGTERM` before it sends `SIGKILL`. Set it to cover the bounded waits of Sortie's [shutdown](/reference/cli/#signals), which add up to 125 seconds at the default `agent.stop_grace_ms`, and raise it when you raise that value. A killed Sortie can leave agents running, and the runs it was still draining get no run history row and no retry entry.

**`ProcessType` Background**: launchd applies resource limits to the job so that it does not disturb your work on the Mac.

**`StandardOutPath` and `StandardErrorPath`**: Sortie writes its log to standard error as `key=value` lines. For JSON, add `--log-format` and `json` to `ProgramArguments` as two strings.

### Load and start the service

Load the plist into launchd, which starts Sortie:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.sortie-ai.sortie.plist
```

Check that it runs:

```bash
launchctl print gui/$(id -u)/com.sortie-ai.sortie
```

A running service has a `pid =` line. Apple does not promise the format of this output, so do not parse it in scripts.

To stop the service, run `bootout`, then check that `pgrep` prints nothing, which means Sortie has exited:

```bash
launchctl bootout gui/$(id -u)/com.sortie-ai.sortie
pgrep -lx sortie
```

`pgrep` also lists a Sortie that runs another workflow. The agent is loaded again at your next login.

To apply a change to the plist or the env file, stop the service and run `launchctl bootstrap` again.

### Create the administrator

On a new installation, the dashboard and the API refuse you until an administrator exists. The service prints no setup link, because its standard error is a file. With the service running, ask for one as your own user:

```bash
/usr/local/bin/sortie admin setup-link \
    --env-file ~/.config/sortie/.env \
    ~/.config/sortie/WORKFLOW.md
```

```text
Database: /Users/deploy/.local/share/sortie/sortie.db (a running Sortie uses it)
http://127.0.0.1:7678/ui/setup#<setup-token>
The link works until Sortie starts again. After that, take the token from /Users/deploy/.local/share/sortie/.sortie/sortie.db.setup-token, where the next start with an HTTP port writes it, and put it after the # instead.
It works once, and only while Sortie serves its HTTP port.
It replaces the setup link before it.
```

Open the link and [create the administrator](/guides/set-up-sign-in/#create-the-administrator). If you get no link, see [if there is no link](/guides/set-up-sign-in/#if-there-is-no-link-or-it-does-not-work).

If the Mac is remote, first open a tunnel from your own computer and leave it running, then open the same link there:

```bash
ssh -L 7678:127.0.0.1:7678 you@mac
```

The Mac needs Remote Login turned on. For another port or for access by other people, see [setup on a remote server](/guides/set-up-sign-in/#on-a-remote-server).

An installation that you upgraded has sign-in off and needs none of this until you [turn it on](/guides/turn-on-sign-in/).

### View logs

Follow the log, or search it:

```bash
# Follow the log as Sortie writes it
tail -f ~/.local/share/sortie/sortie.stderr.log

# Find all errors
grep 'level=ERROR' ~/.local/share/sortie/sortie.stderr.log

# Track a specific issue
grep 'issue_identifier=PROJ-42' ~/.local/share/sortie/sortie.stderr.log
```

To see debug records, add `--log-level` and `debug` to `ProgramArguments` as two strings, then stop and load the service again.

### Rotate the logs

launchd does not rotate the log files. It opens them when it starts Sortie, so a file that you rename while Sortie runs keeps receiving the log. Rotate while the service is stopped. This also stops running agents.

```bash
launchctl bootout gui/$(id -u)/com.sortie-ai.sortie
pgrep -lx sortie
```

When `pgrep` prints nothing, move the log aside and start again:

```bash
cd ~/.local/share/sortie
old=sortie.stderr.log.$(date +%F-%H%M%S)
mv sortie.stderr.log "$old"
gzip "$old"
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.sortie-ai.sortie.plist
```

For the system daemon, use the `system` commands, and rename the file in `/var/lib/sortie` with `sudo`.

If you have `/etc/newsyslog.d/sortie.conf`, remove it with `sudo rm /etc/newsyslog.d/sortie.conf`, because it renames a file that Sortie holds open.

{{% /steps %}}

## System daemon variant

A system daemon differs from the user agent in these ways:

1. Place the plist in `/Library/LaunchDaemons/com.sortie-ai.sortie.plist`.
2. Add `UserName` and `GroupName` keys to run as a dedicated user.
3. Use `sudo` for all `launchctl` commands, targeting the `system` domain.

Create a hidden service account with `dscl`. macOS uses UIDs below 500 for system accounts. Pick one that's free (check with `dscl . -list /Users UniqueID | sort -n -k2`):

```bash
sudo dscl . -create /Users/sortie
sudo dscl . -create /Users/sortie UserShell /usr/bin/false
sudo dscl . -create /Users/sortie UniqueID 499
sudo dscl . -create /Users/sortie PrimaryGroupID 20
sudo dscl . -create /Users/sortie NFSHomeDirectory /var/lib/sortie
sudo dscl . -create /Users/sortie RealName "Sortie Service"
sudo dscl . -create /Users/sortie IsHidden 1
```

The account's home is Sortie's state directory because agent CLIs write to their home. Claude Code, for example, keeps its settings and session history in `~/.claude`.

Create the config and state directories:

```bash
sudo mkdir -p /usr/local/etc/sortie
sudo mkdir -p /var/lib/sortie/workspaces
sudo chown -R sortie:staff /var/lib/sortie
```

Copy your workflow file, and set `workspace.root` to `/var/lib/sortie/workspaces` and `db_path` to `/var/lib/sortie/sortie.db` in the copy:

```bash
sudo cp ~/my-project/WORKFLOW.md /usr/local/etc/sortie/WORKFLOW.md
```

Create the env file for the service account:

```bash
sudo touch /usr/local/etc/sortie/env
sudo chmod 600 /usr/local/etc/sortie/env
sudo chown sortie:staff /usr/local/etc/sortie/env
```

The shell that reads the file runs as `sortie`, so that account must own it. With `sudo` and your editor, add the same credentials as in the [user agent's env file](#configure-environment-variables), and these two lines:

```bash
# /usr/local/etc/sortie/env
HOME='/var/lib/sortie'
PATH='/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin'
```

Install the agent and its tools where the `sortie` account can run them, for example with Homebrew. The native Claude Code installer puts `claude` in `~/.local/bin` of the user who runs it, so do not rely on a copy in your own home directory.

Create `/Library/LaunchDaemons/com.sortie-ai.sortie.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.sortie-ai.sortie</string>

  <key>UserName</key>
  <string>sortie</string>

  <key>GroupName</key>
  <string>staff</string>

  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>-c</string>
    <string>set -ae; . "$0"; exec "$@"</string>
    <string>/usr/local/etc/sortie/env</string>
    <string>/usr/local/bin/sortie</string>
    <string>/usr/local/etc/sortie/WORKFLOW.md</string>
  </array>

  <key>RunAtLoad</key>
  <true/>

  <key>KeepAlive</key>
  <dict>
    <key>SuccessfulExit</key>
    <false/>
  </dict>

  <key>ThrottleInterval</key>
  <integer>10</integer>

  <key>ExitTimeOut</key>
  <integer>125</integer>

  <key>WorkingDirectory</key>
  <string>/var/lib/sortie</string>

  <key>StandardOutPath</key>
  <string>/var/lib/sortie/sortie.stdout.log</string>

  <key>StandardErrorPath</key>
  <string>/var/lib/sortie/sortie.stderr.log</string>

  <key>ProcessType</key>
  <string>Background</string>
</dict>
</plist>
```

The plist must be owned by `root` and not writable by group or others. Set that, then load the daemon and check it:

```bash
sudo chown root:wheel /Library/LaunchDaemons/com.sortie-ai.sortie.plist
sudo chmod 644 /Library/LaunchDaemons/com.sortie-ai.sortie.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.sortie-ai.sortie.plist
sudo launchctl print system/com.sortie-ai.sortie
```

To stop it, run `sudo launchctl bootout system/com.sortie-ai.sortie`. The logs are in `/var/lib/sortie`.

On a new installation, ask for the setup link as `sortie`, the account in `UserName`. `sortie admin` refuses other accounts except `root`.

```bash
sudo -u sortie /usr/local/bin/sortie admin setup-link \
    --env-file /usr/local/etc/sortie/env \
    /usr/local/etc/sortie/WORKFLOW.md
```

Open it as for the user agent, through the same SSH tunnel if the Mac is remote.

## Run multiple workflows

Each Sortie process handles one workflow file, so create one plist per workflow:

```text
com.sortie-ai.sortie-billing.plist    ~/.config/sortie/billing/WORKFLOW.md
com.sortie-ai.sortie-platform.plist   ~/.config/sortie/platform/WORKFLOW.md
```

Give each service its own `Label`, `db_path`, `workspace.root`, port, and log files. Keep a separate `.env` next to each workflow file and name it in that service's `ProgramArguments`. In a shared file, a variable such as `SORTIE_DB_PATH` would apply to every service.

A second service on a database that is in use exits with status `1`, and `KeepAlive` keeps starting it. Its log says [which process holds the database](/guides/troubleshoot-common-failures/#a-second-sortie-wont-start).

Each database is a separate installation with its own setup, users, and API tokens. Run `sortie admin setup-link` once per service, with that service's env file and workflow path.

See [How to run multiple workflows](/guides/run-multiple-workflows/) for a worked example.

## Update the binary

The update stops running agents. On the next start, Sortie dispatches their issues again into the same workspaces, and each new agent conversation sees the files the previous one left.

If you upgrade from 1.33.0, read [how to turn on sign-in](/guides/turn-on-sign-in/) first. Some of its steps come before the restart.

The commands are for the user agent.

{{% steps %}}

### Stop Sortie

```bash
launchctl bootout gui/$(id -u)/com.sortie-ai.sortie
pgrep -lx sortie
```

Wait until `pgrep` prints nothing. Every service runs the same binary, so stop each of them, and any `sortie` that you started by hand.

For the system daemon, stop it with `sudo launchctl bootout system/com.sortie-ai.sortie`.

### Copy the database

The new release can change the database so that the old one refuses it. Copy it while Sortie is stopped:

```bash
cd ~/.local/share/sortie
mkdir backup-before-upgrade
cp -p sortie.db* backup-before-upgrade/
```

For the system daemon:

```bash
sudo -u sortie mkdir /var/lib/sortie/backup-before-upgrade
sudo cp -p /var/lib/sortie/sortie.db* /var/lib/sortie/backup-before-upgrade/
```

### Install and start

```bash
curl -sSL https://get.sortie-ai.com/install.sh | sudo sh
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.sortie-ai.sortie.plist
```

To install a binary that you downloaded yourself, replace the first command with `sudo install -m 755 /path/to/sortie-new /usr/local/bin/sortie`. For the system daemon, the second command is `sudo launchctl bootstrap system /Library/LaunchDaemons/com.sortie-ai.sortie.plist`.

### Check the version

```bash
grep 'msg="sortie starting"' ~/.local/share/sortie/sortie.stderr.log | tail -1
```

```text
level=INFO msg="sortie starting" version=<version> workflow_path=/Users/deploy/.config/sortie/WORKFLOW.md server_addr=127.0.0.1:7678
```

For the system daemon, the log is `/var/lib/sortie/sortie.stderr.log`.

{{% /steps %}}

If an upgrade from 1.33.0 has to be undone, follow [go back to the previous version](/guides/turn-on-sign-in/#go-back-to-the-previous-version) with the paths of this page, and pipe the install script to `sudo sh` so that it replaces `/usr/local/bin/sortie`.

For monitoring beyond logs, see [How to monitor with Prometheus](/guides/monitor-with-prometheus/). For CLI flags and signals, see the [CLI reference](/reference/cli/).
