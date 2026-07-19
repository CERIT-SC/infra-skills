# Zero-build non-root adaptation of root-running upstream images

When the cluster's CIS/"restricted" PodSecurity profile rejects an upstream
image that runs as root (no `USER` directive, binds port <1024, uses phusion
`my_init`/runit or similar init systems), you have two options:

1. **Build a derived non-root image** (see the `docker` skill) — `FROM upstream`,
   patch the `USER`, port, and writable dirs at build time. Cleanest, but
   requires a docker build + push.

2. **Zero-build non-root adaptation** — use the upstream image as-is and fix
   everything at the kubelet level. No image build needed. This is the right
   choice when docker builds are blocked or undesirable, or when you want to
   track upstream images by digest without maintaining a derived image.

This reference documents option 2.

## When to use

- The upstream image runs as root (phusion/baseimage, official mongo/redis, etc.)
  and the cluster CIS profile rejects root containers.
- Docker builds are blocked or the user wants to avoid maintaining a derived
  image.
- The app is a monolithic multi-process container (nginx + app servers) that
  needs an injected entrypoint to replace the root init system.

## The technique

### 1. Override UID via kubelet securityContext

The kubelet's `runAsUser` overrides the image's internal `USER` directive. The
container process runs as that UID regardless of what the Dockerfile says.
Admission passes CIS because `runAsNonRoot: true` + `runAsUser: <non-zero>`
satisfies the "restricted" profile.

```yaml
securityContext:
  runAsUser: 33          # must match a UID that exists in the image
  runAsGroup: 33
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
# Pod-level:
securityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
  fsGroup: 33
```

**Match the image's expected UID.** Overleaf's services run as www-data (uid
33). Mongo's entrypoint expects uid 999 (mongodb). Redis expects uid 999. If
the upstream init scripts chown to a specific user, the kubelet UID must match
or the app can't read/write its files.

### 2. Inject a non-root entrypoint via ConfigMap

When the upstream image uses a root-only init system (phusion `my_init`+runit,
s6-overlay, etc.), it won't work as non-root. Replace it with a ConfigMap-mounted
shell script that replicates the essential init steps, then starts the services
directly.

Mount the ConfigMap as a volume with `defaultMode: 0755`:
```yaml
volumes:
  - name: entrypoint
    configMap:
      name: app-entrypoint
      defaultMode: 0755
containers:
  - name: app
    command: ["/bin/bash", "/entrypoint/entrypoint.sh"]
    volumeMounts:
      - name: entrypoint
        mountPath: /entrypoint
```

The entrypoint script must replicate the upstream init scripts' essential steps
(generate secrets, render config templates, make data dirs, run migrations,
wait for dependencies, start services) — but non-root safe.

### 3. Override root-owned writable paths with emptyDir volumes

The upstream image's runtime dirs (`/etc/nginx/`, `/var/lib/nginx/`,
`/run/`, `/var/log/nginx/`) are root-owned. The non-root container can't write
to them. Mount emptyDir volumes at those paths:

```yaml
volumes:
  - name: nginx-conf
    emptyDir: {}
  - name: nginx-body
    emptyDir: {}
  - name: nginx-run
    emptyDir: {}
volumeMounts:
  - name: nginx-conf
    mountPath: /nginx-conf          # writable location for rendered configs
  - name: nginx-body
    mountPath: /var/lib/nginx       # nginx temp dirs
  - name: nginx-run
    mountPath: /run                 # pid files
```

Then render config files into the writable emptyDir and start the service with
`-c /path/to/writable/config`.

### 4. Patch port <1024 to >=1024

Non-root containers can't bind ports below 1024. If the upstream nginx/app
listens on port 80, patch it in the entrypoint:

```bash
sed 's/listen         80;/listen         8080 default_server;/' /etc/nginx/templates/overleaf.conf.template \
  > /nginx-conf/sites-enabled/overleaf.conf
```

The `default_server` keyword matters: if multiple server blocks listen on the
same port, nginx uses the first one alphabetically as default. Add
`default_server` to the one you want to be the catch-all.

### 5. Patch nginx include paths

The upstream `nginx.conf` hardcodes `include /etc/nginx/sites-enabled/*;` which
points to root-owned configs. Patch the includes to point to your writable
emptyDir:

```bash
sed -i 's|/etc/nginx/sites-enabled/|/nginx-conf/sites-enabled/|g' /nginx-conf/nginx.conf
sed -i 's|/etc/nginx/conf.d/|/nginx-conf/conf.d/|g' /nginx-conf/nginx.conf
sed -i 's|/etc/nginx/mime.types|/nginx-conf/mime.types|g' /nginx-conf/nginx.conf
cp /etc/nginx/mime.types /nginx-conf/mime.types 2>/dev/null || true
```

### 6. Run nginx in background

nginx.conf templates typically have `daemon off;` which makes nginx block the
foreground. In a custom entrypoint that starts multiple processes, run nginx in
the background:

```bash
nginx -c /nginx-conf/nginx.conf &
```

### 7. Strip `user` directive

The `user www-data;` directive in nginx.conf is meaningless when not running as
root and produces a warning. Strip it:

```bash
sed -i 's/^user www-data;//' /nginx-conf/nginx.conf
```

## Sidecar databases (Mongo + Redis) in the same pod

When the app needs MongoDB and Redis but the user wants no external components,
run them as sidecars in the same pod. Both official images run as root by
default but have non-root users inside (mongo: uid 999, redis: uid 999).

**MongoDB**: run `mongod` directly (not via the entrypoint) with `--replSet`
for transaction support. The replica set must be initiated after mongod starts
— use a node script (the sharelatex container has `mongosh` missing but has
the `mongodb` npm driver) or a sidecar init.

