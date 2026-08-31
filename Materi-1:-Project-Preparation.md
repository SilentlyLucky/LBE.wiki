# Materi 1: Project Preparation

Materi ini berisi pengenalan stack, instalasi tools dan dependency, serta persiapan sebelum mengembangkan project full-stack.

---

# 1. Tech Stack

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Frontend | Next.js | Membuat antarmuka aplikasi |
| Package Manager | pnpm | Mengelola dependency frontend |
| Backend | Golang | Membuat server dan API |
| Web Framework | Gin | Membuat REST API |
| ORM | GORM | Menghubungkan aplikasi dengan database |
| Database | PostgreSQL | Menyimpan data aplikasi |
| API Documentation | Swagger | Mendokumentasikan REST API |
| API Testing | Bruno / Postman | Menguji REST API |
| Version Control | Git | Mengelola perubahan source code |
| Repository | GitHub | Menyimpan source code |

---

# 2. Full-Stack Overview

Aplikasi yang akan dikembangkan terdiri dari frontend, backend, dan database.

```text
Frontend
Next.js + pnpm
      |
      | HTTP Request
      v
Backend
Golang + Gin + GORM
      |
      | SQL
      v
Database
PostgreSQL
```

### Frontend

Frontend menangani tampilan dan interaksi pengguna.

```text
Next.js
pnpm
```

### Backend

Backend menangani logic aplikasi dan menyediakan REST API.

```text
Golang
Gin
GORM
```

### Database

PostgreSQL digunakan untuk menyimpan data aplikasi.

### API

Swagger digunakan untuk dokumentasi API.

Bruno atau Postman digunakan untuk melakukan API testing.

---

# 3. Frontend Setup

Frontend menggunakan Next.js dengan pnpm sebagai package manager.

## 3.1 Requirements

- Node.js 24 LTS
- pnpm
- Visual Studio Code

Next.js membutuhkan Node.js minimal versi 20.9. Untuk menyamakan environment selama LBE, gunakan Node.js 24 LTS.

## 3.2 Install Node.js

### Windows

1. Buka halaman download resmi Node.js.
2. Pilih versi **LTS**.
3. Download installer untuk Windows.
4. Jalankan installer.
5. Ikuti proses instalasi sampai selesai.

Setelah instalasi selesai, buka **PowerShell** atau **Command Prompt** baru.

Cek instalasi:

```bash
node --version
```

Pastikan Node.js yang digunakan adalah versi `24.x`.

### Linux

Node.js dapat di-install menggunakan `nvm`.

