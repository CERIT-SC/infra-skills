# Dragonfly operator (Redis-compatible) — schema cheat sheet

The cluster runs [dragonfly-operator](https://github.com/dragonflydb/dragonfly-operator)
(CRD group `dragonflydb.io/v1alpha1`). Use it for Redis-compatible caches and
PHP session storage.

Canonical case: eLabFTW session storage (`redis.enabled: true` in the Helm
chart creates a `Dragonfly` CRD named `elabftw-cache`).

## Confirming it is installed
`kubectl api-resources | grep dragonfly` → `dragonflies  dragonflydb.io/v1alpha1  true  Dragonfly`.
`kubectl explain dragonfly.spec` returns the full schema.

## `dragonfly.spec` — confirmed top-level fields

`aclFromSecret`, `additionalContainers`, `additionalVolumes`, `affinity`,
`annotations`, `args`, `authentication`, `containerSecurityContext`,
`enableReplicationReadinessGate`, `env`, `envFrom`, `image`, `imagePullPolicy`,
`imagePullSecrets`, `initContainers`, `labels`, `memcachedPort`,
`networkPolicyEnabled`, `nodeSelector`, `ownedObjectsMetadata`, `pdb`,
`podSecurityContext`, `priorityClassName`, `replicas`, `resources`,
`serviceAccountName`, `serviceSpec`, `skipFSGroup`, `snapshot`, `tiering`,
`tlsSecretRef`

Notes:
- `image` = Docker image in `<image>:<tag>` form (e.g. `docker.dragonflydb.io/dragonflydb/dragonfly:v1.29.0`).
- `serviceSpec.name` controls the Service name — set this to match the `REDIS_HOST` env var on the web deployment.
- `authentication.passwordFromSecret` takes a secret ref object; to run without
  authentication, **omit the `authentication` block entirely** (setting it to
  `null` is rejected by the CRD validator).
- `podSecurityContext` / `containerSecurityContext` are at the top level (not
  nested like MariaDB's `metrics.exporter.securityContext`).

## Pod labels (NetworkPolicy selectors) — CRITICAL PITFALL

The dragonflydb.io operator labels its pods with `app: <dragonfly-metadata-name>`
(e.g. `app: elabftw-cache`), **NOT** `app.kubernetes.io/instance: <name>` like
the MariaDB operator. A NetworkPolicy using `app.kubernetes.io/instance` will
silently select zero pods and the web pod's Redis connection hangs (timeout,
no logs, no error).

Full pod labels on a Dragonfly instance pod:
```
app=elabftw-cache
app.kubernetes.io/name=dragonfly
app.kubernetes.io/part-of=dragonfly
apps.kubernetes.io/pod-index=0
role=master
```

Use `app: <name>` as the NetworkPolicy `podSelector`. Always confirm with
`kubectl get pods --show-labels` before writing the selector.

## Minimum memory — PITFALL

Dragonfly requires at least 256MiB available per io-thread. With a 256Mi memory
limit it crashes on startup:

```
E... dfly_main.cc:179] There are 1 threads, so 256.00MiB are required. Exiting...
```

Use at least `512Mi` for the memory limit on a single-replica instance.

## Working instance spec

```yaml
apiVersion: dragonflydb.io/v1alpha1
kind: Dragonfly
metadata:
  name: app-cache
spec:
  image: docker.dragonflydb.io/dragonflydb/dragonfly:v1.29.0
  replicas: 1
  serviceSpec:
    name: app-cache
    type: ClusterIP
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile:
      type: RuntimeDefault
  containerSecurityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
  resources:
    requests:
      cpu: "50m"
      memory: "128Mi"
    limits:
      cpu: "1"
      memory: "512Mi"
  # no authentication block — omit entirely for NetworkPolicy-only access
```

## Operator namespace
`dragonfly-operator` (dragonfly-operator's default install namespace). Used as
the `kubernetes.io/metadata.name` namespace selector in NetworkPolicy rules that
allow the operator to reach the instance pods.
