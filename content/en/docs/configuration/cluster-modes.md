---
title: "Clustering"
weight: 5
description: "Configure bouine clustering: consistency modes, gossip membership, peer fetch, mTLS, invalidation propagation, and metrics."
---

Cluster mode lets multiple bouine pods share cache reads, broadcast invalidations, and reduce origin load.

---

## Choosing a mode

```yaml
listen:
  cluster: ":8443"

cluster:
  mode: strong        # "strong" (default) | "eventual"
```

Use this decision guide:

- **Memory-constrained or large cluster (3–50+ nodes)?** → `strong` — one copy per key, peer-fetch on miss.
- **Geo-distributed or CDN edge PoPs?** → `eventual` — independent caching, gossip-only invalidation, zero miss-latency penalty.

---

## Cluster config

```yaml
listen:
  cluster: ":8443"

cluster:
  mode: strong         # "strong" (default) | "eventual"
  join:
    - "bouine-0.bouine-headless.default.svc.cluster.local:8443"
    - "bouine-1.bouine-headless.default.svc.cluster.local:8443"
    - "bouine-2.bouine-headless.default.svc.cluster.local:8443"
  hop_limit: 2                      # only used in strong mode
  peer_max_conns_per_host: 8        # pipelined peer connections (8 × 16 pending = 128 fetches/peer)
  peer_max_idle_conn_duration: 120s # MUST stay below admin.idle_timeout (default 300s)
  peer_fetch_concurrency: 64        # concurrent peer-fetch/put RPCs per node (1–128; default 64 since v0.6.0)
  peer_tcp_fast_open: true          # outbound TFO on peer dials (opt-in, Linux only, since v0.5.29)
  ban_ttl: 24h                      # how long invalidation bans stay active (≥ 1s when set)
```

The `peer_max_idle_conn_duration` ↔ `admin.idle_timeout` ordering matters:
peer RPCs ride keep-alive connections pooled by the client. If the admin
server reaps an idle connection before the client closes it, the next
peer-fetch or peer-put fails with `EOF` and falls back to origin, spiking
latency. Config validation rejects any explicit combination that violates
the ordering.

Two sizing knobs matter under strong-mode load (both added in v0.5.11):

- **`peer_fetch_concurrency`** (default 64 since v0.6.0 — previously 16 since
  v0.5.29, originally 4 — range 1–128) bounds concurrent peer-fetch/peer-put
  RPCs per node. In strong mode most cache hits are peer hits, so this
  semaphore sits on the hot path — raise it together with
  `peer_max_conns_per_host` so the pipeline clients stay the binding
  constraint. The default was raised again in v0.6.0 because too small a
  pool queues peer hits behind in-flight fetches and adds tail latency on
  strong-mode clusters. Excess callers wait up to 100 ms for a slot, then
  shed to the slow path / origin fallback.
- **`peer_tcp_fast_open`** (default off, since v0.5.29) enables outbound
  TCP Fast Open on peer dials — with a kernel-cached TFO cookie the
  first RPC bytes ride in the SYN, saving one RTT on every fresh peer
  connection. Opt-in and Linux-only; bouine↔bouine dials use TFO
  end-to-end when the answering side also enables `listen.tcp_fast_open`.
- **`ban_ttl`** (default 24h, ≥ 1s when set; added in v0.5.20) bounds how
  long invalidation bans stay in the active ban list. See
  [Cache invalidation](/docs/operations/cache-invalidation/).

On Kubernetes, gossip peer discovery requires a headless Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bouine-headless
spec:
  clusterIP: None
  publishNotReadyAddresses: true
  selector:
    app: bouine
  ports:
    - name: cluster-tcp
      port: 8443
      protocol: TCP
    - name: cluster-udp
      port: 8443
      protocol: UDP
