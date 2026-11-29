---
title: "05. 高阶代码块与语法高亮"
description: "实测 Zensical 0.1.4 + zensical-ui 0.0.44 + Pygments 2.21.0 的代码块标题栏、hl_lines 行高亮、diff 着色与 === 联动标签组。"
---

# 05. 高阶代码块与语法高亮（Zensical Modern UI + `pymdownx.highlight`）

技术文档中超过 40% 的篇幅由代码块构成，但标准 CommonMark / GitHub Flavored Markdown **仅定义了围栏语言标识（```` ```ts ````）**，并未定义文件名标题栏、指定行高亮、带语法着色的行级 Diff 以及多语言 Tab 代码组。本文件由标准 GFM 母版派生适配至 **Zensical (`0.1.4`) + Zensical UI (`0.0.44`) + Pygments (`2.21.0`)**。

## 1. 代码块文件名标题栏与基础语法高亮

在 `zensical.toml` 中启用 `pymdownx.highlight`（`anchor_linenums = true`、`line_spans = "__span"`、`pygments_lang_class = true`）与主题特性 `content.code.copy` / `content.code.annotate` 后，可直接在围栏信息串中声明 `title="scripts/resolve-route.ts" hl_lines="3 7-9" linenums="1"`，渲染出 Zensical Modern UI 精致的顶栏文件名、可点击行号锚点、一键复制按钮与焦点行高亮：

```ts title="scripts/resolve-route.ts" hl_lines="3 7-9" linenums="1"
export interface RouteContext {
  basePath: string
  slug: string
  cleanUrls: boolean
}

export function formatDocRoute(ctx: RouteContext): string {
  const prefix = ctx.basePath.endsWith('/') ? ctx.basePath : `${ctx.basePath}/`
  const normalized = ctx.slug.replace(/^\/+|\/+$/g, '')
  if (!normalized || normalized === 'index') return prefix
  return ctx.cleanUrls ? `${prefix}${normalized}/` : `${prefix}${normalized}.html`
}
```

## 2. 关键行聚焦与高亮（`hl_lines="3 7-9"` 空格分隔语法）

与 MkDocs Material 100% 保持语法一致，`pymdownx.highlight` 的 `hl_lines` 属性采用**空格分隔**行号与区间（`hl_lines="3 7-9"`），在构建期直接将第 `3` 行与第 `7–9` 行编译为 `.hll` 静态高亮行，零客户端词法解析开销：

```json title="bench.config.json" hl_lines="3 7-9" linenums="1"
{
  "id": "ssg-benchmark",
  "routeStyle": "clean",
  "strictZeroCdn": true,
  "markdown": {
    "mathEngine": "katex",
    "diagramEngine": "mermaid",
    "lineHighlight": true,
    "codeTransformers": ["diff", "focus"]
  }
}
```

## 3. 代码增删对比着色（Pygments `diff` 词法分析器）

Zensical 当前通过 Pygments `diff` 词法分析器原生支持标准 GitHub 补丁语法，开箱输出清晰的红绿增删背景行（整块使用 `DiffLexer` 时优先保证补丁语义可读性，不额外混叠底层 TypeScript 语法 token）：

```diff title="scripts/mount-subsite.patch"
 export function mountSubsite(baseDir: string, subPath: string): string | null {
-  const cleanRel = decodeURIComponent(subPath).replace(/\.\./g, '')
-  return `${baseDir}/${cleanRel}`
+  const resolvedBase = path.resolve(baseDir)
+  const target = path.resolve(resolvedBase, decodeURIComponent(subPath).replace(/^\/+/, ''))
+  return target.startsWith(`${resolvedBase}${path.sep}`) ? target : null
 }
```

## 4. 多语言运行时命令组（`pymdownx.tabbed` 的 `===` + 4 空格缩进）

开启 `pymdownx.tabbed.alternate_style = true` 与 `content.tabs.link` 特性后，Zensical 完美继承 **`=== "标签名"` + 4 空格缩进** 语法——底层编译为纯 CSS `<input type="radio">` 无障碍标签组，并支持全站同名标签偏好自动联动记忆：

=== "Node.js"

    ```bash title="package.json"
    npm ci && npm run build
    ```

=== "Deno 2"

    ```bash title="deno.json"
    deno task build
    ```

=== "Python"

    ```bash title="requirements.txt"
    pip install -r requirements.txt && sphinx-build -b dirhtml . _build/dirhtml
    ```

=== "Ruby"

    ```bash title="Gemfile"
    bundle install && bundle exec jekyll build
    ```

## 5. 四大底层高亮引擎能力对照小结

| 高亮引擎代表 | 典型采用框架 | 构建期零运行时 JS | 原生行号 / 行高亮 | 保留词法着色的 Diff |
| :--- | :--- | :--- | :--- | :--- |
| **Shiki / Expressive Code** | VitePress、Starlight、Fumadocs、Nextra、Rspress、Nuxt、Quartz | ✅ 纯静态内联样式 | ✅ `{1,3-5}` / `[!code highlight]` | ✅ `// [!code ++]` |
| **Prism.js** | Docusaurus、VuePress、Eleventy (plugin)、Gatsby | ✅ 静态 Token 类名 | ✅ `{1,3-5}` / 魔法注释 | ⚠️ 需配 diff-highlight 插件 |
| **Pygments / Rouge** | Zensical、MkDocs Material、Sphinx、Pelican、Jekyll | ✅ Rust+Python / Ruby 编译直出 | ✅ `hl_lines` / `emphasize-lines` | ⚠️ 仅标准 `diff` 块红绿 |
| **Chroma / Giallo / hljs** | Hugo (Go Chroma)、Zola (Rust Giallo)、mdBook (hljs) | ✅ (mdBook 为客户端 hljs) | ✅ Hugo/Zola 原生 `hl_lines` | ⚠️ 仅标准 `diff` 块红绿 |
