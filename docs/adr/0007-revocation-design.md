# ADR-0007: Revocation design — unlinkable handles, SMT epoch roots, full-mirror sync, fail-closed

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Cybersecurity lead + Theoretical CS lead (owners), Data Science lead (simulation)
* **Related:** [protocol-spec.md §8, §10.3–10.4, §11](../protocol-spec.md#8-revocation-registry)

## Context

After a user withdraws, an SDK-using fiduciary must stop processing within a bounded time, and it must stop even when the registry is unreachable. At the same time:

* the CM, which runs the registry, must not learn which fiduciary a revocation concerns;
* fiduciaries must not learn anything about each other's users.

The classic designs are CRLs, OCSP, accumulators and status lists. Each has different trade-offs between privacy, freshness, evidence and bandwidth.

## Decision

1. **Unlinkable revocation handle per consent:** `handle = H("BC1/rev-handle", rsec)`, where `rsec` is derived in the wallet from `consentId`. The handle sits inside the consent artefact. **Revoking requires the preimage `rsec`**, which only the wallet holds. Revocation requests are unauthenticated: knowing the preimage *is* the authorisation.
2. **Sparse Merkle tree (depth 256)** over the revoked handles. The leaf binds the handle to the insertion epoch.
3. **Epochs of length Δ.** Every epoch, including empty ones (the heartbeat), the registry signs a `RevocationRoot` that chains `prevRoot` and logs it in the transparency log.
4. **Fiduciary sync is a full mirror:** the SDK downloads deltas, recomputes the root, and compares it with the signed, logged root. The SDK **never queries a specific handle**, so the registry learns nothing about fiduciary↔handle links.
5. **Fail-closed freshness:** the gate accepts a root only if `now − issuedAt ≤ S`. Otherwise it returns `DENY_STALE_ROOT`. Enforcement bound: `Δ + S + ε` (demo 22 s).
6. Wallets obtain **membership proofs** for their own handles. These serve as dispute evidence, and as a check that the registry actually honoured the signed `RevocationReceipt`.

## Alternatives considered

| Option | Privacy vs CM | Freshness / fail-closed | Evidence | Verdict |
|--------|---------------|------------------------|----------|---------|
| Online status query by handle (OCSP-like) | ❌ CM learns fiduciary↔handle, then links at revocation | Good | Weak | Rejected: breaks G1 |
| Fiduciary-side withdrawal only (user tells F directly) | ✅ | ❌ F can ignore it; no public record | ❌ | Kept only as a best-effort fast path |
| Signed CRL (flat list) per epoch | ✅ | ✅ | Partial: needs the full list as proof | Equivalent privacy, but no compact proofs |
| W3C Bitstring Status List | ⚠️ The index is assigned by the issuer (CM), who then knows the index ↔ user | ✅ | Partial | Rejected: index assignment leaks |
| RSA / bilinear accumulator | ✅ | ✅ | ✅ Compact witnesses | Trusted setup or pairing libraries; witness updates are complex; more new code |
| **SMT + signed epoch roots + full mirror** | ✅ | ✅ | ✅ Membership and non-membership proofs | **Chosen**: hash-only, simple, auditable, TL-friendly |
| Private Information Retrieval (PIR) per query | ✅ | ✅ | ✅ | Research-grade cost; future work |

## Consequences

* Fiduciary storage and bandwidth grow linearly: 40 B per revocation. 10 M revocations is about 400 MB, which is acceptable for a fiduciary backend. M8 benchmarks this, and the Data Science simulation explores the parameters (Δ, S, revocation rate, number of fiduciaries). A k-anonymous **bucket mode** (download subtrees by handle prefix) is the documented scalability fallback; it trades some privacy for bandwidth.
* The registry and the TL get a liveness duty: missing heartbeats stop processing everywhere. That is the intended fail-closed behaviour, and the operational risk must be stated.
* The handle set never shrinks. Pruning handles of consents past their maximum `expiresAt` is future work; it needs a new commitment design.
