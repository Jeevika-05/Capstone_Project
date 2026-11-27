# Architecture Decision Records

We record significant decisions as lightweight ADRs ([ADR-0001](0001-record-architecture-decisions.md)).

**Status workflow:** `Proposed` → `Accepted` → (`Superseded by ADR-NNNN` | `Deprecated`). Every ADR below is **Proposed** until Phase A is approved.

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Proposed |
| [0002](0002-monorepo-and-typescript-toolchain.md) | npm-workspaces monorepo, TypeScript 6.0 toolchain | Proposed |
| [0003](0003-backend-framework.md) | Fastify 5 + zod 4 for all backend services | Proposed |
| [0004](0004-database-and-migrations.md) | PostgreSQL 18 + Drizzle ORM, no Docker locally | Proposed |
| [0005](0005-crypto-libraries-and-suite.md) | noble/scure libraries and the BC1 algorithm suite | Proposed |
| [0006](0006-pseudonym-derivation.md) | Per-fiduciary pseudonyms via HKDF from a BIP-39 seed | Proposed |
| [0007](0007-revocation-design.md) | Revocation: unlinkable handles, sparse Merkle tree, epoch roots, full-mirror sync, fail-closed | Proposed |
| [0008](0008-transparency-log.md) | In-house RFC 6962-style transparency log on PostgreSQL | Proposed |
| [0009](0009-threshold-dispute-disclosure.md) | 2-of-2 threshold ElGamal escrow with DLEQ over ristretto255 | Proposed |
| [0010](0010-canonical-encoding-and-domain-separation.md) | JCS (RFC 8785) canonical JSON + domain-separated signatures | Proposed |
| [0011](0011-frontend-stack.md) | React + Vite dashboard; Expo wallet with shared `wallet-core` | Proposed |
| [0012](0012-anonymous-credentials-stretch.md) | Anonymous credentials (BBS / VOPRF) deferred to a stretch goal | Proposed |
| [0013](0013-research-and-formal-tooling.md) | Python 3.14 research stack; TLA+ via `tla2tools.jar` | Proposed |
| [0014](0014-testing-and-quality-strategy.md) | Testing, coverage and CI strategy | Proposed |
| [0015](0015-licence.md) | Project licence | **Awaiting decision by the team** |

Use the template [`template.md`](template.md) for new ADRs.
