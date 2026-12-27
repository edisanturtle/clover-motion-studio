# Kontribusi ke Clover Motion Studio

**Bahasa Indonesia** · [English](CONTRIBUTING.md) · [Dokumentasi](docs/README.md)

## Persiapan

```bash
git clone https://github.com/edisanturtle/clover-motion-studio.git
cd clover-motion-studio
npm ci
npm run dev
```

Gunakan Node.js 22 sesuai CI. Buat branch fitur dari main. Jangan mencampur perubahan lain atau commit kredensial lokal, media impor, hasil build, dan data pribadi.

## Lokasi perubahan

| Perubahan | Lokasi |
| --- | --- |
| Template utama | `src/constants/templateCatalog.js` (`TEMPLATE_CATALOG` → `STUDIO_TEMPLATES`) |
| Layout poster / aset grafis | `src/constants/graphicAssets.js` (`POSTER_LAYOUT_BLUEPRINTS`, katalog aset) |
| Showcase 3D | `src/constants/animosTemplates.js` dan `src/engine/animosRenderer.js` |
| Efek | `src/constants/effectCraftEffects.js`, model/layanan efek dan renderer |
| Audio prosedural | `src/constants/audioTracks.js` (`DEMO_TRACKS`) dan `src/engine/audioEngine.js` |
| Skema, waktu dan penyimpanan | `src/core/domain` & `src/core/services` |
| Interaksi UI | `src/components` |

Pertahankan katalog data yang deklaratif. Perubahan data proyek harus mengikuti normalisasi skema, id stabil, history, penyimpanan dan varian format. Tambahkan TES yang fokus pada perilaku baru. Untuk perubahan render/output, periksa hasil aktual, bukan sekadar preview atau nama file.

## Verifikasi dan pengiriman

```bash
node --test src/core/__tests__/*.test.mjs
npm run build
```

Jalankan `npm run lint` sesuai kebutuhan; lint belum menjadi tahapan CI. Uji interaksi yang terdampak di browser dan catat keterbatasannya. Tambahkan media hanya apabila hak penggunaannya telah diperiksa. Pakai Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`) dan buat pull request dengan lingkup sempit, ringkasan, bukti tes dan risiko yang tersisa. Push main akan memicu deployment GitHub Pages; jangan melewati review untuk perubahan live.

Lihat [AGENTS.md](AGENTS.md) untuk panduan rekayasa repositori dan [status implementasi](docs/CURRENT-STATUS.md) untuk batasannya. Perbarui dua versi README ketika perilaku berubah.
