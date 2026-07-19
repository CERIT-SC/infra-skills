---
name: k8s-cluster-environment
description: Use when starting Kubernetes work on this cluster, when deciding what kubectl/helm commands are safe to run, when debugging admission denials or RBAC errors, or when questions arise about what can or cannot be queried. Covers the CIS security profile constraints, single-namespace RBAC scope, the preconfigured default namespace, the names and visibility of shared operator namespaces, and the MCP server that substitutes for CRD introspection.
---

# Kubernetes Cluster Environment

This skill describes **what's specific to this cluster**. The rules in the `k8s` skill exist because of the facts in this skill — if something here surprises you, that's why a workload requirement looks unusual.

## CIS security profile

The cluster runs the CIS security profile. Admission control will **reject**:

- Containers running as root.
- Containers without `allowPrivilegeEscalation: false`.
- Containers that don't drop capabilities.
- Pods without `runAsNonRoot: true` and a `seccompProfile`.

There is no workaround. Every workload — including init containers and one-off Jobs — must comply. The `k8s` skill has the exact `securityContext` blocks to use.

## Single-namespace RBAC

This tool has user-level access to **one** namespace: `personal-cerituser-ns`.

- **Most cluster-scoped reads are blocked.** Cannot list namespaces (`kubectl get ns`), cannot get CRD objects (`kubectl get crd`), cannot read ClusterRoles.
- **No cross-namespace access.** Cannot read, list, exec, or log anything outside this namespace — including the operator pods that manage your stateful instances.
- **No `kubectl auth can-i` probes.** They either waste turns or surface RBAC denials that look like real bugs. Skip them.

What **does** work for schema discovery:

- **`kubectl api-resources`** — lists every resource kind registered on the cluster, including operator CRDs. Use this to confirm a CRD is installed and to find its group/version/kind. Confirmed working.
- **`kubectl explain <kind>`** and **`kubectl explain <kind>.<field>`** — returns the OpenAPI schema for any registered type, including operator CRDs. Use this for writing instance specs without having to read the CRD object directly. Recursive with `--recursive` if you need the full tree.
- **`kubectl wait <kind>/<name> --for=condition=Ready`** — works for operator CRDs that expose a Ready condition (CNPG `Cluster`, etc.).

### Kind/short-name collisions — use the dotted `<kind>.<group>` form

Several CRDs share the same `kind` or short name across API groups. The bare
form resolves to the wrong one and returns a `Forbidden` RBAC error (not a
"not found"), which looks like a permissions bug but is really an ambiguity:

- `cluster` → resolves to cluster-api's `cluster.x-k8s.io/v1alpha4`, **not**
  CloudNativePG's `postgresql.cnpg.io/v1`. `kubectl get cluster <name>` fails
  with `Forbidden: clusters.cluster.x-k8s.io ... cannot get resource ... in
  API group "cluster.x-k8s.io"`.
- `OpenSearchCluster` (short `os`) is registered under **both**
  `opensearch.opster.io/v1` and `opensearch.org/v1`.

**Fix:** use the fully-qualified dotted form whenever a kind is ambiguous:

```
kubectl get cluster.postgresql.cnpg.io <name>
kubectl wait cluster.postgresql.cnpg.io/<name> --for=condition=Ready --timeout=180s
```

Run `kubectl api-resources | grep -i <kind>` to see which groups register a
given kind/short name when in doubt.

### Throwaway `kubectl run` pods are rejected by PodSecurity

`kubectl run tmp --rm -i --restart=Never --image=<image> -- <cmd>` (the classic
in-cluster debug/healthcheck pattern) is **rejected** by the cluster's
PodSecurity "restricted" profile — the throwaway pod lacks the required
`runAsNonRoot`, `allowPrivilegeEscalation: false`, capability drops, and
seccomp profile, and there is no way to inject those via `kubectl run` flags.

```
Error from server (Forbidden): pods "tmp" is forbidden: violates PodSecurity
"restricted:latest": allowPrivilegeEscalation != false ... runAsNonRoot != true
... seccompProfile ...
```

**Fix — use `kubectl port-forward` for in-cluster HTTP checks instead:**

```
kubectl port-forward svc/<app> 18008:8008 &   # background, then curl localhost
curl -fsS http://127.0.0.1:18008/health
```

For one-shot compute that genuinely needs a pod, write a proper Job manifest
with the full CIS-compliant `securityContext` (see the `k8s` skill) and apply
that — never rely on `kubectl run`'s implicit defaults.

What this means in practice:

- You **can** discover CRD schemas with `kubectl explain` — start there before reaching for the MCP server. The MCP is still preferred for full working examples (a schema tells you what fields exist; an example tells you what a sensible CNPG `Cluster` or OpenSearch `OpenSearchCluster` looks like).
- You cannot exec into operator pods or read their logs to debug a stateful instance. You see only what the instance CRD reports back into your namespace (status fields, events, the pods the operator creates here).
- You cannot verify shared infrastructure objects exist (e.g. the gateway in `kube-system`). **Assume they exist** with the properties documented in the `k8s` skill, and proceed.

## Default namespace

`personal-cerituser-ns` is **preconfigured as the default context namespace**.

- **Do not pass `-n personal-cerituser-ns`** on any command.
- **Do not set `metadata.namespace`** in manifests unless a tool genuinely requires it. Keeping it implicit makes manifests portable.

## Operator namespaces

Shared operators are pre-installed in their own namespaces and managed centrally. **Never install them, never query them, never try to inspect their pods or CRD definitions.** Your only interface is the instance CRD you create in your own namespace.

| Operator | Namespace (use as `kubernetes.io/metadata.name` selector) |
|---|---|
| CloudNativePG (Postgres) | `cloudnativepg` |
| Dragonfly (Redis-compatible) | `dragonfly-operator` |
| OpenSearch | `opensearch-operator` |
| MariaDB (MySQL-compatible) | `mariadb-system` |
| Monitoring (Prometheus scraping) | `cattle-monitoring-system` |
| Ingress / Gateway / cert-manager | `kube-system` |

These names matter because every stateful instance's NetworkPolicy must allow ingress from the corresponding operator namespace. The `k8s` skill has templates that already use these names.

## MCP server for manifests

An MCP server is connected (or will be) that can:

- Generate Kubernetes manifests matching the rules in the `k8s` skill.
- Validate manifests before they are applied.
- Patch existing manifests to bring them into compliance.
- Provide working example instances for CloudNativePG, Dragonfly, and OpenSearch.

For **schema** (what fields exist on a CRD, types, required vs optional), `kubectl explain` is usually faster and always available. For **examples** (a complete, sensible CNPG `Cluster` spec with storage, backups, monitoring), the MCP server is the right source — `kubectl explain` doesn't tell you what good values look like.

When the MCP is unavailable, lean on `kubectl explain --recursive` plus the templates in the `k8s` skill, and iterate.

## Trusting the environment

Because you cannot list, describe, or exec your way to confirmation:

- If a manifest applies cleanly and the workload starts, the shared infrastructure (gateway listeners, ClusterIssuers, operator readiness, DNS, ACME plumbing) is working.
- If something fails with a hard-to-diagnose error (no events, no logs, just doesn't connect), the most likely cause is a **NetworkPolicy** missing a rule — not a missing or misconfigured operator. Re-read the policy before assuming the cluster is broken.