**Redis**: run `redis-server --bind 127.0.0.1 --port 6379` directly.

## Known pitfalls

- **`mongosh` missing**: the sharelatex image doesn't include `mongosh`. Use
  `node -e` with the `mongodb` driver at `/overleaf/node_modules/mongodb` to
  initiate the replica set and check primary status.
- **MongoDB 8.0 removed `--noprealloc` and `--nojournal`**: these options cause
  `Error parsing command line: unrecognised option`. Remove them. Journaling is
  required for replica sets anyway.
- **`settings.apis.v1` undefined**: the Overleaf web app accesses
  `settings.apis.v1.url` which comes from `config/settings.defaults.js`. This
  file is loaded relative to CWD. If the entrypoint starts services from the
  wrong directory, defaults aren't found and `apis.v1` is undefined. Always
  `cd` into the service directory before starting it.
- **Port conflicts (web vs web-api)**: Overleaf runs two web processes — web
  (frontend, port 4000) and web-api (api, port 3000). Both use `WEB_PORT` env
  var. Unset it for web-api so it defaults to 3000.
- **nginx `default_server`**: when multiple server blocks listen on the same
  port, nginx picks the first alphabetically as default. Add
  `default_server` to the one you want as catch-all.
- **ConfigMap changes don't trigger rollout**: Helm doesn't include ConfigMap
  content in the pod template hash. After `helm upgrade` with only ConfigMap
  changes, `kubectl rollout restart deployment/<name>` to pick up the new
  content.
- **`write_file` YAML validator rejects Helm templates**: the `write_file` tool
  runs a YAML linter that rejects files starting with `{{-`. Use `terminal`
  with a heredoc (`cat > file <<'EOF'`) to create Helm template files that
  start with template directives.
- **`patch` tool YAML validator also rejects Helm templates**: same issue.
  Use `terminal` with `sed`/`python3` for edits to Helm template files.
- **Startup probe path**: Overleaf's nginx blocks `/health_check` with a 404.
  Use `/login` (returns 200 when web is up) for the startup/liveness probe.
- **CEP-specific: `overleaf.conf` is a template**: the CEP version moved
  `overleaf.conf` to `overleaf.conf.template` (needs envsubst for
  `GIT_BRIDGE_HOST` etc.). Render it in the entrypoint instead of copying.
- **CEP-specific: `MAX_UPLOAD_SIZE` envsubst**: the CEP nginx.conf template uses
  `${MAX_UPLOAD_SIZE}m`. Add `MAX_UPLOAD_SIZE` to the envsubst variable list or
  nginx fails with `invalid value`.
- **CEP-specific: `GITHUB_TOKEN_CIPHER_PASSWORD`**: the CEP `github-sync` module
  requires this secret to encrypt access tokens. Without it, the web service
  crashes with `cipherPasswords['OL_CEP-v3'] is missing`. Add to Secret +
  Deployment env vars.
- **clsi-nginx port conflict (502 on compile output)**: in the original Docker
  setup, overleaf nginx listens on 80 and clsi-nginx listens on 8080 (different
  ports). When patching both to 8080 for non-root, overleaf's `proxy_pass
  http://127.0.0.1:8080` (meant for clsi-nginx) hits itself, creating a proxy
  loop that exhausts `worker_connections` and returns 502 for PDF/log output
  files. Fix: put clsi-nginx on a separate port (8081) and update overleaf's
  proxy_pass directives: `sed 's|127.0.0.1:8080|127.0.0.1:8081|g'`.
- **history-v1 `NODE_CONFIG_DIR`**: the history-v1 service uses the `node-config`
  package (not `@overleaf/settings`) to load config from a directory specified by
  `NODE_CONFIG_DIR`. The runit script sets it inline
  (`NODE_CONFIG_DIR=/overleaf/services/history-v1/config exec node ...`). A
  custom entrypoint must `export NODE_CONFIG_DIR=...` before starting
  history-v1, then `unset` it. Without it, history-v1 crashes:
  `TypeError: Cannot read properties of undefined (reading 'uri')` and project
  creation fails with 500.
- **`STAGING_PASSWORD` / `V1_HISTORY_PASSWORD` mismatch (401 on project
  creation)**: project-history sends `V1_HISTORY_PASSWORD` to history-v1, but
  history-v1 authenticates against `STAGING_PASSWORD` (mapped via
  `custom-environment-variables.json`). If both are different random values
  (which they will be if generated independently in a Helm Secret), history-v1
  returns 401 and project creation fails with "Something went wrong." Fix:
  generate the password once and assign it to both keys:
  ```yaml
  {{- $staging := randAlphaNum 32 }}
  stringData:
    STAGING_PASSWORD: {{ $staging | quote }}
    V1_HISTORY_PASSWORD: {{ $staging | quote }}
  ```
  This is a general Helm pattern: when two services share a secret but read it
  via different env var names, define it as a single Helm variable and assign to
  both keys. Never use two independent `randAlphaNum` calls for keys that must
  be equal — Helm re-evaluates each call independently.
- **CEP-specific: SMTP/email config**: email is only activated when
  `OVERLEAF_EMAIL_FROM_ADDRESS` is set. For a no-auth relay (e.g.
  `relay.muni.cz:25`), set: `OVERLEAF_EMAIL_DRIVER=smtp`,
  `OVERLEAF_EMAIL_SMTP_HOST`, `OVERLEAF_EMAIL_SMTP_PORT=25`,
  `OVERLEAF_EMAIL_SMTP_SECURE=false`, `OVERLEAF_EMAIL_SMTP_IGNORE_TLS=true`.
  Do NOT set `OVERLEAF_EMAIL_SMTP_USER`/`OVERLEAF_EMAIL_SMTP_PASS` — their
  absence skips the auth block entirely.
