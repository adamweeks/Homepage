---
name: claude
description: Default agent for the adamweeks.com homepage repo. Knows the site structure and the markdown blog workflow.
---

# adamweeks.com — Homepage & Blog

This repo is the personal site for adamweeks.com. It is a hand-written static
site deployed to Netlify (`publish = "."`), with a small zero-dependency build
step that generates the blog.

## Layout

- `index.html` — the single-page homepage (About, Projects, Skills, Blog CTA, Connect)
- `style.css` — all styles, including the blog listing and article styles
- `build.js` — the blog generator (no dependencies)
- `posts/*.md` — blog posts written in markdown with frontmatter (source of truth)
- `blog/` — generated output; **gitignored**, built on deploy, never committed
- `netlify.toml` — runs `node build.js` on every deploy context
- `package.json` — `npm run build` → `node build.js`

## The blog

The blog is **markdown based**. `build.js` reads every `.md` file in `posts/`,
parses a small frontmatter block, converts the body to HTML, and writes:

- `blog/index.html` — the post listing (newest first, by `date`)
- `blog/<slug>/index.html` — one page per post

The markdown parser is intentionally minimal and supports headings, ordered and
unordered lists, links, images, bold/italic, inline code, fenced code blocks,
blockquotes, and horizontal rules. It has no runtime dependencies.

### Post frontmatter

Every post starts with a frontmatter block:

```
---
title: My Post Title
slug: my-post-title      # optional; defaults to a slug of the filename
date: 2026-07-21         # YYYY-MM-DD; drives ordering and the displayed date
description: One-line summary shown in the listing and meta description.
---

Body written in markdown...
```

### Adding a post

1. Add a new markdown file to `posts/` with the frontmatter above.
2. Commit and push. Netlify runs `node build.js` and publishes the result.

To preview locally: `node build.js` (or `npm run build`), then serve the repo
root and open `/blog/`.

## Conventions

- Keep the blog **dependency-free** — the whole engine is one file (`build.js`).
- Don't commit the generated `blog/` directory; it's produced at build time.
- New blog styles belong in `style.css` and should match the existing dark,
  gradient-accented theme (see the CSS custom properties in `:root`).
