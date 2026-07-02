# NestJS Module Inventory

Layout as an Nx (or Turborepo) monorepo, one deployable app (`apps/api`) composed of feature modules from `libs/`. See [09-tech-stack.md](09-tech-stack.md) for the tooling choice and [01-architecture.md](01-architecture.md) for the layering each module follows internally.

```
apps/
  api/                      # bootstraps and wires all modules into one Nest app
libs/
  shared/                    # tenant context, audit interface, common value objects, base exceptions
  iam/                        # auth, users, roles, permissions
  tenant/                      # tenant provisioning, settings, feature flags
  clinical/
    specialties/
    staff/                     # staff profiles, doctor-specific fields
    patients/
    medical-records/
    visits/
    prescriptions/
    patient-portal/              # patient login (OTP), view-only reads, self-booking — see 14-patient-portal.md
  notifications/                # whatsapp + email, see 06-notifications.md
  audit/                          # audit log writer + query API for admin UI
  extensions/                      # tenant-specific extension modules, see 04-tenant-customization.md
    <tenant-slug>-<feature>/
```

## Module responsibilities

### `shared`
No business logic. Provides: `TenantContext` (AsyncLocalStorage wrapper), `@Auditable()` decorator + interceptor, base domain exceptions (`NotFoundError`, `ForbiddenError`, `ValidationError` mapped to HTTP by a global exception filter), common value objects (`PhoneNumber`, `Money`, `DateOfBirth`).

### `iam`
Authentication (login, refresh, logout, MFA), user CRUD (staff accounts only — patients aren't `users`, see [03-database-schema.md](03-database-schema.md)), role/permission matrix, guards (`AuthGuard`, `TenantScopeGuard`, `RequirePermission`). Exports: `CurrentUser` decorator, permission-check service for other modules to consult.

### `tenant`
Tenant provisioning (platform-admin only path), `tenant_settings` CRUD, feature flag resolution, compliance profile resolution. Exports: `TenantSettingsService` (read-only for other modules), `TenantResolutionMiddleware`. Calls `notifications`' `RemindersService` to schedule/cancel `tenant_trial_ending` reminders on status changes (see [13-reminder-notifications.md](13-reminder-notifications.md)).

### `clinical/specialties`
CRUD for the specialty seed list + tenant-specific additions.

### `clinical/staff`
Staff profile management, doctor-specific fields (specialty, license, license expiry). Depends on `iam` (a staff profile always has a `user`) and `clinical/specialties`. Calls `notifications`' `RemindersService` to schedule/cancel `staff_license_expiring` reminders when license data changes.

### `clinical/patients`
Patient registry: demographics, MRN generation (tenant-configurable strategy), consent flag management (delegates durable history to `audit`'s `consent_records`, see [05-compliance-security.md](05-compliance-security.md)), patient document uploads.

### `clinical/medical-records`
MR CRUD, chronic conditions, medications, clinical summary notes. Permissioned separately from `patients` (see [05-compliance-security.md](05-compliance-security.md)) — depends on `iam` for permission checks, `clinical/patients` for the 1:1 relationship.

### `clinical/visits`
The core encounter *and* appointment workflow — a single lifecycle (`scheduled → checked_in → in_progress → completed/cancelled/no_show`) covers both booking ahead and logging on the spot, with no separate `appointments` entity to reconcile. Owns doctor availability (`doctor_schedules`/`schedule_exceptions`), the double-booking exclusion constraint, and the atomic "complete visit + book follow-up" transaction. Full design in [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md). Emits domain events (`VisitCompletedEvent`, `VisitScheduledEvent`, etc.) consumed by `notifications` and `audit`. Depends on `clinical/patients`, `clinical/staff`.

### `clinical/prescriptions`
Prescription creation tied to a visit, PDF generation, depends on `clinical/visits`.

### `clinical/patient-portal`
Patient-facing, view-only + self-booking API under `/v1/portal/*`. Accounts are keyed by phone and/or email (`patient_portal_accounts`), linked to one or more patients (`patient_portal_links`) so a family shares one login; OTP-based, its own `PortalAuthGuard`, deliberately **not** dependent on `iam` — patient identity is a separate, narrower system from staff identity. Read endpoints scoped to whichever patients are linked to the authenticated account; the one write path (book/cancel an appointment for a linked patient) calls straight into `clinical/visits`' existing booking service rather than duplicating it. Depends on `clinical/patients`, `clinical/visits`, `notifications`, `audit`. Full design in [14-patient-portal.md](14-patient-portal.md).

### `notifications`
See [06-notifications.md](06-notifications.md) and [13-reminder-notifications.md](13-reminder-notifications.md) in full. Listens to domain events from `clinical/*`, `iam`, `tenant`; owns `WhatsAppProvider`/`EmailProvider` interfaces and their concrete implementations; owns `notification_logs` and `reminders`. Exports `RemindersService` (`schedule`/`cancel`) for other modules to call within their own transactions. Owns the single internal `POST /v1/internal/scheduler-tick` endpoint (reminder dispatch + notification retry) — the one external time-based trigger in the system.

### `audit`
Owns `audit_logs` and `consent_records` tables and the `@Auditable()` interceptor's write path. Exposes a query API (filtered by tenant, actor, resource, date range) for an admin-facing audit viewer. No other module writes to these tables directly.

### `extensions/*`
Per-tenant or per-feature additive modules, loaded conditionally via feature flags. See [04-tenant-customization.md](04-tenant-customization.md) for the contract they must follow (extension points only, no reaching into core internals).

## Dependency graph (enforced via lint boundaries)

```
shared  ←── iam ←── tenant ──────────┐
           ↑                          ↓
           └── clinical/* ──→ notifications
                    ↑              ↑
                  audit ←──────────┘
                    ↑
              extensions/*
```

`extensions/*` may depend on any core module's exported public interface. Core modules never depend on `extensions/*` — that dependency direction would break the "baseline works without any tenant extension installed" invariant.
