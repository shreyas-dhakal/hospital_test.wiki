# By the numbers

Data collected on **2026-09-17** from the repository working tree and Git history. Counts are descriptive, not individual contributor statistics.

| Measure | Count | Basis |
| --- | ---: | --- |
| Git commits | 1 | `git rev-list --count --all` |
| Tracked files | 240 | `git ls-files` |
| PHP files | 161 | `app`, `database`, `routes`, `tests`, and other tracked `*.php` files |
| Eloquent models | 12 | `app/Models` |
| Controllers | 24 | `app/Http/Controllers` |
| Migrations | 15 | `database/migrations` |
| Blade views | 76 | `resources/views` |
| PHP test files | 11 | `tests` |
| Binding files | 17 | `bindings` |
| PHP source lines | 8,699 | tracked `*.php` files, including tests and configuration |

The tracked source-language breakdown is intentionally compact:

```mermaid
xychart-beta
    title "Tracked source files by language"
    x-axis ["PHP", "JavaScript", "C/C++", "Python", "Go", "Rust", "Swift", "CSS"]
    y-axis "Files" 0 --> 180
    bar [161, 11, 8, 3, 2, 2, 2, 3]
```

The generated parser is under `src`, with six binding targets under `bindings/c`, `bindings/go`, `bindings/node`, `bindings/python`, `bindings/rust`, and `bindings/swift`. For interpretation, see [Architecture](overview--architecture), [Parser bindings](packages--parser-bindings), and [Reference](reference).
