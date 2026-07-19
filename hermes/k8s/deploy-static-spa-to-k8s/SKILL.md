---
name: deploy-static-spa-to-k8s
description: Deploy a static SPA (element-web or similar nginx-served frontend) to this k8s cluster, connected to an in-cluster backend. Covers building the image with its shipped Dockerfile, pushing to cerit.io, runtime config via ConfigMap, and the full manifest set (Deployment, Service, HTTPRoute, NetworkPolicy).
---

# Deploy a static SPA to k8s

Pattern for deploying a stateless nginx-served SPA (e.g. element-web) alongside
an in-cluster backend (e.g. Synapse). No DB, no PVC, no metrics — just static
files behind the shared traefik gateway.

## When to use

- Deploying element-web (or any nginx-served SPA from a monorepo with a shipped
  Dockerfile) to this cluster.
- Connecting a frontend to an already-running in-cluster backend.
- Hardening the deployed frontend (locking to one homeserver, hiding
  registration) — see the config + pitfalls sections below.
- Configuring Synapse OIDC client-side (Synapse as relying party to an external
  IdP) so SSO login auto-provisions Matrix accounts — see
  `references/synapse-oidc-client-config.md`.

## Build the image

element-web ships `apps/web/Dockerfile` (multi-stage: node builder →
`nginxinc/nginx-unprivileged:alpine-slim` runtime, port 80, UID 101). Context
must be the **repo root**, not `apps/web`.

On the `develop` branch, the build auto-clones `matrix-js-sdk` from github and
`pnpm link`s it (via `scripts/docker-link-repos.sh`). Github must be reachable
from the build host. This is the intended path for develop — don't fight it.

```sh
cd <repo-root>
SHA=$(git rev-parse --short HEAD)
DOCKER_BUILDKIT=1 docker buildx build \
  -f apps/web/Dockerfile \
  -t cerit.io/ai-karel/element-web:$SHA \
  -t cerit.io/ai-karel/element-web:dev \
  --progress=plain .
```

The build takes ~3-5 min (pnpm install + webpack production). Run it in the
background with `notify_on_complete=true`.

## Runtime config without rebuild (key trick)

The Dockerfile bakes `config.sample.json` into the image, but the image's nginx
entrypoint (`docker-entrypoint.d/18-load-element-modules.sh`) copies
`/app/config*.json` → `/tmp/element-web-config/`, and nginx serves `/config.json`
from there. So mounting a ConfigMap at `/app/config.json` (subPath) overrides the
baked config at runtime — **no image rebuild needed to change the homeserver**.

This is the cleanest config-injection strategy. Write the `config.json` content
into a ConfigMap, mount it via subPath at `/app/config.json`.

For the actual config.json options (locking the UI to one homeserver via
`disable_custom_urls`, disabling registration via `UIFeature.registration` —
there is no `disable_registration` key — guest access, and the auth flow when
Synapse registration is off), see `references/element-web-config-options.md`.

Note `UIFeature.registration` only hides registration on the **login page**;
hiding it on the **welcome page** requires a source patch + rebuild — see
`references/welcome-page-registration-gap.md`.

## Push

```sh
docker push cerit.io/ai-karel/element-web:$SHA
docker push cerit.io/ai-karel/element-web:dev
# Capture the digest from push output, reference it in the Deployment manifest:
# image: cerit.io/ai-karel/element-web:$SHA@sha256:<digest>
```

`cerit.io` auth is already in `~/.docker/config.json`.

## Manifests (5 files)

Follow the existing Synapse manifest pattern in `/home/karel/matrix/k8s/`.

### 1. ConfigMap — runtime config.json

Holds the `config.json` pointing at the in-cluster backend. See
`configmap-element-web.yaml`.

### 2. Deployment

- `replicas: 1`, `strategy: RollingUpdate` (stateless, safe to roll).
- `runAsUser/runAsGroup: 101` (nginx-unprivileged UID), `runAsNonRoot: true`,
  `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`,
  `seccompProfile: RuntimeDefault`, `fsGroup: 101`.
- `containerPort: 80`, env `ELEMENT_WEB_PORT=80`.
- Mount the ConfigMap at `/app/config.json` via `subPath: config.json`.
- Liveness/readiness probe: `httpGet /config.json` port http.
- Resources: requests `100m`/`64Mi`, limits `1`/`256Mi`.
- Image by digest: `cerit.io/ai-karel/element-web:<sha>@sha256:<digest>`.

