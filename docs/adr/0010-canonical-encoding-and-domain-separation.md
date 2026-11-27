# ADR-0010: JCS (RFC 8785) canonical JSON with domain-separated signatures

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Theoretical CS lead (owner), Software Engineering lead
* **Related:** [protocol-spec.md §4](../protocol-spec.md#4-encoding-and-signing-conventions)

## Context

BC1 signs and hashes structured objects. They are produced in TypeScript (wallet, servers, browser), verified in TypeScript, and cross-checked in Python. Signatures must not break because of key order, whitespace or number formatting. They must not be transplantable between message types either.

## Decision

* Serialise signed and hashed objects with **RFC 8785 JSON Canonicalization Scheme**, via `canonicalize` (Apache-2.0, written by an RFC 8785 co-author). Python cross-checks use the `rfc8785` package.
* **No floats** in signed objects. Integers stay below 2^53. Bytes are b64url. Timestamps are RFC 3339 strings.
* **Strict schemas:** every object is validated with zod `.strict()` before it is canonicalised or verified, so unknown fields are rejected.
* **Domain separation:** the signature input is `UTF8(tag) ‖ 0x00 ‖ JCS(obj)`, with a unique tag per message type (spec §15). Hash-based commitments use the same pattern.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Deterministic CBOR (RFC 8949 §4.2) + COSE | Compact; standard signing envelope | Harder to read and debug in demos and evidence files; COSE libraries are less mature on Hermes |
| JWS / JWT | Ubiquitous | Signs base64 blobs (the canonical form is the blob); alg-confusion history; header complexity |
| Protocol Buffers | Compact, typed | Not canonical across implementations; poor demo readability |
| Ad-hoc `JSON.stringify` with sorted keys | No dependency | Subtle Unicode and number edge cases; reinvents RFC 8785 |

## Consequences

* Evidence files stay human-readable JSON, which helps the Board demo and dispute evidence.
* One small dependency (`canonicalize`) on the signing path, covered by JCS test vectors in M1.
