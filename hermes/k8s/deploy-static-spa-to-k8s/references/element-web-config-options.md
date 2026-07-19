# element-web config.json options (verified against source)

Condensed knowledge bank for configuring element-web at runtime via the
ConfigMap-mounted `config.json`. All flags verified against
`apps/web/src/` and `packages/shared-types/lib/config.json.d.ts`.

## Schema location

The config schema lives at `packages/shared-types/lib/config.json.d.ts` —
grep it to confirm a key exists before using it. Top-level boolean flags
found there: `disable_custom_urls`, `disable_guests`,
`disable_login_language_selector`, `disable_3pid_login`. There is **no**
`disable_registration` top-level key — see below.

## Locking the UI to a single homeserver

`"disable_custom_urls": true` removes the "Edit" button next to the
homeserver picker on the login screen (`ServerPicker.tsx:54-70`). Users
cannot type in or switch to a different homeserver; they can only use the
`default_server_config.m.homeserver` you set. Default `false`.

## Disabling registration — two screens, two gates

There is **no** `disable_registration` config key. Registration UI is gated
by the UI feature flag `UIFeature.registration` (`Settings.tsx:1387`,
`UIFeature.ts:17`), default `true`, configurable from `config.json` via
`setting_defaults` (it's in the `LEVELS_UI_FEATURE` level, which reads
from config):

```json
"setting_defaults": {
    "UIFeature.registration": false
}
```

This hides the "Create account" link on the **login page** only
(`Login.tsx:512`). It does NOT hide it on the **welcome page**
(`/#/welcome`) — see `references/welcome-page-registration-gap.md` for the
source patch required there. It is a client-side UI control only — it does
not block the registration API. For real protection, pair it with Synapse's
`enable_registration: false`.

(Note: `"registration_disabled"` appears only as an i18n message string,
shown when the homeserver rejects a register attempt — not a config key.)

## Guest access

`"disable_guests": true` disables guest access at the Element level
(`app.tsx:158`). But Synapse also needs `allow_guest_access: true` in
homeserver.yaml (defaults false), so guests are usually blocked at the
server even when Element would offer them. Set both for strictness.

## Auth when Synapse registration is disabled

`enable_registration: false` blocks the public registration endpoint
(`_matrix/client/r0/register`). It does NOT block login. The intended
account-creation flow with registration disabled:

1. An admin creates users via Synapse's `register_new_matrix_user` CLI,
   which uses the `registration_shared_secret` from homeserver.yaml to
   mint a nonce:

   ```
   kubectl exec -it deploy/synapse -- register_new_matrix_user \
       http://localhost:8008 -c /config/homeserver.yaml
   ```

2. Created users then log in normally at the Element login screen with
   username + password (`m.login.password` flow).

`registration_shared_secret` must be set in homeserver.yaml for this to
work. If you remove it, the only way to create users is editing the DB
directly — generally you keep it.

## Changing config without rebuilding the image

Because `config.json` is supplied at runtime via the ConfigMap (mounted
at `/app/config.json` via subPath — see SKILL.md "Runtime config without
rebuild"), changing any of the above is:

1. Edit `configmap-element-web.yaml` (and optionally the local
   `apps/web/config.json` for dev consistency, though it's gitignored).
2. `kubectl apply -f configmap-element-web.yaml`
3. `kubectl rollout restart deploy/element-web`
4. Verify live: `kubectl port-forward svc/element-web 18080:80`, then
   `curl http://127.0.0.1:18080/config.json` and confirm the flag value.
