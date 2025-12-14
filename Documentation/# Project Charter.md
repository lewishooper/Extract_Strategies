# Project Charter  
## Ontario Hospital Strategic Plan Extraction Project

---

## Project Name
Ontario Hospital Strategic Plan Extraction & Structuring

---

## Purpose
To systematically extract, structure, and standardize **strategic objectives** from publicly available Ontario hospital strategic plan PDFs into a **defensible, document-bounded dataset** suitable for cross-hospital comparison, longitudinal analysis, and downstream analytical work.

---

## Background
Ontario hospitals publish strategic plans in highly variable formats, structures, and levels of detail.  
This project establishes a repeatable, auditable method to extract strategic objectives while preserving the original language and intent of each document.

The project evolved through iterative testing and validation, leading to a set of agreed extraction rules that prioritize **accuracy, traceability, and consistency**.

---

## Scope

### In Scope
- Ontario public hospital strategic plan PDFs
- Extraction of:
  - Hospital identifiers (FAC, hospital name)
  - Strategic plan date (if present)
  - Strategic objectives at Level 1, Level 2, and Level 3 (where explicitly present)
- Batch-based processing (10 hospitals per batch)
- Output as structured CSV files

### Out of Scope
- Interpretation, normalization, or summarization of strategy language
- KPI, metrics, scorecards, or performance indicators
- Evaluation, scoring, or alignment analysis
- Thematic clustering or embeddings (future phase)

---

## Core Principles (Non-Negotiable)

1. **Document-Bounded Text Only**  
   All strategic objective text (L1/L2/L3) must appear verbatim or near-verbatim in the source PDF.  
   No invented, paraphrased, normalized, or substituted language is permitted.

2. **Analytic Hierarchy for Structure Only**  
   Hierarchy (parent–child relationships) may be inferred **only when not explicitly stated**, using document structure, proximity, and layout cues.  
   Analytic inference must never alter or generate objective text.

3. **Precision Over Recall**  
   When ambiguity exists:
   - Prefer shallower hierarchy
   - Use `nf` rather than forcing structure
   - Avoid speculative assignments

4. **Single-Document Isolation**  
   Each PDF is processed independently.  
   No language, structure, or framework may be borrowed from other documents.

5. **Auditability & Traceability**  
   Every extracted objective must be searchable and verifiable within the source document.

---

## Standard Output Schema

Each output CSV contains one row per objective path, with the following columns:

- FAC  
- HospitalName_FromFile  
- DateModified  
- HospitalName_Detected  
- StrategicPlanDate  
- Level1_Objective  
- Level2_Objective  
- Level3_Objective  
- LevelsCount  
- HierarchyMethod (`text-based` | `analytic`)

---

## Batch Processing Approach

- Hospitals are processed in **batches of 10**
- Each batch produces:
  - One combined output CSV
  - Review notes documenting issues or decisions
- Batches are reviewed and accepted before appending to the master dataset

---

## Success Criteria

- ≥95% of Level-1 objectives are correctly extracted and verifiable in-source
- Zero synthesized or substituted objective text
- Errors are incremental and correctable without re-running prior accepted batches
- Dataset is suitable for downstream NLP, clustering, and comparative analysis

---

## Roles & Responsibilities

- **Client-side system** (workstation/server):
  - Authoritative storage for PDFs, CSVs, documentation, and scripts
  - Version control via GitHub
- **ChatGPT**:
  - Analytical extraction engine
  - Applies the locked prompt and ruleset
  - Provides structured outputs and diagnostic explanations

---

## Versioning

- This charter reflects **Version 1.0** of the project design.
- Changes require deliberate review and documentation.
