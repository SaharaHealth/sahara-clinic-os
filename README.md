# Sahara Clinic OS

Ground-up rebuild of Sahara: a multi-tenant clinic management system (one tenant = one clinic) on a NestJS modular monolith, built for industry-grade compliance from day one.

This repository currently contains **planning only** — no application code yet. Start at [docs/00-overview.md](docs/00-overview.md).

## Docs

1. [Overview](docs/00-overview.md) — vision, principles, doc index
2. [Architecture](docs/01-architecture.md) — modular monolith structure
3. [Multi-tenancy](docs/02-multi-tenancy.md) — tenant isolation strategy
4. [Database schema](docs/03-database-schema.md) — full baseline schema
5. [Tenant customization](docs/04-tenant-customization.md) — one codebase, many clinics
6. [Compliance & security](docs/05-compliance-security.md) — RBAC, audit, consent, pluggable compliance profiles
7. [Notifications](docs/06-notifications.md) — WhatsApp + email without a queue/scheduler
8. [Modules](docs/07-modules.md) — NestJS module inventory
9. [API design](docs/08-api-design.md) — REST conventions
10. [Tech stack](docs/09-tech-stack.md) — concrete technology choices
11. [Roadmap](docs/10-roadmap.md) — phased delivery plan
12. [Open questions](docs/11-open-questions.md) — decisions still pending, and what they block

## Start here if you're new

Read the overview, then the architecture and multi-tenancy docs together — those two decisions (modular monolith, RLS-backed tenant isolation) shape everything else. The schema doc is the reference to come back to once you're implementing.
