# Tooling

## Laravel and PHP

- Composer installs the Laravel 11 application and development tools declared in `composer.json`.
- `php artisan` manages routes, migrations, configuration, and tests.
- Pest/PHPUnit runs the suite; Laravel Pint formats PHP.
- `.env` supplies local runtime settings; do not commit credentials.

## Frontend

`package.json` defines Vite commands:

```sh
npm run dev
npm run build
npm run serve
```

Assets live in `resources`; Vite is configured by `vite.config.js`.

## Parser and native packaging

The Tree-sitter CLI is selected by `TS` in `Makefile`. Use `make test` for grammar tests and `make` for static/shared native libraries and the pkg-config file. `PREFIX` controls installation and `DESTDIR` stages it. CMake, `binding.gyp`, Cargo, setuptools, Go modules, and SwiftPM support the corresponding bindings; see [Grammar generation](packages--grammar-generation) and [Parser bindings](packages--parser-bindings).

## Useful inspection commands

```sh
php artisan route:list
php artisan migrate:status
git diff --check
./vendor/bin/pint --test
```

Use commands from the repository root `repository root`. See [Development workflow](how-to-contribute--development-workflow) and [Testing](how-to-contribute--testing).
