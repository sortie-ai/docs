---
title: "How to Deploy Sortie to Kubernetes"
linkTitle: "Deploy to Kubernetes"
description: "Deploy Sortie to Kubernetes with plain manifests: Deployment, PVC, ConfigMap, Service, Secrets, health probes, storage, and production hardening."
author: Sortie AI
date: 2026-04-07
weight: 190
url: /guides/deploy-sortie-to-kubernetes/
---
Run Sortie in a Kubernetes cluster using plain manifests: a Deployment, PersistentVolumeClaim, ConfigMap, Service, and Secret. One Sortie runs on a database at a time, so the Deployment has one replica, the `Recreate` strategy, and a `ReadWriteOnce` volume. After the deployment you create the administrator through a port-forward.

## Prerequisites

- A Kubernetes cluster (1.25+) with `kubectl` configured
- An agent-specific container image pushed to a registry your cluster can pull from ([how to build one](/guides/use-sortie-in-docker/))
- A tested `WORKFLOW.md` ([quick start](/getting-started/quick-start/))
- API credentials for your agent and tracker

{{% steps %}}

### Build and push your image

Sortie's published image is distroless. It holds the binary and a `NOTICE` file. From a clone of the [Sortie repository](https://github.com/sortie-ai/sortie), build an agent image with one of the example Dockerfiles, then push it to your container registry:

```sh
docker build -f examples/docker/claude-code.Dockerfile -t registry.example.com/sortie-claude:v1.0.0 .
docker push registry.example.com/sortie-claude:v1.0.0
```

For image building details, see [How to use Sortie in Docker](/guides/use-sortie-in-docker/).

### Create the Secret

Store API keys in a Kubernetes Secret, not in the ConfigMap or the Deployment. Run the command that matches your agent and tracker. The commands in this guide use the current namespace of `kubectl`.

### Claude Code with Jira

```sh
kubectl create secret generic sortie-secrets \
    --from-literal=ANTHROPIC_API_KEY="sk-..." \
    --from-literal=SORTIE_JIRA_API_KEY="you@your-org.com:your-api-token" \
    --from-literal=SORTIE_JIRA_ENDPOINT="https://your-org.atlassian.net" \
    --from-literal=SORTIE_JIRA_PROJECT="PROJ"
```

### Claude Code with GitHub Issues

```sh
kubectl create secret generic sortie-secrets \
    --from-literal=ANTHROPIC_API_KEY="sk-..." \
    --from-literal=SORTIE_GITHUB_TOKEN="ghp_..." \
    --from-literal=SORTIE_GITHUB_PROJECT="owner/repo"
```

### Copilot with GitHub Issues

```sh
kubectl create secret generic sortie-secrets \
    --from-literal=GITHUB_TOKEN="github_pat_..." \
    --from-literal=SORTIE_GITHUB_TOKEN="ghp_..." \
    --from-literal=SORTIE_GITHUB_PROJECT="owner/repo"
```

Copilot CLI rejects a classic token (`ghp_`), so `GITHUB_TOKEN` has to be a fine-grained token with the Copilot Requests permission.

The workflow in the next step is for Claude Code with Jira. For another combination, change its `tracker` and `agent` settings, as in the [Copilot tutorial](/getting-started/github-copilot-end-to-end/). For tracker credentials, see [How to connect to Jira](/guides/connect-to-jira/) or [How to connect to GitHub Issues](/guides/connect-to-github/).

### Write the workflow ConfigMap

Save this as `configmap.yaml`, and edit the `data` section to match your tracker and agent:

```yaml {filename="configmap.yaml"}
apiVersion: v1
kind: ConfigMap
metadata:
  name: sortie-workflow
  labels:
    app.kubernetes.io/name: sortie
    app.kubernetes.io/component: orchestrator
    app.kubernetes.io/part-of: sortie
data:
  WORKFLOW.md: |
    ---
    tracker:
      kind: jira
      endpoint: $SORTIE_JIRA_ENDPOINT
      api_key: $SORTIE_JIRA_API_KEY
      project: $SORTIE_JIRA_PROJECT
      query_filter: "labels = 'agent-ready'"
      active_states:
        - To Do
        - In Progress
      in_progress_state: In Progress
      handoff_state: Human Review
      terminal_states:
        - Done
        - Won't Do

    polling:
      interval_ms: 45000

    db_path: /home/sortie/data/.sortie.db

    workspace:
      root: /home/sortie/data/workspaces

    agent:
      kind: claude-code
      command: claude
      max_concurrent_agents: 2

    server:
      port: 7678
    ---

    You are a senior engineer working on {{ .issue.identifier }}: {{ .issue.title }}

    {{ if .issue.description }}
    ## Description

    {{ .issue.description }}
    {{ end }}
```

