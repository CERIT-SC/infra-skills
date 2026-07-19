# Deploying element-web (static SPA) to this cluster

element-web is the reference Matrix web client — a stateless static SPA served
by nginx. Deploy it alongside an existing Synapse. The repo ships its own
multi-stage `apps/web/Dockerfile`; this file captures the non-obvious bits
discovered while wiring it to this cluster's Synapse.

## Synapse is the source of truth for the homeserver URL

Before deploying element-web, confirm Synapse is reachable externally:

```
curl -fsS https://synapse-personal-cerituser-ns.dyn.cloud.e-infra.cz/health
curl -fsS https://synapse-personal-cerituser-ns.dyn.cloud.e-infra.cz/.well-known/matrix/server
```

The client well-known (`/.well-known/matrix/client`) is NOT auto-served by
Synapse even with `serve_server_wellknown: true` (that option only emits
`.well-known/matrix/server` for federation delegation). That is fine —
element-web reads the homeserver URL from its own `config.json` instead. Do
not chase the missing client well-known; bake the homeserver into config.json.

## The shipped Dockerfile — structure and constraints

`apps/web/Dockerfile` (repo root is the build context):

- **Builder stage:** `node:24-bullseye`, `corepack enable`, `pnpm install
  --frozen-lockfile`, then `scripts/docker-package.sh` runs `pnpm --dir
  apps/web build` (webpack production). Requires `.git` mounted (build arg
  `USE_CUSTOM_SDKS`, the `docker-link-repos.sh` step).
- **Runtime stage:** `nginxinc/nginx-unprivileged:alpine-slim`. Runs as user
  `nginx` (UID **101**), listens on port `${ELEMENT_WEB_PORT:-80}`. Healthcheck
  hits `/config.json`.
- **Frontend:** `# syntax=docker/dockerfile:1.25-labs` — needs BuildKit with
  the labs frontend. `docker buildx build` works (buildx 0.30+).

```
docker buildx build \
  -t cerit.io/ai-karel/element-web:$(git rev-parse --short HEAD) \
  -t cerit.io/ai-karel/element-web:dev \
  --load -f apps/web/Dockerfile .
docker push cerit.io/ai-karel/element-web:dev
```

## Config.json — runtime override WITHOUT rebuilding the image

element-web's config-injection mechanism is the key insight. The build bakes
`config.sample.json` into `/app/config.json` (Dockerfile line 25). But at
container startup, the entrypoint script
(`docker/docker-entrypoint.d/18-load-element-modules.sh`) does:

```
mkdir -p /tmp/element-web-config
cp /app/config*.json /tmp/element-web-config/
```

and the nginx template (`default.conf.template`) serves `/config` from that
dir:

```
location /config {
    root /tmp/element-web-config;
    add_header Cache-Control "no-cache";
}
```

The browser fetches `/config.json` (and `config.<hostname>.json` first — see
`src/vector/getconfig.ts`) at runtime. So to point element-web at a specific
Synapse, mount a ConfigMap/Secret providing `/app/config.json` (overlay or
replace) and the entrypoint re-copies it to the served location. No image
rebuild needed to change the homeserver — only a ConfigMap rollout.

## The securityContext UID pitfall — 101, not 1000

The k8s skill's default `securityContext` uses `runAsUser: 1000`. The
`nginx-unprivileged` image runs as UID **101** (`nginx` user). Mismatched
UIDs cause nginx to fail writing its pid/cache under `/tmp` or fail to bind
to port 80 inside the container.

For element-web specifically, use:

```yaml
securityContext:            # pod-level
  runAsNonRoot: true
  runAsUser: 101
  runAsGroup: 101
  fsGroup: 101
  fsGroupChangePolicy: OnRootMismatch
  seccompProfile:
    type: RuntimeDefault
# container-level:
  securityContext:
    runAsUser: 101
    runAsGroup: 101
    allowPrivilegeEscalation: false
    capabilities:
      drop: [ALL]
    readOnlyRootFilesystem: false   # nginx writes temp/pid under /tmp and /var/cache/nginx
```

