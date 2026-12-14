# Fast Payments Sub-Project Charter
## Scope, Phased Sponsorship-to-Channels Architecture & Open Gates

> **ID:** QRL_FAST_Charter  
> **Version:** 0.3  
> **Last Updated:** 2026-12-14  
> **Status:** DRAFT  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. Objective
Deliver **instant, gasless, ultra-low-cost USD payment UX** anchored to **QRL 2.0 (Project Zond RC1 → Mainnet)**—eliminating both L1 confirmation latency (~60s blocks / ~4–6h finality) and native gas-token onboarding friction while staying strictly non-custodial (`ADR-003`, `ADR-004`).

## 2. Current Status: Decision Gates (`TSK-P0-03`, `TSK-P0-04`, `ADR-004`)
The formal protocol specification remains in **`DRAFT`** pending empirical RC1 gas benchmarking:
1. **Rollups Deferred Out of Critical Path:** Full optimistic/ZK rollups over 512-bit QRVM and ~4.6 KB signatures are deferred to long-term scaling research (Phase 6+).
2. **Stage 1 — Gas Sponsorship & Preconfirmations (RC1 Demo):** Geofenced relayers + Hyperion meta-tx verification via `mldsa87verify` (~`245,000` gas budget per check; Keccak-512 `"\x19QRL Signed Message:\n"` + `"ZOND"` + `0x01`).
3. **Stage 2 — Non-Custodial Contract Payment Channels:** Hub-and-spoke contract channels verifying dual ML-DSA-87 state signatures (`0x03`, `125,000` gas) + monotonic version numbers + HTLCs with L1 forced exits.
4. Record finalized parameters in `ADR-004` (`docs/02-Architecture/QRL_Architecture_Decision_Records.md`).

## 3. Target Performance & Security Profile
* **User Experience:** Near-instant payment confirmation with zero native QRL required in the user's wallet.
* **Cryptography:** Strictly **ML-DSA-87** (FIPS 204); **NEVER XMSS** in payment channels; zero ECDSA/Lightning assumptions.
* **Compliance & Non-Custodial Integrity:** No unlicensed custodial ledger; all QRLDev-operated relayer/hub APIs enforced behind `subprojects/compliance-kit` HTTP `451` geoblocking.

---
*"Post-Quantum by Design. Verified in Code."*
