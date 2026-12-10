# Ruang Arah — Room Chat (PWA)

Paket ini menambahkan Room Chat ke website Ruang Arah yang sudah ada. Seluruh fitur belajar, portofolio, evaluasi, PTN, penyimpanan, akun, workspace, dan PWA tetap dipertahankan.

## Fitur Room Chat

- Percakapan real-time antara anggota workspace (Ridho dan Jupril).
- Riwayat pesan tersimpan; tampilan dikelompokkan berdasarkan tanggal.
- Balas pesan, edit pesan sendiri, dan hapus pesan sendiri (soft delete).
- Reaksi emoji.
- Lampiran file privat maksimal 10 MB per file.
- Indikator pesan dibaca/terkirim.
- Indikator sedang mengetik.
- Pencarian pesan dan nama lampiran.
- Badge pesan belum dibaca.
- Notifikasi browser ketika aplikasi/halaman masih berjalan dan izin notifikasi diberikan.
- Tata letak responsif untuk ponsel dan desktop.

## Isi paket

- `index.html` — website lama dengan Room Chat terintegrasi.
- `manifest.webmanifest`, `sw.js`, `icons/` — konfigurasi PWA dan ikon aplikasi.
- `sql/ruang-arah-room-chat.sql` — migrasi database dan kebijakan keamanan Room Chat.

## Urutan pemasangan (lakukan satu kali)

### Bagian A — Supabase terlebih dahulu

1. Buka Supabase project **Prasetama**.
2. Buka **SQL Editor** → **New query**.
3. Buka file `sql/ruang-arah-room-chat.sql` dari paket ini.
4. Salin seluruh isinya ke SQL Editor.
5. Klik **Run** satu kali.
6. Pastikan hasilnya sukses tanpa error. Jangan menghapus tabel atau bucket Ruang Arah yang sudah ada.

Migrasi membuat empat tabel baru (`chat_messages`, `chat_message_reads`, `chat_message_reactions`, `chat_typing`) dan satu bucket privat baru (`ruang-arah-chat`). Tabel serta bucket lama tidak diubah. Akses data chat dibatasi RLS berdasarkan keanggotaan workspace; lampiran dibatasi pada anggota workspace dan pemilik file.

### Bagian B — GitHub

Buka repository `https://github.com/prasetama-maker/ruang-arah`, branch `main`, lalu perbarui file/folder berikut dari paket:

```text
ruang-arah/
├── index.html                  (GANTI file lama)
├── manifest.webmanifest        (GANTI jika sudah ada / tambah jika belum)
├── sw.js                       (GANTI file lama)
├── icons/                      (GANTI isi folder dengan ikon dari paket)
└── sql/
    └── ruang-arah-room-chat.sql (boleh ikut disimpan di repo sebagai arsip)
```

Untuk GitHub Pages, pastikan `index.html`, `manifest.webmanifest`, `sw.js`, dan folder `icons` berada langsung di root repository, bukan di dalam folder pembungkus ZIP. File SQL boleh disimpan sebagai arsip, tetapi tidak perlu diakses website.

Commit semua perubahan ke branch `main`. Jangan mengubah URL website dan jangan membuat repository baru.

### Bagian C — Uji Room Chat

1. Tunggu GitHub Pages selesai menerbitkan perubahan.
2. Buka `https://prasetama-maker.github.io/ruang-arah/` dan masuk menggunakan akun Ridho.
3. Buka menu **Room Chat**, kirim pesan percobaan.
4. Buka website pada perangkat/browser lain menggunakan akun Jupril.
5. Pastikan pesan Ridho muncul; balas dari akun Jupril.
6. Uji balas, edit, hapus, reaksi, pencarian, tanda dibaca, dan lampiran kecil.
7. Coba dari dua akun untuk memastikan masing-masing hanya bisa mengubah pesan miliknya sendiri.

## Catatan penting

- **Supabase harus diperbarui** untuk fitur chat. Jalankan SQL migrasi di Bagian A sebelum mencoba menu Room Chat.
- Jangan mengubah atau mengganti tabel progres/portofolio yang sudah ada.
- Tidak perlu memasukkan `service_role` key. Website tetap memakai publishable key yang sudah digunakan.
- Lampiran chat memakai bucket privat baru dan batas 10 MiB per file.
- Notifikasi browser pada paket ini bekerja saat halaman/aplikasi sedang berjalan. Notifikasi push saat aplikasi benar-benar tertutup memerlukan konfigurasi Web Push tambahan (VAPID dan server/Edge Function); itu belum diaktifkan dalam paket ini.
- Fitur chat memerlukan internet untuk sinkronisasi real-time, pengiriman pesan, dan lampiran.
- Jika menu chat menampilkan pesan bahwa tabel belum siap, periksa apakah migrasi SQL sudah berhasil dijalankan.
