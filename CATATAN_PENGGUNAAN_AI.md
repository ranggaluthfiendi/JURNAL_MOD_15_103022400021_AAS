# Catatan Penggunaan AI

Nama: Rangga Luthfiendi  
NIM: 103022400021  
Mata kuliah: Perancangan dan Pemrograman Web - Jurnal Modul 15

AI yang digunakan: Codex, untuk membantu membaca instruksi, menyiapkan konfigurasi environment, menghubungkan Neon, menguji aplikasi, dan menyusun laporan. Login akun dan pengisian kredensial dilakukan oleh pemilik akun.

## Masalah: migrasi tidak membaca URL database

1. **Gejala atau pesan error:** ketika Prisma Migrate dijalankan dari root TEMPLATE menggunakan konfigurasi backend, keluar pesan `The datasource.url property is required in your Prisma config file when using prisma migrate deploy.`
2. **Saran AI:** jalankan migrasi dari folder backend yang memiliki `.env`, gunakan koneksi direct Neon pada `DIRECT_URL`, dan pertahankan koneksi pooled pada `DATABASE_URL` untuk aplikasi. Pada Prisma 7, URL migrasi berada di `prisma.config.ts`, bukan blok datasource di `schema.prisma`.
3. **Cara memeriksa saran sebelum memakai:** periksa `package.json` untuk memastikan versi Prisma 7; periksa `prisma.config.ts` yang membaca `DIRECT_URL`; cocokan dengan dokumentasi resmi Prisma dan skill Neon mengenai koneksi pooled/direct. Nilai kredensial hanya diperiksa secara lokal, tidak disalin ke laporan.
4. **Hasil:** `npx prisma migrate deploy` dari folder backend berhasil menerapkan keempat migrasi. Pemeriksaan database menemukan tabel `tasks` dan `users`. Seluruh 12 integration/e2e test backend lulus, dan pengujian browser lokal berhasil membuat, menandai selesai, serta menghapus task dengan perubahan yang diperiksa langsung pada Neon.

## Hasil pemeriksaan tambahan

- Build backend dan frontend berhasil.
- 15 unit test backend lulus.
- Endpoint backend lokal `/tasks` tanpa token mengembalikan 401.
- Preflight lokal OPTIONS mengembalikan 204 dengan origin yang sesuai.
- Frontend Vercel berhasil dibuka pada `/login` dan tetap 200 setelah refresh; koneksi menggunakan TLS 1.3.
- Fitur AI diuji melalui browser lokal menggunakan API Groq sungguhan: POST /ai/parse-task menghasilkan 201 dan mengisi form dengan judul, tenggat, dan prioritas hasil parsing.
- Pengguna mencoba dua kartu untuk verifikasi Render dan keduanya gagal. Screenshot yang dilampirkan memperlihatkan pesan "Your card does not support this type of purchase." Backend akhirnya dideploy ke Vercel sesuai pilihan pengguna.
- Pengujian browser produksi Vercel berhasil register 201, login 200, membaca task 200, menambah task 201, menandai selesai 200, menghapus task 204, dan memproses AI 201.
- Error CORS awal direkam sebelum perbaikan. Setelah CORS_ORIGIN sesuai URL frontend dan backend dideploy ulang, preflight browser OPTIONS menghasilkan 204 dengan header origin yang benar.
- Task bukti dari aplikasi produksi masih tersimpan di Neon. Pemeriksaan produksi pada output/bukti/produksi-verifikasi.json memakai API sungguhan, bukan mock.

Referensi pemeriksaan: https://www.prisma.io/docs/orm/v7/reference/prisma-config-reference dan https://neon.com/docs/connect/connection-pooling.
