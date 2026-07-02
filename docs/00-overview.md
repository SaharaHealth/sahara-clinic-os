# Sahara Clinic OS — Overview

## What this is

A ground-up rebuild of Sahara as a **multi-tenant clinic management system**. Each tenant is a single clinic. A clinic has doctors (any specialty — dentists, GPs, etc.), patients with medical records (MRs), and the ability to log patient visits.

This rebuild exists because the current architecture has accumulated complexity (queueing, scheduling systems, ad-hoc structure) that makes it hard to reason about and hard to extend per-tenant without forking. The new system is designed from day one to be:

- **Clean and modular** — a NestJS modular monolith, not a tangle of services.
- **No queue, no scheduler.** All work happens synchronously in the request/response lifecycle or via in-process events. See [06-notifications.md](06-notifications.md) for how this constrains notification delivery, and [11-open-questions.md](11-open-questions.md) for the tradeoffs this creates.
- **One codebase, many tenants.** No forking a repo per clinic. Tenant-specific needs are handled through configuration, extension points, and a plugin-style customization layer — never a code fork. See [04-tenant-customization.md](04-tenant-customization.md).
- **Compliance-ready, not compliance-retrofitted.** We don't yet know which country we're launching in (see [11-open-questions.md](11-open-questions.md)), so the compliance layer is built as a pluggable "compliance profile" from the start rather than hardcoding one jurisdiction's rules. When the target country is decided, we implement that profile against an already-compliance-aware core (audit logging, consent tracking, data residency hooks, RBAC) rather than bolting compliance on afterward.

## Core domain, in one paragraph

A **Tenant** is a clinic. A clinic has **Staff** (doctors, front-desk, admins), where doctors have a **Specialty** and working hours. A clinic has **Patients**, each with a **Medical Record (MR)** that persists across visits. A **Visit** is both the appointment and the encounter — the same record moves from `scheduled` through `completed`, capturing vitals, notes, diagnoses, prescriptions, and attachments along the way, with follow-ups bookable in the same motion as completing a visit. **Notifications** (WhatsApp + email) go out to patients, doctors, and admins around key events and as time-based reminders (visit upcoming, license expiring, etc.), all sent synchronously with no in-app scheduler. Patients can optionally log into a **view-only portal** to see their own history and self-book into a doctor's free slots.

## Design principles

1. **Boring, explicit, and typed.** Prefer explicit code over clever abstraction. TypeScript strict mode everywhere.
2. **Modular monolith, not microservices.** One deployable unit, hard internal module boundaries enforced by NestJS module encapsulation and lint rules, not network calls. See [01-architecture.md](01-architecture.md).
3. **Tenant isolation is a first-class concern**, not an afterthought bolted onto queries. See [02-multi-tenancy.md](02-multi-tenancy.md).
4. **Extend, don't fork.** Tenant-specific requirements are met through the extension model in [04-tenant-customization.md](04-tenant-customization.md).
5. **Audit everything that touches PHI.** Every read/write of patient data is attributable to an actor, a tenant, and a timestamp. See [05-compliance-security.md](05-compliance-security.md).
6. **No hidden async.** No BullMQ, no cron, no background workers in v1. Every side effect either happens inline or is explicitly deferred to a documented follow-up mechanism (outbox + manual/triggered flush). See [06-notifications.md](06-notifications.md).

## Document index

| Doc | Contents |
|---|---|
| [01-architecture.md](01-architecture.md) | Modular monolith structure, module boundaries, layering |
| [02-multi-tenancy.md](02-multi-tenancy.md) | Tenant model, isolation strategy, request-scoped tenant context |
| [03-database-schema.md](03-database-schema.md) | Full baseline schema: tenants, staff, doctors, patients, MRs, visits |
| [04-tenant-customization.md](04-tenant-customization.md) | Baseline product + per-tenant extension mechanism |
| [05-compliance-security.md](05-compliance-security.md) | RBAC, audit logging, encryption, consent, pluggable compliance profiles |
| [06-notifications.md](06-notifications.md) | WhatsApp + email notifications without a queue/scheduler |
| [07-modules.md](07-modules.md) | NestJS module inventory and responsibilities |
| [08-api-design.md](08-api-design.md) | API conventions, versioning, error format |
| [09-tech-stack.md](09-tech-stack.md) | Concrete technology choices and rationale |
| [10-roadmap.md](10-roadmap.md) | Phased delivery plan |
| [11-open-questions.md](11-open-questions.md) | Decisions we're explicitly deferring, and what they'll affect |
| [12-scheduling-and-follow-ups.md](12-scheduling-and-follow-ups.md) | Unified visit/appointment model, double-booking prevention, follow-up-at-completion flow |
| [13-reminder-notifications.md](13-reminder-notifications.md) | Generic reminder engine, the one external scheduler-tick exception |
| [14-patient-portal.md](14-patient-portal.md) | View-only patient portal, OTP login, self-service appointment booking |
