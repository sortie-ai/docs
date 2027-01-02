---
title: "How to Monitor with Prometheus"
linkTitle: "Monitor with Prometheus"
description: "Scrape Sortie metrics with Prometheus, with an API token or without one, import the Grafana dashboard, and alert on stalled work, failed dispatches, and token use."
author: Sortie AI
date: 2026-03-26
weight: 170
url: /guides/monitor-with-prometheus/
---
Collect agent sessions, token use, dispatches, and retries from Sortie in Prometheus, then chart them in Grafana and alert on failures. The recommended scrape sends an API token, so it works before sign-in is on and keeps working after. If you want no token, see [Scrape without a token](#scrape-without-a-token).

## Prerequisites

- Sortie installed and running ([installation guide](/getting-started/installation/))
- Prometheus installed, with permission to edit its configuration
- For a Prometheus on another machine, an [HTTPS address for Sortie](/guides/open-sortie-to-other-machines/)
- Grafana, if you want the dashboard

## Set up the scrape

{{% steps %}}

### Check that Sortie serves metrics

Metrics are at `/metrics`, on the same port as the dashboard and the API. On the machine that runs Sortie, run:

```bash
curl -sS http://localhost:7678/metrics | grep -E 'sortie_build_info\{|"error":'
```

If Sortie serves HTTPS itself, use its `https://` address instead.

| Output | Meaning |
|---|---|
| `sortie_build_info{...} 1` | Sortie serves metrics here without a token. |
| `{"error":{"code":"authentication_required",...}}` | Sign-in is on, and Prometheus needs the token from the next step. |
| `Failed to connect to localhost port 7678` | Sortie isn't running, uses another port, or serves no port. Look for `http server listening` in its startup log. |

### Store a token for Prometheus

[Create a service account and a token](/guides/create-api-tokens/#create-a-token) with the role `viewer`. You can do this before sign-in is on.

Put the token in a file that only root and Prometheus can read. These commands assume that Prometheus runs under an account and group named `prometheus`:

```bash
sudo install -o root -g prometheus -m 0640 /dev/null /etc/prometheus/sortie-token
sudo tee /etc/prometheus/sortie-token > /dev/null
```

The second command waits for input. Paste the token, press Enter, then press Ctrl+D.

If Prometheus runs in a container, mount the file and make it readable for the user inside. The `prom/prometheus` image runs as user ID `65534`, so on the host run `sudo chown 65534 <file>` and `sudo chmod 0400 <file>`.

### Add Sortie as a Prometheus scrape target

{{< callout type="warning" >}}
Do not send the token to another machine over plain HTTP. Sortie refuses it with `403`, whether sign-in is on or off, and anyone on the network path can read it.
{{< /callout >}}

If Prometheus runs on another machine, scrape the HTTPS address of Sortie:

```yaml {filename="prometheus.yml"}
scrape_configs:
  - job_name: "sortie"
    scheme: https
    authorization:
      credentials_file: /etc/prometheus/sortie-token
    static_configs:
      - targets: ["sortie.example.com"]
    scrape_interval: 15s
```

Without a port, Prometheus uses 443. If Sortie serves HTTPS itself, add its port, such as `sortie.example.com:7678`. If a private authority signed the certificate, add its CA certificate to the job:

```yaml
    tls_config:
      ca_file: /etc/prometheus/ca.pem
```

If Prometheus runs on the same machine and Sortie serves plain HTTP, scrape `localhost`. The token needs no HTTPS there:

```yaml {filename="prometheus.yml"}
scrape_configs:
  - job_name: "sortie"
    authorization:
      credentials_file: /etc/prometheus/sortie-token
    static_configs:
      - targets: ["localhost:7678"]
    scrape_interval: 15s
```

Inside a container, `localhost` is the container itself, so a Prometheus in its own container needs the HTTPS address.

Reload Prometheus:

```bash
sudo kill -HUP "$(pidof prometheus)"
```

`curl -X POST http://localhost:9090/-/reload` does the same if Prometheus was started with `--web.enable-lifecycle`.

Open `http://localhost:9090/targets`. After the first scrape, the `sortie` target is **UP**. If it is **DOWN**, see [If the target is down](#if-the-target-is-down).

Prometheus reads the token file again for each scrape. When you [replace the token](/guides/create-api-tokens/#replace-a-token-without-an-outage), change the file. No reload is needed.

### Query the metrics

Run these queries in Prometheus:

| Query | Result |
|---|---|
| `sortie_build_info` | `1`, with the version of Sortie in the label `version` |
| `sortie_sessions_running` | Agent sessions running at the moment, `0` when Sortie is idle |
| `sum by (outcome) (increase(sortie_dispatches_total[1h]))` | Dispatches in the last hour by outcome |
| `sum by (model) (increase(sortie_tokens_total{type=~"input\|output"}[1h]))` | Tokens used in the last hour by model, with `<none>` for a run whose agent named no model |

The first two return data right after the first scrape. The others stay empty until Sortie has dispatched an issue and an agent has reported its model or tokens. An outcome that has not occurred since Sortie started has no series.

{{% /steps %}}

## Scrape without a token

Anyone who can reach the port can then read the metrics. They include model names, token use, agent tool names, dispatch rule names, SSH worker host names, and the first 64 characters of each self-review verification command. If that is too much for your network, use a token. For how Sortie answers a scrape in each state of sign-in, see [who can read the metrics](/reference/prometheus-metrics/#who-can-read-the-metrics).

By default Sortie listens on `127.0.0.1`. For a Prometheus on another machine, start Sortie with `--host 0.0.0.0` or set `server.host`, after you have gone through [Before you open the port](/guides/open-sortie-to-other-machines/#before-you-open-the-port).

The scrape job has no `authorization` and no `scheme`:

```yaml {filename="prometheus.yml"}
scrape_configs:
  - job_name: "sortie"
    static_configs:
      - targets: ["192.168.1.5:7678"]
    scrape_interval: 15s
```

If Sortie is served over HTTPS, keep `scheme: https`.

### While sign-in is off

A new installation answers this scrape at an IP address or `localhost`. For a target with a DNS name, such as `build-box:7678`, list the name without its port and restart Sortie:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  allowed_hosts: ["build-box"]
```

The host name in `server.public_url` is accepted too.

An installation that you upgraded from a version without sign-in answers under any name as long as `server.allowed_hosts` is not set. Once you set it, a scrape under a name that is not listed gets `403`, so list every name that your clients use.

This scrape stops with `401` when you create the administrator, because that turns sign-in on. A listed name does not change that.

### With sign-in on

Set `server.metrics_anonymous`, list the DNS name of the target if it has one, and restart Sortie:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  metrics_anonymous: true
  allowed_hosts: ["build-box"]
```

This opens `/metrics` only. The API still asks for a session or a token. You can set it before you turn sign-in on, so that the scrape continues without a gap.

Remove `authorization` from the scrape job. Sortie does not read a token in such a scrape, and over plain HTTP others on the network could.

## If the target is down

The **Targets** page of Prometheus shows the reason beside the target.

| Reason | What to do |
|---|---|
| `server returned HTTP status 401 Unauthorized` or `403 Forbidden` | The network works, and Sortie or a proxy in front of it refused the scrape. Ask for the cause as shown below. |
| `server returned HTTP status 400 Bad Request` | Sortie may serve HTTPS on this port. Add `scheme: https`. |
| `connection refused`, `no route to host`, `no such host`, or `context deadline exceeded` | Prometheus got no answer. Check that Sortie runs, that it listens beyond `127.0.0.1`, and that the target's name, port, and firewall rules are right. |
| `tls: failed to verify certificate` | Set `ca_file` to the authority that signed the certificate, and use a name that the certificate contains. |
| `unable to read authorization credentials` | Check the path of the token file and that the account of Prometheus can read it. |

For `401` and `403`, send the same request from the machine that runs Prometheus, with the URL of the target:

```bash
printf 'Authorization: Bearer %s\n' "$(sudo cat /etc/prometheus/sortie-token)" |
  curl -sS -H @- https://sortie.example.com/metrics |
  grep -E 'sortie_build_info\{|"error":'
```

If the scrape job sends no token, leave out the `printf` line and `-H @-`. For a private authority, add `--cacert /etc/prometheus/ca.pem`.

A refusal by Sortie prints a `code` and a `message`:

```json
{"error":{"code":"authentication_required","message":"This API token is not known here, was revoked, or has expired, or its owner is disabled. A password reset revokes the personal tokens of that user. Create a new personal token, or ask an administrator for a new service account token."}}
```

Look up the code in [Sortie answers 401, 403, or 503](/guides/troubleshoot-common-failures/#sortie-answers-401-403-or-503). If the command prints nothing, run it without `grep`. An answer in another form comes from a proxy, for example one that [asks for its own password](/guides/open-sortie-to-other-machines/#if-your-proxy-asks-for-a-password).

## Import the Grafana dashboard

Download [`grafana-dashboard.json`](/downloads/grafana-dashboard.json), [import it in Grafana](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/), and select your Prometheus data source. It needs Grafana 10 or later.

The dashboard shows sessions and free slots, token use, dispatches, worker exits and durations, retries, polling, tracker calls, CI feedback, self-review, and reactions. The [metrics reference](/reference/prometheus-metrics/#grafana-dashboard) lists each panel with its metric. Panels for features you don't use stay empty.

Most panels compute rates over 5 minutes, so keep `scrape_interval` at 1 minute or less.

## Add alerts

Use these expressions in Prometheus alerting rules or Grafana alerts, and adjust the thresholds to your workload.

**The scrape stopped.** Sortie is down or unreachable, or it refuses the scrape, for example because the token expired. Use `for: 5m`. While the scrape is down, the alerts below have no new data, so set this one up first.

```promql
up{job="sortie"} == 0
```

**No dispatch in 30 minutes.** Sortie is stalled, or the tracker has no work for it. Use this only where you expect a steady flow of issues. It starts to apply after the first dispatch since Sortie started.

```promql
rate(sortie_dispatches_total{outcome="success"}[30m]) == 0
```

**More than 10% of dispatches fail.** Sortie could not start the work, for example because an agent setting was refused. The log has the cause at `ERROR`. A run that fails after its dispatch counts in `sortie_worker_exits_total{exit_type="error"}` instead.

```promql
sum(rate(sortie_dispatches_total{outcome="error"}[5m]))
  / sum(rate(sortie_dispatches_total[5m])) > 0.1
```

**More than 100,000 tokens in an hour.** The filter leaves out `cache_read` and `cache_write`, because `input` already includes them.

```promql
sum(increase(sortie_tokens_total{type=~"input|output"}[1h])) > 100000
```

**All slots are full.** Agents are stalled, or the concurrency limit is too low for the workload. Use `for: 15m`, because short periods at the limit are normal.

```promql
sortie_slots_available == 0
```

**Auto-merge keeps escalating.** Sortie repeatedly gave up on merging pull requests and handed them to a person. A single escalation does not trigger this.

```promql
increase(sortie_reactions_auto_merge_total{result="escalated"}[6h]) > 2
```

## Related pages

- [Aggregate metrics across instances](/guides/aggregate-metrics-across-instances/) for more than one Sortie
- [Prometheus metrics reference](/reference/prometheus-metrics/) for every metric and label
- [Control costs](/guides/control-costs/) to limit token use instead of only alerting on it
