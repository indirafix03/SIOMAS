# PRODUCT REQUIREMENT DOCUMENT (PRD) SIOMAS
## Sistem Informasi Operasional Management UKM (Fase 1 & Fase 2 Final)
**Spesifikasi Integrasi Frontend & Backend**

---

## 1. GAMBARAN UMUM & VISI PRODUK
* **Nama Produk:** SIOMAS (Sistem Informasi Operasional Management UKM)
* **Tujuan Sistem:** Memusatkan operasional harian Unit Kegiatan Mahasiswa (UKM) di lingkungan kampus Universitas Hasanuddin, meliputi pengelolaan keanggotaan, penjadwalan agenda, pengumuman terpusat, pengarsipan dokumen Sipakamase, dan kolaborasi antar-UKM.
* **Target Perangkat & Responsive Breakpoints:**
  * Application Shell: Web Responsive Application (PWA-Ready).
  * Breakpoint Minimal:
    * Mobile: `360px` (Single-column layout, drawer navigation).
    * Tablet: `768px` (Fluid 1-2 column layout).
    * Desktop: `1024px+` (Multi-column dashboard, permanent collapsible sidebar).
* **Ruang Lingkup Produk:**
  * **In-Scope:** Manajemen Anggota & Jobdesk Roadmap, Kalender Agenda WITA, Dashboard Pengumuman Terpusat, Vault LPJ & Surat, Bundel Konversi Sipakamase (.ZIP), Hub Inter-UKM, Notifikasi Email Terjadwal (Cron Job + SMTP Queue).
  * **Out-of-Scope:** Transaksi Keuangan / Payment Gateway, Aplikasi Native Mobile (Play Store/App Store), Private Chat antar-individu.
* **Design System & Visual Tokens:**
  * **Primary Navy:** `#1E293B` (Header, Active Sidebar, Primary Text)
  * **Accent Indigo:** `#4F46E5` (Primary Action Buttons, Active Tabs, Highlights)
  * **Success Emerald:** `#10B981` (Status Approved, Active Badges, Completed Tasks)
  * **Warning Amber:** `#F59E0B` (Pending Status, Revision Badges, Warnings)
  * **Danger Red:** `#EF4444` (Error States, 401 Unauthorized, Delete Confirmation)
  * **Neutral Slate:** `#F8FAFC` (App Background, Card Backdrops, Table Zebra Stripes)
  * **Typography Scale:** Inter / Plus Jakarta Sans (Scale: H1 24px/Bold, H2 20px/SemiBold, H3 16px/Medium, Body 14px/Regular, Caption 12px/Regular).

---

## 2. ARSITEKTUR SISTEM & STACK TEKNOLOGI FULL-STACK
Aplikasi dibangun menggunakan **Arsitektur 3-Tier Decoupled (RESTful Client-Server)**:

```
[Presentation Layer]          [Application/Business Layer]            [Data/Infrastructure Layer]
 React.js 18 + Vite     <-->   Node.js + Express.js REST API     <--> Neon Cloud PostgreSQL (Sequelize + pg Pool)
 (Responsive SPA UI)           JWT Authentication & Bcrypt RBAC       Shared Cloud DB + Local/Cloud File Storage
                               node-cron Scheduler + Nodemailer       Archiver (.ZIP Bundle) + SMTP Webhook
```

1. **Presentation Layer (Frontend):**
   * Framework: React.js 18 + Vite (Component-based architecture, Responsive Desktop/Tablet/Mobile & PWA-Ready).
   * Styling: Custom CSS Modules & variabel Design System SIOMAS.
   * State Management: Client-side state untuk JWT Token (`siomas_token`), Role-Based Portal (`Anggota`, `Pengurus Divisi`, `Ketua UKM`), dan UI feedback real-time.
