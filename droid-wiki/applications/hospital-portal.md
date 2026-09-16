# Hospital Portal

The hospital portal is a Laravel 11 application that serves public hospital content and provides authenticated staff CRUD screens for operational data and content.

Active contributors: Not recorded in the repository.

## Purpose

The public site presents hospital information, departments, doctors, packages, teams, sliders, testimonials, and contact information. Visitors can submit appointment and contact forms. Authenticated users can review appointments and contacts, manage catalog/content records, and view an appointment dashboard.

## Layout

- `routes/web.php` defines public routes, appointment/contact intake, and authenticated administration routes.
- `app/Http/Controllers/` coordinates requests and Blade views.
- `app/Models/` contains Eloquent entities and relationships.
- `resources/views/` contains public, admin, auth, email, and shared Blade templates.
- `database/migrations/` defines users, content, appointments, availabilities, and archive tables.

## Key abstractions

- `HomeController` assembles public pages from settings and content models.
- Resource controllers such as `DepartmentController`, `DoctorController`, `PackageController`, and `SiteSettingController` implement staff CRUD.
- `AppointmentController` owns booking, dependent doctor/date lookups, listing, and archiving.
- `Appointment` relates to `Department` and `Doctor`; `Doctor` relates to `Department` and `DoctorAvailability`.
- Blade layouts separate the public site (`master`) from authenticated app pages (`x-app-layout`).

## Flow

```mermaid
flowchart LR
  Browser --> Routes[routes/web.php]
  Routes --> Controllers[HTTP controllers]
  Controllers --> Models[Eloquent models]
  Models --> DB[(Database)]
  Controllers --> Views[Blade views]
  Views --> Browser
  Controllers --> Mail[Appointment confirmation mail]
```

Public content is fetched by controller methods and rendered as Blade pages. Booking first loads departments and doctors, then uses JSON endpoints for dependent choices before posting a validated appointment. Staff routes require `auth`; the dashboard additionally requires verified email.

## Integration points

- Database through Laravel Eloquent and query builder.
- SMTP/mail transport through `AppointmentConfirmation`.
- Browser `fetch` calls to `/get-doctors` and `/get-available-dates`.
- Chart.js loaded by the dashboard view from a CDN.
- Uploaded images are moved into `uploads/...` directories by content controllers.

## Entry points

- `/` and the public content routes in `routes/web.php`.
- `/appointment/create` and `/appointment` for visitor booking.
- `/login`, `/register`, and the auth routes in `routes/auth.php`.
- `/dashboard` for verified authenticated users.
- Authenticated resource paths such as `/department`, `/doctor`, `/package`, and `/sitesetting`.

## Key source files

- [`routes/web.php`](../../routes/web.php)
- [`app/Http/Controllers/HomeController.php`](../../app/Http/Controllers/HomeController.php)
- [`app/Http/Controllers/AppointmentController.php`](../../app/Http/Controllers/AppointmentController.php)
- [`app/Http/Controllers/DashboardController.php`](../../app/Http/Controllers/DashboardController.php)
- [`resources/views/appointment/create.blade.php`](../../resources/views/appointment/create.blade.php)
- [`resources/views/dashboard.blade.php`](../../resources/views/dashboard.blade.php)

## Cross-links

- [Appointments and dashboard](../features/appointments-and-dashboard.md)
- [Content management](../features/content-management.md)
- [API surface](../api/index.md)
- [Security](../security.md)
- [Architecture](../overview/architecture.md)
