---
title: "04. 目录结构与路由取舍"
description: "实测 Zensical 0.1.4 的 docs/ 单层隔离、Rust 级相对 .md 链接重写校验与 zensical.toml 导航树编排。"
---

# 04. 目录结构与路由取舍（`docs/` 隔离 + `zensical.toml` 导航树）

将标准 GFM 母版 `docs/04-directory/` 迁移至 **Zensical (`0.1.4`)** 时，它完整继承了 MkDocs 体系清晰的目录边界，并将路由重写与锚点断链校验下沉到了高速 **Rust 核心**：

1. **极简的 `docs/` 单层物理隔离**：所有 Markdown 正文统一收纳于 `docs/`，仓库根目录仅保留单一 `zensical.toml` 与 `requirements.txt`，工程文件与文档内容互不干扰。
2. **Rust 原生相对 `.md` 链接重写与锚点校验**：内部互链直接保持母版的 `./nested/01-order-and-url.md` 与 `../index.md`——既可在 GitHub 网页端或本地编辑器直接点击跳转，又在 `zensical build --clean`（默认 `use_directory_urls = true`）期间由 Rust 编译器自动重写为干净目录路由并执行断链/锚点检查。
3. **`navigation.indexes` + `navigation.instant` 体验升级**：在 `zensical.toml` 启用 `navigation.indexes` 与 `navigation.sections` 后，`04-directory/index.md` 直接绑定为分组索引页；配合 `navigation.instant` 无刷新加载，点击下方子文档链接时侧边栏滚动位置与主题状态保持丝滑连续。

## 母版嵌套子文档入口（原样保留 `.md` 相对链接）

- [进入子文档 A：排序前缀与 URL 纯净度权衡](./nested/01-order-and-url.md)
- [进入子文档 B：多级子目录与侧边栏同步机制](./nested/02-sidebar-sync.md)