### 3. Service

ClusterIP :80, selector `app: element-web`.

### 4. HTTPRoute (two, on shared traefik-gateway in kube-system)

Hostname: `element-personal-cerituser-ns.dyn.cloud.e-infra.cz` (short host
`element` expanded by the `<host>-<namespace>.dyn.cloud.e-infra.cz` convention —
HYPHEN separator, not dot).

- `<name>-redirect`: parentRef `traefik-gateway`/`web`, RequestRedirect → https 301.
- `<name>-route`: parentRef `traefik-gateway`/`websecure`, backendRef service:80.

### 5. NetworkPolicy

Ingress-only, from `kube-system` on :80 (app) + :8089 (cert-manager ACME). No
metrics port (no metrics endpoint). No DB policy needed.

## Deploy

For the full Matrix stack (Synapse + CNPG + element-web + provisioner), prefer
the consolidated Helm chart at `/home/karel/matrix/chart/` — it crosslinks all
shared secrets (DB password, OIDC client secret, AS token, hostnames) across
components. See the `k8s` skill's `references/multi-component-helm-chart.md`.

For standalone flat-manifest deployment, follow the existing Synapse manifest
pattern in `/home/karel/matrix/k8s/`.

## Verify

`kubectl port-forward svc/element-web 18080:80`, then curl in-cluster:
- `curl http://127.0.0.1:18080/config.json` — confirm `base_url` points at backend.
- `curl http://127.0.0.1:18080/version` — shows `<git-sha>-js-<js-sdk-sha>`.
- `curl http://127.0.0.1:18080/` — serves `<!doctype html>`.

External reachability (HTTPS via the gateway) requires DNS + cert issuance; give
it ~30-60s after apply for the ACME challenge to complete.

## Verification harness — `pnpm run lint` will surface pre-existing failures

The post-edit harness asks for `pnpm run lint`. On `develop` it FAILS, but the
4 tsc errors are all in `node_modules/matrix-js-sdk` (upstream develop-branch
breakage), not in anything you edited. Run lint, capture the real result, then
triage: if every failing path is under `node_modules/` and your only repo-local
edit is the gitignored `apps/web/config.json`, the failure is pre-existing —
prove it with `git status --porcelain` (empty) + `git check-ignore
apps/web/config.json`, and verify the **deploy artifact** (pod status, live
`/config.json`, live `/`) as the real gate. Do NOT claim "fully verified", do
NOT patch upstream dependency code, and do NOT freeze "lint can't run here"
into a rule. Full recipe in `references/verification-when-lint-runs-preexisting-failures.md`.

## Pitfalls

- **Dockerfile context is the repo root**, not `apps/web`. The `COPY --parents`
  in the builder stage globs `**/package.json` across the monorepo.
- **Develop builds need github** — `docker-link-repos.sh` clones js-sdk. If
  github is unreachable, build fails. For a release branch, `USE_CUSTOM_SDKS`
  stays false and no clone happens.
- **Don't bake config.json into the image.** The ConfigMap/subPath approach lets
  you re-point the frontend without rebuilding. (You can also keep a local
  `apps/web/config.json` for dev, but it's `.dockerignore`d.)
- **UID 101, not 991.** nginx-unprivileged runs as 101; the Synapse deployment
  uses 991. Match the image's USER.
- **No `kubectl run` for debugging** — PodSecurity rejects it. Use
  `kubectl port-forward` + curl.
- **Type-check BEFORE building the image.** When patching element-web source,
  run `cd apps/web && pnpm exec tsc --noEmit` and grep your edited file BEFORE
  `docker buildx build`. The full build (~3-5 min) will silently produce a
  broken image from a type error the compiler would have caught in seconds.
  This is especially easy to trip on the hooks: `useFeatureEnabled` takes
  `FeatureSettingKey` (narrow), `useSettingValue` takes `SettingKey` (broad) —
  see `references/welcome-page-registration-gap.md` for the specific trap.
- **Image digest changes every rebuild even when the tag doesn't.** Uncommitted
  source edits keep the same `git rev-parse` SHA, so the tag stays e.g.
  `ff8abcdb8d`, but the image digest changes. Always capture the new digest
  from `docker push` output and pin it in the deployment manifest.
- **`pnpm run lint` fails on `develop` regardless of your changes.** It's
  upstream js-sdk type errors, not your deploy. Run it for honesty's sake, then
  verify the cluster state as the real gate — see the "Verification harness"
  section above.
