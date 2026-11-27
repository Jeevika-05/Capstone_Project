# BlindConsent — Threat Model

| | |
|---|---|
| **Status** | Draft for approval (Phase A) |
| **Method** | System decomposition → trust boundaries → attacker models → STRIDE per element → mitigations → residual risks |
| **Owner** | Cybersecurity lead (see [milestones.md](milestones.md)) |
| **Related** | [protocol-spec.md](protocol-spec.md) §12–§13 (leakage, properties) · [architecture.md](architecture.md) |

---

## 1. Assets

| ID | Asset | Security need |
|----|-------|---------------|
| A1 | The fact that user U has a relationship with fiduciary F | Confidentiality from the CM, the TL and other fiduciaries |
| A2 | Consent records (terms, purposes, notice hash) | Integrity, authenticity, non-repudiation; confidentiality from the CM |
| A3 | Withdrawal state of a consent | Integrity, timeliness (availability), non-equivocation |
| A4 | Wallet seed / pseudonym keys / revocation secrets | Confidentiality, integrity |
| A5 | Server signing keys (CM, RR, TL, fiduciary) and escrow shares `x_C`, `x_B` | Confidentiality |
| A6 | Transparency-log history | Integrity (append-only), consistency across observers |
| A7 | Escrowed records and complaints | Confidentiality unless both CM and Board cooperate; integrity |
| A8 | Synthetic customer data at fiduciaries (stands in for real personal data) | Processed only under valid consent |
| A9 | Dashboard accounts and sessions | Authentication, authorisation |

---

## 2. Trust boundaries

```mermaid
flowchart LR
    subgraph TB1["TB1 · User device"]
        W[Wallet + secure store]
    end
    subgraph TB2["TB2 · CM operator"]
        CM[cm-server + RR]
        CMDB[(bc_cm)]
    end
    subgraph TB3["TB3 · Log operator"]
        TL[transparency-log]
        TLDB[(bc_tlog)]
    end
    subgraph TB4["TB4 · Each fiduciary"]
        F[fiduciary backend + SDK]
        FDB[(bc_fiduciary)]
    end
    subgraph TB5["TB5 · Board officer browser"]
        B[Board view + x_B]
    end
    NET{{"TB0 · Network (untrusted)"}}
    W --- NET --- CM
    NET --- TL
    NET --- F
    NET --- B
    CM --- CMDB
    TL --- TLDB
    F --- FDB
```

Every arrow that crosses TB0 is untrusted. **Every BC1 object that crosses a boundary is signed** (or AEAD-protected) and is validated with strict zod schemas at the receiver.

---

## 3. Attacker models

| ID | Attacker | Capabilities | Goals |
|----|----------|--------------|-------|
| **AM1** | Honest-but-curious CM | Sees everything it receives and stores, plus its logs; follows the protocol | Learn which fiduciaries each user uses (break G1) |
| **AM2** | Malicious CM / Registry | Deviates arbitrarily: drops, delays or withholds revocations; equivocates roots; forges receipts; leaks its escrow share; approves disclosures without logging | Break enforcement (G2) or accountability (G3); profile users |
| **AM3** | Malicious fiduciary | Full control of its own backend; may modify or bypass the SDK; may lie in its messages; knows its own users' pseudonyms and records | Process after withdrawal; forge or extend consent; deny having accepted a consent |
| **AM4** | Colluding fiduciaries F_i, F_j | Pool all consent-layer data | Link the same user across companies |
| **AM5** | CM + fiduciary collusion | Union of AM1/AM2 and AM3 | Link the user's CM account to pseudonyms; suppress revocations for a chosen fiduciary |
| **AM6** | Network attacker (Dolev–Yao) | Read, modify, replay and inject messages on TB0; serve stale data | Replay old consents or roots; forge consents; block revocation propagation |
| **AM7** | Database breach | Read (and possibly write) `bc_cm`, `bc_tlog` or `bc_fiduciary` | Learn user–fiduciary relationships; tamper with the log; mass-revoke |
| **AM8** | Malicious or compromised log operator | Rewrite history; fork views (split-view) | Hide anchors or revocation roots from some observers |
| **AM9** | Malicious Board insider | Holds `x_B` and the Board signing key | Decrypt records without the CM; perform silent mass disclosure |
| **AM10** | Malicious user | Controls their own wallet | File false complaints; repudiate their own consent; frame a fiduciary |
| **AM11** | Device thief / malware on phone | Access to the unlocked device or to secure storage | Steal the seed; withdraw or give consent as the user |

