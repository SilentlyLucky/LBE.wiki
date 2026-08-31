# Materi 1: Project Preparation

Materi ini membahas persiapan awal untuk mengembangkan project full-stack, mulai dari pengenalan tech stack, instalasi tools, pembuatan project, hingga penggunaan Git dan GitHub.

## 1. Tech Stack

| Bagian | Teknologi | Kegunaan |
| --- | --- | --- |
| Frontend | Next.js | Membangun antarmuka aplikasi |
| Package Manager | pnpm | Mengelola dependency frontend |
| Backend | Golang + Gin | Membangun server dan REST API |
| ORM | GORM | Menghubungkan backend dengan database |
| Database | PostgreSQL | Menyimpan data aplikasi |
| Dokumentasi API | Swagger | Mendokumentasikan endpoint API |
| Pengujian API | Bruno atau Postman | Menguji request dan response API |
| Version Control | Git + GitHub | Mengelola dan menyimpan perubahan source code |

## 2. Gambaran Arsitektur

```text
Frontend (Next.js)
        |
        | HTTP Request / Response
        v
Backend (Golang + Gin + GORM)
        |
        | SQL Query
        v
Database (PostgreSQL)
```

- **Frontend** menampilkan antarmuka dan menangani interaksi pengguna.
- **Backend** menjalankan logic aplikasi dan menyediakan REST API.
- **Database** menyimpan data aplikasi.
- **Swagger** mendokumentasikan API, sedangkan **Bruno/Postman** digunakan untuk mengujinya.

## 3. Persiapan Tools

Pastikan tools berikut tersedia:

| Tool | Keterangan |
| --- | --- |
| Node.js 24 LTS | Runtime untuk Next.js |
| pnpm | Package manager frontend |
| Golang | Bahasa pemrograman backend |
| PostgreSQL | Database |
| Git | Version control |
| Visual Studio Code | Code editor |
| Bruno atau Postman | API client |

## 4. Frontend Setup

### 4.1 Instalasi Node.js

#### Windows

1. Unduh installer versi **LTS** dari situs resmi Node.js.
2. Jalankan installer hingga selesai.
3. Buka terminal baru dan periksa versinya:

```bash
node --version
```

Gunakan Node.js versi `24.x` agar environment selama LBE tetap konsisten.

#### Linux

Instal Node.js menggunakan `nvm`:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash
```

Buka kembali terminal, lalu jalankan:

```bash
nvm install 24
nvm use 24
node --version
```

### 4.2 Instalasi pnpm

Aktifkan pnpm melalui Corepack:

```bash
corepack enable
corepack prepare pnpm@latest --activate
pnpm --version
```

### 4.3 Membuat Project Next.js

```bash
pnpm create next-app frontend
cd frontend
pnpm dev
```

Buka `http://localhost:3000`. Jika halaman Next.js tampil, frontend berhasil dijalankan.

### 4.4 Dependency Frontend

```bash
# Menginstal seluruh dependency dari package.json
pnpm install

# Menambahkan dependency baru
pnpm add <package-name>
```

Dependency dicatat dalam `package.json` dan dikunci versinya melalui `pnpm-lock.yaml`. Commit `pnpm-lock.yaml`, tetapi jangan commit folder `node_modules/`.

## 5. Backend Setup

### 5.1 Instalasi Golang

Unduh dan instal Go dari situs resminya, lalu periksa instalasi:

```bash
go version
```

### 5.2 Membuat Go Project

```bash
mkdir backend
cd backend
go mod init <module-name>
```

Contoh:

```bash
go mod init example.com/project
```

Perintah tersebut akan membuat file `go.mod`.

### 5.3 Menambahkan Dependency Backend

```bash
# Web framework
go get github.com/gin-gonic/gin

# ORM
go get gorm.io/gorm

# PostgreSQL driver
go get gorm.io/driver/postgres

# Merapikan dependency
go mod tidy
```

Dependency backend akan tercatat dalam `go.mod` dan `go.sum`. Kedua file tersebut perlu di-commit.

## 6. PostgreSQL Setup

### 6.1 Instalasi

