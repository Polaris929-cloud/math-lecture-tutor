[中文](README.md) · [English](README.en.md)

# Math Lecture Tutor

Math Lecture Tutor is an Agent Skill defined in [SKILL.md](SKILL.md). It turns Word (.docx), PowerPoint (.pptx), and PDF (.pdf) math course materials into structured lessons for self-study. Use it to preview lectures, review topics, or organize problem sets in linear algebra, calculus, probability, and statistics.

## Project overview

- **Document parsing and equation recovery.** The skill guides the agent through extracting text, tables, and equations, then formatting legible equations as LaTeX with `$...$` or `$$...$$` delimiters. Rendering depends on the client.
- **Chinese explanations with bilingual terminology.** Lessons are in Chinese by default and retain original English problem statements and key terms for reference.
- **Derivations and worked examples.** The agent maps out the topic, derives key formulas step by step, and groups problems by how to recognize and solve them. Each lesson ends with 3–5 self-check questions.

## Download and setup

Setup consists of loading `SKILL.md` into your existing agent and using that agent’s model and document-reading capabilities.

### 1. Download the skill

This repository is currently private. Use a GitHub account with access to it. Choose either download method:

- **Download a ZIP.** Open the [repository](https://github.com/Polaris929-cloud/math-lecture-tutor), choose **Code → Download ZIP**, and extract it. Find `SKILL.md` in the extracted root folder. You can also [download the main branch ZIP](https://github.com/Polaris929-cloud/math-lecture-tutor/archive/refs/heads/main.zip).
- **Clone with Git.** Run the commands below in a terminal. If Git prompts for authentication, sign in with an account that has access to the repository.

```bash
git clone https://github.com/Polaris929-cloud/math-lecture-tutor.git
cd math-lecture-tutor
```

### 2. Choose how to use it

#### A. Install it in an Agent Skills client

Create a `math-lecture-tutor` folder under the appropriate skills directory and copy the complete `SKILL.md` into it, including its YAML front matter. Choose project scope or user scope.

| Client | Project file path (relative to your study workspace) | User file path | How to use it |
| --- | --- | --- | --- |
| Codex CLI | `.agents/skills/math-lecture-tutor/SKILL.md` | `~/.agents/skills/math-lecture-tutor/SKILL.md` | Run `/skills` to find it, then invoke it with `$math-lecture-tutor` |
| Claude Code | `.claude/skills/math-lecture-tutor/SKILL.md` | `~/.claude/skills/math-lecture-tutor/SKILL.md` | Run `/math-lecture-tutor` |
| Gemini CLI | `.gemini/skills/math-lecture-tutor/SKILL.md` | `~/.gemini/skills/math-lecture-tutor/SKILL.md` | Run `/skills list` to find it, then ask to use `math-lecture-tutor` by name |

`~` is your home directory, usually `%USERPROFILE%` on Windows. For example, to install this skill for your Codex CLI user account, run these PowerShell commands from the cloned or extracted repository:

```powershell
$skillDir = Join-Path $env:USERPROFILE '.agents/skills/math-lecture-tutor'
New-Item -ItemType Directory -Force -Path $skillDir | Out-Null
Copy-Item -LiteralPath 'SKILL.md' -Destination $skillDir
```

After installing, start the client or open a new session from the workspace containing your course files. In Gemini CLI, you can also run `/skills reload` in the current session. For other clients that support Agent Skills imports, follow the client’s instructions for importing a file or folder. To update, copy the latest `SKILL.md` to the same location.

See the official documentation for [Codex](https://developers.openai.com/api/reference/cli), [Claude Code](https://code.claude.com/docs/en/skills), and [Gemini CLI](https://geminicli.com/docs/cli/skills/).

#### B. Use it in a web chat

1. Open [SKILL.md](SKILL.md) and copy the body after the second `---` delimiter, starting at `# Math Lecture Tutor`.
2. Paste it as the first instruction in a new chat in a service such as ChatGPT, Claude, Gemini, DeepSeek, or Kimi. For repeated use, you can save it in the instructions for a project or custom assistant if the service supports that.
3. Attach the course materials and send a request like the example below. Attachment formats, size limits, and page limits depend on the service and model. If you cannot upload the original format, try an exported PDF, page screenshots, or text with page numbers.

#### C. Integrate it with an API or an existing agent

1. Read the body of `SKILL.md` and pass it in the provider’s system-instructions field. With a Chat Completions interface, use a `system` or `developer` message as required by the selected model.
2. Include the learning goal and extracted document text in the user input. Keep page or slide numbers where possible. If the provider and model accept files or images, use the provider’s input format to send the original file or relevant page images.
3. Try a short excerpt before processing a full set of course materials. For OpenAI, see the [Chat Completions reference](https://developers.openai.com/api/reference/resources/chat) and the [PDF input guide](https://developers.openai.com/api/docs/guides/file-inputs).

#### Optional local parsing dependencies

Install these packages when the agent needs to parse documents locally with Python. You can install only the packages for the formats you use. This command covers Word, PowerPoint, and PDF:

```bash
python -m pip install python-docx python-pptx pdfplumber pypdfium2
```

`python-docx` reads Word documents, `python-pptx` reads PowerPoint slides, `pdfplumber` extracts PDF text, and `pypdfium2` renders PDF pages as images for visual equation checks. On Windows, you can use `py` in place of `python`. Install the packages in the Python environment that will do the parsing.

## Usage

1. **Provide the material.** Upload a `.docx`, `.pptx`, or `.pdf` file, or give a local agent the file path in your workspace.
2. **Set the scope.** Specify a page range, slide range, or chapter when reviewing a specific topic. For your first run, try a few pages that contain equations and examples.
3. **Send a request.** For example:

   > Use math-lecture-tutor to explain pages 3–12 of this linear algebra PDF. Start with a topic map, then show the formulas and derivations in LaTeX. Group the questions by type, keep the original English wording, work through representative examples, and finish with three self-check questions. Give the page number of any equation you cannot read confidently.

A lesson typically includes a topic map, core concepts, formulas and derivations, a problem-type table with worked examples, and self-check questions. For scans or equations embedded as images, supply clear screenshots so the agent can compare minus signs, exponents, fraction bars, and matrix dimensions with the source. For long documents, work through one chapter at a time.

## License

[MIT License](LICENSE).
