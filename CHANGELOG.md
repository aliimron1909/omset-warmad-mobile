## v5.9.1 - 2026-12-19

- APK universal (disarankan): [`Omset-WarMad-v5.9.1-universal-release.apk`](releases/v5.9.1.md)
- APK arm64: [`Omset-WarMad-v5.9.1-arm64-release.apk`](releases/v5.9.1.md)

## Omset-WarMad v5.9.1

### Perbaikan
- **Widget home screen lebih modern dan adaptif.** Tampilan 4x2 dan 4x1 diperbarui: header label + nama warung, tipografi nilai lebih jelas, warna adaptif mengikuti mode terang/gelap sistem.
- **Info lebih berguna (4x2).** Menampilkan selisih omset vs kemarin (naik/turun/sama) dan progress siklus (hari ke- / total hari) dengan bar progres, plus target kontrak.
- **4x1 ringkas tetap padat.** Menampilkan delta singkat tanpa memakan ruang.

### Privasi & keamanan
- Saat kunci layar aktif, widget tetap hanya menampilkan pesan "Buka aplikasi untuk melihat" — angka omset tidak ditampilkan di launcher.

### Catatan
- Tidak ada perubahan data, endpoint, atau backend. Versi/changelog web tidak diubah (`omsetwarmad.click` tetap 4.0.24).
- Tetap dua APK: universal (disarankan) dan arm64. Sertifikat penandatangan sama, update bisa dipasang tanpa uninstall.

---

**APK (pilih salah satu):**
- Universal (disarankan, semua perangkat Android): `Omset-WarMad-v5.9.1-universal-release.apk`
  - SHA-256: `08320be878588092c2adf9a84fe1cb396142ef65f08cfac4d4194aac6bf1a467`
- ARM64 saja (ukuran lebih kecil, HP arm64 modern): `Omset-WarMad-v5.9.1-arm64-release.apk`
  - SHA-256: `8eff0b8cd43c9432f01fc1dc653854276a1b9e850d20decd663163365a9da22e`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.9.0 - 2026-12-18

- APK universal (disarankan): [`Omset-WarMad-v5.9.0-universal-release.apk`](releases/v5.9.0.md)
- APK arm64: [`Omset-WarMad-v5.9.0-arm64-release.apk`](releases/v5.9.0.md)

## Omset-WarMad v5.9.0

### Baru
- **Widget home screen Android (2 ukuran).** Tambahkan widget "Omset-WarMad" dari launcher: **4x2 lengkap** (nama warung, omset hari ini, siklus/hari ke-, kontrak) atau **4x1 ringkas** (nama warung + omset hari ini). Ketuk widget untuk membuka aplikasi. Tersedia untuk semua pengguna.

### Perbaikan
- **Face unlock sekarang terdeteksi.** Pemeriksaan biometrik memakai `BIOMETRIC_WEAK` (superset STRONG), sehingga wajah Class 2 yang didukung perangkat bisa dipakai untuk buka kunci, selain sidik jari. Teks Pengaturan/layar kunci diperjelas menjadi "sidik jari atau wajah".
- Percobaan biometrik yang belum cocok tidak lagi langsung menutup prompt; pengguna bisa mencoba lagi sebelum beralih ke PIN.

### Privasi & keamanan
- Saat **kunci layar aktif**, widget hanya menampilkan "Buka aplikasi untuk melihat omset" (angka tidak ditampilkan di launcher).
- Snapshot widget hanya berisi ringkasan omset lokal; tidak memuat PIN/hash PIN, tidak ikut backup/restore, dan tidak disinkronkan.

### Catatan
- Tidak ada perubahan data, endpoint, atau backend. Versi/changelog web tidak diubah (`omsetwarmad.click` tetap 4.0.24).
- Tetap dua APK: universal (disarankan) dan arm64. Sertifikat penandatangan sama, update bisa dipasang tanpa uninstall.

---

**APK (pilih salah satu):**
- Universal (disarankan, semua perangkat Android): `Omset-WarMad-v5.9.0-universal-release.apk`
  - SHA-256: `6e9e33b1a8a2a0da5299bffb4bdb8a55509935a18e3080aebccee0d25406b3bd`
- ARM64 saja (ukuran lebih kecil, HP arm64 modern): `Omset-WarMad-v5.9.0-arm64-release.apk`
  - SHA-256: `e8fc0136f61119c276af2b0613c425933f30c387dc70ca59f6dc4411aa01ecde`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.8.1 - 2026-12-18

