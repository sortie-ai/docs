---
title: "Authentication, Roles, and API Tokens"
linkTitle: "Authentication"
description: "What viewers, operators, and administrators can do in Sortie, who can use it without signing in, and the exact rules for passwords, sessions, invite links, and API tokens."
author: Sortie AI
date: 2026-12-31
weight: 35
url: /reference/authentication/
---
A person signs in to the dashboard with a name and a password and gets a session. A program sends an API token, either of a service account or a personal one that acts as a user. Users and service accounts hold a role, and the role decides which requests Sortie serves. Creating the first administrator turns sign-in on, whether a person uses a setup link or an [`access` block](/reference/workflow-config/#access) declares one. Until then, the database and `server.trust_network` decide [what a caller without a credential reaches](#callers-without-a-credential).

See also: [set up sign-in](/guides/set-up-sign-in/) on a new installation, [turn on sign-in](/guides/turn-on-sign-in/) on an upgraded one, [HTTP API authentication](/reference/http-api/#authentication) for the role of each route, and [`sortie admin`](/reference/cli/#admin) for the commands.

## Roles

Each role includes the ones before it.

| Role | Dashboard | API |
|---|---|---|
| `viewer` | Open every screen. | Read state, run history, statistics, prices, the event stream, and `/metrics`. |
| `operator` | Use **Acknowledge**, **Retry now**, **Check now**, and **Refresh now**. | Send the requests behind these actions. |
| `admin` | Nothing beyond `operator`. | List, create, and disable users and service accounts, change their roles, issue invite and reset links, and list, issue, and revoke the API tokens of service accounts. |

Role names are lowercase, and `Viewer` is refused. Listing users, service accounts, or the tokens of a service account needs `admin`, although it only reads. A signed-in user lists, creates, and revokes their own [personal API tokens](#api-tokens) with any role.

| Who | Role |
|---|---|
| User | One role, given when the user is created. |
| Service account | One role, given when the account is created. An [`access` block](/reference/workflow-config/#access) sets the role of the accounts it declares. |
| API token | The role of its owner, a service account or a user, or the token's own role if that is lower. See [API tokens](#api-tokens). |
| Caller without a credential, where Sortie serves one | `operator`. |
| `sortie admin` on the machine that runs Sortie | Everything `admin` can do with users, service accounts, and their tokens, and it lists, issues, and revokes the personal tokens of any user. It can also issue a setup link and turn sign-in on or off, which no role allows over the HTTP port. |

A request with a valid credential gets the role of that credential, also where Sortie serves callers without one. A signed-in `viewer` cannot use **Refresh now** on an installation where a caller without a credential can.

A role change applies from the next request. Sessions and tokens stay valid.

An administrator is an enabled user or service account with the role `admin`. A user who has not set a password yet counts too. Sortie refuses to give the role `admin` to anyone while no administrator exists, and it refuses to disable or demote the last administrator. An [`access` block](/reference/workflow-config/#access) works differently. It can create the first administrator, which turns sign-in on, and it can remove the last one, after which sign-in stays on.

## Callers without a credential

What such a caller reaches depends on the database, on whether sign-in is on, and on [`server.trust_network`](/reference/workflow-config/#server). A database counts as upgraded if a release without sign-in, 1.33.0 or earlier, created it. It keeps that property in every later release. A caller on the same machine is treated like any other.

| Installation | Dashboard data and API | `/metrics` |
|---|---|---|
| New database, no administrator | Refused with `401` | Served |
| New database, sign-in turned off with `sortie admin auth off` | Refused with `401` | Served |
| New database, `server.trust_network: true`, sign-in off | Served as `operator` | Served |
| Upgraded database, sign-in off, before the first administrator or after `sortie admin auth off` | Served as `operator`, with or without `server.trust_network` | Served |
| Any database, sign-in on | Refused with `401`, also with `server.trust_network: true` | Refused with `401`, or served with [`server.metrics_anonymous: true`](/reference/prometheus-metrics/#who-can-read-the-metrics) |

Every "Served" in this table also depends on the [host name](#host-names) of the request. A request that fails that check gets `403` with the code `host_not_allowed`.

- The `401` carries the code `authentication_required`. While a new database has no administrator, the error also has the field `setup`, which is `command` when `sortie admin` can reach the running Sortie and `file` when it cannot.
- Where such a caller is served as `operator`, a request that needs `admin` gets `403` with the code `insufficient_role`.
- `sortie admin auth off` leaves users, service accounts, tokens, and sessions in place, and they keep working. `sortie admin auth on` turns sign-in on again.
- A database that does not survive a restart, such as one in a container without a volume, is new at every start.
- A request with the cookie of an ended session, or with an API token that is not valid, does not count as one without a credential. It gets `401` from the API also where a caller without a credential is served. The answer to an ended session clears the cookie, so the next request is served again.
- When Sortie cannot read the database, a request that depends on it gets `503` with the code `authentication_unavailable`. If sign-in was off at the start and has not been turned on since, a caller without a credential is treated as before.

These routes stay open in every state and under every host name:

| Route | What it gives |
|---|---|
| `GET /`, `GET /ui/`, `GET /favicon.ico` | The page and files of the dashboard, without data. |
| `GET /livez`, `GET /readyz` | The health probes. |
| `POST /api/v1/auth/sign-in` | Checks a name and a password. |
| `POST /api/v1/auth/exchange` | Checks the token of a setup, invite, or reset link. |

The last two take a credential in the body, so the rules under [Credentials and HTTPS](#credentials-and-https) apply to them. For the order of all checks, see [how a request is checked](/reference/http-api/#how-a-request-is-checked).

## Host names

Sortie compares the `Host` header of a request with a list. The check applies to a caller without a credential whom Sortie would otherwise serve. It covers the dashboard data, the API, and `/metrics`. A caller with a valid session or token is served under any host name. A caller who gets `401` anyway gets it under any host name. The check is there to [stop DNS rebinding](/concepts/security/#host-names-stop-dns-rebinding).

| `Host` | Accepted |
|---|---|
| IPv4 address, or IPv6 address in brackets | Yes |
| `localhost` | Yes |
| The host of [`server.public_url`](/reference/workflow-config/#server) | Yes |
| A name in [`server.allowed_hosts`](/reference/workflow-config/#server) | Yes |
| No `Host` header, as in some HTTP/1.0 requests | Yes |
| Any other name, including a subdomain of a listed one | No, except on an upgraded installation as described below |

The port, letter case, and a dot at the end of the name make no difference. The list has no wildcards.

What setting `server.allowed_hosts` changes depends on the installation:

| Installation | Before the key is set | With the key set |
|---|---|---|
| Upgraded database, sign-in off | Every host name is served. | Only the accepted names are served. An empty list has the same effect, and `server.public_url` alone does not. |
| New database, `server.trust_network: true`, sign-in off | Only the accepted names are served. | The listed names are served too. |
| New database, sign-in off, no `server.trust_network` | The accepted names reach `/metrics`. | The listed names reach `/metrics` too. |
| Any database, sign-in on, `server.metrics_anonymous: true` | The accepted names reach `/metrics` without a token. Any other name gets `403`. | The listed names reach `/metrics` too. |
| Any database, sign-in on, `/metrics` not opened | No caller without a credential is served. | No change. |

Sortie logs `request host is outside the allowlist` with the attributes `host` and `served` the first time this check meets a name that is not accepted, for up to 100 names per start.

## Credentials and HTTPS

A credential is an API token, a session cookie, the password of a sign-in, or the token of a setup, invite, or reset link. Sortie accepts one over HTTPS, or over plain HTTP when the `Host` is a loopback one. That holds with sign-in on and off.

The first row that matches decides:

| Request | Credential | Counts as HTTPS |
|---|---|---|
| A proxy listed in [`server.trusted_proxies`](/reference/workflow-config/#server) reports `https` | Accepted | Yes |
| A listed proxy reports anything else | Refused | No |
| The request came over [Sortie's own TLS](/reference/workflow-config/#server) | Accepted | Yes |
| The `Host` is `localhost`, an address in `127.0.0.0/8`, or `[::1]` | Accepted | No |
| Any other request | Refused | No |

With `server.allow_insecure_transport: true`, Sortie accepts a credential in the refused rows too. Those requests still do not count as HTTPS, which decides [the form of the session cookie](#sessions).

A listed proxy reports the scheme in `X-Forwarded-Proto`, in the `proto` parameter of `Forwarded`, or in both. It reports `https` when every value is `https`, in any letter case. Values that differ, such as `https, http`, and a malformed `Forwarded` header count as anything else. A listed proxy that sends neither leaves the decision to the later rows. From an address that is not listed, Sortie ignores both headers.

A refused credential gets `403` with the code `insecure_transport` and no redirect. Sortie does not check it, so a refused password does not count as a failed sign-in and a refused link stays usable. The log record is `credential refused over insecure transport`, and its `remedy` names the setting to change. See [open Sortie to other machines](/guides/open-sortie-to-other-machines/).

The routes for the dashboard page and the health probes read no token, and over a connection that Sortie does not accept they ignore the session cookie. They answer as if the request carried no credential.

## Names and passwords

### Names

The same rules apply to users, service accounts, and API tokens of both kinds.

| Rule | Value |
|---|---|
| Length | 1 to 254 characters |
| Characters | `A-Z`, `a-z`, `0-9`, and `.` `_` `@` `+` `-` |
| First character | A letter or a digit |
| Reserved | `host`, `network`, `sortie`, `system`, in any letter case |

| | Users | Service accounts | API tokens |
|---|---|---|---|
| Unique | Among users | Among service accounts | No. Two tokens of one owner can share a name, and their IDs differ. |
| Letter case | `Ana` and `ana` are the same user, also at sign-in. | `CI` and `ci` are the same account. | Kept as given. |
| After a disable or revoke | The name stays taken. | The name stays taken. | The name can be used again. |

A user and a service account can have the same name, and an account cannot be renamed. Disabling a user is final. A disabled service account is enabled again only when an [`access` block](/reference/workflow-config/#access) names it.

### Passwords

| Rule | Value |
|---|---|
| Length | 15 to 256 characters |
| Characters | Any. There is no rule about digits, symbols, or letter case. |
| Spaces | Kept, also at the start and the end |
| Counting | Unicode code points after NFC normalization, so an accented letter counts once however the keyboard sends it |
| Stored as | Argon2id hash with 19456 KiB of memory, 2 passes, 1 lane, and a random 16-byte salt per password |

A service account has no password.

### Failed sign-ins

Sortie counts failed sign-ins in a row for each user and makes the user wait after the third.

| Failures in a row | Wait after the last one |
|---|---|
| 1 or 2 | None |
| 3 | 1 second |
| 4 to 11 | Twice the wait before it, from 2 seconds to 256 seconds |
| 12 or more | 5 minutes |

During the wait, Sortie refuses the right password too. A try during the wait is not counted and does not make it longer. A successful sign-in and the use of a reset or invite link set the count to zero, and a link works during the wait. The count survives a restart. Failed sign-ins do not disable a user.

An unknown name, a wrong password, a disabled user, and a user who has to wait all get the same answer, `401` with the code `sign_in_refused`.

Sortie works on two passwords at a time. A request that waits more than 5 seconds for its turn gets `503` with the code `sign_in_busy` and is not counted.

## Sessions

| Limit | Value |
|---|---|
| Without activity | 12 hours after the last recorded use |
| In total | 7 days after the sign-in |

Sortie records a use at most once every 5 minutes, so a session can end up to 5 minutes before 12 hours without activity are over.

**What extends a session.** A request to a route that needs a role extends it. These requests do not:

- a request with the header `Sortie-Automatic`, which the dashboard sends with updates that no person asked for
- the event stream, `GET /api/v1/events`
- requests to the routes that are [open in every state](#callers-without-a-credential), and to `/metrics` while it is served without a credential

**What ends a session.**

| Event | Sessions that end |
|---|---|
| Sign-out | The one in this browser |
| A sign-in, or the use of a link, in a browser that has a session | The one it replaces |
| The use of an invite or reset link | Every session of the user. A link that replaces a password also [revokes the personal tokens](#limits-and-end). |
| Disabling the user | Every session of the user |

A role change, a new link that nobody has used, `sortie admin auth off`, and a restart of Sortie end no session. When a session ends, an open event stream that uses it closes within 15 seconds.

A request with the cookie of an ended session gets `401` with the code `authentication_required`, and the answer clears the cookie. A session request that changes something and names no origin gets `403` with the code `origin_required`. See [HTTP API authentication](/reference/http-api/#authentication).

### Session cookie

| | Request counts as HTTPS | Plain HTTP |
|---|---|---|
| Name | `__Host-sortie_session_<port>` | `sortie_session_<port>` |
| Attributes | `Path=/; HttpOnly; Secure; SameSite=Strict` | `Path=/; HttpOnly; SameSite=Strict` |

[Credentials and HTTPS](#credentials-and-https) says which requests count as HTTPS. `<port>` is the port in the address that the browser uses. Without a port in the address it is `443` over HTTPS and `80` over plain HTTP. The cookie has no `Domain`, `Expires`, or `Max-Age`, so the browser decides whether it keeps the cookie after it closes. The value is random, and Sortie stores its SHA-256 hash.

Each browser has a session of its own, and there is no limit on their number. Several Sorties on one host name with different ports do not overwrite each other's cookies, because the port is in the name. A browser keeps cookies for `localhost` and `127.0.0.1` apart, so a sign-in at one does not apply to the other.

## Setup, invite, and reset links

| | Setup link | Invite link | Reset link |
|---|---|---|---|
| Form | `<address>/ui/setup#<token>` | `<address>/ui/invite#<token>` | `<address>/ui/reset#<token>` |
| For | The first administrator | A user, to set the first password | A user, to replace the password |
| Lifetime on a new database | Until a start that serves the HTTP port replaces it | 24 hours | 24 hours |
| Lifetime on an upgraded database | 24 hours, also across restarts | 24 hours | 24 hours |
| Replaced by | A newer setup link | A newer invite or reset link of the same user | A newer invite or reset link of the same user |
| Use | Creates the administrator, turns sign-in on, and signs the browser in | Sets the password, ends the user's sessions, revokes the personal tokens if it replaces a password, and signs the browser in | The same as an invite link |

**Address.** An invite or reset link starts with the scheme, host, and port of `server.public_url`. Without that key it is a path alone. A setup link starts with the address in `--base-url`, or else with `server.public_url`, or else with the address Sortie listens on.

**Token.** The token has 26 characters from `A-Z` and `2-7`. It stands after the `#`, which a browser does not send in the request for the page. Sortie stores its SHA-256 hash.

**Use.** A link works once. Opening it does not use it up, and neither does a refused password or name. A link that was used, was replaced, or has expired gets `401` with the code `link_not_valid`. The same holds for the links of a disabled user. An invite or reset link works while sign-in is off too.

**Issuing.** A new link leaves the user's password, sessions, and personal tokens as they are. Where a setup link comes from depends on the database:

- On a new database without an administrator, each start that serves the HTTP port makes a setup link.
- On an upgraded database, a start makes none, and [`sortie admin setup-link`](/reference/cli/#admin) issues it.
- On a new database, the command is refused unless Sortie serves an HTTP port or `SORTIE_SETUP_TOKEN` holds an unused value.

The command reaches a running Sortie on Linux and macOS alone. Once an administrator exists, no setup link can be issued. An administrator that an [`access` block](/reference/workflow-config/#access) declares counts, so people then join through [invite links](/guides/manage-users/).

**Chosen setup token.** [`SORTIE_SETUP_TOKEN`](/reference/environment/#setup-variables) replaces the random token of a setup link. A start on a new database reads it, and so does `sortie admin setup-link` on any database without an administrator. The value has 32 to 256 characters from `A-Z`, `a-z`, `0-9`, and `-._+/=`. On a new database, a restart with the same value keeps the same link until it is used. A value that was used before is replaced by a random token.

## API tokens

A token belongs to a service account or to a user.

| | Service account token | Personal token |
|---|---|---|
| Owner | A service account | A user |
| Prefix | `sortie_sa_` | `sortie_pat_` |
| Created, listed, and revoked over the API by | An administrator | The user, in a signed-in session, with any role. A request with any API token gets `403` with the code `session_required`. |
| With `sortie admin` | [`token`](/reference/cli/#admin) commands | [`personal-token`](/reference/cli/#admin) commands |
| Own role above the owner's role at issue | Accepted, and adds nothing | Refused with `invalid_role` |

No API route lets an administrator list or revoke the personal tokens of another user. An administrator can disable the user or issue a reset link, and the host can revoke single tokens with `sortie admin`. See the guides for [service account tokens](/guides/create-api-tokens/) and [personal tokens](/guides/create-personal-api-tokens/).

### Format

Both kinds end in the same 48 characters after the prefix:

```text
sortie_sa_000000000000000000000000000000000000000060ec642c
sortie_pat_0000000000000000000000000000000000000000720d89a1
```

| Part | Content |
|---|---|
| Prefix | `sortie_sa_` or `sortie_pat_` |
| Next 40 characters | 160 random bits as lowercase hexadecimal digits |
| Last 8 characters | CRC-32 checksum of everything before them, as lowercase hexadecimal digits with leading zeros |

A service account token has 58 characters, and a personal token 59. The tokens above have a valid checksum and zeros in place of the random part. No Sortie issued them, so they can serve as test values for a scanner.

This regular expression matches a token of either kind:

```text
\bsortie_(sa|pat)_[0-9a-f]{48}\b
```

The checksum is the CRC-32 that zlib, gzip, and PNG use. It tells a token from a string that only looks like one, and it does not show whether the token is still valid:

```python
import re
import zlib

def is_sortie_token(text):
    if not re.fullmatch(r"sortie_(sa|pat)_[0-9a-f]{48}", text):
        return False
    return f"{zlib.crc32(text[:-8].encode()):08x}" == text[-8:]
```

### Use

A client sends the token in the header `Authorization: Bearer <token>`. Letter case in `Bearer` makes no difference. Sortie does not read a token from the query string or from another header.

- A request with a token and a session cookie is decided by the token.
- A request with more than one Sortie token gets `401`.
- Sortie ignores an `Authorization` header whose value is not a bearer token that starts with `sortie_sa_` or `sortie_pat_`, such as the password of a proxy.
- A token works while sign-in is off, also before the first administrator exists. A token that is not valid gets `401` there too.
- With `server.metrics_anonymous: true`, Sortie does not read a token in a request for `/metrics` under an accepted host name.

### Limits and end

| Property | Rule |
|---|---|
| Role | Without a role of its own, the token has the current role of its owner. With one, it has the lower of the two, also after the owner's role changes. |
| Creation time | When Sortie stored the token. For a value that an [`access` block](/reference/workflow-config/#access) brought in, that is the start that first applied it. A block that takes over or changes a stored token keeps the time. A new value is a new token with a time of its own. |
| Expiry | None, unless it is set when the token is issued. A [declared token](/reference/workflow-config/#access) has none. The value is an RFC 3339 time in the future, such as `2027-06-30T00:00:00Z`. |
| Changes | `sortie admin` and the API cannot change the name, role, or expiry of an issued token. An [`access` block](/reference/workflow-config/#access) that carries its value does. |
| Last use | Recorded at most once a minute. |

A token stops working when it expires, when it is revoked, or when its owner is disabled. A token that has stopped stays stopped, also when its account is enabled again. The next request with the token gets `401` with the code `authentication_required`, and an open event stream that uses it closes within 15 seconds. `sortie admin auth off`, a restart, a role change of the owner, and a sign-out do not end a token.

Using a link that replaces an existing password revokes every personal token of the user. That is usually a reset link, and an invite link for a user who already has a password does the same. Issuing a link revokes nothing. Setting the first password revokes nothing either, so a token that the host issued for a user without a password stays valid. Service account tokens are not affected.

### What Sortie stores

Sortie shows a token once, when it issues it. The database holds the SHA-256 hash of the token, its ID, name, own role, creation time, expiry, last use, and the time it was revoked. An expired or revoked token stays in the list of its owner.

In its own log, Sortie replaces text that starts with `sortie_sa_` or `sortie_pat_` with `[redacted]`. The log of a proxy or a client is not covered.

## Files beside the database

Sortie keeps a directory named `.sortie/` in the directory of the database file. If [`db_path`](/reference/workflow-config/#db_path) is a symbolic link, that is the directory of the file it points to. File names start with the name of the database file, written here as `<database>`. With the default database, the lock file is `.sortie/.sortie.db.lock`.

| File | Exists | Mode | Holds | Secret |
|---|---|---|---|---|
| `.sortie/` | From the first start | `0700`, set again at each start | The files below | |
| `.gitignore` | From the first start | `0600` | `*`, so that Git ignores the directory | No |
| `<database>.lock` | From the first start, also while Sortie is stopped | `0600` | One line of JSON about the Sortie that uses the database, or that used it last, with `tracker_kind`, `project`, `workflow_path`, `pid`, and `host`. A `sortie admin` command that runs while Sortie is stopped empties it. | No |
| `<database>.sock` | While Sortie runs, also without an HTTP port | `0600` | The socket on which `sortie admin` reaches the running Sortie. Sortie accepts the account it runs as and `root`. | No, but whoever can connect controls users and sign-in |
| `<database>.setup-token` | On a new database without an administrator, from a start that serves the HTTP port | `0600` | The token of the current setup link and a newline | Yes. Whoever reads it can become the first administrator. |

The setup file stays when Sortie stops. Creating the administrator removes it, and so does `sortie admin setup-link`. Each start removes it and writes a new one if it is still needed.

The path of the socket can have 107 bytes on Linux and 103 on macOS. With a longer path Sortie runs without the socket and logs `host socket is unavailable`. See [`sortie admin`](/reference/cli/#admin).

When `root` runs Sortie or `sortie admin` on a database that belongs to another account, the directory and the files in the table that it creates get the owner of the database, so that this account can still use them.

**Windows.** There is no socket. The directory and the lock file have the access list of the directory they are in. The setup file has a list of its own, which admits the system, the administrators of the machine, the account that runs Sortie, and the owner of the database file.

**Backup.** Nothing in `.sortie/` belongs in a backup, because Sortie creates each file again when it needs it. Users, service accounts, and the hashes of passwords, tokens, links, and sessions are in the database. While Sortie runs, recent changes are in the file `<database>-wal` next to it, so a copy needs both. A restored database brings back the accounts, tokens, and sessions of the time it was copied, including a token that was revoked or a user who was disabled afterward. Before you restore, read [what an old copy brings back and why a copy is sensitive](/concepts/persistence/#accounts-and-access).

Each [workspace](/reference/agent-extensions/#sortiestatus-file-protocol) has a `.sortie/` directory too. It serves the agent and holds none of these files.

## See also

- [Manage users](/guides/manage-users/), [create service account tokens](/guides/create-api-tokens/), and [create personal tokens](/guides/create-personal-api-tokens/) for the procedures.
- [Recover access](/guides/recover-access/) when nobody can sign in as an administrator.
- [Security model](/concepts/security/#who-can-control-sortie) for who is trusted and where that trust comes from.
- [Dashboard sign-in and setup](/reference/dashboard/#sign-in-and-setup) for the screens.
- [HTTP API errors](/reference/errors/#http-api-errors) for each code and its remedy.
- [Workflow configuration](/reference/workflow-config/#server) for the `server` keys, which take effect after a restart.
- [One Sortie per database](/reference/state-machine/#one-sortie-per-database) for the lock.
