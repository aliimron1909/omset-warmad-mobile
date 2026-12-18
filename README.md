# Omset-WarMad (Aplikasi Android)

*Aplikasi catatan omset harian warung/kios Madura — versi native Flutter (Android).*

- **Website / Web App:** https://omsetwarmad.click
- **Download APK (rilis terbaru):** https://github.com/rffamily/omset-warmad-mobile/releases/latest
  - Pilih **universal** (disarankan, semua perangkat Android) atau **arm64** (ukuran lebih kecil, HP arm64 modern).
- **Repo rilis publik (APK):** https://github.com/rffamily/omset-warmad-mobile

> Repositori web asli dipakai sebagai panel admin/cadangan. Backend/API yang sama dengan web (`/api/sync`, `/api/lisensi`, `/api/stok`, `/api/akun`).

## Fitur

### Gratis
- 1 warung.
- Catat omset harian (siklus/hari, pengeluaran, catatan), riwayat per siklus.
- Rekap siklus: total omset, pengeluaran, bagi hasil (persentase pemilik/karyawan), selisih stok & uang tunai.
- Backup & restore data lokal (JSON cadangan penuh, XLSX omset) + contoh format XLSX.
- Ekspor/download PDF rekap (maks. 1× per bulan, dengan watermark).
- Data tersimpan lokal di HP (bisa dipakai tanpa sinkron).
- Tema klasik (terang/gelap/ikut sistem).
- Kunci layar dengan PIN 4 digit + kode pemulihan (bisa dibuka dengan sidik jari/face unlock bila tersedia).

### Premium (Rp 100.000 sekali bayar, tanpa langganan)
- Kelola sampai **5 warung** dalam satu aplikasi (pindah warung sekali tap/tambah warung).
- **Sync cloud** multi-perangkat (kode akses pemilik).
- **Akses karyawan**: buat kode karyawan (maks. 1 perangkat/kode), kirim tautan, cabut/aktifkan, lepas HP, hapus.
- **Cek Stok & Edit Stok** di aplikasi (hitung stok saat serah terima, tambah/ubah/hapus barang & harga, selisih stok masuk rekap).
- **PDF** tanpa batas, tanpa watermark, dengan logo warung.
- Grafik omset per-siklus.
- Pengingat omset harian (notifikasi) + tes pengingat.
- Tema **Liquid Glass**.
- Foto/logo warung.
- **Masuk dengan email / Google** di HP baru tanpa mengetik kode lisensi (email harus sudah ditautkan).
- **Tautkan / ganti email** di Pengaturan › **Akun & Lisensi**: verifikasi OTP 6 digit atau Google, cek status, dan petunjuk "Lupa Email?" dari kode lisensi.

Pembelian/aktivasi Premium dan bantuan: lewat menu Premium di aplikasi (WhatsApp admin).

- **Widget home screen** (Android): tambah widget Omset-WarMad 4x2 atau 4x1 untuk melihat omset hari ini; saat kunci layar aktif, angka disembunyikan.

## Tutorial singkat

