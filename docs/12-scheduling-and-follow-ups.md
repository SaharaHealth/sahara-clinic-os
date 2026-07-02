# Scheduling, Appointments & Follow-ups — One Synchronous Model

## The core move: there is no separate "Appointment" entity

The temptation is to build `appointments` and `visits` as two tables and reconcile them (appointment becomes a visit when the patient arrives, or a background job syncs status between them). That reconciliation is exactly the kind of thing that quietly wants a queue or a scheduler — two sources of truth drifting apart is a classic trigger for "let's just run a job to fix it up."

Instead: **a `visits` row *is* the appointment.** Scheduling a visit for next Tuesday and logging a walk-in that happened five minutes ago are the same operation at different points in the same lifecycle, on the same row. "Appointment tracking" is just a *view* over `visits` filtered to `status = 'scheduled'`. There is nothing to keep in sync because there is only one table.

```
visits.status:  scheduled → checked_in → in_progress → completed
                    ↓             ↓
                cancelled     no_show
```

- **Booked ahead of time**: created with `status='scheduled'`, `scheduled_at` set in the future.
- **Walk-in**: created directly at `status='checked_in'` (or `in_progress`), `scheduled_at = now()` or null.
- **The clinic's "today's schedule" view**: `SELECT * FROM visits WHERE tenant_id=? AND scheduled_at::date = today ORDER BY scheduled_at` — a plain indexed query (see [03-database-schema.md](03-database-schema.md) indexing notes), not a separate read model that needs to be kept current.
- **A doctor's calendar**: same query, filtered by `doctor_id`.

This is the "very clean way to mix" — mixing isn't a feature to build, it's the *absence* of a second entity to mix with.

## Schema additions to support this

Extends the `visits` table from [03-database-schema.md](03-database-schema.md):

| Column | Type | Notes |
|---|---|---|
| `scheduled_end_at` | timestamptz null | computed from doctor/specialty default duration if not explicitly set |
| `follow_up_of_visit_id` | uuid null, FK → visits(id) | set when this visit was created as a follow-up of another (see below) |

### Double-booking prevention — synchronous, DB-enforced, no app-level race condition

A pure application-level "check for overlap, then insert" is vulnerable to a race: two concurrent booking requests for the same slot can both pass the check before either commits. The fix is a **Postgres exclusion constraint**, not a background job and not a queue — it's a synchronous, transactional guarantee enforced at insert/update time:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE visits
  ADD CONSTRAINT no_overlapping_doctor_visits
  EXCLUDE USING gist (
    doctor_id WITH =,
    tstzrange(scheduled_at, scheduled_end_at, '[)') WITH &&
  )
  WHERE (
    scheduled_at IS NOT NULL
    AND status IN ('scheduled', 'checked_in', 'in_progress')
  );
```

A conflicting `INSERT`/`UPDATE` fails at the database with a constraint-violation error, inside the same transaction, with zero possibility of a race. The application service catches this specific error and returns `409 Conflict` with the reason `DOCTOR_SLOT_UNAVAILABLE` (see error format in [08-api-design.md](08-api-design.md)), and can immediately compute alternative slots to suggest (below) — all still within the original request.

## Doctor availability

Two small, purely-configuration tables — not a "scheduling system" in the background-job sense, just data queried synchronously at booking time:

### `doctor_schedules`
Recurring weekly working hours per doctor.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| doctor_id | uuid FK → staff_profiles | |
| day_of_week | int (0–6) | |
| start_time, end_time | time | |
| slot_duration_minutes | int | default visit length for this doctor, e.g. 15/20/30 |

### `schedule_exceptions`
One-off overrides — a day off, a holiday, an extra clinic slot.
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| doctor_id | uuid FK | |
| date | date | |
| type | enum(`unavailable`,`extra_hours`) | |
| start_time, end_time | time null | required if `extra_hours` |

### Availability query (fully synchronous)

`GET /v1/staff/:doctorId/availability?date=YYYY-MM-DD` computes free slots on request:

```
candidate slots = doctor_schedules for that weekday
                 (adjusted by any schedule_exceptions for that date)
free slots      = candidate slots − existing visits (scheduled/checked_in/in_progress) for that doctor/date
```

This powers both the booking UI (show me open slots) and the conflict-resolution UI (the 409 case above — "that slot's taken, here's what's open instead"). It's a read query, computed on demand, never precomputed by a background process.

## Follow-up logging at the point of visit completion

This is the concrete mechanism for "log a follow-up right then and there," made atomic with completing the current visit.

### API

`POST /v1/visits/:id/complete` accepts an optional `followUp` block in the same request body:

```json
{
  "clinicalNotes": "...",
  "diagnosisCodes": [...],
  "vitals": {...},
  "followUp": {
    "scheduledAt": "2026-07-16T10:00:00Z",
    "doctorId": null,
    "reason": "Review blood test results",
    "visitType": "in_person"
  }
}
```

`doctorId: null` means "same doctor as this visit" — the common case; the field exists so a follow-up can be routed to a different doctor (e.g. a referral) without a separate endpoint.

### What happens, in one DB transaction, in one request

1. Current visit is updated to `status='completed'`.
2. If `followUp` is present, a new `visits` row is inserted: `status='scheduled'`, `patient_id` copied from the parent, `doctor_id` = parent's doctor unless overridden, `scheduled_end_at` computed from the doctor's `slot_duration_minutes`, `follow_up_of_visit_id` = parent visit's id.
3. The exclusion constraint above validates the new slot as part of the same transaction. If it conflicts, the **entire request fails with 409** and returns suggested alternative slots (from the availability query) — the parent visit's completion is rolled back too, so the doctor isn't left in a state where the visit is marked done but the follow-up silently failed to book. The client re-submits with a chosen alternative slot.
4. On success, both writes commit together. A `VisitCompletedEvent` and, if a follow-up was created, a `VisitScheduledEvent` are emitted (see [01-architecture.md](01-architecture.md)) — the latter triggers the existing synchronous notification path (see [06-notifications.md](06-notifications.md)) to confirm the follow-up date to the patient via WhatsApp/email, using the same `visit_confirmed` template already in the baseline.

No new notification template, no new module, no new async mechanism — the follow-up visit is a normal `visits` row going through its normal lifecycle; it just happens to have been created as a side effect of completing its parent, inside the same transaction and the same request.

### UI shape this implies

The "Complete Visit" screen has a "Schedule follow-up" toggle. Turning it on reveals an inline slot picker for the same doctor (pre-populated from the availability query above, defaulting to "next available"). One submit button completes the visit and books the follow-up together — the doctor never leaves the screen or makes two separate trips through the API.

### Tracing follow-up chains

`follow_up_of_visit_id` is self-referential, so a patient's visit history can render a chain (`visit A → follow-up B → follow-up C`) with a simple recursive query, and the patient view can show "next follow-up scheduled: 16 Jul" pulled straight from the latest `scheduled` visit with `follow_up_of_visit_id` pointing back into that patient's history.

## What this deliberately does not add

- No appointment reminders — that's handled separately by the generic reminder engine in [13-reminder-notifications.md](13-reminder-notifications.md); this doc is only about making booking/logging/follow-ups synchronous and race-free, not about time-based nudges.
- No recurring/repeating appointment series (e.g. "every Monday for 6 weeks") — if a tenant needs that, it's a client-side convenience that issues N individual booking calls, not a new server-side recurrence concept, until there's real demand for it.
- No cross-doctor scheduling optimization (load balancing patients across doctors) — out of scope, would need real analysis if requested.
