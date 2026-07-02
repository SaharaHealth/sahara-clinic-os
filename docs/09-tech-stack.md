# Technology Stack

## Backend framework
- **NestJS** (TypeScript, strict mode) — given, per the brief. Its module system, DI, guards/interceptors/pipes map directly onto the architecture in [01-architecture.md](01-architecture.md) without fighting the framework.

## Monorepo tooling
- **Nx** — module-boundary lint rules (`@nx/enforce-module-boundaries`) are the concrete mechanism that keeps the dependency graph in [07-modules.md](07-modules.md) honest instead of aspirational. Also gives incremental builds/tests as the codebase grows, and a clean home for `extensions/*` (see [04-tenant-customization.md](04-tenant-customization.md)) as separately-buildable libs.

## Database
- **PostgreSQL** — relational integrity matters here (tenant/patient/visit relationships, uniqueness constraints, RLS support for defense-in-depth tenant isolation — see [02-multi-tenancy.md](02-multi-tenancy.md)). No NoSQL component needed for v1; `jsonb` columns cover the flexible-field needs (custom fields, vitals, notification payloads) without giving up relational guarantees elsewhere.

## ORM
- **Prisma** — schema-first, strong TypeScript type generation, straightforward migration story. The tenant-scoping middleware described in [02-multi-tenancy.md](02-multi-tenancy.md) is implemented as a Prisma Client Extension. (TypeORM was the alternative; Prisma's migration ergonomics and generated types are the deciding factors — revisit only if Prisma's extension model can't cleanly express the RLS-session-variable-per-transaction requirement, which should be validated early as a spike.)

## Auth
- JWT access + refresh tokens, `argon2id` password hashing, `@nestjs/passport` for strategy wiring. MFA via TOTP (`otplib`).

## File storage
- S3-compatible object storage (AWS S3, or a regional equivalent once data residency is decided — see [11-open-questions.md](11-open-questions.md)) for `patient_documents`, prescription PDFs, signature images. Never store files in the database.

## Notifications providers (see [06-notifications.md](06-notifications.md) for the architecture)
- **Email**: SES, SendGrid, or Postmark — deferred to country decision (deliverability reputation, pricing, and data-processing-location differ).
- **WhatsApp**: a **BSP** (Twilio, Gupshup, 360dialog, or similar) — decided over integrating Meta's Cloud API directly, see [11-open-questions.md](11-open-questions.md) ("Resolved" section). A BSP smooths number provisioning/approval and gives a consistent API across markets if operating in more than one country ever comes up; the specific BSP is still deferred to the country decision (see "Still open" #1 there).

## Secrets management
- A managed secrets store (AWS Secrets Manager / GCP Secret Manager / Doppler) — never `.env` files in the repo, never secrets baked into container images.

## Observability
- Structured JSON logging (`pino`), correlated by `requestId` (see [08-api-design.md](08-api-design.md)).
- APM/error tracking (Sentry or equivalent) — especially important given there's no queue to absorb transient failures; synchronous paths (notably [06-notifications.md](06-notifications.md)'s send path) need good visibility into failure rates.
- Metrics (Prometheus-compatible `/metrics` endpoint) — request latency, notification send success rate, DB pool saturation.

## Testing
- Unit tests for domain logic (no framework/DB dependency, per the layering in [01-architecture.md](01-architecture.md) — this is exactly why that layering exists).
- Integration tests against a real Postgres instance (Testcontainers) for repository and RLS-policy correctness — RLS bugs are exactly the kind of thing that must be tested against real Postgres, not mocked.
- E2E tests (Supertest) for critical flows: patient registration → visit → prescription → notification sent.

## CI/CD
- Lint (including module-boundary rules) + typecheck + unit + integration + E2E on every PR.
- Dependency/container vulnerability scanning (`npm audit`/`Snyk`/`Trivy`) as a required check, given the compliance bar (see [05-compliance-security.md](05-compliance-security.md)).
- Migrations applied via a controlled release step, never auto-applied by app boot in production.

## Deployment
- Single containerized app (`apps/api`), horizontally scalable (safe because there's no in-memory queue/scheduler state to coordinate across instances — a deliberate simplicity dividend of the "no queue" constraint, see [11-open-questions.md](11-open-questions.md)).
- Region/hosting decision itself deferred to the country decision — see [11-open-questions.md](11-open-questions.md).
