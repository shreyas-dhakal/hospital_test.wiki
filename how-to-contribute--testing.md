# Testing

The repository tests the Laravel application with Pest/PHPUnit and the parser bindings with language-native or binding-specific checks. The authoritative test configuration is `phpunit.xml`.

## Laravel tests

From `repository root`:

```sh
php artisan test
# or
./vendor/bin/pest
./vendor/bin/pest --filter="profile"
```

The suite contains feature coverage for registration, authentication, email verification, password confirmation/reset/update, and profile operations, plus the example unit test. Tests use the `testing` environment, array cache/session, synchronous queues, array mail, and reduced bcrypt cost. The database environment is not forced by the XML: configure a test database explicitly (SQLite is the intended lightweight option) before running stateful tests.

## Parser and binding tests

```sh
make test
```

This invokes the Tree-sitter CLI against `grammar.js` and its corpus. Binding-specific checks are under `bindings`: Go has `go test`, Node has its JavaScript test, Python has tests under `bindings/python/tests`, and Swift has `TreeSitterParserTests`. Run the language toolchain required by the binding you changed.

## Before review

Run `php artisan test` for portal changes, `make test` for grammar changes, and `npm run build` when Vite assets change. Include commands and outcomes in the change description. See [Development workflow](how-to-contribute--development-workflow), [Tooling](how-to-contribute--tooling), and [Parser bindings](packages--parser-bindings).
