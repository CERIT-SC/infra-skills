# CloudNativePG operator (PostgreSQL) — schema cheat sheet

The cluster runs [CloudNativePG](https://cloudnative-pg.io/) (CRD group
`postgresql.cnpg.io/v1`, kind `Cluster`). Use it for **all PostgreSQL** needs
— it is the only Postgres operator installed. Never run `postgres:15-alpine` or
similar images as sidecars/StatefulSets.

## Confirming it is installed

`kubectl api-resources | grep postgresql.cnpg` → among others:
`clusters  postgresql.cnpg.io/v1  true  Cluster`.

`kubectl explain cluster.spec --api-version=postgresql.cnpg.io/v1` returns the
real schema (run with `--recursive` for the full field tree).

## `cluster.spec` — confirmed key fields

`instances` (int, required), `imageName` (string — tag or digest),
`imageCatalogRef` (alt to imageName, references an ImageCatalog by major version),
`bootstrap` (`initdb` | `pg_basebackup` | `recovery`),
`managed` (`roles` — operator-managed Postgres roles; `services`),
`storage` (`size`, `storageClass`, `pvcTemplate`),
`postgresql` (`parameters` map — postgresql.conf settings; `pg_hba`; `extensions`),
`affinity`, `resources` (standard requests/limits), `backup`, `certificates`.

Notes:
- `imageName` is optional; if omitted CNPG uses a bundled default image. Pin it
  explicitly (e.g. `ghcr.io/cloudnative-pg/postgresql:15.10`) for
  reproducibility and to match a major PG version.
- `bootstrap.initdb.database` + `bootstrap.initdb.owner` create the initial
  database and grant it to a role. The role named in `owner` should also be
  declared under `managed.roles` so the operator creates it with a password.
- `postgresql.parameters` is a free `map[string]string` — put
  `max_connections`, `shared_buffers`, etc. here. Do NOT mount a custom
  `postgresql.conf`; CNPG generates one from these parameters.

## Creating an application role with a password

The operator manages Postgres roles via `spec.managed.roles`. Each role's
password comes from a Kubernetes Secret of type
`kubernetes.io/basic-auth` (keys: `username`, `password`), referenced by
`passwordSecret.name`:

```yaml
# 1. The Secret (create before/alongside the Cluster)
apiVersion: v1
kind: Secret
metadata:
  name: app-db-auth
type: kubernetes.io/basic-auth
stringData:
  username: appuser
  password: "<random>"
---
# 2. The Cluster referencing it
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: app-db
spec:
  instances: 1
  bootstrap:
    initdb:
      database: appdb
      owner: appuser          # role created/owned by the app
  managed:
    roles:
      - name: appuser
        login: true
        passwordSecret:
          name: app-db-auth
```

The app then connects with `user=appuser`, `password=<same value>`,
`database=appdb`. The password can be embedded in the app's config (e.g. a
DSN in a homeserver.yaml stored in a Secret) — both sides reference the same
plaintext, which is fine because both are Secrets encrypted at rest in etcd.

## Services created automatically by the operator

CNPG creates **three** Services for every Cluster, named
`<cluster-name>-r`, `<cluster-name>-ro`, `<cluster-name>-rw`:

| Service | Routes to | Use for |
|---|---|---|
| `<name>-rw` | primary (read/write) | **app connections** (always use this) |
| `<name>-ro` | replicas (read-only) | read replicas, if `instances > 1` |
| `<name>-r` | any (read) | legacy/read |

**Apps must connect to `<cluster-name>-rw:5432`**, not `<cluster-name>`. The
bare name is not a Service; only the suffixed forms exist.

## Working instance spec (CIS-compliant)

The operator applies PodSecurity contexts automatically; you only need to set
`resources`. This is a real, deployed spec (backs a Synapse Matrix server):

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: app-db
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:15.10
  bootstrap:
    initdb:
      database: appdb
      owner: appuser
      encoding: UTF8
      localeCollate: C          # match docker-compose POSTGRES_INITDB_ARGS if migrating
      localeCType: C
  managed:
    roles:
      - name: appuser
        login: true
        passwordSecret:
          name: app-db-auth
  storage:
    size: 20Gi
  postgresql:
    parameters:
      max_connections: "100"
      shared_buffers: "128MB"
      effective_cache_size: "256MB"
  resources:
    requests:
      cpu: "100m"
      memory: "256Mi"
    limits:
      cpu: "1"
      memory: "512Mi"
```

## PITFALL — `cluster` short-name collides with cluster-api

`kubectl get cluster <name>` fails with `Forbidden: clusters.cluster.x-k8s.io
... cannot get resource ... in API group "cluster.x-k8s.io"`. There are
**multiple `Cluster` CRDs** registered on this cluster (cluster-api's
`cluster.x-k8s.io/v1alpha4` and CNPG's `postgresql.cnpg.io/v1`), and the bare
`cluster` resolves to the cluster-api one first.

**Fix:** always use the fully-qualified resource form for CNPG:

```
kubectl get cluster.postgresql.cnpg.io <name>
kubectl wait cluster.postgresql.cnpg.io/<name> --for=condition=Ready --timeout=180s
```

This kind/kind collision also affects `OpenSearchCluster` (registered under
**both** `opensearch.opster.io/v1` and `opensearch.org/v1` — same short name
`os`). General rule: when a CRD kind or short name is ambiguous across API
groups, use the `<kind>.<group>` dotted form, never the bare kind.

## PITFALL — app-vs-DB startup race

A freshly-created CNPG Cluster takes ~30-60s to run `initdb` and become Ready.
If you apply the app Deployment in the same batch, the app starts first, fails
to connect (`Connection refused` on the `-rw` Service), and enters
CrashLoopBackOff before the DB is up.

**Fix — order the apply:** secrets + Cluster first, then wait for Ready, then
the app:

```
kubectl apply -f db-secret.yaml -f cnpg-cluster.yaml
kubectl wait cluster.postgresql.cnpg.io/app-db --for=condition=Ready --timeout=180s
kubectl apply -f app-deployment.yaml
```

If the app already crashed before the DB was ready, just delete the app pod so
the Deployment recreates it after the DB is up: `kubectl delete pod -l app=<name>`.

## Operator namespace

`cloudnativepg` — used as the `kubernetes.io/metadata.name` namespace selector
in NetworkPolicy rules allowing the operator to reach the instance pods. The
`k8s` skill's CNPG NetworkPolicy template uses this name in a shared rule
that opens both :5432 (replication) and :8000 (manager) for the operator
namespace and intra-cluster pods, plus a separate Prometheus :9187 rule.