```

> **Required**: `publishNotReadyAddresses: true` — without it, StatefulSet pod DNS may not resolve during startup and gossip will fail to form a cluster.

For inter-node mTLS, see [TLS → Cluster TLS](/docs/configuration/tls/#cluster-tls-mtls).

---

## Strong mode (default)

A consistent-hash ring (256 virtual nodes per node) determines which node *owns* each cache key.

{{< strong-mode-diagram >}}

**Request flow:**

1. Node receives a request, computes the cache key.
2. Looks up key in local store → HIT returns immediately.
3. MISS: if the key is owned by a peer, forwards a `POST /v1/peer/fetch` RPC to the owner.
4. Peer HIT: object returned and promoted to local hot tier.
5. Peer MISS or error: falls through to origin.

Typical peer-fetch latency: ~0.5–2 ms on the same datacenter LAN.

**Invalidation:** Purge and ban are delivered via HTTP fan-out to all live peers (sub-second). A secondary gossip broadcast provides redundant delivery. Refresh is forwarded to the key's owner node only. Since v0.5.26, **data-plane invalidations (POST/PUT/DELETE per RFC 9111 §4.4) also fan out** through the same batching pipeline as the admin purge API — a write landing on a non-owner node no longer leaves the owner serving stale content until TTL. The data-plane hook is enqueue-only (10 ms coalescing bound), so the proxied response is never blocked on peer fan-out.

> **Anti-entropy**: Nodes exchange ring digests on every gossip push/pull cycle. If a peer was unreachable during a rolling restart, it is automatically re-added to the ring when digests diverge.

> **Wire format (since v0.5.22):** memberlist node metadata (peer info) and push/pull state (ring digests) are binary frames (magic + version header); receivers reject unversioned or unknown-version frames, and peer-fetch requests only accept the binary v2 format. Mixed-version clusters running a pre-v0.5.22 build will fail to exchange meta/state during a rolling upgrade — upgrade all nodes together. Also since v0.5.22 the admin API and Go SDK parse request bodies with `encoding/json/v2`: duplicate JSON keys and misspelled (case-mismatched) field names are rejected with `400` instead of silently accepted.

### Peer-fetch resilience (v0.5.17–v0.5.29)

The peer-fetch machinery is hardened against rolling restarts, HPA
scale-down, and miss storms:

- **Background reconcile pass** (default every 30s) re-derives the peer
  set from memberlist's live member view, healing missed leave/update
  notifications after a peer restart.
- **Per-address failure breaker** — three consecutive transport failures
  blacklist an address for a 30s cooldown; Fetch/Put return immediately
  and the handler falls back to origin. Tripped addresses surface in the
  `bouine_peer_addr_blacklisted` gauge.
- **Bounded RPC budgets** — all peer-fetch/put RPCs are capped at a 500 ms
  budget and the peer dial timeout is 200 ms, so dead peers fail fast
  instead of pinning fetch slots.
- **Bounded queue wait + shedding** — callers waiting for a
  `peer_fetch_concurrency` slot shed after 100 ms
  (`bouine_peer_shed_total`, with a `direction` label splitting fetch
  from put RPCs since v0.5.29); the queue wait itself is observed in
  `bouine_peer_fetch_queue_wait_seconds`. Since v0.5.29 a shed
  fast-path peer fetch carries a hint that suppresses the slow path's
  duplicate peer RPC — the request goes straight to origin instead of
  re-queueing behind the same saturated semaphore.
- **Background re-warm** — a shed foreground miss schedules a bounded
  background refill (`bouine_rewarm_fill_total`), so a shed miss no longer
  loses the cache refill and miss storms converge back to hits.
- **Config-derived Vary resolution on the cold-miss peer path (since v0.6.2, ADR-0071).**
  On a route whose `cache.key` policy alone determines the Vary list
  (`include_headers` / `cookie_presence`), both the H1 fast path and the
  slow path now derive the variant key locally and ask the variant's owner
  directly — one admin-port RPC instead of two. A wrong derivation (the
  origin declared a Vary field beyond the include list) answers a miss and
  falls back to the two-step; `bouine_peer_fetch_derived_fallback_total`
  counts the fallback so the degraded mode announces itself. Routes without
  key headers keep the two-step exactly.
- **Stale objects served through a peer are refreshed (since v0.6.2).** In
  strong mode a non-owner serving the owner's stale copy now starts the
  background revalidation itself and forwards the fresh object to the owner
  through the write-to-owner RPC, so the object no longer stays stale for
  the whole `stale-while-revalidate` window.
- **Large writes reach the owner (since v0.7.6).** The write-to-owner RPC
  rides the admin server, whose `admin.max_body_bytes` cap (default 1 MiB)
  used to 413 every larger put — the non-owner's fetch of a large object
  was never delivered, and the owner went to origin on every request.
  `/v1/peer/put` is now exempt from the admin cap and bounded by the
  64 MiB cluster wire ceiling; an object too large for the wire is skipped
  before any side effect and counted in `bouine_peer_put_oversize_total`,
  with a warning log carrying the object size and the ceiling.

---

## Eventual mode

Every node is independent — no sharding, no peer-fetch. Each node caches whatever it receives from origin.

{{< eventual-mode-diagram >}}

**Request flow:**

1. Node receives a request, looks up in local store.
2. HIT → returns immediately. MISS → fetches from origin directly (no peer hop).

**Invalidation:** Purge, ban, and refresh are delivered exclusively via gossip. Convergence window: 1–5 seconds. Stale reads are possible during convergence. Data-plane invalidations (POST/PUT/DELETE) broadcast the same way (since v0.5.26). Since v0.5.26, gossip batch frames larger than the ~1.4 KiB UDP gossip window are split into standalone sub-frames at flush time (previously a full 256-event batch could never fit a gossip round and was re-queued forever, silently dropping the batch — issue #754); `bouine_cluster_gossip_oversized_drops_total` counts frames that could never fit and are dropped defensively.

**When to use:**

- CDN edge deployments where each PoP operates independently.
- Geo-distributed clusters where cross-region latency makes peer-fetch costly.
- Deployments where slightly stale reads are acceptable in exchange for zero miss latency.

---

## Invalidation propagation summary

| Operation | `strong` | `eventual` |
|---|---|---|
| Purge | HTTP fan-out + gossip | Gossip only |
| Ban | HTTP fan-out + gossip | Gossip only |
| Refresh | HTTP POST to owner | Gossip only |
| Refresh by surrogate key (since v0.7.0) | Single event per peer (`/v1/peer/refresh/surrogate`, new gossip frame kind); each peer refreshes only what it holds | Gossip frame |
| Data-plane invalidation (POST/PUT/DELETE) | Batched broadcast, all modes (since v0.5.26) | Batched broadcast (gossip) |

### Hot config reload fan-out (since v0.7.0)

With `experimental.config_reload` on, a `POST /v1/config/reload` in a
strong-mode cluster fans out to every live peer (`POST /v1/peer/config/reload`,
admin token) with a generation counter plus the SHA-256 of the resolved
config and collects per-peer acks. Cache-key-form changes are gated on every
live peer acking (`applied_all` vs `applied_local_only`), `${VAR}` divergence
between peers is reported as `stale_config`, and rejoining peers are caught
up via a push on join. `GET /v1/status` exposes a `config_gen` field for a
generation-skew alert. See [Experimental features](/docs/configuration/experimental/#config-reload-experimental).

---

## Verify your mode

```bash
# Prometheus metric: always 1 with the mode label.
curl -s http://127.0.0.1:9000/metrics | grep bouine_cluster_mode_info

