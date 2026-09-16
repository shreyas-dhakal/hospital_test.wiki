# Development workflow

Dirghayu has two related development tracks: the Laravel hospital portal and the generated Tree-sitter parser package. Start with [Getting started](../overview/getting-started.md), then keep a change focused on one track unless the change explicitly crosses the boundary.

## Edit loop

1. Create a focused branch and inspect the route, controller, model, migration, view, or binding that owns the behavior.
2. For portal work, update the smallest coherent set under `app`, `routes`, `resources`, or `database`.
3. For parser work, change the grammar source at `grammar.js`; do not hand-edit generated `src/grammar.json`, `src/node-types.json`, or `src/parser.c`.
4. Add or update tests beside the affected behavior. Portal tests use Pest; binding tests live in their language-specific binding directories.
5. Run the relevant checks in [Testing](testing.md), format PHP with Pint when appropriate, and build frontend or native artifacts when those paths changed.
6. Review the diff, migration reversibility, authorization middleware, validation, and generated-file changes before committing.

## Portal change checklist

- Public routes and staff routes remain distinguishable in `routes/web.php` and `routes/auth.php`.
- Mutating staff routes stay behind `auth`; dashboard access also requires `verified`.
- New persisted fields have a migration and matching model fillable/cast/relationship behavior.
- Blade forms retain CSRF protection and display validation errors.
- User-visible behavior is covered under `tests/Feature`.

## Parser change checklist

- Regenerate the parser with the Tree-sitter CLI after grammar changes.
- Run `make test` and the binding-specific tests/builds relevant to the change.
- Keep the exported language name and ABI-compatible generated C interface stable; see [Grammar generation](../packages/grammar-generation.md) and [Parser bindings](../packages/parser-bindings.md).

## Handoff

Describe behavior, setup assumptions, migrations, tests run, and any generated artifacts in the change description. Link to [Architecture](../overview/architecture.md), [Data models](../reference/data-models.md), or [Configuration](../reference/configuration.md) when they explain an operational decision.
