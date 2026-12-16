[中文](README.md) | [English](README.en.md)

# Math Lecture Tutor (数学讲课与课件解析 Skill)

一个跨平台通用的数学教学与课件解析 AI Skill，用于自动提取 **Word (`.docx`)、PowerPoint (`.pptx`)、PDF (`.pdf`)** 中的文字与数学公式，将其还原为 AI 网页或软件可原生渲染的 LaTeX 数学公式，并按照“课程主线 -> 核心概念拆解 -> 公式推导 -> 全题型分类 -> 例题精讲 -> 随堂自测”的结构为你系统讲课。

---

## 项目介绍

在学习英文或双语数学课件（如线性代数、微积分、概率论与数理统计等）时，PDF/PPT/Word 中的公式经常在复制或解析后出现乱码、上下标丢失或结构断裂。`math-lecture-tutor` 旨在解决以下痛点：

- **多格式解析**：支持 Word (`.docx`)、PowerPoint (`.pptx`) 和 PDF (`.pdf`) 讲义、幻灯片与习题集。
- **原生公式还原**：将文档中的 OMML 公式、Unicode 近似符号及残缺文本还原为标准的 `$ ... $`（行内公式）与 `$$ ... $$`（块级公式），在主流 AI 网页端与 Markdown 客户端中原样渲染。
- **全题型提取与分类**：自动梳理课件与习题中的所有题目类型，生成“题型 - 典型特征 - 核心公式 - 解题方法”对照表。
- **结构化深度讲课**：用详细清晰的中文讲解知识脉络、拆解核心概念、展示完整推导过程并逐步精讲例题，同时保留英文原题与专有名词。
- **全平台兼容**：采用标准 `SKILL.md` 规范，无平台私有绑定，可直接用于 **ChatGPT、Codex、DeepSeek、Gemini、Grok、Muse、Claude、Workbuddy、GLM API、Kimi API** 等 AI Agent。

---

## 下载与部署方式

### 1. 下载仓库

```bash
git clone https://github.com/<你的用户名>/math-lecture-tutor.git
cd math-lecture-tutor
```

或者直接在 GitHub 页面点击 **Code -> Download ZIP** 下载压缩包并解压。

### 2. 部署到各类 AI Agent

#### 方式 A：支持 Agent Skills 的客户端 / CLI（Gemini、Claude Code、Codex、Workbuddy）
1. 在你的 Agent 技能目录中创建子文件夹 `math-lecture-tutor/`：
   - **Claude Code / Codex**：放入 `~/.claude/skills/math-lecture-tutor/SKILL.md` 或项目根目录 `.codex/skills/math-lecture-tutor/SKILL.md`
   - **Gemini / Workbuddy**：在技能管理界面（Skills UI）直接导入或上传 `SKILL.md`
2. 重启会话或刷新技能列表即可自动触发。

#### 方式 B：AI 网页端（ChatGPT、DeepSeek、Grok、Muse、Kimi 网页版）
1. 打开 `SKILL.md`，复制 `---` 分隔符下方的正文内容（或完整文件内容）。
2. 将其粘贴到 **Custom Instructions（自定义指令）**、**GPTs / Gems / Agent 系统提示词**，或直接作为新对话的第一条指令发送，随后上传你的 Word / PPT / PDF 课件即可。

#### 方式 C：API 调用（GLM API、Kimi API、DeepSeek API、OpenAI API）
将 `SKILL.md` 的内容作为 `system` 角色提示词传入接口，并在 `user` 消息中附带课件内容或文件解析结果：

```python
with open("SKILL.md", "r", encoding="utf-8") as f:
    skill_prompt = f.read()

messages = [
    {"role": "system", "content": skill_prompt},
    {"role": "user", "content": "请解析这份线性代数 PDF 课件，提取所有题型并给我讲课。"}
]
```

#### 可选：本地 Python 解析依赖（供 Codex / Claude Code / 本地脚本使用）
如果 Agent 在本地或沙盒中通过 Python 脚本解析二进制文档，建议预装以下依赖：

```bash
pip install python-docx python-pptx pdfplumber pypdf pypdfium2
```

---

## 使用说明

1. **上传课件**：将 `.docx`、`.pptx` 或 `.pdf` 数学讲义/习题集发送给已加载本 Skill 的 AI Agent。
2. **触发讲课**：输入类似以下任意指令：
   - “帮我提取这份 PPT 里的文字和公式，还原成原生公式，总结所有题型并给我讲这节课。”
   - “用 `math-lecture-tutor` 拆解这篇 PDF 的核心概念、推导过程和全部例题。”
   - “把这份 Word 习题集里的所有题型分类，并保留英文原题和中文详细讲解。”
3. **获得输出**：Agent 将依次输出：
   1. 课程主线与知识框架
   2. 核心概念拆解（中英双语标注）
   3. 核心公式汇总与完整推导过程
   4. 全题型分类矩阵与分题型例题精讲
   5. 3-5 道随堂自我检测题

---

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。[中文](README.md) | [English](README.en.md)
