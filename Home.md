# MooshieUI Wiki

MooshieUI is a beginner-friendly interface for image, video, music and 3D generation through [ComfyUI](https://github.com/comfyanonymous/ComfyUI), with optional image generation through the NovelAI API using your own key. It hides node-graph complexity behind a guided UI. It runs two ways:

- **Desktop app** via Tauri (Windows, Linux and Apple Silicon macOS releases)
- **Browser/server mode** via a built-in web server (LAN/Docker friendly, mobile UI included)

## Start here

- [[Installation]] - one-click setup, Docker, remote ComfyUI, macOS
- [[Generation Basics]] - image modes, pause/continue, queue, dimensions and sampling controls
- [[Prompting Guide]] - Prompt Chunks, random syntax, Style Creator, Artist Styles, scheduling and autocomplete
- [[Prompt Assistant]] - write, edit or polish prompts with a local or external LLM

## Features by area

- [[NovelAI Backend]] - personal API keys, characters/references, face detailing, Director Tools, Enhance and Anlas estimates
- [[Video Generation]] - the MiniMax H3 video mode, shot timeline, player and export
- [[Music Generation]] - YuE2 songs, lyric writing, playlists, shared playback and manual lyric timing
- [[Image to 3D]] (experimental) - turn one image into a textured mesh (Pixal3D) or a Gaussian splat (Idol)
- [[Image Edit Mode]] - Qwen Image Edit/Edit Plus, Flux.1 Kontext and Anima ReStyler
- [[Upscaling and Face Fix]] - tiled diffusion upscaling, guidance nodes, face detailer
- [[ControlNet and Style Transfer]] - structural guidance and reference-image style transfer
- [[Inpainting and the Canvas Editor]] - multi-layer canvas, mask painting, staging strip
- [[Compare Grid]] - XYZ-style parameter sweeps with stitched output
- [[Image Comparison]] - A/B viewer with slider, fade, difference and side-by-side modes
- [[Models and the Model Hub]] - smart model detection, CivitAI/HuggingFace browser, model manager
- [[Gallery and Metadata]] - image/video saving, PNG/JXL/WebP and NovelAI metadata, drag-drop remix
- [[Server, LAN and Multi-User]] - hosting MooshieUI for phones and other machines, roles and auth
- [[Settings and Accessibility]] - categorized Settings, notifications, retention, 12 languages and accessibility
- [[FAQ]]

## Notes on this wiki

Krea 2 uncensored mode (uncensored text encoder plus refusal-reduction LoRA, with a one-time upgrade notice) and NovelAI's 2x upscale are documented for **v2.3.18**. Gallery recycle bin deletes, Krea 2 Turbo step picker, Wulver detection, Prompt Assistant prose mode and Anima painterly textures are documented for **v2.3.12**. Gallery delete confirmation, touch-screen tile actions and favourite artist preview toggles are documented for **v2.3.11**. Prompt enhancer sessions, Anima fine-tunes and macOS releases are documented for **v2.3.9**. Style Creator favourites, Video navigation and gallery LoRA restoration cover v2.3.7. Music, prompting and runtime updates cover v2.3.6. Controls and supported workflows depend on the selected backend and model. NovelAI provides txt2img, img2img and inpainting; Image Edit, video, music and pause/continue use ComfyUI. Apple Silicon DMGs ship with every release since v2.3.9 and are user-tested rather than fully qualified on hardware.

For technical references see the [documentation index](https://github.com/Mooshieblob1/MooshieUI/blob/main/docs/README.md). Contributor/build instructions live in [CONTRIBUTING.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/CONTRIBUTING.md) and [push-instructions.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/push-instructions.md); version history lives in [CHANGELOG.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/CHANGELOG.md).
