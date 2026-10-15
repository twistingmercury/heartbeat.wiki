# Architecture

This page follows a health request through the library and explains the
choices behind its shape. It names unexported functions in `heartbeat.go` so
you can read along in the source. For the public API, see
[pkg.go.dev](https://pkg.go.dev/github.com/twistingmercury/heartbeat/v2).

## The request path

```mermaid
---
title: One run of the checks shared by two overlapping requests
---
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant H as Handler
    participant G as flightGroup
    participant C as CheckDependencies
    participant D as checkDependency
    A->>H: GET /health
    H->>G: do(ctx, deps)
    G->>C: start a run in a goroutine with context.WithoutCancel(ctx)
    B->>H: GET /health while the run is in progress
    H->>G: do(ctx, deps)
    Note over G: B joins the current run instead of starting one
    par one goroutine per descriptor
        C->>D: descriptor 1
    and
        C->>D: descriptor n
    end
    D-->>C: each returns a StatusResult, stored at its descriptor's index
    C-->>G: most severe status and results in declaration order
    G-->>H: the same status and results for A and B
    H-->>A: JSON with 200 or 503
    H-->>B: JSON with 200 or 503
```

1. `Handler` runs once, at startup. It copies the descriptors, validates each
   one (panicking on a descriptor that cannot be checked), reads the hostname
   and creates the `flightGroup` for this handler.
2. On each request the handler calls `flightGroup.do`. If no run is in
   progress, `do` starts one in a new goroutine; otherwise the request joins
   the current run.
3. The run is `CheckDependencies`, which starts one goroutine per descriptor
   and waits for all of them. Each goroutine calls `checkDependency`, which
   picks the descriptor's check in the order `CheckFunc`, `HandlerFunc`, HTTP
   `GET` of `Connection`. Custom checks go through `runCheck` and HTTP checks
   through `checkURL`.
4. `CheckDependencies` returns the most severe status and the results.
   `Handler` builds the `Response`, answers 200 for `OK` and `Warning` and 503
   otherwise, and writes the JSON body. If encoding the body fails, it answers
   500 with no body.

The response format itself is described in
[Status and Response Format](Status-and-Response-Format).

## Concurrent requests share one run

The `Handler` documentation gives the reason: a burst of probes should not
multiply the load on the dependencies. `flightGroup` holds at most one
in-progress run. A request that arrives while a run is in progress waits for
that run and receives its results. A joining request still gets its own
`utc_date_time` and `request_duration_ms`, because `Handler` measures both per
request.

The sharing has limits:

- **Per handler.** Each call to `Handler` creates its own `flightGroup`, so two
  handlers never share a run.
- **Overlapping requests only.** When a run finishes, `do` clears it before
  releasing the waiters. The next request starts a fresh run; results are not
  cached.
- **Not for `CheckDependencies`.** Calling it directly runs every check each
  time. See [Dependency Checks](Dependency-Checks#building-your-own-response).

Because other requests may be waiting on the same run, a disconnecting caller
must not cancel it. `do` therefore starts the run with
`context.WithoutCancel`, which keeps the request context's values but drops
its cancellation. When a waiting request's own context ends, `do` returns its
error and `Handler` answers 503 with no body. The run continues to completion
whether or not anyone is still waiting, and each check stays bounded by its
own timeout.

## Custom checks: timeout, cancellation and panics

`checkDependency` sends both kinds of custom check through `runCheck`. A
`HandlerFunc` is wrapped in a function that ignores the context. `runCheck`
then:

1. Uses the descriptor's `Timeout`, or 10 seconds when it is zero.
2. Derives the check's context with `context.WithTimeout` from the run's
   context. The check's context is cancelled when the timeout expires, and
   again when `runCheck` returns.
3. Calls the check in its own goroutine, which delivers its result on a
   channel with a buffer of one. The buffer lets the goroutine always send and
   exit, even after `runCheck` has stopped waiting.
4. Waits for whichever comes first, the result or the end of the context:
   - A result is returned as is. If the check left `RequestDuration` at zero,
     `runCheck` fills in the measured time.
   - When the context ends, `runCheck` returns `Critical` with the message
     `custom handler timeout after <timeout>`. If the run's context was itself
     cancelled, the message is `check cancelled: <error>` instead. Under
     `Handler` the run's context is never cancelled, so only the timeout
     applies there. A context passed to `CheckDependencies` can be.

`runCheck` does not stop the check's goroutine at the deadline. A `CheckFunc`
that honors its context returns soon after. A `HandlerFunc` cannot see the
context, so its goroutine runs until the function returns.

A deferred `recover` in the check's goroutine turns a panic into a `Critical`
result with the message `panic in custom handler`. The panic value is logged
with `log/slog` instead of being returned, because, as the source comment
notes, it can hold connection strings. A check that panics after its deadline
is still recovered and logged, and its result is discarded.

After the check returns, `checkDependency` sets `name` to the descriptor's
`Name`, defaults an empty `resource` to `Name`, and reports any status other
than `OK`, `Warning` or `Critical` as `Critical`.

## HTTP checks: classification and redaction

`checkURL` parses `Connection` again, because `CheckDependencies` can be
called without `Handler`'s validation. A URL that fails to parse, or is not an
absolute `http` or `https` URL, is reported as `Critical` with one of three fixed
messages: `invalid URL`,
`unsupported URL scheme (only http/https allowed)` or
`invalid URL: missing host`. Since 2.0.1 they contain no part of the
`Connection` value; before that, a parse error could expose a password
fragment or a username. Zero `Timeout` and `SlowThreshold` fall back to their
defaults of 10 and 3 seconds.

The request is a `GET` bound to a context with the check's timeout. All HTTP
checks share one `http.Client` so they reuse connections, and `checkURL`
drains up to 64 KiB of each response body before closing it so the transport
can reuse the connection.

The result is classified by status code first: 5xx and 4xx are `Critical`,
and a 3xx the client could not follow is `Warning`. Only a response below 300
is then compared with `SlowThreshold`, and a slow one is `Warning`. The full
table is in [Dependency Checks](Dependency-Checks#http-checks).

Redaction happens in two places:

- **The resource.** `checkURL` sets `resource` to the parsed URL's
  `Redacted()` form, which masks the password, before sending the request.
  Failed requests therefore report the redacted URL too.
- **Error messages.** `describeRequestError` builds the message for a request
  that got no response. It reports cancellation of the run's context, then a
  timeout. For a `*net.OpError` it keeps only the operation and the inner
  error, dropping the local and remote addresses the outer error carries. The
  inner error can still name the host, for example
  `dial: lookup <host>: no such host` for a failed DNS lookup, so hostnames
  should not hold secrets.

## Result order and aggregation

`CheckDependencies` allocates one result slot per descriptor, and each
goroutine writes only to its own index. The results therefore come back in
declaration order however the checks finish.

`Status` values are ordered by severity, so the aggregate is the maximum of
the dependency statuses, starting from `OK`. A handler with no dependencies
reports `OK`.

## Why it looks this way

### A standard `http.Handler`

Version 2.0.0 changed `Handler` to return a standard `http.Handler` instead of
a `gin.HandlerFunc`, and removed the Gin dependency. According to the
changelog, the library now needs only the standard library at run time, which
removes about 30 indirect modules from consumers' builds. The handler works
with any router built on `net/http`; Gin users wrap it with `gin.WrapH`. See
[Router Integration](Router-Integration).

### Fail closed

Since 1.2.0 the health check fails closed: a check that returns `NotSet` or an
unknown status is reported as `Critical`, and the endpoint answers 503. Before
that release, `NotSet` was among the statuses answered with 200. The same
release made a service with no dependencies report `OK` instead of `NotSet`.
See [Status and Response Format](Status-and-Response-Format).

### Panic at startup

`Handler` panics on a descriptor that cannot be checked: no check and no
`Connection`, an invalid or non-HTTP URL, or a negative duration. Its
documentation states the reason: configuration mistakes surface at startup
instead of as a permanent `Critical` status. `CheckDependencies` does not
validate in advance. It reports a descriptor with no check and an empty,
invalid or non-HTTP `Connection` as `Critical`, and treats a negative
`Timeout` or `SlowThreshold` as the default. See [Dependency Checks](Dependency-Checks#descriptors-that-panic-at-startup).

### `CheckFunc` over `HandlerFunc`

A `HandlerFunc` takes no context, so it cannot be cancelled, and a check that
hangs keeps its goroutine alive after the timeout expires. `CheckFunc`, added
in 1.2.0, receives a context that is cancelled when the timeout expires, so a
timed-out check that honors it no longer leaks a goroutine. `HandlerFunc` is
deprecated in its favor, and `CheckFunc` takes precedence when a descriptor
sets both. See [Dependency Checks](Dependency-Checks#custom-checks-with-checkfunc).
