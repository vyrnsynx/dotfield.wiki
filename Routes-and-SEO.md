# Routes and SEO

## Public routes

| URL | What it is |
| --- | --- |
| `/` | Homepage (no UI JavaScript) |
| `/writings/` | All published articles + progressive search |
| `/writings/<category>/` | One category (only if published posts use it) |
| `/writings/tag/<tag>/` | One tag |
| `/writings/post/<slug>/` | One article |
| `/writings/search-index.json` | Published metadata only, `noindex` |
| `/sitemap.xml` | Published HTML routes only |
| `/robots.txt` | Crawler rules + sitemap pointer |
| `/rss.xml` | Published writings feed (`lastBuildDate` always set) |
| `/llms.txt` | Published titles, URLs, summaries |
| `/404/` | Not found, `noindex` |

Category and tag pages work without JavaScript. Search is progressive enhancement: lazy-loads JSON after input, ranks title matches first, writes shareable `?q=&category=&tag=` query params.

## SEO derivation

Canonical URLs, Open Graph, Twitter cards, JSON-LD, sitemap, robots, RSS, and `llms.txt` derive from `metadata.origin` and **published** posts only. Authors do not fill extra per-post SEO fields beyond the documented frontmatter.

## RSS placement

- Feed URL: `/rss.xml`
- Linked from the Writings chrome (topbar), not from homepage Important Links
- Empty collection still emits a valid channel with zero `<item>`s

## Caching (Vercel)

`vercel.json` sets security headers and CDN cache policy: HTML revalidated; `/_astro/*` immutable long-cache; favicons/og shorter browser cache. See [[Deployment]].
