# Stablecoin Sub-Project Charter
## Scope, Open Discovery Gate & Design Constraints

> **ID:** QRL_STBL_Charter  
> **Version:** 0.1  
> **Last Updated:** 2026-12-05  
> **Status:** DRAFT  
> **Parent Constitution:** `C:\QRLDev\GEMINI.md`  

---

## 1. Objective
Establish a reliable, quantum-resistant stablecoin for payments, pricing, and DeFi across the `QRLDev` ecosystem on QRL 2.0 (Project Zond).

## 2. Current Status: Discovery Gate (`TSK-P0-02`)
The monetary/collateralization model is intentionally held in **`DRAFT`** pending ecosystem research:
1. Investigate whether any stablecoin protocol or standard is already deployed or under active development on QRL 2.0 Testnet V3.
2. Compare adopting/integrating an existing solution vs. building a native non-custodial CDP stablecoin (e.g., over-collateralized by QRL) or hybrid model.
3. Record the final decision in `ADR-005` (`C:\QRLDev\docs\02-Architecture\QRL_Architecture_Decision_Records.md`).

## 3. Non-Negotiable Constraints
* Must operate natively on QRL 2.0 Testnet V3 (64-byte `Q...` addresses, QRVM/Hyperion, ZRC-20).
* Must support seamless bridging to the `fast-coin` Layer-2 for ultra-fast, low-cost stable transfers.
* Must align cleanly with `ADR-003` (Geoblocking-Over-KYC) and `subprojects/compliance-kit`.

---
*"Post-Quantum by Design. Verified in Code."*
