# Prompt Assistant

MooshieUI ships a local LLM (a llama.cpp GGUF server) that helps you write prompts. It runs on your own machine, so prompts are not sent to any external service.

## What it does

- **Enhance** - rewrites and improves your existing prompt.
- **Compose** - generates a prompt from a plain-language description. You choose a length (short, medium, or detailed) and whether to include artist tags.

## How it runs

- The assistant starts a local llama.cpp server on demand.
- It is hardware-aware: it offloads layers to the GPU when there is room and falls back to CPU if ComfyUI is already using your VRAM.
- An idle watchdog stops the server automatically when it has not been used for a while, freeing memory.

## External LLM endpoint

If you'd rather not use the bundled local model, turn on **External LLM endpoint** in Settings and pick a **Provider**:

- **Anthropic (Claude)**
- **OpenAI**
- **xAI (Grok)**
- **OpenRouter**
- **Self-hosted (OpenAI-compatible)** for LM Studio, Ollama, vLLM, and anything else that speaks the OpenAI chat API.

The hosted providers come with their base URL and a default model already set, so all you add is a key. Only the self-hosted option shows an **API base URL** field. A bare base URL that omits the `/v1` path works (for example `http://localhost:11434`); the app retries at `/v1/chat/completions` automatically and also accepts a fully pasted `.../chat/completions` endpoint.

### Keys and sign-in

Paste a key into **API key** and it is saved on the machine running MooshieUI, never in the browser. Once saved the field shows **Key saved** and stays empty; pasting a new key replaces it, and **Clear** removes it. Keyless local servers need no key at all.

OpenRouter also offers **Sign in with OpenRouter**, which opens your browser, completes the sign-in, and stores the resulting key for you. Sign-in is desktop-only: in browser mode the button is replaced by a note asking for an API key instead.

### Model

**Model** is a free-text field with suggestions. **Load models** asks the endpoint for its model list and fills the suggestions; endpoints that do not publish a list still work if you type the model id yourself.

Switching provider clears the stored key and resets the base URL and model to that provider's defaults, so keys never travel from one provider to another.

## Hosted / Docker notes

- In GPU Docker builds you can point the assistant at a specific llama.cpp binary directory with the `MOOSHIEUI_LLAMA_BIN_DIR` environment variable.
- On multi-GPU hosts you may want to pin the llama server to a specific device (for example `CUDA_VISIBLE_DEVICES`) so it does not compete with ComfyUI.
- The model used by the assistant is configured by the deployment. If no assistant model is configured, a fallback tag-generation model may load instead.

## See also

- [[Prompting Guide]] for wildcards, presets, scheduling, and the rest of the prompt system.
