# Configuration

Each package has one config file, `config/{package}.php`, that documents itself, defaults to the safe value, and is the only place that reads `env()`.

## One file, documented

- Domains read their keys from the package config and never ship their own file; see [[domain-modules]].
- The file is user-facing documentation. Every section has a banner comment that states what it controls, the values or modes it accepts and what each does, and its security implications.
- A section that exposes routes names the authentication middleware to add before production. This is mandatory.
- A new key without a documented section is an incomplete change.

```php
/*
|--------------------------------------------------------------------------
| HTTP API Routes
|--------------------------------------------------------------------------
|
| The prefix and middleware applied to the {Package} API routes.
| Add authentication middleware (e.g. auth:sanctum) before exposing
| these routes in production.
|
*/
```

## Reading config

- `env()` appears only in the config file, as the default of a key. Code reads `config('{package}.key')`; `env()` returns null once config is cached.
- Config supplies defaults; options a caller passes always win; see [[public-api]].
- Every read casts and carries a hard default for when the key is absent: `(int) ($config['timeout'] ?? 30)`. A published config may be older than the package.

## Safe defaults

- Security settings default to the safe value and are switched off explicitly (`$config['verify_ssl'] ?? true`), never switched on.
- Optional behaviour is an opt-in flag that defaults to `false`, with an env default, coerced with `filter_var(..., FILTER_VALIDATE_BOOLEAN)`, because env strings like `"false"` are truthy.
- A missing or incomplete named entry (a connection with no hosts) throws right away and names the entry. Never fall back to something silently; see [[exceptions]].

## Integration flags

- A sibling package's building block that this package declares on one of its own surfaces is switched by `{package}.{integration}.{surface}`: the owning package's key, then the sibling (`keen`, …) and its capability where it has several (`keen.history`), then the surface (`mcp`, `routes`). For example `{package}.keen.history.mcp` and `{package}.keen.history.routes`. The integration as a whole may also have `{package}.{integration}.enabled`.
- The flag lives in the owning package's config, never the sibling's; the sibling never reads it to decide what to register elsewhere. See [[dependencies]].
- Its default is `true` only when the surface is authenticated or staff-only (an admin MCP server, routes behind auth middleware). A public surface never declares the building block at all, so it has no such flag.
- Read it with a strict `=== true` check ([[service-providers]]) and document it in the section of the surface it extends, stating which audience that surface serves.

```php
'keen' => [
    'history' => [
        'mcp' => filter_var(env('{PACKAGE}_KEEN_HISTORY_MCP', true), FILTER_VALIDATE_BOOLEAN),       // staff MCP server
        'routes' => filter_var(env('{PACKAGE}_KEEN_HISTORY_ROUTES', true), FILTER_VALIDATE_BOOLEAN), // routes behind auth
    ],
],
```

## Table names

- Table names are configurable through a `{package}.tables` map of key to default name. Models resolve `getTable()` from it and migrations use the same keys, never a literal table name; see [[models]] and [[migrations]].
- A published config that lists only some tables keeps the defaults for the rest.

## Database connection

- Every package that owns tables lets a host keep them on a dedicated connection through `{package}.database.connection` (env default `{PACKAGE}_DB_CONNECTION`), documented in its own config section. Null, the default, means the app's default connection.
- Everything that touches the package's tables uses that connection: models (`getConnectionName()`), migrations (`getConnection()`), raw queries, schema checks, transactions and `exists`/`unique` rules (`{connection}.{table}`). Never the `DB` facade or an injected default `ConnectionInterface`, which go to the default connection.
- Joins, subqueries and `whereHas` across the package's tables and host tables (users, teams) only work while both sit on one database; the config section says so.

## Reference implementation (Refactor Circus)

Each package's `Support\Tables` extends Keystone's `Database\Tables`, setting `CONFIG = '{package}.tables'` and `DEFAULTS`; `Tables::name('{entities}')` serves models and migrations. `Tables::connection()` reads `{package}.database.connection`, `Tables::db()` is that connection for queries and transactions, and `Tables::qualified('{entities}')` names a table for validation rules. `tests/ArchTest.php` rejects literal table names with Keystone's `Arch::literalTableNames()` and default-connection access with `Arch::defaultConnectionUses()`. `Support\ServiceProvider::loadApiRoutesFrom()` reads `routes.enabled`, `routes.prefix` and `routes.middleware` from the package config.
