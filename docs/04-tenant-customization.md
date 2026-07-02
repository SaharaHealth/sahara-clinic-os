# Tenant Customization — One Codebase, Many Clinics

## The problem

Different clinics will want different things: a dental clinic wants a tooth chart on the visit form, a fertility clinic wants a cycle-tracking field, one clinic wants an extra approval step before a prescription is finalized. We must not respond to this by forking the repo per tenant — that turns into N codebases to maintain, N sets of security patches to apply, N compliance audits.

## The approach: baseline + extension points, not baseline + fork

Ship one product. Tenant differences are expressed through four mechanisms, in order of preference (cheapest/safest first):

### 1. Configuration (`tenant_settings`)

Locale, timezone, currency, branding, which notification channels are on, which optional baseline features are enabled (`feature_flags` jsonb — e.g. `{"teleconsult": true, "multi_branch": false}`). This covers most "make it look/behave slightly differently" requests with zero code branching per tenant.

### 2. Custom fields (`custom_field_schema` + `visits.custom_fields` / equivalent on other entities)

For genuine per-tenant data needs (the dental tooth chart, the fertility cycle day), `tenant_settings.custom_field_schema` defines a JSON-Schema-like structure describing extra fields for a given entity (`visit`, `patient`, etc.). The frontend renders these dynamically; the backend validates against the tenant's schema before persisting into the entity's `custom_fields` jsonb column. No migration, no deploy, per new custom field.

This is intentionally *not* a fully generic EAV (entity-attribute-value) system — those get slow and hard to query. It's bounded to a small number of jsonb "extension" columns on the tables that are known to need it (`visits`, `patients`, `medical_records`), which keeps normal queries fast and keeps the escape hatch contained.

### 3. Extension modules (code, but additive not forked)

When a tenant needs actual new *behavior* (not just new fields) — a custom approval workflow, an integration with a specific lab system, a specialty-specific validation rule — that lives in an **extension module**: a NestJS module that:

- Lives in `apps/extensions/<tenant-slug>-<feature>/` (or a dedicated `extensions` package), physically separate from `apps/core`.
- Is loaded conditionally at bootstrap based on `tenant_settings.feature_flags`, using NestJS dynamic modules.
- Can only extend via published extension points on core modules (documented hooks — e.g. `VisitLifecycleHooks.beforeComplete`, `PatientCreatedHook`) — it cannot reach into core internals, because core internals aren't exported.
- Is still in the same monorepo, same CI, same deploy — "extension" describes a code-organization boundary, not a separate deployable.

This is the same discipline as a plugin architecture (think: how a CMS core stays stable while plugins add behavior) applied internally rather than to third parties.

### 4. Genuine fork (last resort, requires a conscious decision)

If a tenant's requirements are so divergent that they can't be expressed as config + custom fields + extension module — e.g., a fundamentally different regulatory model — that is a deliberate, documented exception requiring sign-off, not a default escape hatch. We do not expect to hit this in the baseline plan; if it comes up, it's a signal that the extension-point model needs to grow a new hook, not that forking is the answer.

## What ships in the baseline for every tenant

- Tenant, staff, and RBAC management
- Doctor/specialty management
- Patient registry with MR
- Visit logging and scheduling — the unified visit/appointment model, doctor availability, double-booking prevention, follow-up-at-completion (see [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md))
- Prescriptions
- WhatsApp + email notifications, including the baseline reminder set (see [06-notifications.md](06-notifications.md), [13-reminder-notifications.md](13-reminder-notifications.md))
- Patient portal — view-only + self-service booking (see [14-patient-portal.md](14-patient-portal.md))
- Audit logging and consent tracking (see [05-compliance-security.md](05-compliance-security.md))

Everything else — billing/invoicing, lab integrations, teleconsult tooling, multi-branch clinic groups — is an explicit v2+ decision, tracked in [10-roadmap.md](10-roadmap.md) and [11-open-questions.md](11-open-questions.md), not something to sneak in per-tenant as a one-off.

## Governance: who decides what becomes baseline vs. extension

A recurring tenant request (asked for by ≥2 unrelated tenants, or judged likely to recur) should be promoted from a one-off extension module into a config-driven baseline feature. This keeps the extension layer from silently becoming "the real product" while the baseline stagnates. Revisit this list quarterly once there are enough tenants for it to matter.
