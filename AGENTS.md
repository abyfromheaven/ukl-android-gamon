# Project Context: GAMON Mobile (Android WebView Wrapper)
Aplikasi Android wrapper untuk web app **GAMON — On-Demand Web Performance, Server & UX Audit** yang di-hosting di Google Apps Script (GAS).

## Komponen Penilaian Utama (UKL):
1. **Desain Logo App Native** (via `flutter_launcher_icons`, aset di `assets/logo.png`).
2. **Splashscreen** (Native splash via `flutter_native_splash` + Animated Flutter Splashscreen dengan brand GAMON warna Apple Blue `#0071E3`).
3. **UI/UX Wrapper Berkualitas Tinggi** (Minimalis ala Apple HIG & Material You, bebas iklan):
   - SafeArea & Status Bar menyesuaikan tema Light (`#F5F5F7`) / Dark (`#000000`).
   - Top Linear Progress Indicator saat halaman GAS sedang loading.
   - Pull-to-Refresh untuk memuat ulang aplikasi.
   - Halaman Error / Offline estetik dengan tombol "Coba Lagi" jika tidak ada koneksi internet.
   - Penanganan tombol Back Android (`PopScope`) agar mundur di riwayat WebView atau memunculkan konfirmasi keluar.
4. **WebView Google Apps Script (GAS)**:
   - Gunakan `webview_flutter` dengan `JavaScriptMode.unrestricted`, DOM storage aktif (untuk `localStorage` Dark Mode & API Key Google), dan UserAgent mobile standar.
   - Tangani unduhan `Blob` (Export JSON) dan `window.print()` (Export PDF) dari halaman web GAS agar bisa di-share/simpan secara native di Android.
5. **Build APK Release** (`flutter build apk --release`).

## Aturan Coding:
- Tulis kode Dart yang bersih, modular, dan bebas error (`flutter analyze` harus 0 issues).
- Gunakan pendekatan pragmatis, langsung eksekusi, dan jangan over-engineering.
