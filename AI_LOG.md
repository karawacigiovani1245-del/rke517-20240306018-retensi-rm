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
3. Memastikan pesan konfirmasi yang diharapkan: `Berkas RM-0001 tersimpan. Jatuh tempo 10 Januari 2025, status Menunggu.`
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
