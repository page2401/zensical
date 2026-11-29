---
title: "01. 专属标注与元数据"
description: "测试 Zensical 0.1.4 (Rust) 的 Frontmatter 解析、!!! Admonition、??? Details 以及 pymdownx.quotes 原生 GFM Alerts 直通兼容性。"
---

# 01. 专属标注与元数据（Zensical `!!!` / `???` 与 GFM Alerts 双轨兼容）

不同静态网站生成器对“提示框 / 标注（Callouts / Admonitions）”和页面元数据的语法约定存在显著分歧。本文件由标准 GFM 母版派生适配至 **Zensical (`0.1.4`) + Zensical UI (`0.0.44`)**。

## 1. Frontmatter 元数据机制

Zensical 在 **Rust 侧预解析并合并页面顶部 YAML 元数据** 后再经 JSON 边界传入渲染层，既保持了对自由字段的高容错性，又消除了逐字段跨语言构造对象的开销：

- **当前页标题字段**：`title: "01. 专属标注与元数据"`
- **页面摘要字段**：`description: "..."`
- **演进观察点**：无需像 Astro Starlight 那样声明强类型 Schema；章节顺序与分组层级在根目录 `zensical.toml` 的 `[project] nav = [...]` 数组中集中编排。

## 2. 标准提示语义块（100% 继承 `!!!` + 4 空格缩进语法）

为保障存量 Material for MkDocs 仓库零痛感平滑迁移，Zensical 完整保留了 **`!!! <类型> "可选双引号标题"` + 正文严格缩进 4 个空格** 的经典块结构，并在 `variant = "modern"` 主题下呈现柔和圆角卡片与全新矢量图标：

!!! note
    默认信息提示块：静态站点对比平台的每个子模块均独立维护 `main`（源码）与 `page`（构建产物）双分支，互不污染提交历史。

!!! tip "性能优化建议"
    在 Zensical 与 MkDocs Material 中，自定义标题包裹于英文双引号 `"..."` 内（若写 `!!! tip ""` 则渲染为无标题紧凑提示框），下方段落保持严格的 **4 空格缩进**。

!!! warning "版本边界注意"
    注意区分各派系语法边界——VitePress / VuePress 使用成对的 `::: warning ... :::`，而 MkDocs / Zensical 传统语法依靠 4 空格缩进定界。

!!! danger "不可逆分支覆盖警告"
    自动化流水线在向 `page` 分支推送构建产物时会启用 `force_orphan: true`，切勿在 `page` 分支直接手工修改代码！

## 3. 可折叠详情容器（`pymdownx.details` 的 `???` 语法）

借助 `pymdownx.details` 扩展，只需将感叹号改为三个问号 **`???`**（默认收起，写 `???+` 则默认展开），配合 4 空格缩进即可渲染出可交互折叠卡片：

??? note "点击展开查看折叠容器源码结构"

    ```markdown
    !!! tip "性能优化建议"
        正文内容与嵌套代码块均须相对标题行缩进 4 个空格。
    ```

    除了代码块，折叠容器内同样支持列表、表格与数学公式 $f(x) = x^2 + 1$。

## 4. GitHub 风格引用警报（GFM Alerts）跨框架直通测试

以下三段**保持母版原文一字不改**。与未开启引用扩展的旧式配置不同，Zensical `0.1.4` 内置了 `gh-admonitions` / `callouts` 兼容层（底层驱动 `pymdown-extensions@13.1.2` 的 `pymdownx.quotes.callouts = true`），配合 `zensical.toml` 中配置的 `lucide/badge-alert` 与 `lucide/alert-octagon` 图标，下方三段原生 GFM 警报无需改写为 `!!!` 即可**零改造直通渲染为精美提示卡片**：

> [!NOTE]
> 这是一段标准的 GitHub Flavored Markdown `[!NOTE]` 警报文本，用于检验各生成器对母版语法的零改造直通能力。

> [!IMPORTANT]
> 跨平台迁移 Markdown 文档时，是否原生兼容 `> [!IMPORTANT]` 与 `> [!WARNING]` 直接决定了母版文档的派生改造成本。

> [!CAUTION]
> 若目标生成器未内置 GFM Alert 解析器（如 VuePress v1、Starlight 默认配置、Docsify v4 旧插件），上方标记会退化为普通引用块并原样露出 `[!CAUTION]` 字符串。
