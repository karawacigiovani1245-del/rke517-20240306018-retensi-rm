# AI Log — v0.2 Form

## Sesi 1 — Pembuatan form dan pengujian penyimpanan

- **Tanggal:** 8 Desember 2026
- **Versi:** v0.2
- **Branch:** `v0.2-form`
- **AI assistant:** ChatGPT

### Tujuan
Membuat form sederhana untuk menyimpan satu data berkas rekam medis menggunakan data fiktif.

### Pekerjaan yang dilakukan
- Membuat empat field: No. RM (fiktif), Tanggal Kunjungan Terakhir, Tanggal Jatuh Tempo Retensi, dan Status Retensi.
- Menjadikan seluruh field wajib diisi.
- Menambahkan pesan validasi `Semua field wajib diisi.`.
- Menyimpan satu record menggunakan `localStorage`.
- Memuat kembali nilai field dan menampilkan data tersimpan ketika halaman dibuka atau di-refresh.
- Menampilkan pesan sukses sesuai format instruksi v0.2.

### Pengujian data lengkap — RM-0001

**Data yang dimasukkan:**

| Field | Nilai |
|---|---|
| No. RM (fiktif) | RM-0001 |
| Tanggal Kunjungan Terakhir | 10 Januari 2020 |
| Tanggal Jatuh Tempo Retensi | 10 Januari 2025 |
| Status Retensi | Menunggu |

**Langkah dan hasil:**
1. Mengisi keempat field dengan nilai di atas.
2. Menekan tombol Simpan.
3. Memastikan pesan konfirmasi yang diharapkan: `Berkas RM-0001 tersimpan. Jatuh tempo 10 Januari 2025, status Menunggu.`.
4. Melakukan refresh halaman.
5. Pengguna mengonfirmasi bahwa data RM-0001 masih muncul setelah refresh. Implementasi juga mengisi kembali keempat field dari data yang tersimpan di localStorage.

**Kesimpulan:** Persistensi data setelah refresh berhasil dikonfirmasi pengguna. Data uji menggunakan identitas fiktif.

### Pemeriksaan validasi field kosong

Skenario yang diperiksa pada implementasi:
- Mengosongkan No. RM, sementara field lain diisi.
- Mengosongkan salah satu atau beberapa field tanggal/status.
- Menekan tombol Simpan.

Perilaku yang diperiksa pada kode:
- Pemeriksaan dilakukan terhadap keempat field sebelum pemanggilan `localStorage.setItem`.
- Jika ada field kosong, proses penyimpanan dihentikan.
- Pesan yang ditampilkan adalah persis `Semua field wajib diisi.`.
- Tidak ada perintah reset form pada cabang validasi, sehingga nilai field yang sudah diisi tetap dipertahankan.

**Catatan status pengujian:** Pemeriksaan validasi ini merupakan pemeriksaan implementasi/kode. Pengujian langsung di browser untuk skenario field kosong belum dikonfirmasi secara terpisah.

### Catatan review teman (PR #2)
- Implementasi inti v0.2 dinilai sesuai ruang lingkup.
- Satu record disimpan pada satu storage key; penyimpanan dan pengelolaan beberapa record akan ditangani pada v0.3.
- Validasi tanggal kunjungan dan tanggal jatuh tempo tetap dijadwalkan pada v0.4 sesuai ROADMAP.md; bukan blocker untuk v0.2.

### Batasan versi
v0.2 hanya menangani input dan penyimpanan satu record. Daftar banyak berkas, pencarian, filter, dan perubahan status belum termasuk versi ini.


---

# AI Log — v0.3 Find and Fix

## Sesi 2 — Implementasi fitur pencarian dan perubahan status

- **Tanggal:** 8 Desember 2026
- **Versi:** v0.3
- **Branch:** `v0.3-find-fix`
- **AI assistant:** ChatGPT

### Tujuan
Mengembangkan aplikasi v0.2 agar pengguna dapat menemukan berkas rekam medis fiktif, membedakan setiap berkas melalui identitasnya, dan memperbarui status retensi tanpa menghapus data.

