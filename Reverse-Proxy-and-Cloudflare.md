# Running YAF.NET v4 behind a reverse proxy or Cloudflare

When a reverse proxy (nginx, Caddy, Traefik, IIS ARR, a load balancer) or a CDN like Cloudflare sits in front of the forum, every request reaches YAF.NET from the proxy's address. The real client address is sent in the `X-Forwarded-For` (or `X-Real-IP`) header.

YAF.NET needs the real client address for IP bans, the spam checks, the rate limiter, the "Who's online" list and the event log. If it gets the wrong address, all users share the proxy's address. One ban then blocks everybody, and the [rate limiter](BoardConfiguration-Settings#security) quickly rejects requests with `429 Too Many Requests`.

## Which proxies are trusted

YAF.NET only reads the forwarded headers from **trusted** proxies. Otherwise any client could send a fake address and get around IP bans.

These networks are always trusted, so a proxy on the same host, in your LAN or in Docker works without configuration:

| Network          | Range                                                      |
|------------------|------------------------------------------------------------|
| Loopback         | `127.0.0.0/8`, `::1`                                       |
| Private networks | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7` |

A proxy or CDN with a **public** address must be added to the [`TrustedProxies`](BoardConfiguration-Settings#security) setting, as single addresses or networks in CIDR notation:

```json
"BoardConfiguration": {
  ...
  "TrustedProxies": [ "203.0.113.5", "198.51.100.0/24" ]
}
```

With Docker, use one environment variable per entry:

```yaml
environment:
  - BoardConfiguration__TrustedProxies__0=203.0.113.5
  - BoardConfiguration__TrustedProxies__1=198.51.100.0/24
```

## Cloudflare directly in front of IIS or Kestrel

Add all Cloudflare address ranges to `TrustedProxies`. The current list is published at [cloudflare.com/ips](https://www.cloudflare.com/ips/) (IPv4 and IPv6). Cloudflare changes it rarely, but check it from time to time.

```json
"TrustedProxies": [
  "173.245.48.0/20",
  "103.21.244.0/22",
  "...",
  "2400:cb00::/32",
  "..."
]
```

## Cloudflare in front of nginx

Here the request passes Cloudflare and then nginx. Let nginx replace the Cloudflare address with the real client address, using the [real IP module](https://nginx.org/en/docs/http/ngx_http_realip_module.html) in the `server` block. Add a `set_real_ip_from` line for every Cloudflare range:

```nginx
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 103.21.244.0/22;
# ... all ranges from https://www.cloudflare.com/ips/
real_ip_header CF-Connecting-IP;
```

nginx then forwards the real client address to the forum. `TrustedProxies` is not needed, because nginx runs on the same host.

## HTTPS at the proxy (http or https links)

If the proxy handles HTTPS and forwards the requests to the forum over plain HTTP, the forum must know that the original request was HTTPS. Otherwise it creates `http://` links, e.g. in emails and feeds, and its cookies aren't marked as secure.

The proxy sends the original scheme in the `X-Forwarded-Proto` header (nginx: `proxy_set_header X-Forwarded-Proto $scheme;`, Caddy and Traefik send it automatically). Since **YAF.NET v4.0.11**, the forum uses this header from trusted proxies, the same as `X-Forwarded-For`. Nothing else has to be configured. Under IIS it always works.

Also set `UseHttpsRedirection` to `false` when the proxy already redirects HTTP to HTTPS.

### YAF.NET v4.0.10 and older

These versions ignore `X-Forwarded-Proto`. As a workaround, set the environment variable `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`: in the systemd service (`Environment=ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`), or in the `environment` of the `yafnet` service with Docker.

> [!WARNING]
> `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` accepts the forwarded headers from **every** address. Only use it when the forum can't be reached directly, i.e. Kestrel listens only on `localhost`, or the container port is only reachable from the proxy. Remove it after updating to v4.0.11 or later.

## Checking the result

Log in as admin and open the **Admin** start page. The list of active users shows the IP address of each user. Your own entry must show your public IP address, not the address of the proxy.
