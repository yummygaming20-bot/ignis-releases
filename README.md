<div align="center">

<img src="assets/logo.png" width="120" alt="Logo Ignis" />

# Ignis

**Pengatur performa Android dengan ADB bawaan, tanpa aplikasi tambahan.**
Preset performa, monitor suhu dan FPS, peringatan panas, dan profil otomatis per game.

[![Versi](https://img.shields.io/github/v/release/yummygaming20-bot/ignis-releases?style=for-the-badge&label=Versi&color=FF6B2C)](https://github.com/yummygaming20-bot/ignis-releases/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/yummygaming20-bot/ignis-releases/total?style=for-the-badge&label=Unduhan&color=2BB5C9)](https://github.com/yummygaming20-bot/ignis-releases/releases)
![Android](https://img.shields.io/badge/Android-11%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Wilayah](https://img.shields.io/badge/Khusus-Indonesia-E5231B?style=for-the-badge)

<a href="https://github.com/yummygaming20-bot/ignis-releases/releases/latest">
  <img src="https://img.shields.io/badge/%E2%AC%87%20UNDUH%20APK-FF6B2C?style=for-the-badge" alt="Unduh APK" height="52" />
</a>

</div>

---

## Di mana APK-nya?

1. Buka halaman **[Rilis terbaru](https://github.com/yummygaming20-bot/ignis-releases/releases/latest)**
   (atau tab **Releases** di sebelah kanan halaman ini).
2. Gulir ke bagian **Assets** di paling bawah rilis.
3. Ketuk file **`Ignis-vX.Y.Z.apk`** untuk mengunduh. File `.sha256` di sebelahnya hanya untuk verifikasi, tidak perlu dipasang.

> Kode sumber bersifat privat. Repo ini hanya berisi APK yang sudah jadi.

## Cara pasang

1. Unduh APK seperti di atas, lalu buka file-nya. Kalau diminta, izinkan browser atau pengelola file untuk **memasang aplikasi dari sumber ini**.
2. Sambungkan HP ke **Wi-Fi**, buka Ignis, lalu tekan **Mulai pairing**. Halaman Opsi pengembang akan terbuka.
3. Di Opsi pengembang, nyalakan **Wireless debugging**, lalu pilih **Pasangkan perangkat dengan kode pairing**.
4. Ketik **6 digit kode** itu di notifikasi Ignis (izinkan notifikasi kalau diminta). Kalau layar dibagi dua, bisa juga lewat kolom di kartu Beranda.
5. Selesai. Ignis tersambung sendiri, lalu pilih preset.

Pairing cukup **sekali**. Setelah HP restart, cukup nyalakan lagi **Wireless debugging** dan Ignis menyambung otomatis, tanpa pairing ulang. Tidak perlu Shizuku atau aplikasi lain.

Kalau status berubah menjadi "ADB belum tersambung", pastikan Wi-Fi tersambung dan Wireless debugging menyala, lalu tekan **Cek lagi**. Kalau perangkat Ignis sudah dihapus dari daftar Wireless debugging, tekan **Pasangkan ulang**.

## Update

Ignis mengecek rilis terbaru setiap dibuka. Kalau ada versi baru, muncul dialog **Update**: tekan, tunggu unduhan selesai, lalu konfirmasi di installer Android. Tidak perlu uninstall.

## Verifikasi unduhan (opsional)

Pastikan APK utuh dengan mencocokkan SHA-256. Taruh `.apk` dan `.apk.sha256` di folder yang sama, lalu di Termux:

```sh
sha256sum -c Ignis-vX.Y.Z.apk.sha256
```

Hasilnya harus `OK`.

## Persyaratan

| | |
|---|---|
| Android | 11 atau lebih baru (wireless debugging) |
| Game Mode | Android 12+ |
| Batas resolusi dan FPS | Android 13+ |
| Wilayah | Hanya untuk pengguna di Indonesia |
| Jaringan | Wi-Fi tersambung (internet tidak wajib) |

Di MIUI, HyperOS, dan ColorOS, matikan *battery optimization* untuk Ignis supaya monitor tidak dimatikan sistem.

## Fitur

- **ADB bawaan**: pairing sekali lewat Wireless debugging, tanpa Shizuku dan tanpa komputer.
- **Preset** Hemat, Seimbang, Performa, Kompetitif, disesuaikan dengan chipset dan refresh rate layar.
- **Monitor** suhu baterai dan CPU, frekuensi, GPU, RAM, daya, ping, dan FPS asli. Angka yang tidak terbaca di suatu HP ditampilkan "Tidak tersedia", bukan ditebak.
- **Peringatan panas** dengan saran dan tombol aksi.
- **Layar mengambang** yang muncul otomatis saat game dibuka.
- **Profil otomatis per game** dan **riwayat sesi** dengan perbandingan antar preset.
- **Tema** Terang, Gelap, dan Kaca.

## Keamanan

APK ditandatangani dengan satu kunci yang sama untuk semua versi. Unduh hanya dari halaman Releases ini. Kalau Android menolak update karena tanda tangan berbeda, jangan pasang APK dari sumber lain; uninstall dulu lalu pasang ulang dari sini.

Kunci pairing ADB dibuat di HP kamu dan disimpan di penyimpanan privat Ignis, tidak dikirim ke mana pun. Koneksi ADB hanya berjalan di HP itu sendiri (localhost).

## Lisensi

Ignis menggunakan **Ignis Restricted License (IRL) v1.0**.

Aplikasi ini boleh digunakan secara pribadi, tetapi tidak boleh dimodifikasi,
dijual kembali, direpack, atau didistribusikan ulang tanpa izin tertulis
dari pemegang hak cipta.

Ketentuan lengkap dapat dibaca pada file [LICENSE](LICENSE).

**Copyright © 2026 Levil Hunter. All rights reserved.**
