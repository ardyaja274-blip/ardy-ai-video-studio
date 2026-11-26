# ARDY AI VIDEO STUDIO

Aplikasi web image-to-video dengan backend Node.js dan fal.ai.

## Fitur
- Upload JPG, PNG, atau WebP maksimal 15 MB.
- Ambil foto melalui kamera HP (perangkat/browser yang mendukung `capture`).
- Preview foto, pilihan crop isi penuh atau tanpa potong.
- Delapan rasio: 9:16, 16:9, 1:1, 4:5, 3:4, 4:3, 21:9, 2.35:1.
- Prompt gerakan dengan preset.
- Durasi 5, 6, 8, 10, 12, atau 15 detik.
- Resolusi 480P, 768P, atau 1080P.
- Status pekerjaan, preview video, dan unduhan melalui server.
- API key disimpan di server, bukan di browser.
- Validasi gambar, batas ukuran upload, dan rate limit sederhana.

## Menjalankan
1. Gunakan Node.js 20 atau lebih baru.
2. Ekstrak ZIP.
3. Jalankan `npm install`.
4. Salin `.env.example` menjadi `.env`.
5. Isi `FAL_KEY` dengan API key dari akun fal.ai.
6. Jalankan `npm start`.
7. Buka `http://localhost:3000`.

## Deploy
Deploy folder proyek ke hosting Node.js yang mendukung Node.js 20+ dan HTTPS.
- Install/build command: `npm install`
- Start command: `npm start`
- Environment variable wajib: `FAL_KEY`
- Batas body upload hosting/proxy harus minimal 15 MB.

Jangan pernah menaruh `FAL_KEY` di `public/`, HTML, atau JavaScript browser.

## Rasio
Endpoint `minimax/h3-max/image-to-video` mengikuti rasio gambar input. Aplikasi menyiapkan foto ke dimensi rasio yang dipilih sebelum mengirimnya ke fal.ai. Mode "Isi penuh" dapat memangkas tepi gambar; mode "Tanpa potong" mempertahankan seluruh gambar dengan ruang latar.

## Biaya
Generate video menggunakan kredit/billing fal.ai dan bukan layanan gratis tanpa batas. Periksa harga model dan saldo akun sebelum membuat video. Harga dapat berubah.

## Batasan
- Tombol kamera menggunakan pemilih file kamera browser Android; perilakunya dapat berbeda antarperangkat.
- Durasi dan resolusi yang dipilih harus tetap didukung endpoint fal.ai.
- Progress adalah status antrean/proses, bukan persentase komputasi yang presisi.
- Rate limit dalam memori cocok untuk perlindungan dasar pada satu instance; untuk aplikasi publik gunakan rate limit terdistribusi, autentikasi, dan batas penggunaan per akun.
