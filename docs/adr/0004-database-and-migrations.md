# ADR-0004: PostgreSQL 18 with Drizzle ORM and SQL migrations, no Docker locally

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Software Engineering lead (owner), Cybersecurity lead

## Context

PostgreSQL 18.4 is installed locally; Docker is not available. We need:

* typed queries;
* reviewable, versioned migrations;
* least-privilege roles per service;
* DB triggers for append-only tables (TL);
* advisory locks for single-writer jobs.

CI runs on GitHub Actions, where a Postgres service container *is* available. That is CI-side only and does not create a local Docker dependency.

## Decision

* **PostgreSQL 18**, three databases: `bc_cm`, `bc_tlog`, `bc_fiduciary`. Each has an owner role (for migrations) and an app role (DML only, and only where needed).
* **Drizzle ORM** (0.45.x) with the `node-postgres` (`pg`) driver for typed queries. **drizzle-kit** (0.31.x) generates SQL migration files, which are committed under `apps/*/drizzle/` and reviewed like code. Hand-written SQL migrations are allowed for triggers and grants.
* `npm run db:setup` (a Node script) connects with a superuser URL the developer supplies once (`PGADMIN_URL`, never committed). It creates the roles and databases idempotently.
* `npm run db:migrate` applies migrations per app.
* **Integration tests** use real PostgreSQL: a `*_test` database per app, truncated between test files. CI uses the `postgres:18` service container.
* All timestamps are `timestamptz`, stored in UTC. All binary values are `bytea`.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Prisma | Mature, great DX | Query-engine binary; migrations less SQL-transparent; heavier for triggers and roles |
| Kysely | Excellent type-safe SQL builder | No first-party migration generator; more boilerplate |
| TypeORM | Familiar to many | Decorator-heavy; weaker type safety; history of migration issues |
| SQLite / PGlite only | Zero setup | Diverges from production; no roles or advisory locks (PGlite remains an option for fast unit tests) |

## Consequences

* Drizzle is pre-1.0, so minor versions may break things. We pin exact versions and upgrade deliberately.
* Developers need the PostgreSQL superuser password once, to run `db:setup`. **We will ask the user how they want this handled** (supply a URL vs. run the SQL manually).
