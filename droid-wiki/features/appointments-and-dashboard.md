# Appointments and Dashboard

Visitors can book an appointment by department, doctor, and advertised availability. Staff can list and archive appointments and view counts for the previous month.

Active contributors: Not recorded in the repository.

## Purpose

The feature captures patient contact details and appointment selection, sends a confirmation email, and gives authenticated staff a simple historical dashboard.

## Layout

- `AppointmentController::create` supplies booking-page content and selectors.
- `AppointmentController::getDoctors` and `getAvailableDates` provide JSON dependencies.
- `AppointmentController::store` validates and persists the booking, then sends mail.
- `AppointmentController::index` paginates active appointments.
- `AppointmentController::archive` copies a booking into `old_appointments` and deletes the active row.
- `DashboardController::index` queries archived appointments from the last month and renders a Chart.js bar chart.

## Key abstractions

- `Appointment` has `department` and `doctor` relationships.
- `DoctorAvailability` stores a doctor, day, start time, and end time.
- `AppointmentConfirmation` is the mail message sent after successful persistence.
- The booking form uses hidden fields to split the selected display value into date, start time, and end time.

## Flow

```mermaid
sequenceDiagram
  participant Visitor
  participant Form as appointment/create.blade.php
  participant App as AppointmentController
  participant DB
  participant Mail
  Visitor->>Form: Select department
  Form->>App: GET /get-doctors?department_id=...
  App-->>Form: Doctor JSON
  Visitor->>Form: Select doctor
  Form->>App: GET /get-available-dates?doctor_id=...
  App-->>Form: Availability JSON
  Visitor->>App: POST /appointment
  App->>DB: Validate and create appointment
  App->>Mail: Send confirmation
  App-->>Visitor: Finish page
```

The staff dashboard uses `old_appointments`, not the active `appointments` table. The archive operation stores the original creation timestamp in the archive row's `appointment_date` field.

## Integration points

- `GET /get-doctors` filters doctors by `department_id`.
- `GET /get-available-dates` returns all `DoctorAvailability` rows for a doctor.
- `POST /appointment` requires name, gender, email, phone, department, doctor, date, and start time.
- Mail is sent to the submitted email address.
- Dashboard counts are grouped by department and rendered through Chart.js.

## Entry points

- `/appointment/create`
- `/appointment`
- `/get-doctors`
- `/get-available-dates`
- Authenticated `/appointment`
- Authenticated `/dashboard`

## Key source files

- [`app/Http/Controllers/AppointmentController.php`](../../app/Http/Controllers/AppointmentController.php)
- [`app/Http/Controllers/DashboardController.php`](../../app/Http/Controllers/DashboardController.php)
- [`app/Models/Appointment.php`](../../app/Models/Appointment.php)
- [`app/Models/DoctorAvailability.php`](../../app/Models/DoctorAvailability.php)
- [`resources/views/appointment/create.blade.php`](../../resources/views/appointment/create.blade.php)
- [`resources/views/dashboard.blade.php`](../../resources/views/dashboard.blade.php)
- [`database/migrations/2024_05_28_140808_create_appointment.php`](../../database/migrations/2024_05_28_140808_create_appointment.php)

## Cross-links

- [Hospital portal](../applications/hospital-portal.md)
- [API surface](../api/index.md)
- [Security](../security.md)
