# Test Layers

Behavior is tested once, at the action; each surface tests only its own wiring.

## Layers

| Layer | Location | Invokes via | Covers |
|---|---|---|---|
| Unit | `tests/Unit/` | the class directly | Pure logic: value objects, encoders, calculations |
| Actions | `tests/Feature/*ActionsTest.php` | `app({Action}::class)->execute(...)` | Business rules, edge cases, guards, events |
| HTTP | `tests/Feature/Http/` | `$this->postJson(route('{package}.…'))` | Status codes, validation mapping, authorization, JSON paths |
| Console | `tests/Feature/Console/` | `$this->artisan('{package}:…')` | Arguments, prompts, output, exit codes |
| Other surfaces | `tests/Feature/{Surface}/` | the surface's own entry point | Its envelope, errors, parity with HTTP |
| Architecture | `tests/ArchTest.php` | `arch()` | Structural rules ([[arch-tests]]) |

## Rules

- Do not repeat a business case per surface. A "cannot delete while in use" rule is one action test, not one per surface; the HTTP test only checks that the refusal maps to the right status.
- A surface test proves the surface reaches the action and shapes its result: routing, validation, authorization ([[authorization]]), status, and the resource payload ([[resources]]).
- HTTP tests refer to routes by name, never by literal URL ([[routes]]).
- Every package's test base (`TestCase`, or `tests/Pest.php` where there is no base class) calls `Http::preventStrayRequests()` before each test, so a request no test has faked fails instead of reaching a real service. A test once sent real requests to OpenAI. Fake what a test needs with `Http::fake([...])`.
- Set up data with model factories. Shared fixtures (fake implementations, test policies, extra servers) live in `tests/Fixtures/`.

## UI screens

A package that ships screens checks each one for accessibility twice:

- **Unit tests.** Every screen, widget and shell-action test ends with an axe-core check at WCAG 2.2 AA (tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa`) on what it mounted, in each state it puts the screen in. With a dialog open, check the dialog: the page behind it is hidden by design. Switch a rule off only for a named upstream bug, with a comment saying so.
- **The browser.** A CI job serves the screens and runs axe over each one in a real browser, light and dark, for what a DOM without layout cannot judge: colour contrast, landmarks, label and name agreement.

Keep a hand-written accessibility assertion only for what axe does not check: required-field marks, status said in text, live regions, focus moving into and back out of a dialog.

## Unit vs feature

- `tests/Unit/` is plain PHP: no `TestCase`, no framework boot. Instantiate the class directly.
- `tests/Feature/` boots the package (Testbench and its service provider) for anything that needs the container, config, database, routes or macros.
- Put a test in `Feature` only when it uses what the boot provides; do not pull the framework into a test that does not use it.

```php
// tests/Pest.php
uses(TestCase::class)->in('Feature'); // Unit stays framework-free
```

## Reference implementation (Refactor Circus)

```php
// tests/TestCase.php
protected function setUp(): void
{
    parent::setUp();

    Http::preventStrayRequests();
}
```

For Atrium screens, `expectAccessible(wrapperOrElement)` from `@refactor-circus/atrium/testing` is the unit check, and Atrium's `.github/workflows/a11y.yml` is the browser job: a package calls it with `workflow_call` (`package`, and `only` for its own path prefix).

`RefactorCircus\Keystone\Testing\Parity::gaps()` lists actions a surface cannot reach, so a parity test can assert every action is offered on each surface the package has.
