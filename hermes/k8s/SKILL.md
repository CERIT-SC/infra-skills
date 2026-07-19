---
name: k8s
description: Use when writing or editing any Kubernetes manifest or Helm template for this cluster — Deployments, StatefulSets, Jobs, CronJobs, Services, ingress (HTTPRoute, Gateway, IngressRoute), NetworkPolicy, cert-manager Certificates, and stateful instance CRDs for CloudNativePG (Postgres), Dragonfly (Redis), or OpenSearch. Covers the mandatory pod and container security contexts, resource requirements, three ingress methods with HTTP→HTTPS redirect and TLS, NetworkPolicy rules (ingress-only, always with explicit ports), and how to wire up stateful operator instances with their matching policies. Read `k8s-cluster-environment` alongside this skill — it explains why these rules exist.
---

# Kubernetes Manifests

This skill is the rulebook for every Kubernetes manifest in this environment. The companion skill `k8s-cluster-environment` covers the constraints these rules respond to.

**An MCP server is connected** that can generate, validate, and patch these manifests, and can supply working example instances for the stateful operators. Prefer it for full examples — especially for CNPG / Dragonfly / OpenSearch. For schema-level questions ("what fields does this CRD have?"), `kubectl explain <kind>` and `kubectl explain <kind>.<field> --recursive` work and are faster.

For deploying pre-built web apps whose upstream repo ships its own Dockerfile (e.g. element-web), see `references/element-web-deploy.md` — covers the shipped multi-stage Dockerfile, the runtime `config.json` override mechanism (entrypoint re-copies `/app/config*.json` → served dir, so the homeserver URL is a ConfigMap concern, not a rebuild), and the securityContext UID-matching pitfall (`nginx-unprivileged` = 101, not 1000).

## Auth

`kubectl` and `helm` are pre-authenticated. **Do not** run connectivity, auth, or capability tests. The default namespace is preconfigured; do not pass `-n` flags and do not set `metadata.namespace` in manifests.

## Pod security context — required on every workload

Required on every Deployment / StatefulSet / Job / CronJob:

```yaml
securityContext:
  fsGroupChangePolicy: OnRootMismatch
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
  fsGroup: 1000            # required when mounting ephemeral or non-NFS PVCs (see note)
```

### fsGroup for ephemeral / non-NFS volumes

