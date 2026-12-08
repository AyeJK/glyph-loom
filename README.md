# Glyph Loom

Turn scenes, text, images and video into glyph art. Pick from 26 character sets (ASCII, braille, block shades, runes, Ogham, blackletter, alchemical symbols, zodiac, dice, katakana and more), tune the tone, colour and motion, and export it as a PNG, a WebM clip, a sprite sheet, plain text or an HTML file.

Everything renders live on the GPU with WebGL2, so video and animated scenes run at full frame rate.

![Glyph Loom with the Witchlight scene](docs/screenshot.png)

![A spinning sigil drawn in runes](docs/grimoire.png)

![Title text set in blackletter on vellum](docs/text.png)

**[Open Glyph Loom](https://glyph-loom.vercel.app)**. No install, no account, nothing uploaded.

## Run your own

Glyph Loom is one HTML file with no build step and no dependencies. Your images and videos never leave your browser. Pick one of these.

### 1. Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FAyeJK%2Fglyph-loom&project-name=glyph-loom&repository-name=glyph-loom)

This copies the repo to your GitHub and deploys it as a static site. There is nothing to configure.

### 2. GitHub Pages

Fork this repo, then in your fork go to **Settings → Pages**, choose **Deploy from a branch**, and pick `main` and `/ (root)`. It will be at `https://<you>.github.io/glyph-loom/`.

### 3. Open the file

Download [`index.html`](index.html) and open it in Chrome, Edge, Firefox or Safari. To serve it locally instead:

```sh
python -m http.server 8000
# then open http://localhost:8000
```

It needs a browser with WebGL2 (any current desktop or mobile browser). The fonts load from Google Fonts, so the first load needs a connection.

## Using it

**Source.** Start from one of thirteen animated **Scenes** (witch and moon, sigil, alchemist's flask, hyperspace, plasma, falling katakana, dice, forest, moonlit sea, campfire, fireplace, solar system, aurora). Scenes and text fill the whole window at any shape. Or type **Text** in blackletter, sans or mono, or **Upload** an image or video. You can also paste an image or drop a file anywhere on the page. Each source comes with looks tuned for it, and you can save your own looks.

**Glyphs.** Choose a character set by category, sort it by ink coverage, add your own characters to the ramp, and set the cell size (glyph height in pixels, so the grain stays the same at any window size), glyph size and cell ratio.

**Tone.** Brightness, contrast, gamma, dithering between levels, keep shadows empty, invert, and edge strokes that draw outlines with `- \ | /`.

**Color.** Mono, the source's own colours, a palette (snapped to the nearest colour) or a gradient map. Eight built-in palettes plus a custom one, a background colour or transparency, and a cell tint.

**Motion.** Drift the characters along the ramp, flicker, ripple outward from the centre, a cursor lens that brightens what's under the pointer, and a reveal animation.

### Keyboard shortcuts

| | |
|---|---|
| **Space** | Pause or play |
| **R** | Play the reveal |
| **S** | Save a PNG |
| **C** | Copy as text |
| **O** | Open an image or video |
| **Esc** | Close a dialog |
| **Ctrl/⌘ + V** | Paste an image |

Shortcuts are ignored while you're typing in a field.

### Export formats

| Format | What you get |
|---|---|
| **PNG** | The current frame at 1×, 2× or 4× (up to 8192 px) |
| **WebM** | A 3, 5 or 10 second recording of the canvas at 30 fps |
| **Sprite sheet** | 8 to 24 frames of one seamless drift and ripple loop in a single PNG grid, for games and CSS animation |
| **.txt** | The art as plain text, or copied to the clipboard |
| **.html** | A standalone page with the art as coloured text in a `<pre>` |
| **Config JSON** | Every setting, to copy, share and paste back in later |

Settings and saved looks are kept in your browser's local storage.

## How it works

- The source (a procedural scene, rendered text, an image or a video frame) is drawn into a small canvas with one pixel per character cell.
- The chosen character set is drawn once into a glyph atlas texture, optionally re-sorted by how much ink each character uses.
- A fragment shader reads each cell's brightness, applies tone, dithering, edges, motion and colour, and picks the matching glyph from the atlas.
- Text and HTML exports run the same mapping on the CPU so the characters match what's on screen.
- No build step, no frameworks, no analytics.

## License

[MIT](LICENSE)
