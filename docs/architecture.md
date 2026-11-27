# BlindConsent — Architecture

| | |
|---|---|
| **Status** | Draft for approval (Phase A) |
| **Last updated** | 2026-11-27 |
| **Related** | [protocol-spec.md](protocol-spec.md) · [threat-model.md](threat-model.md) · [milestones.md](milestones.md) · [ADRs](adr/README.md) |

---

## 1. Overview

BlindConsent is a privacy-preserving, verifiable consent manager for India's DPDP Act 2023 and DPDP Rules 2025. It has three design goals: the CM is **blind**, withdrawal is **enforced** within a bounded time, and the system is **accountable**. Users hold their keys in a mobile wallet. The Consent Manager (CM) is reduced to:

* a blind storage and relay service;
* a revocation registry operator;
* one of two key holders for dispute disclosure.

Fiduciaries enforce consent through an SDK that fails closed.

Design principles:

1. **Keep the operator out of the loop.** Consent negotiation happens directly between wallet and fiduciary. The CM sees only ciphertexts, commitments and random handles.
2. **Anything one party says, it must sign. Anything another party relies on, it must be able to verify.** Records, roots, tree heads, receipts and disclosure shares are all signed and/or logged.
3. **Fail closed.** If the SDK is uncertain, the decision is `DENY`.
4. **Compose audited primitives, don't invent them** ([ADR-0005](adr/0005-crypto-libraries-and-suite.md)).
5. **Local-first developer experience.** Everything runs on Windows 11 with Node, PostgreSQL, Python and Java. Docker is not required.

---

## 2. System context

```mermaid
flowchart LR
    U(["Data Principal<br/>(user)"])
    subgraph BC["BlindConsent system"]
        W["BlindConsent Wallet<br/>(mobile app)"]
        CM["Consent Manager<br/>API + Revocation Registry"]
        TL["Transparency Log"]
        D["Web Dashboard<br/>(Fiduciary · CM · Board views)"]
    end
    F["Data Fiduciary backend<br/>+ Fiduciary SDK"]
    DPB(["Data Protection Board<br/>officer"])
    OPS(["CM operator"])
    FA(["Fiduciary admin"])
    MON(["Public / monitors"])

    U --> W
    W <-->|"consent request · record · anchor proof<br/>(direct, CM not involved)"| F
    W -- "ciphertexts, commitments,<br/>revocation secrets" --> CM
    CM -- "anchors, revocation roots,<br/>directory, disclosure events" --> TL
    F -- "pull roots + deltas,<br/>STHs" --> CM
    F -- "STHs, consistency proofs" --> TL
    FA --> D
    OPS --> D
    DPB --> D
    D --> CM
    D --> F
    D --> TL
    MON -- "audit" --> TL
```

---

## 3. Containers

```mermaid
flowchart TB
    subgraph Phone["User's phone (Expo Go)"]
        WA["apps/wallet<br/>Expo · React Native · TS"]
        WC["packages/wallet-core<br/>keys · artefacts · clients · evidence"]
        SS[("expo-secure-store<br/>seed")]
        WA --> WC --> SS
    end

    subgraph CMHost["CM operator"]
        CMS["apps/cm-server<br/>Fastify · zod · OpenAPI<br/>:4000"]
        RR["revocation registry module<br/>(separate key + schema)"]
        CMDB[("PostgreSQL bc_cm<br/>accounts · vault · escrow · anchors ·<br/>registry · disclosures · complaints · admin")]
        CMS --- RR
        CMS --> CMDB
    end

    subgraph TLHost["Log operator (separate trust domain)"]
        TLS["apps/transparency-log<br/>Fastify · RFC 6962<br/>:4100"]
        TLDB[("PostgreSQL bc_tlog<br/>leaves · tree nodes · STHs")]
        TLS --> TLDB
    end

    subgraph FHost["Fiduciary (multi-tenant demo)"]
        DF["apps/demo-fiduciary<br/>Fastify · 3 synthetic companies<br/>:4200"]
        SDK["packages/fiduciary-sdk<br/>gate · SMT mirror · TL verifier"]
        FDB[("PostgreSQL bc_fiduciary<br/>records · SMT mirror · decision log ·<br/>synthetic customer data")]
        DF --> SDK --> FDB
    end

    subgraph Browser["Browser"]
        DASH["apps/dashboard<br/>React · Vite · TS · :5173<br/>Fiduciary | CM operator | Board views"]
        BK[["Board key file<br/>(decrypted in-browser only)"]]
        DASH --- BK
    end

    WC -- HTTPS JSON --> CMS
    WC -- HTTPS JSON --> DF
    WC -- HTTPS JSON --> TLS
    CMS -- signed append --> TLS
    SDK -- poll roots/deltas --> CMS
    SDK -- STH/consistency --> TLS
    DASH -- "session cookie (operator/board)" --> CMS
    DASH -- "session cookie (fiduciary admin)" --> DF
    DASH -- public reads --> TLS
```

