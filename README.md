# Ruang Kerja AI PRO

Aplikasi web responsif berbahasa Indonesia dengan fitur:
- Beranda dashboard
- Catatan (localStorage)
- Daftar tugas (localStorage)
- Pencatatan keuangan sederhana (localStorage)
- Kalkulator
- AI Image: teks menjadi gambar menggunakan `fal-ai/z-image/turbo`
- AI Video: gambar menjadi video menggunakan `minimax/h3-max-turbo/image-to-video`
- PWA: dapat dipasang ke layar utama; aset statis dapat di-cache untuk offline

## Penting tentang biaya
Fitur AI sungguhan memanggil API fal.ai dan **tidak gratis tanpa batas**. Akun fal.ai perlu dibuat dan diisi kredit. Harga berubah dan bergantung model/parameter. Halaman harga saat penulisan:
- Harga API fal: https://fal.ai/pricing
- Z-Image Turbo: https://fal.ai/models/fal-ai/z-image/turbo/api
- H3 Max Turbo Image-to-Video: https://fal.ai/models/minimax/h3-max-turbo/image-to-video/api

Harga yang ditampilkan fal pada halaman pricing saat penyusunan proyek mencantumkan Z Image Turbo sekitar US$0.005 per megapiksel dan H3 Max Turbo Image-to-Video sekitar US$0.025 per detik. Ini hanya perkiraan berdasarkan harga yang terlihat saat ini; cek dashboard/model sebelum menggunakan karena tarif dapat berubah dan kurs/pajak dapat berlaku. Durasi 5 detik pada tarif tersebut kira-kira US$0.125 untuk video, belum termasuk biaya lain jika ada.

## Menjalankan lokal di komputer

Persyaratan: Node.js 20 atau lebih baru (disarankan), npm, dan koneksi internet untuk API AI.

1. Ekstrak ZIP.
2. Buka folder `ruang-kerja-ai-pro` di terminal.
3. Install dependensi:
   ```bash
   npm install
   ```
4. Salin `.env.example` menjadi `.env`.
5. Buat akun di https://fal.ai, buka dashboard API Keys, buat key, lalu isi:
   ```env
   FAL_KEY=key_rahasia_milikmu
   PORT=3000
   ```
6. Jalankan:
   ```bash
   npm start
   ```
7. Buka `http://localhost:3000`.

Jangan pernah menaruh `FAL_KEY` di `app.js`, `index.html`, GitHub, atau variabel frontend. File `.env` sudah masuk `.gitignore`.

## Menjalankan dari HP Android

Untuk uji coba lokal, jalankan server di komputer dan akses IP lokal komputer dari HP pada jaringan Wi-Fi yang sama (misalnya `http://192.168.1.10:3000`). Untuk pemakaian dari mana saja, deploy backend Node.js ke hosting yang mendukung Node (misalnya Render, Railway, atau VPS), lalu:
- set environment variable `FAL_KEY` pada dashboard hosting;
- deploy seluruh proyek;
- pastikan domain menggunakan HTTPS;
- buka domain tersebut dari Chrome Android;
- pilih menu Chrome ⋮ → Tambahkan ke layar utama / Install app.

GitHub Pages saja **tidak dapat menjalankan backend Node.js** dan tidak cocok untuk menyimpan rahasia API key. Gunakan GitHub sebagai repositori kode, lalu hubungkan ke hosting Node.js.

## Endpoint backend
- `GET /api/health` — status server
- `POST /api/ai/image` — JSON `{ "prompt": "...", "style": "Anime", "size": "square" }`
- `POST /api/ai/video` — multipart form dengan field `image`, `prompt`, `duration`

## Catatan operasional
- Upload gambar maksimal 10 MB; JPG, PNG, WebP.
- Endpoint AI diberi batas 5 permintaan per menit per IP sebagai perlindungan dasar. Untuk publikasi umum, tambahkan autentikasi pengguna, pembatasan kuota per akun, proteksi biaya, dan monitoring.
- Hasil media dikembalikan melalui URL penyimpanan fal. Simpan/unduh hasil penting ke perangkat. URL penyedia dapat memiliki kebijakan retensi sendiri.
- Catatan, tugas, dan transaksi tersimpan lokal pada browser perangkat tersebut; belum ada sinkronisasi cloud.
- `subscribe()` menunggu proses generasi selesai. Untuk aplikasi skala besar, pindahkan ke pola queue + polling/webhook agar request panjang tidak menahan koneksi HTTP.
- Model dapat berubah, dibatasi, atau dihentikan oleh penyedia. Cek dokumentasi model jika skema API berubah.
