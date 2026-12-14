# WORKSPACE RULE: GEOBLOCKING-OVER-KYC COMPLIANCE PERIMETER
## Mandatory Regulatory Risk Mitigation for All QRLDev Apps & Hosted Services

> **ID:** geoblocking-compliance  
> **Version:** 1.2  
> **Last Updated:** 2026-12-14  
> **Status:** APPROVED  

---

## 1. CORE COMPLIANCE PRINCIPLE (TWO-LAYER REGULATORY BOUNDARY)
Where international securities, derivatives, or anti-money laundering (AML) regulations impose custodial KYC obligations incompatible with decentralized, non-custodial software, `QRLDev` enforces a strict **Two-Layer Boundary (`ADR-003`)**:

1. **Layer A — QRLDev Non-Custodial Protocol & Software (Zero-PII + Geoblocking-Over-KYC):** Smart contracts on QRL 2.0, self-custody wallets (`wallet-sdk`), gas-sponsored relayers, and non-custodial contract payment channels MUST remain non-custodial and free of PII collection. QRLDev MUST NOT operate an unlicensed custodial ledger or directly hold client fiat funds.
2. **Layer B — Third-Party Regulated Fiat Ramps & Issuers:** Any fiat on/off-ramp, bank integration, or fiat-backed stablecoin minting/redemption KYC MUST be executed exclusively by a **licensed third-party regulated partner**, strictly separated from QRLDev's open-source non-custodial software layer.
3. **Mandatory Geoblocking on All QRLDev-Operated Interfaces:** Every web frontend, mobile/desktop App client, backend API, gas-sponsor/L2 relayer, and hosted RPC proxy operated under `QRLDev` MUST consume `subprojects/compliance-kit` and enforce `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`.

---

## 2. MANDATORY RESTRICTED JURISDICTIONS (BASELINE)
The Single Source of Truth (SSOT) is `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`. At minimum, all operated `QRLDev` Apps and hosted endpoints MUST restrict access from:
* **United States (`US`):** All 50 states, District of Columbia, and US territories (`PR`, `VI`, `GU`, `AS`, `MP`).
* **Ontario, Canada (`CA-ON`):** Provincial subdivision exclusion.
* **Sanctioned Territories (OFAC / UN / EU):**
  * **Iran (`IR`)**, **North Korea / DPRK (`KP`)**, **Cuba (`CU`)**, **Syria (`SY`)**.
  * **Sanctioned Ukrainian Regions:** Crimea (`UA-43`), Sevastopol (`UA-40`), Donetsk (`UA-14`), and Luhansk (`UA-09`).
  * Any additional jurisdiction added to `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`.

---

## 3. REQUIRED ENFORCEMENT LAYERS FOR EVERY OPERATED APP & GATEWAY
No App or hosted service under `QRLDev` may proceed to Testnet/RC1 public beta or Mainnet release unless all three layers are verified:

1. **Layer 1 — Network / Edge Geoblocking:** Automated IP geolocation check (country + subdivision) at the CDN/Edge middleware, backend API, gas-sponsor/L2 relayer, and QRLDev-hosted RPC proxy boundary returning HTTP `451 Unavailable For Legal Reasons` for restricted jurisdictions.
2. **Layer 2 — Contractual Gate & Anti-Circumvention UI:** Mandatory Terms of Service acceptance before wallet interaction, explicitly stating:
   * The software is non-custodial and collects no identity documents (any fiat ramp KYC is solely with independent licensed third-party partners).
   * Users confirm they are not residents, citizens, or accessing from any restricted jurisdiction.
   * Using VPNs, proxies, Tor exit nodes, or spoofing tools to bypass geoblocking is strictly prohibited and places full civil, legal, and regulatory liability solely on the user.
3. **Layer 3 — Zero-PII Audit:** Confirm logs, analytics, and databases do not persist raw user IP addresses alongside wallet addresses or personal identity data beyond ephemeral edge-blocking checks.

---

## 4. STABLECOIN, CUSTODIAL & HONEST-LABELING BOUNDARY WARNING
* If any proposal introduces direct fiat banking rails, custodial redemption, or an operator-held custodial ledger, agents MUST explicitly flag that such activities trigger statutory VASP/KYC/AML licensing obligations that geoblocking alone cannot substitute for. Always route fiat minting/redemption through licensed third-party partners and preserve Honest Layer Labeling (`ADR-005`).

---

## 5. PREVENTIVE CONSISTENCY & TOPOLOGY CONTROLS
* **No Divergent Policy Copies:** Never hardcode separate country/region lists in individual Apps, docs, or skills; always synchronize with `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`.
* **Operator Boundary Clarity:** Architecture diagrams MUST place all QRLDev-operated frontends, APIs, gas-sponsor/L2 relayers, and hosted RPC proxies **inside** the geoblocking perimeter, and explicitly separate **third-party public RPCs** (`qrlwallet.com`) and **third-party regulated fiat partners** outside QRLDev's non-custodial operator layer.
* **Full-Matrix Test Coverage:** Automated compliance tests MUST exercise every restricted entry (`US`, US territories, `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`) plus permitted jurisdictions (including a non-Ontario Canadian province such as `CA-BC`).

---
**Activate the `geoblocking-perimeter` skill before building or reviewing any user-facing App, API, relayer, or hosted RPC gateway.**
