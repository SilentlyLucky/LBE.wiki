# Materi 1: Project Preparation

Materi ini memandu persiapan awal project full-stack, mulai dari instalasi tools hingga penyimpanan project di GitHub.

## 1. Gambaran Full-Stack dan Tech Stack

```text
Frontend (Next.js)
        |
        | HTTP request dan respons
        v
Backend (Go + Gin + GORM)
        |
        | SQL query
        v
Database (PostgreSQL)
```

Frontend mengirim **request** (permintaan) ketika pengguna melakukan suatu tindakan. Backend memproses request tersebut, berkomunikasi dengan database jika diperlukan, lalu mengirim **respons** kembali ke frontend.

| Bagian | Teknologi | Kegunaan |
| --- | --- | --- |
| Frontend | Next.js | Membangun antarmuka aplikasi |
| Package manager | pnpm | Mengelola paket dan dependensi frontend |
| Backend | Go + Gin | Menjalankan logika aplikasi dan menyediakan REST API |
| ORM | GORM | Membantu kode Go berinteraksi dengan database |
| Database | PostgreSQL | Menyimpan data aplikasi |
| Dokumentasi API | Swagger | Mendokumentasikan endpoint API |
| Pengujian API | Bruno atau Postman | Mengirim request dan memeriksa respons API |
| Version control | Git + GitHub | Mencatat dan menyimpan perubahan kode sumber |

Istilah penting:

- **Runtime** adalah program yang menjalankan kode, seperti Node.js untuk Next.js.
- **Package manager** menginstal dan mengelola dependensi project.
- **ORM** membantu backend mengakses database melalui kode.
- **Endpoint** adalah alamat API yang menerima request tertentu.
- **Repository** adalah tempat Git menyimpan riwayat perubahan project.

Gin dan GORM ditambahkan sebagai library melalui perintah Go. Swagger akan dikonfigurasi pada materi backend sehingga tidak perlu diinstal secara terpisah sekarang.

## 2. Instalasi Tools Utama

Tools berikut harus dipasang sekarang:

