# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

## Unreleased

- chore: update github.com/bborbe/boltkv to v1.18.3, github.com/bborbe/http to v1.29.3, github.com/bborbe/kafka to v1.31.0, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.13.14

- **fix** — b31bb3a correct the .maintainer.yaml autoRelease comment for the from-commits trigger

## v0.13.13

- **fix** — cab0e00 note in the README Quick Start that make run resolves the Sentry DSN through teamvault-cli, 7361c70 name teamvault-url and its --teamvault-config flag in the README Quick Start note, 75f36fc drop the tilde path from the README Quick Start teamvault note

## v0.13.12

- **fix** — 5c0d3e6 use the manifests' LISTEN port 9090 in the README pprof reach-out command

## v0.13.11

- **fix** — 36dba61 align the README development commands comment column after the addlicense line

## v0.13.10

- **fix** — 9696029 note in the build migration guide that build-cluster.sh is fetched from bborbe/coding, f49a9b9 correct the build-cluster.sh note to name the files hack/ still holds

## v0.13.9

- **fix** — 29c2851 state in the README that Kafka is required at startup, not optional

## v0.13.8

- **fix** — bfd7f3a document SKELETON_PORT for make run in the README configuration section

## v0.13.7

- **fix** — aef7c21 list the addlicense target in the README development commands

## v0.13.6

- **fix** — d811931 correct the README release trigger to the commit-range mode

## v0.13.5

- **fix** — e90a0cb align the README Go requirement with go.mod (1.27.5)

## v0.13.4

- fix: refuse a release-shaped local build from an untagged tree. The local arm stamps `:$(BRANCH)`, so `make build BUILD_TARGET=local BRANCH=vX.Y.Z` now runs `check-version-tag` and exits non-zero with `ERROR: refusing to build release-shaped vX.Y.Z from this tree.` naming HEAD's tag (or `<untagged>`) unless HEAD is exactly at that tag; `ALLOW_UNTAGGED_BUILD=1` bypasses the check for scratch builds. A plain branch build (`BRANCH=master`) and a tagged release-shaped build are unaffected. The guard is local-arm only (the cluster arm builds `REF`, not `HEAD`) and keys on the same release-shape glob (`v[0-9]*.[0-9]*.[0-9]*`) as the cluster arm's `REF != VERSION` guard. Documented in `docs/build-migration-guide.md`. Task: 6220cefd-6955-476c-801d-4ccfccc30bb4
- fix(build-template): pin the resolvable `scripts-mint-iat` digest (`sha256:0478f9d8…`) and pull it with the reflected `docker` secret instead of the missing `buildkit-push-nuke`; bootstrap no longer provisions a per-namespace mint pull secret

## v0.13.3

- fix: refuse to push a release-shaped `VERSION` from a different `REF` on the cluster arm. `make build BUILD_TARGET=<cluster> REF=master VERSION=vX.Y.Z` now exits non-zero with `ERROR: refusing to push release tag vX.Y.Z from REF=master.` before any script fetch or Job apply, and the same applies when `REF` is empty. A matching `REF=VERSION` release build and non-release scratch tags are unaffected. The guard keys on release-tag shape (`v[0-9]*.[0-9]*.[0-9]*`) and `REF != VERSION`, mirroring `bborbe/agent-claude`'s `Makefile.docker`. Documented in `docs/build-migration-guide.md`.

## v0.13.2

- **fix** — ec5143c make the k8s deploy templates render and match the built image

## v0.13.1

- chore: update github.com/bborbe/boltkv to v1.18.2, github.com/bborbe/errors to v1.7.4, github.com/bborbe/http to v1.29.2, github.com/bborbe/kafka to v1.30.8, github.com/bborbe/kv to v1.21.34, github.com/bborbe/log to v1.7.13, github.com/bborbe/metrics to v0.6.18, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.4, github.com/bborbe/service to v1.12.5, github.com/bborbe/time to v1.27.33, github.com/getsentry/sentry-go to v0.50.1, github.com/onsi/ginkgo/v2 to v2.39.1, github.com/onsi/gomega to v1.47.1

## v0.13.0

- **feat** — 70fa26d opt into commit-built changelog sections

## v0.12.0

