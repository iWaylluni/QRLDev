# GLOBAL CONSTITUTION: QRLDev ECOSYSTEM
## Supreme Directives for All Agents, Rules, Skills, and Sub-Projects

> **ID:** GEMINI  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  

---

## 1. IDENTITY, SOVEREIGNTY & TOTAL ISOLATION
* **Official Name:** The ecosystem is exclusively named **"QRLDev"** (single word, CamelCase).
* **Workspace Boundary:** This constitution governs the entire `QRLDev` repository root and all subordinate sub-projects within `subprojects/`.
* **Total Independence:** `QRLDev` is a 100% sovereign, standalone open-source codebase engineered natively for **QRL 2.0 (Project Zond)**. Agents operating in this workspace MUST NEVER conflate this project with any prior or external projects (such as unrelated classical blockchains or external repositories) and MUST NEVER read, reference, modify, or couple files outside the repository root unless explicitly instructed by the user.
* **Open-Source Portability:** Never hardcode machine-local absolute OS paths (e.g., `C:\...`, `/Users/...`, `/home/...`) or personal local wallet states in committed documentation, rules, skills, or code. Always use repository-relative paths.
* **Document Prefix:** All root governance, requirements, and architecture documents under `docs/` MUST use the prefix **`QRL_`**.

---

## 2. MANDATORY OFFICIAL LANGUAGE
* **Official Repository Language:** **English** is mandatory for all persisted workspace artifacts, including:
  * Governance documents, SOPs, ADRs, specifications, and `walkthrough.md`.
  * Rules (`GEMINI.md`, `.agents/rules/*.md`) and Skills (`.agents/skills/*/SKILL.md`, `subprojects/*/.agents/skills/*/SKILL.md`).
  * Smart contracts, NatSpec, source code, comments, commit messages, system logs, and User Interfaces (UIs).
