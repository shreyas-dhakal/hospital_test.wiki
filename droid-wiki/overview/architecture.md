# Architecture

The repository combines a Laravel MVC application with a generated Tree-sitter grammar. Laravel handles browser requests, persistence, authentication, mail, and Blade rendering. The parser project compiles `src/parser.c` and exposes it through bindings under `bindings/`.

## Hospital request flow

```mermaid
graph LR
    Browser -->|HTTP| Routes
    Routes --> Controllers
    Controllers --> Eloquent
    Eloquent --> Database
    Controllers --> Blade
    Blade --> Browser
    Appointment --> Mail
```

Public pages load shared site records and domain records through `app/Http/Controllers/HomeController.php`. Appointment requests are validated and stored by `app/Http/Controllers/AppointmentController.php`, then an `AppointmentConfirmation` mail is sent from `app/Mail/AppointmentConfirmation.php`.

Authenticated staff routes in `routes/web.php` call CRUD controllers for departments, doctors, teams, packages, sliders, testimonials, information, site settings, users, appointments, and contacts. Laravel’s `auth` and `verified` middleware protect those routes.

## Parser build flow

```mermaid
graph TD
    Grammar["grammar.js"] -->|tree-sitter generate| JSON["src/grammar.json"]
    JSON -->|tree-sitter generate| C["src/parser.c"]
    C --> CBindings["bindings/c"]
    C --> GoBindings["bindings/go"]
    C --> NodeBindings["bindings/node"]
    C --> PythonBindings["bindings/python"]
    C --> RustBindings["bindings/rust"]
    C --> SwiftBindings["bindings/swift"]
```

`Makefile` builds static and shared libraries. `setup.py` builds the Python extension and packages query files. `tree-sitter.json` declares the grammar name, PHP file type, metadata, and enabled bindings.

## Data model

The primary hospital entities are users, departments, doctors, doctor availabilities, appointments, contacts, information, packages, teams, sliders, testimonials, and site settings. The migrations in `database/migrations/` define these tables and the `old_appointments` archive used by the dashboard.

See [Data models](../reference/data-models.md) for the table and relationship summary and [Hospital portal](../applications/hospital-portal.md) for controller entry points.
