# SUB-PROJECT CONSTITUTION: QRLDev STABLECOIN (`stablecoin`)
## Subordinate Directives for Post-Quantum USD Rail & Hybrid Vault Engineering

> **ID:** QRL_STBL_GEMINI  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and all root rules under `.agents/rules/`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Design, audit, and deploy a resilient, post-quantum USD stablecoin rail for **QRL 2.0 (Project Zond RC1 → Mainnet)** protected by the **Hybrid Root Vault (`ADR-007`)**, strict period mint caps, and **Honest Layer Labeling (`ADR-005`)**, interoperable with `fast-coin` sponsored payments and payment channels.
* **Document Prefix:** All documents inside `subprojects/stablecoin/docs/` MUST use the prefix **`QRL_STBL_`** and synchronize with [`docs/QRL_STBL_DOCUMENT_INDEX.md`](docs/QRL_STBL_DOCUMENT_INDEX.md).

## 3. MANDATORY DECISION GATES (BLOCKING)
* **No Production Implementation Before ADR Acceptance:** Do NOT finalize bridge/issuer contracts or ship production stablecoin code until `TSK-P0-02` (Discovery), `TSK-P0-05` (Core-Dev confirmation on `XMSS 0x07` permanence), and `ADR-005` / `ADR-007` in `docs/02-Architecture/QRL_Architecture_Decision_Records.md` transition to `ACCEPTED`. Both `TSK-P2-01` and `TSK-P2-02` MUST remain `BLOCKED` until then.

## 4. DOMAIN ENGINEERING INVARIANTS
1. **Imported USD Rail First (CDP Deferred):** Initial scope targets an imported/bridged USD token or licensed third-party white-label issuer partner (`ADR-005`). A QRL-collateralized CDP is strictly deferred until deep QRL/USD liquidity and production oracles exist.
2. **Hybrid Root Vault & Capped Minting (`ADR-007`):** No single key may ever mint without limit. Enforce hard per-period mint caps, timelocks, and dual-family `AND` quorum (`M-of-N ML-DSA-87` + `1 hash sig` behind a replaceable verifier upgradable to `SLH-DSA`).
3. **Honest Layer Labeling:** Explicitly declare which layers are post-quantum (QRL 2.0 custody, transfers, root vault) vs. classical (origin bridge, off-chain fiat reserves, third-party regulated ramp).
4. **Two-Layer Regulatory Boundary (`ADR-003`):** QRLDev contracts remain non-custodial and Zero-PII; any fiat banking rail or mint/redeem KYC is strictly delegated to a licensed third-party partner.
5. **Integer Accounting & 512-Bit QRVM Native:** All balances and caps MUST use strict integer math (multiply-before-divide) compiled natively for 512-bit Hyperion/QRVM with 64-byte QRL addresses and Keccak-512.

---
*"Post-Quantum by Design. Verified in Code."*
