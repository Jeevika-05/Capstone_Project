# BlindConsent — Milestones

| | |
|---|---|
| **Status** | Draft for approval (Phase A) |
| **Cadence** | One milestone at a time. After each: all tests green → docs/README/CHANGELOG updated → summary → **wait for go-ahead** |
| **Roles** | **SE** Software Engineering · **CS** Cybersecurity · **TCS** Theoretical CS · **DS** Data Science |

Ownership: **Lead** is accountable for the milestone; **Support** reviews or contributes. Every PR needs one approval from a CODEOWNER of the touched area.

---

## Overview

```mermaid
flowchart LR
    M0[M0 Scaffolding] --> M1[M1 protocol + crypto]
    M1 --> M2[M2 Transparency log]
    M1 --> M3[M3 CM server + registry]
    M2 --> M3
    M3 --> M4[M4 SDK + demo fiduciary]
    M4 --> M5[M5 Dashboard]
    M4 --> M6[M6 Wallet]
    M5 --> M7[M7 Dispute flow]
    M6 --> M7
    M7 --> M8[M8 Red team + benchmarks + simulation]
    M1 -. parallel track .-> M9[M9 TLA+ + NLP study]
    M8 --> M10[M10 Docs polish + scripted demo]
    M9 --> M10
```

| # | Milestone | Lead | Support | Indicative effort* | Demo-able end state |
|---|-----------|------|---------|--------------------|---------------------|
| M0 | Repo scaffolding | SE | CS | 0.5 wk | `npm ci && npm run lint typecheck test build` green locally and in CI; Expo Go spike renders a noble signature |
| M1 | `protocol` + `crypto` | TCS | CS, SE | 2 wk | `npm run test -w packages/crypto` → all test vectors pass, coverage ≥ 80 %; Python cross-check passes |
| M2 | Transparency log | CS | SE | 1 wk | Append entries, fetch an STH and proofs; `tl:monitor` detects a manual DB tamper |
| M3 | CM server | SE | CS, TCS | 2 wk | Swagger UI lists every API; seeded accounts; epochs publish TL-logged revocation roots |
| M4 | SDK + demo fiduciary | SE | CS | 1.5 wk | Script: consent → ALLOW; withdraw → DENY_REVOKED within the bound; registry stopped → DENY_STALE_ROOT |
| M5 | Web dashboard | SE | DS (metrics UX) | 1.5 wk | Three role logins; live decision stream; "What the CM sees" inspector |
| M6 | Mobile wallet | SE | CS | 2 wk | On a phone via Expo Go: onboard, scan QR, consent, view, withdraw |
| M7 | Dispute flow | TCS | CS, SE | 1.5 wk | Rogue fiduciary → wallet evidence → Board decrypts only after CM approval |
| M8 | Security + performance | CS | DS, TCS | 2 wk | Red-team suite green; red-team report; benchmark tables; simulation plots |
| M9 | Formal + NLP research | TCS (TLA+), DS (NLP) | CS | 2 wk (parallel from M2) | TLC passes all invariants; NLP notebook reproduces its metrics from one command |
| M10 | Docs polish + scripted demo | SE | all | 1 wk | `npm run demo` performs the full brief §7 scenario; README fully verified |

\* Indicative effort for a 4-person team at roughly 50 % capstone allocation. M9 runs in parallel with M2–M8. With an AI pair-programmer the code milestones will be faster; review time stays the bottleneck.

**Parallel tracks:**

* SE: M0 → M3 → M4 → M5/M6.
* TCS: M1 → M7, with the TLA+ model from M2 onward.
* CS: M2 → threat-model upkeep → M8.
* DS: NLP study from M1 onward, simulation from M4 onward, then M8 benchmarks.

---

## M0 — Repository scaffolding

**Goal:** a professional, reproducible skeleton where every quality gate already works.

**Deliverables**

