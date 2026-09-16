# Getting started

The hospital portal requires PHP 8.2, Composer, Node.js, and a configured database. The parser toolchain additionally needs Tree-sitter and a C compiler for native builds.

## Install the portal

```sh
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan serve
```

Run Vite in a second terminal:

```sh
npm run dev
```

The checked-in README documents the application at `localhost:5000/home`, with the dashboard at `/dashboard` and login at `/login`. Laravel’s default server port may need to be set explicitly with `php artisan serve --port=5000`.

The seeder in `database/seeders/DatabaseSeeder.php` creates `admin@dirghayu.com` with the password `admin` for local development. Change or remove this seed credential outside a disposable local database.

## Build the parser

```sh
make
make test
```

The Python package can be built with the standard Python packaging commands described by `pyproject.toml` and `setup.py`. The grammar accepts `.php` files according to `tree-sitter.json`.

## Useful commands

| Command | Use |
| --- | --- |
| `php artisan route:list` | Inspect Laravel routes |
| `php artisan test` | Run the PHP test suite |
| `npm run build` | Build Vite assets into `public/build` |
| `make clean` | Remove parser build outputs |
| `make install` | Install parser artifacts under the configured prefix |

See [Tooling](../how-to-contribute/tooling.md) for build details.
