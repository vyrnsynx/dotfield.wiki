# Local Development

## Requirements

- Node.js `22.12` or newer
- npm `10` or newer

## Setup

```sh
git clone https://github.com/vyrnsynx/dotfield.git
cd dotfield
npm install
npm run dev
```

Dev server defaults to `http://localhost:4321`.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Local development with hot reload |
| `npm run build` | Production static build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run astro -- <command>` | Forward to the Astro CLI |

## Source of truth

`npm run build` validates every Markdown file, fails on invalid frontmatter or slug collisions, writes static HTML, and emits `/writings/search-index.json`. Always run it before opening a PR.

CI on GitHub runs the same `npm ci` + `npm run build` sequence — see [[Continuous-Integration]].

## Repository layout (operator view)

```text
public/                         Favicons and site mark assets
src/content/writings/           Markdown posts
src/content/writings/images/    Shared article images
src/content.config.ts           Writings schema
src/data/site.ts                Homepage + document metadata
src/data/writings.ts            Category labels, path helpers
src/lib/writings.ts             Published query & discovery helpers
src/components/                 Presentational Astro components
src/scripts/                    Vanilla listing/article scripts
src/pages/                      Routes only
src/layouts/BaseLayout.astro    Document shell
src/styles/tokens.css           Design tokens
docs/                           In-repo manuals
.github/workflows/ci.yml        CI build
```
