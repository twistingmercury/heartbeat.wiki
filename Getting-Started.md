# Getting Started

This page takes you from an empty module to a running health endpoint. It
targets heartbeat **v2.0.0**.

## Install

```bash
go get github.com/twistingmercury/heartbeat/v2
```

## A minimal service

The program below serves `/health` with `net/http`. It checks two
dependencies: an HTTP service, probed with a `GET` of its URL, and a custom
check written as a `CheckFunc`.

```go
package main

import (
    "context"
    "log"
    "net/http"
    "time"

    "github.com/twistingmercury/heartbeat/v2"
)

// checkCache stands in for a real client call. Pass ctx to your I/O so the
// check stops when its timeout expires.
func checkCache(ctx context.Context) heartbeat.StatusResult {
    if err := ctx.Err(); err != nil {
        return heartbeat.StatusResult{
            Status:  heartbeat.StatusCritical,
            Message: err.Error(),
        }
    }

    return heartbeat.StatusResult{
        Status:   heartbeat.StatusOK,
        Resource: "session-cache",
        Message:  "cache is ready",
    }
}

func main() {
    dependencies := []heartbeat.DependencyDescriptor{
        {
            Name:       "Go website",
            Type:       "HTTP",
            Connection: "https://go.dev/",
            Timeout:    5 * time.Second,
        },
        {
            Name:      "Session cache",
            Type:      "Cache",
            CheckFunc: checkCache,
            Timeout:   2 * time.Second,
        },
    }

    mux := http.NewServeMux()
    mux.Handle("GET /health", heartbeat.Handler("my-service", dependencies...))
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

`Handler` does not look at the request method. Register it for `GET`, as the
`"GET /health"` pattern does above, or every method will return the health
report.

`Handler` also validates every descriptor when you call it and panics if one
cannot be checked. That is intended: a typo in your configuration fails at
startup instead of showing up later as a permanent `Critical`. See
[Dependency Checks](Dependency-Checks) for the rules.

## Try it

```bash
curl http://localhost:8080/health
```

A healthy service answers `200` with a body shaped like this:

```json
{
  "status": "OK",
  "name": "my-service",
  "resource": "my-service",
  "machine": "hostname",
  "utc_date_time": "2026-08-21T12:34:56Z",
  "request_duration_ms": 42.5,
  "dependencies": [
    {
      "status": "OK",
      "name": "Go website",
      "resource": "https://go.dev/",
      "request_duration_ms": 42.1,
      "http_status_code": 200,
      "message": "ok"
    },
    {
      "status": "OK",
      "name": "Session cache",
      "resource": "session-cache",
      "request_duration_ms": 0.4,
      "http_status_code": 0,
      "message": "cache is ready"
    }
  ]
}
```

If any dependency is `Critical`, the endpoint answers `503` with the same
shape. Every field is explained in
[Status and Response Format](Status-and-Response-Format).

## Next steps

- [Dependency Checks](Dependency-Checks): timeouts, slow-response warnings and
  how to write a check that honors its context.
- [Status and Response Format](Status-and-Response-Format): what each status
  means and how the endpoint status is chosen.
- [Router Integration](Router-Integration): mount the handler in Gin, chi or
  Echo.
