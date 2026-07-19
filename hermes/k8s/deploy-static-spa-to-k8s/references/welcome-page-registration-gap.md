# Welcome page registration gap — source patch + type trap

`UIFeature.registration: false` hides the "Create account" link on the
**login page** (`Login.tsx:512` gates it behind
`SettingsStore.getValue(UIFeature.Registration)`) but **NOT on the welcome
page** (`/#/welcome`, the landing screen). `DefaultWelcome.tsx:68` renders
the "Create account" button unconditionally — an upstream gap.

Confirmed against `apps/web/src/components/views/auth/DefaultWelcome.tsx` and
`apps/web/src/components/structures/auth/Login.tsx` on develop @ ff8abcdb8d.

## The patch (3 edits to DefaultWelcome.tsx)

1. Add imports (alongside the existing `useFeatureEnabled` import):

```tsx
import { useFeatureEnabled, useSettingValue } from "../../../hooks/useSettings.ts";
import { UIFeature } from "../../../settings/UIFeature";
```

2. Read the flag inside the component (next to the existing
   `useFeatureEnabled("feature_login_with_qr")`):

```tsx
const registrationEnabled = useSettingValue(UIFeature.Registration);
```

3. Gate the "Create account" button:

```tsx
{registrationEnabled && (
    <Button as="a" href="#/register" kind="secondary" size="md">
        {_t("action|create_account")}
    </Button>
)}
```

## TYPE TRAP — useSettingValue, NOT useFeatureEnabled

**Do not use `useFeatureEnabled(UIFeature.Registration)`.** It fails tsc with
`TS2345: Argument of type 'UIFeature.Registration' is not assignable to
parameter of type 'FeatureSettingKey'`.

The `useFeatureEnabled` hook (in `hooks/useSettings.ts`) takes a
`FeatureSettingKey` — a narrower type that the `UIFeature` enum value does
**not** satisfy. `Login.tsx` is a class component and calls
`SettingsStore.getValue(UIFeature.Registration)` directly (the class method,
which accepts the broader `SettingKey`); it does not use the hook.

The correct reactive hook is **`useSettingValue`** (same file), whose
signature accepts `SettingKey`, which the `UIFeature.Registration` string
satisfies. Verify with `tsc --noEmit` from `apps/web` after editing — zero
errors in `DefaultWelcome.tsx` means the patch is type-clean.

(This trap cost a full build+push+deploy cycle before the type-checker caught
it: `useFeatureEnabled` produced a 5th tsc error that the verification harness
flagged. Run `tsc --noEmit` on the edited package BEFORE building the image.)

## After patching — rebuild + redeploy

A source edit requires an image rebuild (unlike config.json changes, which are
runtime via ConfigMap). The full cycle:

```sh
cd /home/karel/matrix/element-web
SHA=$(git rev-parse --short HEAD)

# 1. type-check BEFORE building (catches the trap above cheaply)
cd apps/web && pnpm exec tsc --noEmit 2>&1 | grep DefaultWelcome
#   expect: no output (file is clean; 4 pre-existing js-sdk errors remain)

cd /home/karel/matrix/element-web
# 2. build
DOCKER_BUILDKIT=1 docker buildx build -f apps/web/Dockerfile \
  -t cerit.io/ai-karel/element-web:$SHA -t cerit.io/ai-karel/element-web:dev \
  --progress=plain .

# 3. push — capture the NEW digest from output
docker push cerit.io/ai-karel/element-web:$SHA
docker push cerit.io/ai-karel/element-web:dev

# 4. update deployment manifest to the new digest, apply, rollout
#    (patch deployment-element-web.yaml image: line to new @sha256:<digest>)
kubectl apply -f deployment-element-web.yaml
kubectl rollout status deploy/element-web --timeout=120s

# 5. verify the new digest is live + config still correct
kubectl get pods -l app=element-web -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
kubectl port-forward svc/element-web 18080:80
curl -s http://127.0.0.1:18080/config.json   # UIFeature.registration: false
```

Note: the git SHA stays `ff8abcdb8d` for uncommitted edits, but the image
**digest changes** every rebuild. Always capture and pin the new digest in
the deployment manifest — the tag alone is not immutable.

## Config-only alternative (no rebuild, but loses the welcome page)

`embedded_pages.login_for_welcome: true` in config.json makes
`shouldUseLoginForWelcome()` return true (`utils/pages.ts:28-31`), so
`viewWelcome()` redirects straight to the login page (`MatrixChat.tsx:1100`).
This skips the welcome page entirely — no "Create account" there because
there's no welcome page at all. Only suitable if you don't want a welcome
screen. The source patch above is the better fix.