### 1. Instalasi
1. Unduh APK dari halaman [Rilis Terbaru](https://github.com/rffamily/omset-warmad-mobile/releases/latest) — pilih **universal** (disarankan) atau **arm64** (HP arm64 modern).
2. Pasang di Android (izinkan pemasangan dari sumber ini jika diminta).
3. Buka aplikasi **Omset-WarMad**.

### 2. Mulai (pemilik, gratis/lokal)
1. Pada layar awal pilih **Pemilik Warung** lalu tekan **Mulai Gratis (Simpan di HP)**.
2. Buka tab **Pengaturan** → buka grup **Warung & Profil**, isi nama warung, pemilik, karyawan, persentase, dan kontrak → **Simpan Profil**.
3. (Opsional) Buka grup **Siklus & Penjaga** untuk mengatur siklus (30 hari otomatis / bulan kalender / tanggal serah terima).

### 3. Input omset harian
1. Buka tab **Input**.
2. Pilih tanggal, isi **Omset** (dan pengeluaran/catatan bila ada), lalu simpan.
3. Riwayat per siklus tampil di bawah form; entri bisa diedit/dihapus (sesuai peran).

### 4. Rekap & PDF
1. Buka tab **Rekap** untuk melihat ringkasan siklus (omset, pengeluaran, bagi hasil, stok/kas).
2. Gunakan **Download PDF F4** / **Kirim Slip via WhatsApp** sesuai kebutuhan.
3. Catatan: versi gratis PDF maks. 1× per bulan dan ada watermark.

### 5. Backup & restore
1. Buka **Pengaturan** → **Data & Backup**.
2. **Backup JSON** untuk cadangan penuh; **Backup Omset XLSX** untuk data omset.
3. **Restore JSON/XLSX** untuk memulihkan (pilih mode Gabungkan/Timpa sesuai kebutuhan). Gunakan **Contoh Format XLSX** sebagai acuan.

### 6. Aktifkan Premium & sync
1. Buka **Pengaturan** → grup **Akun & Lisensi** → ikuti petunjuk beli (QRIS via WA admin) atau masukkan kode lisensi.
2. Setelah Premium aktif, hubungkan/simpan **kode akses** lalu sinkronkan agar data tersimpan di cloud.

### 7. Masuk dengan email / Google (HP baru, Premium)
1. Buka aplikasi, pilih **Premium (email, Google, atau kode)** di layar awal.
2. Tekan **Masuk dengan Email**, masukkan email pemilik yang sudah ditautkan, lalu ketik kode 6 digit yang dikirim (berlaku 10 menit). Atau tekan **Masuk dengan Google**.
3. **Lupa email?** di jendela masuk menampilkan petunjuk (huruf pertama dan domain) setelah kode lisensi dimasukkan; ketik email lengkapnya di kolom Email.
4. Setelah masuk, pilih kebijakan data lokal seperti Aktivasi biasanya. Tidak ada data yang dihapus tanpa konfirmasi.

Di perangkat yang sudah aktif, buka **Pengaturan** → **Akun & Lisensi** untuk **Cek Status**, **Tautkan/Ganti Email**, **Tautkan dengan Google**, atau **Lupa Email?**. Tombol **Keluar** di grup yang sama juga melepas perangkat dari jatah lisensi di server.

### 8. Tambah warung (Premium)
1. Buka **Pengaturan** → grup **Warung & Profil**.
2. Pilih **Warung aktif** atau tekan **Tambah Warung** (Premium, maks. 5 warung).
3. Masukkan nama warung baru; warung langsung aktif dan ikut tersinkron.

### 9. Akses karyawan (Premium)
1. Pastikan Premium aktif, kode akses terhubung, dan perangkat online.
2. Buka **Pengaturan** → **Akses Karyawan**.
3. Pilih warung, isi nama karyawan, tekan **Buat Kode Karyawan**.
4. **Kirim Tautan** (WA) ke karyawan, atau bagikan kodenya. Karyawan masuk lewat opsi **Karyawan** di layar awal dengan kode tersebut.
5. Kelola: **Cabut/Aktifkan**, **Lepas HP** (pindah perangkat), **Hapus** (setelah dicabut).

### 10. Cek stok (Premium)
1. Gunakan menu/fitur **Cek Stok** untuk hitung stok saat serah terima, simpan nilai stok per siklus, dan lihat selisihnya di Rekap.

### 11. Pengingat omset
1. Buka **Pengaturan** → grup **Pengingat 09:00** → aktifkan pengingat harian (khusus Premium).
2. Gunakan **Tes Pengingat** untuk memastikan notifikasi muncul. Izin notifikasi Android harus diizinkan.

## Info teknis
- Package: `com.rffamily.warmad` (Android 7.0+). APK universal (disarankan) dan arm64.
- Backend sama dengan web: `https://omsetwarmad.click` (API).
- Rilis dibangun & ditandatangani otomatis via GitHub Actions (lihat [`docs/RELEASE.md`](docs/RELEASE.md)).

## Pengembangan
```bash
flutter pub get
flutter test
flutter run
```

Build rilis manual: lihat [`docs/BUILD_RELEASE.md`](docs/BUILD_RELEASE.md). Kunci/password **jangan** di-commit.
