# ADR-0012: Anonymous credentials (BBS / VOPRF tokens) deferred to a stretch goal

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Theoretical CS lead (owner), Cybersecurity lead

## Context

Residual risks R2 and R3: the CM learns per-account **counts and timing** of anchor and complaint submissions. Collusion between the CM and a fiduciary can link a CM account to a pseudonym. Anonymous credentials would let a wallet prove "I am a registered, rate-limited user" without revealing *which* account.

Findings on 2026-11-27:

* `@digitalbazaar/bbs-signatures` 3.1.0 depends **only on `@noble/curves` and `@noble/hashes`**. It is pure JS, so it needs **no WASM** and is expected to run on Hermes. It implements the IETF BBS draft over BLS12-381.
* `@mattrglobal/bbs-signatures` and `@docknetwork/crypto-wasm-ts` depend on WASM or native code and are **not usable in Expo Go**.
* `@noble/curves` 2.4 exports **`ristretto255_oprf`** (RFC 9497 OPRF/VOPRF/POPRF). That allows Privacy-Pass-style anonymous rate-limit tokens with far less machinery than BBS. The audit status of this module must be checked (ADR-0005 caveat).

## Decision

* **Not in the core scope (M0–M10).** The core protocol works without anonymous credentials, and their absence is documented as residual leakage.
* **Stretch, after M8 if time allows:** anonymous submission tokens using **RFC 9497 VOPRF** (preferred: simpler, ristretto255, same library family). The CM issues `N` blind tokens per account per day; anchors and complaints are redeemed with a token instead of a session.
* BBS is the fallback for future work: selective-disclosure credentials such as "verified adult" attributes. Before committing, measure BLS12-381 pairing performance on Hermes on the demo phone; expect it to be slow.

## Alternatives considered

| Option | Verdict |
|--------|---------|
| Implement BBS ourselves | Rejected: violates the "never implement primitives" rule |
| WASM BBS libraries | Rejected: not supported in Expo Go / Hermes |
| Blind RSA (RFC 9474) tokens | Viable, but needs RSA in pure JS on Hermes (slow keygen); VOPRF fits our curve choice |

## Consequences

* The demo honestly shows the remaining metadata leakage in the "What the CM sees" panel: counts and timestamps.
* If the stretch goal is done, the leakage table in the spec (§12) and threat-model R2 are updated by a superseding ADR.
