# Portofolio Zulfikar Juniarto (100% Free Stack)

Website portofolio editorial berbasis **Astro + Tailwind CSS** dengan pemisahan data (`src/data/portfolio.json`) agar mudah dikelola dan siap di-upgrade ke CMS gratis (Decap CMS).

## Struktur Proyek

- `src/data/portfolio.json` — Satu sumber data tunggal (Profil, Keahlian, Pengalaman, Sertifikasi, Pendidikan, Kontak).
- `src/pages/index.astro` — Halaman utama portofolio responsif (Mobile, Tablet, Desktop).
- `src/pages/cv.astro` — Halaman CV ATS-ready & siap cetak ke PDF (`/cv`).
- `public/admin/` — Konfigurasi **Decap CMS** gratis untuk edit konten via dashboard `/admin`.
- `.github/workflows/deploy.yml` — Pipeline CI/CD gratis ke GitHub Pages.

---

## Menjalankan Secara Lokal

```bash
pnpm install
pnpm dev
```

Buka `http://localhost:4321` di browser.

Untuk menguji build produksi secara lokal:

```bash
pnpm build
pnpm preview
```

---

## Cara Edit Konten

### Fase 1 (Langsung & Cepat)
Edit langsung file `src/data/portfolio.json`. Semua perubahan otomatis ter-render di halaman utama (`/`) dan halaman cetak CV (`/cv`).

### Fase 2 (CMS Dashboard Lokal / Online Gratis)
1. Untuk edit lewat tampilan form CMS di komputer lokal:
   ```bash
   npx decap-server
   ```
   Lalu buka `http://localhost:4321/admin/`.
2. Untuk CMS online gratis di production:
   - Edit `public/admin/config.yml` pada baris `repo: USERNAME/zulfikar-portfolio` sesuai nama repo GitHub Anda.
   - Hubungkan repo ke **Cloudflare Pages** / **Netlify** (gratis) dengan autentikasi GitHub OAuth.

---

## Cara Deploy 100% Gratis (Staging & Production)

### Opsi 1: Cloudflare Pages / Vercel (Rekomendasi — Ada Staging Otomatis)
1. Inisialisasi Git dan push kode ini ke repository GitHub Anda:
   ```bash
   git init
   git add .
   git commit -m "feat: initial astro portfolio"
   git branch -M main
   git remote add origin https://github.com/USERNAME/zulfikar-portfolio.git
   git push -u origin main
   ```
2. Masuk ke **Cloudflare Pages** atau **Vercel** menggunakan akun GitHub (Gratis, tanpa kartu kredit).
3. Pilih repository, lalu atur:
   - **Build command:** `pnpm build`
   - **Output directory:** `dist`
4. **Staging otomatis:** Setiap kali Anda push branch selain `main` (misal `git push origin update-cv`), Cloudflare Pages / Vercel otomatis membuat URL preview sementara sebelum masuk ke domain utama.

### Opsi 2: GitHub Pages (Otomatis via GitHub Actions)
1. Buka repository GitHub Anda > **Settings** > **Pages** > Source pilih **GitHub Actions**.
2. Setiap `git push` ke `main` akan otomatis menjalankan `.github/workflows/deploy.yml` dan merilis situs secara gratis.

---

## Menyimpan CV PDF & Lampiran Sertifikat (Opsional — Blob Store Gratis)
- **Paling Praktis:** Anda sudah memiliki halaman `/cv` yang bisa dicetak atau disimpan sebagai PDF kapan saja secara otomatis dari data terbaru. Jika Anda punya file PDF eksternal, taruh di `public/cv-zulfikar.pdf` lalu ubah `"cvPath": "/cv-zulfikar.pdf"` di `src/data/portfolio.json`.
- **Skala lebih besar (Cloudflare R2):** Jika suatu saat menyimpan banyak dokumen sertifikat PDF/gambar besar, gunakan **Cloudflare R2** (10 GB gratis/bulan, Rp 0 biaya bandwidth download).
