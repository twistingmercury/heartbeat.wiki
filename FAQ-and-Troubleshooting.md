# FAQ and Troubleshooting

Short answers to the questions that come up most, each with a link to the page
that has the details.

## Startup

### Why does my app panic at startup?

`Handler` validates every descriptor before it returns and panics when one
cannot be checked. This is by design: a bad descriptor would otherwise run
forever as `Critical`, so the mistake surfaces at startup instead. The cases
are:

- No `CheckFunc`, no `HandlerFunc` and an empty `Connection`.
- A `Connection` that is not a valid absolute URL, or whose scheme is not
  `http` or `https`.
- A negative `Timeout` or `SlowThreshold`.

The message names the descriptor by its zero-based index and `Name`, for
example `heartbeat: dependency 0 ("Billing API"): ...`. If the `Connection`
value is rejected, the text after the colon is one of `invalid URL`,
`unsupported URL scheme (only http/https allowed)` or
`invalid URL: missing host`. None of them contains any part of the
`Connection` value (since 2.0.1). A zero `Timeout` or `SlowThreshold` is fine;
it means the default. See
[Descriptors that panic at startup](Dependency-Checks#descriptors-that-panic-at-startup).
This arrived in 1.2.0; see [Migrating from v1](Migrating-from-v1).

`CheckDependencies` does not panic. It reports a descriptor it cannot check as
`Critical` and treats a negative duration as the default.

## Statuses

### Why does my custom check show `Critical`?

It most likely returned a `StatusResult` without setting `Status`. The zero
value is `NotSet`, and `NotSet` or any unknown number is reported as
`Critical` (503): the check fails closed instead of passing silently. The
message reads `check returned no status` or
`check returned invalid status <n>`, followed by your own message if you set
one. Set `Status` on every return path:

```go
func pingCheck(ctx context.Context) heartbeat.StatusResult {
    select {
    case <-ctx.Done():
        return heartbeat.StatusResult{
            Status:  heartbeat.StatusCritical,
            Message: "check cancelled",
        }
    default:
    }

    return heartbeat.StatusResult{
        Status:  heartbeat.StatusOK,
        Message: "ok",
    }
}
```

See [Unset and unknown statuses](Status-and-Response-Format#unset-and-unknown-statuses-fail-closed).
Fail-closed arrived in 1.2.0.

A check that panics also shows `Critical`, with the message
`panic in custom handler`. The panic value is written to the log through
`log/slog`; look there for the cause.

### Why is a service with no dependencies `OK`?

With no descriptors there is nothing that can fail, so the overall status is
`OK` and the response is a 200 with no `dependencies` key. Before 1.2.0 it was
`NotSet`. For how this is used in probes, see
[Kubernetes Probes](Kubernetes-Probes). See
[A service with no dependencies is `OK`](Status-and-Response-Format#a-service-with-no-dependencies-is-ok).

### Why does `Warning` return 200?

`Warning` means degraded but operational, so it returns 200. Only `Critical`
returns 503. If an instance
should be taken out of service, return `Critical` from the check. See
[Statuses](Status-and-Response-Format#statuses).

### Why does a slow dependency show `Warning`?

An HTTP check that succeeds (2xx) but takes longer than `SlowThreshold` is
reported `Warning` with a message like `slow response (3.4026s)`. The default
threshold is 3 seconds; set `SlowThreshold` on the descriptor to change it.
`SlowThreshold` applies to HTTP checks only. A 3xx that the client could not
follow is also a `Warning`. See [HTTP checks](Dependency-Checks#http-checks).

## Timeouts and cancellation

### Why did a check time out, and how do I set `Timeout`?

Each check is bounded by the descriptor's `Timeout`, which defaults to 10
seconds when unset or zero. A negative value panics at startup under
`Handler`. When the limit passes:

- an HTTP check is `Critical` with `HTTP request failed: timeout after <d>`;
- a custom check is `Critical` with `custom handler timeout after <d>`.

Raise `Timeout` for a dependency that is legitimately slow, or fix the
dependency. A custom check should pass its `ctx` to every blocking call so it
stops when the timeout expires; a deprecated `HandlerFunc` cannot be told to
stop and keeps running after the timeout is reported. See
[The descriptor](Dependency-Checks#the-descriptor) and
[Custom checks with `CheckFunc`](Dependency-Checks#custom-checks-with-checkfunc).

If you probe from Kubernetes, make the probe's `timeoutSeconds` larger than
your slowest `Timeout`. See
[Choosing `timeoutSeconds`](Kubernetes-Probes#choosing-timeoutseconds).

### Why is the response empty on a cancelled request?

When the caller disconnects or its context ends before the checks finish,
`Handler` returns 503 with no body. Nothing is written because nobody is
listening. The checks are not cancelled by this: concurrent requests share one
run, so the run continues to completion whether or not anyone is still
waiting, and each check is still
bounded by its own `Timeout`. See
[When the request is cancelled](Status-and-Response-Format#when-the-request-is-cancelled)
and [Architecture](Architecture#concurrent-requests-share-one-run).

## Response contents

### Why is `utc_date_time` missing after an upgrade?

You are probably still reading the old key, `utc_DateTime`. Version 2.0.0
renamed it to `utc_date_time`, and the Go field `UtcDateTime` to
`UTCDateTime`. The old key is not emitted. See
[Migrating from v1](Migrating-from-v1#3-the-timestamp-key-and-field-are-renamed).

### Why don't URL passwords appear in responses?

They are masked on purpose. The `resource` for an HTTP check shows the URL
with its password masked, `DependencyDescriptor.String` redacts `connection`.
Only the password is masked, so the username is kept. URL parse errors do not
contain any part of the `Connection` value (since 2.0.1). Hosts are not hidden,
either: the URL's host appears in `resource`, and a failed request's message
can name the host it contacted, for example `dial: lookup <host>: no such
host`. Do not put secrets in hostnames, and keep them out of messages from
your own checks, which are returned as written. See
[What the response keeps out](Status-and-Response-Format#what-the-response-keeps-out).

## Kubernetes

### Why not point the liveness probe at the health endpoint?

If liveness depends on your dependencies and one goes down, every pod fails
liveness at once and Kubernetes restarts all of them, though the pods were
healthy. Use the health endpoint for readiness, and a separate endpoint built
with no dependencies for liveness. See
[Liveness: do not depend on dependencies](Kubernetes-Probes#liveness-do-not-depend-on-dependencies).

## Still stuck?

Compare your setup with [Getting Started](Getting-Started) and the
[example application](https://github.com/twistingmercury/heartbeat/tree/main/example),
check the [API reference](https://pkg.go.dev/github.com/twistingmercury/heartbeat/v2),
or open an issue on the
[repository](https://github.com/twistingmercury/heartbeat/issues).
