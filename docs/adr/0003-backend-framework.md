# ADR-0003: Fastify 5 + zod 4 for all backend services

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Software Engineering lead (owner), Cybersecurity lead

## Context

There are three HTTP services (cm-server, transparency-log, demo-fiduciary), and the fiduciary SDK must ship an embeddable route plugin. Requirements:

* input validation on every API;
* generated OpenAPI documentation;
* security middleware (headers, CORS, rate limits);
* structured logging with redaction;
* strong TypeScript inference;
* small enough for students to understand fully.

## Decision

* **Fastify 5** (5.12.x) for every service, plus official plugins: `@fastify/helmet`, `@fastify/cors`, `@fastify/rate-limit`, `@fastify/swagger` with `@fastify/swagger-ui`, and `@fastify/cookie`.
* **zod 4** schemas from `packages/protocol` are the single source of truth. They are wired in through `fastify-type-provider-zod` (7.x, peer `zod >=4.1.5`), which gives:
  * request and response validation;
  * inferred handler types;
  * OpenAPI 3.1 generation.
* **pino** (Fastify's built-in logger) with a shared redaction config in `packages/server-common`.
* **Environment configuration** is parsed by a zod schema at startup. The process refuses to start on invalid or missing config (fail fast). Secrets are only ever *paths* to key files.
* Every service uses one `buildApp(config)` factory, so integration tests run in-process via `app.inject()`, with no network ports.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| NestJS | Structure, DI, decorators, large ecosystem | Heavier; decorator/reflection magic hides the security-relevant flow; zod integration is less native; steeper learning curve |
| Express 5 | Ubiquitous | No built-in schema validation or serialisation; security plugins are third-party and of mixed quality |
| Hono | Very light, edge-ready | Smaller plugin ecosystem for rate limiting and swagger on Node |
| tRPC | End-to-end types | Not a public HTTP API; third parties (fiduciaries) need OpenAPI/REST |

## Consequences

* One consistent bootstrap (`server-common`) for all services, which reduces security misconfiguration risk.
* The OpenAPI spec is generated, never hand-written. CI exports it to `docs/api/` and fails if it differs from the committed copy.
* zod 4's API differs from zod 3. The team must use zod 4 docs.
