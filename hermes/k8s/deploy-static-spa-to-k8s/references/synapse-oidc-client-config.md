# Synapse OIDC client-side configuration (Synapse as relying party)

Configure Synapse to delegate authentication to an OIDC provider (e.g. Dex),
without touching the IdP itself. Synapse is the relying party (RP); endpoints,
JWKS etc. are discovered automatically from the issuer's
`/.well-known/openid-configuration`.

Verified against Synapse 1.156.0 + Dex (issuer `https://login.cloud.e-infra.cz`).

## Key behavior: SSO auto-provisions accounts; `enable_registration` is irrelevant

`enable_registration: false` only blocks the REST registration endpoint
(`/_matrix/client/r0/register`). It does NOT block SSO/OIDC login. On first
successful OIDC login, Synapse **auto-provisions** (auto-creates) a Matrix
account for the user — no admin pre-creation needed. This is the
"autoregistered" behavior. Eligibility is controlled at the IdP (whoever the
IdP lets log in gets a Matrix account).

So `enable_registration: false` + OIDC is the common secure setup: no public
sign-up, but IdP-authenticated users get accounts automatically.

## What to add to homeserver.yaml (in `secret-synapse-config.yaml`)

Two things are required: `public_baseurl` (Synapse needs it to construct its own
OIDC redirect callback) and the `oidc_providers` block.

```yaml
public_base_url: "https://synapse-<namespace>.dyn.cloud.e-infra.cz"

oidc_providers:
  - idp_id: dex
    idp_name: "e-INFRA CZ (Dex)"
    idp_brand: "dex"
    issuer: "https://login.cloud.e-infra.cz"
    client_id: "synapse"
    client_secret: "<client secret from the IdP>"
    scopes: ["openid", "profile", "email"]
    user_mapping_provider:
      config:
        localpart_template: "{{ user.preferred_username|default(user.sub) }}"
        display_name_template: "{{ user.name|default(user.preferred_username)|default(user.email) }}"
```

Synapse discovers the authorization/token/userinfo endpoints and JWKS URI from
the issuer's discovery doc automatically — do not hardcode them. Verify the
discovery doc before configuring:

```sh
curl -sS https://<issuer>/.well-known/openid-configuration | python3 -m json.tool
```

## Apply + verify

```sh
kubectl apply -f secret-synapse-config.yaml
kubectl rollout restart deploy/synapse
kubectl rollout status deploy/synapse --timeout=180s

# health
curl -sS https://synapse-<namespace>.dyn.cloud.e-infra.cz/health   # OK

# login flows — should now include m.login.sso + m.login.token
curl -sS https://synapse-<namespace>.dyn.cloud.e-infra.cz/_matrix/client/v3/login \
  | python3 -c "import sys,json; print([f['type'] for f in json.load(sys.stdin)['flows']])"
# expect: ['m.login.sso', 'm.login.token', 'm.login.password', 'm.login.application_service']

# IdP advertised
curl -sS https://synapse-<namespace>.dyn.cloud.e-infra.cz/_matrix/client/v3/login \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print([i for i in d['flows'] if i['type']=='m.login.sso'])"
# expect: [{'type':'m.login.sso','identity_providers':[{'id':'oidc-dex','name':'e-INFRA CZ (Dex)','brand':'dex'}]}]

# no OIDC/config errors in logs
kubectl logs deploy/synapse --tail=200 | grep -iE "oidc|error|traceback" | tail
```

## Redirect URI to register at the IdP (Synapse-brokered SSO flow)

Synapse is the RP, so the IdP redirects back to **Synapse**, not to element-web.
The callback URI Synapse uses is constructed from `public_base_url`:

```
https://synapse-<namespace>.dyn.cloud.e-infra.cz/_matrix/client/v3/login/sso/redirect
```

Register this at the Dex (or other IdP) client config under `redirectURIs` for
the `synapse` client. element-web needs nothing registered at the IdP in this
flow — it talks to Synapse, which brokers the SSO.

(element-web would only need its own redirect URI registered at the IdP for the
newer native-OIDC delegated-auth flow where element-web itself is the RP — not
what's configured here.)

## `prompt=create` / OIDC registration flow (element-web side, informational)

element-web supports a separate OIDC "registration" UX if the IdP advertises
`"create"` in `prompt_values_supported` (`apps/web/src/utils/oidc/isUserRegistrationSupported.ts`).
Dex does NOT advertise it (discovery shows `prompt_values_supported: None`), so
element-web won't show a separate "register via OIDC" button. This is fine —
SSO login still works and still auto-provisions the account on first login. No
element-web config change is needed for the SSO button to appear; element-web
discovers the `m.login.sso` flow from Synapse's login response automatically.

## Optional: gate on a claim

Synapse's `user_mapping_provider` can reject users lacking a specific claim via
`required_attributes` (commented out in the config block above). For richer
group/role-based gating, write a custom `user_mapping_provider` module that
throws for unauthorized claims. The standard approaches:
1. IdP-side user filtering (strongest — users never reach Synapse).
2. `required_attributes` in the config.
3. Custom `user_mapping_provider` that validates claims and throws.

There is no built-in "admin-approve-each-SSO-user" toggle.
