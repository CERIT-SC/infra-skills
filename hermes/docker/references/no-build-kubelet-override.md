# No-build non-root deployment: kubelet `runAsUser` override + ConfigMap entrypoint

Worked example from deploying Overleaf Community Edition to the CIS-restricted
cluster without building any images. The upstream `sharelatex/sharelatex:latest`
image runs as root (phusion/baseimage `my_init` + runit, nginx on port 80) —
hard-rejected by PodSecurity "restricted". The user declined `docker build`, so
the derived-image approach was unavailable. This pattern made it work.

## The core trick

The kubelet's `securityContext.runAsUser` **overrides** the image's `USER`
directive. CIS admission checks the pod spec, not the image internals. So an
image baked with `USER root` passes admission as long as the manifest sets a
non-zero `runAsUser`. You don't need a non-root *image* — you need a non-root
*container*.

## When it applies

- The upstream image runs as root but its services can be started by a plain
  script (not s6/my_init internals that demand root for process management).
- You can enumerate every writable path the root entrypoint would have created
  / chowned, and supply each as an emptyDir mount.
- `docker build` is unavailable or declined.

If the app's init is deeply coupled to root (e.g. needs `useradd` at runtime,
mounts the docker socket, relies on s6 service supervision), build a derived
image instead — see the main SKILL.md "Derived non-root image" section.

## Overleaf CE case study

### Finding the service UID

```bash
docker create --name ol sharelatex/sharelatex:latest >/dev/null 2>&1
docker cp ol:/etc/passwd /tmp/pw && grep www-data /tmp/pw   # www-data:x:33:33
docker rm ol >/dev/null 2>&1
```

The runit scripts use `/sbin/setuser www-data` to run node services, so the
service UID is 33. Set `runAsUser: 33`, `runAsGroup: 33`, `fsGroup: 33`.

### Replacing my_init + runit with a ConfigMap script

The image's entrypoint is `/sbin/my_init`, which runs scripts in
`/etc/my_init.d/` (make dirs, generate secrets, run migrations, render nginx
config) then starts runit services. Since my_init needs root, replace it
entirely with a bash script mounted from a ConfigMap:

```yaml
# Deployment
command: ["/bin/bash", "/entrypoint/entrypoint.sh"]
# Volume
- name: entrypoint
  configMap:
    name: overleaf-entrypoint
    defaultMode: 0755
# Mount
- name: entrypoint
  mountPath: /entrypoint
```

The script replicates the my_init.d logic (in order): source secrets from a
Secret mount → envsubst nginx config → wait for sidecar DBs → run migrations →
start all node services as background processes → `nginx` foreground.

### Writable paths that need emptyDir mounts

These are root-owned in the image; the non-root container cannot create/write
them. Each needs an emptyDir:

