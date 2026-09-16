# Lore

Dirghayu presents itself as a hospital website backed by a staff administration portal. Its public vocabulary—departments, doctors, packages, teams, testimonials, information, and appointments—also shapes the code layout and database model.

The repository has a second identity: a Tree-sitter grammar named `parser` for PHP files. The generated language is distributed through C, Go, Node, Python, Rust, and Swift bindings. This dual purpose explains the unusual coexistence of Blade views and native packaging files in one repository.

The project’s visible history begins with a single commit on 2026-08-31. That is enough to establish origin, but not enough to infer a mature release process, ownership rotation, or contributor customs. Treat [Development workflow](how-to-contribute/development-workflow.md) and [Architecture](overview/architecture.md) as the current operational guides rather than assuming undocumented conventions.

See [Glossary](overview/glossary.md), [Hospital portal](applications/hospital-portal.md), and [Parser bindings](packages/parser-bindings.md).
