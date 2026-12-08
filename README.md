# Ruang Arah — paket fondasi antarmuka

Paket ini adalah **fondasi antarmuka awal**, bukan versi final produksi. Isinya menyediakan halaman masuk/daftar Supabase dan kerangka navigasi Ruang Arah untuk pengembangan berikutnya.

## Isi
- `index.html` — antarmuka responsif awal.
- Login dan registrasi Supabase Auth (memerlukan konfigurasi URL + publishable key).
- Kerangka halaman Dashboard, Profil, Materi, Jadwal, Portofolio, Progres, PTN, dan Penyimpanan.

## Sebelum digunakan
1. Buka `index.html` sebagai teks.
2. Cari `ISI_PROJECT_URL` dan `ISI_PUBLISHABLE_KEY`.
3. Ganti dengan **Project URL** dan **Publishable key** dari Supabase → Project Settings → API.
4. Jangan pernah memasukkan `service_role` key ke file frontend.
5. Atur Site URL dan Redirect URLs di Supabase Authentication sesuai alamat website setelah hosting disiapkan.

## Status integrasi
Skema database sudah dibuat di proyek Supabase, tetapi kolom tabel yang persis dan kebijakan RLS perlu dicocokkan sebelum fitur penyimpanan progres, workspace bersama, portofolio, dan Storage diaktifkan. Karena itu, fitur-fitur tersebut belum diklaim aktif dalam paket ini.

## Catatan
Jangan mengunggah file berisi kredensial rahasia. Publishable key memang dirancang untuk frontend, tetapi akses data tetap harus dilindungi oleh RLS.