Shared packages, used by the apps above:

| Package | Responsibility | Consumers |
|---------|----------------|-----------|
| `packages/protocol` | zod schemas and TS types for every BC1 object (spec §6); version constants; error codes; OpenAPI component schemas | all |
| `packages/crypto` | Composition of noble primitives (spec §3–§9): key derivation, JCS signing, commitments, `TEnc`/DLEQ/PoP, RFC 6962 Merkle verification, SMT; plus test vectors | all |
| `packages/fiduciary-sdk` | `gate.check`, sync engine, SMT mirror, STH store, record verification, Fastify plugin exposing the `/bc/v1` fiduciary endpoints, storage adapters (memory, PostgreSQL) | demo-fiduciary |
| `packages/wallet-core` | Platform-neutral wallet logic (onboarding, consent, withdraw, vault, inbox, evidence) behind a `KeyStore` / `Http` interface | wallet, e2e tests, seed/demo scripts |
| `packages/server-common` | Fastify bootstrap: config (zod-validated env), pino logger with redaction, helmet, CORS allow-list, rate limit, error mapper, session auth, health/readiness endpoints | cm-server, transparency-log, demo-fiduciary |

`wallet-core` and `server-common` are internal libraries, not new products. `wallet-core` lets the complete end-to-end demo run headless in CI without a phone.

---

## 4. Components in detail

### 4.1 `apps/cm-server` (Consent Manager API, port 4000)

| Module | Endpoints (prefix `/v1`) | Notes |
|--------|--------------------------|-------|
| accounts / auth | `POST /accounts`, `POST /auth/challenge`, `POST /auth/session` | Ed25519 challenge–response; no PII |
| vault | `GET/PUT /vault` | Single padded ciphertext, optimistic concurrency, last 5 versions |
| anchors | `POST /anchors`, `GET /escrow/{commitment}` | Batched per epoch, shuffled, appended to the TL |
| directory | `GET /directory`, admin CRUD | Signed snapshot; every entry is TL-logged |
| registry | `POST /registry/revocations` (anonymous), `GET /registry/roots/latest`, `GET /registry/roots/{epoch}`, `GET /registry/delta`, `GET /registry/proof/{handle}` | `/proof/{handle}` is for **wallets** (their own handle). The SDK uses `/delta` only (spec §8.5). Wallets call it over the anonymous connection |
| complaints | `POST /complaints` (wallet), `GET /complaints` (board role) | Ciphertext only |
| disclosures | `POST /disclosures` (board-signed), `GET /disclosures/{id}`, `POST /admin/disclosures/{id}/approve` · `/reject` (operator) | Logged before release |
| admin / metrics | `GET /admin/overview`, `GET /admin/inspect/account/{id}` | Drives the "What the CM sees" panel |
| ops | `GET /healthz`, `GET /readyz`, `GET /docs` (Swagger UI), `GET /openapi.json` | |

Background jobs (in-process; `setInterval` with leader lock via PostgreSQL advisory lock):

* **epoch closer** (every Δ): flush the anchor batch to the TL, close the registry epoch, sign the root, and append it to the TL;
* **session/challenge GC**.

### 4.2 `apps/transparency-log` (port 4100)

