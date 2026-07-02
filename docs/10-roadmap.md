# Roadmap

Phased so that every phase ships something usable, and compliance/security is built in from Phase 0 rather than appended at the end.

## Phase 0 — Foundations (no clinical features yet)
- Monorepo scaffold (Nx), module-boundary lint rules, CI pipeline (see [09-tech-stack.md](09-tech-stack.md)).
- `shared` lib: tenant context, base exceptions, `@Auditable()` interceptor skeleton.
- `tenant` module: provisioning, `tenant_settings`, RLS policies proven out end-to-end with Testcontainers (this is the highest-risk piece of plumbing — validate early, see [02-multi-tenancy.md](02-multi-tenancy.md)).
- `iam` module: auth, roles/permissions, MFA.
- `audit` module: `audit_logs`, `consent_records`, admin query API.
- **Exit criteria**: a platform admin can provision a tenant; a tenant admin can log in, invite staff, and every action is audited; a second tenant's data is provably unreachable (automated cross-tenant leakage test in CI).

## Phase 1 — Core clinical baseline, including scheduling
- `clinical/specialties`, `clinical/staff` (doctor profiles, including `doctor_schedules`/`schedule_exceptions`).
- `clinical/patients` (registry + MR).
- `clinical/visits` — the unified visit/appointment lifecycle (`scheduled → checked_in → in_progress → completed/cancelled/no_show`), the double-booking exclusion constraint, availability queries, and the atomic complete-visit-with-follow-up transaction. See [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md).
- `clinical/prescriptions`.
- **Exit criteria**: a doctor can be onboarded with working hours set, a patient registered, an appointment booked into a free slot, a visit logged end-to-end with clinical notes, a follow-up booked at completion, and a prescription issued — with a concurrent-booking test proving the double-booking guard holds.

## Phase 2 — Notifications & reminders
- `notifications` module per [06-notifications.md](06-notifications.md): WhatsApp (via a BSP — see [09-tech-stack.md](09-tech-stack.md)) + email, synchronous send, `notification_logs`, manual retry UI.
- Reminder engine per [13-reminder-notifications.md](13-reminder-notifications.md): `reminders` table, `RemindersService`, the single `POST /v1/internal/scheduler-tick` endpoint, and the baseline reminder types (visit upcoming, staff license expiring, consent renewal due, tenant trial ending).
- Consent-gated sends wired to `consent_records`.
- **Exit criteria**: patient receives a WhatsApp/email confirmation on visit completion and prescription issuance; a visit reminder fires ahead of a scheduled appointment via the scheduler-tick; failed sends and pending reminders are both visible and actionable by tenant admin.

## Phase 3 — Patient portal
- `clinical/patient-portal` per [14-patient-portal.md](14-patient-portal.md): OTP login (`patient_accounts`), view-only reads (demographics, visit history, prescriptions, curated MR), self-service appointment booking and cancellation against the same availability/exclusion-constraint machinery from Phase 1.
- **Exit criteria**: a patient can log in with their phone or email via OTP, see every patient record linked to their account (family case included), view visit history and prescriptions, and book an appointment into a doctor's free slot with no staff involvement — while a staff member booking the same slot concurrently is correctly rejected.

## Phase 4 — Tenant customization layer
- `custom_field_schema` support on `visits`/`patients` (see [04-tenant-customization.md](04-tenant-customization.md)).
- First real extension module built against a pilot tenant's actual request, to validate the extension-point contract isn't just theoretical.
- **Exit criteria**: a pilot tenant's bespoke requirement is met via config + custom fields (or, if needed, an extension module) with zero changes to core baseline code.

## Phase 5 — Compliance profile for the decided country
- Once the target country is decided (see [11-open-questions.md](11-open-questions.md)): implement that jurisdiction's compliance profile (retention periods, consent language, breach notification process, any field-level encryption requirements, data residency if applicable, patient-portal field-visibility rules).
- Legal/compliance review of the concrete implementation, not just this plan.
- **Exit criteria**: sign-off from whoever owns compliance/legal that the profile satisfies the target jurisdiction before any real patient data is processed in production.

## Phase 6 — Production hardening & pilot launch
- Penetration test (staff app and patient portal both in scope — the portal is a new external attack surface).
- Load testing of the synchronous notification path specifically (see [06-notifications.md](06-notifications.md) trade-off) under realistic concurrent-visit-completion load.
- Backup/restore drill, disaster recovery runbook.
- Pilot with one or two real clinics.
- **Exit criteria**: pilot clinics running real operations on the system for a defined trial period with no P0/P1 incidents.

## Explicitly deferred beyond this roadmap (not v1)
- **Billing/invoicing** — left for later by deliberate decision, not an oversight. No payment provider integration, invoice schema, or insurance claim handling in the baseline plan; see [11-open-questions.md](11-open-questions.md) ("Resolved" section).
- Multi-branch clinic groups (schema reserves for it, see [02-multi-tenancy.md](02-multi-tenancy.md), but not built).
- Lab system integrations, teleconsult tooling.
- Family/dependent multi-patient portal login (see [14-patient-portal.md](14-patient-portal.md)).
- Recurring/repeating appointment series (see [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md)).

These aren't rejected — they're sequenced out so Phase 0–6 stays achievable and the compliance foundation doesn't get rushed to make room for them.
