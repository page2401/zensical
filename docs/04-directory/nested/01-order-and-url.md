---
title: "嵌套子页 A：排序前缀与 URL 纯净度权衡"
---

# 嵌套子页 A：排序前缀与 URL 纯净度权衡

在母版目录 `docs/04-directory/nested/` 中，文件名采用 `01-order-and-url.md` 以确保在 Git 与 IDE 资源管理器中按阅读顺序排列。在 Zensical 中，导航栏展示顺序由 `zensical.toml` 的 `nav` 数组精确指定；保留 `01-` 文件名前缀可兼顾源码树可读性，同时由 `use_directory_urls = true` 编译为干净目录路由 `/04-directory/nested/01-order-and-url/`。

- [返回母版《04. 目录结构与路由取舍》](../index.md)
- [下一篇：《嵌套子页 B：多级子目录与侧边栏同步机制》](./02-sidebar-sync.md)