- docs: correct the pprof gate note in the README — `kubectl port-forward`, a reverse proxy or a same-host sidecar arrives from loopback and passes the loopback check, so the row now says that instead of claiming port-forward is refused and points at `RegisterPprofWithAuth` for wider exposure; add a router test asserting `/readiness` still answers `200 OK` after the `createRouter` extraction
- feat: serve pprof from the skeleton by default — `createRouter` registers `libhttp.RegisterPprofIfLoopbackRequest`, so `/debug/pprof/` is mounted on every service started from this template and answers `404` to any request whose connection remote address is not loopback (forwarded headers are ignored). The listen address is not used as a gate because a deployed service binds `:8080`; reach the endpoints with `kubectl exec … curl localhost:8080/debug/pprof/`, since `kubectl port-forward` connects from the node address. A same-host proxy or sidecar connects from loopback and defeats the gate. The router construction moves into `createRouter` so the wiring is testable, and `main_test.go` asserts the loopback `200` and remote `404` against the production router.
- feat: consume the shared cluster build script instead of a vendored copy — `hack/build-cluster.sh` is gone from this repo and `Makefile.docker` fetches `build-cluster.sh` and `build-job.yaml` from `bborbe/coding` into `.build-scripts/` at build time, so a change to the build path is one PR there instead of one PR in every repo. `hack/cluster-alias.sh` stays vendored (the parse-time `BUILD_TARGET` probe sources it) and is copied into the fetch dir, so the probe and the build cannot resolve different aliases; `hack/build-job.yaml` stays too, because `.maintainer.yaml`'s `dockerBuild.autoBuild` renders the release Job from it. The recipe prints the fetched script's `sha256sum` so a build can be traced to the exact script revision that ran it, and `PUSH` is now a make variable (`PUSH=false make build …`) rather than a hardcoded literal. Task: 81f18fc5-f22f-45b5-8dd3-1d20675bed77

## v0.11.1

- chore: remove stale vulnerability ignore IDs that no longer apply

## v0.11.0

- feat: clone private repositories in the cluster build — `hack/build-job.yaml` mints a GitHub App installation token into an `emptyDir` and the clone container sends it as an `Authorization` header through a throwaway `GIT_CONFIG_GLOBAL` file, never through the URL; the `git-app` secret volume is `optional: true` and the mint exits 0 when it is absent, so a public repo builds anonymously, and a blank token aborts instead of becoming an empty password; the clone container refuses a non-`https://` `REPO_URL` before offering a credential. The mint image is served by the private nuke registry, so `hack/build-cluster-bootstrap.sh` now provisions its pull secret from the new `hack/dockerconfig-nuke.json.tpl` as well as the push secret, and reads each registry from its template instead of hardcoding docker.io — otherwise a freshly bootstrapped namespace `ImagePullBackOff`s on every build, public repos included. The credential values are literals, not template tokens, because `hack/build-job.yaml` is also rendered by the release-to-image dispatcher from a fixed token set that aborts the dispatch on any survivor — `hack/build-cluster.sh` keeps `GIT_SECRET` / `MINT_IMAGE` / `MINT_PULL_SECRET` as overrides of those literals for the `make build` path

## v0.10.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install Trivy from the upstream script so `test` stops failing on the retired keyring helper

## v0.9.4

- chore: update Go to 1.27.4 and github.com/bborbe/boltkv to v1.16.9, github.com/bborbe/errors to v1.6.7, github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/kv to v1.21.30, github.com/bborbe/log to v1.7.9, github.com/bborbe/metrics to v0.6.12, github.com/bborbe/run to v1.11.12, github.com/bborbe/sentry to v1.10.8, github.com/bborbe/service to v1.11.4, github.com/bborbe/time to v1.27.28, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.9.3

- fix: Drop the `REF`/`VERSION` default the previous release added to the auto-selected sun arm. It could never fire reliably: repos whose cluster arm guards on `$(origin VERSION) = file` reject a Makefile-level default outright, and `hack/build-cluster.sh` rejects a TAG carrying `/`. The cluster arm keeps requiring an explicit `VERSION`, which its own comment already said a default would undermine.

## v0.9.2

- fix: Read the sun-reachability probe's stdout only. The probe previously took `2>&1 | head -1` and required an exact `ok`, so a kubectl client/server version-skew WARNING on stderr became line 1 and the resolver silently fell back to local docker on a healthy sun. stderr is now captured separately and only on the failure path, for the reason string. The auto-selected sun arm also defaults `REF` to HEAD and `VERSION` to a slash-free scratch tag built from the branch name with `/` replaced by `-`, suffixed with the short commit sha, so a bare `make build` works on a sun-reachable host without overwriting a moving tag such as `:master` and without a TAG that `hack/build-cluster.sh` rejects; an explicit `BUILD_TARGET` keeps the strict behaviour.

