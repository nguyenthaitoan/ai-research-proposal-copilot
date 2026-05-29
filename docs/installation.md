# Installation Guide

## Option 1: Claude Code (CLI or Desktop)

Claude Code loads skills from `~/.claude/skills/` (global) or from your project's `.claude/skills/` directory.

### Global installation (available in all projects)

```bash
# Clone the repository
git clone https://github.com/nguyenthaitoan/ai-research-proposal-copilot.git

# Copy skills to global location
cp -r ai-research-proposal-copilot/skills/* ~/.claude/skills/
```

### Project-level installation (available only in one project)

```bash
# Inside your project directory
mkdir -p .claude/skills
cp -r ai-research-proposal-copilot/skills/* .claude/skills/
```

### Verify installation

Start Claude Code and type:
```
I have a research idea about the impact of AI on higher education. Help me develop a proposal.
```

If the RPG orchestrator activates and asks Socratic questions, the installation is working.

---

## Option 2: Kiro

Kiro loads skills from `.agents/skills/` in your project directory.

```bash
# Inside your project directory
mkdir -p .agents/skills
cp -r ai-research-proposal-copilot/skills/* .agents/skills/
```

---

## Option 3: Antigravity (Gemini Agent)

Antigravity loads skills from `.agents/skills/` (workspace) or `~/.gemini/config/skills/` (global).

### Workspace installation

```bash
# Inside your project directory
mkdir -p .agents/skills
cp -r ai-research-proposal-copilot/skills/* .agents/skills/
```

### Global installation

```bash
cp -r ai-research-proposal-copilot/skills/* ~/.gemini/config/skills/
```

The SKILL.md files include both `name` + `description` (required by Antigravity) and `inclusion` (used by Kiro), so they work in both systems without modification.

---

## Option 4: ChatGPT / Gemini / Other AI Tools

No installation needed. See [adapting-for-other-tools.md](adapting-for-other-tools.md) for how to use the SKILL.md files as prompts.

---

## Requirements

- No software dependencies beyond your chosen AI tool
- For Stage 4 (Econometrics): Stata or R recommended for running generated code
- For Stage 2 (Literature Search): Free accounts on Consensus.app, Elicit.com, and/or Google Scholar

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Skills not triggering | Check file paths match exactly; ensure SKILL.md files are in the correct directory |
| Only orchestrator loads | Each stage skill has `inclusion: manual` — they are called by the orchestrator, not directly |
| Encoding issues | Ensure your terminal/editor supports UTF-8 (Vietnamese text in skill files) |
