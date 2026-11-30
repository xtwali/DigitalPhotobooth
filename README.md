# Digital Photobooth 🌸

A browser-based photo booth. Take four photos with your webcam (or upload four of your own), apply a retro filter, decorate the photo strip with stickers, and save it as a PNG or PDF. It runs as a single static page with no build step and no backend.

## Features

- **Live webcam capture** with a 3-2-1 countdown, a white flash on each shot, and four dot indicators showing progress.
- **Upload mode**: pick exactly four existing photos instead of using the camera. Each image is center-cropped to 4:5.
- **Two filters**
  - *Blue Filter* (blue halftone): remaps the image to a navy-to-pale-blue palette and overlays a halftone dot pattern.
  - *Warm Filter* (warm yellow): a 70s-style golden duotone with boosted contrast, a soft vignette, and film grain.
- **Photo strip builder**: four 4:5 shots stacked vertically inside a rounded strip with even gutters.
- **Sticker editor**
  - Two sticker collections (Blue and Yellow) with five stickers each.
  - Drag to position, resize, rotate, or remove a sticker.
  - Four frame colors: white, blue, yellow, and black.
- **Export** to PNG or PDF (PDF is generated with jsPDF, sized to the strip).
- **Responsive layout**: a side-by-side layout on desktop, stacked on screens narrower than 760px.

## Getting started 🌷

### Run locally

The camera API (`getUserMedia`) only works in a secure context, and Chrome treats `file://` pages in a way that can break exporting stickers. Serve the folder over HTTP instead:

```bash
cd digital-photobooth-master
python3 -m http.server 8000
```

Then open <http://localhost:8000> and allow camera access when prompted.

### Using the booth

1. Choose **Blue Filter** or **Warm Filter**.
2. Click **▶ Start** to take four timed photos, or click **↑ Upload 4 photos** and select exactly four images.
3. When the strip appears, pick a border color, then choose a sticker collection and click a sticker to add it.
4. Drag, resize, or rotate stickers on the strip. Select one to reveal its tools.
5. Click **⬇ Save PNG** or **📄 Save PDF**, or **↩ Retake** to start over.

Changing the filter while a session is running cancels it and clears the shots taken so far.

## Project structure

```
digital-photobooth-master/
├── index.html                                  # The whole app: markup, CSS, and JavaScript
├── codioful-formerly-gradienta-...-unsplash.jpg  # Background image (currently not referenced in index.html)
├── blue/                                       # Sticker PNGs for the Blue collection (transparent backgrounds)
└── yellow/                                     # Sticker PNGs for the Yellow collection (transparent backgrounds)
```

## Tech stack

- Plain HTML, CSS, and vanilla JavaScript. No framework and no build tooling.
- Canvas 2D API for capture, filters, strip composition, and export.
- [jsPDF 2.5.1](https://cdnjs.com/libraries/jspdf) loaded from a CDN for PDF export.
- `navigator.mediaDevices.getUserMedia` for the webcam.

## How it works

- **Capture**: each frame is drawn to a hidden 960×1200 canvas, mirrored horizontally to match the on-screen preview, then passed through the active filter and stored as a PNG data URL.
- **Filters**: both are per-pixel operations on `ImageData`. The Blue filter adds a halftone pattern on a grid whose spacing is `W / 90` pixels. The Warm filter combines a contrast curve, a golden duotone blend, a vignette, and random grain.
- **Strip**: `buildStripCanvas()` draws the frame color, places the four photos (420px wide, 4:5), and then draws any stickers, scaled from their stored fractional positions.
- **Stickers**: positions and sizes are stored as fractions of the strip, so they stay aligned with the strip at any display size.

## Customizing 🌼

**Add a sticker.** Put a transparent PNG in `blue/` or `yellow/`, then add an entry to the `stickerAssets` object in `index.html`:

```js
blue: [
  { src: 'blue/your-new-sticker.png', name: 'My sticker' },
  // ...
]
```

**Change the frame colors.** Edit the `borderColors` map and the matching `.border-swatch[data-color="..."]` rules.

**Change the strip layout.** Adjust `photoW`, `border`, `gap`, and `radius` in `buildStripCanvas()`.

## Known limitations

- Upload and capture images are not given an error handler when building the strip. A sticker file that fails to load throws during export, and an uploaded photo that fails to load can leave the export waiting indefinitely.
- Stickers are found in the DOM by matching their `alt` text, so two stickers with the same name can confuse dragging.
- Exporting may fail if the page is opened from `file://` (see above).
- Some CSS is duplicated: the `@media (max-width: 760px)` block and the `#result-view` rules appear more than once.
- The background image bundled in the project is not referenced by `index.html`.
- The camera feed is mirrored in the preview and in captures, but the uploaded photos are not mirrored.
- No tests or accessibility audit have been done.

## Browser support

A recent Chromium-based browser, Firefox, or Safari with support for `getUserMedia`, `ctx.roundRect` (used for the rounded strip corners), and `replaceChildren`. Older browsers will fail at the strip-rounding step.

made with ❤️ Ali khan
