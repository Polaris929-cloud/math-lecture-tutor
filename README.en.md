[中文](README.md) | [English](README.en.md)

# Math Lecture Tutor

A cross-platform AI Skill for parsing **Word (`.docx`), PowerPoint (`.pptx`), and PDF (`.pdf`)** math courseware, restoring extracted equations into native LaTeX math notation, classifying all problem types, and delivering structured, step-by-step lectures.

---

## Project Overview

When studying math slides, lecture notes, or problem sheets (such as Linear Algebra, Calculus, or Probability & Statistics), copying or parsing equations from Word, PPT, or PDF often produces broken symbols or lost formatting. `math-lecture-tutor` solves this with a standardized teaching workflow:

- **Multi-Format Extraction**: Supports Word (`.docx`), PowerPoint (`.pptx`), and PDF (`.pdf`) slides, notes, and problem sheets.
- **Native Formula Restoration**: Converts OMML fragments, Unicode approximations, and broken PDF text into clean `$ ... $` (inline) and `$$ ... $$` (display) LaTeX delimiters so formulas render natively across AI web UIs and Markdown viewers.
- **Problem Type Classification**: Extracts every distinct question pattern and builds a structured Problem Type Matrix (type, pattern, core formula, solving methodology).
- **Step-by-Step Lecture Delivery**: Explains the big-picture logic map, breaks down core concepts intuitively, walks through full formula derivations, and solves worked examples step by step while preserving original English terminology and problem statements.
- **Cross-Agent Compatibility**: Built on the portable `SKILL.md` standard with zero vendor lock-in. Ready for **ChatGPT, Codex, DeepSeek, Gemini, Grok, Muse, Claude, Workbuddy, GLM API, and Kimi API**.

---

## Download & Deployment

### 1. Clone or Download

```bash
git clone https://github.com/<your-username>/math-lecture-tutor.git
cd math-lecture-tutor
```

Or click **Code -> Download ZIP** on GitHub and extract the archive.

### 2. Deploy to AI Agents

#### Option A: Skill-Enabled Clients & CLIs (Gemini, Claude Code, Codex, Workbuddy)
1. Place `SKILL.md` inside your agent's skills directory under `math-lecture-tutor/`:
   - **Claude Code / Codex**: `~/.claude/skills/math-lecture-tutor/SKILL.md` or `<project>/.codex/skills/math-lecture-tutor/SKILL.md`
   - **Gemini / Workbuddy**: Import or upload `SKILL.md` directly via the Skills UI.
2. Start a new session or refresh skills to activate.

#### Option B: AI Web Interfaces (ChatGPT, DeepSeek, Grok, Muse, Kimi Web)
1. Open `SKILL.md` and copy its contents.
2. Paste it into **Custom Instructions**, a **GPT / Gem / Agent System Prompt**, or send it as the opening prompt in a new chat alongside your uploaded `.docx`, `.pptx`, or `.pdf` file.

#### Option C: API Integration (GLM API, Kimi API, DeepSeek API, OpenAI API)
Pass `SKILL.md` as the `system` message and attach your courseware content in the `user` message:

```python
with open("SKILL.md", "r", encoding="utf-8") as f:
    skill_prompt = f.read()

messages = [
    {"role": "system", "content": skill_prompt},
    {"role": "user", "content": "Extract all formulas and problem types from this PDF and teach the lecture step by step."}
]
```

#### Optional: Local Python Dependencies (for Codex / Claude Code / Sandbox Execution)
If your agent runs Python locally to parse binary courseware files, install:

```bash
pip install python-docx python-pptx pdfplumber pypdf pypdfium2
```

---

## Usage Instructions

1. **Upload Courseware**: Attach your `.docx`, `.pptx`, or `.pdf` math lecture slides or problem sheets.
2. **Trigger the Lecture**: Send a prompt such as:
   - "Extract all text and formulas from this PPT, restore them as native equations, classify all problem types, and teach me this lecture."
   - "Use `math-lecture-tutor` to break down the core concepts, derivations, and worked examples in this PDF."
3. **Output Structure**: The agent will deliver:
   1. Course Overview & Logic Map
   2. Core Concepts Breakdown (with bilingual terminology)
   3. Formula Sheet & Step-by-Step Derivations
   4. Problem Type Classification Table & Worked Examples
   5. 3-5 Quick Self-Check Questions

---

## License

This project is licensed under the [MIT License](LICENSE).
