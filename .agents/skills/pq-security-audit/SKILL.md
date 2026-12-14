---
name: pq-security-audit
description: >-
  Runs pre- and post-implementation post-quantum and smart contract security
  checklists for QRVM/Hyperion contracts, hybrid root vaults, payment channels,
  relayers, wallets, and Web3 clients in the QRLDev ecosystem. Use before
  writing and before finalizing any smart contract, cryptographic module,
  relayer, channel, or wallet code.
---

# Post-Quantum & QRVM Security Audit Skill

## Purpose
Guarantees cryptographic soundness, dual-family root-vault integrity, smart contract safety, and economic solvency across QRL 2.0 RC1/Mainnet contracts, gas-sponsored relayers, payment channels, USD rail contracts, and ML-DSA-87 wallet integrations.

---

## 1. Post-Quantum Cryptographic & Crypto-Agility Integrity
* **No Classical Trust Downgrades:** Verify zero reliance on ECDSA (`secp256k1`), RSA, or Ethereum `ecrecover` for ownership, authorization, vault quorum, or channel settlement. Declare any external classical layer (origin bridge / fiat reserves) explicitly under Honest Layer Labeling (`ADR-005`).
* **ML-DSA-87 & Keccak-512 Verification:** Verify daily signatures, public keys, and seeds conform strictly to QRL 2.0 RC1 / FIPS 204 specs (`hex seed` `0x` + 102 hex chars; 64-byte `Q...` addresses; Keccak-512 `"ZOND"` `0x01` signing context).
* **Dual-Family Hybrid Vault (`ADR-007`) & XMSS State Hazards:**
  * Root operations (minting, pause, upgrades, bridge custody) MUST require strict `AND` quorum (`M-of-N ML-DSA-87` **AND** `1 hash-based signature`) behind a timelocked, replaceable verifier module.
  * **XMSS Guardrail:** NEVER use XMSS in user wallets, relayers, or payment channels. If XMSS (`0x07`) is used for offline root co-signing prior to SLH-DSA activation, enforce non-clonable monotonic hardware counters off-chain AND on-chain index replay protection, and verify `TSK-P0-05` confirms `0x07` permanence before Mainnet.
* **Domain Separation & Replay Protection:** Every signed off-chain intent, gas-sponsored meta-tx, or payment-channel state MUST bind `chainId`, `verifyingContract`, monotonic `nonce`/`version`, and explicit `expiresAt` timestamp.

## 2. QRVM / Hyperion (512-Bit) Smart Contract Safety
* **512-Bit / 64-Byte Porting Discipline (`ADR-008`):** Never copy-paste 256-bit/20-byte Ethereum Solidity contracts without full Hyperion porting and re-auditing (address packing, storage slots, Keccak-512 digests, no `ecrecover`).
* **Checks-Effects-Interactions (CEI):** State updates MUST precede external calls; apply reentrancy guards on all fund-moving and state-resolving entrypoints.
* **Integer Precision & Zero-Truncation:** All token/stablecoin math MUST use strict integer arithmetic with multiply-before-divide (`(amount * rate) / scale`), explicit rounding favoring protocol solvency, and zero dust-drain exploits.
* **Zero Uncapped Minting & Circuit Breakers:** Enforce strict per-period mint caps, multi-party hybrid vault control, timelocks on verifier/parameter upgrades, and emergency pause guards.

## 3. Economic, Bridge, Relayer & Payment Channel Vectors
* **Bridge & 4–6h Finality Safety:** Account for QRL 2.0's **~4–6 hour epoch finalization** in bridge confirmations, inflow/outflow rate limits, and proof-of-reserves invariants.
* **Payment Channel Exit Safety (`ADR-004`):** Verify users retain a trust-minimized on-chain dispute and forced-exit path using `mldsa87verify` (`125,000` gas) even if the hub/relayer goes offline or censors updates.
* **Gas & Calldata DoS Resistance:** Account for ~4,627-byte ML-DSA-87 signatures, `125,000` gas precompile cost (`0x03`), and ~`245,000` gas per relayed sponsored transaction to prevent griefing or block gas limit DoS.

## 4. Secret, `.gitignore` & Supply-Chain Hygiene (Preventive Gate)
* Scan code, tests, configs, and docs to ensure zero hardcoded seeds, private keys, mnemonics, XMSS index files, personal notes, or machine-local OS paths (`C:\...`, `/Users/...`, `/home/...`).
* Verify `.gitignore` accurately excludes secret artifacts (`.env`, `*hexseed*`, `*mnemonic*`, `*keystore*.json`, `*wallet-backup*.json`, `wallet.json`, `secrets/`, `private-docs/`) without overly broad globs masking legitimate SDK configs/ABIs.
* Pin exact dependency versions for cryptographic and `@theqrl/*` packages.
* Verify all prerequisite ADRs (`ADR-004`, `ADR-005`, `ADR-006`, `ADR-007`) are `ACCEPTED` before auditing production implementation PRs.