---

## 4. STRIDE analysis

The code `S/T/R/I/D/E` is the STRIDE category. `M-xx` refers to the mitigation catalogue in §5.

### 4.1 Wallet (TB1)

| # | Cat. | Threat | Mitigation |
|---|------|--------|------------|
| W1 | S | A fake fiduciary obtains consent by impersonating a real one (phishing QR) | M-01 |
| W2 | T | The notice text shown differs from what F later claims | M-02 |
| W3 | I | Seed exfiltration from device storage | M-03 |
| W4 | I | Wallet traffic reveals to the CM which fiduciaries the user contacts | M-04 |
| W5 | D | Loss of the device or its data | M-05 |
| W6 | E | A malicious deep link triggers consent without user interaction | M-06 |

### 4.2 CM server + Revocation Registry (TB2)

| # | Cat. | Threat | Mitigation |
|---|------|--------|------------|
| C1 | I | CM infers fiduciary identity from stored data | M-07 |
| C2 | I | CM infers fiduciary identity from the revocation-check traffic of fiduciaries | M-08 |
| C3 | I | CM correlates the timing of the anchor, revocation and vault update for one user | M-09; residual R2 |
| C4 | T | RR withholds a revocation from some fiduciaries (equivocation) or delays it | M-10 |
| C5 | R | RR denies having received a revocation | M-11 |
| C6 | D | RR stops publishing roots (DoS) to keep stale data "valid" | M-12 |
| C7 | S | Anyone mass-revokes users' consents using handles leaked from a fiduciary DB | M-13 |
| C8 | T | CM swaps or alters escrow ciphertexts | M-14 |
| C9 | E | CM decrypts escrowed records alone | M-15 |
| C10 | E | Broken access control on vault, complaints or admin APIs (IDOR, missing role checks) | M-16 |
| C11 | D | Request flooding (anchors, accounts, revocations) | M-17 |
| C12 | I | Logs leak personal data or metadata | M-18 |

### 4.3 Transparency log (TB3)

| # | Cat. | Threat | Mitigation |
|---|------|--------|------------|
| L1 | T | Rewriting or deleting historical leaves (including direct DB edits) | M-19 |
| L2 | S/T | Split-view: different STHs shown to different clients | M-20 |
| L3 | S | Unauthorised parties append garbage | M-21 |
| L4 | I | Log entries reveal user–fiduciary links | M-22 |

### 4.4 Fiduciary + SDK (TB4)

| # | Cat. | Threat | Mitigation |
|---|------|--------|------------|
| F1 | S | Forged consent: wrong signature, another fiduciary's consent, edited purposes | M-23 |
| F2 | T | Replay of a withdrawn or expired consent; replay of a consent request | M-24 |
| F3 | T | A stale or rolled-back revocation root is fed to the SDK | M-25 |
| F4 | D | The registry or TL is unreachable | M-26 (fail-closed) |
| F5 | E | The fiduciary bypasses the SDK and processes anyway | M-27 (detection + accountability) |
| F6 | R | The fiduciary denies having accepted the consent or its terms | M-28 |
| F7 | I | The fiduciary links users across companies through consent data | M-29 |
| F8 | T | A gate bug returns ALLOW on an error path | M-30 |
| F9 | I | A fiduciary DB breach exposes revocation handles or records | M-13, M-31 |

### 4.5 Dashboard and Board client (TB5)

| # | Cat. | Threat | Mitigation |
|---|------|--------|------------|
| B1 | S | Session hijacking, CSRF, XSS | M-32 |
| B2 | E | A fiduciary admin views another tenant's data, or an operator acts as the Board | M-16 |
| B3 | I | The Board key share leaks via the server | M-33 |
| B4 | E | Board insider attempts mass disclosure | M-15, M-34 |
| B5 | R | CM approves a disclosure without logging it | M-34 |
| B6 | T | A forged evidence bundle (AM10 framing a fiduciary) | M-35 |

