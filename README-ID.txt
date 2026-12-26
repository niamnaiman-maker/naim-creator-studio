NAIM CREATOR STUDIO — VERSI 0.1

PENTING
Ini adalah prototipe awal. APK belum dibangun di dalam paket ZIP.
Generator saat ini memakai template lokal, belum AI online. Data proyek disimpan lokal di perangkat/browser; ekspor cadangan secara berkala.

CARA MEMBANGUN APK HANYA DENGAN HP ANDROID (GITHUB ACTIONS)
1. Buat/login akun GitHub di https://github.com
2. Di GitHub, buat repository baru bernama naim-creator-studio.
3. Ekstrak ZIP ini di HP menggunakan aplikasi pengelola file.
4. Unggah semua isi folder naim_creator_studio ke repository GitHub, termasuk folder tersembunyi .github/workflows/build-apk.yml.
   Pastikan index.html, app.js, style.css, package.json, capacitor.config.json, dan folder .github berada di root repository.
5. Buka tab Actions pada repository. Jika diminta, aktifkan Actions.
6. Pilih workflow "Build NAIM Creator Studio APK", tekan Run workflow.
7. Tunggu proses selesai dengan status hijau.
8. Buka hasil run tersebut, cari bagian Artifacts, unduh NAIM-Creator-Studio-debug-APK.
9. Ekstrak file artifact ZIP, lalu buka app-debug.apk di HP dan izinkan pemasangan dari sumber tersebut jika Android memintanya.

CATATAN
- Build cloud memerlukan akun GitHub dan koneksi internet.
- APK debug untuk uji coba, bukan rilis Play Store.
- Jangan membagikan APK dari sumber yang tidak dikenal.
- Untuk rilis publik/Play Store perlu signing release dan pengujian tambahan.

MENJALANKAN SEBAGAI WEB APP
Aplikasi dapat di-host di layanan HTTPS seperti GitHub Pages/Netlify, lalu dibuka di Chrome Android dan pilih menu "Tambahkan ke layar utama" atau "Instal aplikasi" jika tersedia.
