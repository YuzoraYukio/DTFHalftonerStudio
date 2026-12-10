# DTF Halftoner Studio

A browser-based, print-focused halftone editor for preparing artwork for direct-to-film (DTF) printing. **DTF Halftoner Studio** runs entirely in the browser: no installation, build step, server, or account is required.

**Live studio:** [yuzorayukio.github.io/DTFHalftonerStudio](https://yuzorayukio.github.io/DTFHalftonerStudio/)

## Features

- Upload, drag and drop, or paste PNG and other browser-supported images
- Remove edge-connected background pixels using four-corner color detection
- Apply grunge/crack, dust/noise, or vertical scratch textures
- Erase areas with adjustable brush sizes and undo support
- Restore the original uploaded artwork at any time
- Pan and zoom the preview, including two-finger pinch gestures
- Hold the preview to temporarily inspect the original image
- Choose Ultra Fine, Standard, Retro, or Coarse presets
- Adjust cell size, minimum dot size, screen angle, saturation, and brightness/contrast
- Use Keep Colors mode or classic density-based halftoning
- Configure Pure Color, knockout-black, and light/dark density behavior
- Render round, square, or diamond dots
- Preview on transparent, preset, or custom shirt colors
- Set print dimensions in pixels, centimeters, or inches
- Export a transparent PNG with 72–1200 DPI metadata
- Use the interface in Indonesian or English

## Print-production tools

- Screen set in LPI (20–45), calculated from the output size and DPI
- Round, square, diamond, ellipse and line dot shapes
- Black point, white point and gamma levels
- Removal of any chosen color with adjustable tolerance
- Hard edges (no semi-transparent pixels) and small-speck cleanup
- Separate white base PNG with 0, 1 or 2 px choke

## Quick start

### Open the hosted app

Visit the [live studio](https://yuzorayukio.github.io/DTFHalftonerStudio/).

### Run locally

No dependencies or build tools are needed:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080), or open `index.html` directly in a modern browser.

## How to use

1. Upload an image, drag a file onto the page, paste an image from the clipboard, or use the built-in sample.
2. Prepare the artwork:
   - Remove a matching edge background.
   - Apply a vintage texture.
   - Erase unwanted areas.
3. Select a preset or customize the halftone pattern.
4. Choose whether dots preserve the artwork's colors or follow density/classic tonal behavior.
5. Select a shirt preview color.
6. Set the output size and DPI, then download the PNG.

## Artwork preparation

### Import

PNG is recommended for transparent artwork, but the app accepts files exposed as images by the browser. Images can be loaded using the file picker, drag and drop, or clipboard paste.

### Remove background

**Remove Background (Magic Wand)** estimates the background RGB color from the four corners. It then removes matching pixels connected to the image edges.

- **Tolerance** controls how close a pixel must be to the detected corner color.
- Raise it when background remnants remain.
- Lower it if unrelated edge areas begin to disappear.

### Vintage textures

Available effects are:

- **Grunge / Classic Cracks**: broad noise and crack-like distress
- **Dust & Fine Noise**: random pinholes and fine dust
- **Vertical Scratches**: narrow worn scratches

**Wear intensity** controls the texture strength.

### Erasing

Switch to **Eraser** to remove content from the working image. The brush size can be adjusted with:

- The brush slider
- The minus and plus buttons
- Preset sizes
- The `[` and `]` keyboard shortcuts

Use **Undo** to restore the previous preparation edit, or **Restore Original** to replace the working image with the uploaded source.

## Halftone controls

### Presets

- **Ultra Fine**: dense, fine dots
- **Standard**: general-purpose starting settings
- **Retro**: larger dots with a 30-degree screen angle
- **Coarse**: large, widely spaced dots

Preset cell sizes are calculated relative to the source dimensions so the dot density remains consistent across different image sizes.

### Pattern controls

- **Cell size**: spacing between halftone cells
- **Minimum DTF dot**: minimum visible dot size
- **Screen angle**: grid rotation
- **Saturation**: color intensity
- **Brightness / DTF contrast**: tonal contrast
- **Dot shape**: round, square, or diamond
- **Largest dots**:
  - **Light areas**: emphasizes light areas, for dark-shirt previews
  - **Dark areas**: emphasizes dark areas, for light-shirt previews

### Color and density

**Keep colors & detail** is enabled by default. It preserves adjusted artwork colors while using dots as a mask.

When enabled, the app provides:

- **Halftone strength**: how strongly the dot pattern modifies the preserved artwork
- **Dot packing**: dot density

When disabled, the app switches to classic density behavior, where dot size follows sampled brightness.

Additional controls:

- **Pure Color**: prevents colors from becoming unnecessarily muted
- **Remove pure black (Knockout)**: excludes near-black pixels

## Preview

The preview stage supports:

- Pan and zoom in **Pan / Zoom** mode
- Mouse-wheel zoom
- Two-finger pinch zoom and panning on touch devices
- Zoom controls and fit-to-stage centering
- **Hold to see original** for a temporary unhalftoned view
- Transparent, white, gray, black, navy, maroon, bottle green, and custom shirt backgrounds

### Keyboard shortcuts

- `E`: select the eraser
- `V`: select pan/zoom
- `[` / `]`: decrease/increase eraser size
- `0`: fit and center the preview
- `Ctrl+Z`: undo the latest preparation edit

## Print size and export

The output panel supports:

- Pixels (`px`)
- Centimeters (`cm`)
- Inches (`in`)
- Custom DPI from 72 to 1200
- 1×–4× source scaling
- A4 and A3 presets
- Trimming transparent edges before download

Enter a width or height to keep the artwork aspect ratio. The halftone is redrawn at the selected output dimensions, so dots remain sharp when the artwork is enlarged.

The default export DPI is 300. For a 300-DPI PNG:

```text
width in inches  = pixel width / 300
height in inches = pixel height / 300
```

The exported PNG retains transparency and includes PNG pHYs physical-resolution metadata. Export size and memory use depend on the browser and available device resources.

## Privacy

All image processing happens locally in the browser. The application does not upload artwork to a server. The interface language preference is saved in browser local storage.

## Browser support

A recent browser with support for HTML Canvas, Pointer Events, ResizeObserver, modern JavaScript, and PNG downloads is recommended. Clipboard paste, local file access, and download behavior may vary between browsers.

## License

This project is licensed under the [License](LICENSE).
