# Parser configuration reference

The parser subsystem has three configuration layers: Tree-sitter metadata, native build settings, and language-package manifests.

## Tree-sitter metadata

`tree-sitter.json` defines:

- grammar name `parser`, camelcase name `parserDirghayu`, title `parserDirghayu`;
- scope `source.parser`, file type `.php`, injection regex `^parser$`, and C class name `TreeSitterParser`;
- version `0.1.0`, MIT license, description `test parser`, and author `sheryas`;
- enabled bindings: C, Go, Node, Python, Rust, Swift; disabled bindings: Java and Zig.

## Native build switches

- `Makefile`: `TS` selects the Tree-sitter CLI, `PREFIX` controls installation (default `/usr/local`), and `DESTDIR` stages it. `CFLAGS` adds C11, PIC, and `src` includes. `make`, `install`, `uninstall`, `clean`, and `test` are available.
- `CMakeLists.txt`: `BUILD_SHARED_LIBS` defaults ON; `TREE_SITTER_REUSE_ALLOCATOR` defaults OFF; `TREE_SITTER_ABI_VERSION` defaults to 15 and must be numeric. `TREE_SITTER_CLI` is required.
- `binding.gyp`: Node builds use `src`, C11, and conditionally include `src/scanner.c`; Windows uses MSVC `/std:c11` and UTF-8 flags.

## Package identities

Cargo, Python, and Swift identify the package as `tree-sitter-parser`/`TreeSitterParser`, version `0.1.0`, MIT licensed. Go uses module `hospitaldirghayu.com`. The frontend `package.json` is a private Laravel/Vite application manifest, not the parser package manifest.

See [Parser bindings](../packages/parser-bindings.md) and [Grammar generation](../packages/grammar-generation.md).

