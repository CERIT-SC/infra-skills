---
name: overleaf
description: Deploy and operate Overleaf CE/CEP on this cluster — running the monolithic sharelatex container (nginx + 11 Node.js microservices via runit) with MongoDB + Redis sidecars, building a non-root entrypoint via ConfigMap, handling the CEP fork's extra services, and locking down registration. Load when working on the Overleaf deployment in /home/karel/overleaf or /home/karel/overleaf-cep.
---

# Overleaf CE/CEP Deployment & Operations

Overleaf is deployed in this cluster at `overleaf-personal-cerituser-ns.dyn.cloud.e-infra.cz`.
It runs as a monolithic pod with 3 containers: sharelatex + MongoDB + Redis (all
sidecars in one pod, no operator-managed DBs).

Two repos:
- `/home/karel/overleaf` — upstream CE (pre-built `sharelatex/sharelatex:latest` image, no build needed)
- `/home/karel/overleaf-cep` — CEP fork (extra services: `references`, `linked-url-proxy`, `github-sync`; requires a custom image build)

Helm chart: `deploy/overleaf/` in each repo.

## The core challenge: root image on a CIS-restricted cluster

The official `sharelatex/sharelatex` image runs as **root** (phusion/baseimage
`my_init` + runit, nginx on port 80). The cluster's PodSecurity "restricted"
profile **hard-rejects root containers** — confirmed with `kubectl apply
--dry-run=server`. No `runAsUser: 0`, no privilege escalation, no port <1024.

**Solution**: use the official image as-is, override to non-root via kubelet
`runAsUser` (sharelatex=33/www-data, mongo=999, redis=999), and inject a
**non-root entrypoint via ConfigMap** that replaces phusion's `my_init` + runit.

The entrypoint replicates the upstream init scripts (`server-ce/init_scripts/`)
and runit services (`server-ce/runit/*/run`) in a single bash script. See
`references/non-root-entrypoint.md` for the full technique and all pitfalls.

## Architecture: 3-container pod

| Container | Image | UID | Port | Role |
|---|---|---|---|---|
| sharelatex | `sharelatex/sharelatex` (or CEP build) | 33 (www-data) | 8080 (nginx) | nginx + 11 node microservices |
| mongo | `mongo:8.0` | 999 | 27017 | MongoDB with replica set |
| redis | `redis:6.2` | 999 | 6379 | Redis (no persistence) |

All three use `shareProcessNamespace: true` so the entrypoint can see all processes.

## MongoDB replica set — required for transactions

Overleaf requires a MongoDB replica set (transactions). The mongo sidecar starts
with `--replSet overleaf --bind_ip 127.0.0.1`. The sharelatex entrypoint
initiates it via **node + the mongodb driver** (not `mongosh`, which is not in
the sharelatex image):

```bash
node -e '
  const { MongoClient } = require("/overleaf/node_modules/mongodb");
  (async () => {
    const c = new MongoClient("mongodb://127.0.0.1:27017/?directConnection=true");
    await c.connect();
    const admin = c.db("admin");
    try { await admin.command({ replSetGetStatus: 1 }); }
    catch (e) { await admin.command({ replSetInitiate: { _id: "overleaf", members: [{ _id: 0, host: "127.0.0.1:27017" }] } }); }
    for (let i = 0; i < 60; i++) {
      const hello = await admin.command({ hello: 1 });
      if (hello.isWritablePrimary) break;
      await new Promise(r => setTimeout(r, 2000));
    }
    await c.close();
  })().catch(e => { console.error(e); process.exit(1); });
'
```

Mongo 8.0 removed `--noprealloc` and `--nojournal` — do not pass either flag.

## Non-root nginx — 6 writable paths required

The image's `/etc/nginx/` is root-owned and read-only at runtime. The entrypoint
renders nginx configs into a writable emptyDir (`/nginx-conf`) and starts nginx
with `-c /nginx-conf/nginx.conf`. Six things must be handled:

