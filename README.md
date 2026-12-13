# Sudut Biru POS

Sudut Biru POS merupakan aplikasi Point of Sale (POS) berbasis web yang dirancang untuk membantu operasional satu outlet kafe di Pondok Labu. Aplikasi menyediakan dua ruang kerja, yaitu admin untuk mengelola dan memantau usaha serta kasir untuk mencatat transaksi penjualan.

Repository ini mencakup frontend dan backend dalam satu proyek. Frontend menangani antarmuka dan interaksi pengguna, sedangkan backend menyediakan REST API, autentikasi, aturan bisnis, serta pengelolaan data menggunakan MySQL/MariaDB.

## Tujuan Aplikasi

- Mempermudah pencatatan transaksi dan pengelolaan shift kasir.
- Memusatkan pengelolaan menu, persediaan, dan akun kasir.
- Membantu admin memantau penjualan dan penggunaan bahan baku.
- Menyediakan laporan berdasarkan data transaksi yang tersimpan.

## Pengguna dan Hak Akses

| Peran | Hak akses utama                                                                    |
| ----- | ---------------------------------------------------------------------------------- |
| Admin | Dashboard, master menu, persediaan, laporan, kelola staf, dan profil.              |
| Kasir | Shift, katalog menu, keranjang, transaksi, pembayaran, struk, riwayat, dan profil. |

Aplikasi tidak menyediakan registrasi publik. Akun kasir dibuat oleh admin melalui halaman Kelola Staf, sedangkan akun admin awal disiapkan melalui database.

## Fitur Aplikasi

### Autentikasi

- Login menggunakan username dan kata sandi melalui satu halaman login.
- Pemeriksaan sesi dan hak akses berdasarkan peran yang tersimpan pada database.
- Pengalihan pengguna ke halaman admin atau kasir sesuai peran akun.
- Loading screen dengan animasi CSS.
- Penggantian kata sandi awal apabila diwajibkan oleh backend.
- Pemulihan kata sandi melalui tautan yang dikirimkan ke email.
- Logout.

### Admin

- **Dashboard:** ringkasan omzet, jumlah pesanan, menu terlaris, tren penjualan, dan penjualan per kasir.
- **Master Menu:** pencarian, filter kategori, tambah dan edit menu, unggah foto, serta pengaturan status aktif menu. Backend mendukung pengelolaan resep ketika menu ditambahkan.
- **Stok & Pemakaian:** pemantauan persediaan, status stok, dan riwayat pemakaian bahan. Backend juga menyediakan pencatatan bahan dan restock.
- **Laporan:** rekap penjualan bulanan dan unduh laporan PDF.
- **Kelola Staf:** tambah dan edit akun kasir, pengaturan status akun, serta reset kata sandi sementara.
- **Profil Saya:** menampilkan identitas akun admin yang sedang login.

Menu yang dinonaktifkan tidak lagi ditawarkan kepada kasir, tetapi data historisnya tetap dipertahankan melalui mekanisme soft delete.

### Kasir

- Membuka dan menutup shift.
- Menampilkan katalog dan ketersediaan menu berdasarkan data backend.
- Mengelola keranjang, jumlah pesanan, dan pilihan menu.
- Memvalidasi keranjang sebelum checkout.
- Membuat transaksi dan mengonfirmasi pembayaran.
- Menampilkan dan mencetak struk transaksi lunas.
- Melihat riwayat shift dan transaksi.
- Menampilkan profil akun kasir yang sedang login.

## Teknologi yang Digunakan

| Bagian             | Teknologi                     | Kegunaan                                        |
| ------------------ | ----------------------------- | ----------------------------------------------- |
| Frontend           | HTML5, CSS, Bootstrap 5       | Struktur, tampilan, dan layout responsif.       |
| Frontend           | JavaScript, Fetch API         | Interaksi, validasi, dan komunikasi dengan API. |
| Frontend           | Chart.js                      | Visualisasi grafik penjualan.                   |
| Frontend           | Font Awesome, Bootstrap Icons | Ikon antarmuka.                                 |
| Backend            | PHP native, PDO               | REST API, aturan bisnis, dan akses database.    |
| Database           | MySQL/MariaDB                 | Penyimpanan data aplikasi.                      |
| Dependensi backend | Composer                      | Pengelolaan pustaka PHP.                        |
| Email              | PHPMailer                     | Pengiriman email pemulihan kata sandi.          |
| Laporan            | Dompdf                        | Pembuatan laporan PDF.                          |
| Desain             | Figma                         | Perancangan UI/UX dan prototipe.                |

