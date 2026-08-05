# Implementation Plan: Inisialisasi Project Backend (Bun + ElysiaJS + Drizzle ORM + MySQL)

## Deskripsi Ringkas
Dokumen ini berisi panduan tingkat tinggi (high-level) untuk membuat dan mengonfigurasi project backend baru pada direktori ini menggunakan **Bun**, **ElysiaJS**, **Drizzle ORM**, dan **MySQL**.

---

## Technical Stack
- **Runtime & Package Manager**: Bun
- **Web Framework**: ElysiaJS
- **ORM**: Drizzle ORM (`drizzle-orm` & `drizzle-kit`)
- **Database Driver**: `mysql2` (atau driver MySQL kompatibel Bun)
- **Database**: MySQL

---

## Langkah-Langkah Implementasi (High-Level)

### 1. Inisialisasi Project
- Inisialisasi project Bun baru pada root direktori saat ini.
- Pastikan berkas dasar seperti `package.json` dan `tsconfig.json` sudah terbentuk dengan benar.

### 2. Instalasi Dependensi
- **Main Dependencies**:
  - `elysia` (Framework HTTP)
  - `drizzle-orm` (ORM)
  - `mysql2` (Driver database MySQL)
- **Dev Dependencies**:
  - `drizzle-kit` (Tools CLI untuk migrasi & perancangan skema Drizzle)
  - `@types/bun` (Type definitions untuk Bun)

### 3. Konfigurasi Environment & Database
- Buat berkas `.env` untuk menyimpan kredensial koneksi MySQL (Host, Port, User, Password, Database Name).
- Buat berkas `drizzle.config.ts` untuk mengonfigurasi `drizzle-kit` (menentukan lokasi skema, dialect `mysql`, dan kredensial database).

### 4. Struktur Folder & Arsitektur Kode
Susun struktur folder sederhana dan bersih di dalam direktori `src/`:
- **`src/db/`**:
  - `schema.ts`: Tempat mendefinisikan tabel-tabel MySQL menggunakan Drizzle.
  - `index.ts`: Inisialisasi koneksi MySQL dan instance Drizzle ORM.
- **`src/index.ts`**:
  - Entry point utama aplikasi.
  - Inisialisasi server ElysiaJS, pendaftaran plugin/route, dan pendengaran port (listening port).

### 5. Verifikasi & Pengujian
- Jalankan generasi/push skema database menggunakan `drizzle-kit` untuk memastikan koneksi ke MySQL berhasil.
- Jalankan server development (`bun run dev` / `bun src/index.ts`).
- Pastikan endpoint dasar (misal `GET /`) mengembalikan respon sukses.
