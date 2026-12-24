# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start        # build + dev server with live reload (eleventy --serve)
npm run build    # one-off production build → outputs to _site/
npm run release -- --skip.tag  # bump version, update CHANGELOG.md, and commit (commit-and-tag-version)
```

Releases always use `--skip.tag`: the signed `vX.Y.Z` tag is made by hand on `main` after the release PR is
merged, then `main` is merged back into `develop` so the next release can find the tag. The first release also
needs `--first-release`, which keeps the version already in `package.json`.
`CHANGELOG.md` is generated, so don't edit it by hand; it is listed in `.prettierignore`.

There are no tests configured. There is no standalone lint command, but commits are gated by Husky hooks:

- `pre-commit` runs `lint-staged`, which runs `prettier --write` on staged `*.{js,css,md}` files and
  `prettier --write --parser html` on staged `*.njk` files.
- `commit-msg` runs `commitlint` against `@commitlint/config-conventional` — commit messages must follow
  [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, etc.).

## Architecture

This is an [11ty v3](https://www.11ty.dev/) static site using Nunjucks templates and Bulma CSS (loaded from CDN).

**Build input/output:** `src/` → `_site/`

### Layout chain

```
src/projects/*.md       →  project.njk (layout: base.njk)  →  base.njk
src/projects/index.njk                                     →  base.njk
src/index.njk                                               →  base.njk
src/westerntour.njk (standalone, no shared content layout)  →  base.njk
```

- `src/_includes/base.njk` — full HTML shell: navbar (`nav.njk`), `<main>`, footer, Bulma CDN link. Supports
  an `extraHead` front-matter variable for injecting page-specific `<link>`/`<script>` tags into `<head>`.
- `src/_includes/nav.njk` — top nav; links are hardcoded (Home, Projects, A Western Tour) rather than
  generated from collections.
- `src/_includes/project.njk` — wraps an individual project page: breadcrumb, title/description, image
  slider, rendered markdown content, topic tags, and a sidebar with repo link and hardware list.
- `src/_includes/image-slider.njk` — shared partial (included by `project.njk`) that renders a single image
  or a JS-driven slider (prev/next buttons + dots) depending on how many `images` are provided.

### Projects

Any `.md` file placed in `src/projects/` automatically gets the `projects` tag and `project.njk` layout via
`src/projects/projects.json`. Front matter fields consumed by `project.njk`:

```yaml
---
title: Project Title
description: Optional subtitle.
date: YYYY-MM-DD
repo: "https://github.com/..." # optional, renders a sidebar "Git repository" box
hardware: # optional, renders a sidebar "Hardware" list
  - name: "Part name"
    url: "https://..."
images: # optional; 1 image renders a static figure, 2+ renders a slider
  - src: "/img/example.jpeg"
    alt: "Alt text"
topics: # optional, rendered as tags below the content
  - Tag1
---
```

- `src/index.njk` (home page) and `src/projects/index.njk` (listing page) both read from
  `collections.projects | reverse`; the home page additionally applies `| limit(3)`.

### "A Western Tour" page

`src/westerntour.njk` is a standalone, self-contained page (its own `<style>`/`<script>` blocks, not shared
with `project.njk`) presenting a scrollable travel-journal layout paired with a sticky Leaflet map. Notes:

- Content comes from `src/_data/westerntour.js`, an 11ty global data file that loads
  `src/assets/westerntour.json` and parses each entry's WKT `POINT (lng lat)` string into `{ lat, lng }`
  coordinates for both entries and their waypoints.
- Leaflet is loaded via the `extraHead` front-matter variable (CSS) plus a `<script>` tag at the bottom of
  the page (JS) — both from a CDN, independent of Bulma.
- An `IntersectionObserver` updates the map's marker/badge/waypoints as journal entries scroll into view.
- This page implements its own image slider (`[data-slider]` + vanilla JS) rather than reusing
  `image-slider.njk`, since it needs per-image captions.

### Custom filters/shortcodes (`eleventy.config.js`)

- `| date("MMMM d, yyyy")` — Luxon-based date formatter; accepts any JS Date or date string.
- `| limit(n)` — returns first N items from an array.
- `| paragraphs` — splits text on blank lines into `<p>` tags, converting single newlines within a
  paragraph to `<br>`; used for journal entry bodies on the Western Tour page.
- `{% year %}` — outputs current 4-digit year.

### Static assets

`src/css/style.css` is the only local stylesheet (minor layout overrides); `src/img/` and `src/favicon.ico`
are also copied verbatim via `addPassthroughCopy`. Bulma itself is loaded from CDN in `base.njk`.
