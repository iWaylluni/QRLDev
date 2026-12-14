---
name: sop-document-control
description: >-
  Enforces SOP Document Control standards and automated pre-commit consistency
  checks for the QRLDev ecosystem and its subordinate sub-projects. Use as a
  mandatory blocking pre-flight and post-edit check before creating, modifying,
  or committing any documentation, rule, skill, ADR, or code artifact.
---

# SOP Document Control & Consistency Audit Skill: QRLDev Ecosystem

## Purpose
Enforces unified naming, metadata, versioning, language, portability, Single Source of Truth (SSOT) index synchronization, and preventive cross-document consistency across `docs/`, `.agents/`, and all `subprojects/*/docs/` trees.

---

## 1. Mandatory Pre-Flight Checklist

1. **Naming & Prefix Conventions:**
   * **Root documentation (`docs/`):** MUST start with **`QRL_`** (e.g., `QRL_DOCUMENT_INDEX.md`, `QRL_Master_Work_Plan.md`).
   * **Sub-project documentation (`subprojects/<name>/docs/`):** MUST start with the registered sub-project prefix:
     * `subprojects/stablecoin/` -> **`QRL_STBL_`**
     * `subprojects/fast-coin/` -> **`QRL_FAST_`**
     * `subprojects/wallet-sdk/` -> **`QRL_WLT_`**
     * `subprojects/compliance-kit/` -> **`QRL_CMP_`**
     * `subprojects/apps/<app>/` -> **`QRL_APP_<SHORT>_`**
   * **Forbidden in filenames:** No version suffixes (`_v1.0`) and no date prefixes (`20261205_`). Track history via Git and internal metadata headers.
   * **Case Style:** `Snake_Case` or `PascalCase` with underscores for governed docs (`QRL_Architecture_Overview.md`).

2. **Required Metadata Header:**
   Every governed Markdown document MUST open with:
   ```markdown
   > **ID:** [File_Name_Without_Extension | QRL_<SUB>_GEMINI for sub-project GEMINI.md]  
   > **Version:** X.Y  
   > **Last Updated:** YYYY-MM-DD  
   > **Status:** DRAFT | REVIEW | APPROVED | OBSOLETE  
   ```
   Sub-project documents (including `subprojects/apps/README.md`) MUST also include:
   ```markdown
   > **Parent Constitution:** `GEMINI.md`  
   ```

3. **Master & Sub-Project Index Synchronization:**
   * Root docs, `walkthrough.md`, and `.agents/rules/*.md` changes MUST update `docs/QRL_DOCUMENT_INDEX.md` in the same change set.
   * Sub-project changes MUST update both the sub-project's `docs/QRL_<SUB>_DOCUMENT_INDEX.md` and (when version/status of top-level charters or new sub-projects change) `docs/QRL_DOCUMENT_INDEX.md`.

4. **Official Language, Portability & Isolation Check:**
   * Confirm 100% of tracked prose, code comments, NatSpec, commits, and logs are in **English** (private/non-English working notes belong strictly inside gitignored `private-docs/`).
   * Confirm zero machine-local absolute OS paths (`C:\...`, `D:\...`, `/Users/...`, `/home/...`) anywhere in tracked files; use repository-relative paths only.
   * Confirm zero references or edits to external repositories outside `QRLDev`.

---

## 2. Mandatory Pre-Commit Consistency Audit (Preventive Gate)
Before committing or pushing any documentation, rule, skill, or architectural change, verify ALL seven preventive invariants:

1. **Zero Broken Relative Links:** Validate every relative Markdown link `[text](path)` resolves to an existing file.
2. **ADR -> Tracker `BLOCKED` Propagation:** For every `PROPOSED` ADR (`ADR-004`, `ADR-005`, `ADR-006`, `ADR-007`) or incomplete Discovery/Design/Core-Dev Gate, confirm ALL downstream specification AND implementation tasks are marked `BLOCKED` in `docs/00-Meta/QRL_Execution_Tracker.md`.
3. **Rule & Skill Discovery Integrity:**
   * Confirm root `GEMINI.md` includes `.agents/rules/technical-lead-qrl.md` and `.agents/rules/geoblocking-compliance.md` via `@[label](path)` and combined expanded size stays safely under 24,000 bytes.
   * Confirm every `subprojects/*/.agents/skills` directory is registered in `.agents/skills.json`.
   * Confirm every `SKILL.md` has valid YAML frontmatter (`name` + `description`).
4. **Sub-Project Subordination Uniformity:** Confirm every `subprojects/<name>/GEMINI.md` explicitly subordinates to root `GEMINI.md` and **all root rules under `.agents/rules/`**.
5. **Policy & Topology Alignment:** Confirm jurisdiction references match `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md` (`US` + territories, `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, `UA-09`) and architecture diagrams place all operated Apps, APIs, relayers, and hosted RPC proxies inside the geoblocking perimeter while separating external third-party RPCs and third-party regulated fiat partners.
6. **No Ephemeral State or Private Docs in Tracked Strategic Files:** Never store personal wallet balances, personal names, fundraising notes, or local browser setup inside tracked charters/plans; keep private drafts in gitignored `private-docs/` and operational verification logs in `walkthrough.md`.
7. **Post-Task Traceability:** Update `docs/00-Meta/QRL_Execution_Tracker.md` and `walkthrough.md` in the same change set.
