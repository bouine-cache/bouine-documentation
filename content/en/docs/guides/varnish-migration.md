---
title: "Migration from Varnish"
weight: 2
description: "Complete migration guide from Varnish Cache to bouine: conceptual mapping, VCL vs YAML side-by-side, parity tables, behavioral differences, and FAQ."
---

> **Status:** Stable for production use. Assumes familiarity with VCL and bouine's YAML configuration model.

## Quick reference

| Varnish concept | bouine equivalent | Notes |
|---|---|---|
| VCL subroutines | declarative YAML config | bouine uses config, not code |
| `vcl_recv` | `routes[].match` | routing and request matching |
| `vcl_hash` | automatic cache key (`xxhash64`) | scheme + host + path + query + method |
| `vcl_backend_fetch` | `upstream_pools[]` | backend pool config |
| `vcl_backend_response` | origin `Cache-Control` | bouine honors RFC 9111 strictly |
| `beresp.ttl` | `cache.ttl_default` | overridden by origin headers |
| `beresp.grace` | `cache.stale_while_revalidate` | SWR semantics |
| `ban()` | admin API `POST /v1/ban` | HTTP-based invalidation API |
| `purge` | admin API `POST /v1/purge` | exact-match invalidation |
| Varnish log (`-g request`) | structured JSON logs (stdout) | pipe to any log aggregator |
| `varnishstat` | `/metrics` (Prometheus) | Prometheus-compatible metrics |
| VSM/shared memory | in-process memory | no mmap, no VSM files |

## 1. Conceptual mapping

### The big picture

Varnish is a **programmable cache** — you write VCL to define cache behavior.
bouine is a **declarative cache** — you write YAML to describe routes, backends,
and cache policies, and bouine implements RFC 9111 rigorously.

This means:

- **No VCL**: bouine does not parse or execute VCL. Instead, it uses a YAML
  configuration tree that covers the common use cases handled by VCL.
- **No inline C**: Custom logic must live outside bouine (e.g., in an
  upstream service or a pre-processing edge).
- **No varnishd CLI**: bouine exposes an HTTP admin API and a CLI binary
  (`bouine`).

### Configuration comparison

| Aspect | Varnish | bouine |
|---|---|---|
| Language | VCL (domain-specific, C-like) | YAML |
| Reload | `varnishadm vcl.load` + `vcl.use` (compile and link) | Rolling pod restart (no live reload) |
| Backend definition | `backend` block in VCL | `upstream_pools[]` in YAML |
| Routing | `vcl_recv` with `if/return(pass)` | `routes[].match` declarative table |
| Cache policy | Explicit TTL, grace, keep assignments | RFC 9111 + `routes[].cache` overrides |
| Cluster | Via `varnish-plus` or external HA | Built-in gossip (strong, eventual) |
| TLS termination | `varnish-plus` or separate proxy | Built-in (HTTP/1.1) |

> **Route matching**: since v0.5.27 bouine routes match on `host` (exact or leading-`*.` wildcard), `path_prefix` **or** an anchored RE2 `path` pattern, and `methods` — the VCL `if (req.url ~ "^/…")` routing idiom maps to `match: { path: "^/…$" }`. Ban predicates keep their own `path_regex`.

## 2. Side-by-side: e-commerce workload

### VCL

```vcl
vcl 4.1;

backend default {
    .host = "origin.internal";
    .port = "8080";
}

sub vcl_recv {
    if (req.method == "POST" || req.method == "PUT" || req.method == "DELETE") {
        return(pass);
    }
    if (req.url ~ "^/api/") {
        return(pass);
    }
    if (req.url ~ "\\.(jpg|png|css|js)$") {
        set req.http.X-Cache-Tier = "static";
    }
    if (req.http.Cookie ~ "sessionID") {
        return(pass);
    }
    if (req.http.Authorization) {
        return(pass);
    }
}

sub vcl_backend_response {
    if (beresp.status >= 500) {
        return(retry);
    }
    if (beresp.ttl <= 0s) {
        set beresp.grace = 5m;
        set beresp.ttl = 1m;
    }
    if (bereq.url ~ "\\.(jpg|png|css|js)$") {
        set beresp.ttl = 1d;
        set beresp.grace = 1h;
    }
    if (beresp.http.Set-Cookie) {
        return(pass);
    }
}

sub vcl_deliver {
    set resp.http.X-Cache-Hits = obj.hits;
}
```