#### Windows

Instal PostgreSQL menggunakan installer resminya. Saat instalasi, simpan informasi berikut:

- Username
- Password
- Port (default: `5432`)

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
```

Periksa instalasi:

```bash
psql --version
```

### 6.2 Membuat Database

Masuk ke PostgreSQL:

```bash
psql -U postgres
```

Kemudian jalankan:

```sql
CREATE DATABASE project_db;
\l
\q
```

Nama database dapat disesuaikan dengan project.

## 7. Menjalankan dan Menguji Project

### Frontend

```bash
cd frontend
pnpm dev
```

Frontend berjalan di `http://localhost:3000`.

### Backend

Setelah file `main.go` tersedia, jalankan:

```bash
cd backend
go run .
```

Jika backend menggunakan port `8080`, server dapat diakses melalui `http://localhost:8080`.

### Dokumentasi dan Pengujian API

Swagger digunakan untuk mendokumentasikan method, endpoint, parameter, request, dan response API. Bruno atau Postman digunakan untuk mengirim request dan memeriksa response serta HTTP status code.

Contoh request:

```http
GET http://localhost:8080/api/items
```

Uji endpoint backend terlebih dahulu sebelum menghubungkannya dengan frontend.

## 8. Git dan GitHub

### 8.1 Instalasi dan Konfigurasi Git

#### Windows

Instal Git for Windows, lalu periksa instalasi:

```bash
git --version
```

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install git
git --version
```

Konfigurasikan identitas Git:

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@example.com"
```

### 8.2 Clone Repository

Buat repository di GitHub, kemudian clone ke komputer:

```bash
git clone <repository-url>
cd <repository-name>
```

### 8.3 `.gitignore`

Gunakan `.gitignore` agar file hasil build, dependency, dan data sensitif tidak masuk ke repository.

```gitignore
# Frontend
frontend/node_modules/
frontend/.next/
frontend/out/

# Environment
.env
.env.*
!.env.example

# Go build
backend/*.exe

# OS
.DS_Store
Thumbs.db
```

### 8.4 Environment Variable

Simpan konfigurasi seperti credential database dalam file `.env`, bukan langsung di source code.

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=
DB_NAME=project_db
```

File `.env` tidak boleh di-commit. Sediakan `.env.example` dengan nama variabel yang sama sebagai template, tetapi tanpa nilai sensitif.

### 8.5 Basic Git Workflow

| Perintah | Kegunaan |
| --- | --- |
| `git pull` | Mengambil dan mengintegrasikan perubahan terbaru dari remote ke branch lokal |
| `git status` | Melihat status dan perubahan pada repository |
| `git add .` | Memasukkan perubahan ke staging area |
| `git commit -m "pesan"` | Menyimpan perubahan ke repository lokal |
| `git push` | Mengirim commit lokal ke remote repository |

Alur kerja dasar:

```bash
git pull
git status
git add .
git commit -m "describe your changes"
git push
```

`git pull` digunakan untuk menyinkronkan branch lokal dengan perubahan terbaru dari remote, sedangkan `git push` mengirim commit lokal ke remote.

## 9. Struktur Project

```text
project/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── package.json
│   └── pnpm-lock.yaml
├── backend/
│   ├── main.go
│   ├── go.mod
│   └── go.sum
├── .env.example
├── .gitignore
└── README.md
```

Struktur tersebut dapat dikembangkan sesuai kebutuhan project.

## 10. Checklist

- [ ] Node.js 24.x, pnpm, Golang, PostgreSQL, dan Git sudah ter-install
- [ ] Project Next.js berhasil dibuat dan dijalankan
- [ ] Go Module serta dependency backend berhasil disiapkan
- [ ] Database PostgreSQL berhasil dibuat
- [ ] Bruno atau Postman siap digunakan untuk menguji API
- [ ] Repository GitHub berhasil di-clone
- [ ] `.gitignore` dan `.env.example` sudah tersedia
- [ ] `.env` dan `node_modules/` tidak masuk ke repository
- [ ] Perubahan berhasil di-commit dan di-push

---

[Kembali ke Home](Home)
