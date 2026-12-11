---
name: obsidian-knowledge-export
description: >-
  Export knowledge explanations, visual cards, comparisons, diagrams, screenshots and existing notes into editable, AI-readable, self-contained Obsidian Markdown. Use for explicit Obsidian or note export requests, selected passages, end-of-discussion consolidation, or when a substantial learning explanation contains nonportable visual layouts worth archiving. Preserve semantic relations and source facts; use Markdown, inline HTML/CSS, Mermaid and LaTeX as appropriate. Do not activate for casual conversation or duplicate ordinary Markdown. 适用于 Obsidian、知识归档、笔记整理、可复制源码、卡片、分栏、流程图、研究框架及技术架构；普通聊天不触发。
metadata:
  version: "1.0.0"
---

# Obsidian Knowledge Export

## 目标

让用户在连续学习中获得清晰的云端讲解，并能将其中值得保存的内容、语义结构、视觉布局迁移为独立、可编辑、AI 可读取的 UTF-8 `.md` 文件。优先级：事实与语义完整性 > 可移植性与可维护性 > 视觉近似。不是强制把每次回答都变成笔记。

## 1. 选择触发与模式

- 明确要求 Obsidian 源码、整理笔记、转换图片/文件、保存选中内容、调用本技能：执行。明确说不归档、不输出源码时停止导出。
- 自动内联：用户在学习、研究或技术解释中遇到有实际信息价值的复杂卡片、分栏、层级、流程图、架构图，且很可能需要归档时，可在正常讲解中提供对应的可移植源码。普通文本、普通表格、已经可直接复制的 Mermaid/LaTeX 无需重复生成。不要为了触发本技能而制造可视化；不要在每个小知识点后打断用户、追问或插入冗长源码。
- 批量归档：用户要求整理本轮/前面讨论时，从当前可访问的对话、选区、文件中收集内容，合并重复解释、按知识组织而不是机械拼接。保留重要图示、限定条件、例子、引用及纠正后的结论。无法访问早期内容时说明范围，不声称覆盖全部历史。长回答中的多个复杂模块可合并为一次导出，不必多次调用。
- 主动转换：用户给出截图、选区、已有 Markdown、论文或其他来源时，只转换所请求范围。原样转换默认不改写事实或增加研究内容；整理模式可以重组，但不能无说明改变含义。
- 日常聊天、情绪交流、简短问答、普通邮件写作、与知识归档无关的任务：不启动。无法确定是否值得归档时保持正常回答，不主动要求用户决定。

## 2. 工作流程

1. 明确范围：选中片段、当前回答、当前可访问对话、指定文件。优先读取实际来源；不从文件名或旧摘要猜测缺失内容。保持用户指定的语言、术语、标题与详略；若未指定，沿用原文语言，英文术语可保留。
2. 提取事实与关系：列出重要节点、分组、先后、并列、父子、分支/汇合、箭头方向、比较维度、数值和单位、来源、不确定性。颜色或位置承载语义时，用明确的文字标签和结构表达；禁止将相关性改为因果。缺失/不可辨识处标注，不编造。
3. 选择最简单的足够格式：普通文字/列表/表格用 Markdown；复杂卡片/布局用 HTML + 内联 CSS；节点连接用 Mermaid；公式用 LaTeX；图表数据优先使用可读表格或文本数据，必要时附静态图形的可移植替代。可组合，但不重复内容。见下面参考文件。
4. 生成云端解释（如果用户正在学习）和对应的可移植源码。两者应来自同一份语义内容，核对节点与关系一致。源码必须是实际完整的 Obsidian 内容，不是对云端界面做文字摘要，也不是平台专用组件或仅有截图。
5. 交付：短复杂模块提供独立可复制代码块（内容是原始 HTML 或完整 Markdown/Mermaid；提示复制内部源码，不复制外层代码围栏）。若宿主确实支持复制入口，可附可复制按钮，但不能依赖按钮。多个模块或长笔记优先提供一个 `.md` 下载文件（实际生成并验证路径），必要时附短预览；工具不可用时输出完整可复制文本。若整份 MD 含 Mermaid 或其他内层围栏，外层用更长的围栏避免截断。不要在导出文件中把实际 HTML 整体包进代码围栏；不要依赖外部图片、脚本、插件、CSS 文件或联网字体。可选的图片只有用户明确要求时才作为补充，且保留文本替代。
6. 完成前按 [完整性检查](references/quality-check.md) 自查。若无法在 Obsidian 真实渲染，说明未做实机验证；不要承诺像素级一致或假称已测试。只修改用户要求的范围；不写入用户本地 vault、不覆盖原文件，除非用户明确授权且工具支持。

## 3. 按需读取的规范与模板

- 普通 Markdown、数学与来源：[Markdown 兼容性](references/markdown.md)
- 卡片、分栏与复杂布局：[HTML/CSS](references/html-css.md)
- 节点、连线、架构与流程：[Mermaid](references/mermaid.md)
- 所有导出：[完整性检查](references/quality-check.md)
- 双栏对比：[two-column.md](assets/templates/two-column.md)
- 多维评价/卡片：[card-grid.md](assets/templates/card-grid.md)
- 层级树：[hierarchy.md](assets/templates/hierarchy.md)
- 研究框架：[research-framework.md](assets/templates/research-framework.md)
- 技术架构：[technical-architecture.md](assets/templates/technical-architecture.md)

只读取任务相关的模板，不把模板的示例事实或占位符写入用户笔记。HTML 模板仅供静态输出；禁止执行或嵌入脚本。

## 4. 交互范例

- “训练和推理有什么区别？”：若普通表格足够，直接讲解；若有必要使用复杂双栏卡片，提供对应可复制 HTML 源码或整份 MD。
- “继续讲下一部分”：沿用讲解节奏，不重新生成上一部分笔记。
- “把刚才讨论的全部整理成 Obsidian 笔记”：合并当前可访问的内容，生成一份 `.md`，保留关键图示，不重复罗列问答过程。
- “只转换选中的图，其他内容别改”：仅替换对应图示，原文其余内容保持不变，使用静态 HTML/CSS 或 Mermaid。
- “这次不要源码”：正常回答，不导出。

## 5. 兼容边界

目标是视觉与语义等价，而非截图级一致。Obsidian 主题、窗口宽度、编辑/阅读模式、HTML 清理规则和版本可能影响样式。优先建议在阅读视图查看；狭窄窗口允许自然换行。若内联样式失效，提供 Markdown/Mermaid 等可读替代，不要求用户装插件。技能无法保证宿主自动触发、复制按钮或文件工具可用；按实际环境降级。
