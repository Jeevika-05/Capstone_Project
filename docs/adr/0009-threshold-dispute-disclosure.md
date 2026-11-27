# ADR-0009: 2-of-2 threshold ElGamal escrow with DLEQ proofs over ristretto255

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Theoretical CS lead (owner), Cybersecurity lead
* **Related:** [protocol-spec.md §6.5, §9](../protocol-spec.md#9-threshold-escrow-and-disclosure-2-of-2)

## Context

In a dispute, the Data Protection Board needs the authoritative consent record, including the fiduciary's identity. Two constraints apply:

* the CM must not be able to read the record alone, or goal G1 breaks;
* the Board must not be able to read it alone, which would allow mass surveillance and no accountability.

Every disclosure should be publicly visible, and the record must be verifiably the one both parties agreed to.

## Decision

* **Joint key:** `PK_T = PK_CM + PK_Board` over ristretto255. Each party generates its own share independently, with a Schnorr proof of possession against rogue-key attacks. The ceremony is logged in the TL.
* **Encryption:** hashed-ElGamal KEM (`E = k·G`, `Z = k·PK_T`, HKDF) + XChaCha20-Poly1305, with AAD bound to the consent commitment.
* **Decryption shares:** `x_i·E`, each with a **Chaum–Pedersen DLEQ** proof bound to the disclosure request hash. The Board computes its share **in the browser**; `x_B` never reaches any server.
* **Verifiable escrow:** the wallet reveals `k` to the fiduciary, which re-encrypts and checks that the escrow ciphertext hash matches the TL leaf.
* **Log before release:** the CM appends a `disclosure-event` before it releases its share, and the Board client requires that event's inclusion proof.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Shamir-share a symmetric key between CM and Board | Simple | Whoever combines the shares learns the key for *all* data it covers; no per-record decryption; no blame |
| Nested encryption (encrypt to the Board, then to the CM) | Simple, standard HPKE | Order-dependent; the outer layer's holder learns ciphertext metadata; no DLEQ-style verifiability; not t-of-n extensible |
| t-of-n threshold among Board members (Shamir + Feldman VSS) | More realistic governance | More code; 2-of-2 meets the brief. Design is extensible: the shares become Shamir shares, combined with Lagrange coefficients |
| FROST threshold signatures | Available in noble | Threshold *signing*, not decryption; wrong primitive |
| Escrow to the Board only, user discloses voluntarily | Simplest | The Board alone could decrypt everything; violates the brief |

## Consequences

* DLEQ, PoP and TEnc are our own **compositions** of audited primitives. They are textbook constructions, but they need known-answer vectors, negative tests and a Python cross-check (ADR-0005).
* The Board's key file needs secure handling: passphrase-encrypted with scrypt + XChaCha20-Poly1305. The demo generates a development key with `npm run keys:generate`; it is git-ignored.
* If either share is lost, escrowed records become unrecoverable. A production design needs share backup (for example Shamir inside each organisation). This is out of scope and documented.
