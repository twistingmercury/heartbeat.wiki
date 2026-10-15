# Dependency Checks

A dependency is anything your service needs in order to be considered healthy.
You describe each one with a `heartbeat.DependencyDescriptor` and pass the
descriptors to `heartbeat.Handler`. The checks run on a health request, all of
them concurrently, unless an overlapping request's run is already in flight.
The results come back in the order you declared them.

## The descriptor

| Field | Purpose |
| --- | --- |
| `Name` | Label for the dependency. It appears as `name` in the result, and as `resource` too when the check does not set one. |
| `Type` | Free-form category such as `HTTP` or `Database`. It is descriptive only and does not change how the check runs. |
| `Connection` | Absolute `http` or `https` URL. Heartbeat sends a `GET` to it. |
| `CheckFunc` | Your own check, `func(ctx context.Context) StatusResult`. Preferred for anything that is not a plain HTTP probe. |
| `HandlerFunc` | Deprecated custom check with no context. See below. |
| `Timeout` | Upper bound for the check. Zero means the default of 10 seconds. |
| `SlowThreshold` | HTTP checks only. A successful response slower than this is `Warning`. Zero means the default of 3 seconds. |

### Precedence

Exactly one check runs per descriptor, chosen in this order:

1. `CheckFunc`
2. `HandlerFunc`
3. An HTTP `GET` of `Connection`

If you set more than one, the earlier one wins and the rest are ignored.

### Why `HandlerFunc` is deprecated

`HandlerFunc` takes no context, so it cannot be told to stop. When it hangs,
heartbeat reports a timeout at the deadline, but the goroutine running your
function stays alive until it returns. Use `CheckFunc` instead; the context it
receives is cancelled when the dependency's timeout expires or, if you call
`CheckDependencies` directly, when the context you pass is cancelled. Under
`Handler` a client disconnect does not cancel the checks, because concurrent
requests share one run.

## HTTP checks

With only `Connection` set, heartbeat sends a `GET` and classifies the
response:

| Response | Status |
| --- | --- |
| 2xx, answered within `SlowThreshold` | `OK` |
| 2xx, slower than `SlowThreshold` | `Warning` |
| 3xx the client could not follow | `Warning` |
| 4xx | `Critical` |
| 5xx | `Critical` |
| No response (timeout, connection refused, DNS failure) | `Critical` |

The standard Go client follows redirects that carry a `Location` header, so
classification normally uses the final response. The 3xx row covers redirects
it cannot follow.

The result records the status code in `http_status_code`, the round-trip time in
`request_duration_ms`, and a short `message`. The `resource` field holds the
URL with any password masked. When a request fails, the message gives a short
reason such as a timeout or the failed operation, and the underlying error text
can still name the host being contacted. Don't put secrets in hostnames.

```go
heartbeat.DependencyDescriptor{
    Name:          "Billing API",
    Type:          "HTTP",
    Connection:    "https://billing.example.com/ping",
    Timeout:       2 * time.Second,
    SlowThreshold: 500 * time.Millisecond,
}
```

## Custom checks with `CheckFunc`

A `CheckFunc` returns a `heartbeat.StatusResult`. Three rules keep it
well-behaved:

- Pass `ctx` to every call that can block, so the check stops when the
  timeout expires. Heartbeat reports `Critical` at the deadline either way, but
  only a check that honors `ctx` releases its goroutine and connection.
- Always set `Status`. The zero value, `StatusNotSet`, and any unknown value
  are reported as `Critical`. See
  [Status and Response Format](Status-and-Response-Format).
- Put the reason in `Message`, and keep secrets out of it. The message is
  returned to whoever can reach the endpoint.

```go
package main

import (
    "context"
    "database/sql"
    "log"
    "net/http"
    "time"

    "github.com/twistingmercury/heartbeat/v2"
)

// databaseCheck returns a CheckFunc bound to db. Using PingContext means the
// ping is abandoned when ctx is cancelled instead of outliving the timeout.
func databaseCheck(db *sql.DB) heartbeat.CheckFunc {
    return func(ctx context.Context) heartbeat.StatusResult {
        if err := db.PingContext(ctx); err != nil {
            return heartbeat.StatusResult{
                Status:  heartbeat.StatusCritical,
                Message: "database ping failed",
            }
        }

        return heartbeat.StatusResult{
            Status:  heartbeat.StatusOK,
            Message: "database is ready",
        }
    }
}

func main() {
    // A real service opens its pool with sql.Open and a driver.
    var db *sql.DB

    deps := []heartbeat.DependencyDescriptor{
        {
            Name:      "Primary database",
            Type:      "Database",
            CheckFunc: databaseCheck(db),
            Timeout:   2 * time.Second,
        },
    }

    mux := http.NewServeMux()
    mux.Handle("GET /health", heartbeat.Handler("my-service", deps...))
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

A few details that apply to every custom check:

- If `RequestDuration` is left at zero, heartbeat fills it in with the measured
  time. Leaving `Resource` empty makes it default to the descriptor's `Name`.
- A check that panics is recovered and reported as `Critical` with the message
  `panic in custom handler`. The panic value is logged with `log/slog` and never
  returned, because it can contain connection strings.
- Use one check per dependency, so a failure points at one thing.

## Descriptors that panic at startup

`Handler` validates every descriptor before it returns, and it panics when one
cannot be checked. This is intended behavior, not a bug: a bad descriptor would
otherwise sit in production reporting `Critical` forever, so the mistake is
surfaced as soon as the service starts. These cases panic:

- No `CheckFunc`, no `HandlerFunc` and an empty `Connection`.
- A `Connection` that is not a valid absolute URL, or whose scheme is not
  `http` or `https`.
- A negative `Timeout` or `SlowThreshold`.

The panic message names the descriptor by its zero-based index and `Name`. If
the `Connection` value is rejected, the text after the colon is one of three
fixed strings that contain no part of the `Connection` value (since 2.0.1):

- `invalid URL`
- `unsupported URL scheme (only http/https allowed)`
- `invalid URL: missing host`

For example, `heartbeat: dependency 0 ("Billing API"): invalid URL`. The
`Name` you chose is still part of the message.

## Building your own response

If you do not want the JSON shape `Handler` produces, call
`heartbeat.CheckDependencies(ctx, deps)`. It runs the same concurrent checks and
returns the aggregate `Status` and the `[]StatusResult` in declaration order.

```go
status, results := heartbeat.CheckDependencies(ctx, dependencies)
```

Unlike `Handler`, it does not panic on a bad descriptor. A descriptor with no
check and an empty, invalid or non-HTTP `Connection` comes back as `Critical`.
A negative `Timeout` or `SlowThreshold` is not an error here: it is treated as
the default. `CheckDependencies` also does not share one run
between concurrent callers, so avoid calling it once per incoming probe.
`Handler` collapses simultaneous requests into a single run of the checks.
