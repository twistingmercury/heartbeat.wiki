# Kubernetes Probes

The heartbeat endpoint answers `200` while the service is `OK` or `Warning`
and `503` when it is `Critical`. That maps cleanly onto a Kubernetes readiness
probe. It does not map onto a liveness probe the same way, and getting that
wrong can turn a dependency outage into a restart storm.

## Readiness: use the health endpoint

A readiness probe decides whether a pod receives traffic. When the endpoint
returns `503`, the pod is removed from the Service's endpoints until it
recovers, and nothing is restarted. That is the right response to a failed
dependency.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-service
  template:
    metadata:
      labels:
        app: my-service
    spec:
      containers:
        - name: my-service
          image: registry.example.com/my-service:1.0.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
```

Kubernetes treats any status from 200 to 399 as success, so a `Warning`
(degraded but operational) keeps the pod in rotation. Only `Critical` takes it
out. Return `Critical` from a check when you want that to happen. See
[Status and Response Format](Status-and-Response-Format).

### Choosing `timeoutSeconds`

Set `timeoutSeconds` larger than the slowest dependency `Timeout` you
configured. Heartbeat waits for every check, and a check that hangs is only
cut off at its own `Timeout` (10 seconds when you leave it unset). If the probe
gives up first, the kubelet records a failure and never sees the `Critical`
response that explains it. In the Go sample below the dependencies use 2-second
timeouts, so 5 seconds leaves room for the slowest check plus the response.

Set the dependency `Timeout` values explicitly. If you rely on the 10-second
default, the probe timeout has to be larger than that, which makes failures
slow to detect. See [Dependency Checks](Dependency-Checks).

## Liveness: do not depend on dependencies

**A liveness probe should not depend on downstream dependencies.** A failed
liveness probe makes the kubelet restart the container. If liveness points at
an endpoint that checks your database and the database goes down, every pod
fails liveness at once and Kubernetes restarts all of them. The pods were
healthy; restarting them does not bring the database back.

Use a separate endpoint that checks only that the process can answer
requests. A handler built with no dependencies does exactly that, because a
service with nothing to check reports `OK`:

```go
package main

import (
    "log"
    "net/http"
    "time"

    "github.com/twistingmercury/heartbeat/v2"
)

func main() {
    dependencies := []heartbeat.DependencyDescriptor{
        {
            Name:       "Go website",
            Type:       "HTTP",
            Connection: "https://go.dev/",
            Timeout:    2 * time.Second,
        },
    }

    // Readiness reports on dependencies, so a failure removes the pod from
    // rotation without restarting it.
    ready := heartbeat.Handler("my-service", dependencies...)

    // Liveness has no dependencies, so it reports OK for as long as the process
    // can serve requests. A dependency outage must not restart healthy pods.
    live := heartbeat.Handler("my-service")

    mux := http.NewServeMux()
    mux.Handle("GET /health", ready)
    mux.Handle("GET /livez", live)
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

The path `/livez` is only a convention; use any path your service does not
already use. Then point each probe at its own endpoint:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: http
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
livenessProbe:
  httpGet:
    path: /livez
    port: http
  periodSeconds: 10
  timeoutSeconds: 1
  failureThreshold: 3
```

The dependency-free handler has no checks to wait for, so a short
`timeoutSeconds` is enough.

If you would rather not serve a second endpoint, you can omit the liveness
probe. Without one, the kubelet restarts the container only if the process exits.

## Probe bursts do not multiply dependency calls

Concurrent requests to a handler share one run of the checks. If several
probes, from the kubelet, a load balancer and your own monitoring, arrive while
a run is in progress, each dependency is called once for all of them. The
sharing applies per handler, so `ready` and `live` above are independent, and
it only covers requests that overlap. Probes spread across the `periodSeconds`
interval still each trigger a run.

Because the run is shared, a client that disconnects does not cancel it. The
disconnected request gets a `503` with no body, while the checks finish for the
requests still waiting, each bounded by its own `Timeout`.

## Next steps

- [Router Integration](Router-Integration): mount the handlers in Gin, chi or
  Echo.
- [Dependency Checks](Dependency-Checks): set a `Timeout` on every dependency.
