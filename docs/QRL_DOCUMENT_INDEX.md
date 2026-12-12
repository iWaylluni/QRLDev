# DOCUMENT INDEX — QRLDev Ecosystem
## Single Source of Truth (SSOT) for Master & Sub-Project Documentation

> **ID:** QRL_DOCUMENT_INDEX  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  

---

## 1. Scope & Master Registry
This document is the **Single Source of Truth (SSOT)** for all governance, workspace rules, requirements, architecture, and verification documentation within `QRLDev`, and the master directory linking all subordinate sub-project indexes under `subprojects/`.

All documentation additions, version bumps, or status changes MUST be reflected here in the same change set.

| Document | Location | Version | Status | Last Modified |
| :--- | :--- | :--- | :--- | :--- |
| [Global Constitution](../GEMINI.md) | Repository Root | 1.1 | **APPROVED** | 2026-12-12 |
| [Technical Lead & Architect Rule](../.agents/rules/technical-lead-qrl.md) | `.agents/rules/` | 1.1 | **APPROVED** | 2026-12-12 |
| [Geoblocking Compliance Rule](../.agents/rules/geoblocking-compliance.md) | `.agents/rules/` | 1.1 | **APPROVED** | 2026-12-12 |
| [Execution Walkthrough & Verification Log](../walkthrough.md) | Repository Root | 1.1 | **APPROVED** | 2026-12-12 |
| [Document Index (SSOT)](QRL_DOCUMENT_INDEX.md) | `docs/` | 1.1 | **APPROVED** | 2026-12-12 |

---

## 2. 00-Meta (Governance, SOP & Execution Tracking)

| Document | Location | Version | Status | Last Modified |
| :--- | :--- | :--- | :--- | :--- |
| [SOP Document Control](00-Meta/QRL_SOP_Document_Control.md) | `docs/00-Meta/` | 1.1 | **APPROVED** | 2026-12-12 |
| [Master Work Plan](00-Meta/QRL_Master_Work_Plan.md) | `docs/00-Meta/` | 1.1 | **APPROVED** | 2026-12-12 |
| [Execution & Milestone Tracker](00-Meta/QRL_Execution_Tracker.md) | `docs/00-Meta/` | 1.1 | **APPROVED** | 2026-12-12 |

---

## 3. 01-Requirements (Ecosystem Vision & Strategic Pillars)

| Document | Location | Version | Status | Last Modified |
| :--- | :--- | :--- | :--- | :--- |
| [Ecosystem Charter](01-Requirements/QRL_Ecosystem_Charter.md) | `docs/01-Requirements/` | 1.1 | **APPROVED** | 2026-12-12 |

---

## 4. 02-Architecture (System Topology & Decision Records)

| Document | Location | Version | Status | Last Modified |
| :--- | :--- | :--- | :--- | :--- |
| [Architecture Overview](02-Architecture/QRL_Architecture_Overview.md) | `docs/02-Architecture/` | 1.1 | **APPROVED** | 2026-12-12 |
| [Architecture Decision Records](02-Architecture/QRL_Architecture_Decision_Records.md) | `docs/02-Architecture/` | 1.1 | **APPROVED** | 2026-12-12 |

---

## 5. Subordinate Sub-Project Registry
Each sub-project operates under its own subordinate `GEMINI.md`, local SSOT index, and optional domain-specific `.agents/skills/` (registered in `.agents/skills.json`), strictly bound by root `GEMINI.md` and all root rules under `.agents/rules/`.

| Sub-Project | Prefix | Subordinate Constitution / Guide | Local SSOT Index | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Stablecoin** | `QRL_STBL_` | [`subprojects/stablecoin/GEMINI.md`](../subprojects/stablecoin/GEMINI.md) | [`QRL_STBL_DOCUMENT_INDEX.md`](../subprojects/stablecoin/docs/QRL_STBL_DOCUMENT_INDEX.md) | **DRAFT (Discovery Gate)** |
| **L2 Fast-Coin** | `QRL_FAST_` | [`subprojects/fast-coin/GEMINI.md`](../subprojects/fast-coin/GEMINI.md) | [`QRL_FAST_DOCUMENT_INDEX.md`](../subprojects/fast-coin/docs/QRL_FAST_DOCUMENT_INDEX.md) | **DRAFT (Discovery Gate)** |
| **Wallet & Connector SDK** | `QRL_WLT_` | [`subprojects/wallet-sdk/GEMINI.md`](../subprojects/wallet-sdk/GEMINI.md) | [`QRL_WLT_DOCUMENT_INDEX.md`](../subprojects/wallet-sdk/docs/QRL_WLT_DOCUMENT_INDEX.md) | **DRAFT (Design Gate)** |
| **Compliance Kit (Geoblocking)** | `QRL_CMP_` | [`subprojects/compliance-kit/GEMINI.md`](../subprojects/compliance-kit/GEMINI.md) | [`QRL_CMP_DOCUMENT_INDEX.md`](../subprojects/compliance-kit/docs/QRL_CMP_DOCUMENT_INDEX.md) | **APPROVED (Baseline)** |
| **Ecosystem Apps** | `QRL_APP_<SHORT>_` | [`subprojects/apps/README.md`](../subprojects/apps/README.md) *(Onboarding Guide)* | *Per-App Index* | **RESERVED** |

---
*"Post-Quantum by Design. Verified in Code."*
