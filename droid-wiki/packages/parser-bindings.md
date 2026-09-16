# Parser bindings

All language integrations expose the generated `tree_sitter_parser()` language function from `src/parser.c`. The C header at `bindings/c/tree_sitter/tree-sitter-parser.h` is the stable native declaration; platform bindings adapt that pointer to their host parser API.

## Binding matrix

| Consumer | Entry points | Build/package behavior |
| --- | --- | --- |
| C | `tree_sitter_parser()` and `tree-sitter-parser.pc` | `Makefile` or `CMakeLists.txt` builds static/shared libraries and installs the header. |
| Node.js | `bindings/node/index.js`, `bindings/node/binding.cc`, `bindings/node/index.d.ts` | `node-gyp-build` loads a native `.node`; the N-API module exports `language`, node types, and optional query strings. |
| Python | `bindings/python/tree_sitter_parser/__init__.py`, `bindings/python/tree_sitter_parser/binding.c` | `setup.py` builds `_binding`; `language` is returned as a `tree_sitter.Language` capsule. Query files are loaded lazily from package resources. |
| Rust | `bindings/rust/lib.rs`, `bindings/rust/build.rs` | `build.rs` compiles C11 parser code; `LANGUAGE` is a `tree_sitter_language::LanguageFn`, with `NODE_TYPES` embedded at compile time. |
| Go | `bindings/go/binding.go` | cgo includes the generated C parser and returns its pointer as `unsafe.Pointer` via `Language()`. |
| Swift | `Package.swift`, `bindings/swift/TreeSitterParser/parser.h` | SwiftPM compiles `src/parser.c` as a C target and publishes the header; tests live under `bindings/swift/TreeSitterParserTests`. |

## Runtime integration

```mermaid
graph LR
    C[Generated parser.c] --> L[tree_sitter_parser language function]
    L --> N[Node N-API External]
    L --> P[Python Capsule]
    L --> R[Rust LanguageFn]
    L --> G[Go unsafe.Pointer]
    L --> S[Swift C target]
    L --> C2[C static/shared library]
```

Node consumers import the default export from `bindings/node/index.js`, then pass its `language` property to a Tree-sitter parser. Python exposes the same concept through `tree_sitter_parser.language`. Rust consumers use `tree_sitter_parser::LANGUAGE`; Go consumers call `tree_sitter_parser.Language()` and pass the pointer to the Go Tree-sitter API.

Optional query exports (`HIGHLIGHTS_QUERY`, `INJECTIONS_QUERY`, `LOCALS_QUERY`, and `TAGS_QUERY`) are present only when corresponding `queries/*.scm` files exist. The current repository has no query files, so these resolve as absent/`None` rather than providing syntax behavior.

## Compatibility notes

The generated C language reports Tree-sitter ABI version 15. CMake defaults to ABI 15 and the Rust package uses `tree-sitter` 0.27 for development tests. Node and Python bindings intentionally use host-specific native build tooling; rebuild them whenever `src/parser.c` changes.

## Active contributors

- **sheryas** — generated-language package author and maintainer.

See [Grammar generation](grammar-generation.md), [Configuration reference](../reference/configuration.md), and [Architecture](../overview/architecture.md).