- APK universal (disarankan): [`Omset-WarMad-v5.8.1-universal-release.apk`](releases/v5.8.1.md)
- APK arm64: [`Omset-WarMad-v5.8.1-arm64-release.apk`](releases/v5.8.1.md)

## Omset-WarMad v5.8.1

### Perbaikan
- **Tab Pengaturan dirapikan.** Sekarang delapan grup yang seragam dan bisa dilipat: **Akun & Lisensi**, **Warung & Profil**, **Siklus & Penjaga**, **Pengingat 09:00**, **Akses Karyawan**, **Data & Backup**, **Tampilan & Aplikasi**, dan **Keamanan**.
- Dropdown warung dan mode penjaga yang dulunya dobel kini masing-masing hanya satu. Tombol **Tambah/Hapus Warung** pindah ke grup **Warung & Profil**, dan **Keluar** ke grup **Akun & Lisensi**.
- Pengingat harian dipisahkan dari pengaturan penjaga/bagi hasil; tema digabung dengan versi dan riwayat pembaruan.
- Semua tombol, izin, batasan Premium/karyawan, dan perilaku sinkronisasi tetap seperti v5.8.0 — hanya susunan dan judul yang berubah.

### Catatan
- Tidak ada perubahan data, endpoint, atau backend. Versi dan changelog web tidak diubah (`omsetwarmad.click` tetap 4.0.24).
- Tetap dua APK: universal (disarankan) dan arm64. Sertifikat penandatangan sama, update bisa dipasang tanpa uninstall.

---

**APK (pilih salah satu):**
- Universal (disarankan, semua perangkat Android): `Omset-WarMad-v5.8.1-universal-release.apk`
  - SHA-256: `fded20eaf972eb7704359276fb5b803708c7a8e0da2e674f9d1569763465a28a`
- ARM64 saja (ukuran lebih kecil, HP arm64 modern): `Omset-WarMad-v5.8.1-arm64-release.apk`
  - SHA-256: `47aa80eb07f8097278d372b352664bbc76d83aa90ad3767b74b98d80cbf24353`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.8.0 - 2026-12-18

- APK universal (disarankan): [`Omset-WarMad-v5.8.0-universal-release.apk`](releases/v5.8.0.md)
- APK arm64: [`Omset-WarMad-v5.8.0-arm64-release.apk`](releases/v5.8.0.md)

## Omset-WarMad v5.8.0

### Fitur
- **Masuk dengan email (OTP 6 digit)** di HP baru: buka aplikasi, pilih **Premium**, tekan **Masuk dengan Email**. Kode dikirim ke email pemilik yang sudah tertaut dan berlaku 10 menit. Kode lisensi tidak perlu diketik.
- **Masuk dengan Google**: tombol **Masuk dengan Google** di layar awal memakai akun Google yang sudah ditautkan. ID token diverifikasi di server; tidak ada token Google yang disimpan di HP.
- **Tautkan / ganti email** di Pengaturan › **Akun Pemilik (Email)**, baik lewat kode verifikasi maupun Google. Tersedia pula **Cek Status**, **Lupa Email?** (petunjuk dari kode lisensi), dan **Keluar** yang melepas slot perangkat di server.
- Kode lisensi hasil login email/Google langsung dipakai alur aktivasi & sinkronisasi yang sudah ada, termasuk pilihan kebijakan data lokal. Tidak ada reset atau migrasi data.

### Perbaikan
- **Tema default Premium benar-benar mengikuti sistem.** Sebelumnya `Liquid Glass - ikuti sistem` selalu tampil terang karena pemetaan `glass` jatuh ke `ThemeMode.light`. Kini `glass` mengikuti `Brightness` perangkat; `glass-light` dan `glass-dark` tetap eksplisit. Tidak perlu mengubah tema yang tersimpan.

### Catatan
- Backend tidak diubah: `/api/akun` sudah aktif dan memakai Client ID Google publik yang sama dengan web. Rahasia tidak masuk repo.
- Tetap dua APK: universal (disarankan) dan arm64. Versi dan changelog web tidak diubah (`omsetwarmad.click` tetap 4.0.24).
- Sertifikat penandatangan sama seperti rilis sebelumnya; update bisa dipasang tanpa uninstall.

---

**APK (pilih salah satu):**
- Universal (disarankan, semua perangkat Android): `Omset-WarMad-v5.8.0-universal-release.apk`
  - SHA-256: `576c6df0ba986316fedb51d5d5ff2a1012c7fdb281478cad12259148f24a8b66`
