# Compliance & Security

## Stance: compliance-aware core, jurisdiction-specific profile

We don't yet know the target country (see [11-open-questions.md](11-open-questions.md)). Rather than blocking on that decision, the core is built to satisfy the intersection of what nearly every serious healthcare-data regime requires — RBAC, audit trails, consent tracking, encryption, retention controls, breach-response hooks — and jurisdiction-specific rules are expressed as a **compliance profile** selected per tenant (`tenant_settings.compliance_profile`, see [03-database-schema.md](03-database-schema.md)).

This means: when the country is decided, the work is "write profile X" (retention periods, required disclosures, specific consent language, data residency, breach notification timelines), not "retrofit audit logging and RBAC into a system that didn't have it." Concretely, a profile is a config object plus a small set of jurisdiction-specific validators/policies (e.g. a `RequiresExplicitWhatsAppConsent` policy that's on for one profile and off for another), not a fork of business logic.

Baseline is built with HIPAA (US) and GDPR (EU) as the reference bars, since between them they cover most of what other regimes (PIPEDA, POPIA, Pakistan's PECA/draft health data rules, UAE's PDPL, etc.) also require: lawful basis for processing, right to access/erasure (subject to clinical record retention law, which usually *overrides* erasure for medical records — the profile encodes this exception explicitly), breach notification, and security minimums (encryption at rest/in transit, access logging, least privilege).

## RBAC

Baseline roles (see [03-database-schema.md](03-database-schema.md) `roles`/`user_roles`):

| Role | Can | Cannot |
|---|---|---|
| `tenant_admin` | Manage staff, settings, view all patients/visits within tenant | Platform-level operations across tenants |
| `doctor` | Full read/write on their own visits; read on patients they've treated or are assigned; write MRs | Manage staff/billing/settings |
| `front_desk` | Create/edit patient demographics, log visit check-in, view visit status | View clinical notes, diagnoses, prescriptions |
| `billing` | View visit/invoice data needed for billing | View clinical notes |

Permissions are enforced with a declarative guard (`@RequirePermission('visit.clinicalNotes.read')`) checked against a permission matrix derived from role, not scattered `if (user.role === ...)` checks in controllers. New roles/permissions are additive to the matrix, not new code paths.

**Row-level clinical access**: a doctor's default read scope is patients they have an active visit relationship with, not the entire tenant's patient list — configurable per tenant (a small clinic may want all doctors to see all patients; a larger one may not). This is a `tenant_settings.feature_flags` toggle, not a hardcoded rule.

## Audit logging

Every read and write of PHI-bearing data emits an `audit_logs` entry (see [03-database-schema.md](03-database-schema.md)) via an interceptor applied to controllers tagged `@Auditable()`, not manually called per-handler — manual calls get forgotten, interceptors don't. Captures: actor, tenant, action, resource, timestamp, IP. Read-access logging (not just writes) matters for compliance regimes that require it (HIPAA's "who viewed this record" requirement) — this is a real cost (write amplification on every GET) that's accepted deliberately, not accidentally.

`audit_logs` is append-only at the application layer (no `UPDATE`/`DELETE` repository methods exist for it) and additionally protected by a Postgres trigger that rejects updates/deletes outright, so a compromised app-layer credential still can't tamper with history.

## Encryption

- **In transit**: TLS everywhere, including internal calls if the module is ever extracted to a service.
- **At rest**: Postgres volume encryption (provider-managed, e.g. RDS/Cloud SQL encryption-at-rest) as the baseline. Field-level encryption (application-layer, e.g. for `patients.address` or free-text clinical notes) is a compliance-profile-driven decision — some jurisdictions expect it, some don't, and it has real query/index tradeoffs, so it's not default-on for every field until a profile requires it.
- **Secrets**: never in code or env files committed to the repo; a secrets manager (see [09-tech-stack.md](09-tech-stack.md)) from day one.

## Consent

`consent_records` (append-only history) + `patients.consent_flags` (current-state cache) — see [03-database-schema.md](03-database-schema.md). Notification sending (see [06-notifications.md](06-notifications.md)) checks the relevant consent flag before sending to a patient (e.g. `whatsapp_comms` consent required before a WhatsApp message goes out) — this check lives in the notification module, not duplicated per call site.

## Data retention & deletion

Medical records are generally *not* eligible for "right to erasure" under most healthcare regimes — retention periods (often 7–10+ years, jurisdiction-dependent) legally override deletion requests. The compliance profile encodes:
- `retentionYears` per resource type
- Which fields, if any, are eligible for anonymization-on-request vs. hard deletion vs. no deletion
- Soft-delete (`deleted_at`) is the only deletion mechanism in the app layer; actual purge past retention window is a deliberate, profile-gated, audited operation — not automatic (no scheduler exists to run it automatically, per the "no scheduling systems" constraint — see [11-open-questions.md](11-open-questions.md) for how this gets handled operationally).

## Breach response readiness

Not a feature to build, but a property the above gives us for free: because every PHI access is audited and every tenant's data is provably isolated (RLS, see [02-multi-tenancy.md](02-multi-tenancy.md)), answering "what was accessed, by whom, when" in a breach investigation is a query against `audit_logs`, not an archaeology project.

## Security baseline (independent of compliance profile)

- Password hashing: argon2id.
- MFA available for `tenant_admin` and `doctor` roles at minimum; profile can mandate it.
- Session/JWT: short-lived access tokens + refresh tokens, refresh rotation, revocation list for logout-everywhere.
- Rate limiting and brute-force protection on auth endpoints.
- Dependency and container scanning in CI (see [09-tech-stack.md](09-tech-stack.md)).
- Regular penetration testing before handling real patient data in production — a process commitment, not a code artifact, tracked in [10-roadmap.md](10-roadmap.md).
