# MariaDB operator (MySQL-compatible) — schema cheat sheet

The cluster runs [mariadb-operator](https://github.com/mariadb-operator/mariadb-operator)
(CRD group `k8s.mariadb.com/v1alpha1`). Use it for apps with a **MySQL-hardcoded
DB layer** — CloudNativePG is PostgreSQL-only and will not work for them.

Canonical case: eLabFTW. Its `src/Elabftw/Db.php` builds a `mysql:host=...` PDO
DSN with `PDO::MYSQL_ATTR_SSL_CA`, so MariaDB (MySQL-compatible) is the only
operator-backed database option; no code change is needed because MariaDB speaks
the MySQL wire protocol.

**Caveat — MySQL-8-only SQL incompatibility:** MariaDB does NOT implement
several MySQL-8-only SQL features, both JSON (`->`, `->>`, `MEMBER OF`,
`CAST AS JSON`) and non-JSON (`ANY_VALUE`). Apps whose SQL uses them (eLabFTW
does, in its permission/notification/GROUP-BY queries) fail at runtime on
MariaDB with `1064 ... near '>>...'` or `1305 FUNCTION ... ANY_VALUE does not
exist` despite the shared wire protocol. See
`references/mariadb-json-compat.md` for the full compat table and portable
replacements before deploying such an app.

## Confirming it is installed
`kubectl api-resources | grep mdb` → `mariadbs  mdb  k8s.mariadb.com/v1alpha1  true  MariaDB`.
`kubectl explain mariadb.spec` returns a real schema (so schema discovery works
the same as for CNPG/Dragonfly/OpenSearch, no MCP needed for field names).

## `mariadb.spec` — confirmed top-level fields
These are the head of the schema, verified via `kubectl explain mariadb.spec`
(output is truncated; run `kubectl explain mariadb.spec --recursive` for the
complete field tree, which also defines replication, storage, port, service and
credential fields):

`affinity`, `args`, `bootstrapFrom`, `command`, `connection`, `database`,
`env`, `envFrom`, `galera`, `image`, `imagePullPolicy`, `imagePullSecrets`,
`inheritMetadata`, `initContainers`, `livenessProbe`, `maxScale`, `maxScaleRef`,
`metrics`, `myCnf`

Notes:
- `image` must be a MariaDB official image in `<image>:<tag>` form.
- `database` = name of the initial database.
- `connection` templates a `Connection` object giving the initial user access to
  the initial database (routes via the Service to all pods).
- `galera` enables Galera HA; `maxScale`/`maxScaleRef` delegate primary failover
  to a MaxScale proxy.
- `metrics` enables a mysqld-exporter sidecar (Prometheus scrape ~9104).
  **The `metrics` block must always be rendered with an explicit `enabled`
  value** — the operator does NOT treat an absent metrics section as disabled;
  it defaults to enabled and creates an exporter pod without a security context,
  which violates PodSecurity "restricted" and is forbidden from scheduling. In
  Helm/templated manifests always emit `metrics: { enabled: <bool> }`; when true,
  also set `metrics.exporter.securityContext` (runAsNonRoot, allowPrivilegeEscalation:
  false, caps drop ALL) and `metrics.exporter.podSecurityContext` (seccompProfile
  RuntimeDefault) so the exporter pod is CIS-compliant.
- `bootstrapFrom` seeds the instance from a backup/restore source.

## Companion CRDs (all `k8s.mariadb.com/v1alpha1`)
| Kind | Short | Purpose |
|---|---|---|
| MariaDB | `mdb` | the server instance |
| Database | `dmdb` | a logical database within an instance |
| User | `umdb` | a SQL user |
| Grant | `gmdb` | GRANT permissions |
| Connection | `cmdb` | connection template (initial user → DB) |
| Backup | `bmdb` | scheduled/on-demand backups (S3 etc.) |
| Restore | `rmdb` | restore from a backup |
| PhysicalBackup | `pbmdb` | physical backup |
| SqlJob | `smdb` | run a SQL job |
| MaxScale | `mxs` | MaxScale proxy for HA / read-splitting |
| ExternalMariaDB | `emdb` | manage an external MariaDB |

## Pod labels (NetworkPolicy selectors)
The operator labels instance pods with `app.kubernetes.io/instance:
<mariadb-metadata-name>` and `app.kubernetes.io/name: mariadb` (mariadb-operator
convention). If a NetworkPolicy targeting these does not take effect, confirm
the actual labels with `kubectl get pods --show-labels` and follow the k8s
skill's "if it fails with no logs, it's a NetworkPolicy" guidance.

## Operator namespace
`mariadb-system` (mariadb-operator's default install namespace). Used as the
`kubernetes.io/metadata.name` namespace selector in NetworkPolicy rules that
allow the operator to reach the instance pods.
