# Final Project

## Overview

Pada project ini, mahasiswa mengembangkan sebuah aplikasi **full-stack** berdasarkan studi kasus yang dipilih sendiri.

Project harus memiliki frontend, backend, dan database yang saling terhubung.

```text
Frontend
    |
    | HTTP Request
    v
Backend
    |
    | Database Query
    v
PostgreSQL
```

## Ketentuan Project

Project harus:

- Menggunakan Next.js sebagai frontend
- Menggunakan Golang sebagai backend
- Menggunakan Gin untuk REST API
- Menggunakan GORM untuk database access
- Menggunakan PostgreSQL sebagai database
- Memiliki dokumentasi API menggunakan Swagger
- Memiliki API testing menggunakan Bruno atau Postman
- Menggunakan Git dan GitHub

---

# 1. Pilih Studi Kasus

Studi kasus dapat berasal dari permasalahan di sekitar ITS atau permasalahan sehari-hari.

Contoh:

- Lost and Found ITS
- Sistem FRS
- Sistem peminjaman ruangan
- Sistem peminjaman alat laboratorium
- Sistem pengelolaan kegiatan mahasiswa
- Sistem marketplace internal mahasiswa
- Sistem booking fasilitas kampus

Mahasiswa juga dapat membuat studi kasus sendiri selama memiliki permasalahan dan kebutuhan pengguna yang jelas.

---

# 2. Tentukan Problem

Jelaskan masalah yang ingin diselesaikan.

Contoh:

> Mahasiswa sering kesulitan menemukan informasi barang yang hilang atau ditemukan di lingkungan kampus.

Kemudian tentukan bagaimana aplikasi dapat membantu menyelesaikan masalah tersebut.

---

# 3. Tentukan User

Identifikasi siapa saja pengguna aplikasi.

Contoh Lost and Found:

```text
User
 |
 +-- Mahasiswa
 |
 +-- Admin
```

Setiap user dapat memiliki fitur dan hak akses yang berbeda.

---

# 4. Tentukan Use Case

Tentukan aktivitas yang dapat dilakukan setiap user.

Contoh:

### Mahasiswa

- Login
- Melihat daftar barang
- Mencari barang
- Membuat laporan barang hilang
- Membuat laporan barang ditemukan
- Melihat detail laporan
- Mengubah laporan
- Menghapus laporan

### Admin

- Login
- Melihat seluruh laporan
- Mengelola laporan
- Mengelola kategori
- Mengelola user

Use case dapat divisualisasikan menggunakan Use Case Diagram.

---

# 5. Tentukan Struktur Website

Tentukan halaman yang dibutuhkan oleh frontend.

Contoh:

```text
Login
 |
 +-- Home
 |
 +-- Item List
 |     |
 |     +-- Item Detail
 |
 +-- Create Item
 |
 +-- My Reports
       |
       +-- Edit Item
       +-- Delete Item
```

Buat struktur halaman sebelum mulai mengembangkan frontend.

---

# 6. Tentukan Struktur Backend

Tentukan endpoint yang dibutuhkan oleh aplikasi.

Contoh:

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/items` | Mengambil seluruh item |
| GET | `/api/items/:id` | Mengambil detail item |
| POST | `/api/items` | Membuat item |
| PUT | `/api/items/:id` | Mengubah item |
| DELETE | `/api/items/:id` | Menghapus item |

Endpoint dapat disesuaikan dengan kebutuhan project.

---

# 7. Tentukan Database

Tentukan data apa saja yang diperlukan.

Contoh:

```text
User
 |
 +-- id
 +-- name
 +-- email
 +-- password

Item
 |
 +-- id
 +-- title
 +-- description
 +-- status
 +-- location
 +-- user_id
```

Tentukan relasi antar entity sebelum implementasi database.

---

# 8. Hubungkan Frontend dan Backend

Frontend berkomunikasi dengan backend melalui REST API.

Contoh:

```text
User
 |
 v
Next.js
 |
 | POST /api/items
 v
Gin
 |
 v
GORM
 |
 v
PostgreSQL
```

Response dari backend kemudian digunakan oleh frontend untuk menampilkan data kepada user.

---

# 9. Development Flow

Urutan pengerjaan yang disarankan:

```text
Problem
   |
   v
User
   |
   v
Use Case
   |
   v
Website Structure
   |
   v
Database Design
   |
   v
API Design
   |
   v
Frontend
   |
   v
Backend
   |
   v
Integration
   |
   v
Testing
```

---

# 10. Project Checklist

## Planning

- [ ] Problem sudah ditentukan
- [ ] User sudah ditentukan
- [ ] Features sudah ditentukan
- [ ] Use Case sudah dibuat
- [ ] Struktur website sudah dibuat
- [ ] Entity dan relasi database sudah ditentukan
- [ ] Endpoint sudah dirancang

## Frontend

- [ ] Halaman utama dibuat
- [ ] Halaman fitur utama dibuat
- [ ] Form dibuat
- [ ] Frontend terhubung dengan API

## Backend

- [ ] REST API dibuat
- [ ] Database terhubung
- [ ] Endpoint dapat digunakan
- [ ] Error handling diterapkan

## API

- [ ] Swagger tersedia
- [ ] Endpoint terdokumentasi
- [ ] API diuji menggunakan Bruno atau Postman

## GitHub

- [ ] Repository tersedia
- [ ] `.gitignore` tersedia
- [ ] `.env` tidak di-upload
- [ ] Source code sudah di-push
- [ ] Commit dilakukan secara berkala

---

# 11. Output Project

Setiap project minimal memiliki:

```text
project/
├── frontend/
├── backend/
├── .gitignore
├── .env.example
└── README.md
```

README project sebaiknya menjelaskan:

- Deskripsi project
- Problem
- Features
- Tech stack
- Cara menjalankan project
- Struktur project
- Dokumentasi API

---

# 12. Ide Project

Beberapa contoh yang dapat dikembangkan:

| Project | Contoh Fitur |
|---|---|
| Lost and Found | Laporan barang hilang dan ditemukan |
| FRS | Pengambilan dan pengelolaan mata kuliah |
| Room Booking | Booking ruangan dan melihat jadwal |
| Lab Equipment | Peminjaman dan pengembalian alat |
| Event Management | Pendaftaran dan pengelolaan event |
| Student Marketplace | Menjual dan mencari barang |

Ide di atas hanya contoh. Gunakan studi kasus yang menurut kelompok paling menarik dan memiliki kebutuhan yang jelas.

---

[Back to Home](Home)