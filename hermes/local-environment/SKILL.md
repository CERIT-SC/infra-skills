---
name: local-environment
description: Use when running build tools, scripts, or commands on the local host — particularly for Node/npm/pnpm workflows, or when questions arise about which CLIs are available locally vs. need to run inside a container. Covers what is and isn't installed and the Docker-in-container pattern for Node tooling.
---

# Local Environment

## Available locally

- `bash`
- `python3`
- `docker`
- `git`
- `kubectl` (pre-authenticated, default namespace preconfigured — see `k8s-cluster-environment`)
- `helm` (pre-authenticated)
- `docker-compose` (v1 — the binary is `docker-compose`, NOT the `docker compose` v2 plugin. Use `docker-compose -f ...` never `docker compose -f ...`)

Use these directly.

## Terminal password masking — avoid literal secrets in commands

The terminal harness masks values that look like passwords in command strings.
A literal like `-e MYSQL_ROOT_PASSWORD=secret` or `-psecret` gets mangled,
causing auth failures (`Access denied`) that look like real bugs. Workarounds:

- **Export a shell variable** and reference it: `export MPW=...; docker run -e
  MYSQL_ROOT_PASSWORD="$MPW" ...` — the exported value survives where a literal
  doesn't.
- **Use empty-password env vars** for throwaway DB containers:
  `MYSQL_ALLOW_EMPTY_ROOT_PASSWORD=yes` (MariaDB) or
  `MYSQL_ALLOW_EMPTY_PASSWORD=yes` (MySQL — note: different env name than
  MariaDB!). Connect with `mysql -uroot` (no `-p`).
- **Write SQL to a file** and pipe it in, rather than embedding values inline:
  `docker exec <c> sh -c 'mysql -uroot test < /check.sql'`.

MariaDB and MySQL use different env var names for empty-root-password mode —
don't assume one works for the other.

## Node.js toolchain — never on the host system; one-shot Docker is fine

**Never run `node`, `npm`, `pnpm`, `yarn`, or `corepack` on the host system, and
never install them there** (not via corepack, not via `npm install -g`, not by
any other means). A `node` binary may appear on PATH (e.g. `~/.local/bin/node`);
ignore it. Do not invoke it. Do not try to enable yarn via corepack on the host.

It IS fine to use Node tooling **inside a one-shot Docker container** — e.g. to
run a project's JS/TS build or tests:

```bash
docker run --rm -v "$PWD":/app -w /app node:20-alpine sh -lc "npm ci && npm run build"
```

Match the Node major version to whatever the project declares (`package.json`
`engines.node`, `.nvmrc`, or the Dockerfile base image). For yarn-berry projects,
use a node image and run `corepack enable && yarn install --immutable && yarn build`
inside the container — that's fine because it's contained, not on the host.

### What this means for verification

When a project's stated verify command is a Node command (`yarn run build`,
`yarn run test`, `npm test`, etc.), either:

1. Run it via `docker run --rm -v "$PWD":/app -w /app node:<ver>-alpine sh -lc "..."`,
   and report the container's real output, OR
2. If a Node build genuinely doesn't apply to the file(s) you changed (e.g. you
   only touched a Helm template or Kubernetes manifest), run the verification
   that does apply (`helm lint`/`helm template`/`kubectl`) and say explicitly
   that the Node build was skipped because the change doesn't touch the JS/TS
   pipeline.

Never claim a Node build passed without real output. Never install Node tooling
on the host to make it pass.
