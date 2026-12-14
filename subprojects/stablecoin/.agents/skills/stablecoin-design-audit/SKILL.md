---
name: stablecoin-design-audit
description: >-
  Guides economic design, imported USD bridge/issuer evaluation, Hybrid Root
  Vault mint-cap auditing, Honest Layer Labeling, and smart contract solvency
  reviews for the QRLDev Stablecoin sub-project. Use when drafting ADR-005/007
  or reviewing stablecoin contracts in subprojects/stablecoin.
---

# Stablecoin Design & Solvency Audit Skill

## Purpose
Ensures the QRLDev USD stablecoin rail achieves durable custody safety, strict capped minting, honest post-quantum layer disclosure, and regulatory coherence with `ADR-003` (Two-Layer Boundary), `ADR-005`, and `ADR-007`.

---

## 1. Pre-Design Ecosystem Discovery & Core-Dev Gate (`TSK-P0-02`, `TSK-P0-05`)
1. Evaluate imported/bridged USD pathways vs. licensed third-party white-label issuer partners compatible with QRL 2.0 RC1 (64-byte addresses, 512-bit QRVM, Keccak-512) and ~4–6 hour L1 epoch finalization.
2. Confirm QRL-collateralized CDPs remain deferred until deep QRL/USD liquidity and production price oracles exist.
3. Confirm `XMSS (0x07)` gas cost and post-migration Mainnet permanence via `TSK-P0-05` (`theQRL/discussions`) before finalizing the Hybrid Root Vault's initial hash leg.

## 2. Mechanism, Custody & Honest-Labeling Matrix
Evaluate candidate designs on five dimensions:
* **Zero Uncapped Minting:** Hard per-period mint caps + timelocks + strict `AND` quorum (`M-of-N ML-DSA-87` + `1 hash sig` behind a replaceable verifier).
* **Honest Layer Labeling:** Explicitly document which layers are post-quantum (QRL 2.0 ledger, transfers, root vault) vs. classical (origin chain bridge, off-chain fiat reserves, third-party fiat ramp).
* **Two-Layer Regulatory Coherence (`ADR-003`):** Verify QRLDev stays non-custodial/Zero-PII and delegates all fiat banking/KYC strictly to licensed third-party partners.
* **4–6h Finality & Bridge Safety:** Verify bridge inflow/outflow limits and confirmation windows account for QRL 2.0's ~4–6h epoch finalization.
* **Gasless & Channel Compatibility:** Verify native Keccak-512 `"ZOND"` `0x01` sponsored-transfer support (`mldsa87verify`, ~245k gas) without relying on `ecrecover`.

## 3. Smart Contract Solvency & Invariant Checklist
* Strict integer arithmetic (`(value * rate) / scale`); zero dust-drain exploits.
* Automated invariant tests proving minting succeeds ONLY with valid dual-family quorum within period caps, and reverts in all other cases.
* Emergency pause and timelocked verifier rotation tested under adversarial conditions.

## 4. Preventive Governance & Consistency Gate
* **Blocking ADR Enforcement:** Never transition `TSK-P2-01` or `TSK-P2-02` out of `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md` until `TSK-P0-02`, `TSK-P0-05`, `ADR-005`, and `ADR-007` reach `ACCEPTED`.
* **SOP & SSOT Sync:** Prefix all sub-project docs with `QRL_STBL_`, use portable repository-relative paths (`Parent Constitution: GEMINI.md`), and synchronize both `subprojects/stablecoin/docs/QRL_STBL_DOCUMENT_INDEX.md` and `docs/QRL_DOCUMENT_INDEX.md`.
