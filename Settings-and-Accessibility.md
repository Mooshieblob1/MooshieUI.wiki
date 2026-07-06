# Settings and Accessibility

## Persistence

Settings are saved to disk automatically and restored on next launch: generation mode, prompts, model selections, sampler/scheduler/steps/CFG/seed/dimensions, and all upscale settings. Collapsed/expanded state of the left, right, and bottom panels persists too, so your layout is restored the way you left it. In browser mode, settings also sync per user.

## Appearance and i18n

- **Languages** - 12 languages (English, German, Spanish, French, Italian, Japanese, Korean, Polish, Portuguese, Russian, Chinese Simplified, Chinese Traditional). Switch instantly in Settings -> Appearance with no restart. All keys exist in every locale; missing keys fall back to English.
- **Theme** - dark neutral palette with indigo accents.
- **Style presets** - optional Fooocus-style presets can be enabled to show in the prompt panel (off by default).

## Autocomplete settings

- Choose tag sources (Danbooru, Anima, and custom).
- Add a custom tag source by URL or file (JSON or CSV).
- Set maximum suggestions (1 to 50).
- Enable the clickable overlay to edit tag weights inline. See [[Prompting Guide]].
- **Tag spell check** - underline tags that aren't known Danbooru tags and offer "did you mean" corrections on right-click. Toggle on or off.

## Accessibility

- **Vision simulator** - apply a color-vision filter over the whole UI (none, protanopia, deuteranopia, tritanopia).
- **Help bubbles** - toggle info-tip help bubbles on or off.

Both settings persist and sync to the server.

## Connection

- Auto-connect to ComfyUI on startup.
- Status indicator (green/red dot) with the ComfyUI version number.
- Switch between local and remote ComfyUI in Settings -> Connection. See [[Installation]] for remote setup.
- A GPU status panel shows VRAM used/total and the ComfyUI process state, polled live.

## Diagnostics

- **Terminal log** (desktop) - a collapsible, resizable panel streaming live ComfyUI and app output, with separate "comfyui" and "app" tabs.
- **Notification bell** - keeps a history of success/warning/error/info messages with timestamps.
- **Log export** - logs are captured in a ring buffer and can be exported for bug reports.
- **Report a problem** - a bug icon in the left sidebar (below the connection indicator) opens a one-click report flow any time. Your note, app version, OS, and recent logs are bundled and filed as a GitHub issue for you, no GitHub account needed. Nothing is sent unless you choose to submit.
