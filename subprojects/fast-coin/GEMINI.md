# SUB-PROJECT CONSTITUTION: QRLDev L2 FAST-COIN (`fast-coin`)
## Subordinate Directives for Ultra-Fast, Ultra-Low-Cost Layer-2 Currency

> **ID:** QRL_FAST_GEMINI  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and all root rules under `.agents/rules/`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Design and deliver an **ultra-fast, ultra-low-cost currency operating on Layer-2 (L2)** anchored to **QRL 2.0 (Project Zond) L1** for post-quantum settlement finality.
* **Why L2 is Mandatory:** QRL 2.0 L1 blocks take ~60 seconds and ML-DSA-87 signatures are ~4,627 bytes. Achieving sub-second UX and micro-cent transaction costs requires L2 execution with batched L1 settlement.
* **Document Prefix:** All documents inside `subprojects/fast-coin/docs/` MUST use the prefix **`QRL_FAST_`** and synchronize with [`docs/QRL_FAST_DOCUMENT_INDEX.md`](docs/QRL_FAST_DOCUMENT_INDEX.md).

## 3. MANDATORY DISCOVERY GATE (BLOCKING)
* **No Implementation Before Discovery:** Do NOT lock the L2 protocol topology or deploy production L1 bridge contracts until `TSK-P0-03` (Survey of existing QRL 2.0 Layer-2, rollup, or fast-payment initiatives) is completed and `ADR-004` in `docs/02-Architecture/QRL_Architecture_Decision_Records.md` transitions to `ACCEPTED`. Both `TSK-P3-01` and `TSK-P3-02` MUST remain `BLOCKED` until then.

## 4. DOMAIN ENGINEERING INVARIANTS
1. **End-to-End Post-Quantum Security:** L2 authentication, state roots, and L1 bridge proofs MUST NOT downgrade to classical ECDSA (`secp256k1`).
2. **Trust-Minimized Forced Exits:** Users MUST always retain a verifiable L1 escape hatch to recover funds directly from QRL 2.0 L1 if L2 operators/sequencers go offline or attempt censorship.
3. **Sub-Second & Ultra-Low-Cost Targets:** Architecture must amortize ML-DSA-87 calldata costs via batching/aggregation so per-transfer fees remain negligible.
4. **Multi-Asset L2 & Geofenced Relayer Readiness:** Design the L2 rail to support both native `fast-coin` and bridged `stablecoin` transfers seamlessly, with any QRLDev-operated L2 sequencer/relayer API enforced behind `subprojects/compliance-kit` HTTP `451` geoblocking.

---
*"Post-Quantum by Design. Verified in Code."*
