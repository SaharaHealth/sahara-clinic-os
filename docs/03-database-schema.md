# Database Schema — Baseline

Postgres, accessed via Prisma (see [09-tech-stack.md](09-tech-stack.md)). This is the baseline schema every tenant gets. Tenant-specific extensions layer on top — see [04-tenant-customization.md](04-tenant-customization.md).

Conventions:
- All primary keys are `uuid` (`gen_random_uuid()`).
- All tables have `created_at`, `updated_at`; soft-delete via `deleted_at` (nullable) — hard deletes are avoided for anything that touches PHI or audit trails (see [05-compliance-security.md](05-compliance-security.md)).
- All tenant-owned tables have `tenant_id uuid not null references tenants(id)`, indexed, RLS-enabled (see [02-multi-tenancy.md](02-multi-tenancy.md)).
- Money stored as integer minor units (cents), never float.
- All timestamps stored UTC; presentation layer converts to tenant timezone.

## Platform-level tables (not tenant-scoped)

### `tenants`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| slug | text unique | subdomain segment |
| legal_name | text | |
| clinic_group_id | uuid null, FK → clinic_groups | reserved for multi-branch, see [02-multi-tenancy.md](02-multi-tenancy.md) |
| status | enum(`trial`,`active`,`suspended`,`closed`) | |
| trial_ends_at | timestamptz null | set when `status='trial'`; drives the `tenant_trial_ending` reminder, see [13-reminder-notifications.md](13-reminder-notifications.md) |
| region | text | data-residency routing key, see [02-multi-tenancy.md](02-multi-tenancy.md) |
| created_at, updated_at | timestamptz | |

### `clinic_groups`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| name | text | |
| created_at, updated_at | timestamptz | |

### `tenant_settings`
| Column | Type | Notes |
|---|---|---|
| tenant_id | uuid PK/FK → tenants | 1:1 |
| locale | text | e.g. `en-PK` |
| timezone | text | IANA tz |
| currency | text | ISO 4217 |
| compliance_profile | text | key into compliance profile registry, see [05-compliance-security.md](05-compliance-security.md) |
| feature_flags | jsonb | see [04-tenant-customization.md](04-tenant-customization.md) |
| custom_field_schema | jsonb | see [04-tenant-customization.md](04-tenant-customization.md) |
| branding | jsonb | name, logo url, color tokens |
| notification_config | jsonb | channel toggles, sender identities, see [06-notifications.md](06-notifications.md) |

### `platform_admins`
Separate from tenant users entirely — Sahara staff who operate the platform (support, provisioning). Never appears in tenant-scoped queries.

## Identity & access (tenant-scoped)

