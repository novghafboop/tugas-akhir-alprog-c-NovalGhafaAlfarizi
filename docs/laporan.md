# Laporan Akhir: Pencatat & Analisis Konsumsi BBM Harian Komuter

* **Nama:** Noval Ghafa Alfarizi
* **Kelas:** MKB 1B
* **Mata Kuliah:** Algoritma dan Pemrograman C

---

## 1. Analisis Masalah
Bagi mahasiswa atau pekerja komuter yang mengandalkan sepeda motor setiap hari, mengisi bensin adalah rutinitas yang berulang tiap beberapa hari. Sayangnya, catatan soal tanggal pengisian, jumlah liter, biaya, dan jarak tempuh sering kali hanya disimpan sekilas di ingatan atau tersebar di catatan acak. Akibatnya, saat ingin mengecek berapa rata-rata konsumsi bensin per liter (`km/L`), berapa total uang yang sudah keluar, atau kapan motor mulai terasa lebih boros dari biasanya, datanya tidak tersedia dalam bentuk yang rapi. Selama ini, evaluasi konsumsi bensin umumnya hanya mengandalkan perkiraan kasar berdasarkan seberapa cepat indikator bensin turun.

## 2. Bukti Empathize
Dari pengalaman dan pengamatan perjalanan komuter sehari-hari dengan motor, nominal uang yang dibayarkan saat mengisi bensin sering kali dijadikan satu-satunya patokan. Padahal, harga dan jumlah liter yang dibeli bisa berbeda-beda, sementara kondisi jalan (macet atau lancar) sangat memengaruhi jarak tempuh. Tanpa mencatat jarak tempuh dan membandingkan rasio `km/liter` tiap pengisian terhadap rata-rata pemakaian, penurunan efisiensi baru terasa setelah pengeluaran membengkak. Seluruh data yang dipakai dalam contoh dan pengujian pada proyek ini merupakan data simulasi/anonim.

## 3. Solusi dan Batasan
Program berbasis terminal berbahasa C ini dibuat untuk membantu mencatat riwayat pengisian BBM sekaligus mengolahnya menjadi informasi yang mudah dibaca. Melalui menu berulang di terminal, pengguna dapat:
* Menambahkan catatan pengisian BBM baru dengan ID otomatis serta validasi format tanggal (`YYYYMMDD`) dan batas nilai angka.
* Melihat seluruh daftar catatan beserta hasil analisis otomatis berupa efisiensi `km/liter` tiap pengisian, total jarak tempuh, total biaya BBM, rata-rata `km/liter`, serta status pemakaian (`Hemat`, `Normal`, atau `Boros`).
* Mengurutkan data berdasarkan biaya tertinggi atau efisiensi tertinggi, serta mencari catatan tertentu berdasarkan ID atau jenis BBM.
* Mendapatkan respons yang aman saat menu salah, data masih kosong (`belum ada data yang dimasukan`), atau kapasitas penyimpanan penuh.

Agar tetap realistis dan sesuai cakupan tugas, program ini dijalankan sepenuhnya di terminal tanpa antarmuka grafis (GUI), koneksi internet, basis data eksternal, maupun pembacaan sensor/GPS kendaraan secara otomatis.

## 4. Algoritma Program
1. Saat dimulai, program menyiapkan `array of struct` berkapasitas 25 data (`MAX_DATA = 25`) dengan `jumlah_data = 0`.
2. Program menampilkan menu utama secara berulang (`1` Tambah data, `2` Tampilkan & analisis, `3` Urutkan data, `4` Cari data, `0` Keluar) dan memvalidasi pilihan berada di rentang `0..4`.
3. Pada menu `1`, selama kapasitas belum penuh, program membuat ID baru secara otomatis, meminta input tanggal valid (`YYYYMMDD`), jenis BBM, liter, biaya, dan jarak tempuh, lalu menyimpannya ke array dan memperbarui nilai analisis.
4. Pada menu `2`, `3`, dan `4`, program terlebih dahulu mengecek apakah `jumlah_data == 0`. Jika kosong, program menampilkan `"belum ada data yang dimasukan"`. Jika sudah ada data, menu `2` menghitung dan menampilkan tabel lengkap beserta ringkasan; menu `3` menjalankan *Selection Sort* lalu menampilkan hasil urutan; menu `4` menjalankan *Linear Search* lalu menampilkan data yang cocok.
5. Perulangan berhenti saat pengguna memilih `0`.

