<p align="center">
  <img src="logo/logo.png" width="128" alt="Lavender Pearl Theme logo">
</p>

<h1 align="center">Lavender Pearl Theme</h1>

<p align="center">
  A soft lavender and pearl Chrome theme with a deep plum anchor and a blush accent.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/manifest-v3-624a72" alt="Manifest V3">
  <img src="https://img.shields.io/badge/version-1.0.0-c8b6e2" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/colors-only-f8f4f0" alt="Solid colors">
  <img src="https://img.shields.io/badge/license-non--commercial-4a3a5a" alt="Non-commercial license">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/vaxicy/lavender-pearl-theme/main/store-assets/promo/1400x560.png" alt="Lavender Pearl Theme promo" width="700">
</p>

## Overview

Lavender Pearl is a quiet lavender-and-pearl palette: a deep plum frame anchors the window, a pale lavender toolbar softens the chrome, and a pearl-white page keeps the New Tab Page calm and readable.

## Design Concept

| Color | Hex | RGB | Role |
|---|---|---|---|
| Plum | `#624A72` | 98, 74, 114 | Frame, links |
| Lavender | `#C8B6E2` | 200, 182, 226 | Toolbar |
| Pearl | `#F8F4F0` | 248, 244, 240 | New Tab background |
| Blush | `#F3CBDD` | 243, 203, 221 | Buttons |
| Lilac | `#A98CC3` | 169, 140, 195 | Accent |
| Deep Ink | `#4A3A5A` | 74, 58, 90 | Chrome and page text |

Four choices keep it readable:

1. **Plum anchors the chrome** — pearl text on `#624A72` reaches roughly 7.0:1.
2. **The toolbar stays pale but readable** — deep ink on `#C8B6E2` reaches about 5.5:1.
3. **The page is a soft pearl** — deep ink keeps shortcuts and page text around 9.4:1.
4. **Blush and lilac stay decorative** — Lavender/Lilac are only 1.56:1 apart and Blush/Pearl only 1.33:1, so they never fill two neighbouring large surfaces.

## Features

- Pure color, no wallpaper, no textures, no gradients
- Deep plum frame with a pale lavender toolbar
- Pearl-white New Tab Page with deep lavender ink
- Blush buttons and a muted lilac accent
- Transparent 128×128 pearl-ring icon
- No scripts, no permissions, no data collection

## Screenshots

| Browser | Introduction |
|:-:|:-:|
| <img src="https://raw.githubusercontent.com/vaxicy/lavender-pearl-theme/main/store-assets/screenshots/en/screenshot-1-browser.png" width="420" alt="Lavender Pearl new tab"> | <img src="https://raw.githubusercontent.com/vaxicy/lavender-pearl-theme/main/store-assets/screenshots/en/screenshot-2-introduction.png" width="420" alt="Lavender Pearl palette"> |

The first screenshot is the real installed Chrome window. Personal bookmarks, extension icons, the profile avatar and the second tab are covered with matching colours; the browser frame, native new-tab layout, window controls, AI cards and the Google wordmark stay untouched.

## Installation

### Load unpacked (development)

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode** in the top right.
4. Click **Load unpacked** and select this folder (`lavender-pearl-theme`).
5. The theme is active immediately.

### Package for the Chrome Web Store

The upload zip contains `manifest.json` and `logo/logo.png`:

```
lavender-pearl-theme-1.0.0.zip
```

## Store listing copy

Suggested description:

> Lavender Pearl is a soft Chrome theme with a deep plum frame, a lavender toolbar and a pearl-white New Tab Page. Deep lavender ink keeps tabs, bookmarks and icons easy to read, with blush buttons and a muted lilac accent. Solid colors only, no wallpaper.

## Project structure

| File | Purpose |
|---|---|
| `manifest.json` | Theme definition (inlined `theme` field, solid colors only) |
| `theme.config.json` | Config-driven source of colors, screenshot redaction, and store copy |
| `logo/logo.png` | 128×128 transparent store icon — a lavender pearl ring |
| `store-assets/screenshots/en/screenshot-1-browser.png` | Redacted real-browser screenshot (1280×800) |
| `store-assets/screenshots/en/screenshot-2-introduction.png` | Palette introduction (1280×800) |
| `store-assets/promo/1400x560.png` | Marquee promo tile |
| `store-assets/promo/440x280.png` | Small promo tile |
| `scripts/` | Regeneration helpers from the `chrome-theme-workflow` skill |
| `LICENSE` | Non-Commercial License (English / 中文) |

## Regenerating assets

```bash
py -3 path/to/chrome-theme-workflow/scripts/prepare_native_screenshot.py .
py -3 path/to/chrome-theme-workflow/scripts/generate_store_assets.py .
py -3 path/to/chrome-theme-workflow/scripts/package_upload.py .
```

Update `theme.config.json` before regenerating: the screenshot redaction rectangles must be re-measured for every new source image.

## License

Lavender Pearl Theme is released under the Non-Commercial License. See `LICENSE` for full text (English / 中文).
