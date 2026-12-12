# Architecture Decision Records (ADR): QRLDev Ecosystem
## Formal Engineering Decisions, Trade-Offs & Open Decision Gates

> **ID:** QRL_Architecture_Decision_Records  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  

---

## 1. Governance
Every foundational architectural choice in `QRLDev` is recorded here with status `PROPOSED`, `ACCEPTED`, `DEPRECATED`, or `SUPERSEDED`. **Any** decision marked `PROPOSED` (whether awaiting an ecosystem Discovery Gate or Pending Design) MUST transition to `ACCEPTED` before production implementation begins in the corresponding sub-project, and all downstream tasks MUST remain marked `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md`.

---

## 2. Decision Log

### ADR-001: QRL 2.0 (Zond) Testnet V3 & 64-Byte Post-Quantum Address Baseline
* **Status:** `ACCEPTED`
* **Date:** 2026-12-05
* **Context:** QRL 1.x uses XMSS (no smart contracts), and QRL 2.0 Testnet V2 used 20-byte addresses (`v0.3.0` Chrome extension) that are incompatible with Testnet V3 and ShorScan.
* **Decision:** Standardize all `QRLDev` engineering strictly on **QRL 2.0 Testnet V3** (64-byte `Q` + 128 hex addresses, NIST ML-DSA-87 signatures, QRVM/Hyperion, `@theqrl/web3`, public reference RPC `https://qrlwallet.com/api/qrl-rpc/testnet`, explorer `https://shorscan.com`). Explicitly prohibit QRL 1.x XMSS and Testnet V2 20-byte tooling.
* **Consequences:** Ensures direct compatibility with QRL 2.0's active trajectory toward Mainnet and eliminates V2/V3 format mismatches.

---

### ADR-002: Hierarchical Monorepo & Antigravity Customization Architecture
* **Status:** `ACCEPTED` *(Updated 2026-12-12)*
* **Date:** 2026-12-05
* **Context:** `QRLDev` must remain completely isolated from all external workspaces while coordinating distinct domains (Stablecoin, L2 Fast-Coin, Wallet SDK, Compliance Kit, and future Apps) with reliable Antigravity rule and skill loading from the repository root.
* **Decision:**
  1. Maintain `QRLDev` as an independent Git root using portable repository-relative paths, with a supreme `GEMINI.md` that explicitly includes root `.agents/rules/*.md` via `@[label](path)` directives (kept within Antigravity's 24 KB rule limit).
  2. Organize modular sub-projects under `subprojects/<name>/`, each with its own subordinate `GEMINI.md`, prefixed `docs/` tree (`QRL_STBL_`, `QRL_FAST_`, `QRL_WLT_`, `QRL_CMP_`, `QRL_APP_<SHORT>_`), and **optional** domain-specific `.agents/skills/` (while ecosystem-wide skills such as `geoblocking-perimeter` live at root `.agents/skills/`).
  3. Register all sub-project skill directories in root `.agents/skills.json` so every skill is auto-discovered regardless of the active working directory.
* **Consequences:** Guarantees active enforcement of root rules, deterministic discovery of all 7+ workspace skills from the repo root, cross-OS portability, and zero leakage from external workspaces.

---

### ADR-003: Geoblocking-Over-KYC Compliance Perimeter for Non-Custodial Apps
* **Status:** `ACCEPTED` *(Updated 2026-12-12)*
* **Date:** 2026-12-05
* **Context:** Operating decentralized financial and payment apps internationally exposes operators to securities, derivatives, and AML/KYC regimes incompatible with non-custodial smart contracts.
* **Decision:** Keep smart contracts and self-custody wallets zero-PII and KYC-free, while mandating a centralized `subprojects/compliance-kit` enforcing Edge/API/relayer/hosted-RPC IP geoblocking (HTTP `451`) and contractual Terms + anti-VPN clauses blocking the **United States** (incl. `PR`, `VI`, `GU`, `AS`, `MP`), **Ontario (Canada)** (`CA-ON`), and **OFAC / UN / EU sanctioned territories** (`IR`, `KP`, `CU`, `SY`, and `UA-43`/`UA-40`/`UA-14`/`UA-09`) on every QRLDev-operated interface and gateway. Explicitly distinguish external third-party public RPCs (e.g., `qrlwallet.com`) as outside operator control.
* **Consequences:** Centralizes compliance maintenance, ensures full-matrix enforcement across all operated surfaces, and requires careful architectural scrutiny if any future proposal involves custodial fiat rails.

---

### ADR-004: Layer-2 Execution Architecture for Ultra-Fast, Ultra-Low-Cost Currency
* **Status:** `PROPOSED` *(Blocked on Discovery Gate `TSK-P0-03`)*
* **Date:** 2026-12-05
* **Context:** QRL 2.0 L1 blocks (~60s) and ML-DSA-87 signatures (~4.6 KB) prevent L1 ZRC-20 tokens from delivering instant, ultra-low-cost payments on their own. The ecosystem mandates that `fast-coin` operate on **Layer-2**.
* **Decision (Pending Discovery):** Evaluate whether an existing QRL 2.0 L2 / rollup / state-channel project can be adopted or extended; otherwise select between (a) Optimistic Rollup anchored to QRVM, (b) Post-Quantum Payment Channel / State-Channel Hub, or (c) Batched Sequencer / Validium with forced L1 exits.
* **Consequences:** Will lock the bridge specification, proof format, geofenced relayer boundary, and fee model inside `subprojects/fast-coin`.

---

### ADR-005: Stablecoin Collateralization & Peg Mechanism
* **Status:** `PROPOSED` *(Blocked on Discovery Gate `TSK-P0-02`)*
* **Date:** 2026-12-05
* **Context:** The ecosystem needs a reliable stablecoin while maintaining alignment with the non-custodial, Geoblocking-Over-KYC posture (`ADR-003`).
* **Decision (Pending Discovery):** First investigate whether any stablecoin project already exists on QRL 2.0. Then select the mechanism (e.g., QRL over-collateralized CDP on-chain vs. multi-collateral vs. ecosystem integration), explicitly evaluating KYC/regulatory impact of each option.
* **Consequences:** Will lock smart contract invariants, oracle dependencies, and liquidation architecture inside `subprojects/stablecoin`.

---

### ADR-006: Direct-Connect Post-Quantum Wallet Provider Standard
* **Status:** `PROPOSED` *(Blocked on Design Task `TSK-P1-02`)*
* **Date:** 2026-12-05
* **Context:** QRL Testnet V3 lacks a mature browser extension (v0.3.0 is deprecated V2), and ecosystem Apps require frictionless, direct connection to non-custodial ML-DSA-87 wallets.
* **Decision (Pending Design):** Define a QRL V3 provider interface (inspired by EIP-1193/EIP-6963, adapted for 64-byte `Q...` addresses and ML-DSA-87 signing) implemented in `subprojects/wallet-sdk` to power embedded web/PWA/extension wallets across all `QRLDev` Apps.
* **Consequences:** Unifies wallet UX across all sub-projects, insulates Apps from upstream wallet fragmentation, and blocks production SDK implementation (`TSK-P1-03`) until accepted.

---
*"Post-Quantum by Design. Verified in Code."*