### Pekerjaan yang tersedia pada branch
- Menambahkan daftar berkas yang menampilkan No. RM, tanggal kunjungan terakhir, tanggal jatuh tempo retensi, dan status retensi.
- Mengurutkan daftar berdasarkan tanggal jatuh tempo paling lama/terdahulu terlebih dahulu.
- Memberi penanda visual pada berkas yang sudah melewati tanggal jatuh tempo.
- Menambahkan pencarian berdasarkan sebagian No. RM dan filter status retensi.
- Menambahkan pesan ketika pencarian tidak menemukan berkas.
- Menambahkan tindakan Ubah, Simpan, dan Batal untuk memperbarui status retensi.
- Menampilkan pesan konfirmasi dengan format status lama dan status baru.
- Menyimpan kumpulan data pada `localStorage` dengan key `retensiRM_v03_records` serta membaca data v0.2 untuk migrasi awal jika data v0.3 belum tersedia.
- Menyediakan tombol untuk memuat tiga data contoh fiktif, termasuk dua data dengan tanggal kunjungan terakhir yang sama.

### Pengujian aplikasi di browser

**Hasil yang dilaporkan pengguna:**
- Pengguna telah membuka dan mencoba aplikasi v0.3 melalui browser.
- Pengguna menyampaikan bahwa aplikasi dapat dijalankan dan tidak mengalami masalah pada uji coba yang telah dilakukan.

**Batasan pencatatan hasil:**
Rincian hasil untuk setiap skenario penerimaan belum dicatat satu per satu dalam sesi ini. Karena itu, status berikut belum dinyatakan lulus sampai diperiksa dan dicatat secara spesifik:
1. Daftar menampilkan minimal tiga data fiktif dan dua data memiliki tanggal kunjungan terakhir yang sama.
2. Urutan tanggal jatuh tempo dari yang paling lama/terdahulu, serta penanda berkas terlambat.
3. Pencarian sebagian nomor RM, huruf kecil, filter status, dan pesan ketika tidak ada hasil.
4. Perubahan status berhasil disimpan, sedangkan tombol Batal tidak mengubah data.
5. Pesan konfirmasi menampilkan nomor RM, status lama, dan status baru; daftar menampilkan status terbaru.

### Data dan privasi
Seluruh data untuk pengembangan dan pengujian harus fiktif. Tidak boleh memasukkan identitas atau data pasien sungguhan.

### Batasan versi
Fitur penghapusan berkas tidak termasuk dalam ruang lingkup v0.3. Pengujian buddy review, pembukaan Pull Request, merge, dan pembuatan tag v0.3 dicatat setelah masing-masing kegiatan benar-benar dilakukan.


---

## Sesi 3 — Tindak lanjut review teman pada PR #3

- **Tanggal:** 8 Desember 2026
- **Versi:** v0.3
- **Branch:** `v0.3-find-fix`
- **Tujuan:** menindaklanjuti catatan review pada PR #3 tanpa mengubah ruang lingkup v0.3.

### Perbaikan kode
- Mengganti dropdown edit di dalam baris tabel dengan form edit terpisah.
- Menampilkan No. RM terpilih dan status retensi saat ini pada form edit; hanya status yang dapat diubah.
- Menambahkan pesan pembatalan sesuai teks instruksi dan mempertahankan pencarian serta filter.
- Menggunakan salinan data saat menyimpan perubahan status. Data pada memori baru diperbarui setelah penyimpanan localStorage berhasil.
- Jika penyimpanan status gagal, form edit tetap terbuka dan pesan `Perubahan belum tersimpan. Silakan coba lagi.` ditampilkan.
- Memperbaiki pesan hasil pencarian dan filter agar tidak menghasilkan nomor RM kosong.
- Menambahkan tombol **Hapus Filter Status** tanpa menghapus teks pencarian.
- Menggunakan pesan daftar kosong persis: `Belum ada berkas RM yang tersimpan.`.
- Menerapkan penyimpanan berbasis salinan pada penambahan data dan pemuatan data contoh agar kegagalan simpan tidak meninggalkan perubahan semu di memori.
- Mempertahankan data contoh fiktif dan tidak menambahkan fitur penghapusan.

### Status pengujian
Kode dan dokumen pengujian telah diperbarui. Pengujian ulang langsung di browser belum dilakukan setelah perubahan review. Karena itu, seluruh tahap pada `docs/testing/PENGUJIAN_v0.3.md` tetap dicatat sebagai `NOT TESTED` sampai benar-benar dijalankan.
