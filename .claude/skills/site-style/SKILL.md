---
name: site-style
description: Use this skill when the user wants to change the VISUAL STYLING of adamweeks.com — colors, spacing, typography, layout, the gradient accents, hover states, responsive behavior, or the dark theme. Triggers include "make the accent color X", "tweak the spacing", "adjust the mobile layout", "change the card style", "restyle the blog listing". This is about style.css, not page content (use site-content) and not blog post markdown (use blog-post/edit-post).
---

# Editing site styling — adamweeks.com

All visual styling lives in one file, `style.css`, shared by the homepage
(`index.html`) and the generated blog pages. It's served directly, so changes go
live on deploy with no build step (the blog HTML links to the same `style.css`).

## Theme system

The look is a dark, gradient-accented theme driven by CSS custom properties in
`:root` (top of `style.css`). **Change colors here first** so they propagate
everywhere:

```
--bg / --bg-surface / --bg-card   backgrounds (darkest → card)
--border                          subtle hairline borders
--text-primary / --text-secondary / --text-muted   text hierarchy
--accent-1 (#6366f1) / --accent-2 (#8b5cf6)         indigo→violet gradient
--accent-linkedin / --accent-github                 brand link colors
--radius / --radius-sm            corner rounding
--shadow                          card shadow
```

## Section map (`style.css`, top to bottom)

Navigation · Hero (+ radial glow) · Avatar/Visual · Projects Section · GitHub
Activity · Skills Section · Connect Section · Footer · Blog CTA (homepage) ·
Blog listing · Single post · Responsive.

Each is marked with a `/* ── Section ── */` comment — jump to the relevant one.

## Workflow

1. **Read `style.css`.** For a color/spacing/radius change, prefer editing the
   `:root` variable so it stays consistent across the homepage and blog.
2. **For a component tweak**, find its section comment and edit those rules.
   Reuse the existing custom properties (`var(--accent-1)`, `var(--radius)`, …)
   rather than hardcoding new hex values.
3. **Keep both surfaces in mind** — the homepage and the blog share this file.
   A change to shared elements (nav, footer, links, body) affects both. The
   `Blog listing` and `Single post` sections are blog-only.
4. **Check responsive.** The `Responsive` section at the bottom holds the media
   queries; verify your change holds up at narrow widths.
5. **Verify rendering.** No build step for CSS, but if the blog is involved run
   `node build.js` and open `/blog/` locally so the change is seen in context.
6. **Commit and push** the `style.css` change with a clear message.

## Guardrails

- `style.css` only. Copy/markup changes belong in `index.html` (site-content) or
  `posts/*.md` (blog-post/edit-post).
- Preserve the design language: keep the indigo→violet gradient accents, the
  dark surfaces, and the existing radius/shadow scale unless the user explicitly
  wants a redesign.
- Don't hardcode colors that duplicate an existing `:root` variable.