When a pod mounts an **ephemeral** volume (`emptyDir`) or a **non-NFS** PVC (any
block/filesystem PVC backed by the cluster's default storage class), you **must**
set `fsGroup` to the same GID the container runs as (i.e. the same value as
`runAsGroup` on the container's `securityContext`). Without it the mounted
volume is owned by root, so the non-root container cannot write to it and fails
at runtime with permission-denied errors.

- NFS volumes ignore `fsGroup` (the NFS server enforces ownership), so this is
  only needed for ephemeral and cluster-provisioned PVCs.
- `fsGroupChangePolicy: OnRootMismatch` (already required above) keeps the
  kubelet from recursively `chown`-ing the whole volume on every pod start — it
  only recurses when the root dir's owner doesn't already match `fsGroup`.

## Container security context — required on every container

Required on every container, including init containers:

```yaml
securityContext:
  runAsUser: 1000          # any non-zero UID; must match the Dockerfile USER
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

**Match the image's `USER`.** `1000` is a starting point, not a universal
value. The container must run as the same UID the image expects, or it fails
at runtime (can't write its pid/cache dir, can't bind its port). Read the
Dockerfile's `USER` line and set `runAsUser`/`runAsGroup`/`fsGroup` to match:
`nginxinc/nginx-unprivileged` = **101**, official `node` images = 1000,
distroless = 65532. The `fsGroup` must equal the container GID for
non-root-writable volume mounts.

Recommended where the app supports it: `readOnlyRootFilesystem: true` with explicit `emptyDir` volumes mounted at writable paths.

## Resources — always set

Every container must declare `resources.requests` and `resources.limits`. **`limits.cpu` must be at least `1`.** Reasonable starting point for a small web service:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "1"
    memory: "512Mi"
```

## Image references

Reference images by **digest**, not by tag, in workload specs:

```yaml
image: cerit.io/ai-karel/myapp@sha256:abc123...
```

The `:dev` tag is for the push; manifests use the digest so rollouts are reproducible.

## Exposed-app Helm conventions

When a Helm chart exposes an application (any ingress method), the chart must follow these conventions.

### Hostname resolution (FQDN vs. short host)

The chart takes a `host` value and resolves it to a full hostname with this rule:

- If the value is already an **FQDN** (contains a dot), use it **verbatim**.
- If it's a **short host** (no dot), expand it to the sane default:
  `<host>-<release-namespace>.dyn.cloud.e-infra.cz`

**The separator between host and namespace is a HYPHEN, not a dot.** The shared
`traefik-gateway` serves `*.dyn.cloud.e-infra.cz` — a single-label wildcard. A
dot-separated form like `<host>.<namespace>.dyn.cloud.e-infra.cz` introduces an
extra label (`<namespace>`) before `dyn.cloud.e-infra.cz`, which the wildcard
does **not** cover, so TLS/DNS will fail. Use `<host>-<namespace>` so the entire
left-of-suffix part is one DNS label.

- ✅ `elab-personal-cerituser-ns.dyn.cloud.e-infra.cz` (one label before the suffix)
- ❌ `elab.personal-cerituser-ns.dyn.cloud.e-infra.cz` (two labels — forbidden)

Define a helper so the ingress, the Service, and `NOTES.txt` all use the same resolved value. In `templates/_helpers.tpl`:

```yaml
{{/*
Resolve the externally-visible hostname.
- FQDN (contains a dot) → used as-is.
- Short host → <host>-<namespace>.dyn.cloud.e-infra.cz (HYPHEN, not dot!)
*/}}
{{- define "app.host" -}}
{{- if contains "." .Values.host -}}
{{- .Values.host -}}
{{- else -}}
{{- printf "%s-%s.dyn.cloud.e-infra.cz" .Values.host .Release.Namespace -}}
{{- end -}}
{{- end -}}
```

Reference it everywhere a hostname is needed: `{{ include "app.host" . }}`.

### Writing Helm template files — the YAML validator pitfall

The `write_file` and `patch` tools run a YAML syntax validator on `.yaml` files.
Helm templates that **start with** `{{-` (the common strip-whitespace prefix,
e.g. `{{- if .Values.x }}` or `{{- define ... }}`) fail this validator with
`YAMLError: while parsing a flow node / expected the node content, but found '-'`.
The validator sees `{{-` and tries to parse it as YAML, which it isn't.

**Workaround:** create template files that begin with `{{-` via a terminal
heredoc instead of `write_file`/`patch`:

```bash
cat > templates/pvc.yaml <<'EOF'
{{- if .Values.persistence.enabled }}
apiVersion: v1
kind: PersistentVolumeClaim
...
EOF
```

Files that start with a plain YAML key (e.g. `apiVersion: v1` at column 0, with
`{{-` only deeper inside) pass the validator fine and can use `write_file`
normally. The blocker is specifically a `{{-` as the **first non-whitespace
content** of the file.

### ConfigMap changes don't trigger pod rollout

When you `helm upgrade` a chart whose only change is to a **ConfigMap** mounted
as a volume (not an env var), the pod template hash doesn't change, so the
Deployment keeps running the old pod with the old ConfigMap content. The new
ConfigMap is created in the cluster, but no pod mounts it until a restart.

**Fix:** after any `helm upgrade` that touches a mounted ConfigMap, force a
rollout:

```bash
helm upgrade --install my-release ./chart --set ...
kubectl rollout restart deployment/<name>
```

This is the single most common reason a chart "deploys successfully" but the app
still shows old behavior after the upgrade.

### Verification: `helm lint` + `helm template`, not `yarn run lint`

The post-edit verification harness may ask for `yarn run lint` / `yarn run
format` after editing Helm chart templates. Those commands are the monorepo's
JS/TS linters and do not apply to Helm chart files (`.yaml` templates, `.tpl`
helpers, bash inside ConfigMaps). The correct verification for Helm charts:

```bash
helm lint <chart>                                    # 0 charts failed
helm template <release> ./<chart> --set <key>=test   # renders without errors
helm template <release> ./<chart> --set <key>=test   # pipe to yaml.safe_load_all
  | python3 -c "import sys,yaml;print(f'{len(list(yaml.safe_load_all(sys.stdin)))} docs OK')"
kubectl get pods -l app.kubernetes.io/name=<name>    # live pod status
```

Run `helm lint` + `helm template` + `kubectl get pods`, state that the JS/TS
linters don't apply to the changed file types, and report the Helm verification
results. Do NOT skip verification — the harness wants real evidence, just the
correct kind for the file type.

### nginx non-root pitfalls (multiple server blocks, `default_server`)

When rendering nginx config into a writable volume (because `/etc/nginx/` is
root-owned), if multiple site config files are in the same `sites-enabled/`
dir and listen on the same port, nginx uses the **first server block
alphabetically** as the default. A catch-all `server_name _;` block in
`overleaf.conf` loses to `clsi-nginx.conf` (c < o) and all traffic hits the
wrong vhost (404). Fix: add `default_server` to the app's listen directive:

```bash
sed 's/listen         80;/listen         8080 default_server;/' /etc/nginx/sites-enabled/overleaf.conf \
  > /nginx-conf/sites-enabled/overleaf.conf
```

Also: the `include` directives in the templated `nginx.conf` still point at
`/etc/nginx/sites-enabled/*` — patch them to the writable dir:
`sed -i 's|/etc/nginx/sites-enabled/|/nginx-conf/sites-enabled/|g'`.

### Node service CWD pitfall (`@overleaf/settings` and similar)

Node apps that load settings via a package like `@overleaf/settings` resolve
`config/settings.defaults.js` **relative to `process.cwd()`**, not relative to
the script file. If a supervisor script starts multiple services from a single
CWD (e.g. the migrations dir), each service fails to find its own defaults and
crashes with `TypeError: Cannot read properties of undefined (reading 'url')`.

**Fix:** each service's start wrapper must `cd` into the service's own directory
before `exec node app.mjs`:

```bash
start_svc () {
  local name="$1"; shift
  local app="$1"; local dir=$(dirname "$app")
  (cd "$dir" && exec "$@" >> "/var/log/${name}.log" 2>&1) &
}
```

### Services using `node-config` (not `@overleaf/settings`)

Some services (e.g. Overleaf's history-v1) use the `node-config` npm package
instead of `@overleaf/settings`. `node-config` reads config files from a
directory specified by the `NODE_CONFIG_DIR` env var, not from CWD. The upstream
runit script sets it inline. A custom entrypoint must `export NODE_CONFIG_DIR`
before starting that service, then `unset` it for the next one. Without it, the
service crashes with `TypeError: Cannot read properties of undefined` on a
config field.

### Shared-secret keys that must be equal (Helm pattern)

When two internal services share a secret but read it via **different env var
names** (e.g. project-history sends `V1_HISTORY_PASSWORD` to history-v1, which
authenticates against `STAGING_PASSWORD`), generating each independently with
`randAlphaNum` produces mismatched values → 401 at runtime. Define the secret
as a single Helm variable and assign it to both keys:

```yaml
{{- $staging := randAlphaNum 32 }}
stringData:
  STAGING_PASSWORD: {{ $staging | quote }}
  V1_HISTORY_PASSWORD: {{ $staging | quote }}
```

Never use two independent `randAlphaNum` calls for keys that must be equal.

### nginx multi-server-block port conflicts (502 on proxied output files)

When a monolithic nginx image has **two server blocks** that both need to listen
on a non-root port (e.g. overleaf on 8080 + clsi-nginx on 8080), and one block
`proxy_pass`es to the other's port, putting both on the **same port** creates a
proxy loop: the proxy hits itself, exhausts `worker_connections`, and returns
502. This surfaces as "502 for PDF/log output" even though the app itself
responds fine.

**Fix:** put the secondary server block on a different port (e.g. 8081) and
update the primary block's `proxy_pass` directives to match:

```bash
sed 's/listen 8080;/listen 8081;/' clsi-nginx.conf > /nginx-conf/sites-enabled/clsi-nginx.conf
# In overleaf.conf, redirect proxy_pass from 8080 to 8081:
sed 's|127.0.0.1:8080|127.0.0.1:8081|g' overleaf.conf > /nginx-conf/sites-enabled/overleaf.conf
```

If the chart accepts a username/password in `values.yaml` (for app auth or Traefik basic auth), it must **validate they are non-empty and fail the render** if they aren't — never deploy an app with blank credentials. Use `required`:

```yaml
{{- $user := required "auth.username must be set" .Values.auth.username -}}
{{- $pass := required "auth.password must be set" .Values.auth.password -}}
```

Put these near the top of the template that consumes them (or in `_helpers.tpl`) so `helm install`/`helm template` aborts early with a clear message. Apply this only when credentials are actually part of the values — apps using their own external auth (OIDC, etc.) don't need it.

### NOTES.txt — print where the app landed

Every exposed-app chart includes `templates/NOTES.txt` that prints, after install, the URL the app is reachable at — and any auth credentials the chart set. Example:

```
{{- /* templates/NOTES.txt */ -}}
{{ .Chart.Name }} is deployed.

  URL:  https://{{ include "app.host" . }}/

{{- if .Values.auth.username }}

  Basic auth credentials (store these somewhere safe):
    username: {{ .Values.auth.username }}
    password: {{ .Values.auth.password }}
{{- end }}
```

Only print credentials the chart itself manages. If auth is handled by the application's own system (no credentials in values), print just the URL and a note to log in with the app's own account.

## Authentication for web-exposed services

Every web-exposed app must require authentication unless the task says otherwise. Preference order:

1. **The application's own authentication** — enable/configure it. Always first choice.
2. **Traefik middleware via `IngressRoute`** — when the app has no usable auth of its own.

**Do not use an nginx sidecar (or any reverse-proxy sidecar) for authentication.**

For Traefik basic auth, generate the credential with Helm's `htpasswd` function (see below), store it in a Secret, reference it from a `Middleware`, and attach the middleware to the `IngressRoute`:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: app-auth
spec:
  basicAuth:
    secret: app-basic-auth        # Secret with an `users` (htpasswd) key
---
# on the IngressRoute route:
#   middlewares:
#     - name: app-auth
```

For SSO/forward-auth scenarios, use a `forwardAuth` middleware pointing at the auth service instead. The middleware approach requires the `IngressRoute` ingress method — basic/forward auth middlewares are Traefik CRDs and aren't available through plain Gateway API `HTTPRoute`s.

### OIDC via oauth2-proxy (forward-auth)

When fronting a service with oauth2-proxy + an OIDC provider, set `--oidc-issuer-url` to the issuer **base URL** only — oauth2-proxy appends `/.well-known/openid-configuration` itself. Passing the full discovery URL causes a doubled path and a 404 at startup.

**Custom OIDC claims as headers (v7.14+):** When the backend needs OIDC claims beyond the standard `email`/`user`/`groups`/`preferred_username` (e.g. `given_name`, `family_name`), use oauth2-proxy's **alpha config** (`--alpha-config=/path/to/config.yaml`) with `additionalClaims` + `injectRequestHeaders`. Every injected header must also be listed in the Traefik `forwardAuth.authResponseHeaders` — Traefik silently drops unlisted headers. See `references/oauth2-proxy-oidc.md` for the full alpha config template, deployment args, and forwardAuth header list.

## Ingress

Pick **one** method per service. **HTTP→HTTPS redirect is required** in all three.

### a) Gateway API for `*.dyn.cloud.e-infra.cz` hostnames (simplest path)

Create only an `HTTPRoute`. Reference the shared upstream gateway in `kube-system`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: kube-system
      sectionName: websecure
  hostnames:
    - app.dyn.cloud.e-infra.cz
  rules:
    - backendRefs:
        - name: app
          port: 8080
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-redirect
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: kube-system
      sectionName: web
  hostnames:
    - app.dyn.cloud.e-infra.cz
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
```

The shared gateway defines listeners `web` and `websecure`. Assume it exists with those listeners — do not query it.

### b) Gateway API for any other hostname (custom domain)

The shared `traefik-gateway` only serves `*.dyn.cloud.e-infra.cz`. For other hostnames, create your own `Gateway` in this namespace. It must define the hostname on its listeners and carry the cert-manager annotation.

**Gateway listener ports are always 8000 (web/HTTP) and 8443 (websecure/HTTPS), regardless of what ports the application uses.** The Gateway is a proxy that terminates external traffic on its own ports and forwards to the application Service port via the HTTPRoute backendRef. The two are independent — never use 80/443 on Gateway listeners on this cluster.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-gateway
spec:
  gatewayClassName: traefik
  listeners:
    - name: web
      protocol: HTTP
      port: 8000
      hostname: app.example.org
    - name: websecure
      protocol: HTTPS
      port: 8443
      hostname: app.example.org
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-tls
```

Attach two `HTTPRoute`s: one on `web` that redirects to HTTPS (301), one on `websecure` with the real backend rules. The HTTPRoute `backendRefs` port is the **application Service port** (e.g. 8080, 80, 8008) — it is independent of the Gateway listener ports. The gateway is reachable only from inside this namespace.

### c) Traefik `IngressRoute` (alternative, classic Traefik CRD)

Requires:

1. Two annotations on the `IngressRoute`:
   ```yaml
   annotations:
     external-dns.alpha.kubernetes.io/target: kuba-lb.cloud.e-infra.cz
     kubernetes.io/ingress.class: traefik
   ```
2. An **explicit cert-manager `Certificate`** that produces the TLS Secret referenced by the `IngressRoute`. Use `letsencrypt-gateway` as the ClusterIssuer:
   ```yaml
   apiVersion: cert-manager.io/v1
   kind: Certificate
   metadata:
     name: app-tls
   spec:
     secretName: app-tls
     issuerRef:
       name: letsencrypt-gateway
       kind: ClusterIssuer
     dnsNames:
       - app.example.org
   ```
3. HTTP→HTTPS redirect via a Traefik `Middleware`:
   ```yaml
   apiVersion: traefik.io/v1alpha1
   kind: Middleware
   metadata:
     name: redirect-https
   spec:
     redirectScheme:
       scheme: https
       permanent: true
   ```
   Referenced from a separate `IngressRoute` on the HTTP entrypoint. The real traffic `IngressRoute` lives on `websecure` and references the Secret produced by the `Certificate`.

## Multi-component Helm charts with crosslinked secrets

When a stack has multiple components that share secrets (e.g. Synapse + Postgres
+ Element Web + a provisioner app), consolidate all flat manifests into a
single Helm chart. Define each secret once in `values.yaml` and propagate it to
every consuming component via template helpers — so changing a value in one
place updates all components on the next `helm upgrade`.

### Directory structure

Organize templates by component, not by kind:

```
chart/
├── Chart.yaml
├── values.yaml              # all secrets + config defined once
├── templates/
│   ├── _helpers.tpl          # hostname resolution, cross-component helpers
│   ├── NOTES.txt
│   ├── database/            # CNPG cluster, db-auth secret, netpol
│   ├── synapse/             # config secret, deployment, service, ingress, netpol
│   ├── element-web/         # configmap, deployment, service, ingress, netpol
│   └── provisioner/        # configmap, secret, deployment, service, ingress, netpol
```

### Crosslinking pattern

1. **Define the secret once** in `values.yaml`:
   ```yaml
   synapse:
     db:
       password: "shared-db-password"
     oidc:
       clientSecret: "shared-oidc-secret"
     appservice:
       asToken: "shared-as-token"
   ```

2. **Reference it from every consuming template** — the CNPG basic-auth Secret,
   the Synapse homeserver.yaml (inside a Secret), and the provisioner Secret all
   pull from the same `.Values.synapse.db.password` / `.Values.synapse.oidc.clientSecret`
   / `.Values.synapse.appservice.asToken`.

3. **Use `_helpers.tpl` for derived values** that multiple components need (e.g.
   the Synapse hostname, which appears in the Synapse ingress, element-web's
   config.json, the provisioner's HS_URL, the appservice namespace regex, and the
   signing key filename). Define a helper once, call it everywhere:
   ```
   {{ include "matrix.synapseHost" . }}
   ```

4. **Annotate crosslinks in comments** — each template that consumes a shared
   secret should have a `# CROSSLINK:` comment naming the other template(s) that
   use the same value, so future edits know to check both sides.

### Validating crosslinks after rendering

After `helm template`, grep the rendered output to confirm each shared secret
appears in exactly the expected number of places:

```sh
OUTPUT=$(helm template my-release ./chart --namespace my-ns)
echo "DB password count (expect 2): $(echo "$OUTPUT" | grep -c 'shared-db-password')"
echo "OIDC secret count (expect 2): $(echo "$OUTPUT" | grep -c 'shared-oidc-secret')"
echo "AS token count (expect 2): $(echo "$OUTPUT" | grep -c 'shared-as-token')"
echo "Synapse hostname count (expect >10): $(echo "$OUTPUT" | grep -c 'synapse-my-ns.dyn')"
```

See `references/multi-component-helm-chart.md` for a full worked example (the
Matrix stack: Synapse + CNPG + Element Web + provisioner, 14 flat manifests →
1 chart, 25 rendered resources).

## htpasswd in Helm

When generating htpasswd-encoded credentials in Secrets, **only** use Helm's built-in `htpasswd` template function. Do not shell out, do not pre-compute hashes, do not use any other method.

```yaml
stringData:
  auth: {{ htpasswd .Values.basicAuth.user .Values.basicAuth.password | quote }}
```

---

# NetworkPolicy — required for every pod that receives traffic

**Every workload that receives network traffic must have a NetworkPolicy.** That includes the application (if anything connects to it), every stateful instance, and any helper pod that exposes a port. The cluster behaves as default-deny in practice once any policy selects a pod; missing policies usually surface as "works locally, hangs in the cluster."

## When NOT to create a NetworkPolicy

Do **not** create a NetworkPolicy for pods that have no inbound network communication. Concretely, skip the policy when **all** of the following are true:

- The pod has no `Service` pointing at it.
- No container in the pod declares a `ports:` entry (no `containerPort`).
- Nothing in the cluster needs to reach the pod by name or selector.

Typical examples: one-shot `Job`s that run a script and exit, batch workers that only make outbound calls (pull from a queue, push to a database), cron jobs that do maintenance. These pods talk *out*, not *in* — and since this environment doesn't use egress policies, they need no NetworkPolicy at all.

If you're unsure, ask: "Does anything in the cluster initiate a connection to this pod?" If no, skip the policy. Adding one anyway doesn't break anything, but it's dead config that misleads future readers.

## Hard rules

- **Always target specific pods** with `podSelector`. Never a policy selecting all pods.
- **Always specify ports** on every rule. **No portless rules.** A rule without `ports:` opens everything for the selected peers, defeating the purpose.
- **Always specify `protocol`** alongside the port — almost always `TCP`.
- **Ingress-only.** Do not write egress policies. Getting egress right is too easy to get wrong (DNS, sidecars, ACME callbacks, registry pulls) — the cluster does not require them.
- **For ingress controllers**: allow ingress from `kube-system` on the application's HTTP port **and** on `TCP/8089` for the cert-manager ACME HTTP-01 challenge. Without :8089, certificates will never issue.

## Application NetworkPolicy template

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-netpol
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: TCP              # application HTTP port
          port: 8080
        - protocol: TCP              # cert manager acme challenge
          port: 8089
```

Per-dependency policies belong on the **dependency's** NetworkPolicy, not on the app's.

---

# Stateful dependencies

For databases, caches, and search engines, **always use the cluster's pre-installed operators** by creating an instance CRD in this namespace. Never install operators yourself. Never install upstream charts (Bitnami, official images). Never run engines as sidecars.

You cannot exec into the operator pods, read their logs, or get the raw CRD objects — but `kubectl api-resources` confirms what's installed and `kubectl explain` gives you the schema. Use the connected MCP server for working instance examples.

### When sidecars are acceptable (monolithic / minimal deployments)

The "never run engines as sidecars" rule above assumes a production multi-replica
deployment where operator-managed instances give you HA, backups, and monitoring
for free. There are two situations where running the DB/cache as a sidecar in the
app pod is the right call:

1. **The app is a single-replica monolith** (e.g. Overleaf CE, which bundles
   nginx + ~11 node microservices in one container via runit) and the user asks
   for minimal deployment with no external components. A sidecar mongo + redis
   in the same pod is simpler than 3 separate operator instances + 3 networkpolicies.
2. **The upstream image is root-running** and you need the DB in the same
   `shareProcessNamespace` pod so the app container can reach it on 127.0.0.1
   without a Service.

In these cases, run the official upstream images (mongo, redis) as sidecar
containers with their own non-zero `runAsUser` (mongo=999, redis=999) and let
the app container's entrypoint wait for them on localhost before starting.
See `references/zero-build-nonroot-adaptation.md` for the
full Overleaf CE worked example (root image → non-root sidecar pod, zero builds).

| Need | CRD | Operator namespace | Default port(s) |
|---|---|---|---|
| PostgreSQL | CloudNativePG `Cluster` | `cloudnativepg` | 5432 (clients), 8000 (manager), 9187 (metrics) |

See `references/cnpg-operator.md` for confirmed spec fields, the `managed.roles` + basic-auth `passwordSecret` pattern for app roles, the three auto-created `-r`/`-ro`/`-rw` Services (apps connect to `<name>-rw`), the `cluster` short-name collision pitfall, and a working CIS-compliant instance spec.

| Redis-compatible cache | Dragonfly `Dragonfly` | `dragonfly-operator` | 6379 (clients + metrics via INFO; or a separate metrics port if configured) |

See `references/dragonfly-operator.md` for confirmed spec fields, the pod-label pitfall (Dragonfly uses `app: <name>`, NOT `app.kubernetes.io/instance`), minimum-memory requirement (512Mi), and a working CIS-compliant instance spec.
| Search | OpenSearch `OpenSearchCluster` | `opensearch-operator` | 9200 (HTTP + metrics), 9300 (transport) |
| MySQL / MariaDB | MariaDB `MariaDB` (short `mdb`, group `k8s.mariadb.com/v1alpha1`) | `mariadb-system` | 3306 (clients), 9104 (metrics, opt-in via `spec.metrics`) — **always render `spec.metrics.enabled` explicitly**; omitting it defaults to enabled and the operator creates an exporter pod without a security context, which PodSecurity "restricted" forbids. See `references/mariadb-operator.md`. |

Use MariaDB for apps with a **MySQL-hardcoded DB layer** (e.g. eLabFTW, whose `Db.php` builds a `mysql:host=...` PDO DSN) — CloudNativePG is PostgreSQL-only. See `references/mariadb-operator.md` for confirmed spec fields and companion CRDs; `kubectl explain mariadb.spec --recursive` for the full schema. Note: apps written for MySQL 8.x may need SQL compatibility patches to run on MariaDB — see the `elabftw` skill's `references/mariadb-compatibility.md` for the eLabFTW case study (five MySQL-only features: `->>`, `MEMBER OF`, `CAST AS JSON`, `ANY_VALUE`, version gate).

**Pitfall — MySQL-8-only SQL breaks on MariaDB.** Apps written/tested against
MySQL 8.x (eLabFTW's own docker-compose ships `mysql:8.4`) may use SQL features
MariaDB doesn't implement — the JSON operators `->`/`->>`, `MEMBER OF`,
`CAST(... AS JSON)`, the aggregate `ANY_VALUE()`, and version-string gates that
parse `PDO::ATTR_SERVER_VERSION` (MariaDB `11.4` → first char `1` → `< 8` →
throws). They fail at runtime with `1064 ... near '>>...'` or
`1305 FUNCTION ... ANY_VALUE does not exist`. Before pointing a MySQL app at a
`MariaDB` CRD, grep its SQL for those constructs and convert to the portable
`JSON_EXTRACT`/`JSON_UNQUOTE`/`JSON_CONTAINS`/`JSON_OVERLAPS`/`MAX()` forms.
Full operator table, portable replacements, and reproduction recipe in
`references/mariadb-json-compat.md`.

Each instance gets its own NetworkPolicy with ingress from:

1. **App pods** in this namespace, on the engine's client port.
2. **The operator's namespace**, on the engine's client port (and CNPG manager port).
3. **`cattle-monitoring-system`**, on the metrics port — so Prometheus can scrape.
4. **Same-cluster pods** for engines that need intra-cluster coordination (CNPG on 8000).

### App-vs-DB startup race — order the apply

A freshly-created DB instance (CNPG, MariaDB, OpenSearch) takes 30-60s to
initialize and become Ready. If you `kubectl apply` the app Deployment in the
same batch as the DB CRD, the app starts first, fails to connect to the DB's
Service (`Connection refused`), and enters CrashLoopBackOff before the DB is
up. This is the single most common failure when deploying an app + its DB
together.

**Fix — apply in order, waiting for DB Ready between steps:**

```
kubectl apply -f <db-secret>.yaml -f <db-crd>.yaml
kubectl wait cluster.postgresql.cnpg.io/<name> --for=condition=Ready --timeout=180s
kubectl apply -f <app-deployment>.yaml
```

If the app already crashed before the DB was ready, the DB is now up so just
delete the app pod to force a reconnect:

```
kubectl delete pod -l app=<name>
```

(The Deployment recreates it; it connects to the now-Ready DB.) For a permanent
fix on rebuilds, add an init container that waits for the DB Service to answer.

## CloudNativePG NetworkPolicy

CNPG instance pods need to talk to each other on both 5432 (PostgreSQL
replication) and 8000 (manager protocol — replication, failover coordination).
The CNPG operator (cloudnativepg namespace) also needs both ports. Since both
sources need both ports, they share a single rule with two `from` peers:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-db-netpol
spec:
  podSelector:
    matchLabels:
      cnpg.io/cluster: app-db
  policyTypes: [Ingress]
  ingress:
    # app pods → Postgres
    - from:
        - podSelector:
            matchLabels:
              app: my-app
      ports:
        - protocol: TCP
          port: 5432
    # CNPG operator + intra-cluster replicas → Postgres :5432 and manager :8000.
    # Both sources need both ports: 5432 for replication, 8000 for manager protocol.
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cloudnativepg
        - podSelector:
            matchLabels:
              cnpg.io/cluster: app-db
      ports:
        - protocol: TCP
          port: 5432
        - protocol: TCP
          port: 8000
    # Prometheus scraping
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cattle-monitoring-system
      ports:
        - protocol: TCP
          port: 9187
```

## Dragonfly NetworkPolicy

**Pitfall — Dragonfly pod labels differ from MariaDB.** The Dragonfly
operator labels pods with `app: <metadata.name>` (e.g. `app: elabftw-cache`),
**not** `app.kubernetes.io/instance: <name>` (which is what the MariaDB operator
uses). If your NetworkPolicy `podSelector` uses the wrong label, the policy
silently selects zero pods and the web pod cannot connect (hangs/timeout).
Always verify with `kubectl get pods --show-labels` before writing the selector.

**Pitfall — Dragonfly minimum memory.** Dragonfly requires at least 256MiB for
a single thread. If `limits.memory` is exactly 256Mi, it crashes on startup:
`There are 1 threads, so 256.00MiB are required. Exiting...`. Use at least
`512Mi` for the limit.

**Pitfall — omit `authentication` block entirely for no-password Dragonfly.**
Setting `authentication: { passwordFromSecret: null }` causes a CRD validation
error (`spec.authentication.passwordFromSecret in body must be of type object`).
To run without authentication, simply omit the `authentication` key from the
spec — rely on NetworkPolicy to restrict access to app pods only.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-cache-netpol
spec:
  podSelector:
    matchLabels:
      app: app-cache              # Dragonfly operator uses app: <metadata.name>
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: my-app
      ports:
        - protocol: TCP
          port: 6379
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: dragonfly-operator
      ports:
        - protocol: TCP
          port: 6379
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cattle-monitoring-system
      ports:
        - protocol: TCP
          port: 6379            # adjust if a separate metrics port is configured on the instance
```

## MariaDB NetworkPolicy

MariaDB instance pods are labelled `app.kubernetes.io/instance: <instance-name>`
and `app.kubernetes.io/name: mariadb` (mariadb-operator convention). Adjust the
`matchLabels` to match what `kubectl get pods --show-labels` actually reports.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-db-netpol
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/instance: app-db
  policyTypes: [Ingress]
  ingress:
    # app pods → MariaDB
    - from:
        - podSelector:
            matchLabels:
              app: my-app
      ports:
        - protocol: TCP
          port: 3306
    # mariadb-operator → MariaDB
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: mariadb-system
      ports:
        - protocol: TCP
          port: 3306
    # Prometheus scraping (opt-in via spec.metrics)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cattle-monitoring-system
      ports:
        - protocol: TCP
          port: 9104
```

## OpenSearch NetworkPolicy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-search-netpol
spec:
  podSelector:
    matchLabels:
      opensearch.opster.io/cluster: app-search
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: my-app
      ports:
        - protocol: TCP
          port: 9200
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: opensearch-operator
      ports:
        - protocol: TCP
          port: 9200
        - protocol: TCP
          port: 9300
    # Intra-cluster transport
    - from:
        - podSelector:
            matchLabels:
              opensearch.opster.io/cluster: app-search
      ports:
        - protocol: TCP
          port: 9300
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cattle-monitoring-system
      ports:
        - protocol: TCP
          port: 9200
```

Each engine gets its own targeted policy — do not combine them into one.
