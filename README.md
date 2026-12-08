# Ruang Arah — Pembaruan Final Antarmuka

## Isi pembaruan
- Jadwal belajar menampilkan empat mata pelajaran untuk minggu terpilih dalam satu halaman.
- Setiap mata pelajaran dapat dibuka ke halaman rincian materi, checklist, laporan, dan unggah bukti.
- Dokumentasi proyek portofolio juga diunggah langsung dari halaman proyek.
- Penyimpanan menjadi arsip pemantauan seluruh berkas workspace yang dikelompokkan per bulan.
- Hak akses tetap: semua anggota workspace dapat melihat arsip, hanya pemilik yang dapat menghapus berkas miliknya.

## Pemasangan
1. Buka repository GitHub `prasetama-maker/ruang-arah`.
2. Ganti file `index.html` di root repository dengan `index.html` dari paket ini.
3. Commit perubahan ke branch `main`.
4. Tunggu GitHub Pages selesai memperbarui situs, lalu refresh halaman.

## Supabase
Pembaruan ini menggunakan kolom yang sudah ada pada tabel `uploads` (`category` dan `record_id`) dan bucket yang sudah digunakan. **Tidak perlu menjalankan SQL migration lagi dan tidak perlu mengubah tabel atau bucket Supabase.** Jangan mengganti URL atau publishable key pada konfigurasi aplikasi.
