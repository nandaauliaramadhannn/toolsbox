# ToolBox — Dokumentasi Aplikasi & Alur Sistem

## 1. Ringkasan Aplikasi

**ToolBox** adalah platform online berbasis web yang menyediakan berbagai tools untuk mengolah file sehari-hari: PDF & dokumen, gambar, video/audio, keamanan, dan developer tools. Konsepnya mirip gabungan iLovePDF + TinyPNG + CloudConvert, dengan identitas dan harga sendiri (fokus awal ke pasar Indonesia).

**Fitur Downloader (YouTube, TikTok, Instagram, dll) DIPISAH menjadi layanan/produk tersendiri**, terpisah dari core ToolBox — baik dari sisi domain, kode, maupun database — untuk mengisolasi risiko hukum/ToS platform pihak ketiga agar tidak berdampak ke seluruh brand utama.

Alur dasar semua tools:
```
User login/tanpa login → pilih tool → upload file → sistem proses (async) → user download hasil
```

---

## 2. Stack Teknis

| Layer | Teknologi |
|---|---|
| Backend / API | Laravel (PHP) |
| Database | MySQL, Primary Key seluruh tabel menggunakan **UUID** (bukan auto-increment int) |
| Queue | Redis + Laravel Horizon |
| Storage File | Cloudflare R2 (S3-compatible) |
| Frontend User | Next.js + Tailwind CSS + shadcn/ui |
| Panel Admin | Next.js (project terpisah dari frontend user) + Tailwind CSS + shadcn/ui |
| Autentikasi | Laravel Sanctum (token-based, dipakai oleh Next.js via API) |
| Downloader Service | Aplikasi/backend terpisah (boleh Laravel juga, tapi repo & database sendiri), subdomain sendiri, mis. `dl.toolbox.com` |

**Prinsip penting:** proses file berat (convert video, OCR, dsb) **tidak boleh** diproses langsung di dalam HTTP request Laravel. Semua request tool wajib: upload → buat job → dilempar ke queue → worker proses di background → user polling/menerima notifikasi saat selesai.

---

## 3. Struktur Proyek (Repo Terpisah)

1. `toolbox-backend` — Laravel API utama (core tools, user, billing, admin API)
2. `toolbox-web` — Next.js frontend user
3. `toolbox-admin` — Next.js panel admin
4. `toolbox-downloader` — Service downloader terpisah (API + worker), database & auth sendiri (bisa reuse akun via SSO/token jika mau terintegrasi ringan)

Alasan pemisahan downloader:
- Risiko takedown/pemblokiran ISP tidak menyeret core produk (PDF/Image tools tetap jalan)
- Bisa dimatikan/diganti provider ekstraksi tanpa mengganggu sistem utama
- Model rate-limit dan legal disclaimer berbeda dari tools lain

---

## 4. Alur Sistem (Detail)

### 4.1 Alur Umum Tool (PDF, Image, Video, OCR, dll)
1. User membuka `toolbox-web`, memilih tool (misal: PDF → Word)
2. Frontend memanggil API Laravel untuk cek kuota/tier user (Free/Pro/Business) via `BillingService`
3. Jika kuota tersedia, backend membuatkan **presigned URL** ke Cloudflare R2, frontend upload file langsung ke R2 (tidak lewat server Laravel — hemat bandwidth server)
4. Setelah upload sukses, frontend memanggil endpoint `create job`. Backend membuat record job baru di MySQL dengan `id` berupa UUID, status `queued`
5. Job didorong ke Redis, diproses oleh worker sesuai kategori (PDF Worker, Image Worker, Video Worker, OCR Worker, Remove-BG Worker)
6. Worker mengambil file dari R2, memproses, menyimpan hasil kembali ke R2, lalu update status job di MySQL menjadi `done` (atau `failed` dengan pesan error)
7. Frontend melakukan polling status job (atau via websocket/pusher jika mau real-time), lalu menampilkan tombol download saat status `done`
8. File hasil disimpan sementara di R2 dan otomatis dihapus setelah periode tertentu (misal 24 jam untuk Free, lebih lama untuk Pro — sesuai kebijakan retensi)

### 4.2 Alur Downloader (Terpisah)
1. User diarahkan (redirect atau embed) ke `toolbox-downloader` (subdomain berbeda)
2. Request masuk ke `Legal & Rate-Limit Guard` — memvalidasi:
   - Apakah URL berasal dari platform yang didukung
   - Rate limit per IP/user (mencegah abuse/mass-scraping)
   - Menampilkan disclaimer wajib: "hanya untuk konten yang Anda miliki hak/izinnya"
3. Jika lolos, job dikirim ke Downloader Worker (menggunakan extractor seperti yt-dlp atau sejenis)
4. Hasil disimpan sementara di R2 dengan **masa berlaku link sangat singkat** (misal 1 jam) lalu otomatis terhapus
5. Semua request dicatat (log) untuk keperluan audit/moderasi jika ada komplain hak cipta
6. Admin panel punya modul khusus untuk memantau/menghentikan sementara layanan downloader per platform jika terjadi masalah legal

