---
name: blog-post
description: Use this skill whenever the user wants to write, draft, add, or publish a new blog post for the adamweeks.com site. Triggers include phrases like "write a blog post", "add a post", "new blog entry", "draft a post about X", or dropping a topic and asking for it to be turned into a post. This skill knows the markdown + frontmatter format that build.js expects, the posts/ directory workflow, and the site's voice. Do NOT use it for editing the homepage (index.html), styles, or the build script itself.
---

# Creating a blog post for adamweeks.com

The blog is markdown based. Each post is a single `.md` file in `posts/`. A
zero-dependency `build.js` reads it, parses the frontmatter, converts the body
to HTML, and generates `blog/<slug>/index.html` plus the listing on deploy. You
never touch the generated `blog/` directory — it is gitignored and rebuilt by
Netlify.

## Workflow

1. **Confirm the topic and any specifics** (title, angle, key points). If the
   user gave a rough idea, propose a title and a one-line description before
   writing the body.
2. **Pick a slug** — lowercase, hyphenated, derived from the title (e.g.
   `Building a CLI` → `building-a-cli`). This becomes both the filename and the
   URL: `posts/<slug>.md` → `/blog/<slug>/`.
3. **Create `posts/<slug>.md`** with the frontmatter block below followed by the
   markdown body.
4. **Build to verify** with `node build.js` (or `npm run build`). Confirm it
   reports the post was built and that no parser errors appear. Do not commit
   the `blog/` output.
5. **Commit and push** the new `posts/<slug>.md` (and only that file). Netlify
   runs `node build.js` on deploy and publishes it. Commit message like
   `Add blog post: <title>`.

## Frontmatter (required)

Every post starts with this block. Keys are case-sensitive; values may be quoted
or unquoted.

```
---
title: My Post Title
slug: my-post-title       # optional; defaults to a slug of the filename
date: 2026-07-23          # YYYY-MM-DD — drives ordering (newest first) and the displayed date
description: One-line summary shown in the listing card and the meta description.
---
```

- **title** — shown as the `<h1>` and in the browser tab / listing card.
- **date** — must be `YYYY-MM-DD`. Posts are sorted newest-first by this value.
  Use today's date unless the user specifies otherwise.
- **description** — one sentence; appears on the listing card, as the post lede,
  and as the `<meta name="description">`. Keep it under ~160 characters.
- **slug** — optional. Set it explicitly if the title's auto-slug would be
  awkward; otherwise omit it and match the filename to the slug you want.

## Markdown the parser supports

The parser is intentionally minimal (see `build.js`). Stick to these — anything
else renders as literal text:

- **Headings** — `#` through `######` (use `##` for section headings in a post;
  the title comes from frontmatter, so don't repeat it as an `<h1>` in the body).
- **Paragraphs** — blank-line separated.
- **Lists** — unordered (`-`, `*`, `+`) and ordered (`1.`). No nested lists.
- **Links** — `[text](href)`. External `http(s)` links get `target="_blank"`.
- **Images** — `![alt](src)`.
- **Emphasis** — `**bold**`, `_italic_` or `*italic*`, `` `inline code` ``.
- **Fenced code blocks** — ` ```lang ` … ` ``` ` (language optional).
- **Blockquotes** — lines starting with `>`.
- **Horizontal rules** — `---`, `***`, or `___` on their own line.

Reading time is computed automatically from word count (~200 wpm); don't add it
yourself.

## Voice

Match the existing posts (`posts/hello-world.md`,
`posts/building-a-markdown-blog.md`): first person, plain and direct, short
sections with `##` headings, favoring concrete detail over hype. A closing line
that lands the point works well.

## Checklist before pushing

- [ ] File is `posts/<slug>.md` with valid frontmatter (title, date, description).
- [ ] `date` is `YYYY-MM-DD`.
- [ ] Body uses only supported markdown; no duplicated `<h1>`/title.
- [ ] `node build.js` runs clean and reports the new post.
- [ ] Only `posts/<slug>.md` is staged — never the generated `blog/` directory.
