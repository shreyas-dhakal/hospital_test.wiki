# API Surface

The portal has a small JSON API used by the appointment form, alongside HTML route handlers for public and authenticated pages.

## JSON endpoints

| Method | Path | Access | Response |
| --- | --- | --- | --- |
| GET | `/get-doctors?department_id={id}` | Public | JSON collection of doctors for the department |
| GET | `/get-available-dates?doctor_id={id}` | Public | JSON collection of `DoctorAvailability` rows |
| GET | `/doctors/{department}` | Public | JSON doctors belonging to a route-bound department |

The first endpoint is implemented by `AppointmentController::getDoctors`, the second by `AppointmentController::getAvailableDates`, and `/departments/{department}/doctors` is the separate HTML route implemented by `DepartmentController`. The named `/departments/{department}/doctors` route renders an HTML page instead of JSON.

## HTML application routes

- Public pages: `/`, `/about`, `/information`, `/departments`, `/doctors`, `/packages`, and `/teams`.
- Intake: `GET /appointment/create`, `POST /appointment`, `GET /contact/create`, and `POST /contact`.
- Authenticated administration: resource paths for appointments, contacts, departments, doctors, teams, packages, sliders, testimonials, site settings, users, and profiles.
- Authentication: routes in `routes/auth.php`.

## Request and response behavior

`getDoctors` reads the `department_id` query parameter and returns `Doctor::where('department_id', $departmentId)->get()`. `getAvailableDates` reads `doctor_id` and returns all matching availability rows. These methods do not define request validation or an explicit error envelope. Normal form POSTs use Laravel redirects and Blade views.

## Key source files

- [`routes/web.php`](../../routes/web.php)
- [`routes/auth.php`](../../routes/auth.php)
- [`app/Http/Controllers/AppointmentController.php`](../../app/Http/Controllers/AppointmentController.php)
- [`app/Http/Controllers/DoctorController.php`](../../app/Http/Controllers/DoctorController.php)
- [`app/Http/Controllers/DepartmentController.php`](../../app/Http/Controllers/DepartmentController.php)
- [`resources/views/appointment/create.blade.php`](../../resources/views/appointment/create.blade.php)

## Cross-links

- [Appointments and dashboard](../features/appointments-and-dashboard.md)
- [Hospital portal](../applications/hospital-portal.md)
- [Security](../security.md)
