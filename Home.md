# Dotfield Wiki

**Dotfield** is a static personal site and folder-driven Markdown blog for [vyrnsynx.com](https://vyrnsynx.com).

Repository: [vyrnsynx/dotfield](https://github.com/vyrnsynx/dotfield)

This wiki is the operator handbook. Canonical in-repo manuals still live under `docs/` and stay the source of truth for PRs; use the wiki for browsing and onboarding.

## What it is

- Astro 7 **static** output (no CMS, no backend, no MDX)
- Homepage: compact HTML, **no UI JavaScript** (JSON-LD + DevTools console signature allowed)
- Writings: CommonMark / GFM posts discovered at build time
- Progressive search via prerendered JSON + vanilla TypeScript
- Discovery docs: sitemap, robots, RSS, `llms.txt`

## Quick links

| Topic | Page |
| --- | --- |
| System boundaries & JS budget | [[Architecture]] |
| Install, run, build | [[Local-Development]] |
| Add / draft / delete posts | [[Writings]] |
| Frontmatter fields | [[Article-Parameters]] |
| Tokens, type, layout | [[Design-System]] |
| Public URLs & SEO | [[Routes-and-SEO]] |
| Issues, PRs, commits | [[Contributing]] |
| GitHub Actions | [[Continuous-Integration]] |
| Hosting notes | [[Deployment]] |

## Non-negotiables

1. Content lives in `src/data/` and Markdown — presentational components do not own editorial copy.
2. Stay static — no CMS, MDX, search library, UI framework, or backend.
3. Keep the homepage compact (600px column, 12px chrome type).
4. English for UI strings, docs, comments, and commit messages.
5. Public HTML must not name the edge host or the site generator.
6. Git is history; `npm run build` is what publishes, hides, or removes pages.

## License

Apache-2.0 — see [`LICENSE`](https://github.com/vyrnsynx/dotfield/blob/master/LICENSE) in the repository.
