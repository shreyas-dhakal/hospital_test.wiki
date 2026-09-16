# Debugging

Use the failing layer to narrow the problem: route/request, database, Blade/Vite, or parser/build binding. Reproduce with the smallest command and avoid changing generated files while investigating.

## Laravel request failures

- Confirm the route and middleware in `routes/web.php` and `routes/auth.php` with `php artisan route:list`.
- Check application configuration with `php artisan about` and clear stale cached configuration with `php artisan optimize:clear` in a local environment.
- Inspect the exception and stack trace in `storage/logs/laravel.log`; never copy secrets or session data into an issue.
- For failed writes, compare request validation, model `$fillable`, migration columns, and relationships in `app` and `database/migrations`.

## Database and mail

Run `php artisan migrate:status` before assuming schema state. If a migration fails, identify the first failing migration and its dependency order rather than editing an already-applied migration. In tests, remember that `phpunit.xml` sets mail to `array` and queues to `sync`; these are intentional test behavior, not production delivery failures.

## Frontend failures

Run `npm install` only when dependencies are missing, then `npm run build` to surface Vite/Sass/Tailwind errors. Inspect `resources/js`, `resources/css`, `resources/sass`, and the Blade view that includes the asset. Browser-only behavior should be reproduced with the local Laravel server and Vite dev server.

## Parser failures

If grammar tests fail, inspect `grammar.js` and regenerate through the Makefile. If only a binding fails, verify its build toolchain and ABI assumptions, then rebuild from `src/parser.c`. Compare the binding entry point with [Parser bindings](../packages/parser-bindings.md) and build switches with [Configuration](../reference/configuration.md).
