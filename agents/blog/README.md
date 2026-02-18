# OpenGoat Blog Contributor Guide

This folder documents how to contribute to the blog available at `/agents/blog`.

The blog is markdown-first:
- Each post is a single markdown file in `src/content/blog/`.
- Committing to `main` triggers deployment to Cloudflare Pages (via GitHub Actions workflow in `.github/workflows/cloudflare-pages.yml`).

## Authoring a post

1. Create a file in `src/content/blog/` using kebab-case, for example:

```text
src/content/blog/my-new-post.md
```

2. Add required frontmatter:

```yaml
---
title: My New Post
description: One sentence summary for cards and SEO.
publishedAt: 2026-02-18
author: OpenGoat Team
tags:
  - updates
  - engineering
draft: false
cover: /blog/hero-grid.svg
coverAlt: Optional image alt text
---
```

3. Write content in markdown.

## Supported markdown features

The blog supports:
- GitHub Flavored Markdown (tables, task lists, strikethrough)
- Code fences with syntax highlighting
- Heading anchors (auto-generated)
- Images and links

Image best practices:
- Put reusable/static images in `public/blog/`.
- Reference them as absolute paths, for example:

```md
![Architecture overview](/blog/architecture-v2.png)
```

## Preview locally

```bash
npm install
npm run dev
```

Then open:
- Blog index: `http://localhost:4321/agents/blog/`
- A post: `http://localhost:4321/agents/blog/<slug>/`

## Deployment to Cloudflare Pages

Deploy happens automatically on `main` pushes through GitHub Actions.

Required repository secrets:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

The workflow builds with `npm run build` and publishes the `dist/` folder.

## Quality checklist

Before opening a PR:
- Confirm frontmatter is complete and date is correct.
- Ensure images have meaningful alt text.
- Keep title and description concise for SEO/social previews.
- Run `npm run build` successfully.