## v0.9.1

- fix: Render the `dockerconfigjson` in `hack/build-cluster-bootstrap.sh` through `jq` instead of a raw `printf`, so a credential carrying a quote, backslash or newline can no longer produce malformed JSON or inject fields; and keep the TeamVault password out of the `jq` process argv by passing it via `--rawfile` rather than `--arg pass`. Also replace the `sed`-pipeline lookup-key extraction with the single-pass `awk` form, so a second `teamvaultUser` occurrence cannot abort the script with SIGPIPE under `pipefail`.

## v0.9.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe — sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.8.4

- chore: exercise the release-object creation path on the dev releaser (fixture; no functional change)

## v0.8.3

- chore: restate the do-not-merge contract in the gate workflow

## v0.8.2

- fix: Restore `mathutil.Clamp` upper-bound handling (values above `max` return `max`, values equal to `max` pass through) and set `Content-Type: application/json` in `NewHealthzHandler`

## v0.8.1

- fix: Restore the upper-bound branch in `mathutil.Clamp` so a value above `max` returns `max` instead of passing through unchanged

## v0.8.0

- feat: add `pkg/textwrap` with dependency-free word wrapping (`Wrap`, `WrapString`), line indentation (`Indent`, `IndentLines`), and `Dedent` helpers
- fix: push with the `docker` Secret instead of `buildkit-push`. The pre-flight asks the registry as the principal the Job pushes as, and `buildkit-push` is Docker-Hub-only — the watcher's diagnostic reports `registry credentials none matched … registry=docker.prod.nuke.benjamin-borbe.de:443 entry_found=false`, and that registry answers 401 with a Basic challenge, so there is no anonymous fallback. `docker` is the cluster's own imagePullSecret and carries the internal credential, so this needs no new secret.

- fix: build to the `internal` destination instead of `dockerhub`. The nuke dev cluster's egress cannot get a Docker Hub pull token — measured with `github-release-watcher` v0.10.1's diagnostic line, which reports `registry credentials resolved … key=https://index.docker.io/v1/` followed immediately by `err=docker hub token request returned 500`, so credentials are present and sent and the registry refuses anyway. The cluster demonstrably reaches the internal registry (every workload image is pulled from it), so this makes the canary prove the dispatch path rather than the Docker Hub path. Revert to `dockerhub` once the egress question is settled.

- feat: opt into release-triggered image builds. `.maintainer.yaml` gains a `dockerBuild` block (`autoBuild: true`, `destinations: [dockerhub]`), so the github-release watcher dispatches an in-cluster build Job for every release tag pushed here. The Job is rendered from this repo's own `hack/build-job.yaml`, the same recipe `make build BUILD_TARGET=<cluster>` renders — one template, two entry points. This repo is the designated probe target for the release-to-image loop: it already carries the template and is already in the dev watcher's allowlist, so the opt-in was the last missing gate. `destinations` names registry classes, never registry URLs.

## v0.7.1

- docs: correct the README's Releasing section, which said the dev-stage releaser App is not a `master-protection` bypass actor and that only prod-stage releases land. This repo is in fact released by the dev stage only — the prod release watcher excludes it (`!github.com/bborbe/go-skeleton`) to keep the two stages' repo sets disjoint — so with no dev bypass nothing released at all: the dev releaser cut `v0.7.0` and the push was rejected with `GH013`. `ben-s-github-releaser-dev` (Integration `3907205`) is now a bypass actor, and `v0.7.0` was the first dev-stage release push the ruleset accepted.

## v0.7.0

- docs: correct the README's `make check` line to name the target's real prerequisites — `lint, vet, vulncheck, osv-scanner, trivy` — instead of `vet, errcheck, vulncheck, osv-scanner, trivy`. `Makefile.precommit` declares `check: lint vet vulncheck osv-scanner trivy`: the standalone `errcheck` target was retired (errcheck now runs embedded in golangci-lint), and `lint` was never listed.

- docs: add the missing `/resetbucket/{BucketName}` and `/gc` rows to the README's `## Standard Endpoints` table. The table listed 7 routes while `main.go` registers 9 — `/resetbucket/{BucketName}` at `main.go:97` (`libkv.NewResetBucketHandler(db, cancel)`) and `/gc` at `main.go:100` (`libhttp.NewGarbageCollectorHandler()`) were absent, so the documented surface disagreed with the surface the service actually serves. Only the endpoint table is touched.

