<div align="center">
  <img src="cliepp.png" alt="Cliepp logo" width="76" height="76">
  <h1>Cliepp</h1>
  <p>
    <strong>Video Panjang Jadi Klip Pendek Siap Upload — Lokal di Windows</strong><br>
    <sub>Turn long-form videos into social-ready vertical &amp; multi-format clips with animated captions, multi-speaker lanes, and CapCut-style timeline editing.</sub>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-181A1F?style=for-the-badge&logo=windows&logoColor=F5C451" alt="Windows 10/11">
    <img src="https://img.shields.io/badge/Distribution-Portable%20Win64-181A1F?style=for-the-badge&logo=github&logoColor=F5C451" alt="Portable Win64">
    <img src="https://img.shields.io/badge/Formats-9%3A16%20%C2%B7%201%3A1%20%C2%B7%2016%3A9-181A1F?style=for-the-badge" alt="9:16, 1:1, 16:9">
    <img src="https://img.shields.io/badge/Auto%20Update-Built%20In-F5C451?style=for-the-badge&labelColor=181A1F" alt="Auto Update Built In">
  </p>
  <p>
    <a href="https://github.com/zhapers/Cliepp/releases/latest"><strong>⬇️ Download Portable</strong></a> &nbsp;·&nbsp;
    <a href="#-bahasa-indonesia">Bahasa Indonesia</a> &nbsp;·&nbsp;
    <a href="#-english">English</a> &nbsp;·&nbsp;
    <a href="#-spesifikasi--requirements">Requirements</a> &nbsp;·&nbsp;
    <a href="#-alur-kerja--pipeline">Pipeline</a>
  </p>
</div>

---

## 🔄 Alur Kerja / Pipeline

```text
Video Lokal / Link YouTube
   └─▶ faster-whisper (transkrip + pilihan model Low / Medium / Best / Custom HF)
         └─▶ AI Highlight Picker (1–30 klip · viral score · hook · deskripsi siap upload)
               └─▶ Cliepp Studio (Dual Preview EDIT/OUTPUT · Multi-Track Timeline · Multi-Speaker 2–6)
                     └─▶ FFmpeg + libass (9:16 / 1:1 / 16:9 · H.264 / H.265 / VP9 / ProRes)
```

> [!NOTE]
> **Privasi Lokal / Local-First:** Video sumber dan project tetap tersimpan di komputer Anda. Tanpa layanan upload cloud atau telemetri — panggilan jaringan hanya terjadi ke endpoint LLM pilihan Anda, YouTube (saat impor tautan), cek rilis pembaruan GitHub, dan unduhan model Whisper/MediaPipe saat dipilih.

---

<a name="-bahasa-indonesia"></a>
## 🇮🇩 Bahasa Indonesia

Aplikasi desktop Windows untuk memotong video panjang (file lokal atau tautan YouTube) menjadi klip pendek siap publikasi lengkap dengan takarir (*captions*) kata-per-kata beranimasi, deteksi multi-pembicara, dan editor timeline bergaya CapCut.

### ✨ Fitur Utama

