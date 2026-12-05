# WORKSPACE RULE: GEOBLOCKING-OVER-KYC COMPLIANCE PERIMETER
## Mandatory Regulatory Risk Mitigation for All QRLDev Apps & Hosted Services

> **ID:** geoblocking-compliance  
> **Version:** 1.0  
> **Last Updated:** 2026-12-05  
> **Status:** APPROVED  

---

## 1. CORE COMPLIANCE PRINCIPLE
Where international securities, derivatives, or anti-money laundering (AML) regulations impose custodial KYC obligations incompatible with decentralized, non-custodial software, `QRLDev` operates under a strict **Geoblocking-Over-KYC** model:

1. **Zero Protocol-Level KYC / Zero PII:** Core smart contracts on QRL 2.0 L1/L2 and self-custody wallets MUST remain permissionless, non-custodial, and free of Personally Identifiable Information (PII) collection or document verification.
2. **Mandatory Geoblocking on All Operated Interfaces:** Every web frontend, mobile/desktop App client, backend API, relayer, and hosted RPC gateway developed or operated under `C:\QRLDev\` MUST enforce technical geoblocking and contractual jurisdiction restrictions.
3. **Shared Enforcement Module:** All user-facing Apps MUST consume the shared module from `subprojects/compliance-kit` rather than implementing ad-hoc or inconsistent geoblocking logic.

---

## 2. MANDATORY RESTRICTED JURISDICTIONS (BASELINE)
At minimum, all `QRLDev` Apps and hosted endpoints MUST restrict access from:
* **United States** (all 50 states, District of Columbia, and US territories).
* **Ontario, Canada** (provincial restriction).
* **Sanctioned Territories (OFAC / UN / EU):**
  * **Iran**
  * **North Korea (DPRK)**
  * **Cuba**
  * **Syria**
  * **Crimea, Donetsk, and Luhansk regions**
  * Any additional jurisdiction added to `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`.

---

## 3. REQUIRED ENFORCEMENT LAYERS FOR EVERY APP
No App under `C:\QRLDev\` may proceed to Testnet public beta or Mainnet release unless all three layers are verified:

1. **Layer 1 — Network / Edge Geoblocking:** Automated IP geolocation check at the CDN/Edge middleware and hosted API/RPC boundary returning HTTP `451 Unavailable For Legal Reasons` for restricted jurisdictions.
2. **Layer 2 — Contractual Gate & Anti-Circumvention UI:** Mandatory Terms of Service acceptance before wallet interaction, explicitly stating:
   * The software is non-custodial and collects no identity documents.
   * Users confirm they are not residents, citizens, or accessing from any restricted jurisdiction.
   * Using VPNs, proxies, Tor exit nodes, or spoofing tools to bypass geoblocking is strictly prohibited and places full civil, legal, and regulatory liability solely on the user.
3. **Layer 3 — Zero-PII Audit:** Confirm logs, analytics, and databases do not persist raw user IP addresses alongside wallet addresses or personal identity data beyond ephemeral edge-blocking checks.

---

## 4. STABLECOIN & CUSTODIAL BOUNDARY WARNING
* If any sub-project proposal introduces fiat banking rails or custodial redemption (e.g., a fiat-backed stablecoin), agents MUST explicitly flag that direct fiat minting/redemption typically triggers statutory KYC/AML obligations that geoblocking alone cannot substitute for the issuing entity. Always evaluate non-custodial on-chain alternatives first.

---
**Activate the `geoblocking-perimeter` skill before building or reviewing any user-facing App, API, or hosted RPC gateway.**
