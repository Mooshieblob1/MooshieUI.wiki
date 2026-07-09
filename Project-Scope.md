# Project Scope

This page summarizes what MooshieUI is and is not. Use it to judge whether a
feature or change fits the project before writing code.

## What MooshieUI is

- A desktop (Tauri) and browser front-end for running local image generation
  through ComfyUI, focused on a fast, friendly, single-user experience.
- A polished UI over generation workflows: prompt building, generation
  settings, gallery management, model hub, and related in-app tooling.
- Cross-platform (Windows, macOS, Linux) and dual-mode (native desktop app and
  an embedded browser server), sharing one codebase.
- Localized (i18n across all supported locales) and accessible (a11y).

## What MooshieUI is not

- Not a ComfyUI replacement or a general node-graph editor. It orchestrates
  ComfyUI; it does not reimplement it.
- Not a multi-tenant or hosted SaaS product. It targets a single user's machine
  (or their own self-hosted browser instance).
- Not a model training or dataset-management tool.
- Not a general-purpose image editor beyond the specific in-app editing features
  already shipped.
- Not a plugin marketplace or arbitrary third-party extension host.

`SCOPE.md` in the repository is the authoritative version of this charter.
