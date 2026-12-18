# Changelog

## Unreleased

- `testing/test-layers`: a package's UI screens pass axe-core at WCAG 2.2 AA in every screen, widget and shell-action unit test (Atrium's `expectAccessible()`) and in a browser job (Atrium's reusable `a11y.yml`); hand-written accessibility assertions stay only for what axe does not check.
- `architecture/dependencies`, `architecture/service-providers`: a package never injects tools, routes or listeners into another package's surfaces. A sibling's cross-package capability (Keen's history tool and route) is a building block the owning package declares itself, behind its own flag; public surfaces never declare it. Cortex's `instructions`/`description` hooks stay allowed, since they change text, not capabilities.
- `architecture/configuration`: integration flags are named `{package}.{integration}.{surface}` (`{package}.keen.history.mcp`, `{package}.keen.history.routes`), live in the owning package's config, and default on only for authenticated or staff surfaces.
- `testing/test-layers`: every package's test base calls `Http::preventStrayRequests()`.
- `models/migrations`, `architecture/service-providers`: packages publish their migrations and never load them. No `loadMigrationsFrom()` in a provider; the host publishes (`{package}-migrations`, optional sets under their own tag) and runs them; the package's `TestCase` loads them for its own suite; a release that adds a migration tells hosts that already published to copy just the new file, since re-publishing re-dates every file.
- `architecture/dependencies`: packages now `require` the sibling packages they integrate with and switch unwanted parts off in config; the base package keeps only generic helpers. Replaces the optional-integration rules (`class_exists()`/`active()` guards, integrations kept out of `require`).
- Packages that own tables support a dedicated database connection, `{package}.database.connection`: models, migrations, raw queries, transactions and validation rules all use it (configuration, models, migrations, actions-events).

## 0.4.0

- Requires PHP 8.5.

## 0.3.0

- Declares its settings under `extra.ring-master` for Ringside (Ring Master's per-repo plugin), which replaces agent-kit. Ringside still reads `extra.agent-kit`, so older installs keep working until they migrate.

## 0.2.0

- 22 architectural standards across architecture, actions, data, models, http, errors and testing, written package-neutral with a Refactor Circus reference implementation section where Keystone applies.
- Every index entry has `kind: architectural`; the test suite enforces it.
- `testing/pest-style` moved to `seeds/` (copied into a project with `agent-kit install --seed`); `php/quality-gates` removed.
- `ArchPreset::register()` applies to the root package's own autoload namespaces by default, or to prefixes you pass.

## 0.1.0

- Seed standards: architecture (actions-events, domain-modules, request-persist), models (lifecycle-events), php (quality-gates), testing (pest-style). The architecture and model standards come from Atrium's copies, generalized for the suite.
- `refactorCircus` arch preset: strict types and no `env()` in package code.
- Canonical `pint.json` (identical to the one in nine suite packages) and a PHPStan include.
