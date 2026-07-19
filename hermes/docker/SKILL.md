---
name: docker
description: Use when building container images, writing or editing Dockerfiles, or pushing images to the cerit.io/ai-karel registry. Covers the non-root build requirements enforced by the cluster's CIS profile, numeric USER directives, port selection above 1024, the registry tagging scheme (:dev tag for pushes, @sha256:digest references in manifests), and push-retry behavior.
---

# Docker

## Registry

`docker login` is already configured for `cerit.io/ai-karel/`. Push all images here unless the user requests otherwise.

**Namespace note**: The stored credential has push access only to `cerit.io/ai-karel/`. Pushing to other `cerit.io/` namespaces (e.g. `cerit.io/elab/`) will fail with `unauthorized to access repository`. All layers may already exist (from a prior push to the authorized namespace) but the manifest write is rejected. Stick to `cerit.io/ai-karel/` unless the user provides separate credentials.

### Namespace scoping — credentials are namespace-scoped

The stored credential grants push access **only** to the `ai-karel` namespace.
Pushing to a different namespace (e.g. `cerit.io/elab/elabftw`) fails with
`unauthorized to access repository: elab/elabftw, action: push` — even though
all image layers already exist on the registry (the layer push succeeds; only
the final manifest write is denied). This is a permission boundary, not a
network or auth-config issue.

If the user asks for an image name under a namespace other than `ai-karel`,
either:
1. Push to `cerit.io/ai-karel/<name>` instead (works with current creds), or
2. Tell the user a separate `docker login` with namespace-scoped credentials is
   needed — you cannot push there with the current stored credential.

## Tagging

- Push images with the **`:dev`** tag: `cerit.io/ai-karel/<repo-name>:dev`.
- Capture the resulting **digest** (from `docker push` output, `docker inspect`, or `docker buildx imagetools inspect`). Kubernetes manifests reference images by digest: `cerit.io/ai-karel/<repo-name>@sha256:<digest>`. Tags are mutable; digests are not — manifests must be reproducible.

## Push retries

Pushes to the registry may fail intermittently (network, 5xx, EOF). Retry at least 3 times with backoff before giving up. If it ultimately fails, report the full error.

## USER must be numeric

In every `Dockerfile`, the `USER` instruction uses a **numeric UID**:

```dockerfile
USER 1000
```

Never a symbolic username (`USER appuser`). Kubernetes' `runAsNonRoot` admission check resolves symbolic names against the image's `/etc/passwd` only weakly — numeric UIDs are unambiguous and required by the CIS profile on this cluster.

## Non-root at runtime

The image will run as a non-root user. The CIS profile rejects root containers at admission. Design the image accordingly:

- All files the process reads or writes must be accessible to a non-root UID. Do `chown`/`chmod` at **build time**, never at runtime.
- No runtime root operations: no `apt install` in entrypoints, no `chown` in entrypoints, no privileged setup.
- **No binding to ports below 1024.** Use 8080, 8443, etc. If the framework defaults to 80, override it (`PORT=8080`, `--port 8080`, equivalent).
- Writable paths (`/tmp`, framework caches, sqlite files) must be world-writable or owned by the numeric UID set via `USER` — established at build time.

## Build command

`docker build`. If BuildKit features are used, ensure `DOCKER_BUILDKIT=1` is set in the environment.

Optional sanity check before pushing:

```bash
docker run --rm <image> id
```

This should show a non-zero UID. If it shows `uid=0`, the image will be rejected by admission.

### Verifying image contents without running a container

If container execution is declined or undesirable (the user may refuse
`docker run`/`docker exec` during verification), you can still confirm an
image's runtime UID and filesystem contents without starting it:

- **Non-root check:** `docker inspect <image> --format '{{.Config.User}}'` —
  returns the `USER` directive value (e.g. `101:101`). No container started.
- **File contents:** `docker create <image>` (creates but does NOT start),
  then `docker cp <cid>:<path> /tmp/out` to extract files for inspection,
  then `docker rm <cid>`. This lets you grep the baked-in source without
  executing the image's entrypoint.

Prefer these over `docker run` when the user has declined container execution
or when you only need static inspection.

## Derived non-root image (when upstream runs as root)

Many upstream images run as root (s6-overlay init, nginx on port 443, runtime
`useradd`). You can't always edit the upstream Dockerfile, but you **must** still
land a CIS-compliant image. The pattern: build the upstream image as a named
local tag, then build a thin **derived** image `FROM` it that fixes the
violations at build time:

