# oauth2-proxy OIDC configuration

## Issuer URL — common 404

When configuring [oauth2-proxy](https://oauth2-proxy.github.io/) with an OIDC
provider, the `--oidc-issuer-url` (or `OIDC_ISSUER_URL`) must be the **issuer
base URL**, NOT the full discovery endpoint.

oauth2-proxy (via the go-oidc library) appends
`/.well-known/openid-configuration` to the issuer URL itself. If you pass the
full discovery URL, the proxy builds:

```
https://login.example.com/oidc/.well-known/openid-configuration/.well-known/openid-configuration
```

…which 404s. The error looks like:

```
ERROR: Failed to initialise OAuth2 Proxy: error initialising provider:
could not create provider data: error building OIDC ProviderVerifier:
could not get verifier builder: error while discovery OIDC configuration:
failed to discover OIDC configuration: unexpected status "404":
```

### Fix

Drop the `/.well-known/openid-configuration` suffix:

```
# WRONG
--oidc-issuer-url=https://login.e-infra.cz/oidc/.well-known/openid-configuration

# RIGHT
--oidc-issuer-url=https://login.e-infra.cz/oidc/
```

### Also: match the `issuer` field exactly

go-oidc performs **issuer verification** — the `issuer` field inside the
returned discovery document must match the configured issuer URL. So after
fixing the path, open the discovery URL in a browser, copy the exact `issuer`
string from the JSON, and use that verbatim (including or excluding the trailing
slash — match exactly). A mismatch surfaces as a later "issuer did not match"
error after the 404 is resolved.

## Injecting custom OIDC claims as headers (alpha config)

oauth2-proxy v7.14+ supports an **alpha config** format that can inject
arbitrary OIDC ID-token claims as request headers to the upstream. This is
essential when the backend app needs claims beyond the standard
`email`/`user`/`groups`/`preferred_username` that `--set-xauthrequest` and
`--pass-user-headers` provide (e.g. `given_name`, `family_name`, `department`).

### How it works

1. Switch from individual `--provider`/`--oidc-issuer-url`/`--client-id` flags
   to `--alpha-config=/etc/oauth2-proxy/alpha-config.yaml`.
2. In the alpha config, list `additionalClaims` on the provider to extract
   custom claims from the ID token (or userinfo endpoint if `profileURL` is set).
3. Use `injectRequestHeaders` with `claimSource` to inject them as named headers.
4. List every injected header in the Traefik `forwardAuth.authResponseHeaders`
   — Traefik only forwards headers explicitly listed there.

### Alpha config example (ConfigMap in Helm)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: oauth2-proxy-alpha-config
data:
  alpha-config.yaml: |
    server:
      BindAddress: "0.0.0.0:4180"

    providers:
      - id: oidc
        provider: oidc
        clientID: "my-client-id"
        clientSecret: ${OIDC_CLIENT_SECRET}
        oidcConfig:
          issuerURL: "https://idp.example.com/oidc/"
          codeChallengeMethod: S256    # PKCE — must be here, NOT as --code-challenge-method CLI flag
        # Extract these claims from the ID token so they're available
        # to injectRequestHeaders below.
        additionalClaims:
          - given_name
          - family_name
          - eduperson_entitlement    # CESNET e-INFRA: group/role entitlements

    injectRequestHeaders:
      - name: X-Auth-Request-Given-Name
        values:
          - claimSource:
              claim: given_name
      - name: X-Auth-Request-Family-Name
        values:
          - claimSource:
              claim: family_name
      - name: X-Auth-Request-Groups
        values:
          - claimSource:
              claim: eduperson_entitlement
```

### Deployment args change

When using the alpha config, the oauth2-proxy container args change from
individual provider flags to a single config reference:

```yaml
args:
  - --alpha-config=/etc/oauth2-proxy/alpha-config.yaml
  - --cookie-secret=$(OIDC_COOKIE_SECRET)
  - --redirect-url=https://app.example.com/oauth2/callback
  - --email-domain=*
  - --cookie-secure=true
  - --cookie-samesite=lax
  - --reverse-proxy=true
```

**Critical**: when `--alpha-config` is used, the following legacy flags are NOT
recognized and cause a crash with "unknown flag":
- `--set-xauthrequest` → use `injectResponseHeaders` in alpha config instead
- `--set-authorization-header` → use `injectRequestHeaders` in alpha config instead
- `--pass-authorization-header` → same as above
- `--provider` / `--oidc-issuer-url` / `--client-id` / `--client-secret` →
  these are now in the `providers` section of the alpha config
- `--http-address` → handled by `server.BindAddress` in the alpha config
- `--code-challenge-method` → put it in `oidcConfig.codeChallengeMethod` inside
  the alpha config instead (see alpha config example above — `codeChallengeMethod: S256`)

Valid flags that CAN be used alongside `--alpha-config`: `--cookie-secret`,
`--redirect-url`, `--email-domain`, `--cookie-secure`, `--cookie-samesite`,
`--reverse-proxy`, `--config` (for a legacy config file alongside the alpha
config).

**Pitfall — `--code-challenge-method` is NOT recognized with `--alpha-config`.**
Although the flag exists in the legacy flag set, the alpha config parser does not
accept it as a CLI arg. PKCE must be configured as
`oidcConfig.codeChallengeMethod: S256` in the alpha config YAML instead. The
log may warn about PKCE not being set, which is misleading — the fix is to add
it to the alpha config, not to add the CLI flag.

### forwardAuth authResponseHeaders

The Traefik `forwardAuth` middleware must list **every** header to forward to
the backend. If a header isn't listed, it's silently dropped and the backend
never sees it:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: app-forward-auth
spec:
  forwardAuth:
    address: http://app-oauth2-proxy:4180/oauth2/auth
    authResponseHeaders:
      - X-Forwarded-User
      - X-Forwarded-Email
      - X-Forwarded-Preferred-Username
      - X-Forwarded-Groups
      - X-Auth-Request-User
      - X-Auth-Request-Email
      - X-Auth-Request-Preferred-Username
      - X-Auth-Request-Groups
      - X-Auth-Request-Given-Name
      - X-Auth-Request-Family-Name
      - Authorization
    trustForwardHeader: true
```

### Available built-in claims (no additionalClaims needed)

These are always available as `claimSource.claim` values:
`access_token`, `id_token`, `created_at`, `expires_on`, `refresh_token`,
`email`, `user`, `groups`, `preferred_username`.

Any other claim (e.g. `given_name`, `family_name`, `department`) must be listed
in `additionalClaims` on the provider, otherwise `GetClaim()` returns empty.

### Client secret via env var in alpha config

The alpha config YAML supports `${ENV_VAR}` interpolation. Mount the secret as
an env var and reference it as `clientSecret: ${OIDC_CLIENT_SECRET}` — do NOT
put the literal secret in the ConfigMap.
