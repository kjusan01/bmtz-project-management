# Field & Validation — FR-K6-005: Penerbitan Tanda Terima Sementara

## Daftar Field dan Aturan Validasi

| Nama Field | Tipe Data | Sumber / Input | Wajib | Aturan Validasi | Pesan Error / Keterangan |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `status_simpan` | Enum | Sistem (Read-Only) | Ya | Salah satu dari: `Tersimpan Lokal (Offline)` atau `Tersinkronisasi`. | Ditampilkan sebagai badge status penyimpanan pada layar konfirmasi (Screen 1). |
| `nomor_rujukan` | String | Auto-generated (Sistem) | Ya | Tidak boleh kosong; unik secara lokal; format baku `BMTZ-YYYYMMDD-BOOTHID-XXXX` (contoh: `BMTZ-20261205-B01-0014`). | "Data transaksi tidak ditemukan." / "Nomor rujukan tidak valid." |
| `waktu_transaksi` | DateTime | Auto-generated (Sistem) | Ya | Format tampilan `DD/MM/YYYY HH:mm WIB`; tidak boleh null. | "Waktu transaksi tidak valid." |
| `nama_booth` | String | Data Sesi Booth Aktif | Ya | Read-only; diambil otomatis dari sesi booth berstatus `OPEN` (maks. 100 karakter). | "Informasi booth tidak tersedia." |
| `nama_petugas` | String | Data Petugas Login | Ya | Read-only; diambil otomatis dari akun petugas yang sedang login (maks. 100 karakter). | "Identitas petugas tidak tersedia." |
| `nama_donatur` | String | Data Donasi (FR-001) | Ya | Min. 2 karakter, maks. 100 karakter; otomatis terisi `"Hamba Allah"` jika donatur anonim. | "Nama donatur tidak boleh kosong." |
| `program_donasi` | String | Data Donasi (FR-001) | Ya | Read-only; sesuai kategori/program donasi aktif yang dipilih saat pencatatan. | "Program donasi tidak valid." |
| `nominal` | Integer | Data Donasi (FR-001) | Ya | Bilangan bulat positif (`>= 1000`); ditampilkan dalam format rupiah (contoh: `Rp 500.000`). | "Nominal donasi tidak valid." |
| `metode_pembayaran` | Enum | Data Donasi (FR-001) | Ya | Salah satu dari: `TUNAI`, `QRIS`, `EDC`. | "Metode pembayaran tidak valid." |
| `id_referensi_eksternal` | String | Data Donasi (FR-001) | Kondisional | **Wajib** tampil jika `metode_pembayaran` adalah `QRIS` atau `EDC` (6–50 karakter alfanumerik/strip). Disembunyikan jika `TUNAI`. | "ID Referensi Eksternal tidak ditemukan untuk pembayaran nontunai." |
| `status_dokumen` | String (Static) | Sistem (Read-Only) | Ya | Wajib menampilkan teks peringatan: *"TANDA TERIMA SEMENTARA — Bukan Bukti Donasi Resmi. Bukti donasi resmi diterbitkan oleh sistem pusat setelah sinkronisasi."* | Tidak dapat diedit atau dihapus oleh petugas. |
| `aksi_cetak` | Trigger / Boolean | Aksi Petugas | Opsional | Mengecek status koneksi printer termal dan ketersediaan kertas sebelum mengirim perintah cetak. | "Printer tidak terhubung. Gunakan tampilan layar sebagai tanda terima sementara." |

## Aturan Konsistensi Data
1. Seluruh *field* pada layar **Konfirmasi Penyimpanan (Screen 1)** dan **Pratinjau Tanda Terima Sementara (Screen 2)** bersifat *read-only* (tidak dapat diubah langsung di halaman tanda terima).
2. Jika petugas mencetak ulang tanda terima dari riwayat transaksi lokal (Alur Alternatif A2), sistem wajib menampilkan `nomor_rujukan` dan `waktu_transaksi` asli tanpa membangkitkan nomor baru.