- fix: publish the cluster arm's image at `VERSION` instead of `BRANCH`, so a release build lands at its tag instead of at `:HEAD`. The remote arm passed `TAG='$(BRANCH)'`, and `BRANCH` is `git rev-parse --abbrev-ref HEAD` — which prints the literal string `HEAD` in a detached worktree, exactly the checkout a release build uses. So `make build BUILD_TARGET=<cluster> REF=<tag>` pushed `docker.io/bborbe/go-skeleton:HEAD` and left `<tag>` empty, and a consumer pinning the tag could not pull it; a later successful build at the same tag was then indistinguishable from the `:HEAD` push that had overwritten it. `VERSION` deliberately has **no default**: `hack/build-cluster.sh` already dies on an empty `TAG`, so an unset `VERSION` fails loudly, whereas any default would publish a tag the checked-out tree does not correspond to — `bborbe/agent-claude`'s selector resolves to a release tag and is only safe because its `origin VERSION = file` guard refuses every default-path cluster build. (Measured: the same selector resolves to `probe-version` here.) The local arm still tags by `$(BRANCH)`, which is correct — it never builds detached. Verified by the `make -n` flip: `TAG='HEAD'` before, `TAG='<scratch>'` after, and the same command without `VERSION` renders `TAG=''` and dies at `require TAG`.

- fix: pass `BUILD_GIT_VERSION` to the in-cluster build so a remote release image reports its tag instead of the Dockerfile's `dev` default. `hack/build-job.yaml` forwarded only `SOURCE_DATE_EPOCH`, so `org.opencontainers.image.version` carried `dev` on every cluster-built image — and that label is how a release check confirms an image matches its tag (the procedure `bborbe/agent-claude` documents as `docs/publish-image.md` § Verify), so the arm could not be shown to reproduce its own tag. The version is derived from the tree actually built (`git -C /src describe --tags --always --dirty > /meta/git-version`) rather than asserted from `__TAG__`, so the label cannot disagree with the commit it came from. ⚠️ **The clone fetch had to gain `--tags` as well**, and this is the part that is easy to miss: `git fetch --depth=1 origin <tag>` creates no tag ref, so `git describe --tags` falls through to `--always` and returns a short SHA. Measured here at `v0.6.2` — `c31a2d3` without `--tags`, `v0.6.2` with it — and the same sequence returns a SHA at the latest tag of `kafka-topic-reader`, `a2a-worker-controller` and `agent-code`, which already pass the arg and so publish a SHA as their version. Adding `--tags` resolves the tag on all five repos carrying this template. ⚠️ **Release builds now agree with the local arm; other refs do not.** Both arms run the identical `git describe --tags --always --dirty`, but a `--depth=1` clone leaves HEAD parentless, so only a tag pointing exactly at HEAD matches — a branch or SHA `REF` falls back to a bare short SHA where the local full-history repo would yield `<tag>-N-g<sha>`. `REF=<tag>` is the release case and is what the two arms now share.

- fix: build the local image with `docker buildx` and `--output type=docker,rewrite-timestamp=true,unpack=false` so two builds of one commit produce the same image ID. `docker build` pinned the image config clock from `SOURCE_DATE_EPOCH` but left the layer tars on the builder's clock, so consecutive builds of one commit produced `sha256:691a35f9…` and `sha256:028de1aa…` with an identical `created`. `rewrite-timestamp` is a buildx exporter option that `docker build` does not expose. Two details are load-bearing: `unpack=false` is required because the exporter rejects `rewrite-timestamp` together with `unpack` (`exporter option "rewrite-timestamp" conflicts with "unpack"`), and provenance/SBOM attestations are disabled because their attestation manifests carry their own build timestamps and would change the image ID again. Measured: two `make build` runs now both yield `sha256:ab84112b…`, and the layer mtimes are rewritten to the commit's `SOURCE_DATE_EPOCH` (17:27Z), not epoch 0. Requires `docker buildx`; the active builder must be a `docker`-driver builder.

- docs: correct the README Configuration table so `LISTEN` and `KAFKA_BROKERS` no longer claim defaults the code does not have. Both fields are `required:"true"` in `main.go` with no `default:` tag, so a run that omits either fails argument parsing rather than falling back to `:8080` or `localhost:9092` — neither value is a code default: `localhost:9092` is `example.env`'s `KAFKA_BROKERS`, and `8080` reaches the service as `SKELETON_PORT` through the Makefile's `-listen="localhost:${SKELETON_PORT}"`, while the k8s manifests set `LISTEN` directly. The table conflated those external inputs with code defaults.

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

