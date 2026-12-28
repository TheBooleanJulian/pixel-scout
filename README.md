<p align="center"><img src=".github/assets/hero.png" alt="Pixel Scout: Live screen color picker and magnifier overlay for designers and developers" width="100%"></p>

<div align="center">

# Pixel Scout

**Live screen color picker and magnifier overlay for designers and developers.**

![Electron](https://img.shields.io/badge/-Electron-47848F?logo=electron&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/-HTML-E34F26?logo=html5&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

</div>

---

## What it does

Pixel Scout is a lightweight Electron desktop app that lets you sample colors from anywhere on your screen in real time. Move your cursor over any pixel to instantly read its HEX, RGB, or HSL value, with a magnifier overlay for precision work. It sits quietly in the system tray until you need it, making it a low-friction tool for designers and developers who frequently need to match or reference on-screen colors.

## Features

- **Live color picking** — sample any pixel on screen in real time
- **Magnifier overlay** — zoom into screen areas for precise selection
- **Multiple color formats** — instant HEX, RGB, and HSL output
- **Auto clipboard copy** — picked color is copied automatically
- **System tray integration** — runs unobtrusively in the background
- **Glassmorphism UI** — transparent overlay with modern backdrop blur
- **Keyboard shortcuts** — quick activation without touching the mouse

## Tech Stack

| Layer | Choice |
|---|---|
| Desktop runtime | Electron |
| Interface | Single-file HTML + JavaScript |
| Entry point | `main.js` (Electron main) + `preload.js` |
| Launch helpers | `start.bat` (Windows), `start.sh` (Unix), `launch.vbs` (silent Windows launch) |

## Screenshots

Overlay window shown over a sample picture.

![Overlay with the magnifier, colour code, RGB bars and brightness values](docs/screenshots/overlay.png)

## Quick Start

```bash
git clone https://github.com/TheBooleanJulian/pixel-scout.git
cd pixel-scout
npm install
npm start
```

**Prerequisites:** Node.js v14+ and npm.

## Project Structure

```
pixel-scout/
|-- main.js          # Electron main process
|-- preload.js       # Electron preload script
|-- index.html       # Overlay UI
|-- start.bat        # Windows launcher
|-- start.sh         # Unix launcher
|-- launch.vbs       # Silent Windows launcher
`-- package.json
```

## Status / Roadmap

- [x] Live color sampling with overlay
- [x] HEX, RGB, HSL format support
- [x] System tray integration
- [x] Clipboard auto-copy
- [ ] Customisable keyboard shortcuts
- [ ] Packaged distributable builds

## Changelog

- **Apr 2026** — Initial public release: Electron color picker with magnifier overlay, system tray support, multi-format output, and glassmorphism UI

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
