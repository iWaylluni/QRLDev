# SUB-PROJECT CONSTITUTION: QRLDev STABLECOIN (`stablecoin`)
## Subordinate Directives for Post-Quantum Stablecoin Engineering

> **ID:** QRL_STBL_GEMINI  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and all root rules under `.agents/rules/`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Design, audit, and deploy a resilient, dollar-pegged post-quantum stablecoin for the QRL 2.0 (Project Zond) ecosystem, compatible with QRL 2.0 L1 (ZRC-20) and the `fast-coin` Layer-2 rail.
* **Document Prefix:** All documents inside `subprojects/stablecoin/docs/` MUST use the prefix **`QRL_STBL_`** and synchronize with [`docs/QRL_STBL_DOCUMENT_INDEX.md`](docs/QRL_STBL_DOCUMENT_INDEX.md).

## 3. MANDATORY DISCOVERY GATE (BLOCKING)
* **No Implementation Before Discovery:** Do NOT finalize collateralization mechanics or write production stablecoin contracts until `TSK-P0-02` (Survey of existing QRL 2.0 stablecoin projects and standards) is completed and `ADR-005` in `docs/02-Architecture/QRL_Architecture_Decision_Records.md` transitions to `ACCEPTED`. Both `TSK-P2-01` and `TSK-P2-02` MUST remain `BLOCKED` until then.

## 4. DOMAIN ENGINEERING INVARIANTS
1. **Integer Accounting Only:** All balances, collateral ratios, debt shares, and peg calculations MUST use strict integer math (multiply-before-divide; rounding strictly favors protocol solvency).
2. **Non-Custodial Alignment:** Evaluate every candidate mechanism against `ADR-003` (Geoblocking-Over-KYC). Explicitly flag any fiat-custodial proposal that introduces mandatory banking KYC/AML obligations.
3. **Post-Quantum Native:** All contracts MUST target QRVM/Hyperion with 64-byte QRL V3 addresses and zero classical ECDSA trust anchors.
4. **Transparency & Circuit Breakers:** Require real-time verifiable reserve/collateral invariants, stale-oracle guards, and emergency global settlement or pause controls.

---
*"Post-Quantum by Design. Verified in Code."*