* *(Note: Interactive chat with the user may occur in the user's preferred language, such as Spanish, while every persisted file in this repository strictly uses English.)*

---

## 3. TARGET BLOCKCHAIN & POST-QUANTUM BASELINE (QRL 2.0 / ZOND)
All engineering decisions MUST adhere to **QRL 2.0 (Project Zond) Testnet V3** (and future QRL 2.0 Mainnet) specifications:
* **Post-Quantum Cryptography:** NIST-standardized **ML-DSA-87** (FIPS 204, Security Level 5). Never introduce classical ECDSA (`secp256k1` / `ecrecover`) as a root of trust for user custody or settlement finality.
* **Address Format (Testnet V3 / Mainnet):** **64-byte addresses** formatted as `Q` + 128 hexadecimal characters (**129 characters total**, regex: `^Q[0-9a-fA-F]{128}$`).
* **Deprecated Formats Strictly Prohibited:** Never use QRL 1.x XMSS addresses (e.g., Desktop QRL Wallet v1.9.2 / Ledger XMSS) or deprecated Testnet V2 20-byte addresses (e.g., obsolete `QRL Web3 Wallet v0.3.0` Chrome extension) in QRL 2.0 smart contracts, scripts, or wallet integrations.
* **Execution Environment & Toolchain:** Quantum Resistant Virtual Machine (**QRVM**), **Hyperion** compiler toolchain, and **`@theqrl/web3`**.
* **Active Testnet V3 Reference Endpoints:**
  * Third-Party Public RPC: `https://qrlwallet.com/api/qrl-rpc/testnet`
  * Block Explorer: `https://shorscan.com`
  * Testnet Faucet: `https://shorscan.com/faucet`
  * Reference Web Wallet: `https://qrlwallet.com` (MyQRLWallet)
* **Base Layer Physics:** Account for QRL 2.0 L1 block times (~60 seconds) and large post-quantum signatures (~4,627 bytes for ML-DSA-87) in all architectural designs.

---

## 4. CORE ECOSYSTEM PILLARS & SUB-PROJECTS
`QRLDev` is structured as a modular ecosystem of **four foundational pillars**, each organized as a subordinate sub-project under `subprojects/`:

### I. Post-Quantum Stablecoin (`subprojects/stablecoin` — Prefix `QRL_STBL_`)
* Deliver a resilient, mathematically verifiable stablecoin for the QRL 2.0 economy.
* **Discovery Gate:** Before finalizing the peg/collateralization mechanism (`ADR-005`), investigate existing stablecoin projects or standards already active in the QRL 2.0 ecosystem.
* **Precision Mandate:** All accounting and smart contract math MUST use strict integer arithmetic (zero floating-point drift, multiply-before-divide).

### II. Ultra-Fast, Ultra-Low-Cost L2 Currency (`subprojects/fast-coin` — Prefix `QRL_FAST_`)
* Because QRL 2.0 L1 prioritizes post-quantum security (~60s block time, ML-DSA-87 signature footprint), high-frequency, near-zero-fee transactions MUST operate on a **Layer-2 (L2) architecture** anchored to QRL 2.0 L1 for final post-quantum settlement.
* **Discovery Gate:** Before finalizing the L2 architecture (`ADR-004`), investigate existing QRL 2.0 L2, rollup, or fast-payment initiatives in the ecosystem.

### III. Direct-Connect Non-Custodial Wallets (`subprojects/wallet-sdk` — Prefix `QRL_WLT_`)
* Provide non-custodial, post-quantum (ML-DSA-87) wallets and a standardized dApp Connector SDK enabling 1-click direct connection to all applications built within `QRLDev`, without relying on deprecated browser extensions.
* **Design Gate:** Do not implement production provider/SDK code until `ADR-006` transitions from `PROPOSED` to `ACCEPTED`.

### IV. Geoblocking-Over-KYC Compliance Perimeter (`subprojects/compliance-kit` — Prefix `QRL_CMP_`)
* **Non-Custodial & Zero-PII Core:** Smart contracts remain decentralized, non-custodial, and free of on-chain KYC/PII collection.
* **Mandatory Geoblocking for Operated Apps & Hosted Services:** To manage international regulatory exposure regarding securities, derivatives, and AML where KYC requirements prevent operation, all user-facing Apps, web clients, L2 relayers, and QRLDev-hosted RPC/API gateways MUST consume `subprojects/compliance-kit` and enforce `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`, barring users from:
  * **United States** (all 50 states, DC, and territories)
  * **Ontario (Canada)** (`CA-ON`)
  * **Sanctioned Territories (OFAC / UN / EU):** Iran (`IR`), North Korea (`KP`), Cuba (`CU`), Syria (`SY`), and sanctioned Ukrainian regions (`UA-43` Crimea, `UA-40` Sevastopol, `UA-14` Donetsk, `UA-09` Luhansk).
* Terms of Service MUST prohibit VPN/proxy circumvention and place legal liability for circumvention on the user.

---

## 5. SECRET & CREDENTIAL HYGIENE (ZERO TOLERANCE)
* NEVER commit, print to logs, hardcode, or store in documentation any `hex seed` (`0x` + 102 hex chars), 34-word mnemonic phrase, private key, or encrypted wallet JSON.
* Local deployment keys MUST reside exclusively in untracked `.env` files ignored by `.gitignore`.

---

## 6. HIERARCHICAL GOVERNANCE, CONSISTENCY & SUBORDINATION
* This document is the **Supreme Law** of the `QRLDev` repository.
* Every sub-project under `subprojects/` maintains a subordinate `GEMINI.md` and local `docs/QRL_<SUB>_DOCUMENT_INDEX.md`, and MAY define domain-specific `.agents/skills/` registered in `.agents/skills.json`.
* **Strict Subordination:** Sub-project rules and skills are strictly subordinate to this Global Constitution and all root rules under `.agents/rules/`. In the event of any conflict, root `GEMINI.md` prevails.
* **Preventive Consistency Mandate:** Every documentation, architecture, rule, or skill edit MUST pass the pre-commit consistency audit in `.agents/skills/sop-document-control/SKILL.md` (SSOT index sync, ADR/Tracker `BLOCKED` propagation, zero broken links, zero hardcoded OS paths, zero external repo references).

---

## 7. ACTIVE ROOT WORKSPACE RULES
The following root governance rules are automatically included and enforced on every session:

@[technical-lead-qrl](.agents/rules/technical-lead-qrl.md)

@[geoblocking-compliance](.agents/rules/geoblocking-compliance.md)

---
**"Post-Quantum by Design. Verified in Code."**
