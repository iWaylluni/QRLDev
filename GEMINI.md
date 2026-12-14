# GLOBAL CONSTITUTION: QRLDev ECOSYSTEM
## Supreme Directives for All Agents, Rules, Skills, and Sub-Projects

> **ID:** GEMINI  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  

---

## 1. IDENTITY, SOVEREIGNTY & TOTAL ISOLATION
* **Official Name:** The ecosystem is exclusively named **"QRLDev"** (single word, CamelCase).
* **Workspace Boundary:** This constitution governs the entire `QRLDev` repository root and all subordinate sub-projects within `subprojects/`.
* **Total Independence:** `QRLDev` is a 100% sovereign, standalone open-source codebase engineered natively for **QRL 2.0 (Project Zond)** as its primary chain adapter (`ADR-008`). Agents MUST NEVER conflate this project with external repositories or read/reference/modify files outside the repository root unless explicitly instructed by the user.
* **Open-Source Portability & Privacy:** Never hardcode machine-local absolute OS paths (`C:\...`, `/Users/...`, `/home/...`), personal names/fundraising notes, or local wallet states in tracked files. Always use repository-relative paths. Keep any private/non-English working notes strictly inside gitignored `private-docs/`.
* **Document Prefix:** All root governance, requirements, and architecture documents under `docs/` MUST use the prefix **`QRL_`**.

---

## 2. MANDATORY OFFICIAL LANGUAGE
* **Official Repository Language:** **English** is mandatory for all tracked workspace artifacts (docs, SOPs, ADRs, `walkthrough.md`, rules, skills, contracts, NatSpec, code, comments, commit messages, logs, and UIs).
* *(Interactive chat with the user may occur in any preferred language, such as Spanish, while every tracked file in this repository strictly uses English.)*

---

## 3. TARGET BLOCKCHAIN & POST-QUANTUM BASELINE (QRL 2.0 / ZOND RC1)
All QRL 2.0 adapter engineering MUST adhere to **QRL 2.0 (Project Zond) Official Public RC1** (and future QRL 2.0 Mainnet; no Mainnet ETA yet):
* **Post-Quantum Cryptography & Crypto-Agility (`ADR-007`):**
  * **Daily User Transactions & Payment Channels:** NIST **ML-DSA-87** (FIPS 204, Security Level 5) exclusively. Never introduce classical ECDSA (`secp256k1` / `ecrecover`) as a trust root.
  * **High-Value Root Operations (Hybrid Vault):** Policy targets dual-family verification (`M-of-N ML-DSA-87` **AND** `1 hash-based signature`) behind a timelocked, replaceable verifier module—using `XMSS` strictly offline in RC1/testnet pending core-dev confirmation of `0x07` permanence (`TSK-P0-05`), and upgrading to stateless **SLH-DSA (FIPS 205)** once QRL finalizes parameters and activates it.
* **Address & State Format (RC1 / Mainnet):** **64-byte addresses** (`^Q[0-9a-fA-F]{128}$`, 129 chars), **512-bit state words**, and **Keccak-512** hashing (`go-qrl`). Hyperion contracts are NOT 1:1 portable to 256-bit/20-byte EVM chains (`ADR-008`).
* **Deprecated Formats Strictly Prohibited:** Reject QRL 1.x XMSS user wallets (e.g., Desktop v1.9.2 / Ledger XMSS) for daily accounts or payment channels, and reject deprecated Testnet V2 20-byte addresses (`v0.3.0` extension). *(XMSS is allowed solely inside the offline root-vault verifier pending `TSK-P0-05`, never in user wallets or channels.)*
* **Execution, Precompiles & Sponsorship Physics:**
  * **Toolchain:** **QRVM**, **Hyperion**, **`@theqrl/web3`**.
  * **Base Layer Physics:** ~60-second blocks, **~4–6 hour epoch finalization**, ~4,627-byte ML-DSA-87 signatures, and no native protocol-level Account Abstraction yet.
  * **On-Chain Precompiles (RC1 defined, not final):** `0x03` (`mldsa87verify`: `125,000` gas), `0x06` (`SHAKE256`: `240 + 48` gas/64B word), `0x07` (`XMSS` migration verifier: cost/permanence pending `TSK-P0-05`).
  * **Gas Sponsorship:** Relayers + contracts calling `mldsa87verify` (~`245,000` gas per relayed check; Keccak-512 over `"\x19QRL Signed Message:\n" + length + message`, context `"ZOND"`, descriptor `0x01`).