### `users`
Login-capable identity. A user can be staff (doctor, front-desk, tenant-admin) — patients are **not** `users` in v1 (they don't log in; see [11-open-questions.md](11-open-questions.md) on whether a patient portal is in scope).

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| email | text null | unique per tenant |
| phone | text null | unique per tenant, E.164 |
| password_hash | text null | null if SSO-only |
| status | enum(`active`,`invited`,`disabled`) | |
| last_login_at | timestamptz null | |

### `roles`
Baseline roles shipped: `tenant_admin`, `doctor`, `front_desk`, `billing`. RBAC detail in [05-compliance-security.md](05-compliance-security.md).

### `user_roles`
`user_id`, `role_id`, `tenant_id` — join table. A user can hold multiple roles (e.g. a doctor who is also the tenant admin).

### `staff_profiles`
Extends `users` for staff-specific data.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK unique | |
| tenant_id | uuid FK | |
| display_name | text | |
| is_doctor | boolean | |
| specialty_id | uuid null FK → specialties | required if `is_doctor` |
| license_number | text null | medical license/registration number |
| license_authority | text null | issuing body, jurisdiction-dependent |
| license_expiry_date | date null | drives the `staff_license_expiring` reminder, see [13-reminder-notifications.md](13-reminder-notifications.md) |
| signature_image_url | text null | for prescriptions |
| portal_bookable | boolean | default `true`; whether patients can self-book this doctor via the portal, see [14-patient-portal.md](14-patient-portal.md) |

### `specialties`
Baseline seed list: General Practice, Dentistry, Pediatrics, Dermatology, Gynecology, Cardiology, Orthopedics, Psychiatry, ENT, Ophthalmology — extensible per tenant via `custom_field_schema`-style addition (a tenant can add a specialty row scoped to itself, or platform can extend the global seed list).
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid null FK | null = global/platform-seeded, non-null = tenant-specific addition |
| name | text | |

## Patients & medical records

### `patients`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| mrn | text | Medical Record Number, unique per tenant |
| first_name, last_name | text | |
| date_of_birth | date | |
| sex | enum(`male`,`female`,`other`,`unknown`) | |
| phone | text null | E.164, for WhatsApp/SMS |
| email | text null | |
| address | jsonb null | |
| emergency_contact | jsonb null | name, relation, phone |
| blood_group | text null | |
| allergies | text[] null | quick-reference; full detail may live in MR notes |
| status | enum(`active`,`inactive`,`deceased`) | |
| consent_flags | jsonb | see [05-compliance-security.md](05-compliance-security.md) — recorded consents (data processing, WhatsApp comms, etc.) with timestamps |

`mrn` generation strategy is tenant-configurable (sequential per-tenant, or a format template) — see [04-tenant-customization.md](04-tenant-customization.md).

### `patient_portal_accounts`
Optional patient-portal login, separate from staff `users` entirely and keyed by phone and/or email rather than by patient, so one account can cover a family. Full design in [14-patient-portal.md](14-patient-portal.md).
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| phone | text null | E.164, unique per tenant when present |
| email | text null | unique per tenant when present |
| status | enum(`active`,`disabled`) | |
| last_login_at | timestamptz null | |

At least one of `phone`/`email` required. OTP login sends to every channel on file (see [14-patient-portal.md](14-patient-portal.md)), reusing the same WhatsApp/email provider interfaces as [06-notifications.md](06-notifications.md).

### `patient_portal_links`
Many-to-many between `patient_portal_accounts` and `patients` — how a phone/email is granted access to one or more patient records (e.g. a parent's contact info linked to multiple children). See [14-patient-portal.md](14-patient-portal.md) for the linking model (staff-driven by default).
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| portal_account_id | uuid FK → patient_portal_accounts | |
| patient_id | uuid FK → patients | |
| relationship | text null | display label only, e.g. "Self", "Child" |
| linked_by | enum(`staff`,`self_service`) | provenance, for audit |
| linked_at | timestamptz | |

Unique on `(portal_account_id, patient_id)`.

### `medical_records` (MR)
One MR per patient per tenant — the durable clinical record that visits attach to. Kept separate from `patients` so patient demographic data and clinical summary data can evolve independently and be permissioned separately (front-desk can edit `patients`, only clinical staff can edit `medical_records`).

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| patient_id | uuid FK unique | 1:1 with patient |
| chronic_conditions | text[] | |
| current_medications | jsonb null | |
| family_history | text null | |
| notes | text null | free-text clinical summary, doctor-editable |

### `patient_documents`
Uploaded files (lab reports, scans, referral letters) attached to a patient or a specific visit.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| patient_id | uuid FK | |
| visit_id | uuid null FK | optional link to the visit it was captured during |
| uploaded_by_user_id | uuid FK | |
| file_url | text | object storage reference, see [09-tech-stack.md](09-tech-stack.md) |
| file_type | text | mime type |
| label | text null | e.g. "Blood test — CBC" |

## Visits

### `visits`
The core clinical encounter record.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| patient_id | uuid FK | |
| doctor_id | uuid FK → staff_profiles | |
| visit_type | enum(`in_person`,`teleconsult`) | |
| status | enum(`scheduled`,`checked_in`,`in_progress`,`completed`,`cancelled`,`no_show`) | |
| scheduled_at | timestamptz null | null if a walk-in logged retroactively; set (present or future) if this row represents an appointment |
| scheduled_end_at | timestamptz null | computed from doctor's `slot_duration_minutes` if not explicit — see [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md) |
| follow_up_of_visit_id | uuid null, FK → visits(id) | set when created as a follow-up of another visit, see [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md) |
| booking_source | enum(`staff`,`patient_portal`) | default `staff`; set when a patient books their own appointment, see [14-patient-portal.md](14-patient-portal.md) |
| started_at, ended_at | timestamptz null | |
| chief_complaint | text null | |
| vitals | jsonb null | bp, pulse, temp, weight, height, spo2 — structured but flexible |
| clinical_notes | text null | doctor's free-text notes |
| diagnosis_codes | jsonb null | array of `{ system: 'ICD-10', code, label }` — see note below |
| custom_fields | jsonb null | tenant-specific fields, see [04-tenant-customization.md](04-tenant-customization.md) |
| created_by_user_id | uuid FK | |

Diagnosis coding uses ICD-10 by default (widely applicable baseline); the `system` field allows a tenant/country profile to swap in a different coding system later (e.g. ICD-11, or a national system) without a schema change.

**`visits` is also the appointment/schedule model** — there is deliberately no separate `appointments` table. A `scheduled` visit is an appointment; a `completed` visit is a logged encounter; they're the same row moving through a lifecycle. This is the mixing model detailed in [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md), including the Postgres exclusion constraint that prevents double-booking a doctor without any app-level locking.

### `doctor_schedules` / `schedule_exceptions`
Recurring weekly availability and one-off overrides per doctor, used to compute open slots synchronously at booking time. Full detail, including the availability query, in [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md).

### `prescriptions`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| visit_id | uuid FK | |
| patient_id | uuid FK | denormalized for query convenience |
| doctor_id | uuid FK | |
| items | jsonb | array of `{ drug_name, strength, dosage, frequency, duration, instructions }` |
| issued_at | timestamptz | |
| pdf_url | text null | generated prescription document |

### `visit_attachments`
Many-to-many bridge if a `patient_document` is relevant to multiple visits, or use `patient_documents.visit_id` directly for the common single-visit case (chosen above for simplicity — revisit only if the many-to-many case proves common).

## Notifications (see [06-notifications.md](06-notifications.md) for behavior)

### `notification_logs`
Every notification attempt, regardless of channel or outcome — this table doubles as the audit trail and the retry/outbox mechanism described in [06-notifications.md](06-notifications.md).
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| channel | enum(`whatsapp`,`email`) | |
| recipient_type | enum(`patient`,`doctor`,`admin`) | |
| recipient_id | uuid | polymorphic — patient_id or user_id depending on recipient_type |
| template_key | text | e.g. `visit_confirmed`, `prescription_ready` |
| payload | jsonb | rendered variables, for debugging/resend |
| status | enum(`sent`,`failed`,`pending_retry`) | |
| provider_message_id | text null | |
| error | text null | |
| attempted_at | timestamptz | |

### `reminders`
Generic, reusable engine for time-based notifications (visit reminders, license expiry, consent renewal, etc.), dispatched by a single external-triggered internal endpoint rather than an in-app scheduler. Full design in [13-reminder-notifications.md](13-reminder-notifications.md).
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| reminder_type | text | e.g. `visit_upcoming`, `staff_license_expiring` |
| due_at | timestamptz | eligible for dispatch once `now() >= due_at` |
| status | enum(`pending`,`dispatching`,`sent`,`cancelled`,`failed`) | |
| recipient_type | enum(`patient`,`doctor`,`admin`) | |
| recipient_id | uuid | polymorphic |
| related_resource_type, related_resource_id | text, uuid null | e.g. `visit` — used to find/cancel a reminder when its source changes |
| template_key | text | |
| payload | jsonb | |
| notification_log_id | uuid null FK → notification_logs | set once dispatched |
| created_at, updated_at | timestamptz | |

## Audit & compliance (see [05-compliance-security.md](05-compliance-security.md) for full detail)

### `audit_logs`
Append-only. Never updated, never deleted (retention policy handled by partitioning/archival, not deletion, until a compliance profile mandates otherwise).
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| actor_user_id | uuid null | staff actor; null for system or patient-portal actions |
| actor_patient_id | uuid null | which patient's record was acted on/for, when the actor is a portal session — see [14-patient-portal.md](14-patient-portal.md) |
| actor_portal_account_id | uuid null | which phone/account actually authenticated and performed the action — distinct from `actor_patient_id` in a family account (e.g. a parent's account acting on a child's record) |
| action | text | e.g. `patient.viewed`, `visit.updated`, `prescription.issued` |
| resource_type, resource_id | text, uuid | |
| metadata | jsonb null | diff or context |
| ip_address | inet null | |
| occurred_at | timestamptz | |

### `consent_records`
Separate from `patients.consent_flags` (which is a fast-read current-state cache) — this is the durable, append-only history of every consent given/withdrawn, required for compliance evidence.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| patient_id | uuid FK | |
| consent_type | text | e.g. `data_processing`, `whatsapp_comms`, `marketing` |
| granted | boolean | |
| recorded_at | timestamptz | |
| recorded_by_user_id | uuid null | null if patient self-recorded via the portal (see [14-patient-portal.md](14-patient-portal.md)) |

## Entity relationship summary

```
tenants 1───* users
tenants 1───* patients
tenants 1───1 tenant_settings
users 1───1 staff_profiles (when staff)
staff_profiles *───1 specialties
patients 1───1 medical_records
patients *───* patient_portal_accounts (via patient_portal_links — family accounts)
patients 1───* patient_documents
patients 1───* visits
staff_profiles(doctor) 1───* visits
staff_profiles(doctor) 1───* doctor_schedules
staff_profiles(doctor) 1───* schedule_exceptions
visits 1───* prescriptions
visits 1───* patient_documents (optional link)
visits 1───* visits (self-ref, follow_up_of_visit_id)
patients 1───* consent_records
* ───* notification_logs (polymorphic recipient)
* ───* audit_logs (polymorphic resource)
* ───* reminders (polymorphic recipient + related resource)
notification_logs 1───0..1 reminders (a sent reminder links to its resulting log row)
```

## Indexing notes

- `(tenant_id, mrn)` unique on `patients`.
- `(tenant_id, patient_id, scheduled_at)` on `visits` for the common "patient visit history" query.
- `(tenant_id, doctor_id, scheduled_at)` on `visits` for doctor-day-view and availability queries.
- `(tenant_id, status, scheduled_at)` on `visits` for the clinic's daily schedule view — this is an index for a *query*, not a background scheduling *system*.
- `EXCLUDE USING gist (doctor_id WITH =, tstzrange(scheduled_at, scheduled_end_at) WITH &&)` on `visits` — the double-booking guard, see [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md).
- `(tenant_id, follow_up_of_visit_id)` on `visits` for follow-up-chain lookups.
- `(tenant_id, status, due_at)` on `reminders` — the claim query for `scheduler-tick`, see [13-reminder-notifications.md](13-reminder-notifications.md).
- `(tenant_id, related_resource_type, related_resource_id)` on `reminders` for cancellation lookups when the source event changes.
- `(tenant_id, phone)` and `(tenant_id, email)` unique (partial, where not null) on `patient_portal_accounts` — the login lookup by either identifier.
- `(tenant_id, portal_account_id)` and `(tenant_id, patient_id)` on `patient_portal_links` — the family-switcher list and the reverse "who can see this patient" lookup.
- Partial index on `audit_logs (tenant_id, occurred_at)` partitioned by month if volume warrants (revisit post-launch, not a v1 blocker).