Tracker credentials use `$VAR` syntax. Sortie expands environment variables at runtime from the Secret. The workflow file itself contains no sensitive values.

For the full list of configuration fields, see the [WORKFLOW.md configuration reference](/reference/workflow-config/). For prompt template syntax, see [How to write prompt templates](/guides/write-prompt-template/).

### Create the PersistentVolumeClaim

The volume holds the database, with the administrator and the API tokens, and the workspaces:

```yaml {filename="pvc.yaml"}
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: sortie-data
  labels:
    app.kubernetes.io/name: sortie
    app.kubernetes.io/component: orchestrator
    app.kubernetes.io/part-of: sortie
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

For the size, see [storage sizing](#storage-sizing).

If your cluster has multiple storage classes, specify one explicitly:

```yaml
spec:
  storageClassName: standard-rwo
  accessModes:
    - ReadWriteOnce
```

### Deploy the application

Keep `replicas` at `1`, because [a second Sortie on the same database does not start](/concepts/persistence/#one-sortie-per-database). Replace `registry.example.com/sortie-claude:v1.0.0` with your image:

```yaml {filename="deployment.yaml"}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sortie
  labels:
    app.kubernetes.io/name: sortie
    app.kubernetes.io/component: orchestrator
    app.kubernetes.io/part-of: sortie
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app.kubernetes.io/name: sortie
  template:
    metadata:
      labels:
        app.kubernetes.io/name: sortie
        app.kubernetes.io/component: orchestrator
        app.kubernetes.io/part-of: sortie
    spec:
      terminationGracePeriodSeconds: 125
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: sortie
          image: registry.example.com/sortie-claude:v1.0.0
          args:
            - "--host"
            - "0.0.0.0"
            - "--log-format"
            - "json"
            - "/home/sortie/config/WORKFLOW.md"
          env:
            - name: SORTIE_DB_PATH
              value: /home/sortie/data/.sortie.db
            - name: SORTIE_WORKSPACE_ROOT
              value: /home/sortie/data/workspaces
            - name: HOME
              value: /home/sortie/data
          ports:
            - name: http
              containerPort: 7678
              protocol: TCP
          envFrom:
            - secretRef:
                name: sortie-secrets
                optional: false
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          startupProbe:
            httpGet:
              path: /readyz
              port: http
            failureThreshold: 30
            periodSeconds: 2
          livenessProbe:
            httpGet:
              path: /livez
              port: http
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          volumeMounts:
            - name: data
              mountPath: /home/sortie/data
            - name: workflow
              mountPath: /home/sortie/config
              readOnly: true
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: sortie-data
        - name: workflow
          configMap:
            name: sortie-workflow
        - name: tmp
          emptyDir:
            sizeLimit: 64Mi
