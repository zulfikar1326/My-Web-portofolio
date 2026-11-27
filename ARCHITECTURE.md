# Blueprint Arsitektur Sistem: Portofolio ke Headless CMS

Dokumen ini adalah cetak biru teknis untuk membangun website portofolio profesional (berdasarkan desain editorial `file.html`) dengan fondasi arsitektur yang siap di-upgrade menjadi sistem CMS (Content Management System) di masa depan tanpa merusak tampilan.

---

## 1. Arsitektur Tingkat Tinggi (High-Level Architecture)

```
[ Pengunjung / HR / Recruiter ]
                │
                ▼ (HTTPS via Cloudflare CDN)
    ┌───────────────────────┐
    │  Frontend Application │ <── Dibangun dari file.html
    │  (Astro / Next.js)    │     (Tailwind CSS + Micro-interactions)
    └───────────┬───────────┘
                │
         (Fetch Content)
                │
                ▼
   ┌─────────────────────────┐
   │ Content Layer / API GW  │
   │ - Fase 1: local data.json
   │ - Fase 2: Headless CMS  │
   └────────────┬────────────┘
                │
   ┌────────────┴────────────┐
   ▼                         ▼
┌──────────────┐     ┌──────────────┐
│ Database     │     │ Asset Store  │
│ (SQLite /    │     │ (S3 / R2     │
│ PostgreSQL)  │     │ Storage)     │
└──────────────┘     └──────────────┘
```

---

## 2. Pemilihan Teknologi (Tech Stack) & Tools

Untuk kebutuhan portofolio kerja yang cepat, zero-cost saat awal, dan modular untuk CMS nanti:

| Layer | Rekomendasi Tech Stack | Alasan & Karakteristik |
| :--- | :--- | :--- |
| **Frontend Framework** | **Astro** (atau **Next.js App Router**) | Super cepat (Static-Site Generation / SSG), SEO sempurna, zero-JS by default, sangat mudah diintegrasikan dengan konten JSON/Markdown. |
| **Styling** | **Tailwind CSS v3/v4** | Sesuai dengan markup di `file.html`, utility-first, dan mudah dirapikan. |
| **Font Family** | **Inter** + **JetBrains Mono** | Sesuai desain editorial `file.html` (tipe teks teknis & clean). |
| **Backend / CMS** | **Astro Content Collections** (Fase 1) ➔ **Payload CMS / Directus / Decap CMS** (Fase 2) | Dimulai tanpa backend server (cukup JSON file berbasis Git). Di fase 2 tinggal tambahkan panel admin berbasis SQLite/PostgreSQL. |
| **Database** | **SQLite (via Turso)** atau **PostgreSQL (Supabase/Neon)** | Serverless, gratis di free tier, handal untuk CRUD konten portofolio. |
| **Asset Storage** | **Cloudflare R2** / Local Public Assets | Tempat menyimpan file CV format PDF dan lampiran sertifikat. Bebas biaya bandwidth egress. |
| **Runtime & Package Manager** | **Node.js (LTS)** + **pnpm** | Cepat, efisien disk space, dan standar industri modern. |

---

## 3. Pembagian Layer Teknis: Dari Frontend hingga Deployment

### A. Frontend Layer
* **Tanggung Jawab:**
  * Me-render tampilan editorial Swiss dari `file.html`.
  * Memastikan tata letak responsif penuh (desktop, tablet, dan mobile) tanpa fixed-width container.
  * Navigasi anchor link yang mulus (`#keahlian`, `#pengalaman`, dll).
  * Feedback interaktif: Tombol copy email & nomor HP dengan pop-up toast "Tersalin", micro-spring feedback saat klik tombol.
* **Skill Terkait:**
  * `@skill:impeccable` & `@skill:taste-skill` (Presisi layout editorial & typography).
  * `@skill:antislop-layoutmobile` (Memastikan grid responsive mobile tanpa layout overflow).
  * `@skill:micro-interaction` (Feedback interaksi klik & copy 150ms).

### B. Backend & Data Layer
* **Tanggung Jawab:**
  * **Fase 1 (Statis):** Menyimpan data di file tunggal `src/content/cv.json`.
  * **Fase 2 (CMS Dinamis):**
    * Endpoint `GET /api/portfolio`: Publik, di-cache di edge/CDN.
    * Endpoint `PUT /api/portfolio`: Diproteksi sesi login admin (OAuth / Session cookie).
    * Validasi skema (menggunakan Zod): memastikan angka pengalaman, deskripsi, dan link sertifikat sesuai tipe data.
* **Skill Terkait:**
  * `@skill:data-storage` (Perancangan skema data: Profile, Metrics, Experience, Skills, Certifications).
  * `@skill:api-design` (Desain REST endpoint yang aman, idempotent, dan konsisten).
  * `@skill:caching` (Edge caching agar web dibuka instan tanpa membebani server).

### C. Lingkungan (Environments): Local, Staging, Production

1. **Local Development (`localhost:3000`):**
   * Menjalankan server dev dengan `pnpm dev`.
   * Hot Module Replacement (HMR) untuk pengeditan instan.
   * Linter & formatter (Prettier, ESLint).

2. **Staging Environment (Preview Branch):**
   * Setiap kali Anda membuat branch baru di Git (`git push origin feature/update-cv`), otomatis terbit URL preview (misal: `https://preview-cv-branch.vercel.app`).
   * Tempat Anda melihat tampilan hasil edit CMS sebelum ditampilkan ke publik/recruiter.

3. **Production Environment (`domain-kamu.com`):**
   * Di-trigger otomatis setiap kali branch `main` di-merge.
   * Dihubungkan ke custom domain dengan proteksi HTTPS otomatis & CDN global.

---

## 4. CI/CD & Deployment Pipeline

```
[ Git Push ke GitHub ]
         │
         ├──> [ GitHub Actions / Vercel Build ]
         │       ├── 1. Audit Linter & Format Check (ESLint)
         │       ├── 2. Build Static Assets (pnpm build)
         │       └── 3. Deploy Artifacts ke Edge
         │
         ▼
[ Vercel / Cloudflare Pages ] (Global Edge Network)
```

* **Platform Hosting Terbaik:** **Vercel** atau **Cloudflare Pages** (keduanya memiliki tier gratis yang sangat memadai untuk portofolio + CMS ringan).
* **Skill Terkait:**
  * `@skill:dns` (Pengaturan DNS, A record / CNAME, dan propagation domain pribadi).
  * `@skill:content-delivery` (CDN caching untuk static assets dan gambar).
