---
status: completed
summary: Registered request-gated pprof in the skeleton router, extracted createRouter, added loopback/reject tests, and documented the endpoint
execution_id: go-skeleton-pprof-exec-018-pprof-endpoint
dark-factory-version: v0.201.0
created: "2026-12-05T12:12:49Z"
queued: "2026-12-05T12:12:49Z"
started: "2026-12-05T12:13:22Z"
completed: "2026-12-05T12:16:51Z"
---

# Serve pprof from the skeleton by default

<summary>
- A service generated from this template serves the profiling endpoints with no extra code
- The endpoints are reachable from loopback and answer 404 to every other caller
- The template pins the library version that provides the gated registration
- The router construction moves into its own function so the wiring can be tested
- A test asserts the loopback 200 and the remote 404 against the production router
- Existing routes and behaviour are unchanged
- The README documents the new endpoint and how to reach it from inside a pod
</summary>

<objective>
Every service started from this template should be profilable out of the box. Today a new service has no profiling endpoint at all, so the first time it burns CPU the only option is a rebuild — which is exactly the situation that made the vault-api investigation stall. The library now ships a gated registration; this template should call it, so the default a new service inherits is safe and useful rather than absent.
</objective>

<context>
Read `README.md` for the project's conventions (this repo has no `CLAUDE.md`).

Read these files before writing anything:
- `main.go` — the router construction in `createHTTPServer`, around the admin routes and the `libhttp.NewServer` call at the end.
- `main_test.go` and `pkg/handler/healthz_test.go` — the existing test style to follow.
- `go.mod` — the `github.com/bborbe/http` pin.
- `docs/dod.md` — the Definition of Done this prompt is judged against.
- `CHANGELOG.md` — the existing entry style.

The helper to call is `libhttp.RegisterPprofIfLoopbackRequest(router *mux.Router) bool` in `github.com/bborbe/http` v1.29.0. Read its source once the dependency is bumped — `$(go env GOMODCACHE)/github.com/bborbe/http@v1.29.0/http_pprof-gated.go` — rather than relying on this description, and carry its documented caveat (a same-host proxy or sidecar defeats the gate) into the README line you write.
</context>

<requirements>
1. Bump `github.com/bborbe/http` to `v1.29.0` in `go.mod` (it is currently `v1.26.34`) and run `go mod tidy`.

2. Extract the router construction from `createHTTPServer` into its own function so the wiring is testable:
   ```go
   func createRouter(...) *mux.Router
   ```
   Move the `router := mux.NewRouter()` block and every `router.Path(...)` registration into it, and have `createHTTPServer` call it. Pass whatever the existing registrations already close over; change nothing about what they do. Behaviour must be identical.

3. Inside that router function, call `libhttp.RegisterPprofIfLoopbackRequest(router)` alongside the other admin routes. Use that form, not `RegisterPprofIfLoopback`: the listen address comes from the `LISTEN` env (`main.go:40`) and a deployed service binds `:8080`, so a bind-time gate would mount nothing.

4. Add a test in `main_test.go` (Ginkgo/Gomega, style per `pkg/handler/healthz_test.go`) that builds the router through the production path and asserts the gate both ways:
   - a `httptest.NewRequest` for `/debug/pprof/` with `RemoteAddr` set to `203.0.113.5:1234` answers `404`;
   - the same request with `RemoteAddr` set to `127.0.0.1:1234` answers `200`.
   Set `RemoteAddr` explicitly on both: `httptest.NewRequest` defaults it to `192.0.2.1:1234`, which is non-loopback, so an unset field silently exercises only the reject path.

5. Add a row for `/debug/pprof/` to the `## Standard Endpoints` table in `README.md`, stating the gate — loopback only, `404` to every other caller, forwarded headers ignored — and how to reach it from inside a pod (`kubectl exec … curl localhost:8080/debug/pprof/`), since `kubectl port-forward` arrives from the node address and is refused. Also note that a same-host reverse proxy or sidecar defeats the gate.

6. Add a `- feat:` bullet under the existing `## Unreleased` heading in `CHANGELOG.md`; do not add a second heading. Assert with `grep -c '^## Unreleased$' CHANGELOG.md` that the count is `1`.

7. Run `make precommit` and confirm it passes; walk each numbered requirement against the change.
</requirements>

<constraints>
- Do NOT commit — dark-factory handles git.
- Do not change any existing route, handler or behaviour.
- Existing tests must still pass unchanged.
- All paths are repo-relative; no absolute or home-relative paths.
- Do not add a `//nolint` without an explanation on the same line.
- Do not run `go mod vendor`.
</constraints>

<verification>
Run `make precommit` — must pass.
</verification>
