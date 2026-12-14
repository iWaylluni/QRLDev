# Architecture Decision Records (ADR): QRLDev Ecosystem
## Formal Engineering Decisions, Trade-Offs & Open Decision Gates

> **ID:** QRL_Architecture_Decision_Records  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  

---

## 1. Governance
Every foundational architectural choice in `QRLDev` is recorded here with status `PROPOSED`, `ACCEPTED`, `DEPRECATED`, or `SUPERSEDED`. **Any** decision marked `PROPOSED` (whether awaiting an ecosystem Discovery Gate, Core-Dev confirmation, or Pending Design) MUST transition to `ACCEPTED` before production implementation begins in the corresponding sub-project, and all downstream tasks MUST remain marked `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md`.

---

## 2. Decision Log

### ADR-001: QRL 2.0 (Zond) Official Public RC1 & 512-Bit / 64-Byte Post-Quantum Baseline
* **Status:** `ACCEPTED` *(Updated 2026-12-14)*
* **Date:** 2026-12-05
* **Context:** QRL 1.x uses stateful XMSS without smart contracts, and QRL 2.0 Testnet V2 used 20-byte addresses (`v0.3.0`) now superseded by **QRL 2.0 Official Public RC1**. On 2026-12-12, QRL team communications confirmed that RC1 is live, public repositories and community tooling (`ShorScan` / `qrlwallet.com` by `@moscowchill.qrl`) have migrated to official RC1, there is no fixed Mainnet ETA yet, the state layer uses **512-bit words / Keccak-512**, epoch finalization takes **~4–6 hours**, and on-chain precompiles are defined at `0x03` (`mldsa87verify`: `125,000` gas), `0x06` (`SHAKE256`: `240 + 48`/64B word), and `0x07` (`XMSS` migration verifier).
* **Decision:** Standardize QRL 2.0 adapter engineering strictly on **Official Public RC1** (and future Mainnet): 64-byte addresses (`^Q[0-9a-fA-F]{128}$`), 512-bit/Keccak-512 QRVM state, NIST ML-DSA-87 daily signatures, Hyperion, `@theqrl/web3`, ShorScan (`https://shorscan.com`), and `https://github.com/orgs/theQRL/discussions` for core-dev queries. Reject Testnet V2 20-byte tooling and prohibit QRL 1.x XMSS for user wallets or payment channels. *(XMSS `0x07` is permitted solely as an optional offline root-vault co-signer inside a replaceable verifier per `ADR-007`, pending permanence confirmation in `TSK-P0-05`.)*
* **Consequences:** Eliminates V2/V3/RC1 drift, aligns gas budgeting (~125k precompile / ~245k relayed check) and bridge finality assumptions (~4–6h) with real QRL 2.0 physics.

---

