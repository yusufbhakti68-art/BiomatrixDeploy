# BioMatrix Smart Greenhouse v13 — GitHub Pages

Paket ini berisi **frontend asli BioMatrix v13** yang diambil dari arsip sumber:
- `index.html` — halaman utama
- `assets/css/biomatrix.css` — stylesheet asli
- `assets/js/public.js` — JavaScript halaman utama
- `admin/index.html` — tampilan admin
- `admin/assets/js/admin.js` — JavaScript admin

File HTML, CSS, dan JavaScript dipertahankan tanpa desain ulang atau penggantian tampilan.

## Deploy ke GitHub Pages

1. Buat repository GitHub baru.
2. Upload seluruh isi folder ini ke root repository (pastikan `index.html` berada di root).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. Halaman utama tersedia di URL GitHub Pages repository.
7. Halaman admin statis berada di `/admin/`.

## Batasan GitHub Pages

GitHub Pages hanya meng-host file statis (HTML/CSS/JS). Paket sumber BioMatrix v13 juga menggunakan PHP, database MySQL, API, dan MQTT. Komponen tersebut **tidak dapat dijalankan oleh GitHub Pages**.

Akibatnya, paket ini ditujukan untuk menampilkan/mempublikasikan frontend. Login, penyimpanan data, kontrol aktuator/sensor, CMS, jadwal otomatis, dan fitur admin yang memanggil endpoint `/api/*.php` memerlukan backend PHP + MySQL dan broker MQTT pada server terpisah. Jangan memasukkan password, file konfigurasi rahasia, atau kredensial server ke repository publik.

## Catatan integritas

File frontend disalin dari arsip BioMatrix v13. Tidak ada upaya mengubah desain atau menulis ulang logika aplikasi. Library CDN yang sudah digunakan oleh file asli tetap dipanggil sebagaimana semula.