- ARM64 saja (ukuran lebih kecil, HP arm64 modern): `Omset-WarMad-v5.8.0-arm64-release.apk`
  - SHA-256: `f7774f2c348ee39cb5102c49be24fe4d3ac8ba7d21c51fafcb5fa47311cc21f7`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.7.0 - 2026-12-18

- APK universal (disarankan): [`Omset-WarMad-v5.7.0-universal-release.apk`](releases/v5.7.0.md)
- APK arm64: [`Omset-WarMad-v5.7.0-arm64-release.apk`](releases/v5.7.0.md)

## Omset-WarMad v5.7.0

### Fitur
- **Kunci layar** di Pengaturan › Keamanan: aktifkan PIN 4 digit untuk membuka aplikasi. Aplikasi terkunci saat dibuka dan ketika kembali dari latar belakang.
- **Sidik jari / face unlock**: bila perangkat mendukung, tombol "Buka dengan Sidik Jari / Face Unlock" muncul di layar kunci. PIN tetap bisa dipakai kapan saja.
- **Kode pemulihan 6 digit** dibuat saat PIN dibuat/diganti dan ditampilkan sekali. Bila PIN lupa, kode ini membuka aplikasi sekaligus membuat PIN baru.
- PIN dan kode pemulihan disimpan terpisah dari data omset sebagai hash SHA-256 bergaram di perangkat; tidak ikut Backup JSON/XLSX maupun sinkronisasi cloud.

### Perbaikan
- README publik diperbarui: tagline "warung/kios Madura" dan petunjuk memilih APK.

### Catatan
- Tetap dua APK: universal (disarankan, semua perangkat) dan arm64 (ukuran lebih kecil). Tidak menambah arm32/x86_64 agar daftar unduhan tidak panjang.
- Versi dan changelog web tidak diubah (`omsetwarmad.click` tetap aktif, web tetap 4.0.24).
- Sertifikat penandatangan sama seperti rilis sebelumnya; update bisa dipasang tanpa uninstall.

---

**APK (pilih salah satu):**
- Universal (disarankan, semua perangkat Android): `Omset-WarMad-v5.7.0-universal-release.apk`
  - SHA-256: `b3869af0d61ce2b9fe3b09be82338b0961054f3f2a8dc916d685547cbbd63fc4`
- ARM64 saja (ukuran lebih kecil, HP arm64 modern): `Omset-WarMad-v5.7.0-arm64-release.apk`
  - SHA-256: `96b020850a8dc852f83a5d6edd06a129efb9e86ad85684a39e6f69816f0feb5a`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.6.0 - 2026-12-18

- APK universal (disarankan): [`Omset-WarMad-v5.6.0-universal-release.apk`](releases/v5.6.0.md)
- APK arm64: [`Omset-WarMad-v5.6.0-arm64-release.apk`](releases/v5.6.0.md)

## Omset-WarMad v5.6.0

### Fitur
- **APK universal** kini tersedia di samping arm64. Universal bisa dipasang di semua perangkat Android (arm64, arm32, x86_64); arm64 tetap disediakan untuk ukuran lebih kecil. Pilih salah satu di halaman rilis.
- **Data Uji Coba** di Pengaturan › Backup & Restore: tombol untuk menambah 20 catatan omset contoh (2 siklus) ke warung aktif. Hanya tersedia untuk pemilik (bukan karyawan), dengan konfirmasi lebih dulu, dan bisa dihapus lagi lewat hapus catatan biasa.
- **Riwayat Versi** di Pengaturan › Aplikasi (dan dari dialog Cek Update): daftar rilis terbaru beserta catatan rilis dan tanggalnya, langsung dari GitHub. Versi yang sedang terpasang ditandai "terpasang".

### Perbaikan
- Pemeriksa pembaruan kini memakai repo publik `rffamily/omset-warmad-mobile` dan memprioritaskan aset APK universal saat mengunduh update (fallback ke arm64 untuk rilis lama).

### Catatan
- Rilis ini tidak mengubah versi/changelog web (`omsetwarmad.click` tetap aktif, web tetap 4.0.24).
- Sertifikat penandatangan tetap sama; APK lama dan baru memakai kunci yang identik sehingga update bisa dipasang tanpa uninstall.

---

