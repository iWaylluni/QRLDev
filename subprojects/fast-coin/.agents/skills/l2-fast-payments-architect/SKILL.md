---
name: l2-fast-payments-architect
description: >-
  Guides gas-sponsored meta-transaction design (~245k gas via mldsa87verify),
  non-custodial contract payment channels, dispute gas economics, and
  forced-exit safety auditing for the QRLDev Fast Payments sub-project. Use
  when drafting ADR-004 or engineering protocols in subprojects/fast-coin.
---

# Fast Payments & Contract Channel Architect Skill

## Purpose
Guides the design and verification of gasless payment UX (sponsored relayers + preconfirmations) and non-custodial hub-and-spoke contract payment channels anchored to QRL 2.0 (Project Zond RC1 → Mainnet).

---

## 1. Pre-Design Verification Checklist (`TSK-P0-03`, `TSK-P0-04`)
1. Confirm full rollups/validiums remain deferred out of the critical path (Phase 6+ research) and Lightning-style ECDSA channels are never attempted.
2. Empirically benchmark RC1 gas costs for `mldsa87verify` (`0x03`, defined at `125,000` gas), `SHAKE256` (`0x06`, `240 + 48`/64B word), and full relayed meta-tx verification (~`245,000` gas).
3. Document findings in `subprojects/fast-coin/docs/` and update `ADR-004`.

## 2. Phased Architecture Evaluation Criteria
* **Stage 1 (Gas Sponsorship & Preconfirmations):** Verify native Hyperion meta-tx verification reconstructing Keccak-512 of `"\x19QRL Signed Message:\n" + length + message` with context `"ZOND"` and `0x01` descriptor (no `ecrecover`), replay protection (`chainId`, `verifyingContract`, `nonce`, `expiresAt`), and relayer griefing limits.
* **Stage 2 (Contract Payment Channels):** Hub-and-spoke contract verifying two ML-DSA-87 signatures + monotonic state version + HTLCs + challenge window sized safely relative to QRL 2.0's ~60s blocks and ~4–6h epoch finalization.
* **Hard Cryptographic Rule:** **NEVER use stateful XMSS in payment channels or relayers** (frequent state signing creates catastrophic index-reuse risk).
* **Non-Custodial Boundary (`ADR-003`):** NEVER introduce an unlicensed custodial ledger; users must retain a trust-minimized L1 forced-exit escape hatch.

## 3. Relayer, Compliance & Settlement Audit Checklist
* Replay protection across all signed meta-txs and channel states.
* Strict canonical accounting: total channel claims MUST NEVER exceed L1 contract locked balance.
* Every QRLDev-operated gas-sponsor relayer and payment hub API MUST sit behind `subprojects/compliance-kit` HTTP `451` geoblocking and reflect that boundary in `docs/02-Architecture/QRL_Architecture_Overview.md`.

## 4. Preventive Governance & Consistency Gate
* **Blocking ADR Enforcement:** Never transition `TSK-P3-01` or `TSK-P3-02` out of `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md` until `TSK-P0-03` and `TSK-P0-04` are verified and `ADR-004` reaches `ACCEPTED`.
* **SOP & SSOT Sync:** Prefix all sub-project docs with `QRL_FAST_`, use portable repository-relative paths (`Parent Constitution: GEMINI.md`), and synchronize both `subprojects/fast-coin/docs/QRL_FAST_DOCUMENT_INDEX.md` and `docs/QRL_DOCUMENT_INDEX.md`.
