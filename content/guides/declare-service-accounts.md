---
title: "How to Provision Sortie API Tokens from Kubernetes Secrets and GitOps"
linkTitle: "API Tokens as Code"
description: "Let your deployment create the API tokens that CI jobs use, from Kubernetes Secrets, files, or environment variables, and rotate, revoke, and roll them back safely."
author: Sortie AI
date: 2027-01-02
weight: 107
url: /guides/declare-service-accounts/
---
Declare service accounts and their API tokens in the workflow file, so that a new deployment accepts your CI job's token without anybody running a command against it. Your secret store holds each token, and the workflow file only says where to read it. The steps apply wherever Sortie runs, and a [Kubernetes example](#deploy-it-to-kubernetes) shows the whole deployment. To create a single account by hand instead, see [how to create API tokens](/guides/create-api-tokens/).

Sortie applies the declaration when it starts. Each change to it, and each new secret value, needs a restart, which stops running agents. Sortie dispatches their issues again if they still qualify.

## Before you start

- Keep the database on storage that survives a restart.
- Copy the database before you upgrade an existing installation. Version 1.34.0 refuses to start on a database that a later release has opened, so going back to it needs that copy.
- Choose each account's role. `viewer` reads, and `operator` can also trigger work, such as `POST /api/v1/refresh`.

{{< callout type="warning" >}}
Declaring an account with the role `admin` creates an administrator, which turns sign-in on at that start. Scripts without a token stop working, also on an installation that has run without sign-in until now. Follow [how to turn on sign-in](/guides/turn-on-sign-in/) first, or declare `viewer` and `operator` accounts only.
{{< /callout >}}

## Declare an account

{{% steps %}}

### Generate a token

```bash
(umask 077; sortie admin token generate > ci-token)
```

The command needs no workflow file, database, or running Sortie, and it stores nothing. Run it wherever you create secrets, then move the value into your secret store. Do this once for each token, because two entries cannot share a value.

### Add the declaration

Put an `access` block in the settings at the top of the workflow file:

```yaml {filename="WORKFLOW.md (front matter)"}
access:
  revision: 1
  service_accounts:
    - name: ci
      bindings:
        - role: operator
      tokens:
        - name: main
          secret: $CI_SORTIE_TOKEN
```

