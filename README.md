# Obsidian Knowledge Export

**An Agent Skill for preserving AI-generated knowledge as editable, structured, self-contained Obsidian Markdown.**

`v1.0.0` · Agent Skills · Obsidian · Markdown · HTML/CSS · Mermaid · LaTeX

[English](#english) · [简体中文](#简体中文)

## English

### 1. Overview

AI assistants can present explanations as beautiful cards, side-by-side comparisons, flowcharts and hierarchical diagrams. However, copying the visible answer into a Markdown editor often preserves only the words, not the layout or the relationships between ideas. Screenshots preserve appearance but make subsequent editing, searching and AI-assisted reuse more difficult.

`obsidian-knowledge-export` is designed to bridge this gap. It is a reusable **Agent Skill**, not an Obsidian plugin or a standalone converter. It instructs a compatible AI assistant to produce portable knowledge artifacts without disrupting the learning conversation.

The goal is to preserve three layers of knowledge:

- **Content:** facts, concepts, examples, quantitative results, qualifications and sources.
- **Structure:** grouping, hierarchy, parallelism, order, branching, convergence and comparisons.
- **Presentation:** visual arrangements that help readers understand those relationships.

```mermaid
flowchart TD
    A[AI explanations, diagrams, screenshots or notes] --> B[Extract content and semantic relationships]
    B --> C[Markdown: text and tables]
    B --> D[HTML and inline CSS: visual cards]
    B --> E[Mermaid: diagrams and connections]
    B --> F[LaTeX: mathematical formulas]
    C --> G[Self-contained Obsidian Markdown]
    D --> G
    E --> G
    F --> G
```

The output is designed to remain human-readable, AI-readable, editable and portable. The priority is **semantic fidelity > portability and maintainability > visual resemblance**. The Skill does not promise pixel-perfect replication of an AI interface or exact rendering in every Markdown client.

### 2. Architecture: Progressive Disclosure

An Agent Skill is a directory containing instructions and, optionally, supporting resources. The [Agent Skills specification](https://agentskills.io/specification) describes **progressive disclosure**: an assistant discovers a skill through compact metadata, loads its core instructions when relevant, and consults additional resources as needed.

This is the central design principle of this project. Instead of placing every formatting requirement in permanent AI preferences, we separate a lightweight trigger from detailed implementation rules.

```mermaid
flowchart TD
    A[Level 1: Metadata] -->|Relevant task identified| B[Level 2: SKILL.md instructions]
    B -->|Select resources for this task| C[Level 3: Resources]
    C --> D[Markdown and math]
    C --> E[HTML and CSS]
    C --> F[Mermaid and templates]
    C --> G[Quality checks]
```

| Level | Contents | When needed |
| --- | --- | --- |
| 1 — Metadata | `name` and `description` in YAML frontmatter | Skill discovery and relevance matching |
| 2 — Instructions | `SKILL.md` body: triggers, modes, workflow and boundaries | When the skill is activated |
| 3 — Resources | `references/` and `assets/templates/` | Selectively, for the particular output |

For example, a straightforward explanation of an API needs no special export. A comparison of model training and inference may need the two-column template if cards are useful. A Transformer architecture diagram may require Mermaid guidance instead. There is no reason to read every template for every task.

This design reduces unnecessary instructions in the active context and makes the skill easier to maintain. Exact discovery and loading behavior depends on the host; a manually uploaded prompt does not automatically implement progressive disclosure.

#### Repository structure

```text
obsidian-knowledge-export/
├── README.md                         # Human-facing guide (this file)
├── SKILL.md                          # Machine-facing instructions
├── references/
│   ├── markdown.md                   # Markdown, math and sources
│   ├── html-css.md                   # Portable visual layouts
│   ├── mermaid.md                    # Diagrams and relationships
│   └── quality-check.md              # Export validation
└── assets/
    └── templates/
        ├── two-column.md             # Side-by-side comparisons
        ├── card-grid.md              # Multidimensional knowledge cards
        ├── hierarchy.md              # Hierarchical diagrams
        ├── research-framework.md     # Research frameworks
        └── technical-architecture.md # Technical architecture diagrams
```

Start with [SKILL.md](SKILL.md) for the actual behavior. The four reference files contain implementation guidance, while the five templates provide reusable examples. This README is for human readers and is not a replacement for `SKILL.md`. No executable scripts or external style dependencies are required by the skill itself.

### 3. Usage: Three complementary modes

The main design challenge is to make exporting convenient without turning a learning conversation into repeated formatting requests. The skill therefore supports three modes.

```mermaid
flowchart TD
    A[Learning or knowledge work] --> B{What does the user need?}
    B -->|Ordinary conversation| C[Answer normally]
    B -->|Useful nonportable visual| D[Automatic inline mode]
    B -->|Consolidate a discussion| E[Batch export mode]
    B -->|Explicit conversion| F[Direct invocation mode]
    D --> G[Copyable source or Markdown file]
    E --> G
    F --> G
```

#### Mode 1 — Automatic inline export

Continue learning naturally. For substantial visual material worth keeping, the assistant may provide corresponding portable source in the same response, without a separate request. Ordinary text, tables and already-copyable Mermaid or math need no duplicate export.

Example prompt:

> Explain the relationship between an AI Agent, an Agent Framework and an Agent Harness.

Expected behavior: explain the concepts first. If a meaningful visual layout is used, provide source that preserves the same content and relationships. Do not manufacture a diagram just to trigger the skill. For a long answer, multiple visual modules can be consolidated into a single export.

Automatic selection depends on the host and is not guaranteed. If the assistant does not provide source, ask for it in natural language.

#### Mode 2 — Batch export

Keep exploring a topic across multiple turns. At the end, request a consolidated note rather than repeatedly interrupting the conversation.

> Turn our discussion into one Obsidian note. Preserve important diagrams, conceptual relationships, technical details, examples, and qualifications.

Expected behavior: organize the accessible conversation into a coherent `.md` file, merge redundant explanations, preserve corrections and important visual structures, and disclose any unavailable earlier context. The result should be a knowledge document, not a mechanical transcript.

#### Mode 3 — Direct invocation

Use this for a selected passage, screenshot, existing note, research framework or explicit conversion task. Select `obsidian-knowledge-export` using the host's skill picker (or `@` where supported), then request the conversion:

> Convert this selected section into Obsidian-compatible source. Preserve the original card layout and all substantive information. Do not change unrelated text.

Where explicit skill selection is unavailable, a natural-language request and the skill files can serve as a fallback. Typing an `@` name alone does not install a skill or guarantee activation.

### 4. Output formats and how to use them

| Content type | Preferred format | Why |
| --- | --- | --- |
| Explanations, definitions, lists and comparisons | Standard Markdown | Easy to edit, search and share |
| Card grids and side-by-side visual layouts | HTML with inline CSS | Retains layout within the same `.md` file |
| Flowcharts, hierarchies and technical architectures | Mermaid | Nodes and connections remain explicit in text |
| Mathematical expressions | LaTeX math syntax | Formulas remain editable |
| Charts and interactive visualizations | Data tables plus portable static alternatives when useful | Preserves underlying values and meaning without claiming to reproduce interactions |

For a small visual, copy the provided **source** rather than selecting the rendered card. If source is shown inside an outer code fence, copy the contents, not the enclosing fence; retain any inner Mermaid fences. For a longer note, save the generated `.md` file directly in the vault. View the result in Obsidian's Reading view; Source mode is useful for editing the HTML. A narrow window may cause cards to wrap, and themes can change spacing and typography.

Obsidian and GitHub are different Markdown renderers. In particular, GitHub does not reproduce arbitrary Obsidian theme variables or inline styling. This README uses standard Markdown and Mermaid instead of custom styled cards for GitHub compatibility. The exported notes themselves may still use inline CSS for Obsidian.

### 5. Installation: ChatGPT and other environments

#### ChatGPT with Skills support

1. Obtain the complete `obsidian-knowledge-export` folder, either from the repository or from a supplied ZIP package. Keep its directory structure intact.
2. In ChatGPT, open **Plugins → Plugin Directory → Skills**.
3. Choose **Add → Upload from your computer** and follow the upload instructions. Use the packaged ZIP if the uploader accepts it; otherwise follow the file format requested by the interface, or use the skill editor with the supporting files.
4. Review the uploaded contents and complete any required review or installation steps. Confirm that `obsidian-knowledge-export` appears among installed skills.
5. Open a new conversation. Select the installed skill if a picker is available, or ask for an Obsidian export and test whether it is selected automatically.

At the time of writing (December 2026), OpenAI's [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) documentation describes availability for eligible Business, Enterprise, Healthcare and Edu users, subject to workspace permissions and product availability. Exact interfaces, upload formats and invocation methods can vary by product and account. Check the linked documentation for changes. This repository does not establish that a particular account has access.

#### If native Skills are unavailable

| Environment | Alternative |
| --- | --- |
| Ordinary ChatGPT conversation | Attach `SKILL.md` and relevant references/templates; ask the assistant to follow them for the current task. |
| ChatGPT Project | Add the skill files to project sources and describe their intended scope in project instructions. |
| Codex or another Agent Skills-compatible host | Follow that host's installation and discovery instructions. |
| Obsidian | Store the folder as documentation and a reusable AI workflow asset. Obsidian alone does not execute the skill. |

Manual attachment is not the same as native installation: automatic selection, file discovery and progressive loading may not be available. Make supporting resources accessible rather than assuming relative links inside an uploaded file resolve automatically.

### 6. Optional: combine with a lightweight long-term preference

A skill defines **how to do a task**. A preference defines **when that task is useful to you**. Keeping them separate avoids turning every specialized workflow into a long permanent instruction.

Suggested preference:

> I use Obsidian as my long-term knowledge base. For substantial explanations worth archiving, especially those with complex visual structures, provide portable Obsidian source when appropriate. Use the Obsidian knowledge export skill if available. Do not duplicate ordinary Markdown or interrupt the learning conversation. Ordinary conversation does not require export.

This preference is optional; it is not required to install or explicitly invoke the skill. It does not guarantee automatic activation.

### 7. Validation checklist

Run these checks after installation. The unchecked items are tests to perform, not claims of successful integration testing.

- [ ] **Ordinary explanation:** “What is an API?” — answer normally, without unnecessary source duplication.
- [ ] **Complex knowledge structure:** “Compare Training and Inference using two-column cards, including inputs, processes and outputs.” — provide a visual comparison plus portable source or a `.md` file.
- [ ] **Batch export:** “Organize our discussion into an Obsidian note.” — produce one coherent note containing the important relationships and qualifications.
- [ ] **Out of scope:** “Polish this casual chat message.” — do the writing task without forcing an export.
- [ ] **Local rendering:** copy the exported source or save the `.md` file in Obsidian; verify content, card arrangement, Mermaid diagrams and math in Reading view. Reopen the source and confirm all important information is still present as text.

See [quality-check.md](references/quality-check.md) for the skill's detailed content and format checks. The project does not claim live verification across every host, Obsidian version or theme.

### 8. Maintaining and sharing the skill

Keep the folder under version control as a reusable workflow asset. Change `SKILL.md` when behavior or triggers change, update the relevant reference or template for formatting improvements, and rerun the validation checklist. Review files for private information before publishing. The current skill package does not declare a license; choose an appropriate license before offering others explicit reuse rights.

A possible personal workflow library:

```text
AI Skills/
├── obsidian-knowledge-export/
├── paper-reading/          # Future skill
├── research-matching/      # Future skill
└── technical-learning/     # Future skill
```

The broader principle is to let AI explain naturally, keep reusable capabilities modular, and preserve the resulting knowledge in a format that remains useful beyond the original chat.

### References

- [Agent Skills — Specification](https://agentskills.io/specification)
- [OpenAI — Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- [Obsidian — Basic formatting syntax](https://help.obsidian.md/syntax)
- [GitHub — Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

---

## 简体中文

### 1. 项目简介

AI 经常使用卡片、双栏对比、流程图和层级图帮助用户理解知识，但直接复制云端回答到 Markdown 编辑器时，往往只能保留文字，无法完整保留视觉布局与知识关系。截图虽然保留外观，却不利于编辑、检索和 AI 的再次理解。

`obsidian-knowledge-export`（Obsidian 知识归档）是一个可复用的 **Agent Skill**，不是 Obsidian 插件，也不是独立转换程序。它让兼容的 AI 助手在不中断学习对话的情况下，输出可迁移的知识笔记。

它希望同时保留知识的三个层面：

- **内容（Content）：**事实、概念、例子、数据、限定条件和来源。
- **结构（Structure）：**分组、层级、并列、顺序、分支、汇合及对比关系。
- **呈现（Presentation）：**能够帮助理解上述关系的视觉布局。

```mermaid
flowchart TD
    A[AI 讲解、图示、截图或已有笔记] --> B[提取内容与语义关系]
    B --> C[Markdown：文字和表格]
    B --> D[HTML 和内联 CSS：卡片布局]
    B --> E[Mermaid：节点与连线]
    B --> F[LaTeX：数学公式]
    C --> G[独立的 Obsidian Markdown 文件]
    D --> G
    E --> G
    F --> G
```

最终输出追求人类可读、AI 可读、可编辑和可移植。优先级为：**事实与语义完整性 > 可移植性与可维护性 > 视觉近似**。本 Skill 不承诺像素级还原云端界面，也不保证每种 Markdown 渲染器都具有相同效果。

### 2. 核心设计：渐进式披露（Progressive Disclosure）

Agent Skill 是一个包含指令和可选支持资源的文件夹。[Agent Skills 开放规范](https://agentskills.io/specification) 提出渐进式披露机制：助手先通过简短的元数据发现技能，在任务相关时加载核心指令，再按需读取参考资料。

这是本项目最重要的设计原则。与其将所有格式细节写入 AI 的长期偏好，不如把轻量的触发条件和具体实现规范分开。

```mermaid
flowchart TD
    A[Level 1：Metadata 元数据] -->|判断任务相关| B[Level 2：SKILL.md 核心指令]
    B -->|按当前任务选择| C[Level 3：Resources 资源]
    C --> D[Markdown 与数学规范]
    C --> E[HTML 和 CSS 规范]
    C --> F[Mermaid 与布局模板]
    C --> G[完整性检查]
```

| 层级 | 内容 | 何时需要 |
| --- | --- | --- |
| Level 1 — Metadata | YAML 文件头的 `name` 和 `description` | 发现技能、判断任务是否匹配 |
| Level 2 — Instructions | `SKILL.md` 正文：触发规则、模式、流程和边界 | 技能被激活时 |
| Level 3 — Resources | `references/` 与 `assets/templates/` | 根据当前输出类型按需读取 |

例如，解释 API 的基本概念通常不需要专门导出；对比模型训练和推理时，如果双栏卡片有意义，可以读取相应模板；讲解 Transformer 架构时，则可能需要 Mermaid 规范。没有必要每次都读取全部模板。

这种设计减少活跃上下文中的不必要指令，也让后续维护更加模块化。实际发现及加载方式取决于宿主平台；仅上传一份提示词，并不意味着平台自动实现了渐进式披露。

#### 文件结构

```text
obsidian-knowledge-export/
├── README.md                         # 面向使用者的说明（本文件）
├── SKILL.md                          # 面向 AI 的核心指令
├── references/
│   ├── markdown.md                   # Markdown、公式及来源规范
│   ├── html-css.md                   # 可移植的视觉布局规范
│   ├── mermaid.md                    # 图示及关系规范
│   └── quality-check.md              # 导出质量检查
└── assets/
    └── templates/
        ├── two-column.md             # 双栏对比卡片
        ├── card-grid.md              # 多维度知识卡片
        ├── hierarchy.md              # 层级结构图
        ├── research-framework.md     # 研究框架图
        └── technical-architecture.md # 技术架构图
```

实际执行规则请阅读 [SKILL.md](SKILL.md)。四个参考文件用于存放实现细节，五个模板提供可复用示例。本 README 面向人类读者，不替代 `SKILL.md`。Skill 本身无需可执行脚本或外部样式依赖。

### 3. 如何调用：三种互补模式

本 Skill 的主要设计挑战，是在提供便捷归档功能的同时，不让学习对话变成连续的格式转换请求。因此设计了三种模式。

```mermaid
flowchart TD
    A[学习或知识工作] --> B{当前需求是什么}
    B -->|普通对话| C[正常回答]
    B -->|值得归档的复杂可视化| D[自动内联模式]
    B -->|统一整理一段讨论| E[批量归档模式]
    B -->|明确的转换需求| F[主动调用模式]
    D --> G[可复制源码或 Markdown 文件]
    E --> G
    F --> G
```

#### 模式一：自动内联（Automatic Inline Export）

按照正常节奏学习。当解释中出现值得保存的复杂可视化内容时，AI 可以在同一次回答中提供对应的可移植源码，无需额外发送消息。普通文字、表格和已经可以直接复制的 Mermaid、数学公式不必重复导出。

示例：

> 给我讲一下 AI Agent、Agent Framework 和 Agent Harness 之间的关系。

预期行为：先讲解知识本身。如果采用具有实际信息价值的视觉布局，再提供保留相同内容与关系的源码。不应为了触发 Skill 而强行制造图示；较长回答中的多个模块可以合并为一次导出。

自动触发受宿主平台影响，并不保证每次成功。未自动提供源码时，可以直接用自然语言提出要求。

#### 模式二：批量归档（Batch Export）

围绕某一主题连续讨论，不必在每个知识点处停下来整理。学习结束后再统一请求：

> 把我们刚才讨论的知识整理成一份 Obsidian 笔记，保留重要图示、概念关系、技术细节、例子和限定条件。

预期行为：把当前可访问的对话组织成一份连贯的 `.md` 文件，合并重复解释，保留修正后的结论和重要图示。如果无法访问部分早期内容，应说明范围。输出是知识笔记，而不是机械拼接问答记录。

#### 模式三：主动调用（Direct Invocation）

适合指定选区、截图、已有笔记、研究框架和明确的格式转换任务。通过宿主的技能选择器（或在支持时通过 `@`）选中 `obsidian-knowledge-export`，再输入：

> 将我选中的这部分内容转换为 Obsidian 兼容源码，保留原有卡片布局和全部实质信息，不要修改无关文字。

如果没有明确的技能选择入口，可以上传 Skill 文件并用自然语言说明需求。单独键入 `@` 名称并不等于安装成功，也不能保证触发。

### 4. 输出格式与使用方法

| 内容类型 | 优先格式 | 原因 |
| --- | --- | --- |
| 普通知识讲解、定义、列表、对比 | 标准 Markdown | 简洁、易编辑、易检索 |
| 卡片网格、双栏及复杂布局 | HTML + 内联 CSS | 在同一个 MD 文件中保存布局 |
| 流程图、层级图、技术架构 | Mermaid | 节点与连接关系保存在文本源码中 |
| 数学表达式 | LaTeX 数学语法 | 公式可编辑 |
| 数据图表及交互可视化 | 数据表格，必要时附可移植静态替代 | 保留数据与含义，不假称还原交互功能 |

对于短小的可视化模块，应复制提供的**源码**，而不是直接选择已渲染的卡片。如果源码位于外层代码围栏内，应复制围栏内部的内容，并保留内部真正用于 Mermaid 等格式的围栏。较长笔记则直接将生成的 `.md` 文件放进 Obsidian 笔记库。

建议在阅读视图（Reading view）查看效果，必要时切换源码模式（Source mode）编辑 HTML。窄屏可能使卡片换行，主题可能影响字体、间距和颜色。

GitHub 和 Obsidian 是不同的 Markdown 渲染环境。GitHub 不会完整还原 Obsidian 主题变量与任意内联样式。因此本 README 使用标准 Markdown 和 Mermaid 以便在 GitHub 上阅读；实际导出的 Obsidian 笔记仍可使用内联 CSS。

### 5. 安装方法：ChatGPT 与其他环境

#### 支持 Skills 的 ChatGPT

1. 从仓库或提供的 ZIP 安装包获取完整的 `obsidian-knowledge-export` 文件夹，保持目录结构不变。
2. 在 ChatGPT 中打开 **Plugins（插件）→ Plugin Directory（插件目录）→ Skills（技能）**。
3. 选择 **Add（添加）→ Upload from your computer（从电脑上传）**，按照界面要求上传。如果支持 ZIP，可使用打包文件；否则按上传器要求提供文件，或使用技能编辑器并加入配套资源。
4. 检查上传内容，完成所需的审核及安装操作，确认已安装列表中出现 `obsidian-knowledge-export`。
5. 新建对话，如果有技能选择器则选中该技能；也可直接提出 Obsidian 导出需求并测试是否自动触发。

截至本文编写时（2026 年 12 月），OpenAI [Skills in ChatGPT 官方文档](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) 说明该功能面向符合条件的 Business、Enterprise、Healthcare 和 Edu 用户，并受工作空间权限与产品可用性限制。具体入口、上传格式及调用方法可能因账户和产品而异，请以最新官方文档和实际界面为准。本项目不保证某个账户具备 Skills 功能。

#### 暂不支持原生 Skills 时

| 使用环境 | 替代方法 |
| --- | --- |
| 普通 ChatGPT 对话 | 上传 `SKILL.md` 和相关参考文件、模板，要求在本次任务中遵循规范。 |
| ChatGPT Project（项目） | 将 Skill 文件加入项目资料，在项目指令中说明适用范围。 |
| Codex 或其他兼容 Agent Skills 的工具 | 按对应工具的安装与发现规范导入。 |
| Obsidian | 保存完整文件夹，作为工作流文档和可复用的 AI 资产。Obsidian 本身不会执行 Skill。 |

手动上传文件不等于原生安装：自动选择、文件发现及渐进式加载可能无法实现。应确保相关资源实际可访问，而不是假设上传文件中的相对路径一定能被解析。

### 6. 可选：配合轻量长期偏好

长期偏好负责定义**什么时候值得做一件事**，Skill 负责定义**具体怎么做**。将两者分离，可以避免把大量专项操作细节写入永久指令。

推荐的长期偏好：

> 我使用 Obsidian 作为长期知识库。对于值得归档的知识讲解，尤其是包含复杂可视化结构的内容，希望适时提供可直接复制到 Obsidian 的源码。如果可用，可以使用 Obsidian 知识归档 Skill。普通 Markdown 不必重复输出源码，不要因此打断学习对话；普通对话无需执行导出规范。

该偏好是可选的，不是安装或主动调用 Skill 的必要条件，也不能保证自动触发。

### 7. 安装后的测试清单

建议安装后执行以下测试。未勾选的条目代表待验证事项，不代表已经通过实际集成测试。

- [ ] **普通知识讲解：**“什么是 API？”——正常讲解，不强制附加重复源码。
- [ ] **复杂知识结构：**“用双栏卡片对比 Training 和 Inference，保留输入、过程与输出。”——展示视觉对比，并提供可移植源码或 MD 文件。
- [ ] **批量归档：**“把刚才的讨论整理成 Obsidian 笔记。”——生成一份连贯笔记，保留关键关系及限定条件。
- [ ] **非适用场景：**“帮我润色一句日常聊天消息。”——正常完成写作任务，不强行归档。
- [ ] **本地渲染：**将源码或 `.md` 文件放入 Obsidian，检查阅读视图中的文字、卡片布局、Mermaid 和数学公式，再打开源码确认重要信息仍以文本形式存在。

详细检查规则见 [quality-check.md](references/quality-check.md)。本项目不宣称已经在所有宿主、Obsidian 版本和主题中进行实机验证。

### 8. 维护与分享

建议将完整文件夹纳入版本管理。行为或触发条件变化时更新 `SKILL.md`；格式改进时更新对应的参考文件或模板；修改后重新执行测试清单。公开之前检查是否包含个人信息。当前 Skill 包未声明许可证；若希望明确授予他人使用和修改权限，请在发布前选择合适的许可证。

未来可以逐步建立自己的 AI 工作流资产库：

```text
AI Skills/
├── obsidian-knowledge-export/
├── paper-reading/          # 未来：论文阅读
├── research-matching/      # 未来：研究匹配
└── technical-learning/     # 未来：技术学习
```

更广泛的目标是：让 AI 保持自然的讲解方式，让可复用能力保持模块化，并让共同产生的知识脱离原始对话后依旧可读、可编辑、可迁移。

### 参考资料

- [Agent Skills — 开放规范](https://agentskills.io/specification)
- [OpenAI — ChatGPT 中的技能](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- [Obsidian — 基础格式语法](https://help.obsidian.md/syntax)
- [GitHub — 创建关系图](https://docs.github.com/zh/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
