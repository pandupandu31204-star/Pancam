PANCAM PWA — CARA DEPLOY

1. Upload SEMUA isi folder ini ke folder root hosting (public_html/www atau folder domain).
2. Pastikan index.html berada di root website, bukan di dalam subfolder tambahan.
3. Website harus memakai HTTPS.
4. Buka domain Pancam di Chrome Android.
5. Buka menu ⋮ > Instal aplikasi / Tambahkan ke layar utama.
6. Jalankan dari ikon Pancam.

File penting:
- index.html: aplikasi kamera Pancam
- manifest.webmanifest: identitas dan tampilan instalasi aplikasi
- sw.js: cache app shell agar bisa dibuka offline setelah pertama kali dimuat
- icons/: ikon aplikasi

Catatan:
- Kamera tetap memerlukan izin kamera saat aplikasi pertama kali digunakan.
- HTTPS tetap diperlukan untuk akses kamera dan instalasi PWA.
- Service worker meng-cache antarmuka, bukan hasil foto/video. Hasil galeri prototype masih tersimpan di memori halaman dan dapat hilang saat halaman ditutup/di-refresh.
- Flash/torch dan Live Photo tetap bergantung pada dukungan perangkat/browser dari versi Pancam yang digunakan.
