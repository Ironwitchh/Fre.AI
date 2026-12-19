# Architecture

FreAI is a static web page plus a reverse proxy in front of a LocalAI engine. This document describes exactly what the code in this repository does.

## Components

| Component | Where | Role |
|---|---|---|
| UI | `web/index.html` | One HTML file with inline CSS and JavaScript. No dependencies, no build. |
| `app` service | `nginx:alpine`, container `freai-app` | Serves the UI on host port 8080 and proxies `/api/` to the engine. |
| `engine` service | `localai/localai:latest-aio-cpu`, container `freai-engine` | OpenAI-compatible API that runs models from `./models`. Not published on a host port. |

`app` has `depends_on: engine`, so the engine container starts first (this does not wait for the engine to be ready, which is why the UI polls).

## Request routing

nginx (`nginx.conf`):

- `location /` serves files from `/usr/share/nginx/html` (the mounted `web/` folder), falling back to `/index.html`.
- `location /api/` does `proxy_pass http://engine:8080/;`. Because the target ends with a slash, `/api/v1/models` becomes `/v1/models` on the engine, and `/api/video` becomes `/video`.
- `proxy_buffering off` lets streamed chat responses through without delay. `proxy_read_timeout 1800s` allows 30 minute generations. `client_max_body_size 50m` caps request bodies.

UI endpoints used:

| Action | Request |
|---|---|
| List models | `GET <base>/models` |
| Chat | `POST <base>/chat/completions` with `{model, messages, stream:true}` |
| Image | `POST <base>/images/generations` with `{model, prompt, size, response_format:"b64_json"}` |
| Video | `POST /api/video` with `{model, prompt, width, height, response_format:"b64_json"}` (always local) |
| Audio | `POST <base>/audio/speech` with `{model, input, voice?}`, response read as a blob |

`<base>` is `/api/v1` for local, or the provider's Base URL.

## UI internals (`web/index.html`)

- **Tabs**: buttons in `<nav>` carry `data-t`; clicking one toggles the `active` class on that button and the matching `<section>`.
- **Settings state**: `cfg = {prov, base, key}`, loaded from `localStorage.freai` (JSON) at startup and written by **Save & Load Models**. All storage access is wrapped in `try/catch`, so the page still works if storage is blocked.
- **Provider table**: `PROVIDERS` holds each provider's default base URL and flags (`img`, `aud`) saying whether images and audio may be sent to it. Only `local` and `openai` have the flags.
- **Routing (`target(kind)`)**: chat always uses the selected provider. Image and audio use it if the provider has the flag or the provider is `custom`. Video never uses it. Anything else resolves to the local engine with no key.
- **Headers (`headers(t)`)**: always `Content-Type: application/json`. With a key: Anthropic gets `x-api-key`, `anthropic-version: 2023-06-01` and `anthropic-dangerous-direct-browser-access: true`; every other provider gets `Authorization: Bearer <key>`.
- **Model discovery (`loadModels`)**: lists local models always (errors ignored), and the provider's models when a provider is selected. It updates the status dot and label, and if nothing responded it schedules itself again in 5 seconds. Each `select.model` is filled from the list belonging to its feature's target. Names matching a per-kind regex are listed first (image: stable, sd, flux, diffus, dream, image, sdxl; video: ltx, wan, video, cogvideo, hunyuan; audio: tts, piper, kokoro, bark, voice, speech, coqui; chat: names that match none of these). The remaining models still appear after them.
- **Chat**: the `history` array is appended to on each turn and sent whole. The response body is read as a stream, split into `data:` lines, and each `choices[0].delta.content` chunk is appended to the reply bubble. On error the pending bubble and the last user message are removed. Text is inserted with `textContent` (no Markdown rendering, no HTML injection).
- **Image / video**: results are read as `b64_json` and turned into a data URL (`image/png`, `video/mp4`), falling back to a `url` field if present.
- **Audio**: the response is turned into an object URL for an `<audio>` element.
- **Busy state**: `busy(btn, on)` disables the button and shows "Working…".

## Security notes

- The engine has no host port, so it is reachable only through nginx. nginx itself has no authentication.
- The API key lives in `localStorage` in plain text and is sent from the browser straight to the provider.
- Anthropic requests use the `anthropic-dangerous-direct-browser-access` header, which Anthropic requires for direct browser calls. It signals that the key is exposed to the browser, so use a key you can revoke.
