---
title: "How to Turn On Sign-In for an Existing Sortie Installation"
linkTitle: "Turn On Sign-In"
description: "Upgrade a Sortie server that people and scripts already use, give every client an API token, and then require sign-in without cutting off your scripts or colleagues or losing run history."
author: Sortie AI
date: 2026-12-31
weight: 103
url: /guides/turn-on-sign-in/
---
You upgrade an installation from version 1.33.0, give each script its own API token and each colleague a user account, and then create the administrator, which turns sign-in on. Your run history stays, and a copy of the database gives you a way back. Plan for one restart, which stops running agents.

The commands assume that the workflow file and the database are in `/srv/sortie`, and that Sortie serves port 7678.

## What the upgrade changes

After the upgrade, sign-in is still off. The dashboard, the API, and `/metrics` answer callers without a password or token as before, under any host name, until you create the administrator or set `server.allowed_hosts`. Sortie prints no setup link by itself.

A start can log new warnings.

| Log message | What to do |
|---|---|
| `http server serves callers beyond loopback without a credential; complete setup to require one` | Follow the steps below. Sortie logs this when it listens on a non-loopback address, or when `server.public_url` or `server.allowed_hosts` names a host other than `localhost`. |
| `request host is outside the allowlist` with `served=true` | A client used a host name that your configuration does not list, and Sortie served it. Nothing breaks. Turning sign-in on ends access without a password or token under every name. |
| `database file mode lets other local accounts read it; restrict it with chmod 600 unless another account runs sortie stats` | Run `chmod 600` on each file that the message lists, unless another account runs `sortie stats`. |