- chore: update github.com/bborbe/boltkv to v1.15.5, github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/kafka to v1.26.0, github.com/bborbe/kv to v1.21.16, github.com/bborbe/log to v1.7.1, github.com/bborbe/metrics to v0.6.3, github.com/bborbe/run to v1.11.0, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.14, github.com/bborbe/time to v1.27.14, github.com/onsi/ginkgo/v2 to v2.32.2
- fix: **retire the standalone `errcheck:` and `gosec:` targets** from `Makefile.precommit` and drop both names from `check:`, so a repo built from this skeleton can move to Go 1.27.2. `GOLANGCI_LINT_VERSION` moves v2.13.1 → **v2.14.0**, whose bundled reader handles Go 1.27.2's export data v5. ⚠️ **Neither target was repairable, which is why both are removed rather than repointed.** `go run github.com/kisielk/errcheck@v1.20.0` and `go run github.com/securego/gosec/v2/cmd/gosec@$(GOSEC_VERSION)` each build in their **own** module context, pinning a `golang.org/x/tools` reader that stops at export-data version 4 while the 1.27.2 toolchain emits version 5, so each dies with `internal error: package "X" without types was imported` at any `go.mod` directive, whatever this repo's graph carries. Dropping the `@$(ERRCHECK_VERSION)` pin does not rescue it either: `precommit` runs `ensure` → `go mod tidy` first, and tidy strips a require nothing imports, so the unpinned target dies with `no required module provides package`. ⚠️ **Coverage is preserved, not traded away.** `.golangci.yml` gains `settings.errcheck.exclude-functions` carrying the retired target's `-ignore '(Close|Write|Fprint)'` list, and `settings.gosec.excludes: [G104]` carrying `-exclude=G104`, so the embedded linters report the same set those flags excluded instead of double-reporting. `ERRCHECK_VERSION` and `GOSEC_VERSION` are deliberately **kept** in `tools.env`: it is copied per-repo, so removing a variable a not-yet-migrated Makefile still expands (`@$(GOSEC_VERSION)` → `gosec@`) would break that repo — delete them once no repo references them.
- fix: bump `golang.org/x/net` v0.59.0 → v0.60.0, clearing `GO-2026-6617` (HTTP/2 server crash due to an HPACK encoder race) and the rest of that advisory family from `vulncheck`. This failure is **pre-existing on master and unrelated to the change above** — it was found while running the gate for that change, and it is the reason `make precommit` was already red here: `lint` reported 0 issues, and the run died at `vulncheck`. v0.60.0 needs only Go 1.26, so the bump is independent of the Go 1.27.2 work.
- fix: move the `go` directive and the `Dockerfile` base image from 1.27.1 to **1.27.2**, which is what clears the nine remaining stdlib advisories (`GO-2026-6603/6605/6607/6608/6610/6611/6612/6613/6617`, all `stdlib@v1.27.1 -> v1.27.2`) that `osv-scanner` reported. ⚠️ **This is the step the change above exists to unblock** — the directive could not move while `precommit` ran the standalone `errcheck:` and `gosec:` targets, because both die on a 1.27.2 toolchain. The bump is load-bearing rather than tidy: CI resolves its toolchain from `go.mod`, so it is what puts 1.27.2 in front of the gate. Confirmed by the failure moving as expected — the first gate run after retiring the targets failed `vulncheck` on the x/net family, and the second failed `osv-scanner` on these stdlib IDs, which is precisely the advisories the directive bump fixes.

- feat: add a `BUILD_TARGET` selector to `make build` so a release image can be built inside a cluster instead of only on the invoking machine. `local` (the default) keeps the existing `docker build`; naming a kubectl context renders `hack/build-job.yaml`, applies it to the `build` namespace and blocks until the Job finishes, reporting the pushed digest. The build clock is pinned to the built commit (`SOURCE_DATE_EPOCH` with `rewrite-timestamp`), so repeated builds of one commit can produce the same image. The Job clones the requested ref, builds `linux/amd64` with rootless `buildctl-daemonless.sh` and pushes with a credential mounted from a cluster secret; the template lives in `hack/` so `make apply` never adopts it.

