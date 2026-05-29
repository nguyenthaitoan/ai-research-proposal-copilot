# Adapting for Other AI Tools

The skills in this repository are written as SKILL.md files — structured prompts designed for Claude Code and Kiro. But the methodology works with **any AI tool** that accepts system prompts or custom instructions.

## Understanding SKILL.md Structure

Each SKILL.md file has:

```markdown
---
inclusion: always | manual     # (ignore this — it's for Claude/Kiro routing)
---

# Title

Description of what this stage does.

## Trigger
When this stage activates.

## Protocol
Step-by-step instructions the AI follows.

## Checklist / Output
What must be produced before moving on.
```

The **Protocol** section is the core. It tells the AI exactly what to do, what questions to ask, and what output to produce.

---

## ChatGPT (Plus / Team / Enterprise)

### Method 1: Custom GPT (Recommended)

1. Go to "Explore GPTs" → "Create"
2. In "Instructions", paste the contents of `skills/research-proposal-generator/SKILL.md`
3. Add a conversation starter: "I have a research idea about..."
4. Save and use

**Limitation:** ChatGPT's instruction window is ~8,000 tokens. The orchestrator SKILL.md fits, but longer stage files may need trimming.

### Method 2: Per-conversation system prompt

1. Start a new conversation
2. First message: "Please follow these instructions for our conversation:" + paste the relevant stage's SKILL.md
3. Second message: Your research idea or stage input

### Method 3: Projects (ChatGPT Team/Enterprise)

1. Create a new Project
2. Upload all SKILL.md files as project knowledge
3. In project instructions, write: "Follow the Research Proposal Generator pipeline. Start with Stage 1 (Socratic Scoping) unless the user specifies otherwise."

---

## Google Gemini

### Method 1: Gems

1. Go to Gemini → "Gem manager" → "New Gem"
2. Paste the orchestrator SKILL.md into the instructions
3. Save and start chatting

### Method 2: Long context window

Gemini supports very long contexts. You can paste multiple SKILL.md files in one message:
```
Here are my research methodology instructions. Follow them step by step:

[paste orchestrator SKILL.md]
[paste stage 1 SKILL.md]
```

---

## Microsoft Copilot

### Copilot with Notebooks

1. Open a Copilot Notebook
2. Paste the stage SKILL.md as context
3. Add your research idea below it

---

## General Tips for Any AI Tool

### 1. One stage per conversation

Don't try to run all 6 stages in one conversation. AI tools lose context over long conversations. Start fresh for each stage, carrying forward only the outputs (RQ, paper list, matrix, etc.).

### 2. Preserve the checkpoints

The most important feature is the **hard stop** between stages. When using other tools, enforce this yourself:
- Complete one stage fully
- Save all outputs to files
- Start a new conversation for the next stage
- Paste the previous stage's outputs as context

### 3. Trim if needed

If a SKILL.md is too long for your tool's instruction window:
- Keep the **Protocol** section (essential)
- Keep the **Checklist/Output** section (essential)
- Remove **Examples** (nice-to-have)
- Remove **Trigger** section (only needed for auto-routing)

### 4. The AI doesn't need to "know" it's in a pipeline

Each stage's SKILL.md is self-contained. The AI just needs to follow the protocol. It doesn't need to understand the full 6-stage architecture.

### 5. Verify citations regardless of tool

No matter which AI you use, **always verify citations** before proceeding past Gate 2.5. Use:
- [Semantic Scholar](https://semanticscholar.org) — search by title
- [Crossref](https://search.crossref.org) — search by DOI
- [OpenAlex](https://openalex.org) — search by title or DOI

If a citation can't be found in at least 2 of these 3 databases, it's likely hallucinated.

---

## Comparison Table

| Feature | Claude Code / Kiro | ChatGPT | Gemini | Copilot |
|---------|-------------------|---------|--------|---------|
| Auto-routing between stages | Yes | No | No | No |
| Hard checkpoints enforced | Yes (built-in) | Manual | Manual | Manual |
| Citation verification via API | Yes (if tools available) | No | No | No |
| Long context support | Yes | Limited | Yes | Limited |
| File management | Yes | No | No | No |
| Best for | Full automation | Familiar UI | Long documents | Microsoft ecosystem |