## 5. Rancangan Data
Seluruh catatan disimpan dalam `typedef struct LogBBM` menggunakan array `daftar_log[25]` (memenuhi syarat kapasitas minimal 20 data, disertai 5 data contoh simulasi):
* `id` (`int`): nomor identitas unik yang dibuat otomatis berurutan.
* `tanggal` (`long`): tanggal pencatatan berformat `YYYYMMDD` (misalnya `20261125`).
* `jenis_bbm` (`char[20]`): nama jenis bahan bakar (misalnya `Pertalite` atau `Pertamax`).
* `liter` (`double`): volume BBM yang diisikan (liter).
* `biaya` (`long`): total biaya pengisian dalam Rupiah.
* `jarak_km` (`double`): jarak tempuh perjalanan sejak pengisian (km).
* `km_per_liter` (`double`): hasil perhitungan rasio efisiensi (`jarak_km / liter`).
* `status` (`char[16]`): kategori efisiensi (`Hemat`, `Normal`, atau
## 6. Pembagian Fungsi
Selain `main()`, program membagi tugas ke dalam beberapa fungsi di `src/main.c`:
* `muat_data_contoh()`: mengisi data contoh simulasi awal (minimal 5 data) untuk keperluan uji coba/demonstrasi.
* `generate_id_otomatis()`: menghasilkan ID baru secara otomatis berdasarkan nilai ID terbesar yang sudah ada.
* `baca_tanggal_valid()`, `baca_int_rentang()`, `baca_double_min()`: memvalidasi input pengguna dan membersihkan buffer saat terjadi salah input.
* `tambah_data()`: mengumpulkan input data baru dan memasukkannya ke dalam array.
* `perbarui_analisis()`: menghitung rasio `km/liter`, total biaya, total jarak, rata-rata efisiensi, dan menentukan status efisiensi.
* `tampilkan_data()`: menyajikan data dalam format tabel serta mencetak ringkasan analisis.
* `urutkan_data()`: mengurutkan elemen array berdasarkan kriteria yang dipilih pengguna menggunakan *Selection Sort*.
* `cari_data()`: menelusuri array untuk menemukan data berdasarkan ID atau jenis BBM menggunakan *Linear Search*.

## 7. Alasan Pemilihan Algoritma Sorting dan Searching
* **Sorting — *Selection Sort*:** Dipilih karena logikanya lugas, mudah dipahami dan dijelaskan, bekerja langsung di tempat (*in-place*) tanpa membutuhkan array tambahan berukuran besar, serta cukup efisien untuk ukuran data kecil hingga menengah seperti kapasitas array program (`<= 25` data). Kriteria pengurutan berdasarkan biaya tertinggi atau efisiensi `km/liter` tertinggi membantu pengguna melihat pengisian termahal atau perjalanan paling efisien.
* **Searching — *Linear Search*:** Dipilih karena dapat diterapkan langsung pada array yang belum terurut berdasarkan kriteria apa pun, mendukung pencarian berdasarkan `id` maupun pencocokan semua entri dengan `jenis_bbm` tertentu, serta jelas alur penelusurannya dari indeks awal hingga akhir.

## 8. Batasan Program
* Data disimpan di memori selama program berjalan dan belum disimpan secara permanen ke berkas eksternal.
* Validasi tanggal memeriksa tahun `>= 2000`, bulan `1..12`, dan hari `1..31`, tetapi belum membedakan jumlah hari per bulan (seperti 28/29/30/31 hari) maupun tahun kabisat.
* Input jenis BBM dibaca sebagai satu kata tanpa spasi.
