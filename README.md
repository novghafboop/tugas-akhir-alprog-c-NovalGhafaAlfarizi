# tugas-akhir-alprog-c-NovalGhafaAlfarizi
# Pencatat & Analisis Konsumsi BBM Harian

**Nama:** Noval Ghafa Alfarizi  
**Kelas:** MKB 1B  

---

## Ringkasan Masalah, Calon Pengguna, Solusi, dan Batasan

* **Masalah:** Catatan pengisian bahan bakar minyak (BBM) dan jarak tempuh perjalanan rutin sering tidak terdokumentasi secara terstruktur, sehingga pengguna sulit mengetahui rata-rata konsumsi (km/liter), total biaya BBM, maupun indikasi pemakaian yang lebih boros dari biasanya untuk mengatur biaya bulanan.
* **Calon Pengguna:** Mahasiswa atau pekerja komuter yang menempuh perjalanan pulang-pergi secara rutin menggunakan sepeda motor dan melakukan pengisian BBM berkala.
* **Solusi:** Program berbasis terminal menggunakan bahasa C yang mencatat riwayat pengisian BBM dan jarak tempuh, menghitung rasio efisiensi (km/liter), total biaya, total jarak tempuh, rata-rata efisiensi, serta status efisiensi (`Hemat`, `Normal`, `Boros`), sekaligus menyediakan fitur pengurutan dan pencarian data secara mandiri.
* **Batasan:** Program berjalan pada antarmuka terminal tanpa GUI, koneksi internet, basis data eksternal, maupun pembacaan sensor/GPS otomatis. Seluruh data yang digunakan pada demonstrasi dan repositori bersifat simulasi/anonim.


## Daftar Fitur dan Pemetaan Konsep

| Fitur / Konsep | Implementasi Program | Nama Fungsi / Tipe Data | Lokasi Berkas |
| :--- | :--- | :--- | :--- |
| **Penyimpanan Data (`array of struct`)** | Menyimpan hingga 25 catatan log BBM beserta atribut tanggal, jenis BBM, liter, biaya, jarak, rasio `km/L`, dan status efisiensi | `typedef struct LogBBM`, `daftar_log[MAX_DATA]` | `src/main.c` |
| **Input & Validasi Data** | Menambah data baru dengan ID otomatis, validasi format tanggal `YYYYMMDD` (bulan 1–12, hari 1–31), dan validasi rentang angka | `tambah_data()`, `generate_id_otomatis()`, `baca_tanggal_valid()`, `baca_int_rentang()`, `baca_double_min()` | `src/main.c` |
| **Tampilkan & Pengolahan Data Bermakna** | Menghitung `km/liter`, rata-rata efisiensi, total biaya, total jarak tempuh, serta mengklasifikasikan status (`Hemat`, `Normal`, `Boros`) | `tampilkan_data()`, `perbarui_analisis()`, `muat_data_contoh()` | `src/main.c` |
| **Pengurutan Data (`Sorting`)** | Mengurutkan data menggunakan algoritma *Selection Sort* buatan sendiri berdasarkan biaya tertinggi atau efisiensi `km/liter` tertinggi | `urutkan_data()` | `src/main.c` |
| **Pencarian Data (`Searching`)** | Mencari data menggunakan algoritma *Linear Search* buatan sendiri berdasarkan ID log atau jenis BBM | `cari_data()` | `src/main.c` |
| **Menu Berulang & Kontrol Alur** | Menampilkan menu berulang hingga pengguna memilih keluar dan menolak operasi saat data kosong atau kapasitas penuh | `main()` | `src/main.c` |

---

## Compiler, Perintah Kompilasi, Cara Menjalankan, dan Contoh Penggunaan

* **Compiler / Lingkungan Pengujian:** GCC / MinGW (bahasa C standar, dijalankan melalui terminal/CLI).
* **Perintah Kompilasi:**
  ```bash
  gcc src/main.c -Wall -Wextra -o program_bbm
---
link docs :
* **usulan Masalah:** https://github.com/novghafboop/tugas-akhir-alprog-c-NovalGhafaAlfarizi/blob/main/docs/usulan-masalah.md
* **Rancangan:** https://github.com/novghafboop/tugas-akhir-alprog-c-NovalGhafaAlfarizi/blob/main/docs/rancangan.md
* **Laporan:** https://github.com/novghafboop/tugas-akhir-alprog-c-NovalGhafaAlfarizi/blob/main/docs/laporan.md
* **Pengujian:** https://github.com/novghafboop/tugas-akhir-alprog-c-NovalGhafaAlfarizi/blob/main/docs/pengujian.md
* **Catatan proses:** https://github.com/novghafboop/tugas-akhir-alprog-c-NovalGhafaAlfarizi/blob/main/docs/catatan-proses.md
* **Penggunaan AI:** https://github.com/novghafboop/tugas-akhir-alprog-c-NovalGhafaAlfarizi/blob/main/docs/penggunaan-ai.md
---
Link Video :
https://drive.google.com/file/d/1QnkwFkg6_ELJpYtlVnkLoZZ7ZceSZGEQ/view?usp=drive_link

---
## Keterbatasan Program
* Data hanya tersimpan di memori selama program berjalan dan belum disimpan otomatis ke file eksternal (sehingga hilang saat program ditutup).
* Validasi tanggal memeriksa tahun `>= 2000`, bulan `1..12`, dan hari `1..31`, tetapi belum membedakan jumlah hari per bulan maupun tahun kabisat.
* Input jenis BBM dibaca sebagai satu kata tanpa spasi.
* Program berjalan di terminal (CLI) tanpa antarmuka grafis (GUI), koneksi internet, basis data, maupun pembacaan sensor/GPS kendaraan.

## Sumber Pustaka / Kode yang Digunakan
* Pustaka standar bahasa C (`<stdio.h>` dan `<string.h>`).
* Materi kuliah Algoritma dan Pemrograman C (konsep fungsi, `array`, `struct`, *Selection Sort*, dan *Linear Search*).
* Seluruh logika program, struktur data, serta algoritma *sorting* dan *searching* pada `src/main.c` ditulis secara mandiri; rincian bantuan AI dicatat pada `docs/penggunaan-ai.md`
