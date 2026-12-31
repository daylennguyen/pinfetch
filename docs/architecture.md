# Architecture

Pinfetch is a static site with no backend.

| File | Role |
| --- | --- |
| `index.html` | Markup |
| `app.js` | UI, fetching, zipping |
| `core.js` | URL parsing, image URL selection, image fetch, bookmarklet source |
| `src/input.css` | Tailwind source |
| `styles.css` | Built CSS, committed for GitHub Pages |
| `tests/` | Node test runner tests |

## Flow

1. `parsePinterestSource` turns a URL into a username and board slug.
2. The public widget API returns the board and its first pins.
3. The app tries the full board feed. If the browser blocks it, it keeps the widget pins.
4. `assetsFromPin` picks image URLs, including story and carousel images.
5. JSZip builds the archive in the browser.

A JSON import skips steps 1 to 3.

## Network requests

| Host | Why |
| --- | --- |
| `widgets.pinterest.com`, `www.pinterest.com` | Board and pin data |
| `i.pinimg.com` | Image previews, and downloads if the proxy fails |
| `images.weserv.nl` | First choice for zip downloads of `pinimg.com` images, to avoid CORS blocks |
| `cdn.jsdelivr.net` | JSZip |
| `fonts.googleapis.com`, `fonts.gstatic.com` | Fonts |

These endpoints are not under this project's control and can change without notice.
