# Kontribusi

Proyek ini awalnya tugas mata kuliah Pemrograman Berbasis Framework, jadi kodenya sengaja dibuat sederhana dan mudah dibaca. Kalau kamu ikut mengubah, jaga gaya yang sudah ada.

## Menyiapkan lingkungan

Ikuti bagian "Menjalankan di lokal" di [README](README.md). Ringkasnya:

```bash
cd backend && composer install && cp .env.example .env && php artisan key:generate
mysql -uroot -e "CREATE DATABASE IF NOT EXISTS bengkel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
php artisan migrate:fresh --seed

cd frontend && npm install && cp .env.example .env && npm run dev
```

## Sebelum commit

Empat perintah ini harus lolos. GitHub Actions menjalankan hal yang sama:

```bash
cd backend && vendor/bin/pint --test && php artisan test
cd frontend && npm run format:check && npm run build
```

Kalau hanya soal format, biarkan tool yang membetulkan: `vendor/bin/pint` di backend, `npm run format` di frontend.

## Yang perlu dijaga

Aturan bisnis tinggal di `app/Services`. Jangan menaruh hitungan total, perubahan stok, atau perpindahan status di controller maupun komponen Vue, karena semuanya butuh transaksi database dan pencatatan di `work_order_status_logs`.

Uang disimpan sebagai integer rupiah. Harga di order adalah salinan saat transaksi dibuat, bukan hasil join ke tabel `services` atau `spareparts`, supaya struk lama tidak ikut berubah ketika tarif dinaikkan.

Endpoint publik hanya boleh memakai `Public*Resource`. Nama pelanggan, telepon, email, mekanik, dan id numerik tidak boleh ikut terkirim, dan plat nomor disamarkan.

Setiap perubahan perilaku sebaiknya disertai test. Test berjalan di SQLite in-memory, jadi aman dijalankan berkali-kali tanpa merusak data demo.

Pesan yang dilihat pengguna memakai Bahasa Indonesia, termasuk pesan error validasi.

## Pesan commit

Pakai awalan `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, atau `chore:`. Satu commit satu tujuan; jangan campur perubahan format besar dengan perubahan perilaku.
