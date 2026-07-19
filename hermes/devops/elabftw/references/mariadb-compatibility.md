# MariaDB SQL Compatibility for eLabFTW

eLabFTW's upstream code targets MySQL 8.4. When running on MariaDB 11.4 (via
mariadb-operator), five MySQL-only SQL features cause hard failures. Each has a
portable drop-in replacement verified against `mariadb:11.4.12` and
`mysql:8.4.10`.

## The five MySQL-only features

### 1. `->` / `->>` JSON path operators

MariaDB never implemented these operators at any version. The tokenizer parses
`body` as an identifier, then `-` (subtraction), then chokes on `>` or `>>`.

```
SELECT body->>'$.deadline' FROM notifications;
-- MySQL 8.4: works (returns the JSON value, unquoted)
-- MariaDB 11.4: ERROR 1064 near '>>"$.deadline"'
```

**Replacement**: `JSON_UNQUOTE(JSON_EXTRACT(col, '$.path'))`

This is also the codebase convention — every other JSON query in eLabFTW uses
`JSON_EXTRACT()`/`JSON_UNQUOTE()` functions. The `->>` shorthand appears in
only 5 places (an inconsistency in the codebase).

### 2. `MEMBER OF (expr)`

MariaDB does not implement the `MEMBER OF` operator.

```
SELECT 1 MEMBER OF (JSON_ARRAY(1,2,3));
-- MySQL 8.4: returns 1
-- MariaDB 11.4: ERROR 1064 near 'OF (JSON_ARRAY(...))'
```

**Replacement**: `JSON_CONTAINS(expr, value)`

- For sprintf'd integers: `JSON_CONTAINS(JSON_EXTRACT(col, '$.teams'), '5')`
- For bound parameters: `JSON_CONTAINS(JSON_EXTRACT(col, '$.users'), CAST(:userid AS CHAR))`

`CAST(x AS CHAR)` is the portable way to make a bound int look like a JSON
scalar for `JSON_CONTAINS`. (`CAST(x AS JSON)` doesn't exist on MariaDB — see
below.)

### 3. `CAST(x AS JSON)`

MariaDB does not support `CAST(... AS JSON)`.

```
SELECT CAST('[1, 9]' AS JSON);
-- MySQL 8.4: works
-- MariaDB 11.4: ERROR 1064 near 'JSON)'
```

**Replacement**: `JSON_EXTRACT(x, '$')`

This parses a JSON document string into a JSON value — the exact semantic of
`CAST AS JSON`. Verified that it preserves types correctly:
- `'42'` → `42` (number, not string)
- `'"hello"'` → `"hello"` (string, not double-quoted)
- `'true'` → `true` (boolean)
- `'[1,2,3]'` → `[1, 2, 3]` (array)

Used in `AbstractEntity.php` where the comment says "CAST as json is necessary
to avoid double encoding" — `JSON_EXTRACT(:value, '$')` preserves that semantic.

Also used in `JSON_OVERLAPS` calls: `JSON_OVERLAPS(a, CAST('[...]' AS JSON))`
becomes `JSON_OVERLAPS(a, '[...]')` — `JSON_OVERLAPS` accepts a plain string
literal as a JSON document on MariaDB (no CAST needed at all).

### 4. `ANY_VALUE(x)`

MariaDB does not implement `ANY_VALUE()`.

```
SELECT ANY_VALUE(title) FROM exp GROUP BY id;
-- MySQL 8.4: works (silences ONLY_FULL_GROUP_BY)
-- MariaDB 11.4: ERROR 1305 FUNCTION test.ANY_VALUE does not exist
```

**Replacement**: `MAX(x)`

When the LEFT JOIN already pins to a single row (via `MIN(ordering)` or
`MAX(created_at)` subqueries), `MAX()` returns that one value. It satisfies
`ONLY_FULL_GROUP_BY` and is valid on both MySQL and MariaDB.

