# Deskripsi Sistem: Kasir Restoran (POS)

Dokumen ini merupakan bahan perancangan untuk tugas besar praktikum Analisis dan Desain Berorientasi Objek dengan tema **Sistem Kasir Restoran (POS)**. 

Sistem ini melibatkan empat aktor utama dengan hak akses yang berbeda, yaitu Kasir, Pelayan (*Waiter*), Koki (*Kitchen Chef*), dan Manajer/Admin. Seluruh aktor wajib melalui tahap autentikasi (`Login / Autentikasi`) sebelum dapat mengakses fitur operasional maupun manajerial di dalam sistem. 

Pada operasional depan, baik Kasir maupun Pelayan sama-sama dapat mencatat dan mengelola pesanan pelanggan (`Kelola Pesanan`). Di dalam proses pengelolaan pesanan tersebut, sistem secara wajib melakukan pemeriksaan stok atau ketersediaan menu (`Cek Ketersediaan Menu`) sebelum pesanan diteruskan ke bagian dapur.

Pesanan yang telah tercatat akan masuk ke tampilan Koki di bagian dapur. Koki memperbarui status pengerjaan pesanan (`Update Status Pesanan (Dapur)`) mulai dari tahap menunggu, sedang dimasak, hingga siap disajikan. 

Setelah pesanan selesai atau saat pelanggan hendak menyelesaikan transaksi, Kasir memproses tagihan melalui fitur `Proses Pembayaran`. Dalam proses pembayaran ini terdapat tiga fungsi perluasan atau opsional sesuai kondisi transaksi, yaitu `Pilih Metode Bayar (Tunai / QRIS)`, `Hitung Diskon / Pajak`, dan `Cetak Struk Pembayaran`. 

<<<<<<< HEAD
Sementara itu, pada sisi manajerial (*back office*), Manajer/Admin memiliki kewenangan khusus untuk mengelola data menu (`Kelola Data Menu`), mengatur data akun pegawai (`Kelola Data Pengguna / Staff`), serta memantau rekapitulasi transaksi melalui fitur `Lihat Laporan Penjualan`.


# Tabel Kebutuhan
| ID | kebutuhan Aktor | Nama fungsi |
| :---: | :--- | :--- |
| POS-R01 | Kasir, Pelayan, Koki, Manajer | Login dan logout ke dalam sistem sesuai hak akses |
| POS-R02 | Pelayan | Lihat ketersediaan meja dan status meja (kosong/terisi) |
| POS-R03 | Pelayan, Kasir | Catat pesanan pelanggan (dine-in atau takeaway) |
| POS-R04 | Pelayan, Kasir | Cek ketersediaan dan stok menu makanan/minuman |
| POS-R05 | Koki | Lihat daftar antrean pesanan masuk di dapur |
| POS-R06 | Koki | Perbarui status pesanan (dimasak / siap saji) |
| POS-R07 | Kasir | Proses pembayaran pesanan (tunai atau non-tunai/QRIS) |
| POS-R08 | Kasir | Hitung total tagihan, pajak (PB1), diskon, dan kembalian |
| POS-R09 | Kasir | Cetak struk pembayaran |
| POS-R10 | Manajer | Kelola data menu (tambah, ubah, hapus, dan update stok) |
| POS-R11 | Manajer | Kelola data akun pegawai |
| POS-R12 | Manajer | Lihat dan cetak laporan penjualan harian/bulanan |
=======
Sementara itu, pada sisi manajerial (*back office*), Manajer/Admin memiliki kewenangan khusus untuk mengelola data menu (`Kelola Data Menu`), mengatur data akun pegawai (`Kelola Data Pengguna / Staff`), serta memantau rekapitulasi transaksi melalui fitur `Lihat Laporan Penjualan`.
>>>>>>> 70cafc1dec311174ebef6a967611c7eadb18fa55
