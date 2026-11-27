# ADR-0005: Cryptographic libraries and the BC1 algorithm suite

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Theoretical CS lead + Cybersecurity lead (joint owners)
* **Related:** [protocol-spec.md §3](../protocol-spec.md#3-cryptographic-suite-bc1)

## Context

The project rule is: **never implement cryptographic primitives; only compose audited ones.** The same code must run in four places:

* Node 24 (servers, SDK);
* browsers (dashboard, Board decryption);
* Hermes (React Native wallet in Expo Go), which has **no WebCrypto `subtle`** and where native modules beyond Expo Go's set are unavailable;
* tests.

The protocol needs:

* Ed25519 signatures;
* HKDF;
* SHA-256 and SHA-512;
* an AEAD;
* a prime-order group with point addition (for threshold ElGamal and DLEQ);
* a BIP-39 mnemonic;
* optionally, OPRF or BBS for the stretch goal.

## Decision

Use only the **noble / scure** family. These are pure TypeScript, have zero dependencies, run anywhere `BigInt` exists, and are independently audited:

| Library | Version (2026-11-27) | Used for |
|---------|---------------------|----------|
| `@noble/hashes` | 2.4.x | SHA-256, SHA-512, HKDF |
| `@noble/curves` | 2.4.x | `ed25519` (signatures), `ristretto255` (group ops, hash-to-scalar) |
| `@noble/ciphers` | 2.4.x | `xchacha20poly1305` |
| `@scure/bip39` | 2.4.x | Mnemonic encode/decode |

Algorithm choices and the reasons for them:

* **Ed25519**, not ECDSA P-256. Ed25519 has deterministic nonces (there is no RNG failure mode during signing), fast verification and a small, simple API.
  * We use **strict RFC 8032 verification** (`zip215: false`). Signatures are used as identifiers in places, so malleability must be excluded.
  * P-256 would be needed only for hardware-backed keys, and those cannot be derived from a seed (ADR-0006).
* **ristretto255** for the escrow group. It is prime-order, which removes the cofactor pitfalls of using raw Ed25519 points for ElGamal. It supports addition, unlike X25519.
* **XChaCha20-Poly1305** over AES-GCM. The 192-bit nonce makes random nonces safe. It is fast in pure JS without AES-NI. There is no WebCrypto dependency, which matters on Hermes.
* **HKDF-SHA256** for every derivation; RFC 5869 standard.
* **Randomness** via `crypto.getRandomValues`. On Hermes it is polyfilled from `expo-crypto`, which is part of Expo Go. On startup the wallet runs a self-test that fails closed if `getRandomValues` is missing.

**Audit scope caveat.** noble's README lists independent audits, for example Cure53 in 2024. Newer modules (OPRF, FROST, and some v2 API changes) may post-date the audits. M1 adds a `docs/crypto-audit-scope.md` note that records which audit covers each function we call. We use only:

* Ed25519;
* ristretto255 point and scalar operations;
* hashes and HKDF;
* XChaCha20-Poly1305;
* BIP-39.

**Composition rules** (enforced by code review and lint):

1. `packages/crypto` is the **only** package allowed to import `@noble/*` or `@scure/*`. An ESLint `no-restricted-imports` rule enforces this.
2. Every composed construction (JCS signing, commitments, SMT, `TEnc`, DLEQ, PoP) has:
   * a spec section;
   * known-answer test vectors;
   * negative tests;
   * an independent Python cross-check (`pynacl` / `cryptography`) in `research/crypto-crosscheck/` (M1).
3. Secret comparisons use constant-time equality (`equalBytes` from `@noble/ciphers/utils`, or the equivalent).
4. No secret value is ever logged; a lint rule plus a pino redaction list enforce this.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| libsodium.js (WASM) | Battle-tested C core | WASM is not supported in Hermes/Expo Go; large bundle |
| WebCrypto `subtle` | Native speed | Unavailable on Hermes; no ristretto255; Ed25519 support uneven across browsers |
| Node `crypto` | Native, OpenSSL | Server-only; diverges from the wallet code path |
| `react-native-quick-crypto` | Native speed on RN | Needs a custom dev client (not Expo Go); C++ build toolchain |
| `@hpke/core` for encryption | Standard HPKE | Depends on WebCrypto; we need a threshold-capable KEM anyway |

## Consequences

* One crypto code path everywhere, with identical test vectors on Node, browsers and Hermes.
* Pure-JS performance is lower than native. M8 benchmarks it on the phone; expected cost is single-digit milliseconds per Ed25519 operation on a modern phone.
* Our own compositions (TEnc/DLEQ/SMT) carry implementation risk; see [threat-model R9](../threat-model.md#7-residual-risks).
