# Fun facts

- One repository combines a hospital appointment portal (`routes/web.php`, `app/Http/Controllers`, `resources/views`) with a Tree-sitter grammar (`grammar.js`, `src/parser.c`).
- The appointment controller exposes JSON lookups for doctors by department and availability by doctor in `app/Http/Controllers/AppointmentController.php`.
- Doctor slugs are generated from names through `Cviebrock\EloquentSluggable` in `app/Models/Doctor.php`.
- The parser has six binding targets—C, Go, Node, Python, Rust, and Swift—under `bindings`.
- The dated schema history spans 2024-04-27 to 2024-08-04 across `database/migrations`, including appointment and doctor-availability tables.

For the factual architecture behind these details, see [Hospital portal](applications--hospital-portal), [Parser bindings](packages--parser-bindings), and [Configuration](reference--configuration).