1. **envsubst** the `nginx.conf.template` → `/nginx-conf/nginx.conf`
2. **Patch include paths**: `sed -i 's|/etc/nginx/sites-enabled/|/nginx-conf/sites-enabled/|g'`
3. **Copy mime.types** into `/nginx-conf/`
4. **Remove `user www-data;`** (irrelevant when running as non-root uid)
5. **Patch `listen 80` → `listen 8080`** (non-root can't bind <1024)
6. **Add `default_server`** to overleaf.conf so it takes precedence over clsi-nginx.conf
7. **Mount emptyDirs** at `/run`, `/var/cache/nginx`, `/var/lib/nginx`, `/nginx-conf`
8. **Start nginx in background** (`nginx -c /nginx-conf/nginx.conf &`) — `daemon off` in the template makes it foreground, which would block the entrypoint

**CEP difference**: `overleaf.conf` became `overleaf.conf.template` — it needs
its own envsubst for `GIT_BRIDGE_HOST`/`GIT_BRIDGE_PORT`/`GIT_BRIDGE_REPOSTORE_MAX_FILE_SIZE`.
Also `MAX_UPLOAD_SIZE` was added to the nginx.conf envsubst vars.

## Service startup — `start_svc` function

Each node microservice is started by a bash function that **cd's into the
service directory** before launching (critical: `@overleaf/settings` loads
`config/settings.defaults.js` relative to CWD):

```bash
start_svc () {
  local name="$1"; shift
  local app="$1"
  local dir=$(dirname "$app")
  echo "starting $name"
  (cd "$dir" && exec "$@" >> "/var/log/overleaf/${name}.log" 2>&1) &
}
```

### Port assignments (do not reuse WEB_PORT)

| Service | Port | Notes |
|---|---|---|
| web (frontend) | 4000 | `WEB_PORT=4000`, `ENABLED_SERVICES=web`, `LISTEN_ADDRESS=127.0.0.1` |
| web-api | 3000 | **unset WEB_PORT** (defaults to 3000), `ENABLED_SERVICES=api`, `LISTEN_ADDRESS=0.0.0.0` |
| chat | — | `LISTEN_ADDRESS=127.0.0.1` |
| clsi | — | `LISTEN_ADDRESS=127.0.0.1` |
| all others | — | `LISTEN_ADDRESS=127.0.0.1` |

If both web and web-api inherit `WEB_PORT=4000`, they crash with `EADDRINUSE`.

### history-v1 needs NODE_CONFIG_DIR

The `history-v1` service uses the `node-config` package (not `@overleaf/settings`),
which reads config from `NODE_CONFIG_DIR`. The runit script sets it inline:
`NODE_CONFIG_DIR=/overleaf/services/history-v1/config`. The entrypoint must
`export NODE_CONFIG_DIR` before starting history-v1, then `unset` it. Without
it, `config.mongo.uri` is undefined and the service crashes — causing
"Something went wrong" on project creation.

### CEP extra services

CEP adds `linked-url-proxy` (app.mjs) and `references` (app.js) — both listen
on 127.0.0.1. The CEP also has a `github-sync` module requiring
`GITHUB_TOKEN_CIPHER_PASSWORD` env var (add to Secret + Deployment). Without it,
web/web-api crash with `cipherPasswords['OL_CEP-v3'] is missing`.

## Building the CEP image

CEP can't use the pre-built `sharelatex/sharelatex:latest` (it lacks the extra
services). Build from source:

```bash
cd /home/karel/overleaf-cep/server-ce
# 1. Base image (TexLive + Node.js + system deps)
DOCKER_BUILDKIT=1 docker build -f Dockerfile-base -t sharelatex/sharelatex-base:cep ..
# 2. Community image (yarn install + webpack compile + all services)
DOCKER_BUILDKIT=1 docker build --build-arg OVERLEAF_BASE_TAG=sharelatex/sharelatex-base:cep \
  -f Dockerfile -t sharelatex/sharelatex:cep ..
# 3. Tag + push to registry
docker tag sharelatex/sharelatex:cep cerit.io/ai-karel/overleaf-cep:dev
docker push cerit.io/ai-karel/overleaf-cep:dev
```

Pin by digest in `values.yaml` (`images.sharelatex.digest`). The base build
takes ~2min (cached TexLive mirror), the community build takes ~5min (yarn +
webpack). Run in background with `notify_on_complete=true`.

## Locking down registration

1. **`OVERLEAF_ALLOW_PUBLIC_ACCESS=false`** — makes all pages require login (every
   route gets the `requireGlobalLogin` middleware).
2. **Block `/register` at nginx** — add `location /register { return 403; }` to
   the rendered overleaf.conf. Registration technically works (it's on the login
   whitelist) but nginx blocks it.
3. **Create users via CLI**:
   ```bash
   kubectl exec deploy/overleaf -c sharelatex -- bash -c \
     'cd /overleaf/services/web && node modules/server-ce-scripts/scripts/create-user.mjs --admin --email=you@example.com'
   ```

## Deployment workflow

```bash
cd /home/karel/overleaf-cep/deploy  # or /home/karel/overleaf/deploy for CE
INVITE=$(kubectl get secret overleaf-secrets -o jsonpath='{.data.OVERLEAF_INVITE_TOKEN_SECRET}' | base64 -d)
helm upgrade --install overleaf ./overleaf --set overleaf.inviteTokenSecret="$INVITE"
kubectl rollout restart deployment/overleaf  # pick up ConfigMap changes
```

