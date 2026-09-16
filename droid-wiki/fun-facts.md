# Fun facts

- One repository serves both a hospital portal and a Tree-sitter PHP grammar package.
- The public appointment flow can look up available dates and doctors, while authenticated staff manage appointment records.
- Doctor slugs are generated from names through `Cviebrock\\EloquentSluggable` in `app/Models/Doctor.php`.
- The parser’s C language function is adapted into six ecosystems: C, Go, Node, Python, Rust, and Swift.
- The Makefile’s homepage is `https://hospitaldirghayu.com`, matching the project’s hospital identity.
- The PHPUnit configuration intentionally uses array mail, synchronous queues, array sessions, and disabled Pulse/Telescope for test isolation.
- No query files are present under `queries`, so optional parser highlight, injection, locals, and tags exports are absent.

For the factual architecture behind these details, see [Hospital portal](applications/hospital-portal.md), [Parser bindings](packages/parser-bindings.md), and [Configuration](reference/configuration.md).