### bouine YAML

```yaml
listen:
  http: ":80"
  https: ":443"
  admin: ":9000"

tls:
  certs:
    - cert_file: /etc/bouine/cert.pem
      key_file: /etc/bouine/key.pem

upstream_pools:
  - name: origin
    targets:
      - origin.internal:8080
    health:
      active:
        path: /healthz
        interval: 10s
      passive:
        consecutive_5xx: 3

routes:
  # Static assets — match by path prefix (regex not supported in routes)
  - name: static-assets
    match:
      path_prefix: /static/
    pool: origin
    cache:
      ttl_default: 86400s
      stale_while_revalidate: 3600s
      stale_if_error: 300s

  - name: api
    match:
      path_prefix: /api/
    pool: origin
    cache:
      enabled: false

  # Default route — bouine only caches GET/HEAD per RFC 9111.
  # Authorization and Set-Cookie responses are not cached by default.
  - name: default
    match:
      path_prefix: /
    pool: origin
    cache:
      ttl_default: 300s
      stale_while_revalidate: 30s
      stale_if_error: 300s
```

> **Note**: bouine logs structured JSON to stdout by default (`--log-format json`). There is no `access_logs` config block — pipe stdout to your log aggregator.

### Key differences in the example

| Behavior | VCL | bouine |
|---|---|---|
| POST/PUT/DELETE | `return(pass)` (bypass cache) | Only `GET`/`HEAD` cached per RFC 9111 |
| `/api/` bypass | `return(pass)` in `vcl_recv` | `cache.enabled: false` on matched route |
| Static asset TTL | `set beresp.ttl = 1d` | `ttl_default: 86400s` on route match |
| Session cookie | `return(pass)` if Cookie matches | Not cached per RFC 9111 when `Set-Cookie` present; scope a bypass to cookie names with `cache.bypass_on_cookie_names` (v0.5.27), or key presence-only with `cache.key.cookie_presence` |
| Crawler / UA carve-out | `return(pass)` on `req.http.User-Agent` | `cache.bypass_on_user_agent` glob patterns (v0.5.27) |
| Authorization | `return(pass)` | Not cached by default (RFC 9111) |
| 5xx retry | `return(retry)` | Passive health ejection (configurable) |
| Cache hits header | `obj.hits` | `X-Cache` header added automatically |

## 3. Purge, ban, and refresh parity

| Operation | Varnish | bouine CLI | bouine Admin API |
|---|---|---|---|
| Exact-key purge | `ban("req.url == /products/123")` | `bouine purge https://example.com/products/123` | `POST /v1/purge {"url":"..."}` |
| Predicate ban | `ban("req.http.host ~ example.com && req.url ~ ^/api/")` | `bouine ban host_regex=example.com path_regex=^/api/` | `POST /v1/ban {"host_regex":"...","path_regex":"..."}` |
| Soft-purge (refresh) | `set req.http.n-gage = "1"` or `return(hit_for_pass)` | `bouine refresh https://example.com/products/123` | `POST /v1/refresh {"url":"..."}` |
| Surrogate key ban | `ban("obj.http.Surrogate-Key ~ product-456")` | `bouine ban surrogate_key=product-456` | `POST /v1/ban {"surrogate_key":"..."}` |
| TTL override | `set beresp.ttl = 0s; set beresp.grace = 5m;` | Config reload or per-route `ttl_default` | Not exposed via API (by design) |

### Ban predicate syntax comparison

Varnish bans use a boolean expression language evaluated per-request:

```vcl
ban("req.http.host ~ example.com && req.url ~ ^/products/ && obj.status == 200")
```

bouine uses a JSON predicate object with AND semantics:

```bash
curl -X POST http://127.0.0.1:9000/v1/ban \
  -H "Authorization: Bearer ${BOUINE_ADMIN_TOKEN}" \
  -d '{"host_regex":"example.com","path_regex":"^/products/"}'
```

Note: bouine does not support `obj.status` in ban predicates (not implemented yet). Current predicates match against request headers / URL only.