* Append-only `leaves(index, leaf_hash, leaf_bytes, type, integrated_at)`.
* A `tree_nodes` cache holds complete subtrees, giving O(log n) proofs.
* `sths(tree_size, root_hash, timestamp, signature)`.
* The sequencer runs single-writer, guarded by an advisory lock.
* PostgreSQL privileges: the app role has `INSERT`/`SELECT` only on `leaves`. A trigger rejects `UPDATE`/`DELETE`, as defence in depth.
* The tampered-log demo works by having a superuser edit the database directly. Clients then detect the edit (inclusion or consistency failure).
* A monitor CLI (`npm run tl:monitor`) and the Board view both verify consistency between successive STHs.

### 4.3 `apps/demo-fiduciary` (port 4200)

* Hosts three synthetic tenants (`shopkart`, `healthplus`, `quickloan`), each with its own Ed25519 key, notice and purposes. Routes are `/f/{fid}/bc/v1/*`, served by the SDK plugin.
* A **processing simulator**: `POST /f/{fid}/admin/v1/jobs/run` runs a "marketing campaign" over all customers. Every per-customer action goes through `gate.check`. Decisions stream to the dashboard over Server-Sent Events.
* **Rogue mode** (demo-only, per tenant, off by default, logged loudly): bypasses the gate and sends signed marketing messages to the user's inbox, providing the evidence for demo step 3.
* The **`onRevoked` hook** erases the synthetic customer profile (DPDP Act §8(7)) but keeps the consent record, which serves as the burden-of-proof evidence.

### 4.4 `apps/dashboard` (port 5173)

One React/Vite SPA. The role is chosen at login, and routes are guarded by role.

| View | Backend | Key screens |
|------|---------|-------------|
| **Fiduciary** | demo-fiduciary admin API | Consent request QR code; consents table (pseudonym, purposes, status); live gate decision stream (ALLOW/DENY + reason); registry freshness gauge (root age vs S); "Run campaign" button; rogue-mode toggle (demo) |
| **CM operator** | cm-server admin API | Overview metrics (accounts, anchors per epoch, revocations, root epoch, TL size); **"What the CM sees"** inspector showing the raw rows for an account (ciphertexts, commitments, handles — no fiduciary names); disclosure approval queue; directory management |
| **Board** | cm-server (board role) + TL + local key | Complaint inbox; evidence-bundle import and verification report; disclosure request wizard; share combination and decryption **in the browser**; TL monitor (STH consistency, disclosure event feed) |

### 4.5 `apps/wallet` (Expo, React Native)

* **Screens:** onboarding (create or restore mnemonic), Connect (QR scan / directory list), Consent review (granular purposes), My consents (per fiduciary, status, receipts), Withdraw, Inbox, Evidence export (share sheet), Settings (server URLs, rotation, alerts).
* **Storage:** the seed lives in `expo-secure-store`. Records live in local encrypted storage and are mirrored to the CM vault.
* **Runtime:** `crypto.getRandomValues` is polyfilled from `expo-crypto`. noble needs only `BigInt` and `TextEncoder`, both of which Hermes supports, so no WASM is required ([ADR-0011](adr/0011-frontend-stack.md)).

---

## 5. Key flows (sequence diagrams)

### 5.1 Give consent

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Wallet
    participant F as Fiduciary (SDK)
    participant CM as CM server
    participant TL as Transparency Log

    Note over W,CM: Wallet already holds the full directory snapshot (no per-fiduciary lookup)
    F-->>W: QR / deep link {fid, requestUrl}
    W->>F: GET consent-request
    F-->>W: signed ConsentRequest (nonce, purposes, notice hash)
    W->>W: verify F sig via directory · check expiry
    W->>U: show notice + granular purposes
    U->>W: approve (subset of optional purposes)
    W->>W: consentId←rand · psk(fid,n) · rsec · handle<br/>build + sign ConsentArtefact
    W->>F: POST /consents {artefact, principalSig}
    F->>F: verify sigs, nonce unused, subset rules
    F-->>W: fiduciarySig (status PENDING_ANCHOR)
    W->>W: c = commit(salt, record) · escrowCt = TEnc(PK_T, record, k)
    W->>CM: POST /anchors {c, escrowCt, escrowHash} (padded)
    Note right of CM: CM sees only c + ciphertext,<br/>never fid or pseudonym
    CM->>TL: append consent-anchor batch (end of epoch)
    TL-->>CM: index + inclusion proof + Signed STH
    CM-->>W: {leafIndex, proof, sth}
    W->>F: POST /consents/{id}/anchor {salt, k, escrowCt, proof, sth}
    F->>TL: GET consistency(prevSTH → sth)
    F->>F: recompute c · re-encrypt with k · verify inclusion
    F-->>W: signed AnchorAck · status ACTIVE
    W->>CM: PUT /vault (encrypted, padded snapshot)
