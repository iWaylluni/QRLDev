---
name: qrl-wallet-connector
description: >-
  Guides the design, cryptography handling, local key encryption, and dApp
  provider integration for QRLDev's Direct-Connect ML-DSA-87 Wallets and SDK.
  Use whenever specifying, building, or auditing code in subprojects/wallet-sdk
  or connecting an App in subprojects/apps to a QRL V3 wallet.
---

# QRL V3 Direct-Connect Wallet & Connector Skill

## Purpose
Standardizes post-quantum wallet security, key lifecycle management, and direct dApp connectivity across all `QRLDev` applications.

---

## 1. Key & Address Standards (QRL 2.0 Testnet V3)
* **Address Validation:** Strictly match `^Q[0-9a-fA-F]{128}$` (129 chars / 64 bytes). Display checksummed/truncated previews cleanly in UI (e.g., `Q5Adbd18...e91f`) with one-click copy and full-address verification.
* **Seed Compatibility:** Maintain compatibility with MyQRLWallet (`qrlwallet.com`) formats: 34-word mnemonic, `hex seed` (`0x` + 102 hex chars), and encrypted JSON keystore import/export.
* **Signature Scheme:** NIST ML-DSA-87 (FIPS 204) only. Never downgrade signing or session keys to classical ECDSA.

## 2. Local Key Custody & Security Checklist
1. Generate entropy exclusively via `crypto.getRandomValues` (Web Crypto API / CSPRNG).
2. Encrypt vaults at rest using AES-256-GCM with password-derived keys (Argon2id or high-iteration PBKDF2) + per-vault random salt and IV.
3. Never persist plaintext seeds in `localStorage`, cookies, query strings, error trackers, or console logs.
4. Enforce clear origin verification (`window.location.origin`) and human-readable transaction previews (network, target address, token amount, L1/L2 gas fee) before every ML-DSA-87 signature.

## 3. Direct dApp Provider Interface (`ADR-006`)
Every `QRLDev` App MUST connect through the shared SDK methods:
* `connect()` -> returns active 129-char `Q...` account(s) and chain/L2 context.
* `getBalance(address, asset)` -> queries QRL L1 (via `@theqrl/web3`), ZRC-20 stablecoin, and L2 `fast-coin`.
* `signAndSendTransaction(tx)` -> signs locally with ML-DSA-87 and broadcasts to a geofenced QRLDev-hosted RPC proxy, third-party public L1 RPC, or geofenced L2 relayer endpoint.
* `signMessage(domain, payload)` -> domain-separated post-quantum authentication/intent signing.
* `disconnect()` / `lock()` -> clears in-memory decrypted key buffers immediately.

## 4. Preventive Governance & Consistency Gate
* **Blocking ADR Enforcement:** Never transition `TSK-P1-03` out of `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md` or ship production SDK code until `TSK-P1-02` is verified and `ADR-006` reaches `ACCEPTED`.
* **SOP & SSOT Sync:** Prefix all sub-project docs with `QRL_WLT_`, use portable repository-relative paths (`Parent Constitution: GEMINI.md`), and synchronize both `subprojects/wallet-sdk/docs/QRL_WLT_DOCUMENT_INDEX.md` and `docs/QRL_DOCUMENT_INDEX.md`.
