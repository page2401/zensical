---
title: "00. 概览与版本档案 (Zensical)"
description: "Material for MkDocs 团队新一代 Rust 静态文档引擎 Zensical 0.1.4 + zensical-ui 0.0.44 基准实测子站。"
---

# Zensical (`0.1.4`) 基准实测子站

本子模块由主仓 `page2401.github.io/docs/` 标准 GFM 母版**最小化派生适配**而来，实测 Material for MkDocs（`squidfunk`）原班团队基于 **Rust 核心（PyO3 + MiniJinja）** 全新打造的下一代静态文档生成器 **`zensical@0.1.4` + `zensical-ui@0.0.44`**。

## 从 MkDocs Material (Python) 到 Zensical (Rust) 的代际演进

作为 Material for MkDocs 的官方继任架构，Zensical 在 **100% 延续 `!!!` / `???` / `===` / `hl_lines` 文档语法资产** 的同时，完成了底层工程栈的代际升级：

1. **`zensical.toml` 取代 `mkdocs.yml`（彻底告别不安全 YAML 标签）**：以标准 TOML 1.0 配置替代 YAML；过去在 `mkdocs.yml` 中配置 Mermaid 自定义围栏必须书写 `!!python/name:pymdownx.superfences.fence_code_format`（导致严格安全解析器报错），如今在 `zensical.toml` 中简化为纯字符串 `format = "pymdownx.superfences.fence_code_format"`，并可通过 `[project.theme] font = false` 一键彻底阻断 Google Fonts 外链。
2. **Rust 编译管线与新一代 `site/search.json` 检索架构**：路由发现、Frontmatter 解析、MiniJinja 模板渲染、断链审计与全文索引构建全部下沉至原生 Rust 扩展（`zensical.abi3.so`），全量冷构建仅需 **~400ms**，并直接产出结构更紧凑的 `site/search.json` 索引。
3. **全新 Modern UI（`zensical-ui@0.0.44`）与 `lucide/*` 图标体系**：默认启用 `variant = "modern"` 现代视觉变体与内置 `lucide/*` 矢量图标集，同时保留 `navigation.instant` 无刷新路由切换（`window.document$` 流式订阅）及 `default` / `slate` 双色主题联动。
4. **原生 GFM Alerts 直通兼容（`pymdownx.quotes`）**：启用内置 `pymdownx.quotes.callouts = true` 后，无需改动母版一字即可将 GitHub 风格 `> [!NOTE]` / `> [!IMPORTANT]` / `> [!CAUTION]` 直接编译为 Zensical 提示卡片。

## 精确锁定版本档案（`requirements.txt` + 本地 Vendor）

Python/Rust 混合构建链通过 `.venv` 与 `requirements.txt` 严格 `==` 锁定，前端数学与流程图库 100% 本地化托管于 `docs/javascripts/` 与 `docs/stylesheets/`，零 Google Fonts、零外部 CDN 请求：

| 模块 / 依赖包 | 精确锁定版本 | 在本子站中的职责与接入方式 |
| :--- | :--- | :--- |
| `zensical` | `0.1.4` | Rust 核心静态文档构建器（含原生 MiniJinja 渲染、链接校验与 `search.json` 生成器） |
| `zensical-ui` | `0.0.44` | 新一代 `modern` 主题系统，内置 `lucide/*` 图标集、`navigation.instant` 与深浅色切换 |
| `pymdown-extensions` | `13.1.2` | 提供 `details`、`superfences`、`tabbed`、`arithmatex` 与 `quotes (callouts)` 扩展 |
| `Markdown` | `3.11.4` | Python-Markdown 解析层（负责承接存量 `!!!` / `===` 缩进语法生态） |
| `Pygments` | `2.21.0` | 构建期零客户端 JS 多语言词法高亮引擎 |
| `katex` (vendored) | `0.19.1` | 配合 `arithmatex.generic = true` 与 `document$` 订阅实现同源离线公式排版 |
| `mermaid` (vendored) | `12.3.0` | 配合 `superfences` 自定义 `mermaid` 围栏实现零 CDN 矢量图表与深浅色重绘 |

## 六大标准基准章节导览

| 章节路径 | 测试维度 | 相对母版 `docs/*.md` 与姊妹站 `mkdocs-material` 的实测对照 |
| :--- | :--- | :--- |
| [`01-annotations.md`](./01-annotations.md) | 专属标注与元数据 | 100% 兼容 `!!! note` 与 `??? note` 4 空格缩进；开启 `pymdownx.quotes.callouts = true` 后第 4 节原始 `> [!NOTE]` 三段 GFM Alerts 原生直通渲染 |
| [`02-diagrams.md`](./02-diagrams.md) | 流程图与时序图 | 正文代码块零改动，`zensical.toml` 以安全字符串声明 `mermaid` 围栏，配合 `navigation.instant` 秒级切换重绘 |
| [`03-math.md`](./03-math.md) | 数学公式排版 | 正文公式零改动，由 `pymdownx.arithmatex.generic = true` 保护多行矩阵换行符 `\\` 与字面量 `\$` 并交由本地 KaTeX 渲染 |
| [`04-directory/`](./04-directory/index.md) | 目录结构与路由取舍 | 100% 保留母版相对 `.md` 互链，Rust 内核在构建期高速完成断链检查与目录式 URL 重写 |
| [`05-code-blocks.md`](./05-code-blocks.md) | 高阶代码块与语法高亮 | 完整继承 `title="..."`、`hl_lines="3 7-9"`、`linenums="1"` 与 `=== "Node.js"` 跨代码块联动标签页（`content.tabs.link`） |
