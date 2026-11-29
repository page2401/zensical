---
title: "嵌套子页 B：多级子目录与侧边栏同步机制"
---

# 嵌套子页 B：多级子目录与侧边栏同步机制

在纯 Markdown 母版仓库中，新增子目录文档无需改动外部配置；而在 Zensical 中，通过 `zensical.toml` 的结构化 `nav` 内联映射（或兼容 `literate-nav` / `awesome-nav` 原生 Rust 导航插件），既能为 `nested/` 定义清晰的中文分组标题“嵌套子章节 (nested)”，又能配合面包屑导航（`navigation.path`）与底部翻页器（`navigation.footer`）自动串联上下文。

- [返回上一篇：《嵌套子页 A：排序前缀与 URL 纯净度权衡》](./01-order-and-url.md)
- [返回母版《04. 目录结构与路由取舍》](../index.md)
