# QRLDev

A sovereign, post-quantum decentralized financial and payment ecosystem engineered natively for **QRL 2.0 (Project Zond) RC1** as its primary chain adapter — built around **NIST ML-DSA-87** (FIPS 204), **64-byte addresses** (`Q` + 128 hex), **512-bit / Keccak-512 QRVM state**, **crypto-agile dual-family root custody**, and a **chain-agnostic TypeScript SDK core**.

---

## Core Ecosystem Pillars

`QRLDev` is structured around **four foundational pillars** (`subprojects/`) with **no native protocol token** planned in the initial phases:

1. **Post-Quantum USD Stablecoin Rail (`subprojects/stablecoin`):** Imported/bridged USD rail (or licensed third-party issuer partner) secured on QRL 2.0 by a **Hybrid Vault** (hash-based + ML-DSA-87 root custody behind a replaceable verifier), strict period mint caps, and **Honest Layer Labeling** (`ADR-005`, `ADR-007`). QRL-collateralized CDP is deferred until deep liquidity and production oracles exist.
2. **Ultra-Fast Payment Rail (`subprojects/fast-coin`):** Phased instant-payment experience overcoming ~60s L1 blocks and ~4–6h epoch finalization — starting with **gas-sponsored transactions (~245k gas via relayers + `mldsa87verify`) and signed preconfirmations**, evolving into **non-custodial hub-and-spoke contract payment channels** (`ADR-004`; full rollups deferred).
3. **Direct-Connect Wallets & Portable SDK (`subprojects/wallet-sdk`):** Chain-agnostic TypeScript core (`KeyKit`, vault policies, `ChainAdapter` — `ADR-008`) plus direct-connect non-custodial ML-DSA-87 wallets supporting signature-scheme descriptors and gasless UX (`ADR-006`).
4. **Geoblocking-Over-KYC Compliance (`subprojects/compliance-kit`):** Strict two-layer regulatory boundary (`ADR-003`): Zero-PII non-custodial protocol/SDK with mandatory HTTP `451` IP geoblocking and contractual restrictions (`US` + territories, `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`/`40`/`14`/`09`) across all QRLDev-operated surfaces, while any fiat on/off-ramp or fiat-backed minting/redemption KYC is delegated to licensed third-party regulated partners.

---

## Active QRL 2.0 RC1 Reference

| Parameter | Value |
| :--- | :--- |
| **Target Network** | QRL 2.0 (Project Zond) Official Public **RC1** *(Mainnet ETA TBD)* |
| **Daily / Root Cryptography** | NIST **ML-DSA-87** (FIPS 204) daily + dual-family hash root vault (`ADR-007`, upgrade path to SLH-DSA FIPS 205) |
| **Address & State Format** | 64 bytes (`Q` + 128 hex = 129 chars), 512-bit state words, Keccak-512 |
| **L1 Cadence & Finality** | ~60s blocks; ~4–6h epoch finalization |
| **Key Precompiles (RC1)** | `0x03` ML-DSA-87 (`125,000` gas), `0x06` SHAKE256 (`240 + 48`/64B word), `0x07` XMSS (migration verifier; permanence pending `TSK-P0-05`) |
| **Relayed Sponsorship Budget** | ~`245,000` gas/check (`mldsa87verify`, Keccak-512 `"\x19QRL Signed Message:\n"`, context `"ZOND"`, `0x01`) |
| **Third-Party Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` *(migrated to RC1)* |
| **Block Explorer & Faucet** | `https://shorscan.com` | `https://shorscan.com/faucet` *(migrated to RC1)* |
| **Reference Web Wallet** | `https://qrlwallet.com` |
| **Core-Dev Discussions** | `https://github.com/orgs/theQRL/discussions` |

---

## Repository Structure

```text
QRLDev/
├── GEMINI.md                     # Supreme Global Constitution (includes root rules)
├── README.md                     # Ecosystem overview (this file)
├── CONTRIBUTING.md               # Contribution rules & workflow
├── SECURITY.md                   # Post-quantum vulnerability reporting policy
├── LICENSE                       # Apache License 2.0
├── .gitignore                    # Secret, private-docs & build artifact exclusions
├── walkthrough.md                # Living verification and execution log
├── .agents/                      # Root Agent Rules, Skills & skills.json registry
├── docs/                         # Master Documentation Tree (SSOT: QRL_DOCUMENT_INDEX.md)
└── subprojects/
    ├── stablecoin/               # Subordinate sub-project (Prefix: QRL_STBL_)
    ├── fast-coin/                # Subordinate sub-project (Prefix: QRL_FAST_)
    ├── wallet-sdk/               # Subordinate sub-project (Prefix: QRL_WLT_)
    ├── compliance-kit/           # Shared Geoblocking & Legal Module (Prefix: QRL_CMP_)
    └── apps/                     # Future user-facing dApps (Prefix: QRL_APP_<SHORT>_)
```

---

## Documentation Tree
See [`docs/QRL_DOCUMENT_INDEX.md`](docs/QRL_DOCUMENT_INDEX.md) for the Single Source of Truth (SSOT):
* **[Global Constitution](GEMINI.md)**
* **[SOP Document Control](docs/00-Meta/QRL_SOP_Document_Control.md)**
* **[Master Work Plan](docs/00-Meta/QRL_Master_Work_Plan.md)**
* **[Execution Tracker](docs/00-Meta/QRL_Execution_Tracker.md)**
* **[Ecosystem Charter](docs/01-Requirements/QRL_Ecosystem_Charter.md)**
* **[Architecture Overview](docs/02-Architecture/QRL_Architecture_Overview.md)**
* **[Architecture Decision Records](docs/02-Architecture/QRL_Architecture_Decision_Records.md)**

---

## Open Source, Security & Contributing
* **License:** [Apache License 2.0](LICENSE)
* **Security Policy:** [SECURITY.md](SECURITY.md)
* **Contributing Guidelines:** [CONTRIBUTING.md](CONTRIBUTING.md)

---
*"Post-Quantum by Design. Verified in Code."*
