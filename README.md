<div align="center">

<img src="assets/banner.svg" alt="FreAI" width="100%">

# ✨ FreAI

### Your own AI studio. Free. Private. On your machine.

**Images · Video · Voice · Chat — one app, one command, zero subscriptions.**

[![License: MIT](https://img.shields.io/badge/License-MIT-7c5cff.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-22d3ee.svg)](CONTRIBUTING.md)
[![Good first issues](https://img.shields.io/badge/good%20first%20issues-ready-30a46c.svg)](#-roadmap--good-first-issues)

</div>

---

AI tools today mean five tabs, five subscriptions, and your prompts stored on someone else's server.

**FreAI fixes that.** It's a single, lightweight interface that turns your computer into a full generative-AI studio — powered by open-source models that run 100% locally. And when you *do* want GPT, Claude, or Gemini, just paste an API key and keep working in the same app.

> 🧠 No accounts. No tracking. No monthly bill. Just `docker compose up` and create.

## 🚀 What you get

| | Feature | Runs on |
|---|---|---|
| 💬 | **Chat** — streaming Q&A with local LLMs (Llama, Qwen, Gemma…) | Local or any paid API |
| 🖼️ | **Image** — text-to-image (Stable Diffusion, Flux…) | Local or OpenAI |
| 🎬 | **Video** — text-to-video (LTX-2, Wan…) | Local (GPU) |
| 🔊 | **Audio** — text-to-speech (Piper, Kokoro…) | Local or OpenAI |
| ⚙️ | **Bring your own API** — OpenAI, OpenRouter, Anthropic, Groq, DeepSeek, or any OpenAI-compatible endpoint | Cloud |

## ⚡ Quick start

Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/Ironwitchh/Fre.AI.git
cd Fre.AI
docker compose up -d
```

Open **http://localhost:8080** and wait for the status dot to turn green (first launch downloads starter models — a few GB).

<details>
<summary><b>🎮 Have an NVIDIA GPU? (click)</b></summary>

In `docker-compose.yml`, change the image to `localai/localai:latest-aio-gpu-nvidia-cuda-12` and add:
```yaml
    deploy:
      resources:
        reservations:
          devices: [{ driver: nvidia, count: all, capabilities: [gpu] }]
```
</details>

<details>
<summary><b>📦 Adding more models</b></summary>

Browse the engine's gallery at `http://localhost:8080/api/browse`, or drop model files into `models/`. They show up in the app's menus automatically.
</details>

<details>
<summary><b>🔑 Using a paid API</b></summary>

Open **⚙️ API**, pick a provider, paste your key, click **Save & Load Models**. Chat follows your provider; image and audio follow it when supported, otherwise stay local. Video always runs locally. Your key lives only in your browser's localStorage and is sent only to the provider you chose.
</details>

## 🧩 How it works

```
┌──────────────┐      /api      ┌─────────────────────────────┐
│  FreAI UI    │ ─────────────▶ │  LocalAI engine             │
│ (1 HTML file)│                │  llama.cpp · diffusers ·    │
└──────┬───────┘                │  stable-diffusion · Piper…  │
       │ API key (optional)     └─────────────────────────────┘
       ▼
  OpenAI / OpenRouter / Claude / Groq / DeepSeek
```

The whole UI is **one file** — `web/index.html`, plain HTML + vanilla JS. No build step, no framework, no `node_modules`. Read it in ten minutes, change it in five.

## 🗺️ Roadmap & good first issues

FreAI is young, and **this is the best time to leave your mark.** Pick anything below, open an issue to claim it, and send a PR.

**🟢 Good first issues** (a few hours, no AI experience needed)
- [ ] Dark/light theme toggle
- [ ] Prompt history per tab (saved in localStorage)
- [ ] "Copy" button on chat replies + Markdown rendering
- [ ] Image gallery of past generations
- [ ] Translations (i18n) — Indonesian, Spanish, Portuguese, Hindi…

**🟡 Intermediate**
- [ ] Image-to-image & inpainting tab
- [ ] Speech-to-text (Whisper) — talk to the chat
- [ ] Chat with your PDFs / documents (RAG)
- [ ] One-click model installer inside the UI

**🔴 Big ideas**
- [ ] **Pipeline mode:** script → images → voice-over → finished video, in one click
- [ ] Music generation tab (ACE-Step)
- [ ] Desktop app (Tauri/Electron) — no Docker needed
- [ ] Mobile-friendly PWA

Have a better idea? [Open an issue](https://github.com/Ironwitchh/Fre.AI/issues/new) — feature requests are welcome.

## 🤝 Contributing

Every contribution counts: code, docs, bug reports, translations, design, or just a ⭐.

1. Fork & clone the repo
2. Run `docker compose up -d`; edit `web/index.html`, refresh the browser — that's the whole dev loop
3. Open a PR with a short description (screenshots love ❤️)

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for details.

## 🙏 Credits

FreAI stands on the shoulders of **[LocalAI](https://github.com/mudler/LocalAI)** (MIT) by Ettore Di Giacinto and contributors, plus llama.cpp, stable-diffusion.cpp, diffusers, Piper, and the open-model community. Each model you download carries its own license — check it before commercial use.

## 📄 License

MIT © 2026 Roni Setiyawan — free to use, modify, and share.

<div align="center">

**If FreAI saved you a subscription, give it a ⭐ — it helps others find it.**

</div>
