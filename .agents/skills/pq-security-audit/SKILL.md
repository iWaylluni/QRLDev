---
name: pq-security-audit
description: >-
  Runs pre- and post-implementation post-quantum and smart contract security
  checklists for QRVM/Hyperion contracts, L2 bridges, wallets, and Web3 clients
  in the QRLDev ecosystem. Use before writing and before finalizing any smart
  contract, cryptographic module, bridge, or wallet code.
---

# Post-Quantum & QRVM Security Audit Skill

## Purpose
Guarantees cryptographic soundness, smart contract safety, and economic solvency across QRL 2.0 L1 contracts, L2 fast-payment protocols, stablecoin engines, and ML-DSA-87 wallet integrations.

---

## 1. Post-Quantum Cryptographic Integrity
* **No Classical Trust Downgrades:** Verify zero reliance on ECDSA (`secp256k1`), RSA, or Ethereum `ecrecover` for ownership, authorization, bridge consensus, or withdrawal verification.
* **ML-DSA-87 Handling:** Verify signatures, public keys, and seeds conform strictly to QRL 2.0 Testnet V3 / FIPS 204 specs (`hex seed` `0x` + 102 hex chars; 64-byte `Q...` addresses).
* **Domain Separation & Replay Protection:** Any signed off-chain intent, meta-transaction, or L2 message MUST bind `chainId`, `verifyingContract`, monotonic `nonce`, and explicit `expiresAt` timestamp.

## 2. QRVM / Hyperion Smart Contract Safety
* **Checks-Effects-Interactions (CEI):** State updates MUST precede external calls; apply reentrancy guards on all fund-moving and state-resolving entrypoints.
* **Integer Precision & Zero-Truncation:** All token/stablecoin math MUST use strict integer arithmetic with multiply-before-divide (`(amount * rate) / scale`), explicit rounding direction favoring protocol solvency, and zero dust-drain exploits.
* **Address Validation:** Explicitly reject zero addresses and validate 64-byte QRL V3 address formats at SDK/API boundaries.
* **Access Control & Circuit Breakers:** Enforce role-based access control (multi-sig target for Mainnet), timelocks on sensitive parameter changes, and emergency pause guards where appropriate.

## 3. Economic, Stablecoin & L2 Bridge Vectors
* **Stablecoin Solvency:** Audit collateralization ratios, liquidation incentives, bad-debt socialization, and oracle freshness/deviation circuit breakers.
* **L1↔L2 Bridge & Exit Safety:** Verify users retain a trust-minimized forced-exit path to QRL L1 even if L2 sequencers/operators go offline or censor transactions.
* **Gas & DoS Resistance:** Account for large ML-DSA-87 calldata (~4,627 bytes / ~4.6 KB per signature) to prevent block gas limit DoS in batch settlement or multi-sig verification loops.

## 4. Secret, `.gitignore` & Supply-Chain Hygiene (Preventive Gate)
* Scan code, tests, configs, and docs to ensure zero hardcoded seeds, private keys, mnemonics, personal wallet states, or machine-local OS paths (`C:\...`, `/Users/...`, `/home/...`).
* Verify `.gitignore` accurately blocks secret artifacts (`.env`, `*hexseed*`, `*mnemonic*`, `*keystore*.json`, `*wallet-backup*.json`, `wallet.json`, `secrets/`) without overly broad globs (such as `*wallet*.json`) that could accidentally mask legitimate SDK configs or ABI files.
* Pin exact dependency versions for cryptographic and `@theqrl/*` packages.
* Verify all prerequisite ADRs (`ADR-004`, `ADR-005`, `ADR-006`) are `ACCEPTED` before auditing production implementation PRs.