### ADR-002: Hierarchical Monorepo & Antigravity Customization Architecture
* **Status:** `ACCEPTED` *(Updated 2026-12-12)*
* **Date:** 2026-12-05
* **Context:** `QRLDev` must remain completely isolated from external workspaces while coordinating distinct domains (Stablecoin, Fast Payments, Wallet SDK, Compliance Kit, and future Apps) with reliable Antigravity rule and skill loading from the repository root.
* **Decision:**
  1. Maintain `QRLDev` as an independent Git root using portable repository-relative paths, with a supreme `GEMINI.md` that explicitly includes root `.agents/rules/*.md` via `@[label](path)` directives (kept safely within Antigravity's 24 KB rule limit).
  2. Organize modular sub-projects under `subprojects/<name>/`, each with its own subordinate `GEMINI.md`, prefixed `docs/` tree (`QRL_STBL_`, `QRL_FAST_`, `QRL_WLT_`, `QRL_CMP_`, `QRL_APP_<SHORT>_`), and **optional** domain-specific `.agents/skills/` (while ecosystem-wide skills such as `geoblocking-perimeter` live at root `.agents/skills/`).
  3. Register all sub-project skill directories in root `.agents/skills.json` so every skill is auto-discovered regardless of the active working directory.
* **Consequences:** Guarantees active enforcement of root rules, deterministic discovery of all workspace skills from the repo root, cross-OS portability, and zero leakage from external workspaces.

---

### ADR-003: Two-Layer Regulatory Boundary & Geoblocking-Over-KYC Perimeter
* **Status:** `ACCEPTED` *(Updated 2026-12-14)*
* **Date:** 2026-12-05
* **Context:** Operating decentralized financial and payment apps internationally exposes operators to securities, derivatives, VASP, and AML/KYC regimes. Meanwhile, real-world USD adoption requires fiat on/off-ramps that trigger statutory KYC/licensing if operated directly.
* **Decision:** Enforce a strict **Two-Layer Regulatory Boundary**:
  1. **QRLDev Non-Custodial Open-Source Layer (`Geoblocking-Over-KYC`, Zero-PII):** Core smart contracts, self-custody wallets, SDK, gas-sponsored relayers, and contract payment channels remain non-custodial and Zero-PII. QRLDev does **not** operate an unlicensed custodial ledger or directly hold client fiat funds. Every QRLDev-operated frontend, API, relayer, and hosted RPC proxy MUST consume `subprojects/compliance-kit` enforcing Edge/API HTTP `451` geoblocking and anti-VPN Terms blocking **US** (incl. `PR`, `VI`, `GU`, `AS`, `MP`), **`CA-ON`**, and **OFAC/UN/EU sanctioned regions** (`IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`).
  2. **Third-Party Regulated Partner Layer:** Any fiat on/off-ramp or fiat-backed minting/redemption KYC MUST be executed exclusively by an independent, **licensed third-party regulated partner**. External third-party public RPCs (`qrlwallet.com`) are likewise documented outside QRLDev operator control.
* **Consequences:** Preserves non-custodial integrity and Zero-PII discipline across QRLDev software while enabling compliant real-world USD access through licensed partners.

---

### ADR-004: Phased Fast-Payment Architecture (Gas Sponsorship -> Contract Payment Channels)
* **Status:** `PROPOSED` *(Direction Narrowed 2026-12-14; Blocked on Discovery `TSK-P0-03` & RC1 Gas Benchmark `TSK-P0-04`)*
* **Date:** 2026-12-05
* **Context:** QRL 2.0 L1 has ~60s block times, ~4–6h epoch finalization, ~4,627-byte ML-DSA-87 signatures, and no native protocol-level Account Abstraction yet. Full rollups/validiums require bespoke 512-bit/ML-DSA stacks out of reach for a lean team and are premature before chain congestion exists; meanwhile, Lightning-style ECDSA channels do not port to post-quantum algebra, and operating an unlicensed custodial ledger violates `ADR-003`. QRL confirmed on 2026-12-12 that gas sponsorship works today via relayers + smart contracts calling `mldsa87verify` (~`245,000` gas per check).
* **Proposed Decision (Pending `TSK-P0-03` / `TSK-P0-04` Sign-Off):**
  1. **Remove full Rollup / Validium from the critical path** (deferred to long-term Phase 6+ scaling / signature-aggregation research).
  2. **Stage 1 (Phase 1–2 Demo & Initial UX):** Deliver frictionless UX via **gas-sponsored meta-transactions** (relayer + `mldsa87verify`, Keccak-512 `"ZOND"` `0x01`, budgeted at ~245k gas) plus signed preconfirmations so users never need native QRL before paying.
  3. **Stage 2 (Post-Mainnet Payment Scaling):** Deploy **non-custodial hub-and-spoke contract payment channels** with on-chain `mldsa87verify` (`125,000` gas) dispute resolution and trust-minimized L1 forced exits. **Strictly ML-DSA-87 only; NEVER use stateful XMSS in payment channels.**
* **Consequences:** Delivers immediate gasless payment UX in RC1 with realistic engineering scope, preserves non-custodial forced-exit guarantees, and avoids premature rollup complexity.

---

### ADR-005: Imported USD Stablecoin Rail, Period Mint Caps & Honest Layer Labeling
* **Status:** `PROPOSED` *(Direction Narrowed 2026-12-14; Blocked on Discovery `TSK-P0-02` & `ADR-007` / `TSK-P0-05`)*
* **Date:** 2026-12-05
* **Context:** Ecosystem research confirmed QRL 2.0 currently has no production stablecoin, no price oracles, and shallow QRL/USD liquidity—making a QRL-collateralized CDP vulnerable to liquidation spirals and bad debt. Furthermore, recent industry stablecoin failures stemmed from uncapped privileged minting keys, and bridging/fiat reserves remain classical outside the QRL ledger.
* **Proposed Decision (Pending `TSK-P0-02` / `TSK-P0-05` Sign-Off):**
  1. **Defer QRL-collateralized CDP** until deep QRL/USD liquidity pools and production oracles exist.
  2. **Initial USD Rail:** Target an **imported/bridged USD token** (clearly labeled as bridged) or integration with a **licensed third-party white-label issuer partner** (`ADR-003`), governed on QRL 2.0 by the **Hybrid Root Vault (`ADR-007`)** with strict **per-period mint caps**, timelocks, and public proof-of-reserves.
  3. **Honest Layer Labeling:** Every contract, UI, and specification MUST explicitly declare which layers are post-quantum (QRL custody, transfers, root vault) vs. classical (origin bridge, off-chain fiat reserves, third-party fiat ramp).
  4. **No Native Protocol Token:** Do not launch a separate governance/utility token in initial phases.
* **Consequences:** Avoids catastrophic CDP insolvency on thin liquidity, eliminates uncapped single-key mint risk, and keeps claims defensible under technical and institutional scrutiny.

---

### ADR-006: Direct-Connect Post-Quantum Wallet Provider Standard (RC1 & Gasless UX)
* **Status:** `PROPOSED` *(Updated 2026-12-14; Blocked on Design Task `TSK-P1-02`)*
* **Date:** 2026-12-05
* **Context:** QRL 2.0 RC1 lacks a mature browser extension, uses 64-byte `Q...` addresses with ML-DSA-87 and Keccak-512 `"ZOND"` `0x01` message signing (no `ecrecover`), and requires gasless meta-tx signing UX plus future crypto-agility (SLH-DSA).
* **Proposed Decision (Pending `TSK-P1-02`):** Define a QRL 2.0 provider interface (inspired by EIP-1193/EIP-6963, adapted for 64-byte `Q...` addresses, signature-scheme descriptors, Keccak-512 `"\x19QRL Signed Message:\n"` `"ZOND"` `0x01` signing, and gas-sponsored meta-tx intents) built atop the chain-agnostic SDK core (`ADR-008`) inside `subprojects/wallet-sdk`.
* **Consequences:** Unifies 1-click wallet UX across all `QRLDev` Apps, enables gasless USD transfers from day one, and blocks production SDK implementation (`TSK-P1-03`) until accepted.

---

### ADR-007: Dual-Family Post-Quantum Signature Policy & Modular Crypto-Agility
* **Status:** `PROPOSED` *(Blocked on Core-Dev Confirmation `TSK-P0-05` & RC1 Gas Benchmark `TSK-P0-04`)*
* **Date:** 2026-12-14
* **Context:** QRL 2.0 uses lattice-based **ML-DSA-87** (NIST FIPS 204, Security Level 5) for accounts, transactions, and validators, while stateless hash-based **SLH-DSA** (FIPS 205) has no finalized parameters or pre-mainnet timeline. Meanwhile, conservative long-horizon custody favors hash-based assumptions for high-value root keys, and `go-qrl` exposes an `XMSS` (`0x07`) precompile—though QRL noted on 2026-12-12 that `0x07` was intended primarily for 1.x→2.0 migration and requires careful state management.
* **Proposed Decision (Pending `TSK-P0-05` / `TSK-P0-04`):**
  1. **Two Signature Families, Each Where It Excels:** Use **ML-DSA-87** for high-frequency user transactions, wallets, and payment channels; require a **Hybrid Root Vault** enforcing strict **`AND` quorum (`M-of-N ML-DSA-87` + `1 hash-based signature`)** for low-frequency, high-value root actions (capped minting, pause, contract upgrades, bridge custody).
  2. **Modular Crypto-Agility:** Never hardcode a single signature verifier into core contracts; route all root verification through a **timelocked, replaceable verifier module** so the hash leg can upgrade cleanly from `XMSS` to stateless **`SLH-DSA`** once QRL activates it.
  3. **Strict XMSS Operational Guardrails:** If `TSK-P0-05` confirms `XMSS (0x07)` permanence in Mainnet and acceptable gas cost, XMSS root keys MUST reside strictly offline in non-clonable monotonic-counter hardware with both off-chain and on-chain index replay controls. If `0x07` is confirmed temporary/migration-only, RC1/Mainnet launch uses `M-of-N ML-DSA-87` behind the replaceable verifier module with the hash-verifier slot pre-wired for SLH-DSA.
* **Consequences:** Resolves the "hash vs. lattices" tension with an engineering-grade defense-in-depth vault, avoids blocking on SLH-DSA's unscheduled rollout, and prevents catastrophic XMSS index reuse.

---

### ADR-008: Chain-Agnostic TypeScript SDK Core & Chain-Adapter Architecture
* **Status:** `ACCEPTED`
* **Date:** 2026-12-14
* **Context:** QRL 2.0 RC1 has no fixed Mainnet ETA, and QRVM/Hyperion uses **64-byte addresses, 512-bit storage words, and Keccak-512**—meaning Hyperion smart contracts are **not 1:1 portable** to 20-byte / 256-bit / Keccak-256 EVM chains (such as Circle Arc or Ethereum). Relying on a single unlaunched mainnet without architectural decoupling exposes the product to upstream schedule risk.
* **Decision:** Separate `QRLDev` into:
  1. **Chain-Agnostic Core (Portable TypeScript / SDK + Formal Invariant Specs):** `KeyKit` key/signature abstractions (with signature-scheme descriptors), vault policy orchestration, `compliance-kit` geoblocking/attestation, and unified `ChainAdapter` interfaces.
  2. **Chain-Specific Audited Contract Adapters:** Purpose-built, independently audited smart contracts per target VM. **QRL 2.0 (RC1 → Mainnet) is the primary, first-class adapter**; future adapters (e.g., other post-quantum-capable chains such as Circle Arc) can plug into the same SDK and App layer without rewriting core business logic.
* **Consequences:** Eliminates misleading claims of 1:1 EVM bytecode portability, insulates the SDK and Apps from QRL 2.0 Mainnet timing or RC1 breaking changes, and positions `QRLDev` as a portable post-quantum custody and payment layer.

---
*"Post-Quantum by Design. Verified in Code."*
