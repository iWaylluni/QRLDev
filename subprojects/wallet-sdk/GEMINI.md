# SUB-PROJECT CONSTITUTION: QRLDev WALLET & PORTABLE SDK (`wallet-sdk`)
## Subordinate Directives for Chain-Agnostic Core (`KeyKit`) & Direct-Connect Wallets

> **ID:** QRL_WLT_GEMINI  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and all root rules under `.agents/rules/`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Build the **chain-agnostic TypeScript SDK core** (`KeyKit` key/signature abstractions, vault policy helpers, `ChainAdapter` interfaces — `ADR-008`), the **QRL 2.0 RC1 primary chain adapter**, and non-custodial direct-connect **ML-DSA-87** wallets (embedded web/PWA, extension, future mobile) for all `subprojects/apps/`.
* **Document Prefix:** All documents inside `subprojects/wallet-sdk/docs/` MUST use the prefix **`QRL_WLT_`** and synchronize with [`docs/QRL_WLT_DOCUMENT_INDEX.md`](docs/QRL_WLT_DOCUMENT_INDEX.md).

## 3. MANDATORY DESIGN GATE (BLOCKING)
* **No Production Implementation Before Provider Spec:** Do NOT ship production provider or wallet SDK packages (`TSK-P1-03`) until `TSK-P1-02` (QRL 2.0 Direct-Connect Wallet Provider Specification) is completed and `ADR-006` in `docs/02-Architecture/QRL_Architecture_Decision_Records.md` transitions from `PROPOSED` to `ACCEPTED`.

## 4. DOMAIN ENGINEERING INVARIANTS
1. **Strict Self-Custody:** Private keys, 34-word mnemonics, and `hex seed` values (`0x` + 102 hex chars) MUST NEVER leave the user's device unencrypted or be transmitted to any backend server.
2. **QRL 2.0 RC1 Native Format & Crypto-Agility:** Enforce 64-byte addresses (`^Q[0-9a-fA-F]{128}$`), NIST **ML-DSA-87** daily signing, Keccak-512 `"\x19QRL Signed Message:\n"` `"ZOND"` `0x01` message signing, and explicit **signature-scheme descriptors** (ready for future `SLH-DSA`). Reject QRL 1.x XMSS user wallets and deprecated Testnet V2 (`v0.3.0`) 20-byte addresses.
3. **Gas-Sponsored Meta-Tx UX:** Support human-readable signing of gasless payment intents routed through geofenced relayers (~`245,000` gas via `mldsa87verify`) so users can send USD without holding native QRL.
4. **Chain-Agnostic Core Separation (`ADR-008`):** Keep `KeyKit`, policy orchestration, and provider interfaces decoupled from 512-bit QRVM specifics via clean `ChainAdapter` boundaries.
5. **Encrypted Local Storage & Zero-PII:** Encrypt key material at rest with Argon2id / high-iteration PBKDF2-HMAC-SHA256 + AES-256-GCM, automatic memory wiping, zero identity collection, and seamless `compliance-kit` geofence compliance.

---
*"Post-Quantum by Design. Verified in Code."*
