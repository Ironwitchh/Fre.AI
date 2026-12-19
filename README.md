<div align="center">

<img src="assets/banner.svg" alt="FreAI" width="100%">

# FreAI

### Your own AI studio. Free. Private. On your machine.

**Chat, images, video and voice in one lightweight web app, backed by a local open-source engine, with optional paid APIs.**

[![License: MIT](https://img.shields.io/badge/License-MIT-7c5cff.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-22d3ee.svg)](CONTRIBUTING.md)
[![Good first issues](https://img.shields.io/badge/good%20first%20issues-ready-30a46c.svg)](#roadmap)

</div>

---

## Table of contents

1. [Overview](#overview)
2. [Features](#features)
3. [How it works](#how-it-works)
4. [Requirements](#requirements)
5. [Installation and running](#installation-and-running)
6. [Configuration](#configuration)
7. [Usage walkthrough](#usage-walkthrough)
8. [Project structure](#project-structure)
9. [Troubleshooting and FAQ](#troubleshooting-and-faq)
10. [Roadmap](#roadmap)
11. [Contributing](#contributing)
12. [Credits](#credits)
13. [License](#license)

More detail lives in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## Overview

Generative-AI tools usually mean several tabs, several subscriptions and prompts stored on someone else's server. FreAI puts four common tasks (chat, text-to-image, text-to-video and text-to-speech) behind one small web interface.

FreAI is made of two pieces:

- **The UI**: a single static file, `web/index.html`, written in plain HTML, CSS and vanilla JavaScript. There is no build step, no framework and no `node_modules`.
- **The engine**: [LocalAI](https://github.com/mudler/LocalAI), run as a Docker container. It exposes an OpenAI-compatible HTTP API and runs open-source models on your own hardware.

Both are started together by `docker-compose.yml`, and an nginx container serves the UI and forwards API calls to the engine. When you want a hosted model (OpenAI, OpenRouter, Anthropic, Groq, DeepSeek or any OpenAI-compatible endpoint), you paste an API key in the browser and keep working in the same app.

FreAI has no accounts, no telemetry code and no backend of its own. Everything it stores is your browser's `localStorage` (the provider settings) and the model files in `./models`.

## Features

### Chat

- Streaming chat: replies appear token by token as the server sends them (Server-Sent Events, `stream: true`).
- Multi-turn conversation: the whole conversation so far is sent with each request, so the model sees the earlier messages. History is held in memory only. Reloading the page clears it.
- Model picker listing every model reported by the active provider. Names that do not look like image, video or audio models are listed first.
- Keyboard: Enter sends, Shift+Enter inserts a new line.
- Errors (HTTP status and response body) are shown below the input. A failed request is removed from the conversation so you can retry.
- Works with local models (llama.cpp based models such as Llama, Qwen, Gemma, depending on what you install) or with any chat provider you configure.

### Image

- Text-to-image through the OpenAI-style `/v1/images/generations` endpoint.
- Size presets: 512x512, 768x768, 1024x1024, 576x1024 (portrait) and 1024x576 (landscape).
- The result is shown inline and can be saved with a download link (`freai.png`).
- Runs locally (for example Stable Diffusion or Flux models installed in the engine) or on OpenAI when OpenAI is the selected provider. Providers other than OpenAI, custom endpoints excepted, fall back to the local engine for images.

### Video

- Text-to-video through the engine's `/video` endpoint, with prompt, width and height.
- Size presets: 512x512, 768x512 and 512x768 (vertical).
- The result plays inline (controls, autoplay, loop) and can be downloaded as `freai.mp4`.
- Always runs on the local engine, whatever provider is selected. It needs a video-capable model (for example LTX or Wan) and in practice a GPU. Generation can take several minutes, and the proxy allows up to 30 minutes per request.

### Audio (text-to-speech)

- Text-to-speech through the OpenAI-style `/v1/audio/speech` endpoint.
- Pick a voice model and optionally type a voice name. If the field is empty, no `voice` parameter is sent and the model's default is used.
- The audio plays inline and can be downloaded (`freai.wav`).
- Runs locally (for example Piper or Kokoro voices) or on OpenAI when OpenAI is the selected provider.

### Bring your own API

- Providers in the menu: FreAI Local, OpenAI, OpenRouter, Anthropic Claude, Groq, DeepSeek, and Other (any OpenAI-compatible base URL).
- The base URL is prefilled per provider and can be edited.
- Anthropic requests are sent with the `x-api-key`, `anthropic-version` and `anthropic-dangerous-direct-browser-access` headers. All other providers get a standard `Authorization: Bearer <key>` header.
- Routing per feature is automatic. See [Configuration](#configuration) for the exact table.
- The key is saved in this browser's `localStorage` and sent only to the provider you selected. It is never sent to the local engine.

### Engine status indicator

The header shows a dot and a label. Red means no models could be listed yet. Green means the engine (or provider) answered. While nothing responds, the UI retries every 5 seconds, so you can open the page while the engine is still starting.

## How it works

```
 Browser (web/index.html)
    |
    |  same origin: http://localhost:8080
    v
 nginx container "freai-app"  (port 8080 -> 80)
    |-- /            serves web/index.html
    |-- /api/*  ---> proxy to http://engine:8080/*   (Docker network only)
                          |
                          v
                 LocalAI container "freai-engine"
                 runs models stored in ./models

 Browser --(only if you chose a paid provider, and only for features it supports)--> provider API
```

1. `docker compose up` starts two containers: `engine` (LocalAI) and `app` (nginx).
2. nginx serves `web/` as static files and rewrites `/api/...` to the engine, so the browser talks to one origin and no CORS setup is needed for local calls.
3. The engine is not published on a host port. It is reachable only through nginx.
4. On load, the page calls `GET /api/v1/models` and fills the model menus from the response.
5. Each generation is a `POST` from the browser. For local use it goes to `/api/v1/...`. With a paid provider it goes straight from the browser to that provider's URL.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the request routing and the page's internals.

## Requirements

| Item | Needed for | Notes |
|---|---|---|
| Docker with Docker Compose v2 (Docker Desktop on Windows/macOS, Docker Engine plus the compose plugin on Linux) | Running FreAI as shipped | The only required software. |
| A modern browser | Using the UI | Needs `fetch`, streaming response bodies and `localStorage`. |
| Free disk space | Models | The first launch downloads starter models, described in the project as "a few GB". Extra models need more. |
| NVIDIA GPU, current driver and the NVIDIA Container Toolkit | GPU acceleration, practical video generation | Optional for chat, image and audio. Video generation is documented as needing a GPU. |
| API key from a provider | Paid providers | Optional. |

The default image is `localai/localai:latest-aio-cpu`, which runs on CPU. Expect CPU image generation to be slow and larger chat models to be slow.

## Installation and running

### Option A: Docker (recommended)

```bash
git clone https://github.com/Ironwitchh/Fre.AI.git
cd Fre.AI
docker compose up -d
```

Then open **http://localhost:8080**. Wait for the status dot to turn green. The first start downloads starter models, which takes a while.

Useful commands:

```bash
docker compose logs -f engine      # watch model downloads and engine output
docker compose ps                  # check both containers are running
docker compose restart             # restart both services
docker compose down                # stop and remove the containers (models/ is kept)
docker compose pull && docker compose up -d   # update the engine and nginx images
```

Both services use `restart: unless-stopped`, so they come back after a reboot unless you stopped them yourself.

### Enabling an NVIDIA GPU

Install the NVIDIA driver and the NVIDIA Container Toolkit, then edit `docker-compose.yml`:

1. Change the engine image to `localai/localai:latest-aio-gpu-nvidia-cuda-12` (the compose file already has a comment pointing at this).
2. Add this block under the `engine` service:

```yaml
    deploy:
      resources:
        reservations:
          devices: [{ driver: nvidia, count: all, capabilities: [gpu] }]
```

3. Apply it with `docker compose up -d`.

### Option B: Without Docker

The repository does not ship a non-Docker launcher, and there is no desktop app yet (it is on the roadmap). If you do not want Docker, you can reproduce the same layout by hand. This is not tested in the repository, so treat it as a sketch:

1. Install and start LocalAI natively (see the [LocalAI documentation](https://localai.io)) with its API on a port of your choice and a models directory of your choice.
2. Serve `web/` with any web server that (a) serves `index.html` for unknown paths and (b) proxies `/api/` to the LocalAI root, stripping the `/api/` prefix. `nginx.conf` is the reference for this. The UI expects the engine at `/api/v1` on the same origin.
3. Alternatively, use only a paid provider: serve `web/` with any static server, open the **API** tab, choose a provider and paste a key. Chat, and image/audio on OpenAI, work without the local engine. Without the `/api/` proxy the local engine is unreachable and video will not work. The provider's CORS rules apply when the browser calls it directly.

### Adding models

- Browse the engine's gallery at `http://localhost:8080/api/browse` and install from there.
- Or place model files in the `models/` directory next to `docker-compose.yml` (it is mounted into the container as `/models`). They appear in the model menus after you reload the page or click **Save & Load Models**.
- `models/` is listed in `.gitignore`, so downloaded models are never committed.

Check each model's license before commercial use.

## Configuration

FreAI has no `.env` file and no config file of its own. Settings live in three places. The full reference is in [docs/CONFIGURATION.md](docs/CONFIGURATION.md). This is the summary.

### docker-compose.yml

| Setting | Default | Meaning |
|---|---|---|
| `engine.image` | `localai/localai:latest-aio-cpu` | LocalAI image. Use `latest-aio-gpu-nvidia-cuda-12` for NVIDIA GPUs. |
| `engine.volumes` | `./models:/models` | Host folder where models are stored. |
| `engine.environment: MODELS_PATH` | `/models` | Where LocalAI looks for models inside the container. Keep it in sync with the volume. |
| `app.ports` | `8080:80` | Host port for the UI. Change the left number to use another port, for example `3000:80`. |
| `app.volumes` | `./web` and `./nginx.conf`, both read-only | The UI files and the proxy config. |

### nginx.conf

| Setting | Value | Meaning |
|---|---|---|
| `client_max_body_size` | `50m` | Largest request body the proxy accepts. |
| `location /` | static files, fallback to `index.html` | Serves the UI. |
| `location /api/` | proxy to `http://engine:8080/` | Forwards to the engine and strips `/api`. |
| `proxy_read_timeout` | `1800s` | Allows up to 30 minutes for slow generations such as video. |
| `proxy_buffering` | `off` | Needed so streamed chat tokens arrive immediately. |

### In the browser (the API tab)

| Field | Meaning |
|---|---|
| AI provider | One of Local, OpenAI, OpenRouter, Anthropic, Groq, DeepSeek, Other. |
| Base URL | Provider endpoint. Prefilled when you pick a provider. Trailing slashes are removed on save. |
| API Key | Stored in `localStorage` under the key `freai`, together with the provider and base URL. |

### Setting up a paid provider

1. Create an API key in the provider's dashboard.
2. Open FreAI, go to the **API** tab and choose the provider.
3. Leave the prefilled Base URL, or edit it (for an "Other" provider, enter the OpenAI-compatible base URL including the version segment such as `/v1`).
4. Paste the key and click **Save & Load Models**.
5. The status line should read `<provider> · N models`. If it shows 0 or an error appears under the button, see [Troubleshooting](#troubleshooting-and-faq).

Prefilled base URLs:

| Provider | Base URL |
|---|---|
| FreAI Local | `/api/v1` |
| OpenAI | `https://api.openai.com/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| Anthropic Claude | `https://api.anthropic.com/v1` |
| Groq | `https://api.groq.com/openai/v1` |
| DeepSeek | `https://api.deepseek.com/v1` |
| Other | empty, you provide it |

### What each provider is used for

| Provider | Chat | Image | Audio | Video |
|---|---|---|---|---|
| Local | local | local | local | local |
| OpenAI | OpenAI | OpenAI | OpenAI | local |
| OpenRouter | OpenRouter | local | local | local |
| Anthropic | Anthropic | local | local | local |
| Groq | Groq | local | local | local |
| DeepSeek | DeepSeek | local | local | local |
| Other | your endpoint | your endpoint | your endpoint | local |

A feature that falls back to local needs a matching local model installed, and it sends no key.

## Usage walkthrough

### Chat

1. Open the **Chat** tab.
2. Choose a model in the **Model** menu.
3. Type a message and press Enter (or click **Send**).
4. The reply streams into the log. Continue the conversation. Earlier turns are included automatically.
5. To start over, reload the page.

### Image

1. Open the **Image** tab and describe the picture in **Image prompt**.
2. Choose a model and a size.
3. Click **Generate Image**. The button shows "Working…" while the request runs.
4. The image appears below. Click the download link to save `freai.png`.

### Video

1. Make sure a video model is installed in the engine (for example LTX or Wan from the gallery) and that you have a GPU.
2. Open the **Video** tab, write a prompt, choose a model and a size.
3. Click **Generate Video** and wait. It can take several minutes.
4. The video plays inline. Use the download link for `freai.mp4`.

### Audio

1. Open the **Audio** tab and type the text to speak.
2. Choose a voice model. Optionally enter a voice name in **Voice**, which is passed to the model as `voice`.
3. Click **Generate Audio**. The audio autoplays, with a download link (`freai.wav`).

### API tab

Select a provider, set the Base URL and key, then **Save & Load Models**. Choose **FreAI Local** again to return to fully local operation.

## Project structure

```
Fre.AI/
├── assets/
│   ├── banner.svg            README banner
│   └── social-preview.png    GitHub social preview image
├── docs/
│   ├── ARCHITECTURE.md       request routing and UI internals
│   └── CONFIGURATION.md      every setting in detail
├── web/
│   └── index.html            the entire UI (HTML, CSS, JavaScript)
├── docker-compose.yml        engine (LocalAI) and app (nginx) services
├── nginx.conf                static hosting plus /api proxy
├── CONTRIBUTING.md
├── LICENSE                   MIT
└── .gitignore                ignores models/ and .DS_Store
```

`models/` is created on first run and holds downloaded models. It is not tracked by git.

## Troubleshooting and FAQ

**The status dot stays red ("engine not ready").**
The engine is probably still starting or downloading models. Run `docker compose logs -f engine`. The page retries every 5 seconds on its own. Also check `docker compose ps` to make sure both containers are up.

**Port 8080 is already in use.**
Edit `docker-compose.yml` and change `"8080:80"` to another host port such as `"3000:80"`, then `docker compose up -d` and open that port.

**Chat, image, video or audio generation fails with a message like "Cannot read properties of null (reading 'value')".**
This is a known bug in the current `web/index.html`. The helper that reads the selected model queries `select.models`, but the menus use the class `model`, so the lookup returns nothing. The fix is a one-word change in the `model` helper (use `select.model`). Until it is merged, generation requests cannot run. Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

**The model menus are empty.**
No models were reported. For local use, wait for the engine to finish its first download, or add models (see [Adding models](#adding-models)). For a paid provider, check the key and the error under **Save & Load Models**.

**"Failed to load provider models" appears.**
The key may be wrong, the Base URL may be missing its version segment, or the provider blocks direct browser requests (CORS). Check the browser's developer console network tab.

**A 4xx or 5xx error appears under a button.**
The message shows the HTTP status and the server's response body. Typical causes are a model that is not installed, a model of the wrong type for the tab, or an invalid key.

**Video fails.**
Video always runs on the local engine. Make sure a video model is installed, a GPU image is in use, and the request has enough time (timeout is 30 minutes). Large generations can also exceed memory.

**Images or audio on OpenRouter, Anthropic, Groq or DeepSeek use local models. Why?**
FreAI only routes images and audio to OpenAI (and to a custom endpoint). For other providers those tabs stay local so you do not call an endpoint that lacks them.

**Is my API key safe?**
It is stored in your browser's `localStorage` in plain text and sent only to the provider you selected, in the request headers. Anyone with access to your browser profile can read it, and a shared or public deployment of the UI would expose it to every user of that browser. Use FreAI on a machine you trust.

**Is my data private?**
With the Local provider, prompts and outputs stay on your machine. With a paid provider, chat prompts (and image and audio prompts on OpenAI or a custom endpoint) go to that provider and are subject to its policy.

**Does chat remember past sessions?**
No. History is kept in memory for the current page only.

**Can I use FreAI from another device on my network?**
The app container publishes port 8080 on all interfaces, so other devices can usually reach `http://<your-ip>:8080` if your firewall allows it. There is no authentication, so only do this on a network you trust.

**How do I update?**
`git pull` for the UI and config, and `docker compose pull && docker compose up -d` for newer engine and nginx images.

**How do I uninstall?**
`docker compose down`, then delete the project folder. Delete `models/` to reclaim disk space.

## Roadmap

These items are ideas, not shipped features. Pick one, open an issue to claim it and send a pull request.

**Good first issues**
- [ ] Fix the `select.models` selector bug described above
- [ ] Dark/light theme toggle
- [ ] Prompt history per tab (saved in localStorage)
- [ ] Copy button on chat replies and Markdown rendering
- [ ] Image gallery of past generations
- [ ] Translations (i18n): Indonesian, Spanish, Portuguese, Hindi and more

**Intermediate**
- [ ] Image-to-image and inpainting tab
- [ ] Speech-to-text (Whisper) so you can talk to the chat
- [ ] Chat with your PDFs and documents (RAG)
- [ ] One-click model installer inside the UI

**Big ideas**
- [ ] Pipeline mode: script, images, voice-over and finished video in one click
- [ ] Music generation tab (ACE-Step)
- [ ] Desktop app (Tauri or Electron) with no Docker needed
- [ ] Mobile-friendly PWA

Have a better idea? [Open an issue](https://github.com/Ironwitchh/Fre.AI/issues/new).

## Contributing

Contributions of every kind are welcome: code, docs, bug reports, translations and design.

1. Fork and clone the repository.
2. Run `docker compose up -d`. The `web/` folder is mounted read-only into nginx, so edit `web/index.html` and refresh the browser. That is the whole development loop.
3. Open a pull request with a short description (screenshots help).

Keep changes dependency-free (no frameworks or build tools in `web/`), and never commit API keys or model files. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist.

## Credits

FreAI stands on the shoulders of [LocalAI](https://github.com/mudler/LocalAI) (MIT) by Ettore Di Giacinto and contributors, plus llama.cpp, stable-diffusion.cpp, diffusers, Piper and the open-model community. Each model you download carries its own license.

## License

MIT, copyright 2026 Roni Setiyawan. See [LICENSE](LICENSE).