## 4. Observability mapping

### Metrics

| Varnish | bouine |
|---|---|
| `MAIN.cache_hit` | `bouine_requests_total{cache_result="HIT"}` |
| `MAIN.cache_miss` | `bouine_requests_total{cache_result="MISS"}` |
| `MAIN.n_object` | `bouine_hot_store_objects` (hot tier only) |
| `MAIN.n_expired` | Not directly exposed; use TTL from origin |
| `MAIN.n_lru_nuked` | `bouine_sieve_evictions_total` |
| `MAIN.sess_conn` | `bouine_listener_connections_total` |
| `MAIN.client_req` | `bouine_requests_total` |
| `MAIN.backend_fail` | `bouine_origin_failures_total` |
| `VBE.default.*` | `bouine_upstream_*` metrics |

### Logs

| Varnish | bouine |
|---|---|
| `varnishlog -g request` | Access logs (JSON) |
| `varnishncsa` | Tail access log with custom format |
| VSL tags | Structured JSON fields: `cache_result`, `upstream_pool`, `dur_ms` |

### Dashboard

| Varnish | bouine |
|---|---|
| `varnishstat` | `/metrics` (Prometheus) |
| Varnish Agent / VAC | Built-in dashboard at `/dashboard/` |
| Custom (Grafana) | Standard Prometheus + Grafana |

## 5. Behavioral differences

These are **intentional divergences** where bouine behaves differently from
Varnish by design:

1. **No built-in ESI** — bouine does not parse `<esi:include>` tags. Use
   application-level composition or a CDN with ESI support in front of bouine.

2. **No VMODs** — bouine does not support VMODs. Extend behavior via:
   - Upstream services (e.g., an auth service returning headers)
   - Pre-processing edge (e.g., Envoy with Lua/WASM before bouine)
   - Post-processing (e.g., a sidecar modifying responses)

3. **Strict RFC 9111** — Varnish allows flexible TTL logic. bouine follows
   [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html) and does not allow
   overriding cacheability heuristics via config for compliant responses.
   Non-compliant responses (e.g., missing `Date`) fall back to heuristics.

4. **No hit-for-pass** — Varnish's `return(hit_for_pass)` caches the
   decision-to-not-cache. bouine simply does not store non-cacheable responses;
   the next request re-evaluates cacheability. This is equivalent behavior with
   less state.

5. **Grace is SWR** — Varnish's `grace` covers both stale-while-revalidate
   and stale-if-error. bouine separates these:
   - `stale_while_revalidate`: serve stale while fetching in background
   - `stale_if_error`: serve stale when origin returns 5xx or is unreachable

6. **Surrogate key** — Varnish stores surrogate keys as response header fields.
   bouine reads `Surrogate-Key`, `Cache-Tag`, or `X-Cache-Tags` headers and
   indexes by key for grouped invalidation. No additional configuration needed.

