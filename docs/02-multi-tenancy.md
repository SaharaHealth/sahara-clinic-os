# Multi-Tenancy

## Tenant definition

A **Tenant = one clinic**. A clinic belongs to a **Tenant Group** only in the optional case of a multi-branch operator (chain of clinics under one legal entity) — see "Clinic groups" below. For v1 baseline, assume single-branch tenants and design the schema so multi-branch is additive, not a rewrite.

## Isolation strategy: shared database, shared schema, row-level tenant scoping

Three standard options, and why we pick the third:

| Strategy | Isolation | Ops cost | Cross-tenant queries (platform admin, analytics) | Verdict |
|---|---|---|---|---|
| Database-per-tenant | Strongest | Very high (migrations × N tenants, connection pool blowup) | Hard | Rejected — doesn't scale operationally for a SaaS with many small clinics |
| Schema-per-tenant | Strong | High (still migrations × N, harder pooling) | Medium | Rejected for same reason, though revisit if a single enterprise tenant demands physical isolation (see below) |
| Shared schema + `tenant_id` + Postgres Row-Level Security (RLS) | Good, enforced at the DB layer, not just app layer | Low | Easy | **Chosen** |

Every tenant-owned table carries a non-nullable `tenant_id` column, indexed, and included in every unique constraint that needs to be tenant-scoped (e.g. patient MRN is unique per-tenant, not globally).

### Defense in depth — two layers of enforcement

1. **App layer**: a Prisma middleware / extension automatically injects `tenant_id = currentTenant()` into every query (read and write) sourced from the request-scoped tenant context (set by `TenantResolutionMiddleware`, see [01-architecture.md](01-architecture.md)). Developers cannot forget to scope a query — it's structurally impossible to bypass without deliberately using an escape hatch.
2. **DB layer**: Postgres RLS policies on every tenant-owned table, keyed off a session variable (`SET app.current_tenant_id`) set at the start of every transaction. This is the safety net for the day someone writes a raw query or a migration script that forgets layer 1. Belt and suspenders — a single missed `WHERE tenant_id = ?` should never be able to leak data across tenants.

```sql
ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON patients
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

### Escape hatch for platform-level operations

A small, explicitly-audited set of platform-admin operations (tenant provisioning, cross-tenant billing reports, support impersonation) run under a separate DB role that bypasses RLS (`BYPASSRLS`), gated behind a distinct guard (`PlatformAdminGuard`) and always logged with elevated audit detail. This path is narrow by design — most of the app never touches it.

## Tenant resolution

Tenant is resolved once per request, in this priority order:

1. Subdomain (`acme-clinic.sahara.app` → tenant slug `acme-clinic`) — primary method for browser sessions.
2. `X-Tenant-Id` header — for server-to-server / mobile app calls where subdomain routing isn't available.
3. JWT claim (`tenant_id` embedded at login) — cross-checked against (1)/(2) if both present; mismatch is a hard 403, not a silent override. This prevents a stolen/reused token from being replayed against a different tenant's subdomain.

Resolved tenant is stored in an `AsyncLocalStorage`-backed `TenantContext`, available anywhere in the request without prop-drilling it through every function signature.

## Clinic groups (multi-branch, deferred but designed for)

Baseline v1 ships single-branch tenants. The schema reserves a `clinic_group_id` (nullable) on `Tenant` from day one so that when multi-branch support is needed, we add a `ClinicGroup` entity and a cross-branch permission model without a migration that touches every existing row. See [03-database-schema.md](03-database-schema.md).

## Tenant-level configuration

Each tenant has a `TenantSettings` record (see schema) holding:

- Locale, timezone, currency
- Enabled feature flags (see [04-tenant-customization.md](04-tenant-customization.md))
- Branding (name, logo, colors) for patient-facing notifications/portal
- Notification channel preferences (WhatsApp on/off, email on/off, sender identities)
- Compliance profile reference (see [05-compliance-security.md](05-compliance-security.md))

## Data residency

Because the target country isn't decided yet (see [11-open-questions.md](11-open-questions.md)), the persistence layer is designed so that `tenant_id → region` is a resolvable mapping, not hardcoded. In v1 all tenants share one region/database. If a future customer requires data residency in a specific jurisdiction, the `TenantSettings.region` field (reserved from day one) lets us route that tenant's connection pool to a region-specific database without changing application code — only the connection-resolution layer changes.