```

Key decisions in this manifest:

| Setting | Rationale |
|---|---|
| `replicas: 1` / `Recreate` | A rollout stops the old pod before it starts the new one |
| `runAsNonRoot` / UID 1000 | Matches the `sortie` user created in agent Dockerfiles. Claude Code refuses to run as root. |
| `readOnlyRootFilesystem` | Write access is restricted to the PVC mount and `/tmp`. Limits the blast radius if the container is compromised. |
| `fsGroup: 1000` | Kubernetes sets group ownership on the PVC to match, so the non-root user can write to it |
| `--host 0.0.0.0` | Lets the probes and the Service reach the HTTP server |
| `--log-format json` | Produces newline-delimited JSON for log aggregation. See [How to monitor with logs](/guides/monitor-with-logs/). |
| `SORTIE_DB_PATH` | Puts the database on the volume. It overrides `db_path` in the workflow. |
| `SORTIE_WORKSPACE_ROOT` | The example images set it to a directory that is read-only here, and Sortie then does not start |
| `HOME` | Coding agents keep their sessions under the home directory. It has to be writable, and on the volume it outlives the pod. It is the volume itself, which exists on the first start, so `git config --global` in a hook works. |
| `/tmp` emptyDir | Sortie and the agents need a writable temporary directory |

The Gemini example image also keeps its sign-in type in `/home/sortie/.gemini/settings.json`. With that image, copy the file to the new home directory once the pod runs:

```sh
kubectl exec deploy/sortie -- sh -c 'mkdir -p "$HOME/.gemini" && cp /home/sortie/.gemini/settings.json "$HOME/.gemini/"'
```

### Expose the Service

A ClusterIP Service makes the dashboard, the API, the metrics, and the health probes reachable inside the cluster:

```yaml {filename="service.yaml"}
apiVersion: v1
kind: Service
metadata:
  name: sortie
  labels:
    app.kubernetes.io/name: sortie
    app.kubernetes.io/component: orchestrator
    app.kubernetes.io/part-of: sortie
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: sortie
    app.kubernetes.io/component: orchestrator
  ports:
    - name: http
      port: 7678
      targetPort: http
      protocol: TCP
```

To reach Sortie from outside the cluster without a port-forward, [add an Ingress](/guides/open-sortie-to-other-machines/#kubernetes-ingress). It needs TLS and a `Host` header passed on unchanged, and Sortie needs `server.public_url` and `server.trusted_proxies`.

### Apply the manifests

```sh
kubectl apply -f pvc.yaml -f configmap.yaml -f deployment.yaml -f service.yaml
```

### Verify the deployment

Check that the pod is ready:

```sh
kubectl get pods -l app.kubernetes.io/name=sortie
```

```text
NAME                      READY   STATUS    RESTARTS   AGE
sortie-7b4f9c6d88-x2k4p   1/1     Running   0          45s
```

Then read the startup log:

```sh
kubectl logs deploy/sortie
```

On a new installation, one line says `no administrator exists`. Sortie already works on issues, and the next step opens the dashboard and the API.

### Create the administrator

{{< callout type="warning" >}}
If you upgraded an installation that ran without sign-in, do not run these commands yet. Creating the administrator turns sign-in on, and scripts without a token stop working. Follow [how to turn on sign-in](/guides/turn-on-sign-in/) instead.
{{< /callout >}}

Ask the running pod for a setup link:

```sh
kubectl exec deploy/sortie -- sortie admin setup-link /home/sortie/config/WORKFLOW.md
```

```text
Database: /home/sortie/data/.sortie.db (a running Sortie uses it)
...
It replaces the setup link before it.
http://localhost:7678/ui/setup#<setup-token>
```

In a second terminal, forward the port and leave the command running:

```sh
kubectl port-forward service/sortie 7678:7678
```

Open the link from the last line in your browser, then [create the administrator](/guides/set-up-sign-in/#create-the-administrator). Use `localhost` for the dashboard from now on, because a sign-in there does not count at `127.0.0.1`. If the pod restarts before you open the link, run the `setup-link` command again.

To set up a cluster without a browser, see [set up without a browser](/guides/set-up-sign-in/#set-up-without-a-browser). `SORTIE_SETUP_TOKEN` can go into the `sortie-secrets` Secret.

### Call the API

A script needs an API token. To have the deployment create it, with no command against the running pod, [declare the account in the workflow](/guides/declare-service-accounts/#deploy-it-to-kubernetes). To create one by hand, which is enough to try the API, use a service account with the role `viewer`. See [how to create a token](/guides/create-api-tokens/#create-a-token) for the other roles. In the pod, create the account and save its token to the file `sortie-token`:

```sh
kubectl exec deploy/sortie -- sortie admin service-account create --role viewer status-check \
    /home/sortie/config/WORKFLOW.md
(umask 077; kubectl exec deploy/sortie -- sortie admin token create --name main status-check \
    /home/sortie/config/WORKFLOW.md > sortie-token)
```

With the port-forward still running, send the request:

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
    curl --fail-with-body -sS -H @- http://localhost:7678/api/v1/state | jq .
```