```

### 5.2 Withdraw consent

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Wallet
    participant RR as Revocation Registry (CM)
    participant TL as Transparency Log
    participant F as Fiduciary (SDK)

    U->>W: Withdraw consent at F
    W->>W: random delay 0–2 s · fresh unauthenticated connection
    W->>RR: POST /registry/revocations {secret = rsec}
    RR->>RR: handle = H(secret) · queue for epoch e+1
    RR-->>W: signed RevocationReceipt {handle, receivedAt, promisedEpoch}
    W-)F: POST /consents/{id}/withdraw (signed notice, best-effort fast path)
    Note over RR: epoch close (every Δ)
    RR->>RR: insert handles into SMT · sign RevocationRoot(e+1)
    RR->>TL: append revocation-root
    TL-->>RR: inclusion proof + STH
    W->>RR: GET /registry/proof/{handle}
    RR-->>W: SMT membership proof + root + TL proof
    W->>W: verify · store as withdrawal evidence<br/>(alert if missing at promisedEpoch)
    loop every s seconds
        F->>RR: GET /registry/roots/latest · GET /registry/delta?fromEpoch
        F->>F: apply delta to local SMT mirror · recompute root == signed root
        F->>TL: verify root inclusion + STH consistency
    end
```

### 5.3 Process (fiduciary gate)

```mermaid
sequenceDiagram
    autonumber
    participant J as Fiduciary job (e.g. marketing campaign)
    participant G as SDK gate
    participant S as SDK state (records · SMT mirror · STH)
    participant L as Decision log
    participant D as Dashboard (Fiduciary view)

    J->>G: check({consentId, purposeId, dataCategories})
    G->>S: load record · latest verified root
    alt root older than S (registry unreachable / stalled)
        G-->>J: DENY_STALE_ROOT (fail-closed)
    else handle ∈ revoked set
        G-->>J: DENY_REVOKED
    else expired / purpose / category mismatch / not anchored
        G-->>J: DENY_EXPIRED · DENY_PURPOSE · DENY_CATEGORY · DENY_NOT_ANCHORED
    else all checks pass
        G-->>J: ALLOW
    end
    G->>L: append {decision, reason, rootEpoch, prevHash}
    L-->>D: SSE stream (live)
    Note over G: any exception ⇒ DENY_INTERNAL, never ALLOW
```

### 5.4 Rogue processing, evidence and dispute

```mermaid
sequenceDiagram
    autonumber
    participant RF as Rogue Fiduciary (gate bypassed)
    participant W as Wallet
    participant CM as CM server
    participant TL as Transparency Log
    participant B as Board view (browser, holds x_B)
    actor OP as CM operator

    Note over RF: consent already withdrawn and revoked at epoch e
    W->>TL: GET latest STH
    W->>RF: GET /inbox?challenge=H(sth.root‖rand) (pseudonym-signed)
    RF-->>W: signed FiduciaryMessage {kind: marketing, freshness: challenge}
    W->>W: message lower-bounded by STH time > root(e).issuedAt + S + ε<br/>⇒ suspected violation
    W->>W: build EvidenceBundle (record, anchor proof, rsec, receipt,<br/>SMT proof, root log proof, message) · sign with pseudonym
    W->>CM: POST /anchors (evidence-anchor of H(bundle))
    CM->>TL: append evidence-anchor
    W->>CM: POST /complaints {TEnc(PK_BC, bundle)} (CM cannot read)
    B->>CM: GET /complaints
    B->>B: decrypt complaint · verify bundle → report (all checks green/red)
    B->>CM: POST /disclosures signed DisclosureRequest {caseId, c}
    B->>B: try decrypt with x_B alone ⇒ "1 of 2 shares — cannot decrypt"
    OP->>CM: approve disclosure (CM view)
    CM->>TL: append disclosure-event (log BEFORE release)
    CM-->>B: share_C + DLEQ proof
    B->>CM: GET /escrow/{c}
    B->>B: share_B = x_B·E · verify both DLEQ · combine · decrypt
    B->>B: check commitment c & escrowHash vs TL leaf · display authoritative record
    W->>TL: (monitor) sees disclosure-event for own c ⇒ notify user
```

