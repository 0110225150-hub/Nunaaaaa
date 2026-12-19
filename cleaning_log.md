# Cleaning Log

**Tim:** Nunaaaaa

**Dataset:** `retail_store_sales.csv` (Analisis Pola Penjualan Toko Ritel)\
**Baris mentah:** 12.575 → **baris bersih:** 12.575 (+0,0%)\
**Terakhir diperbarui:** 17 Desember 2026

---

## Urutan langkah

| # | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---|---|---|---|---|---|
| 1 | Perbaiki tipe data | `Transaction Date`, `Quantity` | 12.575 | Parsing `Transaction Date` ke `datetime` (format eksplisit `%Y-%m-%d`) dan casting `Quantity` ke `Int64`. | Di `01_quality`, tanggal masih terbaca `object` sehingga belum bisa di-grouping per bulan/tahun (rentang 2022-01-01 s.d. 2025-01-18, 37 bulan); format ditulis eksplisit biar hari dan bulan tidak tertukar. `Quantity` diubah ke `Int64` (*nullable integer*) karena jumlah barang tidak mungkin desimal, tapi tidak bisa pakai `int` biasa karena masih ada nilai `NaN`. |
| 2 | Tangani nilai kosong (recovery harga) | `Price Per Unit` | 609 | Hitung ulang dengan rumus `Total Spent / Quantity`. | Dari pengecekan di `01_quality`, rumus `Total Spent = Price Per Unit × Quantity` konsisten 100% di semua baris lengkap (0 pelanggaran). Seluruh 609 nilai hasil recovery juga masuk ke daftar harga asli (0 di luar daftar, mean tetap 23,37). Opsi imputasi median ditolak karena bikin harga tidak sinkron dengan total transaksi, dan drop baris ditolak karena sayang membuang 609 data yang masih bisa diselamatkan. |
| 3 | Tangani nilai kosong (recovery item) | `Item` | 1.213 | Isi nama item menggunakan *lookup* dari tabel referensi pasangan `Category` + `Price Per Unit` (200 pasangan unik). | Pada data lengkap, setiap pasangan kategori dan harga selalu memetakan ke tepat satu item (sudah diverifikasi pakai `assert`), jadi hasilnya pasti akurat. Langkah ini wajib ditaruh setelah Langkah 2 karena butuh harga yang sudah lengkap dulu. Mengisi pakai modus berisiko salah item, sedangkan melabeli `Unknown` membuang informasi yang sebenarnya bisa di-recover. |
| 4 | Tangani nilai kosong (status diskon) | `Discount Applied` | 4.199 (33,39%) | Ganti nilai kosong menjadi `'Tidak Diketahui'` dan ubah tipe kolom jadi `category` (3 kelas: `True`, `False`, `Tidak Diketahui`). | Uji Mann-Whitney di `01_quality` memang tidak menunjukkan perbedaan signifikan pada `Total Spent`, `Quantity`, dan `Price Per Unit` (semua p > 0,05), tapi itu belum cukup buat memastikan mekanismenya MCAR. Karena kosong belum tentu berarti "tanpa diskon", memaksa isi `False` atau modus sama saja mengarang data, sedangkan membuang baris akan menghilangkan sepertiga dataset. |
| 5 | Buat kolom turunan & flag nilai kosong | `Quantity`, `Total Spent`, `Transaksi Lengkap` | 604 baris tidak lengkap (flag diterapkan ke 12.575 baris) | Biarkan `Quantity` dan `Total Spent` tetap `NaN`, lalu tambah kolom boolean `Transaksi Lengkap` (`True`: 11.971, `False`: 604). | Kedua kolom ini kosong di baris yang sama, jadi tidak mungkin dihitung ulang dari rumus total. Mekanisme hilangnya juga belum jelas, sehingga imputasi mean/median malah bikin angka penjualan dan revenue palsu. Barisnya sengaja tidak di-drop karena info lain di baris tersebut (kategori, item, metode bayar, lokasi, tanggal) masih terpakai. |
| 6 | Penanganan data pribadi (pseudonimisasi) | `Customer ID` | 12.575 (25 pelanggan unik) | Hashing satu arah pakai SHA-256 dengan *salt* `'nunaaa-kmti21133'` (diambil 12 karakter pertama) sebelum export ke `data/processed`. | `Customer ID` adalah satu-satunya identifier pelanggan di dataset ini. Dengan di-hash, ID aslinya tidak terekspos tapi kita tetap bisa melakukan grouping transaksi per pelanggan (jumlah ID unik tetap 25). Menghapus kolom ini ditolak karena nanti kita tidak bisa menganalisis pola belanja pelanggan. |

