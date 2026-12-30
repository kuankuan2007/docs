# 解析流水线 (Pipeline)

了解 `SyntaxesGroup` 的工作方式决定了你是否能够开发完美的第三方插件或解析规则。

## 默认架构

解析流水线以组（Group）的数组表示。

`quote` 语法单独成组，是为了让引用块内部内容也能从 `pre-paragraph`（分段处理）开始完整走一遍后续解析流水线；如果把 `quote` 放在 `paragraph` 组内，默认递归解析会从 `paragraph` 开始，从而跳过 `pre-paragraph`。

默认解析流水线如下：

| 语法组 | 包含语法 | 子内容解析起始组 |
| --- | --- | --- |
| `block-1` | 围栏代码块、缩进代码块、LaTeX 块 | （不解析） |
| `block-2` | 表格 | `inline` |
| `post-block-1` | `#` 标题 | `inline` |
| `post-block-2` | Setext 标题、分割线 | `inline` |
| `quote` | 引用块 | （默认） |
| `pre-paragraph` | 分段处理 | （默认） |
| `paragraph` | 任务列表、无序列表、有序列表 | （默认） |
| `post-paragraph` | 段落 | （默认） |
| `inline` | 行内代码、行内 LaTeX、硬换行、粗体/斜体、删除线、上下标、图片、链接、邮箱、Emoji、XML | （默认） |

默认流水线由以下九个阶段顺次构成：

1. **`block-1`**：识别围栏代码块、缩进代码块和 LaTeX 块，并设置 `next: null`。这些块的内容不会继续交给其他匹配器处理，因此代码中的 Markdown 标记会原样保留。缩进代码块的非空行以 4 个空格或 Tab 开始，生成的也是 `code-block` 节点。
2. **`block-2`**：识别表格，并设置 `next: 'inline'`，使单元格中的文字继续经过行内语法解析。
3. **`post-block-1`**：识别 `#` 标题，标题内容交由 `inline` 组解析。
4. **`post-block-2`**：识别 Setext 标题（标题下方使用 `===` 或 `---`）和水平分割线；标题内容交由 `inline` 组解析。
5. **`quote`**：识别引用块。默认递归从后续的 `pre-paragraph` 组开始，使引用内容完整走过剩余流水线。
6. **`pre-paragraph`**：按空行切分文本，为后续的列表和段落处理准备输入。
7. **`paragraph`**：识别任务列表、无序列表和有序列表。
8. **`post-paragraph`**：将未被前面结构匹配的文本作为普通段落处理。
9. **`inline`**：处理行内代码、LaTeX、硬换行、文本样式、图片、链接、邮箱、Emoji 和 XML 标签等语法。

## 数据结构

```typescript
export type SyntaxesGroup = {
  name: string;
  syntaxes: KMarkdownSyntax[];
  // 指定此阶段命中后产生的子内容，交由哪个组开始递归解析
  // undefined: 继续从紧随当前组背后的下一个组继续
  // string: 跳跃到指定组
  // null: 不解析子代
  next?: string | undefined | null | (string | null)[];
};
```

当需要自定义流水线时，你只需要覆写这个大数组。
