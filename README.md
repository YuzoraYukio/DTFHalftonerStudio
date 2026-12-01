# DTF Halftoner Studio

A browser-based, print-focused halftone editor for turning artwork into vivid, DTF-ready dot patterns. **DTF Halftoner Studio** runs entirely in the browser and requires no installation or server.

## Features

- Upload PNG or other browser-supported images
- Paste images directly from the clipboard
- Drag-and-drop artwork into the workspace
- Remove a matching background using the magic-wand-style color tool
- Apply vintage grunge, dust, noise, and vertical scratch textures
- Erase areas with adjustable brush sizes
- Undo edits or restore the original image
- Adjust cell size, minimum dot size, screen angle, saturation, and contrast
- Switch between fine, standard, retro, and coarse presets
- Use pure-color, knockout, and density modes
- Preview the result over transparent or simulated shirt colors
- Pan and zoom the preview, including touch pinch gestures
- Temporarily inspect the original artwork
- Download a transparent PNG with 300 DPI metadata

## Using the studio

1. Open `index.html` in a modern browser, or use GitHub Pages once it is enabled.
2. Upload, drag, paste, or open the built-in sample artwork.
3. Prepare the image by removing its background or applying texture.
4. Choose a quality preset, then fine-tune the halftone settings.
5. Select a shirt color to preview how the result may appear on fabric.
6. Download the final PNG.

The interface is available in Indonesian and English. Your language preference is stored in local browser storage.

## Controls

### Artwork preparation

- **Remove Background** removes pixels similar to the four-corner background colors.
- **Tolerance** controls how closely a pixel must match the detected background color.
- **Vintage / Worn Texture** adds distressing effects to the artwork.
- **Erase** removes content from the working image.
- **Pan / Zoom** moves or scales the preview.
- **Undo** restores the most recent edit.
- **Restore Original** discards preparation edits and restores the uploaded image.

### Halftone settings

- **Ultra Fine**, **Standard**, **Retro**, and **Coarse** provide quick starting values.
- **Cell size** sets the spacing between halftone dots.
- **Minimum DTF dot** limits how small visible dots can become.
- **Screen angle** rotates the halftone grid.
- **Saturation** boosts or reduces color intensity.
- **Brightness / DTF contrast** adjusts tonal contrast.
- **Pure Color** prevents colors from becoming unnecessarily muted.
- **Remove pure black** excludes near-black pixels from the dot pattern.
- **Largest dots** selects whether density emphasizes light or dark areas.

## 300 DPI export

The export is saved as a PNG and includes 300 DPI physical-resolution metadata. The displayed dimensions and physical dimensions are calculated with:

```text
width in inches = pixel width / 300
height in inches = pixel height / 300
```

The exported canvas retains transparency and is therefore suitable for overlay previews and further preparation in a print workflow.

## Running locally

No build step or package installation is required.

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

You can also open `index.html` directly in a browser.

## Privacy

All image processing happens locally in the browser. Uploaded artwork is not sent to a server by this application.

## Browser support

A recent browser with HTML canvas, Pointer Events, ResizeObserver, and modern JavaScript support is recommended. Some browsers may apply download behavior differently, especially when running from a local file.

## License

No license has been specified for this repository. Add a license file before treating the project as open source or reusing it outside its owner’s authorization.
