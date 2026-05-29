# Pipeline Overview

## The 6-Stage Flow

```mermaid
graph TD
    S1[Stage 1: Socratic Scoping<br/>Raw idea → RQ + Objectives]
    S2[Stage 2: Literature Search<br/>Human-driven search + AI verification]
    G25{Gate 2.5: Citation Integrity<br/>API triangulation check}
    S3[Stage 3: Literature Matrix<br/>Evidence table + Gap analysis]
    S4[Stage 4: Econometrics Design<br/>Models + Identification + Code]
    G45{Gate 4.5: Methodological Integrity<br/>Model-gap alignment audit}
    S5[Stage 5: Proposal Assembly<br/>Full draft + Peer review]
    S6[Stage 6: Process Summary<br/>Collaboration documentation]

    S1 --> S2
    S2 --> G25
    G25 -->|PASS| S3
    G25 -->|FAIL| S2
    S3 --> S4
    S4 --> G45
    G45 -->|PASS| S5
    G45 -->|FAIL| S4
    S5 --> S6
```

---

## Stage Details

### Stage 1 — Socratic Scoping

**Input:** A raw research idea (one sentence is enough)

**Process:**
- AI acts as Socratic Mentor
- Asks 5 critical questions (Scope, Variables, Data, Contribution, Feasibility)
- Iterates until RQ is precise and measurable
- Derives 3-4 specific research objectives from the RQ

**Output:**
- Refined Research Question (with Y, X, context, method hint)
- 3-4 specific objectives (each testable)
- `01b_muc_tieu_nghien_cuu.md` file

**Checkpoint:** NCS confirms RQ + Objectives → `go` / `iterate` / `stop`

---

### Stage 2 — Literature Search (Human-in-the-Loop)

**Input:** Approved RQ + Objectives from Stage 1

**Process:**
- AI proposes search strategy and keywords
- AI coaches NCS on using external tools (Consensus, Elicit, Scholar, NotebookLM)
- **NCS searches and reads papers themselves**
- AI verifies papers NCS brings back (checks existence, metadata accuracy)
- Papers classified into 3 groups: Foundational, Empirical, Methodological

**Output:**
- 15-25 verified seed papers
- Search log (`02a_search_log.md`)
- Classified reference list

**Key principle:** NCS does the searching. AI does the coaching and verification.

---

### Gate 2.5 — Citation Integrity

**Trigger:** Before entering Stage 3

**Checks:**
- Every cited paper verified via Three-Index Triangulation (Semantic Scholar + OpenAlex + Crossref)
- Metadata accuracy (authors, year, title, journal)
- DOI validity

**Pass criteria:** 100% of references verified as real
**Fail action:** Return to Stage 2 to replace hallucinated/incorrect references

---

### Stage 3 — Literature Matrix & Gap Analysis

**Input:** Verified papers from Stage 2

**Process:**
- Build 7-column Literature Matrix (Author, Objective mapping, Research aim, Method, Sample, Results, Limitations)
- Every paper must map to at least 1 specific objective
- Identify research gaps systematically
- Formulate hypotheses from gaps

**Output:**
- Literature Matrix table
- Gap analysis
- Hypotheses (H1, H2, H3...)
- `03_tong_quan_tai_lieu.md` + `04_khung_ly_thuyet.md`

---

### Stage 4 — Econometrics & Data Blueprint

**Input:** Gaps, objectives, and hypotheses from Stage 3

**Process:**
- Design baseline model (OLS/FE/RE) mapped to Objective 1
- Design identification strategy (IV/2SLS, DiD, RDD) for causal claims
- Design mediation/moderation models for secondary objectives
- Generate Stata/R code for each specification
- Each specification must trace to a specific objective + hypothesis

**Output:**
- Model specifications in LaTeX notation
- Identification strategy justification
- Stata/R estimation code
- `05_phuong_phap.md`

---

### Gate 4.5 — Methodological Integrity

**Trigger:** Before entering Stage 5

**Checks:**
- Every specification traces to an objective
- Identification strategy addresses the specific endogeneity concern
- Data requirements are feasible
- No orphan specifications (models without objectives)

**Pass criteria:** Full alignment between gaps → objectives → hypotheses → models
**Fail action:** Return to Stage 4 to fix misalignments

---

### Stage 5 — Proposal Assembly & Peer Review

**Input:** All outputs from Stages 1-4

**Process:**
- Assemble full proposal from component files
- Three AI reviewers critique from different perspectives:
  - Methodology reviewer
  - Domain expert reviewer
  - Devil's advocate
- Reviewers are **read-only** — they suggest, never edit
- NCS decides which suggestions to accept

**Output:**
- Complete proposal (`00_tong_quan.md`)
- Three review reports
- Revision decisions log

**Iron Rule:** Reviewers suggest. NCS decides. No auto-edits.

---

### Stage 6 — Process Summary (Optional but Recommended)

**Input:** Completed proposal + research diary

**Process:**
- Auto-generate collaboration process record
- Build Objective Traceability Matrix (end-to-end)
- Evaluate collaboration quality
- NCS reflects on what worked and what to improve

**Output:**
- Process summary document
- Traceability matrix
- Self-evaluation scores

**Purpose:** Documentation for supervisors, self-improvement for future projects.

---

## Checkpoint Protocol

Every stage ends with a **hard stop**. The AI presents:

1. **Summary** — What was accomplished
2. **Checklist** — What criteria were met
3. **Recommendation** — What to do next

The researcher responds:
- `go` — Proceed to next stage
- `iterate` — Redo or refine within current stage
- `stop` — Pause (can resume later)

The AI **never** auto-advances. This is non-negotiable.
