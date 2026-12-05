# Jurisdiction & Geoblocking Policy: QRLDev Ecosystem
## Authoritative Geoblocking-Over-KYC Specification for All Operated Apps & Gateways

> **ID:** QRL_CMP_Jurisdiction_Policy  
> **Version:** 1.0  
> **Last Updated:** 2026-12-05  
> **Status:** APPROVED  
> **Parent Constitution:** `C:\QRLDev\GEMINI.md`  

---

## 1. Policy Rationale
To responsibly manage international exposure to securities, derivatives, and anti-money laundering (AML) regulations in jurisdictions where statutory KYC/custodial requirements are incompatible with decentralized, non-custodial software, `QRLDev` adopts a **Geoblocking-Over-KYC** architecture across all user-facing Apps and hosted infrastructure.

* **Zero Document Verification / Zero PII:** `QRLDev` applications do not collect passports, national IDs, biometric data, or custodial user accounts.
* **Protocol vs. Interface Separation:** Smart contracts deployed on QRL 2.0 L1/L2 operate autonomously and non-custodially. Technical geoblocking and contractual restrictions apply to all web clients, mobile/desktop Apps, backend APIs, L2 relayers, and hosted RPC endpoints operated by `QRLDev`.

---

## 2. Authoritative Restricted Jurisdictions List

| Scope | ISO Code / Identifier | Jurisdiction | Classification |
| :--- | :--- | :--- | :--- |
| **Country + Territories** | `US` (incl. `PR`, `VI`, `GU`, `AS`, `MP`) | **United States** | Regulatory Exclusion (Securities / Derivatives / AML) |
| **Subdivision (Province)** | `CA-ON` | **Ontario, Canada** | Regulatory Exclusion (Provincial Securities / Derivatives) |
| **Country** | `IR` | **Iran** | Comprehensive Sanctions (OFAC / UN) |
| **Country** | `KP` | **North Korea (DPRK)** | Comprehensive Sanctions (OFAC / UN) |
| **Country** | `CU` | **Cuba** | Comprehensive Sanctions (OFAC) |
| **Country** | `SY` | **Syria** | Comprehensive Sanctions (OFAC) |
| **Regions** | `UA-43`, `UA-14`, `UA-09` (Crimea, Donetsk, Luhansk) | **Sanctioned Ukrainian Regions** | Comprehensive Territorial Sanctions (OFAC / EU) |

*(Additions to this table require a version bump here and immediate synchronization across `subprojects/compliance-kit` middleware configs.)*

---

## 3. Mandatory Three-Layer Enforcement Standard

### Layer 1: Edge / Network IP Geoblocking
* All hosted web frontends, APIs, L2 relayers, and hosted RPC gateways MUST evaluate incoming IP geolocation (country + region/subdivision to distinguish `CA-ON` from permitted Canadian provinces).
* Restricted requests MUST fail closed with **HTTP `451 Unavailable For Legal Reasons`**.

### Layer 2: Contractual Terms & Anti-Circumvention UI Gate
* Before enabling wallet connection (`wallet-sdk`) or signing actions, every App MUST present a mandatory Terms of Service & Jurisdiction Attestation dialog requiring explicit confirmation that the user:
  1. Is not a citizen, resident, or physically located in any restricted jurisdiction listed in Section 2.
  2. Understands the software is non-custodial and collects no identity documents.
  3. Agrees that using VPNs, proxies, Tor, or geolocation spoofing to bypass geoblocking is strictly prohibited and constitutes a breach of contract, placing full legal, civil, and regulatory liability directly on the user.
  4. Retains sole responsibility for local tax reporting and compliance in their permitted jurisdiction.

### Layer 3: Privacy & Zero-PII Telemetry
* Edge geoblocking checks MUST be evaluated ephemerally in transit.
* Application databases and analytics MUST NOT store raw client IP addresses paired with QRL `Q...` wallet addresses or personal identifiers.

---
*"Post-Quantum by Design. Verified in Code."*
