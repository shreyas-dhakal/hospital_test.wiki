# Parser packages

The repository includes a Tree-sitter grammar package named `parser` (published metadata name: `tree-sitter-parser`). It is currently a minimal grammar: a `source_file` consists of the literal token `hello`, with whitespace treated as extra input. The generated language is intended for `.php` files according to the package configuration, although the grammar itself does not yet describe PHP syntax.

## Package surface

- [Parser bindings](parser-bindings.md) describes C, Go, Node, Python, Rust, and Swift consumers.
- [Grammar generation](grammar-generation.md) describes the source-to-generated-code pipeline.
- [Configuration reference](../reference/configuration.md) records package metadata and build switches.
- [Dependency reference](../reference/dependencies.md) lists runtime and build dependencies.
- [Architecture](../overview/architecture.md) places this subsystem alongside the Laravel application.
- [Getting started](../overview/getting-started.md) covers repository setup.

## Repository map

| Role | Source |
| --- | --- |
| Grammar definition | `grammar.js` |
| Grammar metadata | `tree-sitter.json` |
| Generated grammar and node schema | `src/grammar.json`, `src/node-types.json` |
| Generated parser runtime | `src/parser.c` |
| C runtime headers | `src/tree_sitter/` |
| Language bindings | `bindings/` |
| Build entry points | `Makefile`, `CMakeLists.txt` |

## Active contributors

- **sheryas** — grammar metadata author and repository maintainer (`tree-sitter.json`, package manifests).

