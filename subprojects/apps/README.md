# QRLDev Ecosystem Apps (`subprojects/apps/`)

This directory hosts all user-facing decentralized applications (dApps) built on top of the `QRLDev` ecosystem.

---

## Mandatory Onboarding Checklist for Every New App

When creating a new application under `C:\QRLDev\subprojects\apps\<app-name>\`:

1. **Subordinate Constitution:** Create `<app-name>/GEMINI.md` explicitly subordinate to `C:\QRLDev\GEMINI.md` and register its prefix (`QRL_APP_<SHORT>_`) in `C:\QRLDev\docs\QRL_DOCUMENT_INDEX.md` and `C:\QRLDev\docs\00-Meta\QRL_SOP_Document_Control.md`.
2. **Direct Wallet Connection:** Integrate `subprojects/wallet-sdk` for 1-click ML-DSA-87 QRL 2.0 V3 & L2 wallet connectivity (never embed deprecated Testnet V2 extensions or classical ECDSA custody).
3. **Mandatory Geoblocking-Over-KYC:** Integrate `subprojects/compliance-kit` (Edge HTTP `451` middleware + Contractual Terms & Anti-VPN UI gate) blocking `US`, `CA-ON`, `IR`, `KP`, `CU`, `SY`, and sanctioned regions with zero PII collection.
4. **DOC-FIRST Discipline:** Create `<app-name>/docs/QRL_APP_<SHORT>_DOCUMENT_INDEX.md` and specification documents before writing application code.

---
*"Post-Quantum by Design. Verified in Code."*
