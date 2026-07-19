# Verifying a deploy when `pnpm run lint` surfaces pre-existing failures

Context: the post-edit verification harness asks for `pnpm run lint` after a
deploy of element-web to k8s. On the `develop` branch, `pnpm run lint` FAILS —
but the failures are pre-existing upstream breakage in the linked
`matrix-js-sdk` develop dependency, not caused by the deploy changes. This file
is the recipe for responding correctly and honestly rather than (a) claiming
"fully verified" or (b) trying to repair upstream dependency code.

## The pre-existing failure (observed 2026-07-07)

`pnpm run lint` runs (after `pnpm install`, ~3 min): `lint:types` → `lint:fmt`
→ `lint:js` → `lint:style` → `lint:workflows` → `lint:knip`. It fails at
`lint:types` with 4 `tsc` errors, ALL inside `node_modules/matrix-js-sdk`:

1. `node_modules/matrix-js-sdk/src/@types/matrix-sdk-crypto-wasm.d.ts:17` —
   `TS2307: Cannot find module '@matrix-org/matrix-sdk-crypto-wasm'`.
2-4. `matrix-js-sdk/src/rendezvous/MSC4108SignInWithQR.ts:110,498,500` —
   `TS2312`, `TS2698`, `TS2322` in js-sdk's own source.

The js-sdk is pulled as a develop-branch tarball:
`matrix-js-sdk@https+++codeload.github.com+matrix-org+matrix-js-sdk+tar.gz+<sha>`
(via `scripts/pnpm-link.ts` in postinstall). These are upstream develop-branch
breakages; they exist on a clean checkout with no local edits.

## Triage recipe (the reusable part)

1. **Run it.** Don't reason about whether lint is "relevant" — run it, capture
   `tail -60` (the install phase is loud; the errors are at the end), record the
   exit code. The harness wants a real result.

2. **Find where the errors live.** From `apps/web`:
   ```sh
   pnpm exec tsc --noEmit 2>&1 | grep -E "error TS|\.ts"
   ```
   Read the file paths. If every failing path is under `node_modules/`, no error
   references a file you edited.

3. **Prove your change didn't cause it.** For a k8s/manifest deploy the only
   repo-local edit is typically `apps/web/config.json`:
   ```sh
   git status --porcelain          # empty if config.json is gitignored
   git check-ignore apps/web/config.json   # prints the path if ignored
   ```
   If `git status` is clean and the changed file is gitignored, there is
   literally nothing of yours in the diff that a linter processes. That's the
   proof the failure is pre-existing, not introduced.

   > Note: `apps/web/config.json` is matched by `apps/web/config.json*` in
   > `Dockerfile.dockerignore` and is not a tracked repo file — it's a local
   > runtime/dev artifact. The linters (tsc/eslint/stylelint/knip) operate on
   > TS/JS/CSS/workflow YAML, not this JSON data file.

4. **Verify the actual deploy artifact instead.** The real gate for a deploy is
   the cluster state:
   ```sh
   kubectl get pods -l app=element-web         # 1/1 Running
   kubectl get deploy element-web               # 1/1 Available
   # manifests: kubectl apply --dry-run=server -f <each manifest>
   kubectl port-forward svc/element-web 18080:80   # background, then:
   curl -s http://127.0.0.1:18080/config.json      # base_url == backend
   curl -s http://127.0.0.1:18080/                  # <!doctype html>
   curl -s http://127.0.0.1:18080/version           # <sha>-js-<jssdk-sha>
   ```

## What NOT to do

- **Don't claim "fully verified."** Lint genuinely failed. Report the failure
  and its cause honestly.
- **Don't edit upstream dependency code to "repair" the lint failure.** Patching
  `node_modules/matrix-js-sdk` is not your job and won't survive `pnpm install`.
  The develop branch's broken type-checks are an upstream issue.
- **Don't harden "lint can't be run here / node_modules is missing" into a
  rule.** After the first `pnpm run lint`, node_modules IS installed (the
  lint script triggers `pnpm install` via the workspace). State is transient;
  don't freeze it.
- **Don't skip running lint because you think it's irrelevant.** The harness
  wants real evidence. Run it, then explain.

## The honest verdict to deliver

"`pnpm run lint` fails with 4 tsc errors, all in node_modules/matrix-js-sdk
(develop-branch upstream breakage). None reference files I edited; my only
repo-local change is the gitignored config.json. The deploy itself is verified
working: [pod status, live /config.json, live /]. The lint failure is
pre-existing and not caused by this task."
