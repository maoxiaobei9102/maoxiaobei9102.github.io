+++
date = '2027-01-01T23:25:42+08:00'
draft = false
title = '你好，博客：完整发布流程验证'
categories = ['技术']
tags = ['Hugo', '博客']
+++

这是一篇示例文章，用来走一遍从本地写作到自动上线的完整流程。

<!--more-->

## 流程

1. `hugo new content` 新建文章
2. `hugo server -D` 本地预览（含草稿）
3. 把 `draft` 改成 `false`，提交并推送到 `main`
4. GitHub Actions 自动构建并发布到 GitHub Pages

## 命令速查

```bash
hugo new content post/270101_hello-blog.md
hugo server -D
git add content/post/270101_hello-blog.md
git commit -m "新增《你好，博客》"
git push
```

> 如果不再需要这篇示例，删除本文件后重新提交即可下线。