* `git init`.
* Root `package.json` with npm workspaces; `tsconfig.base.json` (TS ~6.0.3, strict); ESLint 10 flat config + typescript-eslint; Prettier; `.editorconfig`; `.gitattributes` (LF); `.gitignore` (`.secrets/`, `.env`, `dist`, `coverage`, `.venv`, `formal/tools`); `.nvmrc` (24).
* Empty-but-building workspaces for every app and package, each with a short README and one smoke test.
* Root scripts: `lint`, `format`, `format:check`, `typecheck`, `test`, `test:coverage`, `build`, `dev` (via the `concurrently` devDependency).
* `.env.example` with every variable documented (architecture §7). A `packages/server-common` env-schema stub.
* `.github/workflows/ci.yml`: lint, typecheck, test, build; Ubuntu + Windows matrix.
* Community files: `.github/CODEOWNERS` (4 role placeholders), issue templates (bug, feature, security-redirect), PR template, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), `CHANGELOG.md` (Keep a Changelog), `LICENSE` (after the decision).
* README skeleton with every section heading required by the brief §8. Unfinished sections are marked *"lands in Mx"*.
* **Expo spike:** a throwaway branch proving that Metro resolves a workspace package importing `@noble/curves` and that it runs in Expo Go. The result is recorded in ADR-0011.

**Acceptance criteria**

* [ ] `npm ci; npm run lint; npm run typecheck; npm run test; npm run build` all succeed on this Windows machine. Output is captured in the milestone summary.
* [ ] CI workflow file is valid (`actionlint`, if available via npx, or a dry review). The first push turns green once a remote exists.
* [ ] No secrets in git; `.env.example` only.
* [ ] Expo spike outcome documented (works / workaround needed).

**Needs your input:** licence (ADR-0015); GitHub org/repo name for badges; whether to push to a remote.

---

## M1 — `packages/protocol` + `packages/crypto`

**Goal:** the complete BC1 data model and crypto layer, tested to a high standard. Everything else builds on this.

**Deliverables**

* `protocol`:
  * zod schemas (`.strict()`) for every object in spec §6 and the API DTOs;
  * branded types (`B64u`, `Fid`, `ConsentId`);
  * error codes;
  * constants (tags, versions, parameters);
  * a JSON Schema export.
* `crypto`:
  * `encoding` (b64u, JCS);
  * `sign` (domain-separated Ed25519, strict verify);
  * `kdf` (wallet key hierarchy);
  * `commit`;
  * `merkle` (RFC 6962 hash, inclusion and consistency proof generation and verification);
  * `smt` (insert, root, membership and non-membership proofs);
  * `tenc` (threshold KEM + AEAD), `dleq`, `pop`;
  * `vault` (padding + AEAD);
  * `random` (with a self-test).
* `test-vectors/*.json` (spec §16) plus a generator script.
* `research/crypto-crosscheck/`: pytest that verifies the vectors with `pynacl` / `cryptography` / `rfc8785`.
* `docs/crypto-audit-scope.md`.

**Demo:** `npm run test:coverage -w packages/crypto` shows ≥ 80 %; the Python cross-check passes; a 10-line script derives three pseudonyms from a fixed mnemonic and shows they are unrelated.

**Acceptance criteria**

* [ ] CT reference Merkle vectors pass; fast-check: 1 000 random trees, every proof verifies, every single-bit tamper fails.
* [ ] SMT: membership and non-membership proofs verify; neighbouring-key edge cases; the empty tree.
* [ ] TEnc: decrypting with both shares round-trips; one share fails; a wrong AAD fails; a fixed `k` is deterministic; DLEQ rejects a wrong share; PoP rejects a rogue key.
* [ ] Negative vectors: non-canonical signature, small-order key, unknown field, wrong tag all rejected.
* [ ] Coverage ≥ 80 % lines/branches/functions for `crypto` and `protocol` (enforced).
* [ ] Lint rule: only `packages/crypto` imports `@noble/*`.

---

## M2 — Transparency log service

**Deliverables**

* `apps/transparency-log`: Fastify app with the API in spec §7, signed submitter auth, and a Drizzle schema + migrations (append-only trigger).
* Sequencer with an advisory lock; STH signing; subtree cache.
* `npm run tl:monitor` CLI; `packages/crypto` client verification helpers.
* `scripts/db-setup` (first version): roles + `bc_tlog`. `scripts/keys-generate` (first version).

