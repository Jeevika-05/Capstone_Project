# ADR-0014: Testing, coverage and CI strategy

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Software Engineering lead (owner), all roles

## Context

The quality bar:

* unit, integration and end-to-end tests;
* ≥ 80 % coverage for `packages/crypto`, `packages/protocol` and `packages/fiduciary-sdk`;
* CI that runs lint, typecheck, test and build;
* every README command verified on Windows.

## Decision

| Layer | Tool | Scope |
|-------|------|-------|
| Unit | **Vitest 5** (`@vitest/coverage-v8`) | Every package and app; known-answer test vectors; negative tests |
| Property-based | **fast-check** | Merkle and SMT proofs on random trees; JCS round-trips; gate fault injection (fail-closed) |
| Integration | Vitest + Fastify `inject()` + real PostgreSQL (`*_test` DBs) | Per service: API contracts, authz, migrations |
| End-to-end | Vitest (`e2e/`), driving `wallet-core` against the running services | The 4 demo scenarios (brief §7) as one scripted test |
| UI e2e | Playwright (chromium) | Dashboard role views: login, live decisions, disclosure wizard |
| Red team | Vitest suites under `e2e/redteam/` | Test IDs from the threat model §5 |
| Cross-implementation | pytest (`research/crypto-crosscheck/`) | Python verifies the TS test vectors |
| Formal | TLC | Invariants (ADR-0013) |
| Benchmarks | `vitest bench` + autocannon | Crypto ops, TL append/proof, gate latency, HTTP throughput |

* **Coverage gates:** 80 % lines, branches and functions for `packages/crypto`, `packages/protocol` and `packages/fiduciary-sdk`, enforced via Vitest `thresholds`; CI fails below them. Other packages report coverage without a gate (target 60 %).
* **CI** (GitHub Actions, `ubuntu-latest` plus a `windows-latest` smoke job):
  1. `npm ci`;
  2. `lint` and `format:check`;
  3. `typecheck`;
  4. unit tests with coverage;
  5. integration tests with a `postgres:18` service;
  6. `build`;
  7. OpenAPI drift check;
  8. e2e (services started by script);
  9. upload the coverage report.

  The Windows job runs steps 1–4 and 6, so Windows path and line-ending bugs are caught. A separate weekly job runs `npm audit --audit-level=high` and CodeQL (free for public repos).
* **Badges:** the CI badge comes from GitHub Actions. The coverage badge comes either from a coverage summary committed to a `badges` branch (no paid service) or from Codecov's free tier **if the user approves an external service**.
* **Definition of Done** for every milestone:
  * all of the above green locally on Windows and in CI;
  * docs and READMEs updated;
  * CHANGELOG entry;
  * demo script for the milestone works.

## Consequences

* The e2e and integration jobs need PostgreSQL. Local runs reuse the developer's PG 18 instance with dedicated test databases.
* Playwright needs a one-time browser download (we will ask first).
