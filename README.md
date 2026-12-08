# Ruang Arah — PWA / ikon Home Screen

Paket ini memperbarui website Ruang Arah menjadi Progressive Web App (PWA) yang dapat dipasang dari Chrome Android dan dibuka dalam tampilan mandiri.

## Isi paket

- `index.html` — versi website yang sama dengan pembaruan terakhir, ditambah metadata PWA, registrasi service worker, dan tombol instalasi ketika Chrome menyediakan prompt.
- `manifest.webmanifest` — nama, warna, ikon, dan mode tampilan aplikasi.
- `sw.js` — service worker untuk menyimpan app shell dan membantu membuka kerangka website saat koneksi terputus.
- `icons/` — ikon PNG transparan untuk berbagai ukuran, termasuk ikon maskable Android dan Apple Touch Icon.

## Memasang ke GitHub Pages (sekali pembaruan)

Pastikan semua file diletakkan pada branch `main` dan di lokasi berikut:

```text
ruang-arah/
├── index.html                 (ganti file lama)
├── manifest.webmanifest       (file baru)
├── sw.js                      (file baru)
└── icons/                     (folder baru)
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    ├── icon-1024.png
    ├── apple-touch-icon.png
    └── favicon-32.png
```

### Cara dari Android

1. Unduh dan ekstrak `ruang-arah-pwa-final.zip` menggunakan aplikasi Files/Pengelola File. Buka folder hasil ekstrak.
2. Buka Chrome, masuk ke `https://github.com/prasetama-maker/ruang-arah` lalu pastikan kamu login ke akun GitHub yang memiliki akses tulis.
3. Buka branch `main` dan masuk ke halaman utama repository.
4. Ganti `index.html`: buka file `index.html`, tekan ikon pensil **Edit**, pilih seluruh isi lama, lalu tempel isi dari `index.html` baru. Simpan dengan **Commit changes**.
5. Kembali ke halaman utama repository. Pilih **Add file → Create new file**. Pada nama file, tulis `manifest.webmanifest`, tempel isi file manifest dari paket, lalu **Commit changes**.
6. Ulangi **Add file → Create new file** untuk `sw.js`, tempel isi file `sw.js`, lalu **Commit changes**.
7. Buat folder ikon: pilih **Add file → Create new file**, beri nama `icons/.gitkeep`, isi boleh satu karakter titik, lalu commit. Folder `icons` sekarang tersedia.
8. Buka folder `icons` di GitHub. Pilih **Add file → Upload files** dan unggah keenam file PNG dari folder `icons` hasil ekstrak. Commit perubahan.
9. Pastikan struktur file di repository sama seperti susunan di atas. Semua perubahan harus berada di branch `main`, bukan di dalam folder ZIP atau folder tambahan.
10. Tunggu GitHub Pages selesai memperbarui website. Buka `https://prasetama-maker.github.io/ruang-arah/` di Chrome.

> Jika Chrome Android sulit mengunggah beberapa PNG sekaligus, unggah satu per satu dari halaman folder `icons`. Jangan mengunggah file ZIP ke repository sebagai pengganti file-file di dalamnya.

## Memasang sebagai aplikasi di Android

1. Setelah semua file terpasang dan website sudah diperbarui, buka `https://prasetama-maker.github.io/ruang-arah/` di Chrome Android.
2. Muat ulang halaman. Jika tombol **Pasang Ruang Arah** muncul, tekan tombol tersebut dan konfirmasi pemasangan.
3. Jika tombol tidak muncul, buka menu Chrome `⋮` lalu pilih **Install app / Pasang aplikasi** atau **Add to Home screen / Tambahkan ke layar utama** (nama menu bisa berbeda menurut versi Chrome).
4. Selesaikan pemasangan. Ikon RJ gradasi biru–hijau akan muncul di Home Screen dan aplikasi dibuka dalam mode mandiri.

## Catatan penting

- Tidak ada perubahan Supabase dan tidak perlu menjalankan SQL baru.
- Tetap gunakan URL website yang sama. Jangan membuka file `index.html` dari penyimpanan ponsel; instalasi harus dilakukan dari URL GitHub Pages HTTPS.
- Service worker menyimpan kerangka aplikasi dan aset ikon. Login, sinkronisasi progres, unggah, dan pengambilan data Supabase tetap membutuhkan koneksi internet.
- Jika ikon lama masih terlihat setelah pembaruan, hapus pintasan lama dari Home Screen, buka ulang website, lalu pasang kembali. Cache/PWA Chrome terkadang memperbarui ikon dengan jeda.
