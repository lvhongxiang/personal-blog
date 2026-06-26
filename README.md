# 个人博客

这是一个 Astro 个人博客，适合作为个人主页、文章归档和项目入口。

## 本地运行

```bash
npm install
npm run dev
```

## 写文章

在 `src/content/blog/` 新建 Markdown 文件即可。每篇文章顶部需要包含：

```md
---
title: "文章标题"
description: "文章摘要"
pubDate: "2026-06-26"
tags: ["标签"]
---
```

## 构建

```bash
npm run build
```

构建产物会输出到 `dist/`，Cloudflare Pages 可以直接部署这个目录。
