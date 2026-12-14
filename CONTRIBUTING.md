# Contributing to QRLDev

Thank you for your interest in contributing to **QRLDev**, an open-source, post-quantum financial and payment ecosystem engineered natively for **QRL 2.0 (Project Zond RC1)** as its primary chain adapter (`ADR-008`).

---

## Core Contribution Rules

All contributions MUST adhere to [`GEMINI.md`](GEMINI.md) and [`docs/00-Meta/QRL_SOP_Document_Control.md`](docs/00-Meta/QRL_SOP_Document_Control.md):

1. **Official Language & Open-Source Portability:**
   * All tracked code, smart contracts, NatSpec, comments, documentation, commit messages, and UI text MUST be written in **English**.
   * Never commit machine-local absolute OS paths (`C:\...`, `/Users/...`, `/home/...`), external repository references, private fundraising drafts, or personal wallet states into tracked files. Keep local private drafts strictly inside gitignored `private-docs/`.
2. **Post-Quantum Native (QRL 2.0 Official Public RC1 / Mainnet):**
   * Target **512-bit QRVM**, **Hyperion**, **Keccak-512**, **`@theqrl/web3`**, **ML-DSA-87**, and **64-byte addresses** (`^Q[0-9a-fA-F]{128}$`).
   * Never introduce classical ECDSA (`secp256k1` / `ecrecover`) trust roots, QRL 1.x XMSS user wallets/channels, or deprecated Testnet V2 20-byte formats.
3. **DOC-FIRST & Preventive Consistency Discipline:**
   * Update the governing specification or ADR before submitting code changes, and do not implement past a `PROPOSED` ADR (`ADR-004`, `ADR-005`, `ADR-006`, `ADR-007`).
   * Follow the naming prefixes (`QRL_` at root; `QRL_STBL_`, `QRL_FAST_`, `QRL_WLT_`, `QRL_CMP_`, `QRL_APP_<SHORT>_` in sub-projects), run the pre-commit consistency checklist in [`.agents/skills/sop-document-control/SKILL.md`](.agents/skills/sop-document-control/SKILL.md), and synchronize the corresponding `*_DOCUMENT_INDEX.md`.
   * Register any new sub-project skill directory in [`.agents/skills.json`](.agents/skills.json).
4. **Two-Layer Regulatory Boundary & Geoblocking-Over-KYC Compliance (`ADR-003`):**
   * Keep core smart contracts, wallets, relayers, and payment channels non-custodial and Zero-PII (delegate all fiat ramps/KYC strictly to licensed third-party partners).
   * Every QRLDev-operated App, backend API, gas-sponsor/L2 relayer, or hosted RPC proxy MUST integrate `subprojects/compliance-kit` and enforce [`subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`](subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md).
5. **Zero-Tolerance Secret Hygiene:**
   * Never commit `.env` files, `hex seed` values, 34-word mnemonics, XMSS key states, or wallet keystore backups.

---

## Workflow
1. Fork the repository and create a descriptive feature branch from `main` (e.g., `feat/rc1-gas-benchmark`).
2. Keep commits focused, atomic, and formatted in English (e.g., `docs(architecture): align RC1 precompile gas and ADR-007/008`).
3. Open a Pull Request referencing the relevant Task ID from [`docs/00-Meta/QRL_Execution_Tracker.md`](docs/00-Meta/QRL_Execution_Tracker.md) or ADR.

---

## License
By contributing to `QRLDev`, you agree that your contributions will be licensed under the **Apache License 2.0** ([`LICENSE`](LICENSE)).
