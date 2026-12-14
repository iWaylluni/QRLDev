# Wallet & Portable SDK Sub-Project Charter
## Chain-Agnostic `KeyKit` Core & Direct-Connect Post-Quantum Wallets

> **ID:** QRL_WLT_Charter  
> **Version:** 0.3  
> **Last Updated:** 2026-12-14  
> **Status:** DRAFT  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. Objective
Deliver the **chain-agnostic TypeScript SDK core (`KeyKit` + `ChainAdapter` — `ADR-008`)**, the **QRL 2.0 RC1 primary adapter**, and first-party non-custodial **Direct-Connect Wallets** enabling 1-click, gasless USD payments across all `subprojects/apps/`.

## 2. Motivation
* The legacy `QRL Web3 Wallet v0.3.0` Chrome extension is deprecated (Testnet V2, 20-byte addresses) and incompatible with QRL 2.0 RC1 (64-byte addresses, 512-bit state, Keccak-512).
* QRL 2.0 lacks native protocol-level Account Abstraction today; wallets must natively support Keccak-512 `"ZOND"` `0x01` sponsored meta-tx signing (~`245,000` gas via relayers) and signature-scheme descriptors for future `SLH-DSA` agility.
* Keeping the TypeScript core chain-agnostic protects `QRLDev` Apps against upstream mainnet timeline risk while keeping QRL 2.0 as the first-class primary adapter.

## 3. Planned Deliverables (Design Gate: `ADR-006`)
1. **QRL 2.0 Provider & `ChainAdapter` Specification (`TSK-P1-02` / `ADR-006`):** Unified TypeScript connector API with signature-scheme descriptors and gasless meta-tx intents (must reach `ACCEPTED` before production implementation begins).
2. **`KeyKit` Cryptographic Core (`TSK-P1-03`):** Client-side ML-DSA-87 key generation, encrypted vault storage, `qrlwallet.com` 34-word mnemonic / `hex seed` interoperability, and offline root-vault signing helper separation.
3. **Direct-Connect Wallet Clients:** Embedded web/PWA wallet (Phase 1–2 RC1 demo), followed by RC1/Mainnet browser extension and mobile clients, supporting QRL L1, imported USD stablecoin, and gas-sponsored / payment-channel UX seamlessly.

---
*"Post-Quantum by Design. Verified in Code."*
