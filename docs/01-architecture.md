# Architecture — Modular Monolith

## Why a modular monolith

- One deployable unit → simple ops, no service mesh, no distributed tracing tax, no network-partition failure modes between "services" that are really just one product.
- Microservices solve organizational scaling problems (many teams, independent deploys). We have neither yet. Splitting now would be premature and would directly conflict with "no queue/scheduling systems," since cross-service consistency almost always wants a queue.
- A modular monolith gets us the *internal* benefits of microservices — clear boundaries, independent testability, the option to extract a service later — without the operational cost.

If a specific tenant or workload later genuinely needs to scale independently (e.g. notification fan-out for a very large clinic group), that module can be extracted later because the boundary was already clean. We are not designing for that now.

## High-level layering (per module)

Every feature module follows the same internal layering, enforced by convention and lint rules:

```
module/
  presentation/        # Controllers (REST), DTOs, request validation
  application/          # Use-case services — orchestration, no direct ORM calls
  domain/                # Entities, value objects, domain rules, invariants
  infrastructure/        # Repositories (Prisma), external clients (WhatsApp, email)
  module.ts               # NestJS @Module wiring
```

Rules:

- **Controllers never touch the ORM directly.** They call application services.
- **Domain layer has zero framework/ORM imports.** It's plain TypeScript. This is what keeps business rules testable and keeps the domain model honest as the ORM/infra changes.
- **Cross-module calls go through a module's public service interface only**, exported via its `Module`'s `exports`. Never reach into another module's repository or infrastructure layer.
- **Shared kernel** (`libs/shared`) holds only things every module legitimately needs: the tenant context, base exceptions, the audit-log interface, common value objects (e.g. `PhoneNumber`, `Money`). It must stay small — it is the thing most likely to become a dumping ground if not policed.

## Module boundaries (see [07-modules.md](07-modules.md) for the full inventory)

```
┌─────────────────────────────────────────────────────────┐
│                        API Gateway Layer                  │
│         (NestJS HTTP layer, global guards/pipes)           │
└─────────────────────────────────────────────────────────┘
        │            │             │            │
   ┌────▼───┐   ┌────▼────┐  ┌─────▼─────┐ ┌────▼─────┐
   │  IAM   │   │ Tenant  │  │  Clinical  │ │ Notify   │
   │(auth,  │   │(tenant, │  │ (doctors,  │ │(whatsapp,│
   │ users, │   │ config, │  │ patients,  │ │ email)   │
   │ RBAC)  │   │ billing │  │ MRs,       │ │          │
   │        │   │ plan)   │  │ visits)    │ │          │
   └────┬───┘   └────┬────┘  └─────┬─────┘ └────┬─────┘
        │            │             │            │
        └────────────┴─────────────┴────────────┘
                       │
              ┌────────▼────────┐
              │  Shared Kernel   │
              │ (tenant context, │
              │  audit, common   │
              │  value objects)  │
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │   Persistence    │
              │ (Postgres/Prisma)│
              └─────────────────┘
```

Dependency direction is strictly downward. `Clinical` may depend on `Tenant` and `IAM` and `Shared Kernel`. `IAM` must never depend on `Clinical`. This is enforced with `nx`/module-boundary lint rules (see [09-tech-stack.md](09-tech-stack.md)) so a careless import doesn't quietly create a cycle.

## Request lifecycle

1. HTTP request hits a global `TenantResolutionMiddleware` — resolves tenant from subdomain/header/JWT claim (see [02-multi-tenancy.md](02-multi-tenancy.md)) and attaches it to an async-local-storage-backed request context.
2. Global `AuthGuard` validates JWT, loads the acting user + role.
3. Global `TenantScopeGuard` confirms the acting user belongs to the resolved tenant (or is a platform-level super-admin).
4. Controller → application service → domain logic → repository (Prisma, automatically tenant-scoped — see [02-multi-tenancy.md](02-multi-tenancy.md)).
5. Any side effects (audit log entry, notification trigger) are emitted as **synchronous in-process domain events** via NestJS `EventEmitter2`, handled inline within the same request. No background processing.

## Why not microservices, why not serverless functions

Explicitly ruled out for v1:

- **Microservices** — needs a message bus or queue for reliable cross-service communication, which conflicts with the "no queue" constraint, and multiplies ops burden for a team not yet at the scale that justifies it.
- **Serverless/functions-per-endpoint** — fights against the "clean, cohesive, industry-grade" goal; cold starts and fragmented deployment make compliance auditing (see [05-compliance-security.md](05-compliance-security.md)) harder, not easier.

Both remain *available* later because module boundaries are already clean — extraction, if ever needed, is a lift-and-shift of a module's application/domain/infrastructure layers behind a new network boundary, not a rewrite.