---

## 5. Mitigation catalogue

| ID | Mitigation | Spec ref | Verified by (M8 red-team test ID) |
|----|-----------|----------|-----------------------------------|
| M-01 | Consent requests MUST be signed by a key in the TL-logged directory; the wallet shows the verified display name and `fid`; unknown keys → hard error | §6.1–6.2 | RT-FORGE-REQ |
| M-02 | `requestHash` and `notice.sha256` are bound into the user-signed artefact | §6.3 | RT-NOTICE-SWAP |
| M-03 | Seed held in `expo-secure-store` (Keychain / Android Keystore-backed); biometric gate for withdraw/export (stretch); mnemonic shown once | §5 | manual checklist |
| M-04 | Direct W↔F channel; full directory download; the CM is never contacted per fiduciary | §6.1, §10.2 | RT-BLIND-TRAFFIC |
| M-05 | Encrypted, padded vault backup + deterministic re-derivation from the mnemonic | §10.6, §10.9 | unit tests |
| M-06 | Deep links only *open* a request; approval always needs an explicit user action on the review screen | §10.2 | wallet UI test |
| M-07 | The CM stores only AEAD ciphertext, commitments, threshold-encrypted escrow and random handles; anchors are not stored against accounts; padding | §6.5, §10.6 | **RT-BLIND-DB** (DB + log scan) |
| M-08 | The SDK mirrors the whole revoked set (delta sync); it never queries a specific handle | §8.5 | RT-BLIND-SDK (server request-log assertion) |
| M-09 | Revocations go over an unauthenticated, delayed, separate connection; anchors are batched and shuffled per epoch; vault updates are delayed | §10.4, §10.2 | documented; partially testable |
| M-10 | Signed roots logged in the TL; the SDK recomputes each root from the deltas; STH consistency checks; the wallet verifies inclusion of its own handle | §8.3–8.5 | RT-EQUIVOCATE |
| M-11 | Signed `RevocationReceipt` with `promisedEpoch` | §6.6 | RT-WITHHOLD |
| M-12 | Heartbeat roots every Δ; the SDK freshness bound S ⇒ `DENY_STALE_ROOT` | §8.3, §11 | **RT-STALE-ROOT** |
| M-13 | Revocation requires the preimage `rsec` (never sent to the fiduciary until a dispute), not the handle | §6.6 | RT-MASS-REVOKE |
| M-14 | `escrowHash` in the TL leaf; AAD binds `c`; the fiduciary verifies re-encryption with `k` | §6.5 | RT-ESCROW-SWAP |
| M-15 | 2-of-2 threshold KEM; PoP at key ceremony; DLEQ-verified shares | §9 | RT-THRESHOLD (single share fails; rogue-key rejected; bad share attributed) |
| M-16 | Role-based authorisation on every admin route; tenant scoping in demo-fiduciary; deny-by-default route guard; authorisation tests per route | arch §7.1 | RT-AUTHZ |
| M-17 | `@fastify/rate-limit` per route class; body-size limits; optional proof-of-work for account creation | arch §7.1 | RT-RATE |
| M-18 | pino redaction; no bodies, no client IPs in cm-server logs; synthetic data only | arch §7.1 | RT-BLIND-DB (log part) |
| M-19 | RFC 6962 proofs; clients persist STHs and verify consistency; DB trigger blocks UPDATE/DELETE; the app role lacks the privileges | §7 | **RT-TAMPER-LOG** |
| M-20 | Clients cross-check STHs (SDK ↔ Board monitor); stretch: witness co-signature by the Board | §7 | RT-SPLIT-VIEW (simulated) |
| M-21 | Append requires a signature from an allow-listed submitter | §7 | RT-LOG-AUTH |
| M-22 | Leaves hold only hiding commitments, hashes and public roots | §6.5, §7 | review |
| M-23 | Strict Ed25519 verification of both signatures; `fid` must equal self; subset rules; strict zod schemas (unknown fields rejected) | §6.3–6.4, §10.3 | **RT-FORGE-CONSENT** (bad sig, other fid, edited purpose, extra field, non-canonical sig) |
| M-24 | Request nonce single-use + expiry; `consentId` unique; per-consent handle revocation | §6.2, §10.3 | **RT-REPLAY** (old consent, old request, cross-fiduciary) |
| M-25 | Epoch monotonicity; the root must be TL-included and fresher than S; prevRoot chain | §8.5, §10.3 | **RT-STALE-ROOT**, RT-ROLLBACK |
| M-26 | Any sync failure leaves the old root in place, which ages past S ⇒ DENY | §10.3 | RT-STALE-ROOT |
| M-27 | Signed fiduciary messages with freshness challenge; evidence bundle; TL timestamps; threshold disclosure; Board report | §6.8–6.9, §10.7–10.8 | **RT-ROGUE** (e2e) |
| M-28 | Fiduciary countersignature + TL anchor + escrow | §6.4–6.5 | RT-REPUDIATE |
| M-29 | HKDF-PRF pseudonyms; random `consentId`, handles, salts, `k` | §5, P1 | **RT-LINKAGE** (no common values across fiduciaries' stored data; statistical check of handle and pseudonym distributions) |
| M-30 | Gate structured as a single function with ALLOW as the last statement; property-based tests (fast-check) inject faults at every dependency | §10.3 | RT-GATE-FAULT |
| M-31 | Fiduciary DB contains pseudonymous records only; synthetic PII | — | review |
| M-32 | `httpOnly` + `SameSite=Strict` cookies; CSRF custom header; strict CSP; React auto-escaping; no `dangerouslySetInnerHTML` (lint rule) | arch §7.1 | RT-WEB (ZAP baseline scan, optional) |
| M-33 | `x_B` is never sent to any server; it is decrypted from a passphrase-protected file in the browser only | §9.4 | code review + RT-THRESHOLD |
| M-34 | Log-before-release: the CM releases its share only after a TL `disclosure-event` exists; the Board client requires that event's inclusion proof before it combines shares; wallets monitor disclosure events | §9.4 | RT-DISCLOSURE-LOG |
| M-35 | The bundle must verify cryptographically: the fiduciary signature on the message, a freshness lower bound, the revocation proof, the user's pseudonym signature. Unsigned "evidence" is shown as *unverified* | §6.9 | RT-FRAME |

---

## 6. Attacker model → goal matrix

| | G1 Blind | G2 Enforcing | G3 Accountable |
|---|---|---|---|
| AM1 curious CM | ✅ Holds (leakage: counts, timing, size bucket) | n/a | n/a |
| AM2 malicious CM/RR | ✅ Same as AM1 for stored data | ⚠️ Can **delay** enforcement only up to the point where SDKs fail closed (S). Withholding a revocation is **detectable** (receipt + wallet proof check). Equivocation is detectable (TL + root recomputation) | ✅ The CM cannot decrypt alone. An honest Board client refuses to combine shares without a TL inclusion proof of the `disclosure-event`. (CM **and** Board both colluding is outside the 2-of-2 model.) |
| AM3 malicious fiduciary | n/a | ❌ Not preventable if the SDK is bypassed → **detection** via signed messages and evidence | ✅ Countersignature, anchor and escrow make denial impossible |
| AM4 colluding fiduciaries | ✅ No consent-layer linkage (data-layer PII out of scope) | n/a | n/a |
| AM5 CM + fiduciary | ⚠️ Can link the account ↔ pseudonym at **that** fiduciary (timing of the anchor and the commitment); other fiduciaries stay hidden | ⚠️ A colluding RR can delay the revocation for that fiduciary up to S. Detectable as for AM2 | ✅ |
| AM6 network | ✅ (contents); ❌ metadata (out of scope) | ✅ Replay and stale data rejected; blocking ⇒ fail-closed | ✅ |
| AM7 DB breach (CM) | ✅ Ciphertexts only | ✅ | ✅ The escrow still needs both shares |
| AM7 DB breach (TL, write) | n/a | ✅ Detected | ✅ Detected (consistency failure) |
| AM8 malicious log | ✅ | ⚠️ A split-view can hide new roots from an SDK only until they go stale ⇒ fail-closed | ⚠️ Split-view is detected by gossip/monitors; stronger with witnesses (stretch) |
| AM9 Board insider | ✅ | n/a | ✅ Cannot decrypt without the CM; every request is signed and logged |
| AM10 malicious user | n/a | n/a | ✅ Cannot forge fiduciary-signed messages; cannot deny their own signed consent |
| AM11 device compromise | ❌ The attacker gets the seed | ❌ The attacker can act as the user | ⚠️ All actions are signed and logged; recovery needs re-keying (pseudonym rotation) |

---

## 7. Residual risks

| ID | Residual risk | Why accepted | Possible future work |
|----|---------------|--------------|----------------------|
| R1 | **Network metadata** (IP, TLS, timing) visible to the CM, TL and fiduciaries | Explicitly out of scope; a prototype cannot ship anonymity infrastructure | OHTTP relays (RFC 9458), Tor, mixnets |
| R2 | The CM learns per-account **counts and timing** of consent events and coarse vault size | Needs anonymous credentials | ADR-0012 stretch: VOPRF / BBS anonymous tokens |
| R3 | **CM + fiduciary collusion** links an account to a pseudonym at that fiduciary | Inherent when the same operator sees both sides without anonymous tokens | ADR-0012; separating the RR operator from the CM operator |
| R4 | **Rogue fiduciaries** can process without the SDK; evidence covers only *observable* processing (signed messages) | Prevention is impossible without trusted hardware at the fiduciary | Signed decision-log heads anchored in the TL; audits; TEEs |
| R5 | **Data-layer linkage** (same e-mail or phone given to several fiduciaries) | Outside the consent layer | Per-fiduciary e-mail/phone aliases |
| R6 | **Clock manipulation** at the fiduciary to accept stale roots | The fiduciary controls its own host; covered by R4 | Use the STH timestamp as the time source; roughtime |
| R7 | Split-view by a malicious log without witnesses | Witnesses are a stretch goal | Witness co-signing; public gossip |
| R8 | Device compromise / seed theft | OS-level threat | Hardware-backed keys (P-256 in the Secure Enclave) for an auth factor; biometric gate |
| R9 | **Implementation risk:** composition errors in our own constructions (SMT, TEnc, DLEQ, JCS signing) | Mitigated by test vectors, independent Python cross-checks and peer review, but there is no professional audit | External audit before any real use |
| R10 | Legal interpretation of the DPDP Act and Rules may differ from our mapping | Academic prototype | Legal review |
| R11 | Synthetic-only data: usability and performance with real-world scale are unvalidated beyond the simulation | Ethics / scope | Pilot study with ethics approval |

---

## 8. Out-of-scope assumptions

* Operating systems, browsers and Expo Go are trusted to isolate apps and to protect secure storage.
* The noble/scure libraries are correct; their audit reports cover the modules we use (see ADR-0005 for scope notes).
* SHA-256 is collision resistant; Ed25519 is EUF-CMA; CDH and DDH are hard in ristretto255; XChaCha20-Poly1305 is IND-CCA2 secure; HKDF is a PRF. Fiat–Shamir proofs are analysed in the random-oracle model.
* At least one honest monitor (the Board view or an independent auditor) regularly checks TL consistency.
* Fiduciary and CM servers run with correct clocks (NTP), within ε.

---

## 9. Red-team plan (feeds M8)

The M8 suite (`e2e/redteam/*.test.ts`) implements every test ID in §5 as an automated test against the running stack. Each test is labelled with its STRIDE row. `docs/red-team-report.md` (M8) records, for each test:

* the attack;
* the expected detection or prevention;
* the observed result;
* evidence (a log excerpt or screenshot).

Demo-critical tests:

* RT-BLIND-DB
* RT-REPLAY
* RT-FORGE-CONSENT
* RT-STALE-ROOT
* RT-TAMPER-LOG
* RT-LINKAGE
* RT-ROGUE
* RT-THRESHOLD
