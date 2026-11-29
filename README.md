# Antrian Bengkel

[![CI](https://github.com/hawalinajwan/app-bengkel/actions/workflows/ci.yml/badge.svg)](https://github.com/hawalinajwan/app-bengkel/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/hawalinajwan/app-bengkel)](https://github.com/hawalinajwan/app-bengkel/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Aplikasi antrian dan servis bengkel mobil. Kasir mendaftarkan mobil yang datang, mekanik mengerjakan order berisi jasa dan sparepart, lalu kasir menagih. Pelanggan bisa booking slot dari rumah, mengunggah bukti DP, dan memantau progres servis lewat kode pelacakan atau QR.

Backend Laravel 12 sebagai REST API dengan Sanctum, frontend Vue 3 + Vite dengan Tailwind CSS 4. Data pengembangan disimpan di MySQL XAMPP, pengujian memakai SQLite in-memory.

![Landing page](docs/screenshots/landing.png)

## Fitur

### Panel staf

Papan antrian harian dengan empat kolom status (menunggu, dikerjakan, selesai, dibayar), pemilih tanggal, dan penanda order yang masih tertinggal dari hari sebelumnya. Pendaftaran walk-in cukup satu layar: pelanggan (baru atau lama), kendaraan, dan keluhan sekaligus.

Order dikerjakan dengan menugaskan mekanik, menambah jasa dan sparepart (stok langsung berkurang), dan menulis catatan kondisi kendaraan yang bisa dilihat pelanggan. Pembayaran tunai, transfer, atau QRIS, lengkap dengan kembalian dan struk cetak. Dashboard menampilkan kas hari ini, tagihan yang belum dibayar, order yang perlu ditindak, dan stok menipis.

Master data pelanggan, kendaraan, mekanik, jasa, dan sparepart juga tersedia, termasuk riwayat servis per kendaraan.

### Portal pelanggan, tanpa login

Landing publik memuat layanan, tarif, dan sisa slot besok. Booking per jam dibatasi kapasitas slot, lalu pelanggan mengunggah bukti DP transfer atau QRIS. Setelah servis berjalan, progres bisa dilacak dengan kode atau QR: status, linimasa, estimasi selesai, dan notifikasi browser.

### Aturan yang dijaga di backend

Nomor antrian harian berurutan dan kode pelacakan unik 8 karakter. Stok serta total order dihitung di dalam transaksi database dengan row lock, jadi dua kasir yang menekan tombol bersamaan tidak bisa menjual stok yang sama. Setiap perpindahan status tercatat di `work_order_status_logs`. Booking harus DP dulu sebelum dikonfirmasi, dan saat check-in DP itu masuk sebagai pembayaran awal sehingga kasir hanya menagih sisanya. Endpoint publik memakai resource terbatas: tanpa nama, telepon, email, mekanik, atau id numerik, dan plat nomor disamarkan.

## Tangkapan layar

| Papan antrian | Dashboard |
|---|---|
| ![Papan antrian](docs/screenshots/board.png) | ![Dashboard](docs/screenshots/dashboard.png) |

| Booking pelanggan | Status pelacakan |
|---|---|
| ![Booking](docs/screenshots/booking.png) | ![Pelacakan](docs/screenshots/track.png) |

Verifikasi DP oleh staf:

![Daftar booking](docs/screenshots/bookings.png)

## Susunan

```
Vue 3 (Vite, Pinia, Vue Router, Tailwind)
        │  Axios + Bearer token Sanctum
        ▼
Laravel 12 REST API
        │
        ├── FormRequest  validasi
        ├── Controller   memanggil service, mengembalikan resource
        ├── Service      aturan bisnis & transaksi database
        └── MySQL (pengembangan), SQLite in-memory (pengujian)
```

Aturan bisnis hanya ada di `app/Services`. Controller tidak menghitung total, tidak menyentuh stok, dan tidak mengubah status sendiri; frontend cuma menampilkan hasil dan meneruskan pesan error 422 apa adanya.

Tiga service utama: `WorkOrderService` (antrian, stok, status, pembayaran), `BookingService` (slot, DP, check-in), dan `NotificationService` (email dan log notifikasi).

Database berisi 13 tabel aplikasi. Yang paling sering dibuka: `work_orders`, `bookings`, `payments`, `work_order_status_logs`.

## Menjalankan di lokal

Butuh PHP 8.2+, Composer, Node.js 22+, dan MySQL. Saya mengembangkan dan mendemokan proyek ini dengan MySQL bawaan XAMPP di macOS, jadi langkah di bawah mengikuti itu. Kalau MySQL-mu beda (misalnya lewat Homebrew atau Laragon), sesuaikan bagian koneksi di `.env`.

Nyalakan MySQL di `manager-osx.app`, lalu:

```bash
cd backend
cp .env.example .env
composer install
php artisan key:generate
mysql -uroot -e "CREATE DATABASE IF NOT EXISTS bengkel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
php artisan migrate:fresh --seed
php artisan serve
```

Backend jalan di `http://127.0.0.1:8000`. Di terminal lain:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Frontend di `http://localhost:5173`. Halaman `/` untuk publik, panel staf di `/dashboard` setelah login.

Seeder mengisi booking untuk hari ini, besok, dan lusa, jadi data demo tidak pernah kosong. Kalau tidak mau seed ulang, dump siap pakai ada di `backend/database/dumps/demo-2hari.sql` (`mysql -uroot bengkel < database/dumps/demo-2hari.sql`), tapi tanggalnya ikut tanggal dump dibuat. Untuk demo di hari lain, pakai `migrate:fresh --seed`.

## Catatan yang sempat bikin repot

- Dev server frontend dikunci ke port 5173 lewat `strictPort`. Tanpa itu Vite pindah ke 5174 kalau port sibuk, dan backend menolak request-nya karena origin tidak ada di `FRONTEND_URL`. Kalau kamu butuh port lain, tambahkan origin barunya ke variabel itu.
- `php artisan db:show` gagal di MariaDB bawaan XAMPP (`performance_schema.session_status` tidak ada). Itu batasan MariaDB-nya, bukan aplikasi. Pakai phpMyAdmin atau `mysql -uroot bengkel` untuk melihat isi database.
- `curl` tanpa header `Accept: application/json` ke endpoint ber-token akan membalas 500, karena Laravel mencoba redirect ke route `login` yang memang tidak ada di API murni. Axios selalu mengirim header itu, jadi aplikasi tidak terpengaruh.
- Email tidak benar-benar terkirim selama `MAIL_MAILER=log`. Isinya masuk `storage/logs` dan tabel `notification_logs`, cukup untuk demo.
- Folder `tests/Unit` sengaja diberi `.gitkeep`. Kalau kosong dan tidak ikut git, PHPUnit menolak jalan di CI.

## Akun demo

| Peran | Email | Kata sandi |
|---|---|---|
| Admin | `admin@bengkel.test` | `password` |
| Kasir | `kasir1@bengkel.test` | `password` |
| Kasir | `kasir2@bengkel.test` | `password` |

Kode contoh: `TRACK234` (pelacakan order), `BKNG2345` (booking besok), `LUSA2345` (booking lusa).

## Pengujian

```bash
cd backend && php artisan test        # 49 test, 233 assertion
cd frontend && npm run build
```

Test memakai SQLite in-memory lewat `phpunit.xml`, jadi data demo tidak tersentuh. Isinya mencakup aturan antrian dan stok, transisi status, pembayaran, booking dan DP, akses per role, serta keamanan respons endpoint publik.

Format kode: Pint untuk PHP (`backend/vendor/bin/pint`), Prettier untuk Vue dan JS (`cd frontend && npm run format`). Keduanya plus test dan build dijalankan di GitHub Actions pada setiap push ke `main`.

## Struktur

```
backend/
  app/Http/Controllers/Api/   endpoint staf dan publik
  app/Http/Resources/         bentuk respons, termasuk Public*Resource
  app/Services/               aturan bisnis
  app/Models/                 model Eloquent
  database/migrations/        skema 13 tabel
  database/seeders/           data demo
  tests/Feature/              pengujian alur API
frontend/
  src/views/                  halaman staf
  src/views/public/           landing, booking, pelacakan
  src/components/             komponen bersama
  src/assets/tailwind.css     token warna
docs/
  ASUMSI.md                   keputusan yang tidak diatur spesifikasi
  screenshots/                gambar untuk README
```

## Dokumentasi lain

- [API.md](API.md) daftar endpoint dan contoh payload
- [DEMO.md](DEMO.md) skenario demo 10 menit
- [docs/ASUMSI.md](docs/ASUMSI.md) asumsi dan alasan di baliknya
- [Perencanaan_Proyek_Aplikasi_Antrian_Bengkel.md](Perencanaan_Proyek_Aplikasi_Antrian_Bengkel.md) spesifikasi proyek
- [CONTRIBUTING.md](CONTRIBUTING.md) cara menyiapkan lingkungan dan aturan yang dijaga

MIT, lihat [LICENSE](LICENSE).