General rule: the skill's `1000` default is a starting point — always match
the image's actual `USER` (read the Dockerfile). `nginx-unprivileged` = 101,
`node` official images = 1000, distroless often = 65532.

## Minimal config.json for this cluster

A config.json that points element-web at the in-cluster Synapse:

```json
{
    "default_server_config": {
        "m.homeserver": {
            "base_url": "https://synapse-personal-cerituser-ns.dyn.cloud.e-infra.cz",
            "server_name": "synapse-personal-cerituser-ns.dyn.cloud.e-infra.cz"
        },
        "m.identity_server": {
            "base_url": "https://vector.im"
        }
    },
    "disable_custom_urls": false,
    "disable_guests": false,
    "disable_3pid_login": false,
    "brand": "Element",
    "default_country_code": "GB",
    "default_federate": true,
    "default_theme": "light",
    "room_directory": {
        "servers": ["synapse-personal-cerituser-ns.dyn.cloud.e-infra.cz"]
    },
    "features": {},
    "jitsi": { "preferred_domain": "meet.element.io" },
    "element_call": { "brand": "Element Call", "disable": false, "use_exclusively": false }
}
```

## Deployment — Helm chart (preferred) or flat manifests

element-web is part of the consolidated Matrix stack Helm chart at
`/home/karel/matrix/chart/`. The chart defines all components (Synapse, CNPG,
element-web, provisioner) with crosslinked secrets — see
`references/multi-component-helm-chart.md` for the full structure. The
element-web templates live at `templates/element-web/` (configmap, deployment,
service, ingress, netpol).

For standalone deployment, element-web is a **stateless static site**: no PVC,
no DB, no metrics port, no signing key. Only four flat manifests:

1. `deployment-element-web.yaml` — Deployment (replicas 1, UID 101 per above,
   containerPort 80, env `ELEMENT_WEB_PORT=80`, image by digest, ConfigMap
   mount at `/app/config.json` via `subPath` so the entrypoint's `cp /app/config*.json`
   picks it up). Resources: a static SPA is light — `100m`/`128Mi` requests,
   `1`/`512Mi` limits is plenty.
2. `service-element-web.yaml` — ClusterIP :80.
3. `ingress-element-web.yaml` — two HTTPRoutes on the shared `traefik-gateway`
   (web → 301 https, websecure → service:80). Hostname:
   `element-personal-cerituser-ns.dyn.cloud.e-infra.cz` (short host `element`
   expanded by the `<host>-<namespace>.dyn.cloud.e-infra.cz` convention).
4. `netpol-element-web.yaml` — ingress from `kube-system` on :80 + :8089
   (ACME). No other rules — no DB, no operator, no metrics.

## Verify after apply

```
kubectl rollout status deploy/element-web --timeout=120s
curl -fsS https://element-personal-cerituser-ns.dyn.cloud.e-infra.cz/ | head -1
curl -fsS https://element-personal-cerituser-ns.dyn.cloud.e-infra.cz/config.json | \
  jq -r '.default_server_config."m.homeserver".base_url'
# expect: https://synapse-personal-cerituser-ns.dyn.cloud.e-infra.cz
```

## PITFALL — don't bake config into the image if you want it swappable

The Dockerfile bakes `config.sample.json` into `/app/config.json`. If you
instead write `apps/web/config.json` in the repo and rebuild, the config is
frozen into the image and changing the Synapse URL later requires a rebuild.
Prefer the ConfigMap overlay at `/app/config.json` so the homeserver URL is a
runtime concern, not a build-time one. (The shipped `.dockerignore` even
excludes `apps/web/config.json*` — so a repo-level config.json is NOT copied
into the image; it must come from a ConfigMap/Secret at runtime.)
