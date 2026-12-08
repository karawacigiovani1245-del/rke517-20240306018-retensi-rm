# Pengujian v0.3 — Find and Fix Retention Records

Dokumen ini mencatat pemeriksaan aplikasi v0.3. Gunakan hanya data fiktif. Status PASS hanya boleh diberikan setelah langkah terkait benar-benar diuji langsung di browser.

## Data uji fiktif

| No. RM | Tanggal Kunjungan Terakhir | Tanggal Jatuh Tempo Retensi | Status Retensi |
|---|---|---|---|
| RM-0001 | 10-01-2024 | 10-01-2025 | Menunggu |
| RM-0002 | 10-01-2024 | 10-02-2025 | Siap Retensi |
| RM-0003 | 15-02-2024 | 10-03-2025 | Selesai Retensi |

## Tahap 1 — Daftar, pengurutan, dan overdue

1. Buka aplikasi v0.3.
2. Jika belum ada data, pilih **Muat 3 data contoh fiktif**.
3. Pastikan ketiga data tampil dengan No. RM, tanggal kunjungan terakhir, tanggal jatuh tempo, dan status.
4. Pastikan RM-0001 dan RM-0002 memiliki tanggal kunjungan terakhir yang sama.
5. Pastikan urutan tanggal jatuh tempo dari yang paling awal.
6. Pastikan tanggal jatuh tempo yang sudah lewat diberi penanda **Terlambat**.

**Hasil yang diharapkan:** tiga record tampil, urutan benar, dan record overdue terlihat jelas.

**Hasil aktual:** Belum diuji ulang setelah perbaikan review.

**Status:** NOT TESTED.

## Tahap 2 — Pencarian dan filter status

1. Masukkan `0001` pada kolom pencarian.
2. Pastikan RM-0001 ditemukan.
3. Ubah pencarian menjadi `rm-0001`; pastikan hasil tetap ditemukan.
4. Kosongkan pencarian dan pilih filter **Menunggu**.
5. Pastikan hanya record berstatus Menunggu yang tampil.
6. Saat pencarian tetap terisi, ubah filter status. Pastikan kedua kriteria bekerja bersama.
7. Masukkan `RM-9999`; pastikan pesan berikut tampil: `Tidak ada berkas "RM-9999". Periksa nomornya atau hapus filter status.`
8. Kosongkan pencarian, pilih status yang tidak memiliki record yang cocok, dan pastikan pesan filter tampil tanpa nomor RM kosong.
9. Tekan **Hapus Filter Status** dan pastikan pencarian yang sedang diketik tidak ikut terhapus.

**Hasil yang diharapkan:** pencarian sebagian tidak peka huruf besar/kecil, filter dapat dikombinasikan, pesan hasil kosong sesuai konteks, dan kontrol tetap dapat digunakan.

**Hasil aktual:** Belum diuji ulang setelah perbaikan review.

**Status:** NOT TESTED.

## Tahap 3 — Identifikasi record dan form edit

1. Tampilkan seluruh record.
2. Pilih tombol **Ubah** pada RM-0002.
3. Pastikan form **Ubah Status Retensi** terbuka.
4. Pastikan No. RM menampilkan RM-0002 dan status awalnya sesuai data.
5. Pastikan hanya pilihan status yang dapat diubah; No. RM tidak dapat diedit.

**Hasil yang diharapkan:** form menunjukkan record yang benar dan hanya status yang dapat diubah.

**Hasil aktual:** Belum diuji ulang setelah perbaikan review.

**Status:** NOT TESTED.

## Tahap 4 — Batal tanpa menyimpan

1. Buka form edit RM-0001 yang status awalnya Menunggu.
2. Ubah pilihan status menjadi Siap Retensi.
3. Tekan **Batal**.
4. Pastikan form edit tertutup dan status RM-0001 tetap Menunggu.
5. Pastikan pesan berikut tampil: `Perubahan status dibatalkan. Status berkas tetap Menunggu.`
6. Ulangi dengan pencarian dan filter aktif; pastikan keduanya tetap terpilih setelah Batal.

**Hasil yang diharapkan:** tidak ada perubahan tersimpan, pesan pembatalan tepat, pencarian dan filter dipertahankan.

**Hasil aktual:** Belum diuji ulang setelah perbaikan review.

**Status:** NOT TESTED.

## Tahap 5 — Simpan dan refresh

1. Buka kembali RM-0001.
2. Ubah status dari Menunggu menjadi Siap Retensi.
3. Tekan **Simpan Perubahan**.
4. Pastikan pesan berikut tampil: `Berkas RM-0001: status Menunggu → Siap Retensi.`
5. Pastikan hanya RM-0001 yang berubah.
6. Refresh browser dan pastikan status baru tetap tersimpan.
7. Ulangi dengan filter status aktif. Jika record tidak lagi sesuai filter, pastikan pesan keberhasilan menjelaskan bahwa record tidak lagi tampil karena filter.

**Hasil yang diharapkan:** perubahan tersimpan untuk record yang dipilih, pesan konfirmasi tepat, dan data bertahan setelah refresh.

**Hasil aktual:** Belum diuji ulang setelah perbaikan review.

**Status:** NOT TESTED.

## Tahap 6 — Simulasi kegagalan penyimpanan

Tahap ini bersifat pemeriksaan tambahan. Lakukan hanya jika dapat dilakukan dengan aman di browser pengujian.

1. Siapkan data fiktif dan buka form edit.
2. Simulasikan kegagalan `localStorage.setItem` pada lingkungan pengujian browser.
3. Tekan **Simpan Perubahan**.
4. Pastikan pesan persis berikut tampil: `Perubahan belum tersimpan. Silakan coba lagi.`
5. Pastikan form edit tetap terbuka dan record di daftar tidak berubah.
6. Pulihkan fungsi penyimpanan browser sebelum melanjutkan pengujian lain.

**Hasil yang diharapkan:** data lama tidak berubah dan form edit tetap terbuka ketika penyimpanan gagal.

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Tahap 7 — Daftar kosong

1. Buka aplikasi pada browser pengujian yang belum memiliki data v0.3 maupun data migrasi v0.2.
2. Pastikan tabel tidak ditampilkan sebagai daftar berisi data.
3. Pastikan pesan persis berikut tampil: `Belum ada berkas RM yang tersimpan.`

**Hasil yang diharapkan:** tampilan daftar kosong terpisah dari kondisi pencarian/filter tanpa hasil.

**Hasil aktual:** Belum diuji.

**Status:** NOT TESTED.

## Rekap hasil pengujian

| Tahap | Pengujian | Status |
|---|---|---|
| 1 | Daftar, pengurutan, dan overdue | NOT TESTED |
| 2 | Pencarian dan filter | NOT TESTED |
| 3 | Identifikasi record dan form edit | NOT TESTED |
| 4 | Batal tanpa menyimpan | NOT TESTED |
| 5 | Simpan dan refresh | NOT TESTED |
| 6 | Simulasi kegagalan penyimpanan | NOT TESTED |
| 7 | Daftar kosong | NOT TESTED |

**Catatan:** perbaikan kode sudah dilakukan, tetapi semua tahap di atas harus tetap NOT TESTED sampai diuji ulang langsung di browser. Jangan mengubah status menjadi PASS hanya berdasarkan pemeriksaan kode.

