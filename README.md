<div align="center">
<img src="public/favicon.svg" alt="Clover Motion Studio" width="84" height="84" />

# Clover Motion Studio

**Studio kreatif berbasis browser untuk desain, motion, audio, video dan konten layar acara**

[![CI](https://github.com/edisanturtle/clover-motion-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/edisanturtle/clover-motion-studio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a.svg)](LICENSE)

**Bahasa Indonesia** · [English](README.en.md) · [Demo GitHub Pages](https://edisanturtle.github.io/clover-motion-studio/)
</div>

Clover Motion Studio (`clover.motion`) versi paket **2.0.0** memakai Next.js 16 App Router, React 19, Tailwind CSS 4, Canvas 2D dan Web Audio. Editor berjalan pada perangkat pengguna; tidak membutuhkan backend akun atau database hosted untuk membuka workspace.

## Workspace & fitur

| Workspace | Kemampuan |
| --- | --- |
| Design & Motion | 28 template utama, 12 blueprint poster, layer, tipografi, brand kit, custom font, keyframe, scene dan pratinjau animasi |
| Animos | 32 template showcase kartu perspektif 3D dalam 10 kategori katalog, slot gambar kustom dan animasi kamera/perspektif yang dirender ke Canvas 2D |
| EffectCraft | 8 latar prosedural, 10 efek post-processing dalam FX rack; vector path dan effect stack tambahan di domain core |
| Audio | 24 track sintetis, SFX pad (8), master DSP, pengaturan track dan analisis audio; reaktivitas FFT mikrofon memerlukan izin |
| Video | Workspace FilmCraft untuk mengatur clip, track, overlay dan review preview; kapabilitas decode media bergantung browser |
| Review & publishing | 6 rasio (4:5, 1:1, 9:16, 16:9, 4:3, 3:4), 8 preset sosial/acara, override format, safe guide, fullscreen dan Clean Stage Output |

![Editor Clover Motion Studio — dokumentasi historis fase 3](docs/screenshots/fase3-editor-advanced-1440x900.png)

*Screenshot dokumentasi fase 3, bukan tampilan terbaru yang dijamin identik.*

## Jalankan lokal

Prasyarat: Git, Node.js 22 (versi CI), npm dan browser modern dengan Canvas 2D/Web Audio.

```bash
git clone https://github.com/edisanturtle/clover-motion-studio.git
cd clover-motion-studio
npm ci
npm run dev
```

Buka <http://localhost:3000/>. Tidak ada variabel lingkungan wajib untuk pengembangan lokal. Mulai dari Template Library, pilih template, sesuaikan scene/layer, cek timeline, audio serta ukuran, lalu buka Export Studio. Untuk menyimpan pekerjaan, gunakan My Projects dan unduh cadangan JSON.

## Output dan batasan

| Output | Status |
| --- | --- |
| PNG | Still pada rasio/resolusi terpilih |
| WebM / MP4 | Perekaman Canvas melalui MediaRecorder; codec bergantung browser. Untuk MP4, pilih codec MP4 yang didukung dan verifikasi format file hasil unduhan; fallback dapat berupa WebM |
| PNG Sequence | Renderer membentuk rangkaian frame, tetapi handler UI saat ini hanya mengunduh frame pertama, belum ZIP lengkap |
| WAV | Jalur ekspor saat ini menghasilkan sinyal sintetis berbasis tempo, bukan mix penuh workspace audio |
| Native JSON | Serialisasi proyek `.clovermotion.json`; jangan anggap seluruh berkas media eksternal ikut tersimpan |
| SVG, Lottie, OTIO | Ekspor interchange dengan cakupan terbatas; metadata/animasi/FX dapat hilang sesuai format |

Preflight memeriksa parameter dan kompatibilitas; receipt menyertakan hash SHA-256 untuk jalur video. Itu bukan jaminan bahwa encoder menghasilkan format sesuai label. Selalu uji file hasil ekspor pada pemutar atau editor tujuan. Detail: [status implementasi](docs/CURRENT-STATUS.md).

## Struktur proyek

| Lokasi | Isi |
| --- | --- |
| [src/app](src/app/) | Shell Next.js, halaman dan CSS global |
| [src/components](src/components/) | Orkestrator editor, layout, dialog, workspace Audio/Video |
| [src/constants](src/constants/) | Katalog template, font, blueprint, audio, Animos dan EffectCraft |
| [src/core/domain](src/core/domain/) | Skema, timebase, model project/audio/video, layout, vector/effect |
| [src/core/services](src/core/services/) | Penyimpanan, asset registry, history, animasi, audio/video, preflight, export, interchange |
| [src/engine](src/engine/) | Renderer Canvas, perspektif, post-FX dan Web Audio |
| [src/core/__tests__](src/core/__tests__/) | Tes domain dan layanan |
| [design-system](design-system/clover-motion-studio/) & [conductor](conductor/) | Sistem desain dan spesifikasi pengembangan |
| [docs](docs/) | Peta dokumentasi, ADR, audit, laporan fase dan batasan |

## Verifikasi & build

```bash
node --test src/core/__tests__/*.test.mjs
npm run build
npm run start
```

GitHub CI menjalankan `npm ci` dan `npm run build` pada Node 22. `npm run lint` juga tercantum dalam manifest, tetapi lint dan unit test bukan langkah CI saat ini. Untuk target GitHub Pages, `GITHUB_PAGES=true npm run build` menghasilkan `out/` dengan base path `/clover-motion-studio`. Push ke `main` memicu deployment Pages; siapkan perubahan pada branch/PR untuk review terlebih dahulu.

## Data, privasi & lisensi

Penyimpanan browser menggunakan `localStorage` dan jurnal pemulihan; buat backup sebelum membersihkan data browser. Font Google di CSS dapat memerlukan akses jaringan. Permission gate dan vault web crypto tersedia sebagai layanan internal, bukan bukti cloud sync aktif atau koneksi native OS Keychain. Gunakan media dan kredensial non-produksi untuk pengujian; jangan commit rahasia. Lisensi kode: [MIT](LICENSE); lihat [register aset](docs/license-asset-register.md) untuk riwayat audit legal dan jangan gunakan aset yang berstatus restricted/hold.

## Dokumentasi

[Indeks bilingual](docs/README.md) · [Status dan arsitektur terkini](docs/CURRENT-STATUS.md) · [Panduan kontribusi](CONTRIBUTING.id.md) · [Changelog](CHANGELOG.md)
