# Architecture

Canonical detail: [`docs/ARCHITECTURE.md`](https://github.com/vyrnsynx/dotfield/blob/master/docs/ARCHITECTURE.md)

## Content vs presentation

| Concern | Location |
| --- | --- |
| Homepage copy, links, document metadata | `src/data/site.ts` |
| Category labels & URL helpers | `src/data/writings.ts` |
| Article bodies | `src/content/writings/*.md` or `*/index.md` |
| Collection schema (Zod) | `src/content.config.ts` |
| Published query, taxonomy, search docs, sitemap rows | `src/lib/writings.ts` |
| Presentational UI | `src/components/**` (typed props only — no editorial text) |
| Routes | `src/pages/**` (compose only) |
| Generated output | `dist/` — never edit by hand |

```text
src/data/site.ts                  -> homepage modules -> /
src/content/writings/*.md         -> collection + helpers
                                  -> /writings/
                                  -> /writings/<category>/
                                  -> /writings/tag/<tag>/
                                  -> /writings/post/<slug>/
                                  -> /writings/search-index.json
                                  -> /sitemap.xml /robots.txt /rss.xml /llms.txt
```

There is no database and no runtime content API. Drafts and deleted files do not appear in sitemap, RSS, `llms.txt`, or the search index.

## Tech stack

| Piece | Choice |
| --- | --- |
| Runtime | Node.js `≥22.12`, npm `≥10` |
| Framework | Astro 7, `output: "static"`, trailing slash always |
| Content | Content Collections + Zod, CommonMark / GFM |
| Highlighting | Shiki `github-light` |
| Fonts | `@fontsource/inter` → hashed `/_astro/*.woff2` (do **not** add `/public/fonts/*`) |
| Search | Prerendered JSON + `src/scripts/writings-search.ts` |
| Article extras | Copy control + tiny back-to-top |

Runtime dependencies are only `astro` and `@fontsource/inter`.

## JavaScript budget

| Surface | Policy |
| --- | --- |
| Homepage | No executable UI JS. JSON-LD in `<head>` and a DevTools console signature are allowed. |
| Writings listings | Bundled search controller; `rel="prefetch"` on cards; Chromium speculation rules for `/writings/*` |
| Articles | `article-code-blocks.ts` (Copy) and back-to-top after `scrollY > 240` |

Do not enable sitewide Astro prefetch or a client router. Do not add a search library, UI framework, MDX, or backend.

## Public origin

`src/data/site.ts` → `metadata.origin` (`https://vyrnsynx.com`) drives canonical URLs, Open Graph, sitemap, robots, RSS, and `llms.txt`. Change it when the production host changes.

## Extension rules (short)

- New homepage module: model in `site.ts` → component under the matching domain → compose in `src/pages/index.astro` → check both sides of the `810px` breakpoint → `npm run build`.
- New article surface: keep discovery docs derived from `getPublishedWritings()` only.
- Never put article bodies in `src/data/`, `src/pages/`, `public/`, or `dist/`.
