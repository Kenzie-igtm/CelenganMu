# CelenganMu

Aplikasi celengan pribadi dengan antarmuka Liquid Glass.

## Jalankan lokal
Buka `index.html` di browser. Beberapa fitur PWA/offline hanya aktif saat situs disajikan melalui HTTPS atau localhost.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload seluruh isi folder ini ke root repository (pastikan `index.html` berada di root).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
6. Tunggu proses selesai; GitHub akan menampilkan alamat situs.

## Fitur
- Tiga halaman: CelenganKu, Doa Harian, dan Streak.
- Navigasi swipe dan Liquid Glass dock.
- Satu celengan aktif hingga target tercapai.
- Foto celengan ditampilkan utuh tanpa crop.
- Data tersimpan di `localStorage` browser perangkat.
- Manifest dan service worker untuk dukungan instalasi/offline dasar.

## Catatan
Data tersimpan secara lokal pada browser/perangkat yang digunakan. Menghapus data browser dapat menghapus data celengan. Alarm browser membutuhkan izin dan browser yang mendukung notifikasi; halaman yang ditutup atau sistem yang membatasi aktivitas latar belakang dapat membuat alarm tidak berjalan tepat waktu.
