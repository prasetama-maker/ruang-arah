# Ruang Arah — paket final

Website belajar bersama Ridho dan Jupril dengan tema visual yang mengikuti bidang studi masing-masing.

## Isi paket
- `index.html` — aplikasi web satu halaman, lengkap dengan login Supabase, workspace bersama, materi empat semester, 192 target mingguan, 24 proyek portofolio, evaluasi, lima PTN, dan penyimpanan file online.
- `supabase-migration.sql` — migrasi untuk kode undangan workspace, RPC pembuatan/gabung workspace, kebijakan baca workspace, dan kebijakan Storage privat.

## Tema visual
- Ridho: dominan biru; ilustrasi struktur, bangunan, jembatan, dan geometri. Fokus utama Teknik Sipil, alternatif Arsitektur.
- Jupril: dominan hijau; ilustrasi ekosistem, vegetasi, dan aliran air. Fokus utama Teknik Lingkungan, alternatif Kehutanan.
- Identitas bersama Ruang Arah tetap menggunakan aksen hijau pada judul dan elemen merek.

## Pemasangan satu kali
1. Buka Supabase → SQL Editor → New query.
2. Salin seluruh isi `supabase-migration.sql`, jalankan satu kali, lalu pastikan tidak ada error. Migrasi ini tidak menghapus tabel atau data yang sudah ada.
3. Buka Authentication → URL Configuration. Set Site URL dan Redirect URLs ke `https://prasetama-maker.github.io/ruang-arah/`.
4. Pastikan Email provider aktif. Jika Confirm email aktif, masing-masing pengguna harus menyelesaikan verifikasi email.
5. Di repositori GitHub `prasetama-maker/ruang-arah`, ganti file `index.html` lama dengan `index.html` dari paket ini. Jangan unggah file SQL ke folder website.
6. Tunggu GitHub Pages selesai deploy, lalu buka website dan masuk menggunakan akun masing-masing.

## Menghubungkan dua akun
1. Pengguna pertama mendaftar/login, memilih perannya (Ridho atau Jupril), lalu membuat workspace.
2. Salin kode undangan yang muncul di halaman Pengaturan.
3. Pengguna kedua mendaftar/login menggunakan email dan password sendiri, memilih peran yang belum digunakan, lalu memasukkan kode undangan.
4. Setelah terhubung, kedua akun dapat melihat ringkasan progres belajar, portofolio, dan berkas workspace. Setiap akun hanya dapat mengubah atau menghapus catatan dan berkas miliknya sendiri.

## Penyimpanan dan keamanan
- Bucket `ruang-arah-files` tetap privat dengan batas 10 MiB per file.
- Jalur file menggunakan `workspace_id/user_id/nama-file`. Anggota workspace dapat membaca file, tetapi hanya pemiliknya yang dapat mengubah atau menghapusnya.
- Publishable key boleh digunakan di frontend. Jangan pernah memasukkan `service_role` atau secret key ke `index.html`.
- Jangan berbagi password; bagikan hanya kode undangan workspace kepada rekan yang dituju.

## Isi pembelajaran
- Empat mata pelajaran: Matematika Tingkat Lanjut, Fisika, Kimia, dan Biologi.
- 48 minggu, 192 target, dari Semester 3 sampai Semester 6.
- Dua belas proyek portofolio untuk setiap peserta.
- PTN acuan: ITS, UB, UPN Veteran Jawa Timur, UNDIP, dan UM.
