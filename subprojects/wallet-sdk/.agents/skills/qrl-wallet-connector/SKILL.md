---
name: qrl-wallet-connector
description: >-
  Guides the design, KeyKit cryptography handling, Keccak-512 ZOND signing,
  ChainAdapter portability, local key encryption, and dApp provider integration
  for QRLDev's Direct-Connect ML-DSA-87 Wallets and SDK. Use whenever
  specifying, building, or auditing code in subprojects/wallet-sdk or
  connecting an App in subprojects/apps to a QRL 2.0 RC1 wallet.
---

# QRL 2.0 Direct-Connect Wallet & Portable SDK Skill

## Purpose
Standardizes post-quantum wallet security, `KeyKit` chain-agnostic core design (`ADR-008`), gasless meta-tx signing, and direct dApp connectivity across all `QRLDev` applications.

---

## 1. Key, Address & Signing Standards (QRL 2.0 Official Public RC1)
* **Address Validation:** Strictly match `^Q[0-9a-fA-F]{128}$` (129 chars / 64 bytes). Display QIP-55 checksummed/truncated previews cleanly in UI (e.g., `Q5Adbd18...e91f`) with one-click copy and full-address verification.
* **Seed Compatibility:** Maintain compatibility with MyQRLWallet (`qrlwallet.com`) formats: 34-word mnemonic, `hex seed` (`0x` + 102 hex chars), and encrypted JSON keystore import/export.
* **Signature Scheme & Descriptors:** NIST **ML-DSA-87** (FIPS 204) for all daily accounts; embed explicit signature-scheme descriptors in `KeyKit` interfaces so future stateless `SLH-DSA` can be added without breaking apps. Never downgrade to classical ECDSA and never use stateful XMSS for user wallets.
* **RC1 Message & Sponsored Meta-Tx Signing:** Match `@theqrl/web3` `accounts.sign`: **Keccak-512** hash of `"\x19QRL Signed Message:\n" + length + message` with context `"ZOND"` and `0x01` descriptor (reconstructable on-chain by `mldsa87verify`; no `ecrecover`).

## 2. Local Key Custody & Security Checklist
1. Generate entropy exclusively via `crypto.getRandomValues` (Web Crypto API / CSPRNG).
2. Encrypt vaults at rest using AES-256-GCM with password-derived keys (Argon2id or high-iteration PBKDF2) + per-vault random salt and IV.
3. Never persist plaintext seeds in `localStorage`, cookies, query strings, error trackers, or console logs.
4. Enforce clear origin verification (`window.location.origin`) and human-readable transaction/meta-tx previews (network, target address, USD amount, sponsored vs. user-paid fee) before every ML-DSA-87 signature.

## 3. Direct dApp Provider & `ChainAdapter` Interface (`ADR-006`, `ADR-008`)
Every `QRLDev` App MUST connect through the shared chain-agnostic SDK methods:
* `connect()` -> returns active 129-char `Q...` account(s), signature-scheme descriptor, and chain context.
* `getBalance(address, asset)` -> queries QRL L1 (via `@theqrl/web3`), USD stablecoin, and payment-channel balances.
* `signAndSendTransaction(tx)` -> signs locally with ML-DSA-87 and broadcasts to a geofenced QRLDev-hosted RPC proxy or third-party public RC1 RPC.
* `signSponsoredIntent(intent)` -> signs a Keccak-512 `"ZOND"` `0x01` meta-tx payload for submission via a geofenced gas-sponsor relayer (~`245,000` gas budget).
* `signMessage(domain, payload)` -> domain-separated post-quantum authentication/intent signing.
* `disconnect()` / `lock()` -> clears in-memory decrypted key buffers immediately.

## 4. Preventive Governance & Consistency Gate
* **Blocking ADR Enforcement:** Never transition `TSK-P1-03` out of `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md` or ship production SDK code until `TSK-P1-02` is verified and `ADR-006` reaches `ACCEPTED`.
* **SOP & SSOT Sync:** Prefix all sub-project docs with `QRL_WLT_`, use portable repository-relative paths (`Parent Constitution: GEMINI.md`), and synchronize both `subprojects/wallet-sdk/docs/QRL_WLT_DOCUMENT_INDEX.md` and `docs/QRL_DOCUMENT_INDEX.md`.
