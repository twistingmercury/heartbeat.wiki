# Router Integration

`heartbeat.Handler` returns a standard `http.Handler`, so any router that can
mount one can serve the health endpoint. Heartbeat imports no web framework.
This page shows the mounting call for `net/http`, Gin, chi and Echo. The
dependency checks themselves are the same everywhere; see
[Dependency Checks](Dependency-Checks).

Two rules hold for every router:

- Register the handler for `GET` only. `Handler` does not look at the request
  method, so without a method restriction every verb returns the health report.
- Build the handler once at startup and reuse it. `Handler` validates the
  descriptors when you call it and panics on a bad one, which is the point:
  the mistake shows up when the service starts. Reusing one handler is also what
  lets concurrent requests share a single run of the checks.

## net/http

Go 1.22 and later accept the method in the pattern.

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

    h := heartbeat.Handler("my-service", dependencies...)

    mux := http.NewServeMux()
    mux.Handle("GET /health", h)
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

## Gin

Wrap the handler with `gin.WrapH`. This is how the repository's
[example application](https://github.com/twistingmercury/heartbeat/blob/main/example/main.go)
and its end-to-end test API serve it.

```go
package main

import (
    "log"
    "time"

    "github.com/gin-gonic/gin"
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

    h := heartbeat.Handler("my-service", dependencies...)

    router := gin.Default()
    router.GET("/health", gin.WrapH(h))
    if err := router.Run(":8080"); err != nil {
        log.Fatal(err)
    }
}
```

Gin's middleware, such as logging, recovery and auth, runs before the handler
as usual. If you add an auth middleware to the whole router, probes from the
kubelet will hit it too, so register the health route outside that group or
exempt it.

## chi

chi accepts any `http.Handler`, so `Method` mounts it directly.

```go
package main

import (
    "log"
    "net/http"
    "time"

    "github.com/go-chi/chi/v5"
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

    h := heartbeat.Handler("my-service", dependencies...)

    r := chi.NewRouter()
    r.Method(http.MethodGet, "/health", h)
    log.Fatal(http.ListenAndServe(":8080", r))
}
```

## Echo

Echo adapts a standard handler with `echo.WrapHandler`.

```go
package main

import (
    "log"
    "time"

    "github.com/labstack/echo/v4"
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

    h := heartbeat.Handler("my-service", dependencies...)

    e := echo.New()
    e.GET("/health", echo.WrapHandler(h))
    log.Fatal(e.Start(":8080"))
}
```

## What is tested

This repository exercises heartbeat with `net/http` and Gin. The chi and Echo
snippets follow those routers' documented APIs for mounting a standard
`http.Handler`; this repository does not depend on chi or Echo and does not
test against them. If a router's API changes, check its own documentation.

## Next steps

- [Kubernetes Probes](Kubernetes-Probes): point readiness and liveness probes at
  the endpoint.
- [Status and Response Format](Status-and-Response-Format): what the endpoint
  returns.
