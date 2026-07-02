# Reminder Notifications — A Generic Engine, One External Trigger

## Decision

Resolves the reminders question in [11-open-questions.md](11-open-questions.md) as **(b)**: reminders are baseline, built on a single narrow, explicit exception to "no scheduler" — one external, infrastructure-level time trigger calling one internal endpoint. No scheduling *logic* lives inside the app; the app only ever answers "what's due right now," synchronously, when asked.

Rather than bolting a one-off "visit reminder" onto the visits module, this is built as a **generic reminder engine** any module can register against — because "add reminders for all modules/base" is a request for reusable infrastructure, not five bespoke implementations of the same pattern (compute a due time, wait, send, handle cancellation).

## The one exception, precisely scoped

- **One** external trigger: an infrastructure-level scheduled HTTP call (hosting-platform cron, e.g. Render/Railway "cron job," or a plain system crontab running `curl`) fires every 5–15 minutes.
- It calls **one** endpoint: `POST /v1/internal/scheduler-tick`.
- That endpoint does two things in one pass — dispatch due reminders, and retry failed notification sends (unifying with the retry mechanism already described in [06-notifications.md](06-notifications.md), rather than standing up a second cron for a second endpoint):

```
POST /v1/internal/scheduler-tick
  1. Claim due reminders  (reminders WHERE status='pending' AND due_at <= now())
  2. Send each synchronously via the existing notification path
  3. Claim stale pending_retry notification_logs (failed sends older than a backoff window)
  4. Retry each synchronously via the same path
  5. Return { remindersSent, remindersFailed, retriesSent, retriesFailed }
```

Everything downstream of "the tick fires" is ordinary synchronous application code — template rendering, provider calls, `notification_logs` writes — identical to the request-triggered send path in [06-notifications.md](06-notifications.md). The only thing that's new is *what wakes the app up*, and that trigger lives outside the app, in infrastructure config, not in a worker process the app owns.

## Auth for the internal endpoint

Not a tenant/user JWT — this is infrastructure calling the app, not a logged-in person. A static internal service token (from the secrets manager, see [09-tech-stack.md](09-tech-stack.md)), checked by a dedicated `InternalServiceGuard`, distinct from `AuthGuard`/`TenantScopeGuard`. The handler runs cross-tenant (it must — reminders span every tenant), under the same RLS-bypass DB role already defined for platform-admin operations in [02-multi-tenancy.md](02-multi-tenancy.md), and every send it performs is still written to `notification_logs` and `audit_logs` exactly as if a user had triggered it, with `actor_user_id = null` (system-triggered) — see [05-compliance-security.md](05-compliance-security.md).

## Concurrency safety without a queue

Two overlapping cron firings (a slow tick still running when the next one starts) must not double-send. Claiming uses `SELECT ... FOR UPDATE SKIP LOCKED`, transactionally, per batch:

```sql
SELECT * FROM reminders
WHERE status = 'pending' AND due_at <= now()
ORDER BY due_at
LIMIT 200
FOR UPDATE SKIP LOCKED;
```

Rows are marked `status='dispatching'` in the same transaction before the batch is processed, so a second concurrent tick simply skips them and picks up the next 200. This is a standard Postgres pattern for safe concurrent job claiming — fully synchronous, no distributed lock, no external coordination.

Batch size is capped (default 200) so one tick call stays fast and bounded, regardless of how many reminders are due — if more than one batch's worth is due, the next tick (5–15 minutes later) picks up the rest. This is an accepted latency trade-off: reminders fire within one tick interval of their due time, not to the second, which is fine for "24 hours before a visit," not fine for anything sub-minute-precision (nothing in this system needs that).

## Schema: `reminders`

