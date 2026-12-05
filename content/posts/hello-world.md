---
title: "Hello, World"
date: 2026-12-04
tags: ["meta"]
summary: "The first post on this blog, and how it's built."
---

This blog is a static site built with [Hugo](https://gohugo.io) and the
[Congo](https://github.com/jpanther/congo) theme, styled with Tailwind CSS.

## How it works

1. Posts are Markdown files in `content/posts/`.
2. Pushing to GitHub triggers a new build on Render.
3. updown.io checks that the site is up.

```bash
hugo new content posts/my-next-post.md
```