Install `nvm`:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash
```

Tutup dan buka kembali terminal.

Cek `nvm`:

```bash
nvm --version
```

Install Node.js 24:

```bash
nvm install 24
```

Gunakan Node.js 24:

```bash
nvm use 24
```

Cek instalasi:

```bash
node --version
```

Pastikan Node.js yang digunakan adalah versi `24.x`.

## 3.3 Install pnpm

Aktifkan Corepack:

```bash
corepack enable
```

Aktifkan pnpm:

```bash
corepack prepare pnpm@latest --activate
```

Cek instalasi:

```bash
pnpm --version
```

## 3.4 Membuat Project Next.js

Buat project:

```bash
pnpm create next-app frontend
```

Ikuti konfigurasi yang muncul pada terminal.

Masuk ke folder frontend:

```bash
cd frontend
```

Jalankan development server:

```bash
pnpm dev
```

Buka:

```text
http://localhost:3000
```

Jika halaman Next.js muncul, frontend berhasil dijalankan.

## 3.5 Frontend Dependency

Dependency project didefinisikan pada:

```text
package.json
```

Install seluruh dependency:

```bash
pnpm install
```

Menambahkan dependency:

```bash
pnpm add <package-name>
```

Contoh:

```bash
pnpm add axios
```

Dependency yang ter-install akan berada di:

```text
node_modules/
```

Folder `node_modules` tidak perlu dimasukkan ke repository Git.

pnpm juga membuat lockfile:

```text
pnpm-lock.yaml
```

File tersebut perlu dimasukkan ke repository agar versi dependency project tetap konsisten.

---

# 4. Backend Setup

Backend menggunakan:

- Golang
- Gin
- GORM
- PostgreSQL Driver

## 4.1 Requirements

- Golang
- PostgreSQL
- Visual Studio Code

## 4.2 Install Golang

### Windows

Download installer Golang untuk Windows dari website resmi Go.

Setelah instalasi selesai, buka terminal baru:

```bash
go version
```

Pastikan command tersebut menampilkan versi Go.

### Linux

Download dan install Golang dari website resmi Go.

Setelah instalasi:

```bash
go version
```

Pastikan Go dapat dijalankan dari terminal.

## 4.3 Membuat Go Project

Buat folder backend:

```bash
mkdir backend
cd backend
```

Inisialisasi Go Module:

```bash
go mod init <module-name>
```

Contoh:

```bash
go mod init example.com/project
```

File berikut akan dibuat:

```text
go.mod
```

## 4.4 Install Gin

```bash
go get github.com/gin-gonic/gin
```

## 4.5 Install GORM

```bash
go get gorm.io/gorm
```

## 4.6 Install PostgreSQL Driver

```bash
go get gorm.io/driver/postgres
```

Setelah semua dependency selesai:

```bash
go mod tidy
```

Dependency akan tercatat pada:

```text
go.mod
go.sum
```

---

# 5. PostgreSQL Setup

PostgreSQL digunakan sebagai database project.

## 5.1 Windows

Install PostgreSQL menggunakan installer PostgreSQL untuk Windows.

Saat instalasi, catat:

```text
Username
Password
Port
```

Port default PostgreSQL:

```text
5432
```

Setelah instalasi selesai:

```bash
psql --version
```

Jika `psql` tidak dikenali, tambahkan folder `bin` PostgreSQL ke environment variable `PATH`.

## 5.2 Linux

Untuk Ubuntu/Debian:

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

Cek instalasi:

```bash
psql --version
```

Periksa status PostgreSQL:

```bash
sudo systemctl status postgresql
```

Jika PostgreSQL belum berjalan:

```bash
sudo systemctl start postgresql
```

## 5.3 Membuat Database

Masuk ke PostgreSQL:

```bash
psql -U postgres
```

Buat database:

```sql
CREATE DATABASE project_db;
```

Lihat daftar database:

```sql
\l
```

Keluar:

```sql
\q
```

Nama database dapat disesuaikan dengan project.

---

# 6. Menjalankan Backend

Buat file:

```text
backend/
└── main.go
```

Jalankan backend:

```bash
go run .
```

Contoh jika server menggunakan port `8080`:

```text
http://localhost:8080
```

---

# 7. Swagger

Swagger digunakan untuk mendokumentasikan REST API.

Contoh endpoint:

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/items` | Mengambil seluruh item |
| GET | `/api/items/:id` | Mengambil item berdasarkan ID |
| POST | `/api/items` | Membuat item |
| PUT | `/api/items/:id` | Mengubah item |
| DELETE | `/api/items/:id` | Menghapus item |

Swagger dapat digunakan untuk melihat:

- Endpoint
- HTTP Method
- Parameter
- Request
- Response

---

# 8. Bruno / Postman

Gunakan salah satu tools berikut untuk melakukan API testing:

- Bruno
- Postman

Contoh request:

```http
GET http://localhost:8080/api/items
```

Periksa:

- HTTP Method
- URL
- Request Body
- Response Body
- HTTP Status Code

API sebaiknya dapat diuji sebelum frontend dihubungkan dengan backend.

---

# 9. Git dan GitHub

Git digunakan untuk version control.

GitHub digunakan sebagai repository remote untuk menyimpan source code.

## 9.1 Install Git

### Windows

Install Git for Windows.

Setelah instalasi:

```bash
git --version
```

### Linux

Ubuntu/Debian:

```bash
sudo apt update
sudo apt install git
```

Cek instalasi:

```bash
git --version
```

## 9.2 Konfigurasi Git

Atur username:

```bash
git config --global user.name "Nama Kamu"
```

Atur email:

```bash
git config --global user.email "email@example.com"
```

Cek konfigurasi:

```bash
git config --list
```

## 9.3 Repository

Buat repository baru di GitHub.