The dashboard can also show the [exposure banner](/reference/dashboard/#exposure-banner), "Anyone who can reach this address can use Sortie without signing in." It goes away when sign-in is on.

{{< callout type="warning" >}}
Do not add `server.allowed_hosts` to silence the host name warning. Once the key is set, Sortie answers `403` to a caller without a password or token under any name that is not listed.
{{< /callout >}}

## Upgrade and turn sign-in on

Keep the order. HTTPS comes first because these `server` keys need a restart, and the upgrade is already one. Tokens and user accounts come before the administrator because creating the administrator turns sign-in on for every caller at once.

{{< callout type="warning" >}}
Do not add an [`access` block](/guides/declare-service-accounts/) that declares an `admin` account before the last step. It turns sign-in on at the next start.
{{< /callout >}}

{{% steps %}}

### Prepare HTTPS for clients on other machines

Once sign-in is on, a password or token sent over plain HTTP is refused, unless the address is `localhost` or a loopback address such as `127.0.0.1`. By default, nobody can sign in at an address such as `http://build-box:7678`. This applies to API tokens before sign-in is on, too.

If everybody reaches Sortie at `localhost`, on the machine itself or through an SSH tunnel, skip this step.

If a proxy serves HTTPS in front of Sortie, add these keys to the `server` section of your workflow file:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  public_url: https://sortie.example.com
  trusted_proxies: ["127.0.0.1"]
```

`public_url` is the address people use, and setup and invite links start with it. `trusted_proxies` is the address from which Sortie sees the proxy connect, so it is not `127.0.0.1` for a proxy on another machine or in another container. [Find the address of the proxy](/guides/open-sortie-to-other-machines/#find-the-address-of-the-proxy) shows how to look it up.

The proxy has to pass the `Host` header on and send `X-Forwarded-Proto: https`. [Put a proxy in front of Sortie](/guides/open-sortie-to-other-machines/#put-a-proxy-in-front-of-sortie) has the settings for common proxies. If the proxy passes your public name on but is not listed or does not send `X-Forwarded-Proto`, the upgraded Sortie refuses every token and logs `credential refused over insecure transport` with a `remedy`. If the proxy replaces `Host` with `localhost` or a loopback address, Sortie can accept a token that crossed the network over plain HTTP, and logs nothing. So [check the proxy](/guides/open-sortie-to-other-machines/#check-the-proxy) after the upgrade, before you give out tokens.

Point your scripts and scrapers at the HTTPS address now. Version 1.33.0 ignores these keys and keeps working.

If you have no proxy, Sortie can [serve HTTPS itself](/guides/open-sortie-to-other-machines/#serve-https-from-sortie):

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  public_url: https://sortie.example.com:7678
  tls:
    cert_file: /srv/sortie/cert.pem
    key_file: /srv/sortie/key.pem
```

{{< callout type="warning" >}}
Version 1.33.0 ignores `server.tls` and keeps serving plain HTTP. The upgraded Sortie serves HTTPS only on that port, so change every client and [health probe](/guides/open-sortie-to-other-machines/#health-checks) to `https://` at the moment of the upgrade.
{{< /callout >}}

If Prometheus should keep [scraping without a token](/guides/monitor-with-prometheus/#scrape-without-a-token), also set `server.metrics_anonymous: true` now. A scrape by DNS name then needs that name in `server.public_url` or `server.allowed_hosts`. If you set `allowed_hosts`, list every name that your clients use.

### Stop every running Sortie

Stop the service, and any other Sortie that uses this database, including `sortie --once` jobs. Version 1.33.0 lets a second process open the same database, and the upgraded one cannot detect it.

### Copy the database

The database path is in the `database path resolved` line that Sortie logs at start, after `db_path=`. By default it is `.sortie.db` beside the workflow file.

While Sortie runs, recent data sits in `.sortie.db-wal`, with `.sortie.db-shm` beside it. A clean stop folds it into `.sortie.db`. After a crash the `-wal` file can remain, so copy everything whose name starts with the database name:

```bash
cd /srv/sortie
mkdir backup-1.33.0
cp -p .sortie.db* backup-1.33.0/
```

Run this as the account that runs Sortie, or with `sudo`. If your database has another name, use that name in place of `.sortie.db`. In a container, the database has to be on a volume, or the new container starts with an empty one. The copy holds your run history, including text the agents wrote, so give it [the protection a sensitive file needs](/concepts/persistence/#accounts-and-access).

### Upgrade and start Sortie

[Install the new release](/getting-started/installation/) the way you installed the old one, then start Sortie. For a systemd service, see [Update the binary](/guides/run-as-systemd-service/#update-the-binary).

### Give each script and scraper a token

Create a service account for each program, then issue a token. The `viewer` role can read. A program that calls `POST` routes such as `/api/v1/refresh` needs `operator`.

Run `sortie admin` as the account that runs Sortie, with the same environment settings. From another directory, add the path of the workflow file as the last argument. On Windows, stop Sortie before a `sortie admin` command and start it afterwards.

```bash
cd /srv/sortie
sortie admin service-account create --role viewer prometheus
sortie admin token create --name scrape prometheus
```

```text
prometheus has the role viewer.
sortie_sa_<48 hexadecimal digits>
The token has the ID <token ID>.
Sortie does not show it again.
```

Store the token in the client's secret store, and let the client send it in the header `Authorization: Bearer <token>`. [Create API tokens](/guides/create-api-tokens/#create-a-token) shows how to write a token to a file, limit it, and use it in a CI job. For Prometheus, [add the token to the scrape job](/guides/monitor-with-prometheus/#store-a-token-for-prometheus).

Run each client after you change it. Sortie answers `401` to a token it does not know, even while sign-in is off. Do not try the token by hand, because that counts as a use and spoils the next check.

If your proxy asks for its own password, a script cannot send that password and a token together. [Let the proxy pass requests that carry a token](/guides/open-sortie-to-other-machines/#if-your-proxy-asks-for-a-password), but only after the upgrade, because version 1.33.0 does not check tokens.

### Check that each token is in use

```bash
sortie admin token list prometheus
```

```text
ID          NAME    ROLE CAP  STATE   EXPIRES  LAST USED             CREATED
<token ID>  scrape  none      active  never    2026-12-31T01:32:00Z  2026-12-31T01:20:11Z
```

`never` under `LAST USED` means that Sortie has not accepted the token from any client yet. The client may not send it, or may send it over plain HTTP. [Check that the program uses it](/guides/create-api-tokens/#check-that-the-program-uses-it) lists the causes. Fix this before you create the administrator, or the client fails when sign-in turns on. A scraper that `server.metrics_anonymous` serves needs no token and stays at `never`.

### Give each colleague a user account

Invite the people who use the dashboard now, so that they have a password before sign-in turns on:

```bash
sortie admin user create --role operator ben
sortie admin user invite ben
```

```text
ben has the role operator.
https://sortie.example.com/ui/invite#<token>
The link works until 2027-01-01T01:37:34Z.
It works once, and only while Sortie serves its HTTP port.
```

Send each person their link. They open it and set a password while sign-in is still off. Without `server.public_url`, the command prints only the path, so put the address people use in front of it.

`operator` lets them do what they can do today. `--role admin` is refused until the first administrator exists. Do not create an account under your own name, because the setup link in the next step creates yours and refuses a name that is taken. See [How to manage users](/guides/manage-users/) for roles and links.

### Create the administrator

{{< callout type="warning" >}}
This turns sign-in on immediately, and an API call without a session or a token gets `401`. A colleague who has set a password keeps the session in that browser or signs in with the password. A colleague who has not is cut off until they use an invite link.
{{< /callout >}}

```bash
sortie admin setup-link
```

```text
https://sortie.example.com/ui/setup#<setup token>
The link works until 2027-01-01T01:32:03Z.
It works once, and only while Sortie serves its HTTP port.
It replaces the setup link before it.
```

Open the link in a browser, then choose a user name and a password of at least 15 characters. Without `server.public_url`, the link carries the listen address from your configuration. Pass `--base-url` with the address you use if that is different.

### Confirm the result

A call without a token now fails:

```bash
curl https://sortie.example.com/api/v1/state
```

```json
{"error":{"code":"authentication_required","message":"This request needs a valid credential. Sign in on the dashboard, or send an API token in the Authorization header as a bearer token."}}
```

The [same call with a token](/guides/create-api-tokens/#send-a-request) returns the state. `/metrics` also needs a token unless `server.metrics_anonymous` is `true`. If Prometheus lost its target, see [If the target is down](/guides/monitor-with-prometheus/#if-the-target-is-down). The health probes `/livez` and `/readyz` stay open.

{{% /steps %}}

## Go back to the previous version

Version 1.33.0 refuses a database that the upgraded Sortie has opened. It exits with `failed to migrate database` and `refusing to run against a newer schema`. So you need the copy from before the upgrade.

Going back discards everything recorded since the copy, including run history, users, and tokens.

Stop every running Sortie. Then replace the database with the copy. Remove the `-wal` and `-shm` files too, because they belong to the newer database.

```bash
cd /srv/sortie
rm -f .sortie.db .sortie.db-wal .sortie.db-shm
cp -p backup-1.33.0/.sortie.db* .
```

These paths are those of the example in [Copy the database](#copy-the-database). Use your own database path and the directory that holds your copy. A [systemd service](/guides/run-as-systemd-service/#update-the-binary) keeps its database at `/var/lib/sortie/sortie.db` and its copy in a directory under `/var/backups`:

```bash
backup=/var/backups/sortie-<date and time>
sudo rm -f /var/lib/sortie/sortie.db /var/lib/sortie/sortie.db-wal /var/lib/sortie/sortie.db-shm
sudo sh -c "cp -p '$backup'/sortie.db* /var/lib/sortie/"
```

A [launchd service](/guides/run-as-launchctl-service/#copy-the-database) keeps its copy in `backup-before-upgrade`, inside the directory of the database.

Install version 1.33.0 and start it. With the install script:

```bash
curl -sSL https://get.sortie-ai.com/install.sh | sh -s -- --version 1.33.0
```

If `sortie` is in `/usr/local/bin`, as for a systemd or launchd service, put `sudo` before `sh`. Without it, the script installs 1.33.0 in your home directory and the service keeps the newer binary.

You can leave the new `server` keys in place, and scripts can keep sending their tokens, because version 1.33.0 ignores both. If you added `server.tls`, change your clients back to `http://`. If you changed a proxy to let tokens through without its password, or removed that password, undo the change first, because version 1.33.0 has no sign-in.

## Turn sign-in off and on again

On Linux and macOS, `auth off` needs Sortie running. On Windows, stop Sortie first.

```bash
sortie admin auth off
```

```text
Authentication is off.
Callers without a credential are now served only if the database is older than authentication, or with server.trust_network: true.
```

What a caller without a password or token gets depends on where the database began:

- An installation that you upgraded serves such callers again.
- An installation that began with a release that has sign-in keeps answering them `401`. To serve them, set [`server.trust_network: true`](/guides/set-up-sign-in/#skip-setup-on-a-machine-only-you-use) and restart.

For `/metrics` and for a caller with an ended session or an invalid token, see [callers without a credential](/reference/authentication/#callers-without-a-credential).

Users and tokens stay. To turn sign-in on again:

```bash
sortie admin auth on
```

```text
Authentication is on.
```

## Give each Sortie its own database

One running Sortie uses a database at a time. A second one waits a few seconds, then exits with status `1` and says who holds the database. Two processes on one database [would dispatch the same issue](/concepts/persistence/#one-sortie-per-database).

The message looks like this:

```text
Another project is using this database, so this one did not start.
  Database: /srv/sortie/.sortie.db
  Used by:  file, /srv/sortie/WORKFLOW.md, process 3049840 on build-box
  This one: file, /srv/sortie/REVIEW.md
Give this project its own database: set db_path in the settings at the top of REVIEW.md, for example db_path: .sortie-REVIEW.db, and start it again.
```

| Cause | Fix |
|---|---|
| Two workflow files in one directory. Both default to `.sortie.db`. | Set `db_path` in one of them. |
| `SORTIE_DB_PATH` is exported in a shell or a shared environment file. It overrides `db_path`. | Set it for each process separately, or unset it and use `db_path`. |
| `sortie --once` runs while the service runs on the same database. | Stop the service for that run. Give the `--once` command its own database only if it selects other issues. |
| A replacement starts before the old process has ended. | Wait until the old process has ended, which can take about two minutes, then start the new one. |

For a second project, set the key at the top level of its workflow file:

```yaml {filename="REVIEW.md (front matter)"}
db_path: .sortie-REVIEW.db
```

If both serve a port on one machine, also give the second one its own, with `server.port` or `--port`. If two processes work on the same project, give them separate databases only if they select different issues. Otherwise the same issues run twice.

A new database starts empty. Earlier runs stay in the old one, and users and tokens do too. Unless `server.trust_network` is `true`, the new installation has to be [set up](/guides/set-up-sign-in/), and programs that call its API are refused until they have a token from it.

`sortie validate`, `sortie stats`, and `--dry-run` work beside a running Sortie.

{{< callout type="warning" >}}
The check cannot see every second process. Do not share one database between Windows and WSL, between hard links to the same file, or with a Sortie 1.33.0 that is still running. For the other cases, see [one Sortie per database](/reference/state-machine/#one-sortie-per-database).
{{< /callout >}}
