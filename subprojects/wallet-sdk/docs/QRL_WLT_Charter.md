# Wallet & Connector SDK Sub-Project Charter
## Direct-Connect Post-Quantum Wallets for QRLDev Applications

> **ID:** QRL_WLT_Charter  
> **Version:** 0.1  
> **Last Updated:** 2026-12-05  
> **Status:** DRAFT  
> **Parent Constitution:** `C:\QRLDev\GEMINI.md`  

---

## 1. Objective
Deliver a first-party, non-custodial **QRL 2.0 (Testnet V3 / Mainnet) Wallet** and **dApp Connector SDK** that enables direct, frictionless connection between user wallets and all applications built under `C:\QRLDev\subprojects\apps\`.

## 2. Motivation
* The legacy `QRL Web3 Wallet v0.3.0` Chrome extension is deprecated (Testnet V2, 20-byte addresses) and incompatible with Testnet V3 (64-byte addresses).
* Relying solely on external web wallets creates friction when interacting with high-frequency Apps, the Stablecoin, and the L2 Fast-Coin.

## 3. Planned Deliverables
1. **QRL V3 Provider Specification (`ADR-006`):** Unified JavaScript/TypeScript connector API for all `QRLDev` Apps.
2. **Core Cryptographic Vault Package:** Client-side ML-DSA-87 key generation, encrypted storage, and `qrlwallet.com` seed/keystore interoperability.
3. **Direct-Connect Wallet Clients:** Embedded web/PWA wallet (Phase 1), followed by V3 browser extension and mobile clients (future phases), supporting QRL L1, Stablecoin (ZRC-20), and L2 Fast-Coin balances seamlessly.

---
*"Post-Quantum by Design. Verified in Code."*
