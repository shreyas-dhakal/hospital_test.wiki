# Data models

The Laravel domain model is defined by `app/Models` and migrations in `database/migrations`. The portal uses Eloquent models for public hospital content and authenticated staff workflows.

## Core entities

| Model | Table/domain | Important links |
| --- | --- | --- |
| `User` | `users` | Authentication, profile, password and email verification |
| `Department` | `departments` | Has many doctors and appointments |
| `Doctor` | `doctors` | Belongs to a department; has many availabilities and appointments |
| `DoctorAvailability` | `doctor_availabilities` | Belongs to a doctor; supplies appointment time windows |
| `Appointment` | `appointments` | Belongs to department and doctor; archived by staff |
| `Contact` | `contacts` | Public contact submissions; archived by staff |

## Content entities

`Information`, `Package`, `Slider`, `Team`, `Testimonial`, and `SiteSetting` back the public site and staff CRUD screens. Their fields and nullability are migration-defined; model `$fillable` arrays define which form values may be mass assigned. Contact and appointment archive tables preserve historical records through explicit archive actions.

## Schema evolution

The baseline schema is created across the timestamped migrations in `database/migrations`, including users/cache/jobs, departments/doctors/content, contacts, teams, packages, availabilities, appointments, and information. Later migrations modify availability times, appointment fields, and package fields. Add a new migration for a new change; do not rewrite an applied migration. Check status with `php artisan migrate:status`.

For request behavior and route ownership, see [Hospital portal](../applications/hospital-portal.md), [Architecture](../overview/architecture.md), and [Configuration](configuration.md).