### 5.5 Tamper and replay detection (demo step 4)

```mermaid
sequenceDiagram
    autonumber
    participant ATK as Attacker / DB superuser
    participant TLDB as bc_tlog DB
    participant TL as TL server
    participant M as Monitor (Board view / SDK)
    participant F as Fiduciary SDK

    ATK->>TLDB: UPDATE leaves SET leaf_bytes=… WHERE index=k (bypasses app)
    M->>TL: GET STH + consistency(prev → now)
    TL-->>M: proof computed from tampered data
    M->>M: consistency check FAILS ⇒ FORK/TAMPER ALARM
    F->>F: same failure ⇒ stops accepting new roots ⇒ DENY_STALE_ROOT after S

    ATK->>F: replay old withdrawn ConsentRecord (POST /consents)
    F->>F: nonce already used / handle ∈ revoked set ⇒ reject
    ATK->>F: feed old (pre-revocation) Signed RevocationRoot
    F->>F: epoch ≤ local epoch or issuedAt older than S ⇒ reject
```

---

## 6. Data model (summary)

There are three PostgreSQL databases on the local server. Each has its own least-privilege role. Migrations are managed per app with drizzle-kit ([ADR-0004](adr/0004-database-and-migrations.md)).

**`bc_cm`** (cm-server)

| Table | Key columns | Contains fiduciary identity? |
|-------|-------------|-------------------------------|
| `accounts` | `account_id`, `auth_pk`, `created_at` | No |
| `sessions`, `auth_challenges` | hashed token, expiry | No |
| `vault_versions` | `account_id`, `version`, `ciphertext` (padded), `updated_at` | No (AEAD) |
| `anchors` | `commitment`, `escrow_hash`, `escrow_ct`, `batch_epoch`, `leaf_index`, `kind` | No (the escrow is threshold-encrypted). **No `account_id` column:** submissions are rate-limited per account but not stored against the account |
| `registry_handles` | `handle`, `epoch` | No |
| `registry_roots` | `epoch`, `root`, `signed_root`, `leaf_index` | No |
| `directory_entries` | `fid`, signed entry, `leaf_index` | **Yes, but public by design**: the directory lists all registered fiduciaries and links them to no user |
| `complaints` | `id`, `ciphertext`, `created_at` | No (encrypted to the Board) |
| `disclosures` | `id`, `signed_request`, `status`, `share`, `event_leaf_index` | Only after decryption, which happens in the Board's browser |
| `admin_users` | `username`, `scrypt_hash`, `role` | — |

The blindness red-team test (M8) dumps `bc_cm` and the cm-server logs and asserts that no fid, pseudonym, purpose string or notice hash of any consent appears. Directory rows are excluded from this check.

**`bc_tlog`**: `leaves`, `tree_nodes`, `sths`, `submitters`.

**`bc_fiduciary`**:

* SDK tables: `bc_records`, `bc_requests` (nonces), `bc_smt_handles`, `bc_roots`, `bc_sths`, `bc_decisions`;
* demo app tables: `customers` (synthetic), `inbox_messages`, `tenants`, `admin_users`.

---

## 7. Deployment and local development

