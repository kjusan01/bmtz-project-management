# Field & Validation — FR-K6-006: Ringkasan Penutupan Sesi Booth

## Daftar Field dan Aturan Validasi

| Nama Field | Tipe Data | Sumber / Input | Wajib | Aturan Validasi | Pesan Error / Keterangan |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `sesi_booth_id` | String | Pilihan / Sesi Aktif | Ya | Harus merujuk pada ID sesi booth yang terdaftar di penyimpanan lokal/sistem (contoh: `#BOOTH-01`). | "Data sesi booth tidak ditemukan." |
| `status_sesi` | Enum | Data Sesi Booth | Ya | Salah satu dari: `OPEN` (pratinjau berjalan) atau `CLOSED` (final / *read-only*). | "Status sesi tidak valid." |
| `lokasi_booth` | String | Data Sesi Booth | Ya | Read-only; maksimal 100 karakter (contoh: `Booth Masjid Tazkia`). | "Lokasi booth tidak tersedia." |
| `nama_petugas` | String | Data Sesi Booth | Ya | Read-only; maksimal 100 karakter; nama petugas yang bertugas pada sesi tersebut. | "Nama petugas tidak tersedia." |
| `waktu_buka` | DateTime | Data Sesi Booth | Ya | Format tampilan `DD/MM/YYYY HH:mm WIB`; tidak boleh null. | "Waktu buka sesi tidak valid." |
| `waktu_tutup` | DateTime | Sistem saat tutup sesi | Kondisional | Format `DD/MM/YYYY HH:mm WIB`; wajib ada jika `status_sesi = CLOSED` dan harus `>= waktu_buka`. | "Waktu penutupan sesi tidak boleh lebih awal dari waktu buka." |
| `jumlah_trx_tunai` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; jumlah transaksi valid dengan `metode_pembayaran = TUNAI`. | - |
| `total_tunai` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; subtotal nominal `TUNAI` sekaligus menjadi nilai **Dasar Serah Terima Uang Tunai**. | Nilai pada kotak serah terima tunai wajib sama persis dengan `total_tunai`. |
| `jumlah_trx_qris` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; jumlah transaksi valid dengan `metode_pembayaran = QRIS`. | - |
| `total_qris` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; subtotal nominal transaksi `QRIS`. | - |
| `jumlah_trx_edc` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; jumlah transaksi valid dengan `metode_pembayaran = EDC`. | - |
| `total_edc` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; subtotal nominal transaksi `EDC`. | - |
| `total_transaksi` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; wajib sama dengan `jumlah_trx_tunai + jumlah_trx_qris + jumlah_trx_edc`. | "Inkonsistensi perhitungan total transaksi." |
| `grand_total` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; wajib sama dengan `total_tunai + total_qris + total_edc`. | "Inkonsistensi perhitungan total nominal." |
| `jumlah_tersinkron` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0` dan `<= total_transaksi`; jumlah transaksi pada sesi berstatus `SYNCED`. | Ditampilkan pada indikator status sinkronisasi (mis. `93/95 Tersinkron`). |
| `jumlah_belum_sinkron` | Integer | Agregasi Sistem | Ya | Bilangan bulat `>= 0`; wajib sama dengan `total_transaksi - jumlah_tersinkron` (status `PENDING_SYNC` atau `FAILED`). | Jika `> 0`, sistem wajib menampilkan banner peringatan sinkronisasi. |
| `format_ekspor` | Enum | Aksi Pengguna | Kondisional | Wajib salah satu dari: `PDF`, `CSV`, atau `PRINT` saat pengguna menekan tombol ekspor/cetak. | "Format ekspor laporan tidak didukung." |
| `nama_penanggung_jawab` | String | Data Sesi / Input Serah Terima | Opsional | Maksimal 100 karakter; ditampilkan pada kolom tanda tangan **Penanggung Jawab Booth (Yang Menerima)** di dokumen cetak (Screen 2). | "Nama penanggung jawab maksimal 100 karakter." |

## Aturan Konsistensi Data
1. Jika `total_transaksi = 0`, seluruh baris metode pembayaran menampilkan jumlah `0` dan nominal `Rp 0`, disertai pesan *"Tidak ada transaksi donasi pada sesi ini"*.
2. Transaksi yang masih berstatus `PENDING_SYNC` atau `FAILED` tetap wajib masuk ke dalam perhitungan agregasi agar angka serah terima kas sesuai dengan uang fisik yang diterima di booth.
3. Ketika `status_sesi` sudah berubah menjadi `CLOSED`, seluruh angka agregasi terkunci (*read-only*) dan tidak boleh berubah akibat input transaksi baru.