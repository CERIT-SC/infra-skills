---
name: elabftw
description: Deploy and operate eLabFTW on this cluster — building the non-root Docker image, fixing MySQL-only SQL for MariaDB compatibility, creating the sysadmin user, and configuring external auth (oauth2-proxy). Load when working on the eLabFTW deployment in /home/karel/elabftw or any eLabFTW MariaDB compatibility issue.
---

# eLabFTW Deployment & Operations

eLabFTW is deployed in this cluster at `elab-personal-cerituser-ns.dyn.cloud.e-infra.cz`. It runs on MariaDB 11.4 (via mariadb-operator), not MySQL — the upstream code assumes MySQL 8.x and requires compatibility fixes. The non-root Docker image is built locally (not pushed to the registry unless explicitly requested).

## MariaDB compatibility — the core issue

eLabFTW's upstream code uses five MySQL-8-only SQL features that MariaDB does not implement (verified against MariaDB 11.4.12). These must be patched in the source before building the image. See `references/mariadb-compatibility.md` for the full list of replacements, affected files, and verification recipes.

| MySQL 8 only | MariaDB-portable | Files affected |
|---|---|---|
| `col->>'$.path'` | `JSON_UNQUOTE(JSON_EXTRACT(col, '$.path'))` | EmailNotifications, UserNotifications, UnfinishedSteps, CanSqlBuilder, EntitySqlBuilder |
| `x MEMBER OF (expr)` | `JSON_CONTAINS(expr, x)` | UnfinishedSteps, CanSqlBuilder, EntitySqlBuilder |
| `JSON_OVERLAPS(a, CAST('[...]' AS JSON))` | `JSON_OVERLAPS(a, '[...]')` | CanSqlBuilder, EntitySqlBuilder |
| `CAST(:v AS JSON)` | `JSON_EXTRACT(:v, '$')` | AbstractEntity |
| `ANY_VALUE(x)` | `MAX(x)` | EntitySqlBuilder |

Additionally, `src/Elabftw/Update.php` has a version check that takes the first character of `PDO::ATTR_SERVER_VERSION` and rejects if `< 8`. MariaDB 11.4 reports as `11.4...` so the first char is `1`, which fails. Remove this check entirely.

**Critical**: the project's test suite runs against MySQL 8.4, where the original code passes. The suite CANNOT catch MariaDB compatibility bugs. Always test SQL changes against a `mariadb:11.4` container separately.

## Building the Docker image

Two-stage build from the repo root (`/home/karel/elabftw`):

1. **Upstream `elabftw/elabimg:stable`**: `docker build -t elabftw/elabimg:stable --build-arg BUILD_ALL=1 -f containers/elabimg/Dockerfile .` — compiles Go helpers, builds nginx from source, runs yarn install + webpack production build + composer install. Takes ~5 minutes. Use `BUILD_ALL=0` for a dev image (skips asset build).

2. **Non-root variant**: `docker build -t elabftw/elabimg-nonroot:dev -f containers/elabimg-nonroot/Dockerfile containers/elabimg-nonroot` — derives from the upstream image, pre-creates nginx user (UID/GID 101), pre-owns writable dirs, overrides nginx to listen on 8080, sets `USER 101:101`. CIS-compliant.

Tag for pushing: `cerit.io/ai-karel/elabftw:dev` (the `cerit.io/elab/` namespace does NOT have push access with current credentials). Capture the digest from push output and pin it in `deploy/helm/elabftw/values.yaml`.

**Only push when explicitly asked.** The user's default is: build locally, do not push.

## Operations

### Creating a sysadmin when the users table is empty

If `db:install` was run without `--email`, the users table will be empty and you can't reach sysconfig.php (chicken-and-egg: no auth -> no sysconfig -> no way to create users). Create a sysadmin directly via PHP in the running container:

```bash
kubectl exec elabftw-web-<pod> -- php -r '
require_once "/elabftw/vendor/autoload.php";
use Elabftw\Models\Users\Users;
$Users = new Users();
$Users->createOne("admin@elabftw.local", array(1), "Sys", "Admin", password_hash("PASSWORD", PASSWORD_DEFAULT));
$Db = Elabftw\Elabftw\Db::getConnection();
$Db->q("UPDATE users SET is_sysadmin = 1, validated = 1 WHERE email = \"admin@elabftw.local\"");
'
```

