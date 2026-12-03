# Catatan Proses Pengembangan: Pencatat & Analisis Konsumsi BBM Harian Komuter

### Entri 1 — Tahap Perumusan Masalah & Struktur Data (24 November 2026)
* **Pekerjaan yang dilakukan:** Menentukan topik pencatatan dan analisis konsumsi BBM harian komuter, merancang `struct LogBBM` beserta atributnya (`id`, `tanggal`, `jenis_bbm`, `liter`, `biaya`, `jarak_km`, `km_per_liter`, dan `status`), serta menetapkan kapasitas array `MAX_DATA = 25`.
* **Kendala / Keputusan:** Awalnya terpikir hanya menyimpan data pengisian bensin lalu menampilkannya kembali, namun program harus punya pengolahan data yang bermakna. Diputuskan untuk menambahkan perhitungan rasio `km/liter` tiap entri, rata-rata efisiensi keseluruhan, serta pelabelan status (`Hemat`, `Normal`, `Boros`).
* **Perubahan yang dibuat:** Menambahkan atribut `km_per_liter` dan `status` ke dalam `struct LogBBM` serta merancang fungsi `perbarui_analisis()` agar setiap penambahan data langsung menghitung ulang ringkasan.

---

### Entri 2 — Tahap Implementasi Sorting, Searching, & Validasi Input (28 November 2026)
* **Pekerjaan yang dilakukan:** Mengimplementasikan alur menu berulang, pembuatan ID otomatis (`generate_id_otomatis()`), algoritma *Selection Sort* (`urutkan_data()`), algoritma *Linear Search* (`cari_data()`), serta fungsi validasi angka dan tanggal.
* **Kendala / Keputusan:** Saat menguji input di terminal, memasukkan huruf ketika program meminta angka menyebabkan `scanf` gagal membaca dan mengulang pesan kesalahan terus-menerus tanpa menunggu input baru. Selain itu, pengguna perlu dicegah memasukkan bulan di luar `1..12` atau hari di luar `1..31`.
* **Perubahan yang dibuat:** Menambahkan pembersihan buffer input `while (getchar() != '\n')` setiap kali `scanf` tidak valid, serta membuat `baca_tanggal_valid()` untuk mengecek format `YYYYMMDD` (tahun `>= 2000`, bulan `1..12`, hari `1..31`).

---

### Entri 3 — Tahap Uji Coba Kondisi Kosong & Perapian Kode (1 Desember 2026)
* **Pekerjaan yang dilakukan:** Melakukan uji coba menyeluruh pada seluruh skenario menu, mulai dari kondisi data masih kosong, penambahan data simulasi, pengurutan data acak, hingga pencarian yang ketemu maupun tidak ketemu.
* **Kendala / Keputusan:** Ketika pengguna langsung memilih menu tampilkan data, urutkan, atau cari saat belum ada catatan yang masuk, tampilan perlu memberi informasi yang jelas bahwa data masih kosong.
* **Perubahan yang dibuat:** Menambahkan pengecekan `if (jumlah_data == 0)` pada menu `2`, `3`, dan `4` agar langsung menampilkan pesan `"belum ada data yang dimasukan"` sebelum menjalankan proses utama.

---

### Entri 4 — Tahap Penyusunan Repositori & Dokumentasi Akhir (3 Desember 2026)
* **Pekerjaan yang dilakukan:** Menyusun struktur repositori GitHub (`README.md`, `src/main.c`, folder `docs/`, `data/contoh-data.txt`) serta melengkapi berkas-berkas yang dibutuhkan.
* **Kendala / Keputusan:** Memastikan seluruh berkas dokumentasi sesuai dengan urutan yang diminta dan tidak ada file hasil kompilasi (`.exe`) yang ikut terunggah ke repositori.
* **Perubahan yang dibuat:** Menghapus `.gitignore` karena itu cuma opsional.