```dockerfile
ARG UPSTREAM_TAG=stable
FROM upstream/repo:${UPSTREAM_TAG}

# 1. Pre-create the runtime user/group (as root, only during build)
USER root
RUN addgroup -g 101 appgrp && adduser -u 101 -G appgrp -D -H appuser

# 2. Pre-own ALL writable runtime dirs the upstream entrypoint would create
RUN mkdir -p /app/cache /app/uploads /run/app /var/log/app \
    && chown -R 101:101 /app/cache /app/uploads /run/app /var/log/app \
             /etc/app-config   # entrypoint rewrites config in place via sed -i

# 3. Override the listen port to an unprivileged one (>=1024)
COPY server.conf /etc/app-config/server.conf   # listen 8080, not 443

# 4. Replace the root entrypoint with a plain non-root script
COPY entrypoint-nonroot.sh /usr/local/bin/entrypoint
RUN chmod 755 /usr/local/bin/entrypoint

EXPOSE 8080
USER 101:101
ENTRYPOINT ["/usr/local/bin/entrypoint"]
```

Key points that bit us in practice (eLabFTW's `elabimg-nonroot` derived image):

- **`sed -i` needs dir write access**, not just file access. The upstream
  entrypoint rewrites config files in place with `sed -i`, which creates a temp
  file in the **same directory**. `chown` the file *and* its parent dir, or the
  non-root user gets permission denied mid-entrypoint.
- **Config files copied via `COPY` reset to root-owned.** Any `COPY server.conf`
  after the `chown` step re-owns to root — re-chown after all COPYs, or COPY
  early then chown once at the end.
- **Upstream files set to 0400 (secrets)** need owner-read restored if the
  non-root entrypoint must rewrite them: `chmod 600` (not 0400) so the owner can
  write.
- **Don't use s6-overlay** in the derived image — its init expects root to
  manage services. Use a plain shell script that starts the processes directly.

## No-build alternative — kubelet `runAsUser` override + ConfigMap entrypoint

When the user declines `docker build` (or builds are unavailable), you can
deploy a root-running upstream image **without building anything** by making it
non-root at the kubelet level instead of at the image level. The CIS admission
check validates the pod's `securityContext.runAsUser` — it overrides the image's
internal `USER`, so an image that bakes in `USER root` still passes admission
as long as the manifest sets `runAsUser` to a non-zero UID.

This works when you can supply the app's startup as an injected script instead
of relying on the image's root-only entrypoint (phusion `my_init`, s6-overlay,
etc.). The pattern:

1. **Reference the upstream image by digest** as-is (no rebuild):
   `sharelatex/sharelatex@sha256:9dfdeb4...`.

2. **Override the entrypoint** via the Deployment `command` field, pointing at a
   script mounted from a ConfigMap (`configMap.defaultMode: 0755`). The script
   replaces the image's root init (my_init / runit / s6) with a plain `bash`
   process supervisor that starts the app's services directly as the non-root
   UID.

3. **Set `runAsUser` to the image's expected service UID** (not 1000 — read the
   image's `/etc/passwd` via `docker cp` to find it). For Overleaf that's
   `www-data` = uid **33**; for mongo/redis it's **999**. The kubelet runs the
   container as that UID regardless of the image's `USER root`.

4. **Mount emptyDir volumes at every path the root entrypoint would have
   chowned at runtime** — `/run`, `/var/cache/nginx`, `/var/lib/nginx`,
   `/var/log/<app>`, a writable config dir for rendered nginx configs, etc.
   Since the non-root container can't `chown`/`mkdir` on root-owned paths, you
   must provide writable mount points instead.

5. **Patch config files at runtime into the writable volume**, not in place.
   A root-owned image can't `sed -i` its own `/etc/nginx/nginx.conf` — render
   templates with `envsubst` into the emptyDir, then start the daemon with
   `-c /nginx-conf/nginx.conf` pointing at the writable copy.

When to use this vs. the derived-image pattern above:
- **No-build** (this section): faster, zero build artifacts, but requires the
  app to be startable via a plain script (not s6/my_init internals), and you
  must enumerate every writable path as a volume.
- **Derived image** (previous section): more self-contained, the image carries
  its fixes, but requires `docker build` + push.

See `references/no-build-kubelet-override.md` for the full worked example
(Overleaf CE: root phision/my_init image → non-root sidecar pod via ConfigMap
entrypoint + emptyDir overrides, zero image builds).

The canonical sequence when deploying an updated image to the cluster:

1. **Build** the image (upstream stage + derived non-root stage if needed),
   tagged as `cerit.io/ai-karel/<repo>:dev`.
2. **Push** with retry (see Push retries above). Capture the digest from the
   push output: `dev: digest: sha256:<digest>`.
3. **Update the Helm `values.yaml`** `image.digest` field to the new digest.
   The chart's `_helpers.tpl` resolves this to `repository@sha256:<digest>` in
   the rendered Deployment. Pin by digest, not tag — digests are immutable.
4. **Verify** with `helm lint <chart>` (chart renders, no errors) before
   `helm upgrade`.

A long production build (yarn + webpack + composer, nginx from source) can take
5+ minutes — run it in the background with `notify_on_complete=true` and poll
rather than blocking.
