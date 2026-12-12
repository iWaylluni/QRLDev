# Architecture Overview: QRLDev Ecosystem
## System Topology, Layer Separation & Post-Quantum Trust Boundaries

> **ID:** QRL_Architecture_Overview  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  

---

## 1. Architectural Philosophy
`QRLDev` enforces strict separation of concerns across four architectural tiers:
1. **Post-Quantum Settlement Tier (QRL 2.0 L1 / QRVM):** Immutable, permissionless, non-custodial smart contracts secured by NIST ML-DSA-87 consensus (~60s block finality).
2. **High-Velocity Execution Tier (Layer-2):** Ultra-fast, near-zero-cost execution layer for `fast-coin` (and bridged stablecoin transfers), periodically anchoring state/batches to QRL L1 with trust-minimized forced exits.
3. **Self-Custody Client Tier (`wallet-sdk`):** Local ML-DSA-87 key management and standardized dApp provider interface connecting directly to all ecosystem Apps.
4. **Geofenced Operator Tier (`compliance-kit`):** Edge/CDN IP geoblocking (HTTP `451`), API/relayer/RPC proxy middleware, and contractual Terms gates applied uniformly across **all QRLDev-operated surfaces** (web/mobile Apps, backend APIs, L2 relayers, and QRLDev-hosted RPC proxies), clearly separated from external third-party public RPC infrastructure.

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

    subgraph Operated["QRLDev-Operated Interfaces & Gateways (Inside Geofenced Perimeter)"]
        APPS["Ecosystem dApps\n(subprojects/apps/*)"]
        FAST_API["QRLDev L2 Relayer / Sequencer API\n(subprojects/fast-coin)"]
        HOSTED_RPC["QRLDev-Hosted QRL V3 RPC Proxy\n(Optional Production Gateway)"]
    end

    subgraph Client["User Device (Self-Custody)"]
        WLT["Direct-Connect Wallet & SDK\n(subprojects/wallet-sdk | Local ML-DSA-87 Keys)"]
    end

    subgraph ExternalRPC["External Third-Party Infrastructure (Outside QRLDev Operator Control)"]
        PUB_RPC["Third-Party Public QRL V3 RPC\n(qrlwallet.com/api/qrl-rpc/testnet)"]
    end

    subgraph L1["QRL 2.0 L1 — Project Zond (QRVM / Hyperion / ML-DSA-87)"]
        STBL["Stablecoin Core Contracts\n(subprojects/stablecoin | ZRC-20)"]
        BRIDGE["L1<->L2 Settlement & Forced-Exit Bridge"]
    end

    U --> EDGE
    EDGE --> TOS --> APPS
    EDGE --> FAST_API
    EDGE --> HOSTED_RPC
    APPS <--> WLT
    APPS <--> FAST_API
    WLT -- "ML-DSA-87 Signed Tx (via QRLDev Proxy)" --> HOSTED_RPC
    WLT -. "Direct Dev / Fallback Broadcast" .-> PUB_RPC
    FAST_API -- "Batched Settlement / Exit Proofs" --> BRIDGE
    HOSTED_RPC --> STBL
    HOSTED_RPC --> BRIDGE
    PUB_RPC --> STBL
    PUB_RPC --> BRIDGE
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
| **Third-Party Public RPC** | `https://qrlwallet.com/api/qrl-rpc/testnet` *(external; outside QRLDev geofence)* |
| **Explorer & Verifier** | `https://shorscan.com` |

---

## 4. Trust, Custody & Operator Boundaries
* **Protocol Contracts (L1 & L2):** Zero administrative access to user funds; zero on-chain PII.
* **User Wallets (`wallet-sdk`):** Keys encrypted strictly on client device; `hex seed` and 34-word mnemonics never leave the user's device.
* **QRLDev-Operated Frontends, L2 Relayers & Hosted RPC Proxies (`apps/` + `fast-coin` + `compliance-kit`):** Enforce HTTP `451` geoblocking at Edge and server middleware without persisting raw IP-to-wallet correlations.
* **External Third-Party Public RPCs (`qrlwallet.com`):** Operated independently of `QRLDev`; used for Testnet V3 development/verification and fallback connectivity, and never misrepresented as QRLDev-geofenced infrastructure.

---
*"Post-Quantum by Design. Verified in Code."*