| Path | Why |
|---|---|
| `/run` | nginx PID file |
| `/var/cache/nginx` | nginx cache |
| `/var/lib/nginx` | nginx body/temp (`mkdir() "/var/lib/nginx/body" failed: Permission denied` without it) |
| `/nginx-conf` (custom) | writable dir for rendered nginx.conf + site configs (can't write to `/etc/nginx/`) |
| `/var/lib/overleaf` (subPath on PVC) | app data (compiles, output, history) |

### nginx non-root pitfalls (all hit in practice, in order of discovery)

1. **Can't write `/etc/nginx/nginx.conf`** — render via `envsubst` into an
   emptyDir, then `nginx -c /nginx-conf/nginx.conf`.
2. **`listen 80;`** — non-root can't bind below 1024. Patch with `sed` when
   copying the site config to the writable dir:
   `sed 's/listen         80;/listen         8080 default_server;/'`.
   **`default_server` is required** — see pitfall 5 below.
3. **`user www-data;` directive** — nginx warns "makes sense only if master
   runs with super-user". Strip it: `sed -i 's/^user www-data;//'`.
4. **`/var/lib/nginx/body`** — mkdir fails. Mount emptyDir at `/var/lib/nginx`.
5. **`include` paths still point at root-owned `/etc/nginx/`** — the templated
   `nginx.conf` has `include /etc/nginx/sites-enabled/*;` and
   `include /etc/nginx/conf.d/*.conf;`. Patch them to the writable dir:
   `sed -i 's|/etc/nginx/sites-enabled/|/nginx-conf/sites-enabled/|g'`.
   Also copy `mime.types` and patch its include path.
6. **`default_server` missing** — when multiple site configs are in
   `sites-enabled/` and listen on the same port, nginx picks the first
   alphabetically as default. `clsi-nginx.conf` (c < o) wins, and its
   `location / { return 404; }` catches all traffic. Fix: add `default_server`
   to the app's listen directive (see pitfall 2 above).
7. **`nginx -c /nginx-conf/nginx.conf` blocks** — `daemon off;` in the config
   means nginx runs in foreground. If the entrypoint calls nginx directly, it
   never reaches the service-startup lines. Start nginx in the background:
   `nginx -c /nginx-conf/nginx.conf &`.

### MongoDB replica set init without mongosh

The sharelatex container has no `mongosh` binary. The Overleaf entrypoint needs
to initiate the mongo replset (required for transactions). Use `node` + the
`mongodb` driver from `/overleaf/node_modules/` instead:

```bash
node -e "
const { MongoClient } = require('/overleaf/node_modules/mongodb');
(async () => {
  const c = new MongoClient('mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=5000');
  await c.connect();
  const admin = c.db('admin');
  try { await admin.command({ replSetGetStatus: 1 }); console.log('replset already initiated'); }
  catch (e) { await admin.command({ replSetInitiate: { _id: 'overleaf', members: [{ _id: 0, host: '127.0.0.1:27017' }] } }); }
  for (let i = 0; i < 60; i++) {
    const h = await admin.command({ hello: 1 });
    if (h.isWritablePrimary) { console.log('primary'); break; }
    await new Promise(r => setTimeout(r, 2000));
  }
  await c.close();
})().catch(e => { console.error('replset init failed:', e.message); process.exit(1); });
"
```

### MongoDB 8.0 removed flags

`--noprealloc` and `--nojournal` are both unrecognised in MongoDB 8.0 (`Error
parsing command line: unrecognised option`). Remove them. Journaling is
required for replica sets anyway, so `--nojournal` was wrong regardless.

### Node service CWD pitfall — `@overleaf/settings` loads defaults relative to CWD

Node apps that load settings via `@overleaf/settings` resolve
`config/settings.defaults.js` **relative to `process.cwd()`**, not relative to
the script file. If a supervisor script starts multiple services from a single
CWD (e.g. the migrations dir), each service fails to find its own defaults and
crashes with `TypeError: Cannot read properties of undefined (reading 'url')`
because `settings.apis.v1` is undefined (it only exists in
`services/web/config/settings.defaults.js`, not in the server-ce override).

**Fix:** each service's start wrapper must `cd` into the service's own directory
before `exec node app.mjs`:

```bash
start_svc () {
  local name="$1"; shift
  local app="$1"; local dir=$(dirname "$app")
  (cd "$dir" && exec "$@" >> "/var/log/${name}.log" 2>&1) &
}
```

### Port conflict — web vs web-api both using WEB_PORT

The Overleaf runit scripts start two web processes: `web-overleaf` (frontend,
`WEB_PORT=4000`, `LISTEN_ADDRESS=127.0.0.1`) and `web-api-overleaf` (API,
`LISTEN_ADDRESS=0.0.0.0`, no `WEB_PORT` set → defaults to 3000). If the
entrypoint doesn't `unset WEB_PORT` before starting web-api, both try port 4000
and the second crashes with `EADDRINUSE`. Fix: `unset WEB_PORT` (or set
`WEB_PORT=3000`) before starting web-api.

### Health check path blocked by nginx

The Overleaf nginx config blocks `/health_check` with `return 404` for external
access. If the Kubernetes startup/liveness probe uses `/health_check`, it will
never pass. Use `/login` (returns 200 when the web service is up) as the probe
path instead.

### ConfigMap changes don't trigger pod rollout

When you `helm upgrade` a chart whose only change is to a **ConfigMap** mounted
as a volume, the pod template hash doesn't change. The new ConfigMap is
created but the old pod keeps running with the old content. Always
`kubectl rollout restart deployment/<name>` after `helm upgrade` when a mounted
ConfigMap changed.

### Restricting access — private server, no public registration

Overleaf CE has no env var to disable self-registration. The registration page
(`/register`) is enabled whenever no external auth (LDAP/SAML) is configured.
Two layers needed to make it a private, invite-only server:

1. **`OVERLEAF_ALLOW_PUBLIC_ACCESS=false`** — makes every page require login
   (the `requireGlobalLogin` middleware applies to all routes). Set this as an
   env var in the Deployment. Without it, the site is fully browsable without
   logging in.

2. **Block `/register` at nginx level** — even with the above, `/register` is
   on the login whitelist and returns 200. Add a location block to the rendered
   overleaf.conf to return 403:

   ```bash
   sed -i '/server_name    _;/a\    location /register { return 403; }' /nginx-conf/sites-enabled/overleaf.conf
   ```

3. **Pre-create users via CLI** instead of self-registration:

   ```bash
   kubectl exec deploy/overleaf -c sharelatex -- bash -c \
     'cd /overleaf/services/web && node modules/server-ce-scripts/scripts/create-user.mjs --admin --email=you@example.com'
   ```

   This prints a one-time password-set URL. Only users created this way can log in.

Verified result: `/` → 302 (login redirect), `/login` → 200, `/register` → 403.

### Sidecar layout

All three containers (sharelatex + mongo + redis) in one pod, each with its own
non-zero `runAsUser` (33 / 999 / 999), `allowPrivilegeEscalation: false`,
`capabilities.drop: [ALL]`. The sharelatex entrypoint waits for mongo + redis
on 127.0.0.1 before proceeding. `shareProcessNamespace: true` is optional but
harmless.
