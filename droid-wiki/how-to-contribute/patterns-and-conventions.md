# Patterns and conventions

The Laravel code uses PSR-4 namespaces under `App\`, Eloquent models under `app/Models/`, and controller actions under `app/Http/Controllers/`. Routes are named where views or redirects depend on stable names, as shown in `routes/web.php` and `routes/auth.php`.

## Application patterns

- Controllers load Eloquent records, pass named variables to Blade views, and use request validation before writes. `app/Http/Controllers/AppointmentController.php` is the clearest example.
- Models declare `$fillable` fields and relationships. `app/Models/Appointment.php` uses `belongsTo` for department and doctor; `app/Models/Doctor.php` also uses sluggable names and availability records.
- Authenticated admin operations are grouped behind `auth` middleware in `routes/web.php`.
- Migrations are timestamped and use Laravel’s `Schema` builder under `database/migrations/`.
- Frontend entry points are registered in `vite.config.js`; Alpine is initialized in `resources/js/app.js`.

## Parser patterns

`grammar.js` is the source grammar. Generated parser artifacts belong under `src/`. Binding-specific code belongs under `bindings/<language>/`. `Makefile` is the native build source of truth; `setup.py` handles Python packaging.

Avoid editing generated parser files by hand. Change the grammar and regenerate them with Tree-sitter.

See [Architecture](../overview/architecture.md) for how these conventions fit into the two build paths.
