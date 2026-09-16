# Parser dependencies reference

## Direct dependencies

| Area | Dependency | Declared in | Purpose |
| --- | --- | --- | --- |
| CLI | Tree-sitter CLI (`tree-sitter`) | `Makefile`, `CMakeLists.txt` | Generates `src/grammar.json`, `src/node-types.json`, and `src/parser.c`; runs grammar tests. |
| Rust runtime | `tree-sitter-language = 0.1` | `Cargo.toml` | Provides `LanguageFn`. |
| Rust build | `cc = 1.2` | `Cargo.toml` | Compiles generated C11 sources. |
| Rust dev/test | `tree-sitter = 0.27.0` | `Cargo.toml` | Loads and tests the exported language. |
| Go runtime | `github.com/tree-sitter/go-tree-sitter v0.24.0` | `go.mod` | Host API for the cgo language pointer. |
| Python build | setuptools, wheel | `pyproject.toml` | Builds extension and wheel packages. |
| Python optional runtime | `tree-sitter~=0.24` | `pyproject.toml` | Integrates the Python language capsule with Tree-sitter. |
| Node build/runtime | `node-addon-api`, `node-gyp-build` | `binding.gyp`, `bindings/node/index.js` | N-API wrapper and native binary discovery. |
| Swift runtime/test | `swift-tree-sitter` from 0.10.0 | `Package.swift` | Swift parser integration used by tests. |

## Build requirements

The C layer requires a C11-capable compiler and supports static/shared output. Rust, Python, Go, Node, and Swift each invoke a native C compiler through their ecosystem tooling. The generated runtime includes Tree-sitter headers under `src/tree_sitter/`.

The repository's root `package.json` contains Laravel/Vite frontend dependencies (Vite, Alpine, Bootstrap, Tailwind, Sass, and Axios); those are unrelated to parser compilation.

## Dependency flow

```mermaid
graph LR
    CLI[Tree-sitter CLI] --> GEN[Generated C parser]
    GEN --> C[C/CMake]
    GEN --> N[Node N-API]
    GEN --> P[Python extension]
    GEN --> R[Rust cc build]
    GEN --> G[Go cgo]
    GEN --> S[SwiftPM]
```

See [Parser packages](../packages/index.md) and [Configuration reference](configuration.md).

