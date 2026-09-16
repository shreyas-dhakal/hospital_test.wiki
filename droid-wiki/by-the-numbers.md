# By the numbers

Snapshot collected **2026-09-16** from the repository working tree and Git history. Counts are descriptive, not a contributor leaderboard.

| Measure | Count | Basis |
| --- | ---: | --- |
| Git commits | 1 | `git rev-list --count --all` |
| Tracked files | 197 | `git ls-files` |
| PHP files | 161 | tracked `*.php` files |
| Eloquent models | 12 | `app/Models` |
| Controllers | 24 | `app/Http/Controllers` |
| Migrations | 15 | `database/migrations` |
| Blade views | 76 | `resources/views` |
| Feature/unit test files | 9 | `tests` |
| Binding files | 17 | `bindings` |
| PHP source lines | 8,681 | tracked PHP files, including tests and configuration |

The repository also contains a generated parser under `src` and six enabled language binding targets documented in [Parser bindings](packages/parser-bindings.md). For interpretation, see [Architecture](overview/architecture.md) and [Reference](reference/index.md).
