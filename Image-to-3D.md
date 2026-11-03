# Image to 3D

Open **3D** to turn one picture of a character or object into a 3D Gaussian splat, back side included. It runs [Idol](https://huggingface.co/speridlabs/idol) by Speridlabs (Apache 2.0), a fine-tune of TripoSplat, on the TripoSplat nodes built into ComfyUI. No custom nodes are needed. TripoSplat weights work too. Available from v2.3.33.

## Requirements

- ComfyUI v0.41 or newer. The managed ComfyUI is already new enough; for an older remote server, its operator must update it, then press **Refresh** on the 3D page.
- About 7 GB of VRAM.
- The Idol model files. When any are missing, the page lists them and offers **Download Idol**, which fetches only the missing files (about 3.8 GB when none are present) from Comfy-Org's ungated repackage. No Hugging Face token is needed. On a shared server only admins and moderators can download; other accounts see a note to ask the host.

| Folder | File |
|--------|------|
| `models/diffusion_models` | `idol_fp16.safetensors` |
| `models/clip_vision` | `dino_v3_vit_h_bf16.safetensors` |
| `models/vae` | `idol_decoder_fp16.safetensors` |
| `models/vae` | `flux2-vae.safetensors` (shared with FLUX.2 / Klein) |
| `models/background_removal` | `birefnet.safetensors` (only for Remove background) |

## Make a 3D model

1. Set the **Source image**: drop or paste an image, use **Choose file** or **From gallery**, or press **3D** on a still image in the [[Gallery and Metadata|gallery]]. Use a PNG, JPEG or WebP. One clear, centred subject on a plain background works best, and generated anime characters work well.
2. Keep **Remove background** on unless the image already has a transparent background. It cuts the subject out with BiRefNet. With it off, the image's alpha channel is the subject mask, so an opaque image becomes a full-frame subject.
3. Pick a **Detail** level: Draft, Standard, High or Maximum (131,072 to 1,048,576 Gaussians). More Gaussians are denser but not sharper, and cost memory and time.
4. Under **Advanced**, set **Steps** (default 20; Idol's reference setting is 50), **Guidance** (default 3) and **Seed** (-1 for random).
5. Press **Make 3D model**. Progress shows the queue position, then loading models, building the shape, creating Gaussians, saving and loading the result. 3D jobs never enter the image gallery or image progress.

## Viewer

The result opens in a built-in WebGL 2 viewer, in the desktop app and in browser mode. Drag to orbit, right-drag or Shift-drag to pan, scroll or pinch to zoom, and double-click (or **Reset view**) to reset. Arrow keys work when the viewer has focus. **Spin** turns the model on a turntable.

## Library and export

Finished models are kept under **Your 3D models**, per account, in this browser (like the music library), so they are not shared between devices. Give a model a **Name**, or **Delete** it.

- **Save .ply** writes the file ComfyUI produced (standard 3DGS PLY).
- **Save .splat** writes the compact format most web splat viewers open.

Both open in SuperSplat, Blender add-ons and other Gaussian splat tools. The splat uses the usual 3DGS convention (+Y down), so some tools show it upside down until you flip it. ComfyUI also keeps its own copy in `output/3d/`.
