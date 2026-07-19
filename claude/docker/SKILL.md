---
name: docker
description: Use when building container images, writing or editing Dockerfiles, or pushing images to the cerit.io/ai-karel registry. Covers the non-root build requirements enforced by the cluster's CIS profile, numeric USER directives, port selection above 1024, the registry tagging scheme (:dev tag for pushes, @sha256:digest references in manifests), and push-retry behavior.
---

# Docker

## Registry

`docker login` is already configured for `cerit.io/ai-karel/`. Push all images here unless the user requests otherwise.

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
