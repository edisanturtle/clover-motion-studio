# Status implementasi dan arsitektur

**Bahasa Indonesia** · [English](CURRENT-STATUS.en.md) · [Indeks](README.md)

Acuan kode: commit `1d3c14a` sebelum pembaruan dokumentasi. Versi paket 2.0.0, skema proyek v1. Riset, screenshot, angka pengujian dan sign-off pada laporan fase lama adalah rekaman ketika dibuat, bukan verifikasi baru terhadap semua fitur.

## Arsitektur

```text
src/app → CloverMotionStudio.jsx → workspace / modal / inspector
                         ↓
               core/domain + core/services
                         ↓
              Canvas 2D renderers ↔ Web Audio
                         ↓
            preview / browser media export / JSON
```

- Model domain: id stabil, scene, layer, asset, timeline, layout per format, efek dan jalur vector; `projectSchema.js` menormalisasi serialisasi; `timebase.js` menangani waktu.
- Services: history, project service, template dan asset registry; penyimpanan bertahap di `localStorage` dan jurnal recovery. Ini bukan database server.
- Renderer: `canvasRenderer.js` menyatukan gambar, media dan motion; `animosRenderer.js` menangani proyeksi perspektif; `effectCraftRenderer.js` menangani shader prosedural/FX; `audioEngine.js` menangani sintesis dan Web Audio DSP.
- UI: `CloverMotionStudio.jsx` mengikat state dan interaksi. `AudioWorkspaceView.jsx` serta `VideoWorkspaceView.jsx` mengatur workflow khusus, bukan aplikasi native DAW/NLE.
- Eksportir: preflight, layanan render/encode, queue model, manifest dan interchange berada di `core/services`; handler nyata ada di `CloverMotionStudio.jsx`.

## Titik pemeriksaan ekspor sebelum digunakan

| Skenario | Yang harus diketahui |
| --- | --- |
| MP4 dan WebM | UI default memilih VP9 WebM. Handler memilih MIME yang didukung browser, dapat fallback WebM, tetapi nama file/receipt mengikuti format yang diminta. Pastikan codec dan container benar dengan membuka atau memeriksa file hasilnya. |
| PNG sequence | `renderPngSequence` menghasilkan frame, tetapi handler `handleExportPNG` saat format zip hanya memicu unduhan frame pertama. Jangan mengandalkannya sebagai ZIP sequence lengkap. |
| Audio WAV | `handleExportAudio` menyintesis sinyal 220 Hz dengan envelope BPM. Tidak menghasilkan mix penuh clip, DSP dan media impor. |
| SVG / Lottie / OTIO | `interchangeService.js` mengekspor struktur subset; tidak seluruh shader, DSP, efek dan motion terkonversi. Tinjau capability map dan hasil di aplikasi tujuan. |
| Native project | Unduh JSON dan simpan sumber video/audio/gambar/font secara terpisah jika diperlukan untuk membuka kembali. |
| Video import | `videoDecoderPreflight.js` menolak file >500 MiB, memberi peringatan >100 MiB, dan bergantung pada dukungan decoder browser. |

## Privasi dan deployment

Aplikasi menerapkan edit lokal, consent gate, helper vault WebCrypto in-memory, dan sandbox/plugin service. Implementasi vault tidak mengakses OS Keychain secara native dan fallback untuk tes bukan penyimpanan aman produksi. Aplikasi tidak membutuhkan API key untuk penggunaan editor lokal. Google Fonts dimuat melalui CSS eksternal; karena itu tidak sepenuhnya offline setelah cache dibersihkan. Jangan masukkan secret, data pribadi, atau media terbatas ke repo. Register aset lama adalah inventaris teknis sumber audit, bukan izin lisensi komersial menyeluruh.

GitHub Actions menjalankan build pada pull request ke main dan push main. Workflow terpisah mempublikasikan Pages untuk push main; dokumentasi saja dapat memicu deployment jika digabungkan.

## Pemeriksaan

```bash
npm ci
node --test src/core/__tests__/*.test.mjs
npm run build
```

Dalam audit dokumentasi ini, build produksi lokal dan tes Node berhasil: runner melaporkan 82 tes lulus (termasuk file test yang menjalankan pemeriksaan internal). Pengujian browser ekspor nyata tidak dilakukan dalam perubahan dokumentasi. Lint tidak menjadi bagian CI. Gunakan sampel proyek non-sensitif dan pastikan hasil output aktual sebelum menyatakan siap produksi.

Laporan fase tetap disimpan di [indeks dokumen](README.md); tidak diganti oleh ringkasan ini.
