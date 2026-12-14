---
name: qrl-zond-v3-dev
description: >-
  Provides operational runbooks, network specifications, precompile gas schedules,
  signing formats, address validation rules, and toolchain patterns for building,
  compiling, deploying, and verifying smart contracts and dApps on QRL 2.0
  (Project Zond) Official Public RC1 using Hyperion, QRVM, @theqrl/web3, and
  ShorScan. Use whenever working with QRL 2.0 RPCs, accounts, contracts,
  relayers, or deployment scripts.
---

# QRL 2.0 (Project Zond) Official Public RC1 Developer Skill

## Purpose
Standardizes all QRL 2.0 Official Public RC1 development, gas-sponsored relayer signing, deployment, and verification workflows across `QRLDev` and prevents incompatibilities with legacy QRL 1.x (XMSS) user accounts or deprecated Testnet V2 tooling.

---

## 1. Authoritative QRL 2.0 RC1 Network Specifications (Confirmed Dec 2026)

| Parameter | QRL 2.0 RC1 Value | Notes |
| :--- | :--- | :--- |
| **Network** | QRL 2.0 (Project Zond) **Official Public RC1** | Public repos, ShorScan & MyQRLWallet migrated to RC1; Mainnet ETA TBD |
| **Cryptography** | NIST **ML-DSA-87** (FIPS 204) | Security Level 5; signature ~4,627 bytes, pubkey ~2,592 bytes |
| **Address & State Format** | **64 bytes** (`^Q[0-9a-fA-F]{128}$`, 129 chars), **512-bit state**, **Keccak-512** | Incompatible with 20-byte / 256-bit / Keccak-256 EVM bytecode |
| **Block Time & Finality** | **~60s blocks**; **~4–6 hour epoch finalization** | Design bridges, settlement & UX around 4–6h finality |
| **Precompiles (RC1 defined, not final)** | `0x03` `mldsa87verify`: **`125,000` gas**; `0x06` `SHAKE256`: **`240 + 48`/64B word**; `0x07` `XMSS`: TBD | Confirm `0x07` gas & post-migration Mainnet permanence via `TSK-P0-05` |
| **Gas Sponsorship / AA** | No native protocol AA yet; relayers + contracts via `mldsa87verify` | Budget **~`245,000` gas** per relayed ML-DSA-87 verification |
| **Standard Message Signing** | `@theqrl/web3` `accounts.sign`: **Keccak-512** of `"\x19QRL Signed Message:\n" + length + message`, context `"ZOND"`, descriptor `0x01` | Reconstructable on-chain; no `ecrecover` (rewrite `permit` / EIP-712 natively) |
| **SLH-DSA (FIPS 205)** | In `go-qrllib` only (not in wallets) | Parameters & timeline undecided; evaluated around QRL 2.0 mainnet |
| **Third-Party Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` | Migrated to RC1; external JSON-RPC `POST` (separate from QRLDev geofenced proxies) |
| **Block Explorer & Faucet** | `https://shorscan.com` | `https://shorscan.com/faucet` | Migrated to official public RC1 (`@moscowchill.qrl`) |
| **Deploy & Verify Guide** | `https://shorscan.com/learn/deploy-and-verify-contract` | Reference workflow for contract verification |
| **Reference Web Wallet** | `https://qrlwallet.com` | 34-word mnemonic + `hex seed` (`0x` + 102 hex chars) |
| **Native Token** | Quanta (`QRL`), 18 decimals (Planck/Shor sub-units) | Used for L1 gas fees |
| **Core-Dev Support** | `https://github.com/orgs/theQRL/discussions` | Public technical channel; file RC1 bugs in respective GitHub repo Issues |

---

## 2. Hard Incompatibilities (DO NOT MIX)
* **REJECT QRL 1.x XMSS wallets/addresses** for user accounts, daily transfers, and payment channels. *(XMSS `0x07` is evaluated solely as an offline root-vault co-signer pending `TSK-P0-05` permanence confirmation—never for frequent signing.)*
* **REJECT Testnet V2 20-byte addresses** (40 hex chars, e.g., deprecated `QRL Web3 Wallet v0.3.0` and `https://testnet-qrl.publicbits.dev/`): obsolete and incompatible with RC1.
* **DO NOT assume 1:1 Ethereum Solidity / `foundry` / `ecrecover` / EIP-2612 compatibility:** QRVM uses 64-byte addresses, 512-bit words, and Keccak-512; smart contracts must be authored, ported, and audited specifically for Hyperion/QRVM (`ADR-008`).

---

## 3. Secret & Documentation Hygiene for Deployment Scripts (Preventive Gate)
1. Store deployer `hex seed` (`0x` + 102 hex chars) ONLY in a local untracked `.env` file (`QRL_RC1_HEX_SEED=...` / `QRL_TESTNET_HEX_SEED=...`).
2. Always provide a tracked `.env.example` with empty placeholder values.
3. Never print seeds, mnemonics, or XMSS key indices to console, logs, errors, or tests.
4. Before committing, verify `.env`, wallet backups, and `private-docs/` are excluded by `.gitignore`.
5. Keep personal RC1/testnet balances and local machine setup notes out of strategic charters and work plans; record point-in-time verification snapshots strictly in `walkthrough.md`.
6. Explicitly separate third-party public RPCs (`qrlwallet.com`) from QRLDev-operated RPC proxies (which MUST enforce `compliance-kit` HTTP `451` geoblocking).

---

## 4. Standard Verification Steps for QRL 2.0 RC1 Deployments
1. Validate target deployer and recipient addresses against `^Q[0-9a-fA-F]{128}$`.
2. Confirm RC1 RPC reachability via JSON-RPC `POST` and verify chain ID / RC1 genesis alignment.
3. Compile cleanly with the RC1-compatible Hyperion toolchain targeting 512-bit QRVM.
4. Benchmark actual gas costs of `0x03`, `0x06`, `0x07`, and relayed `mldsa87verify` (~245k gas) before locking channel/vault economics.
5. Deploy using `@theqrl/web3`, record tx hash and contract address in deployment logs (never secrets), and verify source on `https://shorscan.com`.