# Admin API: /v1/cluster/peers returns all members in every mode.
curl -s http://127.0.0.1:9000/v1/cluster/peers \
  -H "Authorization: Bearer ${BOUINE_ADMIN_TOKEN}"

# CLI
bouine cluster peers --server 127.0.0.1:9000 --token "${BOUINE_ADMIN_TOKEN}"
```

Expected: every node reports the same `mode` label. If they disagree, the cluster
has a configuration drift — every pod must use the same mode.

---

## Per-mode expectations

### `strong` (default)

| Check | Expected |
|---|---|
| Dashboard shows ring | Yes — consistent-hash ring with per-node key slices |
| Peer-fetch metrics increment | `bouine_peer_fetch_hits_total` > 0 |
| Purge hits all nodes | < 1 s via HTTP fan-out |
| Node failure | Keys owned by lost node → cold miss on all nodes for those keys |

**When things go wrong:**

- **Purge didn't propagate.** Check `bouine_cluster_invalidations_http_total`.
  If zero, the admin port may be unreachable. Verify `cluster.tls` config and
  network policies. The gossip broadcast queue provides a secondary delivery path
  (check `bouine_cluster_invalidations_gossip_total`).

- **Peer fetch is slow or failing.** Check `bouine_peer_fetch_duration_seconds`
  (should be < 2 ms on LAN). If elevated, check cluster network health (`kubectl
  get endpoints bouine-headless`). Increase `hop_limit` if node churn is high.

### `eventual`

| Check | Expected |
|---|---|
| Dashboard shows ring | No — shows per-node fill rates and gossip stats |
| Peer-fetch metrics | Always zero (no peer fetch) |
| Purge propagation | 1–5 s via gossip; stale reads possible during convergence |
| Node failure | No impact — each node has its own cache |

**When things go wrong:**

- **Purge didn't propagate within 5 seconds.** Check gossip membership:
  ```bash
  curl -s http://127.0.0.1:9000/v1/cluster/peers
  ```
  Should show 3+ nodes on every pod. If a node is missing, check its `cluster.join`
  list and DNS resolution. The headless Service must have
  `publishNotReadyAddresses: true`.

- **Stale reads on one node.** That node may be partitioned. Check
  `bouine_cluster_invalidations_gossip_total` — if the counter hasn't
  incremented recently, the gossip link is broken. Restart the node.

- **Hit rate lower than expected.** Each node cold-starts independently in
  `eventual` mode. Over time, hit rate naturally plateaus as each node fills its
  cache from origin traffic. If load is unevenly distributed across nodes
  (e.g. session affinity), some nodes may have much lower hit rates.

---

## Memory and bandwidth budget

### `strong` mode

- Memory per node: working set ÷ N (where N = cluster size).
- Bandwidth: minimal. Peer-fetch RPCs are small (key hashes, HTTP headers).
  HTTP fan-out is infrequent (only on invalidation).

### `eventual` mode

- Memory per node: 1–N× depending on traffic overlap. With round-robin load
  balancing, expect ~1× (each node caches ~1/N of the working set).
- Bandwidth: minimal. Gossip invalidations only.

---

## Switching modes

Mode changes require a full cluster restart. The procedure differs per mode:

### From `strong` to `eventual`

1. Update `cluster.mode` in your ConfigMap.
2. Rolling restart all pods one by one (`kubectl rollout restart statefulset/bouine`).
3. Verify `bouine_cluster_mode_info{mode="..."}` on every pod.

No data migration needed — each node starts with an empty cache.

### From `eventual` to `strong`

1. Update `cluster.mode: strong` in your ConfigMap.
2. Add `hop_limit` field if missing.
3. Rolling restart. The consistent-hash ring forms within seconds of all nodes
   joining.
4. Cache state from `eventual` is **not preserved** — nodes start with
   empty caches. Expect elevated miss rates for the first few minutes until
   caches warm up.

---

## Troubleshooting quick reference

| Symptom | Mode | Probable cause | Check |
|---|---|---|---|
| Purge doesn't propagate | `strong` | Admin port unreachable | `bouine_cluster_invalidations_http_total` |
| Purge doesn't propagate | `eventual` | Gossip partition | `bouine_cluster_invalidations_gossip_total`, peers list |
| Stale reads | `eventual` | Gossip convergence window | Wait 5 s, re-check. If persistent, check gossip. |
| Low hit rate | `eventual` | Uneven node fill | Check per-node hit rates, consider `strong` |
| Node join fails | all | DNS not resolving | `kubectl get endpoints`, verify `publishNotReadyAddresses` |

---

## Alerts

See [Recommended alert rules](/docs/operations/monitoring/#recommended-alert-rules), including `ClusterModeMismatch` for configuration drift across pods.

---

## Debugging peers

```bash
kubectl exec bouine-0 -n bouine -- /bouine cluster peers
# or via the admin API:
curl http://localhost:9000/v1/cluster/peers
```

Should show every pod in the StatefulSet with `addr` set to the pod IP (not `0.0.0.0`).

## Cluster modes — advanced reference

{< details "Detailed reference from the bouine engineering repository" >}

bouine supports three cluster consistency modes. This guide covers the
operational considerations when switching between them.

### Modes at a glance

| Mode | Peer fetch | Replication | Invalidation path | Memory per node |
|------|-----------|-------------|-------------------|-----------------|
| `strong` | Yes (owner node) | None | HTTP fan-out + gossip | Working set / N |
| `eventual` | No | None | Gossip only | Working set (independent) |
| `full` | No | All objects | Gossip only | Working set × N |

### Changing modes

Cluster mode is read at startup. To switch modes:

1. Update `cluster.mode` in the bouine config file.
2. Roll out via a rolling restart (one node at a time).

During a rolling restart, nodes running the old mode coexist with nodes
running the new mode. This is safe because:

- **strong → eventual/full**: Nodes in strong mode continue to peer-fetch
  from other strong nodes. New-mode nodes cache independently.
- **eventual → strong**: Strong-mode nodes start routing via the ring as
  soon as they rejoin. Existing entries on eventual nodes expire via TTL.
- **full → strong**: Full replicas expire via TTL; strong mode takes over.

No data is lost during the transition — cached entries simply age out
via TTL.

### Migration paths

### `strong` → `eventual`

- **Hit rate**: Temporary drop as each node builds its own cache from
  origin. Recovery time depends on traffic volume.
- **Memory**: May increase if nodes overlap heavily (same popular objects
  cached N times instead of 1).
- **Invalidation**: Gossip-only convergence (~1–5 s). Stale reads are
  possible during the convergence window.
- **Recommendation**: Watch `bouine_cluster_invalidations_gossip_total`
  and `bouine_cache_result_total{result="miss"}` during transition.

### `strong` → `full`

- **Hit rate**: Immediately high — every node has a copy of every
  cached object.
- **Memory**: Jumps to N× working set size. Ensure each node has
  sufficient hot-tier capacity (`storage.hot_max_bytes`).
- **Invalidation**: Gossip-only, same convergence window as eventual.
- **Recommendation**: Pre-scale hot-tier capacity before switching.

### `eventual` → `strong`

- **Hit rate**: Temporary misses during key redistribution as the
  consistent-hash ring assigns new owners.
- **Memory**: Decreases as key sharding reduces per-node working set.
- **Invalidation**: Faster (HTTP fan-out + gossip, ~1 s).

### `eventual` ↔ `full`

- **eventual → full**: Replication begins immediately via gossip.
  Memory usage increases as objects are replicated. No cache misses
  during transition for objects already cached on any node.
- **full → eventual**: Replication stops. Existing replicas expire via
  TTL. Memory usage decreases.

### `full` → `strong`

- **Hit rate**: Temporary misses during key redistribution (same as
  `eventual → strong`). Memory decreases as replicas expire.

### Configuration

```yaml
cluster:
  enabled: true
  mode: eventual  # strong (default) | eventual | full
  join:
    - 10.0.0.1:7946
    - 10.0.0.2:7946
```

### Startup warnings

bouine logs warnings at startup:

- `cluster.hop_limit is set but has no effect in non-strong mode` —
  `hop_limit` only applies in `strong` mode (where peer fetch happens).
  In `eventual`/`full` there is no peer fetch, so the setting is ignored.
- `cluster.mode is 'full' — every node holds a copy of every cached
  object; memory usage scales linearly with cluster size` — reminds
  operators about the N× memory cost.

{< /details >}
