# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A single-page personal portfolio site for **Ruzel P. Timbal** (Data & Reporting Analyst).
It is a **static site** — plain HTML, CSS, and vanilla JavaScript with **no build step, no
dependencies, and no framework**. Everything ships as-is to the browser.

- **Live URL:** https://ruzeltimbal.github.io/rtimbalportfolio/
- **Host:** GitHub Pages, served from the `main` branch of `ruzeltimbal/rtimbalportfolio`.
- **Deploy:** pushing to `main` publishes the site. There is nothing to build or bundle.

## Key files

| File | Purpose |
| --- | --- |
| `index.html` | The entire site — HTML, all CSS (in one `<style>` block), and all JS (in one `<script>` block at the bottom). This is where ~all edits happen. |
| `resume-src.html` | Print-oriented HTML source for the résumé (A4 `@page`, its own styles). Used to generate the résumé PDF. |
| `Ruzel-Timbal-Resume.pdf` | The downloadable résumé linked from the site (hero + contact section). |
| `sitemap.xml`, `robots.txt` | SEO. Update `<lastmod>` in `sitemap.xml` on significant content changes. |
| `googlee20d5549bfd0b60c.html` | Google Search Console verification token — do not delete. |
| `favicon-*.png`, `apple-touch-icon.png` | Icons referenced from `<head>` in `index.html`. |
| `og-banner.png` | Social/link-preview image referenced by Open Graph / Twitter meta tags. |
| `photo.png` | Hero avatar. |
| `resume-photo.jpg` | 2×2 in photo used in the résumé header. |

Files ignored by git (local-only, see `.gitignore`): `Screenshot*.png`,
`2604 Ruzel P. Timbal Resume.pdf`, `*.url`, `.memory/`.

## Project memory (`.memory/`) — read first

Per-module documentation lives in `.memory/` (git-ignored, local only).
**Start every task by reading `.memory/INDEX.md`**, then open only the chunks and
sub-indexes relevant to the task — never load all chunks at once. If `.memory/` is
missing (fresh clone, other machine), carry on without it and offer to rebuild it.

After any task that changes structure or behavior (new/removed section, new animation or
script, deploy/SEO change, changed convention — not plain wording tweaks):
- Module exists: update its chunk and its `Last updated:` line; fix the index line if its
  description is no longer accurate.
- New module/flow: create a chunk using the template below and add a line to the right index.
- Module deleted: delete its chunk and remove its index line. Renamed/moved: rename the
  chunk and fix every link to it.
- Chunk past ~300 lines or covering more than one responsibility: split it into a
  subfolder with its own `INDEX.md`. Max nesting depth is 3; if more seems needed, flag it.
- Then check that every link in the affected indexes resolves to an existing file.

Index lines use exactly: `- [Name](relative/path.md) — One sentence. Key files: a, b`.
Chunks use the fields `Purpose / Key files / Entry points / Flow / Dependencies / Gotchas /
Last updated: YYYY-MM-DD — note`. Point to section ids, CSS comment banners, and JS comment
headers, not line numbers (they drift in a single-file site).

## How the page is structured

`index.html` is an app-style layout: a fixed navy **sidebar** (profile + section menu), a
**top bar** (breadcrumb, progress, prev/next), and seven `<section class="screen">`s shown
**one at a time** by a small hash router: home → about → skills → projects → side-project
(Zycron case studies, a picker + tabbed reader) → education → contact (footer inside).
Sidebar links and screens are matched by order. Old hash links (`#case-study`, etc.)
still open the right screen. Without JS every screen stacks and scrolls. Styling uses
CSS custom properties in `:root` (`--navy`, `--accent`, `--radius`, …). **Reuse these
variables** rather than hardcoding hex values. The contact email is assembled at runtime
from split `user`/`domain` vars and must never appear literally in the HTML. All
animations honor `prefers-reduced-motion`, so preserve that when adding motion. Details
for each section and script are in `.memory/`.

## Conventions

- **Everything is inline** in `index.html` (single-file site). Don't split CSS/JS into
  separate files unless the user asks — it would change the deploy shape for no benefit.
- Match the existing style: 2-space indentation, CSS grouped by section with comment
  banners, semantic HTML, accessibility attributes (`aria-hidden`, `alt`, width/height on
  images).
- Content (job history, skills, projects) exists in **two places**: the site
  (`index.html`) and the résumé (`resume-src.html` / the PDF). When updating facts like
  dates, titles, or contact info, check whether both need the change.

## Verifying changes

No test suite. To check work, open `index.html` in a browser (or use a local static
server) and click through every screen via the sidebar, ←/→ keys, and the Back button.
Each screen should fit the user's laptop (1536×~700 viewport at 125% scaling) without
scrolling. Check responsive behavior: width breakpoints at 640/820/1100px plus
height rules (≤720/760/900px). Headless Edge can't render below a 496px width, so test
phone width inside a 390px `<iframe>`.

## Git

- Default branch is `main`; commits to it deploy the live site, so treat `main` as
  production. Confirm content/factual changes with the user before committing.
- Commit messages in this repo are short and descriptive (e.g. "Add data-themed UI
  animations", "Add sitemap.xml and robots.txt for search engines").
