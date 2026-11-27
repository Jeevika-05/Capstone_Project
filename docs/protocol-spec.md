# BlindConsent Protocol Specification — `BC1`

| | |
|---|---|
| **Status** | Draft for approval (Phase A) |
| **Version** | BC1 draft-01 (2026-11-27) |
| **Normative language** | MUST / SHOULD / MAY per RFC 2119 / RFC 8174 |
| **Companion docs** | [architecture.md](architecture.md) · [threat-model.md](threat-model.md) · [ADRs](adr/) |

> **Research prototype.** BC1 is an academic design. It has not been independently
> reviewed and is not a registered Consent Manager protocol under the DPDP Rules 2025.

---

## 1. Goals and non-goals

### 1.1 Security goals

| ID | Goal | Informal statement |
|----|------|--------------------|
| **G1 Blind** | CM blindness | The Consent Manager (CM) never learns *which* Data Fiduciaries a Data Principal deals with. |
| | Cross-fiduciary unlinkability | Two fiduciaries cannot use consent-layer data (keys, IDs, handles, signatures, ciphertexts) to decide whether they share a user. |
| **G2 Enforcing** | Bounded, fail-closed enforcement | If a fiduciary runs the unmodified SDK, then once a user withdraws at time `t`, every processing decision at time `τ ≥ t + Δ + S + ε` is `DENY`. If the SDK cannot get fresh revocation state, it denies (fail-closed). |
| **G3 Accountable** | Tamper-evident and disclosable | Consent and revocation events are signed and anchored in an append-only transparency log. The authoritative escrowed record can only be decrypted if the Data Protection Board **and** the CM both cooperate, and every such disclosure is itself publicly logged. |

### 1.2 Non-goals (explicitly out of scope)