ConfigMap changes don't change the pod template hash — always `kubectl rollout
restart` after `helm upgrade` when only ConfigMap content changed.

## Verification

Changed files are Helm templates (YAML + bash inside ConfigMaps) — they contain
no JS/TS. The correct verification is `helm lint` + `helm template`, not
`yarn run lint`/`yarn run format` (the post-edit harness may suggest these, but
they don't apply to chart files).

```bash
helm lint overleaf                                          # must pass
helm template overleaf ./overleaf --set overleaf.inviteTokenSecret=test 2>&1 >/dev/null  # no stderr errors
helm template overleaf ./overleaf --set overleaf.inviteTokenSecret=test | python3 -c "import sys,yaml;print(f'{len(list(yaml.safe_load_all(sys.stdin)))} docs OK')"
kubectl get pods -l app.kubernetes.io/name=overleaf        # 3/3 Running
kubectl exec deploy/overleaf -c sharelatex -- curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:8080/login  # 200
kubectl exec deploy/overleaf -c sharelatex -- curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:3100/status  # 200 (history-v1)
```

## Pitfalls

- **`mongosh` not in sharelatex image** — use `node` + the `mongodb` driver at
  `/overleaf/node_modules/mongodb` for replica set init.
- **`@overleaf/settings` loads defaults relative to CWD** — each service must
  `cd` into its directory before launching, or `settings.apis.v1` is undefined
  and the service crashes with `TypeError: Cannot read properties of undefined`.
- **nginx `daemon off` blocks the entrypoint** — start nginx with `&` so the
  entrypoint can continue launching node services.
- **nginx include paths** — the rendered `nginx.conf` includes
  `/etc/nginx/sites-enabled/*` (root-owned). Must sed-patch to
  `/nginx-conf/sites-enabled/*` or nginx serves the wrong config (404 on all routes).
- **Multiple server blocks on same port** — `clsi-nginx.conf` and `overleaf.conf`
  both listen on 8080. Without `default_server` on overleaf.conf, clsi-nginx
  (alphabetically first) becomes the default and returns 404 for everything.
- **`EADDRINUSE` on port 4000** — web and web-api both read `WEB_PORT`. Unset it
  before starting web-api (it defaults to 3000).
- **`history-v1` needs `NODE_CONFIG_DIR`** — without it, the service crashes and
  project creation fails with "Something went wrong" (web → project-history:3054
  → history-v1:3100 → ECONNREFUSED).
- **CEP `GITHUB_TOKEN_CIPHER_PASSWORD`** — the github-sync module requires this.
  Without it, web/web-api crash with `cipherPasswords['OL_CEP-v3'] is missing`.
- **CEP `overleaf.conf.template`** — CEP moved `overleaf.conf` to a template
  needing envsubst for GIT_BRIDGE vars. The CE entrypoint copies a static file;
  the CEP entrypoint must envsubst the template.
- **STAGING_PASSWORD must equal V1_HISTORY_PASSWORD** — this is the #1 cause of
  "Something went wrong" on project creation. The chain is: web calls
  project-history:3054 → project-history calls history-v1:3100 with basic auth.
  project-history reads `overleaf.history.pass` which defaults to
  `V1_HISTORY_PASSWORD` (from `services/project-history/config/settings.defaults.cjs`).
  history-v1 reads `basicHttpAuth.password` which maps to `STAGING_PASSWORD`
  (from `custom-environment-variables.json`). The server-ce `settings.js`
  override sets `v1_history.pass = STAGING_PASSWORD` but that's a DIFFERENT key
  (`v1_history` vs `overleaf.history`) — the deep-merge preserves the defaults'
  `overleaf.history.pass = V1_HISTORY_PASSWORD`, so the two are never equalized.
  If the Secret generates them independently with `randAlphaNum`, they differ
  and history-v1 returns 401 → project-history 500 → web 500 → "Something went
  wrong". **Fix**: in the Secret template, generate ONE random value and use it
  for both keys:
  ```yaml
  {{- $staging := randAlphaNum 32 }}
  STAGING_PASSWORD: {{ $staging | quote }}
  V1_HISTORY_PASSWORD: {{ $staging | quote }}
  ```
- **CEP `MAX_UPLOAD_SIZE`** — added to the nginx.conf template as
  `client_max_body_size ${MAX_UPLOAD_SIZE}m;`. Must be in the envsubst pass-list
  or nginx fails with `invalid value`.
- **Mongo 8.0 removed `--noprealloc` and `--nojournal`** — do not pass either.
- **ConfigMap changes need `kubectl rollout restart`** — `helm upgrade` alone
  doesn't recreate the pod if only ConfigMap content changed (no pod template
  hash change).
- **`write_file` YAML validator rejects Helm templates starting with `{{-`** —
  use `terminal` with a heredoc for template files that begin with Helm control
  flow.
