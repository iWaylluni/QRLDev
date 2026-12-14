# Jurisdiction & Geoblocking Policy: QRLDev Ecosystem
## Authoritative Geoblocking-Over-KYC & Two-Layer Boundary Specification

> **ID:** QRL_CMP_Jurisdiction_Policy  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. Policy Rationale & Two-Layer Regulatory Boundary (`ADR-003`)
To responsibly manage international exposure to securities, derivatives, VASP, and anti-money laundering (AML) regulations while preserving decentralized, non-custodial open-source software, `QRLDev` enforces a strict **Two-Layer Regulatory Boundary**:

* **Layer A — QRLDev Non-Custodial Software & Operated Interfaces (Zero-PII + Geoblocking-Over-KYC):** `QRLDev` smart contracts, self-custody wallets, SDK, gas-sponsored relayers, and contract payment channels do NOT collect passports, national IDs, biometric data, or hold custodial client fiat balances (no unlicensed custodial ledger). Technical geoblocking (HTTP `451`) and contractual restrictions apply uniformly to all web clients, mobile/desktop Apps, backend APIs, gas-sponsor/L2 relayers, and hosted RPC proxies operated by `QRLDev`.
* **Layer B — External Third-Party Regulated Partners & Public RPCs:** Any fiat on/off-ramp or fiat-backed stablecoin minting/redemption KYC MUST be executed exclusively by an independent, **licensed third-party regulated partner**. External third-party public RPCs (such as `qrlwallet.com`) likewise operate outside `QRLDev` control.

---

## 2. Authoritative Restricted Jurisdictions List

| Scope | ISO Code / Identifier | Jurisdiction | Classification |
| :--- | :--- | :--- | :--- |
| **Country + Territories** | `US` (incl. `PR`, `VI`, `GU`, `AS`, `MP`) | **United States** | Regulatory Exclusion (Securities / Derivatives / AML) |
| **Subdivision (Province)** | `CA-ON` | **Ontario, Canada** | Regulatory Exclusion (Provincial Securities / Derivatives) |
| **Country** | `IR` | **Iran** | Comprehensive Sanctions (OFAC / UN / EU) |
| **Country** | `KP` | **North Korea (DPRK)** | Comprehensive Sanctions (OFAC / UN / EU) |
| **Country** | `CU` | **Cuba** | Comprehensive Sanctions (OFAC) |
| **Country** | `SY` | **Syria** | Comprehensive Sanctions (OFAC / EU) |
| **Regions** | `UA-43`, `UA-40`, `UA-14`, `UA-09` (Crimea, Sevastopol, Donetsk, Luhansk) | **Sanctioned Ukrainian Regions** | Comprehensive Territorial Sanctions (OFAC / EU) |

*(Additions to this table require a version bump here and immediate synchronization across `subprojects/compliance-kit` middleware configs and test suites.)*

---

## 3. Mandatory Three-Layer Enforcement Standard

### Layer 1: Edge / Network IP Geoblocking
* All QRLDev-operated web frontends, backend APIs, gas-sponsor/L2 relayers, and hosted RPC proxies MUST evaluate incoming IP geolocation (country + region/subdivision to distinguish `CA-ON` from permitted Canadian provinces and `UA-43`/`UA-40`/`UA-14`/`UA-09` from permitted Ukrainian regions).
* Restricted requests MUST fail closed with **HTTP `451 Unavailable For Legal Reasons`**.

### Layer 2: Contractual Terms & Anti-Circumvention UI Gate
* Before enabling wallet connection (`wallet-sdk`) or signing actions, every App MUST present a mandatory Terms of Service & Jurisdiction Attestation dialog requiring explicit confirmation that the user:
  1. Is not a citizen, resident, or physically located in any restricted jurisdiction listed in Section 2.
  2. Understands `QRLDev` software is non-custodial and collects no identity documents, and that any fiat on/off-ramp interaction occurs directly with independent licensed third-party partners under those partners' own KYC/terms.
  3. Agrees that using VPNs, proxies, Tor, or geolocation spoofing to bypass geoblocking is strictly prohibited and constitutes a breach of contract, placing full legal, civil, and regulatory liability directly on the user.
  4. Retains sole responsibility for local tax reporting and compliance in their permitted jurisdiction.

### Layer 3: Privacy, Full-Matrix Verification & Zero-PII Telemetry
* Edge geoblocking checks MUST be evaluated ephemerally in transit.
* Application databases and analytics MUST NOT store raw client IP addresses paired with QRL `Q...` wallet addresses or personal identifiers.
* Automated compliance tests MUST validate HTTP `451` for every restricted code in Section 2 (`US`, `PR`, `VI`, `GU`, `AS`, `MP`, `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`) and permit access for non-restricted codes (including non-Ontario Canadian provinces such as `CA-BC`).

---
*"Post-Quantum by Design. Verified in Code."*
