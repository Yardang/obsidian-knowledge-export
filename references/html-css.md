# 静态 HTML + CSS 规范

用于具有信息价值的并列卡片、分栏、嵌套模块及复杂信息布局；普通表格、列表足够时不使用。

## 结构

- 以 `div` / `section` 等容器组织，标题、段落、列表用真实文本标签；DOM 顺序与阅读顺序一致，父子关系通过容器和文字标题表达。不要用绝对定位模拟重要关系。箭头用可见文字（例如 ↓）并在有歧义时标注分支/汇合含义。
- HTML 块前后留空行；容器内部避免空行造成 Markdown 解析中断。关闭所有标签。HTML 内不依赖 Markdown 解析，使用 `<strong>`、`<p>` 等。动态文字中的 `&`、`<`、`>` 按需转义。
- 使用静态 HTML 与逐元素 `style`。禁止脚本、事件属性、iframe、外部样式、远程资源、不可见文本或依赖交互的关键知识。不要输出宿主专用 UI 标签。

## 样式

- 用 Obsidian 主题变量并设置中性 fallback：`var(--text-normal,inherit)`、`var(--text-muted,inherit)`、`var(--background-primary,transparent)`、`var(--background-secondary,transparent)`、`var(--background-modifier-border,#8885)`。允许主题继续决定字体、粗体颜色等。避免固定纯黑/纯白。
- 卡片建议 `border:1px solid var(--background-modifier-border,#8885);border-radius:12px;padding:14px;min-width:0;box-sizing:border-box;`；辅助文字可用 `font-size:.9em;color:var(--text-muted,inherit)`。
- 双栏：`display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr));gap:12px;`。窄屏自然降为单栏；不设固定大宽度。长文本可 `overflow-wrap:anywhere`。需要稳定的两列且已知宽度充分时可用 `repeat(2,minmax(0,1fr))`。
- 分隔线：`border-top:1px solid var(--background-modifier-border,#8885);margin:12px 0;`。采用有限层级与留白，不用颜色传递唯一语义。
- 只用内联样式即可实现的内容，不引入额外 CSS 文件。不要假设 `<style>`、SVG 或特殊 HTML 在 Obsidian 一定被允许；若渲染能力未知，优先简单元素及 Mermaid。

## 交付和降级

源代码直接写进 `.md`；阅读视图优先。Obsidian 清理 HTML 的规则、主题或窗口可能导致样式失效。即使 CSS 被移除，文字顺序和语义标题仍应足够理解。实际渲染失败时，用 Markdown 表格/分级列表或 Mermaid 替代；不要以截图替代核心信息。

## 官方参考

- https://help.obsidian.md/ (搜索 HTML content、CSS snippets、Advanced formatting syntax)
