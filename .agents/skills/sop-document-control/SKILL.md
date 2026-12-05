---
name: sop-document-control
description: >-
  Enforces SOP Document Control standards for the QRLDev ecosystem and its
  subordinate sub-projects. Use as a mandatory blocking pre-flight check before
  creating or modifying any documentation, specification, ADR, or code artifact
  in C:\QRLDev.
---

# SOP Document Control Skill: QRLDev Ecosystem

## Purpose
Enforces unified naming, metadata, versioning, language, and Single Source of Truth (SSOT) index synchronization across `C:\QRLDev\docs\` and all `C:\QRLDev\subprojects\*\docs\` trees.

---

## Mandatory Blocking Verification Checklist

1. **Naming & Prefix Conventions:**
   * **Root documentation (`docs/`):** MUST start with **`QRL_`** (e.g., `QRL_DOCUMENT_INDEX.md`, `QRL_Master_Work_Plan.md`).
   * **Sub-project documentation (`subprojects/<name>/docs/`):** MUST start with the registered sub-project prefix:
     * `subprojects/stablecoin/` -> **`QRL_STBL_`**
     * `subprojects/fast-coin/` -> **`QRL_FAST_`**
     * `subprojects/wallet-sdk/` -> **`QRL_WLT_`**
     * `subprojects/compliance-kit/` -> **`QRL_CMP_`**
     * `subprojects/apps/<app>/` -> **`QRL_APP_<SHORT>_`**
   * **Forbidden in filenames:** No version suffixes (`_v1.0`) and no date prefixes (`20261205_`). Track history via Git and internal metadata headers.
   * **Case Style:** `Snake_Case` or `PascalCase` with underscores.

2. **Required Metadata Header:**
   Every governed Markdown document MUST open with:
   ```markdown
   > **ID:** [File_Name_Without_Extension]  
   > **Version:** X.Y  
   > **Last Updated:** YYYY-MM-DD  
   > **Status:** DRAFT | REVIEW | APPROVED | OBSOLETE  
   ```
   Sub-project documents MUST also include:
   ```markdown
   > **Parent Constitution:** `C:\QRLDev\GEMINI.md`  
   ```

3. **Master & Sub-Project Index Synchronization:**
   * Root changes MUST update `C:\QRLDev\docs\QRL_DOCUMENT_INDEX.md` in the same change set.
   * Sub-project changes MUST update both the sub-project's `QRL_<SUB>_DOCUMENT_INDEX.md` and (when version/status of top-level charters or new sub-projects change) `C:\QRLDev\docs\QRL_DOCUMENT_INDEX.md`.

4. **Official Language & Isolation Check:**
   * Confirm 100% of file prose, code comments, NatSpec, and logs are in **English**.
   * Confirm zero references or edits outside `C:\QRLDev\`.

5. **Post-Task Traceability:**
   * Update `C:\QRLDev\docs\00-Meta\QRL_Execution_Tracker.md` (if a tracked task changed status).
   * Update `C:\QRLDev\walkthrough.md` with verification proof.
