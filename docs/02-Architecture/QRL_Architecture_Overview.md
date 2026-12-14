# Architecture Overview: QRLDev Ecosystem
## System Topology, Layer Separation & Post-Quantum Trust Boundaries

> **ID:** QRL_Architecture_Overview  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  

---

## 1. Architectural Philosophy
`QRLDev` enforces strict separation of concerns across five architectural boundaries:
1. **Post-Quantum Settlement Tier (QRL 2.0 L1 / 512-Bit QRVM — Primary Chain Adapter):** Immutable, non-custodial Hyperion smart contracts secured by NIST ML-DSA-87 consensus (~60s blocks, ~4–6h epoch finalization), featuring the **Hybrid Root Vault (`ADR-007`)** with a replaceable verifier module, period mint caps, and on-chain `mldsa87verify` (`0x03`) verification.
2. **Fast Payment & Sponsorship Tier (`subprojects/fast-coin` — `ADR-004`):** Overcomes L1 latency and gas friction without operating an unlicensed custodial ledger—starting with **gas-sponsored meta-transactions (~245k gas via geofenced relayers + `mldsa87verify`) and signed preconfirmations**, evolving into **non-custodial hub-and-spoke contract payment channels** with forced L1 exits.
3. **Chain-Agnostic Self-Custody Client & SDK Tier (`subprojects/wallet-sdk` — `ADR-006`, `ADR-008`):** Portable TypeScript core (`KeyKit`, vault policies, `ChainAdapter`) + direct-connect local ML-DSA-87 wallets supporting signature-scheme descriptors and Keccak-512 `"ZOND"` `0x01` sponsored signing.
4. **Geofenced Operator Perimeter (`subprojects/compliance-kit` — `ADR-003`):** Edge/CDN HTTP `451` IP geoblocking, API/relayer/hosted-RPC middleware, and anti-VPN contractual Terms applied uniformly across **all QRLDev-operated surfaces**.
5. **External Third-Party Boundaries (Outside QRLDev Operator Control):** Explicitly separates (a) **Third-Party Public RPCs** (`qrlwallet.com`, migrated to RC1) and (b) **Licensed Third-Party Regulated Fiat Ramps / Issuers** (handling fiat KYC/AML and origin classical reserves under Honest Layer Labeling).

---

## 2. Ecosystem Topology Diagram

```mermaid
flowchart TB
    subgraph Users["Permitted Jurisdictions (Non-Restricted Users)"]
        U["User Browser / Mobile Device"]
    end

    subgraph Perimeter["Geoblocking-Over-KYC Perimeter (subprojects/compliance-kit — All QRLDev-Operated Entrypoints)"]
        EDGE["Edge / API / Relayer / RPC Proxy Geoblock\n(HTTP 451 for US+Territories, CA-ON, IR, KP, CU, SY, UA-43/40/14/09)"]
        TOS["Contractual Terms & Anti-VPN Gate\n(Zero PII / No KYC)"]
    end

    subgraph Operated["QRLDev-Operated Interfaces & Relayers (Inside Geofenced Perimeter)"]
        APPS["Ecosystem dApps\n(subprojects/apps/*)"]
        RELAY["Gas-Sponsor Relayer & Payment Hub\n(subprojects/fast-coin | ~245k Gas Meta-Tx / Channels)"]
        HOSTED_RPC["QRLDev-Hosted QRL 2.0 RPC Proxy\n(Optional Production Gateway)"]
    end

    subgraph Client["User Device (Self-Custody | Chain-Agnostic TypeScript Core — ADR-008)"]
        WLT["Direct-Connect Wallet, KeyKit & ChainAdapter SDK\n(subprojects/wallet-sdk | Local ML-DSA-87 Keys)"]
    end

    subgraph External["External Third-Party Infrastructure (Outside QRLDev Non-Custodial Operator Layer)"]
        PUB_RPC["Third-Party Public QRL 2.0 RC1 RPC\n(qrlwallet.com/api/qrl-rpc/testnet)"]
        FIAT_PARTNER["Licensed Third-Party Fiat Ramp / Issuer Partner\n(Regulated KYC & Classical Origin Reserves — Honest Labeling)"]
    end

    subgraph L1["QRL 2.0 L1 Adapter — Project Zond RC1 (512-Bit QRVM / Hyperion / Keccak-512)"]
        VAULT["Hybrid Root Vault (ADR-007)\n(M-of-N ML-DSA-87 AND Hash Sig | Replaceable Verifier | Mint Caps)"]
        STBL["Imported USD Token Contract\n(subprojects/stablecoin | ZRC-20/QRC-20 | Honest Layer Labels)"]
        CHAN["Payment Channel & Forced-Exit Contract\n(mldsa87verify 0x03 | ML-DSA-87 Only)"]
    end

    U --> EDGE
    EDGE --> TOS --> APPS
    EDGE --> RELAY
    EDGE --> HOSTED_RPC
    APPS <--> WLT
    APPS <--> RELAY
    APPS -. "Regulated On/Off-Ramp Redirect" .-> FIAT_PARTNER
    WLT -- "ML-DSA-87 Signed Meta-Tx (Gasless)" --> RELAY
    WLT -- "ML-DSA-87 Signed Tx (via Proxy)" --> HOSTED_RPC
    WLT -. "Direct RC1 Dev / Fallback Broadcast" .-> PUB_RPC
    VAULT -- "Capped Mint / Pause / Timelocked Upgrade" --> STBL
    FIAT_PARTNER -. "Attested Origin Bridge / Mint Request" .-> VAULT
    RELAY -- "Relayed Meta-Tx (~245k gas) / Channel Settlement" --> STBL
    RELAY --> CHAN
    HOSTED_RPC --> STBL
    HOSTED_RPC --> CHAN
    PUB_RPC --> STBL
    PUB_RPC --> CHAN
```

