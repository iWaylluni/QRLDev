# Ecosystem Charter: QRLDev
## Vision, Strategic Thesis, Functional Pillars & Compliance Mandate

> **ID:** QRL_Ecosystem_Charter  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  

---

## 1. Strategic Thesis & Vision
Classical elliptic-curve blockchains (Bitcoin, Ethereum, and classical EVM chains relying on secp256k1/ECDSA) face a structural long-term cryptographic threat from fault-tolerant quantum computing. **QRL (The Quantum Resistant Ledger)**—and specifically **QRL 2.0 (Project Zond)** with NIST-standardized **ML-DSA-87** (FIPS 204) and the **QRVM** smart contract layer—offers the post-quantum foundation necessary to serve as a next-generation sovereign store of value and programmable settlement network.

**QRLDev** exists to build the critical missing application-layer infrastructure on QRL 2.0 across **four foundational pillars**:
1. A **Stablecoin** for predictable unit-of-account pricing and DeFi settlement.
2. An **Ultra-Fast, Ultra-Low-Cost Layer-2 Currency** enabling everyday payments and high-frequency dApp interactions beyond L1's ~60-second block constraint.
3. **Direct-Connect Non-Custodial Wallets** that plug seamlessly into every dApp we build.
4. A standardized **Geoblocking-Over-KYC Compliance Perimeter** allowing non-custodial software delivery while responsibly managing international regulatory exposure.

---

## 2. Core Functional Pillars

### 2.1 Post-Quantum Stablecoin (`subprojects/stablecoin`)
* **Objective:** Establish a dollar-pegged stable asset native to the QRL 2.0 ecosystem.
* **Open Design Question (Discovery Gate):** Before selecting between crypto-collateralized CDP (e.g., QRL-backed, fully non-custodial), hybrid treasury, or integrating an existing QRL 2.0 stablecoin, Phase 0 MUST survey existing QRL ecosystem initiatives (`TSK-P0-02` / `ADR-005`).
* **Non-Negotiable Requirements:**
  * Strict integer accounting (zero floating-point error).
  * Transparent on-chain reserve/collateral verification.
  * Compatibility with both QRL 2.0 L1 (ZRC-20) and the L2 fast-payment rail.

### 2.2 Ultra-Fast, Ultra-Low-Cost L2 Currency (`subprojects/fast-coin`)
* **Objective:** Deliver sub-second confirmation UX and near-zero transaction fees on a **Layer-2** anchored to QRL 2.0 L1.
* **Why L2 is Mandatory:** QRL 2.0 L1 blocks take ~60 seconds and ML-DSA-87 signatures are ~4,627 bytes. Achieving instant, micro-cent transactions without sacrificing quantum resistance requires moving high-frequency execution to L2 and settling cryptographic proofs/batches to QRL L1.
* **Open Design Question (Discovery Gate):** Phase 0 MUST survey existing QRL 2.0 L2, rollup, or payment-channel efforts before finalizing `ADR-004` (`TSK-P0-03`).

### 2.3 Direct-Connect Non-Custodial Wallets (`subprojects/wallet-sdk`)
* **Objective:** Eliminate fragmented or obsolete browser extensions (such as deprecated Testnet V2 `v0.3.0`) by delivering a first-party, non-custodial **ML-DSA-87** wallet architecture and standardized Connector SDK (`ADR-006`).
* **Key Capabilities:**
  * Native support for Testnet V3 / Mainnet **64-byte addresses** (`Q` + 128 hex = 129 chars) and 34-word mnemonic / `hex seed` recovery.
  * Direct 1-click connection to all `QRLDev` Apps (embedded web wallet / PWA / browser extension / future mobile).
  * Strict local encryption of private keys on the user's device (zero server custody).

### 2.4 Geoblocking-Over-KYC Compliance (`subprojects/compliance-kit`)
* **Objective:** Manage international exposure to securities, derivatives, and AML regulations without introducing custodial identity collection (KYC) into decentralized software.
* **Operating Model (SSOT: `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`):**
  * **No Document Verification / Zero PII:** `QRLDev` applications do not collect passports, government IDs, or personal financial dossiers.
  * **Mandatory Technical & Contractual Geoblocking:** All QRLDev-operated user-facing Apps, web portals, L2 relayers, and hosted RPC proxies MUST block users from:
    * **United States** (all 50 states, DC, and territories: `PR`, `VI`, `GU`, `AS`, `MP`)
    * **Ontario (Canada)** (`CA-ON`)
    * **Sanctioned Territories (OFAC / UN / EU):** Iran (`IR`), North Korea (`KP`), Cuba (`CU`), Syria (`SY`), and sanctioned Ukrainian regions (`UA-43` Crimea, `UA-40` Sevastopol, `UA-14` Donetsk, `UA-09` Luhansk).
  * **Anti-Circumvention:** Terms of Service prohibit VPNs, proxies, and location spoofing, placing full legal responsibility for circumvention on the user.

---

## 3. Operational Readiness Baseline Criteria
Before transitioning from Phase 0 discovery into Testnet V3 deployment, contributors MUST verify the following reproducible baseline (with point-in-time verification logs recorded strictly in `walkthrough.md`, never hardcoded as personal state here):
* Isolated `QRLDev` Git repository with active governance, rules, and `.agents/skills.json` discovery.
* Testnet V3 129-character (`Q...`) deployer wallet provisioned locally via `https://qrlwallet.com` (secrets kept solely in untracked `.env`).
* Testnet V3 deployer account funded via `https://shorscan.com/faucet` for QRVM gas testing.
* Legacy Testnet V2 (`v0.3.0`) and QRL 1.x XMSS extensions excluded from development browsers to prevent address-format conflicts.

---
*"Post-Quantum by Design. Verified in Code."*
