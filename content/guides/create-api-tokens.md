---
title: "How to Create Sortie API Tokens for Scripts and CI Jobs"
linkTitle: "API Tokens"
description: "Give a script, a CI job, or Prometheus its own access to the Sortie API with a token that you can limit to reading, replace without an outage, and revoke at once."
author: Sortie AI
date: 2026-12-31
weight: 106
url: /guides/create-api-tokens/
---
Give a program a service account and an API token, so that it can call Sortie without anybody's password. You can replace or revoke that token later without touching other programs. If a token is exposed right now, go to [If a token leaks](#if-a-token-leaks). To have your deployment create accounts and tokens instead, [declare them in the workflow](/guides/declare-service-accounts/). For a script of your own that should act as you, create a [personal API token](/guides/create-personal-api-tokens/), which needs no administrator and no access to the server.

Run the `sortie admin` commands on the machine that runs Sortie, with the same workflow file and settings. If Sortie runs as a service or in a container, take the form of the command from [Who can run sortie admin](/guides/recover-access/#who-can-run-sortie-admin). On Windows, stop Sortie before each command and start it afterwards.

The commands read `./WORKFLOW.md`. To use another file, put its path at the end. Flags go before the names.

## Choose the role

| The program | Role |
|---|---|
| Reads: a Prometheus scrape, an aggregator, a status page, a reader of the event stream | `viewer` |
| Triggers work, such as a CI job that calls `POST /api/v1/refresh` | `operator` |
| Manages users, service accounts, and tokens | `admin` |

Use `viewer` for everything that only reads. If that token gets out, its holder can read what Sortie shows but can't change anything. An `admin` token needs far more care, because [an administrator controls every account](/concepts/security/#what-sign-in-does-not-protect).

Create one service account per program. In Sortie's log, a served request names the account and not the token, so a shared account hides which program sent a request. Give one account several tokens when the same program runs in several places, or while you replace a token.

Each Sortie has its own accounts. A program that calls several instances needs a token from each one. See [How to aggregate metrics across instances](/guides/aggregate-metrics-across-instances/).

## Create a token

These steps are for accounts that you manage by hand. An account that the workflow declares is changed there, and `sortie admin` refuses to issue it a token.

You can do this before [sign-in is set up](/guides/set-up-sign-in/), except for an account with the role `admin`. Sortie refuses that one with `No administrator exists.` until there is an administrator. If people and scripts already use this Sortie without sign-in, follow the order in [How to turn on sign-in](/guides/turn-on-sign-in/).

{{% steps %}}

### Create the service account

```bash
sortie admin service-account create --role viewer dashboard-sync
```

```text
dashboard-sync has the role viewer.
```

### Issue the token into a file

{{< callout type="warning" >}}
Sortie shows the token once. If you lose it, issue another one and revoke the lost one.
{{< /callout >}}

```bash
(umask 077; sortie admin token create --name main dashboard-sync > sortie-token)
```

```text
The token has the ID TOKEN-ID.
Sortie does not show it again.
```

The file holds the token alone, and only your account can read it. The notes go to standard error.

These flags limit the token:

- `--role viewer` caps what this token may do, even if the account has a higher role. A cap above the account's role adds nothing.
- `--expires-at 2027-06-30T00:00:00Z` sets when it stops working. The time has to be in the future and in this form. From that moment the program gets `401`, so plan the replacement before it.

Sortie refuses an empty value for either flag, so an unset variable in your script doesn't produce an unlimited token.

For the format of a token, which a secret scanner can match, and the rules for its role and expiry, see [API tokens](/reference/authentication/#api-tokens).

### Hand the token to the program

Move the file to where the program runs, and make it readable only by the account that the program runs as. For a CI job, paste the token into the secret store of the CI system and delete the file. For Prometheus, use the file as shown in [Add Sortie as a Prometheus scrape target](/guides/monitor-with-prometheus/#add-sortie-as-a-prometheus-scrape-target).

### Send a request

A program sends the token in the `Authorization: Bearer` header. From a shell, pass the header to `curl` on standard input:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- http://127.0.0.1:7678/api/v1/state
```

The answer is JSON that starts with `generated_at`. Written this way, the token stays out of your shell history and out of the arguments of `curl`, which other accounts on the machine can see.

From another machine, use an `https://` address. Sortie refuses a token sent over plain HTTP across a network, also before sign-in is on. See [How to open Sortie to other machines](/guides/open-sortie-to-other-machines/).

{{% /steps %}}

### In a CI job

This job step makes Sortie poll the tracker now. The account needs the role `operator`, and `SORTIE_TOKEN` comes from the CI secret store:

```bash
printf 'Authorization: Bearer %s\n' "$SORTIE_TOKEN" |
  curl --fail-with-body -sS --retry 4 -X POST -H @- https://sortie.example.com/api/v1/refresh
```

`curl` tries again on `503`. On `401` or `403` it prints the reason and exits with status `22`, which fails the step. Don't add `set -x` or `curl -v` to this step, because both can print the token into the job log.

## React to a refusal

A refusal carries a JSON body with a `code` and a `message`. Have the program log both.

| Answer | Meaning | What the program does |
|---|---|---|
| `401` `authentication_required` | The token is missing, unknown to this Sortie, revoked, or expired, or its account is disabled. | Stop. It needs another token. |
| `403` `insufficient_role` | The token is valid, but its role is too low. The message names the role. | Stop. [Raise the role](#change-what-a-program-may-do). |
| `403` `insecure_transport` | The token came over plain HTTP. | Stop. Use HTTPS, and [replace the token](#if-a-token-leaks) if it crossed a network. |
| `503` `authentication_unavailable` | Sortie can't read its database at the moment. The token may be fine. | Wait 1 to 30 seconds and try again. |

Vary the wait at random, so that several clients don't return at the same moment. For causes on the server side, see [Sortie answers 401, 403, or 503](/guides/troubleshoot-common-failures/#sortie-answers-401-403-or-503). If a request has more than one fault, [the order of the checks](/reference/http-api/#how-a-request-is-checked) decides which code it gets.

### Change what a program may do

```bash
sortie admin service-account set-role --role operator dashboard-sync
```

The new role applies from the next request, with the same token. If the token was issued with `--role`, that cap stays, so issue another token instead.

## Read the event stream

`GET /api/v1/events` takes the same header. A `viewer` token is enough.

Sortie checks the token of an open stream every 15 seconds, and at once when you revoke it. When access has ended or can't be checked, Sortie closes the stream without an error in it. It also closes streams when it shuts down. The client learns the reason from the answer when it connects again. For what else triggers a check, see [access of an open stream](/reference/http-api/#access-of-an-open-stream).

This Python client needs no packages. It fetches the state on every change, stops on `401` and `403`, and connects again after 1 to 30 seconds in the other cases:

```python {filename="watch.py"}
#!/usr/bin/env python3
import http.client
import json
import random
import sys
import time
import urllib.error
import urllib.request

SORTIE = "http://127.0.0.1:7678"
TOKEN_FILE = "/srv/dashboard-sync/sortie-token"


def get(path):
    # Read on every request, so that a new connection uses a replaced token.
    with open(TOKEN_FILE) as file:
        token = file.read().strip()
    request = urllib.request.Request(SORTIE + path, headers={"Authorization": f"Bearer {token}"})
    # An open stream sends a heartbeat every 15 seconds.
    return urllib.request.urlopen(request, timeout=45)


def on_change():
    with get("/api/v1/state") as answer:
        print(json.load(answer)["counts"], flush=True)


while True:
    try:
        with get("/api/v1/events") as stream:
            for line in stream:
                if line == b"event: change\n":
                    on_change()
        reason = "stream closed"
    except urllib.error.HTTPError as error:
        reason = f"{error.code} {error.read().decode(errors='replace').strip()}"
        if error.code < 500:
            sys.exit(f"stopped: {reason}")
    except (OSError, http.client.HTTPException) as error:
        reason = repr(error)
    print(f"trying again: {reason}", file=sys.stderr, flush=True)
    time.sleep(random.uniform(1, 30))
```

Set `SORTIE` and `TOKEN_FILE`, and put your own work into `on_change`. If a service manager runs the client, don't let it restart the client endlessly after a refusal. The client exits with status `1` then.

For the events and their fields, see the [HTTP API reference](/reference/http-api/#get-apiv1events-change-signals-and-agent-events).

## Replace a token without an outage

Both tokens work until you revoke the old one, so the program has access all the time.

To find tokens that are due, run `sortie admin token list NAME` for each service account and compare the `CREATED` time of every `active` token with the age you allow.

{{% steps %}}

### Issue a second token

Give it a name that tells it from the first. Write it to a new file, because redirecting into the file in use empties it before the new token arrives.

```bash
(umask 077; sortie admin token create --name main-2027 dashboard-sync > sortie-token.new)
```

If the first token had `--role` or `--expires-at`, pass them again. The new token doesn't inherit them.

### Deploy it

Put the new token in place of the old one wherever the program runs, then restart the program. Restart it even if it reads the file for each request, as `watch.py` does, because an open event stream keeps using the token it was opened with.

```bash
mv sortie-token.new sortie-token
```

Don't try the new token by hand. That counts as a use and spoils the next check.

### Check that the program uses it

```bash
sortie admin token list dashboard-sync
```

```text
ID      NAME       ROLE CAP  STATE   EXPIRES  LAST USED             CREATED
OLD-ID  main       none      active  never    2026-12-31T01:57:24Z  2026-12-30T09:15:42Z
NEW-ID  main-2027  none      active  never    2026-12-31T02:04:26Z  2026-12-31T02:00:08Z
```

Wait until the new token shows a time and the time of the old one stops moving. Sortie updates `LAST USED` at most once a minute, so watch for longer than two minutes, and longer than the pause between two calls of the program. If the old time still moves, some copy of the program has the old token.

If the new token still shows `never`, look for one of these causes:

- The program hasn't sent a request with it. It may still hold the old token in memory or in an open stream.
- Sortie refuses the request with `insecure_transport`, which doesn't count as a use.
- It is a scrape of `/metrics` with `server.metrics_anonymous: true`. Sortie serves it without reading the token, so the scraper needs none. Remove the token from its configuration instead of replacing it.

A time under `LAST USED` doesn't prove that the calls succeed. A request refused with `insufficient_role` counts too, so check the program's own log as well.

### Revoke the old token

```bash
sortie admin token revoke dashboard-sync OLD-ID
```

```text
The token OLD-ID is revoked.
```

The command takes the ID from the list, not the token.

{{% /steps %}}

## If a token leaks

Revoke first. The program stops until it has a new token, but so does whoever found the old one.

```bash
sortie admin token list dashboard-sync
sortie admin token revoke dashboard-sync TOKEN-ID
```

The next request with that token gets `401`, and its open event streams close. A revoked token can't be made valid again. For a declared account, go on with [if a declared token leaks](/guides/declare-service-accounts/#if-a-declared-token-leaks). If you can't tell which token leaked, revoke every active one in the list.

Then [issue a new token](#create-a-token) and give it to the program, after the [steps for an `admin` token](#if-the-token-had-the-admin-role) if they apply. Deleting the message or log that exposed the old token is not a substitute for revoking it.

For a leaked personal token, use `sortie admin personal-token list NAME` and `sortie admin personal-token revoke NAME TOKEN-ID` instead.

### If the token had the admin role

This applies when the account or user behind the token has the role `admin` and the token had no lower cap. Revoking it is then not enough. Its holder can have reset a user's password and signed in, and that session survives. They can also have added accounts and tokens, and changed roles. Work through these steps on the server, in order:

1. Let only addresses you trust reach Sortie, at the firewall or the proxy, until you finish. An administrator's session that the holder still has can recreate what you remove.
2. Run `sortie admin user list` and `sortie admin service-account list`. [Disable every user](/guides/manage-users/#disable-a-user) and [every service account](#retire-a-program) that you don't recognize.
3. Check the role of every account that remains, and restore any that you didn't set, with `sortie admin user set-role` or `sortie admin service-account set-role`.
4. Run `sortie admin token list NAME` for each service account, and revoke every token that you can't account for. Names can repeat, so a familiar name proves nothing. Look hardest at tokens whose `CREATED` time is later than that of the leaked token, because its holder can have issued them.
5. Run `sortie admin user reset NAME` for every enabled user, also one whose password still works, and send each their link. The new link replaces an unused one that the holder kept. It ends no session or personal token until the user opens it and sets a password.
6. Wait until every user has done that, because the server doesn't show whom the holder signed in as. Disable a user who can't. Then lift the restriction from step 1 and issue new tokens.

## Retire a program

{{< callout type="warning" >}}
Disabling a service account ends its tokens for good. No command enables it again, and no other service account can take its name. Only [declaring the name in the workflow](/guides/declare-service-accounts/#declare-accounts-that-already-exist) brings the account back, without those tokens. To cut off one token only, [revoke it](#if-a-token-leaks).
{{< /callout >}}

```bash
sortie admin service-account disable dashboard-sync
```

```text
dashboard-sync is disabled.
```

Open streams of the account close at once. Sortie refuses to disable the last administrator, which can be a service account.

To find accounts that nothing uses anymore, look at `LAST USED` in `sortie admin service-account list`.

## Create tokens through the API

Use the API when a provisioning tool has to create access from another machine. It needs an `admin` token, and [Manage users through the API](/guides/manage-users/#manage-users-through-the-api) shows how to get one and what it can do in the wrong hands. With that token in `admin-token`:

```bash
printf 'Authorization: Bearer %s\n' "$(cat admin-token)" |
  curl --fail-with-body -sS -H @- -H 'Content-Type: application/json' \
    -d '{"name":"billing","role":"viewer"}' \
    http://127.0.0.1:7678/api/v1/service-accounts
```

```json
{"id":"<account ID>","name":"billing","role":"viewer","disabled":false,"declared":false,"last_used_at":null}
```

The other calls take that `id`, not the name:

| Task | Request | Body | Success |
|---|---|---|---|
| List accounts | `GET /api/v1/service-accounts` | | `200` with `service_accounts` |
| Issue a token | `POST /api/v1/service-accounts/{id}/tokens` | `{"name":"main"}`, optionally with `role` and `expires_at` | `201` with `id` and, this once, `token` |
| List tokens | `GET /api/v1/service-accounts/{id}/tokens` | | `200` with `tokens` |
| Revoke a token | `POST /api/v1/service-accounts/{id}/tokens/{token_id}/revoke` | | `204` |
| Change the role | `POST /api/v1/service-accounts/{id}/role` | `{"role":"operator"}` | `204` |
| Disable an account | `POST /api/v1/service-accounts/{id}/disable` | | `204` |
