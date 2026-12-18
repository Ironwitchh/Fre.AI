# FreAI

**A free, local AI studio** — generate images, video, audio, and chat with AI in one app. Everything runs on your own computer: offline, no subscription, your data never leaves your machine. Prefer cloud models? Plug in a paid API key instead.

| Tab | What it does |
|---|---|
| 💬 Chat | Q&A with a local LLM (streaming) |
| 🖼️ Image | Text → image (Stable Diffusion, Flux, etc.) |
| 🎬 Video | Text → video (LTX-2, Wan, etc. — needs a GPU) |
| 🔊 Audio | Text → speech (Piper, Kokoro, etc.) |
| ⚙️ API | Use a paid API: OpenAI, OpenRouter, Anthropic Claude, Groq, DeepSeek, or any OpenAI-compatible endpoint |

## Quick start

Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/Ironwitchh/Fre.AI.git
cd Fre.AI
docker compose up -d
```

Open **http://localhost:8080**. On first launch the engine downloads its starter models (several GB), so wait until the status dot turns green.

### Have an NVIDIA GPU?
In `docker-compose.yml`, change the image to `localai/localai:latest-aio-gpu-nvidia-cuda-12` and add:
```yaml
    deploy:
      resources:
        reservations:
          devices: [{ driver: nvidia, count: all, capabilities: [gpu] }]
```

### Adding models
Open the engine's model gallery at `http://localhost:8080/api/browse`, or drop model files into the `models/` folder. New models appear automatically in the app's model menus.

### Using a paid API
Open the **⚙️ API** tab, pick a provider, paste your API key, and click **Save & Load Models**. Chat switches to that provider; image and audio switch too when the provider supports them (e.g. OpenAI), otherwise they stay local. Video always runs locally. Your key is stored only in your browser (localStorage) and is sent only to the provider you chose.

## Project structure

```
docker-compose.yml   AI engine + app
nginx.conf           serves the UI and forwards /api to the engine
web/index.html       the entire FreAI interface (single file)
```

## Credits

FreAI's engine is **[LocalAI](https://github.com/mudler/LocalAI)** (MIT) by Ettore Di Giacinto and contributors, which runs llama.cpp, stable-diffusion.cpp, diffusers, Piper, and other backends. Every model you download has its own license — check it before commercial use.

## License

MIT © 2026 Roni Setiyawan