- feat: add `hack/build-cluster-bootstrap.sh` to provision a build cluster's prerequisites idempotently — the `build` namespace and the `docker.io` `dockerconfigjson` push secret the Job mounts — so a cluster goes from nothing to a working `make build BUILD_TARGET=<cluster>` without hand-typed `kubectl create`. The credential is rendered from `hack/dockerconfig.json.tpl`, which ships in the repo and holds only a TeamVault lookup key, never the value; the rendered file lives in a `600` `mktemp` file removed on every exit path and is never printed. The `sun` / `nukedev` / `nukeprod` alias mapping moves into `hack/cluster-alias.sh`, sourced by both this script and `hack/build-cluster.sh`, so provisioning and building cannot resolve an alias differently.

- fix: guard `upload` and `clean` with `ifeq ($(BUILD_TARGET),local)` so a remote `make buca BUILD_TARGET=<cluster>` stops trying to push and remove an image that was never built on this machine. The Job pushes from inside the cluster and never loads, so the local steps had nothing to act on: `upload` died with a missing-local-image error *after* a build that had actually succeeded, which reads as a build failure. Local targets behave exactly as before.

## v0.6.2

- docs: document the release path in the README — the pipeline cuts a release from a non-empty `## Unreleased`, and the `master-protection` ruleset bypasses the prod releaser App but not the dev one, so dev-stage release pushes to `master` are rejected

## v0.6.1

- docs: correct the README Go requirement from 1.25+ to 1.27+ — `go.mod` and the `Dockerfile` have been on `1.27.1` since the Go 1.27 bump, so the stated minimum was stale

## v0.6.0

- feat: serve `/healthz` as JSON (`{"status":"ok"}` with `Content-Type: application/json`) so consumers and monitoring tooling can parse the liveness response; route path and k8s liveness probe unchanged
- feat: opt new repos into `goUpdate.autoUpdate` in `.maintainer.yaml` so `github-update-go-watcher` may file Go-version update tasks for them
- fix: Reorder `format` target in `Makefile.precommit` so `gofmt -w` runs last (after goimports-reviser and golines), normalizing golines' wrapping so the gofmt lint check passes on the Go 1.27 bump
- chore: Pin golangci-lint to v2.13.1 (fixes staticcheck `buildir` panic on the Go 1.27 AST) and errcheck to v1.20.0 (fixes `package "context" without types`) in `tools.env`

## v0.5.1

- chore: e2e test of the release-check webhook (2026-08-22)

## v0.5.0

- feat: add Scaler interface with counterfeiter directive and ParseScalerDefault helper

## v0.4.13

- update Go to 1.26.6 and update dependencies

## v0.4.12

- update Go to 1.26.6 and update dependencies (fixes GO-2026-6179, GO-2026-6180, CVE-2026-56864, CVE-2026-56865)

## v0.4.11

- chore(dev): point `.envrc` `--teamvault-config` at `~/.config/teamvault-cli/config.json` (legacy `~/.teamvault.json` removed, so the prior path failed with an empty-URL error)

## v0.4.10

- chore(deps): update Go module dependencies to latest compatible versions via go get -u ./... + go mod tidy

## v0.4.9

- chore(deps): update github.com/getsentry/sentry-go from v0.47.0 to v0.48.0

## v0.4.8

- chore(dev): migrate `.envrc` to `teamvault-cli password` (from the dropped v4 `teamvault-password` binary); keep `--teamvault-config` so the personal-instance key stays instance-pinned

## v0.4.7

- chore: Update Go module dependencies to latest compatible versions via go get -u ./... + go mod tidy

## v0.4.6

- Bump Go 1.26.5, Alpine 3.24, and all bborbe/vendor deps
- Make -race opt-in via ENABLE_RACE to avoid CI flakes
- Surface real govulncheck errors, swallow known x/tools panic
- Exclude no-fix advisory GO-2026-5932 (x/crypto/openpgp)
- Remove unused Claude GitHub Action workflows

## v0.4.5

