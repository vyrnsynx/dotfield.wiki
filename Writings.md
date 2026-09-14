# Writings

Canonical operations manual: [`docs/WRITINGS.md`](https://github.com/vyrnsynx/dotfield/blob/master/docs/WRITINGS.md)

There is no CMS. Articles, categories, and tags are files and frontmatter. The next `npm run build` publishes, hides, or removes them.

## Where articles live

```text
src/content/writings/<slug>.md
src/content/writings/<slug>/index.md   # preferred when the post has images
```

Public URL is always `/writings/post/<slug>/`. The slug is the filename or folder name — **never** a frontmatter field. Both shapes cannot exist for the same slug.

Shared images: `src/content/writings/images/` (no Markdown in that folder). Per-post images may sit next to `index.md`.

## Create an article

1. Pick a unique lowercase slug (`my-first-article`).
2. Add `<slug>.md` or `<slug>/index.md`.
3. Fill English frontmatter: required `title`, `category`, `pubDate`. Optional: `description`, `author`, `tags`, `updatedDate`, `cover` + `coverAlt`, `featured`, `draft`. **CJK is rejected.**
4. Write the body in CommonMark / GFM starting at `##`.
5. Use `draft: true` until it should be public (validated but not emitted).
6. Set `draft: false` and run `npm run build` to publish.

## Edit, rename, delete

| Action | How |
| --- | --- |
| Edit content | Change the `.md` file; URL stays the same |
| Rename URL | Rename file/folder; old URL 404s (no redirects) |
| Noticeable update | Set `updatedDate` (≥ `pubDate`) |
| Delete | Remove the file or post folder; fix links; rebuild |
| Hide without delete | `draft: true` + rebuild |

## Categories

One category slug per post (`category:`). Known slugs with labels in `src/data/writings.ts`: `notes`, `engineering`, `ops`.

- **Create:** use a slug on a published post and rebuild (`/writings/<slug>/` appears). Add a definition only for custom label / description / sort.
- **Delete:** remove or draft every published post using that slug, then rebuild.
- A definition with zero published posts does **not** create a page.

## Tags

Strings in each post’s `tags` array (max 16 unique; case-insensitive uniqueness). First published use emits `/writings/tag/<slug>/`. Avoid collisions like `AI/ML` vs `AI ML` (same slug → build fail).

## Empty collection

Zero published posts is a valid design state:

- `/writings/` still exists (basic empty label)
- Category / tag / post routes are not generated
- Search index is `[]`; RSS has no items; sitemap keeps `/` and `/writings/`; `llms.txt` Writings section has no bullets

## After every content change

Run `npm run build` and confirm article / category / tag surfaces plus `dist/writings/search-index.json`, `dist/sitemap.xml`, `dist/rss.xml`, and `dist/llms.txt`.
