# SOP: Document Control
## Standard Operating Procedure for Master & Sub-Project Documentation

> **ID:** QRL_SOP_Document_Control  
> **Version:** 1.1  
> **Last Updated:** 2026-12-12  
> **Status:** APPROVED  

---

## 1. Objective
Establish a unified, portable, auditable standard for creating, naming, versioning, verifying, and maintaining all documentation across `docs/`, `.agents/`, and every subordinate sub-project in `subprojects/`.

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
   * Root documents live in categorized subdirectories (`00-Meta`, `01-Requirements`, `02-Architecture`, `03-Design`, `04-Testing`, `05-Operations`, `06-Audits`, `07-Archive`), anchored by `docs/QRL_DOCUMENT_INDEX.md`.
   * Each sub-project maintains its own `docs/` tree anchored by `docs/QRL_<SUB>_DOCUMENT_INDEX.md`.
3. **No Versioning or Dates in Filenames:** Never append `_v1.0` or date prefixes (`20261205_`). Versions live in metadata headers; history lives in Git.
4. **Formatting:** Use `Snake_Case` or `PascalCase` with underscores for governed documentation (`QRL_Architecture_Overview.md`).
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

* **ID Convention Exception (Sub-Project Constitutions & Apps Guide):** Subordinate `subprojects/<name>/GEMINI.md` files use `QRL_<SUB>_GEMINI` (e.g., `QRL_STBL_GEMINI`, `QRL_FAST_GEMINI`, `QRL_WLT_GEMINI`, `QRL_CMP_GEMINI`) and `subprojects/apps/README.md` uses `QRL_APP_README` to avoid ID collisions with root `GEMINI.md` and `README.md`.

Sub-project documents MUST additionally include a portable repository-relative parent reference:
```markdown
> **Parent Constitution:** `GEMINI.md`  
```

### Versioning Criteria
* **0.x:** Initial draft or discovery-phase document.
* **1.0:** First approved baseline.
* **X.Y (Y > 0):** Minor revision (clarifications, parameter updates, consistency fixes).
* **X+1.0:** Major architectural change, breaking protocol update, or scope expansion.

---

## 4. Single Source of Truth (SSOT) Synchronization
* Every edit to root `GEMINI.md`, `walkthrough.md`, `.agents/rules/*.md`, or any document under `docs/` MUST update `docs/QRL_DOCUMENT_INDEX.md` in the same change set.
* Every sub-project document edit MUST update its local `docs/QRL_<SUB>_DOCUMENT_INDEX.md`, and any sub-project lifecycle milestone change MUST also update Section 5 of `docs/QRL_DOCUMENT_INDEX.md`.

---

## 5. Change Procedure & Archival
1. **Edit In Place:** Never create duplicate versioned files (`_v2.md`).
2. **Git Traceability:** Commit messages must describe the exact document/code changes in English.
3. **Obsolete Files:** Deprecated documents are moved to `docs/07-Archive/` (or the sub-project's `docs/07-Archive/`) with `Status: OBSOLETE`.

---

## 6. Preventive Consistency & Portability Controls
Every documentation or governance PR MUST pass the pre-commit consistency audit defined in `.agents/skills/sop-document-control/SKILL.md`:
1. **Zero Absolute OS Paths & Zero External Repo References:** Use repository-relative paths only; never commit `C:\...`, `/Users/...`, `/home/...`, or references to external workspaces.
2. **Zero Broken Markdown Links:** Every relative link MUST resolve to an existing file in the repository.
3. **ADR -> Tracker `BLOCKED` Propagation:** Any `PROPOSED` ADR (`ADR-004`, `ADR-005`, `ADR-006`) or incomplete Discovery/Design Gate MUST keep all downstream specification and implementation tasks marked `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md`.
4. **Antigravity Customization Sync:** Keep root workspace rules included in `GEMINI.md` (combined size < 24,000 bytes) and keep every `subprojects/*/.agents/skills` directory registered in `.agents/skills.json`.
5. **Ephemeral State Separation:** Record transient personal/local Testnet wallet balances or local verification snapshots strictly in `walkthrough.md`, never in strategic charters or work plans.

---
*"Post-Quantum by Design. Verified in Code."*