| Component | Local port | Database / storage | Keys (env → file) |
|-----------|-----------|--------------------|-------------------|
| cm-server | 4000 | `bc_cm` | `CM_SIGN_KEY_FILE`, `RR_SIGN_KEY_FILE`, `CM_ESCROW_SHARE_FILE` |
| transparency-log | 4100 | `bc_tlog` | `TL_SIGN_KEY_FILE` |
| demo-fiduciary | 4200 | `bc_fiduciary` | `FIDUCIARY_KEYS_DIR` |
| dashboard | 5173 (Vite) | — | Board key file uploaded at runtime |
| wallet | 8081 (Metro) / Expo Go | device | seed in secure store |

* `npm run keys:generate` writes development keys into `.secrets/`, which is git-ignored. Production deployments mount the key files from a secret store.
* `npm run db:setup` creates the three databases and their roles. It uses the `PGADMIN_URL` connection string that the developer provides, and it needs PostgreSQL superuser credentials **once**.
* `npm run dev` starts all services concurrently.
* The phone must reach the laptop over the LAN. `PUBLIC_HOST` is set to the laptop's LAN IP. The demo uses HTTP on the LAN. Message integrity still holds because every BC1 message is signed, but production MUST use TLS ([threat-model.md](threat-model.md)).
* An optional `deploy/docker-compose.yml` is provided for deployment only. No local workflow depends on it.

### 7.1 Cross-cutting concerns

| Concern | Decision |
|---------|----------|
| Validation | zod schemas from `packages/protocol` on every request body, query and parameter, and every env var |
| API docs | OpenAPI 3.1, generated from the zod schemas (`@fastify/swagger` + `fastify-type-provider-zod`); exported to `docs/api/*.json` by CI |
| Logging | pino JSON. Redaction of `authorization`, `cookie` and all request bodies. **cm-server does not log client IPs** (`LOG_CLIENT_IP=false`); rate limiting uses IPs in memory only |
| Security headers | `@fastify/helmet` (strict CSP for the dashboard, HSTS when TLS is on) |
| CORS | Explicit allow-list from `CORS_ORIGINS`; credentials only for dashboard origins |
| Rate limits | `@fastify/rate-limit`, per route class (auth, anchors, revocations, reads) |
| Sessions (dashboard) | `httpOnly`, `Secure` (when TLS is on), `SameSite=Strict` cookie; scrypt password hashing; CSRF protection through a custom-header requirement |
| Errors | RFC 9457 problem+json; no stack traces outside `NODE_ENV=development` |
| Time | Every server uses UTC; the SDK uses a monotonic clock for staleness, guarded by wall-clock skew checks |

---

## 8. Regulatory alignment (DPDP)

> The section numbers below refer to the Digital Personal Data Protection Act, 2023.
> The Rules references are descriptive. **Before the final report, the team MUST check
> the exact rule and schedule numbering against the notified Gazette text of the DPDP
> Rules, 2025.** This is not legal advice.

| Requirement | Source | How BlindConsent addresses it |
|-------------|--------|-------------------------------|
| Notice before or with the consent request: personal data, purpose, how to withdraw, how to complain; available in English or an Eighth-Schedule language | Act §5; Rules (notice) | `ConsentRequest.notice` (URI, hash, version, `lang`) with itemised purposes and categories; the wallet shows the notice before approval, and the hash binds the exact text |
| Consent must be free, specific, informed, unconditional, unambiguous, and limited to the necessary data | Act §6(1) | Granular purposes (`required` vs optional); the subset rules are enforced by the SDK |
| Withdrawal as easy as giving consent | Act §6(4) | One-tap withdraw in the wallet |
| Stop processing within a reasonable time after withdrawal | Act §6(6) | Bounded enforcement `Δ + S + ε` (spec §11), fail-closed SDK |
| Consent through a Consent Manager, accountable to the Data Principal, registered with the Board | Act §6(7)–(9); Rules (Consent Manager registration and obligations) | CM acts only on the user's behalf and cannot read records. We **never claim registration**: this is a research prototype |
| Fiduciary must prove notice and consent | Act §6(10) | Countersigned record + TL anchor + escrow, verifiable by the Board |
| Erasure upon withdrawal (subject to retention law) | Act §8(7) | The SDK `onRevoked` hook; the demo fiduciary erases its synthetic profile |
| Data Principal's right to information | Act §11 | Wallet "My consents" + inbox of signed fiduciary messages |
| Grievance redressal, then complaint to the Board | Act §13, §27 | `grievanceContact` in the directory; encrypted complaints to the Board; Board view |
| CM must not be able to read the personal data it handles; CM must keep consent records | Rules (Consent Manager obligations) | Blind storage (AEAD, threshold escrow); retention via vault/escrow/TL with configurable `RETENTION_YEARS` |
| Interoperability of the Consent Manager platform | Rules (Consent Manager obligations) | Open BC1 spec, JSON schemas, OpenAPI |