---

## Peta keputusan manual

| Nilai asal | Diubah menjadi | Dasar keputusan |
|---|---|---|
| `NaN` pada `Discount Applied` | `'Tidak Diketahui'` | Nilai kosong tidak bisa langsung diasumsikan sebagai `False` (tidak dapat diskon), jadi dipisah ke kategori sendiri biar sepertiga data tidak terbuang. |
| Boolean `True` / `False` pada `Discount Applied` | Kategori `'True'` / `'False'` | Diseragamkan ke tipe `category` tiga nilai bareng `'Tidak Diketahui'` supaya konsisten waktu dianalisis. |

---

## Yang sengaja TIDAK diubah

| Masalah | Mengapa dibiarkan | Akibat bagi analisis |
|---|---|---|
| 604 baris tanpa `Quantity` dan `Total Spent` (4,15%–5,69% per kategori) | Dua nilai hilang bersamaan jadi mustahil diturunkan secara pasti; imputasi bakal bikin angka transaksi fiktif, sementara kalau di-drop kita kehilangan data kolom lain yang masih lengkap. | Setiap perhitungan total unit terjual atau revenue wajib di-filter dulu dengan `Transaksi Lengkap == True` (11.971 baris). |
| `Transaction ID` tidak di-hash | Dipakai sebagai *primary key* transaksi (12.575 nilai unik) dan tidak mengandung info identitas personal. | Memudahkan pelacakan baris dan validasi duplikat. |
| *Salt* untuk hashing `Customer ID` ditulis langsung (*hardcoded*) di notebook | Supaya notebook tetap *reproducible* saat dijalankan ulang dari awal sampai akhir untuk kebutuhan tugas. | Proses ini sifatnya **pseudonimisasi**, bukan anonimisasi penuh; karena jumlah pelanggannya cuma 25 dan *salt*-nya terlihat di kode, orang yang pegang notebook masih bisa mencocokkan balik ke ID asli. |

---

## Pertanyaan yang belum terjawab

- [ ] Kenapa 4.199 transaksi (33,39%) punya `Discount Applied` kosong — apakah memang ada kondisi tertentu di sistem kasir yang tidak mencatat diskon, atau ada bug saat integrasi data?
- [ ] Apa penyebab 604 transaksi kehilangan `Quantity` dan `Total Spent` barengan — apakah ini transaksi batal/refund atau gagal simpan di sistem POS?
- [ ] Kenapa cuma ada 25 `Customer ID` unik dari 12.575 transaksi — apakah ini memang akun pelanggan asli, atau kode member/kasir tertentu?

---

## Dampak keseluruhan

| Ukuran | Sebelum | Sesudah | Catatan |
|---|---|---|---|
| Jumlah baris | 12.575 | 12.575 | Tidak ada baris yang di-drop (+0,0%). |
| Jumlah kolom | 11 | 12 | Tambah 1 kolom flag `Transaksi Lengkap`. |
| Total sel kosong | 7.229 | 1.208 | Berkurang 6.021 sel kosong (609 `Price Per Unit` & 1.213 `Item` berhasil di-recover; 4.199 `Discount Applied` dilabeli `'Tidak Diketahui'`). Sisa 1.208 sel kosong berasal dari 604 baris (`Quantity` & `Total Spent`). |
| Baris duplikat | 0 | 0 | Sudah diverifikasi lewat `assert df.duplicated().sum() == 0` dan keunikan `Transaction ID`. |
| Kategori pada kolom kunci | 8 `Category`, 200 `Item`, 2 nilai `Discount Applied` (+ `NaN`) | 8 `Category`, 200 `Item`, 3 nilai `Discount Applied` (`True`, `False`, `Tidak Diketahui`) | Jumlah kategori dan item unik tetap utuh; `Discount Applied` berubah jadi kategori 3 kelas. |

---

## Reproduktibilitas

- [x] Notebook berjalan dari awal sampai akhir setelah *Restart and run all*
- [ ] Pembersihan dibungkus dalam satu fungsi, bukan tersebar di banyak sel *(saat ini masih tersebar berurutan di sel Langkah 1–6)*
- [x] `data/raw/` tidak berubah dan tidak ikut diunggah
- [x] Hasil tersimpan di `data/processed/` (`data_bersih.csv`)
- [X] `python cek_m2.py` berjalan tanpa status GAGAL 
