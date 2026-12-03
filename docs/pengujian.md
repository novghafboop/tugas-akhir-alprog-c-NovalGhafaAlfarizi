# Pengujian Program: Pencatat & Analisis Konsumsi BBM Harian Komuter

## Ringkasan Kasus Uji

| No. | Skenario / Input | Hasil Diharapkan | Hasil Aktual | Status | Catatan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Alur normal (input valid):** Memilih menu `1`, memasukkan tanggal `20261125`, jenis BBM `Pertalite`, liter `2.50`, biaya `25000`, jarak `110.0`, lalu memilih menu `2` untuk melihat tabel dan ringkasan | Data tersimpan dengan ID otomatis (`101`), `km/liter` dihitung (`44.00`), status tampil (`Hemat`/`Normal`/`Boros`), serta total jarak, total biaya, dan rata-rata `km/L` muncul | Data tersimpan dengan ID `101`, rasio `44.00 km/L` muncul, tabel dan ringkasan tampil sesuai perhitungan | Berhasil | Uji dilakukan dengan data simulasi |
| 2 | **Kondisi belum ada data:** Menjalankan program saat `jumlah_data == 0`(hilangkan contoh data di kode program), lalu memilih menu `2`, `3`, atau `4` | Program tidak crash dan menampilkan pesan `"belum ada data yang dimasukan"` | Program menampilkan `"belum ada data yang dimasukan"` dan kembali ke menu utama | Berhasil | Memastikan penanganan saat array masih kosong |
| 3 | **Pencarian data ditemukan:** Saat data sudah ada (misal ID `101` dan jenis BBM `Pertalite`), memilih menu `4`, lalu mencari ID `101` (opsi `1`) dan jenis BBM `Pertalite` (opsi `2`) | Program menampilkan rincian catatan yang cocok dengan ID `101` dan seluruh entri berjenis `Pertalite` | Data dengan ID `101` dan entri `Pertalite` ditemukan dan ditampilkan dengan benar | Berhasil | Menggunakan *Linear Search* buatan sendiri |
| 4 | **Pencarian data tidak ditemukan:** Memilih menu `4`, lalu mencari ID `999` (opsi `1`) atau jenis BBM `Solar` (opsi `2`) yang tidak ada di data | Program memberi tahu bahwa data yang dicari tidak ditemukan tanpa error | Program menampilkan `"Data yang dicari tidak ditemukan."` dan kembali ke menu | Berhasil | Menguji jalur saat hasil pencarian kosong |
| 5 | **Pengurutan dari urutan awal belum teratur:** Memasukkan beberapa data dengan biaya dan efisiensi acak, lalu memilih menu `3` dan memilih kriteria `1` (Biaya Tertinggi) atau `2` (Efisiensi `km/L` Tertinggi) | Data tersusun menurun sesuai kriteria yang dipilih (*Selection Sort*) dan langsung tampil di tabel | Data terurut dari nilai terbesar ke terkecil sesuai kriteria yang dipilih | Berhasil | Menggunakan *Selection Sort* buatan sendiri |
| 6 | **Pengujian validasi input:** Memasukkan pilihan menu di luar `0..4` (misal `9` atau huruf `a`), serta tanggal tidak valid (misal `20261340`) saat tambah data | Program menolak input yang tidak valid, meminta ulang masukan dengan aman, dan tidak merusak alur program | Pesan validasi muncul, buffer dibersihkan, dan program meminta input ulang sampai valid | Berhasil | Menjaga kestabilan input di terminal |

---

## Catatan Evaluasi Pengujian
* **Jika ada kegagalan / keterbatasan yang teramati:** Validasi tanggal saat ini mengecek tahun `>= 2000`, bulan `1..12`, dan hari `1..31`, sehingga tanggal seperti `20260230` masih lolos format dasar karena belum mengecek jumlah hari per bulan dan tahun kabisat. Dugaan penyebabnya adalah pengecekan masih difokuskan pada batas rentang umum `YYYYMMDD` agar sederhana dan mudah dipahami.
```[cite: 2, 5]
