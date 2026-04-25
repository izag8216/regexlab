<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header.svg">
  <img src="assets/header.svg" alt="regexlab" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/izag8216/regexlab/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff4466?style=flat-square" alt="License"></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/lang-ja-4499ff?style=flat-square" alt="Japanese"></a>
</p>

**regexlab** is an interactive regex tester that runs entirely in your browser. Match highlighting, group extraction, and a built-in cheat sheet — no server, no dependencies, no install.

## Features

- **Live matching** — results update as you type
- **Match highlighting** — matched text is visually highlighted inline
- **Group extraction** — numbered and named capture groups displayed with color coding
- **Built-in cheat sheet** — reference for character classes, quantifiers, anchors, groups, and common patterns (`Ctrl+K`)
- **Pattern history** — up to 50 patterns saved in localStorage
- **Full flag support** — `g`, `i`, `m`, `s`, `u` flags with one-click toggles
- **Offline-first** — single HTML file, works without internet after first load
- **Zero dependencies** — no npm, no build step, no framework

## Quick Start

Open `index.html` in any modern browser. No server required.

```bash
# Clone
git clone https://github.com/izag8216/regexlab.git
cd regexlab

# Open directly
open index.html   # macOS
xdg-open index.html  # Linux
start index.html  # Windows
```

Or serve with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Usage

1. Type a regex pattern in the pattern field (e.g., `(\d{4})-(\d{2})-(\d{2})`)
2. Paste or type test text in the text area
3. See matches highlighted, groups extracted, and positions reported
4. Toggle flags (`g` for global, `i` for case-insensitive, etc.)
5. Press `Ctrl+K` to open the cheat sheet
6. Click **History** to reuse saved patterns

### Example

| Pattern | Test String | Result |
|---------|-------------|--------|
| `(\d{4})-(\d{2})-(\d{2})` | `"2026-04-25"` | Match: `2026-04-25`, Group 1: `2026`, Group 2: `04`, Group 3: `25` |
| `https?://[^\s]+` | `"Visit https://example.com"` | Match: `https://example.com` |
| `(?<word>\b\w{4,}\b)` | `"The quick brown fox"` | Group "word": `quick`, `brown` |

## Architecture

```
regexlab/
├── index.html          # Self-contained single-page application
├── assets/
│   └── header.svg      # README header illustration
├── README.md           # This file
├── README.ja.md        # Japanese README
├── LICENSE             # MIT
└── .gitignore
```

`index.html` contains all HTML, CSS, and JavaScript. No build tools, no framework, no npm. Open and use.

## Browser Support

All modern browsers with ES6 support: Chrome 80+, Firefox 80+, Safari 14+, Edge 80+.

Named capture groups (`(?<name>...)`) and lookbehind (`(?<=...)`) require browser support. These are part of ES2018 and supported in all modern browsers.

## License

MIT — see [LICENSE](LICENSE)
