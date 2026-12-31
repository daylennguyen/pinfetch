<div align="center">

<img src="docs/images/logo.png" alt="Pinfetch logo" width="128" height="128">

# Pinfetch

**Download full-resolution images from public Pinterest profiles and boards as a zip, right in your browser.**

[![test](https://github.com/daylennguyen/pinfetch/actions/workflows/test.yml/badge.svg)](https://github.com/daylennguyen/pinfetch/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/daylennguyen/pinfetch)](https://github.com/daylennguyen/pinfetch/releases/latest)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![live site](https://img.shields.io/badge/live-GitHub%20Pages-e03e2f)](https://daylennguyen.github.io/pinfetch/)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-3d8f84.svg)](CONTRIBUTING.md)

[**Open the app**](https://daylennguyen.github.io/pinfetch/) · [Docs](docs/README.md) · [Report a bug](https://github.com/daylennguyen/pinfetch/issues/new/choose)

</div>

![Pinfetch home screen](docs/images/home.png)

## Features

- Paste a profile or board URL and scan it
- Import a JSON export to get every pin on large boards
- Preview the results, then download a zip or copy the image URLs
- No server, account or install

## Screenshots

| Import a board export | Preview the results |
| --- | --- |
| ![Imported board ready to download](docs/images/import.png) | ![Grid of discovered images](docs/images/results.png) |

<details>
<summary>Mobile layout</summary>
<br>
<img src="docs/images/mobile.png" alt="Pinfetch on a narrow screen" width="320">
</details>

<sub>The artwork in these screenshots is placeholder art, not real pins.</sub>

## Supported URLs

| Paste this | Downloads |
| --- | --- |
| `https://www.pinterest.com/nationalgeographic/` | **Unorganized Ideas** on that profile |
| `https://www.pinterest.com/nationalgeographic/_saved/` | Same as above |
| `https://www.pinterest.com/nationalgeographic/animals/` | That board |

## Full boards

A scan from the site often gets only the first page of a board. For the full set:

1. Drag the **export bookmarklet** from the [live site](https://daylennguyen.github.io/pinfetch/) to your bookmarks bar.
2. Open the board on Pinterest (for Unorganized Ideas: `https://www.pinterest.com/USERNAME/_quick_saves/`).
3. Click the bookmark. It saves a `.json` file.
4. Import that file on Pinfetch and download the zip.

More detail is in the [usage guide](docs/usage.md).

## Privacy

Pinfetch has no backend of its own. Your browser talks to Pinterest, and images hosted on `pinimg.com` are fetched through the third-party proxy [`images.weserv.nl`](https://images.weserv.nl) when you build a zip. See [architecture](docs/architecture.md#network-requests).

## Development

```bash
npm ci
npm run build:css
npm test
npx --yes serve .
```

See the [development guide](docs/development.md).

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md) first. To report a vulnerability, see [SECURITY.md](SECURITY.md).

[![Contributors](https://contrib.rocks/image?repo=daylennguyen/pinfetch)](https://github.com/daylennguyen/pinfetch/graphs/contributors)

## Disclaimer

Pinfetch is not affiliated with or endorsed by Pinterest. Images belong to their creators; only download and reuse what you have the right to, and follow Pinterest's terms.

## License

[MIT](LICENSE)
