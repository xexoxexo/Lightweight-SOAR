# 🛡️ AI-Powered Automated Website Security Auditor & WhatsApp Alerting (Lightweight SOAR)

<p align="left">
  <img src="https://img.shields.io/badge/Domain-Audit-1E293B?style=flat-square&logo=googlechrome&logoColor=38BDF8" alt="Domain Audit" />
  <img src="https://img.shields.io/badge/SOAR-n8n-1E293B?style=flat-square&logo=n8n&logoColor=FF6D5A" alt="Workflow" />
  <img src="https://img.shields.io/badge/Triage-AI-1E293B?style=flat-square&logo=googlegemini&logoColor=A855F7" alt="AI Analysis" />
  <img src="https://img.shields.io/badge/Alerts-WhatsApp-1E293B?style=flat-square&logo=whatsapp&logoColor=25D366" alt="Alerts" />
  <img src="https://img.shields.io/badge/Runtime-Docker-1E293B?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/License-Apache%202.0-1E293B?style=flat-square&logo=apache&logoColor=F97316" alt="License" />
</p>

Proyek otomatisasi keamanan siber (**Blue Team / SOC Operations**) berbasis **n8n** yang berfungsi untuk memantau konfigurasi keamanan tingkat permukaan (*External Attack Surface*) pada aset web secara berkala. Sistem ini menganalisis hasil temuan menggunakan **AI (Google Gemini)** untuk memberikan rekomendasi kode perbaikan (*remediation*), lalu mengirimkan laporan terstruktur langsung ke **WhatsApp pribadi**.

---

## ✨ Fitur Utama

