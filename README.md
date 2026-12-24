# Tom.Camp

An 11ty site to document my projects and experiments with microcontrollers, IoT, and other nerdy stuff.

[11ty](https://www.11ty.dev/) is a static site generator that allows me to write my content in Markdown
and generate a static website.

The site has three parts:

- **Home**: an intro and the three most recent projects.
- **Projects**: one page per project, written in Markdown, with photos, a hardware list, and a link to the
  project's repository.
- **A Western Tour**: a journal from an 1890 trip across the American West, with a map that follows along
  as you scroll.

## Tech stack

- [Eleventy 3](https://www.11ty.dev/) with [Nunjucks](https://mozilla.github.io/nunjucks/) templates
- [Bulma](https://bulma.io/) for CSS, loaded from a CDN
- [Leaflet](https://leafletjs.com/) for the Western Tour map, loaded from a CDN
- [Luxon](https://moment.github.io/luxon/) for date formatting

## Getting started

You need Node.js 24 or later. If you use [nvm](https://github.com/nvm-sh/nvm), `nvm use` picks up the
version from `.nvmrc`.

```bash
npm ci       # install dependencies (also installs the Git hooks)
npm start    # build and serve at http://localhost:8080 with live reload
```

### Scripts

| Command                | What it does                                            |
| ---------------------- | ------------------------------------------------------- |
| `npm start`            | Build the site and serve it with live reload            |
| `npm run build`        | Build the site into `_site/`                            |
| `npm run format:check` | Check formatting with Prettier (the same check CI runs) |
| `npm run release`      | Bump the version and update `CHANGELOG.md`              |

## Project structure

```
src/
├── _data/westerntour.js     # loads and parses the Western Tour journal data
├── _includes/
│   ├── base.njk             # HTML shell: navbar, main, footer, Bulma
│   ├── nav.njk              # top navigation
│   ├── project.njk          # layout for a project page
│   └── image-slider.njk     # single image or slider for project photos
├── assets/westerntour.json  # Western Tour journal entries
├── css/style.css            # local style overrides
├── img/                     # images, copied as-is
├── projects/
│   ├── *.md                 # one file per project
│   ├── index.njk            # projects listing page
│   └── projects.json        # applies the layout and tag to every project
├── index.njk                # home page
└── westerntour.njk          # Western Tour page (its own styles and scripts)
eleventy.config.js           # passthrough copies, filters, and shortcodes
```

## Adding a project

Create a Markdown file in `src/projects/`. It gets the project layout and shows up on the home and
projects pages automatically. All front matter fields except `title` and `date` are optional:

```yaml
---
title: Project Title
description: A short subtitle.
date: 2026-01-31
repo: "https://github.com/..." # adds a "Git repository" box to the sidebar
hardware: # adds a "Hardware" list to the sidebar
  - name: "Part name"
    url: "https://..."
images: # one image is shown as a figure, two or more as a slider
  - src: "/img/example.webp"
    alt: "Alt text"
topics: # shown as tags below the content
  - IoT
---
Write the project here in Markdown.
```

Put images in `src/img/`.

## The Western Tour page

The journal lives in `src/assets/westerntour.json`. Each entry has a `location`, and can have
`waypoints`, given as WKT points such as `POINT (-122.51 37.78)` (longitude first).
`src/_data/westerntour.js` turns these into latitude and longitude for the map. As each entry scrolls
into view, the map moves to its location and draws its waypoints.

## Contributing

Commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`,
`chore:`, and so on). Two [Husky](https://typicode.github.io/husky/) hooks run on commit:

- **pre-commit** formats staged files with Prettier, using [lint-staged](https://github.com/lint-staged/lint-staged).
- **commit-msg** checks the message with [commitlint](https://commitlint.js.org/).

Work happens on feature branches off `develop`, which is merged into `main`.

### CI and Dependabot

GitHub Actions run the same checks as the hooks, so they apply even when the hooks are skipped:

| Workflow                | Runs on                                 | What it does                                                    |
| ----------------------- | --------------------------------------- | --------------------------------------------------------------- |
| `ci.yml`                | Pushes to `main` and `develop`, all PRs | `npm ci`, Prettier check, Eleventy build                        |
| `commitlint.yml`        | PRs                                     | Checks every commit message in the PR                           |
| `dependency-review.yml` | PRs                                     | Fails if the PR adds a dependency with a high-severity advisory |
| `zizmor.yml`            | Pushes and PRs                          | Audits the workflow files for security problems                 |
| `argus.yml`             | Pushes, PRs, and weekly                 | OpenGrep code scan, Gitleaks secrets scan, and an SBOM          |

Dependabot opens grouped update PRs against `develop` every Monday, for npm packages and for GitHub
Actions. Security updates open against `main` right away.

### Releases

[commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) picks the next version
from the Conventional Commits since the last release tag, updates `package.json`, `package-lock.json`, and
`CHANGELOG.md`, and commits the result:

```bash
npm run release -- --skip.tag --dry-run # preview
npm run release -- --skip.tag
```

The first release keeps the version already in `package.json` instead of bumping it:

```bash
npm run release -- --skip.tag --first-release
```

`--skip.tag` is there because the signed `vX.Y.Z` tag is made by hand on `main`, after the release PR is
merged. Then merge `main` back into `develop`. The next release looks for that tag in the history of the
branch it runs on, and without it the changelog lists every commit again.

## License

[GNU Affero General Public License v3.0](LICENSE)
