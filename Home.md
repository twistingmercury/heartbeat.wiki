# Heartbeat

Heartbeat is a Go package that exposes a health endpoint as a standard
`http.Handler`. It checks HTTP services and application-defined dependencies,
then returns one aggregate health response suitable for Kubernetes readiness
and liveness probes. Because it is a plain `http.Handler`, it works with
`net/http`, Gin, chi, Echo or any other router.

This wiki is written for **v2.0.1**.

- [Repository and README](https://github.com/twistingmercury/heartbeat)
- [API reference on
  pkg.go.dev](https://pkg.go.dev/github.com/twistingmercury/heartbeat/v2)

## Using heartbeat

- [Getting Started](Getting-Started): install the package and serve your first
  health endpoint.
- [Dependency Checks](Dependency-Checks): describe HTTP and custom dependencies,
  timeouts and `CheckFunc`.
- [Status and Response Format](Status-and-Response-Format): status values,
  aggregation, HTTP codes and the JSON shape.
- [Kubernetes Probes](Kubernetes-Probes): readiness and liveness recipes with
  manifests.
- [Router Integration](Router-Integration): mount the handler in `net/http`,
  Gin, chi and Echo.

## Design and internals

- [Architecture](Architecture): how checks run, concurrency and timeouts, and
  why the API looks the way it does.

## Contributing

- [Contributing](Contributing): development setup, the Docker-first build, CI,
  and unit and E2E tests.
- [Releasing and Versioning](Releasing-and-Versioning): versioning policy, the
  changelog and tagging a release.

## Upgrading and help

- [Migrating from v1](Migrating-from-v1): what changed in v2 and how to upgrade.
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting): common questions and
  failure modes.