`secret` names an environment variable of the Sortie process. To read a file instead, write `secret_file` with its path in place of `secret`. Choose a variable that no other setting uses. All keys and their rules are in the [configuration reference](/reference/workflow-config/#access).

### Check the file

```bash
sortie validate WORKFLOW.md
```

This catches a misspelled key, a wrong role, or a token written into the file. It does not read the secrets, so a missing variable or a damaged token shows only at start.

### Start Sortie with the secret

```bash
CI_SORTIE_TOKEN="$(cat ci-token)" sortie WORKFLOW.md
```

The log says `access declaration applied`. If a secret is missing or is not a token of this kind, Sortie does not start, and the log says `failed to apply the access declaration` with the entry at fault. See [the messages](/reference/errors/#access-declaration).

{{% /steps %}}

## Deploy it to Kubernetes

This adds a declared account to the manifests from [how to deploy Sortie to Kubernetes](/guides/deploy-sortie-to-kubernetes/). The token goes into a Secret of its own, mounted as a file.

Create the Secret from the file that you generated:

```bash
kubectl create secret generic sortie-access --from-file=ci-token
```

If Helm, Terraform, or a GitOps tool applies your manifests, have it produce the same object. Fill in the value from your secret manager, and keep the real one out of Git:

```yaml {filename="secret-access.yaml"}
apiVersion: v1
kind: Secret
metadata:
  name: sortie-access
  labels:
    app.kubernetes.io/name: sortie
    app.kubernetes.io/component: orchestrator
    app.kubernetes.io/part-of: sortie
type: Opaque
stringData:
  ci-token: sortie_sa_REPLACE_WITH_A_GENERATED_TOKEN
```

Sortie refuses to start with the placeholder in place.

In `configmap.yaml`, add the block inside the front matter of `WORKFLOW.md`, between the two `---` lines:

```yaml {filename="configmap.yaml (inside WORKFLOW.md)"}
    access:
      revision: 1
      service_accounts:
        - name: ci
          bindings:
            - role: operator
          tokens:
            - name: main
              secret_file: /home/sortie/secrets/ci-token
```

In `deployment.yaml`, add the mount to the `sortie` container and the volume to the pod:

```yaml {filename="deployment.yaml (additions)"}
spec:
  template:
    spec:
      containers:
        - name: sortie
          volumeMounts:
            - name: access
              mountPath: /home/sortie/secrets
              readOnly: true
      volumes:
        - name: access
          secret:
            secretName: sortie-access
```

These lines extend the existing lists. They are not a manifest to apply on their own. Then apply the files:

```bash
kubectl apply -f configmap.yaml -f deployment.yaml
kubectl rollout status deployment sortie
kubectl logs deploy/sortie | grep 'access declaration'
```

To try the token, forward the port in a second terminal with `kubectl port-forward service/sortie 7678:7678`, then send a request:

```bash
printf 'Authorization: Bearer %s\n' "$(cat ci-token)" |
  curl --fail-with-body -sS -H @- http://localhost:7678/api/v1/state
```

A CI job outside the pod needs HTTPS, because Sortie refuses a token sent over plain HTTP across a network. See [how to open Sortie to other machines](/guides/open-sortie-to-other-machines/).

### Restart after a change

A Deployment starts a rollout [only when its pod template changes](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment), so a changed ConfigMap or Secret alone restarts nothing. After a later change, run:

```bash
kubectl rollout restart deployment sortie
```

With GitOps, change something in the pod template in the same commit, and the Deployment rolls out by itself. An annotation that repeats the revision works:

```yaml
spec:
  template:
    metadata:
      annotations:
        sortie-access-revision: "2"
```

The Deployment uses `Recreate`, so the old pod is gone before the new one starts. A declaration or secret that Sortie rejects leaves you without a running pod until you fix it. Run `sortie validate` on the workflow in your pipeline, and check that each Secret key you name exists.

## Change the declaration

Raise `revision` each time you add, remove, or edit an entry. Replacing only the value behind a `secret` or `secret_file` needs no raise.

The number protects you from older copies. Sortie ignores a declaration whose revision is lower than the one it applied last, and applies an equal one at every start. If you edit entries without raising the number, an older copy with the same number can later replace your change. That [ends the newer tokens for good](#roll-back).

## Rotate a token

Replacing a value in place cuts the old token off at the next start. To give clients time to move, declare both tokens for a while, with one restart to add the new one and another to remove the old one.

To find a value that is due, read the `CREATED` column of `sortie admin token list ci`. For a value that the block added, it shows the start that first applied it, which can be long after you generated it. A token issued by hand keeps its issue time when you declare it. The time starts over in a new, empty database and in a restored copy that doesn't hold the value yet. If your rotation policy counts from the day of generation, record that day with the secret.

{{% steps %}}

### Add the second token

Generate a value, store it under a new Secret key or variable, and add an entry beside the old one:

```yaml
access:
  revision: 2
  service_accounts:
    - name: ci
      bindings:
        - role: operator
      tokens:
        - name: main
          secret_file: /home/sortie/secrets/ci-token
        - name: next
          secret_file: /home/sortie/secrets/ci-token-next
```

In Kubernetes, the Secret now needs both keys. Restart Sortie.

### Move the clients

Give every client the new value. Then check that the old one is no longer in use:

```bash
sortie admin token list ci
```

Wait until `LAST USED` of `next` shows a time and that of `main` stops moving. Sortie records a use at most once a minute, so watch for longer than the pause between two calls of your job. In Kubernetes, [run the command in the pod](/guides/recover-access/#kubernetes-pod).

### Remove the old token

Delete the `main` entry, raise `revision` to `3`, and restart. Sortie revokes the old token. Delete its secret only after that start, because a restart with the old declaration still needs it.

{{% /steps %}}

### Rotation by a secret manager

A secret manager changes a value without a commit, and Sortie reads secrets only at start. The new value has to reach the variable or file that Sortie reads, and Sortie has to restart after it does. In Kubernetes, have your secret tooling or pipeline run `kubectl rollout restart deployment sortie` once the Secret has changed. `revision` stays as it is.

With a single entry, the old token stops at that restart. To keep an overlap without editing the block each time, declare a pair of entries once:

```yaml
access:
  revision: 2
  service_accounts:
    - name: ci
      bindings:
        - role: operator
      tokens:
        - name: blue
          secret_file: /home/sortie/secrets/ci-token-blue
        - name: green
          secret_file: /home/sortie/secrets/ci-token-green
```

Give each its own value, under its own Secret key in Kubernetes. While the clients use `blue`, write a newly generated value to `green` and restart Sortie. `blue` keeps working and the previous `green` value is revoked. Then move the clients to `green`. The next rotation does the same with `blue`.

Change one value for each restart, and only after the clients have left it. Changing both cuts every client off. Never bring back an earlier value, because Sortie refuses a revoked one.

## If a declared token leaks

Revoke it first. This works on a declared account without a restart, through `sortie admin` or the [API](/reference/http-api/#post-apiv1service-accountsidtokenstoken_idrevoke-revoke-an-api-token):

```bash
sortie admin token list ci
sortie admin token revoke ci TOKEN-ID
```

Then generate a new value, put it in place of the leaked one in your secret store, and restart Sortie. Until you do, each start logs `declared token value was refused because its token has ended` and continues without that token. Replace the stored value even if nothing else uses it, because a [restored database](#restore-a-database) can bring a revoked token back.

For a token of an `admin` account, also [check what its holder changed](/guides/create-api-tokens/#if-the-token-had-the-admin-role).

## Remove an account

Delete its entry, raise `revision`, and restart. Sortie disables the account and revokes its tokens, including ones that somebody issued by hand. A token value that you move to another entry keeps working.

Declaring the name again enables the account, but its clients need new values. To remove the last declared account, keep the block and empty the list:

```yaml
access:
  revision: 4
  service_accounts: []
  allow_empty: true
```

Deleting the whole `access` block removes nothing. The accounts stay enabled, their tokens keep working, and `sortie admin` and the API still refuse to change them. Sortie warns about this at every start.

## Roll back

A rollback of your deployment that brings back a lower `revision` changes no account or token. Sortie starts, reads no secret, and logs `access declaration is older than the applied one and was not applied`.

To return to earlier entries on purpose, copy them and give them a revision above the applied one. A token that was revoked in the meantime stays refused, also when its entry returns, so that entry needs a newly generated value. An old copy of a value that you rotated does not cut off the current token under the same entry name.

A rollback that keeps the same number is applied like any change. Accounts and tokens that only the newer copy declared are disabled or revoked, and their values are refused from then on.

## Restore a database

After you [restore a copy](/concepts/persistence/#accounts-and-access), the next start applies your current declaration on top of it. Accounts and tokens that you removed from the declaration since the copy are disabled or revoked again. A revocation that you made with `sortie admin` or the API after the copy is lost, so a leaked value that is still declared works again. Make sure that your secret store holds the replacement.

A new, empty database gets the declared accounts with the same token values, so clients keep working.

## Declare accounts that already exist

Name an existing service account in the block, and Sortie takes it over with the declared role. From then on you change it in the file. A disabled account of that name is enabled again.

Tokens that somebody issued by hand keep working, and Sortie lists their IDs in a warning at every start until you declare or revoke them. Raising the account's role does not raise what they can do. If you declare the value of such a token, it becomes a declared one. It loses its expiry date and takes the role cap of the entry, or none.

## Keep the secrets away from agents

Sortie removes the variables that `access` names before it starts anything, so agents and hooks do not inherit them. This prevents accidents and is not isolation. A process under the same account can still read [a secret file or the start environment of Sortie](/concepts/security/#declared-token-secrets). Declare the lowest role that does the job.
