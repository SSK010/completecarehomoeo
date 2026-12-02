# Reusable Templates

Copy-and-fill templates for this site. There is **no build step** — duplicate a
template, replace the `{{PLACEHOLDER}}` markers, save, done.

Site palette and fonts are fixed. Do not introduce new colours or fonts; use the
CSS variables already defined in `assets/css/style.css`:

| Token | Value | Use |
|---|---|---|
| `--navy` | `#083d82` | Headings, footer background |
| `--blue` | `#0b56b8` | Primary buttons, links |
| `--mint` | `#57ab94` | Accent, highlights |
| `--accent` | `#fcfcf4` | Page background |
| `--surface` | `#ffffff` | Cards |
| `--contrast` | `#333333` | Body text |
| `--muted` | `#5f6c7b` | Secondary text |
| `--border` | `#e6e8ef` | Borders |

Fonts: **Aquavit** (headings, via `var(--heading)`) and **Inter** (body, via
`var(--body)`) — both already loaded by every page.

---

## 1. New site page — `page-template.html`

1. Copy `templates/page-template.html` to the site **root** (e.g. `services.html`).
   Paths in this template are root-relative (`assets/...`) — do not put it in a
   subfolder.
2. Replace every `{{PLACEHOLDER}}`:

   | Placeholder | What to put there |
   |---|---|
   | `{{PAGE_TITLE}}` | `<title>` — format: `Page Name \| Complete Care Homoeo` |
   | `{{META_DESCRIPTION}}` | 140–160 char search description |
   | `{{OG_TITLE}}` / `{{OG_DESCRIPTION}}` | Social preview text |
   | `{{PAGE_FILE}}` | Filename, e.g. `services.html` (used in canonical + og:url) |
   | `{{PAGE_EYEBROW}}` | Small pill text above the heading (`.highlight`) |
   | `{{PAGE_HEADING}}` | The `<h1>` |
   | `{{PAGE_INTRO}}` | Intro paragraph under the heading |
   | `{{SECTION_HEADING}}` / `{{SECTION_BODY}}` | First content block — add or duplicate `.card` blocks as needed |

3. In the `<nav>`, add `class="nav-link active"` to the link for the current page.
4. Add the new page to `sitemap.xml` and, if it is a main section, to the footer
   Quick Links on every other page.

---

## 2. New blog post — `blog-post-template.html`

1. Copy `templates/blog-post-template.html` into the **`blog/`** folder and name it
   after the slug (e.g. `blog/managing-stress.html`). Paths in this template are
   `../`-prefixed — that is correct for anything inside `blog/`.
2. Replace every `{{PLACEHOLDER}}`:

   | Placeholder | What to put there |
   |---|---|
   | `{{POST_SLUG}}` | Filename without `.html` — must match the saved filename |
   | `{{POST_META_TITLE}}` | `<title>` — format: `Post Title \| Complete Care Homoeo` |
   | `{{POST_DESCRIPTION}}` | 140–160 char search description |
   | `{{POST_BREADCRUMB}}` | Short title shown after "Blog /" |
   | `{{POST_TAG}}` | Category chip, e.g. `Thyroid`, `Allergies`, `Prevention` |
   | `{{POST_ISO_DATE}}` | Machine date, e.g. `2026-11-14` |
   | `{{POST_DISPLAY_DATE}}` | Human date, e.g. `14 November 2026` |
   | `{{POST_READ_TIME}}` | Number only, e.g. `6` |
   | `{{POST_HEADING}}` | The `<h1>` — usually identical to the post title |
   | `{{POST_LEAD}}` | One-sentence summary under the heading |
   | `{{PREV_SLUG}}` / `{{PREV_LABEL}}` | Previous post's slug and link text |
   | `{{NEXT_SLUG}}` / `{{NEXT_LABEL}}` | Next post's slug and link text |

3. Replace the body section with your content. Allowed elements inside
   `.blog-post-body`:
   - `<h2>…</h2>` for sections (do not use `<h1>` — that is the post title)
   - `<p>…</p>` for paragraphs
   - `<ul><li>…</li></ul>` for lists
   - `<div class="blog-note"><p>…</p></div>` for a highlighted callout box
   - `<strong>` / `<em>` inline emphasis
4. Register the post on the listing page `blog.html` — add a new `.blog-card`
   entry inside `.blog-grid`, newest first:

   ```html
   <article class="card blog-card">
     <div class="blog-card-top">
       <span class="blog-tag">CATEGORY</span>
       <time class="blog-date" datetime="YYYY-MM-DD">D Month YYYY</time>
     </div>
     <span class="blog-card-icon">EMOJI</span>
     <h3><a href="blog/your-slug.html">Post Title</a></h3>
     <p>Short excerpt of 1–2 sentences.</p>
     <a class="blog-more" href="blog/your-slug.html" onclick="trackEvent('blog_read');">Read More →</a>
   </article>
   ```

5. Add the post to `sitemap.xml`:
   `https://completecarehomoeo.in/blog/your-slug.html`

---

## Checklist for any new page

- [ ] `{{PLACEHOLDER}}` markers all replaced (search the file for `{{`)
- [ ] Correct `active` class on the current nav item
- [ ] Page added to `sitemap.xml`
- [ ] Links work from the folder depth the page lives in (`assets/...` at root, `../assets/...` inside `blog/`)
- [ ] No new colours or fonts — CSS variables only
- [ ] Medical disclaimer retained in the footer