Generic table — one shape, reused by every module. New addition to [03-database-schema.md](03-database-schema.md).

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| tenant_id | uuid FK | |
| reminder_type | text | e.g. `visit_upcoming`, `staff_license_expiring` — see registry below |
| due_at | timestamptz | when it becomes eligible for dispatch |
| status | enum(`pending`,`dispatching`,`sent`,`cancelled`,`failed`) | |
| recipient_type | enum(`patient`,`doctor`,`admin`) | |
| recipient_id | uuid | polymorphic, same pattern as `notification_logs` |
| related_resource_type, related_resource_id | text, uuid null | e.g. `visit`, the visit id — used to find and cancel a reminder when its source changes |
| template_key | text | maps into the same template registry as [06-notifications.md](06-notifications.md) |
| payload | jsonb | rendered variables |
| notification_log_id | uuid null FK | set once dispatched, linking to the resulting send record |
| created_at, updated_at | timestamptz | |

Index: `(tenant_id, status, due_at)` for the claim query; `(tenant_id, related_resource_type, related_resource_id)` for cancellation lookups.

## Creating and cancelling reminders: synchronous, same transaction as the source event

A module never talks to `reminders` directly with raw inserts — it calls a small exported service from `notifications` (the natural owner, since it shares templates/providers/`notification_logs` semantics):

```ts
remindersService.schedule({
  tenantId, reminderType: 'visit_upcoming',
  dueAt: scheduledAt.minus(leadTime),
  recipientType: 'patient', recipientId: patient.id,
  relatedResourceType: 'visit', relatedResourceId: visit.id,
  templateKey: 'visit_upcoming', payload: {...},
});

remindersService.cancel({ relatedResourceType: 'visit', relatedResourceId: visit.id });
```

Both calls happen **inside the same DB transaction as the triggering write** — scheduling a visit also inserts its reminder row in that transaction; cancelling/rescheduling a visit also cancels or updates its reminder row in that transaction. This is the same discipline as the follow-up booking transaction in [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md): the reminder's existence is never a separate, driftable fact from the state of the thing it reminds about.

## Baseline reminder registry (extensible — this is the starting set, not a closed list)

| `reminder_type` | Owning module | Created when | `due_at` | Cancelled/updated when | Recipient |
|---|---|---|---|---|---|
| `visit_upcoming` | `clinical/visits` | visit scheduled (or rescheduled) with `scheduled_at` in the future | `scheduled_at − leadTime` (default 24h, tenant-configurable via `tenant_settings.notification_config.reminderLeadTimes`) | visit cancelled, rescheduled, or completed early | patient |
| `staff_license_expiring` | `clinical/staff` | staff profile saved with a `license_expiry_date` | `license_expiry_date − leadTime` (default 30d) | license renewed (date changed) or profile deactivated | doctor + `tenant_admin` |
| `consent_renewal_due` | `audit` (compliance) | consent granted under a compliance profile that defines a renewal period (see [05-compliance-security.md](05-compliance-security.md)) | `granted_at + renewalPeriod − leadTime` | consent re-granted before expiry | patient-facing staff / `tenant_admin` (patients aren't notifiable users directly unless contactable via WhatsApp/email on file) |
| `tenant_trial_ending` | `tenant` | tenant created with `status='trial'` and a `trial_ends_at` | `trial_ends_at − leadTime` (default 3d) | tenant moves to `status='active'` | `tenant_admin` |

Adding a new reminder type to a new or existing module is: call `remindersService.schedule(...)` at the right point in that module's existing write path, add a template. No infra change, no new endpoint, no new cron.

## Schema additions this requires elsewhere

- `staff_profiles.license_expiry_date` — date null (new column, [03-database-schema.md](03-database-schema.md)).
- `tenants.trial_ends_at` — timestamptz null (new column).
- `tenant_settings.notification_config.reminderLeadTimes` — jsonb map of `reminder_type → duration`, tenant-overridable, built-in defaults per the table above.

## What's still explicitly not built

- Sub-minute-precision timing (not needed anywhere in this domain).
- Arbitrary/ad-hoc one-off reminders set by staff ("remind me about this in 3 days") — the registry above is fixed, code-defined reminder *types*; a free-form "set a custom reminder" feature is a distinct product decision, not covered by this engine as designed, and would need its own scoping if requested.
- Push notifications / in-app notification center — channel scope stays WhatsApp + email per the brief, same as [06-notifications.md](06-notifications.md).
