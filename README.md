# FreAI

**Studio AI lokal & gratis** — buat gambar, video, audio, dan tanya jawab dengan AI dalam satu aplikasi. Semua jalan di komputer sendiri: offline, tanpa langganan, data tidak keluar.

| Tab | Fungsi |
|---|---|
| 💬 Chat | Tanya jawab dengan LLM lokal (streaming) |
| 🖼️ Gambar | Teks → gambar (Stable Diffusion, Flux, dll.) |
| 🎬 Video | Teks → video (LTX-2, Wan, dll. — butuh GPU) |
| 🔊 Audio | Teks → suara (Piper, Kokoro, dll.) |
| ⚙️ API | Pakai API berbayar: OpenAI, OpenRouter, Claude, Groq, DeepSeek, atau API OpenAI-compatible lain |

## Cara pakai

Syarat: [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/Ironwitchh/Fre.AI.git
cd Fre.AI
docker compose up -d
```

Buka **http://localhost:8080**. Saat pertama dijalankan, mesin mengunduh model awal (beberapa GB), jadi tunggu sampai titik status berubah hijau.

### Punya GPU NVIDIA?
Di `docker-compose.yml`, ganti image ke `localai/localai:latest-aio-gpu-nvidia-cuda-12` dan tambahkan:
```yaml
    deploy:
      resources:
        reservations:
          devices: [{ driver: nvidia, count: all, capabilities: [gpu] }]
```

### Tambah model
Buka galeri mesin di `http://localhost:8080/api/browse` atau taruh file model di folder `models/`. Model baru otomatis muncul di menu pilihan aplikasi.

## Struktur

```
docker-compose.yml   mesin AI + aplikasi
nginx.conf           server tampilan, meneruskan /api ke mesin
web/index.html       seluruh tampilan FreAI (satu file)
```

## Kredit

Mesin AI FreAI memakai **[LocalAI](https://github.com/mudler/LocalAI)** (MIT) oleh Ettore Di Giacinto dan kontributor, yang menjalankan llama.cpp, stable-diffusion.cpp, diffusers, Piper, dan backend lain. Setiap model yang diunduh punya lisensinya sendiri — cek sebelum dipakai untuk komersial.

## Lisensi

MIT © 2026 Roni Setiyawan
