---
title: "Migration from NGINX"
weight: 1
description: "Migrate from NGINX proxy_cache to bouine by mapping directives, cache keys, stale serving, and observability concepts."
---


## Directive mapping

| NGINX directive | bouine config | Notes |
|---|---|---|
| `proxy_cache_path ... max_size=1g` | `storage.hot_max_bytes: 1GiB` | bouine uses in-RAM storage, no filesystem levels |
| `proxy_cache_path ... keys_zone=api:10m` | Not needed | bouine manages shard count automatically (`N=NumCPU`) |
| `proxy_cache_valid 200 60s` | `routes[].cache.ttl_default: 60s` | Per-route, respects `Cache-Control` by default |
| `proxy_cache_valid 404 10s` | `routes[].cache.negative_ttl: 10s` | Negative caching for error responses |
| `proxy_cache_use_stale error http_500 http_502 http_503 http_504` | `routes[].cache.stale_if_error: 30s` | Serves stale on origin 5xx or timeout |
| `proxy_cache_background_update on` | `routes[].cache.stale_while_revalidate: 10s` | Background revalidation while serving stale |
| `proxy_cache_revalidate on` | Built-in | Conditional requests (`If-None-Match`, `If-Modified-Since`) |
| `proxy_cache_key $scheme$host$request_uri` | Automatic | xxhash128 of scheme+host+path+sorted query |
| `proxy_cache_key $scheme$host$request_uri$http_accept` | `cache.key.include_headers: [Accept]` | Explicit header keying |
| `proxy_ignore_headers Vary` | `cache.key.include_headers: [...]` | Explicit header keying instead of Vary |
| `proxy_no_cache $variable` | `routes[].cache.enabled: false` | Per-route disable |
| `proxy_cache_bypass $variable` | Not needed | Use route matching to separate cached/uncached |
| `proxy_cache_lock on` | Built-in (request collapsing) | Single-flight per cache key |
| `proxy_cache_lock_timeout 5s` | Built-in | Subscribers wait for leader fetch |
| `proxy_cache_min_uses 3` | Not needed | bouine caches on first response (RFC 9111) |
| `add_header X-Cache-Status $upstream_cache_status` | Built-in | `X-Cache` header (HIT, MISS, STALE, BYPASS, REVALIDATED) |
| `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for` (with `X-Forwarded-Proto`, `X-Forwarded-Host`, `Via`) | `routes[].request.forwarded: standard` (v0.5.27) | Client-identity injection on origin-bound fetches; declare once with `route_defaults.request.forwarded`. See [Forwarded headers](/docs/reference/config/#forwarded-headers) |
| `proxy_set_header Host $host` | `upstream_pools[].connect.preserve_host: true` (v0.5.28) | Keep the client's Host on the wire; the dial target stays the configured pool target |
| `server_name *.example.com;` | `match: { host: "*.example.com" }` (v0.5.27) | Leading-`*.` suffix match anchored on the label boundary |
| `location ~ ^/api/...$ { ... }` | `match: { path: "^/api/...$" }` (v0.5.27) | Anchored RE2 pattern; mutually exclusive with `path_prefix` |
| `map $http_user_agent $bypass` / crawler carve-outs | `routes[].cache.bypass_on_user_agent: ["*Bot*"]` (v0.5.27) | UA-matched requests never touch the cache; declare once with `route_defaults.cache.bypass_on_user_agent` |
| `proxy_next_upstream error timeout` | `upstream_pools[].health.passive` | Passive health checks with outlier ejection |
| `upstream backend { keepalive 32; }` | `upstream_pools[].connect.max_idle_conn_duration: 60s` | Idle pooled-connection lifetime to the origin. Keep bouine's value **below** any LB idle timeout between bouine and the origin (e.g. AWS NLB 350s) so bouine closes idle connections first. |
| `keepalive_timeout 65s` | `listen.idle_timeout: 65s` | Keep-alive idle timeout for client-facing connections. Keep the front-end's value **below** bouine's so the front-end closes idle connections first; otherwise bouine may close a connection mid-reuse and the upstream logs `upstream prematurely closed connection`. |

## Key differences

- **No zone configuration** — bouine manages memory automatically with SIEVE eviction
- **No filesystem cache** — bouine uses in-RAM hot tier + mmap warm tier (no `proxy_cache_path` on disk)
- **Clustering built-in** — NGINX requires third-party modules for cache sharing; bouine has gossip + peer fetch
- **RFC 9111 native** — bouine implements the spec directly, not via directives
- **Observability built-in** — Prometheus `/metrics`, structured JSON access logs with `cache_status`
- **No `proxy_pass` needed** — upstream pools are declared separately and referenced by name in routes
- **Declarative config** — no `if` blocks, no `map` directives, no embedded Lua

## Example: API gateway

**NGINX:**
```nginx
proxy_cache_path /var/cache levels=1:2 keys_zone=api:10m max_size=1g;

server {
    location /api/ {
        proxy_cache api;
        proxy_cache_valid 200 60s;
        proxy_cache_use_stale error http_500 http_502;
        proxy_pass http://backend;
    }
}
```

**bouine:**
```yaml
listen:
  http: ":80"
  admin: ":9000"
storage:
  hot_max_bytes: 1GiB
upstream_pools:
  - name: backend
    targets: [backend:8080]
routes:
  - match: { path_prefix: /api/ }
    pool: backend
    cache:
      ttl_default: 60s
      stale_if_error: 30s
```

## Example: Static site with long TTLs

**NGINX:**
```nginx
proxy_cache_path /var/cache levels=1:2 keys_zone=static:10m max_size=2g;

server {
    location /assets/ {
        proxy_cache static;
        proxy_cache_valid 200 1y;
        proxy_cache_lock on;
        add_header X-Cache-Status $upstream_cache_status;
        proxy_pass http://origin;
    }

    location / {
        proxy_cache static;
        proxy_cache_valid 200 10m;
        proxy_pass http://origin;
    }
}
```

**bouine:**
```yaml
listen:
  http: ":80"
  admin: ":9000"
storage:
  hot_max_bytes: 2GiB
upstream_pools:
  - name: origin
    targets: [origin:8080]
routes:
  - match: { path_prefix: /assets/ }
    pool: origin
    cache:
      ttl_default: 8760h  # 1 year
  - match: {}
    pool: origin
    cache:
      ttl_default: 10m
```

## Example: Multiple backends with health checks

**NGINX:**
```nginx
upstream backend {
    server backend1:8080 max_fails=3 fail_timeout=30s;
    server backend2:8080 max_fails=3 fail_timeout=30s;
}

server {
    location / {
        proxy_pass http://backend;
        proxy_next_upstream error timeout http_502 http_503;
    }
}
```

**bouine:**
```yaml
upstream_pools:
  - name: backend
    targets: [backend1:8080, backend2:8080]
    health:
      active:
        path: /healthz
        interval: 10s
        timeout: 2s
        unhealthy_threshold: 3
      passive:
        consecutive_5xx: 3
        eject_for: 30s
routes:
  - match: {}
    pool: backend
    cache:
      ttl_default: 60s
```

## Behavioral differences

| Behavior | NGINX | bouine |
|----------|-------|--------|
| Caching by default | Opt-in (`proxy_cache` directive) | Opt-in (`cache.enabled: true` per route) |
| Cache key | Manual (`proxy_cache_key`) | Automatic (scheme+host+path+sorted query) |
| Vary header | Ignored by default (`proxy_ignore_headers Vary` is common) | Honored by default (RFC 9111) |
| Set-Cookie responses | Cached by default | Not cached by default (opt-in per route) |
| Authorization requests | Cached if response allows | Not cached unless response has `public` or `s-maxage` (RFC 9111 §3.5) |
| Stale serving | Requires `proxy_cache_use_stale` directive | `stale_if_error` and `stale_while_revalidate` per route |
| Negative caching | Via `proxy_cache_valid 404 10s` | `negative_ttl` per route |
| Response header | `$upstream_cache_status` (MISS, HIT, EXPIRED, STALE, UPDATING, REVALIDATED, BYPASS) | `X-Cache` (HIT, MISS, STALE, BYPASS, REVALIDATED) |

## Migration gotchas

1. **Vary is honored by default in bouine** — if your NGINX config ignores Vary (common for
   performance), check that your `Vary` responses won't create excessive variants. Use
   `cache.key.include_headers` for explicit header keying instead of Vary.

2. **Set-Cookie responses are not cached by default** — NGINX caches them. If you need
   Set-Cookie caching, set `cache.allow_set_cookie: true` per route.

3. **No `proxy_cache_path` on disk** — bouine's warm tier uses mmap-backed segments, not
   filesystem cache files. The warm tier is optional and configured via `storage.warm_dir`.

4. **No `if` blocks** — NGINX configs often use `if` for conditional cache behavior. In bouine,
   use separate routes with different match conditions and cache policies.

5. **Clustering changes the cache model** — in NGINX, each instance has an independent cache.
   In bouine strong mode, the consistent hash ring routes each URL to one owner node. This
   improves hit rates but requires peer fetch for non-owner nodes.

## nginx migration — advanced reference

{< details "Detailed reference from the bouine engineering repository" >}

This document maps NGINX `proxy_cache` directives to bouine config.

### Directive mapping

| NGINX | bouine | Notes |
|-------|--------|-------|
| `proxy_cache_path /var/cache levels=1:2 keys_zone=zone:10m max_size=1g` | `storage.warm_dir: /var/lib/bouine`<br>`storage.warm_max_bytes: 1Go`<br>`storage.hot_max_bytes: 10Mo` | bouine uses sharded RAM + mmap tiers instead of filesystem levels. |
| `proxy_cache zone` | (automatic) | bouine has a single global store; no zone declaration needed. |
| `proxy_cache_valid 200 60m` | `routes[].cache.ttl_default: 60m` | Per-route TTL override when origin sends no `Cache-Control`. |
| `proxy_cache_valid 404 1m` | `routes[].cache.negative_ttl: 1m` | Caches 404, 405, 410, 501 responses for the configured duration. Zero disables negative caching. |
| `proxy_cache_valid 404 1m 500 10s` | `routes[].cache.negative_ttl: {404: 1m, 5xx: 10s}` | Per-status (or class) negative-caching TTLs, 400-599 only; the same key as the scalar form. A zero value explicitly disables caching for that status. |
| `proxy_cache_use_stale error timeout` | `routes[].cache.stale_if_error: 5m` | Serve stale on origin 5xx or timeout. Duration controls how long stale is served. |
| `proxy_cache_use_stale updating` | `routes[].cache.stale_while_revalidate: 30s` | Serve stale while revalidating in background. |
| `proxy_cache_key "$scheme$host$request_uri"` | (default) | bouine's default key is `scheme|host|path|query|method`. |
| `proxy_cache_bypass $http_x_no_cache` | Request `Cache-Control: no-cache` | bouine respects RFC 9111 request directives. |
| `proxy_no_cache $http_set_cookie` | `cache.cookies.allow_set_cookie: false` (default) | Responses with `Set-Cookie` not cached unless opt-in. |
| `proxy_pass http://backend` | `upstream_pools[].targets: [backend:80]` | |
| `rewrite ^/public/webhook/(.*)$ /internal/webhook/$1 break;` | `routes[].request.path_rewrite: {match, replace}` | Regex path rewrite on the origin-bound request. Go RE2 (linear time, no ReDoS); first match replaced; query never matched or modified. Cache key keeps the public path. Mutually exclusive with `strip_prefix`. |
| `proxy_pass http://backend/internal/;` (URI rewriting via trailing proxy_pass path) | `routes[].request.strip_prefix: /public` | Only for pure prefix removal; for any other shape use `path_rewrite`. |
| `proxy_set_header Host $host` | (automatic) | bouine forwards `Host` from the client. |
| `proxy_next_upstream error timeout` | `health.passive.consecutive_5xx: 5` | Passive health ejection replaces retry-on-error. |
| `proxy_connect_timeout 5s` | `upstream_pools[].connect.timeout: 5s` | |
| `proxy_cache_lock on` | (automatic) | bouine coalesces concurrent misses for the same cache key (request collapsing). |
| `proxy_cache_valid 200 1d` for `/static/` | `routes[].cache.ttl_default: 86400s` on a `path_prefix: /static/` route | Per-route TTLs replace location blocks. |
| `proxy_cache_methods GET HEAD` | `routes[].match.methods: [GET, HEAD]` | Restrict a route to specific HTTP methods. |
| `proxy_cache_max_size` | `routes[].cache.max_object_size: 10Mo` | Skip caching responses larger than the configured size. |

### Key differences

- **No zone configuration**: bouine has a single embedded store. No `keys_zone` or `levels` to configure.
- **Clustering built-in**: NGINX requires third-party modules for cache sharing. bouine clusters natively via gossip.
- **RFC 9111 native**: bouine follows the caching RFC strictly. NGINX often requires manual `proxy_cache_valid` to enable caching.
- **No `lua-resty-*`**: bouine's config DSL covers most use cases that required Lua in NGINX.
- **Observability built-in**: Prometheus `/metrics` replaces the need for `ngx_http_stub_status` + exporters.
- **Purge and ban**: bouine's admin API (`POST /v1/purge`, `POST /v1/ban`) replaces NGINX's cache purge module. Ban supports predicate-based invalidation (regex on host/path, surrogate keys).
- **Soft-purge (refresh)**: `POST /v1/refresh` marks an object stale and triggers background revalidation on next access, similar to NGINX's `proxy_cache_purge` with a grace period.
- **Query-param stripping**: `routes[].cache.key.strip_query_params: [utm_source, fbclid]` drops tracking params from the cache key while still forwarding them to the origin.
- **Host-agnostic keys**: `routes[].cache.key.include_host: false` drops the Host from the cache key (NGINX equivalent: a `proxy_cache_key` without `$host`), for routes where the same URL is requested under several Hosts and the origin is host-blind. Absent keeps the host keyed.

### Example: API gateway

NGINX:
```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api:10m max_size=1g;
server {
    listen 80;
    location /api/ {
        proxy_pass http://backend:8080;
        proxy_cache api;
        proxy_cache_valid 200 5m;
        proxy_cache_use_stale error timeout updating;
    }
}
```

bouine:
```yaml
listen:
  http: ":80"
  admin: ":9000"
storage:
  hot_max_bytes: 10Mo
  warm_dir: /var/lib/bouine
  warm_max_bytes: 1Go
upstream_pools:
  - name: backend
    targets: [backend:8080]
routes:
  - match: { path_prefix: /api/ }
    pool: backend
    cache:
      ttl_default: 5m
      stale_if_error: 5m
      stale_while_revalidate: 30s
```

### Example: path rewrite (nginx `rewrite ... break`)

NGINX:
```nginx
location ~ ^/public/webhook/* {
    rewrite ^/public/webhook/(.*)$ /internal/webhook/$1 break;
    proxy_pass http://webhook-service:8080;
}
```

bouine:
```yaml
upstream_pools:
  - name: webhook-service
    targets: [webhook-service:8080]
routes:
  - match: { path_prefix: /public/webhook }
    pool: webhook-service
    request:
      path_rewrite:
        match: ^/public/webhook/(.*)$
        replace: /internal/webhook/$1
```

The pattern is Go RE2 (linear time — no ReDoS; Go rejects repeat counts
above 1000 and programs whose nested counted repeats would exceed its
size cap, so oversized-program patterns never compile). Only the first
match is replaced, the query string is never matched or modified, and a
result that is not an absolute path (`/...`) is discarded and the
original path forwarded. Validation fails startup on: pattern or
template over 512 bytes; raw control bytes (CR/LF/NUL); raw bytes a
request-target cannot carry in the template (space, `?`, `#` — a `?`
would splice a second query delimiter in front of the preserved
original query); and any `$reference` that does not resolve against the
pattern's capture groups — write `${1}x` for "group 1 plus literal x"
(`$1x` is a reference to a group named `1x`, and a padded index like
`$01` is not an index at all — both would otherwise silently expand to
nothing). The loader's `${VAR}` environment interpolation only applies
to env-var-shaped names, so `${1}x` loads exactly as written. The cache
key, ban matching, and purges keep the public path — `POST /v1/purge`
and `/v1/ban` address the URLs clients request, not the rewritten
upstream paths.

{< /details >}
