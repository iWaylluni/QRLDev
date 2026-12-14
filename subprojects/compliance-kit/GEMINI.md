# SUB-PROJECT CONSTITUTION: QRLDev COMPLIANCE KIT (`compliance-kit`)
## Subordinate Directives for Two-Layer Boundary & Geoblocking-Over-KYC Enforcement

> **ID:** QRL_CMP_GEMINI  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to root `GEMINI.md` and **all root rules under `.agents/rules/`** (including `technical-lead-qrl.md` and `geoblocking-compliance.md`). In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Provide the single, reusable technical and legal-UI compliance package consumed by **every** QRLDev-operated App, web frontend, API, gas-sponsor/L2 relayer, and hosted RPC proxy, enforcing the **Two-Layer Regulatory Boundary (`ADR-003`)**.
* **Ecosystem-Wide Skill Location:** Because geoblocking applies across all Apps and hosted services, the governing skill lives at root `.agents/skills/geoblocking-perimeter/SKILL.md`.
* **Document Prefix:** All documents inside `subprojects/compliance-kit/docs/` MUST use the prefix **`QRL_CMP_`** and synchronize with [`docs/QRL_CMP_DOCUMENT_INDEX.md`](docs/QRL_CMP_DOCUMENT_INDEX.md).

## 3. DOMAIN ENGINEERING INVARIANTS
1. **Single Source of Restricted Jurisdictions:** [`docs/QRL_CMP_Jurisdiction_Policy.md`](docs/QRL_CMP_Jurisdiction_Policy.md) is the authoritative list of blocked countries and sub-regions (`US` + territories, `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`).
2. **Fail-Closed Edge Blocking:** Restricted matches MUST return HTTP `451 Unavailable For Legal Reasons` before serving App bundles or processing API, gas-sponsor/L2 relayer, or hosted RPC proxy requests.
3. **Contractual Anti-Circumvention Gate:** Every App UI MUST embed the shared Terms of Service & Jurisdiction Attestation modal prohibiting VPN/proxy circumvention and clarifying that any fiat ramp KYC is solely with independent licensed third-party partners.
4. **Strict Zero-PII & Non-Custodial Guarantee:** Never collect government IDs, operate an unlicensed custodial ledger, or persist raw IP-to-wallet linkage in databases or analytics logs.

---
*"Post-Quantum by Design. Verified in Code."*
