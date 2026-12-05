=================================================================
TASK 10 - IMPLEMENTASI PERANGKAT LUNAK & DATABASE
SISTEM INFORMASI PENYEWAAN IPHONE (iRent)
=================================================================

KELOMPOK 9 - KELAS R7O
1. Airlangga Rizky Saputra (202343501213)
2. Sulthan Zahran (202343501230)
3. Widyastuti (202343501250)

-----------------------------------------------------------------
1. DESKRIPSI SINGKAT APLIKASI
-----------------------------------------------------------------
Aplikasi berbasis web untuk manajemen penyewaan unit iPhone yang
mencakup halaman katalog publik untuk pelanggan serta halaman 
dashboard admin untuk mengelola unit, pesanan, dan data penyewa.

Teknologi yang digunakan:
- Bahasa Pemrograman : PHP (Native), HTML, CSS, JavaScript
- Database           : MySQL (phpMyAdmin)
- Web Server         : Apache (XAMPP)

-----------------------------------------------------------------
2. CARA INSTALASI & MENJALANKAN DI LOCALHOST
-----------------------------------------------------------------
1. Pastikan XAMPP (Apache dan MySQL) sudah dalam keadaan aktif (Start).
2. Salin (copy) folder "sewa_iphone" ke dalam direktori:
   C:\xampp\htdocs\
3. Buka browser dan akses phpMyAdmin di alamat:
   http://localhost/phpmyadmin
4. Buat database baru dengan nama:
   sewa_iphone
5. Pilih database "sewa_iphone" tersebut, masuk ke tab "Import", 
   pilih file "sewa_iphone.sql" yang ada di folder tugas ini, 
   lalu klik tombol "Import" / "Go".
6. Buka tab baru di browser dan akses aplikasi melalui alamat:
   http://localhost/sewa_iphone

-----------------------------------------------------------------
3. AKUN PENGUJIAN (LOGIN ADMIN)
-----------------------------------------------------------------
URL Login : http://localhost/sewa_iphone/login.php (sesuaikan jika beda)
Username  : admin  (ganti sesuai database kamu)
Password  : admin  (ganti sesuai database kamu)
=================================================================