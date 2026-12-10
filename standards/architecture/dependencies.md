# Dependencies

A package requires what it integrates with: shared generic runtime comes from the base package, other domains are reached through their public seams, and a sibling package it works with is a plain `require` whose unwanted parts are switched off in config.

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

## Switching integrations off

- Every integration a package adds to another (routes, tools, listeners, audit hooks) is switched by a config flag under the owning package, `{package}.{integration}.enabled`, checked strictly ([[service-providers]], [[configuration]]).
- A host that doesn't want an integration turns its flag off; it never removes the required package.

## Feature flags

- Never require a feature-flag package (such as Pennant) of consumers; gating is the host application's concern.
- A package may ship a feature class for hosts that use one, with the flag package as a dev dependency only.
- Surfaces the package itself can switch off are config flags, checked strictly; see [[service-providers]].

## Reference implementation (Refactor Circus)

The base package is `refactor-circus/keystone`: `Actions\Action`, `Data\Data`, the `Contracts\Action*Event` contracts, `Models\Concerns\DispatchesModelEvents`, `Support\{ServiceProvider,PackageServiceProvider}`, the package registry and authorization. Audit and history live in `refactor-circus/keen`, which packages that audit require; Cortex reads Keystone's package registry and registers every package's MCP server itself, so no package requires Cortex to be agent-ready. Feature-flag management lives in `refactor-circus/pennantplus`, which plugs in like any other package.
