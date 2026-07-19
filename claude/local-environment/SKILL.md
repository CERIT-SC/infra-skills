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

Use these directly.

## Not available locally

- `node`
- `npm`
- `pnpm`
- Any other Node.js toolchain.

If a project needs Node tooling (builds, lockfile updates, codegen, scripts), run it inside a Docker container. Use the project's own build stage when possible; otherwise a one-shot container works fine:

```bash
docker run --rm -v "$PWD":/app -w /app node:20-alpine npm ci
docker run --rm -v "$PWD":/app -w /app node:20-alpine npm run build
```

Match the Node major version to whatever the project declares (`package.json` `engines.node`, `.nvmrc`, or the Dockerfile base image). Don't guess — projects that pin a version usually need it.
