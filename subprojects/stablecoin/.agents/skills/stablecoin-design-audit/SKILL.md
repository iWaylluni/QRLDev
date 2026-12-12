---
name: stablecoin-design-audit
description: >-
  Guides economic design, collateralization evaluation, oracle safety review,
  and smart contract solvency auditing for the QRLDev Stablecoin sub-project.
  Use when researching existing QRL stablecoins, drafting ADR-005, or reviewing
  stablecoin contracts in subprojects/stablecoin.
---

# Stablecoin Design & Solvency Audit Skill

## Purpose
Ensures the QRLDev Stablecoin achieves durable peg stability, mathematical solvency, post-quantum security, and regulatory coherence with `ADR-003` (Geoblocking-Over-KYC).

---

## 1. Pre-Design Ecosystem Discovery Checklist (`TSK-P0-02`)
Before proposing a greenfield stablecoin mechanism:
1. Search QRL official channels, GitHub (`theQRL`), ShorScan verified contracts, and community ecosystem lists for existing QRL 2.0 stablecoins, wrapped dollar bridges, or ZRC-20 standards.
2. Evaluate build-vs-integrate trade-offs (liquidity depth, post-quantum security, custody/KYC risk, audit status).
3. Document findings in `subprojects/stablecoin/docs/` and update `ADR-005`.

## 2. Mechanism & Regulatory Coherence Matrix
Evaluate candidate designs on four dimensions:
* **Peg Resilience:** How does the system recover from a 50%+ QRL drawdown?
* **Custody & KYC Impact:** Does minting/redemption require fiat banking rails (triggers KYC) or stay 100% on-chain non-custodial (compatible with Geoblocking-Over-KYC)?
* **Oracle Attack Surface:** What happens if the QRL/USD price feed stalls, diverges, or is manipulated on thin liquidity?
* **L2 Portability:** How cleanly can the stablecoin bridge onto `subprojects/fast-coin` L2?

## 3. Smart Contract Solvency Checklist
* Strict integer arithmetic (`(value * rate) / scale`); verify zero dust-drain exploits.
* Minimum Collateralization Ratio (MCR) and liquidation penalty invariants tested under extreme volatility.
* Stale-price circuit breaker (`block.timestamp - updatedAt > maxStaleness` -> revert/pause).
* Supply caps and debt ceilings for phased Testnet V3 -> Mainnet rollout.

## 4. Preventive Governance & Consistency Gate
* **Blocking ADR Enforcement:** Never transition `TSK-P2-01` or `TSK-P2-02` out of `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md` until `TSK-P0-02` is verified and `ADR-005` reaches `ACCEPTED`.
* **SOP & SSOT Sync:** Prefix all sub-project docs with `QRL_STBL_`, use portable repository-relative paths (`Parent Constitution: GEMINI.md`), and synchronize both `subprojects/stablecoin/docs/QRL_STBL_DOCUMENT_INDEX.md` and `docs/QRL_DOCUMENT_INDEX.md`.