**APK (pilih salah satu):**
- Universal (disarankan, semua perangkat Android): `Omset-WarMad-v5.6.0-universal-release.apk`
  - SHA-256: `82bd529e9e66dc0463248d015e7af6f2b49ab3254421e9b954c4b65053449efb`
- ARM64 saja (ukuran lebih kecil, HP arm64 modern): `Omset-WarMad-v5.6.0-arm64-release.apk`
  - SHA-256: `289809f0241e0a397523e8978b6450ade166b3009934651d5289ca4af814c56d`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.5.1 - 2026-12-18

APK arm64: [`Omset-WarMad-v5.5.1-arm64-release.apk`](releases/v5.5.1.md)

## Omset-WarMad v5.5.1

Perubahan sejak v5.5.0:

- fix: perbaiki path copy README di workflow rilis
- feat: tambah warung premium dan perbarui README publik
- docs: tandai rilis 5.5.0 terbit

---

**APK arm64** `Omset-WarMad-v5.5.1-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.5.0 - 2026-12-18

APK arm64: [`Omset-WarMad-v5.5.0-arm64-release.apk`](releases/v5.5.0.md)

## Omset-WarMad v5.5.0

Perubahan sejak v5.4.9:

- docs: catat target rilis 5.5.0
- feat: tambah kelola akses karyawan dan format sync dd-mm-yyyy hh:mm
- docs: perbarui status rilis ke 5.4.9+64

---

**APK arm64** `Omset-WarMad-v5.5.0-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.9 - 2026-12-17

APK arm64: [`Omset-WarMad-v5.4.9-arm64-release.apk`](releases/v5.4.9.md)

## Omset-WarMad v5.4.9

Perubahan sejak v5.4.8:

- fix: dukung workmanager 0.10 dan desugaring Android
- fix: perbaiki kompatibilitas pengingat dengan workmanager terbaru
- fix: perbarui workmanager ke versi kompatibel Flutter terbaru
- feat: tambah pengingat omset harian 09:00

---

**APK arm64** `Omset-WarMad-v5.4.9-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.8 - 2026-12-17

APK arm64: [`Omset-WarMad-v5.4.8-arm64-release.apk`](releases/v5.4.8.md)

## Omset-WarMad v5.4.8

### Fitur
- **Tema Tampilan** di Pengaturan (mengikuti web): pilihan Liquid Glass (ikut sistem/terang/gelap) dan Klasik (ikut sistem/terang/gelap). Default mengikuti web: akun Premium/karyawan → Liquid Glass, gratis → Klasik ikut sistem. Opsi Liquid Glass khusus Premium/karyawan.

### Perbaikan
- Perbaikan merge data siklus (`cycleStok`/`cycleNames`) saat sinkron/gabung backup: digabung per-field agar nilai seperti `kas`/catatan stok tidak hilang ketika hanya ada di salah satu sisi.

### Catatan
- Buka Pengaturan → Tema Tampilan untuk memilih tema. Perubahan ini hanya pada aplikasi mobile.

---

**APK arm64** `Omset-WarMad-v5.4.8-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.7 - 2026-12-16

APK arm64: [`Omset-WarMad-v5.4.7-arm64-release.apk`](releases/v5.4.7.md)

## Omset-WarMad v5.4.7

Perubahan sejak v5.4.6:

- fix: workflow rilis memakai owner rffamily
- fix: gunakan owner rffamily pada API GitHub (redirect 301)
- fix: terima login rffamily pada instalasi GitHub App
- chore: rilis v5.4.7
- fix: tambah launcher TWA fullscreen untuk omsetwarmad.click

---

**APK arm64** `Omset-WarMad-v5.4.7-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.6 - 2026-12-16

APK arm64: [`Omset-WarMad-v5.4.6-arm64-release.apk`](releases/v5.4.6.md)

## Omset-WarMad v5.4.6

Perubahan sejak v5.4.5.

### Cek Stok Serah Terima
- Tombol **Ambil dari Cek Stok** sekarang selalu mengisi ulang **Stok Awal** dan
  **Stok Akhir** dari hasil cek stok. Sebelumnya Stok Awal tidak diperbarui bila
  kolom sudah terisi, sehingga nilai lama yang salah bisa tetap tersimpan.
- Perhitungan stok awal dari Cek Stok diselaraskan dengan rumus Cek Stok
  (berdasarkan harga barang saat cek), sehingga selisih stok tidak lagi meleset
  ketika harga barang berubah antar cek.

---
Catatan: file APK arm64 tersedia di aset rilis ini. Setelah memperbarui, buka
siklus terkait lalu tekan **Ambil dari Cek Stok** dan **Simpan** untuk
memperbarui nilai Serah Terima yang sudah tersimpan. Aplikasi tetap dapat
dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

---

**APK arm64** `Omset-WarMad-v5.4.6-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.5 - 2026-12-13