---

## 9. Repository layout (target)

```text
blindconsent/
├─ apps/
│  ├─ cm-server/            # Consent Manager API + revocation registry
│  ├─ transparency-log/     # RFC 6962-style Merkle log
│  ├─ demo-fiduciary/       # 3 synthetic companies using the SDK
│  ├─ dashboard/            # React + Vite, 3 role views
│  └─ wallet/               # Expo app
├─ packages/
│  ├─ protocol/             # zod schemas, types, constants
│  ├─ crypto/               # BC1 crypto composition + test vectors
│  ├─ fiduciary-sdk/        # gate, sync, SMT mirror, Fastify plugin
│  ├─ wallet-core/          # platform-neutral wallet logic
│  └─ server-common/        # Fastify bootstrap, security middleware
├─ e2e/                     # end-to-end demo test (headless, wallet-core driven) + Playwright
├─ formal/tla/              # TLA+ consent lifecycle model (TLC)
├─ research/
│  ├─ nlp/                  # privacy-notice NLP study (Python)
│  ├─ simulation/           # SimPy revocation-propagation simulation
│  └─ benchmarks/           # TS micro-benchmarks + load test results
├─ scripts/                 # keys:generate, db:setup, seed, demo
├─ deploy/                  # optional docker-compose (not required locally)
├─ docs/                    # this documentation, ADRs, OpenAPI exports, red-team report
└─ .github/                 # CI, templates, CODEOWNERS
```

---

## 10. Technology summary

See the ADRs for the rationale and the alternatives considered.

| Layer | Choice | ADR |
|-------|--------|-----|
| Monorepo | npm workspaces, TypeScript **6.0.x** (strict, ESM, project references), ESLint 10 + typescript-eslint 8, Prettier, Vitest 5 | [0002](adr/0002-monorepo-and-typescript-toolchain.md), [0014](adr/0014-testing-and-quality-strategy.md) |
| Backend | Fastify 5, zod 4, fastify-type-provider-zod, @fastify/swagger, helmet, cors, rate-limit, pino | [0003](adr/0003-backend-framework.md) |
| Database | PostgreSQL 18 (local), Drizzle ORM + drizzle-kit, node-postgres | [0004](adr/0004-database-and-migrations.md) |
| Crypto | @noble/curves, @noble/hashes, @noble/ciphers, @scure/bip39 (+ `canonicalize` for RFC 8785) | [0005](adr/0005-crypto-libraries-and-suite.md), [0010](adr/0010-canonical-encoding-and-domain-separation.md) |
| Protocol design | HKDF pseudonyms; SMT revocation; own RFC 6962 log; 2-of-2 threshold ElGamal | [0006](adr/0006-pseudonym-derivation.md)–[0009](adr/0009-threshold-dispute-disclosure.md) |
| Frontends | React 19 + Vite + React Router + TanStack Query + Tailwind CSS; Expo SDK (current) + React Native | [0011](adr/0011-frontend-stack.md) |
| Stretch | RFC 9497 VOPRF tokens or BBS (`@digitalbazaar/bbs-signatures`, pure JS) | [0012](adr/0012-anonymous-credentials-stretch.md) |
| Research / formal | Python 3.14 venv (scikit-learn, spaCy, SimPy, Jupyter); TLA+ `tla2tools.jar` on Java 21 | [0013](adr/0013-research-and-formal-tooling.md) |
