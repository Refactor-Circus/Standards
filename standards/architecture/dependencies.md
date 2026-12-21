# Dependencies

A package requires what it integrates with: shared generic runtime comes from the base package, other domains are reached through their public seams, a sibling package it works with is a plain `require` whose unwanted parts are switched off in config, and no package adds capabilities to another package's surfaces.

## Between domains

- Change another domain's data only by calling its action (`app({Verb}{Entity}Action::class)->execute(...)`), never by writing its models directly — the action owns the transaction and the event pair. See [[actions-events]].
- React to another domain by listening to its action or lifecycle events, not by reaching into its services' internals.
- Depend on another domain's `Contracts/`, `Data/` and models (for reading); keep its `Support/` and private helpers out of reach.
- Framework-free core domains never import an integration domain; integrations depend on the core, not the reverse.
- Package-wide code at the top level ([[domain-modules]]) may be used by every domain.

## Composer `require`

- Shared runtime (base actions, request bases, event contracts, provider bases, authorization) comes only from the base package, which every package in the suite requires. Don't copy it into a package.
- The base package holds only generic helpers that any package uses as-is. A contract, seam or null implementation that exists for one package lives in that package, not the base.
- When a package integrates with a sibling package (calls its classes, implements its contracts, emits its events), it `require`s that package. Don't hide the integration behind `class_exists()`, an `active()` guard or a null implementation in the base package.
- A package the integration needs only in tests stays in `require-dev`.
- Avoid cycles: when two packages would require each other, the one that discovers the other pulls (for example by reading the base package's registry) instead of being pushed to.

## Surfaces belong to their package

- A package never injects tools, routes or listeners into another package's surfaces. Each package declares everything its own MCP server, routes and event listeners expose.
- A sibling package that offers a cross-package capability (a history tool, a history route) ships it as a building block: a tool class, a route registrar or a listener the owning package can use. It does not register it on anyone else's behalf.
- The owning package declares that building block itself, behind its own flag `{package}.{integration}.{surface}` (for example `{package}.keen.history.mcp`, `{package}.keen.history.routes`), checked strictly ([[service-providers]], [[configuration]]).
- The flag defaults on only for authenticated or staff surfaces. A public surface never declares a cross-package building block, so it has no flag for one.
- Text hooks are the exception: a sibling may contribute to another package's `instructions` or `description` text, because that changes wording, not capabilities.

## Switching integrations off

- Every integration a package adds to its own surfaces (routes, tools, listeners, audit hooks) is switched by a config flag under the owning package, checked strictly: `{package}.{integration}.enabled` for the integration as a whole, `{package}.{integration}.{surface}` for one surface of it ([[service-providers]], [[configuration]]).
- A host that doesn't want an integration turns its flag off; it never removes the required package.

## Feature flags

- Never require a feature-flag package (such as Pennant) of consumers; gating is the host application's concern.
- A package may ship a feature class for hosts that use one, with the flag package as a dev dependency only.
- Surfaces the package itself can switch off are config flags, checked strictly; see [[service-providers]].

## Reference implementation (Refactor Circus)

The base package is `refactor-circus/keystone`: `Actions\Action`, `Data\Data`, the `Contracts\Action*Event` contracts, `Models\Concerns\DispatchesModelEvents`, `Support\{ServiceProvider,PackageServiceProvider}`, the package registry and authorization. Audit and history live in `refactor-circus/keen`, which packages that audit require. Keen does not serve history for other packages: it ships the history tool and route as building blocks, and each audited package declares them on its own MCP server and routes behind `{package}.keen.history.mcp` and `{package}.keen.history.routes`, on by default only where those surfaces are authenticated or staff-only. Cortex reads Keystone's package registry and registers every package's MCP server itself, so no package requires Cortex to be agent-ready; its `instructions`/`description` hooks may change a server's text, never its tools. Feature-flag management lives in `refactor-circus/pennantplus`, which plugs in like any other package.
