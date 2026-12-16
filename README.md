[中文](README.md) · [English](README.en.md)

# Math Lecture Tutor 数学课件讲解助手

Math Lecture Tutor 是一个基于 [SKILL.md](SKILL.md) 的 Agent Skill，用于把 Word（.docx）、PowerPoint（.pptx）和 PDF（.pdf）数学课件整理成可自学的讲义。它适合线性代数、微积分、概率论与数理统计等课程的预习、复习和习题归类。

## 项目介绍

- **课件解析与公式还原**。指导 Agent 提取正文、表格和数学表达式，并将可辨认的公式转成使用 `$...$` 或 `$$...$$` 的 LaTeX 数学排版。实际渲染效果取决于使用的客户端。
- **中文讲解与中英术语对照**。默认使用中文讲解，保留英文原题和关键术语，方便对照英文课件。
- **推导与例题**。梳理知识主线，逐步推导核心公式，按题型整理识别特征、适用公式和解题步骤，并提供 3–5 道自测题。

## 下载与部署

部署的核心是让现有 Agent 读取 `SKILL.md`，并使用该 Agent 提供的文件读取和模型能力。

### 1. 下载技能文件

仓库当前为私有仓库。请使用有访问权限的 GitHub 账号。任选一种方式：

- **下载 ZIP**。在[仓库首页](https://github.com/Polaris929-cloud/math-lecture-tutor)点击 **Code → Download ZIP**，解压后找到根目录的 `SKILL.md`。也可以直接[下载 main 分支 ZIP](https://github.com/Polaris929-cloud/math-lecture-tutor/archive/refs/heads/main.zip)。
- **使用 Git 克隆**。在终端运行下面的命令。若 Git 提示认证，请用有仓库访问权限的账号登录。

```bash
git clone https://github.com/Polaris929-cloud/math-lecture-tutor.git
cd math-lecture-tutor
```

### 2. 选择使用方式

#### A. 安装到支持 Agent Skills 的客户端

在对应的技能目录下新建 `math-lecture-tutor` 文件夹，复制完整的 `SKILL.md` 到其中，保留文件开头的 YAML 元数据。按需要选择项目级或用户级安装。

| 客户端 | 项目级文件路径（相对于学习工作区根目录） | 用户级文件路径 | 使用方式 |
| --- | --- | --- | --- |
| Codex CLI | `.agents/skills/math-lecture-tutor/SKILL.md` | `~/.agents/skills/math-lecture-tutor/SKILL.md` | 用 `/skills` 查看，输入 `$math-lecture-tutor` 调用 |
| Claude Code | `.claude/skills/math-lecture-tutor/SKILL.md` | `~/.claude/skills/math-lecture-tutor/SKILL.md` | 输入 `/math-lecture-tutor` 调用 |
| Gemini CLI | `.gemini/skills/math-lecture-tutor/SKILL.md` | `~/.gemini/skills/math-lecture-tutor/SKILL.md` | 用 `/skills list` 查看，然后在提问中写明使用 `math-lecture-tutor` |

`~` 表示用户主目录，在 Windows 上通常是 `%USERPROFILE%`。例如，在 Windows PowerShell 中从下载或克隆后的仓库目录安装到 Codex CLI 的用户目录：

```powershell
$skillDir = Join-Path $env:USERPROFILE '.agents/skills/math-lecture-tutor'
New-Item -ItemType Directory -Force -Path $skillDir | Out-Null
Copy-Item -LiteralPath 'SKILL.md' -Destination $skillDir
```

安装后，从课件所在的学习工作区启动客户端或打开新会话。使用 Gemini CLI 时，也可在当前会话用 `/skills reload` 刷新。其他支持导入 Agent Skills 的客户端可按其导入界面要求提供技能文件或目录。更新时，将新下载的 `SKILL.md` 复制到原安装位置。

安装路径和调用方式可查阅 [Codex](https://developers.openai.com/api/reference/cli)、[Claude Code](https://code.claude.com/docs/en/skills) 和 [Gemini CLI](https://geminicli.com/docs/cli/skills/) 官方文档。

#### B. 在 AI 网页端使用

1. 打开 [SKILL.md](SKILL.md)，复制第二个分隔符 `---` 之后的正文，也就是从 `# Math Lecture Tutor` 开始的部分。
2. 在 ChatGPT、Claude、Gemini、DeepSeek、Kimi 等网页端开启新对话，将正文粘贴为第一条指令。经常使用时，也可保存到对应平台的项目或自定义助手指令中。
3. 附上课件并发送下方的示例提问。附件格式、大小和页数取决于所选平台及模型。若原格式无法上传，可改用导出的 PDF、页面截图或带页码的文本。

#### C. 集成到 API 或现有 Agent

1. 读取 `SKILL.md` 的正文，将其放入服务商指定的系统指令字段。使用 Chat Completions 格式时，按所选模型的要求使用 `system` 或 `developer` 消息。
2. 在用户输入中提供学习目标和已提取的课件文本，尽量保留页码或幻灯片编号。若服务商和模型接受文件或图片，可按其接口格式传入原文件或相关页面截图。
3. 用一小段课件测试输出，再处理完整材料。使用 OpenAI 时，可参阅 [Chat Completions 接口](https://developers.openai.com/api/reference/resources/chat)和 [PDF 文件输入](https://developers.openai.com/api/docs/guides/file-inputs)。

#### 可选的本地解析依赖

仅当 Agent 需要在本地通过 Python 读取课件时安装相应依赖。按格式选择所需的包即可。以下命令包含 Word、PowerPoint 和 PDF 的常用依赖：

```bash
python -m pip install python-docx python-pptx pdfplumber pypdfium2
```

`python-docx` 读取 Word，`python-pptx` 读取 PowerPoint，`pdfplumber` 提取 PDF 文本，`pypdfium2` 将 PDF 页面渲染为图片以便核对公式。Windows 上也可将 `python` 换为 `py`。依赖应安装在实际执行解析的 Python 环境里。

## 使用说明

1. **提供课件**。上传 `.docx`、`.pptx` 或 `.pdf`，或在本地 Agent 中指定工作区里的文件路径。
2. **指定讲解范围**。重点复习时可以指定页码、幻灯片或章节。第一次使用可先选几页公式和例题较多的内容。
3. **发送学习要求**。例如：

   > 请用 math-lecture-tutor 讲解这份线性代数 PDF 的第 3–12 页。先梳理知识框架，再用 LaTeX 展示公式和推导。按题型总结解法，保留英文原题，逐步讲解代表例题，最后给 3 道自测题。辨认不清的公式请标明页码。

讲义通常依次呈现知识框架、核心概念、公式与推导、题型表与例题、自测题。扫描件或图片型公式优先提供清晰的页面截图，让 Agent 对照原页核查负号、上下标、分数线和矩阵维度。长课件可以按章节分批处理。

## 许可证

[MIT License](LICENSE)。