**Demo:** append five entries with a script; fetch an STH and inclusion and consistency proofs and verify them; run a manual SQL `UPDATE` as superuser (after temporarily disabling the trigger) → the monitor reports **TAMPER DETECTED**.

**Acceptance criteria**

* [ ] Integration tests against PostgreSQL: append/read, duplicate rejection, unauthorised append rejected (401), proofs for sizes 1…257 verify.
* [ ] Tamper test is automated (RT-TAMPER-LOG preview).
* [ ] OpenAPI served at `/docs`.

**Needs your input:** how to provide PostgreSQL superuser access for `db:setup` (a connection URL in a local `.env`, or you run the generated SQL yourself).

---

## M3 — CM server: blind storage, lifecycle APIs, revocation registry

**Deliverables**

* `packages/server-common`: config, logging with redaction, helmet, CORS, rate limit, problem+json errors, session auth, health.
* `apps/cm-server` modules (architecture §4.1):
  * accounts/auth;
  * vault;
  * anchors (batched to the TL);
  * directory (signed + logged);
  * registry (SMT, epoch closer, receipts, delta, proofs);
  * complaints (store only);
  * admin overview and inspector;
  * threshold key ceremony (CM side) + public key endpoint.
* Migrations; `npm run seed` creates synthetic fiduciaries (directory) and dashboard users.
* `packages/wallet-core` (first version): onboarding, auth, vault, anchors, revocation client — enough to drive the APIs from tests.

**Demo:** Swagger UI; a script creates an account, uploads a vault blob, submits an anchor and a revocation; watch epochs tick in the TL monitor; the inspector shows only opaque data.

**Acceptance criteria**

* [ ] Every route has zod request/response schemas; OpenAPI exported to `docs/api/cm-server.openapi.json`.
* [ ] Authorisation tests: vault IDOR blocked; admin routes need a role; anonymous revocation is rate-limited.
* [ ] Registry: heartbeat roots every Δ; `prevRoot` chain; receipt `promisedEpoch` honoured; delta + recompute equals the signed root.
* [ ] RT-BLIND-DB preview: DB dump and logs contain no fid, pseudonym or purpose strings from the test consents.
* [ ] Security headers present; CORS rejects unknown origins.

---

## M4 — Fiduciary SDK + demo fiduciary (processing gate)

**Deliverables**

* `packages/fiduciary-sdk`:
  * record verification (spec §6.3–6.5);
  * Fastify plugin for the `/bc/v1` endpoints (request, consent, anchor, withdraw, inbox);
  * sync engine (spec §8.5);
  * local SMT mirror;
  * STH store with consistency checks;
  * `gate.check` (spec §10.3);
  * hash-chained decision log;
  * `onRevoked` hook;
  * storage adapters (memory, PostgreSQL).
* `apps/demo-fiduciary`: three tenants, synthetic customers, campaign job runner, SSE decision stream, admin API, rogue-mode toggle (off by default, loudly logged).
* `wallet-core` consent flow (spec §10.2) and withdrawal (spec §10.4).

**Demo:** `npm run demo:m4` (headless): a wallet-core user consents to all three tenants → the campaign shows ALLOW ×3 → withdraw from one → within ≤ 22 s that tenant shows DENY_REVOKED → stop cm-server → after S, every gate returns DENY_STALE_ROOT.

**Acceptance criteria**

* [ ] SDK coverage ≥ 80 % (enforced).
* [ ] fast-check gate fault injection: no injected fault ever produces ALLOW.
* [ ] Replay, forged consent, stale and rolled-back root tests pass (RT-REPLAY, RT-FORGE-CONSENT, RT-STALE-ROOT previews).
* [ ] Measured enforcement latency logged and ≤ Δ + S + ε.

---

## M5 — Web dashboard (three role views)

**Deliverables:** `apps/dashboard` with login, role-guarded routes and the views in architecture §4.4 (the Board dispute wizard is a stub until M7). There is a consent-request QR per tenant, and the strict CSP is set.

**Demo:**

