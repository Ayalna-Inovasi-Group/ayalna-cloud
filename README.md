<div align="center">

<img src="assets/og-cover.jpg" alt="Ayalna Cloud — Infrastruktur cloud yang andal, cepat & aman dari Sulawesi Tenggara" width="100%" />

# ☁️ Ayalna Cloud

**Infrastruktur cloud yang andal, cepat & aman dari Sulawesi Tenggara.**

Pilar infrastruktur cloud **PT. Ayalna Inovasi Group** — status layanan live, jurnal teknik dwibahasa,
katalog layanan, dan konsultasi infrastruktur dalam satu situs.

[![Website](https://img.shields.io/badge/ayalna.cloud-live-1CFEBA?style=for-the-badge&labelColor=1c1a18)](https://ayalna.cloud)
[![Organization](https://img.shields.io/badge/PT.%20Ayalna%20Inovasi%20Group-holding-c28a94?style=for-the-badge&labelColor=1c1a18)](https://ayalna.id)
[![Location](https://img.shields.io/badge/Kendari-Sulawesi%20Tenggara-c9d6ea?style=for-the-badge&labelColor=1c1a18)](https://ayalna.cloud)
[![Uptime](https://img.shields.io/badge/SLA-99.9%25%2B-1CFEBA?style=for-the-badge&labelColor=1c1a18)](https://ayalna.cloud)

**Bahasa Indonesia** · [English](#english)

</div>

---

## Bahasa Indonesia

### Tentang

**Ayalna Cloud** (`ayalna.cloud`) adalah situs resmi pilar infrastruktur cloud **PT. Ayalna Inovasi Group** yang
berbasis di Kendari, Sulawesi Tenggara. Situs ini menopang beban produksi ekosistem Ayalna dan klien B2B — mulai
dari edge terkelola, komputasi, basis data, penyimpanan objek, hingga pencadangan terenkripsi — dan
mempresentasikannya secara **terbuka dan bisa diverifikasi sendiri** lewat telemetri langsung.

> **Catatan repositori:** ini adalah *showcase* publik tentang produk dan pengalaman web Ayalna Cloud.
> Repositori ini **tidak memuat source code** aplikasi. Semua informasi di sini adalah dokumentasi publik.

---

### ✨ Sorotan Pengalaman

| | Fitur | Deskripsi |
| --- | --- | --- |
| 📡 | **Status page live** | Telemetri langsung dari monitor internal, diperbarui otomatis tiap 20 detik dan berhenti saat tab tidak aktif. Pilih rentang **1 Hari**, **1 Minggu**, **1 Bulan**, atau **6 Bulan**. |
| 📊 | **Grafik latensi & ketersediaan** | Grafik interaktif lintas layanan, *uptime tick bar* yang bisa diarahkan kursor/t disentuh untuk detail per titik waktu, dan metrik ringkas: ketersediaan keseluruhan, rata-rata latensi, serta insiden aktif. |
| 🧾 | **Catatan insiden transparan** | Log insiden dan pemeliharaan terjadwal dengan status penyelidikan → teridentifikasi → pemantauan → selesai, ditulis dengan bahasa netral tanpa membocorkan detail internal. |
| 🛡️ | **Keamanan & SLA** | Empat pilar operasi — Perlindungan Edge & WAF, Isolasi Data & TLS 1.3, Pencadangan Otomatis & DR, Komitmen SLA — lengkap dengan diagram alur permintaan. |
| 🗂️ | **Katalog layanan** | Empat layanan terkelola dengan batas tanggung jawab yang jelas: VPS Terkelola, Hosting Aplikasi Terdedikasi, Database Terkelola & Pencadangan, Penerapan Enterprise Kustom. |
| 📰 | **Jurnal teknik dwibahasa** | Artikel editorial seputar Arsitektur, Keamanan, Optimasi, dan Catatan Rilis — tersedia dalam Bahasa Indonesia dan Inggris. |
| 💬 | **Konsultasi infrastruktur** | Formulir terpandu (kebutuhan, estimasi pengguna, pesan) dengan verifikasi manusia Cloudflare Turnstile; permintaan diteruskan langsung ke dashboard `ayalna.id` dan ditindaklanjuti dalam 1×24 jam kerja. |
| 🌐 | **Dwibahasa ID / EN** | Seluruh antarmuka, artikel, dan pesan status tersedia dalam dua bahasa — dapat diganti kapan saja tanpa memuat ulang halaman. |
| 🌗 | **Mode terang & gelap** | Tema mengikuti preferensi sistem dan tersimpan di perangkat; kontras, tipografi, dan warna grafik dikalibrasi untuk kedua mode. |
| ♿ | **Aksesibel & responsif** | Skip link, *landmark* semantik, `aria-live` untuk pembaruan status, fokus terlihat, dan tata letak penuh dari ponsel hingga layar lebar. |
| 🔒 | **Panel admin tersembunyi** | Panel operasional di-mount pada path khusus yang tidak ditautkan di navigasi publik; dikelola dengan sesi cookie `HttpOnly`, `SameSite=Strict`, dan rate limit ketat. |

---

### 🧭 Tur Halaman

Beranda Ayalna Cloud disusun seperti lembar teknis editorial — bernomor bagian, grid blueprint, dan aksen
mono — dengan alur baca yang runtut:

| Bagian | Isi |
| --- | --- |
| **§ 01 — Hero** | Judul utama, status pill agregat (mis. *Semua Sistem Beroperasi Normal — 99,99% (30 hari)*), dan **panel telemetri langsung** berisi daftar layanan terpantau, latensi, ketersediaan 30 hari, serta koordinat kantor Kendari `4.0531° S — 122.5607° E`. |
| **§ 02 — Telemetri Langsung** | Status infrastruktur *apa adanya*: pemilih rentang waktu, metrik kunci, layanan terpantau, grafik Recharts, uptime tick bar, dan catatan insiden. Indikator `● LANGSUNG` menandakan data yang sedang berjalan. |
| **§ 03 — Keamanan & SLA** | Empat pilar keamanan dan diagram arsitektur: Pengguna → Edge Cloudflare (WAF · DDoS) → Layanan terisolasi → Database terkelola → Pencadangan otomatis terenkripsi. |
| **§ 04 — Katalog Layanan** | Empat layanan inti dengan spesifikasi ringkas, diikuti **Direktori Ekosistem** (WArsip Digital, Ayalna Inovasi Group). |
| **§ 05 — Jurnal** | Cuplikan artikel terbaru dari ruang mesin, dengan tautan ke seluruh arsip. |
| **§ 06 — Konsultasi** | Kanal & informasi kontak, formulir permintaan konsultasi, dan imbauan verifikasi manusia. |

Halaman lain:

- **`/blog`** — arsip artikel dengan filter kategori *Semua · Arsitektur · Keamanan · Optimasi · Catatan Rilis*, estimasi waktu baca, dan pencarian artikel yang ramah pembaca.
- **`/blog/:slug`** — pembaca artikel editorial dengan tipografi panjang, dwibahasa ID/EN, dan tombol kembali ke arsip.
- **`/404`** — halaman tidak ditemukan yang tetap menawarkan jalan kembali ke beranda dan status layanan.

---

### 🖥️ Layanan yang Dipantau

Kelima layanan berikut tampil di papan status dan panel telemetri beranda:

| Layanan | Peran |
| --- | --- |
| **Komputasi Inti** *(Core Compute)* | Klaster komputasi terdedikasi berlatensi rendah untuk beban kerja produksi. |
| **Gerbang API** *(API Gateway)* | Routing, terminasi TLS, dan pembatasan laju trafik API dengan ketersediaan tinggi. |
| **Klaster Basis Data** *(Database Cluster)* | Replikasi sinkron, failover otomatis, dan pencadangan terjadwal terenkripsi. |
| **Penyimpanan Objek** *(Object Storage)* | Penyimpanan objek terdistribusi yang tahan kegagalan node dengan integritas terverifikasi. |
| **Aplikasi Ekosistem Terkelola** *(Hosted Ecosystem Apps)* | Aplikasi ekosistem Ayalna dengan pemantauan berkelanjutan dan pembaruan rutin. |

---

### 🛡️ Keamanan & Komitmen SLA

- **Perlindungan Edge & WAF** — WAF terkelola + aturan OWASP, mitigasi DDoS L3–L7, origin tersembunyi di balik edge.
- **Isolasi Data & TLS 1.3** — isolasi tenant per namespace, TLS 1.3 + HSTS aktif, hak istimewa minimal.
- **Pencadangan Otomatis & DR** — pencadangan terjadwal terenkripsi AES-256 dengan retensi berjenjang, uji pemulihan berkala, dan runbook DR.
- **Komitmen SLA** — target uptime 99,9%+ per layanan, notifikasi insiden waktu nyata, kredit layanan sesuai perjanjian.

**Postur *Zero-Leak*:** publik hanya membaca data agregat (status, uptime, latensi, artikel terpublikasi). Tidak ada
endpoint publik untuk data mentah probe, draf artikel, atau pesan konsultasi. Tidak ada secret di dalam source —
semua kredensial berada di berkas lingkungan yang terkunci di server.

---

### 🧱 Arsitektur Sistem

```mermaid
flowchart LR
    U(("👤 Pengunjung")) -->|HTTPS · TLS 1.3| EDGE["☁️ Cloudflare Edge<br/>WAF · DDoS · Turnstile"]
    EDGE --> NGX["Nginx<br/>TLS · Security Headers · Rate Limit"]
    NGX -->|Aset statis| SPA["SPA React<br/>Halaman publik & panel admin"]
    NGX -->|/api/v1| API["Fastify API<br/>REST · Zod · JWT + bcrypt"]
    API --> DB[("MySQL<br/>ayalna_cloud")]
    WORKER["Worker Monitoring<br/>probe kesehatan tiap 60 detik"] -->|snapshot & rollup| DB
    WORKER -.->|probe origin & node Indonesia| TARGETS["Layanan Target<br/>origin produksi"]
    API -->|forward konsultasi<br/>shared key server-to-server| LP["Dashboard ayalna.id<br/>contact_messages"]
```

- **Frontend** — SPA React 19 + TypeScript + Vite 6 + Tailwind CSS v4, grafik Recharts, router React Router 7.
- **Backend** — API Fastify 5 + TypeScript (ESM), validasi Zod, MySQL 8/9 via `mysql2`.
- **Worker monitoring** — probe kesehatan tiap target setiap 60 detik, agregasi per 15 menit → per jam → per hari, dengan pemisahan sumber latensi (origin untuk uptime, node Indonesia untuk angka latensi).
- **Edge** — Cloudflare (DNS proxy, WAF, Turnstile) → Nginx (TLS, HSTS, CSP, `limit_req`), API bind ke loopback.

---

### 🔗 Tautan

| | Tautan |
| --- | --- |
| 🌐 **Situs web** | <https://ayalna.cloud> |
| 🏢 **Holding** | <https://ayalna.id> |
| 📰 **Jurnal** | <https://ayalna.cloud/blog> |
| 📡 **Status layanan** | <https://ayalna.cloud/#status> |
| 💬 **Konsultasi** | <https://ayalna.cloud/#konsultasi> |

---

## English

### About

**Ayalna Cloud** (`ayalna.cloud`) is the official website of the cloud infrastructure pillar of
**PT. Ayalna Inovasi Group**, based in Kendari, Southeast Sulawesi, Indonesia. It presents live, verifiable
infrastructure telemetry, a bilingual engineering journal, managed service catalog, and an infrastructure
consultation flow — built for the Ayalna ecosystem and B2B clients.

> **Repository note:** this is a public showcase of the Ayalna Cloud product and web experience.
> This repository contains **no application source code** — only public documentation.

### What's Inside

- **Live status page** — auto-refreshes every 20 seconds (pauses on hidden tabs, revalidates on return/online),
  supports **1 day / 1 week / 1 month / 6 months** ranges, with per-service uptime, latency, incident log, interactive
  telemetry chart, and a hoverable uptime tick bar.
- **Transparent incident log** — investigating → identified → monitoring → resolved, plus scheduled maintenance,
  written in neutral language without exposing internal infrastructure details.
- **Security & SLA** — four operational pillars: Edge & WAF protection, tenant data isolation with TLS 1.3,
  automated encrypted backups with disaster recovery, and a written SLA commitment (99.9%+ target per service).
- **Service catalog** — Managed VPS, Dedicated Application Hosting, Managed Database & Backup, and Custom
  Enterprise Deployment, plus an ecosystem directory.
- **Editorial journal** — bilingual articles across Architecture, Security, Optimization, and Release Notes,
  with category filters and reading-time estimates.
- **Infrastructure consultation** — guided form protected by Cloudflare Turnstile, forwarded server-to-server to
  the `ayalna.id` dashboard and answered within 1×24 business hours.
- **Bilingual ID / EN, light & dark themes, keyboard-accessible and responsive** across mobile and desktop.
- **Hidden admin portal** — mounted on a private path that is never linked from public navigation, protected by
  `HttpOnly` / `SameSite=Strict` session cookies, bcrypt, and layered rate limiting.
- **Zero-Leak posture** — the public only ever reads aggregates; no raw probe data, drafts, or inquiries are
  exposed; no secrets live in source.

### System at a Glance

`Cloudflare Edge (WAF · DDoS · Turnstile)` → `Nginx (TLS · CSP · rate limits)` → `React 19 SPA` and
`Fastify 5 API (Zod, JWT)` → `MySQL 8/9`. A monitoring worker probes targets every 60 seconds, rolls snapshots
up per 15 minutes → hourly → daily, and feeds the live telemetry shown on the site.

### Links

- **Website:** <https://ayalna.cloud>
- **Parent company:** <https://ayalna.id>
- **Journal:** <https://ayalna.cloud/blog>
- **System status:** <https://ayalna.cloud/#status>

---

<div align="center">

<sub>
© 2027 PT. Ayalna Inovasi Group · <a href="https://ayalna.id">ayalna.id</a> · Kendari, Sulawesi Tenggara, Indonesia<br/>
Repositori ini adalah showcase publik tentang situs <a href="https://ayalna.cloud">ayalna.cloud</a> dan tidak memuat source code aplikasi.
</sub>

</div>
