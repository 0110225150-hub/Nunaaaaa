# Cleaning Log

**Tim:** Nunaaa (Salma Haniya Rahma — 0110225150, Trisa Dhiya Nasywa — 0110225049, Labibah Nurrahmah — 0110225176, Indah Nurul Ayni — 0110225121)
**Dataset:** `retail_store_sales.csv` (Analisis Pola Penjualan Toko Ritel)
**Baris mentah:** 12.575 → **baris bersih:** 12.575 (+0,0%)
**Terakhir diperbarui:** 17 Desember 2026

---

## Urutan langkah

| # | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---|---|---|---|---|---|
| 1 | Perbaiki tipe data | `Transaction Date`, `Quantity` | 12.575 | Ubah `Transaction Date` ke `datetime` (format eksplisit `%Y-%m-%d`) dan `Quantity` ke `Int64`. | Tanggal sebelumnya terbaca sebagai teks (`object`) sehingga tidak bisa dikelompokkan per bulan/tahun (rentang 2022-01-01 s.d. 2025-01-18, 37 bulan); format ditulis eksplisit agar hari dan bulan tidak tertukar. `Quantity` adalah jumlah barang sehingga tidak mungkin pecahan, dan dipakai `Int64` (bukan `int` biasa) karena masih memuat nilai kosong. |
| 2 | Tangani nilai kosong (pemulihan harga) | `Price Per Unit` | 609 | Hitung ulang dengan rumus `Total Spent / Quantity`. | Rumus `Total Spent = Price Per Unit × Quantity` terbukti konsisten di semua baris lengkap pada `01_quality` (0 pelanggaran), dan seluruh 609 nilai hasil pemulihan cocok dengan daftar harga asli (0 di luar daftar; rata-rata tetap 23,37). Imputasi median ditolak karena berisiko tidak cocok dengan total transaksi, dan membuang baris ditolak karena menghilangkan 609 transaksi yang dapat diselamatkan. |
| 3 | Tangani nilai kosong (pemulihan item) | `Item` | 1.213 | Pulihkan nama item dari tabel referensi unik pasangan `Category` + `Price Per Unit` (200 pasangan). | Pada data lengkap, setiap pasangan kategori dan harga hanya merujuk ke tepat satu item (diverifikasi dengan `assert`), sehingga pemulihan bersifat pasti. Langkah ini dilakukan setelah Langkah 2 karena membutuhkan `Price Per Unit` yang sudah lengkap. Mengisi modus per kategori berisiko salah item, sedangkan label `Unknown` membuang informasi yang bisa dipulihkan. |
| 4 | Tangani nilai kosong (status diskon) | `Discount Applied` | 4.199 (33,39%) | Beri label `Tidak Diketahui` pada nilai kosong dan ubah tipe kolom menjadi kategori tiga nilai (`True`, `False`, `Tidak Diketahui`). | Uji Mann-Whitney di `01_quality` tidak menemukan perbedaan signifikan pada `Total Spent`, `Quantity`, dan `Price Per Unit` antara baris terisi dan kosong (semua p > 0,05), namun ini belum membuktikan MCAR. Kosong tidak sama dengan "tanpa diskon", sehingga mengisi `False` atau modus berarti mengarang informasi, sedangkan membuang baris akan menghilangkan sepertiga dataset. |
| 5 | Buat kolom turunan & tandai nilai kosong | `Quantity`, `Total Spent`, `Transaksi Lengkap` | 604 baris tidak lengkap (12.575 baris diberi penanda) | Biarkan `Quantity` dan `Total Spent` tetap kosong; buat kolom boolean baru `Transaksi Lengkap` (`True`: 11.971, `False`: 604). | Kedua kolom kosong pada baris yang sama sehingga rumus total tidak dapat digunakan untuk menghitung ulang. Mekanisme kekosongannya tidak dapat dipastikan, sehingga imputasi rata-rata/median akan menciptakan jumlah penjualan dan pendapatan palsu. Membuang baris ditolak karena informasi kategori, item, metode bayar, lokasi, dan tanggal pada 604 baris tersebut masih berguna. |
| 6 | Penanganan data pribadi (pseudonimisasi) | `Customer ID` | 12.575 (25 pelanggan unik) | Hash satu arah dengan SHA-256 (garam `'nunaaa-kmti21133'`, diambil 12 karakter pertama) sebelum simpan ke `data/processed`. | `Customer ID` adalah satu-satunya pengenal pelanggan pada dataset. Dengan hash, ID asli tidak tampil namun transaksi pelanggan yang sama tetap dapat dikelompokkan (jumlah pelanggan unik tetap 25). Menghapus kolom ditolak karena akan menghilangkan kemampuan analisis perilaku pelanggan. |

