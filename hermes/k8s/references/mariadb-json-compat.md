# MariaDB ↔ MySQL JSON SQL compatibility

MariaDB speaks the MySQL wire protocol but does **not** implement several
MySQL-8-only JSON SQL features. Apps written and tested against MySQL 8
(eLabFTW ships `mysql:8.4` in its own docker-compose) fail at runtime when
pointed at a MariaDB-operator instance, despite the shared protocol. This file
is the verified compatibility table and portable replacements.

All entries below were confirmed empirically against `mariadb:11.4` and
`mysql:8.4` containers.

## Incompatible operators (fail on MariaDB 11.4, work on MySQL 8.x)

| MySQL 8 syntax | MariaDB 11.4 | Error signature |
|---|---|---|
| `col->'$.path'` | ❌ syntax error | `near '>'$.path'` |
| `col->>'$.path'` | ❌ syntax error | `near '>>"$.path"'` |
| `x MEMBER OF (expr)` | ❌ syntax error | `near 'OF (...)'` |
| `CAST(val AS JSON)` | ❌ syntax error | `near 'JSON))'` |
| `ANY_VALUE(col)` | ❌ function missing | `1305: FUNCTION db.ANY_VALUE does not exist` |
| `JSON_EXTRACT(col, '$.path')` | ✅ works | — |
| `JSON_UNQUOTE(JSON_EXTRACT(col, '$.path'))` | ✅ works | — |
| `JSON_CONTAINS(json_array, needle)` | ✅ works | — |
| `JSON_OVERLAPS(a, b)` | ✅ works | — |
| `JSON_SET(col, '$.k', val)` | ✅ works | — |
| `MAX(col)` / `MIN(col)` (as ANY_VALUE replacement) | ✅ works | — |

## Portable replacements

When porting MySQL-8-only SQL to MariaDB, swap each operator/function for its
portable equivalent. These work on **both** MySQL 8 and MariaDB 10.2+:

| MySQL 8 only | Portable (both engines) |
|---|---|
| `col->>'$.path'` | `JSON_UNQUOTE(JSON_EXTRACT(col, '$.path'))` |
| `x MEMBER OF (json_expr)` | `JSON_CONTAINS(json_expr, x)` |
| `JSON_OVERLAPS(a, CAST('[...]' AS JSON))` | `JSON_OVERLAPS(a, '[...]')` |
| `CAST(:v AS JSON)` (parse a JSON doc string) | `JSON_EXTRACT(:v, '$')` |
| `ANY_VALUE(col)` (silence non-aggregated GROUP BY col) | `MAX(col)` |

### Details and gotchas

**`JSON_CONTAINS` needle form:** the needle must be a JSON scalar string, not a
bare int. For a sprintf'd integer: `JSON_CONTAINS(expr, '5')` (quoted). For a
bound PDO parameter: `JSON_CONTAINS(expr, CAST(:param AS CHAR))` — MariaDB
doesn't support `CAST AS JSON`, but `CAST AS CHAR` makes `JSON_CONTAINS`
interpret the value correctly.

**`JSON_EXTRACT(:v, '$')` replicates `CAST(:v AS JSON)` exactly:** it parses a
pre-encoded JSON document string, preserving type semantics — numbers stay
numbers, strings don't double-encode, bools and arrays are preserved. Verified
for int, string, bool, and array values. Use this to replace `CAST AS JSON`
inside `JSON_SET(...)` calls where the value is a `json_encode()`d string.

**`JSON_OVERLAPS` works on MariaDB 11.4** (with a string-literal second arg,
not `CAST AS JSON`). It was absent in older MariaDB but present by 11.4 — don't
assume it's missing just because other JSON operators are.

**`ANY_VALUE(col)` → `MAX(col)`:** `ANY_VALUE` is a MySQL 5.7+ function used to
silence `ONLY_FULL_GROUP_BY` errors for non-aggregated columns in a GROUP BY.
MariaDB does not implement it (error 1305). `MAX()` is the portable drop-in:
when the LEFT JOIN already pins the column to a single row (common pattern —
the join uses a `MIN(ordering)` or `MAX(created_at)` subquery to select one
row), `MAX()` returns that value and is a valid aggregate under
`ONLY_FULL_GROUP_BY` on both engines. Use `MIN()` equivalently. Only reach for
this replacement when the query structure guarantees one row per group for the
wrapped column; otherwise `MAX`/`MIN` would pick an extreme value rather than
an arbitrary one — but that situation is rare for the "silence the warning"
use case `ANY_VALUE` serves.

## Version-string check gotcha

Apps that gate on MySQL version by parsing the version string will break on
MariaDB even when the SQL itself is portable. Example (eLabFTW
`Update.php`):

```php
$mysqlVersion = (int) mb_substr($this->Db->getAttribute(PDO::ATTR_SERVER_VERSION) ?? '1', 0, 1);
if ($mysqlVersion < 8) { throw ... }
```

This takes the **first character** of the server version. MySQL 8.4 → `"8"` →
passes. MariaDB 11.4 → `"1"` (from `"11.4..."`) → `1 < 8` → throws, even though
MariaDB 11.4 is perfectly capable. When porting a MySQL app to MariaDB, audit
for any `ATTR_SERVER_VERSION` / version-string parsing and either remove the
gate or parse the version correctly (split on `.`, take the major number).

## Discovery recipe

To check whether a codebase uses MySQL-8-only SQL, grep for:

- `->>` and `->`  (the JSON-path shorthand operators — grep for `->>\$` and `->\$`)
- `MEMBER OF`
- `CAST(... AS JSON)`
- `ANY_VALUE`
- `ATTR_SERVER_VERSION` (version-string gates)

Then run each affected query against a `mariadb:11.4` container to confirm the
failure and validate the portable replacement:

```bash
docker run --rm -d --name mdb114 -e MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=yes mariadb:11.4
# wait for healthy, then: mariadb -uroot test -e "SELECT ..."
docker rm -f mdb114
```
