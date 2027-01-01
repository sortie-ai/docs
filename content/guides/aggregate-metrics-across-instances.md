---
title: "How to Aggregate Metrics Across Multiple Sortie Instances"
linkTitle: "Aggregate Across Instances"
description: "See runs, tokens, and cost across all your Sortie instances in one Prometheus, or collect a usage report from each of them on a schedule."
author: Sortie AI
date: 2026-08-08
weight: 175
url: /guides/aggregate-metrics-across-instances/
---
Get figures for all your Sortie instances in one place. Choose by what you need:

- For dashboards and alerts, [scrape every instance with one Prometheus](#scrape-every-instance-with-prometheus).
- For run counts, tokens, and cost over a fixed range, such as a nightly cost report, collect a report from each instance [over HTTP](#collect-reports-over-http) or [from its database file](#collect-reports-from-the-database-file).

You can use both.

## Before you start

You need two or more running instances. See [run multiple workflows](/guides/run-multiple-workflows/) or [orchestrate across repositories](/guides/orchestrate-across-repositories/).

Each Sortie has its own accounts, so a token from one instance gets `401` from another. On every instance that requires sign-in, [create a service account with the role `viewer` and a token](/guides/create-api-tokens/#create-a-token). Give Prometheus and the report script separate service accounts, so that you can revoke one without stopping the other.

Sortie refuses a token sent over plain HTTP, unless the address is `localhost` or a loopback address such as `127.0.0.1`. To send a token to an instance on another machine, [give that instance an HTTPS address](/guides/open-sortie-to-other-machines/) first.

## Scrape every instance with Prometheus

[Monitor with Prometheus](/guides/monitor-with-prometheus/) covers the setup for one instance, including the credentials file and its permissions. This section shows what changes with several.

### With a token for each instance

This works before and after sign-in is turned on. A Prometheus scrape job sends one token to all its targets, so give each instance its own job and credentials file:

```yaml {filename="prometheus.yml"}
scrape_configs:
  - job_name: "sortie-frontend"
    scheme: https
    authorization:
      credentials_file: /etc/prometheus/tokens/frontend.token
    static_configs:
      - targets: ["frontend.example.com"]
        labels:
          job: "sortie"

  - job_name: "sortie-backend"
    scheme: https
    authorization:
      credentials_file: /etc/prometheus/tokens/backend.token
    static_configs:
      - targets: ["backend.example.com"]
        labels:
          job: "sortie"
```

Each `job_name` has to be unique. The `job` label under `labels` replaces it on the metrics, so `job="sortie"` selects all instances. The `instance` label is the target as you wrote it, here `frontend.example.com` and `backend.example.com`.

If you change a target from `frontend.example.com:7678` to an HTTPS address, its `instance` label changes too, and your graphs show it as a new instance.

### Without tokens

One job can hold all the targets if every instance serves its metrics without a token:

```yaml {filename="prometheus.yml"}
scrape_configs:
  - job_name: "sortie"
    static_configs:
      - targets:
          - "frontend.example.com:7678"
          - "backend.example.com:7678"
```

What an instance needs for this depends on its state:

| Instance | What it needs |
|---|---|
| Upgraded from version 1.33.0, sign-in is off | Nothing, unless `server.allowed_hosts` is set. Then the list has to contain the name that Prometheus uses. |
| New installation, not set up yet | The name in `server.allowed_hosts`. A target with an IP address or `localhost` needs no entry. |
| Sign-in is on | `server.metrics_anonymous: true`, and the name in `server.allowed_hosts` unless the target is an IP address or `localhost`. |

For example, on the first instance:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  metrics_anonymous: true
  allowed_hosts: ["frontend.example.com"]
```

Each instance lists its own name. A name that is already in its `server.public_url` needs no second entry. Restart Sortie after you change these keys.

{{< callout type="warning" >}}
With `metrics_anonymous`, anyone who can reach the port can read the metrics. And while sign-in is off, setting `allowed_hosts` closes every name that is not listed to callers without a password or token, so list all the names your clients use.
{{< /callout >}}

You can mix both kinds of job in one Prometheus. With `job: "sortie"` on the jobs that send a token, the queries below cover all instances.

### Query one instance or all of them

A sum leaves out an instance that Prometheus cannot scrape, so first list the instances that are down:

```promql
up{job="sortie"} == 0
```

For an instance in the result, see [Monitor with Prometheus](/guides/monitor-with-prometheus/).

Compare token use per second between instances:

```promql
sum by (instance) (rate(sortie_tokens_total{type=~"input|output"}[1h]))
```

Add all instances together:

```promql
sum(rate(sortie_tokens_total{type=~"input|output"}[1h]))
```

Keep the `type` filter. `cache_read` and `cache_write` are parts of `input`, so without the filter those tokens count twice.

The same pattern works for every counter in the [Prometheus metrics reference](/reference/prometheus-metrics/).

### Adapt the Grafana dashboard

The [Grafana dashboard](/downloads/grafana-dashboard.json) has no instance selector. With several instances in one data source, panels such as **Sessions Running** show one value per instance, all with the same name. Panels such as **Dispatch Outcomes** show the sum of all instances.

To select an instance, add a dashboard variable named `instance` with the query `label_values(sortie_build_info, instance)`, and add `instance=~"$instance"` to the metrics in each panel's queries.

## Collect reports over HTTP

A report is one JSON document with run counts, success rate, durations, tokens, and cost for a range you choose. The script below requests the last 24 hours from [`GET /api/v1/stats`](/reference/http-api/#get-apiv1stats-run-statistics) on each instance and posts each report to your own endpoint. It works for one instance too.

{{% steps %}}

### Store a header file for each instance

On the machine that runs the script, as the account that runs it, write each token to a file named after the instance. That account needs write access to the directory. The file keeps the token out of the process list.

```sh
mkdir -p /etc/sortie-collector
cd /etc/sortie-collector
umask 077
printf 'Authorization: Bearer %s\n' "$FRONTEND_TOKEN" > frontend.header
printf 'Authorization: Bearer %s\n' "$BACKEND_TOKEN" > backend.header
```

### Save the script

List a name and an address for each instance between the `EOF` lines. In this example, `frontend` runs on the same machine as the script and `backend` on another one.

```sh {filename="collect-stats.sh"}
#!/bin/sh
receiver=https://metrics.example.com/sortie
report=$(mktemp) || exit 1
trap 'rm -f "$report"' EXIT
failed=0

while read -r name url; do
  : > "$report"
  if ! status=$(curl -sS --max-time 60 -o "$report" -w '%{http_code}' \
      -H "@/etc/sortie-collector/$name.header" "$url/api/v1/stats?since=24h") ||
      [ "$status" != 200 ]; then
    echo "$name: no report, HTTP status $status" >&2
    cat "$report" >&2
    failed=1
  elif ! curl -fsS --max-time 60 -o /dev/null -H 'Content-Type: application/json' \
      --data-binary "@$report" "$receiver?instance=$name"; then
    echo "$name: the receiver did not accept the report" >&2
    failed=1
  fi
done <<EOF
frontend http://localhost:7678
backend https://backend.example.com
EOF

exit "$failed"
```

The script posts only an answer with status `200`. If your endpoint needs a credential, add it to the second `curl` command.

### Run it and check the exit status

```sh
sh collect-stats.sh
```

No output and exit status `0` mean that every report arrived. If one instance fails, the script goes on with the rest and exits with `1`. With a wrong token for `backend`, it prints:

```text
backend: no report, HTTP status 401
{"error":{"code":"authentication_required","message":"This API token is not known here, was revoked, or has expired, or its service account is disabled. An administrator can issue a new one."}}
```

Then run the script every 24 hours from cron or a systemd timer, and let that job alert you when it fails.

{{% /steps %}}

`since=24h` counts back from the moment of the request. To collect a fixed day, or to repeat a day that failed, use dates such as `since=2026-07-01&until=2026-07-02`. A date means 00:00 UTC, and a run belongs to the range in which it finished.

An upgraded instance with sign-in off also answers without a token. In that case the header file can be empty. A new installation needs a token even before it is set up, unless `server.trust_network` is `true`. `server.metrics_anonymous` does not open this route.

## Collect reports from the database file

On the machine that runs Sortie, `sortie stats` prints the same report from the database file. It needs no token and no HTTP port, and it works beside a running Sortie. Run it as the account that runs Sortie:

```sh
sortie stats --format json --since 24h /srv/frontend/WORKFLOW.md > report.json &&
  curl -fsS -H 'Content-Type: application/json' --data-binary @report.json \
    'https://metrics.example.com/sortie?instance=frontend'
```

Do not pipe one command into the other. If `sortie stats` failed, the pipe would post an empty body.

On Linux and macOS, a new database is readable only by the account that runs Sortie and by root. Another account gets `no permission to read` the file. A database created by version 1.33.0 or earlier keeps its file mode, which often lets other accounts read it while Sortie runs. When Sortie is stopped, `sortie stats` can fail for them.

For several instances on one machine, run the command once for each workflow file, as the account of that instance. If an instance gets its database path from `SORTIE_DB_PATH`, set the same value for its command only. If the variable is set for all of them, every report comes from the same database.

## Combine the reports

Identify an instance by the name you send with the report. `workflow_path` and `db_path` in the report are paths on its own machine, and two containers often have the same ones. They also show your directory names to whoever receives the report.

Add up `runs`, `succeeded`, `tokens`, and `cost_usd` from `summary`, and watch for these fields:

| Field | What to do |
|---|---|
| `summary.success_rate`, `summary.duration_seconds` | Do not add or average them across instances. Divide the total of `succeeded` by the total of `runs` for the success rate. |
| `summary.tokens`, `summary.cost_usd` | Unless `summary.runs` is `0`, `null` means unknown, not zero. Your total then leaves this instance out. |
| `summary.tokens_lower_bound`, `summary.cost_lower_bound` | If one is `true`, the real figure can be higher, and so can your total. |
| `by_model` | A run that used several models counts in the row of each. Take run totals from `summary`. |
| `warnings` | If it is not empty, the database lacks some of the figures. The text names what is missing. |

The [`sortie stats` reference](/reference/cli/#stats) describes every field.
