---
title: "How to Create Personal API Tokens in Sortie"
linkTitle: "Personal API Tokens"
description: "Let your own scripts call the Sortie API in your name without your password, with no more access than you have, and cut off one script without affecting the others."
author: Sortie AI
date: 2027-01-01
weight: 106
url: /guides/create-personal-api-tokens/
---
A personal API token lets a script of yours call Sortie as you, without your password. Any signed-in user can create one, whatever their role, and the token never has more than that role. For a program that should keep working when people come and go, such as a CI job or a Prometheus scrape, [create a service account token](/guides/create-api-tokens/) instead.

You need your Sortie user name and password, `curl`, and `jq`. Use the `https://` address of Sortie, or `http://localhost:7678` on the machine that runs it, because Sortie [refuses passwords and tokens over other plain HTTP](/reference/authentication/#credentials-and-https).

## Sign in

Managing your tokens takes a signed-in session, so sign in from the shell. Replace `ana` with your user name:

```bash
SORTIE=https://sortie.example.com
JAR=$(mktemp)
printf 'Password: '; read -rs PASSWORD; echo
PASSWORD="$PASSWORD" jq -n '{name: "ana", password: env.PASSWORD}' |
  curl --fail-with-body -sS -c "$JAR" -H 'Content-Type: application/json' --data @- "$SORTIE/api/v1/auth/sign-in"
unset PASSWORD
```

Success prints nothing. The file named by `$JAR` now holds your session, so treat it like your password until you [sign out](#sign-out). Write `SORTIE` without a trailing slash, because the requests below send it as the `Origin` header.

## Create a token

```bash
(umask 077; curl --fail-with-body -sS -b "$JAR" -H "Origin: $SORTIE" -H 'Content-Type: application/json' \
  -d '{"name":"report","role":"viewer","expires_at":"2027-06-30T00:00:00Z"}' "$SORTIE/api/v1/auth/tokens" |
  jq -r '.token // error(.error.message)' > sortie-token)
```

The token is now in `sortie-token`, which only your account can read. If Sortie refuses the request, `jq` prints the reason and the file stays empty.

{{< callout type="warning" >}}
Sortie shows a token once. If you lose it, revoke it and create another one.
{{< /callout >}}

Change the members of the request to suit the script:

| Member | What to set |
|---|---|
| `name` | Required. Name it after the script or the machine, so that you know which one to revoke. |
| `role` | Optional. The most the token may do. Choose `viewer` for a script that only reads, and `operator` for one that triggers work. It can't be above your role. Without it, the token follows your role, also when an administrator changes it. |
| `expires_at` | Optional. A time in the future in this form. Without it, the token doesn't expire. |

## Sign out

The token keeps working after you end the session:

```bash
curl --fail-with-body -sS -X POST -b "$JAR" -c "$JAR" -H "Origin: $SORTIE" "$SORTIE/api/v1/auth/sign-out"
rm -f "$JAR"
```

## Use the token

Send it in the `Authorization: Bearer` header. Passing the header on standard input keeps the token out of your shell history and the process list:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
  curl --fail-with-body -sS -H @- "$SORTIE/api/v1/state" | jq .caller
```

```json
{
  "user_name": "ana",
  "role": "viewer"
}
```

## List and revoke your tokens

A token can't list, create, or revoke personal tokens, so [sign in](#sign-in) again first.

```bash
curl --fail-with-body -sS -b "$JAR" "$SORTIE/api/v1/auth/tokens" | jq -c '.tokens[]'
```

```json
{"id":"<token ID>","name":"report","role":"viewer","created_at":"2027-01-01T21:30:05.482913Z","expires_at":"2027-06-30T00:00:00Z","last_used_at":"2027-01-01T21:32:17.307207Z","revoked_at":null,"declared":false}
```

`created_at` shows how old a token is, and `last_used_at` whether a script still uses it. To revoke one, put its `id`, not the token, in the path:

```bash
curl --fail-with-body -sS -X POST -b "$JAR" -H "Origin: $SORTIE" "$SORTIE/api/v1/auth/tokens/TOKEN-ID/revoke"
```

Success prints nothing. To replace a token without an outage, create the new one, give it to the script, and revoke the old one afterwards. [Sign out](#sign-out) when you finish.

## If a token leaks

Revoke it as shown above. If you can't tell which token leaked, revoke all of them. The next request with a revoked token gets `401`.

If your role is `admin` and the token had no lower `role`, revoking it is not enough. Its holder could have signed in as you or another user and created other access. Tell whoever runs the server, who can work through the [steps for an `admin` token](/guides/create-api-tokens/#if-the-token-had-the-admin-role).

## When a token stops working

A script gets `401` once its token is revoked or has expired, or your user is disabled. **A password reset also revokes all your personal tokens**, as soon as a reset or invite link is used to replace your password. Create new tokens afterwards and give them to your scripts.

Signing out doesn't end a token. A role change keeps it and changes what it may do.

## Create a token on the server

If you can run [`sortie admin`](/reference/cli/#admin) on the machine that runs Sortie, you can issue and revoke the personal tokens of any user without their password:

```bash
(umask 077; sortie admin personal-token create --name report --role viewer ana > sortie-token)
sortie admin personal-token list ana
sortie admin personal-token revoke ana TOKEN-ID
```

The token acts as `ana`, so hand it only to that person. [Who can run sortie admin](/guides/recover-access/#who-can-run-sortie-admin) shows the form of the command for a service or a container.

## See also

- [API tokens](/reference/authentication/#api-tokens) for the format and the exact rules.
- [Your personal API token routes](/reference/http-api/#get-apiv1authtokens-list-your-api-tokens) for every field and status code.
