# Patient Portal — View-Only + Self-Service Booking

## Scope

A patient-facing web portal, separate from the staff application. Patients can **view** their own data (demographics, visit history, prescriptions, a curated view of their MR) and can perform exactly one write action: **book an appointment into a doctor's free slots** (and cancel their own upcoming booking). Nothing else is writable from the portal — patients cannot edit their own demographics, clinical notes, or MR; those changes still go through staff, so the audit/compliance story in [05-compliance-security.md](05-compliance-security.md) doesn't get a second, less-controlled write path into clinical data.

This resolves the patient-portal question in [11-open-questions.md](11-open-questions.md), the patient-self-service-booking half of the appointment-booking question, and the family/dependent-accounts question (all in the "Resolved" section there).

## Identity: a phone number and/or email is the account; patients are linked to it

Patients are **not** added to the `users`/`iam` model (see [03-database-schema.md](03-database-schema.md), [07-modules.md](07-modules.md)). Mixing patient identity into the staff identity/RBAC system would be a real security smell — a bug in the staff permission matrix could theoretically expose staff-level actions to a patient token, and vice versa. Instead: a **new, small, deliberately narrow identity system**, its own guard, its own token audience.

The account is keyed by **contact identifier — phone and/or email**, not by patient. This is the change from the original design (which keyed login off MRN, one patient per login) — a phone number or email is what a person actually remembers, both are channels the system already sends to (WhatsApp and email are both enabled per [06-notifications.md](06-notifications.md)), and either is a natural anchor for **one guardian's contact info giving access to several patient records** (a parent managing two kids' MRs) without any special-casing: it's just more than one link row.

### `patient_portal_accounts`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| phone | text null | E.164; unique per tenant when present |
| email | text null | unique per tenant when present |
| status | enum(`active`,`disabled`) | tenant staff can disable an account without touching any linked patient's clinical record |
| last_login_at | timestamptz null | |
| created_at | timestamptz | |

At least one of `phone`/`email` is required; an account can have both, in which case both are usable as the login identifier and both receive OTPs (see login flow below). Having both on file also gives delivery redundancy — if WhatsApp is slow or undelivered, the email OTP still gets the patient in.

### `patient_portal_links`
Many-to-many between accounts and patients — one phone can access several patients (family), and in principle one patient can be reachable from more than one linked phone (e.g. both parents), though the common case is one link per patient.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| portal_account_id | uuid FK → patient_portal_accounts | |
| patient_id | uuid FK → patients | |
| relationship | text null | free-text label for the portal UI, e.g. "Self", "Child", "Parent" — display only, not permission-bearing |
| linked_by | enum(`staff`,`self_service`) | see linking model below — auditable provenance of *why* this phone can see this patient |
| linked_at | timestamptz | |

Unique on `(portal_account_id, patient_id)`. No password column anywhere in this model — see login flow below.

## How a phone/email gets linked to a patient — staff-driven by default

This is the security-load-bearing part of the design: **anyone who controls a linked phone or email gets full portal access to every patient linked to it**, so linking cannot be a purely self-service "type in any contact info and claim a patient" action, or it becomes a way to phish access to someone else's medical record.

- **Primary path — staff-driven, automatic**: `patients.phone`/`patients.email` are already captured at registration (see [03-database-schema.md](03-database-schema.md)). Whenever staff set or confirm a patient's contact phone or email, the system links that patient to a `patient_portal_accounts` row matching that phone *or* email within the tenant — creating the account if neither matches, reusing it if either does, and enriching it (filling in a missing phone or email) rather than creating a duplicate when a partial match is found. This is what makes the family case work with zero extra staff effort: register child A with mom's phone, then register child B with the same phone (and maybe mom's email too), and both end up linked to the one, increasingly-complete account. `linked_by = 'staff'`.
- **Staff-driven, explicit**: a "Manage portal access" action on a patient's record lets staff link an *additional* contact (e.g. a second parent's phone) or unlink one (custody change, wrong number entered, patient requests removal), same `linked_by = 'staff'`, fully audited. If staff-entered contact info matches two *different* existing accounts ambiguously (rare — e.g. phone matches account A, email matches account B), that's surfaced to staff to resolve explicitly rather than silently merged or silently split.
- **Self-service linking is not built in v1**: a patient portal session cannot add a new patient link by itself (e.g. there is no "claim this MRN" flow from inside the portal). Reasoning: self-service linking needs a second verification factor (DOB match, MRN, or staff approval) to not become an access-control hole, and that's real additional surface for a case staff-driven linking already covers well. If self-service linking is wanted later, it's a bounded addition — a verify-with-MRN-and-DOB step gated behind its own rate limiting — not a redesign of this model.

## Login: phone or email as identifier, OTP sent to both channels on file

