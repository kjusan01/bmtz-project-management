# Field & Validation — FR-005: Penerbitan Tanda Terima Sementara

| Nama Field | Tipe Data | Sumber / Input | Wajib | Aturan Validasi | Pesan Error / Keterangan |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `nomor_rujukan` | String | Auto-generated (Sistem) | Ya | Tidak boleh kosong; unik lokal; format baku mis. `BMTZ-123`. | "Nomor rujukan tidak ditemukan." |
| `waktu_transaksi` | DateTime | Auto-generated (Sistem) | Ya | Format tampilan `DD/MM/YYYY HH:mm WIB`; tidak boleh null. | "Waktu transaksi tidak valid." |
| `nama_booth` | String | Data Sesi Booth Aktif | Ya | Diambil otomatis dari sesi booth aktif (maks. 100 karakter). | "Informasi booth tidak tersedia." |
| `nama_petugas` | String | Data Petugas Login | Ya | Diambil otomatis dari akun petugas yang bertugas (maks. 100 karakter). | "Identitas petugas tidak tersedia." |
| `nama_donatur` | String | Data Donasi (FR-001) | Ya | Minimal 2 karakter; default `"Hamba Allah"` jika donatur anonim. | "Nama donatur tidak boleh kosong." |
| `program_donasi` | String | Data Donasi (FR-001) | Ya | Harus sesuai program aktif yang dipilih saat pencatatan. | "Program donasi tidak valid." |
| `nominal` | Integer | Data Donasi (FR-001) | Ya | Bilangan bulat positif (`>= 1000`); ditampilkan dengan format rupiah (`Rp 500.000`). | "Nominal tidak valid." |
| `metode_pembayaran` | Enum | Data Donasi (FR-001) | Ya | Salah satu dari: `TUNAI`, `QRIS`, `EDC`. | "Metode pembayaran tidak valid." |
| `id_referensi_eksternal` | String | Data Donasi (FR-001) | Kondisional | Wajib tampil jika `metode_pembayaran` adalah `QRIS` atau `EDC`; disembunyikan jika `TUNAI`. | - |
| `status_dokumen` | String (Static) | Sistem (Read-Only) | Ya | Wajib menampilkan teks: *"TANDA TERIMA SEMENTARA — Bukan Bukti Donasi Resmi"*. | Tidak dapat diubah oleh petugas. |
| `aksi_cetak` | Boolean / Trigger | Aksi Petugas | Opsional | Memeriksa koneksi printer termal sebelum mengirim perintah cetak. | "Printer tidak terhubung. Gunakan tampilan layar." |