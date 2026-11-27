# ADR-0008: In-house RFC 6962-style transparency log on PostgreSQL

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Cybersecurity lead (owner), Software Engineering lead
* **Related:** [protocol-spec.md §7](../protocol-spec.md#7-transparency-log-rfc-6962--rfc-9162-style)

## Context

Consent anchors, revocation roots, directory entries, threshold-key ceremonies and disclosure events must be logged append-only and be verifiable by:

* wallets (Hermes);
* SDKs (Node);
* the Board view (browser).

The log must run locally on Windows without Docker.

## Decision

* We build a small log service, `apps/transparency-log`, that implements RFC 6962 hashing with RFC 9162 proof algorithms:
  * Merkle tree hash with `0x00`/`0x01` prefixes;
  * inclusion and consistency proofs;
  * signed tree heads (Ed25519).
* Proof **verification** lives in `packages/crypto`, so every client shares one implementation, tested against the Certificate Transparency reference vectors.
* **Storage:** PostgreSQL `bc_tlog`, with immutable `leaves` rows (a trigger blocks `UPDATE`/`DELETE`; the app role has no such privileges). Complete subtree hashes are cached, so proofs cost O(log n).
* **Sequencing:** a single writer under a PostgreSQL advisory lock; batch integration ≤ 1 s; a new STH per integration.
* **Typed entries:** `consent-anchor`, `revocation-root`, `directory-entry`, `threshold-key`, `disclosure-event`, `evidence-anchor`.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Google Trillian / Tessera | Production-grade | Go + MySQL/Spanner/Docker; heavy local setup on Windows |
| Sigstore Rekor | Mature transparency service | Docker-centric deployment; schema tied to software signing |
| Public blockchain anchoring | Strong third-party timestamping | Fees (a paid service), latency, ecosystem complexity; unnecessary for the trust model |
| Append-only DB table + hash chain | Very simple | Proofs are O(n); no efficient consistency proofs for light clients |

## Consequences

* Roughly 600 lines of security-critical code that we own. Mitigated by the CT test vectors, property-based tests (random trees: every inclusion and consistency proof must verify; tampering must fail), and red-team test RT-TAMPER-LOG.
* The log operator is a separate trust domain from the CM. In the demo it runs on the same machine, which the documentation states.
* Witness co-signing (Board signs the STHs it has checked) is a stretch goal in M8.