| Kategori | Kemampuan |
|---|---|
| **AI Highlights & Sosial Media** | Pilih **1–30 klip** sekaligus berdasarkan prompt (*Moments to find*) atau otomatis, lengkap dengan skor viral `0–100`, kalimat hook, serta deskripsi + tagar siap upload. |
| **Transkrip & Pemilih Model Whisper** | Bebas pilih model Whisper multibahasa di **Pengaturan > Transkrip** (**Low**: `small`, **Medium**: `Turbo INT8`, **Best**: `Large-v3 Turbo`, atau tempel link HuggingFace kustom) serta pilih folder simpan di drive mana saja (`C:\`/`D:\`), deteksi **2–6 pembicara**, terjemahan AI, periksa ejaan AI, & **Spasi = kata baru otomatis**. |
| **Dual Preview & Tata Letak** | Pratinjau ganda ala OBS (**EDIT** + **OUTPUT** hasil export), default **Split 35% / 65%** yang bisa digeser & disimpan sebagai preset, *face tracking* MediaPipe, PiP, Blur, Center, dan *Safe Area Guides* TikTok/Reels/Shorts. |
| **Timeline & Audio/SFX** | Track Video, Audio & SFX dengan waveform, **15 SFX WAV bawaan** di tab **SFX** Studio, *fade in/out*, keyframe volume, transisi halus antar segmen (`Fade`, `Fade White`, `Fade Black`, `Slide`), overlay teks/gambar/video/cutout (*background removal*), serta tombol cepat `+ Tambah klip custom`. |
| **Animasi Takarir & Brand Kit** | **20 preset gaya** (14 animasi: `Pop`, `Bounce`, `Slam`, `Slide`, `Blur In`, `Shake`, `Glow Pulse`, `Typewriter`, dll.) + **18 preset hook** (8 animasi), font sistem Windows apa saja, logo watermark, intro/outro otomatis, dan Brand Kit *rounded*. |
| **Portable & In-App Updater** | Mode portable (`~503 MB` ekstrak / `~203 MB` zip penuh, semua data di `.\data`), patch update inkremental **`~22 MB`** (`Cliepp-Update-win64.zip`), cek rilis GitHub otomatis tanpa token, dan sakelar **Auto-update otomatis**. |
| **Manajemen Penyimpanan** | Tab **Pengaturan > Penyimpanan** untuk pilih drive/folder data utama di luar `C:` (otomatis ke non-sistem saat tidak portable), pemetaan folder `Permanen` vs `Cache`/`Temp`, pembersihan cache/file yatim 1-klik, dan migrasi data lama dari `AppData`. |

### 📦 Cara Memasang & Menjalankan Versi Portable

1. Unduh arsip **`Cliepp-Portable-win64.zip`** terbaru dari halaman **[Releases](https://github.com/zhapers/Cliepp/releases/latest)**.
2. Ekstrak seluruh isi folder ke lokasi mana pun (mis. `D:\Apps\Cliepp-Portable\`).
3. Jalankan **`Cliepp.exe`** (sudah termasuk `ffmpeg`, `ffprobe`, dan model deteksi wajah — tidak perlu instal Python).
4. Buka **Pengaturan > AI / API Key** untuk mengisi penyedia AI pilihan Anda (`Gemini`, `Groq`, `OpenRouter`, `OpenAI`, atau endpoint lokal).
5. Selama file `portable.txt` ada di sebelah `Cliepp.exe`, seluruh project, hasil render, `.env`, dan cache model otomatis tersimpan di folder **`.\data`** (khusus model Whisper juga bisa diarahkan ke drive lain di **Pengaturan > Transkrip**).

### 🔄 Pembaruan Otomatis (In-App Updater)

- Saat ada rilis baru di repo ini, badge **`Update v...`** muncul di bar atas aplikasi.
- Aktifkan sakelar **Auto-update otomatis** di **Pengaturan > Pembaruan** agar pembaruan diunduh otomatis di latar belakang, lalu klik **Restart & Terapkan** — seluruh data di folder `.\data`, `.env`, dan `portable.txt` tetap aman terjaga.

### 💾 Lokasi Penyimpanan Data

- **Mode Portable** (`portable.txt` di sebelah `Cliepp.exe`): seluruh project, hasil export, `.env`, dan cache model disimpan di **`.\data`**.
- File video lokal hanya direferensikan (*tidak disalin*), sehingga menghapus project tidak akan menghapus video asli Anda.

<a name="-spesifikasi--requirements"></a>
### 💻 Spesifikasi Sistem (Minimum & Recommended)

Cliepp mendukung **Windows 10 (64-bit) ke atas** (Windows 10 versi 1809+ & Windows 11).

| Komponen | Minimum | Recommended |
|---|---|---|
| **Sistem Operasi** | **Windows 10 64-bit** (versi 1809 / build 17763 atau lebih baru) | **Windows 10 22H2** atau **Windows 11 64-bit** |
| **Prosesor (CPU)** | x64 **4-Core** dengan dukungan **AVX2** *(Intel Core i3 Gen 6+ / AMD Ryzen 3+)* | x64 **6–8 Core+** *(Intel Core i5/i7 Gen 10+ / AMD Ryzen 5 3600+)* |
| **RAM** | **8 GB RAM** *(cukup untuk model Whisper `Low / small` & render 720p/1080p)* | **16 GB RAM+** *(nyaman untuk model `Medium Turbo INT8` / `Best Large-v3 Turbo` & proyek panjang)* |
| **GPU / Grafis** | Integrated GPU (Intel UHD / AMD Vega) atau GTX 10-series *(fallback CPU `libx264` otomatis aktif)* | GPU dengan hardware encoder (**NVIDIA NVENC** GTX 1650/RTX+, **Intel QSV**, atau **AMD AMF**) |
| **Penyimpanan** | **4 GB** ruang kosong *(~503 MB app portable + ~486 MB model `small` + hasil render)* | **15 GB+ SSD** *(untuk model `Medium` ~818 MB / `Best` ~1.62 GB & file export)* |
| **Runtime** | **Microsoft Edge WebView2 Runtime** *(bawaan Windows 11 & mayoritas Windows 10 ter-update; FFmpeg, FFprobe, & MSVC runtime sudah dibundel)* | Windows 10/11 dengan **WebView2 Runtime** terbaru |
| **Jaringan** | Internet untuk API AI (`Gemini`/`Groq`/dll) atau endpoint lokal (`Ollama`), serta unduh model awal | Koneksi stabil untuk impor YouTube, auto-update, & unduh model HuggingFace |

---

<a name="-english"></a>
## 🇺🇸 English

Windows desktop application that turns long videos (local files or YouTube URLs) into upload-ready short clips in `9:16`, `1:1`, or `16:9` with animated word-by-word captions, multi-speaker lanes, and a CapCut-style multi-track timeline.

### ✨ Highlights

| Area | Capabilities |
|---|---|
| **AI Clip Selection** | Generate **1–30 clips** at once via custom prompts (*Moments to find*) or full-video analysis, complete with viral score (`0–100`), opening hook, and upload-ready social captions & hashtags. |
| **Transcript, Diarization & Whisper Tiers** | Switch freely between multilingual Whisper tiers in **Settings > Transcript** (**Low**: `small`, **Medium**: `Turbo INT8`, **Best**: `Large-v3 Turbo`, or paste a custom HuggingFace repo URL) and choose any storage drive/folder, **2–6 speaker** separation, AI translation preserving speakers, AI typo review, & **Space-to-add-word**. |
| **OBS-Style Dual Preview & Framing** | Side-by-side **EDIT** + **OUTPUT** canvases, **Split 35% / 65%** default layout, MediaPipe face tracking, blur/center/layout presets, and TikTok/Reels/Shorts safe-area guides. |
| **Timeline, Audio & VFX** | Smooth cut transitions (`Fade`, `Fade White`, `Fade Black`, `Slide`), **15 built-in WAV SFX** in Studio's **SFX** rail tab, Audio & SFX waveform & volume keyframes, background removal (`MediaPipe` / `U2NetP` / chroma key), overlays, and `+ Add custom clip`. |
| **Caption Styling & Brand Kit** | **20 caption presets** (14 animations: `Pop`, `Bounce`, `Slam`, `Slide`, `Blur In`, `Shake`, `Glow Pulse`, `Typewriter`, etc.) + **18 hook presets** (8 animations), full Windows fonts, watermark, intro/outro, and styled hooks. |
| **Portable & Auto-Updater** | Self-contained portable folder (`~503 MB` extracted / `~203 MB` full zip, all data in `.\data`), **`~22 MB`** incremental patch updates (`Cliepp-Update-win64.zip`), token-free GitHub update alerts, and **Auto-update** on/off switch in **Settings > Updates**. |
| **Storage & Cleanup** | Dedicated **Settings > Storage** tab to pick drives/custom workspace paths off `C:`, view `Permanent` vs `Cache`/`Temp` disk usage, clean leftovers/orphans safely, and migrate legacy `AppData` projects/models. |

### 📦 Portable Quick Start

1. Download **`Cliepp-Portable-win64.zip`** from **[Releases](https://github.com/zhapers/Cliepp/releases/latest)**.
2. Extract anywhere and launch **`Cliepp.exe`** (includes bundled FFmpeg, FFprobe, and face detection model; no Python setup required).
3. Configure your AI provider in **Settings > AI / API Key** (free tiers like Gemini/Groq or local OpenAI-compatible endpoints work out of the box).
4. Projects, `.env`, renders, and downloaded Whisper caches stay neatly inside **`.\data`** whenever `portable.txt` is present (Whisper models can also be pointed to any custom drive/folder in **Settings > Transcript**).

### 💻 System Requirements (Windows 10 & Up)

Cliepp supports **Windows 10 (64-bit) and newer** (Windows 10 1809+ & Windows 11).

| Component | Minimum | Recommended |
|---|---|---|
| **OS** | **Windows 10 64-bit** (version 1809 / build 17763 or newer) | **Windows 10 22H2** or **Windows 11 64-bit** |
| **CPU** | x64 **4-Core** with **AVX2** support *(Intel Core i3 6th Gen+ / AMD Ryzen 3+)* | x64 **6–8 Core+** *(Intel Core i5/i7 10th Gen+ / AMD Ryzen 5 3600+)* |
| **Memory (RAM)** | **8 GB RAM** *(sufficient for Whisper `Low / small` & 720p/1080p exports)* | **16 GB RAM+** *(recommended for `Medium Turbo INT8` / `Best Large-v3 Turbo` & long videos)* |
| **GPU** | Integrated GPU (Intel UHD / Radeon) or GTX 10-series *(CPU `libx264` fallback included)* | Hardware-encoding GPU (**NVIDIA NVENC** GTX 1650/RTX+, **Intel QSV**, or **AMD AMF**) |
| **Storage** | **4 GB** free space *(~503 MB portable app + ~486 MB `small` model + exports)* | **15 GB+ SSD** *(for `Medium` ~818 MB / `Best` ~1.62 GB Whisper models & exports)* |
| **Runtime** | **Microsoft Edge WebView2 Runtime** *(built into Windows 11 & updated Windows 10; FFmpeg, FFprobe, & MSVC runtime are bundled)* | Up-to-date Windows 10/11 **WebView2 Runtime** |
| **Network** | Internet for AI provider APIs (`Gemini`/`Groq`/etc.) or local LLM (`Ollama`), plus first-time model downloads | Stable broadband for YouTube import, auto-update, & HuggingFace downloads |

### 🔌 Penyedia AI yang Didukung / Supported AI Providers

| Provider | Base URL Default | Model Default |
|---|---|---|
| `openai` | `https://api.openai.com/v1` | `gpt-4o-mini` |
| `gemini` | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-2.5-flash` |
| `groq` | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` |
| `anthropic` | `https://api.anthropic.com/v1` | `claude-opus-5-5` |
| `custom` | `http://127.0.0.1:11434/v1` | Custom `LLM_MODEL` |

---

## 📝 Catatan & Lisensi / Notes & Attribution

- Implementasi independen, terinspirasi dari [yt-short-clipper](https://github.com/jipraks/yt-short-clipper) (MIT).
- Whisper berjalan di CPU secara default (~486 MB unduhan pertama untuk `small`, ~818 MB untuk `Turbo INT8`, ~1.62 GB untuk `Large-v3 Turbo`); untuk encoding video cepat aktifkan akselerasi GPU (**NVENC / QSV / AMF**) di **Pengaturan > Render**.
- Gunakan hanya untuk video yang Anda miliki atau memiliki izin penggunaan.
