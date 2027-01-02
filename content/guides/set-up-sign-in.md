---
title: "How to Set Up Sign-In for Sortie"
linkTitle: "Set Up Sign-In"
description: "Create the first administrator account for the Sortie dashboard and API, whether Sortie runs in a terminal, as a service, in Docker, in Kubernetes, or on a remote server."
author: Sortie AI
date: 2026-12-31
weight: 102
url: /guides/set-up-sign-in/
---
Create the first administrator of a new installation and sign in to the dashboard. You open a one-time setup link, choose a name and a password, and sign-in is on. If nobody else uses the machine, you can [skip setup](#skip-setup-on-a-machine-only-you-use) instead.

{{< callout type="warning" >}}
If scripts or people already use your installation, follow [how to turn on sign-in for an existing installation](/guides/turn-on-sign-in/) instead. Creating the administrator turns sign-in on at once, and an API call without a session or a token then gets `401`.
{{< /callout >}}

Until then the dashboard shows **Sortie is not set up yet**, and the API answers `401`, on the same machine too. The health probes `/livez` and `/readyz` and the metrics at `/metrics` still answer. Sortie works on issues without waiting for setup.

## Get the setup link

Find the way you run Sortie, then [create the administrator](#create-the-administrator). A setup link works once. A new start of Sortie replaces an unused link, so use the newest one.

### In a terminal

The start prints the link among the log lines:

```text
No administrator exists. Create one with this link. It works once, and the next start replaces it.
http://127.0.0.1:7678/ui/setup#<setup-token>
```

If the link has scrolled away, leave Sortie running. In a second terminal, in the directory of your `WORKFLOW.md`, print a new one:

```bash
sortie admin setup-link
```

The link is the line of the output that starts with `http`. It replaces the one before it. If your workflow file is elsewhere, add its path at the end of the command. If you set `SORTIE_DB_PATH` for Sortie, set it in the second terminal too.

Sortie prints the link only when its standard error is a terminal. If you redirect it to a file or a pipe, run `sortie admin setup-link`.

On Windows, `sortie admin` works only while Sortie is stopped, and then refuses `setup-link` on a new installation unless `SORTIE_SETUP_TOKEN` holds an unused value. Use the link from the start, or the [setup file](#use-the-setup-file).

### As a systemd service

A service prints no link. Ask for one as the account that runs the service:

```bash
sudo -u sortie /usr/local/bin/sortie admin setup-link \
    --env-file /etc/sortie/env \
    /etc/sortie/WORKFLOW.md
```

The names and paths are those of the [systemd guide](/guides/run-as-systemd-service/). The command has to find the same database as the service. `--env-file` passes it the `SORTIE_*` variables of the service, such as `SORTIE_DB_PATH`.

### As a launchd service

For a user agent set up as in the [launchctl guide](/guides/run-as-launchctl-service/), run:

```bash
/usr/local/bin/sortie admin setup-link \
    --env-file ~/.config/sortie/.env \
    ~/.config/sortie/WORKFLOW.md
```

For a system daemon, run the command as the account named in `UserName`, with the workflow path from your property list:

```bash
sudo -u sortie /usr/local/bin/sortie admin setup-link /usr/local/etc/sortie/WORKFLOW.md
```

If the service gets `SORTIE_*` variables from a file, add `--env-file` with its path before the workflow path.

### In a Docker container

{{< callout type="warning" >}}
Keep the database on a volume. A new container without one is a new installation, with no administrator.
{{< /callout >}}

For a container named `sortie` that has its workflow file in the working directory, as in the [Docker examples](https://github.com/sortie-ai/sortie/tree/main/examples/docker), run:

```bash
docker exec sortie sortie admin setup-link
```

The link names port `7678`, so publish the port on your own machine with `-p 127.0.0.1:7678:7678`. Sortie has to listen on `0.0.0.0` inside the container, which the example images do. If you publish another port, say which one:

```bash
docker exec sortie sortie admin setup-link --base-url http://localhost:8080
```

A container started with `-t` also prints the link at start, and `docker logs` keeps it. Anyone who can read the logs can use it before you do.

### In Kubernetes

With the manifests from the [Kubernetes guide](/guides/deploy-sortie-to-kubernetes/), issue the link inside the pod:

```bash
kubectl exec deploy/sortie -- sortie admin setup-link /home/sortie/config/WORKFLOW.md
```

The link points to `localhost:7678`. Forward that port from your machine and leave the command running while you open the link:

```bash
kubectl port-forward service/sortie 7678:7678
```

Those manifests keep the database on a PersistentVolumeClaim. A pod that keeps it in storage that goes away with the pod asks for setup again.

### On a remote server

On your own machine, open an SSH tunnel to the server and leave it running:

```bash
ssh -L 7678:127.0.0.1:7678 you@server
```

Get the link on the server in the way that matches how Sortie runs there, then open it in the browser on your own machine. If port `7678` is taken on your machine, use another one, such as `-L 8080:127.0.0.1:7678`, and change the port in the link before you open it. If only you need access, you can keep [using the tunnel](/guides/open-sortie-to-other-machines/#use-an-ssh-tunnel) after setup.

A link to the server's own address over plain HTTP does not work, because Sortie refuses a setup link and a password sent that way. If Sortie already has an HTTPS address that works, issue the link for it:

```bash
sortie admin setup-link --base-url https://sortie.example.com
```

`--base-url` changes only the address written in the link. You can leave it out if `server.public_url` is set. To give other people access, [put a proxy in front of Sortie](/guides/open-sortie-to-other-machines/#put-a-proxy-in-front-of-sortie) or [serve HTTPS from Sortie](/guides/open-sortie-to-other-machines/#serve-https-from-sortie). Both set `server.public_url`, so later links carry the HTTPS address.

## Create the administrator

Open the link in a browser. Enter a name and a password of 15 to 256 characters, then select **Create administrator**. The [rules for names and passwords](/reference/authentication/#names-and-passwords) list the rest.

It worked when the dashboard opens and the **Account** menu at the top shows your name. From now on, the dashboard and the API ask every caller to sign in or to send a token.

Keep using the host name that was in the link. A browser treats `127.0.0.1` and `localhost` as separate sites, so signing in on one does not sign you in on the other.

Next, you can [invite other people](/guides/manage-users/). If they use other machines, [give them an HTTPS address](/guides/open-sortie-to-other-machines/) first.

Scripts that call the API need a token, so [create one for each program](/guides/create-api-tokens/#create-a-token). Prometheus gets `401` from `/metrics` until you [give it a token](/guides/monitor-with-prometheus/#store-a-token-for-prometheus) or [open the metrics](/guides/monitor-with-prometheus/#with-sign-in-on).

## If there is no link or it does not work

| What you see | What to do |
|---|---|
| **This setup link no longer works** | The link was used or replaced. If an administrator exists, sign in. Otherwise get a new link. |
| No link and no setup file | Sortie runs without an HTTP port. This happens with `--port 0` or `server.port: 0`, and when the default port `7678` is taken. Start it on a free port with `--port` or `server.port`. |
| **This address is not allowed yet** | You opened a host name that Sortie does not accept. Add the lines from the screen to the workflow file and restart Sortie. |

For a lost link after an upgrade, or a forgotten password, see [how to recover access](/guides/recover-access/#the-setup-link-is-lost).

## Use the setup file

A start on a new installation also writes the token of the link to a file beside the database. The file is `.sortie/<database file name>.setup-token`. On Linux and macOS, only its owner can read it. For who can read it on Windows, see [files beside the database](/reference/authentication/#files-beside-the-database). Use the file if you cannot run `sortie admin`, or on Windows.

The log names the file and the page:

```text
level=INFO msg="no administrator exists; put the token from the setup file after the # of the setup page, or run sortie admin setup-link" setup_file=/var/lib/sortie/.sortie/sortie.db.setup-token setup_page=http://127.0.0.1:7678/ui/setup
```

Read the file, then open the address in `setup_page` followed by `#` and the token. `sortie admin setup-link` removes this file, so after you run it, use the link it printed.

## Set up without a browser

If only programs need access for now, you need no administrator. [Declare a service account](/guides/declare-service-accounts/) in the workflow with the role `viewer` for a program that reads, or `operator` for one that also triggers work. On a new installation without `server.trust_network`, its token works while sign-in is off, and a caller without a token gets `401` from the dashboard data and the API. `/metrics` is still served without a token under an [accepted host name](/reference/authentication/#callers-without-a-credential). The installation keeps waiting for its first administrator, so a person can use a setup link later, and the program's token keeps working.

Declare an `admin` account when a program has to manage users or service accounts, or when sign-in has to be on from the first start. With sign-in on, `/metrics` needs a credential too unless `server.metrics_anonymous` is `true`. No setup link follows. To let a person sign in later, run `sortie admin user create --role admin NAME` and send them the link from `sortie admin user invite NAME`.

The steps below create a person's account as the first administrator.

To automate an installation, choose the setup token yourself and set it as `SORTIE_SETUP_TOKEN` in the environment of the Sortie process. It needs 32 to 256 characters from `A-Z`, `a-z`, `0-9`, and `-._+/=`. While no administrator exists, a value that breaks this rule stops the start with an error.

```bash
export SORTIE_SETUP_TOKEN="$(openssl rand -hex 32)"
sortie WORKFLOW.md
```

Sortie reads this variable from the process environment only. A file passed with `--env-file` or `SORTIE_ENV_FILE` does not supply it. A file that the service loads into its environment does, such as the `EnvironmentFile` of a systemd unit or the env file in the [launchctl guide](/guides/run-as-launchctl-service/). Hooks and agents do not receive it.

Once Sortie serves its port, create the administrator with one request, from a shell that holds the same token:

```bash
curl -i http://localhost:7678/api/v1/auth/exchange \
    -H 'Content-Type: application/json' \
    --data @- <<EOF
{"token": "$SORTIE_SETUP_TOKEN", "name": "alex", "password": "$ADMIN_PASSWORD"}
EOF
```

Set `ADMIN_PASSWORD` to 15 to 256 characters first. Success is `204 No Content`. Send the request to `localhost` on the machine that runs Sortie, or to its HTTPS address.

Until an administrator exists, a start with the same value keeps the same token. If the value was used before, Sortie generates another token and logs a warning. For a start without an HTTP port or on an upgraded database, see [setup variables](/reference/environment/#setup-variables).

## Skip setup on a machine only you use

Add this to the front matter of your workflow file, then restart Sortie:

```yaml
server:
  trust_network: true
```

Sortie then serves callers without a password or token.

{{< callout type="warning" >}}
Anyone who can reach the port can use the dashboard and act through the API with the role `operator`. That includes other accounts on the same machine. If Sortie listens beyond `127.0.0.1`, or a container publishes its port beyond your machine, it includes other people on the network. Read [what you assert when you set this](/concepts/security/#before-sign-in-is-on).
{{< /callout >}}

A start can still print a setup link, which you can ignore. A caller without a password or token has to use an IP address, `localhost`, or a host name listed in `server.allowed_hosts` or `server.public_url`.

The setting has no effect while sign-in is on, so it does not open an installation that has an administrator. See [how to turn sign-in off and on again](/guides/turn-on-sign-in/#turn-sign-in-off-and-on-again).
