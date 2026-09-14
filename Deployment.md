# Deployment

## Hosting

Production site: [https://vyrnsynx.com](https://vyrnsynx.com)

The project ships a `vercel.json` with security headers and CDN cache rules. Public HTML must **not** display the host vendor name.

## Build on the host

The host should run the same production build as CI:

```sh
npm ci
npm run build
```

Output directory: `dist/`.

## Origin configuration

Set `src/data/site.ts` → `metadata.origin` to the public site origin before relying on canonical URLs, Open Graph, sitemap, robots, RSS, or `llms.txt`.

## Cache sketch (from `vercel.json`)

| Path | Intent |
| --- | --- |
| Most HTML routes | Short browser cache; long CDN cache with SWR |
| `/_astro/*` | Immutable long-cache hashed assets |
| Favicons / `og.png` | Day-scale browser cache; long CDN SWR |
| `/writings/search-index.json` | Revalidate; `noindex` |

## Security headers

CSP (self + limited inline for style/script as configured), `Referrer-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Permissions-Policy`, HSTS, COOP — see `vercel.json` for exact values.

## Operator rules from architecture

- Do not add a second reverse proxy in front of this host for app logic
- Do not add per-request functions for rate limiting as part of the site app
- Platform DDoS mitigation stays on the host
