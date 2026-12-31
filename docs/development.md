# Development

## Setup

Use Node.js 22, the version CI runs.

```bash
npm ci
npm run build:css
npm test
npx --yes serve .
```

ES modules don't load from `file://`, so use a local server.

## Cache busting

`index.html` and `app.js` load assets with a `?v=N` query. Raise it everywhere when you change `app.js`, `core.js` or CSS.

## Deployment

GitHub Pages serves `main` from the repository root. Merging to `main` deploys.

## Releasing

1. Add an entry to `CHANGELOG.md`.
2. Merge to `main` and check that CI passes.
3. Create the release:

```bash
gh release create vX.Y.Z --target main --title "Pinfetch vX.Y.Z" --generate-notes
```
