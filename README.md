# Faraz Detector AI

Detektor pola tulisan AI untuk teks akademik Bahasa Indonesia dan Inggris. Analisis lokal berjalan di browser; mode Hybrid opsional lewat backend.

[![Live](https://img.shields.io/badge/live-ai--detector--mahasiswa.vercel.app-0E4A6E?style=flat-square)](https://ai-detector-mahasiswa.vercel.app)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla%2C%20tanpa%20build-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Node](https://img.shields.io/badge/test-Node%2020-5FA04E?logo=nodedotjs&logoColor=white)](https://github.com/frzz969/ai-detector-mahasiswa/actions)
[![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)](https://ai-detector-mahasiswa.vercel.app)

## Overview

Faraz Detector AI membantu mahasiswa meninjau teks akademik: menandai bagian yang perlu diperiksa, menampilkan evidence di balik skor, lalu menyediakan alat bantu humanize, summarize, dan explain. Aplikasi ini berjalan tanpa build step.

- Live: https://ai-detector-mahasiswa.vercel.app
- Mirror GitHub Pages: https://frzz969.github.io/ai-detector-mahasiswa/

> **Catatan penting**
> - Skor adalah **indikator pola**, bukan bukti bahwa teks ditulis AI dan bukan persentase probabilitas kepengarangan.
> - Tidak ada AI detector yang sepenuhnya akurat.
> - Alat ini **bukan pengganti Turnitin** atau penilaian akademik manusia.
> - **Local mode**: analisis tetap di browser, teks tidak dikirim ke server.
> - **Hybrid mode**: teks dikirim ke backend (`/api/analyze` dan endpoint AI terkait) untuk diproses. Jangan masukkan data sensitif saat memakai mode Hybrid.

## Features

- Deteksi indikasi pola AI pada teks akademik Bahasa Indonesia dan Inggris.
- Skor, kategori, dan highlight per bagian/kalimat dengan evidence.
- Analisis heuristik lokal di browser (`js/detector.js`, `js/core.js`).
- Model lokal opsional sebagai sinyal tambahan.
- Hybrid API opsional melalui Vercel Functions di `api/` (konfigurasi Gemini/Groq lewat environment variable).
- Humanizer untuk parafrasa dengan batasan menjaga fakta, angka, dan sitasi (sesuai aturan proyek).
- Summarize dan Explain untuk teks yang dianalisis.
- Upload/input teks dari file `.txt`, `.md`, `.pdf`, `.docx`.
- Copy/export hasil analisis.
- Layout responsif (desktop dan mobile).

## Tech Stack

| Area | Teknologi |
|---|---|
| Frontend | HTML, CSS, JavaScript vanilla (tanpa framework, tanpa build step) |
| Deteksi lokal | Heuristik di `js/core.js` dan `js/detector.js` |
| AI client-side | Modul `js/ai/` (`preprocess`, `client`, `combine`, `validate`, `status`, `summarizer`, `explainer`) |
| Model lokal (opsional) | `@xenova/transformers` via CDN |
| Hybrid API (opsional) | Vercel Functions (`api/analyze.js`, `humanize.js`, `summarize.js`, `explain.js`, dll.) |
| PDF/DOCX parsing | pdf.js dan mammoth via CDN |
| Testing | Node.js (`tests/`) |
| Deploy | Vercel; mirror GitHub Pages |

## Project Structure

```text
ai-detector-mahasiswa/
├── api/              # Vercel Functions untuk Hybrid API
├── dataset/          # Dataset pengujian
├── docs/             # PRD dan arsitektur
├── eval/             # Dataset, baseline, dan skrip evaluasi
├── img/              # Asset gambar
├── js/               # Source JavaScript (core, detector, humanizer, ai/)
├── referensi/        # Aturan detector/humanizer/validasi
├── tests/            # Test harness dan regression suite
├── tools/            # Helper audit/benchmark
├── index.html        # UI utama
├── style.css         # Style desktop
├── mobile.css        # Style mobile
├── .env.example      # Contoh environment variable
└── README.md
```

## Requirements

- Browser modern dengan JavaScript aktif.
- Node.js 20+ untuk menjalankan test lokal.
- Opsional (Hybrid API): `GEMINI_API_KEY` dan/atau `GROQ_API_KEY` (lihat `.env.example`).

## Installation

```bash
git clone https://github.com/frzz969/ai-detector-mahasiswa.git
cd ai-detector-mahasiswa
```

Jalankan static server lokal:

```bash
npx serve .
```

atau:

```bash
python -m http.server 8000
```

Buka alamat localhost yang ditampilkan server. Tidak ada langkah build.

Untuk Hybrid API lokal/deploy, salin `.env.example` lalu isi key yang dibutuhkan. Jangan commit `.env` berisi key asli.

## Usage

1. Tempel teks atau unggah file (`.txt`, `.md`, `.pdf`, `.docx`).
2. Jalankan deteksi.
3. Tinjau skor, kategori, dan evidence/highlight.
4. Gunakan Humanize, Summarize, atau Explain bila diperlukan.
5. Salin atau export hasil.

Menjalankan test:

```bash
node tests/faraztest.js
```

## Roadmap

- [ ] Penyempurnaan dataset
- [ ] Peningkatan regression test
- [ ] Penyempurnaan model lokal
- [ ] Implementasi/penyempurnaan Hybrid API production
- [ ] Peningkatan akurasi pada teks akademik
- [ ] Penyempurnaan evidence dan explainability

## Author

**Faras Fadhil Firdaus**
- GitHub: [@frzz969](https://github.com/frzz969)
- Portfolio: https://frzz969.github.io/portofolio-faraz/
