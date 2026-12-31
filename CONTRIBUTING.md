# Contributing to Pinfetch

Thanks for helping out.

## Before you start

- Search [existing issues](https://github.com/daylennguyen/pinfetch/issues) first.
- For a large change, open an issue to discuss it before writing code.

## Workflow

1. Fork the repo and create a branch from `main`, such as `fix/zip-names`.
2. Set up as described in the [development guide](docs/development.md).
3. Make your change, adding tests for logic in `core.js`.
4. If you touched classes or `src/input.css`, run `npm run build:css` and commit `styles.css`.
5. Run `npm test`.
6. Open a pull request and fill in the template.

## Guidelines

- Keep the app static: no backend and no runtime build step.
- Put pure logic in `core.js` and DOM code in `app.js`.
- Don't commit real Pinterest exports or other people's images. Use small made-up fixtures.
- Don't add features that access private boards or get around authentication.

By contributing, you agree that your work is licensed under the [MIT License](LICENSE).
