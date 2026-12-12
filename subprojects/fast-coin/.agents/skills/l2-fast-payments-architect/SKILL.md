---
name: l2-fast-payments-architect
description: >-
  Guides Layer-2 research, architecture selection, L1<->L2 bridge design,
  ML-DSA-87 batching economics, and forced-exit safety auditing for the QRLDev
  L2 Fast-Coin sub-project. Use when researching existing QRL L2s, drafting
  ADR-004, or engineering protocols in subprojects/fast-coin.
---

# Layer-2 Fast Payments & Post-Quantum Scaling Skill

## Purpose
Guides the design and verification of ultra-fast, ultra-low-cost Layer-2 currency infrastructure anchored to QRL 2.0 (Project Zond) L1.

---

## 1. Pre-Design Ecosystem Discovery Checklist (`TSK-P0-03`)
Before designing a custom L2 from scratch:
1. Investigate existing QRL 2.0 Layer-2s, optimistic/ZK rollups, validiums, state channels, or payment hubs in the QRL ecosystem and community repos.
2. Evaluate compatibility with Testnet V3 (64-byte addresses, QRVM/Hyperion, ML-DSA-87), decentralization, fee model, and maintenance maturity.
3. Document findings in `subprojects/fast-coin/docs/` and update `ADR-004`.

## 2. L2 Architecture Evaluation Criteria
Compare candidate architectures (Optimistic Rollup, Post-Quantum State/Payment Channel Hub, Batched Sequencer / Validium) against:
* **Confirmation Latency:** Target < 1 second soft finality.
* **Fee Economics:** Amortize ~4,627-byte ML-DSA-87 signatures across high-density batches so per-tx cost approaches zero.
* **L1 Calldata & Gas Ceiling:** Ensure batch submissions fit safely within QRL 2.0 L1 block gas limits.
* **Forced-Exit Guarantee:** Cryptographic inclusion proof allowing L1 withdrawal without sequencer cooperation.
* **Multi-Asset Support:** Native support for both `fast-coin` and `stablecoin` balances.

## 3. Bridge, Compliance & Settlement Audit Checklist
* Replay protection across L1 and L2 domain separators (`chainId`, `bridgeAddress`, `nonce`).
* Strict canonical accounting: total L2 minted supply MUST NEVER exceed L1 locked collateral (`L2_supply <= L1_locked`).
* Fraud/challenge window or validity proof verification free of classical ECDSA assumptions.
* Any QRLDev-operated L2 sequencer/relayer API MUST sit behind `subprojects/compliance-kit` HTTP `451` geoblocking and reflect that boundary in architecture diagrams.

## 4. Preventive Governance & Consistency Gate
* **Blocking ADR Enforcement:** Never transition `TSK-P3-01` or `TSK-P3-02` out of `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md` until `TSK-P0-03` is verified and `ADR-004` reaches `ACCEPTED`.
* **SOP & SSOT Sync:** Prefix all sub-project docs with `QRL_FAST_`, use portable repository-relative paths (`Parent Constitution: GEMINI.md`), and synchronize both `subprojects/fast-coin/docs/QRL_FAST_DOCUMENT_INDEX.md` and `docs/QRL_DOCUMENT_INDEX.md`.