2. **Business/Application Layer (Backend):**
   * Runtime & Framework: **Node.js + Express.js REST API** ([Backend-Express/server.js](file:///d:/Indi/Semester%205/PPL/siomas/siomas/Backend-Express/server.js)) yang melayani seluruh Use Case (`UC-01` s/d `UC-12`) secara modular melalui 8 file rute di `Backend-Express/routes/`.
   * ORM & Database Abstraction: **Sequelize ORM + `pg` Connection Pool** yang terhubung langsung ke **Neon Cloud Serverless PostgreSQL (`siomas_db`)**.
   * Otentikasi: Stateless JWT (`jsonwebtoken`) dengan masa berlaku 24 jam (`NFR-SEC-03`).
   * Enkripsi Kata Sandi: Hashing satu arah menggunakan `bcryptjs` (`NFR-SEC-02`).
   * Asynchronous Reminder Scheduler (`UC-12`): **`node-cron` Hourly Scheduler** (`processScheduledEmailReminders`) untuk eksekusi pengiriman email bertahap **Attempt-1 (Saat Publikasi)**, **Attempt-2 (24 Jam)**, dan **Attempt-3 (48 Jam)** serta endpoint webhook callback (`POST /api/v1/notifications/email/webhook`).
   * Mailer: **Nodemailer** terintegrasi dengan SMTP Relay.
   * Kompresi Bundel Arsip (`UC-10`): Modul **Archiver** (`archiver('zip')`) untuk streaming unduhan bundel dokumen `.ZIP` (`GET /api/v1/documents/bundle`).
3. **Data/Infrastructure Layer:**
   * Basis Data Relasional Cloud: **Neon Cloud PostgreSQL RDBMS (`siomas_db`)** dengan 10 tabel relasional dan View `system_audit_logs`, memungkinkan seluruh anggota tim mengakses basis data yang sama secara *real-time* tanpa kendala perbedaan data lokal.
   * Storage File: **Server File Storage (`Backend-Express/uploads/` + `multer`)** untuk penyimpanan fisik dokumen PDF/DOCX/ZIP dan poster kegiatan (Batas maks 10 MB per request, mendukung `NFR-PERF-02`).

### 2.1 Catatan Penyesuaian Arsitektur Implementasi (Deviasi Sadar Terhadap Draf Awal SRS)
Sebagai bagian dari rekayasa perangkat lunak yang pragmatis pada lingkungan pengembangan dan pengujian lokal, tim pengembang menetapkan penyesuaian arsitektur (*conscious architectural deviation*) berikut tanpa mengurangi satupun kebutuhan fungsional (UC-01 s/d UC-12):

| Komponen Arsitektur | Rancangan Konseptual Awal (SRS) | Implementasi Aktual (SIOMAS Codebase) | Alasan Teknis & Kesetaraan Fungsional |
| :--- | :--- | :--- | :--- |
| **Backend Framework & ORM** | Node.js / Express + Prisma / MySQL | **Node.js + Express.js + Sequelize & `pg` Pool (Neon PostgreSQL)** | Modularitas 8 file routes (`routes/*.js`), integrasi Swagger UI otomatis (`/apidocs`), dan koneksi Neon Serverless PostgreSQL. |
| **Antrean & Cron Email (UC-12)** | BullMQ + Redis + `node-cron` | **`node-cron` (Setiap 1 Jam) + Nodemailer SMTP + Endpoint Trigger/Webhook** | Menghilangkan ketergantungan instalasi server Redis eksternal di mesin penguji, namun tetap menjalankan logika Attempt-1, Attempt-2 (24 jam), Attempt-3 (48 jam), Auto-Stop saat `is_read = 1`, serta Webhook SMTP. |
| **Penyimpanan Berkas & ZIP (UC-10)** | Cloud Storage (AWS S3 / GCS) | **Local Disk Storage (`Backend-Express/uploads/`) + `multer` + `archiver` (`.ZIP`)** | Dapat diuji secara mandiri (*self-contained*) tanpa akun berbayar AWS/GCP, mendukung unggah fisik maks. 10 MB dan streaming unduh bundel `.ZIP` secara langsung. |
| **Tabel Audit Log (UC-12)** | `system_audit_logs` (JSON Before/After) | **Tabel `audit_logs` (`detail_perubahan` `JSONB`) + SQL View `system_audit_logs`** | Menyimpan struktur JSONB `{"summary": "...", "before": {...}, "after": {...}}` pada kolom `detail_perubahan` serta menyediakan View `system_audit_logs`. |

---

## 3. MATRIKS HAK AKSES PERAN (RBAC - ROLE-BASED ACCESS CONTROL)

| Fitur / Modul | Anggota Baru / Pendaftar | Anggota Aktif | Pengurus Divisi / Koordinator | Admin / Pengurus Inti |
| :--- | :---: | :---: | :---: | :---: |
| **Registrasi & Login** | ✅ | ✅ | ✅ | ✅ |
| **Lihat Dashboard & Pengumuman** | ❌ (Menunggu Verifikasi) | ✅ | ✅ | ✅ |
| **Profil Saya & Jobdesk Roadmap** | ❌ | ✅ | ✅ | ✅ |
| **Kalender Agenda WITA** | ❌ | Read-Only | Read & Create/Edit | Full Access |
| **Unggah Draf LPJ Kegiatan** | ❌ | ❌ | ✅ (Maks 10MB) | ✅ |
| **Validasi & Approval LPJ** | ❌ | ❌ | ❌ | ✅ (Setujui / Revisi) |
| **Repository Vault & Categorization** | ❌ | Read / Download | Read & Upload | Full Control (Label & Soft Delete) |
| **Unduh Bundel Sipakamase (.ZIP)** | ❌ | ❌ | ❌ | ✅ |
| **Publikasi Hub Inter-UKM** | ❌ | Read | Ajukan Publikasi | Approval & Broadcast (BR-02) |
| **Manajemen RBAC & Verifikasi Akun** | ❌ | ❌ | ❌ | ✅ |
| **Konsol Log Email & Audit Log** | ❌ | ❌ | ❌ | ✅ |

---

## 4. SPESIFIKASI BASIS DATA (DDL SCHEMA & DATA DICTIONARY)

### 4.1 Data Definition Language (DDL Neon PostgreSQL)

```sql
-- Tipe ENUM PostgreSQL
CREATE TYPE enum_user_role AS ENUM ('Ketua', 'Admin', 'Pengurus', 'Anggota');
CREATE TYPE enum_member_status AS ENUM ('Aktif', 'Alumni', 'Menunggu Verifikasi');
CREATE TYPE enum_document_category AS ENUM ('LPJ', 'Proposal', 'Sipakamase', 'Surat');
CREATE TYPE enum_document_status AS ENUM ('Draft', 'Approved', 'Revisi');
CREATE TYPE enum_email_status AS ENUM ('Terkirim', 'Gagal');

-- 1. Tabel users
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role enum_user_role NOT NULL,
  job_desc VARCHAR(255),
  status_keanggotaan enum_member_status NOT NULL DEFAULT 'Menunggu Verifikasi',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  updated_by INTEGER REFERENCES users(id) ON DELETE SET NULL
);

-- 2. Tabel permissions
CREATE TABLE permissions (
  id SERIAL PRIMARY KEY,
  nama_akses VARCHAR(100) NOT NULL UNIQUE,
  deskripsi VARCHAR(255)
);

-- 3. Tabel role_permissions
CREATE TABLE role_permissions (
  id SERIAL PRIMARY KEY,
  role_name enum_user_role NOT NULL,
  permission_id INTEGER NOT NULL REFERENCES permissions(id) ON DELETE CASCADE
);

-- 4. Tabel schedules
CREATE TABLE schedules (
  id SERIAL PRIMARY KEY,
  judul_kegiatan VARCHAR(255) NOT NULL,
  kategori VARCHAR(100),
  waktu TIMESTAMP NOT NULL,
  lokasi VARCHAR(255),
  keterangan TEXT,
  divisi_id INTEGER REFERENCES users(id) ON DELETE SET NULL,
  updated_by INTEGER REFERENCES users(id) ON DELETE SET NULL
);

-- 5. Tabel documents
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  nama_berkas VARCHAR(255) NOT NULL,
  kategori enum_document_category NOT NULL,
  path_file VARCHAR(255) NOT NULL,
  status enum_document_status DEFAULT 'Draft',
  is_deleted SMALLINT DEFAULT 0,
  uploaded_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  approved_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  updated_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 6. Tabel announcements
CREATE TABLE announcements (
  id SERIAL PRIMARY KEY,
  judul VARCHAR(255) NOT NULL,
  isi TEXT NOT NULL,
  is_important SMALLINT DEFAULT 0,
  created_by INTEGER REFERENCES users(id) ON DELETE CASCADE,
  updated_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 7. Tabel announcement_reads
CREATE TABLE announcement_reads (
  id SERIAL PRIMARY KEY,
  announcement_id INTEGER REFERENCES announcements(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  is_read SMALLINT DEFAULT 0,
  read_at TIMESTAMP
);

-- 8. Tabel email_logs
CREATE TABLE email_logs (
  id SERIAL PRIMARY KEY,
  announcement_id INTEGER REFERENCES announcements(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  attempt_number INTEGER NOT NULL CHECK (attempt_number BETWEEN 1 AND 3),
  sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  status_pengiriman enum_email_status NOT NULL
);

-- 9. Tabel interukm_posts
CREATE TABLE interukm_posts (
  id SERIAL PRIMARY KEY,
  ukm_pengirim VARCHAR(255) NOT NULL,
  judul VARCHAR(255) NOT NULL,
  isi_pengumuman TEXT NOT NULL,
  status_persetujuan VARCHAR(255) DEFAULT 'Pending',
  date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  approved_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  updated_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 10. Tabel audit_logs & View system_audit_logs
CREATE TABLE audit_logs (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE SET NULL,
  aksi VARCHAR(100) NOT NULL,
  nama_tabel VARCHAR(100) NOT NULL,
  record_id INTEGER,
  detail_perubahan JSONB,
  ip_address VARCHAR(45),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE OR REPLACE VIEW system_audit_logs AS
SELECT
  id,
  user_id,
  aksi AS action_type,
  nama_tabel AS target_table,
  record_id,
  detail_perubahan AS change_detail_json,
  ip_address,
  created_at
FROM audit_logs;
```

---

## 5. ATURAN BISNIS (BUSINESS RULES) & LOGIKA PEMROSESAN BACKEND

1. **BR-01 (Kelengkapan Dokumen Kegiatan):** Dokumen administrasi kegiatan yang diunggah harus mencakup Proposal, LPJ, dan Bukti Dokumentasi untuk validasi kelengkapan bundel Sipakamase.
2. **BR-02 (Persetujuan Publikasi Inter-UKM):** Publikasi yang diajukan oleh Anggota/Pengurus ke Hub Inter-UKM (`POST /api/v1/interukm/posts`) disimpan dengan `status_persetujuan = 'Pending'` dan belum tampil di feed publik hingga disetujui oleh Ketua UKM melalui `PATCH /api/v1/interukm/posts/:id/approve` (status berubah menjadi `'Disetujui'`). Jika dibuat langsung oleh Ketua UKM, status otomatis `'Disetujui'`.
3. **BR-03 (Ketentuan Anti-Spam Email Fatigue):** Notifikasi email hanya dikirim untuk pengumuman yang ditandai "Penting" (`is_important = 1`). Pengumuman biasa cukup ditampilkan pada dashboard anggota.
4. **Mekanisme Cron Job Email Terjadwal (`UC-12`):**
   * **Attempt 1:** Saat pengumuman penting dipublikasikan, email pertama langsung dikirim via Nodemailer SMTP.
   * **Inisialisasi Scheduler:** Cron job (`node-cron`) berjalan otomatis setiap 1 jam mengecek tabel `announcement_reads` untuk record dengan `is_read = 0`.
   * **Attempt 2:** Jika belum dibaca setelah 24 jam sejak pengumuman dibuat dan `attempt_number = 1`, backend mengirim email pengingat ke-2 dan mencatat log di `email_logs`.
   * **Attempt 3 (Maksimal):** Jika belum dibaca setelah 48 jam dan `attempt_number = 2`, backend mengirim email pengingat ke-3 (batas akhir) dan mencatat log.
   * **Penghentian Otomatis:** Begitu anggota membuka halaman detail pengumuman di UI, frontend memanggil `POST /api/v1/announcements/:id/mark-read`. Backend memperbarui `announcement_reads.is_read = 1` dan mengisi `read_at`. Cron job otomatis mengabaikan pengguna ini pada iterasi berikutnya.
5. **Validasi Batas Unggah File (`NFR-PERF-02`):** Frontend dan Backend memvalidasi ukuran berkas LPJ/dokumen. Jika ukuran file > 10 MB, backend mengembalikan status `400 Bad Request` dengan pesan error `"Ukuran File Melebihi Batas 10 MB"`.
6. **Mekanisme Soft-Delete Dokumen:** Penghapusan dokumen di Vault Repositori tidak menghapus berkas fisik/row database secara permanen, melainkan mengeksekusi `UPDATE documents SET Is_Deleted = True WHERE ID = ?`. Berkas disembunyikan dari UI normal namun tetap tersimpan untuk kebutuhan audit dan pemulihan.

---

## 6. INVENTARISASI 22 FRAME & MODAL UI FRONTEND + INTEGRASI REST API

### 1. Authentication & System States

#### **FRAME-01: SIOMAS DAFTAR page design**
* **Role:** Anggota Baru / Pendaftar
* **Elemen Trigger UI:**
  * Tombol `'Kirim Pendaftaran'`
  * Tautan `'Sudah Punya Akun? Login'`
* **Integrasi API Backend:**
  * Method & Endpoint: `POST /api/v1/auth/register`
  * Payload Request: `{ nama, email, password, divisi }`
  * Logika Server: Validasi format email/NIM, hash password via Bcrypt (cost >= 10), simpan user dengan `Status_Keanggotaan = 'Menunggu Verifikasi'`.
  * Response Code: `201 Created`
  * State Transition UI: Redirection ke `FRAME-21` (Halaman Status Menunggu Verifikasi).

#### **FRAME-02: SIOMAS Halaman Login**
* **Role:** All Roles
* **Elemen Trigger UI:**
  * Tombol `'Masuk / Login'`
* **Integrasi API Backend:**
  * Method & Endpoint: `POST /api/v1/auth/login`
  * Payload Request: `{ email, password }`
  * Logika Server: Cari user berdasarkan email, verifikasi hash password via Bcrypt. Jika valid, terbitkan JWT (expiry 24 jam) berisi payload `{ userId, role, status }`.
  * Response Code: `200 OK` (Valid) / `401 Unauthorized` (Kredensial Salah).
  * State Transition UI:
    * Jika `200 OK`: Simpan JWT ke LocalStorage/Cookie, redirect ke `FRAME-03` (Beranda Dashboard).
    * Jika `401`: Redirect ke `FRAME-22` (Halaman Error 401 Unauthorized).

#### **FRAME-21: Halaman Status: Menunggu Verifikasi Admin**
* **Role:** Anggota Baru
* **Elemen Trigger UI:**
  * Tombol `'Kembali ke Login'`
* **Integrasi API Backend:** N/A (Client-side routing ke `FRAME-02`).

#### **FRAME-22: Halaman Error: 401 Unauthorized / Token Expired**
* **Role:** All Roles
* **Elemen Trigger UI:**
  * Tombol `'Login Ulang'`
* **Integrasi API Backend:** Client-side reset token (`localStorage.removeItem('siomas_jwt')`), dilanjutkan routing ke `FRAME-02`.

---

### 2. Core Dashboard & Member Views

#### **FRAME-03: Beranda Dashboard SIOMAS Desktop**
* **Role:** Anggota, Pengurus Divisi, Admin
* **Elemen Trigger UI:**
  * Kartu Pengumuman / `'Lihat Selengkapnya'`
  * Tombol `'+ Buat Pengumuman'` (Hanya Pengurus & Admin)
  * Sidebar Link `'Kalender Agenda'`
  * Sidebar Link `'Vault LPJ & Dokumen'`
  * Sidebar Link `'Hub Inter-UKM'`
  * Header Icon `'Profil Saya'`
* **Integrasi API Backend:**
  * Endpoint Kartu Click: `POST /api/v1/announcements/:id/mark-read` (Header: `Bearer <JWT>`)
  * Logika Server: Update `Announcement_Reads.Is_Read = True` dan `Read_At = NOW()`.
  * Response Code: `200 OK`
  * State Transition UI: Buka `FRAME-05` (Detail Pengumuman) & bersihkan indikator unread badge.
  * Router Navigasi: Navigasi ke `FRAME-07` (Kalender), `FRAME-11` (Repository), `FRAME-15` (Hub Inter-UKM), atau `FRAME-06` (Profil).

#### **FRAME-04: Modal Pengumuman Baru: Checkbox Penting & Trigger Email**
* **Role:** Pengurus Divisi, Admin
* **Elemen Trigger UI:**
  * Tombol `'Publikasikan'` (Is_Important checked/unchecked)
  * Tombol `'Batal / Batal Simpan'`
* **Integrasi API Backend:**
  * Method & Endpoint: `POST /api/v1/announcements/manage`
  * Payload Request: `{ judul, isi, is_important }`
  * Logika Server: Insert data ke `announcements`. Jika `is_important` bernilai true, kirim email Attempt-1 via Nodemailer SMTP & catat log di `email_logs`.
  * Response Code: `201 Created`
  * State Transition UI: Tutup modal & tampilkan success toast.

#### **FRAME-05: Halaman Detail Pengumuman & Indikator Status Baca**
* **Role:** Anggota, Pengurus Divisi, Admin
* **Elemen Trigger UI:**
  * Tombol `'Kembali ke Beranda'`
* **Integrasi API Backend:** Data diambil dari `GET /api/announcements/:id`. Panel status menunjukkan konfirmasi pengingat email telah dihentikan.

#### **FRAME-06: Halaman Profil & Akses Jobdesk**
* **Role:** All Active Roles
* **Elemen Trigger UI:**
  * Tombol `'Simpan Perubahan Kontak'`
* **Integrasi API Backend:**
  * Method & Endpoint: `PUT /api/profile`
  * Payload Request: `{ no_whatsapp, instagram, domisili }`
  * Response Code: `200 OK` (Toast: "Profil Berhasil Diperbarui").

---

### 3. Calendar & LPJ Management

#### **FRAME-07: Responsive Calendar Management Page**
* **Role:** Anggota, Pengurus Divisi, Admin
* **Elemen Trigger UI:**
  * Tombol `'+ Tambah Agenda Baru'` (Pengurus Divisi)
  * Event Card Click
* **Integrasi API Backend:**
  * Data Fetch: `GET /api/schedules`
  * Action: Buka Form Kelola Jadwal atau Pop-up Modal Detail Event.

#### **FRAME-08: Modul Koordinator: Unggah Draf LPJ & Dokumentasi**
* **Role:** Pengurus Divisi / Koordinator
* **Elemen Trigger UI:**
  * Tombol `'Unggah LPJ'` (Pengujian Ukuran File)
* **Integrasi API Backend:**
  * Method & Endpoint: `POST /api/v1/lpj/upload` (Multipart form-data)
  * Validation Logic:
    * Jika Ukuran File <= 10MB (PDF): Simpan fisik ke `Backend-Express/uploads/`, insert row ke `documents` dengan `status = 'Draft'`, return `201 Created`.
    * Jika Ukuran File > 10MB: Tolak request, return `400 Bad Request` dengan toast error.

#### **FRAME-09: Konsol Admin: Validasi & Approval LPJ Divisi**
* **Role:** Admin / Pengurus Inti
* **Elemen Trigger UI:**
  * Tombol `'Setujui LPJ'`
  * Tombol `'Minta Revisi'`
* **Integrasi API Backend:**
  * Method & Endpoint Setujui: `PATCH /api/v1/lpj-validation/:id/validate`
  * Payload Request: `{ status: 'Approved' }`
  * Logika Server: Update `Documents.Status = 'Approved'` & pindahkan berkas ke Repository Vault. Return `200 OK`.
  * Tombol Revisi: Buka `FRAME-10` (Modal Catatan Revisi).

#### **FRAME-10: Modal Catatan Revisi LPJ Divisi**
* **Role:** Admin
* **Elemen Trigger UI:**
  * Tombol `'Kirim Catatan Revisi'`
* **Integrasi API Backend:**
  * Method & Endpoint: `PATCH /api/v1/lpj-validation/:id/validate`
  * Payload Request: `{ status: 'Revisi', catatan_revisi }`
  * Response Code: `200 OK` (Kirim notifikasi revisi ke Koordinator).

---

### 4. Document Repository & Vault

#### **FRAME-11: Responsive Document Repository Page**
* **Role:** Anggota, Pengurus Divisi, Admin
* **Elemen Trigger UI:**
  * Tombol `'Atur Label / Kategorisasi'`
  * Tombol `'Unduh Bundel Sipakamase'`
  * Trash Icon `'Hapus Berkas'` (Admin Only)
* **Integrasi API Backend:**
  * Data Fetch: `GET /api/documents?is_deleted=false`
  * Action Buttons: Buka Modal `FRAME-12`, `FRAME-13`, atau `FRAME-14`.

#### **FRAME-12: Modal Categorization & Labeling Sipakamase**
* **Role:** Admin
* **Elemen Trigger UI:**
  * Tombol `'Simpan Label'`
* **Integrasi API Backend:**
  * Method & Endpoint: `PUT /api/documents/:id/kategori`
  * Payload Request: `{ kategori: 'Proposal' | 'Surat' | 'LPJ' | 'Sipakamase' }`
  * Response Code: `200 OK`.

#### **FRAME-13: Modal Unduh Bundel Dokumen (.ZIP) Sipakamase**
* **Role:** Admin / Pengurus / Anggota
* **Elemen Trigger UI:**
  * Tombol `'Unduh Bundel .ZIP'`
* **Integrasi API Backend:**
  * Method & Endpoint: `GET /api/v1/documents/bundle?kategori=Sipakamase` (Alias: `GET /api/documents/bundle`)
  * Logika Server: Query file aktif (`is_deleted = 0`) sesuai filter kategori, ambil file fisik dari `Backend-Express/uploads/`, lakukan streaming compression `.zip` menggunakan `archiver` beserta `MANIFEST_ARSIP_SIOMAS.txt`, catat ke `audit_logs`, dan salurkan binary file download ke browser.
  * Response Code: `200 OK` (`Content-Type: application/zip`).

#### **FRAME-14: Modal Konfirmasi Soft-Delete Berkas Repositori**
* **Role:** Admin
* **Elemen Trigger UI:**
  * Tombol `'Ya, Arsipkan/Hapus'`
  * Tombol `'Batal'`
* **Integrasi API Backend:**
  * Method & Endpoint: `DELETE /api/documents/:id`
  * Logika Server: Execute SQL `UPDATE documents SET Is_Deleted = True WHERE ID = ?`.
  * Response Code: `200 OK` (Toast: "Berkas Berhasil Diarsipkan").

---

### 5. Inter-UKM Hub & Administrative Consoles

#### **FRAME-15: Hub Inter-UKM & Kolaborasi Antar-Lembaga SIOMAS Desktop**
* **Role:** All Active Roles
* **Elemen Trigger UI:**
  * Tombol `'Publikasikan ke Hub Inter-UKM'`
  * Post Card `'Lihat Detail'`
* **Integrasi API Backend:**
  * Click Detail: `GET /api/v1/interukm/:id`
  * Click Publikasikan: Buka `FRAME-16` (Modal Approval Ketua UKM).

#### **FRAME-16: Modal Approval Ketua UKM: Verifikasi Publikasi Inter-UKM**
* **Role:** Admin (Ketua UKM)
* **Elemen Trigger UI:**
  * Tombol `'Setujui & Siarkan'` (`BR-02`)
* **Integrasi API Backend:**
  * Pengajuan baru: `POST /api/v1/interukm/posts` (otomatis `Pending` jika Pengurus/Anggota, atau `Disetujui` jika Ketua).
  * Moderasi Ketua: `PATCH /api/v1/interukm/posts/:id/approve` (ubah status ke `Disetujui` & tampilkan di feed publik) atau `PATCH /api/v1/interukm/posts/:id/reject` (`Ditolak`).

#### **FRAME-17: Konsol Admin: Verifikasi & Manajemen Akses RBAC**
* **Role:** Admin
* **Elemen Trigger UI:**
  * Tombol `'Verifikasi & Aktifkan Akun'`
* **Integrasi API Backend:**
  * Method & Endpoint: `PATCH /api/v1/auth/users/:id/verify`
  * Logika Server: Update `Users.Status_Keanggotaan = 'Aktif'`, memungkinkan pengguna melakukan login.
  * Response Code: `200 OK`.

#### **FRAME-18: Konsol Admin: Log Notifikasi Email Terjadwal & Open-Rate**
* **Role:** Admin (Ketua UKM)
* **Elemen Trigger UI:**
  * Tombol `'Filter Berdasarkan Status / Attempt'` (`Attempt-1`, `Attempt-2`, `Attempt-3`, `Gagal`)
  * Tombol `'⚡ Jalankan Scheduler Pengingat (24j / 48j)'`
  * Tombol `'Ubah Status (Webhook)'`
* **Integrasi API Backend:**
  * Riwayat Log: `GET /api/v1/notifications/email/logs`
  * Eksekusi Scheduler 24j/48j: `POST /api/v1/notifications/email/run-scheduler`
  * Webhook Callback Status SMTP: `POST /api/v1/notifications/email/webhook` (Alias: `POST /api/webhooks/email-status`)
  * Data Source: Tabel `email_logs` & `announcement_reads`.

#### **FRAME-19: Dashboard Eksekutif Admin SIOMAS Desktop**
* **Role:** Admin (Ketua UKM)
* **Elemen Trigger UI:**
  * Kartu `'Akses Konsol Audit Log'` & Tombol `'Ekspor Audit CSV'`
* **Integrasi API Backend:**
  * Method & Endpoint: `GET /api/v1/notifications/audit-logs`
  * Data Source: Tabel `audit_logs` / View `system_audit_logs` (Menampilkan ringkasan aksi serta perbandingan JSON `BEFORE` dan `AFTER`).

#### **FRAME-20: Dashboard Eksekutif Koordinator Divisi SIOMAS Desktop**
* **Role:** Pengurus Divisi
* **Elemen Trigger UI:**
  * Tombol `'Atur Delegasi Tugas & Presensi'`
* **Integrasi API Backend:** Routing ke `Modul Koordinator: Delegasi Tugas & Presensi Divisi`.

---

## 7. MATRIKS PENGUJIAN SISTEM (PLAYWRIGHT 47 TEST CASES)

| Kategori Pengujian | Skrip Pengujian (`docs/Testing/tests/`) | Jumlah Test Case | Cakupan Utama |
| :--- | :--- | :---: | :--- |
| **Unit Testing** | `unit_testing.spec.ts` | **10** | `hashPassword`/`verifyPassword`, parser `job_desc`, format tanggal WITA, `parseCookies`, `requireRole`, logika `BR-02`, `UC-12` 24/48j, & webhook SMTP. |
| **Component Testing** | `component_testing.spec.ts` | **8** | `Login`, `Register`, `Pending`/`Unauthorized`, `NotificationBellPopup`, `PDUnggahLPJ`, `KetuaValidasiLPJ`, `KetuaVerifikasiSipakamase`, `PDDelegasi`. |
| **API Blackbox Testing** | `api_blackbox.spec.ts` | **22** | Validasi input & RBAC `UC-01` s/d `UC-12`, isolasi antar-UKM, batas 10 MB, PDF-only Pengurus, filter `.ZIP` Anggota, Cron & Webhook SMTP. |
| **Functional E2E (Activity Diagram)** | `functional_activity_diagram.spec.ts` | **7** | Alur UI end-to-end `AD UC-01`, `AD UC-02`, `AD UC-04`, `AD UC-08 & UC-09`, `AD UC-10`, `AD UC-11`, dan `AD UC-12`. |
| **TOTAL** | | **47** | Seluruh skenario uji terotomasi di `docs/Testing/`. |

---

## 8. RINGKASAN & ROADMAP IMPLEMENTASI
Dokumen PRD ini menyatukan seluruh spesifikasi **UI/UX Frontend (22 Frame/Modal React.js 18 + Vite 5)** dan **Aturan Teknis Backend (Node.js + Express.js REST API, Sequelize & `pg` Pool, Neon PostgreSQL 10 Tabel + 1 View, `node-cron` + Nodemailer Email Attempt 1–3, Kompresi Bundel `.ZIP` Archiver, dan System Audit Logs JSONB Before/After)**. Dokumen ini menjadi acuan tunggal (*single source of truth*) yang sinkron dengan kode sumber aplikasi SIOMAS.
