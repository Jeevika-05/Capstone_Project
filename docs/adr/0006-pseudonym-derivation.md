# ADR-0006: Per-fiduciary pseudonyms derived with HKDF from a BIP-39 seed

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Theoretical CS lead (owner), Cybersecurity lead
* **Related:** [protocol-spec.md §5](../protocol-spec.md#5-wallet-key-hierarchy)

## Context

Goal G1 requires that fiduciaries cannot link one user across companies. At the same time each fiduciary needs a **stable** identifier for "its" user, so that it can verify signatures on consents, withdrawals and inbox requests. The user must be able to recover everything after losing the phone.

## Decision

* The wallet holds 32 bytes of entropy, shown as a 24-word BIP-39 mnemonic.
* `prk = HKDF-Extract("BC1/wallet-master", entropy)`.
* The pseudonym key for fiduciary `fid` with rotation index `n` is `HKDF-Expand(prk, "BC1/pseudonym-ed25519" ‖ 0x00 ‖ u16(len fid) ‖ fid ‖ u32(n), 32)`, used as an Ed25519 seed. `fid` is length-prefixed so that no two `(fid, n)` pairs encode to the same bytes.
* Separate HKDF labels derive the CM account key, the vault key and the per-consent revocation secrets. These keys are independent of the pseudonyms.
* Rotation: the user can increment `n` for a fiduciary, for example to re-consent with a fresh, unlinkable identity after a withdrawal.

**Security argument.** If HKDF-Expand is a PRF, then the outputs for different `(fid, n)` labels are computationally indistinguishable from independent uniform strings. The public keys therefore reveal nothing about each other. The CM account key is derived under a distinct label, so `authPk` is likewise unlinkable to any pseudonym.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Independent random key per fiduciary | Simple, no PRF assumption | Recovery depends on the backup; loses determinism |
| BIP-32 / SLIP-10 ed25519 hardened derivation | Wallet-industry standard | Path-based indices need an fid→index mapping; adds a library (`@scure/bip32` is secp256k1-oriented) |
| Hardware-backed keys (Secure Enclave / StrongBox) | Non-exportable keys | P-256 only, cannot be derived or recovered, needs native modules outside Expo Go |
| Pairwise DIDs (`did:peer`) | Standards vocabulary | Same cryptographic core plus extra spec weight; could be layered on later |
| Anonymous credentials (BBS) only | Unlinkable *presentations* | Not needed for stable per-fiduciary identity; see ADR-0012 |

## Consequences

* The mnemonic is the single root secret; losing it means losing control. The UI must make backup clear.
* A seed compromise reveals every pseudonym. Accepted residual risk R8; mitigated by OS secure storage.
* Deterministic derivation allows recovery without the CM vault (spec §10.9).
