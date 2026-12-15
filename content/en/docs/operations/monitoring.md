---
title: "Monitoring & alerting"
weight: 4
description: "Prometheus metrics, access log fields, OpenTelemetry tracing, admin API endpoints, Grafana dashboard, and alert rules for bouine."
---

Everything bouine exposes for observing it at runtime: metrics, logs, traces, admin endpoints, the shipped Grafana dashboard, and ready-to-use alert rules. To *deploy* a full metrics/logs/traces stack (Prometheus, Loki, Tempo, Grafana Alloy), see the [Observability guide](observability/).

## Prometheus metrics

All metrics are exposed at `GET /metrics` on the admin port (default `:9000`) in Prometheus text format. No authentication is required to scrape this endpoint.

### Traffic (RED)

| Metric | Labels | Description |
|---|---|---|
| `bouine_requests_total` | `status`, `cache_result`, `source`, `upstream_pool`, `traffic_class` | Total requests processed, carrying the exact status code. **This is the primary RED counter.** |
| `bouine_request_duration_seconds` | `status` (response class), `cache_result`, `upstream_pool`, `traffic_class` | Request latency histogram. The status label carries the response class (`1xx`–`5xx`), not the exact code; exact codes stay on `bouine_requests_total`. Also exposed as a **native histogram** for high-resolution percentiles — see [below](#native-histogram-cardinality). |
| `bouine_response_bytes_total` | `cache_result`, `source`, `upstream_pool`, `traffic_class` | Total bytes written in responses. |
| `bouine_fetch_shed_total` | — | Foreground origin fetches shed after waiting `fetch_wait_timeout` for a fetch-semaphore slot. Non-zero rate means miss demand exceeds `max_fetch_concurrency` (built-in default 256 since v0.6.0, previously 32). See [Streaming and live responses](/docs/configuration/streaming/). |
| `bouine_conn_rejections_total` | — | Data-plane connections refused at accept because `listen.max_connections` was reached (since v0.6.0). An exact counter — the per-refusal warn log is rate-limited to one line per 10 s per listener with the suppressed count folded in, so under a connection flood the metric, not the log, is the signal. Built-in cap default raised 4096 → 65536 in v0.6.0. |
| `bouine_fill_bypass_total` | — | Misses that fetched their own response immediately because a recent fill for the same key settled `no-store`/`private` (5 s unstorable-fill memo, since v0.6.0). A sustained non-zero rate on a route means its origins refuse shared storage and miss latency there is sequential, not wave-shaped. |
| `bouine_config_hot_sets_total` | — | Hot-config `set` attempts (since v0.6.0); every attempt is audited. |
| `bouine_config_reloads_total` | `result` | `config reload` outcomes (since v0.6.0, experimental). |

**`cache_result`** values: `HIT`, `MISS`, `STALE`, `REVALIDATED`, `BYPASS`.

**`source`** values: `hot` (hot in-memory tier), `warm` (warm disk-backed tier), `peer` (cluster peer via peer-fetch), `origin` (fetched from upstream, including errors, write-through proxy, and — since v0.5.28 — **BYPASS** responses, which previously landed on an unnamed default series), `bouine` (responses bouine synthesized itself: the only-if-cached 504 and the shed 503 — the label was the empty string before v0.5.28). The wire `X-Cache-Source` header stays empty for `bouine`-sourced responses.

**`upstream_pool`** label: the matched route's upstream pool name (a small config-bounded set — "which upstream is slow or 5xx-ing"). Pool-less routes (static files, catch-all) and unmatched traffic land on `_default`. The dashboard rings keep per-route attribution, so per-route views lose nothing.

**`traffic_class`** label (since v0.5.27): always present; values come exclusively from the configured [`metrics.traffic_classes`](/docs/reference/config/#metrics) set plus the `unclassified` fallback for requests matching no class. See [Traffic classes](#traffic-classes).

> **v0.5.8 changes:** the `method` label was dropped from the data-plane RED metrics (no dashboard or SLO query used it; the access log keeps the method), and the duration histogram dropped its `source` axis — the histogram footprint shrank ~90 %. Update any dashboard queries that filtered on `method` or `source`.
>
> **v0.5.13 update:** the 2.5 s, 5 s, and 10 s tail buckets were restored on `bouine_request_duration_seconds` and `bouine_peer_fetch_duration_seconds` (the v0.5.8 1 s top bucket made a 1.01 s miss indistinguishable from a 30 s miss via PromQL). Series count per tuple grows 13 → 16 and stays well under the cardinality budget.
>
> **v0.5.27 series identity reset:** adding the `traffic_class` label changes every data-plane series' identity — expect one `rate()` gap window at the upgrade boundary.
>
> **v0.5.28 series identity reset:** the `source` label's default slot was named `bouine` (previously the empty string) and BYPASS traffic moved to `origin` — the former `source=""` series and the BYPASS default series move to their new labels, so `rate()` queries show one gap window at the deploy boundary.

**Hit ratio** (PromQL):
```promql
sum(rate(bouine_requests_total{cache_result="HIT"}[1m]))
/
sum(rate(bouine_requests_total[1m]))
```

**Error rate** (PromQL):
```promql
sum(rate(bouine_requests_total{status=~"5.."}[1m]))
/
sum(rate(bouine_requests_total[1m]))
```

**Per-pool error rate** (PromQL) — the `upstream_pool` label answers which upstream is failing:
```promql
sum by (upstream_pool) (rate(bouine_requests_total{status=~"5.."}[5m]))
```

**Per-traffic-class hit ratio** (PromQL) — requires `metrics.traffic_classes` configured:
```promql
sum by (traffic_class) (rate(bouine_requests_total{cache_result="HIT"}[5m]))
/
sum by (traffic_class) (rate(bouine_requests_total[5m]))
```

### Traffic classes

Since v0.5.27, `metrics.traffic_classes` (see
[Configuration](/docs/reference/config/#metrics)) declares up to 8 named
traffic populations matched by request-host patterns. The `traffic_class`
label is added — always present, values exclusively from the configured
set plus the `unclassified` fallback — to `bouine_requests_total`,
`bouine_request_duration_seconds`, and `bouine_response_bytes_total`,
enabling per-population hit-ratio, latency, and saved-bandwidth queries
inside one instance. Access logs gain a matching `traffic_class`
attribute. The label set is closed and spoof-proof by construction.

- **Declaration order is precedence** — first match wins. A host pattern
  in a later class fully shadowed by an earlier one (it can never match)
  is reported at Error level at boot; boot proceeds.
- **Cardinality**: the label multiplies the data-plane series by
  `1 + #classes`. `bouine_requests_total` crosses a 10 000-series line
  when `pools × (1 + #classes) > 57`; the overage is opt-in (no
  configured classes means no multiplication), and the
  `metric_relabel_configs` mitigation in the
  [native-histogram runbook](https://github.com/bouine-cache/bouine/blob/main/docs/runbook/native-histogram.md)
  applies.
- Zero allocations on the hit path.

### Native histogram cardinality

Since v0.5.8, `bouine_request_duration_seconds` is registered with
native-histogram support (client_golang dual representation), and since
v0.5.18 **every** duration histogram has it — `cloudflare_purge`,
`startup`, `peer_fetch`, `warm_compaction`, `wal_write`, and
`origin_request_duration` included. Classic
`_bucket`/`_sum`/`_count` series stay on the wire for layout-agnostic
consumers, and the sparse-bucket native form lets Grafana Cloud / Mimir
`histogram_quantile` work without materializing bucket series
server-side. Resolution factor 1.1, capped at 80 sparse buckets, 1 h
minimum reset window. None of the converted histograms are on the
cache-hit path, so the zero-alloc hit-path budget is unchanged.

The native form does not reduce scrape cardinality by itself — the win
requires dropping the classic `_bucket` series server-side. Add to your
scrape config for bouine pods:

```yaml
metric_relabel_configs:
  - action: drop
    regex: bouine_request_duration_seconds_bucket
    source_labels: [__name__]
```

Keep `_sum`/`_count` (average latency) and the native histogram (all
quantiles). With the Helm chart, pass the same rule via
`serviceMonitor.metricRelabelings`. See the
[`native-histogram` runbook](https://github.com/bouine-cache/bouine/blob/main/docs/runbook/native-histogram.md)
for cost numbers and rollback.

### Hot-tier cache storage

| Metric | Type | Description |
|---|---|---|
| `bouine_hot_store_bytes` | gauge | Current bytes used by the hot in-memory tier (body + per-entry overhead). |
| `bouine_hot_store_entries` | gauge | Number of objects currently stored in the hot tier. |
| `bouine_hot_store_max_bytes` | gauge | Configured hot-tier byte budget, set once at startup. |
| `bouine_hot_store_evictions_total` | counter | Total objects evicted by SIEVE since boot. Rising rate indicates cache churn. |
| `bouine_vary_cap_hits_total` | counter | Vary-variant insertions rejected because the route's `max_variants` cap was exceeded (per-route since v0.5.25; built-in default 1024). |
| `bouine_vary_drift_total` | counter | Revalidations that detected a changed origin `Vary` declaration and purged the primary key (since v0.5.27). Expect a one-cycle hit-ratio dip per drifted key; a sustained non-zero rate means an origin is changing its Vary surface under a live cache. See [Vary drift detection](/docs/configuration/cache-policy/#vary-drift-detection-since-v0527). |
| `bouine_hot_store_reaper_grace_holds_total` | counter | Expired entries held (not reaped) on `stayin_alive` routes while the route's origin pool has no healthy target (since v0.5.22). |
| `bouine_hot_store_grace_evict_skips_total` | counter | Hot-tier SIEVE capacity-eviction passes that skipped `stayin_alive`-graced victims before evicting them (up to `maxEvictSkips` = 4 probes per eviction) — since v0.7.0, #947. |

**Cache utilisation** (PromQL):
```promql
bouine_hot_store_bytes / bouine_hot_store_max_bytes
```

> **Note.** `bouine_hot_store_max_bytes` (and `bouine_warm_store_max_bytes`) are
> gauges exported since v0.5.1 — compute fill ratios directly. On older
> versions, use the configured `hot_max_bytes` value instead.

### Streaming and load shedding

| Metric | Type | Description |
|---|---|---|
| `bouine_fetch_shed_total` | counter | Foreground fetches shed after `fetch_wait_timeout` waiting for a slot (503 + `Retry-After` served, or stale). |
| `bouine_streaming_buffer_bytes` | gauge | Total bytes held in live streaming tee buffers across concurrent miss-fetches. |
| `bouine_streaming_fallback_total` | counter | Cacheable misses that fell back to synchronous buffering because the streaming memory cap was exceeded. |
| `bouine_request_queue_depth` | gauge | Current in-flight requests being processed. A rising value indicates CPU starvation before timeouts appear. |
| `bouine_metrics_reset_total` | counter | Metrics re-initialization events. Non-zero explains histogram count discontinuities after restart. |

### Warm-tier storage

| Metric | Type | Description |
|---|---|---|
| `bouine_warm_store_bytes` | gauge | Current bytes used by the warm disk-backed tier. |
| `bouine_warm_store_entries` | gauge | Number of objects currently stored in the warm tier. |
| `bouine_warm_store_self_heals_total` | counter | Warm-tier self-heal events (segment recovery). |
| `bouine_wal_dropped_entries_total` | counter | WAL entries dropped due to pressure (async fsync batching). |
| `bouine_wal_last_sync_timestamp_seconds` | gauge | Timestamp of the last WAL fsync. |

### Security

| Metric | Type | Description |
|---|---|---|
| `bouine_http_smuggling_rejected_total` | counter | HTTP/1.1 requests rejected by the fast-path parser's smuggling detection. |

### Cluster

| Metric | Labels | Available in |
|---|---|---|
| `bouine_cluster_mode_info` | `mode` | all |
| `bouine_peer_fetch_hits_total` | — | `strong` |
| `bouine_peer_fetch_misses_total` | — | `strong` |
| `bouine_peer_fetch_hop_limit_hits_total` | — | `strong` |
| `bouine_peer_fetch_duration_seconds` | — | `strong` | Peer-fetch RPC latency. Since v0.5.27 the histogram observes the untruncated duration — previously sub-millisecond fetches (the ~95% majority) floored to the zero bucket. |
| `bouine_peer_fetch_queue_wait_seconds` | — | `strong` | Histogram of the peer-fetch semaphore wait (`cluster.peer_fetch_concurrency`), observed **before** slot acquisition — including the abandoned wait when a queued caller sheds or cancels (since v0.5.18). Compare against `bouine_peer_fetch_duration_seconds`: queue wait high with healthy RPC durations means the concurrency knob is the constraint. |
| `bouine_peer_shed_total` | `direction` (`fetch`/`put`) | `strong` | Peer fetch/put RPCs shed after waiting 100 ms for a concurrency slot (since v0.5.20; split by direction and renamed from `bouine_peer_fetch_shed_total` in v0.5.29). Non-zero rate means `cluster.peer_fetch_concurrency` (default 64 since v0.6.0) is saturated. |
| `bouine_peer_put_oversize_total` | — | `strong` | Write-to-owner RPCs skipped because the encoded object exceeds the 64 MiB cluster wire ceiling (since v0.7.6). The skip happens before the RPC — no slot taken, no breaker entry, no timeout — so it is deterministic, unlike transient put errors, which stay at debug level. Non-zero means the non-owner never delivers those keys, so the owner re-fetches them from origin on every request: set `routes[].cache.max_object_size` at or below the ceiling so such objects are not stored in the first place. |
| `bouine_peer_fetch_resolver_answers_total` | `side` (`consumer`/`owner`) | `strong` | Peer-fetch resolver answers, including config-derived Vary resolutions (since v0.6.2, ADR-0071) — fleet convergence stays observable on config-derived routes. |
| `bouine_peer_fetch_derived_fallback_total` | — | `strong` | Config-derived Vary derivations that missed and fell back to the two-step resolver ask (since v0.6.2) — the degraded mode announces itself the first time it happens. |
| `bouine_cluster_broadcast_failures_total` | `type` (e.g. `hot_set`) | `strong` | Cluster fan-out failures (since v0.6.0 for hot-config sets). |
| `bouine_origin_passive_errors_total` | — | — | Every observed origin 5xx response. Since v0.6.0 only the *ejection streak* is gated by the 5 s success window; this counter still counts every 5xx. |
| `bouine_rewarm_fill_total` | — | `strong` | Background cache refills scheduled after a shed foreground miss (since v0.5.20) — counted next to `bouine_fetch_shed_total`. |
| `bouine_peer_fetch_variant_mismatch_total` | `side` (`server`/`consumer`) | `strong` | Peer-fetch variant-assertion rejections (since v0.5.19). A sustained non-zero rate indicates a mixed-version fleet or a peer serving wrong-variant content. |
| `bouine_peer_addr_blacklisted` | — | `strong` | Gauge of peer addresses currently blacklisted by the per-address failure breaker (since v0.5.17): three consecutive transport failures trip a 30 s cooldown, during which fetches fall back to origin. |
| `bouine_cluster_invalidations_http_total` | `type` | `strong` |
| `bouine_cluster_invalidations_gossip_total` | `type` | all |
| `bouine_cluster_broadcast_failures_total` | `type`, `reason` | `strong` |
| `bouine_cluster_gossip_drops_total` | — | all |
| `bouine_cluster_gossip_oversized_drops_total` | — | all | Gossip frames dropped because they can never fit a gossip round (~1.4 KiB UDP window) — since v0.5.26. Zero at steady state; a sustained non-zero rate means a frame-size regression is wedging the gossip queue (issue #754). |

### Startup

| Metric | Type | Labels | Description |
|---|---|---|---|
| `bouine_startup_phase` | gauge | `phase` | Current startup phase (WAL replay, ring build, etc.). 1 = active, 0 = complete. |
| `bouine_startup_condition_ready` | gauge | `condition` | Readiness condition status during startup. |
| `bouine_startup_duration_seconds` | histogram | — | Total startup duration. |

### Cloudflare propagation

| Metric | Labels | Description |
|---|---|---|
| `bouine_cloudflare_purge_total` | `operation`, `status` | CF Cache API calls by type and outcome |
| `bouine_cloudflare_purge_duration_seconds` | `operation` | Latency of CF API calls |
| `bouine_cloudflare_purge_skipped_total` | `reason` | Invalidations not forwarded to CF |

### Refresh before expiry

These metrics are emitted when `refresh_before_expiry` is enabled on at
least one route. All carry a `route` label matching the route name.

| Metric | Type | Labels | Description |
|---|---|---|---|
| `bouine_refresh_total` | counter | `route`, `result` | Background refresh fetches by result (`304`, `200`, `error`, `persist_cycle`). |
| `bouine_refresh_errors_total` | counter | `route`, `error_type` | Failed background refresh fetches by error type. |
| `bouine_refresh_skips_total` | counter | `route`, `reason` | Skipped background refreshes by reason (`not_found`, `stale`, `semaphore_full`, `rate_limited`, `not_registered`, `bad_url`, `below_min_hits`, `negative`). |
| `bouine_refresh_in_flight` | gauge | `route` | Current in-flight background refresh goroutines. |
| `bouine_refresh_scheduled` | gauge | `route` | Entries currently in the refresh scheduler heap. |
| `bouine_refresh_registry_size` | gauge | `route` | Entries currently in the refresh registry. |

**Refresh rate** (PromQL):
```promql
sum(rate(bouine_refresh_total[1m])) by (route)
```

**Refresh skip ratio** (PromQL):
```promql
sum(rate(bouine_refresh_skips_total{reason="below_min_hits"}[5m]))
/
sum(rate(bouine_refresh_total[5m]))
```

A high `below_min_hits` skip ratio indicates the popularity gate
(`refresh_min_hits`) is filtering out many objects — adjust the
threshold if too many popular objects are expiring.

### Go runtime

The standard `go_*` and `process_*` metrics from the Prometheus Go client are automatically included. The most operationally relevant:

| Metric | Why it matters |
|---|---|
| `go_gc_duration_seconds{quantile="1"}` | Worst-case GC stop-the-world pause. If this approaches your HIT p99, raise `GOMEMLIMIT`. See [Troubleshooting → GC pauses](/docs/operations/troubleshooting/#hit-p99-spikes-to-50100-ms-under-load). |
| `process_resident_memory_bytes` | Actual RSS. Compare with `go_gc_gomemlimit_bytes`. |
| `go_gc_gomemlimit_bytes` | Configured `GOMEMLIMIT`. Set to ~85 % of `resources.limits.memory`. |

---

## Access logs

bouine emits a structured JSON access log line to **stdout** for every request.

```json
{
  "time":         "2026-06-07T12:00:00Z",
  "level":        "INFO",
  "msg":          "access",
  "method":       "GET",
  "host":         "example.com",
  "path":         "/posts/hello/",
  "proto":        "HTTP/1.1",
  "status":       200,
  "bytes_out":    15234,
  "dur_ms":       1,
  "cache_status": "HIT",
  "traffic_class": "ssr",
  "remote":       "10.42.0.1:54321"
}
```

The `traffic_class` attribute (since v0.5.27) mirrors the metric label —
the configured class name for the request host, or `unclassified`.

### ⚠️ Access log sampling — use Prometheus for throughput

**`200 OK` responses are sampled at 1:100.** All other status codes (errors, redirects, unusual 2xx) are always logged.

This is intentional: at high RPS the log write would otherwise dominate the hot path. The trade-off is that **you cannot compute accurate hit ratio or request rate from logs alone.** Use `bouine_requests_total` in Prometheus for throughput and cache result distribution. Use access logs for error diagnosis and per-request debugging.

```
Rate accuracy from logs:  ❌ (1:100 sampling for 200s)
Error investigation:      ✅ (all non-200 always logged)
Slow request debugging:   ✅ (dur_ms present on sampled 200s)
```

---

## Distributed tracing (OpenTelemetry)

When `tracing.endpoint` is set, bouine exports OTLP/HTTP spans to any OpenTelemetry-compatible backend (Grafana Tempo, Jaeger, Honeycomb, etc.).

### Endpoint format

`tracing.endpoint` accepts either a bare `host:port` string or a full URL with `http://` / `https://` scheme. The scheme prefix is stripped automatically; `WithInsecure()` is used for plain HTTP.

```yaml
# canonical form (host:port)
tracing:
  endpoint: "otel-collector.monitoring.svc.cluster.local:4318"
  service_name: "bouine"
  sampling_rate: 0.1

# also accepted (scheme is stripped)
tracing:
  endpoint: "http://otel-collector.monitoring.svc.cluster.local:4318"
```

Leave `endpoint` empty (the default) to disable tracing at zero overhead.

### Trace structure

Each request produces a nested span tree:

```
bouine.pipeline      (L2 — route matching, metrics, access log; one span per request)
  bouine.origin      (L5 — upstream fetch, miss/revalidate path only)
```

The `bouine.origin` span carries **W3C TraceContext headers** (`traceparent`, `tracestate`) injected into the upstream request, so the origin server can continue the trace if it also exports spans.

Since v0.5.22, `bouine.origin` spans on the miss, revalidate, invalidating-proxy, bypass, and streaming paths are **parented on the request's `bouine.pipeline` span** instead of starting a detached root trace, and carry `http.method`, `http.path`, `http.route`, and `upstream_pool` attributes so slow fetches are filterable by route (bounded label) and pool in the trace backend. Linked spans inherit the root sampling decision — no more 50/50 random drop of origin traces under partial sampling. Background fetches (SWR revalidation, shed refill, background refresh) stay detached (the triggering request's span is already ended) but carry the same attributes on their root spans.

Since v0.5.13, the admin API also emits a `bouine.admin` server span for
invalidation calls (`POST /v1/purge`, `/v1/ban`, `/v1/refresh`), joining
the caller's trace via the propagated W3C `traceparent` — so a
distributed trace initiated by an invalidation service no longer stops
at the client span.

### Correlating traces with slow requests

The data-plane middleware produces a single `bouine.pipeline` span per
request, and `bouine.origin` spans (miss/revalidate path only) carry the
W3C trace context forward to the origin. To jump from a slow access-log
line to its trace, correlate the request timestamp and URL in your trace
backend. Prometheus exemplars were removed in the v0.5.0 `fasthttp`
migration — the histogram no longer carries per-observation trace IDs.

---

## Admin API

| Endpoint | Method | Auth required | Description |
|---|---|---|---|
| `/healthz` | GET | — | Liveness probe |
| `/readyz` | GET | — | Readiness probe; `503` during drain |
| `/version` | GET | — | Binary version, commit, build date |
| `/metrics` | GET | — | Prometheus metrics |
| `/v1/cluster/peers` | GET | — | Gossip member list |
| `/v1/peer/fetch` | POST | — | Internal: cluster peer-fetch RPC |
| `/v1/purge` | POST | ✓ | Exact URL purge |
| `/v1/ban` | POST | ✓ | Predicate ban |
| `/v1/refresh` | POST | ✓ | Soft-purge (mark stale) |
| `/v1/stats` | GET | ✓ | Runtime stats (store entries, ring info) |
| `/v1/config` | GET | ✓ | Read-only view of running configuration |
| `/v1/config/hot` | GET/POST | ✓ | Hot-config knobs: list values, apply a validated set (since v0.6.0) |
| `/v1/config/reload` | POST | ✓ | Apply a config file without restart (since v0.6.0, experimental) |
| `/v1/status` | GET | ✓ | Node overview: cache, origins, cluster, insights (since v0.6.0) |
| `/v1/explain?url=...` | GET | ✓ | Structured cache-decision tree for one URL (since v0.6.0) |
| `/v1/keys/find?url=...` | GET | ✓ | Cache state of a URL (since v0.6.0) |
| `/v1/keys/top`, `/v1/keys/recent` | GET | ✓ | URL-ring listings (since v0.6.0) |
| `/v1/debug/cachecheck?url=...` | GET | ✓ | Cache debug info for a URL |
| `/debug/pprof/*` | GET | ✓ | Go pprof profiling endpoints (when `admin.pprof_enabled`) |
| `/dashboard/` | GET | session | Operator web dashboard |

---

## Grafana dashboard

An official RED dashboard JSON is shipped in the bouine repository at `deploy/grafana/bouine-red.json`. Import it into Grafana via **Dashboards → Import → Upload JSON file**.

The dashboard covers five rows:

| Row | Contents |
|---|---|
| **Rate** | RPS, hit ratio %, error rate %, active pod count, cluster mode, peer-fetch hit ratio |
| **Errors** | 5xx rate by route, error ratio by status, live error log stream |
| **Duration** | HIT/MISS/REVALIDATED p50/p99/p999, p99 by route |
| **Cache internals** | Result mix, response throughput, peer-fetch hits/misses/latency |
| **Go runtime / GC** | GC pause vs HIT p99, RSS vs GOMEMLIMIT, goroutines, heap |

---

## Recommended alert rules

```yaml
groups:
  - name: bouine
    rules:

    # ── Traffic ───────────────────────────────────────────────────────────
    - alert: BouineHighErrorRate
      expr: |
        sum(rate(bouine_requests_total{status=~"5.."}[5m]))
        /
        sum(rate(bouine_requests_total[5m])) > 0.01
      for: 5m
      labels: { severity: critical }
      annotations:
        summary: "bouine 5xx error rate > 1%"

    - alert: BouineHighStaleRate
      expr: |
        sum(rate(bouine_requests_total{cache_result="STALE"}[5m]))
        /
        sum(rate(bouine_requests_total[5m])) > 0.10
      for: 10m
      labels: { severity: warning }
      annotations:
        summary: "Stale serve ratio > 10% — possible origin outage"

    # ── Storage ───────────────────────────────────────────────────────────
    - alert: BouineHighEvictionRate
      expr: rate(bouine_hot_store_evictions_total[5m]) > 100
      for: 10m
      labels: { severity: warning }
      annotations:
        summary: "High SIEVE eviction rate — working set may exceed hot_max_bytes"

    # ── GC / Runtime ──────────────────────────────────────────────────────
    - alert: BouineGCPauseHigh
      expr: |
        max(rate(go_gc_duration_seconds_sum[1m])
            / rate(go_gc_duration_seconds_count[1m])) > 0.01
      for: 5m
      labels: { severity: warning }
      annotations:
        summary: "GC average pause > 10 ms — raise GOMEMLIMIT (see troubleshooting)"

    # ── Cluster ───────────────────────────────────────────────────────────
    - alert: BouineClusterModeMismatch
      expr: count(count by (mode) (bouine_cluster_mode_info == 1)) > 1
      for: 2m
      labels: { severity: critical }
      annotations:
        summary: "Pods running different cluster modes — configuration drift"

    - alert: BouinePeerFetchVariantMismatch
      expr: sum(rate(bouine_peer_fetch_variant_mismatch_total[5m])) > 0
      for: 10m
      labels: { severity: warning }
      annotations:
        summary: "Peer-fetch variant rejections — mixed-version fleet or a peer serving wrong-variant content"

    - alert: BouinePeerFetchShedding
      expr: sum(rate(bouine_peer_shed_total[5m])) > 0
      for: 5m
      labels: { severity: warning }
      annotations:
        summary: "Peer-fetch concurrency slots saturated — raise cluster.peer_fetch_concurrency"
```

## Service level objectives

{< details "Detailed reference from the bouine engineering repository" >}

This document defines the Service Level Objectives (SLOs) and corresponding
Service Level Indicators (SLIs) for a production bouine deployment. Numbers are
validated against the load-test benchmark suite (see `bench/loadtest/`) running
on a 3-node StatefulSet with 4 vCPU / 4 GiB per pod.

---

### Data-plane SLOs

| SLO ID | Objective | SLI | Measurement window | Alert threshold |
|--------|-----------|-----|--------------------|-----------------|
| DP-1 | p99 hit-path latency ≤ 1 ms at 50 kRPS | `histogram_quantile(0.99, rate(bouine_request_duration_seconds_bucket{cache_result="HIT"}[5m]))` | 30-day rolling | > 2 ms for 5 min |
| DP-2 | p99 miss-path latency ≤ 50 ms at 10 kRPS | `histogram_quantile(0.99, rate(bouine_request_duration_seconds_bucket{cache_result="MISS"}[5m]))` | 30-day rolling | > 100 ms for 5 min |
|      | *Note: DP-2 is not shipped as a Helm alert rule because miss-path latency is dominated by origin response time, which operators cannot control. A `bouine_miss_overhead_seconds` metric (bouine processing time minus origin TTFB) would be actionable; until it exists, DP-2 remains a benchmark-only SLO.* | | | |
| DP-3 | Cache hit rate ≥ 80 % on mixed workload | `rate(bouine_requests_total{cache_result="HIT"}[5m]) / rate(bouine_requests_total[5m])` | 24-hour rolling | < 60 % for 10 min |
| DP-4 | Error rate (5xx) ≤ 0.1 % | `rate(bouine_requests_total{status=~"5.."}[5m]) / rate(bouine_requests_total[5m])` | 30-day rolling | > 1 % for 2 min |
| DP-5 | Zero 5xx during rolling restart | Same as DP-4 measured during `kubectl rollout` window | Per-release | Any 5xx in window |
| DP-6 | 99.9 % monthly availability | `1 - (error_minutes / total_minutes)` | 30-day calendar | < 99.5 % trailing 7d |

---

### Cluster SLOs

| SLO ID | Objective | SLI | Measurement window | Alert threshold |
|--------|-----------|-----|--------------------|-----------------|
| CL-1 | p99 purge propagation ≤ 1 s across 3-node cluster | Measured by `5.5_purge_broadcast` scenario: time from purge API call to all peers returning 404 on the purged key | Per-release | > 2 s |
| CL-2 | Peer-fetch hit rate ≥ 70 % in steady state | `rate(bouine_peer_fetch_hits_total[5m]) / (rate(bouine_peer_fetch_hits_total[5m]) + rate(bouine_peer_fetch_misses_total[5m]))` | 1-hour rolling | < 50 % for 15 min |
| CL-3 | Ring convergence after node loss ≤ 30 s | Gossip `NotifyLeave` timestamp to first successful request served from replacement node | Per chaos run | > 60 s |
| CL-4 | Zero object loss during rolling restart | Verified by the rolling-restart chaos scenario: no `cache_result="HIT"` → `cache_result="MISS"` transitions for warm keys | Per-release | Any warm-key miss in window |

---

### Admin-plane SLOs

| SLO ID | Objective | SLI | Measurement window | Alert threshold |
|--------|-----------|-----|--------------------|-----------------|
| AP-1 | `/healthz` p99 latency ≤ 5 ms | `histogram_quantile(0.99, rate(bouine_admin_request_duration_seconds_bucket{path="/healthz"}[5m]))` | 30-day rolling | > 20 ms for 5 min |

---

### Reference configuration for SLO targets

The targets above assume the following minimum pod spec:

```yaml
resources:
  requests:
    cpu: "2"
    memory: 2Gi
  limits:
    cpu: "4"
    memory: 4Gi
env:
  - name: GOMEMLIMIT
    value: "3GiB"
  - name: GOGC
    value: "100"
```

And the following hot-tier configuration:

```yaml
storage:
  hot_max_bytes: 2GiB
  eviction: sieve
```

Latency targets degrade gracefully when `hot_max_bytes` is reduced: expect
+20–40 % p99 per halving of the hot tier.

---

### Error budget

| SLO | Monthly target | Error budget (minutes/month) |
|-----|---------------|------------------------------|
| DP-6 (availability) | 99.9 % | 43.8 min |
| DP-1 (hit latency) | 99.9 % | 43.8 min |
| DP-4 (error rate) | 99.9 % | 43.8 min |

Budget is consumed by: deployment windows, chaos tests, upstream incidents.
Budget alerts fire at 50 % burn rate over 6 h or 100 % burn rate over 1 h.

---

### Prometheus alert rules (reference)

```yaml
groups:
  - name: bouine-slo
    rules:
      - alert: BouineHitLatencyHigh
        expr: |
          histogram_quantile(0.99,
            rate(bouine_request_duration_seconds_bucket{cache_result="HIT"}[5m])
          ) > 0.002
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "bouine hit-path p99 > 2 ms (SLO DP-1)"

      - alert: BouineErrorRateHigh
        expr: |
          rate(bouine_requests_total{status=~"5.."}[5m])
          / rate(bouine_requests_total[5m]) > 0.01
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "bouine 5xx rate > 1 % (SLO DP-4)"

      - alert: BouineHitRateLow
        expr: |
          rate(bouine_requests_total{cache_result="HIT"}[5m])
          / rate(bouine_requests_total[5m]) < 0.60
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "bouine cache hit rate < 60 % (SLO DP-3)"

      - alert: BouinePeerFetchHitRateLow
        expr: |
          rate(bouine_peer_fetch_hits_total[5m])
          / (rate(bouine_peer_fetch_hits_total[5m]) + rate(bouine_peer_fetch_misses_total[5m]))
          < 0.50
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "bouine peer-fetch hit rate < 50 % (SLO CL-2)"
```

---

*Last reviewed:* $(date -u +%Y-%m-%d)

{< /details >}
