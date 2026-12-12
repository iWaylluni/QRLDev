# QRLDev Ecosystem Apps (`subprojects/apps/`)
## Standardized Onboarding Guide for User-Facing dApps

> **ID:** QRL_APP_README  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  
> **Parent Constitution:** `GEMINI.md`  

---

This directory hosts all user-facing decentralized applications (dApps) built on top of the `QRLDev` ecosystem.

---

## Mandatory Onboarding Checklist for Every New App

When creating a new application under `subprojects/apps/<app-name>/`:

1. **Subordinate Constitution:** Create `<app-name>/GEMINI.md` explicitly subordinate to root `GEMINI.md` and all root rules under `.agents/rules/`, and register its prefix (`QRL_APP_<SHORT>_`) in `docs/QRL_DOCUMENT_INDEX.md` and `docs/00-Meta/QRL_SOP_Document_Control.md`.
2. **Direct Wallet Connection:** Integrate `subprojects/wallet-sdk` for 1-click ML-DSA-87 QRL 2.0 V3 & L2 wallet connectivity (never embed deprecated Testnet V2 extensions or classical ECDSA custody).
3. **Mandatory Geoblocking-Over-KYC:** Integrate `subprojects/compliance-kit` (Edge HTTP `451` middleware + Contractual Terms & Anti-VPN UI gate) enforcing `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md` (`US` + territories, `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`) with zero PII collection.
4. **DOC-FIRST & Skill Discovery Discipline:** Create `<app-name>/docs/QRL_APP_<SHORT>_DOCUMENT_INDEX.md` and specification documents before writing application code. If the App defines domain-specific skills under `.agents/skills/`, register the directory in `.agents/skills.json`.

---
*"Post-Quantum by Design. Verified in Code."*
