# NOIR Website Agency

Proyek ini melanjutkan [urDrek0/noir-company-profile](https://github.com/urDrek0/noir-company-profile).

## Stack

Vite, React, TypeScript, Tailwind CSS v4, GSAP (ScrollTrigger), Motion. Galaksi di hero memakai partikel WebGL murni di `src/gl/galaxy.ts`. Section lain memakai latar bintang canvas 2D di `src/components/Starfield.tsx`.

## Perintah

```bash
npm install
npm run dev
npm run build
npm run lint
```

## Alur kerja tim

Push ke `main` langsung di-deploy ke production oleh Vercel. Jadi setiap perubahan lewat branch dan pull request.

1. Ambil versi terbaru: `git switch main`, lalu `git pull`.
2. Buat branch: `git switch -c jenis/nama-singkat`, misalnya `feat/form-kontak` atau `fix/link-sosial`.
3. Sebelum commit, jalankan `npm run build` dan `npm run lint`. `npm run dev` tidak memeriksa error TypeScript, `npm run build` memeriksanya.
4. Push branch, lalu buka pull request ke `main`.
5. Tunggu check Vercel hijau dan cek link Preview. Kalau merah, baca Build Logs, perbaiki, lalu push lagi ke branch yang sama.
6. Merge dengan **Create a merge commit**.