```
POST /v1/portal/auth/request-otp
  { "identifier": "+923001234567" }   // or an email address

  → tenant resolved from subdomain, as always (02-multi-tenancy.md)
  → look up patient_portal_accounts by (tenant_id, phone=identifier)
    OR (tenant_id, email=identifier)
  → generate one 6-digit OTP, store hashed with a short TTL (10 min)
  → send synchronously to every channel on file for the matched account,
    not just the one used to look it up — WhatsApp (if phone present)
    AND email (if email present), dispatched with Promise.allSettled
    exactly as multi-channel notification sends already work in
    06-notifications.md; this is a direct transactional send, not a
    reminder, no scheduler-tick involvement
  → respond 200 regardless of whether the identifier matched an account
    (constant-time, no enumeration signal — confirming "this identifier
    has a linked patient here" would itself leak that someone is a
    patient of this clinic)

POST /v1/portal/auth/verify-otp
  { "identifier": "+923001234567", "otp": "482913" }

  → same OTP value verifies regardless of which channel it arrived on —
    the patient can check whichever inbox they opened first
  → on match: issue a portal session scoped to the portal_account_id —
    a JWT with aud: 'patient-portal', short-lived access token + refresh
    token, checked by a dedicated PortalAuthGuard structurally distinct
    from the staff AuthGuard (different signing audience, different
    guard class) — a misconfiguration can't accidentally accept one
    token type for the other
```

Sending to both channels whenever both are on file is a deliberate reliability choice, not just a convenience — it means a single provider outage (WhatsApp BSP hiccup, or an email deliverability issue) doesn't lock a patient out of login as long as the other channel is up.

Rate limiting on both endpoints, keyed by identifier and by IP, from day one — OTP endpoints are the standard target for enumeration and brute force. This also mitigates the contact-info-is-the-whole-credential risk somewhat (see Security notes below).

A session now covers **one account, potentially several patients** — see the family-switcher endpoint below, replacing the old "token implies exactly one patient" model.

## What the portal can read

Every read is scoped to "patients linked to this session's `portal_account_id`," enforced the same structural way tenant scoping is (see [02-multi-tenancy.md](02-multi-tenancy.md)) — the portal query layer joins through `patient_portal_links` the same way the tenant layer injects `tenant_id`, so no per-endpoint code has to remember to check the link.

| Endpoint | Returns |
|---|---|
| `GET /v1/portal/patients` | The linked-patients list for this account — id, MRN, display name, relationship label. The portal UI's "family switcher." |
| `GET /v1/portal/patients/:patientId` | Demographics for one linked patient (read-only — edits still require staff) |
| `GET /v1/portal/patients/:patientId/visits` | That patient's visit history, past and upcoming |
| `GET /v1/portal/patients/:patientId/visits/:id` | Visit detail — patient-safe fields only (see redaction note below) |
| `GET /v1/portal/patients/:patientId/prescriptions` | That patient's prescriptions, PDF download |
| `GET /v1/portal/patients/:patientId/medical-record` | Curated MR view (see redaction note below) |
| `GET /v1/portal/doctors` | Doctors + specialties at this clinic (not patient-specific) |

