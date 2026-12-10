---
title: Markdown 写作速查
date: 2026-12-10 11:00:00
tags:
  - Markdown
  - 写作
categories:
  - 工具
description: 常用的 Markdown 语法速查，写文章时随时回来翻。
---

写博客只需要专注内容，排版交给 Markdown。这里整理最常用的语法。

## 标题

```markdown
# 一级标题
## 二级标题
### 三级标题
```

## 强调与列表

- **加粗** 用两个星号
- *斜体* 用一个星号
- `行内代码` 用反引号

1. 有序列表
2. 直接写数字加点

## 代码块

````markdown
```javascript
const greeting = 'Hello, Hexo!';
console.log(greeting);
```
````

## 引用与链接

> 这是一段引用文字。

[Hexo 官方文档](https://hexo.io/zh-cn/docs/) 和 [Butterfly 文档](https://butterfly.js.org/) 值得收藏。

## 图片

```markdown
![图片描述](/img/example.jpg)
```

把图片放进 `source/img/` 目录，就可以用 `/img/xxx.jpg` 引用。
