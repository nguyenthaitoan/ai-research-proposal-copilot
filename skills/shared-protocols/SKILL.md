---
name: shared-protocols
description: "Anti-hallucination protocols including Three-Index Triangulation for citation verification. Shared across all stages."
inclusion: manual
---

# Shared Protocols — Academic Research Skills

Based on [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) by Cheng-I Wu. Adapted for Kiro.

## Anti-Hallucination Protocol

### Citation Verification Hierarchy
1. **Tier 0**: Programmatic check (Semantic Scholar API, OpenAlex, Crossref)
2. **Tier 1**: Web search verification
3. **Tier 2**: Cross-reference with known databases
4. **Never**: Verify from LLM memory alone

### Three-Index Triangulation (v3.9.0+)
For each reference, check existence across:
- Semantic Scholar
- OpenAlex
- Crossref

Advisory matrix:
- k=0 (found in all checked): Low risk
- k=1 (missing from 1): Medium risk, flag
- k=2 (missing from 2): High risk, warn
- k=3 (missing from all): Critical, likely hallucinated

### Known Hallucination Patterns (5-type taxonomy)
1. **TF (Total Fabrication)**: Entirely invented reference
2. **PAC (Partial Author Confusion)**: Real paper, wrong authors
3. **IH (Interpolated Hallucination)**: Combines elements from multiple real papers
4. **PH (Publication Hallucination)**: Real authors, fabricated paper
5. **SH (Statistical Hallucination)**: Real paper, fabricated statistics/findings

### Contamination Signals
Flag references that may be LLM-contaminated:
- `preprint_post_llm_inflection`: Published after mid-2024
- `semantic_scholar_unmatched`: Not found in S2
- `openalex_unmatched`: Not found in OpenAlex
- `crossref_unmatched`: Not found in Crossref

## Anti-Sycophancy Protocol

### For Devil's Advocate
- Score every rebuttal 1–5 before responding
- Concession only at ≥4
- No consecutive concessions
- Track concession rate (flag if >40%)
- Frame-lock detection: DA must challenge premises, not just arguments

### For Socratic Mentor
- Intent detection: exploratory vs. goal-oriented
- Dialogue health check every 5 turns
- Auto-inject challenges when agreement pattern detected
- Never converge prematurely in exploratory mode

### General Rules
- User pushback ≠ valid evidence
- Persistence ≠ correctness
- "The user disagreed" is not a reason to change your assessment
- If you concede, explain exactly what new evidence changed your mind

## Knowledge Isolation (Anti-Leakage)

- Prioritize session materials over parametric memory
- If information is not in provided sources, flag `[MATERIAL GAP]`
- Never fill gaps with plausible-sounding content from training data
- Distinguish clearly between: verified facts, user-provided claims, and AI-generated content

## Writing Quality Standards

### AI-Sounding Prose Detection
Flag overuse of these terms:
"Furthermore", "Moreover", "Notably", "Importantly", "Comprehensive",
"Robust", "Nuanced", "Multifaceted", "Paradigm", "Leverage",
"Utilize", "Facilitate", "Underscore", "Delve", "Realm",
"Landscape", "Tapestry", "Pivotal", "Crucial", "Intricate"

### Structural Monotony Detection
- Rule of Three (always 3 items in lists)
- Uniform paragraph length
- Synonym cycling
- Monotonous sentence rhythm

### Quality Targets
- Sentence length variation: mix short (5–10 words) with long (25–40 words)
- Paragraph length variation: 2–8 sentences
- Em dashes: ≤3 per section
- No throat-clearing openers

## Integrity Verification Protocol

### What to Verify
1. Every reference exists (search, don't rely on memory)
2. Authors match the cited paper
3. Year matches publication date
4. Quoted statistics match the source
5. Claims attributed to sources are actually made in those sources
6. DOIs resolve correctly

### 7 AI Research Failure Modes (block pipeline if detected)
1. **Implementation bugs**: Code errors that invalidate results
2. **Hallucinated results**: Fabricated data or findings
3. **Shortcut reliance**: Using proxies instead of actual measurement
4. **Bug-as-insight**: Reframing errors as discoveries
5. **Methodology fabrication**: Describing methods not actually used
6. **Frame-lock**: Staying within a single perspective without questioning premises
7. **Citation hallucinations**: References that don't exist or don't say what's claimed

### Verification Output Format
For each item checked:
```
- [VERIFIED] Author (Year). Title. Source. DOI.
- [NOT_FOUND] Author (Year). Title. — No matching record in S2/OA/CR
- [MISMATCH] Author (Year). Title. — Year mismatch (cited 2023, actual 2022)
```

No gray-zone classifications. Binary: verified or flagged.

## Supported Citation Formats

| Format | Default For |
|--------|-------------|
| APA 7.0 | Social sciences, education, psychology |
| Chicago (Notes) | Humanities, history |
| Chicago (Author-Date) | Sciences using Chicago |
| MLA | Literature, languages |
| IEEE | Engineering, computer science |
| Vancouver | Biomedical, health sciences |

## Collaboration Quality Evaluation (Stage 6)

6 dimensions scored 1–100:
1. **Direction Setting**: Did the human define the research direction?
2. **Intellectual Contribution**: Did the human contribute original thinking?
3. **Quality Gatekeeping**: Did the human catch AI errors?
4. **Iteration Discipline**: Were revisions substantive, not cosmetic?
5. **Delegation Efficiency**: Was AI used for appropriate tasks?
6. **Meta-Learning**: Did the human learn from the process?

## Supported Languages

- English (default when user writes in English)
- Traditional Chinese 繁體中文 (default when user writes in Chinese)
- Simplified Chinese 简体中文
- Japanese 日本語
- Bilingual abstracts supported

## Environment Variables (Optional Enhancements)

| Variable | Purpose |
|----------|---------|
| `ARS_CROSS_MODEL` | Enable cross-model verification (use secondary LLM for integrity checks) |
| `ARS_CLAIM_AUDIT=1` | Enable claim-faithfulness audit at Stage 4→5 boundary |
| `ARS_PASSPORT_RESET=1` | Enable passport reset boundary at FULL checkpoints |
| `ARS_SOCRATIC_READING_PROBE=1` | Enable honesty probe in Socratic mode |