APK arm64: [`Omset-WarMad-v5.4.5-arm64-release.apk`](releases/v5.4.5.md)

## Omset-WarMad v5.4.5

Perubahan sejak v5.4.4.

### Cek Stok
- Rekap PDF Cek Stok kini menampilkan **stok awal** per kategori, di samping
  stok akhir dan selisih.
- Stok awal dihitung dari seluruh barang aktif, termasuk yang belum dihitung.
  Barang yang belum dihitung memakai stok lama untuk stok akhir, sehingga
  selisihnya nol dan total tetap benar.
- **Uang tunai** tampil sebagai baris kategori terpisah dan ikut dihitung pada
  baris total stok + uang tunai.
- Layar Rekap memakai rumus yang sama dengan PDF, jadi angka di layar dan di
  hasil cetak selalu cocok.
- Tanda minus dan tanda pisah memakai karakter ASCII agar tidak muncul sebagai
  kotak di PDF. Nama barang, kategori, warung, dan pencetak juga dibersihkan
  dari karakter yang tidak didukung font PDF.
- Total per kategori tidak lagi terpotong ke beberapa baris, dan nomor barang
  tiga digit (100, 101, ...) tetap satu baris.

### PDF
- Header tabel tetap rata tengah, nama barang rata kiri, dan angka rata kanan.
- Footer memakai pemisah `|` seperti versi sebelumnya.

---
Catatan: file APK arm64 tersedia di aset rilis ini. Aplikasi tetap dapat dipakai
tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

---

**APK arm64** `Omset-WarMad-v5.4.5-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.4 - 2026-12-13

APK arm64: [`Omset-WarMad-v5.4.4-arm64-release.apk`](releases/v5.4.4.md)

## Omset-WarMad v5.4.4

Perubahan sejak v5.4.3.

### Rekap & siklus
- Catatan yang tanggalnya berada di dalam rentang sebuah siklus, tetapi
  tersimpan di siklus lain, kini dipindahkan otomatis ke siklus yang sesuai.
  Pemeriksaan berjalan saat aplikasi dibuka, setelah sinkron, dan sebelum PDF
  dibuat. Rekap 30 hari kembali lengkap dan totalnya cocok dengan input.
- Saat mengisi tanggal yang bolong pada siklus lama, kolom Siklus dan Hari
  otomatis mengarah ke siklus yang memiliki rentang tanggal tersebut.
- Perbaikan hanya menyentuh tanggal yang berada di antara catatan siklus yang
  belum penuh. Catatan di luar rentang dan siklus yang sah tidak diubah, dan
  tidak ada catatan yang dihapus.

### PDF
- Judul kolom pada tabel ringkasan **Formulasi / Ringkasan** dan **Tabel
  Penerima** kini rata tengah; isi angka tetap rata kanan.
- Footer memakai pemisah `|`, sehingga teks **Halaman 1/2 | Omset WarMad**
  tidak lagi menampilkan kotak.
- Tabel Penerima selalu dimulai di halaman baru agar judulnya tidak tertinggal
  sendirian di dasar halaman pertama.
- Padding sel Rekap dirapikan agar tanggal dan angka tetap satu baris, termasuk
  saat catatan pengeluaran panjang turun baris.

---
Catatan: file APK arm64 tersedia di aset rilis ini. Aplikasi tetap dapat dipakai
tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

---

**APK arm64** `Omset-WarMad-v5.4.4-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.3 - 2026-12-11

APK arm64: [`Omset-WarMad-v5.4.3-arm64-release.apk`](releases/v5.4.3.md)

## Omset-WarMad v5.4.3

Perubahan sejak v5.4.2.

### Login karyawan
- Kode karyawan kini diverifikasi lewat jalur akses yang sama dengan web
  (`pull` + cek peran), bukan jalur aktivasi lisensi Premium. Kode `KRY-...`
  yang sah bisa langsung dipakai.
- Data warung di HP diganti dengan data warung karyawan setelah konfirmasi,
  sehingga data pemilik tidak tercampur.
- Pesan galat dibedakan: kode tidak ditemukan, kode dicabut, kode sudah dipakai
  di HP lain (disertai arahan **Lepas HP**), lisensi pemilik tidak aktif, dan
  warung belum disinkronkan.
