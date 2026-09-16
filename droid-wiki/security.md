# Security

The Laravel portal uses framework authentication, middleware, signed verification links, CSRF form tokens, request validation, and Eloquent relationships. This page records controls visible in the repository; deployment controls are not documented here.

## Authentication and authorization

- Public content and visitor intake routes are outside the `auth` group.
- Staff CRUD, appointment listing, contact listing, and profile routes are wrapped in `auth` middleware.
- `/dashboard` requires both `auth` and `verified` middleware.
- Registration, login, and password-reset routes are limited to guests.
- Email verification links use `signed` and `throttle:6,1`; verification notification also uses `throttle:6,1`.
- The route file does not show role- or permission-based authorization inside the authenticated group, so authenticated users receive the same listed staff routes.

## Input and browser protections

- Appointment submission validates required strings, email format, and department/doctor existence before creation.
- Resource controllers validate required fields and restrict image uploads by MIME extension in several forms.
- Blade forms include `@csrf` on the appointment form; Laravel's web middleware provides CSRF handling for web requests.
- Eloquent models expose explicit `$fillable` fields for mass assignment.
- Blade's normal escaped output is used by the templates examined.

## Data and file handling

Appointment records contain names, gender, email, phone, doctor, department, and time selection. The confirmation mail is sent to the submitted email. Archive operations move records to `old_appointments` before deleting the active row. Content controllers write uploaded media under resource-specific `uploads/` directories and delete some replaced files.

The repository does not show encryption, rate limiting on appointment/contact intake, authorization policies, antivirus scanning, or a dedicated upload storage disk. These should be verified in deployment and configuration before treating the portal as production-ready.

## Relevant implementation

- [`routes/web.php`](routes/web.php)
- [`routes/auth.php`](routes/auth.php)
- [`app/Http/Controllers/AppointmentController.php`](app/Http/Controllers/AppointmentController.php)
- [`app/Http/Controllers/DepartmentController.php`](app/Http/Controllers/DepartmentController.php)
- [`app/Models/Appointment.php`](app/Models/Appointment.php)
- [`app/Models/User.php`](app/Models/User.php)
- [`resources/views/appointment/create.blade.php`](resources/views/appointment/create.blade.php)
- [`tests/Feature/Auth/AuthenticationTest.php`](tests/Feature/Auth/AuthenticationTest.php)

## Cross-links

- [Hospital portal](applications/hospital-portal.md)
- [Appointments and dashboard](features/appointments-and-dashboard.md)
- [API surface](api/index.md)
- [Project architecture](overview/architecture.md)