### 5. `Update.php` version gate

`src/Elabftw/Update.php` checks the server version by taking the first
character of `PDO::ATTR_SERVER_VERSION` and casting to int:

```php
$mysqlVersion = (int) mb_substr($this->Db->getAttribute(PDO::ATTR_SERVER_VERSION) ?? '1', 0, 1);
if ($mysqlVersion < 8) {
    throw new ImproperActionException('It looks like MySQL server version is less than 8...');
}
```

MySQL 8.x → first char `8` → passes. MariaDB 11.4 → first char `1` → fails.

**Fix**: Remove the entire version-check block. The remaining schema-version
gates (37/41) are legitimate and must stay.

## Affected files (as of July 2026)

| File | Features fixed |
|---|---|
| `src/Services/EmailNotifications.php` | `->>` |
| `src/Models/Notifications/UserNotifications.php` | `->>` |
| `src/Models/UnfinishedSteps.php` | `->>`, `MEMBER OF` |
| `src/Elabftw/CanSqlBuilder.php` | `->>`, `MEMBER OF`, `JSON_OVERLAPS`+`CAST AS JSON` |
| `src/Elabftw/EntitySqlBuilder.php` | `->>`, `MEMBER OF`, `JSON_OVERLAPS`+`CAST AS JSON`, `ANY_VALUE` |
| `src/Models/AbstractEntity.php` | `CAST AS JSON` |
| `src/Elabftw/Update.php` | version gate removal |
| `web/app/controllers/ApiController.php` | Authorization-header session fallback (not SQL, but MariaDB cascade fix — see below) |

## Cascade: SQL error → auth failure

The `ApiController.php` auth fallback is NOT a SQL fix, but it's a required
consequence of the MariaDB migration. When eLabFTW runs behind an external
reverse proxy that injects an `Authorization` header (e.g. OIDC Bearer token
from `elab.ceitec.cz`), the API controller assumes it's an eLabFTW API key,
calls `readFromApiKey()` which fails, and throws 401 with no session fallback.

This cascades with the SQL errors: `App::boot()` calls
`UserNotifications::readAll()` (which uses `->>"$.deadline"`), and if that
throws, the user object is never loaded. Then `isSysadmin()` is called on an
empty `userData` array → PHP warning → returns false → "Authentication required".

The fix is a `try/catch(UnauthorizedException)` around the API key lookup that
falls back to checking `$App->Session->get('is_auth')`. See the elabftw SKILL.md
for the exact code.

## Verification recipe

Test each replacement against both MariaDB 11.4 and MySQL 8.4:

```bash
# MariaDB 11.4 (the target)
docker run --rm -d --name mdb -e MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=yes mariadb:11.4
sleep 25
docker exec mdb mariadb -uroot -e "CREATE DATABASE test; ..."
# run the rewritten query — should succeed

# MySQL 8.4 (the project's test DB — no-regression check)
docker run --rm -d --name mysql84 -e MYSQL_ALLOW_EMPTY_PASSWORD=yes mysql:8.4
sleep 30
docker exec mysql84 mysql -uroot -e "CREATE DATABASE test; ..."
# run the same query — should also succeed (no regression)
```

The project's Codeception test suite (in `elabtmp` container) runs against
MySQL 8.4. It can only prove no-regression on MySQL — it CANNOT validate the
MariaDB fix. Always test SQL changes against a `mariadb:11.4` container.

## Full-sweep grep

After patching, verify no MySQL-only syntax remains:

```
grep -rn '->>' src/       # should be 0 (note: ->> also matches in comments/code arrows)
grep -rn 'MEMBER OF' src/  # should be 0
grep -rn 'AS JSON' src/    # should be 0
grep -rn 'ANY_VALUE' src/  # should be 0
```

(Use `rg` with appropriate escaping — the `->` operator trips up some grep
implementations. `search_files` with the pattern `MEMBER OF` works.)