| Tool | Versi yang digunakan | Cara memperoleh | Pemeriksaan |
| --- | --- | --- | --- |
| Node.js | `24.x` LTS | Windows: unduh [di sini](https://nodejs.org/en/download). Linux: instal melalui terminal | `node --version` |
| pnpm | `11.x` | Instal melalui terminal | `pnpm --version` |
| Go | Versi stabil | Windows: unduh [di sini](https://go.dev/dl/). Linux: instal melalui terminal | `go version` |
| PostgreSQL | Versi stabil | Windows: unduh [di sini](https://www.postgresql.org/download/windows/). Linux: instal melalui terminal | Windows: buka SQL Shell. Linux: `psql --version` |
| Git | Versi stabil | Windows: unduh [di sini](https://git-scm.com/download/win). Linux: instal melalui terminal | `git --version` |
| Visual Studio Code | Versi stabil | Unduh [di sini](https://code.visualstudio.com/download) | Buka aplikasinya |
| Bruno atau Postman | Pilih salah satu | Windows: unduh Bruno [di sini](https://www.usebruno.com/downloads) atau Postman [di sini](https://www.postman.com/downloads/). Linux: instal melalui terminal | Buka aplikasinya |

### 2.1 Node.js

#### Windows

1. Unduh Node.js [di sini](https://nodejs.org/en/download).
2. Pilih versi **LTS**, sistem operasi **Windows**, lalu unduh installer `.msi`.
3. Jalankan installer hingga selesai.
4. Tutup dan buka kembali terminal.

```bash
node --version
```

Instalasi berhasil jika versi yang tampil diawali `v24.`.

#### Linux

Gunakan `nvm` agar versi Node.js mudah disesuaikan:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash
```

Tutup dan buka kembali terminal, lalu periksa instalasi:

```bash
nvm --version
```

Jika muncul `nvm: command not found`, muat ulang konfigurasi terminal:

```bash
source ~/.bashrc
```

Jika menggunakan Zsh, jalankan `source ~/.zshrc`. Setelah `nvm` berhasil dikenali, lanjutkan:

```bash
nvm install 24
nvm use 24
node --version
```

Instalasi berhasil jika versi yang tampil diawali `v24.`.

### 2.2 pnpm

Materi ini menggunakan pnpm `11.x`. Pastikan Node.js sudah terinstal sebelum memasang pnpm.

#### Windows

Buka PowerShell, lalu jalankan:

```powershell
npx get-pnpm
pnpm --version
```

Jika muncul pertanyaan konfirmasi instalasi, ketik `y` lalu tekan `Enter`.

Instalasi berhasil jika versi yang tampil diawali `11.`.

#### Linux

Jalankan skrip instalasi pnpm:

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

Tutup dan buka kembali terminal, lalu periksa instalasi:

```bash
pnpm --version
```

Instalasi berhasil jika versi yang tampil diawali `11.`.

### 2.3 Go

#### Windows

1. Unduh Go [di sini](https://go.dev/dl/).
2. Pilih file **Microsoft Windows** dengan ekstensi `.msi`.
3. Jalankan installer hingga selesai.
4. Tutup dan buka kembali terminal.

```bash
go version
```

#### Linux

Untuk Ubuntu/Debian, instal Go langsung melalui terminal:

```bash
sudo apt update
sudo apt install golang-go
go version
```

Instalasi berhasil jika terminal menampilkan versi Go dan sistem operasi yang digunakan.

### 2.4 PostgreSQL

#### Windows

1. Unduh PostgreSQL [di sini](https://www.postgresql.org/download/windows/), lalu klik **Download the installer**.
2. Jalankan installer dan simpan username, password, serta port yang dipilih.
3. Gunakan username `postgres` dan port default `5432`.

Buka **SQL Shell (psql)** dari Start Menu. Tekan `Enter` untuk menerima server, database, port, dan username default, lalu masukkan password yang dibuat saat instalasi.

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install postgresql
sudo systemctl start postgresql
psql --version
```

### 2.5 Git

#### Windows

Unduh Git [di sini](https://git-scm.com/download/win), jalankan installer, dan gunakan pilihan default. Setelah instalasi selesai, buka terminal baru.

```bash
git --version
```

#### Ubuntu/Debian

Untuk Ubuntu/Debian, jalankan:

```bash
sudo apt update
sudo apt install git
git --version
```

Konfigurasikan nama dan email yang digunakan pada commit:

```bash
git config --global user.name "Budi Santoso"
git config --global user.email "budi@example.com"
```

Ganti nama dan email pada contoh tersebut dengan identitas Anda sebelum menjalankannya.

### 2.6 API Client

Pilih salah satu aplikasi, Bruno atau Postman.

#### Windows

- Bruno: unduh [di sini](https://www.usebruno.com/downloads), pilih installer Windows, lalu jalankan file yang telah diunduh.
- Postman: unduh [di sini](https://www.postman.com/downloads/), pilih installer Windows, lalu jalankan file yang telah diunduh.

#### Ubuntu/Debian

Pastikan Snap tersedia:

```bash
sudo apt update
sudo apt install snapd
```

Instal salah satu API client:

```bash
# Pilih salah satu
sudo snap install bruno
sudo snap install postman
```

Buka aplikasi yang dipilih untuk memastikan instalasi berhasil.

### 2.7 Visual Studio Code

Unduh Visual Studio Code [di sini](https://code.visualstudio.com/download). Pilih installer sesuai sistem operasi, jalankan hingga selesai, lalu buka aplikasinya. Editor lain tetap dapat digunakan, tetapi langkah pada materi ini memakai Visual Studio Code agar tampilannya konsisten.

## 3. Menyiapkan Folder Project

Setelah seluruh tools selesai diinstal, buat satu folder induk untuk frontend dan backend.

**Lokasi awal:** folder tempat Anda biasa menyimpan project.

```bash
mkdir lbe-alpro
cd lbe-alpro
```

Buka Visual Studio Code, pilih **File > Open Folder**, lalu pilih folder `lbe-alpro`.

Pilih **Terminal > New Terminal**. Terminal baru akan terbuka di **root project**, yaitu folder `lbe-alpro/`. Gunakan terminal tersebut untuk langkah berikutnya.

## 4. Membuat Frontend Next.js

**Lokasi awal:** root project `lbe-alpro/`.

Jalankan perintah berikut untuk membuat frontend:

```bash
pnpm create next-app frontend --disable-git
```

Saat muncul pilihan konfigurasi, pilih **Yes, use recommended defaults**. Setelah proses pembuatan selesai, jalankan frontend:

```bash
cd frontend
pnpm dev
```

Buka [http://localhost:3000](http://localhost:3000). Jika halaman Next.js tampil, frontend berhasil dijalankan.

Tekan `Ctrl+C` di terminal untuk menghentikan server. Setelah itu, kembali ke root project:

```bash
cd ..
```

`create-next-app` memasang dependensi secara otomatis. Versinya dikunci melalui `pnpm-lock.yaml`. Commit file tersebut, tetapi jangan commit folder `node_modules/`.

## 5. Menyiapkan Backend Go

Pastikan server frontend telah dihentikan dan terminal telah kembali ke root project.

**Lokasi awal:** root project `lbe-alpro/`.

```bash
mkdir backend
cd backend
go mod init backend
```

Karena perintah dijalankan di dalam folder `backend`, Go Module juga diberi nama `backend`. Perintah tersebut membuat file `go.mod`.

Tambahkan dependensi awal backend:

```bash
go get github.com/gin-gonic/gin
go get gorm.io/gorm
go get gorm.io/driver/postgres
```

Dependensi akan dicatat dalam `go.mod` dan `go.sum`. Kedua file tersebut perlu di-commit. Jalankan `go mod tidy` setelah kode backend mulai mengimpor dependensi tersebut.

Kembali ke root project setelah selesai:

```bash
cd ..
```

Backend belum dapat dijalankan dengan `go run .` karena file `main.go` belum dibuat. Kode backend akan ditambahkan pada materi backend.

## 6. Membuat Database PostgreSQL

### 6.1 Windows

Buka **SQL Shell (psql)** dan login menggunakan password yang dibuat saat instalasi.

### 6.2 Ubuntu/Debian

Masuk sebagai user PostgreSQL bawaan agar tidak terkena masalah *peer authentication*:

```bash
sudo -u postgres psql
```

Tetapkan password lokal untuk role `postgres`. Saat diminta, pilih password sendiri dan jangan membagikannya.

```sql
\password postgres
```

### 6.3 Membuat Database

Setelah prompt PostgreSQL tampil, jalankan perintah SQL berikut:

```sql
CREATE DATABASE project_db;
\l
\q
```

Perintah `\l` menampilkan daftar database dan `\q` keluar dari PostgreSQL. Nama `project_db` dapat diganti sesuai nama project.

Setelah menjalankan `\q`, prompt PostgreSQL akan tertutup. Jalankan perintah Git berikutnya melalui PowerShell atau Terminal Visual Studio Code, bukan melalui prompt PostgreSQL.

## 7. Git dan GitHub

Bagian ini menggunakan skenario **membuat project baru di komputer, lalu menghubungkannya ke repository GitHub kosong**.

### 7.1 Membuat File Awal

Pada panel **Explorer** di Visual Studio Code, buat empat file berikut di root project:

- `.gitignore`
- `.env`
- `.env.example`
- `README.md`

#### `.gitignore`

Isi `.gitignore` dengan:

```gitignore
# Frontend
frontend/node_modules/
frontend/.next/
frontend/out/

# Backend build dan coverage
backend/bin/
backend/coverage.out

# Environment
.env
.env.*
!.env.example

# OS
.DS_Store
Thumbs.db
```

Arahkan hasil build Go ke folder `backend/bin/` agar file binary tidak masuk ke repository.

#### `.env.example` dan `.env`

Simpan kredensial database melalui environment variable, bukan langsung di kode sumber. Isi `.env.example` dengan:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=
DB_NAME=project_db
```

Buka `.env`, tempel isi yang sama, lalu isi `DB_PASSWORD` dengan password PostgreSQL pribadi yang dibuat saat instalasi atau melalui perintah `\password postgres`. Jangan menuliskan password tersebut di `.env.example`.

File `.env` tidak boleh di-commit. Go juga tidak membaca file `.env` secara otomatis; mekanisme pembacaannya akan dikonfigurasi pada materi backend.

#### `README.md`

Isi `README.md` dengan informasi awal project:

```markdown
# LBE Alpro

Project latihan full-stack menggunakan Next.js, Go, dan PostgreSQL.
```

### 7.2 Membuat Repository Git Lokal

**Lokasi:** root project `lbe-alpro/`.

```bash
git init
git status
git add .
git commit -m "chore: initialize project"
git branch -M main
```

### 7.3 Menghubungkan Project ke GitHub

1. Buka halaman pembuatan repository GitHub [di sini](https://github.com/new).
2. Login ke GitHub jika diminta.
3. Isi **Repository name** dengan `lbe-alpro`.
4. Pilih **Public** atau **Private**.
5. Jangan centang **Add a README file** dan jangan tambahkan `.gitignore` atau lisensi karena file tersebut sudah dibuat di komputer.
6. Klik **Create repository**.
7. Pada bagian **Quick setup**, pilih **HTTPS**, lalu salin URL repository.
8. Kembali ke terminal pada root project.
9. Ketik `git remote add origin`, tambahkan satu spasi, tempel URL yang telah disalin, lalu tekan `Enter`.
10. Jalankan:

```bash
git push -u origin main
```

Jika jendela browser terbuka, login ke GitHub lalu izinkan Git Credential Manager mengakses akun Anda.

Jika browser tidak terbuka dan terminal meminta password, GitHub tidak menerima password akun untuk operasi Git melalui HTTPS. Gunakan personal access token:

1. Buka halaman pembuatan token [di sini](https://github.com/settings/personal-access-tokens/new).
2. Isi **Token name** dengan `LBE Git` dan pilih masa berlaku token.
3. Pada **Repository access**, pilih **Only select repositories**, lalu pilih `lbe-alpro`.
4. Pada **Repository permissions**, ubah **Contents** menjadi **Read and write**.
5. Klik **Generate token**, lalu segera salin token yang muncul.
6. Kembali ke terminal. Masukkan username GitHub ketika diminta.
7. Saat diminta password, tempel token tersebut. Karakter token mungkin tidak terlihat ketika ditempel, tetapi tetap terbaca oleh terminal.

Jangan membagikan token atau menuliskannya di dalam project.

Periksa koneksi remote dan status repository:

```bash
git remote -v
git status
```

### 7.4 Basic Git Workflow

| Perintah | Kegunaan |
| --- | --- |
| `git pull` | Mengambil dan mengintegrasikan perubahan terbaru dari remote ke branch lokal |
| `git status` | Melihat status dan perubahan pada repository |
| `git add .` | Memasukkan perubahan ke staging area sebelum commit |
| `git commit -m "pesan"` | Menyimpan perubahan ke repository lokal |
| `git push` | Mengirim commit lokal ke remote repository |

**Staging area** adalah tempat sementara untuk memilih perubahan yang akan dimasukkan ke commit.

```bash
git pull
git status
git add .
git commit -m "docs: update project documentation"
git push
```

`git pull` menyinkronkan branch lokal dengan perubahan terbaru dari remote. `git push` mengirim commit lokal ke remote.

## 8. Struktur Akhir Project

Struktur berikut disederhanakan dan hanya menampilkan file utama:

```text
lbe-alpro/
├── frontend/
│   ├── app/
│   ├── package.json
│   └── pnpm-lock.yaml
├── backend/
│   ├── go.mod
│   └── go.sum
├── .env
├── .env.example
├── .gitignore
└── README.md
```

## 9. Checklist

### Harus Berhasil pada Materi Ini

- [ ] Node.js `24.x`, pnpm `11.x`, Go, PostgreSQL, dan Git berhasil terinstal
- [ ] Frontend Next.js berhasil dibuat dan dibuka melalui browser
- [ ] Go Module dan dependensi awal backend berhasil disiapkan
- [ ] Database `project_db` berhasil dibuat
- [ ] Bruno atau Postman berhasil diinstal dan dibuka
- [ ] `.gitignore`, `.env`, `.env.example`, dan `README.md` tersedia di root project
- [ ] `.env`, `node_modules/`, dan hasil build tidak masuk ke repository
- [ ] Repository lokal terhubung ke GitHub dan berhasil di-push

### Akan Dilakukan pada Materi Berikutnya

- [ ] Membuat dan menjalankan kode backend
- [ ] Mengonfigurasi Swagger
- [ ] Menguji endpoint melalui Bruno atau Postman
- [ ] Menghubungkan frontend dengan backend

---

[Kembali ke Home](Home)