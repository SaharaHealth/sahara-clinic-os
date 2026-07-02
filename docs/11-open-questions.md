# Open Questions & Deferred Decisions

Tracked explicitly so they don't get silently decided by default (e.g. by whichever engineer happens to hit them first). Genuinely open items are listed first — that's the part worth re-reading. Resolved items are kept below for the record and for anyone landing on this doc from an old link, not because they still need a decision.

## Still open

### 1. Target country / market

**Status**: undecided, actively being worked.
**Blocks**: [05-compliance-security.md](05-compliance-security.md) — which compliance profile to actually implement (vs. the HIPAA/GDPR-reference baseline); which specific WhatsApp BSP to integrate (the BSP-vs-Meta-direct model is decided, see "Resolved" below, but not the vendor — provisioning/approval and pricing vary by market); which email provider; hosting region; whether data residency is a real requirement or a reserved-but-unused field (see [02-multi-tenancy.md](02-multi-tenancy.md)).
**Not blocked by this**: Phases 0–4 of [10-roadmap.md](10-roadmap.md) — architecture, schema, RBAC, audit logging, core clinical workflow, scheduling, reminders, tenant customization, and the patient portal are all country-agnostic by design. Most of Phase 6's technical hardening (pen test, load test, backup drills) doesn't need this decision either — only Phase 5 (the compliance profile itself) and the pilot-launch step of Phase 6 (which needs Phase 5 signed off) are actually blocked. We should not be idle waiting on this.

### 2. Clinic groups / multi-branch

Schema reserves for it ([02-multi-tenancy.md](02-multi-tenancy.md), [03-database-schema.md](03-database-schema.md)) but it's not built, and it's not on the roadmap. Confirm whether any early target customer is a multi-branch operator — if so, this needs to move up from "explicitly deferred" into a real roadmap phase rather than staying reserved-but-unbuilt.

### 3. Notification-path latency, if it becomes a problem in practice

[06-notifications.md](06-notifications.md): synchronous notification sends add provider latency to the triggering request. If Phase 6 load testing (see [10-roadmap.md](10-roadmap.md)) shows this is a real problem under production concurrency, the first response should be investigated *before* reaching for a queue — e.g., returning the API response before the notification dispatch completes but after the DB commit, using in-process fire-and-forget, or a short-lived in-memory buffer flushed at end of request. Reintroducing a full queue system would be a last resort and an explicit, discussed decision, not a default reach.

---

## Resolved

### Appointment booking vs. visit logging

"No scheduling systems" means no background job scheduler/cron, not "no appointment scheduling feature." Doctor availability, slot booking, and conflict prevention are baseline scope, done entirely synchronously — availability is a query, double-booking is prevented with a Postgres exclusion constraint, not a job. Staff-facing booking is in [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md); patient self-service booking is built too, as part of the patient portal — see [14-patient-portal.md](14-patient-portal.md). Both booking paths share the same availability engine and the same exclusion constraint, so there's only one booking implementation, not two.

### Time-based notifications (reminders)

Decided **(b)**: reminders are baseline, built as a generic reminder engine with exactly one narrow, explicit exception to "no scheduler" — one external infrastructure-level cron hitting one internal endpoint (`POST /v1/internal/scheduler-tick`), unified with notification retry so there's a single time-based trigger in the whole system, not one per concern. Full design in [13-reminder-notifications.md](13-reminder-notifications.md).

### Patient portal / patient-as-user, including family accounts

Decided: yes, build it, as a **view-only + self-service-booking** portal, kept on a separate identity system from staff (`patient_portal_accounts`, its own guard) rather than merged into `iam`. Login is OTP-based via phone and/or email — not MRN, not a password — with the account keyed by contact identifier rather than by patient, so a family shares one login across several linked patient records (`patient_portal_links`) instead of needing one login per patient. Full design in [14-patient-portal.md](14-patient-portal.md).

Linking a phone/email to a patient record is staff-driven by default (set at registration, reused automatically when the same contact info is entered for a second family member) — self-service linking of a *new* contact to an existing patient isn't built in v1, since that needs a second verification factor to avoid becoming an access-control hole.

### Billing / invoicing

Left for later, by deliberate decision, not an oversight. No payment provider integration, invoice schema, or insurance claim handling in the baseline plan — see [10-roadmap.md](10-roadmap.md) "Explicitly deferred." Not blocking anything else in the plan; a pilot clinic needing this before it's built would use a separate billing tool alongside the system in the interim.

### WhatsApp provider

Decided: integrate via a **BSP (Business Solution Provider)** — e.g. Twilio, Gupshup, 360dialog — rather than Meta's Cloud API directly, behind an internal `WhatsAppProvider` interface (see [06-notifications.md](06-notifications.md), [09-tech-stack.md](09-tech-stack.md)). The *specific* BSP is still tied to the country decision — folded into still-open item #1 above rather than tracked separately, since it's the same root blocker.
