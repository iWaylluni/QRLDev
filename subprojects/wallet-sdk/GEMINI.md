# SUB-PROJECT CONSTITUTION: QRLDev WALLET & CONNECTOR SDK (`wallet-sdk`)
## Subordinate Directives for Direct-Connect Post-Quantum Wallets

> **ID:** QRL_WLT_GEMINI  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and all root rules under `.agents/rules/`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Build non-custodial **QRL 2.0 (Testnet V3 / Mainnet)** wallets (embedded web/PWA, browser extension, and future mobile) and a standardized **dApp Connector SDK** that connects directly to every application developed in `subprojects/apps/`.
* **Document Prefix:** All documents inside `subprojects/wallet-sdk/docs/` MUST use the prefix **`QRL_WLT_`** and synchronize with [`docs/QRL_WLT_DOCUMENT_INDEX.md`](docs/QRL_WLT_DOCUMENT_INDEX.md).

## 3. MANDATORY DESIGN GATE (BLOCKING)
* **No Production Implementation Before Provider Spec:** Do NOT implement production provider or wallet SDK packages (`TSK-P1-03`) until `TSK-P1-02` (QRL V3 Direct-Connect Wallet Provider Specification) is completed and `ADR-006` in `docs/02-Architecture/QRL_Architecture_Decision_Records.md` transitions from `PROPOSED` to `ACCEPTED`.

## 4. DOMAIN ENGINEERING INVARIANTS
1. **Strict Self-Custody:** Private keys, 34-word mnemonics, and `hex seed` values (`0x` + 102 hex chars) MUST NEVER leave the user's device unencrypted or be transmitted to any backend server.
2. **Testnet V3 / Mainnet Native Format:** Enforce 64-byte addresses (`^Q[0-9a-fA-F]{128}$`) and NIST **ML-DSA-87** signing. Explicitly reject legacy QRL 1.x XMSS keys and deprecated Testnet V2 (`v0.3.0`) 20-byte addresses.
3. **Standardized Direct dApp Connection:** Expose a clean, uniform provider interface (inspired by EIP-1193/EIP-6963, adapted for QRL V3 + L2) so all `QRLDev` Apps connect in 1 click without relying on unstable third-party extensions.
4. **Encrypted Local Storage:** Encrypt key material at rest using strong modern KDFs (Argon2id / PBKDF2-HMAC-SHA256) + authenticated encryption (AES-256-GCM) with automatic memory wiping and lock timeouts.
5. **Zero-PII Alignment:** Wallets MUST operate with zero identity collection and seamlessly respect `compliance-kit` geofencing when embedded inside hosted Apps.

---
*"Post-Quantum by Design. Verified in Code."*
