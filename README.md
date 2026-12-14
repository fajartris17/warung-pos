# Warung POS - Aplikasi Kasir Warung / Apotek Kecil

Aplikasi Point of Sale (POS) lengkap untuk warung obat / apotek kecil. Single-file HTML yang bisa diinstall sebagai PWA (Progressive Web App) di HP Android.

## Fitur Utama
- Kasir cepat dengan barcode / search
- Manajemen stok (masuk, keluar, edit cepat)
- Keranjang + diskon + metode bayar (Tunai, QRIS, Transfer)
- **Laporan Harian, Mingguan, Bulanan** (bisa disimpan & dihapus)
- Laporan menampilkan **Omzet, Modal (HPP), Laba Kotor, Margin**
- **Editor Format Struk** (alamat, telepon, header, footer, lebar kertas)
- Cetak struk thermal (via print dialog → pilih printer Bluetooth yang sudah di-pair)
- Backup & Restore data (JSON)
- Bisa diinstall ke layar utama HP

## Cara Install sebagai Aplikasi di HP (PWA)
1. Buka file `warung-pos.html` di **Chrome** Android.
2. Ketuk menu ⋮ (tiga titik) → **Tambahkan ke layar utama** / Install app.
3. Atau jika tombol Install muncul di header, ketuk saja.
4. Aplikasi akan muncul seperti aplikasi biasa di layar utama.

## Cara Ubah jadi APK (Android Package)
Cara paling mudah (tanpa install Android Studio):

1. Upload folder ini ke hosting gratis (GitHub Pages, Netlify, Vercel, atau Cloudflare Pages) supaya punya **HTTPS**.
2. Buka [https://www.pwabuilder.com](https://www.pwabuilder.com)
3. Paste URL situs Anda → klik **Start**
4. Setelah skor keluar, klik **Package for stores** → pilih **Android**
5. Isi nama aplikasi, package name (contoh: `com.warung.pos`), lalu **Generate Package**
6. Download ZIP → di dalamnya ada file `.apk` yang bisa langsung diinstall di HP.

**Alternatif online lain:**
- https://saastostore.com/pwa-to-apk
- https://websitetoapp.app

## Cara Pakai Printer Thermal Bluetooth
1. Pair printer thermal di **Pengaturan Bluetooth** HP.
2. Di aplikasi, setelah bayar, ketuk **Cetak Thermal / Bluetooth**.
3. Di dialog print, pilih printer thermal yang sudah di-pair.
4. Atur lebar kertas di menu **Format Struk** (58mm atau 80mm).

## Struktur File
- `warung-pos.html` → aplikasi utama
- `manifest.json` → untuk PWA
- `sw.js` → service worker (offline support dasar)

## Catatan
- Semua data disimpan di browser (localStorage). Backup rutin via tombol 💾 di header.
- Untuk profit akurat, isi **Harga Beli** saat tambah/edit produk.
- Printer thermal yang support Web Bluetooth langsung (BLE) masih terbatas; cara print dialog lebih kompatibel dengan kebanyakan printer murah.

Selamat pakai!