---

## Peta keputusan manual

| Nilai asal | Diubah menjadi | Dasar keputusan |
|---|---|---|
| `NaN` pada `Discount Applied` | `'Tidak Diketahui'` | Nilai kosong tidak dapat diasumsikan sebagai `False` (tanpa diskon) tanpa bukti kuat; dipisahkan sebagai kategori sendiri agar sepertiga data tidak terbuang. |
| Boolean `True` / `False` pada `Discount Applied` | Kategori `'True'` / `'False'` | Diseragamkan menjadi tipe kategori tiga nilai bersama `'Tidak Diketahui'` agar konsisten saat dianalisis. |

---

## Yang sengaja TIDAK diubah

| Masalah | Mengapa dibiarkan | Akibat bagi analisis |
|---|---|---|
| 604 baris dengan `Quantity` dan `Total Spent` kosong (4,15%–5,69% per kategori) | Kedua nilai hilang bersamaan sehingga tidak bisa diturunkan secara deterministik; imputasi akan mengarang angka transaksi, sementara penghapusan membuang informasi kolom lain yang masih lengkap. | Setiap perhitungan jumlah barang terjual atau total pendapatan wajib memfilter baris dengan `Transaksi Lengkap == True` (11.971 baris). |
| `Transaction ID` dibiarkan apa adanya | Diperlukan sebagai kunci unik transaksi (12.575 nilai unik) dan tidak merujuk langsung ke identitas personal pelanggan. | Memudahkan pelacakan baris dan validasi keunikan transaksi. |
| Garam (*salt*) hash `Customer ID` tertulis di notebook | Diperlukan agar notebook bersifat reproduktibel saat dijalankan ulang dari awal sampai akhir untuk keperluan proyek. | Langkah ini bersifat **pseudonimisasi**, bukan anonimisasi penuh; karena hanya ada 25 pelanggan dan garamnya terbuka di kode, pihak yang memiliki notebook masih dapat mencocokkan ulang ID asli. |

---

## Pertanyaan yang belum terjawab

- [ ] Mengapa 4.199 transaksi (33,39%) memiliki `Discount Applied` kosong — apakah karena sistem tidak mencatat status diskon pada kondisi tertentu atau ada kendala integrasi data?
- [ ] Apa penyebab 604 transaksi kehilangan `Quantity` dan `Total Spent` secara bersamaan — apakah transaksi batal/gagal atau kegagalan pencatatan kasir?
- [ ] Mengapa hanya terdapat 25 `Customer ID` unik dari 12.575 transaksi — apakah ini merepresentasikan akun pelanggan ritel sebenarnya atau kode grup/kasir tertentu?

---

## Dampak keseluruhan

| Ukuran | Sebelum | Sesudah | Catatan |
|---|---|---|---|
| Jumlah baris | 12.575 | 12.575 | Tidak ada baris yang dibuang (+0,0%). |
| Jumlah kolom | 11 | 12 | Bertambah 1 kolom penanda `Transaksi Lengkap`. |
| Total sel kosong | 7.229 | 1.208 | Berkurang 6.021 sel kosong (609 `Price Per Unit` & 1.213 `Item` dipulihkan pasti; 4.199 `Discount Applied` dilabeli `Tidak Diketahui`). Tersisa 1.208 sel kosong pada 604 baris (`Quantity` & `Total Spent`). |
| Baris duplikat | 0 | 0 | Terverifikasi melalui `assert df.duplicated().sum() == 0` dan keunikan `Transaction ID`. |
| Kategori pada kolom kunci | 8 `Category`, 200 `Item`, 2 nilai `Discount Applied` (+ kosong) | 8 `Category`, 200 `Item`, 3 nilai `Discount Applied` (`True`, `False`, `Tidak Diketahui`) | Jumlah kategori dan item unik terjaga; `Discount Applied` kini menjadi kategori 3 nilai. |

---

## Reproduktibilitas

- [x] Notebook berjalan dari awal sampai akhir setelah *Restart and run all*
- [ ] Pembersihan dibungkus dalam satu fungsi, bukan tersebar di banyak sel *(saat ini masih tersebar berurutan di sel Langkah 1–6)*
- [x] `data/raw/` tidak berubah dan tidak ikut diunggah
- [x] Hasil tersimpan di `data/processed/` (`data_bersih.csv`)
- [ ] `python cek_m2.py` berjalan tanpa status GAGAL *(perlu dijalankan untuk verifikasi akhir)*
