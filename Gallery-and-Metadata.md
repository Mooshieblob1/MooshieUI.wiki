# Gallery and Metadata

## Gallery

- **Persistent** - every generated image is saved to disk and available across sessions. Metadata is stored in SQLite, not by scanning directories.
- **Thumbnail grid** - responsive, sortable by date.
- **Lightbox** - click any image for full size: scroll-wheel zoom at the cursor, double-click to reset, Escape or click-outside to close. The metadata panel includes how long the image or video took to generate.
- **Image management** - rename, delete, copy to clipboard, and upscale from the gallery.
- **Video actions** - hover a still image for **Make video** (send it to a new video generation as the first frame) or **Add as video reference** (add it to the reference slots). See [[Video Generation]].
- **Compare** - hold any two images against each other in a slider, fade, difference or side-by-side view. See [[Image Comparison]].
- **Mode labels** - each image shows whether it came from txt2img, img2img, or inpainting.
- **Show Generation Time** - a checkbox in the gallery toolbar that displays each item's generation time directly on the grid and details view, instead of only on hover.

In hosted/multi-user mode each user has an isolated gallery. Images auto-delete after 7 days as a safety net against unbounded disk growth on shared servers; if you are the only person using this server (for example, connecting to your own home PC over Tailscale), enable **Never auto-delete gallery images** in Settings > Gallery to keep images indefinitely.

## Save format

**Format** in the sampler settings picks how generated images are written to disk.

| Format | Notes |
|--------|-------|
| **PNG** | The standard, widest support. |
| **JXL** | JPEG XL, lossless and roughly 40% smaller than PNG, with metadata in a SwarmUI-compatible XMP box. Not every viewer opens it. |
| **WebP** | Lossless (VP8L), smaller than PNG, and openable by any browser, phone or image viewer, so it suits images headed somewhere outside the app. |

WebP has no 16-bit mode, so choosing it locks **Bit Depth** to 8-bit and the 16-bit button explains why. Exporting a WebP out of the gallery keeps the original file rather than converting it.

## Metadata embedding

Generation parameters are embedded into your saved images so they can be read back later.

- **PNG text chunks** - standard tEXt metadata, and UTF-8 iTXt when the prompt contains characters tEXt cannot hold (Japanese, Chinese, Korean, emoji). Reading also handles iTXt and compressed zTXt, so images written by other tools that use them are not treated as having no metadata.
- **Stealth alpha** - parameters can also be hidden in the least-significant bits of the alpha channel, readable client-side without a server round-trip. It works with PNG and with lossless WebP.
- **JPEG XL (JXL)** - metadata goes in a SwarmUI-compatible XMP box.
- **WebP** - parameters are stored as an EXIF UserComment following the A1111 convention, so exiftool, CivitAI and the usual web UIs read them back.

## Drag-and-drop remix (metadata import)

Drag or paste a previously generated image into MooshieUI and it reads the embedded metadata and populates all your generation settings from it. It understands SwarmUI JSON (`sui_image_params`) and falls back to A1111-style text. PNG is parsed client-side with no server round-trip; other formats are read by the app.

This pairs well with image interrogation (see [[Prompting Guide]]) when you want to recover a prompt from an image that has no embedded metadata.
