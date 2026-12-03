# Pernyataan Penggunaan AI dan Sumber Lain

## Pernyataan Kejujuran Akademik
Saya menggunakan AI dalam tugas ini. Bantuan yang saya peroleh adalah diskusi penyusunan struktur dokumen, peninjauan alur validasi input serta kebersihan buffer `scanf` pada bahasa C, merapihkan tulisan di file-file github dan penyusunan skenario kasus uji; bagian yang terpengaruh adalah fungsi bantu validasi input (`baca_tanggal_valid`, `baca_int_rentang`, `baca_double_min`) serta kerangka penulisan berkas dokumentasi; kontribusi saya adalah menentukan topik dan analisis masalah sehari-hari, merancang struktur data `struct LogBBM`, menulis dan menguji implementasi algoritma *Selection Sort*, *Linear Search*, perhitungan analisis konsumsi BBM (`km/liter`, rata-rata, dan status efisiensi), serta menyusun dan memverifikasi seluruh repositori dan demonstrasi program; dan cara saya memeriksa hasilnya adalah dengan mengompilasi ulang seluruh kode secara lokal menggunakan GCC, menguji setiap skenario menu dan kasus uji secara manual di terminal, serta membaca ulang seluruh dokumen agar sesuai dengan perilaku aktual program[cite: 5].

---

## Interaksi AI Paling Berpengaruh (Maksimal 3)

### 1. Penanganan Buffer Input `scanf` dan Validasi Tanggal
* **Pertanyaan / Perintah (*Prompt*):** Membahas penyebab `scanf` mengalami pengulangan tanpa henti saat pengguna memasukkan karakter huruf pada input angka, serta cara memvalidasi format tanggal `YYYYMMDD`.
* **Ringkasan Keluaran:** Penjelasan mengenai karakter sisa di *standard input buffer* (`stdin`) ketika `scanf` gagal membaca angka, saran penggunaan `while (getchar() != '\n')` untuk membersihkan buffer, serta pemecahan angka `YYYYMMDD` memakai pembagian dan modulo untuk mengecek rentang bulan `1..12` dan hari `1..31`.
* **Bagian yang Diterima / Diubah / Ditolak:** Diterima mekanisme pembersihan buffer dan pengecekan bulan/hari; diubah menjadi tiga fungsi terpisah (`baca_tanggal_valid`, `baca_int_rentang`, dan `baca_double_min`) agar sesuai dengan pesan kesalahan dan batas nilai pada program; ditolak penggunaan fungsi pustaka waktu kompleks (`<time.h>`) agar kode tetap sederhana dan mudah dijelaskan.
* **Cara Memeriksa Hasilnya:** Menguji langsung di terminal dengan memasukkan huruf acak pada pilihan menu, tanggal dengan bulan `13` dan hari `40`, serta nilai nol/negatif pada liter dan jarak tempuh untuk memastikan program meminta input ulang dengan aman.

### 2. Penataan Kasus Uji dan Struktur Dokumentasi GitHub
* **Pertanyaan / Perintah (*Prompt*):** Meminta bantuan memeriksa kelengkapan struktur repositori GitHub (`src/`, `docs/`, `data/`, `README.md`) dan skenario wajib pada tabel pengujian sesuai panduan tugas akhir.
* **Ringkasan Keluaran:** Daftar berkas wajib beserta urutan pembuatannya di GitHub dan contoh tabel pengujian yang mencakup alur normal, kondisi data kosong, pencarian ditemukan/tidak ditemukan, pengurutan data acak, serta validasi input.
* **Bagian yang Diterima / Diubah / Ditolak:** Diterima struktur tabel 6 kasus uji; diubah bagian pesan kondisi kosong dan rincian input agar cocok persis dengan output program (`"belum ada data yang dimasukan"` dan data simulasi BBM); ditolak beberapa kalimat yang terlalu kaku dan diganti dengan gaya bahasa yang lebih ringkas serta natural.
* **Cara Memeriksa Hasilnya:** Menjalankan setiap skenario pada tabel satu per satu di terminal lokal dan membandingkan hasil aktual yang tercetak dengan kolom hasil yang diharapkan.

### 3. Merapikan Struktur `README.md`
* **Pertanyaan / Perintah (*Prompt*):** Menyusun draf `README.md` yang memuat identitas, ringkasan masalah, pemetaan fungsi dan algoritma ke kode `src/main.c`, cara kompilasi, serta tautan ke berkas dokumentasi.
* **Ringkasan Keluaran:** Kerangka Markdown `README.md` berisi bagian-bagian utama proyek beserta cara kompilasi memakai GCC dan tempat menaruh tautan berkas `docs/` maupun video presentasi.
* **Bagian yang Diterima / Diubah / Ditolak:** Diterima susunan bagian utama; diubah nama fungsi, kapasitas array (`25`), dan contoh perintah kompilasi agar sesuai dengan struktur aktual file `src/main.c`.
* **Cara Memeriksa Hasilnya:** Memeriksa tampilan hasil render `README.md` langsung di halaman utama repositori GitHub dan mengeklik setiap tautan file di dalamnya untuk memastikan tidak ada tautan yang rusak.

---

## Sumber Pustaka dan Referensi Lain
* Pustaka standar bahasa C (`<stdio.h>` dan `<string.h>`).
* Materi perkuliahan Algoritma dan Pemrograman C (materi fungsi, `array`, `struct`, *Selection Sort*, dan *Linear Search*).
