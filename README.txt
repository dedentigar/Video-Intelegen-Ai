# Video Intelligence AI — Prototype v0.1

## Isi paket
- `index.html`: aplikasi analisis awal
- `manifest.json`: konfigurasi pemasangan PWA
- `sw.js`: cache dasar agar aplikasi dapat dibuka kembali saat offline

## Cara menjalankan
Unggah ketiga file ke root repositori GitHub Pages, lalu aktifkan Pages dari Settings → Pages → Deploy from a branch → main → /(root).

Buka alamat GitHub Pages melalui Chrome Android. Pilih menu ⋮ → Tambahkan ke layar utama / Install app.

## Batasan versi awal
Versi ini menganalisis teks yang dimasukkan pengguna di perangkat. Menempelkan tautan saja belum otomatis mengunduh video, subtitle, atau data retensi. Akses otomatis berbeda-beda pada setiap platform dan dapat dibatasi CORS, login, privasi, serta ketentuan layanan. Skor yang tampil adalah kelengkapan bahan, bukan prediksi viralitas.
