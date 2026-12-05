# Architecture Overview: QRLDev Ecosystem
## System Topology, Layer Separation & Post-Quantum Trust Boundaries

> **ID:** QRL_Architecture_Overview  
> **Version:** 1.0  
> **Last Updated:** 2026-12-05  
> **Status:** APPROVED  

---

## 1. Architectural Philosophy
`QRLDev` enforces strict separation of concerns across four architectural tiers:
1. **Post-Quantum Settlement Tier (QRL 2.0 L1 / QRVM):** Immutable, permissionless, non-custodial smart contracts secured by NIST ML-DSA-87 consensus (~60s block finality).
2. **High-Velocity Execution Tier (Layer-2):** Ultra-fast, near-zero-cost execution layer for `fast-coin` (and bridged stablecoin transfers), periodically anchoring state/batches to QRL L1 with trust-minimized forced exits.
3. **Self-Custody Client Tier (`wallet-sdk`):** Local ML-DSA-87 key management and standardized dApp provider interface connecting directly to all ecosystem Apps.
4. **Geofenced Access Tier (`compliance-kit` + `apps/`):** Edge/CDN IP geoblocking, API/RPC middleware, and contractual Terms gates applied uniformly to all operated frontends and hosted gateways.

---

## 2. Ecosystem Topology Diagram

```mermaid
flowchart TB
    subgraph Users["Permitted Jurisdictions (Non-Restricted Users)"]
        U["User Browser / Mobile Device"]
    end

    subgraph Perimeter["Geoblocking-Over-KYC Perimeter (subprojects/compliance-kit)"]
        EDGE["Edge / CDN IP Geoblock\n(Blocks US, CA-ON, IR, KP, CU, SY, etc.)"]
        TOS["Contractual Terms & Anti-VPN Gate\n(Zero PII / No KYC)"]
    end

    subgraph Client["Direct-Connect Client & Apps"]
        APPS["Ecosystem dApps\n(subprojects/apps/*)"]
        WLT["Direct-Connect Wallet & SDK\n(subprojects/wallet-sdk | ML-DSA-87 Local Keys)"]
    end

    subgraph L2["Layer-2 Fast Execution (subprojects/fast-coin)"]
        FAST["Ultra-Fast Low-Cost L2 Network\n(Sub-Second Finality, Batched Proofs)"]
    end

    subgraph L1["QRL 2.0 L1 — Project Zond (QRVM / Hyperion / ML-DSA-87)"]
        STBL["Stablecoin Core Contracts\n(subprojects/stablecoin | ZRC-20)"]
        BRIDGE["L1<->L2 Settlement & Forced-Exit Bridge"]
        RPC["Public / Hosted QRL V3 RPC\n(qrlwallet.com/api/qrl-rpc/testnet)"]
    end

    U --> EDGE --> TOS --> APPS
    APPS <--> WLT
    WLT -- "ML-DSA-87 Signed Tx" --> RPC
    APPS <--> FAST
    FAST -- "Batched Settlement / Exit Proofs" --> BRIDGE
    RPC --> STBL
    RPC --> BRIDGE
```

---

## 3. Target Network Baseline (Testnet V3)

| Layer / Component | Specification |
| :--- | :--- |
| **Base L1** | QRL 2.0 (Project Zond) Testnet V3 |
| **Virtual Machine & Compiler** | QRVM / Hyperion |
| **Client Library** | `@theqrl/web3` |
| **Signature Algorithm** | NIST ML-DSA-87 (FIPS 204, ~4,627-byte signatures) |
| **Address Encoding** | 64 bytes (`Q` + 128 hex chars = 129 chars) |
| **L1 Block Cadence** | ~60 seconds |
| **Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` |
| **Explorer & Verifier** | `https://shorscan.com` |

---

## 4. Trust & Custody Boundaries
* **Protocol Contracts (L1 & L2):** Zero administrative access to user funds; zero on-chain PII.
* **User Wallets (`wallet-sdk`):** Keys encrypted strictly on client device; `hex seed` and 34-word mnemonics never leave the user's device.
* **Hosted Frontends & APIs (`apps/` + `compliance-kit`):** Enforce HTTP `451` geoblocking at Edge and API middleware without persisting raw IP-to-wallet correlations.

---
*"Post-Quantum by Design. Verified in Code."*
