# Master Work Plan: QRLDev Ecosystem
## Strategic Roadmap, Decision Gates, Work Streams & Milestones

> **ID:** QRL_Master_Work_Plan  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  

---

## 1. Executive Overview
**QRLDev** builds a post-quantum USD payment and custody ecosystem engineered around a **chain-agnostic TypeScript SDK core** with **QRL 2.0 (Project Zond RC1)** as its primary chain adapter (`ADR-008`). Our initial wedge focuses on a single end-to-end demonstrable product on RC1 (Phases 0–2, independent of Mainnet ETA): **a USD stablecoin rail protected by a Hybrid Root Vault (`ADR-007`), a direct-connect ML-DSA-87 wallet, and gas-sponsored instant payments (~245k gas via relayers)**—with **no native protocol token** in initial phases.

### Velocity Model
1. **AI-Augmented Engineering Sprints (Hours / Days):** Governance, core-dev Q&A, RC1 gas benchmarking, formal ADRs, `KeyKit`/SDK core, Hyperion smart contracts, hybrid vault tests, and end-to-end RC1 demo.
2. **External Operational Horizons (Weeks):** Third-party post-quantum security audits, QRL 2.0 Mainnet launch alignment, licensed third-party fiat ramp / issuer partner onboarding, and multi-party vault operational readiness.

---

## 2. Ecosystem Work Streams & Phased Milestones

```mermaid
flowchart TD
    P0["Phase 0 (M0): Governance, Discovery, RC1 Verification & Core-Dev XMSS Query"]
    P1_CMP["Phase 1 / Stream A (M1): Compliance Kit (Geoblocking + Two-Layer Boundary)"]
    P1_WLT["Phase 1 / Stream B (M1): Portable SDK Core (KeyKit) & Direct Wallet (ADR-006/008)"]
    P2_STBL["Phase 2 / Stream C (M2): Hybrid Root Vault (ADR-007) & Imported USD Rail (ADR-005)"]
    P3_FAST["Phase 3 / Stream D (M3): Gas-Sponsored Relayer (~245k gas) -> Contract Payment Channels (ADR-004)"]
    P4_APPS["Phase 4 / Stream E (M4): End-to-End RC1 Demo & Flagship Payment dApp"]
    P5_AUDIT["Phase 5 (M5): External Security Audits & RC1/Pre-Mainnet Stress Testing"]
    P6_MAIN["Phase 6 (M6): QRL 2.0 Mainnet Launch, Partner Ramps & Future Scaling Research"]

    P0 --> P1_CMP
    P0 --> P1_WLT
    P0 --> P2_STBL
    P0 --> P3_FAST
    P1_CMP --> P4_APPS
    P1_WLT --> P4_APPS
    P2_STBL --> P4_APPS
    P3_FAST --> P4_APPS
    P4_APPS --> P5_AUDIT
    P5_AUDIT --> P6_MAIN
```

---

## 3. Phased Implementation Roadmap

### Phase 0: Governance, Ecosystem Discovery & RC1 Baseline (Milestone M0 — ACTIVE)
* **Objective:** Lock architectural decisions (`ADR-004` through `ADR-007`), validate QRL 2.0 Official Public **RC1** tooling empirically, and confirm `XMSS (0x07)` permanence with QRL core devs.
* **Key Deliverables:**
  * Governance, preventive rules/skills, `.agents/skills.json`, and `ADR-001`/`002`/`003`/`008` (**Complete**).
  * **Discovery Gates (`TSK-P0-02` & `TSK-P0-03`):** Finalize partner/bridge evaluation for the imported USD rail (`ADR-005`) and payment-channel economics (`ADR-004`).
  * **RC1 Toolchain & Gas Benchmark (`TSK-P0-04`):** Verify Node.js, `@theqrl/web3`, RC1 Hyperion compiler, ShorScan RC1 RPC (`https://qrlwallet.com/api/qrl-rpc/testnet`), and empirically benchmark `0x03` (`125,000` gas), `0x06`, `0x07`, and relayed `mldsa87verify` (~`245,000` gas).
  * **Core-Dev GitHub Discussions Query (`TSK-P0-05`):** Open public inquiry on `https://github.com/orgs/theQRL/discussions` confirming `XMSS (0x07)` exact gas cost and post-migration Mainnet permanence to unlock `ADR-007`.

