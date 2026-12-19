# Platform Link Bio & Katalog Affiliate (`Ali, Lia, & Miu`)

Platform web statis ringan (mobile-first) untuk menampung seluruh link produk Shopee Affiliate berdasarkan kode `#XX` di akhir video.

## Isi Folder
- `index.html` — Halaman publik untuk penonton IG Reels & YouTube Shorts (bisa cari berdasarkan kode `#01`, kategori, atau episode, serta mendukung tautan langsung `?code=01`).
- `admin.html` — Halaman input/edit produk untuk kamu (otomatis mengisi kode `#XX` berikutnya, bisa langsung simpan ke `data/products.json` atau download JSON).
- `data/products.json` — Sumber kebenaran tunggal daftar produk affiliate (`#XX`).

## Cara Pakai Lokal (Saat Input Produk)
Jalankan server lokal dari folder `platform/`:
```powershell
python -m http.server 8080
```
Lalu buka di browser:
- Admin Input: `http://localhost:8080/admin.html`
- Halaman Publik: `http://localhost:8080/index.html`

## Cara Publish Gratis Agar Bisa Diakses Orang (IG Bio & Deskripsi YT)
Karena 100% web statis (HTML + JSON tanpa backend/database), kamu bisa upload folder `platform/` secara gratis ke:
1. **Cloudflare Pages** (drag-and-drop folder `platform/` atau hubungkan repo Git), atau
2. **Vercel / Netlify / GitHub Pages**.

*Tips keamanan:* Sebelum publish ke publik jika tidak ingin orang lain melihat halaman admin, cukup hapus/jangan ikutkan `admin.html` saat deploy (atau cukup pakai `admin.html` di komputer lokal untuk update `data/products.json`).
