# Non-Root Entrypoint Technique for Monolithic Root Containers

When deploying a root-based monolithic container (phusion/baseimage, `my_init` +
runit, nginx on port 80) to a CIS/"restricted" PodSecurity cluster, you can't
build a derived non-root image if `docker build` is blocked. Instead, override
to non-root via kubelet `runAsUser` and inject the entrypoint via ConfigMap.

## How phusion/baseimage works (what we replace)

The official `sharelatex/sharelatex` image:
- `ENTRYPOINT ["/sbin/my_init"]` — phusion's init system
- `/etc/my_init.d/*` — init scripts run in order at startup (000-999 prefix)
- `/etc/service/*/run` — runit service definitions (one per microservice)
- `my_init` starts runit which supervises all services as `www-data` (uid 33)
- nginx listens on port 80 (root-owned config at `/etc/nginx/`)

## The ConfigMap entrypoint

The entrypoint script (`entrypoint.sh` in a ConfigMap, mounted at `/entrypoint/`)
replicates this in a single bash script:

### 1. Load secrets from Secret mount

```bash
CE=/etc/container_environment  # Secret mounted here (readOnly)
for f in "$CE"/*; do
  [ -f "$f" ] || continue
  name=$(basename "$f")
  export "$name=$(cat "$f")"
done
```

### 2. Render nginx config into writable emptyDir

```bash
# /etc/nginx/ is root-owned; render to /nginx-conf (emptyDir)
export NGINX_KEEPALIVE_TIMEOUT="${NGINX_KEEPALIVE_TIMEOUT:-65}"
export NGINX_WORKER_CONNECTIONS="${NGINX_WORKER_CONNECTIONS:-768}"
export NGINX_WORKER_PROCESSES="${NGINX_WORKER_PROCESSES:-4}"
export MAX_UPLOAD_SIZE="${MAX_UPLOAD_SIZE:-100}"  # CEP only
mkdir -p /nginx-conf/sites-enabled /nginx-conf/conf.d
envsubst '...' < /etc/nginx/templates/nginx.conf.template > /nginx-conf/nginx.conf
# Patch includes to point at writable dir
sed -i 's|/etc/nginx/sites-enabled/|/nginx-conf/sites-enabled/|g' /nginx-conf/nginx.conf
sed -i 's|/etc/nginx/conf.d/|/nginx-conf/conf.d/|g' /nginx-conf/nginx.conf
cp /etc/nginx/mime.types /nginx-conf/mime.types
sed -i 's|/etc/nginx/mime.types|/nginx-conf/mime.types|g' /nginx-conf/nginx.conf
# Remove user directive (we run as uid 33)
sed -i 's/^user www-data;//' /nginx-conf/nginx.conf
```

### 3. Render site config (listen 80 → 8080 + default_server)

```bash
# CE: static file at /etc/nginx/sites-enabled/overleaf.conf
# CEP: template at /etc/nginx/templates/overleaf.conf.template
envsubst '...' < /etc/nginx/templates/overleaf.conf.template \
  | sed 's/listen         80;/listen         8080 default_server;/' \
  > /nginx-conf/sites-enabled/overleaf.conf
cp /etc/nginx/sites-enabled/clsi-nginx.conf /nginx-conf/sites-enabled/clsi-nginx.conf
nginx -t -c /nginx-conf/nginx.conf
```

### 4. Wait for dependencies, init replica set, run migrations

```bash
# Wait for MongoDB (TCP check via node)
# Initiate replica set (node + mongodb driver, NOT mongosh)
# Wait for Redis
# Run migrations: cd /overleaf/tools/migrations && MONGO_SOCKET_TIMEOUT=0 /overleaf/node_modules/.bin/east migrate -t server-ce
```

### 5. Start all services

```bash
source /etc/overleaf/env.sh  # sets *_HOST=127.0.0.1 for all microservices

start_svc () {
  local name="$1"; shift
  local app="$1"
  local dir=$(dirname "$app")
  echo "starting $name"
  (cd "$dir" && exec "$@" >> "/var/log/overleaf/${name}.log" 2>&1) &
}

nginx -c /nginx-conf/nginx.conf &  # background (daemon off!)

# web (port 4000, frontend mode)
export LISTEN_ADDRESS=127.0.0.1 ENABLED_SERVICES="web" WEB_PORT="4000"
start_svc web /usr/bin/node /overleaf/services/web/app.mjs

# web-api (port 3000, api mode) — MUST unset WEB_PORT
export LISTEN_ADDRESS=0.0.0.0 ENABLED_SERVICES="api" METRICS_APP_NAME="web-api"
unset WEB_PORT
start_svc web-api /usr/bin/node /overleaf/services/web/app.mjs
unset ENABLED_SERVICES METRICS_APP_NAME
export LISTEN_ADDRESS=127.0.0.1 WEB_PORT="4000"

# All other services (LISTEN_ADDRESS=127.0.0.1)
start_svc chat /usr/bin/node /overleaf/services/chat/app.js
# ... etc

# history-v1 needs NODE_CONFIG_DIR
export NODE_CONFIG_DIR=/overleaf/services/history-v1/config
start_svc history-v1 /usr/bin/node /overleaf/services/history-v1/app.js
unset NODE_CONFIG_DIR

# CEP extras:
start_svc linked-url-proxy /usr/bin/node /overleaf/services/linked-url-proxy/app.mjs
start_svc references /usr/bin/node /overleaf/services/references/app.js
```

### 6. Supervise (stay alive, exit if nginx dies)

```bash
while true; do
  if ! kill -0 $(cat /run/nginx.pid 2>/dev/null || echo 0) 2>/dev/null; then
    echo "ERROR: nginx died"; exit 1
  fi
  sleep 10
done
```

## Required volumes in the Deployment

| Volume | Mount path | Type | Why |
|---|---|---|---|
| entrypoint | /entrypoint | ConfigMap (0755) | The non-root entrypoint script |
| overleaf-secrets-vol | /etc/container_environment | Secret (0400) | Auto-generated secrets (WEB_API_PASSWORD etc.) |
| nginx-conf | /nginx-conf | emptyDir | Rendered nginx config (root owns /etc/nginx) |
| nginx-run | /run | emptyDir | nginx pid file |
| nginx-cache | /var/cache/nginx | emptyDir | nginx cache |
| nginx-body | /var/lib/nginx | emptyDir | nginx body temp dir |
| mongo-data | /var/lib/overleaf + /data/db | PVC/emptyDir | Overleaf data + MongoDB data |

## Security contexts (per container)

All must have `runAsNonRoot: true`, `allowPrivilegeEscalation: false`,
`capabilities.drop: [ALL]`, `seccompProfile: RuntimeDefault`.

| Container | runAsUser | runAsGroup | fsGroup |
|---|---|---|---|
| sharelatex | 33 (www-data) | 33 | 33 |
| mongo | 999 (mongodb) | 999 | — |
| redis | 999 (redis) | 999 | — |

Pod-level: `shareProcessNamespace: true` so the entrypoint can see all processes
via `ps aux` for debugging.
