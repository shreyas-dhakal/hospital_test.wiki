# Dirghayu Hospital

Dirghayu is a Laravel 11 hospital website and administration portal. It publishes hospital content, doctors, departments, packages, teams, testimonials, and contact information, while authenticated staff manage appointments and site content.

The repository also contains a Tree-sitter grammar named `parser` for PHP files. Its generated C parser is packaged for C, Go, Node, Python, Rust, and Swift consumers.

## Main areas

- [Architecture](overview--architecture) explains the Laravel request flow and the parser build paths.
- [Getting started](overview--getting-started) covers local setup.
- [Glossary](overview--glossary) defines the project terms.
- [Hospital portal](applications--hospital-portal) covers the web application.
- [Parser bindings](packages--parser-bindings) covers the native grammar distribution.

## Repository layout

| Path | Purpose |
| --- | --- |
| `app/` | Laravel controllers, models, mail, and view components |
| `routes/` | Public, authenticated, and console routes |
| `resources/` | Blade templates, JavaScript, CSS, and Sass |
| `database/` | Migrations, factories, and seed data |
| `src/` | Generated Tree-sitter parser sources |
| `bindings/` | Language-specific parser bindings |
| `tests/` | Pest feature and unit tests |
