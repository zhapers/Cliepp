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
| **Transkrip & Pemilih Model Whisper** | Bebas pilih model Whisper multibahasa di **Pengaturan > Transkrip** (**Low**: `small`, **Medium**: `Turbo INT8`, **Best**: `Large-v3 Turbo`, atau tempel link HuggingFace kustom), deteksi **2–6 pembicara**, terjemahan AI, periksa ejaan AI, serta edit kata timeline & **Spasi = kata baru otomatis**. |
| **Dual Preview & Tata Letak** | Pratinjau ganda ala OBS (**EDIT** + **OUTPUT** hasil export), default **Split 35% / 65%** yang bisa digeser & disimpan sebagai preset, *face tracking* MediaPipe, PiP, Blur, Center, dan *Safe Area Guides* TikTok/Reels/Shorts. |
| **Timeline & Audio/SFX** | Track Video, Audio & SFX dengan waveform, *fade in/out*, keyframe volume, transisi halus antar segmen (`Fade`, `Fade White`, `Fade Black`, `Slide`), overlay teks/gambar/video/cutout (*background removal*), serta tombol cepat `+ Tambah klip custom`. |
| **Animasi Takarir & Brand Kit** | Preset gaya + animasi (`Pop`, `Bounce`, `Highlight`, `Fade`, `Rise`, `Zoom`, `Typewriter`), pemakaian font sistem Windows apa saja, logo watermark, intro/outro otomatis, dan penyesuaian Hook. |
| **Portable & In-App Updater** | Mode portable (`portable.txt` → semua data di `.\data`), notifikasi pembaruan otomatis langsung dari GitHub Releases tanpa token, dan sakelar **Auto-update** (on/off) di **Pengaturan > Pembaruan**. |

### 📦 Cara Memasang & Menjalankan Versi Portable

1. Unduh arsip **`Cliepp-Portable-win64.zip`** terbaru dari halaman **[Releases](https://github.com/zhapers/Cliepp/releases/latest)**.
2. Ekstrak seluruh isi folder ke lokasi mana pun (mis. `D:\Apps\Cliepp-Portable\`).
3. Jalankan **`Cliepp.exe`** (sudah termasuk `ffmpeg`, `ffprobe`, dan model deteksi wajah — tidak perlu instal Python).
4. Buka **Pengaturan > AI / API Key** untuk mengisi penyedia AI pilihan Anda (`Gemini`, `Groq`, `OpenRouter`, `OpenAI`, atau endpoint lokal).
5. Selama file `portable.txt` ada di sebelah `Cliepp.exe`, seluruh project, hasil render, `.env`, dan cache model otomatis tersimpan di folder **`.\data`**.

### 🔄 Pembaruan Otomatis (In-App Updater)

- Saat ada rilis baru di repo ini, badge **`Update v...`** muncul di bar atas aplikasi.
- Aktifkan sakelar **Auto-update otomatis** di **Pengaturan > Pembaruan** agar pembaruan diunduh otomatis di latar belakang, lalu klik **Restart & Terapkan** — seluruh data di folder `.\data`, `.env`, dan `portable.txt` tetap aman terjaga.

### 💾 Lokasi Penyimpanan Data

- **Mode Portable** (`portable.txt` di sebelah `Cliepp.exe`): seluruh project, hasil export, `.env`, dan cache model disimpan di **`.\data`**.
- File video lokal hanya direferensikan (*tidak disalin*), sehingga menghapus project tidak akan menghapus video asli Anda.

---

<a name="-english"></a>
## 🇺🇸 English

Windows desktop application that turns long videos (local files or YouTube URLs) into upload-ready short clips in `9:16`, `1:1`, or `16:9` with animated word-by-word captions, multi-speaker lanes, and a CapCut-style multi-track timeline.

### ✨ Highlights

| Area | Capabilities |
|---|---|
| **AI Clip Selection** | Generate **1–30 clips** at once via custom prompts (*Moments to find*) or full-video analysis, complete with viral score (`0–100`), opening hook, and upload-ready social captions & hashtags. |
| **Transcript, Diarization & Whisper Tiers** | Switch freely between multilingual Whisper tiers in **Settings > Transcript** (**Low**: `small`, **Medium**: `Turbo INT8`, **Best**: `Large-v3 Turbo`, or paste a custom HuggingFace repo URL), **2–6 speaker** separation, AI translation preserving speakers, AI typo review, timeline `double-click` edit, and **Space-to-add-word** in the floating Word Popup. |
| **OBS-Style Dual Preview & Framing** | Side-by-side **EDIT** + **OUTPUT** canvases, **Split 35% / 65%** default layout, MediaPipe face tracking, blur/center/layout presets, and TikTok/Reels/Shorts safe-area guides. |
| **Timeline, Audio & VFX** | Smooth cut transitions (`Fade`, `Fade White`, `Fade Black`, `Slide`), Audio & SFX track with waveform & volume keyframes, background removal (`MediaPipe` / `U2NetP` / chroma key), overlays, and inline `+ Add custom clip`. |
| **Caption Styling & Brand Kit** | Presets + animations (`Pop`, `Bounce`, `Highlight`, `Fade`, `Rise`, `Zoom`, `Typewriter`), full Windows font support, watermark, intro/outro, and styled hooks. |
| **Portable & Auto-Updater** | Self-contained portable folder (`Cliepp-Portable`) keeping all data in `.\data`, top-bar GitHub Release update notifications without requiring a token, and an **Auto-update** on/off switch in **Settings > Updates**. |

### 📦 Portable Quick Start

1. Download **`Cliepp-Portable-win64.zip`** from **[Releases](https://github.com/zhapers/Cliepp/releases/latest)**.
2. Extract anywhere and launch **`Cliepp.exe`** (includes bundled FFmpeg, FFprobe, and face detection model; no Python setup required).
3. Configure your AI provider in **Settings > AI / API Key** (free tiers like Gemini/Groq or local OpenAI-compatible endpoints work out of the box).
4. Projects, `.env`, renders, and downloaded Whisper caches stay neatly inside **`.\data`** whenever `portable.txt` is present.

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