Sebagian pustaka, ikon, dan font frontend dimuat melalui CDN sehingga membutuhkan koneksi internet.

## Struktur Repository

```text
Sudut-Biru-POS/
├── sudut-biru-fe/
│   ├── admin/
│   │   ├── dashboard-admin.html
│   │   ├── master-menu.html
│   │   ├── stok-restock.html
│   │   ├── laporan.html
│   │   ├── kelola-staf.html
│   │   └── profil.html
│   ├── kasir/
│   │   ├── kasir.html
│   │   ├── riwayat-shift.html
│   │   └── profil.html
│   ├── assets/
│   ├── css/
│   ├── js/
│   │   ├── admin/
│   │   ├── kasir/
│   │   ├── config.js
│   │   ├── api.js
│   │   ├── auth.js
│   │   └── login.js
│   ├── login.html
│   ├── loading.html
│   ├── lupa-sandi.html
│   ├── reset-sandi.html
│   └── ganti-sandi-awal.html
├── pos-sudut-biru-be/
│   ├── api/
│   ├── config/
│   ├── helpers/
│   ├── database/
│   │   ├── schema.sql
│   │   └── seed.sql
│   ├── uploads/
│   │   └── menus/
│   ├── bootstrap.php
│   ├── composer.json
│   ├── composer.lock
│   ├── .env.example
│   └── API_CONTRACT.md
├── .gitignore
└── README.md
```

Folder `vendor/` pada backend dibuat ketika dependensi dipasang melalui Composer.

## Menjalankan Aplikasi Secara Lokal

### 1. Persiapan

Siapkan Git, XAMPP (Apache dan MySQL/MariaDB), Composer, PHP 8 yang kompatibel dengan `composer.lock`, serta browser modern. Aktifkan Apache dan MySQL melalui XAMPP.

### 2. Clone Repository

Buka terminal pada folder `htdocs` XAMPP. Sesuaikan lokasinya dengan komputer masing-masing.

Windows (PowerShell):

```powershell
cd C:\xampp\htdocs
```

macOS:

```bash
cd /Applications/XAMPP/xamppfiles/htdocs
```

Clone repository gabungan. Ganti `URL_REPOSITORY_GABUNGAN` dengan URL GitHub proyek yang baru.

```bash
git clone URL_REPOSITORY_GABUNGAN Sudut-Biru-POS
cd Sudut-Biru-POS/pos-sudut-biru-be
composer install
composer check-platform-reqs
```

### 3. Konfigurasi Backend

Salin `.env.example` menjadi `.env` di folder backend.

Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

macOS/Linux:

```bash
cp .env.example .env
```

Sesuaikan konfigurasi `.env` dengan struktur repository gabungan:

```dotenv
APP_ENV=local
APP_URL=http://localhost/Sudut-Biru-POS/pos-sudut-biru-be
FRONTEND_URL=http://localhost/Sudut-Biru-POS/sudut-biru-fe
FE_ORIGIN=http://localhost
RESET_PASSWORD_URL=http://localhost/Sudut-Biru-POS/sudut-biru-fe/reset-sandi.html

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=sudut_biru_pos
DB_USER=root
DB_PASS=
```

Gunakan port MySQL yang sesuai, misalnya `3306` atau `3308`. Lengkapi pengaturan lain berdasarkan `.env.example`, termasuk konfigurasi SMTP `MAIL_*` untuk fitur pemulihan kata sandi.

Jangan memasukkan file `.env`, kredensial database, atau kredensial SMTP ke repository. Pada hosting, gunakan konfigurasi dan kredensial tersendiri.

### 4. Persiapan Database

1. Buka phpMyAdmin melalui `http://localhost/phpmyadmin/`.
2. Untuk instalasi baru, impor [schema.sql](pos-sudut-biru-be/database/schema.sql).
3. Impor [seed.sql](pos-sudut-biru-be/database/seed.sql) untuk mengisi data awal.

Kedua skrip merujuk pada database `sudut_biru_pos`. Jika database sudah berisi data, buat backup dan tinjau perubahan SQL terlebih dahulu. Jangan mengimpor ulang schema atau seed tanpa memeriksa dampaknya terhadap data yang sudah ada.