### External auth (oauth2-proxy)

When `oidc.enabled: true` in Helm values, oauth2-proxy runs as a Traefik forward-auth service and injects `X-Forwarded-*` headers. eLabFTW reads these via `$_SERVER` keys, which means the `extauth_*` config values must use the `HTTP_` prefix format (PHP/nginx converts `X-Forwarded-Email` to `HTTP_X_FORWARDED_EMAIL`).

**Important**: The external reverse proxy at `elab.ceitec.cz` (outside the cluster) uses `--set-xauthrequest=true` on oauth2-proxy, which injects `X-Auth-Request-*` headers (not `X-Forwarded-*`). The `$_SERVER` key mappings for this setup are:

| extauth config key | Value ($_SERVER key) | oauth2-proxy header |
|---|---|---|
| `extauth_email` | `HTTP_X_AUTH_REQUEST_EMAIL` | X-Auth-Request-Email |
| `extauth_remote_user` | `HTTP_X_AUTH_REQUEST_USER` | X-Auth-Request-User |
| `extauth_firstname` | `HTTP_X_AUTH_REQUEST_GIVEN_NAME` | X-Auth-Request-Given-Name (requires alpha config with `additionalClaims: [given_name]`) |
| `extauth_lastname` | `HTTP_X_AUTH_REQUEST_FAMILY_NAME` | X-Auth-Request-Family-Name (requires alpha config with `additionalClaims: [family_name]`) |
| `extauth_teams` | `HTTP_X_AUTH_REQUEST_GROUPS` | X-Auth-Request-Groups |

**Two header families from oauth2-proxy**: With the legacy config, `--set-xauthrequest=true` injects `X-Auth-Request-*` response headers and `--pass-user-headers` (on by default) injects `X-Forwarded-*` request headers. They carry the same data but use different names. The Traefik `forwardAuth.authResponseHeaders` list determines which ones reach the backend. For the eLabFTW setup at `elab.ceitec.cz`, `X-Auth-Request-*` headers are used.

**For given_name/family_name/eduperson_entitlement**: these are NOT standard oauth2-proxy headers — they require oauth2-proxy v7.14+ with the alpha config (`additionalClaims` + `injectRequestHeaders`). Without the alpha config, use `X-Auth-Request-Preferred-Username` for both firstname and lastname (it carries the display name, which is better than `?`).

### oauth2-proxy v7.15+ alpha config (in-cluster deployment)

When `oidc.enabled: true`, the chart deploys oauth2-proxy v7.15.3 using the **alpha config** format (not legacy flags). The alpha config is a ConfigMap mounted at `/etc/oauth2-proxy/alpha-config.yaml` and loaded with `--alpha-config=/etc/oauth2-proxy/alpha-config.yaml`.

**Critical**: when using the alpha config, the following legacy flags are NOT recognized and cause a crash:
- `--set-xauthrequest` → use `injectResponseHeaders` in alpha config instead
- `--set-authorization-header` → use `injectRequestHeaders` in alpha config instead
- `--pass-authorization-header` → same as above
- `--provider` / `--oidc-issuer-url` / `--client-id` / `--client-secret` → these are now in the `providers` section of the alpha config

The alpha config (`templates/oauth2-proxy-alpha-config.yaml`) defines:
- `providers` — OIDC provider with `clientID`, `clientSecret`, `oidcConfig.issuerURL`
- `additionalClaims` — claims to extract from the ID token (e.g. `given_name`, `family_name`, `eduperson_entitlement`)
- `injectRequestHeaders` — maps claims to custom request headers (`X-Auth-Request-Given-Name`, `X-Auth-Request-Family-Name`, `X-Auth-Request-Groups` from `eduperson_entitlement`)

Flags that ARE still valid alongside `--alpha-config`: `--cookie-secret`, `--redirect-url`, `--email-domain`, `--cookie-secure`, `--cookie-samesite`, `--reverse-proxy`. The `--code-challenge-method` flag is NOT valid with alpha config — PKCE goes in the alpha config's provider section as `code_challenge_method: S256` (snake_case YAML key, at the `Provider` level — a sibling of `oidcConfig`, NOT inside it). Alpha config YAML keys are snake_case (matching the struct's `yaml:` tags), e.g. `code_challenge_method`, `issuer_url` (but the struct also accepts `issuerURL` for backwards compat). When in doubt about field names, check the Go struct's `yaml:` tag at https://github.com/oauth2-proxy/oauth2-proxy/blob/v7.15.3/pkg/apis/options/providers.go.

