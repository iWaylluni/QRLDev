# Ecosystem Charter: QRLDev
## Vision, Strategic Thesis, Functional Pillars & Compliance Mandate

> **ID:** QRL_Ecosystem_Charter  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  

---

## 1. Strategic Thesis & Vision
Classical elliptic-curve blockchains (Bitcoin, Ethereum, and classical EVM chains relying on secp256k1/ECDSA) face a rising, non-dismissible cryptographic risk toward the 2030 horizon—reinforced by accelerating algorithmic resource reductions, official government migration deadlines (2029–2031), and AI-assisted cryptanalysis. Rather than betting dogmatically on a single cryptographic family or an unscheduled mainnet, **QRLDev** is engineered around **conservative cryptographic assumptions, NIST Security Level 5, crypto-agility ("hash where it matters most, ML-DSA-87 for daily velocity"), and Honest Layer Labeling**.

**QRL 2.0 (Project Zond RC1)**—with 8 years of production post-quantum heritage, NIST **ML-DSA-87** (FIPS 204), 64-byte addresses, 512-bit QRVM smart contracts, and zero existing production stablecoin or payment-rail competitors—serves as `QRLDev`'s primary chain adapter atop a **chain-agnostic TypeScript SDK core (`ADR-008`)**.

**QRLDev** delivers **four foundational pillars** with **no native protocol token** planned in initial phases:
1. A **Post-Quantum USD Stablecoin Rail** with a Hybrid Root Vault (hash + ML-DSA-87), strict period mint caps, and honest layer-by-layer disclosure.
2. An **Ultra-Fast Payment Rail** overcoming ~60s blocks and ~4–6h finality via gas-sponsored meta-transactions (~245k gas) and non-custodial contract payment channels.
3. **Direct-Connect Non-Custodial Wallets & Portable SDK** (`KeyKit` + `ChainAdapter`) plugging cleanly into every ecosystem App.
4. A **Two-Layer Geoblocking-Over-KYC Compliance Perimeter** preserving non-custodial Zero-PII software while delegating regulated fiat ramps/issuance strictly to licensed third-party partners.

---

## 2. Core Functional Pillars

### 2.1 Post-Quantum USD Stablecoin Rail (`subprojects/stablecoin`)
* **Objective:** Deliver a usable USD rail for QRL 2.0 whose entire custody chain—from root vault keys to origin bridge/issuer—declares honestly what is post-quantum and what remains classical (`ADR-005`).
* **Scoped Initial Wedge:** Target an **imported/bridged USD token** or integration with a **licensed third-party white-label issuer partner**, governed on QRL 2.0 by the **Hybrid Root Vault (`ADR-007`)** with strict period mint caps and timelocks. A QRL-collateralized CDP is explicitly deferred until deep QRL/USD liquidity and production oracles exist.
* **Non-Negotiable Requirements:**
  * Strict integer accounting (zero floating-point error, multiply-before-divide).
  * Zero uncapped single-key minting; timelocked replaceable signature verifier.
  * Honest Layer Labeling across contracts, docs, and UI.

### 2.2 Ultra-Fast Payment Rail (`subprojects/fast-coin`)
* **Objective:** Deliver frictionless, sub-second payment UX without forcing end users to buy native QRL for gas (`ADR-004`).
* **Why Phased Sponsorship -> Channels (Not Rollups):** QRL 2.0 L1 blocks take ~60s, epoch finalization takes ~4–6 hours, ML-DSA-87 signatures are ~4,627 bytes, and there is no native protocol AA yet. Full rollups on 512-bit QRVM are out of scope for initial phases. Instead, `QRLDev` delivers:
  * **Stage 1:** Gas-sponsored meta-transactions via geofenced relayers calling `mldsa87verify` (~`245,000` gas/check) + signed preconfirmations.
  * **Stage 2:** Non-custodial hub-and-spoke contract payment channels with L1 forced exits (strictly ML-DSA-87; NEVER XMSS).

### 2.3 Direct-Connect Non-Custodial Wallets & Portable SDK (`subprojects/wallet-sdk`)
* **Objective:** Deliver a chain-agnostic TypeScript SDK core (`KeyKit`, policy engine, `ChainAdapter` — `ADR-008`) and first-party non-custodial ML-DSA-87 wallets (`ADR-006`).
* **Key Capabilities:**
  * Native QRL 2.0 RC1 support: 64-byte addresses (`^Q[0-9a-fA-F]{128}$`), Keccak-512 `"ZOND"` `0x01` message signing, signature-scheme descriptors, and 34-word mnemonic / `hex seed` interoperability with `qrlwallet.com`.
  * Direct 1-click connection and gasless USD payment signing across all `QRLDev` Apps.
  * Strict client-side encrypted custody (zero server custody).

### 2.4 Geoblocking-Over-KYC & Two-Layer Regulatory Boundary (`subprojects/compliance-kit`)
* **Objective:** Preserve Zero-PII, non-custodial software while responsibly managing international regulatory exposure (`ADR-003`).
* **Operating Model (SSOT: `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`):**
  * **QRLDev Layer (Non-Custodial / Zero-PII):** No government IDs, no unlicensed custodial ledger, and mandatory Edge/API HTTP `451` geoblocking + anti-VPN Terms across all operated Apps, relayers, and hosted RPC proxies blocking `US` (incl. `PR`, `VI`, `GU`, `AS`, `MP`), `CA-ON`, and OFAC/UN/EU sanctioned territories (`IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`).
  * **Regulated Fiat Layer (Third-Party Partners Only):** Any fiat on/off-ramp or fiat-backed minting/redemption KYC is strictly delegated to licensed third-party partners.

---

## 3. Operational Readiness Baseline Criteria
Before transitioning from Phase 0 discovery into RC1 deployment, contributors MUST verify the following reproducible baseline (with point-in-time verification snapshots recorded strictly in `walkthrough.md`):
* Isolated `QRLDev` Git repository with active governance, `@[label](path)` root rules, `.agents/skills.json`, and gitignored `private-docs/`.
* Local QRL 2.0 **RC1** 129-character (`Q...`) deployer wallet provisioned via `https://qrlwallet.com` (secrets kept solely in untracked `.env`) and funded via `https://shorscan.com/faucet`.
* Empirical RC1 verification of Hyperion compilation, `@theqrl/web3` signing, and `0x03`/`0x06`/`0x07` precompile gas costs (`TSK-P0-04`) plus core-dev confirmation on `XMSS (0x07)` permanence (`TSK-P0-05`).
* Legacy Testnet V2 (`v0.3.0`) and QRL 1.x XMSS extensions excluded from development browsers.

---
*"Post-Quantum by Design. Verified in Code."*
