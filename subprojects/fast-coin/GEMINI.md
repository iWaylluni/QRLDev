# SUB-PROJECT CONSTITUTION: QRLDev FAST PAYMENTS (`fast-coin`)
## Subordinate Directives for Gas-Sponsored Payments & Non-Custodial Payment Channels

> **ID:** QRL_FAST_GEMINI  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and all root rules under `.agents/rules/`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Deliver an **instant, gasless, low-cost payment experience** anchored to **QRL 2.0 (Project Zond RC1 → Mainnet)** without operating an unlicensed custodial ledger (`ADR-003`, `ADR-004`).
* **Phased Architecture:** Overcome ~60s blocks, ~4–6h epoch finalization, ~4,627-byte ML-DSA-87 signatures, and the lack of native protocol AA via:
  1. **Stage 1 (RC1 Demo & Launch UX):** Geofenced **gas-sponsor relayers** calling `mldsa87verify` (~`245,000` gas/check; Keccak-512 `"\x19QRL Signed Message:\n"` + `"ZOND"` + `0x01`) + signed preconfirmations.
  2. **Stage 2 (Scaling):** **Non-custodial hub-and-spoke contract payment channels** with on-chain `mldsa87verify` (`125,000` gas) dispute settlement and trust-minimized L1 forced exits. *(Full rollups/validiums are deferred out of the critical path.)*
* **Document Prefix:** All documents inside `subprojects/fast-coin/docs/` MUST use the prefix **`QRL_FAST_`** and synchronize with [`docs/QRL_FAST_DOCUMENT_INDEX.md`](docs/QRL_FAST_DOCUMENT_INDEX.md).

## 3. MANDATORY DECISION GATES (BLOCKING)
* **No Production Implementation Before RC1 Benchmark & ADR Acceptance:** Do NOT lock channel dispute economics or deploy production payment contracts until `TSK-P0-03` (Discovery) and `TSK-P0-04` (RC1 gas benchmark) are completed and `ADR-004` in `docs/02-Architecture/QRL_Architecture_Decision_Records.md` transitions to `ACCEPTED`. Both `TSK-P3-01` and `TSK-P3-02` MUST remain `BLOCKED` until then.

## 4. DOMAIN ENGINEERING INVARIANTS
1. **ML-DSA-87 Only — NEVER XMSS in Channels:** Channel state updates sign thousands of transitions; stateful XMSS MUST NEVER be used in payment channels or relayers. Never downgrade to classical ECDSA (`secp256k1` / Lightning algebra).
2. **Non-Custodial & Forced-Exit Guarantee:** Never operate an unlicensed custodial ledger (`ADR-003`). Channel users MUST always retain a verifiable on-chain forced-exit escape hatch if a hub/relayer censors or goes offline.
3. **Geofenced Operator Boundary:** Every QRLDev-operated gas-sponsor relayer and payment hub API MUST sit behind `subprojects/compliance-kit` HTTP `451` geoblocking with Zero-PII logging.
4. **Multi-Asset USD-First Readiness:** Prioritize gasless transfers of the QRLDev USD stablecoin (`subprojects/stablecoin`) with zero native QRL onboarding friction; no separate native L2 token planned in initial phases.

---
*"Post-Quantum by Design. Verified in Code."*
