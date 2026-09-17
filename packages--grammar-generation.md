# Grammar generation

The parser is generated in two Tree-sitter CLI passes. The editable source is `grammar.js`; generated artifacts under `src/` should not be hand-edited.

```mermaid
flowchart TD
    A[grammar.js\nsource_file -> "hello"] -->|tree-sitter generate --no-parser| B[src/grammar.json\n+ src/node-types.json]
    B -->|tree-sitter generate| C[src/parser.c]
    C --> D[Native bindings]
    C --> E[Make/CMake libraries]
    C --> F[Cargo/Swift/cgo extensions]
```

## Pipeline

1. `tree-sitter generate --no-parser grammar.js` writes `src/grammar.json` and `src/node-types.json`.
2. `tree-sitter generate src/grammar.json` writes `src/parser.c` and uses the runtime headers in `src/tree_sitter/`.
3. Native package builds compile `parser.c`; if `src/scanner.c` is later added, Make, CMake, Node, Python, Rust, and Swift conditionally include it where configured.
4. `tree-sitter test` is exposed by `make test` and by the `ts-test` CMake target. No corpus test directory is currently present in the inspected tree.

## Current grammar

`grammar.js` declares grammar name `parser` and one rule, `source_file: $ => "hello"`. Whitespace is an `extras` pattern in the generated JSON. The generated node schema therefore contains only named `source_file` and anonymous `hello`; `src/parser.c` has four parser states and no external scanner.

## Change procedure

Edit `grammar.js`, regenerate both artifact stages, run `make test` (or the CMake `ts-test` target), then rebuild the affected binding. Keep `tree-sitter.json` aligned with the grammar's public name, file types, ABI expectations, and enabled bindings. Generated artifacts are consumed directly by the manifests and build scripts documented in [Parser bindings](packages--parser-bindings).

## Active contributors

- **sheryas** — grammar author and package maintainer.

See [Parser packages](packages) and [Configuration reference](reference--configuration).