Every `:patientId` route re-checks the link at the application layer (`patient_id` must appear in `patient_portal_links` for this `portal_account_id`) before touching `clinical/patients` or `clinical/visits` — a guessed or enumerated patient ID that isn't linked to the session's account is a 404, not a 403 (don't confirm the ID even exists).

### Redaction is still compliance-profile-driven, not hardcoded

Unchanged from the original design: `visits` and `medical_records` fields are tagged `patient_visible: true/false` per compliance profile (see [05-compliance-security.md](05-compliance-security.md)); baseline default exposes demographics, diagnosis labels, prescriptions, and visit dates, with free-text `clinical_notes` visibility as a tenant toggle (`tenant_settings.feature_flags.patientPortalShowClinicalNotes`).

## What the portal can write: booking (and cancelling) an appointment, per linked patient

Same principle as before — this **does not introduce a second booking implementation**, it calls straight into `clinical/visits`' existing booking/cancel service and the same DB-enforced double-booking guard from [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md). What's different is that booking now happens *on behalf of a chosen linked patient*, not implicitly "the" patient.

```
GET  /v1/portal/doctors/:doctorId/availability?date=YYYY-MM-DD
  → same availability computation as the staff-side endpoint, filtered
    to doctors/dates the tenant has opted into portal booking

POST /v1/portal/patients/:patientId/appointments
  { "doctorId": "...", "scheduledAt": "2026-07-20T10:00:00Z" }
  → :patientId must be linked to the session's account (same check as reads)
  → inserts a `visits` row: status='scheduled', patient_id=:patientId,
    booking_source='patient_portal'
  → validated by the same EXCLUDE constraint as any other booking — a
    conflict returns 409 with alternative slots exactly as in
    12-scheduling-and-follow-ups.md
  → emits the same VisitScheduledEvent → same synchronous visit_confirmed
    notification (sent to the patient's own contact if set, otherwise
    to the linked portal account's phone/email) → same visit_upcoming
    reminder via RemindersService (13-reminder-notifications.md) — zero
    special-casing needed downstream

POST /v1/portal/patients/:patientId/appointments/:id/cancel
  → :patientId must be linked; visit must belong to :patientId and be status='scheduled'
  → sets status='cancelled', cancels the linked reminder in the same
    transaction, same as staff-side cancellation
```

### Schema additions this requires

- `visits.booking_source` — enum(`staff`,`patient_portal`), default `staff`.
- `staff_profiles.portal_bookable` — boolean, default `true`. Per-doctor opt-out of self-booking.
- `tenant_settings.feature_flags.patientPortalBooking` — tenant-level on/off switch.

(Unchanged from the original design — booking mechanics didn't need to change, only who's allowed to book for whom.)

### Audit trail for patient-initiated actions

`audit_logs.actor_user_id` is staff-only. Portal actions get two additive, nullable columns: `audit_logs.actor_patient_id` (which patient's record was touched — already-existing) and `audit_logs.actor_portal_account_id` (which account actually authenticated and performed the action). Both matter for a family account: if dad's account views or books for a child, the audit trail should show *both* "record accessed: child's patient_id" and "acting account: dad's portal_account_id" — collapsing those into one field would lose exactly the traceability an incident investigation (see [05-compliance-security.md](05-compliance-security.md) breach-response section) would need.

## Module ownership

New module `clinical/patient-portal`, depending on `clinical/patients`, `clinical/visits` (calls its existing booking/cancel application service — does not duplicate it), `notifications`, `audit`. Deliberately does **not** depend on `iam` — patient auth is a parallel, narrower system, not an extension of staff auth. Owns `patient_portal_accounts`, `patient_portal_links`, the OTP challenge/verify flow, and `PortalAuthGuard`. See [07-modules.md](07-modules.md) for how this slots into the module graph. Also exports a small hook staff-facing `clinical/patients` calls into when a patient's phone is set/changed, to trigger the auto-link behavior described above — kept as a one-directional call (`clinical/patients` → `clinical/patient-portal`), not a two-way coupling.

## Routing

Same subdomain-based tenant resolution as the staff app (see [02-multi-tenancy.md](02-multi-tenancy.md)) — `acme-clinic.sahara.app`, with the portal API under its own path prefix, `/v1/portal/*`, and its own guard chain (`TenantResolutionMiddleware` still applies — a portal session is still tenant-scoped — but `PortalAuthGuard` replaces `AuthGuard`/`TenantScopeGuard`). Whether the patient-facing frontend is a separate deployed app/bundle from the staff frontend is a frontend decision, not a backend architecture one.

## Security notes specific to the contact-info-as-identity model

Worth stating plainly rather than glossing over, since this is a real shift in what the credential *is*:

- **Whoever controls a linked phone or email holds access to every patient linked to that account.** This is inherent to any contact-based-OTP family-account design (consumer banking/fintech apps make the same trade-off), not a gap unique to this system — but it means a lost/reassigned/stolen phone, or a compromised email inbox, is a real access-control event, not just an inconvenience. Mitigations already in the design: staff-only linking (a random new holder of a recycled number or a guessed email can't self-link to someone else's patients), and an explicit staff-facing unlink action for exactly this scenario (number changed/reassigned, email compromised → staff unlinks the old contact).
- **Two independent channels also means two independent attack surfaces.** Sending the OTP to both phone and email improves availability (see login flow above) but means an attacker only needs to compromise the weaker of the two channels, not both — this is a deliberate availability/security trade-off, not an oversight. If a target compliance profile (see [11-open-questions.md](11-open-questions.md) #1) demands stronger patient-auth assurance, requiring *both* channels to confirm (rather than either) is a straightforward profile-level policy to layer on, not a redesign.
- **SIM-swap / OTP-interception risk** is a known, industry-wide limitation of phone-based OTP, not something this design solves outright — accepted here the same way most consumer and clinic-facing products accept it, given the alternative (passwords for an infrequent, non-technical user base) has worse real-world failure modes (forgotten passwords, reuse, phishing).
- **Disabling an account must immediately kill live sessions** — refresh tokens for a `disabled` `patient_portal_accounts` row are rejected on next use, not just on next login, so a staff-initiated unlink/disable takes effect immediately rather than at the end of a session's natural expiry.

## What this explicitly does not do (v1)

- No patient self-edit of demographics or clinical data — view-only plus booking, as scoped.
- No self-service linking of a new phone/email to an existing patient without staff involvement (see linking model above).
- No patient-to-clinic messaging/chat — out of scope; WhatsApp and email are notification/OTP channels here, not an in-portal inbox.
- No password-based login, no social login — OTP-only, to avoid building a credential-recovery flow for a user base that logs in infrequently.
