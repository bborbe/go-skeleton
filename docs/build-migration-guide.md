# Moving `make build` off the Mac

How to take a `bborbe` repo that builds its container image on the invoking machine and move that build into a cluster. Written against `go-skeleton`, which carries the reference implementation in `hack/` and `Makefile.docker`.

`build-cluster.sh` is not vendored in this repo: `Makefile.docker` fetches it (and `build-job.yaml`) from `bborbe/coding` into `.build-scripts/` at build time and calls `.build-scripts/build-cluster.sh`, so the `hack/build-cluster.sh` invocation in the `build` target snippet below shows the earlier vendored form. `hack/` still holds `build-cluster-bootstrap.sh`, `build-job.yaml`, `cluster-alias.sh` and the two `dockerconfig*.json.tpl` templates.

The build does not change shape: same Dockerfile, same build args, same tag. Only the machine running BuildKit changes. The executor is a `buildctl-daemonless.sh` Job, which mounts the push credential inside the pod — so the registry credential never sits on the Mac. (A buildx builder with the kubernetes driver would forward the client's registry auth and keep the credential where this change exists to remove it.)

## Prerequisites

| You need | Why | Check |
|---|---|---|
| `kubectl` and a kubeconfig for the target cluster | the build is a Job in that cluster | `kubectl config get-contexts` |
| `crane` | read the pushed digest back without pulling | `crane version` |
| `teamvault-cli` | resolves the credential lookup key | `command -v teamvault-cli` |
| A teamvault-cli login for the account that can read the key | the CLI reads it from the macOS Keychain | `teamvault-cli search docker --limit 5` |
| A docker.io credential for the pushing account | the Job pushes on your behalf | — |
| The `build` namespace and push secret | see below | `kubectl -n build get secret` |

The cluster must be able to pull the source repo at the ref being built, and reach the registry it pushes to.

## Bootstrap the cluster

One command, idempotent, run once per cluster:

```
hack/build-cluster-bootstrap.sh sun
```

It creates the `build` namespace and the `kubernetes.io/dockerconfigjson` secret named by `BUILD_PUSH_SECRET` (default `buildkit-push`). Running it twice exits 0 and changes nothing.

It creates **no Job**. Jobs are per-build, rendered from `hack/build-job.yaml` by `hack/build-cluster.sh`, which refuses to run when one already exists:

```
build-cluster: job build/build-proof already exists; delete it with: kubectl --context default -n build delete job build-proof
```

The Job name is `build-` plus the tag, lowercased and DNS-sanitised (`hack/build-cluster.sh`), so it is per-branch, not per-repo.

That message is not an error in provisioning — it means a previous build's Job is still there. Delete it and re-run.

The credential comes from `hack/dockerconfig.json.tpl`, which names the TeamVault lookup key, not a value. The script reads that key with `teamvault-cli`, writes the rendered JSON to a `600` temp file, uses it for one `kubectl create secret --dry-run`, and removes it. Never print it, never commit it.

Use `teamvault-cli`, not `teamvault-config-parser`. The parser takes its password from the config file, which carries only `url` and `user`, so it authenticates unprivileged and gets `403` on this item. The CLI reads the login from the macOS Keychain.

### The `git-app` secret is provisioned out of band

A **private** repository needs a second, unrelated secret: `git-app`, holding a GitHub App's `APP_ID`, `INSTALLATION_ID` and `PEM_KEY`. `hack/build-cluster-bootstrap.sh` neither creates it nor requires it — it is provisioned out of band for the build cluster. That is deliberate, because its absence is a supported state: the Job mounts the secret with `optional: true` and falls back to an **anonymous** clone when it is missing, which is how every public repository builds. See § Private repositories below.

The `mint-token` init container's image is served by the private nuke registry, and the kubelet has to pull it before any container runs. It is pulled with the cluster's reflected `docker` imagePullSecret — present in every namespace and carrying the nuke-registry credential — so bootstrap provisions no separate mint pull secret; a per-namespace `buildkit-push-nuke` exists only on sun and not in the build namespaces of nukedev or nukeprod.

## Change the repo

### 1. The `Makefile.docker` diff

`BUILD_TARGET` already selects the path in `go-skeleton`:

```make
BUILD_TARGET ?= local
BUILD_NAMESPACE ?= build
BUILD_TIMEOUT ?= 3600
BUILD_REPO_URL ?= https://github.com/$(SERVICE).git
BUILD_DOCKERFILE ?= Dockerfile
BUILD_PUSH_SECRET ?= buildkit-push

build:
ifeq ($(BUILD_TARGET),local)
	docker buildx build --platform=linux/amd64 --provenance=false --sbom=false \
	  ... -t $(DOCKER_REGISTRY)/$(SERVICE):$(BRANCH) \
	  --output type=docker,rewrite-timestamp=true,unpack=false .
else
	BUILD_TARGET='$(BUILD_TARGET)' NAMESPACE='$(BUILD_NAMESPACE)' \
	REPO_URL='$(BUILD_REPO_URL)' REF='$(REF)' TAG='$(VERSION)' \
	DOCKERFILE='$(BUILD_DOCKERFILE)' IMAGE='$(DOCKER_REGISTRY)/$(SERVICE)' \
	PUSH='true' PUSH_SECRET='$(BUILD_PUSH_SECRET)' TIMEOUT='$(BUILD_TIMEOUT)' \
	hack/build-cluster.sh
endif
```

`REF` is what gets cloned. Set it explicitly for a release build — a Job that clones the default branch while claiming to build a tag produces an image that matches no release and cannot be reproduced later. A release-shaped `VERSION` requires `REF=$(VERSION)`; the build refuses otherwise.

`VERSION` is the image tag, and it has **no default**. The cluster arm publishes at `$(VERSION)` rather than `$(BRANCH)` because `git rev-parse --abbrev-ref HEAD` prints the literal string `HEAD` in a detached worktree — which is what a release build uses — so a `$(BRANCH)`-derived tag published every release as `:HEAD` and left the release tag itself empty. `hack/build-cluster.sh` already dies on an empty `TAG`, so an unset `VERSION` is a loud failure rather than a silent mis-tag; any default would instead publish a tag the checked-out tree does not correspond to. The local arm still tags by `$(BRANCH)`, so the `$(BRANCH)` occurrences further down are correct as written.

**The local arm carries two requirements that are not obvious, and both fail quietly.** `--output type=docker,rewrite-timestamp=true,unpack=false`: the exporter **rejects** `rewrite-timestamp` together with `unpack`, so `unpack=false` is not an optimisation. And `--provenance=false --sbom=false`: the attestation manifests carry their own build timestamps, so they change the image ID even when the manifest and config match — leave them on and repeated builds of one commit still differ. Use `docker buildx build` rather than `docker build`, which pins the image config clock but not the layer tars.

**A release-shaped local build must come from its own tag.** The local arm stamps `:$(BRANCH)`, so a `BRANCH` matching the release-shape glob `v[0-9]*.[0-9]*.[0-9]*` — the same glob the cluster arm's `VERSION` guard keys on — is refused unless `HEAD`'s exact tag (`git describe --tags --exact-match HEAD`) is that value: `make build BUILD_TARGET=local BRANCH=vX.Y.Z` prints `ERROR: refusing to build release-shaped vX.Y.Z from this tree.`, names HEAD's tag (or `<untagged>`), and exits non-zero. `ALLOW_UNTAGGED_BUILD=1` is the deliberate escape hatch for a scratch build: `ALLOW_UNTAGGED_BUILD=1 make build BUILD_TARGET=local BRANCH=v0.0.0-scratch` prints `ALLOW_UNTAGGED_BUILD set — skipping version/tag check` and proceeds. The guard is local-arm only, because the cluster arm builds `REF`, not `HEAD`, and has its own `REF != VERSION` guard above.

The `build` target alone is not enough. `upload` and `clean` must also become no-ops for remote targets, because the Job already pushed and no local image exists:

```make
upload:
ifeq ($(BUILD_TARGET),local)
	docker push $(DOCKER_REGISTRY)/$(SERVICE):$(BRANCH)
endif

clean:
ifeq ($(BUILD_TARGET),local)
	docker rmi $(DOCKER_REGISTRY)/$(SERVICE):$(BRANCH) || true
	docker builder prune --max-used-space 21474836480 -f || true
endif
```

Without the `upload` guard, `make buca BUILD_TARGET=sun` fails at the end of an otherwise successful build with `An image does not exist locally with the tag` — the build worked, the push step is looking in the wrong place.

### 2. The variables

| Variable | Default | What it does |
|---|---|---|
| `BUILD_TARGET` | `local` | `local` keeps the Docker daemon; anything else names a cluster |
| `BUILD_PUSH_SECRET` | `buildkit-push` | name of the `dockerconfigjson` secret the Job mounts |
| `BUILD_NAMESPACE` | `build` | namespace the Job runs in |
| `BUILD_REPO_URL` | `https://github.com/$(SERVICE).git` | what the init container clones |
| `BUILD_TIMEOUT` | `3600` | seconds before the runner gives up |
| `REF` | — | the ref to clone; **set this for a release build** |
| `VERSION` | — | the image tag on the cluster arm; **required — no default**, see § 1 |
| `ALLOW_UNTAGGED_BUILD` | — | non-empty bypasses the local arm's release-tag check (`check-version-tag`) for a scratch build, see § 1 |
| `GIT_SECRET` | `git-app` | overrides the template's literal secret name; **absent = anonymous clone** |
| `MINT_IMAGE` | pinned by digest | overrides the template's literal mint image |
| `MINT_PULL_SECRET` | `docker` | overrides the pull secret for `MINT_IMAGE` |

The last three override **literals** in `hack/build-job.yaml`, not template tokens — see § Private repositories for why, and note that the `make build` path is the only one where they apply: a release build is rendered by the release watcher instead.

### 3. `upload` becomes a no-op

Covered by the guard above. The symptom of missing it is at the *end* of a successful run, which makes it look like a build failure rather than a Makefile one.

### 4. A remote build pushes and never loads

There is no `--load` path. The image exists in the registry and nowhere on the Mac. `docker images` will not show it; you cannot `docker run` it locally. Read the result back with `crane`:

```
crane digest $(DOCKER_REGISTRY)/$(SERVICE):$(VERSION)
```

This is deliberate. Loading would require pulling the image back over the network to a machine the change exists to take out of the build path.

### 5. The secret name is not portable

`BUILD_PUSH_SECRET` defaults to `buildkit-push`, and both `sun` and `nukedev` carry a secret of that name. `nukedev` *also* carries a `docker` secret — a reflector mirror of `docker-registry/docker`. Do not reuse it: it is a different credential for a different registry.

**Symptom:** the pod sits `Pending` and the event is `FailedMount`. That reads as a build failure; it is a missing secret.

**Check:** `kubectl -n build get secret -o name`.

### 6. The init container's clone trips git's ownership guard

The init container clones into the shared `src` volume, and the build container runs as a different uid (`runAsUser: 1000`). Git sees a repository owned by someone else and refuses:

```
fatal: detected dubious ownership in repository at '/src'
```

Exit **128**, inside the init container, while the Job still reports `Running` — so the outer `make` looks alive while the build never started.

**Fix:** mark the checkout safe in the init container's environment:

```yaml
env:
  - name: GIT_CONFIG_COUNT
    value: "1"
  - name: GIT_CONFIG_KEY_0
    value: safe.directory
  - name: GIT_CONFIG_VALUE_0
    value: /src
```

or make `git config --global --add safe.directory /src` the init container's first command.

`hack/build-job.yaml` in `go-skeleton` already carries the env block. The failure appears when a repo hand-rolls its own manifest, or copies an older one.

### 7. `BUILD_TARGET` names a cluster, not a kubectl context

The contexts are not the cluster names: sun's context is literally `default`, and it lives in its own kubeconfig file. `hack/cluster-alias.sh` resolves the alias so nobody has to type the raw form:

| Alias | Kubeconfig | Context |
|---|---|---|
| `sun` | `${HOME}/.kube/sun` | `default` |
| `nukedev` | `${HOME}/.kube/nuke-dev` | `nuke-dev` |
| `nukeprod` | `${HOME}/.kube/nuke-prod` | `nuke-prod` |

A value that is not an alias is treated as a plain context name, so the raw form still works. Both `build-cluster.sh` and `build-cluster-bootstrap.sh` source the same file, so provisioning and building cannot disagree.

**Symptom of a wrong target:** the build runs, succeeds, and lands in a cluster you did not mean — or fails with `context "sun" does not exist` on an older revision that had no mapping.

## Private repositories

The cluster Job clones from GitHub, so a **private** repository needs a credential. `hack/build-job.yaml` carries it as four cooperating pieces:

1. a `mint-token` init container runs the App's mint binary and redirects an installation token into a shared `emptyDir` — per pod, because an installation token lives one hour and a queued Job would outlive a render-time one;
2. the `clone` container sends that token as an `Authorization: Basic` header through a throwaway `GIT_CONFIG_GLOBAL` file, never through the URL and never through `credential.helper`: a URL credential lands in `.git/config` and `FETCH_HEAD`, and `/src` is the volume the build container reads, so a Dockerfile doing `COPY . /workspace` would copy the token into the image; `git -c` would put it on argv, where `/proc/<pid>/cmdline` exposes it to every process in the pod;
3. the `git-credential` volume is declared `optional: true` and the mint container exits 0 when the App files are absent — that is what makes "no credential" a working path rather than a hard dependency;
4. an `imagePullSecrets` entry naming `docker`, because the mint image is served from the private nuke registry — without it the pod `ImagePullBackOff`s with `no basic auth credentials` before `clone` runs. `docker` is the cluster's reflected imagePullSecret, present in every namespace, so a freshly bootstrapped namespace can build a public repo with no other credential.

Note what piece 4 costs: the mint container is in the pod unconditionally, so **every** build pulls that private image even when the container exits 0 immediately. That is the price of a single template that both renderers accept; the alternative — stripping the container at render time — only works for `make build`, not for a release build.

| `git-app` in the namespace | In the pod | Result |
|---|---|---|
| present | mint writes `/token/token`; clone sends the header | the clone authenticates; private repos build |
| absent | volume mounts empty, mint exits 0, `/token/token` is empty | the clone runs anonymously; public repos build |

The clone container also distinguishes an **absent** token from an **empty** one: a secret whose key exists but is blank aborts with an error rather than becoming an empty password, which GitHub answers with a `401` that reads like a wrong token.

**Non-https URLs are refused inside the clone container**, before any credential is offered — so the refusal covers both renderers, including the release build where `REPO_URL` arrives already substituted and no caller-side guard ever ran:

```
ERROR: refusing to send a clone credential to a non-https
       REPO_URL (git@github.com:bborbe/trading.git). Use https:// or remove the credential.
```

### Why the credential is not a template token

This template is rendered by two different renderers, and only one accepts arbitrary tokens:

- `hack/build-cluster.sh` substitutes whatever it is told to.
- The **release-to-image dispatcher** (`bborbe/github-release-watcher`) renders it for every release of a repo with `dockerBuild.autoBuild: true`, from a fixed 14-token set, and aborts the whole dispatch if any placeholder survives (`ErrUnrenderedToken`, logged `reason=unrendered_token`). The tag then ships with **no image**, and nothing downstream reports it.

`go-skeleton` has `dockerBuild.autoBuild: true`, so the template must stay inside that set. The credential values are therefore literals (`secretName: git-app`, the mint image by digest, `docker`) and the App ids are read out of the mounted secret rather than templated in. `bborbe/trading`'s copy of this template carries `__GIT_SECRET__` and friends precisely because that repo has **no** `dockerBuild` section — nothing renders it, so nothing rejects them. Copying it into an opted-in repo is what breaks.

Two consequences worth knowing before editing the template:

- The survivor scan is a plain regex over the whole file, **comments included**. A token named in a comment fails the dispatch exactly like one in a value.
- On the release path the image name and registry come from the watcher, not from this repo's `Makefile.docker`: `go-skeleton`'s `.maintainer.yaml` sets `destinations: [internal]` and `pushSecret: docker`. Only `make build BUILD_TARGET=<cluster>` uses the values in `hack/build-cluster.sh`.

**To build a private repo anonymously — for testing the fallback — point `GIT_SECRET` at a name that does not exist.** The volume mounts empty either way, so the Job takes the anonymous arm; this is the documented way to exercise it on a cluster that does carry `git-app`.

## Costs

### Cold caches, and there is no warm one

A remote build starts with an empty BuildKit state. `hack/build-job.yaml` gives the daemon an `emptyDir` volume, so nothing survives the Job: **every remote build pays the cold-cache cost, not just the first.** Measured on `go-skeleton` at `c10cf5c`, same tag, same ref:

| Run | Wall clock |
|---|---|
| first remote build, `BUILD_TARGET=sun`, tag `proof` | **112.37 s** |
| repeat remote build, same tag and ref | **107.24 s** |
| warm local build, tag `proof` | **1.64 s** |

Both remote runs executed on `sun-k3s-worker-0`.

The 5 s between the two remote runs is noise, not a cache hit — the second build re-downloads and re-runs every layer. Budget roughly two minutes per remote build, not two minutes once.

The repeat run produced the **same digest** (`sha256:a275460c…`) as the first, which is the `SOURCE_DATE_EPOCH` clamp working. That reproducibility is a property of the **build recipe on each arm**, not of the repo: the cluster arm has carried it since the Job landed, and the local arm only gained it when it moved to `docker buildx` with `rewrite-timestamp` (the `local` snippet in § 1). A repo that keeps plain `docker build` on the local arm still produces a different image per run.

A persistent cache (a PVC for `/var/lib/buildkit`, or a shared cache mount across Jobs) would remove most of that gap and is deliberately **not** implemented here — it is a per-cluster decision with its own concurrency hazards. A shared cache mount needs `sharing=locked`; concurrent builds against one cache mount collide, and single-arch builds never hit it, so it fails only under parallel multi-arch use.

### `upload` is a no-op

`make buca` still works, but on a remote target its `upload` step does nothing — the Job already pushed. Anything that depended on a local image being present afterwards (`docker run`, a local compose stack, an image scan run on the Mac) needs a `docker pull` first.

## Verify

From a clean cluster-side state — secret deleted, no rendered Job, no local image — follow only this page:

1. `hack/build-cluster-bootstrap.sh sun` → exits 0
2. `make build BUILD_TARGET=sun REF=v0.6.0 VERSION=proof` → exits 0 and prints a digest
3. `kubectl -n build get pod` → the build pod's `spec.nodeName` is a node in the **sun** cluster, not the Mac
4. `crane digest <image>:proof` → resolves, and matches the digest the build printed

All four, or the run did not pass. Steps 3 and 4 are the ones a no-op cannot fake: a build that silently ran on the Mac cannot name a sun node, and a build that never pushed cannot produce a resolvable digest.

## Rollback

Set `BUILD_TARGET=local` (or unset it) to go back to building on this machine. The local arm is not unchanged, though: it now requires `docker buildx` with a `docker`-driver builder active (`docker buildx ls`, the `*` row) and disables provenance/SBOM attestations, per the snippet in § 1. A machine that can only run plain `docker build` will fail here rather than fall back. Deleting the `build` namespace removes the secret and any rendered Job; the next bootstrap recreates both.