### 4.3 Alur Panel Admin
1. Admin login melalui `toolbox-admin` (role-based: super admin, support, finance)
2. Modul yang tersedia:
   - **Manajemen User** — lihat, suspend, ubah tier langganan manual
   - **Manajemen Tools** — enable/disable tool tertentu, atur limit per tier
   - **Monitoring Job** — lihat job gagal, retry manual, lihat beban worker
   - **Billing & Revenue** — laporan pendapatan, riwayat pembayaran
   - **Moderasi Downloader** — lihat log, blokir platform/IP tertentu, tanggapi laporan pelanggaran hak cipta
   - **Usage Analytics** — tool paling banyak dipakai, jam sibuk, dsb (untuk keputusan scaling)

---

## 5. Struktur Data (Ringkas, Prinsip UUID)

Semua tabel utama menggunakan `UUID` sebagai primary key (bukan integer auto-increment), agar:
- ID tidak bisa ditebak (aman untuk endpoint publik seperti `download/{uuid}`)
- Memudahkan sinkronisasi antar service (core, downloader) tanpa konflik ID

Tabel inti (garis besar, bukan skema final):

- `users` (uuid, email, password, tier, quota_used, created_at, ...)
- `tools` (uuid, slug, kategori, status_aktif, limit_free, limit_pro, ...)
- `jobs` (uuid, user_id, tool_id, status, input_path, output_path, error_message, created_at, expired_at)
- `subscriptions` (uuid, user_id, plan, status, started_at, ends_at)
- `payments` (uuid, user_id, amount, method, status, ...)
- `admin_users` (uuid, name, email, role)
- `downloader_logs` (uuid, source_url, platform, ip_address, status, created_at) — **di database terpisah**

---

## 6. Kategori & Daftar Tools

### PDF & Document
PDF → Word, PDF → Excel, PDF → PowerPoint, Word → PDF, JPG → PDF, PNG → PDF, Merge PDF, Split PDF, Compress PDF, Rotate PDF, PDF → JPG, OCR PDF, Remove PDF Password

### Video & Audio
Video → MP3, Video → WAV, Video → GIF, Video Compressor, Video Converter, Extract Audio, Resize Video, Trim Video, Merge Video

### Image
Remove Background, Compress Image, Resize Image, JPG ↔ PNG, WebP Converter, Image → PDF, Crop Image, Blur Image, Image Upscaler

### Security
Password Generator, Hash Generator, QR Generator, QR Scanner, Encrypt PDF, Decrypt PDF, File Checksum

### Developer Tools
JSON Formatter, JSON Validator, Base64 Encoder/Decoder, URL Encoder/Decoder, HTML Formatter, CSS Formatter, JWT Decoder, UUID Generator, Timestamp Converter, Regex Tester

### Downloader (Layanan Terpisah)
YouTube, TikTok, Instagram, Facebook, Twitter/X Downloader — **hanya untuk konten yang boleh diunduh oleh pengguna**, dengan disclaimer wajib dan rate-limit ketat.

---

## 7. MVP (Fase 1)

Fokus 10 tools bernilai tinggi & sering dicari sebelum ekspansi ke kategori lain:

1. PDF → Word
2. Word → PDF
3. Merge PDF
4. Compress PDF
5. JPG → PDF
6. Remove Background
7. Image Compressor
8. Video → MP3
9. Video Compressor
10. QR Generator

Downloader **tidak masuk MVP fase 1** — dibangun setelah core tools stabil, karena risiko legal & operasionalnya lebih tinggi dan butuh infrastruktur/monitoring terpisah.

---

## 8. Model Bisnis (Ringkasan)

| Tier | Harga | Batasan |
|---|---|---|
| Free | Rp0 | 5–10 proses/hari, file maks 10–25MB, hasil dihapus otomatis |
| Pro | Rp49K–99K/bulan | Unlimited (fair-use), file lebih besar, batch processing, tanpa iklan, history job |
| Business/API | Usage-based | Akses API (convert, remove-bg, OCR), webhook, SLA lebih tinggi |

---

## 9. Aturan Umum (Rules)

1. **Tidak ada proses file berat secara sinkron di HTTP request** — wajib lewat queue & worker.
2. **File user disimpan sementara**, bukan permanen, kecuali user Pro yang mengaktifkan history.
3. **Downloader wajib terpisah** secara infrastruktur (domain, database, kadang bahkan hosting) dari core ToolBox.
4. **Semua ID publik menggunakan UUID**, tidak boleh expose auto-increment ID.
5. **Setiap job dan request downloader dicatat log** untuk keperluan audit dan penanganan komplain.
6. **Admin panel dan user frontend adalah dua aplikasi Next.js terpisah**, tidak digabung dalam satu repo/deploy, agar akses admin bisa lebih diisolasi secara keamanan.
7. **Rate limiting wajib diterapkan** di level API Gateway (Laravel) untuk semua endpoint, terutama tools yang compute-intensive (video, OCR) dan downloader.