---

## 3. Target Network Baseline (QRL 2.0 Official Public RC1)

| Layer / Component | Specification |
| :--- | :--- |
| **Base L1 (Primary Adapter)** | QRL 2.0 (Project Zond) **Official Public RC1** *(Mainnet ETA TBD)* |
| **Virtual Machine & State** | 512-bit **QRVM** / **Hyperion** / **Keccak-512** *(not 1:1 EVM portable)* |
| **Client Library** | `@theqrl/web3` |
| **Daily / Root Cryptography** | NIST **ML-DSA-87** (FIPS 204, ~4,627B sigs) daily + **Hybrid Root Vault** (`ADR-007`, upgrade path to SLH-DSA FIPS 205) |
| **Address Encoding** | 64 bytes (`Q` + 128 hex chars = 129 chars) |
| **L1 Cadence & Finality** | ~60-second blocks; **~4–6 hour epoch finalization** |
| **RC1 Precompiles** | `0x03` `mldsa87verify` (`125,000` gas), `0x06` `SHAKE256` (`240 + 48`/64B word), `0x07` `XMSS` (migration verifier; permanence pending `TSK-P0-05`) |
| **Gas Sponsorship Pattern** | Relayers + contracts (~`245,000` gas/check; Keccak-512 `"\x19QRL Signed Message:\n"` + `"ZOND"` + `0x01`) |
| **Third-Party Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` *(migrated to RC1; external)* |
| **Explorer & Verifier** | `https://shorscan.com` *(migrated to RC1)* |

---

## 4. Trust, Custody & Operator Boundaries
* **Protocol Contracts (L1 & Payment Channels):** Zero administrative access to user balances; zero on-chain PII; capped minting governed strictly by the timelocked Hybrid Root Vault (`ADR-007`).
* **User Wallets (`wallet-sdk`):** Keys encrypted strictly on client device; `hex seed` and 34-word mnemonics never leave the user's device.
* **QRLDev-Operated Frontends, Gas-Sponsor Relayers & Hosted RPC Proxies (`apps/` + `fast-coin` + `compliance-kit`):** Enforce HTTP `451` geoblocking at Edge and server middleware without persisting raw IP-to-wallet correlations, and NEVER operate an unlicensed custodial ledger.
* **External Third Parties:** Public RPCs (`qrlwallet.com`) and licensed third-party fiat ramp / issuer partners operate outside QRLDev's non-custodial software boundary; all classical origin/reserve dependencies are disclosed under Honest Layer Labeling.

---
*"Post-Quantum by Design. Verified in Code."*
