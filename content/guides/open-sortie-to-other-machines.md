---
title: "How to Open Sortie to Other Machines Safely"
linkTitle: "Access from Other Machines"
description: "Reach the Sortie dashboard and API from other computers through an SSH tunnel, behind Caddy, nginx, Traefik, or a Kubernetes Ingress, or over HTTPS that Sortie serves itself."
author: Sortie AI
date: 2026-12-31
weight: 107
url: /guides/open-sortie-to-other-machines/
---
Give people and scripts on other machines an address where they can sign in to Sortie, without a password or an API token crossing the network in clear text. By default Sortie listens on `127.0.0.1`, so only its own machine reaches it.

Opening the port alone is not enough. At a plain HTTP address such as `http://192.168.1.5:7678`, the dashboard page loads, but Sortie refuses every password and token with `403` and the code `insecure_transport`. Choose one of these instead:

| Your situation | What to do |
|---|---|
| You are the only one who needs access, and you can log in to the server with SSH | [Use an SSH tunnel](#use-an-ssh-tunnel). Sortie's configuration stays as it is. |
| Several people or scripts need access, or a proxy already runs there | [Put a proxy in front of Sortie](#put-a-proxy-in-front-of-sortie) |
| Sortie runs in Kubernetes | [Use an Ingress](#kubernetes-ingress) |
| You have a certificate and want no proxy | [Serve HTTPS from Sortie](#serve-https-from-sortie) |

{{< callout type="warning" >}}
Turn sign-in on before you open the port. On an installation upgraded from version 1.33.0, or with `server.trust_network: true`, everyone who reaches an open address can use the dashboard and its actions until you do. See [how to turn on sign-in](/guides/turn-on-sign-in/) for an upgraded installation and [how to set up sign-in](/guides/set-up-sign-in/) for a new one.
{{< /callout >}}

## Use an SSH tunnel

On your own machine, run this and leave it open:

```bash
ssh -N -L 7678:127.0.0.1:7678 you@server
```

Open `http://localhost:7678` and sign in. SSH encrypts the connection, and Sortie accepts a password over plain HTTP at `localhost`. If port `7678` is taken on your machine, use `-L 8080:127.0.0.1:7678` and open `http://localhost:8080`.

## Put a proxy in front of Sortie

The proxy serves HTTPS and passes requests to Sortie over plain HTTP. It has to do two things:

- pass on the `Host` header that the browser sent, with its port
- send `X-Forwarded-Proto: https`

Sortie needs a host name of its own, such as `sortie.example.com`. A path such as `https://example.com/sortie/` does not work, because the dashboard loads its files from `/ui/` and its data from `/api/` at the root of the host.

Add the matching keys to your workflow file. This is the version for a proxy on the same machine:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  public_url: https://sortie.example.com
  trusted_proxies: ["127.0.0.1"]
```

`public_url` is the address people use. Setup, invite, and reset links start with it. `trusted_proxies` lists the addresses from which Sortie believes `X-Forwarded-Proto`. If your proxy sends `Forwarded` instead, see [which requests count as HTTPS](/reference/authentication/#credentials-and-https). For a proxy in a container or in Kubernetes, [find the address](#find-the-address-of-the-proxy) first.

Restart Sortie after you change a [`server` key](/reference/workflow-config/#server). A restart stops running agents. `sortie validate` checks the values but does not report a misspelled key, so check that the start log shows your list:

```text
level=INFO msg="http server listening" addr=127.0.0.1:7678 transport=http trusted_proxies=[127.0.0.1/32]
```

### Keep the plain port private

Only the proxy should reach port `7678`.

| Where the proxy runs | How Sortie listens |
|---|---|
| On the same machine | Keep the default, `127.0.0.1`. |
| On the same machine, with Sortie in a container | Listen on `0.0.0.0` inside the container and publish the port with `-p 127.0.0.1:7678:7678`. |
| In a container on the same Docker network | Listen on `0.0.0.0` inside the container and publish no port. |
| In the same Kubernetes cluster | Listen on `0.0.0.0` inside the pod and keep the Service at `ClusterIP`. |

The [example images](https://github.com/sortie-ai/sortie/tree/main/examples/docker) and the manifests in the [Kubernetes guide](/guides/deploy-sortie-to-kubernetes/) already listen on `0.0.0.0`. The published distroless image does not, so pass `--host 0.0.0.0` before the workflow path there.

### Caddy

Caddy sends both headers and gets a certificate for a public name by itself.

```text {filename="Caddyfile"}
sortie.example.com {
    reverse_proxy 127.0.0.1:7678
}
```

### nginx

```nginx {filename="/etc/nginx/conf.d/sortie.conf"}
server {
    listen 80;
    server_name sortie.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name sortie.example.com;

    ssl_certificate     /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:7678;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

{{< callout type="warning" >}}
Do not leave out the `Host` line. Without it, nginx sends `127.0.0.1:7678` as the host. Sortie then takes every request for a local one, so sign-in works, nothing is logged, and the protection against plain HTTP is gone. See [why Sortie relies on this header](/concepts/security/#passwords-and-tokens-need-https).
{{< /callout >}}

Use `$http_host`, not `$host`. `$host` drops the port, and on a port other than 443 some browsers then get `cross_origin_request_rejected` for every action.

### Traefik with Docker Compose

Traefik sends both headers by default. Add the labels to your Sortie service, and keep its image, command, volumes, and environment as they are:

```yaml {filename="compose.yaml"}
services:
  traefik:
    image: traefik:v3
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.le.acme.tlschallenge=true
      - --certificatesresolvers.le.acme.email=you@example.com
      - --certificatesresolvers.le.acme.storage=/acme/acme.json
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - acme:/acme

  sortie:
    image: sortie-claude
    labels:
      - traefik.enable=true
      - traefik.http.routers.sortie.rule=Host(`sortie.example.com`)
      - traefik.http.routers.sortie.entrypoints=websecure
      - traefik.http.routers.sortie.tls.certresolver=le
      - traefik.http.services.sortie.loadbalancer.server.port=7678

volumes:
  acme:

networks:
  default:
    ipam:
      config:
        - subnet: 172.30.7.0/24
```

The fixed `subnet` keeps the address range the same when Compose creates the network again. Pick a range that is free on your machine, and list it in Sortie's workflow file:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  public_url: https://sortie.example.com
  trusted_proxies: ["172.30.7.0/24"]
```

### Kubernetes Ingress

This Ingress sends traffic to the Service from the [Kubernetes guide](/guides/deploy-sortie-to-kubernetes/#expose-the-service). The Secret and the Ingress have to be in the namespace of that Service. The commands here and in that guide name no namespace, so they use the current one of `kubectl`. If you deployed Sortie to another one, add `-n <namespace>` to the commands that follow, apart from `kubectl get ingressclass`.

Store the certificate first:

```bash
kubectl create secret tls sortie-tls --cert=fullchain.pem --key=privkey.pem
```

```yaml {filename="ingress.yaml"}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sortie
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - sortie.example.com
      secretName: sortie-tls
  rules:
    - host: sortie.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: sortie
                port:
                  name: http
```

Set `ingressClassName` to a class that `kubectl get ingressclass` prints. The redirect from HTTP to HTTPS depends on the controller too, so look for it in the controller's documentation. Then create the Ingress:

```bash
kubectl apply -f ingress.yaml
```

In the `server` section of the ConfigMap, set `public_url`, and set `trusted_proxies` to the [pod range of the cluster](#find-the-address-of-the-proxy). Apply the ConfigMap and restart Sortie:

```bash
kubectl rollout restart deployment sortie
```

### If a load balancer in front of the proxy ends HTTPS

The proxy then receives plain HTTP and reports `http`, so Sortie refuses sign-in. Let the proxy pass on what the load balancer reported:

| Proxy | Setting |
|---|---|
| Caddy | `trusted_proxies static <load balancer range>` in the global `servers` block |
| nginx | `proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;` |
| Traefik | `--entrypoints.web.forwardedheaders.trustedips=<load balancer range>`. Remove the redirect, and in the labels set `entrypoints=web` and leave out `tls.certresolver`. |

`server.trusted_proxies` still lists the proxy that connects to Sortie, not the load balancer.

### If the name is not public

A public certificate authority does not issue a certificate for a name such as `sortie.internal`. With Caddy, add `tls internal` to the site block, and Caddy issues one from its own authority. Every client then has to trust that authority. In the official container image, its certificate is `/data/caddy/pki/authorities/local/root.crt`. With another proxy, use a certificate from your company's authority. Each client also has to resolve the name, through your DNS or its hosts file.

### Check the proxy

First send a made-up token from another machine. No real one is at risk if the setup is wrong:

```bash
curl -H "Authorization: Bearer sortie_sa_test" https://sortie.example.com/api/v1/state
```

- `This API token is not known here` means that Sortie accepts tokens through the proxy.
- `insecure_transport` means that it does not. [Find the address of the proxy](#find-the-address-of-the-proxy) shows how to read the reason in the log.

Next, check the host name that Sortie receives. Sortie rejects this request, changes nothing, and logs it:

```bash
curl -X POST -H "Origin: https://check.invalid" https://sortie.example.com/api/v1/refresh
```

```text
level=WARN msg="cross-origin request rejected" method=POST path=/api/v1/refresh origin=https://check.invalid sec_fetch_site="" host=sortie.example.com
```

`host` has to be your public name. If it is `localhost` or `127.0.0.1`, the proxy replaces the `Host` header. Fix that even though sign-in works, because Sortie cannot detect it.

Then sign in at `https://sortie.example.com` in a browser. For scripts, [create a token](/guides/create-api-tokens/#create-a-token), keep it in the file `sortie-token`, and watch the event stream for 20 seconds. The pipe keeps the token out of the process list:

```bash
printf 'Authorization: Bearer %s\n' "$(cat sortie-token)" |
    curl -sS -N --max-time 20 -H @- https://sortie.example.com/api/v1/events
```

`event: change` appears at once and `event: heartbeat` after 15 seconds. `curl` then ends with `Operation timed out`, because of the limit of 20 seconds. If the stream breaks off before the heartbeat, raise the read timeout of the proxy above 15 seconds. The nginx default of 60 seconds is enough.

### Renew the certificate

Caddy and Traefik renew the certificates they requested themselves. nginx reads its files only at a start or a reload, so run `nginx -s reload` after each renewal, for example from the deploy hook of your certificate tool. For an Ingress, update the Secret.

## Find the address of the proxy

`server.trusted_proxies` needs the address from which the proxy connects to Sortie. You can let Sortie tell you. Send the made-up token from [Check the proxy](#check-the-proxy) through the proxy, then look for this line in the Sortie log:

```text
level=WARN msg="credential refused over insecure transport" peer=172.22.0.2 listed=false x_forwarded_proto=https forwarded=none credential=api_token remedy="if your proxy sent this, add it with server.trusted_proxies: ['172.22.0.0/16'] and restart Sortie; in Kubernetes use the pod range of the cluster instead"
```

`peer` is the address that connected. If it is your proxy, copy the range from `remedy`. Use the range and not the single address, because a container can get a new address when it restarts. Docker can also pick a new range when a network is created again, unless you [fix its subnet](#traefik-with-docker-compose).

| The log shows | What is wrong |
|---|---|
| `listed=false` | `trusted_proxies` does not contain `peer`. Add its range. |
| `listed=true x_forwarded_proto=none` | The proxy does not send `X-Forwarded-Proto`. |
| `listed=true x_forwarded_proto=http` | The client used the proxy's HTTP address, or a [load balancer in front ends HTTPS](#if-a-load-balancer-in-front-of-the-proxy-ends-https). |
| `x_forwarded_proto=other` | The header holds different values, such as `https, http`. Let the proxy send one. |

Sortie logs the same refusal at most once a minute, so wait a minute before you repeat a test.

To look the range up instead:

- **Docker:** `docker network inspect <network> -f '{{range .IPAM.Config}}{{.Subnet}} {{end}}'`. This range also fits a proxy on the host that reaches Sortie through a published port.
- **Kubernetes:** `kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'` prints the range of each node. List one range that covers them all, or each of them. If the output is empty, or `peer` in the log is outside it, take the range from the settings of your network plugin.

## If your proxy asks for a password

A password at the proxy does not replace sign-in. Sortie cannot tell the people behind it apart, and a script cannot send it together with an API token, because both use the `Authorization` header. Let Sortie's sign-in protect the address, and remove the proxy password in this order:

1. Complete the [proxy setup](#put-a-proxy-in-front-of-sortie) and [turn on sign-in](/guides/turn-on-sign-in/) while the proxy password is still there.
2. Check that Sortie itself refuses a caller who knows only the proxy password:

    ```bash
    curl -u <proxy user> https://sortie.example.com/api/v1/state
    ```

    `curl` asks for the password. The answer has to be JSON with the code `authentication_required`. If you get the state instead, sign-in is off, so do not go on.
3. Remove the password from the proxy, reload it, and repeat the request without `-u`. The answer has to be the same.

If scripts need tokens before you can remove the password, let the proxy pass requests that carry one.

{{< callout type="warning" >}}
Add this rule only in front of a Sortie that checks tokens. Version 1.33.0 does not, so anyone who sends such a header would get in.
{{< /callout >}}

For nginx, put the `map` outside the `server` block:

```nginx {filename="/etc/nginx/conf.d/sortie.conf"}
map $http_authorization $proxy_password {
    "~^Bearer sortie_(sa|pat)_" off;
    default               "Sortie";
}
```

```nginx {filename="In the location block"}
auth_basic           $proxy_password;
auth_basic_user_file /etc/nginx/htpasswd;
```

For Caddy, with a hash from `caddy hash-password`:

```text {filename="Caddyfile"}
sortie.example.com {
    @no_token not header_regexp Authorization "^Bearer sortie_(sa|pat)_"
    basic_auth @no_token {
        team <password hash>
    }
    reverse_proxy 127.0.0.1:7678
}
```

The proxy does not check the token. A stranger who sends a made-up one gets past the proxy password to the dashboard page, the sign-in form, and the health probes. Sortie answers `401` for the data. With `server.metrics_anonymous: true`, the stranger can also read `/metrics`.

## Serve HTTPS from Sortie

Sortie can serve HTTPS itself from a certificate and its key:

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  host: "0.0.0.0"
  public_url: https://sortie.example.com:7678
  tls:
    cert_file: /etc/sortie/tls/fullchain.pem
    key_file: /etc/sortie/tls/privkey.pem
```

The certificate has to contain the name in `public_url`, and the account that runs Sortie has to be able to read both files. Restart Sortie and look for `TLS certificate loaded` and `transport=https` in the log. Then run the made-up token check and the sign-in from [Check the proxy](#check-the-proxy) against `https://sortie.example.com:7678`.

The port then speaks HTTPS only. A client that still uses `http://`, on the same machine too, gets `400` and `Client sent an HTTP request to an HTTPS server.`

### Renewal

Replace both files in place. Sortie reads them every minute and needs no restart. If the new files do not load, Sortie keeps serving the previous certificate, logs `failed to load the TLS certificate` with the reason, and shows **TLS certificate cannot be loaded** in the dashboard.

If the files cannot be loaded at a start, Sortie starts anyway and every HTTPS connection fails until they load.

In a container, mount the directory that holds the files. A file mounted on its own can keep its old content until the container restarts.

### Health checks

A probe over `http://` gets `400`, and Kubernetes then restarts the pod again and again. Add `scheme: HTTPS` to the startup, liveness, and readiness probes:

```yaml
livenessProbe:
  httpGet:
    path: /livez
    port: http
    scheme: HTTPS
```

For Docker, connect to the container itself but use the name in the certificate. The image needs `curl` and the certificate authority, which you can also pass with `--cacert`:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -fsS -o /dev/null --connect-to sortie.example.com:7678:127.0.0.1:7678 https://sortie.example.com:7678/readyz || exit 1
```

## When to set allowed_hosts

Behind a proxy or with HTTPS from Sortie, `public_url` is usually enough, because Sortie accepts its host name. A signed-in person and a client with a valid token are served under any name. `server.allowed_hosts` matters for callers without a password or token, which means a scraper with `server.metrics_anonymous: true`, or everybody while sign-in is off and Sortie serves them anyway.

```yaml {filename="WORKFLOW.md (front matter)"}
server:
  allowed_hosts: ["sortie.internal"]
```

On an upgraded installation with sign-in off, the first entry closes every host name that is not listed for such callers. They get `403` and `host_not_allowed`. List every name your clients use. IP addresses, `localhost`, and the name in `public_url` stay open, so this setting does not replace sign-in. For how Sortie compares names, and for the effect on other installations, see [host names](/reference/authentication/#host-names).

## If you cannot use HTTPS

`server.allow_insecure_transport: true` makes Sortie accept passwords, tokens, and sessions over plain HTTP at any address.

{{< callout type="warning" >}}
Anyone on the network path can read the password or token and use it. Set this only where something else encrypts the whole path, such as a VPN between the client and the server. Remove it when HTTPS works, and replace the passwords and tokens that crossed the network without encryption.
{{< /callout >}}

Sign-in and roles still apply. While the setting is on, the `http server listening` line contains `allow_insecure_transport=true`.

## Before you open the port

Run these from another machine:

- **The API is closed to strangers.** `curl -s -o /dev/null -w '%{http_code}\n' https://sortie.example.com/api/v1/state` prints `401`. If it prints `200`, everyone who reaches the address can act in Sortie. Close it and [turn on sign-in](/guides/turn-on-sign-in/).
- **The plain port is closed.** Behind a proxy, `curl http://<server address>:7678/readyz` cannot connect.
- **The proxy reports the truth.** Both requests in [Check the proxy](#check-the-proxy) give the expected result, and `host` in the log is your public name.
- **Metrics are closed or meant to be open.** `curl https://sortie.example.com/metrics` answers `401`, unless you set `server.metrics_anonymous: true`.

Then check the configuration and the accounts:

- `server.allow_insecure_transport` and `server.trust_network` are not set.
- Each person has [their own account](/guides/manage-users/), and each script has [its own token](/guides/create-api-tokens/).
- A password or token that was sent over plain HTTP before is replaced. For a token, see [how to replace it](/guides/create-api-tokens/#if-a-token-leaks).
- Someone is told when the certificate nears its end. With HTTPS from Sortie, the log says `TLS certificate expires soon`.

These checks do not cover [what stays open when sign-in is on](/concepts/security/#what-sign-in-does-not-protect), such as code that runs under Sortie's account.
