# Praktikum Basis Data - CRUD Sistem Informasi Perpustakaan (Python Flask)

Aplikasi web CRUD sederhana untuk pengelolaan perpustakaan menggunakan **Python (Flask)** dan **MySQL** sesuai studi kasus praktikum Basis Data.

## Fitur Utama
- **Modul Buku**: Menampilkan daftar buku, pencarian berdasarkan judul/pengarang, tambah buku baru, ubah data buku (ID terkunci), dan hapus buku (dengan proteksi foreign key jika masih ada riwayat peminjaman).
- **Modul Peminjaman**: Menampilkan transaksi peminjaman dengan `INNER JOIN`, filter status (`dipinjam` / `kembali`), penanda keterlambatan (> 7 hari), pencatatan peminjaman baru (otomatis mengurangi stok buku dalam transaksi database), pengembalian buku, dan penghapusan transaksi.

## Cara Menjalankan Aplikasi
1. Nyalakan **Apache** dan **MySQL** di XAMPP.
2. Buka `http://localhost/phpmyadmin/` dan import file `db_perpustakaan.sql`.
3. Buka terminal di folder project, lalu buat dan aktifkan virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate  # Windows
   # source venv/bin/activate  # macOS/Linux
   ```
4. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
5. Jalankan server:
   ```bash
   python app.py
   ```
6. Buka browser dan akses `http://127.0.0.1:5000`.

## Tangkapan Layar (Screenshot) Aplikasi

### 1. Halaman Daftar Buku (Read)
![Daftar Buku](screenshots/halaman-depan-buku.png)

### 2. Form Tambah / Edit Buku (Create & Update)
![Form Buku](screenshots/halaman-tambah-buku.png)

### 3. Halaman Data Peminjaman (Read with JOIN)
![Daftar Peminjaman](screenshots/halaman-depan-peminjaman.png)

### 4. Form Catat Peminjaman (Create)
![Form Peminjaman](screenshots/halaman-pinjam.png)