* **Network-metadata privacy.** IP addresses, TLS fingerprints and traffic timing seen by the CM, transparency log (TL) or fiduciaries are not hidden. Deployments can add Tor/OHTTP; see [threat-model.md §7](threat-model.md#7-residual-risks).
* **Data-layer linkage.** If a user gives the same e-mail address or phone number to two fiduciaries, those fiduciaries can link the user. BC1 protects the **consent layer** only. Per-fiduciary aliases are a recommended practice, not part of the protocol.
* **Preventing a rogue fiduciary from processing.** A fiduciary that bypasses or modifies the SDK can still process data. For that case BC1 provides **detection and accountability**, not prevention.
* Children's data and verifiable parental consent (DPDP Act §9), cross-border transfer rules, and consent for "legitimate uses" (DPDP Act §7).

---

## 2. Roles, keys and identifiers

| Role | Abbrev. | Long-term keys | Where held |
|------|---------|----------------|------------|
| Data Principal (user) + Wallet | U / W | wallet `seed` (32 B), from which everything else is derived (§5) | device secure storage (`expo-secure-store`); backup = BIP-39 mnemonic |
| Consent Manager API | CM | `cm_sign` (Ed25519) for directory snapshots and receipts; `x_C` (ristretto255 scalar) = CM escrow share | server key files (`*_KEY_FILE` env vars) |
| Revocation Registry (module of CM server) | RR | `rr_sign` (Ed25519) | server key file; **separate** from `cm_sign` |
| Transparency Log | TL | `tl_sign` (Ed25519) for signed tree heads (STHs) | TL server key file |
| Data Fiduciary *j* | F_j | `f_sign_j` (Ed25519, rotatable, identified by `kid`) | fiduciary server key file (SDK config) |
| Data Protection Board | DPB | `x_B` (ristretto255) = Board escrow share; `b_sign` (Ed25519); `x_BC` (ristretto255) for receiving complaints | passphrase-encrypted key file, loaded **into the Board officer's browser** only |

Identifiers:

* `fid`: fiduciary identifier from the Fiduciary Directory, `^[a-z0-9][a-z0-9-]{2,39}$` (for example `shopkart`). It is stable across key rotation.
* `kid`: key id, `b64u(SHA-256(pk))[0..16]`, i.e. the first 16 characters.
* `cmId`, `registryId`, `logId`: deployment identifiers; `logId = b64u(SHA-256(tl_sign.pk))`.
* `consentId`: 16 random bytes, b64u.
* `accountId`: the CM account identifier, `b64u(SHA-256(auth_pk))`. The CM never stores a name, e-mail or phone number.

---

## 3. Cryptographic suite `BC1`

All primitives come from audited, pure-TypeScript libraries: `@noble/hashes`, `@noble/curves`, `@noble/ciphers` and `@scure/bip39` (see [ADR-0005](adr/0005-crypto-libraries-and-suite.md)). BlindConsent **composes** these primitives and implements no primitive itself.

| Function | Algorithm | Library export |
|----------|-----------|----------------|
| Hash `H` | SHA-256 | `@noble/hashes/sha2.js` `sha256` |
| Wide hash `H512` | SHA-512 (hash-to-scalar only) | `sha512` |
| KDF | HKDF-SHA256 (RFC 5869) | `@noble/hashes/hkdf.js` |
| Signatures | Ed25519 (RFC 8032), **strict verification** (`zip215: false`): reject non-canonical encodings and small-order keys | `@noble/curves/ed25519.js` `ed25519` |
| Prime-order group | ristretto255 (RFC 9496) | `ristretto255` |
| AEAD | XChaCha20-Poly1305 | `@noble/ciphers/chacha.js` `xchacha20poly1305` |
| Mnemonic | BIP-39, 24 words, English wordlist | `@scure/bip39` |
| CSPRNG | `crypto.getRandomValues` (Node WebCrypto / browser / `expo-crypto` on Hermes) | `@noble/hashes/utils.js` `randomBytes` |

Security level: about 128 bits throughout.

**Crypto agility.** Every signed or encrypted object carries a version string `v` (for example `"bc1/consent"`). A future suite `BC2` gets new tags. Verifiers MUST reject unknown versions; they MUST NOT negotiate downwards.

---

## 4. Encoding and signing conventions

### 4.1 Encodings

* Bytes are encoded as **base64url without padding** (`b64u`).
* ristretto255 points use their canonical 32-byte encoding. Scalars use the canonical 32-byte little-endian encoding, and decoders MUST reject non-canonical values.
* Timestamps are RFC 3339 UTC strings with millisecond precision, `YYYY-MM-DDTHH:mm:ss.sssZ` (the format of JS `toISOString()`).
* Durations are ISO 8601 durations (`P1Y`, `P30D`, `PT15M`).
* Integers MUST be in `[0, 2^53 − 1]`. Floating-point numbers MUST NOT appear in signed objects.

### 4.2 Canonical JSON

Every hashed or signed object is serialised with the **JSON Canonicalization Scheme (JCS, RFC 8785)** via the `canonicalize` package; see [ADR-0010](adr/0010-canonical-encoding-and-domain-separation.md). Before canonicalising, every object MUST be validated against its zod schema in `packages/protocol`. Unknown fields are rejected (strict schemas), so two parsers can never disagree about the content that was signed.

### 4.3 Domain-separated signatures

```
sigInput(tag, obj) = UTF8(tag) ‖ 0x00 ‖ JCS(obj)
sign(sk, tag, obj) = Ed25519.Sign(sk, sigInput(tag, obj))
```

Every signature tag is unique and is listed in §15. A signature produced under one tag can never verify under another tag, which stops cross-protocol replay.

`Signed<T>` envelope:

```jsonc
{ "payload": { /* T */ }, "sig": { "alg": "Ed25519", "kid": "<kid>", "value": "<b64u 64B>" } }
```

The signature covers `payload` only. The signer is identified via `kid` and resolved through the Fiduciary Directory or the deployment's pinned keys.

### 4.4 Domain-separated hashing

```
Hd(tag, bytes…) = SHA-256( UTF8(tag) ‖ 0x00 ‖ bytes… )
```

The RFC 6962 Merkle hashes (§7) and the SMT hashes (§8) use their own prefix bytes as specified there.

---

## 5. Wallet key hierarchy

```
entropy  ← CSPRNG(32 B)                     ; shown once as a 24-word BIP-39 mnemonic
prk      = HKDF-Extract(salt = "BC1/wallet-master", ikm = entropy)

auth_sk  = HKDF-Expand(prk, "BC1/cm-auth-ed25519", 32)        ; CM account key (Ed25519 seed)
vault_k  = HKDF-Expand(prk, "BC1/vault-key", 32)              ; XChaCha20-Poly1305 key
psk(fid, n) = HKDF-Expand(prk, "BC1/pseudonym-ed25519" ‖ 0x00 ‖ u16(len(fid)) ‖ fid ‖ u32(n), 32)
rsec(consentId) = HKDF-Expand(prk, "BC1/revocation-secret" ‖ 0x00 ‖ consentId, 32)
```

* `psk(fid, n)` is the Ed25519 seed of the user's **pseudonym** at fiduciary `fid`. `n` is a rotation index; it defaults to 0. The wallet increments `n` when the user wants a fresh, unlinkable identity, for example when re-consenting after a withdrawal.
* **Unlinkability argument.** HKDF-Expand is a PRF keyed by `prk`, so the pseudonym keys for different `(fid, n)` pairs are computationally indistinguishable from independent uniform keys to anyone who does not know `prk`. Each fiduciary therefore sees an Ed25519 public key that looks independent of every other fiduciary's.
* **Why derive instead of storing random keys?** The user can restore every pseudonym and every revocation secret from the mnemonic alone, without relying on the CM vault backup. The `consentId` values can be recovered from the fiduciaries.
* The raw BIP-39 entropy is the IKM; PBKDF2 `mnemonicToSeed` is not used. The entropy is already uniform, and skipping 2048 PBKDF2 iterations keeps Hermes start-up fast.

---

## 6. Data structures

The normative definitions are the zod schemas in `packages/protocol` (M1). This section is their human-readable form. Fields marked `?` are optional.

### 6.1 `FiduciaryDirectoryEntry` (signed by CM, logged in TL)

```jsonc
{
  "v": "bc1/directory-entry",
  "fid": "shopkart",
  "legalName": "ShopKart Demo Pvt Ltd (synthetic)",
  "displayName": "ShopKart",
  "endpoints": { "base": "https://fiduciary.example/f/shopkart/bc/v1" },
  "signingKeys": [ { "kid": "…", "pk": "<b64u 32B>", "validFrom": "…", "validTo": "…"? } ],
  "grievanceContact": "dpo@shopkart.example",
  "registeredAt": "2026-11-27T10:00:00.000Z",
  "status": "active"            // active | suspended
}
```

The wallet downloads the **entire** directory snapshot (`GET /v1/directory`). It never looks up a single fiduciary, so the CM learns nothing from directory access.

### 6.2 `ConsentRequest` (signed by F, delivered directly F → W)

```jsonc
{
  "v": "bc1/consent-request",
  "requestId": "<b64u 16B>",
  "fid": "shopkart",
  "notice": {
    "uri": "https://…/notice/v3",
    "sha256": "<b64u>",        // hash of the exact notice text shown
    "version": "3",
    "lang": "en"               // DPDP Act §5(3): English or an Eighth-Schedule language
  },
  "purposes": [
    {
      "purposeId": "order-fulfilment",
      "label": "Deliver your orders",
      "dpvPurpose": "dpv:ServiceProvision",
      "dataCategories": ["pd:Name", "pd:PostalAddress", "pd:TelephoneNumber"],
      "retention": "P1Y",
      "required": true          // false ⇒ user may opt out of this purpose (granular consent)
    }
  ],
  "cmId": "blindconsent-demo-cm",
  "nonce": "<b64u 16B>",
  "issuedAt": "…",
  "expiresAt": "…"             // SHOULD be ≤ issuedAt + PT15M
}
```

Signature tag: `BC1/sig/consent-request`.

### 6.3 `ConsentArtefact` (built by W, signed by the pseudonym key)

```jsonc
{
  "v": "bc1/consent",
  "consentId": "<b64u 16B>",
  "fid": "shopkart",
  "fiduciaryKid": "<kid that signed the request>",
  "requestHash": "<b64u SHA-256(JCS(Signed<ConsentRequest>))>",  // binds the exact notice + nonce
  "principal": { "pseudonym": "<b64u Ed25519 pk>" },
  "purposes": [ { "purposeId": "order-fulfilment", "dataCategories": ["pd:Name", "…"], "retention": "P1Y" } ],
  "notice": { "sha256": "…", "version": "3", "lang": "en" },
  "revocation": { "registryId": "…", "handle": "<b64u 32B>" },
  "escrow": { "keyId": "<threshold key id>" },
  "cmId": "blindconsent-demo-cm",
  "issuedAt": "…",
  "expiresAt": "…"
}
```

Constraints the SDK checks:

* every `purposeId` appears in the request;
* every `required` purpose is present;
* each purpose's `dataCategories` ⊆ the request's categories for that purpose;
* `retention` ≤ the requested retention;
* `issuedAt` falls in the request's validity window.

Signature tag: `BC1/sig/consent`, made with `psk(fid, n)`.

`handle = Hd("BC1/rev-handle", rsec(consentId))`.

### 6.4 `ConsentRecord` (counter-signed by F)

```jsonc
{
  "artefact": { /* ConsentArtefact */ },
  "principalSig": "<b64u>",
  "fiduciarySig": { "kid": "…", "value": "<b64u>" }
}
```

`fiduciarySig = sign(f_sign, "BC1/sig/countersign", { "artefactHash": b64u(H(JCS(artefact))), "principalSig": principalSig })`

The countersignature binds F to the exact terms the user approved. It gives F non-repudiation, and it gives F proof of consent under DPDP Act §6(10).

### 6.5 Consent anchor and escrow

```
salt        ← CSPRNG(32 B)
recordHash  = H(JCS(ConsentRecord))
c           = Hd("BC1/commit/consent", salt ‖ recordHash)              ; hiding + binding commitment
k           ← random ristretto255 scalar                                ; escrow randomness
escrowCt    = TEnc(PK_T, plaintext = JCS({ "record": ConsentRecord, "salt": b64u(salt) }),
                   aad = "BC1/escrow" ‖ c, randomness = k)              ; §9.2
escrowHash  = H(escrowCt.bytes)
```

TL leaf `consent-anchor`:

```jsonc
{ "type": "consent-anchor", "v": "bc1/log-entry",
  "body": { "commitment": "<b64u c>", "escrowHash": "<b64u>", "escrowKeyId": "…", "batch": 1832 } }
```

`AnchorProof` (W → F, delivered directly):

```jsonc
{
  "consentId": "…", "salt": "<b64u>", "escrowRandomness": "<b64u k>",
  "escrowCt": { /* §9.2 */ },
  "leafIndex": 4211, "inclusionProof": ["<b64u>", "…"], "sth": { /* Signed<STH> */ }
}
```

F's checks, all of which MUST pass:

1. `c` recomputes from `salt` and its own stored `ConsentRecord`.
2. Re-encrypting with `k` reproduces `escrowCt` byte for byte. This proves the escrow holds exactly this record (verifiable encryption by re-encryption).
3. The inclusion proof verifies against the STH.
4. The STH signature verifies, and the STH is consistent with the latest STH F has already seen (consistency proof from TL).

Revealing `k` to F is harmless: it only decrypts a ciphertext whose plaintext F already holds. Each `k` is used exactly once.

### 6.6 Revocation objects

`RevocationRequest` (W → RR, **unauthenticated**):

```jsonc
{ "v": "bc1/revocation", "registryId": "…", "secret": "<b64u rsec(consentId)>" }
```

Knowing the preimage is the authorisation. Only the holder of `rsec` can revoke, so a leaked fiduciary database (which contains `handle`) cannot be used to mass-revoke users' consents.

`RevocationReceipt` (signed by RR, tag `BC1/sig/revocation-receipt`). This is a promise, similar to an SCT; if RR breaks it, the receipt is proof of misbehaviour:

```jsonc
{ "v": "bc1/revocation-receipt", "registryId": "…", "handle": "<b64u>",
  "receivedAt": "…", "promisedEpoch": 1833 }
```

`RevocationRoot` (signed by RR, tag `BC1/sig/revocation-root`, logged in TL as `revocation-root`):

```jsonc
{ "v": "bc1/revocation-root", "registryId": "…", "epoch": 1833,
  "root": "<b64u SMT root>", "size": 912, "prevRoot": "<b64u>",
  "issuedAt": "…", "nextEpochBy": "…" }
```

### 6.7 `SignedTreeHead` (signed by TL, tag `BC1/sig/sth`)

```jsonc
{ "v": "bc1/sth", "logId": "…", "treeSize": 4212, "rootHash": "<b64u>", "timestamp": "…" }
```

### 6.8 `ProcessingNotice` / fiduciary messages (signed by F, tag `BC1/sig/fiduciary-message`)

```jsonc
{ "v": "bc1/fiduciary-message", "fid": "…", "pseudonym": "<b64u>", "consentId": "…"?,
  "kind": "processing-notice | marketing | withdrawal-ack | breach-notice",
  "body": "…", "createdAt": "…",
  "freshness": "<b64u wallet challenge>" }
```

Every F→W message MUST be signed. The `freshness` field echoes the wallet's inbox challenge (§10.7), which proves the message was produced after a known STH.

### 6.9 `EvidenceBundle` (signed by the pseudonym key, tag `BC1/sig/evidence`)

```jsonc
{
  "v": "bc1/evidence",
  "createdAt": "…",
  "consent":    { "record": { /* ConsentRecord */ }, "anchorProof": { /* §6.5 */ } },
  "withdrawal": { "secret": "<b64u rsec>", "receipt": { /* Signed<RevocationReceipt> */ },
                  "root": { /* Signed<RevocationRoot> */ }, "smtProof": { /* §8.4 */ },
                  "rootLogProof": { "leafIndex": 0, "inclusionProof": [], "sth": {} } },
  "observations": [ { "message": { /* Signed<FiduciaryMessage> */ },
                      "challenge": { "sth": { /* Signed<STH> */ }, "rand": "<b64u>" } } ],
  "statement": "free text from the user"
}
```

After signing, the wallet anchors `H(JCS(bundle))` in the TL as an `evidence-anchor` entry (through the CM). The resulting inclusion proof is attached to the exported file (`.bcevidence.json`). That gives the bundle a trusted **upper-bound timestamp**.

### 6.10 Dispute objects

`DisclosureRequest` (signed by the Board, `BC1/sig/disclosure-request`):

```jsonc
{ "v": "bc1/disclosure-request", "caseId": "DPB-2026-0042", "commitment": "<b64u c>",
  "reason": "Complaint under DPDP Act s.13/27", "requestedAt": "…", "nonce": "<b64u>" }
```

`DecryptionShare`:

```jsonc
{ "v": "bc1/decryption-share", "party": "cm" | "board", "keyId": "…",
  "D": "<b64u point>", "proof": { "c": "<b64u scalar>", "s": "<b64u scalar>" },
  "requestHash": "<b64u>" }
```

TL leaf `disclosure-event`, which MUST be logged **before** the CM releases its share:

```jsonc
{ "type": "disclosure-event", "body": { "caseId": "…", "commitment": "…",
  "requestHash": "…", "approvedAt": "…", "approvedBy": "<operator role id>" } }
```

---

## 7. Transparency log (RFC 6962 / RFC 9162-style)

* **Leaf data:** `leafBytes = JCS(LogEntry)`, where `LogEntry = { type, v: "bc1/log-entry", body }`.
  `type ∈ { consent-anchor, revocation-root, directory-entry, threshold-key, disclosure-event, evidence-anchor }`.
* **Hashing** (RFC 6962 §2.1): `leafHash = SHA-256(0x00 ‖ leafBytes)`, `nodeHash = SHA-256(0x01 ‖ left ‖ right)`. The Merkle Tree Hash, inclusion proofs (`PATH`) and consistency proofs (`PROOF`) follow RFC 6962 §2.1.1–2.1.2. Verification follows RFC 9162 §2.1.3.2 and §2.1.4.2.
* **Integration:** append requests are sequenced and integrated in batches (at most 1 s, or after each `POST /v1/entries` batch). Each integration produces a new STH. There is no maximum-merge-delay promise: inclusion is immediate.
* **Submitters:** only allow-listed keys can append (CM, RR, Board). Each append request is signed with tag `BC1/sig/log-submit`. Reads are public.
* **Duplicates:** an identical `leafBytes` is rejected (`409`), and the existing index is returned.
* **Monitoring:** clients (SDK, wallet, Board view) MUST store the last STH they verified. For every newer STH they MUST verify a consistency proof against it. A failed consistency check is a **fork alarm**: the SDK fails closed, and the wallet and Board view raise a visible alert. Witness co-signing of STHs is a stretch goal (M8).

API (public reads):

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/v1/sth` | Latest `Signed<STH>` |
| `GET` | `/v1/proof/consistency?first=&second=` | Consistency proof |
| `GET` | `/v1/proof/inclusion?index=&treeSize=` | Inclusion proof by index |
| `GET` | `/v1/proof/inclusion-by-hash?leafHash=&treeSize=` | By hash (used only for public entry types) |
| `GET` | `/v1/entries?start=&end=&type=` | Entries (paged, at most 1000) |
| `POST` | `/v1/entries` | Signed append (submitters only) |

---

## 8. Revocation registry

### 8.1 Why a sparse Merkle tree

The registry has to provide three things:

* compact, signed commitments to the revoked set, so they can be logged in the TL and equivocation becomes detectable;
* **membership proofs**, used in dispute evidence ("handle `h` was revoked by epoch `e`");
* **non-membership proofs** for light clients.

A sparse Merkle tree (SMT) keyed by the 256-bit handle provides all three, using only hashes. An RSA or bilinear accumulator would need trusted setup or pairing libraries. See [ADR-0007](adr/0007-revocation-design.md).

### 8.2 SMT definition

* Depth 256. Key = `handle` (32 B). The path is the key's bits, most significant first; `0` = left.
* `EMPTY_256 = 0^32`, and `EMPTY_d = SHA-256(0x01 ‖ EMPTY_{d+1} ‖ EMPTY_{d+1})` for d = 255 … 0.
* A leaf at a revoked key is `SHA-256(0x00 ‖ "BC1/smt-leaf" ‖ handle ‖ u64be(epoch))`. Here `epoch` is the epoch in which the handle was first inserted. A handle is never removed and never re-inserted.
* An internal node is `SHA-256(0x01 ‖ left ‖ right)`.
* The root is the node at depth 0. The empty set's root is `EMPTY_0`.

### 8.3 Epochs

* RR collects valid revocations during an epoch of length **Δ** (`RR_EPOCH_MS`: 5 000 in the demo, 60 000 by default).
* At epoch close, RR inserts the pending handles, computes the new root, signs a `RevocationRoot` with `issuedAt = now` and `nextEpochBy = now + Δ`, appends it to the TL, and publishes it.
* **Liveness:** RR MUST publish a root every Δ, even when nothing changed. These empty-epoch roots are the **heartbeat** that lets the SDK distinguish "nothing revoked" from "registry unreachable".
* **Monotonicity:** `epoch` increases by exactly 1 each time, and `prevRoot` chains the roots together.

### 8.4 Proof format

```jsonc
{ "key": "<b64u handle>", "leaf": { "epoch": 1833 } | null,   // null ⇒ non-membership proof
  "bitmap": "<b64u 32B: bit d = 1 ⇔ sibling at depth d is non-default>",
  "siblings": ["<b64u>", "…"] }                                // only the non-default siblings, depth-ordered
```

### 8.5 SDK synchronisation: privacy-preserving full mirror

The fiduciary **never asks about a specific handle**. If it did, the RR (that is, the CM) would learn which handles belong to which fiduciary and could link them at revocation time, breaking G1. Instead:

1. Every `s` seconds (`SDK_SYNC_MS`; MUST be ≤ S/3), the SDK fetches `GET /v1/registry/roots/latest` → `{ Signed<RevocationRoot>, TL inclusion proof, Signed<STH> }`.
2. If `epoch > localEpoch`, it fetches `GET /v1/registry/delta?fromEpoch=localEpoch` → `[(handle, epoch)…]` and inserts these into its local SMT mirror.
3. It recomputes the root. It MUST equal the signed root. If not → **equivocation alarm** and fail closed.
4. It verifies the root's TL inclusion and the STH consistency (§7). It persists `(epoch, root, issuedAt)`.

Cost: O(#revocations) storage at each fiduciary (32 B + 8 B per handle). M8 benchmarks this against a k-anonymous bucket mode, where the SDK downloads SMT subtrees by a 12-bit handle prefix. Bucket mode is an optional, documented trade-off.

---

## 9. Threshold escrow and disclosure (2-of-2)

### 9.1 Key ceremony

* The CM generates `x_C`, and `PK_C = x_C·G`. The Board generates `x_B`, and `PK_B = x_B·G`. `G` is the ristretto255 base point.
* Each party publishes its public key with a **proof of possession**: a Schnorr signature over its own public key and the ceremony transcript, made with tag `BC1/pop` (§9.3). This prevents rogue-key attacks such as `PK_B = X − PK_C`.
* `PK_T = PK_C + PK_B`, and `keyId = b64u(Hd("BC1/tkey", enc(PK_C) ‖ enc(PK_B)))[0..16]`.
* The ceremony transcript `{ PK_C, PK_B, pops, keyId, createdAt }` is logged in the TL as a `threshold-key` entry. Wallets accept only `keyId`s that appear in the TL.

### 9.2 Threshold ElGamal KEM + AEAD (`TEnc`)

```
TEnc(PK_T, m, aad; k):
    E   = k·G
    Z   = k·PK_T
    okm = HKDF-SHA256(ikm = enc(Z), salt = enc(E) ‖ enc(PK_T), info = "BC1/kem/v1" ‖ keyId, L = 56)
    key = okm[0..32], nonce = okm[32..56]
    ct  = XChaCha20-Poly1305(key, nonce).encrypt(m, aad)
    return { "v": "bc1/escrow", "keyId", "E": b64u(enc(E)), "ct": b64u(ct) }
```

The nonce is derived deterministically. This is safe because `key` is unique per fresh `k`; `k` is drawn uniformly at random and never reused. `escrowCt.bytes` is defined as `JCS(escrowCt)`.

Decryption needs `Z = x_C·E + x_B·E`:

```
share_i = x_i·E          ; i ∈ {C, B}
Z       = share_C + share_B
```

### 9.3 Proofs

* **DLEQ (Chaum–Pedersen, Fiat–Shamir)** proves `log_G(PK_i) = log_E(share_i)`:

  ```
  r ← random scalar; A1 = r·G; A2 = r·E
  c = H2S("BC1/dleq", enc(G) ‖ enc(PK_i) ‖ enc(E) ‖ enc(share_i) ‖ enc(A1) ‖ enc(A2) ‖ requestHash)
  s = r + c·x_i
  verify: s·G == A1 + c·PK_i  and  s·E == A2 + c·share_i   (A1, A2 recomputed; check c)
  ```

  Here `H2S(tag, x) = LE(H512(UTF8(tag) ‖ 0x00 ‖ x)) mod ℓ`, which is the RFC 9496 wide reduction.

  Binding `requestHash` stops a share produced for one case from being replayed in another.
* **PoP** is a Schnorr signature over ristretto255 under the same Fiat–Shamir transform, with tag `BC1/pop`.
* An incorrect share fails its DLEQ check, and the misbehaving party is identified. Without DLEQ, AEAD would only report "decryption failed" and could not attribute blame.

### 9.4 Disclosure procedure

1. A Board officer, in the Board view, signs a `DisclosureRequest` for commitment `c`. The request is submitted to the CM (`POST /v1/disclosures`).
2. The CM operator reviews it in the CM view. The approval policy: the Board signature is valid, `caseId` is present, the escrow exists, and the request is not a duplicate.
3. On approval, the CM **first** appends a `disclosure-event` to the TL ("log before release"). It then computes `share_C` with its DLEQ proof and releases them to the Board.
4. The Board view fetches the escrow ciphertext (`GET /v1/escrow/{c}`). It MUST verify the TL inclusion proof of the matching `disclosure-event` **before** it combines any shares; an honest Board therefore never takes part in an unlogged disclosure. It then computes `share_B` **locally in the browser**, verifies both DLEQ proofs, combines the shares, and decrypts. It then checks that `c` recomputes from the plaintext's `salt` and `record`, and that `H(escrowCt) = escrowHash` in the TL leaf. Finally it displays the record and the verification report.
5. Wallets watch the TL for `disclosure-event` entries. They download all of these entries, which are few, so watching leaks nothing. If one matches a commitment the wallet holds, the user is notified.

With only one share, decryption is computationally infeasible under the CDH assumption in ristretto255. The UI shows this case as "1 of 2 shares — cannot decrypt".

---

## 10. Protocol flows

The sequence diagrams are in [architecture.md §5](architecture.md#5-key-flows-sequence-diagrams).

### 10.1 Wallet onboarding

1. W generates `entropy` and shows the mnemonic for backup. It derives `auth_sk`.
2. `POST /v1/accounts { authPk, pop }`, where `pop = sign(auth_sk, "BC1/sig/account-pop", { authPk, cmId })`. No PII is collected.
3. Session: `POST /v1/auth/challenge { authPk }` → `{ challenge, expiresAt }`. Then `POST /v1/auth/session { authPk, challenge, sig }`, signed with tag `BC1/sig/cm-auth`, returns a bearer token: 256-bit random, stored as SHA-256 on the server, 15-minute TTL.
4. W downloads the directory snapshot (§6.1) and the `threshold-key` entries, and verifies both against the TL.

### 10.2 Give consent

1. F → W, out of band: a QR code or deep link carrying `{ fid, requestUrl }`. W fetches `Signed<ConsentRequest>` directly from F. The CM is not involved.
2. W verifies F's signature using the directory, checks `expiresAt`, and shows the notice. The user chooses which optional purposes to include.
3. W generates `consentId`, derives `psk(fid, 0)`, `rsec` and `handle`, builds the `ConsentArtefact`, and signs it.
4. `W → F: POST {base}/consents { artefact, principalSig }`.
   The SDK verifies:
   * signatures;
   * the request is one F issued, is unexpired, and its `nonce` is unused;
   * subset rules (§6.3);
   * `fid` is F's own fid.

   It stores the record with status `PENDING_ANCHOR` and returns `fiduciarySig`.
5. W computes `c`, `escrowCt` and `escrowHash`. It sends `POST /v1/anchors { commitment, escrowCt, escrowHash }` to the CM, authenticated, with the body padded to 4 KiB buckets. The CM stores the escrow ciphertext under `c`, batches the anchors of the current epoch (shuffled), and appends them to the TL. It returns `{ leafIndex, inclusionProof, sth }`.
6. `W → F: POST {base}/consents/{consentId}/anchor AnchorProof`. The SDK runs the checks in §6.5 and sets status `ACTIVE`. It returns a signed `AnchorAck`.
7. W updates its encrypted vault (§10.6).

### 10.3 Process (the SDK gate)

`gate.check({ consentId, purposeId, dataCategories, now })` evaluates the rules **in this order** and returns the first failing reason:

| # | Check | Deny reason |
|---|-------|-------------|
| 1 | The SDK is initialised and its state is readable | `DENY_INTERNAL` |
| 2 | A record exists for `consentId` | `DENY_NO_CONSENT` |
| 3 | Both signatures verify; the artefact's `fid` is this fiduciary | `DENY_INVALID_CONSENT` |
| 4 | Status is `ACTIVE` (anchored) | `DENY_NOT_ANCHORED` |
| 5 | `now < artefact.expiresAt` | `DENY_EXPIRED` |
| 6 | `purposeId` was consented | `DENY_PURPOSE` |
| 7 | `dataCategories` ⊆ the consented categories for that purpose | `DENY_CATEGORY` |
| 8 | A verified `RevocationRoot` exists, with `now − issuedAt ≤ S` and the root's TL inclusion verified | `DENY_STALE_ROOT` |
| 9 | `handle ∉` the local SMT mirror at that root | `DENY_REVOKED` |
| 10 | The F-side withdrawal fast-path flag is not set | `DENY_WITHDRAWN` |
| — | All checks pass | `ALLOW` |

* Any exception → `DENY_INTERNAL`. The gate **never** returns `ALLOW` on an error path.
* Every decision is appended to a hash-chained local decision log: `entry_i.prev = H(entry_{i−1})`. The fiduciary dashboard view reads from this log.

### 10.4 Withdraw

1. The user taps *Withdraw*. W sends `POST /v1/registry/revocations { secret: rsec(consentId) }` over a **separate, unauthenticated connection**, after a random delay of 0–2 s, so the revocation is not correlated with the user's session. The response is `Signed<RevocationReceipt>`.
2. Fast path, best-effort: W sends a signed withdrawal notice to `POST {base}/consents/{consentId}/withdraw`. A compliant F sets the withdrawn flag immediately. Enforcement **never depends on this step**.
3. At epoch close, RR includes `handle` and publishes the new root to the TL (§8.3).
4. W fetches the root and an SMT **membership proof** for `handle`, together with the root's TL inclusion proof. These are stored as withdrawal evidence. If `handle` is missing at `promisedEpoch`, W raises a *registry misbehaviour* alert; the receipt is the proof.
5. The SDK's next sync applies the delta. From then on, `gate.check` → `DENY_REVOKED`.

### 10.5 Expiry and renewal

When `expiresAt` passes, the gate denies with `DENY_EXPIRED`. Renewal is a fresh consent: a new `consentId` and a new handle. The SDK MAY delete expired records after their retention period ends.

### 10.6 Vault backup

* W keeps a single vault snapshot: all records, receipts and proofs.
* The plaintext is padded to a multiple of 16 KiB, then encrypted with `vault_k`. The AAD is `"BC1/vault" ‖ accountId ‖ u32(version)`, and a random 24 B nonce is used.
* The upload is `PUT /v1/vault` with `If-Match: version`. The CM keeps the last 5 versions.
* Because there is a single padded blob, the CM learns only a coarse size bucket, not the number of consents.

### 10.7 Inbox and fiduciary messages (evidence collection)

1. W fetches the latest STH and computes `challenge = Hd("BC1/inbox-challenge", rootHash ‖ rand(16))`.
2. `GET {base}/inbox?pseudonym=…&challenge=…`, authenticated by a pseudonym signature (`BC1/sig/inbox-auth`) over `{ challenge, ts }`.
3. F returns `Signed<FiduciaryMessage>[]` with `freshness = challenge`.
4. Each message is therefore **lower-bounded** in time: it was created after the STH. When the wallet later anchors evidence in the TL, the message is also **upper-bounded**.

### 10.8 Dispute

1. W detects a fiduciary message that arrived after the withdrawal with a lower bound past `revokedRoot.issuedAt + S + ε`. It flags this as a *suspected violation*.
2. The user exports an `EvidenceBundle` (§6.9), which W anchors in the TL. The user then either shares the file through the OS share sheet, or files it with the Board: `POST /v1/complaints { ct }`, where `ct = TEnc` to the Board's complaint key `x_BC` with a single share, so the CM relays it without being able to read it.
3. In the Board view, the officer imports the bundle and gets an automatic verification report (§13, P5/P8). If needed, the officer then runs the disclosure procedure (§9.4) to get the **escrowed authoritative record**. That record is independent of the user's copy and cannot be altered by the user or by F.

### 10.9 Recovery

On a new device, the user enters the mnemonic. W re-derives `auth_sk` and `vault_k` and downloads and decrypts the vault. If the vault is unavailable, W can still re-derive the pseudonym for any `(fid, n)` and `rsec` for any known `consentId`.

---

## 11. Timing parameters and the enforcement bound

| Symbol | Env var | Demo | Default | Meaning |
|--------|---------|------|---------|---------|
| Δ | `RR_EPOCH_MS` | 5 s | 60 s | Registry epoch length |
| S | `SDK_MAX_ROOT_STALENESS_MS` | 15 s | 180 s | Maximum age of the root the gate accepts |
| s | `SDK_SYNC_MS` | 3 s | 30 s | SDK poll interval (≤ S/3) |
| ε | `MAX_CLOCK_SKEW_MS` | 2 s | 5 s | Tolerated clock skew |

**Theorem (bounded enforcement, informal).** Assume:

* (a) RR is live, so a revocation received at `t` is in every root with `issuedAt ≥ t + Δ`;
* (b) the SDK accepts only roots with `issuedAt ≥ τ − S` (checked against its clock, with skew at most ε);
* (c) the SDK verifies roots as in §8.5.

Then every `gate.check` at `τ ≥ t + Δ + S + ε` uses a root that contains `handle`, and returns `DENY_REVOKED`. Under the demo parameters the bound is **22 s**.

If RR is not live, the gate eventually fails with `DENY_STALE_ROOT`. Either way, processing stops by `t + Δ + S + ε`. The TLA+ model (M9) checks this as invariant `BoundedEnforcement`.

---

## 12. Leakage profile

| Party | Learns | Does **not** learn |
|-------|--------|-------------------|
| CM (honest-but-curious) | Account public key; login times; number and timing of anchor submissions; vault size bucket; that a complaint was filed; revocation handles (unlinked to accounts if the network layer is anonymous); IP metadata (out of scope) | Fiduciary identities; purposes; pseudonyms; record contents; who a complaint names |
| Revocation Registry | Handles and revocation times | Which fiduciary or user a handle belongs to |
| TL / public | Commitments, escrow hashes, revocation roots, directory, disclosure events | Any link between commitments and users or fiduciaries |
| Fiduciary F_j | Its own pseudonym for the user; full consent records with that user; when the user withdraws | The user's pseudonyms at other fiduciaries; the user's CM account |
| F_i + F_j colluding | Their own records | Anything that links their pseudonyms through BC1 data (data-layer PII is out of scope) |
| CM + F_j colluding | Can link CM account ↔ pseudonym at F_j via anchor timing and the commitment | Other fiduciaries of the same user (unless more fiduciaries collude) |
| Board alone | Public TL data; bundles users choose to submit | Escrowed records (needs the CM share) |

The stretch goal (M8+, [ADR-0012](adr/0012-anonymous-credentials-stretch.md)) is anonymous submission tokens, using RFC 9497 VOPRF or BBS. These would unlink anchor and complaint submissions from CM accounts, removing the "number and timing per account" leakage.

---

## 13. Security properties

These are informal statements. Their formal treatment is planned in M9: TLA+ for P5–P7, and an optional ProVerif/Tamarin model for P1–P4, P8 and P9.

| ID | Property | Mechanism | Assumptions |
|----|----------|-----------|-------------|
| P1 | Cross-fiduciary unlinkability (consent layer) | HKDF-PRF pseudonyms; random `consentId`, handles, salts and `k` | HKDF is a PRF; no data-layer PII; no network metadata |
| P2 | CM blindness | F identity appears only inside AEAD ciphertexts; direct W↔F channel; full directory download; full-mirror registry sync | AEAD IND-CCA; CDH in ristretto255 |
| P3 | Consent authenticity | Pseudonym signature over the artefact, bound to `requestHash` | Ed25519 EUF-CMA |
| P4 | Fiduciary non-repudiation | Countersignature plus TL anchor | Ed25519 EUF-CMA; TL append-only |
| P5 | Bounded fail-closed enforcement | Epoch heartbeat roots, freshness bound S, gate order (§10.3) | RR live **or** the SDK fails closed; clocks within ε |
| P6 | Revocation non-equivocation | Signed roots logged in the TL; SDK recomputes the root; STH consistency | At least one honest monitor or gossip path; SHA-256 collision resistance |
| P7 | Log tamper evidence | RFC 6962 Merkle proofs plus signed STHs | SHA-256 collision resistance; clients persist STHs |
| P8 | Accountable 2-of-2 disclosure | Threshold KEM, DLEQ, PoP; logged before release | CDH; DLEQ soundness (ROM); CM follows the logging policy (deviation is detectable) |
| P9 | Replay resistance | Request `nonce` and expiry; `consentId` uniqueness; handle revocation; epoch monotonicity; per-tag domain separation | — |
| P10 | Escrow correctness | F re-encrypts with `k` (§6.5) | Deterministic `TEnc` given `k` |

---

## 14. Standards alignment

### 14.1 ISO/IEC TS 27560:2023 (consent record information structure)

| TS 27560 concept | BC1 field |
|------------------|-----------|
| Record identifier | `consentId` |
| PII principal identifier | `principal.pseudonym` (pseudonymous by design) |
| PII controller | `fid` + directory entry |
| Purpose(s) | `purposes[].purposeId`, `dpvPurpose` |
| PII categories | `purposes[].dataCategories` (W3C DPV `pd:` terms where possible) |
| Notice / privacy statement reference | `notice.uri`, `notice.sha256`, `notice.version`, `notice.lang` |
| Legal basis | consent (implicit in `v = bc1/consent`) |
| Consent timestamp, expiry | `issuedAt`, `expiresAt` |
| Storage/retention | `purposes[].retention` |
| Events (given, withdrawn) | consent anchor and revocation root in the TL |
| Signatures / integrity | `principalSig`, `fiduciarySig`, TL inclusion |

The team MUST check this mapping against the purchased standard text before the final report. The table is based on the publicly available description of TS 27560 and on W3C DPV community material.

### 14.2 DPDP Act 2023 / DPDP Rules 2025

[architecture.md §8](architecture.md#8-regulatory-alignment-dpdp) has the requirement-by-requirement mapping.

---

## 15. Registry of domain-separation tags

| Tag | Use |
|-----|-----|
| `BC1/wallet-master` | HKDF-Extract salt |
| `BC1/cm-auth-ed25519`, `BC1/vault-key`, `BC1/pseudonym-ed25519`, `BC1/revocation-secret` | HKDF-Expand info |
| `BC1/sig/consent-request` · `consent` · `countersign` · `anchor-ack` · `withdraw-notice` | Consent flow |
| `BC1/sig/revocation-receipt` · `revocation-root` | Registry |
| `BC1/sig/sth` · `log-submit` | Transparency log |
| `BC1/sig/directory-entry` · `account-pop` · `cm-auth` | CM |
| `BC1/sig/fiduciary-message` · `inbox-auth` · `evidence` | Evidence |
| `BC1/sig/disclosure-request` | Board |
| `BC1/commit/consent` · `BC1/rev-handle` · `BC1/inbox-challenge` · `BC1/tkey` · `BC1/smt-leaf` | Hashes |
| `BC1/kem/v1` · `BC1/escrow` · `BC1/vault` | Encryption |
| `BC1/dleq` · `BC1/pop` | Zero-knowledge proofs |

---

## 16. Test vectors (deliverable of M1)

`packages/crypto/test-vectors/*.json` will contain the following. The research notebooks also verify them in Python (`cryptography` and `pynacl`) as an independent cross-implementation check.

1. HKDF derivations from a fixed mnemonic: auth key, vault key, and pseudonyms for `(shopkart, 0)`, `(shopkart, 1)` and `(healthplus, 0)`.
2. Ed25519 signatures per tag over fixed objects. JCS edge cases: Unicode, key ordering, number formatting.
3. RFC 6962 Merkle roots and inclusion and consistency proofs, using the Certificate Transparency reference test vectors (with the tree sizes and expected roots from the CT reference implementation).
4. SMT roots and proofs for 0, 1, 2 and 1 000 handles, including neighbouring keys that share a 255-bit prefix.
5. `TEnc` with fixed `k`, DLEQ proofs with fixed `r`, and share combination.
6. Negative vectors: non-canonical signature `S`, small-order public key, non-canonical scalar and point, tampered AAD, wrong tag.

---

## 17. Open questions (to resolve during M1–M3)

1. Is the 15-minute session token acceptable, or should every wallet request instead be signed in the style of RFC 9421 HTTP Message Signatures?
2. Should SDK decision-log heads be anchored periodically in the TL, giving fiduciary-side accountability? This is a stretch goal for M8.
3. Witness co-signing of STHs by the Board (M8 stretch).
4. Directory governance: in reality, fiduciary registration would involve the Board. In the prototype, the CM operator registers fiduciaries and every entry is TL-logged.
