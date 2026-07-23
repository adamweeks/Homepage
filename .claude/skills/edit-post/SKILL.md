---
name: edit-post
description: Use this skill whenever the user wants to edit, revise, fix, update, or tweak an EXISTING blog post on the adamweeks.com site — correcting typos, tightening prose, changing the date or description, renaming, or reworking a section. Triggers include "fix the typo in my post", "revise the X post", "update the description on Y", "rename that post". Do NOT use it to write a brand-new post (use blog-post), or to edit the homepage, styles, or build script.
---

# Editing an existing blog post

Posts live as single markdown files in `posts/*.md`. Editing one means changing
the source markdown; `build.js` regenerates the HTML on the next build/deploy.
You never edit the generated `blog/` directory — it is gitignored and rebuilt.

## Workflow

1. **Find the post.** Match on title or slug. List `posts/` and read the target
   file. If the request is ambiguous (multiple posts fit), confirm which one.
2. **Make the edit in `posts/<slug>.md`.** Use targeted edits — don't rewrite
   the whole file for a small change. Keep the existing voice and structure.
3. **Mind the frontmatter:**
   - Changing **title** is fine, but the **slug/URL does not change** unless you
     also rename the file or set/adjust the `slug:` field. If you change the
     slug, the old URL (`/blog/<old-slug>/`) breaks — call that out to the user.
   - **date** stays as the original publish date unless the user wants it moved.
     Don't bump it just because you edited the post.
   - Keep **description** under ~160 characters if you touch it.
4. **Stay within supported markdown** (see `build.js`): headings, paragraphs,
   unordered/ordered lists, links, images, bold/italic, inline code, fenced code
   blocks, blockquotes, horizontal rules. No nested lists or tables.
5. **Rebuild to verify:** `node build.js` (or `npm run build`). Confirm it
   reports the expected number of posts and errors nowhere. Don't stage `blog/`.
6. **Commit and push** only the changed `posts/*.md` file(s), with a message like
   `Edit blog post: <title> — <what changed>`.

## Renaming a post

To change the slug/URL:
- Rename the file with `git mv posts/<old>.md posts/<new>.md`, **or** set an
  explicit `slug:` in the frontmatter.
- Warn the user the old URL will 404 unless a redirect is added (there is no
  redirect layer today — Netlify serves the `blog/` output directly).

## Checklist

- [ ] Edited only `posts/*.md`, not the generated `blog/`.
- [ ] Frontmatter still valid (title, date, description); date unchanged unless asked.
- [ ] Any slug/URL change was flagged to the user.
- [ ] `node build.js` runs clean.