{{% /steps %}}

## Update the workflow

Edit `configmap.yaml` and apply it:

```sh
kubectl apply -f configmap.yaml
```

The kubelet updates the mounted file, which can take a minute or more. Sortie reads the file again before each poll, so most changes apply without a restart. The log has no `workflow reloaded` line for such an update. If the new file is invalid, Sortie logs `dispatch preflight failed` and starts no new runs until you fix it.

Some settings are read only at start, such as the `server` section, `db_path`, and the tracker connection ([which fields apply when](/reference/workflow-config/#dynamic-reload-1)). The [`access` block](/guides/declare-service-accounts/) is one of them. After you change one of them, or a Secret, restart Sortie:

```sh
kubectl rollout restart deployment sortie
```

## Handle restarts and persistence

The volume holds the database, with run history, retry queues, the administrator, and API tokens, so they outlive the pod. A run that a restart interrupts is recorded as `cancelled`. Sortie dispatches the issue again if it still qualifies. A port-forward ends with its pod, so start it again.

During a rollout, `Recreate` waits for the old pod to end before it starts the new one. When you delete the pod, the Deployment creates the replacement at once. If the old pod takes more than a few seconds to stop its agents, the new one exits, and its log says `This project is already running, so this second Sortie did not start.` These restarts are expected:

```text
NAME                      READY   STATUS             RESTARTS     AGE
sortie-7b4f9c6d88-9qfzt   1/1     Terminating        0            39s
sortie-7b4f9c6d88-x2k4p   0/1     CrashLoopBackOff   1 (4s ago)   16s
```

The new pod runs after the old one has gone, which can take about two minutes. Kubernetes waits longer before each restart, up to five minutes, so allow some extra time.

For what survives a restart, see [how to recover work across restarts](/guides/resume-sessions-across-restarts/).

## Monitor the deployment

### Prometheus

Metrics are at `/metrics` on port 7678. What a scrape without a token gets depends on the target and on setup:

| Target | Before setup | After setup |
|---|---|---|
| Service name, such as `sortie:7678` | `403`, unless `server.allowed_hosts` lists `sortie` | `401` |
| Pod IP, as with a ServiceMonitor | `200` | `401` |

Sortie refuses a token sent over plain HTTP from another pod. To scrape over plain HTTP inside the cluster, add these keys to the `server` section of the ConfigMap, then apply it and restart Sortie:

```yaml
server:
  port: 7678
  metrics_anonymous: true
  allowed_hosts:
    - sortie
```

Anyone who can reach the port can then read the metrics. See [how to monitor with Prometheus](/guides/monitor-with-prometheus/#scrape-without-a-token) for what they contain, and for a scrape with a token over HTTPS.

### Logs

The JSON logs work with log collectors such as Loki, Datadog, CloudWatch, or ELK. Filter by fields like `issue_id`, `session_id`, or `level`:

```sh
kubectl logs deploy/sortie | jq 'select(.level == "ERROR")'
```

See [How to monitor with logs](/guides/monitor-with-logs/) for field descriptions and grep/jq patterns.

## Production considerations

### Resource limits

The default requests (100m CPU, 256Mi memory) and limits (500m CPU, 512Mi memory) are starting points. The agents run inside the same container and use most of them. Check the actual usage with `kubectl top pod`, which needs metrics-server, and adjust:

```yaml
resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: "2"
    memory: 2Gi
```

### Storage sizing

Size the PVC as 4Gi for the database plus space for the workspaces, where agents clone repositories. The database grows with the [agent events of finished runs](/concepts/persistence/#what-sortie-persists-and-why), which Sortie prunes, and SQLite does not shrink the file afterwards.

| Scenario | Workspace space |
|---|---|
| 1–2 agents, small repos (< 100 MB each) | 1Gi |
| 2–5 agents, medium repos (100–500 MB each) | 5Gi |
| 5+ agents, large repos or monorepos | 10Gi+ |

### Node failure

A `ReadWriteOnce` volume attaches to one node at a time. If that node goes down, the new pod cannot start elsewhere until the volume detaches. A volume on local disk cannot move at all, so use network storage, such as EBS, Persistent Disk, or Ceph RBD, if the pod has to move between nodes.

### Security

The Deployment runs as a fixed non-root user, drops all Linux capabilities, mounts the root filesystem read-only, and applies the `RuntimeDefault` seccomp profile. It meets the `restricted` Pod Security Standard. See the [security model](/concepts/security/) for how Sortie isolates workspaces.

### Graceful shutdown

Sortie handles `SIGTERM` for graceful shutdown, and its [shutdown sequence](/reference/cli/#signals) works through a series of bounded waits before the process exits. `terminationGracePeriodSeconds` has to cover their sum, or the kubelet sends `SIGKILL` part way through and the runs still draining reach no exit handler: no run history row, no retry entry. That sum is 120 seconds plus [`agent.stop_grace_ms`](/reference/workflow-config/#agent), so the 125 above is the floor at the default `5000`. Add to it whatever you add to the stop grace.

## Troubleshooting

**Pod stays in `Pending` state:** The PVC cannot be bound. Check that your cluster has a default storage class or that the PVC names one. `kubectl describe pvc sortie-data` shows the reason.

**Pod is in `CrashLoopBackOff`:** Read the log of the last try with `kubectl logs deploy/sortie --previous`. Common causes are a missing variable in the Secret, a [declared token](/guides/troubleshoot-common-failures/#sortie-wont-start-after-a-change-to-declared-accounts) that Sortie cannot use, an invalid workflow file (test it with `sortie validate WORKFLOW.md`), and a directory that Sortie cannot write to. A wrong image name shows as `ImagePullBackOff` instead.

**The log says `This project is already running` and the restarts do not end:** Another pod has the same database open. The `holder_host` field of that log line names it. A second Deployment on the same PVC is one cause. `kubectl describe pvc sortie-data` lists the pods that use the volume under `Used By`. Remove the other one, and Sortie starts at its next restart. If the message begins `Another project is using this database`, give each project its own volume.

Do not delete the `-wal` file beside the database. After a crash it can hold committed changes that are not in the main database file yet, and deleting it loses them or [corrupts the database](https://www.sqlite.org/howtocorrupt.html#_deleting_a_hot_journal).

**Pod is not ready:** `/readyz` returns `503` when the database, the workflow, or the preflight check fails. With the port-forward running, see which one:

```sh
curl -sS http://localhost:7678/readyz | jq .
```

The state endpoint adds the error text of each check. It needs the token from [Call the API](#call-the-api):

```sh
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
    curl --fail-with-body -sS -H @- http://localhost:7678/api/v1/state | jq '.error // (.health)'
```

**Permission denied on the data volume:** `fsGroup: 1000` makes the volume writable, but some storage drivers ignore it. Check the owner:

```sh
kubectl exec deploy/sortie -- ls -la /home/sortie/data
```

If the pod does not stay up long enough for that, or the directory belongs to root alone, add an init container under `spec.template.spec`:

```yaml
initContainers:
  - name: fix-permissions
    image: busybox:1.36
    command: ["sh", "-c", "chown -R 1000:1000 /home/sortie/data"]
    volumeMounts:
      - name: data
        mountPath: /home/sortie/data
    securityContext:
      runAsUser: 0
      runAsNonRoot: false
```

It runs as root, so a namespace that enforces the `restricted` standard rejects it.

## Reference manifests

The Sortie repository holds starting copies of these manifests. Before you apply them, create the Secret, set your image in `deployment.yaml`, and edit the workflow in `configmap.yaml` for your tracker and agent.

| File | Description |
|---|---|
| [`deployment.yaml`](https://github.com/sortie-ai/sortie/blob/main/examples/k8s/deployment.yaml) | Single-replica Deployment with Recreate strategy |
| [`configmap.yaml`](https://github.com/sortie-ai/sortie/blob/main/examples/k8s/configmap.yaml) | Sample WORKFLOW.md mounted into the container |
| [`service.yaml`](https://github.com/sortie-ai/sortie/blob/main/examples/k8s/service.yaml) | ClusterIP Service exposing port 7678 |
| [`pvc.yaml`](https://github.com/sortie-ai/sortie/blob/main/examples/k8s/pvc.yaml) | `ReadWriteOnce` PVC for the database and workspaces |
