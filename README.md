# Go Microservice Skeleton

[![Go Reference](https://pkg.go.dev/badge/github.com/bborbe/go-skeleton.svg)](https://pkg.go.dev/github.com/bborbe/go-skeleton)
[![CI](https://github.com/bborbe/go-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/bborbe/go-skeleton/actions/workflows/ci.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/bborbe/go-skeleton)](https://goreportcard.com/report/github.com/bborbe/go-skeleton)

**A template/skeleton project for creating new Go microservices.** This project demonstrates patterns and integration of common technologies, serving as a copy-paste starting point for new services rather than a complete production implementation.

---

## Table of Contents

* [Requirements](#requirements)
* [Technologies Demonstrated](#technologies-demonstrated)
* [Installation](#installation)
* [Quick Start](#quick-start)
* [Standard Endpoints](#standard-endpoints)
* [Development Commands](#development-commands)
* [Configuration](#configuration)
* [Deployment](#deployment)
  * [Kubernetes](#kubernetes)
  * [Docker](#docker)
* [Architecture](#architecture)
* [API Documentation](#api-documentation)
* [Testing](#testing)
* [Usage as Template](#usage-as-template)
* [License](#license)

---

## Requirements

- **Go 1.27+** (tested with Go 1.27.5 or later, matching `go.mod`)
- **Docker** (for containerized builds)
- **Make** (for development commands)
- **Kafka** (required — `KAFKA_BROKERS` is a required setting and the service connects to the brokers at startup; `example.env` carries the local broker address)

---

## Technologies Demonstrated

- **Go**: Modern Go service with proper project structure
- **Docker**: Containerization with multi-stage builds
- **Kubernetes**: Complete deployment manifests (Deployment/StatefulSet options)
- **Kafka**: Message broker integration with producers/consumers
- **BoltDB**: Local embedded database for persistent storage
- **HTTP Services**: RESTful API with standard endpoints
- **Monitoring**: Prometheus metrics and Sentry error tracking
- **Security**: Comprehensive vulnerability scanning and license management

---

## Installation

As a template project, you typically copy this repository rather than installing it as a dependency. However, if you need to reference it:

```bash
go get github.com/bborbe/go-skeleton
```

## Quick Start

```bash
# Install dependencies
make deps

# Run the service locally
make run

# Run full development workflow
make precommit
```

`make run` resolves the Sentry DSN through `teamvault-url` (installed by `make deps`), which reads the teamvault config file named by the `--teamvault-config` flag in `Makefile:10`, and looks up the `SENTRY_DSN_KEY` key name from `example.env` (replace the `changeme` placeholder before the first run).

## Standard Endpoints

| Endpoint | Description |
|----------|-------------|
| `/healthz` | Health check |
| `/readiness` | Readiness check |
| `/metrics` | Prometheus metrics |
| `/resetdb` | Database reset |
| `/resetbucket/{BucketName}` | Reset a single database bucket |
| `/setloglevel/{level}` | Dynamic log level adjustment |
| `/gc` | Run garbage collection |
| `/testloglevel` | Test logging at all levels |
| `/sentryalert` | Test Sentry integration |
| `/debug/pprof/` | Go profiling endpoints (CPU, heap, goroutine, trace). The gate reads only the connection's remote address and ignores forwarded headers (`X-Forwarded-For`/`X-Real-IP`), so a request forwarded by `kubectl port-forward`, a reverse proxy or a sidecar on the same host arrives from loopback and **passes** the gate; every other caller gets `404`. Reach it from outside the pod with `kubectl exec <pod> -- curl -s localhost:9090/debug/pprof/` — the `k8s/` manifests set `LISTEN=:9090`, while `make run` uses `SKELETON_PORT=8080`. A service that needs to expose profiling more widely should use `RegisterPprofWithAuth` instead. |

## Development Commands

```bash
make ensure     # Dependency management (go mod tidy, verify)
make format     # Code formatting (gofmt, goimports-reviser, golines)
make generate   # Code generation
make test       # Run tests with coverage
make check      # Security and quality checks (lint, vet, vulncheck, osv-scanner, trivy)
make addlicense # Add the BSD license header to every Go file (runs in precommit)
make precommit  # Complete development workflow
```

## Configuration

Configuration is managed through environment variables. See `example.env` for development defaults.

### Runtime Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `KAFKA_BROKERS` | Kafka broker addresses | (required) |
| `LISTEN` | HTTP server listen address | (required) |
| `SENTRY_DSN` | Sentry error tracking DSN | (required for production) |
| `SENTRY_PROXY` | Sentry proxy URL | (optional) |
| `DATADIR` | Database storage directory | (required) |
| `BATCH_SIZE` | Kafka batch consume size | `1` |

`make run` reads `SKELETON_PORT` from `example.env` and passes it as `-listen=localhost:${SKELETON_PORT}`; it is a Makefile convenience, not a service environment variable.

### Build/Deployment Configuration

| Variable | Description |
|----------|-------------|
| `DOCKER_REGISTRY` | Docker registry for image publishing |
| `IMAGE` | Docker image name |
| `CLUSTER_CONTEXT` | Kubernetes cluster context |
| `NAMESPACE` | Kubernetes namespace the manifests deploy to |
| `BRANCH` | Image tag; derived from the git branch in `Makefile.variables`, exported without a value in `example.env` |
| `LOGLEVEL` | glog verbosity passed as `-v` |
| `SENTRY_DSN_KEY` | TeamVault key of the Sentry DSN (replace the placeholder) |
| `SENTRY_PROXY_URL` | Sentry proxy URL (optional, empty by default) |
| `RANDOM` | Pod annotation that forces a rollout on every apply; generated by bash |
| `BUILD_GIT_VERSION` | Build version (auto-set in CI/Docker) |
| `BUILD_GIT_COMMIT` | Build commit hash (auto-set in CI/Docker) |
| `BUILD_DATE` | Build timestamp (auto-set in CI/Docker) |

## Deployment

### Kubernetes

The `k8s/` directory contains complete Kubernetes manifests:

- Choose between Deployment (`skeleton-deploy.yaml`) or StatefulSet (`skeleton-sts.yaml`)
- Service, Ingress, Secret, and User configurations included
- **To activate**: Change replicas from 0 → 1
- **For Deployment**: Delete StatefulSet manifest if using Deployment

### Docker

Multi-stage Docker build included. See `Dockerfile` and `Makefile.docker`.

`make build BUILD_TARGET=sun` builds in the `sun` cluster. A **private** repository also needs the `git-app` secret (a GitHub App's `APP_ID`, `INSTALLATION_ID` and `PEM_KEY`) in the `build` namespace; it is provisioned out of band, and its absence is a supported state — the Job mounts the secret optionally and falls back to an anonymous clone, so a public repository builds with no App credential at all. The mint-token init container's image is pulled with the cluster's reflected `docker` imagePullSecret (present in every namespace); `hack/build-cluster-bootstrap.sh` provisions the namespace and the push secret (`buildkit-push`), so a freshly bootstrapped namespace builds a public repo with no further setup. See `docs/build-migration-guide.md` § Private repositories.

### Releasing

Releases are cut by the `github-releaser` pipeline from the releasable commits since the last tag. This repo declares `changelog: from-commits` in `.maintainer.yaml`, so the release watcher compares the last tag with `master` and emits a release task when the range holds a non-merge `feat`, `fix`, `perf` or `revert` commit without a `Changelog: skip` trailer. The agent builds the `## vX.Y.Z` section of `CHANGELOG.md` from those commit subjects, commits, tags, and pushes directly to `master` — so a releasable commit is the trigger, and PRs here do not touch `CHANGELOG.md`.

This repo is released by the **dev**-stage pipeline only. It is the dev pipeline's canary, so the prod release watcher excludes it (`!github.com/bborbe/go-skeleton`) and the dev watcher's allowlist names it alone — the two stages watch disjoint repo sets so their task IDs cannot collide.

`master` is covered by the `master-protection` ruleset, which requires a pull request and passing status checks. Three actors bypass it: the repository-admin role, the **prod**-stage releaser App (`ben-s-github-releaser`, Integration `3907226`) and the **dev**-stage releaser App (`ben-s-github-releaser-dev`, Integration `3907205`). The dev App is the one that has to be there: without it the dev releaser cuts the tag but the push is rejected (`GH013 … Changes must be made through a pull request`), and since prod never scans this repo, nothing releases at all.

## Architecture

Standard Go microservice architecture:

- `main.go` - Application entry point with dependency injection
- `pkg/factory/` - Factory functions for handler creation
- `pkg/handler/` - HTTP handlers for various endpoints
- Uses proven libraries for service framework, HTTP handling, Kafka, database, and monitoring

## API Documentation

For complete API documentation of the handlers and packages, visit [pkg.go.dev](https://pkg.go.dev/github.com/bborbe/go-skeleton).

---

## Testing

Uses Ginkgo BDD framework with Gomega matchers. Run tests with `make test` or `ginkgo run ./...`.

Example tests are included to demonstrate testing patterns - copy and adapt these when building your service.

## Usage as Template

1. Copy this repository as a starting point for your new service
2. Update service name throughout (replace "skeleton")
3. Modify handlers and add your business logic
4. Update configuration in `example.env` and K8s manifests
5. Implement your specific Kafka consumers/producers and database schema

---

## License

BSD-style license. See [LICENSE](LICENSE) file for details.

<!-- scratch: pr-reviewer same-SHA replay/control fixture, safe to revert -->
