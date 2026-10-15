# Status and Response Format

This page describes what the health endpoint returns: the status values, how
the overall status is chosen, the HTTP code and the JSON body.

## Statuses

| Status | Meaning | Endpoint HTTP code |
| --- | --- | --- |
| `OK` | Healthy | 200 |
| `Warning` | Degraded but operational | 200 |
| `Critical` | Unhealthy | 503 |

`Warning` deliberately returns 200, so an orchestrator keeps routing traffic to
the instance. Return `Critical` from a check when the instance should be taken
out of service.

The response `Content-Type` is `application/json; charset=utf-8`.

## How the overall status is chosen

Statuses are ordered by severity, `OK` then `Warning` then `Critical`, and the
overall status is the most severe one among the dependencies. One `Critical`
dependency makes the whole response `Critical`, however many others are `OK`.
The endpoint code follows from the overall status: 200 for `OK` and `Warning`,
503 for anything else.

### A service with no dependencies is `OK`

If you pass no descriptors, there is nothing that can fail, so the response is
`OK` with a 200. The `dependencies` key is omitted from the body. If you expected
an empty configuration to be unhealthy, it will not be.

### Unset and unknown statuses fail closed

A check that returns the zero value, `StatusNotSet`, or any number outside the
three real statuses is reported as `Critical`. It does not pass. Heartbeat
replaces the status and rewrites the message so the cause is visible:

- `NotSet` becomes `check returned no status`.
- An unknown value becomes `check returned invalid status <n>`.
- Any message the check set is appended after a colon.

The usual cause is a `CheckFunc` with a code path that returns a
`StatusResult` without setting `Status`. Set it explicitly on every path.

## JSON body

The top level is the `heartbeat.Response` type. Each entry in `dependencies` is
a `heartbeat.StatusResult`.

### Response fields

| JSON key | Go field | Description |
| --- | --- | --- |
| `status` | `Status` | Overall status: `OK`, `Warning` or `Critical`. |
| `name` | `Name` | The service name passed to `Handler`. |
| `resource` | `Resource` | Also the service name passed to `Handler`. |
| `machine` | `Machine` | Hostname of the machine serving the request. Omitted when empty. |
| `utc_date_time` | `UTCDateTime` | When the request was received, in UTC. |
| `request_duration_ms` | `RequestDuration` | Time spent producing the response, in milliseconds. |
| `message` | `Message` | Omitted when empty. `Handler` does not set it. |
| `dependencies` | `Dependencies` | One result per descriptor, in declaration order. Omitted when there are none. |

### Dependency result fields

| JSON key | Go field | Description |
| --- | --- | --- |
| `status` | `Status` | This dependency's status. |
| `name` | `Name` | The descriptor's `Name`. Omitted when empty. |
| `resource` | `Resource` | The URL for HTTP checks, or what the check set. Falls back to the descriptor's `Name`. |
| `request_duration_ms` | `RequestDuration` | Time the check took, in milliseconds. |
| `http_status_code` | `StatusCode` | The dependency's HTTP status code. Whatever the check sets, `0` by default and for HTTP checks that got no response. |
| `message` | `Message` | Short explanation. Omitted when empty. |

### Example of a failing response

A `503` where the database check failed and the API answered slowly:

```json
{
  "status": "Critical",
  "name": "my-service",
  "resource": "my-service",
  "machine": "hostname",
  "utc_date_time": "2026-08-21T12:40:02Z",
  "request_duration_ms": 3412.8,
  "dependencies": [
    {
      "status": "Warning",
      "name": "Billing API",
      "resource": "https://billing.example.com/ping",
      "request_duration_ms": 3402.6,
      "http_status_code": 200,
      "message": "slow response (3.4026s)"
    },
    {
      "status": "Critical",
      "name": "Primary database",
      "resource": "Primary database",
      "request_duration_ms": 12.1,
      "http_status_code": 0,
      "message": "database ping failed"
    }
  ]
}
```

## What the response keeps out

- **URL passwords.** The `resource` for an HTTP check is the URL with the
  password masked. Only the password is masked, so the username is kept.
  URL parse errors, in the startup panic text and in a result `message`, are
  fixed strings that contain no part of the `Connection` value (since 2.0.1).
- **Panic values.** A check that panics is reported `Critical` with the message
  `panic in custom handler`. The value itself is logged with `log/slog`.

Hosts are not hidden. The `resource` for an HTTP check shows the URL's host,
and a failed request's `message` gives a short reason such as a timeout or the
failed operation, together with the underlying error text. That text can name
the host being contacted, for example `dial: lookup <host>: no such host`.
Don't put secrets in hostnames.

Messages you write in your own `CheckFunc` are returned as is. Keep secrets out
of them.

## When the request is cancelled

If the caller disconnects or its context ends before the checks finish,
`Handler` answers `503` with no body, and no JSON is written. The checks
themselves keep running to completion whether or not anyone is still waiting
on the run, each bounded by its own timeout.

Concurrent requests share one run of the checks, so a burst of probes calls
each dependency once rather than once per request. See
[Dependency Checks](Dependency-Checks) for how individual checks are chosen and
configured.