The `forwardAuth.authResponseHeaders` list in the Traefik Middleware must include all custom header names you inject, otherwise Traefik won't forward them to the backend.

### Pod auto-restart on config changes

Add a `checksum` annotation to the oauth2-proxy Deployment's pod template so it restarts when the alpha config ConfigMap changes:

```yaml
template:
  metadata:
    annotations:
      checksum/alpha-config: {{ include (print $.Template.BasePath "/oauth2-proxy-alpha-config.yaml") . | sha256sum }}
```

This hashes the entire alpha config template — any change (new claim, changed issuer, etc.) changes the hash and triggers a rolling restart on `helm upgrade`.

### Complete alpha config header injection

The alpha config replaces ALL legacy header flags. Every header eLabFTW needs must be explicitly listed in `injectRequestHeaders`. The complete set:

```yaml
injectRequestHeaders:
  - name: X-Auth-Request-User
    values:
      - claimSource: { claim: user }
  - name: X-Auth-Request-Email
    values:
      - claimSource: { claim: email }
  - name: X-Auth-Request-Preferred-Username
    values:
      - claimSource: { claim: preferred_username }
  - name: X-Auth-Request-Groups
    values:
      - claimSource: { claim: eduperson_entitlement }  # CESNET e-INFRA uses this as groups
  - name: X-Auth-Request-Given-Name
    values:
      - claimSource: { claim: given_name }
  - name: X-Auth-Request-Family-Name
    values:
      - claimSource: { claim: family_name }
injectResponseHeaders:
  - name: Authorization
    values:
      - claimSource: { claim: id_token, prefix: "Bearer " }
```

If you omit the standard headers (`user`, `email`, `preferred_username`) and only inject the custom ones (`given_name`, `family_name`), oauth2-proxy will NOT inject the standard headers — it doesn't fall back to legacy behavior when `injectRequestHeaders` is present. The external proxy "does not work at all without those authorization-headers flags" because the alpha config was missing the basic auth headers.

Setting `extauth_email` to `X-Auth-Request-Email` (without `HTTP_`) will silently fail — PHP/nginx stores HTTP headers in `$_SERVER` with the `HTTP_` prefix and dashes converted to underscores. If you can't reach sysconfig.php (not authenticated), set these directly in the DB. Also set `saml_team_default` to a valid team ID (e.g. `1`) so users without a team get assigned.

**The user prefers to configure extauth in the sysconfig UI themselves** — just tell them the correct `$_SERVER` key names to enter. Do not modify eLabFTW source files for extauth configuration; the extauth_* values are stored in the database config table and can be set via the UI or directly via SQL.

eLabFTW does not auto-login when external auth headers are detected — it shows a "Continue" button on the login page. This is by design (upstream comment: "we don't autologin anymore").

## API controller Authorization-header fallback

When eLabFTW is behind an external reverse proxy that injects an `Authorization`
header (e.g. an OIDC Bearer token from Shibboleth/Keycloak at a university), the
API controller (`web/app/controllers/ApiController.php`) sees the header, assumes
it's an eLabFTW API key, calls `readFromApiKey()` which fails to match, and throws
`UnauthorizedException` — with **no fallback to session auth**. The result: all
AJAX API calls (`/api/v2/config`, `/api/v2/users`, etc.) return 401, even though
the user has a valid PHP session. The branding binary endpoint works (200) because
it's explicitly exempted from auth via `isPublicBrandingBinaryRequest`.

**Fix**: wrap the API key lookup in `try/catch(UnauthorizedException)`. If the key
is invalid, fall back to checking `$App->Session->get('is_auth')`. If the session
is valid, proceed as the logged-in user; if not, throw 401 as before.

```php
// web/app/controllers/ApiController.php — the patched auth block
if (!$isPublicBrandingBinaryRequest && $App->Request->server->has('HTTP_AUTHORIZATION') && !str_starts_with(...)) {
    try {
        $ApiKeys = new ApiKeys(new Users());
        $key = $ApiKeys->readFromApiKey($App->Request->server->get('HTTP_AUTHORIZATION') ?? '');
        $App->Users = new AuthenticatedUser($key['userid'], $key['team']);
        $canWrite = (bool) $key['can_write'];
    } catch (UnauthorizedException) {
        if ($App->Session->get('is_auth') !== 1) {
            throw new UnauthorizedException();
        }
    }
}
```

