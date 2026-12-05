# SOP: Document Control
## Standard Operating Procedure for Master & Sub-Project Documentation

> **ID:** QRL_SOP_Document_Control  
> **Version:** 1.0  
> **Last Updated:** 2026-12-05  
> **Status:** APPROVED  

---

## 1. Objective
Establish a unified, auditable standard for creating, naming, versioning, and maintaining all documentation across `C:\QRLDev\docs\` and every subordinate sub-project in `C:\QRLDev\subprojects\`.

---

## 2. Naming Conventions & Prefix Registry
1. **Mandatory Prefixes:**
   * **Root documentation (`docs/`):** MUST start with **`QRL_`** (e.g., `QRL_DOCUMENT_INDEX.md`, `QRL_Master_Work_Plan.md`).
   * **Sub-project documentation (`subprojects/<name>/docs/`):** MUST start with the registered sub-project prefix:
     * `stablecoin` -> **`QRL_STBL_`**
     * `fast-coin` -> **`QRL_FAST_`**
     * `wallet-sdk` -> **`QRL_WLT_`**
     * `compliance-kit` -> **`QRL_CMP_`**
     * `apps/<app>` -> **`QRL_APP_<SHORT>_`**
2. **Directory Structure:**
   * Root documents live in categorized subdirectories (`00-Meta`, `01-Requirements`, `02-Architecture`, `03-Design`, `04-Testing`, `05-Operations`, `07-Archive`), anchored by `docs/QRL_DOCUMENT_INDEX.md`.
   * Each sub-project maintains its own `docs/` tree anchored by `QRL_<SUB>_DOCUMENT_INDEX.md`.
3. **No Versioning or Dates in Filenames:** Never append `_v1.0` or date prefixes (`20261205_`). Versions live in metadata headers; history lives in Git.
4. **Formatting:** Use `Snake_Case` or `PascalCase` with underscores (`QRL_Architecture_Overview.md`).
5. **Mandatory Language:** **English** exclusively across all documentation, code comments, NatSpec, commits, and logs.

---

## 3. Metadata Header & Versioning
Every governed document MUST include the following header block:

```markdown
> **ID:** [File_Name_Without_Extension]  
> **Version:** X.Y  
> **Last Updated:** YYYY-MM-DD  
> **Status:** DRAFT | REVIEW | APPROVED | OBSOLETE  
```

Sub-project documents MUST additionally include:
```markdown
> **Parent Constitution:** `C:\QRLDev\GEMINI.md`  
```

### Versioning Criteria
* **0.x:** Initial draft or discovery-phase document.
* **1.0:** First approved baseline.
* **X.Y (Y > 0):** Minor revision (clarifications, parameter updates, typo fixes).
* **X+1.0:** Major architectural change, breaking protocol update, or scope expansion.

---

## 4. Single Source of Truth (SSOT) Synchronization
* Every root document edit MUST update `C:\QRLDev\docs\QRL_DOCUMENT_INDEX.md` in the same change set.
* Every sub-project document edit MUST update its local `QRL_<SUB>_DOCUMENT_INDEX.md`, and any sub-project lifecycle milestone change MUST also update Section 5 of `C:\QRLDev\docs\QRL_DOCUMENT_INDEX.md`.

---

## 5. Change Procedure & Archival
1. **Edit In Place:** Never create duplicate versioned files (`_v2.md`).
2. **Git Traceability:** Commit messages must describe the exact document/code changes in English.
3. **Obsolete Files:** Deprecated documents are moved to `docs/07-Archive/` (or the sub-project's `docs/07-Archive/`) with `Status: OBSOLETE`.

---
*"Post-Quantum by Design. Verified in Code."*