* the Fiduciary view shows decisions flipping from ALLOW to DENY live as `wallet-core` scripts act;
* the CM view inspector shows opaque rows for the same user;
* the registry freshness gauge turns red when the registry is stopped.

**Acceptance criteria**

* [ ] Playwright: login per role; cross-role access denied; live stream renders; the inspector shows no fiduciary names.
* [ ] Lighthouse accessibility ≥ 90 on the main views (best effort).
* [ ] No `any`; no `dangerouslySetInnerHTML`.

**Needs your input:** OK to download the Playwright Chromium browser (per-user cache, about 150 MB).

---

## M6 — Mobile wallet (Expo)

**Deliverables:** `apps/wallet` screens (architecture §4.5) over `wallet-core`:

* secure-store seed; mnemonic backup and restore;
* QR scan;
* granular consent review;
* consents list with receipts;
* withdraw;
* inbox;
* settings (server URLs / LAN host);
* evidence export (basic; completed in M7).

**Demo:** on a real phone via Expo Go, consent to three fiduciaries by scanning dashboard QR codes → the Fiduciary views show three ACTIVE consents → the CM view cannot tell which → withdraw one from the phone → that tenant's next campaign decision is DENY.

**Acceptance criteria**

* [ ] Runs in Expo Go on Android (and iOS if a team member has an iPhone).
* [ ] Unit tests for wallet-core flows ≥ 80 %; Expo web smoke test renders the onboarding.
* [ ] Manual test checklist (`apps/wallet/TESTING.md`) completed with screenshots.
* [ ] Performance: give-consent end-to-end ≤ 3 s on LAN (measured).

**Needs your input:** the Expo Go / phone OS versions on the demo phones (this pins the Expo SDK). Windows Firewall will prompt to allow Node on the private network.

---

## M7 — Dispute flow (threshold decryption) + Board view

**Deliverables:**

* threshold key ceremony script (CM + Board shares, PoPs, TL entry);
* passphrase-encrypted Board key file;
* the full spec §10.7–10.8 and §9.4 flow;
* inbox freshness challenges, evidence bundles + TL evidence anchors, encrypted complaints;
* disclosure requests, operator approval, log-before-release;
* in-browser share combination and the verification report;
* wallet monitoring of disclosure events.

**Demo:**

* rogue mode on → the campaign sends a signed marketing message after withdrawal;
* the wallet flags a suspected violation and exports or files evidence;
* in the Board view the bundle verifies green;
* "Decrypt with Board share only" fails ("1 of 2");
* the CM operator approves → the TL shows a disclosure event → the Board decrypts and sees the authoritative record matching the TL commitment;
* the wallet notifies the user of the disclosure.

**Acceptance criteria**

* [ ] RT-THRESHOLD, RT-DISCLOSURE-LOG, RT-FRAME, RT-ESCROW-SWAP pass.
* [ ] `x_B` is never sent over the network (test asserts on request payloads).
* [ ] Python cross-check covers TEnc/DLEQ vectors.

---

## M8 — Security: red-team suite, benchmarks, load simulation

**Deliverables**

* `e2e/redteam/`: every test ID in threat model §5.
* `docs/red-team-report.md`: methodology, results, evidence, residual risks, CVSS-style ratings for any findings.
* Benchmarks (`research/benchmarks/`):
  * crypto ops on Node, browser and phone;
  * TL append and proof throughput;
  * gate latency (p50/p95/p99);
  * SDK sync cost against revoked-set size (10³–10⁶);
  * HTTP load with autocannon.
* `research/simulation/`: SimPy model + notebook → enforcement-latency CDFs for (Δ, S, s) grids, availability vs fail-closed denial rate, bandwidth of full mirror vs bucket mode.
* Stretch (only with time and your approval): witness co-signing; VOPRF anonymous tokens (ADR-0012); anchoring of decision-log heads.
* `npm audit` clean (high/critical) or documented.

**Acceptance criteria**

* [ ] Red-team suite green in CI; report written.
* [ ] Simulation predictions within ±20 % of measured latency at demo parameters (validated).
* [ ] Benchmark results reproducible with one command each; results committed.

