# SUB-PROJECT CONSTITUTION: QRLDev COMPLIANCE KIT (`compliance-kit`)
## Subordinate Directives for Shared Geoblocking-Over-KYC Enforcement

> **ID:** QRL_CMP_GEMINI  
> **Version:** 1.0  
> **Last Updated:** 2026-12-05  
> **Status:** APPROVED  
> **Parent Constitution:** `C:\QRLDev\GEMINI.md`  

---

## 1. HIERARCHY & SUBORDINATION
This sub-project is **strictly subordinate** to `C:\QRLDev\GEMINI.md` and `C:\QRLDev\.agents\rules\geoblocking-compliance.md`. In the event of any conflict, the root Constitution prevails.

## 2. MISSION & SCOPE
* **Domain:** Provide the single, reusable technical and legal-UI compliance package consumed by **every** App, web frontend, API, relayer, and hosted RPC gateway in `C:\QRLDev\`.
* **Document Prefix:** All documents inside `subprojects/compliance-kit/docs/` MUST use the prefix **`QRL_CMP_`** and synchronize with [`docs/QRL_CMP_DOCUMENT_INDEX.md`](docs/QRL_CMP_DOCUMENT_INDEX.md).

## 3. DOMAIN ENGINEERING INVARIANTS
1. **Single Source of Restricted Jurisdictions:** [`docs/QRL_CMP_Jurisdiction_Policy.md`](docs/QRL_CMP_Jurisdiction_Policy.md) is the authoritative list of blocked countries and sub-regions (`US`, `CA-ON`, `IR`, `KP`, `CU`, `SY`, Crimea/Donetsk/Luhansk).
2. **Fail-Closed Edge Blocking:** Restricted matches MUST return HTTP `451 Unavailable For Legal Reasons` before serving App bundles or processing API/RPC requests.
3. **Contractual Anti-Circumvention Gate:** Every App UI MUST embed the shared Terms of Service & Jurisdiction Attestation modal prohibiting VPN/proxy circumvention.
4. **Strict Zero-PII Guarantee:** Never collect government IDs, KYC documents, or persist raw IP-to-wallet linkage in databases or analytics logs.

---
*"Post-Quantum by Design. Verified in Code."*
