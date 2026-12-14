# Stablecoin Sub-Project Charter
## Scope, Decision Gates & Design Constraints

> **ID:** QRL_STBL_Charter  
> **Version:** 0.3  
> **Last Updated:** 2026-12-14  
> **Status:** DRAFT  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. Objective
Deliver a usable, quantum-resistant USD rail for payments and applications on **QRL 2.0 (Project Zond RC1 → Mainnet)** whose entire custody chain—from Hybrid Root Vault keys to origin bridge/issuer—declares honestly what is post-quantum and what remains classical.

## 2. Current Status: Decision Gates (`TSK-P0-02`, `TSK-P0-05`, `ADR-005`, `ADR-007`)
The formal smart contract specification remains in **`DRAFT`** pending closure of Phase 0 gates:
1. **Initial Model Selected in Principle (`ADR-005`):** Start with an **imported/bridged USD token** (clearly labeled as bridged) or integration with a **licensed third-party white-label issuer partner**, deferring a QRL-collateralized CDP until deep QRL/USD liquidity and production oracles exist.
2. **Hybrid Root Vault Confirmation (`TSK-P0-05` / `ADR-007`):** Confirm exact `XMSS (0x07)` gas cost and post-migration Mainnet permanence via `https://github.com/orgs/theQRL/discussions` before locking the initial hash-verifier leg (always replaceable for future `SLH-DSA`).
3. **No Native Protocol Token:** No separate governance or utility token is planned for initial phases.

## 3. Non-Negotiable Constraints
* Must operate natively on QRL 2.0 **RC1** (64-byte `Q...` addresses, 512-bit QRVM/Hyperion, Keccak-512, ZRC-20/QRC-20).
* Must enforce strict per-period mint caps, timelocked verifier upgrades, public proof-of-reserves, and Honest Layer Labeling.
* Must support gas-sponsored transfers (~`245,000` gas via relayers + `mldsa87verify`) and future `fast-coin` payment channels.
* Must enforce the Two-Layer Regulatory Boundary (`ADR-003`): Zero-PII protocol/SDK + `compliance-kit` geoblocking, with fiat mint/redeem KYC strictly handled by licensed third-party partners.

---
*"Post-Quantum by Design. Verified in Code."*
