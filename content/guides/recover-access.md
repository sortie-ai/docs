---
title: "How to Get Back into Sortie When You Are Locked Out"
linkTitle: "Recover Access"
description: "Regain administrator access to a Sortie server after a lost setup link, a forgotten password, or a disabled administrator, using a command on the machine that runs it."
author: Sortie AI
date: 2026-12-31
weight: 105
url: /guides/recover-access/
---

Run a `sortie admin` command on the machine that runs Sortie. It prints a single-use link, and you set a password through that link.

| What you see | Go to |
|---|---|
| The page says "Sortie is not set up yet", or you lost the setup link | [The setup link is lost](#the-setup-link-is-lost) |
| You forgot your password, or the only administrator can't sign in | [A password is forgotten](#a-password-is-forgotten) |
| An administrator was disabled, or `sortie admin` says `The user is disabled.` | [Every administrator is disabled](#every-administrator-is-disabled) |
| `setup-link` says `An administrator exists.` and no person can sign in as one | [Only a service account is an administrator](#only-a-service-account-is-an-administrator) |
| The command itself fails | [The command is refused](#the-command-is-refused) |

## Who can run sortie admin

Run it as the account that runs Sortie, or as `root`. Another account is refused.

{{< callout type="warning" >}}
Access to the machine is what gives this right. Nobody can get back in from the browser alone, and whoever controls the host can make themselves an administrator. This is why [the command asks for no password](/concepts/security/#control-of-the-host-is-administrator-control).
{{< /callout >}}

The command needs **the same settings as the service**, so that it finds the same database. Give it:

- the workflow file, unless it is `./WORKFLOW.md` in the directory you run from
- the `--env-file` file that the service uses, if it uses one
- the `SORTIE_*` variables of the service, such as `SORTIE_DB_PATH`
- any variable that `db_path` in the workflow file refers to, and the same home directory if `db_path` starts with `~`

{{< callout type="warning" >}}
With wrong settings the command can open another database that exists on the machine, and report success. The links it prints then don't work. Run `sortie admin user list` first and check that you see the names you expect. Also compare the file in its `Database:` line with `db_path` in the Sortie log record `database path resolved`.
{{< /callout >}}

Flags such as `--env-file` and `--role` go **before** the user name. The [`sortie admin` reference](/reference/cli/#admin) lists the flags of each command.

The commands below are written as `sortie admin ...`. Add what your installation needs, as shown here for `user list`. Keep Sortie running while you use them, except [on Windows](#on-windows).

### systemd service

With the layout from [the systemd guide](/guides/run-as-systemd-service/):

```bash
sudo -u sortie /usr/local/bin/sortie admin user list --env-file /etc/sortie/env /etc/sortie/WORKFLOW.md
```

`sudo` drops your environment. If the unit file sets variables with `Environment=` lines, or the workflow file refers to variables from the env file in `db_path`, pass them with `sudo -u sortie env NAME=value /usr/local/bin/sortie ...`. `--env-file` reads only the `SORTIE_*` variables for this command.

### launchd service

With the user agent from [the launchctl guide](/guides/run-as-launchctl-service/), run this as your own user:

```bash
sortie admin user list --env-file ~/.config/sortie/.env ~/.config/sortie/WORKFLOW.md
```

For a system daemon, start the command with `sudo -u sortie /usr/local/bin/sortie` and use the paths from its plist. If the plist sets variables under `EnvironmentVariables`, set the same ones.

### Container

```bash
docker exec CONTAINER sortie admin user list /home/sortie/WORKFLOW.md
```

`docker exec` gets the variables that the container was started with. It needs no shell in the image. Use the path of the workflow file inside your container.

### Kubernetes pod

With the Deployment from [the Kubernetes guide](/guides/deploy-sortie-to-kubernetes/):

```bash
kubectl exec deploy/sortie -- sortie admin user list /home/sortie/config/WORKFLOW.md
```

## Open the link

A setup link contains the address Sortie listens on, or `server.public_url` if you set it. A reset or invite link is a path alone, such as `/ui/reset#TOKEN`, when `server.public_url` is not set. Put the address of Sortie in front of it.

Sortie accepts a password over HTTPS, or at `localhost`. If Sortie serves plain HTTP on a remote server, open a tunnel from your computer, then open `http://localhost:7678/...` there:

```bash
ssh -L 7678:localhost:7678 you@server
```

For a pod, `kubectl port-forward deploy/sortie 7678:7678` does the same. Replace `7678` if Sortie uses another port. If the port is taken on your computer, [Use an SSH tunnel](/guides/open-sortie-to-other-machines/#use-an-ssh-tunnel) shows the command.

## The setup link is lost

This applies while no administrator exists. Make sure Sortie is running, then print a new link:

```bash
sortie admin setup-link
```

```text
http://127.0.0.1:7678/ui/setup#TOKEN
The link works until Sortie starts again. After that, take the token from /var/lib/sortie/.sortie/sortie.db.setup-token, where the next start with an HTTP port writes it, and put it after the # instead.
It works once, and only while Sortie serves its HTTP port.
It replaces the setup link before it.
```

On a new installation, the command is refused while Sortie is stopped, unless `SORTIE_SETUP_TOKEN` holds an unused value.

On an installation that existed before sign-in, the output says `The link works until` followed by a time 24 hours ahead. A restart does not replace that link.

[Open the link](#open-the-link) and create the administrator. You are in when `sortie admin user list` shows your name with the role `admin` and the state `enabled`.

## A password is forgotten

This works for any enabled user, including the only administrator. Find the name, then print a reset link:

```bash
sortie admin user list
```

```text
NAME   ROLE   STATE
alice  admin  enabled
```

```bash
sortie admin user reset alice
```

```text
/ui/reset#TOKEN
The link works until 2027-01-01T01:31:17Z.
It works once, and only while Sortie serves its HTTP port.
This is a path alone. Put the address people use to reach Sortie in front of it, or set server.public_url.
```

[Open the link](#open-the-link), enter a new password of 15 to 256 characters, and select **Set password and sign in**. You are in when the dashboard opens.

The old password works until the link is used. Using it ends the user's other sessions and revokes their [personal API tokens](/guides/create-personal-api-tokens/), so any script that used one needs a new token. The link works even while Sortie refuses sign-ins after failed tries. Running the command again replaces the unused link.

If you are resetting the password for somebody else, send them the link. For the day-to-day procedure, see [Reset a password](/guides/manage-users/#reset-a-password).

## Every administrator is disabled

`sortie admin` and the API refuse to disable or demote the last enabled administrator, but an [`access` block](/guides/declare-service-accounts/) in the workflow can. List both kinds of account:

```bash
sortie admin user list
sortie admin service-account list
```

- A user with the role `admin` and the state `enabled` can get in. [Reset that password](#a-password-is-forgotten).
- If only a service account has `admin` and is `enabled`, [add a new administrator](#only-a-service-account-is-an-administrator).
- If neither list shows an `enabled` account with the role `admin`, a change to the `access` block took the last one away. Sign-in stays on, and each start logs `no administrator remains and authentication stays on`. With Sortie running, [print a setup link](#the-setup-link-is-lost) and create an administrator under a name that no user has had.

To give a declared account its role back instead, restore it in the block, raise `revision`, and restart Sortie. If its entry had been removed, its clients need new token values.

A disabled user can't be brought back, and its name stays taken. Choose a new name for the person.

## Only a service account is an administrator

`sortie admin setup-link` does not help here, also when the service account comes from an [`access` block](/guides/declare-service-accounts/). Create a user with the role `admin` under a name that no user has had, then print an invite link:

```bash
sortie admin user create --role admin bob
```

```text
bob has the role admin.
```

```bash
sortie admin user invite bob
```

```text
/ui/invite#TOKEN
The link works until 2027-01-01T01:31:28Z.
It works once, and only while Sortie serves its HTTP port.
This is a path alone. Put the address people use to reach Sortie in front of it, or set server.public_url.
```

If the person already exists as an enabled user with another role, run `sortie admin user set-role --role admin NAME` instead, then [reset the password](#a-password-is-forgotten) if they don't know it.

[Open the link](#open-the-link) and set a password. You are in when the dashboard opens.

## On Windows

On Windows, `sortie admin` can't talk to a running Sortie. **Stop Sortie, run the command with the same settings, and start Sortie again.** Use an account that can open the database files. The link works once Sortie serves its port again.

Stopping Sortie also stops its running agents. Their issues are dispatched again after the start.

A lost setup link on a new installation is the exception. Keep Sortie running and take the token from the setup file, which is in the `.sortie` folder next to the database, under the database file name followed by `.setup-token`. Open `/ui/setup#TOKEN` at the address of Sortie.

## The command is refused

Each of these messages means that nothing changed.

| The message contains | Cause and remedy |
|---|---|
| `there is no database at` | The settings point somewhere else. Pass the workflow file, `--env-file`, and variables of the service. |
| `env file` and `does not exist` | Correct the `--env-file` path, or leave the flag out. |
| `Sortie serves no HTTP port now` | Start Sortie on a port, then [get the link](#the-setup-link-is-lost). On Windows, use the setup file, as under [On Windows](#on-windows). |
| `workflow file not found` | Pass the path of the workflow file. With `permission denied`, change the account. |
| `no user is named` | Check the spelling with `sortie admin user list`. If the list is wrong too, the command opened another database. |
| `no permission to read` or `permission denied` | Run as the account that runs Sortie, or as `root`. |
| `too many arguments` | Move the flags before the user name. |
| `another Sortie is using this database and does not answer commands` | Sortie may be starting or stopping, so try again. On Windows, stop it first. On Linux and macOS, look in its log for `host socket is unavailable`, which names the cause. To recover now, stop Sortie, run the command, and start it again. For a lost setup link, the message names the setup file. Use that file instead. |
| `is not ready for this release of Sortie` | Start this release of Sortie once, then run the command again. |
| `was last used by a newer release of Sortie` | Run the command with the newer release. |

A log error such as `socket path is 128 bytes long` means that the directory of the database has too long a path. The limit for the whole socket path is 107 bytes on Linux and 103 on macOS. To use `sortie admin` while Sortie runs, keep the database in a shorter directory. Changing `db_path` alone starts an empty database, so stop Sortie and move the database file, together with any file beside it that ends in `-wal` or `-shm`.

If the command worked but the page says "This link no longer works" or "This setup link no longer works", the link was used, was replaced, or has expired. If it is a new link, check that the command and the running Sortie use the same database.

For other sign-in errors, see [How to troubleshoot common failures](/guides/troubleshoot-common-failures/).