7. **Cluster invalidation** — Varnish requires external tools (e.g., Varnish
   Plus's MSE) for cluster invalidation. bouine propagates purge/ban across
   the cluster natively via HTTP fan-out or gossip, depending on mode.

## 6. Unsupported VCL constructs

These VCL features have no bouine equivalent and require a different
architecture:

| VCL construct | Typical use | bouine alternative |
|---|---|---|
| `vcl_hash` custom key | Cache by API key, session, etc. | `routes[].match.headers` or upstream key extraction |
| `vcl_backend_error` | Synthetic error page | Origin returns error body; bouine caches per RFC 9111 |
| `vcl_deliver` injection | Add headers to all responses | Origin or downstream proxy adds headers |
| ESI | Edge-side includes | Application-level composition or CDN ESI |
| `vcl_synth` | Synthetic responses | Static file server or upstream service |
| `return(pipe)` | TCP pass-through | Layer 4 proxy (e.g., Envoy, HAProxy) |
| `varnishadm` | Runtime CLI commands | Admin API (`/v1/*`) + CLI (`bouine <command>`) |
| VMODs | Custom logic | External service or pre-processing edge |

## 7. Validation checklist

After migrating, verify these behaviors:

- [ ] `Cache-Control: no-store` responses are not cached
- [ ] `Cache-Control: private` responses are not cached
- [ ] `Authorization` requests are not cached (unless `public` is set)
- [ ] `POST` requests are not cached
- [ ] Surrogate-key purge invalidates all matching objects
- [ ] Cluster invalidation reaches all nodes (test with 2+ nodes)
- [ ] Rolling restart produces zero 5xx (test with k6 + StatefulSet)
- [ ] Stale-if-error serves cached responses when origin is down
- [ ] TTL from origin `Cache-Control` is respected over `ttl_default`
- [ ] Vary-based variants are stored separately and purged together

## 8. FAQ

**Q: Can I run bouine and Varnish side by side?**
A: Yes. Deploy bouine behind Varnish (or vice versa) during a gradual
migration. Point a percentage of traffic at bouine to validate behavior
before cutting over.

**Q: How do I migrate my VCL-built surrogate keys?**
A: Add `Surrogate-Key` headers to origin responses (or have Varnish add them
before the response reaches bouine). bouine will index them automatically.
No config change needed.

**Q: What about custom VCL logic (e.g., rate limiting, A/B testing)?**
A: Move logic to an upstream service or a pre-processing proxy. bouine is
intentionally not programmable — it is a cache that strictly implements
RFC 9111. Separation of concerns (cache vs. business logic) is a feature.

**Q: Does bouine support Varnish Plus features (e.g., MSE, TLS, HA)?**
A: bouine replaces Varnish Plus's clustering with native gossip, TLS is
built-in (HTTP/1.1), and HA is handled by Kubernetes or a load
balancer. No separate Plus license needed.

**Q: How do I warm the cache after startup?**
A: Configure [SWR background refresh](/docs/configuration/cache-policy/) to keep popular
objects warm automatically. SWR serves stale immediately and refreshes in the
background, so the effective miss rate stays low even after a cold start.

**Q: Can I use the same backend health checks?**
A: bouine supports active HTTP probes and passive outlier detection. See
[upstream pool configuration](/docs/reference/config/#health-checks) for details. The
`consecutive_5xx` threshold replaces Varnish's `probe` block.

**Q: Will my Varnish stats dashboards work?**
A: Not directly — metric names differ. Plan a migration of Grafana
 dashboards from `varnish_*` to `bouine_*`. The built-in dashboard at
`/dashboard/` provides a zero-config alternative during transition.

## Varnish migration — advanced reference

{< details "Detailed reference from the bouine engineering repository" >}

This guide helps operators migrate from Varnish Cache (v4.x–v6.x) to bouine. It covers conceptual mapping, side-by-side configuration examples, and validation strategies.

---

### 0. Quick reference

| Varnish concept              | bouine equivalent           | Notes                                    |
|------------------------------|-----------------------------|------------------------------------------|
| VCL subroutines              | declarative YAML config     | bouine uses config, not code             |
| `vcl_recv`                   | `routes[].match`            | routing and request matching             |
| `vcl_hash`                   | `routes[].match` + `vary_headers` | implicit via match rules            |
| `vcl_backend_fetch`          | `upstream_pools[]`          | backend pool config                      |
| `vcl_backend_response`       | origin `Cache-Control`      | bouine honors RFC 9111 strictly          |
| `beresp.ttl`                 | `cache.ttl_default`          | fallback when origin sends no freshness  |
| `beresp.grace`               | `cache.stale_while_revalidate` | SWR semantics                         |
| `beresp.keep`                | `cache.stale_if_error`      | serve stale on origin failure            |
| `ban()`                      | admin API `POST /v1/ban`    | predicate-based invalidation             |
| `purge`                      | admin API `POST /v1/purge`  | exact-match invalidation                 |
| `return (pass)`              | `cache.enabled: false`      | bypass cache for a route                  |
| `return (pass)` on `req.http.Cookie` | `cache.bypass_on_cookie: true` | bypass cache for cookied requests (ADR-0054) |
| `return (pass)` on `req.http.User-Agent` | `cache.bypass_on_user_agent: ["*Bot*"]` | bypass cache for matching UA requests (ADR-0055) |
| Varnish log (`-g request`)   | `slog` access logs          | structured JSON logs to stdout           |
| `varnishstat`                | `GET /metrics`              | Prometheus-compatible metrics            |
| VSM/shared memory            | in-process memory           | no mmap, no VSM files                    |

---

### 1. Conceptual mapping

### 1.1 From VCL to declarative config

Varnish requires operators to write VCL subroutines (`vcl_recv`, `vcl_backend_response`, etc.) to control caching behavior. bouine replaces this imperative model with a declarative YAML configuration:

```
Varnish (imperative)          →  bouine (declarative)
─────────────────────────────────────────────────────────
sub vcl_recv {                →  routes:
  if (req.url ~ "/api/") {    →    - match:
    return (pass);            →        path_prefix: /api/
  }                           →      cache:
  return (hash);              →        enabled: false
}                             →
sub vcl_recv {                →  routes:
  if (req.http.Cookie) {      →    - match:
    return (pass);            →        path_prefix: /
  }                           →      cache:
  return (hash);              →        bypass_on_cookie: true
}                             →
```

VCL gives you programmatic control at the cost of:
- Compilation and reload complexity (`varnishadm vcl.load` + `vcl.use`)
- Runtime errors that crash the cache (VCL syntax errors, runtime panics)
- Debugging difficulty (no stack traces, limited introspection)

bouine's declarative model:
- Configuration applied by rolling the pod (standard Kubernetes rolling update)
- Configuration validation at startup; invalid configs fail fast
- Structured error reporting with line numbers

### 1.2 Request processing model

Both systems follow a similar request flow, but with different terminology:

```
Varnish                      →  bouine
─────────────────────────────────────────────────────────
client_req → vcl_recv         →  request → route matching
            → hash lookup     →         → cache lookup
            vcl_hit/vcl_miss  →         → cache hit/miss decision
            vcl_backend_fetch →         → upstream fetch
            vcl_backend_resp  →         → response processing
            vcl_deliver       →         → response delivery
```

bouine adds explicit layers for:
- **Request collapsing** (coalescing concurrent requests for the same cache key)
- **Origin pool selection** (round-robin across healthy targets)
- **Peer fetch** (cluster-wide cache lookup before hitting origin)

### 1.3 Cache key construction

**Varnish:**
```vcl
sub vcl_hash {
    hash_data(req.url);
    hash_data(req.http.host);
    if (req.http.Cookie) {
        hash_data(regsub(req.http.Cookie, ".*\bsession_id=([^;]+);.*", "\1"));
    }
}
```

**bouine:**
```yaml
routes:
  - match:
      path_prefix: /
    cache:
      vary_headers: [Accept, Accept-Language]  # automatic normalization
```

bouine automatically normalizes common headers (Accept-Encoding, Cookie) to improve cache hit rates. The `vary_headers` list controls which request headers participate in the cache key. Query parameters are sorted by key automatically.

---

### 2. Side-by-side example: E-commerce site

### 2.1 Varnish configuration (VCL)

```vcl
vcl 4.1;

backend default {
    .host = "origin.example.com";
    .port = "443";
    .connect_timeout = 5s;
    .first_byte_timeout = 30s;
    .probe = {
        .url = "/health";
        .timeout = 2s;
        .interval = 5s;
        .expected_response = 200;
    }
}

sub vcl_recv {
    # Strip tracking cookies for cacheable content
    if (req.url ~ "^/(images/|static/|css/|js/)") {
        unset req.http.Cookie;
        return (hash);
    }

    # API endpoints: pass through
    if (req.url ~ "^/api/v[12]/") {
        return (pass);
    }

    # Personalized content: bypass cache if session cookie present
    if (req.http.Cookie ~ "session_id=") {
        return (pass);
    }

    # Product pages: cache with short TTL
    if (req.url ~ "^/products/") {
        return (hash);
    }

    return (pass);
}

sub vcl_backend_response {
    # Images: 30 days
    if (bereq.url ~ "^/images/") {
        set beresp.ttl = 30d;
        set beresp.grace = 7d;
    }

    # Static assets: 7 days
    if (bereq.url ~ "^/static/") {
        set beresp.ttl = 7d;
        set beresp.grace = 3d;
    }

    # Product pages: 5 minutes with SWR
    if (bereq.url ~ "^/products/") {
        set beresp.ttl = 5m;
        set beresp.grace = 1h;
    }

    # Remove cookies from cached responses
    if (beresp.ttl > 0s) {
        unset beresp.http.Set-Cookie;
    }
}

sub vcl_deliver {
    # Add debug headers
    if (obj.hits > 0) {
        set resp.http.X-Cache = "HIT";
    } else {
        set resp.http.X-Cache = "MISS";
    }
}
```

### 2.2 bouine configuration (YAML)

```yaml
listen:
  http: ":80"
  admin: ":9000"

upstream_pools:
  - name: origin
    targets:
      - origin.example.com:443
    health:
      active:
        path: /health
        interval: 5s
        timeout: 2s
        unhealthy_threshold: 3

routes:
  # Images: 30-day TTL, 7-day SWR
  - match:
      path_prefix: /images/
    pool: origin
    cache:
      ttl_default: 720h        # 30d
      stale_while_revalidate: 168h  # 7d
    response:
      header_remove: [Set-Cookie]

  # Static assets: 7-day TTL, 3-day SWR
  - match:
      path_prefix: /static/
    pool: origin
    cache:
      ttl_default: 168h        # 7d
      stale_while_revalidate: 72h   # 3d
    response:
      header_remove: [Set-Cookie]

  # API endpoints: no caching
  - match:
      path_prefix: /api/v1/
    pool: origin
    cache:
      enabled: false

  - match:
      path_prefix: /api/v2/
    pool: origin
    cache:
      enabled: false

  # Product pages: 5-minute TTL with SWR
  - match:
      path_prefix: /products/
    pool: origin
    cache:
      ttl_default: 5m
      stale_while_revalidate: 1h
      vary_headers: [Accept-Language]
    response:
      header_remove: [Set-Cookie]

  # Default: pass through
  - match:
      path_prefix: /
    pool: origin
    cache:
      enabled: false

admin:
  token_env: BOUINE_ADMIN_TOKEN
```

### 2.3 Key differences

| Aspect                 | Varnish VCL                          | bouine YAML                          |
|------------------------|--------------------------------------|--------------------------------------|
| Cookie stripping       | `unset req.http.Cookie` in vcl_recv  | `response.header_remove: [Set-Cookie]` |
| Session detection      | `if (req.http.Cookie ~ "...")`       | automatic (origin returns private)   |
| TTL per path           | `set beresp.ttl = ...` conditionals  | `ttl_default` in route config        |
| Backend health checks  | `.probe = {...}`                     | `health.active`                      |
| Debug headers          | `set resp.http.X-Cache`              | automatic (`X-Cache: HIT/MISS/STALE`) |

---

### 3. How VCL constructs map

### 3.1 Backend configuration

**Varnish:**
```vcl
backend primary {
    .host = "app1.example.com";
    .port = "8080";
    .probe = { .url = "/health"; .interval = 5s; }
}
backend fallback {
    .host = "app2.example.com";
    .port = "8080";
}
```

**bouine:**
```yaml
upstream_pools:
  - name: app
    targets:
      - app1.example.com:8080
      - app2.example.com:8080
    health:
      active:
        path: /health
        interval: 5s
      passive:
        consecutive_5xx: 5
        eject_for: 30s
```

bouine uses round-robin selection across healthy targets automatically. No strategy field is needed.

### 3.2 Cache-Control header handling

**Varnish:**
```vcl
sub vcl_backend_response {
    if (beresp.http.Cache-Control ~ "no-cache") {
        set beresp.uncacheable = true;
    }
}
```

**bouine:** bouine strictly honors RFC 9111 `Cache-Control` directives. No configuration needed.

- `no-store`: never cache
- `no-cache`: require revalidation
- `max-age=N`: respect TTL
- `private`: bypass cache
- `s-maxage=N`: override max-age for shared caches

### 3.3 Request collapsing

**Varnish:**
```vcl
sub vcl_recv {
    # Varnish 6+ has built-in request collapsing
    return (hash);
}
```

**bouine:** request collapsing is enabled by default for cache misses. Concurrent requests for the same cache key are coalesced into a single upstream fetch.

### 3.4 Purge and ban operations

**Varnish:**
```bash
varnishadm ban "req.url ~ ^/products/"
varnishadm purge req.url "/products/item-123"
```

**bouine:**
```bash
# Ban (predicate-based — supports host_regex, path_regex, surrogate_key)
curl -X POST http://127.0.0.1:9000/v1/ban \
  -H "Authorization: Bearer $BOUINE_ADMIN_TOKEN" \
  -d '{"path_regex": "^/products/"}'

# Purge (exact match by URL)
curl -X POST http://127.0.0.1:9000/v1/purge \
  -H "Authorization: Bearer $BOUINE_ADMIN_TOKEN" \
  -d '{"url": "https://example.com/products/item-123"}'

# Refresh / soft-purge (mark stale, revalidate on next access)
curl -X POST http://127.0.0.1:9000/v1/refresh \
  -H "Authorization: Bearer $BOUINE_ADMIN_TOKEN" \
  -d '{"url": "https://example.com/products/item-123"}'
```

### 3.5 Surrogate keys (tag-based purging)

**Varnish:**
```vcl
sub vcl_backend_response {
    if (beresp.http.Surrogate-Key) {
        set beresp.http.xkey = beresp.http.Surrogate-Key;
    }
}
```

**bouine:** bouine automatically indexes objects by surrogate keys from the `Surrogate-Key` or `X-Cache-Tags` response header.

```bash
# Origin returns: Surrogate-Key: product-123, category-electronics
# Purge all objects tagged with "product-123"
curl -X POST http://127.0.0.1:9000/v1/ban \
  -H "Authorization: Bearer $BOUINE_ADMIN_TOKEN" \
  -d '{"surrogate_key": "product-123"}'
```

---

### 4. What we don't support

### 4.1 VCL subroutine hooks

bouine does not expose VCL's fine-grained subroutine hooks:
- `vcl_init`, `vcl_fini`: use lifecycle hooks in your deployment
- `vcl_pipe`: not applicable (bouine is HTTP/1.1+2, not raw TCP)
- `vcl_synth`: use a separate service for dynamic content generation

### 4.2 Custom hash functions

Varnish allows arbitrary hash functions. bouine uses a deterministic hash based on:
- Request path (normalized)
- Query string (sorted by key)
- Headers listed in `vary_headers`
- Host header

If you need custom cache key logic, consider upstream request transformation.

### 4.3 ESI (Edge Side Includes)

bouine does not implement ESI. For dynamic content composition:
- Use a service mesh (Istio, Linkerd) for request routing
- Implement composition in your application layer
- Use GraphQL or similar for aggregation

### 4.4 varnishlog / varnishncsa

bouine emits:
- **Access logs**: structured `slog` JSON to stdout
- **Metrics**: Prometheus endpoint at `GET /metrics` on the admin port
- **Traces**: distributed tracing via OpenTelemetry

### 4.5 VSM (Varnish Shared Memory) files

bouine runs in-process; there are no VSM files, no shared memory segments, no `/var/lib/varnish` directories. All state is in-memory within the process.

---

### 5. Testing and validation

### 5.1 Configuration validation

bouine validates configuration at startup. To test before deploying:

```bash
# Start bouine and check for config errors — it will fail fast and log
# structured error messages with line numbers if the config is invalid.
./bouine serve --config /etc/bouine/config.yaml
```

### 5.2 Traffic replay

Use [gor replay](https://github.com/buger/goreplay) or similar tools to replay production traffic against a bouine instance:

```bash
# Capture from Varnish
gor --input-raw :6081 --output-file traffic.bin

# Replay to bouine
gor --input-file traffic.bin --output-http "http://bouine-host:8080"
```

Compare cache hit rates and response latency.

### 5.3 Cache debugging

Use the admin API to inspect cluster state and metrics:

```bash
# Cluster peers
curl -H "Authorization: Bearer $BOUINE_ADMIN_TOKEN" \
  http://127.0.0.1:9000/v1/cluster/peers

# Prometheus metrics (cache hit rate, object count, latency)
curl http://127.0.0.1:9000/metrics | grep bouine_
```

---

### 6. Common patterns

### 6.1 A/B testing with cache bypass

**Varnish:**
```vcl
sub vcl_recv {
    if (req.http.Cookie ~ "ab-test=variant-b") {
        return (pass);
    }
}
```

**bouine:** rely on origin to return `Cache-Control: private` for A/B test variants, or use `vary_headers`:

```yaml
routes:
  - match:
      path_prefix: /landing/
    pool: origin
    cache:
      vary_headers: [Cookie]  # vary on full cookie header
```

### 6.2 Geolocation-based routing

**Varnish:**
```vcl
sub vcl_recv {
    set req.http.X-Country = geoip.country_code;
    if (req.http.X-Country == "US") {
        set req.backend_hint = us_backend;
    }
}
```

**bouine:** use separate upstream pools and route matching:

```yaml
upstream_pools:
  - name: us_origin
    targets:
      - us.app.example.com:443
  - name: eu_origin
    targets:
      - eu.app.example.com:443
```

Route selection based on the `X-Forwarded-For` or `CF-IPCountry` header (if using Cloudflare).

### 6.3 Graceful degradation (origin failure)

**Varnish:**
```vcl
sub vcl_backend_response {
    set beresp.grace = 24h;
}
sub vcl_synth {
    if (resp.status == 503) {
        # Serve from grace
    }
}
```

**bouine:**

```yaml
routes:
  - match:
      path_prefix: /
    pool: origin
    cache:
      stale_if_error: 1h        # serve stale on 5xx or timeout
      stale_while_revalidate: 1h
```

`stale_if_error` takes a duration; when the origin returns 5xx or times out, bouine serves the stale cached response for up to that duration.

### 6.4 Query-param stripping

**Varnish:**
```vcl
sub vcl_hash {
    # Strip tracking params from cache key
    hash_data(regsub(req.url, "(utm_source|fbclid)=[^&]+&?", ""));
}
```

**bouine:**

```yaml
routes:
  - match:
      path_prefix: /
    pool: origin
    cache:
      key:
        strip_query_params: [utm_source, fbclid, gclid]
```

Tracking params are removed from the cache key but still forwarded to the origin. Zero added allocations on the hit path.

---

### 7. Migration checklist

- [ ] **Audit VCL**: identify all `vcl_recv`, `vcl_backend_response`, `vcl_deliver` logic
- [ ] **Map subroutines**: use section 3 to translate VCL constructs to bouine config
- [ ] **Write YAML**: start with the example in section 2.2 as a template
- [ ] **Validate config**: run `bouine serve --config config.yaml` and check for startup errors
- [ ] **Test in staging**: deploy bouine in staging with traffic replay
- [ ] **Compare metrics**: verify cache hit rate matches or exceeds Varnish baseline via `/metrics`
- [ ] **Monitor access logs**: check for unexpected cache bypasses or `no_store` decisions
- [ ] **Gradual rollout**: use weighted routing or a load balancer to shift traffic
- [ ] **Decommission Varnish**: once metrics are stable for 7+ days

---

### 8. FAQ

**Q: Can I run Varnish and bouine side-by-side?**

A: Yes. Use a load balancer (HAProxy, NGINX) with weighted routing to gradually shift traffic.

**Q: Does bouine support HTTP/2 push?**

A: No. HTTP/2 push has been deprecated by browsers and RFC 9113. bouine focuses on standard caching and `Link: rel=preload` header forwarding.

**Q: How do I migrate custom VCL modules (vmods)?**

A: VCL modules cannot be ported directly. Identify the behavior and implement it as:
- Upstream service (for complex logic)
- Route-level configuration (for cache policy)
- Response header manipulation (for header-based logic)

**Q: Is there a VCL-to-YAML converter?**

A: No automated tool exists. The declarative models are different enough that manual translation is required. Use this guide's examples as a starting point.

**Q: What if my origin doesn't return proper Cache-Control headers?**

A: Use `ttl_default` in route config as a fallback. bouine honors origin headers when present, falling back to the configured default.

**Q: Can I use Varnish's `std.log()` in bouine?**

A: bouine's access logs capture request/response details automatically in structured JSON (`slog`). For custom logging, use response headers that your logging pipeline can extract.

---

### 9. Further reading

- [Architecture reference](../architecture.md)
- [Configuration reference](https://bouine.org/docs/configuration/)
- [Admin API](https://bouine.org/docs/reference/)
- [RFC 9111 (HTTP Caching)](https://datatracker.ietf.org/doc/html/rfc9111)

{< /details >}
