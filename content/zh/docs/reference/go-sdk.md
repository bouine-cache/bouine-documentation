---
title: "Go SDK"
weight: 94
description: "Use the bouine Go SDK to manage cache invalidation, check health, and inspect cluster peers programmatically."
---

The bouine Go SDK (`pkg/client`) provides typed methods for every
admin API endpoint. It shares wire types with the Cobra CLI and the
admin server, so there is no drift between the SDK and the API.

> **Breaking change in v0.8.0:** the SDK moved from `pkg/bouineapi` to
> `pkg/client`. Update imports and qualifiers (`bouineapi.Client` →
> `client.Client`, `bouineapi.New` → `client.New`); method signatures are
> unchanged. SDK errors now begin with `client:` instead of `bouineapi:`.

## Installation

```bash
go get github.com/bouine-cache/bouine/pkg/client@latest
```

## Quick start

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/bouine-cache/bouine/pkg/api"
    "github.com/bouine-cache/bouine/pkg/client"
)

func main() {
    c := client.New("http://127.0.0.1:9000").WithToken("your-token")
    ctx := context.Background()

    // Health check
    health, err := c.Healthz(ctx)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("health:", health.Status)

    // Purge a URL
    result, err := c.Purge(ctx, "https://example.com/page")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("purge:", result.Status)
}
```

## Methods

### Health and metadata

```go
// Liveness probe
health, err := c.Healthz(ctx)

// Readiness probe
ready, err := c.Readyz(ctx)

// Build version
version, err := c.Version(ctx)

// List cluster peers
peers, err := c.Peers(ctx)

// Node overview (since v0.6.0): node, cache, origins, cluster, insights
status, err := c.Status(ctx)
```

### Cache-key introspection (since v0.6.0)

```go
// State of one URL via the side-effect-free store probe
state, err := c.KeysFind(ctx, "https://example.com/page")

// URL-ring listings with per-cache-result breakdown
top, err := c.KeysTop(ctx, 50, "miss")
recent, err := c.KeysRecent(ctx, 50, "")
```

### Hot configuration (since v0.6.0)

```go
// Read live knob values and their source (file / default / runtime)
knobs, err := c.HotConfig(ctx)

// Apply a validated point mutation (fans out to peers in strong mode)
res, err := c.HotSet(ctx, "cluster.ban_ttl", "45m")
```

### Cache invalidation

```go
// Purge a single URL
result, err := c.Purge(ctx, "https://example.com/page")

// Purge multiple URLs (max 1000 per batch)
batch, err := c.BatchPurge(ctx, []string{
    "https://example.com/page1",
    "https://example.com/page2",
})

// Ban by predicate (host and/or path regex, surrogate key)
ban, err := c.Ban(ctx, api.BanExpr{
    HostRegex: "example.com",
    PathRegex: "^/api/",
})

// Soft-purge (mark stale, revalidate on next request)
refresh, err := c.Refresh(ctx, "https://example.com/page")

// Soft-purge every object carrying a surrogate tag (since v0.7.0):
// fans out as a single event per peer in a cluster, and issues a
// Cloudflare PurgeByTags when propagate.refresh is on
refreshSurrogate, err := c.RefreshSurrogate(ctx, "product-456")
// refreshSurrogate.Count = locally soft-purged keys
```

### Authentication

```go
// Verify the admin token is valid
err := c.AuthCheck(ctx)
```

## Configuration

### Bearer token

```go
c := client.New("http://127.0.0.1:9000").WithToken("your-token")
```

`WithToken` returns a copy of the client with the token set. The
original is not mutated.

### Custom HTTP client

```go
c := &client.Client{
    BaseURL:    "http://127.0.0.1:9000",
    Token:      "your-token",
    HTTPClient: &http.Client{Timeout: 30 * time.Second},
}
```

If `HTTPClient` is nil, a default client with a 10s timeout is used.

## Error handling

Non-2xx responses return an error containing the HTTP method, path,
status code, and a sanitized body:

```
client: POST /v1/purge: status 401: unauthorized
```

- Error bodies are capped at 4 KiB to prevent memory exhaustion.
- Control characters are stripped from error bodies to prevent log
  injection.
- All methods accept `context.Context` for cancellation and timeouts.

```go
result, err := c.Purge(ctx, "https://example.com/page")
if err != nil {
    if errors.Is(err, context.DeadlineExceeded) {
        // context deadline hit
    }
    // other error
    log.Fatal(err)
}
```

## OpenAPI spec

A formal OpenAPI 3.0 specification is available at
[`api/openapi.yaml`](https://github.com/bouine-cache/bouine/blob/main/api/openapi.yaml)
in the repository. Use it with `openapi-generator` to produce SDKs
in Python, TypeScript, and other languages.