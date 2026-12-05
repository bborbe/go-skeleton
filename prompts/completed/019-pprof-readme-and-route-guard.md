---
status: completed
summary: Corrected the README pprof port-forward claim and added a /readiness route test after the createRouter extraction
execution_id: go-skeleton-pprof-exec-019-pprof-readme-and-route-guard
dark-factory-version: v0.201.0
created: "2026-12-05T13:19:31Z"
queued: "2026-12-05T13:19:31Z"
started: "2026-12-05T13:19:58Z"
completed: "2026-12-05T13:24:51Z"
---

# Correct the pprof reachability note and guard the existing routes

<summary>
- The README stops claiming port-forward is refused; it now says a forwarded or proxied request arrives from loopback and passes the gate
- The README points at the bearer helper when that exposure is unacceptable
- A test asserts an existing route still answers after the router extraction, so a dropped route cannot pass CI
- The `kubectl exec` example stays, as the one path that reaches the endpoint from outside the pod
- No production behaviour changes
</summary>

<objective>
Two review findings on the skeleton's pprof change. The README states that `kubectl port-forward` is refused by the gate, which is backwards: a port-forward is dialled from inside the pod's network namespace, so the connection arrives from loopback and passes — the same caveat the library's own godoc records for any same-host proxy or sidecar. Shipping that sentence would teach every generated service the wrong model of its own gate. Separately, the router extraction moved nine routes into a new function with no test asserting any of them still exists, so the one real risk of the refactor is unguarded.
</objective>

<context>
Read these files before writing anything:
- `README.md` — the `## Standard Endpoints` table and the `/debug/pprof/` row added by the previous change.
- `main_test.go` — the router test added by the previous change.
- `main.go` — `createRouter`, where the nine existing routes and the pprof registration live.
- `docs/dod.md` — the Definition of Done this prompt is judged against.

For the correct wording, read the godoc on `RegisterPprofIfLoopbackRequest` in `$(go env GOMODCACHE)/github.com/bborbe/http@v1.29.0/http_pprof-gated.go` — it states the same-host proxy caveat this README row must match.
</context>

<requirements>
1. In `README.md`, rewrite the `/debug/pprof/` row so it does **not** claim `kubectl port-forward` is refused. Say instead that the gate reads the connection's remote address only and ignores forwarded headers, so a request forwarded by `kubectl port-forward`, a reverse proxy or a sidecar on the same host arrives from loopback and **passes** the gate — and that a service needing to expose profiling more widely should use `RegisterPprofWithAuth` instead. Keep the `kubectl exec … curl localhost:8080/debug/pprof/` example as the way to reach the endpoint from outside the pod.

2. In `main_test.go`, add one assertion that an existing route survived the `createRouter` extraction: build the production router, issue `GET /readiness` with `RemoteAddr` `127.0.0.1:1234`, and assert `200` with body `OK`. Keep the existing pprof loopback/reject assertions unchanged.

3. Run `make precommit` and confirm it passes; walk each numbered requirement against the change.
</requirements>

<constraints>
- Do NOT commit — dark-factory handles git.
- Do not change any production behaviour, route or handler.
- Existing tests must still pass unchanged.
- All paths are repo-relative; no absolute or home-relative paths.
- Do not add a `//nolint` without an explanation on the same line.
- Do not run `go mod vendor`.
</constraints>

<verification>
Run `make precommit` — must pass.
</verification>
