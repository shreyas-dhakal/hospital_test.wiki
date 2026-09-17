# Lore

## 2024: Hospital portal foundations

The dated migration sequence from **2024-04-27** through **2024-08-04** records the portal’s schema taking shape: departments, doctors, availability, appointments, packages, contacts, teams, and information were added or revised in `database/migrations`. The public site and staff-facing administration vocabulary is visible in `routes/web.php`, `app/Http/Controllers`, `app/Models`, and `resources/views`. The repository does not state why this domain model was chosen, so that rationale should not be inferred.

## 2026-08-31: A second identity appears in the snapshot

The only visible Git commit is dated **2026-08-31**. That snapshot also contains a Tree-sitter grammar named `parser` in `grammar.js`, generated parser sources in `src`, and native packaging surfaces in `bindings`, `Cargo.toml`, and `Package.swift`. The six binding directories suggest C, Go, Node, Python, Rust, and Swift distribution, but the repository does not document when or why this parser work was combined with the hospital portal.

As of **2026-09-17**, this one-commit history establishes an origin point, not a mature release process, ownership rotation, or contributor custom. Treat [Development workflow](how-to-contribute--development-workflow) and [Architecture](overview--architecture) as current guides rather than inventing undocumented conventions.

See [Glossary](overview--glossary), [Hospital portal](applications--hospital-portal), and [Parser bindings](packages--parser-bindings).
