# Article Parameters

Canonical field reference: [`docs/ARTICLE-PARAMETERS.md`](https://github.com/vyrnsynx/dotfield/blob/master/docs/ARTICLE-PARAMETERS.md)

Schema lives in `src/content.config.ts`. All author-facing strings must be English; CJK is rejected at build time.

## Required

| Field | Notes |
| --- | --- |
| `title` | English article title |
| `category` | One category slug (e.g. `notes`, `engineering`, `ops`) |
| `pubDate` | Publication date |

## Optional

| Field | Notes |
| --- | --- |
| `description` | Else build takes the first body paragraph |
| `author` | Defaults per schema / site conventions |
| `tags` | String array; ≤16 unique (case-insensitive) |
| `updatedDate` | Must not be earlier than `pubDate` |
| `cover` + `coverAlt` | Cover image path + alt text |
| `featured` | Featured flag when supported by listings |
| `draft` | `true` = validated but not published |

## Body rules

- CommonMark / GFM only (no MDX)
- Start the body at `##` (H1 is the title)
- Shared images under `src/content/writings/images/`, referenced as `./images/<file>` when appropriate

## Slug rules

Slug = filename or folder name. Not a frontmatter field. Must be unique across flat `.md` and folder `index.md` shapes.
