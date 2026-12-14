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
- Configure Pure Color and light/dark density behavior
- Render round, square, or diamond dots, or **Transparent holes** (artwork with cut-out holes, adjustable hole size and transparency)
- **CMYK screening**: four separate plates (C 15°, M 75°, Y 0°, K 45°) merged into one transparent PNG, best for light shirts
- **Colour adjustments**: temperature, tint, vibrance, contrast, one-click "Vivid"
- **Line & edge preservation** (Sobel edge detection) so outlines and text stay crisp on top of the dots
- **Knockout by shirt colour**: remove black *or* white with an adjustable tolerance, plus an edge shrink (anti-halo)
- **White underbase** layer with adjustable choke, live preview simulation, and separate PNG download
- **Gang sheet editor** for DTF rolls (default 58 × 300 cm at 300 DPI): add designs, drag, resize, duplicate, rotate, mirror, auto-arrange, mirrored export, and download the used length or the full roll
- **LPI** field and quick chips (35/45/55/65) tied to cell size, DPI, and print size
- **Colour separation for manual screen printing (sablon)**: spot-colour films (2–8 colours, editable palette, trapping) or four CMYK halftone films; one black film per colour, optional mirror, registration marks + label, white or transparent background, per-film download or everything as a ZIP
- **Basic / Advanced mode** that hides technical controls for quick work
- **Colour-removal modes** (pure colour / standard / deep shadows) with an adjustable reach
- **Sharpening** (off / light / medium) and **Glue protection** (crisp alpha, removes stray specks)
- **Before/after compare** slider and a **front/back shirt mockup** with real-size placement
- DPI chips (150 / 300 / 600) and an A3+ size chip
- Undo and **Redo** (Ctrl+Z / Ctrl+Y) with a memory-aware history depth
- Preview on transparent, preset, or custom shirt colors
- Set print dimensions in pixels, centimeters, or inches
- Export a transparent PNG with 72–1200 DPI metadata
- Use the interface in Indonesian or English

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
- **Retro**: large solid dots (cell 7, minimum dot 2.0, pack 75%, 45° screen)
- **Coarse**: large, widely spaced dots

Presets are full profiles: they set every halftone control (cell, minimum dot, angle, saturation, brightness, keep-colours, strength, packing, dot style, holes, pure colour, knockout) and reset the new colour, edge, shrink, and screen-type controls. Cell sizes scale with the source dimensions so density stays consistent across image sizes. The default is **Standard** (cell 4, minimum dot 1.0, 45°, 100% / 100%, keep colours on, strength 50%, packing 40%, black knockout on).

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
- **Knockout (shirt colour)**: None / Black / White, with a tolerance slider; **Edge shrink** erodes the silhouette by a few pixels to avoid halos
- **Screen type**: Single angle or CMYK (4 angles). CMYK disables keep-colours, dot style, strength, packing, edge and angle controls
- **Colour adjustments**: temperature, tint, vibrance, contrast; **Vivid** applies a quick punchy profile
- **Line & edge preservation**: 0–100%, draws detected edges solid over the dot mask
- **LPI**: lines per inch = DPI / (cell size × scale). Type an LPI to set the cell size, or use the 35 / 45 / 55 / 65 chips
- **Basic / Advanced**: Basic keeps presets, cell size, saturation, brightness, keep-colours, knockout, sharpening and shirt colour; Advanced shows everything. The choice is remembered.
- **Colour-removal mode**: *Pure colour* removes only (near-)exact black or white; *Standard* removes within the reach slider; *Deep shadows* also fades dark (or light) shadows beyond the reach for a softer shirt blend
- **Sharpening**: unsharp mask before the halftone (light / medium). It improves apparent edge crispness but cannot add detail
- **Glue protection**: makes the silhouette alpha crisp and removes specks smaller than about 1 print px, so adhesive powder does not stick to empty areas
- **Dot style**: Solid dots or Transparent holes (hole size, hole transparency)

## Colour separation (screen printing / sablon manual)

Open **Colour separation (screen printing)** to produce one film per ink colour:

- **Spot colours:** the app finds 2–8 dominant colours (editable swatches) and assigns every pixel to its nearest colour. Each film is solid black where that colour prints. **Trapping** grows lighter colours slightly under darker ones so small misregistrations do not leave gaps. Print from light to dark.
- **CMYK:** four halftone films (C 15°, M 75°, Y 0°, K 45°) using the cell size, minimum dot and colour adjustments from the halftone panel.
- Options: mirrored film, registration marks with a film label (e.g. `#EE0F0D  3/4`), white or transparent background.
- Films use the print size and DPI from step 03. Download one film, or **all films as a ZIP**. Shirt-colour knockout, sharpening and glue protection apply here too.

## White underbase

Turn on **Simulate white underbase** to preview the white layer under the colour layer on any shirt colour. **Choke** shrinks the white silhouette so no white ink shows past the colour edge. **Download white underbase** exports the white layer as a PNG at the selected print size and DPI. When **Trim transparent edges** is on, the colour and white files are trimmed to the same box, so they register exactly.

## Compare and mockup

**Compare before/after** shows the original on the left and the halftone on the right of a draggable divider. **Shirt mockup** places the design on a front or back T-shirt at true size (chest ≈ 52 cm) in the selected shirt colour and warns when the design is larger than the print area.

## Gang sheet

Open **DTF gang sheet** to lay out several designs on one roll:

1. Set roll width, roll length, and DPI (default 58 × 300 cm, 300 DPI).
2. **Add current design** (uses the current halftone and print size) or **Add other PNG** (several files at once).
3. Drag to move; drag the square at the bottom-right corner to resize. Arrow keys nudge (Shift = 1 cm), Delete removes.
4. Use Duplicate, Rotate 90°, Mirror X, Center X, or **Auto-arrange** (shelf packing).
5. Optionally tick **Export mirrored**, then download the **used length** or the **full roll**.

A full 58 × 300 cm roll at 300 DPI is about 242 megapixels and may fail in some browsers; the used-length export is the safer choice.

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
- `Ctrl+Y` or `Ctrl+Shift+Z`: redo
- In the gang sheet: arrows nudge, `Delete` removes, `Esc` closes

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
