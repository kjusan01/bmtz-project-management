# FR-05: Penerbitan Tanda Terima Sementara

## User Story
**Sebagai** Petugas Booth,  
**Saya ingin** menerbitkan tanda terima sementara yang memuat nomor rujukan donasi apabila diminta oleh donatur (baik saat perangkat online maupun offline),  
**Agar** donatur memiliki bukti sementara atas donasi yang telah diserahkan di booth sebelum bukti donasi resmi diterbitkan oleh sistem pusat.

## Aktor
* **Petugas Booth** (aktor utama yang menerbitkan tanda terima sementara).
* **Donatur** (pihak yang meminta dan menerima tanda terima sementara).

## Prakondisi (Precondition)
1. Sesi operasional booth berstatus aktif (`OPEN`).
2. Transaksi donasi telah berhasil dicatat dan tersimpan di penyimpanan lokal perangkat petugas (FR-001).
3. Sistem telah membangkitkan **Nomor Rujukan Donasi** secara unik pada transaksi tersebut.

## Alur Utama (Main Flow)
1. Setelah donasi berhasil disimpan, sistem menampilkan layar konfirmasi penyimpanan yang memuat Nomor Rujukan Donasi beserta tombol **Terbitkan Tanda Terima Sementara**.
2. Donatur meminta tanda terima atas donasinya.
3. Petugas menekan tombol **Terbitkan Tanda Terima Sementara**.
4. Sistem menampilkan pratinjau Tanda Terima Sementara yang berisi nomor rujukan donasi, tanggal/waktu, identitas booth & petugas, nama donatur, program/peruntukan, nominal, metode pembayaran, serta keterangan tegas **"Tanda Terima Sementara — Bukan Bukti Donasi Resmi"**.
5. Petugas mencetak tanda terima melalui printer termal atau memperlihatkan tampilan layar agar dapat difoto oleh donatur.
6. Petugas menekan tombol **Selesai / Transaksi Baru** untuk kembali ke halaman pencatatan donasi.

## Alur Alternatif (Alternative Flow)
* **A1 — Donatur Tidak Meminta Tanda Terima:** Pada langkah 2, jika donatur tidak memerlukan tanda terima sementara, petugas langsung menekan tombol **Selesai / Transaksi Baru** tanpa menerbitkan tanda terima.
* **A2 — Cetak Ulang dari Riwayat Transaksi:** Jika donatur kembali ke booth dan meminta tanda terima pada sesi yang sama, petugas membuka daftar transaksi lokal, memilih transaksi terkait, lalu menekan **Lihat / Terbitkan Tanda Terima Sementara**.

## Alur Pengecualian (Exception Flow)
* **E1 — Printer Termal Tidak Terhubung / Kertas Habis:** Ketika petugas menekan tombol cetak dan printer tidak terdeteksi, sistem menampilkan pesan peringatan *"Printer tidak terhubung. Gunakan tampilan layar sebagai tanda terima sementara"* tanpa menghapus data transaksi.
* **E2 — Data Transaksi Tidak Ditemukan:** Jika nomor rujukan tidak valid saat akses dari riwayat, sistem menampilkan pesan *"Data transaksi tidak ditemukan"*.

## Aturan Bisnis (Business Rules)
1. Penerbitan tanda terima sementara bersifat opsional (diterbitkan hanya apabila diminta donatur).
2. Tanda terima sementara wajib bisa diterbitkan dalam kondisi perangkat tanpa koneksi internet (*offline*).
3. Setiap tanda terima sementara wajib mencantumkan **Nomor Rujukan Donasi** yang unik.
4. Tanda terima sementara wajib memuat keterangan bahwa dokumen tersebut **bukan bukti donasi resmi** (bukti donasi resmi diterbitkan oleh subsistem Akun Donatur dan Bukti Donasi setelah data tersinkronisasi).

## Kriteria Penerimaan (Acceptance Criteria)
* Sistem mampu menampilkan pratinjau tanda terima sementara dalam kondisi *offline* maupun *online*.
* Nomor rujukan donasi, nominal, metode pembayaran, dan keterangan *"Tanda Terima Sementara — Bukan Bukti Donasi Resmi"* tampil lengkap dan akurat.
* Jika printer tidak tersedia, petugas tetap dapat menampilkan tanda terima di layar perangkat.

## UI Mockup

### Screen 1: Konfirmasi Penyimpanan & Opsi Terbitkan Tanda Terima
![Konfirmasi Terbit Tanda Terima](./ui-mockup/konfirmasi-terbit-tanda-terima.png)

### Screen 2: Pratinjau Tanda Terima Sementara
![Pratinjau Tanda Terima Sementara](./ui-mockup/tanda-terima-sementara.png)
