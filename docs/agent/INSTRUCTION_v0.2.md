# Instruction v0.2 — Form Pencatatan Retensi

## Tujuan
Buat form sederhana untuk menyimpan satu data berkas rekam medis menggunakan data fiktif. Fokus versi ini hanya pada input dan penyimpanan data. Jangan menambahkan fitur pencarian, pengeditan, penghapusan, atau laporan.

## Field form
Tampilkan empat field berikut dengan label yang sama persis:

1. **No. RM (fiktif)** — input teks.
2. **Tanggal Kunjungan Terakhir** — input tanggal.
3. **Tanggal Jatuh Tempo Retensi** — input tanggal.
4. **Status Retensi** — pilihan dengan tiga opsi: Menunggu, Siap Retensi, Selesai Retensi.

## Aturan wajib isi
Keempat field wajib diisi sebelum data dapat disimpan. Jika satu atau lebih field masih kosong:
- Jangan simpan data.
- Tampilkan pesan persis: **"Semua field wajib diisi."**
- Pertahankan nilai yang sudah dimasukkan agar pengguna dapat melengkapinya.

## Perilaku tombol Simpan
Jika semua field sudah diisi:
- Simpan satu record dengan seluruh nilai field.
- Data harus tetap tersedia setelah halaman dimuat ulang (gunakan penyimpanan lokal browser yang sesuai, misalnya localStorage).
- Tampilkan pesan sukses persis: **"Berkas RM-0001 tersimpan. Jatuh tempo 10 Januari 2025, status Menunggu."**
- Pesan contoh di atas adalah teks konfirmasi yang diminta tugas; untuk record lain, gunakan nomor RM, tanggal jatuh tempo, dan status dari record yang benar-benar disimpan dengan format kalimat yang sama.

## Contoh data uji fiktif
- No. RM (fiktif): RM-0001
- Tanggal Kunjungan Terakhir: 10 Januari 2020
- Tanggal Jatuh Tempo Retensi: 10 Januari 2025
- Status Retensi: Menunggu

## Batasan
- Semua nama, nomor, dan data harus fiktif.
- Jangan gunakan data pasien sungguhan.
- Belum perlu membuat daftar, pencarian, filter, edit, hapus, atau fitur v0.3.
- Buat aplikasi di folder `app/` pada repository ini.
- Gunakan antarmuka berbahasa Indonesia dan sederhana agar mudah digunakan petugas rekam medis.

## Pemeriksaan hasil
1. Isi form dengan contoh data fiktif RM-0001 di atas.
2. Klik Simpan.
3. Pastikan pesan sukses tampil dengan isi yang diminta.
4. Muat ulang halaman.
5. Pastikan record yang tadi disimpan masih tersedia dan nilainya tetap sama.
