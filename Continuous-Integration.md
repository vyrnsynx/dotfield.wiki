# Continuous Integration

Workflow file: [`.github/workflows/ci.yml`](https://github.com/vyrnsynx/dotfield/blob/master/.github/workflows/ci.yml)

## What runs

On every **pull request** and every **push to `master`**:

1. Check out the repository
2. Set up Node.js **22.12** (npm cache enabled)
3. `npm ci`
4. `npm run build`

The job fails when the production build fails (invalid frontmatter, slug collisions, TypeScript/Astro errors, etc.).

## What it does not do

- No deploy step
- No Vercel production publish from Actions
- No lint/test matrix beyond the production build

## Operator notes

- Local parity: run `npm run build` before pushing
- Branch protection / required checks are configured in GitHub settings if desired (not stored in the workflow file)
