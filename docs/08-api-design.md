# API Design Conventions

## Style

REST over HTTP/JSON for v1. GraphQL was considered (nice for a future patient/doctor-facing app with varied query shapes) but rejected for v1 — it adds a resolver layer and N+1 query traps that aren't worth it before the domain model has stabilized. Revisit if/when a rich frontend genuinely needs flexible querying — noted in [10-roadmap.md](10-roadmap.md).

## Versioning

URI-based: `/v1/...`. A new major version is only cut for breaking changes; additive fields/endpoints ship into the current version. Version is set at the Nest global prefix, not per-controller, so bumping it is a one-line change.

## Routing & tenancy

Tenant is never in the URL path (no `/tenants/:id/patients`) — it's resolved from subdomain/header/JWT as described in [02-multi-tenancy.md](02-multi-tenancy.md) and applied transparently. This keeps URLs clean and makes it structurally impossible for a client to accidentally (or maliciously) request another tenant's resource by ID substitution in the path — the tenant check happens regardless of what ID is in the URL.

```
GET  /v1/patients
GET  /v1/patients/:id
POST /v1/patients
GET  /v1/patients/:id/visits
POST /v1/visits
POST /v1/visits/:id/complete
GET  /v1/staff
POST /v1/staff/invite
```

Platform-admin (cross-tenant) routes are namespaced separately and require the `PlatformAdminGuard` (see [02-multi-tenancy.md](02-multi-tenancy.md)):

```
POST /v1/platform/tenants
GET  /v1/platform/tenants/:id
```

## Request/response conventions

- DTOs validated with `class-validator`/`class-transformer` at the controller boundary; invalid input never reaches an application service.
- Responses are the resource shape directly for single-resource endpoints; list endpoints return `{ data: T[], meta: { page, pageSize, total } }`.
- Cursor-based pagination for high-volume lists (`visits`, `audit_logs`); offset-based (`page`/`pageSize`) acceptable for smaller, bounded lists (`staff`, `specialties`).
- Partial updates use `PATCH` with a partial DTO, not `PUT` with a full-resource replacement requirement.

## Error format

Consistent envelope from a global exception filter, mapped from the domain exceptions defined in `shared` (see [07-modules.md](07-modules.md)):

```json
{
  "error": {
    "code": "PATIENT_NOT_FOUND",
    "message": "Patient not found",
    "requestId": "a1b2c3d4",
    "details": null
  }
}
```

`code` is a stable machine-readable string (for client-side branching), `message` is human-readable (not necessarily end-user-facing copy), `requestId` ties back to a log line and, if applicable, an `audit_logs` entry for support/debugging.

## Idempotency

Mutating endpoints that trigger side effects with real-world consequences (`POST /v1/visits/:id/complete`, prescription issuance, which in turn triggers a notification send — see [06-notifications.md](06-notifications.md)) accept an optional `Idempotency-Key` header; a repeated request with the same key returns the original result rather than re-executing, guarding against double-submission (e.g. a flaky mobile connection retrying a request) triggering duplicate WhatsApp messages to a patient.

## Documentation

OpenAPI generated from the NestJS decorators (`@nestjs/swagger`) — kept in sync with code by construction rather than hand-maintained, published at `/v1/docs` in non-production environments.
