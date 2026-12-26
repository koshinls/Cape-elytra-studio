# Cape & Elytra Studio

A browser based Minecraft Java Edition cape and Elytra texture editor MVP. The app is a static ES module project and uses Three.js from jsDelivr for its interactive model preview.

## Run locally

Open `index.html` in a modern browser, or serve the folder over HTTP (recommended because browser module loading may be restricted for `file://` URLs):

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Current features

- Separate 64 × 32 RGBA canvas sessions for Cape and Elytra
- Pencil, eraser, flood fill, color picker, line, rectangle, undo and redo
- Pixel grid, zoom, layers, PNG import and transparent PNG export
- JSON project save
- Interactive Three.js preview with drag rotation, reset, front/back, and Elytra spread/folded controls
- Automatically follows the operating system light/dark theme

The cape UV regions use the vanilla 64 × 32 cape cube layout: the box UV starts at texture offset (0, 0), with the 10 × 16 body faces in the conventional unfolded box net. The Elytra model uses the vanilla wing cube texture offset (22, 0), with the two 10 × 20 broad-face regions at (24, 2) and (36, 2), derived from the standard 10 × 20 × 2 cube UV net. Cape and Elytra documents stay separate.
