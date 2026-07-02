# Notifications — WhatsApp & Email, Without a Queue

## Constraint

The system explicitly has no queue and no scheduler (no BullMQ/Redis queue, no cron). Notifications are a core requirement from day one — patients, doctors, and admins all receive WhatsApp and/or email messages around clinic events. This doc reconciles "reliable async-feeling delivery" with "no background infrastructure."

## Delivery model: synchronous send, in the request lifecycle

Every notification-triggering action (visit confirmed, visit completed, prescription issued, staff invited, etc.) is a domain event emitted via NestJS's in-process `EventEmitter2` (see [01-architecture.md](01-architecture.md)) and handled **synchronously within the same request**, immediately after the triggering write commits:

```
Controller → Application Service → commit DB transaction
                                  → emit domain event (e.g. VisitCompletedEvent)
                                  → NotificationListener (same process, same request)
                                       → render template
                                       → call provider API (WhatsApp Business API / email provider)
                                       → write notification_logs row with outcome
```

Trade-off, stated plainly: this makes the triggering request's response time include the notification provider's latency (typically 100–500ms for WhatsApp/email APIs). This is accepted for v1 because it's simple, debuggable, and has no moving background parts — and because clinic staff actions (completing a visit, issuing a prescription) are not high-frequency, latency-sensitive hot paths. If this becomes a real problem (see below), it's the first place we'd reconsider the "no queue" constraint — flagged in [11-open-questions.md](11-open-questions.md).

To keep the latency hit bounded and avoid one failing channel blocking the response:
- Multiple channels for one event (WhatsApp + email) are dispatched with `Promise.allSettled`, not sequentially.
- A hard timeout (e.g. 3s) is applied per provider call. A timeout or failure does **not** fail the parent request — the triggering action (e.g. "visit completed") already succeeded and must not be rolled back because a WhatsApp message didn't send. The failure is recorded and surfaced via retry (below), not silently dropped and not blocking.

## Reliability without a background worker: the outbox-as-audit-log pattern

`notification_logs` (see [03-database-schema.md](03-database-schema.md)) is written for every attempt, `status ∈ {sent, failed, pending_retry}`. This table is simultaneously:
1. The audit trail of what was sent to whom.
2. The retry surface.

Because there's no scheduler to sweep `pending_retry` rows automatically, retry is **triggered by the next relevant human or system interaction**, not by time:
- A tenant-admin-facing "Notification delivery" screen lists failed sends and offers a manual **Resend** action (calls the same send path again).
- Certain events double as natural retry points — e.g. the next time that patient's record is opened, or the next visit for that patient, a check runs ("any `pending_retry` notifications for this patient in the last N days?") and re-attempts inline if so. This is opportunistic, not guaranteed-timely, and that's an accepted trade-off for v1.
- A lightweight, manually-triggered admin/ops endpoint can be hit by an external, dumb, infrastructure-level cron (e.g. a hosting-platform scheduled HTTP call) — this keeps zero scheduling *logic* inside the application while still allowing time-based retry if operationally desired. This is the one place a time-based trigger exists, and it lives outside the app's own code, by design.

This retry endpoint is unified with reminder dispatch into a single internal endpoint, `POST /v1/internal/scheduler-tick`, so there's exactly one external cron and one time-based exception in the whole system, not one per concern. Full design, including reminders, in [13-reminder-notifications.md](13-reminder-notifications.md).

If, once in production, delivery reliability genuinely requires guaranteed timely retry, that's the signal to revisit the "no queue" constraint for this one narrow purpose.

## Recipients & consent

- **Patients**: WhatsApp (primary — high open rates, widely used in target markets) and/or email, per `patients.phone`/`patients.email` and `consent_flags.whatsapp_comms`/`consent_flags.email_comms` (see [05-compliance-security.md](05-compliance-security.md)). No send without consent on file for marketing-adjacent content; transactional/clinical notices (e.g. "your prescription is ready") may have a lighter consent bar depending on the compliance profile — profile-defined, not hardcoded.
- **Doctors**: email primarily (staff-facing, less latency-sensitive), WhatsApp optionally per user preference — e.g. "new patient assigned," "visit checked in and waiting."
- **Admins**: email digests of operationally relevant events (staff invited, tenant settings changed) — daily/weekly digest content is composed **on-demand when the admin views a dashboard**, not pre-batched by a scheduler; if a literal periodic digest email is required later, that's an external-cron-hits-an-endpoint pattern, same as retry above.

## Templates

`template_key` (see `notification_logs`) maps to a template registry:
- Baseline templates ship for: `visit_confirmed`, `visit_upcoming` (reminder), `visit_completed`, `prescription_ready`, `staff_invited`, `patient_registered`, `staff_license_expiring`, `consent_renewal_due`, `tenant_trial_ending`.
- **Reminders** (`visit_upcoming` and the other time-based types above) are dispatched by the generic reminder engine in [13-reminder-notifications.md](13-reminder-notifications.md), not by the request-triggered path described above — they use the same templates and the same `notification_logs` write, just a different trigger (the scheduler tick instead of a request).
- Templates are tenant-brandable (clinic name/logo injected, see `tenant_settings.branding`) but content structure is baseline-owned; per-tenant custom templates are a [04-tenant-customization.md](04-tenant-customization.md)-style config extension (a `template_overrides` map in `notification_config`), not per-tenant code.

## Providers

- **WhatsApp**: via a BSP (Business Solution Provider — e.g. Twilio, Gupshup, 360dialog), not Meta's Cloud API directly — decided in [11-open-questions.md](11-open-questions.md) ("Resolved" section). The notification module talks to an internal `WhatsAppProvider` interface, implemented against the chosen BSP's API, so the concrete BSP is swappable without touching call sites — the specific BSP is still pending the target-country decision (see [11-open-questions.md](11-open-questions.md) "Still open" #1), but that only changes the adapter, not the integration shape.
- **Email**: a transactional email provider (SES/SendGrid/Postmark — see [09-tech-stack.md](09-tech-stack.md)) behind an `EmailProvider` interface, same reasoning.

## What this module explicitly does not do (v1)

- No batched digest jobs.
- No delivery-status webhooks-driven background reconciliation loop (a webhook endpoint *receiving* provider delivery-status callbacks is fine — that's inbound HTTP, not a background job — and updates `notification_logs.status` synchronously on receipt).
- No arbitrary/custom staff-defined reminders — only the fixed, code-defined reminder types in [13-reminder-notifications.md](13-reminder-notifications.md).