- Kode akses pemilik juga memakai jalur akses yang benar; kode lisensi Premium
  tetap memakai aktivasi lisensi.

### PDF
- **Rekap Siklus F4**: nomor, tanggal, hari, omset, tabungan, dan penginput
  tampil satu baris. Catatan pengeluaran yang panjang tetap utuh dan boleh
  turun baris. Judul kolom tabel rata tengah; judul dokumen dan judul bagian
  tetap rata kiri.
- **Cek Stok F4**: kolom No dilebarkan sehingga nomor tiga digit (`100`, `101`,
  dst.) tidak terpotong. Nama barang rata kiri, angka rata kanan, dan total
  tidak lagi terpecah ke baris berikutnya.

---
Catatan: file APK arm64 tersedia di aset rilis ini. Aplikasi tetap dapat dipakai
tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

---

**APK arm64** `Omset-WarMad-v5.4.3-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

## v5.4.2 - 2026-12-10

APK arm64: [`Omset-WarMad-v5.4.2-arm64-release.apk`](releases/v5.4.2.md)

## Omset-WarMad v5.4.2

Perubahan sejak v5.4.1. Rilis ini memperbaiki cara aplikasi dirilis, bukan fitur di dalam aplikasi.

### Rilis otomatis yang tahan lama
- Rilis kini memakai **GitHub App**, bukan token pribadi yang bisa kedaluwarsa. Token dibuat otomatis setiap kali build berjalan.
- Setiap rilis punya **commit, tag, dan tanggal sendiri** di repo publik, sehingga arsip "Source code" tidak lagi menunjuk versi lama.
- Catatan rilis ditulis dalam Bahasa Indonesia dari riwayat perubahan, dengan berkas rilis tersimpan di `releases/`.
- Rilis yang sudah lengkap tidak dibangun ulang; rilis yang kehilangan APK dilengkapi otomatis.
- Jadwal mingguan memeriksa dan memulihkan rilis yang gagal.

### Aplikasi
- Tidak ada perubahan perilaku. Isi aplikasi sama dengan v5.4.1 (Cek Stok lengkap, penginput, uang tunai pada selisih, sinkron tahan hapus).

---
Catatan: file APK arm64 tersedia di aset rilis ini. Aplikasi tetap dapat dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

---

**APK arm64** `Omset-WarMad-v5.4.2-arm64-release.apk`

Sertifikat penandatangan SHA-256: `9C:94:A7:4A:2E:73:A1:B0:C9:F2:33:02:75:83:76:B0:4B:99:0B:DC:6B:74:DF:91:84:E2:FC:AE:86:7C:2D:47`

Aplikasi tetap bisa dipakai tanpa sinkron; sinkron dan Cek Stok memerlukan kode akses.

# Catatan Perubahan

## v5.4.1
- Modul **Cek Stok** lengkap dari kartu Rekap: katalog, kategori, hitung, draft, final, dan **Ambil dari Cek Stok**.
- Riwayat cek per siklus dengan detail barang, total, selisih, penginput, PDF F4, backup/restore XLSX, dan impor katalog Excel.
- Uang tunai hasil cek stok ikut dihitung pada selisih bagi hasil (Dashboard, Rekap, PDF, WhatsApp, backup).
- Nama penginput tercatat di riwayat, PDF, dan XLSX.
- Sinkron membawa cap waktu dan penginput; catatan yang dihapus tidak muncul kembali.

## v5.4.0
- Persiapan modul Cek Stok: katalog barang dan kategori tersimpan di server.

## v5.3.34
- Siklus 30 hari otomatis: setelah 30 catatan, tanggal berikutnya masuk siklus baru.
- Tombol **Siklus Baru** tetap tersedia untuk menutup siklus lebih awal.

## v5.3.25 - v5.3.33
- Perbaikan tampilan Pengaturan, pembaruan dalam aplikasi, dan sinkronisasi Dashboard.
- Opsi gabung atau timpa data saat aktivasi sinkron, dengan backup otomatis.
- Penghapusan riwayat tidak lagi muncul kembali setelah sinkron.

## v5.2.x - v5.3.1
- Perbaikan stabilitas rekap, PDF, dan ekspor WhatsApp.

## v5.0.0 - v5.1.3
- Rilis native Flutter pertama: rekap, bagi hasil, PDF, backup, sinkron, dan lisensi Premium.
