# Contributing

Canonical file: [`CONTRIBUTING.md`](https://github.com/vyrnsynx/dotfield/blob/master/CONTRIBUTING.md)

Before opening an issue or PR, read:

- [[Architecture]] / [`docs/ARCHITECTURE.md`](https://github.com/vyrnsynx/dotfield/blob/master/docs/ARCHITECTURE.md)
- [[Writings]] / [`docs/WRITINGS.md`](https://github.com/vyrnsynx/dotfield/blob/master/docs/WRITINGS.md)
- [[Article-Parameters]] / [`docs/ARTICLE-PARAMETERS.md`](https://github.com/vyrnsynx/dotfield/blob/master/docs/ARTICLE-PARAMETERS.md)

## Principles

- Content in data and Markdown; components do not own editorial copy
- Keep the homepage compact
- Stay static — no CMS, MDX, search library, UI framework, or backend
- Public HTML must not name the edge host or site generator
- English for docs, comments, UI strings, and commits

## Commits

Conventional Commits, present tense, English:

```text
feat(writings): add tag index empty state
fix(home): keep the 600px column on small screens
docs(writings): explain the draft flag
ci: run production build on pull requests and master
```

Include a body when the change is not obvious (why, then what).

## Pull requests

1. Keep the change focused
2. Run `npm run build`
3. Note docs / content collection impact
4. Use the repository PR template

Issue templates: bug / chore / feature under `.github/ISSUE_TEMPLATE/`.
