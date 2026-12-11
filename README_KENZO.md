# Kenzo Custom All

## File utama
- `index.html`: katalog publik.
- `catalog.json`: data item yang ditampilkan.
- `admin.html`: editor katalog untuk membuat/mengubah item dan mengekspor `catalog.json`.
- `manifest.webmanifest`: metadata instalasi PWA.
- `sw.js`: service worker.

## Cara mengelola katalog dari Android
1. Buka `admin.html` di website Kenzo Custom All.
2. Muat katalog online atau pilih `catalog.json` yang sudah diunduh.
3. Tambah/edit/hapus item, lalu tekan **Unduh catalog.json terbaru**.
4. Upload file bot/script ke repository atau GitHub Releases terlebih dahulu.
5. Salin link HTTPS file yang sudah diunggah ke kolom Link download pada panel, lalu ekspor ulang `catalog.json`.
6. Upload file custom dan `catalog.json` ke repository `Kenzo-custom`, lalu Commit changes.

## Keamanan
GitHub Pages adalah hosting statis. `admin.html` tidak menyimpan password/token GitHub dan tidak dapat mengunggah langsung ke repository dengan aman. Hak menerbitkan perubahan tetap dijaga oleh login dan permission akun GitHub pemilik. Jangan menaruh Personal Access Token di HTML/JavaScript atau membagikannya.
