# Human Tools Guide

This document helps researchers use external AI tools effectively during the literature search phase (Stage 2). The pipeline's philosophy is that **you search, AI coaches** — so mastering these tools is essential.

## Tool Categories

### Group A — Evidence Synthesis & Paper Discovery

| Tool | URL | Strengths | Limitations | Free Tier |
|------|-----|-----------|-------------|-----------|
| **Consensus.app** | https://consensus.app | Synthesizes consensus across millions of peer-reviewed papers; answers YES/NO/MIXED questions | English-language bias; weaker for Q1 economics journals | Yes (limited queries) |
| **Elicit.com** | https://elicit.com | Systematic paper discovery; extracts key findings into tables | May miss very recent papers; limited non-English coverage | Yes (limited) |
| **Google Scholar** | https://scholar.google.com | Broadest coverage; citation counts; "Cited by" chains | No quality filter; includes predatory journals | Unlimited |
| **Semantic Scholar** | https://semanticscholar.org | AI-powered relevance; TLDR summaries; citation graphs | Smaller index than Scholar for social sciences | Unlimited |

### Group B — Deep Reading & Analysis

| Tool | URL | Strengths | Limitations | Free Tier |
|------|-----|-----------|-------------|-----------|
| **NotebookLM** | https://notebooklm.google.com | Upload PDFs and ask questions; cross-document synthesis | Max ~50 sources; Google account required | Yes |
| **Elicit Notebooks** | https://elicit.com | Structured extraction from multiple papers | Newer feature, still evolving | Yes (limited) |

### Group C — Citation Network Exploration

| Tool | URL | Strengths | Limitations | Free Tier |
|------|-----|-----------|-------------|-----------|
| **Research Rabbit** | https://researchrabbit.ai | Visual citation maps; discovers related papers via network | Requires seed papers to start | Yes |
| **Connected Papers** | https://connectedpapers.com | Graph visualization of paper relationships | Limited free graphs per month | 5 graphs/month |
| **Litmaps** | https://litmaps.com | Timeline + citation network; alerts for new papers | Premium features behind paywall | Yes (limited) |

---

## Recommended Workflow for Stage 2

### Step 1: Start broad (Google Scholar + Consensus)

```
Search strategy example:
- Google Scholar: "learning management system" AND "student outcomes" AND "higher education"
- Consensus: "Does LMS improve student learning outcomes?"
```

### Step 2: Go deep on key papers (NotebookLM)

1. Download 5-10 most relevant PDFs
2. Upload to NotebookLM
3. Ask: "What are the main methodological approaches used across these papers?"
4. Ask: "What limitations do these studies share?"

### Step 3: Expand via citation networks (Research Rabbit)

1. Add your 5-10 seed papers to Research Rabbit
2. Explore "Similar Work" and "Cited By" tabs
3. Look for papers you missed in Step 1

### Step 4: Bring results back to AI for verification

Report your findings to the AI copilot:
```
I found these papers:
1. Author (Year). Title. Journal. DOI: ...
2. ...
```

The AI will verify each citation exists and check metadata accuracy.

---

## Tips

- **Don't rely on one tool.** Each has blind spots. Use at least 2-3 tools.
- **Track your searches.** Record every query, tool, date, and result count in your search log.
- **Read abstracts yourself.** AI can find papers, but only you can judge relevance to your specific RQ.
- **Verify everything.** AI tools can hallucinate paper titles. Always confirm via DOI or direct journal link.
- **Set a time limit.** Literature search can expand indefinitely. Aim for 15-25 solid papers, not 100 mediocre ones.
