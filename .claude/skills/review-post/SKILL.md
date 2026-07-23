---
name: review-post
description: Use this skill to review or proofread a blog post draft BEFORE it's published on the adamweeks.com site — checking frontmatter validity, description length, markdown that the parser supports, link/image sanity, reading flow, and tone. Triggers include "review this post", "proofread my draft", "is this post ready to publish", "check the post before I push". It reports issues; it does not rewrite unless asked.
---

# Reviewing a blog post before publishing

Run this against a `posts/*.md` file (or a draft the user pasted) to catch
problems before it deploys. Report findings as a checklist; fix only what the
user asks you to fix.

## What to check

### Frontmatter
- `---` fenced block is present and closed, at the very top of the file.
- **title** present and non-empty.
- **date** present and in `YYYY-MM-DD` format (`build.js` sorts and formats on
  this; a bad date sinks the post to the bottom or shows raw).
- **description** present, one sentence, ≈≤160 characters (it's the listing card
  text and the `<meta name="description">`).
- **slug** (if set) is lowercase-hyphenated and matches the intended URL.

### Body markdown (parser supports only these)
- Headings `#`–`######`, paragraphs, unordered/ordered lists, `[links](url)`,
  `![images](src)`, `**bold**`, `_italic_`, `` `inline code` ``, fenced code
  blocks, `>` blockquotes, `---` rules.
- **Flag unsupported syntax** — the big ones are **tables** and **nested lists**,
  which render as literal text. Also flag task-list checkboxes and footnotes.
- No duplicated title as an `<h1>` in the body (the title comes from frontmatter).
- Fenced code blocks are opened and closed; language tags are lowercase.

### Links and images
- Internal links point at real targets; external links use full `https://` URLs.
- Images reference paths that exist (or a real remote URL) and have alt text.

### Flow and tone
- Reads in the site voice: first person, plain, concrete, short `##` sections.
- No obvious typos, doubled words, or broken sentences.
- A closing line that lands the point.

## Output

Give a short pass/fail summary, then a bulleted list of concrete issues with the
line or section each refers to. Offer to fix them — and if the user says yes,
make targeted edits and re-run `node build.js` to confirm it builds clean.
