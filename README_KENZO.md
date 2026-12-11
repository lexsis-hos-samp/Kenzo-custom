# Kenzo Custom All

Katalog PWA bergaya dark navy untuk Discord, WhatsApp, Telegram, dan SAMP.

## Update katalog
Edit `catalog.json` di repository GitHub `lexsis-hos-samp/Kenzo-custom`, lalu commit ke branch `utama`.
- Tambahkan item baru ke array `items`.
- `category`: `discord`, `whatsapp`, `telegram`, atau `samp`.
- Isi `downloadUrl` dengan URL HTTPS file yang benar.
- Ubah `version`, `status`, `description`, `features`, `changelog`, `fileSize`, dan `updatedAt`.

## Akses admin
Jangan menambahkan token GitHub ke `index.html`, JavaScript, atau aplikasi. GitHub Pages adalah situs statis; jika tombol admin menulis ke repo menggunakan token yang tertanam, pengunjung dapat mengambil token itu. Untuk menjaga agar hanya pemilik repo yang bisa menerbitkan update, lakukan perubahan lewat akun GitHub pemilik. Pastikan hanya akunmu yang memiliki akses tulis ke repository. Pengunjung hanya dapat melihat dan mengunduh katalog.

## Deploy
GitHub Pages: Settings > Pages > Deploy from a branch > `utama` > `/ (root)`.
