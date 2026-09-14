# Design System

Tokens live in `src/styles/tokens.css`. Do not invent a second scale inside a component.

## Core measures

| Token / surface | Value |
| --- | --- |
| Document root `html` | `16px` (`font-size: 100%`) |
| Body / chrome type | Inter Medium, `12px`, line-height `1.2` |
| Article body | `14px` / `1.55` in a `40rem` (640px) column |
| Home column | `37.5rem` (600px) |
| Writings shell | `52rem` (832px) |
| Page inset | `1.5625rem` (25px) |
| Section gap | `1.875rem` (30px) |
| Link-row gap | `0.1875rem` (3px) |
| Link pills | square, `#000`, `2px 5px`, no radius |
| Accent | `#beadff` on hover and selection |
| Brand mark | `13px` square |

**Do not** set `html { font-size: 12px }`. Body type is `12px` on `body` so `rem` widths stay honest (`37.5rem` = 600px).

## Layout breakpoints (summary)

- Below `810px`: homepage content starts at top; writings nav stacks above the list
- At `810px`+: homepage vertically centered; writings keep a left taxonomy rail
- Article TOC: `<details>` on small screens; sticky right rail from `64rem`
- No horizontal page scroll at common widths (`320`–`1920`)
- Honor `prefers-reduced-motion`; keep focus rings visible; hover must not shift layout

## Fonts

Inter ships via `@fontsource/inter` into hashed `/_astro/` assets. Do not restore `/public/fonts/*` or load Google Fonts at runtime.

## Homepage language

Compact homepage language is referenced from [jckhlry.com](https://www.jckhlry.com/). Writings system, taxonomy, search, reader, and tokens are original to Dotfield.
