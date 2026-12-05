# L2 Fast-Coin Sub-Project Charter
## Scope, Layer-2 Mandate & Open Discovery Gate

> **ID:** QRL_FAST_Charter  
> **Version:** 0.1  
> **Last Updated:** 2026-12-05  
> **Status:** DRAFT  
> **Parent Constitution:** `C:\QRLDev\GEMINI.md`  

---

## 1. Objective
Deliver a post-quantum currency engineered for **extremely fast (sub-second) and ultra-low-cost transactions** operating on a **Layer-2 (L2)** anchored to QRL 2.0 (Project Zond) L1.

## 2. Current Status: Discovery Gate (`TSK-P0-03`)
The L2 architecture is intentionally held in **`DRAFT`** pending ecosystem research:
1. Investigate whether any QRL 2.0 Layer-2, rollup, payment hub, or fast-transaction protocol already exists or is under development.
2. Evaluate adopting/building on an existing QRL L2 vs. designing a dedicated post-quantum L2 / payment channel hub anchored to QRVM.
3. Record the selected architecture in `ADR-004` (`C:\QRLDev\docs\02-Architecture\QRL_Architecture_Decision_Records.md`).

## 3. Target Performance & Security Profile
* **Execution Speed:** Sub-second user confirmation UX (overcoming L1's ~60s block cadence).
* **Transaction Cost:** Near-zero per transfer via L2 batching / off-chain state transitions.
* **Security Anchor:** Post-quantum settlement and forced-exit guarantees on QRL 2.0 L1 (ML-DSA-87, 64-byte addresses).
* **Ecosystem Interoperability:** Seamless support for `wallet-sdk` 1-click signing and optional bridged `stablecoin` transfers.

---
*"Post-Quantum by Design. Verified in Code."*
