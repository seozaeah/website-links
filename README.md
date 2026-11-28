# Liquid Glass Links

**English** | [Bahasa Indonesia](README.id.md) | [한국어](README.ko.md)

A single-file, zero-dependency link-in-bio landing page with an iOS-inspired Liquid Glass design. Edit one configuration object, deploy to any static host, and you are live.

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Single file](https://img.shields.io/badge/single-file-8a5bff)
![No build step](https://img.shields.io/badge/no-build-21d4c4)

## Preview

![Preview](preview.png)

Live demo: `https://seozaeah.github.io/REPO`

## Features

- **Liquid Glass interface.** Translucent surfaces with specular edges, a highlight that follows the cursor or touch point, and true lens refraction on desktop Chromium browsers.
- **Entry splash.** A single "click to enter" screen satisfies browser autoplay policies so background music can start reliably.
- **Dynamic Island-style music player.** A chevron opens a spring-animated pill with a swipeable card stack, a seekable progress bar, a mute control, and lock-screen controls through the Media Session API. The pill collapses automatically after 8 seconds without interaction, and its layout is compact on mobile.
- **Flexible backgrounds.** Use an image, GIF, or looping video, or keep the built-in animated aurora.
- **Configurable link cards.** Each card either opens a URL in a new tab or copies text to the clipboard. Icons can be built in, custom SVG, or an image loaded from a URL.
- **Responsive and accessible.** Mobile-first layout, safe-area aware, full keyboard navigation, ARIA labels, and support for `prefers-reduced-motion`.
- **Zero dependencies.** One HTML file with no framework and no build step. The only external request is the Google Fonts stylesheet (Plus Jakarta Sans).

## Quick Start

1. Clone or download this repository.
2. Open `index.html` and edit the `CONFIG` object.
3. Create a `music.json` file (see [Music](#music)).
4. Deploy to a static host (see [Deployment](#deployment)).

Minimum project structure:

```
.
├── index.html
├── music.json
└── README.md
```

> **Note:** Browsers block `fetch` requests on the `file://` protocol, so `music.json` cannot load when the page is opened directly from disk. Serve the folder locally with `npx serve` or `python -m http.server`, then open `http://localhost:8000`. Alternatively, define tracks inline in `music.fallback`.

## Configuration

All settings live in a single `CONFIG` object inside `index.html`:

```js
const CONFIG = {
  name:   'Your Name',
  handle: '@yourhandle',
  avatar: '',                       // Profile image URL. Empty = initial letter
  bio:    'Your tagline\nSecond line.',   // \n inserts a line break

  background: {
    src: '',                        // 'bg.mp4', 'bg.gif', 'bg.jpg' or a URL. Empty = aurora
    poster: '',                     // Placeholder image while a video loads
    dim: 0.35,                      // 0 to 1. Darkens the background for readability
    blur: 0                         // Extra blur in px
  },

  splash: { enabled: true, text: 'click to enter' },

  music: {
    autoplay: true,
    volume: 0.6,
    url: 'music.json',              // Local file or a raw GitHub URL
    fallback: []                    // Used if music.json fails to load
  },

  links: [ /* see below */ ]
};
```

### Adding a link card

Copy an existing block inside `links`, paste it below, and separate blocks with a comma:

```js
{ label: 'TikTok', sub: '@username', action: 'open', value: 'https://tiktok.com/@username',
  icon: 'link', brand: 'linear-gradient(145deg,#25f4ee,#fe2c55)', glow: 'rgba(254,44,85,.5)' },
```

| Field    | Description |
|----------|-------------|
| `label`  | Card title |
| `sub`    | Secondary text below the title |
| `action` | `'open'` opens the URL in a new tab. `'copy'` copies `value` to the clipboard |
| `value`  | The URL (for `open`) or the text to copy (for `copy`) |
| `icon`   | Built-in icon: `discord`, `github`, `instagram`, `heart`, or `link` |
| `img`    | Optional image URL that replaces the icon. Falls back to `icon` if it fails to load |
| `brand`  | CSS color or gradient behind the icon |
| `glow`   | Glow color shown on hover or touch (`rgba`) |

To add a custom SVG icon, locate `const ICON = {` in `index.html`, add an entry such as `myicon: '<svg viewBox="0 0 24 24">…</svg>'`, and reference it with `icon: 'myicon'`.

## Music

The playlist is loaded from `music.json`:

```json
[
  {
    "title": "Track Title",
    "artist": "Artist Name",
    "cover": "https://example.com/cover.jpg",
    "mp3": "https://example.com/track.mp3"
  }
]
```

- A `{ "tracks": [ ... ] }` wrapper is also accepted.
- Field aliases are supported: `title`/`name`, `artist`/`artists`, `cover`/`photo`/`image`, and `mp3`/`src`/`url`.
- `mp3` must be a direct link to an audio file.
- The file can live in the same repository, or be referenced by a raw URL such as `https://raw.githubusercontent.com/USERNAME/REPO/main/music.json`.
- If no tracks are available from `music.json` or `fallback`, the player is hidden automatically.

## Deployment

Because the project is fully static, it can be hosted anywhere.

**GitHub Pages**
1. Push the project to a GitHub repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, and select `main` with the `/ (root)` folder.
3. Open `https://USERNAME.github.io/REPO`.

**Netlify, Cloudflare Pages, Vercel.** Connect the repository or drag and drop the folder. No build command is required, and the output directory can be left empty or set to `/`.

## Browser Compatibility

| Feature | Support |
|---------|---------|
| CSS glass (blur, highlights, specular edges) | All modern browsers |
| Lens refraction on glass edges | Desktop Chromium (Chrome, Edge, Brave, and others) |
| Safari, iOS, Firefox | Standard CSS glass without refraction |

Browsers without `backdrop-filter` support fall back to a semi-transparent surface.

## FAQ

**Why does the music not start automatically?**
Browsers require a user gesture before audio can play. The entry splash exists for this reason.

**A background video does not play on mobile.**
Use a small H.264 `.mp4`. The video is muted and set to `playsinline`, which allows autoplay on most mobile browsers.

**Why is there no refraction effect in Safari?**
Safari does not yet support SVG filters inside `backdrop-filter`, so standard CSS glass is used instead.

## Contributing

Issues and pull requests are welcome. Suggested areas:

- Additional color themes (light mode, aurora presets)
- More built-in icons
- Multi-language support for the page itself
- An external `config.json` option

If you find this project useful, consider giving it a star.

## License

Distributed under the MIT License. See the `LICENSE` file for details.

## Author

Created by [seozaeah](https://github.com/seozaeah) on November 28, 2026.
