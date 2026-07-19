---
name: rancher-app
description: Use ONLY when the user explicitly asks to package a chart as a Rancher app / marketplace entry, or to produce the ./charts/<app>/<version>/ Rancher layout. This is never part of the default build-and-deploy workflow — do not create a Rancher app version unless asked. Covers the Rancher chart directory structure, Chart.yaml catalog.cattle.io annotations, questions.yaml / app-readme.md, and the app icon convention (file:// path that must include /charts/<app>/<version>/).
---

# Rancher Apps from a Helm Chart

> **On-demand only.** Do not create a Rancher app version as part of the normal build/deploy workflow. Produce the `charts/<app>/<version>/` packaging **only when the user explicitly asks for it.** A regular deployment ends with a running workload and (if relevant) a deployable Helm chart — not a Rancher marketplace entry.

A Rancher app is a native Helm chart placed in a Git repository with a specific directory layout, plus a couple of Rancher-specific files and `Chart.yaml` annotations that drive the Rancher UI. Reference: https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/helm-charts-in-rancher/create-apps

## Repository layout

Charts live under a top-level `charts/` directory, one level per application, one level per version:

```
<repo-base>/
└── charts/
    └── <app>/                 # surfaced in the Rancher UI as the chart name
        └── <version>/         # each version is independently selectable in the UI
            ├── Chart.yaml      # required
            ├── values.yaml     # default values
            ├── templates/      # the actual k8s manifests
            ├── questions.yaml  # optional: Rancher UI config form
            ├── app-readme.md   # optional: header text in the Rancher UI
            └── <icon>.svg      # optional: app icon (see below)
```

The final application is added to the repo at **`./charts/<app>/<version>/`**. Both the app name and the version directory must be present.

> **Do not commit or push the chart into the charts repo yourself.** The layout above is a *reference* for how the result will look — Claude produces the chart files; placing them into the charts repository is a separate, human-driven step.

## What makes it a Rancher chart (vs. a plain Helm chart)

A plain Helm chart works as-is. Two optional files improve the Rancher UI experience:

- **`app-readme.md`** — descriptive text shown in the chart's UI header.
- **`questions.yaml`** — a form definition so users configure the deploy through UI fields instead of editing raw `values.yaml`. Each question maps to a value path (`foo.bar` for nested), with a `label`, optional `type` (string, multiline, boolean, int, enum, password, storageclass, hostname, pvc, secret, cloudcredential), `default`, `group`, `show_if`, and validation fields.

## Chart.yaml annotations

Rancher reads `catalog.cattle.io/*` annotations from `Chart.yaml`. Common, useful ones:

```yaml
annotations:
  catalog.cattle.io/display-name: My App      # nicer name than the chart name
  catalog.cattle.io/namespace: my-app-ns      # pins the install namespace (user can't change)
  catalog.cattle.io/release-name: my-app      # pins the Helm release name
  catalog.cattle.io/requests-cpu: 1000m       # warns if cluster lacks headroom
  catalog.cattle.io/requests-memory: 512Mi
  catalog.cattle.io/os: linux                 # restrict to linux/windows
```

`questions.yaml` may also set `rancher_min_version` / `rancher_max_version` (note: **no `v` prefix**) to gate availability by Rancher version.

## App icon

The icon is a **top-level `icon:` field in `Chart.yaml`** (not an annotation):

```yaml
apiVersion: v2
name: n8n
version: 1.1.0
description: Workflow automation
icon: file://charts/n8n/v1.1/n8n-logo.svg
```

Rules for the icon path:

- Use the **`file://`** scheme pointing at the icon stored inside the chart.
- The path **must contain `/charts/`** and **must include both the app name and the version directory**, matching where the file actually lives. Format:
  `file://charts/<app>/<version>/<icon-file>`
  e.g. `file://charts/n8n/v1.1/n8n-logo.svg`.
- The icon may be **SVG or PNG**. **Prefer SVG.**
- **If the project has no icon available, omit the `icon:` field entirely.** Do not invent one, do not link to an external URL, do not generate a placeholder.

## Workflow when packaging a chart as a Rancher app

1. Start from a working Helm chart (the one produced/used for deployment — see the `k8s` skill).
2. Lay it out under `charts/<app>/<version>/`.
3. Add `Chart.yaml` with sensible `catalog.cattle.io/*` annotations.
4. Look for an existing app icon in the source project (logo in `assets/`, `docs/`, README, `static/`, etc.). If found, copy it into the version directory as SVG (preferred) or PNG and set the `icon:` field to `file://charts/<app>/<version>/<file>`. If none exists, omit `icon:`.
5. Optionally add `app-readme.md` and `questions.yaml` for a better UI.
6. Hand off — do **not** push into the charts repo.
