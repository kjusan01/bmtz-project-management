# FR-06: Ringkasan Penutupan Sesi Booth

## User Story
**Sebagai** Petugas Booth dan Penanggung Jawab Booth,  
**Saya ingin** melihat ringkasan penutupan sesi booth yang mengelompokkan jumlah dan total nominal donasi berdasarkan metode pembayaran,  
**Agar** tersedia angka rekapitulasi yang akurat sebagai dasar serah terima uang tunai pada akhir sesi operasional booth.

## Aktor
* **Petugas Booth** (memicu penutupan sesi dan menyerahkan uang tunai).
* **Penanggung Jawab Booth** (meninjau ringkasan penutupan sesi sebagai dasar serah terima uang tunai).

## Prakondisi (Precondition)
1. Petugas telah login ke sistem.
2. Terdapat sesi operasional booth yang sedang berjalan (`OPEN`) dan akan ditutup, atau sesi yang baru saja ditutup (`CLOSED`).

## Alur Utama (Main Flow)
1. Petugas atau Penanggung Jawab Booth membuka menu **Penutupan Sesi / Ringkasan Sesi**.
2. Sistem menampilkan identitas sesi booth (ID Sesi, lokasi booth, nama petugas, waktu buka, dan waktu tutup).
3. Sistem secara otomatis menghitung dan mengelompokkan seluruh transaksi donasi pada sesi tersebut berdasarkan metode pembayaran (**Tunai**, **QRIS**, dan **EDC**), termasuk jumlah transaksi dan subtotal nominal tiap metode.
4. Sistem menampilkan **Total Keseluruhan Donasi** serta menyorot angka **Total Uang Tunai (Dasar Serah Terima Kas)**.
5. Sistem menampilkan indikator kelengkapan sinkronisasi data pada sesi tersebut (jumlah transaksi sudah tersinkron vs belum tersinkron).
6. Petugas dapat menekan tombol **Cetak Ringkasan** atau **Simpan / Ekspor Ringkasan (PDF/CSV)** sebagai dokumen pendamping serah terima.

## Alur Alternatif (Alternative Flow)
* **A1 — Sesi Tanpa Transaksi:** Jika sesi ditutup tanpa ada satu pun donasi yang tercatat, sistem tetap menampilkan tabel ringkasan dengan jumlah transaksi `0` dan total nominal `Rp 0` untuk seluruh metode pembayaran beserta keterangan *"Tidak ada transaksi donasi pada sesi ini"*.
* **A2 — Melihat Ringkasan Sesi Sebelumnya:** Penanggung Jawab Booth dapat memilih sesi lama berstatus `CLOSED` dari daftar riwayat sesi untuk meninjau ulang ringkasannya (bersifat *read-only*).

## Alur Pengecualian (Exception Flow)
* **E1 — Masih Ada Data Belum Tersinkronisasi:** Jika masih terdapat transaksi berstatus `PENDING_SYNC` atau `FAILED` saat penutupan sesi, sistem tetap menghitung transaksi lokal tersebut ke dalam ringkasan, namun menampilkan banner peringatan *"Terdapat X transaksi yang belum tersinkronisasi ke sistem pusat. Pastikan perangkat segera disinkronkan saat koneksi tersedia."*
* **E2 — Tidak Ada Sesi yang Dipilih / Ditemukan:** Jika ID sesi tidak valid, sistem menampilkan pesan *"Data sesi booth tidak ditemukan"*.

## Aturan Bisnis (Business Rules)
1. Perhitungan ringkasan harus mencakup seluruh transaksi valid pada sesi terkait, baik yang sudah tersinkron maupun yang masih berada di penyimpanan lokal (*offline*).
2. Total keseluruhan (`grand_total`) wajib sama persis dengan penjumlahan subtotal Tunai, QRIS, dan EDC.
3. Nilai **Dasar Serah Terima Uang Tunai** diambil khusus dari subtotal metode pembayaran **Tunai** (tidak mencampur nominal QRIS/EDC).
4. Setelah sesi berstatus `CLOSED`, angka pada ringkasan bersifat tetap (*read-only*) dan tidak dapat ditambah transaksi baru.
5. *Catatan Konfirmasi:* Cakupan alur serah terima kas berjenjang dan pencatatan selisih kas (*cash variance*) akan disesuaikan setelah mendapat konfirmasi final pihak BMTZ.

## Kriteria Penerimaan (Acceptance Criteria)
* Ringkasan penutupan sesi menampilkan rincian jumlah transaksi dan total nominal yang akurat untuk setiap metode pembayaran (Tunai, QRIS, EDC).
* Nilai dasar serah terima uang tunai terpisah dengan jelas dari total pembayaran nontunai.
* Sistem menampilkan peringatan yang jelas apabila masih ada transaksi dalam sesi yang belum tersinkronisasi ke sistem pusat.

## UI Mockup

### Screen 1: Ringkasan Penutupan Sesi Booth
![Ringkasan Penutupan Sesi Booth](./ui-mockup/ringkasan-penutupan-sesi.png)

### Screen 2: Pratinjau Cetak / Ekspor Ringkasan Serah Terima
![Pratinjau Cetak Ringkasan](./ui-mockup/preview-cetak-ringkasan.png)
