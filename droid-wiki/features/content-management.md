# Content Management

Authenticated staff manage the records and media used by the public hospital website.

Active contributors: Not recorded in the repository.

## Purpose

The feature provides CRUD screens for departments, doctors, teams, packages, sliders, testimonials, information, site settings, and users. It keeps public pages data-driven while allowing staff to replace uploaded images.

## Layout

- Catalog controllers expose index/create/store/edit/update/delete actions under authenticated routes.
- `DepartmentController` manages departments and their doctors.
- `DoctorController` manages doctor profiles and nested availability rows.
- `InformationController` manages narrative sections and five image fields.
- `SiteSettingController` manages branding, contact details, and links.
- Package, slider, team, testimonial, and user controllers manage their corresponding records.
- Blade forms live in matching `resources/views/<resource>/` directories.

## Key abstractions

- `Department` has many `Doctor` records; `Doctor` has many `DoctorAvailability` records.
- Models use explicit `$fillable` lists for mass assignment.
- Controllers validate request fields before create/update operations.
- Image uploads are moved to resource-specific `uploads/` paths and old files are deleted on replacement in several controllers.

## Flow

```mermaid
flowchart LR
  Staff --> Auth[auth middleware]
  Auth --> Form[Blade admin form]
  Form --> Controller[Resource controller]
  Controller --> Validate[Request validation]
  Validate --> Model[Eloquent model]
  Controller --> Upload[uploads/... files]
  Model --> Public[HomeController/public views]
```

A staff member opens a resource index, submits a validated form, and is redirected to that resource's index. Public controller methods read the same models to build the website. Doctor creation additionally validates an availability array and creates each availability through the doctor relationship.

## Integration points

- Authenticated CRUD routes are declared in `routes/web.php`.
- Public rendering consumes records through `HomeController` and public Blade views.
- Department and doctor data feed appointment selector endpoints.
- Uploaded files are stored as relative `uploads/...` paths in model fields.

## Entry points

- `/department`, `/doctor`, `/team`, `/package`
- `/slider`, `/testimonial`, `/information`, `/sitesetting`
- `/user` and `/profile`
- Matching `/create`, `/{id}/edit`, update, and delete routes are listed in `routes/web.php`.

## Key source files

- [`routes/web.php`](../../routes/web.php)
- [`app/Http/Controllers/DepartmentController.php`](../../app/Http/Controllers/DepartmentController.php)
- [`app/Http/Controllers/DoctorController.php`](../../app/Http/Controllers/DoctorController.php)
- [`app/Http/Controllers/InformationController.php`](../../app/Http/Controllers/InformationController.php)
- [`app/Http/Controllers/SiteSettingController.php`](../../app/Http/Controllers/SiteSettingController.php)
- [`app/Http/Controllers/PackageController.php`](../../app/Http/Controllers/PackageController.php)
- [`resources/views/department/index.blade.php`](../../resources/views/department/index.blade.php)
- [`resources/views/doctor/create.blade.php`](../../resources/views/doctor/create.blade.php)

## Cross-links

- [Hospital portal](../applications/hospital-portal.md)
- [Appointments and dashboard](appointments-and-dashboard.md)
- [API surface](../api/index.md)
- [Security](../security.md)
