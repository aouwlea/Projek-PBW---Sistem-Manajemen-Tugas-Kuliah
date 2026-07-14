# SIMATUGAS — Sistem Manajemen Tugas Mahasiswa & Dosen

Aplikasi web sederhana untuk mengelola tugas kuliah, dibuat sebagai proyek tugas mata kuliah
Pemrograman Berbasis Web (Semester 4). Ada dua sisi login yang terpisah: **Mahasiswa** dan **Dosen**.

## 🧱 Teknologi yang digunakan
- **Frontend**: HTML, CSS (custom, tema ungu-putih), JavaScript (Vanilla JS + Fetch API)
- **Backend**: PHP native (tanpa framework)
- **Database**: MySQL (PDO)
- **Komunikasi Frontend-Backend**: REST-API sederhana berbasis PHP yang mengembalikan **JSON**

## 📁 Struktur Folder
```
simatugas/
├── api/                    -> semua endpoint API (mengembalikan JSON)
│   ├── auth/                (login & register mahasiswa/dosen)
│   ├── mahasiswa/            (checklist, submit tugas)
│   └── dosen/                (buat tugas, upload materi, nilai, reminder)
├── assets/
│   ├── css/style.css         (semua styling)
│   └── js/                   (auth.js, mahasiswa.js, dosen.js, common.js)
├── config/database.php      -> konfigurasi koneksi database (PDO)
├── includes/functions.php   -> kumpulan fungsi bantuan (session, helper, dll)
├── database/schema.sql      -> struktur tabel + data contoh
├── uploads/                 -> tempat penyimpanan file materi & tugas yang diunggah
├── index.php                -> halaman pemilihan login (mahasiswa / dosen)
├── login_mahasiswa.php / register_mahasiswa.php
├── login_dosen.php / register_dosen.php
├── dashboard_mahasiswa.php  -> daftar mata kuliah yang diambil mahasiswa
├── dashboard_dosen.php      -> daftar mata kuliah yang diampu dosen
├── matkul_mahasiswa.php     -> detail matkul (tugas, materi, checklist pribadi)
└── matkul_dosen.php         -> detail matkul (kelola tugas, materi, nilai, reminder)
```

## ⚙️ Cara Menjalankan (XAMPP / Laragon)

1. **Copy folder** `simatugas` ke dalam folder `htdocs` (XAMPP) atau `www` (Laragon).
2. **Buat database** melalui phpMyAdmin, lalu import file `database/schema.sql`.
   File ini akan otomatis membuat database `db_simatugas` beserta seluruh tabel dan data contoh.
3. Buka `config/database.php`, sesuaikan `DB_USER` dan `DB_PASS` jika perlu (default: user `root`, password kosong, sesuai default XAMPP/Laragon).
4. Pastikan folder `uploads/materi` dan `uploads/pengumpulan` bisa ditulisi (writable) oleh server.
5. Jalankan Apache & MySQL, lalu buka di browser: `http://localhost/simatugas/`

## 🔑 Akun Contoh (Data Dummy)
Password semua akun contoh di bawah: **123456**

| Peran      | Username Login | Password |
|------------|-----------------|----------|
| Mahasiswa  | NPM: `21051001` | 123456   |
| Dosen      | NIP: `198501012010011001` | 123456 |

Atau silakan buat akun baru sendiri lewat menu "Daftar Akun" di masing-masing sisi login.

## ✨ Fitur Utama

### Sisi Mahasiswa
- Login menggunakan **NPM** + password
- Daftar akun baru: nama, NPM, kelas, jurusan/prodi, semester, email gmail, no HP, password, serta memilih mata kuliah yang diambil
- Dashboard menampilkan mata kuliah yang diambil dalam bentuk kartu (tanpa perlu input kode kelas)
- Per mata kuliah dapat: melihat tugas, melihat materi, mengumpulkan tugas (upload file + catatan), melihat nilai
- **Checklist to-do pribadi** untuk menandai tugas yang sudah dikerjakan (fitur ini hanya ada di sisi mahasiswa)

### Sisi Dosen
- Login menggunakan **NIP** + password
- Daftar akun baru: nama, NIP, email, no HP, password, serta mata kuliah yang diajar
- Dashboard menampilkan mata kuliah yang diampu
- Per mata kuliah dapat: membuat tugas & menentukan tenggat, mengunggah materi, melihat siapa saja yang sudah/belum mengumpulkan, memberi nilai, serta mengirim pengingat ke mahasiswa yang belum mengumpulkan tugas

## 📝 Catatan
Proyek ini dibuat dengan tingkat kompleksitas menengah (level tugas kuliah semester 4),
menggunakan PHP native dan query PDO langsung tanpa framework, agar mudah dipahami alurnya.
