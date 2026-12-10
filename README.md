# Faraz Detector AI

Detektor pola tulisan AI untuk teks akademik Bahasa Indonesia dan Inggris. Analisis berjalan di browser, dengan model lokal dan Hybrid API sebagai opsi.

[![Live](https://img.shields.io/badge/live-ai--detector--mahasiswa.vercel.app-0E4A6E?style=flat-square)](https://ai-detector-mahasiswa.vercel.app)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla%2C%20tanpa%20build-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Node](https://img.shields.io/badge/test-Node%2020-5FA04E?logo=nodedotjs&logoColor=white)](https://github.com/frzz969/ai-detector-mahasiswa/actions/workflows/ci.yml)
[![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)](https://ai-detector-mahasiswa.vercel.app)

## Overview

Faraz Detector AI membantu mahasiswa meninjau teks akademik: menandai bagian yang perlu diperiksa, menampilkan evidence di balik skor, lalu menawarkan humanize dan ringkasan. Aplikasi berjalan tanpa build step dan bisa dipakai langsung dari browser.

> Hasil deteksi adalah **indikasi pola**, bukan bukti bahwa sebuah teks ditulis AI, dan bukan persentase probabilitas kepengarangan.

> **Detect patterns. Review the evidence. Keep the final judgment human.**

## Fitur

- Detect: skor, kategori, dan evidence untuk tiap bagian teks.
- Local analysis: analisis berjalan langsung di browser.
- Model lokal opsional sebagai sinyal tambahan.
- Hybrid API opsional melalui backend.
- Humanizer: parafrasa tanpa mengubah fakta, angka, dan sitasi.
- Summarize: ringkasan dari teks yang dianalisis.
- Explain: alasan dan evidence di balik hasil deteksi.
- Upload: TXT, MD, PDF, dan DOCX.
- Copy dan export hasil analisis.
- Layout responsif untuk desktop dan mobile.

## Privasi

### Local mode

Analisis berjalan di browser tanpa mengirim teks ke server.

### Hybrid mode

Jika Hybrid API dipakai, teks dikirim ke backend untuk diproses. Mode ini berbeda dari Local mode, jadi jangan masukkan data sensitif atau dokumen pribadi ke mode Hybrid bila tidak diperlukan.

## Cara kerja

```text
Input Teks
   ↓
Validasi & Preprocessing
   ↓
Deteksi Sinyal
   ↓
Analisis Heuristik
   ↓
Model Lokal (opsional)
   ↓
Hybrid API (opsional)
   ↓
Gabungkan Hasil
   ↓
Validasi Hasil
   ↓
Tampilkan Score & Evidence
```

Detector membaca karakteristik teks seperti struktur kalimat, pola repetitif, variasi panjang kalimat, distribusi kata, pola transisi, dan konsistensi gaya.

Score adalah indikator pola tulisan, bukan probabilitas bahwa teks dibuat AI. Pakai hasilnya sebagai bahan evaluasi bersama konteks tulisan, sumber referensi, dan pemeriksaan manusia.

## Tech Stack

| Area        | Teknologi                                                          |
|-------------|--------------------------------------------------------------------|
| Frontend    | HTML, CSS, JavaScript vanilla tanpa framework dan tanpa build step |
| Deteksi     | `js/detector.js` dan heuristik di `js/core.js`                     |
| Model lokal | `@xenova/transformers` 2.17.2 dari CDN, opsional                   |
| Hybrid API  | Vercel Functions di `api/` (Gemini primer, fallback Groq)          |
| PDF/DOCX    | pdf.js 3.11 dan mammoth 1.6 dari CDN                               |
| Test        | Node 20 dan GitHub Actions                                         |
| Deploy      | Vercel, dengan mirror GitHub Pages                                 |

## Struktur Repository

```text
ai-detector-mahasiswa/
├── api/              # Vercel Functions untuk Hybrid API
├── dataset/          # Dataset pengujian
├── docs/             # PRD dan arsitektur
├── eval/             # Dataset, baseline, dan skrip evaluasi
├── img/              # Asset gambar dan maskot
├── js/               # Source JavaScript (core, detector, humanizer, ai/)
├── referensi/        # Aturan detector dan humanizer
├── tests/            # Test harness dan regression suite
├── tools/            # Helper audit dan benchmark
├── index.html        # Main interface
├── style.css         # Desktop styles
├── mobile.css        # Mobile styles
├── .env.example      # Environment example
└── README.md
```

Modul utama:

| Komponen          | Fungsi                        |
|-------------------|-------------------------------|
| `index.html`      | Struktur aplikasi             |
| `style.css`       | Styling utama                 |
| `mobile.css`      | Responsive layout             |
| `js/main.js`      | Entry point & UI              |
| `js/core.js`      | Core processing               |
| `js/detector.js`  | Detection logic               |
| `js/humanizer.js` | Humanisasi teks               |
| `js/referensi.js` | Reference analysis            |
| `js/ai/`          | Client Hybrid API dan combine |
| `api/`            | Hybrid API                    |
| `tests/`          | Regression & evaluation       |

## Requirements

- Browser modern dengan JavaScript aktif.
- Node.js 20 atau lebih baru, hanya untuk menjalankan test.
- Opsional: `GEMINI_API_KEY` dan `GROQ_API_KEY` untuk Hybrid API.

## Installation

```bash
git clone https://github.com/frzz969/ai-detector-mahasiswa.git
cd ai-detector-mahasiswa
```

Jalankan static server:

```bash
npx serve .
```

atau:

```bash
python -m http.server 8000
```

Buka alamat localhost yang diberikan oleh server. Tidak ada langkah build.

Untuk Hybrid API, isi key di `.env` (lihat `.env.example`) atau di Vercel Dashboard. Jangan commit file `.env` berisi key asli.

## Usage

Tempel atau unggah teks, jalankan deteksi, lalu tinjau score dan evidence per bagian. Dari panel hasil, teks bisa di-humanize, diringkas, dan diekspor.

Menjalankan test:

```bash
node tests/faraztest.js
```

## Status

| Komponen       | Status        |
|----------------|---------------|
| Frontend       | ✅ Active      |
| Local Detector | ✅ Active      |
| Humanizer      | ✅ Active      |
| Summarize      | ✅ Active      |
| Explain        | ✅ Active      |
| Export         | ✅ Active      |
| Upload         | ✅ Active      |
| GitHub Pages   | ✅ Active      |
| Local Model    | 🟡 Optional    |
| Hybrid API     | 🟡 Development |

## Roadmap

- [ ] Penyempurnaan dataset
- [ ] Peningkatan regression test
- [ ] Penyempurnaan model lokal
- [ ] Implementasi Hybrid API production
- [ ] Peningkatan akurasi pada teks akademik
- [ ] Penyempurnaan evidence dan explainability

## Limitasi

AI detector tidak dapat menentukan secara mutlak siapa yang menulis sebuah teks. Hasil dapat dipengaruhi oleh gaya penulisan pengguna, bahasa dan struktur teks, panjang teks, proses editing, jenis dokumen, dan karakteristik dataset.

Karena itu, hasil detector sebaiknya dipakai sebagai alat bantu review, bukan sebagai satu-satunya dasar penilaian akademik.

## Dokumentasi

- [`docs/PRD.md`](docs/PRD.md): kebutuhan produk.
- [`docs/architecture.md`](docs/architecture.md): arsitektur aplikasi.
- [`dataset/README.md`](dataset/README.md): struktur dataset.
- [`eval/README.md`](eval/README.md): cara menjalankan evaluasi.
- [`tools/README.md`](tools/README.md): helper audit dan benchmark.
- [`AGENTS.md`](AGENTS.md): aturan kerja untuk kontributor dan coding agent.
- `referensi/`: aturan detector, humanizer, dan catatan referensi.

## Author

**Faras Fadhil Firdaus**

- GitHub: [@frzz969](https://github.com/frzz969)
- Portfolio: [frzz969.github.io/portofolio-faraz](https://frzz969.github.io/portofolio-faraz/)
