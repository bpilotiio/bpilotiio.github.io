# bpilotiio.github.io

Shane 的个人博客，纯静态站点，基于 [Astro](https://astro.build) 构建，托管在 GitHub Pages：<https://bpilotiio.github.io>

主题以 VibeCoding 为主：代码创作、项目与技术笔记。没有后端、没有数据库。

> 本仓库只存放构建后的静态文件（HTML / CSS / JS），站点源码在本地维护，不在此公开。

## 写一篇文章

文章是 Markdown 文件，文件开头写 frontmatter，正文用 Markdown：

```markdown
---
title: 文章标题
description: 一句话摘要，会出现在列表、搜索和分享卡片里
pubDate: 2026-12-25
tags: [VibeCoding, 技术笔记]
draft: false
---

正文从这里开始，支持 **加粗**、列表、引用、代码块等 Markdown 语法。

## 小标题

小标题会自动进入文章页右侧目录。
```

frontmatter 字段说明：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | 是 | 文章标题 |
| `description` | 是 | 一句话摘要 |
| `pubDate` | 是 | 发布日期，格式 `YYYY-MM-DD` |
| `updatedDate` | 否 | 更新日期，填了会在文章页显示 |
| `tags` | 否 | 主题数组，如 `[VibeCoding, 项目]`，默认空；分类与标签已合并为「主题」一个概念 |
| `draft` | 否 | `true` 为草稿，不出现在列表、RSS、站点地图和搜索中；默认 `false` |

## 站点说明

- 纯静态：首页 / 文章 / 主题 / 关于 / 搜索 / RSS，无后端与数据库。
- 全局字体为霞鹜文楷屏幕版（LXGW WenKai Screen）+ 霞鹜文楷 Medium 粗体（SIL OFL 1.1 开源许可，见 `fonts/OFL.txt`），常用字集子集分片自托管、按需加载；不加载外部 CDN 资源。
- 站内搜索在构建时生成索引（`/search-index.json`），浏览器端过滤。
- 代码高亮使用 Shiki 双主题（浅色 Catppuccin Latte / 暗色 Catppuccin Mocha），跟随站点明暗切换。
- 自定义鼠标指针形状取自开源 [Lucide](https://github.com/lucide-icons/lucide) 的 mouse-pointer-2 图标（ISC 许可，见 `cursors/LICENSE-lucide.txt`），按站点配色重新上色。
<!-- style:start -->
- 视觉为浅色博客（背景 `#eef6f5`、卡片 `rgba(255, 255, 255, 0.58)`、主题色 `#2a9d8f`、圆角 `20px`、三栏布局、花瓣飘落、全屏 Hero），支持明暗切换。
<!-- style:end -->

## 许可

站点代码采用 [MIT License](LICENSE)。文章、图片等内容版权归作者所有，未经许可请勿转载。