**Symptom**: `Undefined array key "is_sysadmin"` warning in PHP-FPM logs, because
`App::boot()` calls `loadUser()` which calls `UserNotifications::readAll()` — if
that throws (e.g. from the `->>` SQL error on MariaDB), the user object is never
loaded and `userData` stays empty. This is a cascade: the SQL fix must be deployed
first, then the auth fallback fix.

## Redis session storage (Dragonfly)

The Helm chart has a `redis.enabled` value. When set to `true`, it:
1. Adds `USE_REDIS=true` and `REDIS_HOST=elabftw-cache` env vars to the web deployment.
2. Creates a `Dragonfly` CRD instance (`templates/dragonfly.yaml`) named `elabftw-cache` with a Service on port 6379.
3. Creates a NetworkPolicy allowing web pods → Dragonfly on 6379.

PHP sessions are then stored in Redis via `session.save_handler=redis` and `session.save_path=tcp://elabftw-cache:6379` (configured by the entrypoint script when `USE_REDIS=true`).

Key gotchas (see k8s skill for full Dragonfly pitfalls):
- Dragonfly pod labels: `app: elabftw-cache` (NOT `app.kubernetes.io/instance`).
- Minimum 512Mi memory limit (Dragonfly crashes at 256Mi).
- Omit the `authentication` block entirely for no-password mode.

## Deployment workflow

After building and pushing the image, update the digest in Helm values and upgrade:

```bash
# Get secrets for helm upgrade (they're not in values.yaml by default)
export MPW=$(kubectl get secret elabftw-secrets -o jsonpath='{.data.db-password}' | base64 -d)
export RPW=$(kubectl get secret elabftw-secrets -o jsonpath='{.data.db-root-password}' | base64 -d)
export SK=$(kubectl get secret elabftw-secrets -o jsonpath='{.data.secret-key}' | base64 -d)

helm upgrade --install elabftw deploy/helm/elabftw \
  --set database.password="$MPW" \
  --set database.rootPassword="$RPW" \
  --set secretKey="$SK" \
  --wait --timeout 120s
```

Verify the new image is running:
```bash
kubectl get deploy elabftw-web -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl rollout status deploy/elabftw-web --timeout=60s
```

The external domain `elab.ceitec.cz` is served by a reverse proxy outside the
cluster — the cluster HTTPRoute serves `elab-personal-cerituser-ns.dyn.cloud.e-infra.cz`.
The external proxy forwards to the cluster and may inject headers.

## Pitfalls