---

## M9 — Formal TLA+ model + research NLP pipeline

Parallel track; starts after M1.

**Deliverables**

* `formal/tla/ConsentLifecycle.tla` + `.cfg`; `formal/scripts/get-tla.ps1` (pinned SHA-256 download of `tla2tools.jar`, local only); `formal/README.md` with properties, bounds, results and a counter-example demonstration (deliberately break fail-closed → TLC finds the violation).
* `research/nlp/`: corpus builder (synthetic + licence-checked public notices), annotation guideline, baseline classifier, extraction rules, evaluation notebook, model card, `python -m research.nlp.run` reproducer.
* Research README with environment setup (`python -m venv`, `pip install -r`), dataset provenance and licences, and results tables.

**Acceptance criteria**

* [ ] TLC: all invariants hold at the documented bounds; the liveness property holds under fairness; runtime ≤ 10 min on this laptop.
* [ ] NLP: macro-F1 reported with a 95 % CI over 5-fold CV; results reproducible bit-for-bit with fixed seeds.
* [ ] No real personal data; licences documented.

**Needs your input:** whether to attempt the optional ProVerif or Tamarin model (Tamarin needs WSL); approval of any public corpus after the licence review.

---

## M10 — Docs polish + scripted end-to-end demo

**Deliverables:**

* `npm run demo`: starts the services, seeds, and runs the brief §7 scenarios with narrated console output; Expo Go instructions for the live phone segment;
* `e2e/demo.e2e.test.ts` asserts all four scenarios in CI;
* final README (all brief §8 sections, badges, verified commands);
* per-app READMEs; docs index;
* CHANGELOG v1.0.0;
* slide-ready diagrams;
* `docs/demo-script.md`, a presenter run-sheet with timings and fallback steps.

**Acceptance criteria (= brief §7 end-to-end acceptance test)**

1. [ ] The user consents to three fiduciaries on the phone → the CM operator view cannot tell which (the inspector shows opaque rows; RT-BLIND-DB green).
2. [ ] The user withdraws one → that fiduciary's next processing request is blocked automatically and visibly in the Fiduciary view, within the stated bound.
3. [ ] A rogue fiduciary processes anyway → the wallet produces signed, timestamped evidence → the Board view discloses the record only after both CM and Board cooperate.
4. [ ] Tampering with the log and replaying an old consent are both detected.
5. [ ] Every command in the README was executed on this Windows machine during M10, and the transcript is attached to the milestone summary.

---

## Definition of Done (every milestone)

* `lint`, `format:check`, `typecheck`, `test` (with coverage gates) and `build` pass locally on Windows and in CI.
* New and changed behaviour has tests; security-relevant changes have negative tests.
* Spec, ADRs, threat model, READMEs and CHANGELOG updated where affected.
* No secrets, no real personal data, no `any` without justification.
* Milestone summary posted: what was done, test evidence, known issues, what's next, open questions → **wait for approval.**

## Risk register

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Metro / Expo Go incompatibility with ESM workspaces or noble | Medium | High | M0 spike; fallback: bundle `wallet-core` to CJS with tsup for the wallet only |
| Expo Go SDK on the demo phones differs from the latest | Medium | Medium | Pin the SDK to the phones' Expo Go (question in M6) |
| Pure-JS crypto too slow on low-end phones | Low | Medium | Benchmark in M6; cache derived keys; the operations involved are few |
| Own compositions (SMT/TEnc/DLEQ) contain bugs | Medium | High | Vectors, property tests, Python cross-check, TCS + CS dual review |
| PostgreSQL setup friction on team laptops | Medium | Medium | Idempotent `db:setup`, troubleshooting docs, PGlite fallback for unit tests |
| LAN / firewall blocks phone → laptop | High | Medium | README troubleshooting; fallback: run the wallet via Expo web on the laptop |
| Scope creep (stretch goals) | Medium | Medium | Stretch only after M8, and only with your approval |
| Licence of the NLP corpus | Medium | Low | Synthetic and hand-annotated data is the default; only download scripts for third-party corpora |
