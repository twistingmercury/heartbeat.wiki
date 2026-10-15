# Migrating from v1

Version 2.0.0 makes three breaking changes, all small. This page covers
them, what stays the same, and the behavior changes in the 1.2 line that
matter if you are coming from 1.0 or 1.1. Each item names the
[CHANGELOG](https://github.com/twistingmercury/heartbeat/blob/main/CHANGELOG.md)
version that introduced it. The README has a shorter
[upgrade summary](https://github.com/twistingmercury/heartbeat#upgrading-from-v1).

## Breaking changes in 2.0.0

### 1. The module path

The module path is now `github.com/twistingmercury/heartbeat/v2`. Go requires
a new import path for a new major version, so change every import and
update your `go.mod`:

```go
import "github.com/twistingmercury/heartbeat/v2"
```

The package name is still `heartbeat`, so call sites do not change.

### 2. `Handler` returns an `http.Handler`

`Handler` used to return a `gin.HandlerFunc`. It now returns a standard
`http.Handler`, and the library no longer depends on Gin. Status codes and
`Content-Type` are unchanged. Gin users wrap the handler with `gin.WrapH`.

Before, on v1:

```go
router.GET("/health", heartbeat.Handler("my-service", dependencies...))
```

After, on v2:

```go
router.GET("/health", gin.WrapH(heartbeat.Handler("my-service", dependencies...)))
```

Your own `go.mod` must now require Gin itself if you use it, because it no
longer arrives through heartbeat. Other routers need no wrapper; see
[Router Integration](Router-Integration) for `net/http`, chi and Echo. The
2.0.0 entry also notes that dropping Gin removes about 30 indirect modules
from consumers' builds.

### 3. The timestamp key and field are renamed

| | v1 (old name) | v2 |
| --- | --- | --- |
| JSON key | `utc_DateTime` | `utc_date_time` |
| Go field on `Response` | `UtcDateTime` | `UTCDateTime` |

The new key matches the other snake_case keys. Anything that reads the old
key, such as a monitoring query, a dashboard, or a struct you decode the
response into, now finds nothing. Update it to the new key. The old key is
not emitted alongside the new one, and the names differ by more than case, so a decoder
that tags a field `utc_DateTime` will leave it at its zero value. See
[Status and Response Format](Status-and-Response-Format) for the full body.

## Fixed in 2.0.1

Version 2.0.1 is a security fix with no API change. Parse errors for
dependency URLs no longer echo any part of the URL. Before, they could expose
a password fragment or a username in the startup panic text and in a result
`message`. The messages are now fixed strings (`invalid URL`,
`unsupported URL scheme (only http/https allowed)` and
`invalid URL: missing host`). If you are on 2.0.0 or earlier, upgrading to
2.0.1 or later gets the fix. Only the URL password is masked in `resource` and
`connection`, and a failed request's text can still name the host.

## What did not change

The 2.0.0 entry lists status codes and `Content-Type` as unchanged, and
the README states that the other response keys and the descriptor fields are
unchanged too:

- `OK` and `Warning` return 200, `Critical` returns 503. See
  [Status and Response Format](Status-and-Response-Format).
- Every other JSON key keeps its name.
- `DependencyDescriptor` keeps its fields (`Name`, `Type`, `Connection`,
  `HandlerFunc`, `Timeout`). `CheckFunc` and `SlowThreshold` are new in
  1.2.0. See
  [Dependency Checks](Dependency-Checks).

## Coming from 1.0 or 1.1: behavior changes in 1.2.0

If you are on 1.0.x or 1.1.x, version 1.2.0 changed behavior without a major
bump, and you meet those changes together with the 2.0.0 ones. Check each
against your service.

| Change in 1.2.0 | What it means for you | Details |
| --- | --- | --- |
| Fail closed | A custom check that returns `NotSet` or an unknown status is now reported `Critical` (503). Before, it could slip through. Set `Status` on every code path. | [Unset and unknown statuses](Status-and-Response-Format#unset-and-unknown-statuses-fail-closed) |
| No dependencies is `OK` | A service with no dependencies reports `OK` instead of `NotSet`. See [Kubernetes Probes](Kubernetes-Probes) for how this is used. | [No dependencies](Status-and-Response-Format#a-service-with-no-dependencies-is-ok) |
| Panic at startup | `Handler` panics when a descriptor cannot be checked: no check and no `Connection`, an invalid or non-HTTP URL, or a negative duration. A config that previously ran as a permanent `Critical` now stops the service at startup. This is by design. | [Descriptors that panic](Dependency-Checks#descriptors-that-panic-at-startup) |
| Shared runs | Concurrent requests share one run of the checks, so a burst of probes calls each dependency once. | [Architecture](Architecture#concurrent-requests-share-one-run) |
| Cancelled request | A request cancelled by the client returns 503 with no body instead of waiting for the checks. | [When the request is cancelled](Status-and-Response-Format#when-the-request-is-cancelled) |
| `HandlerFunc` deprecated | `StatusHandlerFunc` and `DependencyDescriptor.HandlerFunc` still work but are deprecated. Move to `CheckFunc`, which receives a context that is cancelled at the timeout. | [Why `HandlerFunc` is deprecated](Dependency-Checks#why-handlerfunc-is-deprecated) |

The 1.2.0 entry also lists these changes:

- **`CheckFunc` and `SlowThreshold` are new.** `CheckFunc` is the
  context-aware custom check. `SlowThreshold` tunes when a successful HTTP
  check becomes `Warning`.
- **Redaction.** HTTP results mask URL passwords in `resource`, and
  `DependencyDescriptor.String` redacts `connection`. Panic values from custom
  checks are logged instead of returned. Transport errors no longer echo
  internal addresses, but a failed request's message can still name the host
  it contacted.
- **Cancellation message.** Cancellation of a custom check is reported as
  cancellation, not as a timeout.
- **`request_duration_ms` for custom checks.** Custom checks now report it.
  A check that leaves it at zero gets the measured time.
- **`CheckDependencies`.** It is exported and documented as of 1.2.0, so on 1.2.0
  and later you can call it.
  See [Building your own response](Dependency-Checks#building-your-own-response).

Versions 1.1.1 and 1.1.2 changed only build tooling and dependency
versions, so they add nothing you need to act on. Version 1.0.1 changed how releases are published. The
1.1.0 entry also bumped Gin to 1.12.0 within v1, which no longer applies
on v2.

## Upgrade checklist

1. Change the import path to `github.com/twistingmercury/heartbeat/v2` and
   update `go.mod`.
2. If you use Gin, wrap the handler with `gin.WrapH`.
3. Search for `utc_DateTime` and `UtcDateTime` in code, queries and dashboards,
   and rename them to `utc_date_time` and `UTCDateTime`.
4. If you came from 1.0 or 1.1, review the 1.2.0 table above, then replace
   `HandlerFunc` with `CheckFunc`.
5. Start the service once. A panic from `Handler` names the offending
   descriptor by its zero-based index and `Name`.

If something still looks wrong after upgrading, see
[FAQ and Troubleshooting](FAQ-and-Troubleshooting).