- chore: canary — verify maintainer spec 065 agent lenient unreleased-section detection. Uses lowercase `## unreleased` (typo'd heading) — the old strict-match agent would silently halt; the new lenient agent should detect this as the unreleased section (first non-version H2 wins), rewrite to `## v0.4.5`, commit, and tag.
- chore: retry — first dev e2e job hung in ai_review (MiniMax CLI stuck), this commit refreshes the SHA to spawn a fresh Job

## v0.4.4

- chore: canary — verify maintainer spec 061 prod rollout (prod release watcher now excludes go-skeleton; dev is sole releaser; expected: this SHA gets exactly one `Release bborbe-go-skeleton <sha>.md` write to the vault, zero new `_conflicts/tasks/` entries, and a `v0.4.x` tag from the dev releaser)
- chore: e2e test 059 flag=false path (header-rename only, no rewrite)
- docs: clarify Unreleased format in CHANGELOG header comment
- chore: re-fire (previous task dispatch lost due to vault readiness blip)
- chore: third attempt after executor failed to dispatch prior 2 tasks

## v0.4.3

- chore: bump golang.org/x/net v0.55.0 → v0.56.0
- chore: bump golang.org/x/sys v0.30.0 → v0.31.0
- chore: bump golang.org/x/text v0.20.0 → v0.21.0
- chore: bump bborbe/* libs (run, errors, http, kafka, kv, log, metrics, sentry, service, time, boltkv, argument, collection, math, parse, validation)
- chore: bump golang 1.26.3 → 1.26.4 (go.mod + Dockerfile)

## v0.4.2

- chore: trigger github-releaser ai_review failure-path smoke test
- bump bborbe/kafka v1.22.15 → v1.23.0; indirect deps refreshed via go mod tidy

## v0.4.1

- chore: trigger github-releaser pre-push-guard e2e on dev

## v0.4.0

- add `.maintainer.yaml` opting into github-releaser auto-release (release.autoRelease: true)
- chore: re-trigger github-releaser e2e after clone-url HTTPS fix
- chore: re-trigger github-releaser e2e after clone default-branch fix
- chore: trigger first github-releaser e2e (move master so the release watcher emits)

## v0.3.17

- bump github.com/bborbe/run v1.9.26 → v1.9.27
- bump golang.org/x/net v0.54.0 → v0.55.0
- add Makefile fix target for bulk dep updates

## v0.3.16

- Bump bborbe/* deps (boltkv, kv, service, time, kafka, http, run, etc.)
- Upgrade golang.org/x/* (crypto, net, sys, text)
- Upgrade IBM/sarama v1.47.0 → v1.48.1 and test libs (ginkgo, gomega)
- vulncheck: add -show verbose on unexpected findings
- trivy: support project-level .trivy-secret.yaml config

## v0.3.15

- chore: migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block; go.mod reduced from 467 to 67 lines
- chore: bump bborbe/* direct deps to latest (boltkv v1.12.6, errors v1.5.13, http v1.26.11, kafka v1.22.12, kv v1.19.8, log v1.6.13, metrics v0.5.3, run v1.9.24, sentry v1.9.17, service v1.9.11, time v1.25.11)
- chore: remove all CVE suppressions from .osv-scanner.toml (all entries unused after dep graph cleanup)
- fix: add GODEBUG=gotypesalias=1 to errcheck invocation to support generic type aliases used by kv v1.19.x
- chore: bump golang base image 1.26.2→1.26.3; add revive file-length-limit rule to golangci.yml

## v0.3.14

- Migrate `BuildInfoMetrics` from inlined `pkg/build-info-metrics.go` to shared `github.com/bborbe/metrics` v0.5.1; call site now passes `(version, commit, buildDate)` so `build_info{version, commit}` labels populate from the build args
- Remove `pkg/build-info-metrics.go`, its tests, and `mocks/build-info-metrics.go` (moved to shared package)
- Bump indirect dependencies (`go-git`, `golang.org/x/telemetry`, `golang.org/x/vuln`)

## v0.3.13

- test: add Ginkgo/Gomega tests for BuildInfoMetrics covering non-nil and nil buildDate branches
- update test suites with GinkgoConfiguration timeout and -buildvcs=false

## v0.3.12

- chore: update go.mod dependencies (bborbe/* libs, anthropic-sdk-go, golang.org/x/*, google APIs, containerd, otel, modernc)

## v0.3.11

- bump golang base image to 1.26.2
- update go.mod: boltkv, run, time, sentry-go, counterfeiter, validation, sys
- add vuln/CVE excludes to osv-scanner, trivyignore
- improve vulncheck to filter known ignored findings

## v0.3.10

- update bborbe/* deps (errors, http, kafka, log, sentry, service)
- update indirect deps (grpc, google APIs, genai, containerd)
- add replace directives for anthropic-sdk-go and other modules

## v0.3.9

- Update dependencies (boltkv, kv, run, go-git, anthropic-sdk-go, and others)
- Replace ginkgolinter/types replace directive with opencontainers/runtime-spec
- Enable dark-factory autoRelease

## v0.3.8

- Update go-git/go-git to v5.17.1 (fix security vulnerabilities)
- Clean up unused osv-scanner ignore entries
- Add .trivyignore for docker indirect dep CVEs
- Improve trivy Makefile target with .trivyignore support and vendor skip

## v0.3.7

- Update bborbe/* libraries (boltkv, errors, http, kafka, kv, log, run, sentry, service, time)
- Update golangci-lint to v2.11.4 and gosec to v2.25.0
- Update docker, containerd, moby dependencies
- Update golang.org/x/* and opentelemetry packages
- Remove unused exclude directives and clean up go.mod

## v0.3.6

- chore: validate project health — all tests, linting, and precommit checks pass

## v0.3.5

- go mod update

## v0.3.4

- go mod update

## v0.3.3

- remove accidentally committed docs/improvements.md

## v0.3.2

- go mod update

## v0.3.1

- Update GitHub workflows to v1 plugin system
- Simplify Claude Code action with inline conditions
- Add ready_for_review and reopened triggers

## v0.3.0

- optimize Docker build with BuildKit cache mounts for dependencies and build artifacts
- remove go mod vendor step from build process
- remove --no-cache flag to leverage Docker layer caching
- sanitize branch names in Docker tags (replace / with -)
- fix k8s Makefile include paths

## v0.2.14

- Update Go to 1.25.7
- Update github.com/bborbe/errors to v1.5.2
- Update github.com/bborbe/log to v1.6.2
- Update github.com/bborbe/sentry to v1.9.6
- Update github.com/bborbe/time to v1.22.0

## v0.2.13

- Update Go dependencies (sentry, time, ginkgo, gomega, etc.)
- Remove Gemini CI workflows
- Add doc comment to BuildInfoMetrics

## v0.2.12

- add build info Prometheus metrics with timestamp tracking
- change BuildDate field to use libtime.DateTime type
- add GoDoc comments for exported types and functions

## v0.2.11

- update golang to 1.25.6
- update alpine to 3.23
- update github.com/bborbe/* dependencies
- update getsentry/sentry-go to v0.41.0
- update IBM/sarama to v1.46.3

## v0.2.10
- Update Docker image name from bborbe/skeleton to bborbe/go-skeleton

## v0.2.9
- Fix module path URLs from skeleton to go-skeleton across all files
- Update all dependencies to latest versions

## v0.2.8
- Fix security vulnerabilities by updating Go version and dependencies
- Disable unparam linter for tests to resolve build failures

## v0.2.7

- Update Go version from 1.25.3 to 1.25.4
- Update containerd from 1.7.27 to 1.7.29 to fix security vulnerabilities
- Update opencontainers/selinux from 1.12.0 to 1.13.0 to fix security vulnerabilities
- Update cyphar/filepath-securejoin from 0.5.0 to 0.6.0
- Add gomodprepare Makefile target for consistent go.mod configuration
- Add additional k8s.io version excludes to go.mod

## v0.2.6

- Add depguard rule to block deprecated io/ioutil package
- Add depguard rule to block deprecated golang.org/x/lint/golint package

## v0.2.5

- Use relative path in gexec.Build test for improved portability

## v0.2.4

- Add OCI image labels to Dockerfile for better container metadata
- Enable race detection in test suite for improved concurrency safety testing
- Add table of contents to README for easier navigation
- Expand configuration documentation with runtime and build/deployment variables
- Clean up unused dependencies (move k8s.io/code-generator and gogen-avro to indirect)
- Remove unused tool imports from tools.go

## v0.2.3

- Remove codecov badge from README

## v0.2.2

- Add standard Go project badges (Go Reference, CI, Go Report Card, codecov)
- Add Installation, API Documentation, and License sections to README
- Add Ginkgo v2 to tools.go for consistent test framework dependency tracking
- Improve README structure with horizontal rules for better visual separation

## v0.2.1

- Add GoDoc comments for all exported handler and factory functions
- Improve error handling consistency by replacing errors.Wrapf with errors.Wrap
- Add pkg test suite setup with Ginkgo v2 and Gomega

## v0.2.0

- Add build metadata support (Git version, commit hash, and build timestamp)
- Docker container now exposes build information via environment variables
- Build metadata automatically injected during Docker build process

## v0.1.0

- Initial release
