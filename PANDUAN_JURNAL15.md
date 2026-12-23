# Jurnal Modul 15 — Deployment Task Manager

## Status persiapan

- Backend: CORS_ORIGIN, PORT, dan JWT_SECRET dibaca dari environment.
- ConfigModule sudah tersedia dan global pada template.
- Frontend: VITE_API_URL dan rewrite SPA vercel.json sudah disiapkan.
- Prisma 7: migrasi menggunakan DIRECT_URL di prisma.config.ts; aplikasi menggunakan DATABASE_URL di PrismaService. Jangan tambahkan url/directUrl ke schema.prisma.
- .env.example hanya berisi contoh. .env lokal diabaikan Git.
- JWT_SECRET lokal sudah dibuat acak, jangan tampilkan nilainya dalam bukti.
- DATABASE_URL pooled, DIRECT_URL direct, dan GROQ_API_KEY sudah diisi pada .env backend yang diabaikan Git. Backend lokal saat ini terhubung ke Neon production, bukan database laptop.
- Kedua folder berada dalam satu repositori Git lokal, dengan remote https://github.com/ranggaluthfiendi/JURNAL_MOD_15_103022400021_AAS.git.
- Neon webpro / production sudah terhubung. Empat migrasi berhasil diterapkan, tabel tasks dan users terverifikasi.
- Build backend/frontend, 15 unit test, 12 integration test, browser CRUD, serta parsing AI melalui Groq sudah lulus.
- Frontend aktif: https://jurnal15-103022400021.vercel.app/login. Refresh /login menghasilkan 200, TLS 1.3.
- Backend Render belum berhasil dibuat: API mengembalikan 402 dan meminta payment information walaupun plan free. VITE_API_URL produksi belum dipasang; login produksi belum berfungsi.
- Bukti asli dan hasil pemeriksaan berada di output/bukti. PDF berstatus draf selama backend Render dan verifikasi produksi belum selesai.

## A. Jalankan lokal

1. .env backend saat ini sudah berisi koneksi Neon dan key Groq. Jika ingin memakai PostgreSQL laptop, ganti DATABASE_URL dan DIRECT_URL ke database lokal yang telah disiapkan. Jangan tampilkan nilainya dalam screenshot.
2. Terminal backend:

```powershell
npx prisma migrate deploy
npm run build
npm run start:prod
```

3. Terminal lain:

```powershell
curl.exe -i http://localhost:3001/tasks
```

Harus terlihat HTTP 401. Ambil screenshot terminal. Ambil juga cuplikan main.ts dan auth.constants.ts, serta git status --short --untracked-files=all. Nilai secret tidak boleh terlihat.

4. Terminal frontend: `npm run dev`, buka http://localhost:5173. Uji register, login, dan task.
5. Dari folder TEMPLATE (root repo), jalankan jika perubahan belum di-commit/push:

```powershell
git status --short --untracked-files=all
git add .
git commit -m "Prepare Task Manager deployment"
git branch -M main
git push -u origin main
```

Pastikan .env tidak masuk daftar berkas. Jika memakai gh dan login kedaluwarsa, jalankan `gh auth login` sendiri; jangan kirim token ke chat.

## B. Neon

1. Create project: webpro, PostgreSQL 16, region terdekat.
2. Pada Connect ambil pooled connection string dan direct connection string, keduanya dengan sslmode=require. Simpan di editor/catatan pribadi.
3. Untuk migrasi Neon dari laptop, ubah sementara DIRECT_URL di .env backend ke koneksi direct Neon. DATABASE_URL lokal tetap.
4. Jalankan `npx prisma migrate deploy`, ambil screenshot hasilnya. Jangan jalankan migrate dev ke Neon.
5. Kembalikan DIRECT_URL lokal. Di Neon Tables, pastikan tasks dan users ada lalu ambil screenshot.

## C. Render

New > Web Service > pilih JURNAL_MOD_15_103022400021_AAS. Runtime Node, Root Directory `perancangan-pemrograman-web-be`, instance Free.

Build Command:

```text
npm install && npx prisma generate && npm run build && npx prisma migrate deploy
```

Start Command: `npm run start:prod`.

Isi environment di dashboard, bukan di source code:

| Key | Nilai |
| --- | --- |
| DATABASE_URL | pooled Neon |
| DIRECT_URL | direct Neon |
| JWT_SECRET | secret acak dari .env lokal |
| JWT_EXPIRES_IN | 1d |
| CORS_ORIGIN | http://localhost:5173 dahulu |
| GROQ_API_KEY | key Groq milikmu |
| GROQ_MODEL | openai/gpt-oss-120b atau model yang tersedia pada akun |

Jangan tambahkan PORT. Setelah deploy berhasil, `curl.exe -i https://BACKEND.onrender.com/tasks` harus 401. Simpan URL backend, screenshot log build/migrasi, hasil curl, dan daftar nama environment dengan seluruh nilainya ditutup.

## D. Vercel

Import repo JURNAL_MOD_15_103022400021_AAS, Root Directory `perancangan-pemrograman-web-fe`, preset Vite, Build Command `npm run build`, Output Directory `dist`. Isi VITE_API_URL dengan URL backend HTTPS tanpa slash akhir, lalu Deploy.

Buka /login dan refresh. Halaman harus tetap tampil. Simpan screenshot dengan address bar dan bukti HTTPS serta screenshot vercel.json. Jika mengubah VITE_API_URL, lakukan redeploy.

## E. CORS dan verifikasi

1. Sebelum memperbaiki CORS, coba login pada URL Vercel sambil membuka DevTools > Console. Ambil screenshot error CORS.
2. Di Render ubah CORS_ORIGIN menjadi origin Vercel persis, misalnya https://PROYEK.vercel.app (tanpa path/slash akhir). Tunggu deploy selesai.
3. Buka DevTools > Network. Register akun baru, login, tambah task, tandai selesai, hapus task; pastikan semua request terkait 2xx.
4. Cari request OPTIONS, harus 204 dan header Access-Control-Allow-Origin sama dengan frontend. Jika OPTIONS tidak terlihat, tampilkan semua request, nonaktifkan cache dan coba lagi.
5. Coba fitur AI dengan kalimat bebas, pastikan form terisi.
6. Buat satu task tambahan dan biarkan ada agar bisa dibuktikan pada Neon Tables > tasks.
7. Ambil screenshot Network berisi request HTTPS Vercel ke Render serta screenshot baris task produksi di Neon. Jangan tampilkan bearer token, password, atau API key.

## PDF akhir

Susun Jurnal15_NIM_Nama.pdf berisi identitas, empat tautan (folder backend di GitHub, folder frontend di GitHub, backend Render, frontend Vercel), Bukti A–E, dan catatan penggunaan AI. Instruksi jurnal menyebut dua repositori; konfirmasikan penerimaan satu repo dengan dua folder kepada asisten/dosen, atau pisahkan jika diwajibkan.

Contoh catatan AI (sesuaikan dengan kegiatan yang benar-benar dilakukan):

> Saya menggunakan Codex untuk membantu membaca instruksi jurnal, memeriksa template, menyiapkan konfigurasi environment dan deployment, serta menjalankan pemeriksaan build. Pengisian kredensial, pengelolaan akun, dan pemeriksaan hasil deployment dilakukan menggunakan akun saya. Hasil yang belum diuji tidak saya nyatakan berhasil.

Belum ada bukti deployment produksi dalam folder ini. Gunakan screenshot asli setelah masing-masing langkah berhasil. Jangan menghapus layanan sampai penilaian selesai.