Clone repository:

```bash
git clone <repository-url>
```

Masuk ke folder repository:

```bash
cd <repository-name>
```

## 9.4 `.gitignore`

`.gitignore` digunakan untuk menentukan file dan folder yang tidak perlu dimasukkan ke repository.

Contoh:

```gitignore
# Frontend
frontend/node_modules/
frontend/.next/
frontend/out/

# Environment
.env
.env.*
!.env.example

# Go
backend/*.exe

# OS
.DS_Store
Thumbs.db
```

Beberapa file yang perlu di-ignore:

| File / Folder | Alasan |
|---|---|
| `node_modules/` | Dependency dapat di-install kembali |
| `.next/` | File build dan cache Next.js |
| `.env` | Dapat berisi credential |
| `*.exe` | File hasil build Go |
| `.DS_Store` | File metadata macOS |
| `Thumbs.db` | File metadata Windows |

## 9.5 Environment Variable

Informasi sensitif seperti password database tidak ditulis langsung pada source code.

Gunakan file `.env`.

Contoh:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=
DB_NAME=project_db
```

File `.env` harus masuk ke `.gitignore`.

Gunakan `.env.example` sebagai template:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=
DB_NAME=project_db
```

`.env.example` dapat dimasukkan ke repository.

## 9.6 Basic Git Workflow

### `git pull`

Mengambil perubahan terbaru dari remote repository dan mengintegrasikannya ke branch lokal.

```bash
git pull
```

Gunakan ketika terdapat perubahan pada remote repository yang ingin disinkronkan ke local repository.

### `git status`

Melihat kondisi repository dan perubahan yang terjadi pada working directory.

```bash
git status
```

### `git add`

Memasukkan perubahan ke staging area sebelum dibuat menjadi commit.

```bash
git add .
```

### `git commit`

Menyimpan perubahan yang sudah berada di staging area ke dalam local repository.

```bash
git commit -m "describe your changes"
```

Contoh:

```bash
git commit -m "add login page"
```

### `git push`

Mengirim commit dari local repository ke remote repository di GitHub.

```bash
git push
```

### Alur Dasar

```text
Remote Repository
       |
    git pull
       |
       v
Local Repository
       |
    Edit Code
       |
    git add
       |
    git commit
       |
    git push
       |
       v
Remote Repository
```

`git pull` digunakan untuk menyinkronkan perubahan dari remote repository, sedangkan `git push` digunakan untuk mengirim perubahan dari local repository ke remote repository.

---

# 10. Recommended Project Structure

```text
project/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── package.json
│   ├── pnpm-lock.yaml
│   └── ...
│
├── backend/
│   ├── main.go
│   ├── go.mod
│   ├── go.sum
│   └── ...
│
├── .gitignore
├── .env.example
└── README.md
```

Struktur folder dapat dikembangkan sesuai kebutuhan project.

---

# 11. Checklist

## Frontend

- [ ] Node.js 24.x ter-install
- [ ] pnpm dapat digunakan
- [ ] Next.js berhasil dibuat
- [ ] Development server berhasil dijalankan

## Backend

- [ ] Golang ter-install
- [ ] Go Module berhasil dibuat
- [ ] Gin berhasil di-install
- [ ] GORM berhasil di-install
- [ ] PostgreSQL Driver berhasil di-install
- [ ] Backend berhasil dijalankan

## Database

- [ ] PostgreSQL ter-install
- [ ] PostgreSQL dapat dijalankan
- [ ] Database project berhasil dibuat

## API

- [ ] Swagger tersedia
- [ ] Bruno atau Postman ter-install
- [ ] API dapat diuji

## Git dan GitHub

- [ ] Git ter-install
- [ ] Git sudah dikonfigurasi
- [ ] Repository GitHub tersedia
- [ ] Repository berhasil di-clone
- [ ] `.gitignore` sudah dibuat
- [ ] `.env` tidak di-commit
- [ ] `.env.example` tersedia
- [ ] `pnpm-lock.yaml` tersedia
- [ ] Berhasil melakukan commit
- [ ] Berhasil melakukan push
- [ ] Berhasil melakukan pull

---

[Back to Home](Home)