Perintah `git pull` memperbarui kode, bukan isi database.

### 5. Konfigurasi API Frontend

Buka file `sudut-biru-fe/js/config.js` dan sesuaikan nilai `API_BASE_URL`:

```javascript
const API_BASE_URL = "/Sudut-Biru-POS/pos-sudut-biru-be/api";
```

Contoh tersebut berlaku ketika repository berada di dalam folder `Sudut-Biru-POS` pada `htdocs` dan frontend serta backend menggunakan origin yang sama. Sesuaikan alamat API jika struktur folder atau lingkungan hosting berbeda.

### 6. Menjalankan Aplikasi

Periksa koneksi backend dan database melalui:

```text
http://localhost/Sudut-Biru-POS/pos-sudut-biru-be/api/health.php
```

Jika respons JSON menunjukkan status `success`, buka halaman login:

```text
http://localhost/Sudut-Biru-POS/sudut-biru-fe/login.html
```

Frontend tidak membutuhkan proses build npm. Jalankan aplikasi melalui server web, bukan dengan membuka file HTML menggunakan `file://`.

## Akun Uji Lokal

| Peran | Username         |
| ----- | ---------------- |
| Admin | `feylisha.admin` |
| Kasir | `dimas.kasir`    |
| Kasir | `falisha.kasir`  |

Gunakan kata sandi uji yang tercantum pada komentar bagian `USERS` di [seed.sql](pos-sudut-biru-be/database/seed.sql). Akun tersebut ditujukan untuk pengujian lokal. Gunakan kredensial yang berbeda dan aman pada hosting.

## Arsitektur dan Integrasi Sistem

```text
Pengguna (Admin / Kasir)
          |
          v
Frontend (HTML, CSS, JavaScript)
          |
          | HTTP / Fetch API / JSON
          v
Backend (PHP REST API)
          |
          | PDO
          v
Database (MySQL / MariaDB)
```

Frontend admin dan kasir menggunakan API dan database yang sama sehingga transaksi penjualan dapat digunakan sebagai sumber data dashboard, laporan, dan persediaan.

Backend membuat sesi setelah autentikasi berhasil. Frontend mengirim cookie sesi melalui `credentials: 'include'` dan dapat memanggil `GET /api/auth/check-session.php` untuk memeriksa pengguna aktif serta token CSRF. Operasi yang membutuhkan perlindungan CSRF mengirim token melalui header `X-CSRF-Token`.

Halaman admin yang menggunakan polling melakukan pembaruan data sekitar lima detik saat halaman aktif. Waktu pembaruan dapat dipengaruhi jaringan, durasi permintaan API, dan interaksi pengguna.

### Alur Transaksi Kasir

1. Kasir login dan membuka shift.
2. Kasir memilih menu yang tersedia dan mengatur keranjang.
3. Backend memvalidasi keranjang melalui `validate-cart.php`.
4. Checkout melalui `checkout.php` mencatat transaksi dengan status `menunggu_pembayaran`.
5. Kasir mengonfirmasi pembayaran melalui `confirm-payment.php`.
6. Backend memvalidasi ulang stok, mencatat pelunasan, mengurangi stok berdasarkan resep, dan mencatat mutasi dalam satu transaksi database.
7. Struk transaksi lunas dapat ditampilkan dan dicetak.
8. Data transaksi digunakan untuk memperbarui dashboard dan laporan admin.

Ketersediaan menu mempertimbangkan status aktif menu, resep, dan stok bahan. Kebutuhan bahan mengikuti takaran resep, jumlah pesanan, serta pilihan gula atau es yang berlaku. Pesanan yang dibatalkan sebelum pembayaran tidak mengurangi stok.

Dokumentasi endpoint, metode HTTP, dan payload tersedia pada [Kontrak REST API](pos-sudut-biru-be/API_CONTRACT.md).

## Pengujian Manual

