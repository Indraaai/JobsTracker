# JobTracker — The Modern Job Search Cockpit

**JobTracker** adalah aplikasi web fullstack untuk membantu pencari kerja mengelola seluruh proses pencarian kerja secara terstruktur, cepat, dan bebas stres—mulai dari melacak status lamaran, menjadwalkan wawancara, mencatat deadline *take-home test*, hingga menyimpan kontak *recruiter* dalam satu tempat.

---

## 🎯 Latar Belakang: Masalah, Ide, & Solusi

### ❌ Masalah (*The Problem*)
Mencari kerja di era modern sering kali melibatkan puluhan hingga ratusan lamaran di berbagai platform (LinkedIn, JobStreet, Glints, situs karir perusahaan). Tanpa sistem yang rapi, pencari kerja sering mengalami:
1. **Spreadsheet yang Berantakan**: Melacak status lamaran di Excel/Google Sheets terasa kaku, sulit diperbarui di HP, dan tidak punya pengingat otomatis.
2. **Jadwal Interview Terlewat**: Link Google Meet/Zoom terselip di email, atau lupa jam wawancara karena tidak langsung masuk ke kalender.
3. **Deadline & Follow-up Terlupakan**: Lupa batas waktu pengumpulan *take-home assignment* atau lupa mengirim email *follow-up* ke HR.
4. **Kontak Recruiter Tercecer**: Kesulitan mencari kembali nama HR, email, atau profil LinkedIn recruiter dari perusahaan tertentu.

### 💡 Ide (*The Idea*)
Membangun sebuah **"Job Search Command Center"** yang menggabungkan kecepatan aplikasi produktivitas modern (seperti Linear & Notion) dengan alur kerja khusus pencari kerja—ringan, responsif di laptop maupun HP, dan minim friksi (*zero-friction*).

### ✅ Solusi (*The Solution*)
**JobTracker** hadir dengan pendekatan terintegrasi:
- **Visual Kanban Pipeline**: Pindahkan status lamaran cukup dengan *drag-and-drop* antar tahap (`Saved` → `Applied` → `Screening` → `Interview` → `Offer`).
- **360° Application Cockpit**: Satu halaman detail untuk setiap lamaran yang merangkum progres tahap, jadwal wawancara, *to-do list*, dan kontak recruiter perusahaan terkait.
- **1-Click Calendar Sync**: Ekspor jadwal interview langsung ke **Google Calendar** atau **Apple/Outlook (`.ics`)** dengan 1 klik—lengkap dengan link meeting dan catatan.
- **Global Command Palette (`Ctrl + K` / `Cmd + K`)**: Navigasi dan pencarian instan ke lamaran atau perusahaan mana pun tanpa harus meninggalkan keyboard.

---

## ✨ Fitur Utama

- **🔐 Autentikasi Fleksibel**: Mendukung login & registrasi menggunakan **Email/Password** maupun **Google OAuth** (NextAuth v5).
- **📋 Manajemen Lamaran (Table & Kanban View)**: Tambah lamaran lengkap dengan rentang gaji, tipe kerja, lokasi, dan fitur *Create Company On-The-Fly*.
- **📅 Modul Interviews & Calendar Sync**: Catat tahapan wawancara (*HR Screening, Technical Test, User Interview, System Design*), link meeting, dan sinkronisasi 1-klik ke kalender.
- **✅ Modul Tasks & To-Dos**: Checklist tugas lamaran dengan tingkat prioritas (*Low, Medium, High, Urgent*), *quick-add bar*, dan *optimistic UI update*.
- **👥 Direktori Contacts & Recruiters**: Simpan data HR/Hiring Manager (email, telepon, LinkedIn, catatan) yang terhubung ke profil perusahaan.
- **🏢 Direktori Companies**: Kelola daftar perusahaan target beserta logo, industri, lokasi, dan website.
- **📱 Responsif Penuh**: Dioptimalkan untuk layar desktop, tablet, maupun smartphone dengan *swipeable Kanban* dan navigasi drawer mobile.

---

## 🛠️ Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router, Server Components) & [React 19](https://react.dev/)
- **Runtime & Package Manager**: [Bun](https://bun.sh/)
- **Language**: TypeScript (Strict Mode)
- **Database & ORM**: PostgreSQL + [Drizzle ORM](https://orm.drizzle.team/) (`postgres.js`)
- **State & Data Fetching**: [TanStack Query v5](https://tanstack.com/query/latest) (SSR Prefetching + Client Caching)
- **Authentication**: [NextAuth.js v5](https://authjs.dev/) (`@auth/drizzle-adapter`)
- **Styling & UI**: [Tailwind CSS v4](https://tailwindcss.com/) + [Lucide Icons](https://lucide.dev/)
- **Validation**: [Zod](https://zod.dev/)

---

## 🚀 Cara Pakai & Instalasi Lokal

### 1. Prasyarat
Pastikan di laptop/komputer Anda sudah terpasang:
- [Bun](https://bun.sh/) (v1.1+)
- PostgreSQL (lokal maupun cloud seperti Neon / Supabase)

### 2. Clone Repository & Install Dependencies
```bash
git clone <url-repository-anda>
cd job-tracker
bun install
```

### 3. Konfigurasi Environment Variables
Buat file `.env.local` di root project dan isi variabel berikut:
```env
# Koneksi PostgreSQL (contoh lokal)
DATABASE_URL="postgresql://postgres:password_anda@localhost:5432/jobtracker?sslmode=disable"

# NextAuth Secret (generate dengan: openssl rand -base64 32)
AUTH_SECRET="rahasia-super-aman-anda"

# Google OAuth (Opsional, untuk login/register dengan Google)
AUTH_GOOGLE_ID="google-client-id-anda"
AUTH_GOOGLE_SECRET="google-client-secret-anda"
```

### 4. Migrasi Skema Database
Pastikan database `jobtracker` sudah dibuat di PostgreSQL Anda, lalu jalankan migrasi Drizzle:
```bash
bun x drizzle-kit migrate
```

### 5. Jalankan Aplikasi
```bash
bun dev
```
Buka browser dan akses **[http://localhost:3000](http://localhost:3000)**.

---

## 📖 Panduan Singkat Penggunaan

1. **Daftar / Masuk**: Buka halaman utama (`/`) lalu klik **Get Started** atau **Sign In** (bisa langsung menggunakan akun Google).
2. **Catat Lamaran Pertama**: Masuk ke menu **Applications**, klik **New Application**. Anda bisa langsung mengetik nama perusahaan baru tanpa harus membuatnya terlebih dahulu di menu Companies.
3. **Kelola Pipeline**: Beralih ke tampilan **Board** untuk menggeser (*drag-and-drop*) kartu lamaran sesuai progres rekrutmen.
4. **Buka 360° Cockpit**: Klik judul posisi pekerjaan pada kartu/tabel untuk melihat seluruh jadwal interview, tugas, dan kontak recruiter yang terhubung ke lamaran tersebut.
5. **Gunakan Pintasan Cepat**: Tekan **`Ctrl + K`** (Windows/Linux) atau **`Cmd + K`** (macOS) kapan saja untuk mencari lamaran atau berpindah halaman secara instan.

---

## 📁 Dokumentasi Tambahan

Dokumentasi teknis dan arsitektur yang lebih mendetail tersedia di folder [`docs/`](docs/README.md).
