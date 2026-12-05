# QRLDev

A sovereign, post-quantum decentralized financial and application ecosystem engineered natively for **QRL 2.0 (Project Zond)** — featuring a post-quantum **Stablecoin**, an ultra-fast low-cost **Layer-2 Currency**, **Direct-Connect Wallets**, and a **Geoblocking-Over-KYC Compliance Perimeter**.

---

## Core Ecosystem Pillars

1. **Post-Quantum Native (QRL 2.0 / Zond):** Built for QRVM, Hyperion, `@theqrl/web3`, 64-byte addresses (`Q` + 128 hex), and NIST **ML-DSA-87** (FIPS 204) signatures.
2. **Stablecoin (`subprojects/stablecoin`):** Resilient dollar-pegged asset for the QRL 2.0 economy (model pending Phase-0 ecosystem discovery).
3. **Ultra-Fast L2 Currency (`subprojects/fast-coin`):** Sub-second, ultra-low-cost Layer-2 currency anchored to QRL 2.0 L1 for post-quantum settlement finality (architecture pending Phase-0 ecosystem discovery).
4. **Direct-Connect Wallets (`subprojects/wallet-sdk`):** Non-custodial ML-DSA-87 wallets and a unified Connector SDK linking directly to all ecosystem dApps.
5. **Geoblocking-Over-KYC Compliance (`subprojects/compliance-kit`):** Zero-PII, non-custodial protocol design paired with mandatory IP geoblocking and contractual restrictions (blocking US, Ontario/Canada, Iran, North Korea, and other sanctioned jurisdictions) across all Apps and hosted services.

---

## Active Testnet V3 Reference

| Parameter | Value |
| :--- | :--- |
| **Network** | QRL 2.0 (Project Zond) Testnet V3 |
| **Signature Scheme** | ML-DSA-87 (FIPS 204, Security Level 5) |
| **Address Format** | 64 bytes (`Q` + 128 hex chars = 129 chars) |
| **Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` |
| **Block Explorer** | `https://shorscan.com` |
| **Testnet Faucet** | `https://shorscan.com/faucet` |
| **Reference Web Wallet** | `https://qrlwallet.com` |

---

## Repository Structure

```text
C:\QRLDev\
├── GEMINI.md                     # Supreme Global Constitution
├── README.md                     # Ecosystem overview (this file)
├── walkthrough.md                # Living verification and execution log
├── .agents\                      # Root Agent Rules & Skills
├── docs\                         # Master Documentation Tree (SSOT: QRL_DOCUMENT_INDEX.md)
└── subprojects\
    ├── stablecoin\               # Subordinate sub-project (Prefix: QRL_STBL_)
    ├── fast-coin\                # Subordinate sub-project (Prefix: QRL_FAST_)
    ├── wallet-sdk\               # Subordinate sub-project (Prefix: QRL_WLT_)
    ├── compliance-kit\           # Shared Geoblocking & Legal Module (Prefix: QRL_CMP_)
    └── apps\                     # Future user-facing dApps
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
