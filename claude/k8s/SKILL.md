---
name: k8s
description: Use when writing or editing any Kubernetes manifest or Helm template for this cluster — Deployments, StatefulSets, Jobs, CronJobs, Services, ingress (HTTPRoute, Gateway, IngressRoute), NetworkPolicy, cert-manager Certificates, and stateful instance CRDs for CloudNativePG (Postgres), Dragonfly (Redis), or OpenSearch. Covers the mandatory pod and container security contexts, resource requirements, three ingress methods with HTTP→HTTPS redirect and TLS, NetworkPolicy rules (ingress-only, always with explicit ports), and how to wire up stateful operator instances with their matching policies. Read `k8s-cluster-environment` alongside this skill — it explains why these rules exist.
---

# Kubernetes Manifests

This skill is the rulebook for every Kubernetes manifest in this environment. The companion skill `k8s-cluster-environment` covers the constraints these rules respond to.

**An MCP server is connected** that can generate, validate, and patch these manifests, and can supply working example instances for the stateful operators. Prefer it for full examples — especially for CNPG / Dragonfly / OpenSearch. For schema-level questions ("what fields does this CRD have?"), `kubectl explain <kind>` and `kubectl explain <kind>.<field> --recursive` work and are faster.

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
```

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
  `<host>.<release-namespace>.dyn.cloud.e-infra.cz`

Define a helper so the ingress, the Service, and `NOTES.txt` all use the same resolved value. In `templates/_helpers.tpl`:

```yaml
{{/*
Resolve the externally-visible hostname.
- FQDN (contains a dot) → used as-is.
- Short host → <host>.<namespace>.dyn.cloud.e-infra.cz
*/}}
{{- define "app.host" -}}
{{- if contains "." .Values.host -}}
{{- .Values.host -}}
{{- else -}}
{{- printf "%s.%s.dyn.cloud.e-infra.cz" .Values.host .Release.Namespace -}}
{{- end -}}
{{- end -}}
```

Reference it everywhere a hostname is needed: `{{ include "app.host" . }}`.

### Fail fast on empty credentials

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

The shared `traefik-gateway` only serves `*.dyn.cloud.e-infra.cz`. For other hostnames, create your own `Gateway` in this namespace. It must define the hostname on its listeners and carry the cert-manager annotation:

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
      port: 80
      hostname: app.example.org
    - name: websecure
      protocol: HTTPS
      port: 443
      hostname: app.example.org
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-tls
```

Attach two `HTTPRoute`s: one on `web` that redirects to HTTPS (301), one on `websecure` with the real backend rules. The gateway is reachable only from inside this namespace.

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

| Need | CRD | Operator namespace | Default port(s) |
|---|---|---|---|
| PostgreSQL | CloudNativePG `Cluster` | `cloudnativepg` | 5432 (clients), 8000 (manager), 9187 (metrics) |
| Redis-compatible cache | Dragonfly `Dragonfly` | `dragonfly-operator` | 6379 (clients + metrics via INFO; or a separate metrics port if configured) |
| Search | OpenSearch `OpenSearchCluster` | `opensearch-operator` | 9200 (HTTP + metrics), 9300 (transport) |

Each instance gets its own NetworkPolicy with ingress from:

1. **App pods** in this namespace, on the engine's client port.
2. **The operator's namespace**, on the engine's client port (and CNPG manager port).
3. **`cattle-monitoring-system`**, on the metrics port — so Prometheus can scrape.
4. **Same-cluster pods** for engines that need intra-cluster coordination (CNPG on 8000).

## CloudNativePG NetworkPolicy

CNPG instance pods need to talk to each other on 8000 (manager protocol — replication, failover coordination). That's a self-selecting rule.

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
    # CNPG operator → Postgres + manager
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cloudnativepg
      ports:
        - protocol: TCP
          port: 5432
        - protocol: TCP
          port: 8000
    # Intra-cluster coordination on the manager port
    - from:
        - podSelector:
            matchLabels:
              cnpg.io/cluster: app-db
      ports:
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

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-cache-netpol
spec:
  podSelector:
    matchLabels:
      app: app-cache              # adjust to whatever label the Dragonfly CR sets on its pods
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
