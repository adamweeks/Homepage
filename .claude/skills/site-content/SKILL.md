---
name: site-content
description: Use this skill when the user wants to edit the CONTENT of the adamweeks.com homepage — the About/hero blurb, the Projects list, the Skills section, the blog call-to-action, or the Connect/social links. Triggers include "update my bio", "add a project to the homepage", "change my skills list", "fix a link in the connect section". This is about copy and markup in index.html, not the blog (use blog-post/edit-post) and not visual styling (use site-style).
---

# Editing homepage content — adamweeks.com

The homepage is a single hand-written file, `index.html`. It is served directly
(`publish = "."`), so edits go live on deploy with no build step. This skill
covers the text and markup; colors/layout live in `style.css` (see the
site-style skill).

## Section map (`index.html`)

| Section | Anchor | What lives there |
|---|---|---|
| Hero / About | `#about` | Name, tagline, short bio, avatar/visual |
| Projects | `#projects` | Project cards; also a GitHub-activity block |
| Skills | `#skills` | The skills/tech list |
| Blog CTA | `#blog` | Call-to-action linking to `/blog/` |
| Connect | `#connect` | Social/contact links (LinkedIn, GitHub, email) |

The nav (`.nav-links`) and footer link to these anchors — if you rename an `id`,
update the matching `href="#..."` in the nav and anywhere else it's referenced.

## Workflow

1. **Read `index.html`** and locate the section by its `id`/anchor above.
2. **Make a targeted edit.** Match the existing markup pattern — e.g. copy an
   existing project card's structure when adding a new one rather than inventing
   new classes (styling keys off the existing class names in `style.css`).
3. **Keep links correct:** internal anchors are `index.html#section` or
   `blog/`; external links should be full `https://` URLs with
   `target="_blank" rel="noopener noreferrer"` to match the existing ones.
4. **No build needed** — the homepage isn't generated. But if you're unsure the
   page still renders, open it locally to eyeball it.
5. **Commit and push** the `index.html` change with a clear message.

## Guardrails

- Content and markup only. If a change needs new colors, spacing, or a new
  visual treatment, that's `style.css` — hand off to the site-style skill.
- Don't touch `posts/`, `build.js`, or the generated `blog/` directory.
- Reuse existing class names so the dark, gradient-accented theme stays intact.
