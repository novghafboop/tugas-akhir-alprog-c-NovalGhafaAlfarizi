# Usulan Masalah: Pencatat & Analisis Konsumsi BBM Harian Komuter

* **Nama:** Noval Ghafa Alfarizi
* **Kelas:** MKB 1B
* **Mata Kuliah:** Algoritma dan Pemrograman C

## 1. Masalah dan Calon Pengguna
Mahasiswa atau pekerja komuter yang menempuh perjalanan pulang-pergi secara rutin menggunakan sepeda motor sering melakukan pengisian BBM tanpa catatan yang terstruktur. Akibatnya, pengguna kesulitan mengetahui efisiensi konsumsi bahan bakar (`km/liter`), memantau total pengeluaran BBM, serta mengenali kapan pemakaian mulai lebih boros dari kebiasaan normal. Selama ini pencatatan umumnya hanya mengandalkan ingatan atau potongan catatan terpisah tanpa rekap dan perbandingan yang jelas.

## 2. Bukti Konteks / Pengamatan
Berdasarkan pengalaman rutin perjalanan komuter jarak menengah dengan sepeda motor, pengisian BBM dilakukan setiap beberapa hari dengan nominal dan jarak tempuh yang bervariasi. Tanpa perhitungan rasio `km/liter` dan rata-rata pembanding, selisih efisiensi antar-pengisian sulit disadari hingga biaya BBM terasa membengkak. Seluruh data contoh yang digunakan bersifat simulasi/anonim.

## 3. Solusi dan Batasan
Program berbasis terminal bahasa C ini membantu mencatat riwayat pengisian BBM dan jarak tempuh, menghitung efisiensi `km/liter`, total biaya, total jarak tempuh, rata-rata efisiensi, serta mengklasifikasikan status (`Hemat`, `Normal`, `Boros`). Batasan program: berjalan di terminal tanpa GUI, koneksi internet, basis data eksternal, maupun sensor/GPS kendaraan; penyimpanan data berlangsung di memori saat program aktif.

## 4. Rencana Data, Sorting, dan Searching
* **Data (`array of struct`):** Menyimpan maksimal 25 entri `LogBBM` (memenuhi minimal 20 data) berisi `id` otomatis, `tanggal` (`YYYYMMDD`), `jenis_bbm`, `liter`, `biaya`, `jarak_km`, `km_per_liter`, dan `status`, dilengkapi minimal 5 data contoh.
* **Sorting:** Algoritma *Selection Sort* buatan sendiri untuk mengurutkan data berdasarkan biaya tertinggi atau efisiensi `km/liter` tertinggi.
* **Searching:** Algoritma *Linear Search* buatan sendiri untuk mencari catatan berdasarkan `id` log atau `jenis_bbm`.
```[cite: 2, 3, 4]