* **Active RC1 Reference Endpoints & Channels:**
  * Block Explorer (migrated to RC1): `https://shorscan.com` | Faucet: `https://shorscan.com/faucet`
  * Reference Web Wallet & Public RPC (migrated to RC1): `https://qrlwallet.com` | `https://qrlwallet.com/api/qrl-rpc/testnet`
  * Core-Dev Technical Discussions: `https://github.com/orgs/theQRL/discussions`

---

## 4. CORE ECOSYSTEM PILLARS & SUB-PROJECTS
`QRLDev` is structured as a modular ecosystem of **four foundational pillars** (`subprojects/`) built around a chain-agnostic TypeScript/SDK core with QRL 2.0 as the primary chain adapter (`ADR-008`), and **no native protocol token** planned in the initial phases:

### I. Post-Quantum Stablecoin (`subprojects/stablecoin` — Prefix `QRL_STBL_`)
* Deliver a resilient USD rail for QRL 2.0 with **Honest Layer Labeling** (explicitly declaring which layers are post-quantum vs. classical origin/fiat reserves), strict **period mint caps**, and a **Hybrid Vault (`ADR-007`)**.
* **Scope Gate (`ADR-005`):** Initial phase targets an **imported/bridged USD rail (or licensed third-party issuer partner)** rather than a QRL-collateralized CDP (deferred until deep QRL/USD liquidity and production oracles exist). All accounting MUST use strict integer math (multiply-before-divide).

### II. Ultra-Fast, Ultra-Low-Cost L2 Payments (`subprojects/fast-coin` — Prefix `QRL_FAST_`)
* Overcome ~60s blocks and ~4–6h finality with a phased payment rail (`ADR-004`): **gas-sponsored transactions (~245k gas) + signed preconfirmations** first, evolving into **non-custodial hub-and-spoke contract payment channels** (strictly ML-DSA-87; NEVER XMSS in channels; full rollups deferred out of the critical path).

### III. Direct-Connect Non-Custodial Wallets & Portable SDK (`subprojects/wallet-sdk` — Prefix `QRL_WLT_`)
* Provide a chain-agnostic TypeScript SDK core (`KeyKit`, policy engine, `ChainAdapter` — `ADR-008`) and direct-connect non-custodial ML-DSA-87 wallets supporting signature-scheme descriptors and gas-sponsored UX (`ADR-006`).
* **Design Gate:** Do not ship production provider/SDK code until `ADR-006` transitions from `PROPOSED` to `ACCEPTED`.

### IV. Geoblocking-Over-KYC Compliance Perimeter (`subprojects/compliance-kit` — Prefix `QRL_CMP_`)
* **Two-Layer Regulatory Boundary (`ADR-003`):** QRLDev's protocol, wallets, SDK, sponsored relayers, and contract payment channels remain **non-custodial and Zero-PII** (no unlicensed custodial ledger). Any fiat on/off-ramp or fiat-backed minting/redemption KYC MUST be handled strictly by a **licensed third-party regulated partner**.
* **Mandatory Geoblocking on All QRLDev-Operated Interfaces:** Every operated App, web client, API, L2 relayer, and hosted RPC proxy MUST consume `subprojects/compliance-kit` and enforce `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md` (`US` + territories, `CA-ON`, and OFAC/UN/EU sanctioned regions: `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`).

---

## 5. SECRET & CREDENTIAL HYGIENE (ZERO TOLERANCE)
* NEVER commit, print to logs, hardcode, or store in documentation any `hex seed` (`0x` + 102 hex chars), 34-word mnemonic phrase, private key, XMSS key state, or encrypted wallet keystore backup.
* Local deployment keys MUST reside exclusively in untracked `.env` files ignored by `.gitignore`.

---

## 6. HIERARCHICAL GOVERNANCE, CONSISTENCY & SUBORDINATION
* This document is the **Supreme Law** of `QRLDev`.
* Every sub-project under `subprojects/` maintains a subordinate `GEMINI.md` and local `docs/QRL_<SUB>_DOCUMENT_INDEX.md`, and MAY define domain-specific `.agents/skills/` registered in `.agents/skills.json`.
* **Strict Subordination:** Sub-project rules and skills are strictly subordinate to root `GEMINI.md` and all root rules under `.agents/rules/`.
* **Preventive Consistency Mandate:** Every edit MUST pass the pre-commit consistency audit in `.agents/skills/sop-document-control/SKILL.md` (SSOT index sync, ADR/Tracker `BLOCKED` propagation, zero broken links, zero hardcoded OS paths, zero external repo references).

---

## 7. ACTIVE ROOT WORKSPACE RULES
The following root governance rules are automatically included and enforced on every session:

@[technical-lead-qrl](.agents/rules/technical-lead-qrl.md)

@[geoblocking-compliance](.agents/rules/geoblocking-compliance.md)

---
**"Post-Quantum by Design. Verified in Code."**
