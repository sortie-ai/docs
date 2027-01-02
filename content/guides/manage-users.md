---
title: "How to Manage Sortie Users and Roles"
linkTitle: "Manage Users"
description: "Add people to Sortie, choose what each one may do, send them an invite link, reset a password, change a role, and disable an account from the command line or the API."
author: Sortie AI
date: 2026-12-31
weight: 104
url: /guides/manage-users/
---
Give a colleague their own sign-in, and later reset their password, change their role, or shut their account. Each task below uses `sortie admin` on the server, and [the API](#manage-users-through-the-api) does the same from a script.

You need [sign-in set up](/guides/set-up-sign-in/) with an administrator account. Run `sortie admin` on the machine that runs Sortie, with the same workflow file and settings; [who can run it](/guides/recover-access/#who-can-run-sortie-admin) has the details. On Windows, stop Sortie first.

The commands read `./WORKFLOW.md`. To use another file, put its path after the name. Flags such as `--role` go before the name.

## Choose a role

| Role | What the person can do |
|---|---|
| `viewer` | Open the dashboard and read every screen. |
| `operator` | Everything a viewer can, and use **Acknowledge**, **Retry now**, **Check now**, and **Refresh now**. |
| `admin` | Everything an operator can, and manage users, service accounts, and their [API tokens](/guides/create-api-tokens/) with `sortie admin` or the API. |

Any signed-in user can also create [personal API tokens](/guides/create-personal-api-tokens/) with no more than their own role. For the API requests that each role allows, see [roles](/reference/authentication/#roles). Before you give out `admin`, know that [an administrator can take over any account](/concepts/security/#what-sign-in-does-not-protect).

## Add a user

{{% steps %}}

### Create the user

```bash
sortie admin user create --role operator ana
```

```text
ana has the role operator.
```

The user has no password yet. A name can't be changed later, so check the spelling.

### Issue the invite link

```bash
sortie admin user invite ana
```

```text
/ui/invite#<token>
The link works until 2027-01-01T01:31:01Z.
It works once, and only while Sortie serves its HTTP port.
This is a path alone. Put the address people use to reach Sortie in front of it, or set server.public_url.
```

The link is the only line on standard output, so a script can capture it.

### Send the link

Sortie sends no email. Put your address in front of the path, for example `https://sortie.example.com/ui/invite#<token>`, and pass it on yourself. If you set `server.public_url` in the workflow file and restart Sortie, the command prints the whole link.

{{< callout type="warning" >}}
Whoever uses the link first sets the password. Send it over a channel that only this person reads, such as a direct message, and not to a team channel. [The link is the whole credential](/concepts/security/#what-sign-in-does-not-protect).
{{< /callout >}}

{{% /steps %}}

Tell the person what to expect. The link opens **Set your password** with their name filled in. They type a password of 15 to 256 characters, select **Set password and sign in**, and land on the dashboard.

### If the link reached the wrong person

If nobody has used it, run `sortie admin user invite ana` again. The new link replaces the old one.

If somebody has already used it, your colleague sees **This link no longer works**, and a stranger may be signed in as them. You have these options:

- To cut the stranger off at once, [disable the user](#disable-a-user) and create another one under a different name.
- To keep the name, [reset the password](#reset-a-password). The stranger can still sign in until your colleague uses the new link, so ask them to do it right away. Using it also revokes the personal tokens that the stranger may have created.

If the account had the `admin` role, the stranger could have done anything an administrator can, including signing in as other users. Disabling that one user doesn't undo it, so also work through the [steps for a leaked `admin` token](/guides/create-api-tokens/#if-the-token-had-the-admin-role).

## Reset a password

Use this when somebody forgets their password or somebody else may know it.

```bash
sortie admin user reset ana
```

```text
/ui/reset#<token>
The link works until 2027-01-01T01:31:01Z.
It works once, and only while Sortie serves its HTTP port.
This is a path alone. Put the address people use to reach Sortie in front of it, or set server.public_url.
```

Send it the same way as an invite link. The person chooses the new password on the **Set a new password** page.

The old password, open sessions, and personal API tokens keep working until the link is used. Using it ends every session of that user and revokes all their personal tokens, so tell them to [create new ones](/guides/create-personal-api-tokens/) for their scripts. Service account tokens are not affected. If an account must stop working now, [disable it](#disable-a-user) instead.

If only one of the person's tokens leaked, ask them to [revoke it](/guides/create-personal-api-tokens/#list-and-revoke-your-tokens), or run `sortie admin personal-token list ana` and `sortie admin personal-token revoke ana TOKEN-ID` on the server. The API has no route with which an administrator revokes another user's personal token.

If you are the one who is locked out, see [a password is forgotten](/guides/recover-access/#a-password-is-forgotten).

## Change a role

Sortie refuses to demote the last administrator. That rule also counts an administrator who has not set a password yet, and a service account with `admin`. Before you demote an administrator, yourself included, make sure another person can sign in as one.

```bash
sortie admin user set-role --role viewer ana
```

```text
ana has the role viewer.
```

The change applies from the person's next request. They stay signed in, and each of their [personal API tokens](/guides/create-personal-api-tokens/) now grants the new role, or the token's own role if that is lower.

## Disable a user

{{< callout type="warning" >}}
Disabling is final. You can't enable the user again, and no new user can take the name.

Sortie refuses to disable the last administrator, but the rule also counts an administrator who has not set a password yet, and a service account with `admin`. Before you disable an administrator, make sure another person can sign in as one.
{{< /callout >}}

```bash
sortie admin user disable ana
```

```text
ana is disabled.
```

The user's sessions, personal API tokens, and unused links end at once, and their open dashboard stops receiving updates.

## See who has access

```bash
sortie admin user list
```

```text
NAME   ROLE      STATE
ana    operator  enabled
maria  admin     enabled
```

Disabled users stay in the list. [Service accounts](/guides/create-api-tokens/), which programs use, have their own list, `sortie admin service-account list`.

## Manage users through the API

A script needs an API token with the `admin` role. Your browser's sign-in does not carry over to `curl`. An administrator's own [personal token](/guides/create-personal-api-tokens/) works in these requests. For a script that should not depend on one person, create a service account and a token on the server:

```bash
sortie admin service-account create --role admin user-admin
(umask 077; sortie admin token create --name provisioning --expires-at 2027-06-30T00:00:00Z user-admin > admin-token)
```

The file `admin-token` holds the token, and only your account can read it. Sortie doesn't show the token again.

{{< callout type="warning" >}}
This token can do what an administrator does through the API. It can create administrators, issue a reset link for any user, and create more tokens, so whoever holds it can take over any account. Set an expiry. If the token leaks, [revoke it and look for access its holder created](/guides/create-api-tokens/#if-a-token-leaks).
{{< /callout >}}

Calls take the user's ID, not the name. Look it up, and pass the token to `curl` on standard input, so that other accounts on the machine can't read it in the process list:

```bash
SORTIE=http://127.0.0.1:7678
ID=$(printf 'Authorization: Bearer %s\n' "$(cat admin-token)" |
  curl --fail-with-body -sS -H @- $SORTIE/api/v1/users |
  jq -r '.error // (.users[] | select(.name == "ana") | .id)')
echo "$ID"
```

If `echo` prints an error instead of an ID, the call was refused.

From another machine, set `SORTIE` to [the HTTPS address of Sortie](/guides/open-sortie-to-other-machines/). Then issue an invite link:

```bash
printf 'Authorization: Bearer %s\n' "$(cat admin-token)" |
  curl --fail-with-body -sS -X POST -H @- $SORTIE/api/v1/users/$ID/invite
```

```json
{"link":"/ui/invite#<token>","expires_at":"2027-01-01T01:31:42.393218672Z"}
```

The other operations work the same way. Send a request body with `-H 'Content-Type: application/json'`.

| Task | Request | Body | Success |
|---|---|---|---|
| List users | `GET /api/v1/users` | | `200` with `users`, each with `id`, `name`, `role`, and `disabled` |
| Create a user | `POST /api/v1/users` | `{"name":"ana","role":"operator"}` | `201` with the user |
| Issue an invite link | `POST /api/v1/users/{id}/invite` | | `201` with `link` and `expires_at` |
| Issue a reset link | `POST /api/v1/users/{id}/reset` | | `201` with `link` and `expires_at` |
| Change a role | `POST /api/v1/users/{id}/role` | `{"role":"viewer"}` | `204` |
| Disable a user | `POST /api/v1/users/{id}/disable` | | `204` |

A refused call answers with an error status and says why:

```json
{"error":{"code":"user_disabled","message":"The user is disabled."}}
```

The [HTTP API reference](/reference/http-api/#sign-in-user-and-token-routes) lists the fields and error codes of each request.

## What people run into

**Names.** A name uses only `A-Z`, `a-z`, `0-9`, and `._@+-`, and starts with a letter or a digit. An email address works if it uses those characters. Letter case does not tell names apart, so `Ana` and `ana` are the same user. For the length and the reserved names, see the [rules for names](/reference/authentication/#names).

**Passwords.** A password has 15 to 256 characters. A few unrelated words make one that is long enough and easy to type. For how Sortie counts characters and spaces, see the [rules for passwords](/reference/authentication/#passwords).

**Links.** An invite or reset link works once, for 24 hours. A newer link for the same user replaces the unused one. Opening a link does not use it up; setting the password does.

**Sessions.** A person is signed out 12 hours after their last activity, and 7 days after signing in at the latest. A dashboard tab that nobody touches does not count as activity. For everything that extends or ends a session, see [sessions](/reference/authentication/#sessions).

**Failed sign-ins.** After the third failure in a row, Sortie makes that user wait. The wait starts at 1 second, doubles with each further failure, and stops growing at 5 minutes. During the wait the right password is refused too, with the same message as a wrong one. Let the person wait 5 minutes, or issue a reset link; setting a new password ends the wait.

**Refusals.** `A user has this name` can mean a disabled user holds it, so pick another. `This is the only administrator` means you have to make another account an `admin` first. `No administrator exists` means [sign-in is not set up yet](/guides/set-up-sign-in/).

For other sign-in errors, see [troubleshooting](/guides/troubleshoot-common-failures/).
