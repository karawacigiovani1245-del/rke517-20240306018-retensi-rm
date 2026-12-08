# Pengujian v0.3 — Find and Fix Retention Records

Dokumen ini digunakan untuk mencatat pengujian aplikasi v0.3. Jalankan setiap tahap langsung di browser menggunakan data fiktif. Jangan mengubah status menjadi PASS sebelum langkah benar-benar dicoba.

## Data uji fiktif

Gunakan minimal tiga data berikut. Sesuaikan tanggal jatuh tempo bila aplikasi memerlukan tanggal yang berbeda untuk menguji penanda terlambat.

| No. RM | Tanggal Kunjungan Terakhir | Tanggal Jatuh Tempo Retensi | Status Retensi |
|---|---|---|---|
| RM-0001 | 10-01-2024 | 10-01-2025 | Menunggu |
| RM-0002 | 10-01-2024 | 10-02-2025 | Siap Retensi |
| RM-0003 | 15-02-2024 | 10-03-2025 | Selesai Retensi |

Catatan: seluruh nomor dan tanggal di atas adalah data simulasi. Pastikan tanggal jatuh tempo yang sudah lewat sesuai tanggal saat pengujian dilakukan agar penanda overdue dapat diperiksa.

## Tahap 1 — Periksa daftar dan pengurutan berkas

**Langkah:**
1. Buka aplikasi v0.3.
2. Pastikan minimal tiga data fiktif tersedia. Jika belum, masukkan data uji di atas melalui form aplikasi.
3. Periksa kolom No. RM, Tanggal Kunjungan Terakhir, Tanggal Jatuh Tempo Retensi, dan Status Retensi.
4. Bandingkan urutan tanggal jatuh tempo dari yang paling awal sampai paling akhir.
5. Periksa apakah berkas yang sudah melewati tanggal jatuh tempo memiliki penanda visual yang jelas.

**Hasil yang diharapkan:**
- Minimal tiga berkas tampil.
- RM-0001 dan RM-0002 memiliki tanggal kunjungan terakhir yang sama.
- Daftar diurutkan berdasarkan tanggal jatuh tempo paling awal.
- Berkas yang sudah overdue terlihat berbeda dari berkas lainnya.

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Tahap 2 — Uji pencarian sebagian dan filter status

**Langkah:**
1. Pada kolom pencarian, masukkan `0001`.
2. Pastikan berkas RM-0001 ditemukan.
3. Ubah pencarian menjadi huruf kecil, misalnya `rm-0001`.
4. Pastikan hasil tetap ditemukan (pencarian tidak membedakan huruf besar dan kecil).
5. Hapus pencarian, lalu pilih filter status `Menunggu`.
6. Pastikan hanya berkas dengan status Menunggu yang tampil.
7. Masukkan pencarian sebagian `0001` sambil filter Menunggu masih aktif.
8. Ganti filter ke status lain dan pastikan hasil mengikuti kedua kriteria.
9. Masukkan teks yang tidak cocok, misalnya `RM-9999`.

**Hasil yang diharapkan:**
- Pencarian sebagian dan pencarian huruf kecil menemukan berkas yang benar.
- Filter status bekerja sendiri maupun bersama pencarian.
- Untuk pencarian yang tidak cocok, tampil pesan: `Tidak ada berkas "RM-9999". Periksa nomornya atau hapus filter status.`
- Teks pencarian dan pilihan filter tetap terlihat agar dapat diperbaiki.

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Tahap 3 — Pastikan berkas dapat dibedakan

**Langkah:**
1. Hapus pencarian dan filter agar semua hasil tampil.
2. Perhatikan dua data yang memiliki tanggal kunjungan terakhir sama.
3. Pastikan setiap baris menampilkan No. RM dan Tanggal Kunjungan Terakhir.
4. Periksa juga tanggal jatuh tempo dan status pada baris yang sama.
5. Pilih RM-0002 dan pastikan form edit menunjukkan data RM-0002, bukan data RM-0001.

**Hasil yang diharapkan:**
- Setiap baris memiliki identitas yang cukup untuk membedakan berkas.
- Form edit membuka data milik nomor RM yang dipilih.

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Tahap 4 — Uji edit dan tombol Cancel

**Langkah:**
1. Cari dan pilih RM-0001.
2. Buka form edit.
3. Pastikan No. RM dan status awal `Menunggu` terisi dengan benar.
4. Ubah status menjadi `Siap Retensi`.
5. Tekan tombol Cancel, bukan Save.
6. Kembali ke daftar dan cari RM-0001.
7. Periksa statusnya. Coba kembali ke daftar dengan pencarian dan filter yang sebelumnya digunakan.

**Hasil yang diharapkan:**
- Form edit terisi dengan data berkas yang dipilih.
- Setelah Cancel, status RM-0001 tetap `Menunggu`.
- Tidak ada perubahan yang tersimpan.
- Pencarian dan filter sebelumnya tetap dipertahankan.
- Pesan pembatalan tampil: `Perubahan status dibatalkan. Status berkas tetap Menunggu.`

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Tahap 5 — Uji simpan, konfirmasi, dan persistensi

**Langkah:**
1. Cari dan buka kembali RM-0001.
2. Pastikan status awal masih `Menunggu`.
3. Ubah status menjadi `Siap Retensi`.
4. Tekan Save.
5. Periksa pesan konfirmasi.
6. Periksa daftar dan pastikan status RM-0001 berubah menjadi `Siap Retensi`.
7. Refresh halaman browser.
8. Cari kembali RM-0001 dan periksa statusnya.

**Hasil yang diharapkan:**
- Pesan konfirmasi sesuai pola: `Berkas RM-0001: status Menunggu → Siap Retensi.`
- Hanya status berkas RM-0001 yang berubah.
- Daftar menampilkan status baru.
- Setelah refresh, status tetap `Siap Retensi`.

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Rekap hasil pengujian

| Tahap | Pengujian | Status |
|---|---|---|
| 1 | Daftar, pengurutan, dan penanda overdue | NOT TESTED |
| 2 | Pencarian sebagian dan filter status | NOT TESTED |
| 3 | Identifikasi berkas yang benar | NOT TESTED |
| 4 | Edit dan Cancel tanpa menyimpan | NOT TESTED |
| 5 | Save, pesan konfirmasi, dan refresh | NOT TESTED |

## Catatan penguji

- Tanggal overdue bergantung pada tanggal saat aplikasi diuji. Jika semua tanggal jatuh tempo pada data contoh belum lewat, gunakan tanggal fiktif yang sudah lewat untuk menguji penanda overdue.
- Jika hasil aktual berbeda dari hasil yang diharapkan, tulis perilaku yang benar-benar terjadi dan tandai tahap sebagai FAIL.
- Ubah status menjadi PASS hanya setelah semua langkah pada tahap tersebut berhasil dicoba langsung di browser.
- Jangan masukkan data pasien asli.
