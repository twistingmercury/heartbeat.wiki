# Contributing

Issues and pull requests are welcome in the
[GitHub repository](https://github.com/twistingmercury/heartbeat). This page
covers how to build and test the project and what runs on every pull request.
For how releases are cut, see [Releasing and Versioning](Releasing-and-Versioning).
For the code itself, see [Architecture](Architecture).

## Prerequisites

- **Docker with the Compose plugin.** This is all `make build` needs. The
  build runs in containers, so no host Go toolchain is required.
- **A Go toolchain, for host-side work.** See `go.mod`, `go.work`
  and `build/Dockerfile` for the Go versions the project uses.
- **The analysis tools, for `make analyze` and `make test`.** These run on the
  host and call `goimports`, `golangci-lint`, `govulncheck` and `gosec`, so
  those need to be on your `PATH`.

## Makefile targets

Run `make help` to list the targets. `make` with no target does the same.

| Target | What it runs |
| --- | --- |
| `make build` | `./build/build.sh`, the Docker-first build described below |
| `make analyze` | `go vet ./...`, a `goimports -l .` format check, `golangci-lint run`, `govulncheck ./...` and `gosec -quiet -exclude-dir=tests ./...`. It does not modify files |
| `make test` | `make analyze`, then `go clean -testcache`, `CGO_ENABLED=1 go test . -race -v -coverprofile=coverage.out` and `go tool cover -func=coverage.out` |

Note that `make test` runs only the root package (`go test .`). The root
README suggests `go test ./...` and `go test -race ./...` for quick runs. Those
are plain `go` commands, not Makefile targets.

## The Docker-first build

`make build` runs `build/build.sh`, which does two things in order.

1. **Build the image.** It builds `heartbeat-build:latest` from
   `build/Dockerfile`. While building, the Dockerfile runs these steps in
   order, and any failure stops the build: `go vet ./...`, the `goimports`
   check, `golangci-lint run`, `govulncheck ./...`, `gosec -quiet
   -exclude-dir=tests ./...`, `CGO_ENABLED=1 go test -race ./...` and
   `go build ./...`. So the quality gates and the race-detector unit tests run
   inside the image build.
2. **Run the e2e tests.** It runs `docker compose up --build
   --abort-on-container-exit --exit-code-from e2e_tests` against
   `tests/docker-compose.yaml`. The exit code of the `e2e_tests` container
   becomes the exit code of the build.

A cleanup trap in the script always runs `docker compose down --volumes
--remove-orphans`. Unless `IS_LOCAL` is set to something other than `0`, it
also removes the `heartbeat-build:latest`, `tests-e2e_tests:latest` and
`tests-testapi:latest` images and the `tests_e2e_network` network. `IS_LOCAL`
defaults to `0`. Setting it to `1` keeps the images, which saves rebuild time
between local runs.

The first run pulls several images and waits for Cassandra to start, which can
take several minutes (the README says the same).

## Continuous integration

The workflow is `.github/workflows/ci.yaml`. It runs on pushes to `main`, on
pull requests targeting `main`, and on manual dispatch. It has one job, "Build
and Test", on `ubuntu-latest`. The job checks out the code and runs
`./build/build.sh`, so CI runs the same path as `make build`.

Other details from the file:

- Permissions are limited to `contents: read`.
- A concurrency group keyed on the workflow and ref cancels in-progress runs
  when a newer run starts for the same ref.
- The checkout action is pinned to a full commit SHA, with the release tag in
  a trailing comment.

The same pinning idea applies to container images: the Dockerfiles and
`tests/docker-compose.yaml` pin images by `@sha256:` digest next to the tag. If
you add or change an action or image, pin it the same way.

## Dependabot

`.github/dependabot.yml` runs weekly updates and groups them as shown below:

| Ecosystem | Directories |
| --- | --- |
| `github-actions` | `/` |
| `docker` | `/build`, `/tests/testApi`, `/tests/e2e` |
| `docker-compose` | `/tests`, `/example` |
| `gomod` | `/`, `/example`, `/tests/testApi`, `/tests/e2e` |

Every ecosystem groups all of its updates into one pull request, except
`gomod`, which groups only minor and patch updates. Major `gomod` updates
arrive as separate pull requests.

The comment at the top of the file says Dependabot updates the pinned digest
and the tag beside it together.

## Unit tests

The unit tests live in the repository root. Most are in package
`heartbeat_test` and use local `httptest` servers, so they need no external
services. The suite was split by area in commit `2c467f4`.

| File | Area |
| --- | --- |
| `handler_test.go` | `Handler`: status codes, no-dependency case, fail-closed behavior, invalid descriptors, context cancellation, timeouts, panics, shared checks for concurrent requests, serving on `http.ServeMux`, and the `machine` and `name` fields |
| `check_dependencies_test.go` | `CheckDependencies`: handler invocation, precedence of `CheckFunc` over the handler, and a race test |
| `check_url_test.go` | HTTP checks: OK, warning and critical results, URL validation, 3xx and 4xx status codes, context cancellation, URL password redaction, transport errors that do not expose addresses, redirects and connection reuse |
| `custom_check_test.go` | Custom checks: `StatusHandlerFunc` timeouts and cancellation, panic values not being returned, `CheckFunc` cancellation on timeout, and recorded duration |
| `status_test.go` | String, parse and unmarshal behavior of `Status`, plus `String` on `DependencyDescriptor`, `StatusResult` and `DependencyType` |
| `helpers_test.go` | Shared test helpers (`testServer`, `serveHealth`, `waitForGoroutines`). It holds no tests |
| `exports_test.go` | Package `heartbeat` (internal). It exposes unexported functions such as `checkURL` and `runCheck` to the external test package |

## End-to-end tests

The e2e setup lives under `tests/`.

- `tests/docker-compose.yaml` defines four services on one bridge network:
  `cassandra`, `rabbitmq`, `testapi` and `e2e_tests`. Each of the first three
  has a health check. `cassandra` and `rabbitmq` have no `depends_on`, so they
  start in parallel. `testapi` waits until both are healthy, and `e2e_tests`
  waits until `testapi` is healthy (`depends_on` with `service_healthy`).
- `tests/testApi/` is the test API. It serves the library's handler at
  `/health` and checks Cassandra and RabbitMQ. It takes `CASSANDRA_HOST` and
  `RABBITMQ_HOST` from the environment.
- `tests/e2e/` holds `heartbeat_test.go` (package `e2e`), which treats the test
  API as a black box. `tests/e2e/Dockerfile` compiles it with `go test -c` and
  runs the binary in an Alpine image with `-test.v`. It reads the API address
  from `TESTAPI_URL`, which the compose file sets to `http://testapi:8080`.

The e2e tests cover the response shape and overall status, the HTTP, Cassandra
and RabbitMQ dependencies, method and path handling, response headers,
concurrent requests, and the timestamp and machine hostname fields.

## Go workspace

`go.work` joins four modules so they build together against the
local source:

| Module | Purpose |
| --- | --- |
| `.` | The library, `github.com/twistingmercury/heartbeat/v2` |
| `example` | The runnable example |
| `tests/testApi` | The e2e test API |
| `tests/e2e` | The e2e test suite |

The `example` module has its own README and compose file. The test API
registers the handler with Gin through `gin.WrapH`, which is the pattern the
[Router Integration](Router-Integration) page describes.