### Phase 1: Foundational Shared Modules (Milestone M1 — Runs in RC1)
* **`compliance-kit` (`TSK-P1-01`):** Reusable Edge/API/relayer/RPC IP geoblocking middleware (HTTP `451`) + contractual Terms & Anti-VPN UI gate enforcing `QRL_CMP_Jurisdiction_Policy.md` (Zero-PII).
* **`wallet-sdk` (`TSK-P1-02`, `TSK-P1-03`):** Lock `ADR-006`, build chain-agnostic TypeScript SDK core (`KeyKit`, signature-scheme descriptors, `ChainAdapter` — `ADR-008`), and deliver direct-connect non-custodial ML-DSA-87 wallet supporting Keccak-512 `"ZOND"` `0x01` gasless meta-tx signing.

### Phase 2: Hybrid Root Vault & Imported USD Rail (Milestone M2 — Runs in RC1)
* Finalize `ADR-005` & `ADR-007` and build the **Hybrid Root Vault** (`M-of-N ML-DSA-87` **AND** `1 hash signature` behind a timelocked replaceable verifier) + capped-mint USD token contract (`QRL_STBL_`) with **Honest Layer Labeling** and automated invariant tests (proving mint succeeds only with valid dual-family quorum within period caps).
* Deploy and verify on QRL 2.0 **RC1** (`shorscan.com`). *(QRL-collateralized CDP explicitly deferred until deep liquidity & oracles exist.)*

### Phase 3: Fast Payment Rail — Gas Sponsorship & Contract Payment Channels (Milestone M3)
* Finalize `ADR-004` based on `TSK-P0-04` RC1 gas benchmarks.
* **Stage 1 (RC1 Demo):** Geofenced gas-sponsor relayer (`~245k` gas via `mldsa87verify`) + signed preconfirmations so users pay USD with zero native QRL friction.
* **Stage 2 (Post-Mainnet Scaling):** Non-custodial hub-and-spoke contract payment channels (strictly ML-DSA-87; NEVER XMSS) with trust-minimized L1 forced exits. *(Full rollups deferred out of the critical path.)*

### Phase 4: End-to-End RC1 Demo & Flagship Payment App (Milestone M4)
* Mount flagship payment application under `subprojects/apps/<app-name>/` (`QRL_APP_<SHORT>_`) demonstrating end-to-end flow on RC1: capped hybrid-vault mint -> 1-click wallet connect -> gas-sponsored USD payment in seconds, protected by `compliance-kit`.

### Phase 5: External Post-Quantum Security Audit & Pre-Mainnet Readiness (Milestone M5)
* External third-party audit of Hyperion contracts (Hybrid Vault, USD token, sponsored relayer verifier, payment channels) — never replaced by AI agents alone.
* Confirm licensed third-party fiat ramp / issuer partner agreements (`ADR-003`), full-matrix geoblocking penetration tests, and RC1/pre-mainnet stress testing.

### Phase 6: QRL 2.0 Mainnet Launch & Long-Term Scaling (Milestone M6)
* Low-cap Mainnet launch with public proof-of-reserves, offline monotonic hardware for root hash keys, planned verifier rotation to stateless `SLH-DSA` once QRL activates it, and optional secondary chain adapters (`ADR-008`) / signature aggregation research.

---

## 4. Risk Management Matrix

| Risk | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| **QRL 2.0 Mainnet Delay or RC1 Breaking Changes** | High | High | Keep Phases 0–2 running on RC1; isolate chain-specific logic behind `ChainAdapter` and a chain-agnostic TypeScript SDK core (`ADR-008`). |
| **QRL 2.0 L1 Latency (~60s), Finality (~4–6h) & Gas (~125k / ~245k)** | High | High | Use gas-sponsored meta-tx + signed preconfirmations first, then contract payment channels (`ADR-004`); size bridge confirmations to 4–6h finality. |
| **Stateful XMSS Key Reuse or `0x07` Post-Migration Deprecation** | Critical | Medium | Confirm `0x07` permanence via `TSK-P0-05`; never use XMSS in wallets/channels; enforce strict `AND` quorum + offline monotonic hardware + replaceable verifier (`ADR-007`). |
| **Uncapped Minting / Privileged Key Compromise** | Critical | Medium | Enforce hard per-period mint caps, timelocks, and dual-family Hybrid Root Vault quorum on all mint/pause/upgrade paths (`ADR-005`, `ADR-007`). |
| **Regulatory / Custodial Scope Creep (Fiat / Ledger)** | High | Medium | Enforce Two-Layer Boundary (`ADR-003`): Zero-PII non-custodial protocol + `compliance-kit` geoblocking; delegate all fiat ramps/KYC to licensed third-party partners. |
| **Secret Exposure (`hex seed` / Mnemonic / XMSS State)** | Critical | Low | Strict `.gitignore` (incl. `private-docs/`), local `.env` only, mandatory pre-commit checks in `pq-security-audit` & `sop-document-control`. |

---
*"Post-Quantum by Design. Verified in Code."*