* **Audit Multi-Jalur Paralel:** Menjalankan pengecekan konfigurasi secara bersamaan untuk setiap target website:
  1. **HTTP Security Headers Audit:** Memeriksa keberadaan *header* standar OWASP (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`).
  2. **Exposed Sensitive Files Monitor:** Memastikan file sensitif seperti `/.env` terblokir dari akses publik (status bukan `200 OK`).
  3. **Connection & SSL Health Check:** Memantau ketersediaan layanan HTTPS dan validitas sertifikat SSL.
* **AI Security Advisor (LLM):** Menggunakan **Google Gemini** untuk menganalisis dampak risiko dari celah yang ditemukan dan menghasilkan potongan kode konfigurasi perbaikan (Nginx/Apache).
* **Laporan Per Website via WhatsApp:** Mengirimkan ringkasan status (`AMAN`, `RENTAN`, atau `BOCOR`) beserta saran perbaikan kode langsung ke nomor WhatsApp admin menggunakan gateway lokal (**WAHA**).
* **100% Self-Hosted & Gratis:** Dijalankan menggunakan Docker tanpa biaya lisensi bulanan.

---

## 🏗️ Arsitektur Sistem

```text
[Schedule Trigger] 
       │
       ▼
[Daftar Target Web] ──► [Loop Per Website]
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼
 [Cek HTTP Headers]     [Cek File .env]     [Cek Koneksi & SSL]
         │                     │                     │
         ▼                     ▼                     ▼
 [Analisis Header]      [Analisis File]       [Analisis SSL]
         └─────────────────────┼─────────────────────┘
                               ▼
                      [Gabungkan Audit (Merge)]
                               │
                               ▼
                 [AI Security Advisor (Gemini)]
                               │
                               ▼
                    [Susun Laporan Final]
                               │
                               ▼
                 [Kirim ke WhatsApp (WAHA API)]
```

---

## 🛠️ Prasyarat (Prerequisites)

Sebelum menjalankan proyek ini, pastikan Anda telah menyiapkan:
1. **Docker & Docker Compose** terinstal di sistem Anda (Windows, macOS, atau Linux).
2. **Google Gemini API Key** (bisa didapatkan secara gratis melalui [Google AI Studio](https://google.com)).
3. **Nomor WhatsApp Sekunder** (disarankan menggunakan nomor khusus bot untuk memindai QR Code gateway).

---

## 🚀 Panduan Instalasi & Konfigurasi

### 1. Kloning atau Siapkan Direktori Proyek
Buat folder proyek dan simpan file `docker-compose.yml` serta `workflow.json` di dalamnya:

```bash
mkdir ai-security-audit
cd ai-security-audit
```

### 2. Jalankan Container Docker (n8n & WAHA)
Buat file `docker-compose.yml` dengan konfigurasi berikut:

```yaml
version: '3.8'
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - WEBHOOK_URL=http://localhost:5678/
    volumes:
      - ./n8n_data:/home/node/.n8n

  waha:
    image: devlikeapro/waha
    restart: always
    ports:
      - "3000:3000"
```

Jalankan kedua layanan di latar belakang:
```bash
docker compose up -d
```

### 3. Hubungkan Gateway WhatsApp (WAHA)
1. Buka dashboard WAHA di browser: `http://localhost:3000/dashboard`
2. Mulai sesi `default` hingga muncul **QR Code**.
3. Buka aplikasi WhatsApp di ponsel bot Anda → **Perangkat Tertaut (Linked Devices)** → pindai QR Code tersebut hingga status berubah menjadi `WORKING`.

### 4. Impor Workflow ke n8n
1. Buka antarmuka n8n di browser: `http://localhost:5678` dan buat akun lokal.
2. Buat *workflow* baru (**Create Workflow**).
3. Impor file `workflow.json` (atau tempelkan kode JSON workflow langsung ke kanvas n8n).

### 5. Sesuaikan Kredensial & Target
Lakukan penyesuaian pada 3 *node* berikut di dalam n8n:
* **Node `Daftar Website Target`:** Masukkan daftar URL website milik Anda yang akan dipantau.
* **Node `Google Gemini`:** Masukkan **API Key** Google AI Studio pada bagian *Credentials*.
* **Node `Kirim ke WhatsApp`:** Ubah `6281234567890@c.us` dengan nomor WhatsApp pribadi penerima laporan (format internasional tanpa `+`).

### 6. Uji Coba & Aktivasi
1. Klik **Test Workflow** untuk memastikan seluruh jalur audit berjalan dan pesan masuk ke WhatsApp Anda.
2. Aktifkan sakelar **Active** di pojok kanan atas n8n agar audit berjalan otomatis setiap hari pukul `08:00`.

---

## 📱 Contoh Output Laporan WhatsApp

```text
🛡️ *LAPORAN AUDIT KEAMANAN WEB*
Target: https://domainanda.com
Waktu: 3/12/2026, 08.00.15

*1. AUDIT SECURITY HEADERS*
Status: ⚠️ RENTAN
Detail:
- HSTS tidak aktif
- X-Frame-Options tidak aktif

*2. AUDIT FILE SENSITIF (.env)*
Status: ✅ AMAN (Terblokir)
Detail: File sensitif terlindungi.

*3. AUDIT KONEKSI & SSL*
Status: ✅ AMAN (HTTPS Aktif)
Detail: HTTP Status: 200

────────────────────
🤖 *SARAN PERBAIKAN KODE (AI):*
*Dampak Risiko:* Tanpa X-Frame-Options, situs rentan terhadap serangan Clickjacking melalui iframe. Tanpa HSTS, koneksi pengguna berisiko diturunkan ke HTTP tidak terenkripsi.

*Perbaikan Nginx:*
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options "SAMEORIGIN" always;
```

---

## ⚠️ Disclaimer (Penafian Penggunaan)

Alat ini dirancang khusus untuk tujuan **pertahanan siber (Blue Team)**, pemantauan mandiri, dan audit kepatuhan pada infrastruktur atau website yang Anda miliki maupun kelola secara sah. Jangan gunakan sistem ini untuk memindai aset pihak ketiga tanpa izin tertulis.
