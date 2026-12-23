# Jurnal Modul 15

Frontend: https://jurnal15-103022400021.vercel.app/login

Backend: https://jurnal15-103022400021-api.vercel.app

Repositori: https://github.com/ranggaluthfiendi/JURNAL_MOD_15_103022400021_AAS

## Hasil

- Backend NestJS dan frontend Vite sudah aktif di Vercel.
- Neon webpro / production memiliki tabel tasks dan users; empat migrasi diterapkan.
- Build backend/frontend, 15 unit test dan 12 integration test lulus.
- Browser produksi berhasil register, login, menambah task, menandai selesai, menghapus task dan mengisi form otomatis menggunakan Groq.
- Preflight browser OPTIONS menghasilkan 204 dengan origin frontend HTTPS yang benar.
- Satu task dari aplikasi produksi dibiarkan tersimpan di Neon sebagai bukti.
- Pengguna mencoba dua kartu untuk verifikasi Render, tetapi keduanya gagal. Screenshot salah satu kegagalan menunjukkan pesan "Your card does not support this type of purchase." Backend akhirnya memakai Vercel sesuai pilihan pengguna.

## Laporan

Laporan akhir: output/pribadi/Jurnal15_103022400021_Rangga_Luthfiendi.pdf.

Format polos: teks hitam, halaman putih, tabel sederhana tanpa warna latar. Screenshot kegagalan Render dan keterangan dua kartu sudah dimasukkan. Karena screenshot memuat alamat pribadi, output/pribadi diabaikan Git dan tidak diunggah ke repo publik.

Bukti pengujian tanpa secret berada di output/bukti. Sebagian bukti berupa hasil query atau rekaman pengujian otomatis; screenshot dashboard Neon Tables dan tampilan DevTools dapat dilengkapi manual jika bentuk tersebut diwajibkan dosen/asisten.

Penyesuaian dari jurnal: backend memakai Vercel, Neon menggunakan PostgreSQL 18, kedua aplikasi ada di dua folder dalam satu repo. Jurnal menyebut Render, PostgreSQL 16, dan dua repositori.

## Konfigurasi produksi

Backend Vercel: jurnal15-103022400021-api, Root Directory perancangan-pemrograman-web-be, framework NestJS, Node.js 24, region sin1. Build Command: npm run build && npm run db:deploy.

Environment backend: DATABASE_URL pooled, DIRECT_URL direct, JWT_SECRET, JWT_EXPIRES_IN, CORS_ORIGIN, GROQ_API_KEY, GROQ_MODEL. CORS_ORIGIN produksi: https://jurnal15-103022400021.vercel.app.

Frontend Vercel: jurnal15-103022400021, Root Directory perancangan-pemrograman-web-fe, framework Vite, Build Command npm run build, Output Directory dist. VITE_API_URL: https://jurnal15-103022400021-api.vercel.app.

Rewrite SPA pada vercel.json mempertahankan halaman /login setelah refresh. Password, connection string lengkap, JWT_SECRET dan key Groq tidak boleh masuk source code atau laporan.

## Menjalankan lokal

Pada checkout baru, jalankan npm ci di root dan di masing-masing folder backend/frontend. Isi .env menggunakan .env.example tanpa membagikan nilai secret. Pada workspace ini dependensi dan .env sudah tersedia.

Dari root:

```powershell
npm run build
npm test
npm run test:e2e
npm run db:deploy
npm start
```

Terminal lain:

```powershell
npm run dev:frontend
```

Backend lokal: http://localhost:3001. Frontend lokal: http://localhost:5173. Environment backend lokal tetap memakai CORS_ORIGIN=http://localhost:5173 dan database Neon. Server uji lokal sudah dihentikan; layanan Vercel dan Neon tetap aktif.
