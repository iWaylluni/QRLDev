---
name: qrl-zond-v3-dev
description: >-
  Provides operational runbooks, network specifications, address validation rules,
  and toolchain patterns for building, compiling, deploying, and verifying smart
  contracts and dApps on QRL 2.0 (Project Zond) Testnet V3 using Hyperion, QRVM,
  @theqrl/web3, and ShorScan. Use whenever working with QRL 2.0 RPCs, accounts,
  contracts, or deployment scripts.
---

# QRL 2.0 (Project Zond) Testnet V3 Developer Skill

## Purpose
Standardizes all QRL 2.0 Testnet V3 development, deployment, and verification workflows across `QRLDev` and prevents incompatibilities with legacy QRL 1.x (XMSS) or deprecated Testnet V2 tooling.

---

## 1. Authoritative Testnet V3 Network Specifications

| Parameter | Testnet V3 Value | Notes |
| :--- | :--- | :--- |
| **Network** | QRL 2.0 (Project Zond) Testnet V3 | Active smart-contract testnet |
| **Cryptography** | NIST **ML-DSA-87** (FIPS 204) | Post-quantum Security Level 5; signature ~4,627 bytes |
| **Address Format** | **64 bytes** (`Q` + 128 hex chars = **129 chars**) | Regex: `^Q[0-9a-fA-F]{128}$` |
| **Block Time** | ~60 seconds | Design UX/L2 around L1 latency |
| **Third-Party Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` | External JSON-RPC `POST` endpoint (blank page on browser `GET` is normal); separate from QRLDev-hosted geofenced RPC proxies |
| **Block Explorer** | `https://shorscan.com` | Formerly ZondScan (`zondscan.com` redirects here) |
| **Testnet Faucet** | `https://shorscan.com/faucet` | 100 Quanta / 24h; requires 129-char V3 address |
| **Deploy & Verify Guide** | `https://shorscan.com/learn/deploy-and-verify-contract` | Reference workflow for contract verification |
| **Reference Web Wallet** | `https://qrlwallet.com` | Generates 34-word mnemonic + `hex seed` (`0x` + 102 hex chars) |
| **Native Token** | Quanta (`QRL`), 18 decimals (Planck/Shor sub-units) | Used for L1 gas fees |

---

## 2. Hard Incompatibilities (DO NOT MIX)
* **REJECT QRL 1.x XMSS wallets/addresses** (e.g., Desktop QRL Wallet v1.9.2, Ledger XMSS): incompatible with QRL 2.0 / QRVM.
* **REJECT Testnet V2 20-byte addresses** (40 hex chars, e.g., deprecated `QRL Web3 Wallet v0.3.0` Chrome extension and `https://testnet-qrl.publicbits.dev/`): rejected by Testnet V3 and ShorScan.
* **DO NOT assume standard Ethereum `foundry`/`solc` or `ecrecover` compatibility** without verifying Hyperion/QRVM 64-byte address and opcode support first.

---

## 3. Secret & Documentation Hygiene for Deployment Scripts (Preventive Gate)
1. Store the deployer `hex seed` (`0x` + 102 hex chars) ONLY in a local untracked `.env` file (`QRL_TESTNET_HEX_SEED=...`).
2. Always provide a tracked `.env.example` with empty placeholder values.
3. Never print `process.env.QRL_TESTNET_HEX_SEED` or mnemonic phrases to console, logs, errors, or tests.
4. Before running any `git add` / `git commit`, verify `.env` and wallet keystore backups are excluded by `.gitignore`.
5. Keep personal Testnet V3 balances, faucet timestamps, and local machine setup notes out of strategic charters and work plans; record point-in-time operational verification results strictly in `walkthrough.md`.
6. When documenting RPC architecture, explicitly separate third-party public RPCs (`qrlwallet.com`) from QRLDev-operated RPC proxies (which MUST enforce `compliance-kit` HTTP `451` geoblocking).

---

## 4. Standard Verification Steps for Testnet V3 Deployments
1. Validate target deployer and recipient addresses against `^Q[0-9a-fA-F]{128}$`.
2. Confirm RPC reachability via JSON-RPC `POST` against `https://qrlwallet.com/api/qrl-rpc/testnet` (or a geofenced QRLDev-hosted RPC proxy).
3. Compile contract cleanly with the Hyperion toolchain targeting QRVM.
4. Deploy using `@theqrl/web3`, record the transaction hash and contract address in deployment logs (never secrets).
5. Verify transaction finality and contract source on `https://shorscan.com` following `https://shorscan.com/learn/deploy-and-verify-contract`.
