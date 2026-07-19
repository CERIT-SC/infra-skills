# CERIT-SC Infra Skills

Domain-specific skills for Claude Code that capture the rules, conventions, and hard-won pitfalls for operating on [CERIT-SC Kubernetes cluster](https://docs.cerit.io) (CIS-restricted, single-namespace RBAC, `cerit.io/ai-karel/` image registry — **adjust accordingly**!).

There are two parallel sets of skills:

- **`claude/`** — the canonical rulebook. Concise statements of what's required to build images and deploy workloads on this cluster.
- **`hermes/`** — the same skills extended with the operational pitfalls, edge cases, and worked examples accumulated from real deployments (eLabFTW, Overleaf CE/CEP, Matrix/element-web). Superset of `claude/`.

Each skill is a directory containing a `SKILL.md` (frontmatter `name` + `description`, then the body) and optional `references/` with worked examples.

## Skills

### `docker`
Building container images for the `cerit.io/ai-karel/` registry (**addjust to your own repo!**). Covers numeric `USER`, non-root runtime, ports >1024, `:dev` tag for push + `@sha256:<digest>` for manifests, and push-retry behavior. The `hermes` version adds: registry namespace-scoping (push only works to `ai-karel/`), verifying image contents without `docker run`, the derived non-root image pattern for root-running upstreams, and the no-build kubelet `runAsUser` override pattern.

### `k8s`
The rulebook for every Kubernetes manifest in this environment. Mandatory pod/container `securityContext`, `resources` (`limits.cpu` ≥ 1), image references by digest, three ingress methods (Gateway API shared gateway, Gateway API custom domain, Traefik `IngressRoute`) with required HTTP→HTTPS redirect, ingress-only `NetworkPolicy` rules with explicit ports, and how to wire up stateful operator instances (CNPG/Dragonfly/OpenSearch/MariaDB). The `hermes` version adds: `fsGroup` for ephemeral/PVC volumes, the hyphen (not dot) hostname separator, the Helm-template YAML-validator pitfall, ConfigMap rollout-restart, multi-component chart crosslinking, nginx multi-server-block pitfalls, and the full operator pitfall tables.

### `k8s-cluster-environment`
What's specific to this cluster: the CIS security profile, single-namespace RBAC (`personal-cerituser-ns` — **adjust to your namespace**), preconfigured default namespace, names of shared operator namespaces, and what `kubectl` queries are/aren't allowed. The `hermes` version adds: kind/short-name collisions (`cluster.postgresql.cnpg.io` vs `cluster.x-k8s.io`), and `kubectl run` being rejected by PodSecurity "restricted" (use `kubectl port-forward` instead).

### `local-environment`
What's available on the host (`bash`, `python3`, `docker`, `git`, `kubectl`, `helm`) and what's not (`node`/`npm`/`pnpm` — run inside a one-shot Docker container). The `hermes` version adds: `docker-compose` is v1 (binary is `docker-compose`, not `docker compose`), terminal password-masking behavior, and the hard rule never to install Node tooling on the host.

### `rancher-app`
**On-demand only.** Used when explicitly asked to package a Helm chart as a Rancher marketplace entry under `charts/<app>/<version>/`. Covers the directory layout, `catalog.cattle.io/*` annotations in `Chart.yaml`, optional `questions.yaml` / `app-readme.md`, and the `file://charts/<app>/<version>/<icon>` icon convention. Never part of the default build/deploy workflow.

### `deploy-static-spa-to-k8s` *(hermes only)*
Pattern for deploying a stateless nginx-served SPA (e.g. element-web) connected to an in-cluster backend. The shipped multi-stage Dockerfile, runtime config injection via ConfigMap subPath at `/app/config.json` (no rebuild to change homeserver), and the full manifest set (Deployment, Service, two HTTPRoutes, NetworkPolicy).

### `elabftw` *(hermes only, under `devops/`)*
Deploying and operating eLabFTW on this cluster. The core issue is MySQL-8-only SQL that must be patched for MariaDB compatibility (`->>`, `MEMBER OF`, `CAST AS JSON`, `ANY_VALUE`, version-string check), the two-stage non-root image build, creating a sysadmin when the users table is empty, and oauth2-proxy alpha-config OIDC with `X-Auth-Request-*` header mapping.

### `overleaf` *(hermes only, under `devops/`)*
Deploying Overleaf CE/CEP on this cluster. The root-running `sharelatex` image made CIS-compliant via kubelet `runAsUser` + ConfigMap-injected non-root entrypoint replacing phusion's `my_init`. Three-container pod (sharelatex + mongo + redis sidecars), MongoDB replica-set init via `node` + mongodb driver (no `mongosh`), the six nginx writable-path fixes, and the `STAGING_PASSWORD == V1_HISTORY_PASSWORD` crosslink requirement.

## How to use

These skills are loaded by Claude Code when its description matches the user's request — they are not invoked manually. To enable them in another project, symlink or copy the relevant skill directories into the project's `.claude/skills/` (or `~/.claude/skills/` for user-level); for hermes into the `.hermes/skills`.

The `claude/` set is the right starting point for new work. Reach for `hermes/` when you hit a pitfall that the canonical rulebook doesn't cover — the `references/` directories contain worked examples for CNPG, Dragonfly, MariaDB, oauth2-proxy alpha config, multi-component Helm charts, no-build non-root adaptations, and more.