- **Configuration vs source changes**: When the issue is a configuration value (extauth headers, DB config, team settings), tell the user what to set and where. Do not modify eLabFTW source files or templates for configuration — the user configures these themselves via the sysconfig UI or direct DB access.
- **MySQL vs MariaDB test gap**: eLabFTW's docker-compose ships `mysql:8.4`. The Codeception test suite runs against MySQL 8.4. So the suite CANNOT catch MariaDB compatibility bugs — the original `->>`/`MEMBER OF`/`ANY_VALUE` code passes on MySQL 8.4. Always test SQL changes against `mariadb:11.4` separately.
- **`->` is not just `->>`**: MariaDB rejects both `->` and `->>` as JSON operators. Don't assume `->` (single arrow) works just because `->>` doesn't.
- **`CAST(... AS JSON)` doesn't exist on MariaDB**: Use `JSON_EXTRACT(x, '$')` to parse a JSON document string. This preserves the no-double-encoding semantics (numbers stay numbers, strings don't get re-quoted, bools/arrays preserved).
- **`ANY_VALUE()` doesn't exist on MariaDB**: Use `MAX()` — when the LEFT JOIN pins to a single row, `MAX()` returns that value and satisfies `ONLY_FULL_GROUP_BY`.
- **Image push namespace**: `cerit.io/ai-karel/` has push access; `cerit.io/elab/` does not. Don't waste time retrying pushes to the wrong namespace.
- **docker-compose v1**: This host has `docker-compose` (v1), not `docker compose` (v2 plugin). Use `docker-compose -f` not `docker compose -f`.
- **PHP version**: The host has no PHP binary. Use the `php:8.4-cli` Docker image for `php -l`, or exec into the `elabtmp` test container. eLabFTW requires PHP 8.4 (uses `new X()->method()` chaining which is 8.4+).
- **Verification commands**: `yarn run test` = `tests/run.sh` (Codeception PHP suite, needs containers). `yarn run build` = webpack JS bundle (doesn't touch PHP). For PHP changes, the relevant checks are `php -l` + Codeception unit tests.
- **Codeception test DB pollution**: Running the full unit suite multiple times against the same `elabtmp` DB causes cascading failures (users already created, passwords changed, test data consumed). Always compare failure sets against a baseline run, and prefer running individual test files in isolation for meaningful results.
- **`db:install` is not idempotent for user creation**: If the schema already exists, `db:install` skips entirely (including user creation) — it doesn't just skip the schema. To create a sysadmin when the schema exists but users table is empty, use the PHP one-liner in the Operations section.
- **Cascade failures from SQL errors**: A single SQL error in `UserNotifications::readAll()` (called during `App::boot()`) prevents the user object from loading, which cascades to `isSysadmin()` returning false on an empty `userData` array. Always check pod logs (`kubectl logs`) for the root SQL error before chasing the downstream symptom.
- **APCu config cache**: eLabFTW caches the `config` table in APCu. If you change config values directly in the DB (e.g. setting `extauth_*` via SQL), the running PHP-FPM process still has the old cached values. Restart the pod (`kubectl delete pod -l app=elabftw`) to clear the cache and pick up the new config.
- **External proxy header names**: The in-cluster oauth2-proxy (Traefik forwardAuth) sends `X-Forwarded-*` headers. The external reverse proxy at `elab.ceitec.cz` (with `--set-xauthrequest=true`) sends `X-Auth-Request-*` headers. The `extauth_*` config must use the `$_SERVER` key name (with `HTTP_` prefix, dashes → underscores): e.g. `HTTP_X_FORWARDED_EMAIL` or `HTTP_X_AUTH_REQUEST_EMAIL`. Setting the raw header name (e.g. `X-Auth-Request-Email`) silently fails. If unsure which headers arrive, check the external proxy's forwardAuth `authResponseHeaders` list — Traefik only forwards headers explicitly listed there.
- **oauth2-proxy legacy flags with alpha config**: When using `--alpha-config`, the flags `--set-xauthrequest`, `--set-authorization-header`, `--pass-authorization-header`, `--provider`, `--oidc-issuer-url`, `--client-id`, `--client-secret` are NOT recognized and cause a crash with \"unknown flag\". Provider config and header injection move to the alpha config YAML. Valid flags alongside `--alpha-config` include `--cookie-secret`, `--redirect-url`, `--email-domain`, `--cookie-secure`, `--cookie-samesite`, `--reverse-proxy`. The `--code-challenge-method` flag is also rejected — PKCE goes in the alpha config as `code_challenge_method: S256` (snake_case) at the `Provider` level (sibling of `oidcConfig`, NOT inside it).
- **oauth2-proxy alpha config YAML key naming**: The alpha config uses snake_case YAML keys matching the Go struct's `yaml:` tags (e.g. `code_challenge_method`, not `codeChallengeMethod`). CamelCase keys are rejected with `has invalid keys: codeChallengeMethod`. The `issuerURL` field is an exception — it accepts both `issuerURL` and `issuer_url` for backwards compatibility. When in doubt about a field name, check the struct's `yaml:` tag in `pkg/apis/options/providers.go` for the exact key.
- **eduperson_entitlement as groups**: The CESNET e-INFRA IdP sends `eduperson_entitlement` as the groups claim. In the oauth2-proxy alpha config, add it to `additionalClaims` and inject it as `X-Auth-Request-Groups` via `injectRequestHeaders`. Then set eLabFTW's `extauth_teams` to `HTTP_X_AUTH_REQUEST_GROUPS`.
- **Configuration vs source changes — user preference (strong)**: When the issue is a configuration value (extauth headers, DB config, team settings), tell the user what to set and where — do NOT modify eLabFTW source files or templates. The user explicitly said "do not change the sources, just tell what needs to be done" when offered source changes for extauth. The user configures these themselves via the sysconfig UI or direct DB access. Only modify source for code bugs (SQL compatibility, auth logic). If you've already made source changes for a config issue, revert them.