| Modul           | Skenario pengujian                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------ |
| Autentikasi     | Akun valid berhasil login, akun tidak valid ditolak, dan pengalihan sesuai peran.                      |
| Hak akses       | Admin dan kasir hanya dapat mengakses fitur sesuai peran masing-masing.                                |
| Master Menu     | Tambah, cari, filter, edit, unggah foto, nonaktifkan, dan aktifkan kembali menu.                       |
| Persediaan      | Periksa stok, riwayat pemakaian, dan mutasi setelah restock melalui fitur atau endpoint yang tersedia. |
| Shift           | Buka dan tutup shift kasir.                                                                            |
| Transaksi       | Validasi keranjang, checkout, konfirmasi pembayaran, dan cetak struk.                                  |
| Pembatalan      | Batalkan pesanan yang menunggu pembayaran dan pastikan stok tidak berkurang.                           |
| Integrasi       | Transaksi lunas tercermin pada dashboard, laporan, dan persediaan.                                     |
| Laporan         | Pilih bulan, unduh PDF, dan periksa kesesuaian rekap.                                                  |
| Kelola Staf     | Tambah/edit akun, ubah status akun, dan reset kata sandi sementara.                                    |
| Profil          | Identitas sesuai dengan akun yang sedang login.                                                        |
| Pemulihan Sandi | Email diterima dan tautan reset dapat digunakan.                                                       |
| Responsivitas   | Antarmuka dapat digunakan pada desktop dan layar kecil.                                                |

Tabel tersebut merupakan panduan pengujian, bukan pernyataan bahwa semua skenario telah berhasil pada setiap lingkungan. Hasil pengujian aktual dicatat pada laporan proyek.

## Batasan Implementasi

- Sistem dirancang untuk satu outlet kafe.
- Pembayaran QRIS masih berupa simulasi dan belum terintegrasi dengan payment gateway.
- Halaman stok frontend berfokus pada pemantauan persediaan dan riwayat pemakaian.
- Menu aktif belum tentu tersedia jika stok atau resep tidak memenuhi kebutuhan transaksi.
- Pengiriman email pemulihan bergantung pada konfigurasi SMTP dan dukungan lingkungan hosting.
- Identitas pada halaman profil bersifat baca saja.
- Frontend admin dan kasir harus menggunakan backend dan database yang sama agar data terintegrasi.

## Pemecahan Masalah

| Masalah                      | Hal yang perlu diperiksa                                                                  |
| ---------------------------- | ----------------------------------------------------------------------------------------- |
| API 404                      | Lokasi folder backend dan konfigurasi `API_BASE_URL`.                                     |
| Koneksi database gagal       | Status MySQL, host, port, dan kredensial `.env`.                                          |
| Login gagal                  | Username, kata sandi, status akun, peran, dan sesi pengguna.                              |
| Menu tidak dapat dipilih     | Status shift, menu, resep, stok, dan respons API.                                         |
| Tampilan tidak diperbarui    | Pastikan file telah disimpan atau diunggah, lalu lakukan hard refresh dengan `Ctrl + F5`. |
| Data admin dan kasir berbeda | Pastikan kedua halaman menggunakan backend dan database yang sama.                        |
| Email tidak diterima         | Konfigurasi SMTP, folder spam, log backend, dan dukungan hosting.                         |
| Unduh PDF gagal              | Dependensi Composer, Dompdf, dan respons endpoint laporan.                                |

## Pembagian Tanggung Jawab Pengembangan

| Bagian         | Tanggung jawab                                                                          |
| -------------- | --------------------------------------------------------------------------------------- |
| Frontend Admin | Antarmuka admin, interaksi halaman, dan integrasi API admin serta autentikasi frontend. |
| Frontend Kasir | Antarmuka kasir, shift, keranjang, transaksi, struk, riwayat, dan integrasi API kasir.  |
| Backend        | REST API, autentikasi dan otorisasi server, database, serta aturan bisnis.              |

Rincian anggota dan kontribusi masing-masing dicantumkan dalam laporan kelompok berdasarkan pekerjaan aktual.

## Referensi dan Atribusi

- [Desain UI/UX — Figma](https://www.figma.com/design/XU8aTH6O6fEzbGLN5UfZYv/POS-Kasir)
- [Bootstrap](https://getbootstrap.com/)
- [Chart.js](https://www.chartjs.org/)
- [Font Awesome](https://fontawesome.com/)
- [Bootstrap Icons](https://icons.getbootstrap.com/)
- [PHP](https://www.php.net/)
- [Composer](https://getcomposer.org/)
- [PHPMailer](https://github.com/PHPMailer/PHPMailer)
- [Dompdf](https://github.com/dompdf/dompdf)

---

Sudut Biru POS — Aplikasi Point of Sale berbasis web.
