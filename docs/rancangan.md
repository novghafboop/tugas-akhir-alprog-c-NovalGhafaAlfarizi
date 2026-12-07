# Rancangan dan Progres: Pencatat & Analisis Konsumsi BBM Harian Komuter

## 1. Flowchart
https://drive.google.com/file/d/1QSilhHGaEval0yRWKPcN58Tj1CoWdNTK/view?usp=sharing

## 2. Pseudocode / Alur Program
```text
MULAI
  Inisialisasi array LogBBM berkapasitas MAX_DATA (25), jumlah_data = 0
  ULANGI
    Tampilkan menu utama (1. Tambah data, 2. Tampilkan & analisis, 3. Urutkan, 4. Cari, 0. Keluar)
    Baca pilihan menu (validasi rentang 0..4)
    JIKA pilihan == 1 MAKA
      JIKA jumlah_data < MAX_DATA MAKA
        Buat ID otomatis, baca tanggal (YYYYMMDD), jenis BBM, liter, biaya, jarak (dengan validasi)
        Simpan ke array, tambah jumlah_data, perbarui perhitungan km/L, total, rata-rata, dan status
      LAINNYA
        Tampilkan pesan kapasitas penuh
    JIKA pilihan == 2 MAKA
      JIKA jumlah_data == 0 MAKA tampilkan "belum ada data yang dimasukan"
      LAINNYA tampilkan tabel data & ringkasan analisis
    JIKA pilihan == 3 MAKA
      JIKA jumlah_data == 0 MAKA tampilkan "belum ada data yang dimasukan"
      LAINNYA pilih kriteria (biaya / efisiensi km/L), urutkan dengan Selection Sort, tampilkan hasil
    JIKA pilihan == 4 MAKA
      JIKA jumlah_data == 0 MAKA tampilkan "belum ada data yang dimasukan"
      LAINNYA pilih mode (ID / jenis BBM), cari dengan Linear Search, tampilkan hasil
  SAMPAI pilihan == 0
SELESAI
