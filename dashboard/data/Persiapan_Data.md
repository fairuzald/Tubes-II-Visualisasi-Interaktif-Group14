# Persiapan Data — Ketahanan Pangan Indonesia Dashboard

Script preprocessing: **`dashboard/data/preprocess.py`**

Menghasilkan 5 file CSV bersih di `dashboard/data/processed/` dari data mentah di `Sumber Data/`.

```bash
python dashboard/data/preprocess.py
```

---

## 1. IKP — Indeks Ketahanan Pangan (ikp_all.csv)

Data Indeks Ketahanan Pangan dikumpulkan dari dua sumber yang berbeda. Sumber pertama adalah file `[5] Pareto Analysis/IKP/data_ikp_provinsi_2024.csv` yang berisi data historis tahun 2019 hingga 2024 sebanyak 204 baris dengan 8 kolom, termasuk kolom `Kelompok IKP` dan `Kerentanan Area` yang sudah tersedia langsung di sumber. Sumber kedua adalah `[1] Indeks Ketahanan Pangan/data_ikp_provinsi_2025.csv` yang menyediakan data tahun 2025 namun tidak menyertakan kolom pengelompokan kerentanan — hanya memiliki `KODE PROV`, `PROVINSI`, `TAHUN`, `IKP`, dan `PERINGKAT`.

Proses pembersihan untuk data 2019–2024 mencakup rename kolom: `KODE PROV` menjadi `KODE_PROV`, `Kelompok IKP` menjadi `KELOMPOK_IKP`, dan `Kerentanan Area` menjadi `KERENTANAN`. Kolom `NO` yang tidak diperlukan dihapus. Seluruh nama provinsi dinormalisasi ke huruf kapital dengan pemetaan varian seperti `DI YOGYAKARTA` menjadi `DAERAH ISTIMEWA YOGYAKARTA`.

Untuk data tahun 2025, dilakukan penurunan (derivation) kelompok dan status kerentanan dari skor IKP menggunakan fungsi `derive_ikp_group()` yang terdapat di `preprocess.py`. Logika pengelompokannya adalah sebagai berikut: skor IKP 80 ke atas masuk ke kategori 6 — "Sangat Tahan"; skor 70–79 ke kategori 5 — "Tahan"; skor 60–69 ke kategori 4 — "Agak Tahan"; skor 50–59 ke kategori 3 — "Agak Rentan"; skor 40–49 ke kategori 2 — "Rentan"; dan skor di bawah 40 ke kategori 1 — "Sangat Rentan". Hasil derivation ini menghasilkan dua kolom baru: `KELOMPOK_IKP` (integer 1–6) dan `KERENTANAN` (string label).

Kedua himpunan data kemudian digabungkan (concatenation), diurutkan berdasarkan provinsi dan tahun, lalu menghasilkan output dengan 7 kolom: `KODE_PROV`, `PROVINSI`, `TAHUN`, `IKP`, `PERINGKAT`, `KELOMPOK_IKP`, dan `KERENTANAN`. File output diberi nama `ikp_all.csv`.

---

## 2. Harga Beras (harga_beras.csv)

Data harga beras bersumber dari 38 file `.xlsx` yang berada di direktori `[2] K-Means Clustering/Harga Beras Provinsi 2019-2025/`, masing-masing mewakili satu provinsi dengan total 34 provinsi (4 provinsi baru hasil pemekaran belum tercakup). Setiap file memiliki satu sheet bernama `"Sheet"` dengan struktur 8 baris dan 86 kolom, terdiri dari kolom `No`, `Komoditas (Rp)`, dan 84 kolom bulanan dari Januari 2019 hingga Desember 2025.

Proses parsing dimulai dengan membaca setiap file Excel dan menyaring hanya baris agregat `Beras` (bukan sub-jenis seperti `Beras Premium` atau `Beras Medium`) yang diidentifikasi dari kolom `Komoditas (Rp)`. File yang tidak memiliki kolom `Komoditas (Rp)` akan dilewati dengan peringatan. Nilai harga yang masih dalam format string seperti `12,550` dikonversi ke numerik `12550.0` melalui fungsi `parse_price()` yang menghapus karakter koma dan mem-parse sebagai float. Nilai yang tidak dapat di-parse akan diisi `NaN`.

Tahap transformasi utama adalah unpivot (melt) dari 84 kolom bulan-tahun menjadi baris dengan dua kolom baru: `TANGGAL` (datetime, format `YYYY-MM-DD`) dan `HARGA_BERAS` (float). Nama kolom seperti `Jan 2019`, `Feb 2019`, dan seterusnya di-parse menggunakan fungsi `parse_col_to_date()` yang memecah string berdasarkan spasi, mencocokkan singkatan bulan (jan, feb, mar, dst.) melalui `_MONTH_MAP`, dan mengambil angka tahun dari bagian terakhir. Nama file diekstrak menjadi nama provinsi via `filename_to_province()` yang mengganti underscore dengan spasi, mengubah ke huruf kapital, lalu menerapkan pemetaan varian yang sama.

Hasil akhir berupa tabel dengan 3 kolom: `PROVINSI`, `TANGGAL`, dan `HARGA_BERAS` yang diurutkan per provinsi dan tanggal. File output diberi nama `harga_beras.csv`.

---

## 3. MPP — Margin Perdagangan & Pengangkutan (mpp_all.csv)

Data Margin Perdagangan dan Pengangkutan (MPP) dikumpulkan dari 4 file CSV yang tersebar di dua folder berbeda. Satu file untuk tahun 2024 berasal dari `[2] K-Means Clustering/MPP/` dengan nama `Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi, 2024.csv` (43 baris). Tiga file lainnya berasal dari `[6] Indeks GINI/MPP/` masing-masing untuk tahun 2019, 2020, dan 2021 dengan format yang identik (42 baris data).

Seluruh file MPP memiliki struktur header preamble yang khas: 3 baris pertama berisi judul panjang, nama kolom, dan tahun yang disusun secara vertikal. Baris ke-4 dan seterusnya adalah data dengan tiga kolom: nama provinsi, nilai MPP total dalam persen, dan jumlah rantai utama. Proses pemuatan dimulai dengan melewati 3 baris header pertama menggunakan `df.iloc[3:]`, lalu menetapkan nama kolom menjadi `PROVINSI`, `MPP_TOTAL_PCT`, dan `JUMLAH_RANTAI`. Baris dengan provinsi kosong atau bertuliskan `INDONESIA` (agregat nasional) dihapus.

Konversi numerik dilakukan dengan fungsi `to_numeric_safe()` yang menangani nilai `-` atau string kosong sebagai `NaN`, serta menghapus karakter koma sebelum konversi ke float. Nama provinsi dinormalisasi dengan fungsi `normalise_province()`. Kolom `TAHUN` ditambahkan sesuai dengan tahun sumber.

Keempat frame data kemudian digabungkan dan diurutkan berdasarkan tahun dan provinsi, menghasilkan output dengan 4 kolom: `PROVINSI`, `TAHUN`, `MPP_TOTAL_PCT`, dan `JUMLAH_RANTAI`. File output diberi nama `mpp_all.csv`.

---

## 4. Produksi Padi (produksi_padi.csv)

Data produksi padi bersumber dari satu file CSV: `[2] K-Means Clustering/Panen, Produksi, Produktivitas Padi/Luas Panen, Produksi, dan Produktivitas Padi Menurut Provinsi, 2024.csv`. File ini memiliki struktur header yang terdiri dari 4 baris preamble sebelum data dimulai: baris pertama berisi teks `"38 Provinsi"`, baris kedua berisi judul panjang, baris ketiga berisi nama kolom (`Luas Panen (ha)`, `Produktivitas (ku/ha)`, `Produksi (ton)`), dan baris keempat berisi angka tahun 2024.

Proses pembersihan dilakukan dengan melewati 4 baris header pertama menggunakan parameter `skiprows=4` saat membaca CSV. Kolom ditetapkan sebagai `PROVINSI`, `LUAS_PANEN_HA`, `PRODUKTIVITAS_KUINTAL_HA`, dan `PRODUKSI_TON`. Baris dengan `PROVINSI` kosong atau bertuliskan `INDONESIA` dihapus dari dataset. Seluruh kolom numerik dikonversi menggunakan `pd.to_numeric()` dengan opsi `errors="coerce"` sehingga nilai yang tidak dapat di-parse menjadi `NaN`. Nama provinsi dinormalisasi menggunakan fungsi `normalise_province()`.

Hasil akhir berupa tabel dengan 4 kolom: `PROVINSI`, `LUAS_PANEN_HA`, `PRODUKSI_TON`, dan `PRODUKTIVITAS_KUINTAL_HA` yang masing-masing merepresentasikan luas panen dalam hektar, total produksi dalam ton, dan produktivitas dalam kuintal per hektar. File output diberi nama `produksi_padi.csv`.

---

## 5. Konsumsi Pangan (konsumsi_pangan.csv)

Data konsumsi pangan bersumber dari file `[5] Pareto Analysis/Konsumsi Pangan 2019-2024/Konsumi Pangan 2019-2025.csv`. Perlu dicatat bahwa terdapat kesalahan ketik (typo) pada nama file asli yaitu "Konsumi" yang seharusnya "Konsumsi", namun hal ini tidak mempengaruhi proses pembacaan data. File ini berisi data konsumsi pangan tahun 2019 hingga 2025 yang mencakup berbagai komoditas pangan.

Proses pembersihan dilakukan dengan melakukan rename kolom dari bahasa Indonesia ke format standar UPPERCASE: `No` menjadi `NO`, `Kelompok Bahan Pangan` menjadi `KELOMPOK`, `Komoditas` menjadi `KOMODITAS`, `konsumsi_pangan` menjadi `KONSUMSI`, `Satuan` menjadi `SATUAN`, dan `Tahun` menjadi `TAHUN`. Tidak diperlukan transformasi tambahan karena struktur data sudah dalam format tabular yang rapi.

Hasil akhir berupa tabel dengan 6 kolom: `NO`, `KELOMPOK`, `KOMODITAS`, `KONSUMSI`, `SATUAN`, dan `TAHUN`. File output diberi nama `konsumsi_pangan.csv`.

---

## Normalisasi Nama Provinsi

Seluruh provinsi dari semua sumber data distandardisasi ke format **UPPERCASE** melalui fungsi `normalise_province()` yang terdapat di `preprocess.py`. Fungsi ini pertama-tama menghapus spasi berlebih di awal dan akhir, mengubah seluruh karakter ke huruf kapital, lalu menerapkan pemetaan varian nama melalui dictionary `_PROV_OVERRIDES`:

- `DI YOGYAKARTA`, `D.I. YOGYAKARTA`, `DI_YOGYAKARTA` → **DAERAH ISTIMEWA YOGYAKARTA**
- `DI. ACEH`, `D.I. ACEH` → **ACEH**
- `BANGKA BELITUNG`, `KEP. BANGKA BELITUNG`, `KEPULAUAN BANGKA BELITUNG` → **KEPULAUAN BANGKA BELITUNG**
- `KEP. RIAU`, `KEPULAUAN RIAU` → **KEPULAUAN RIAU**
- `DKI JAKARTA` → **DKI JAKARTA** (tidak berubah)

Fungsi `filename_to_province()` digunakan khusus untuk mengekstrak nama provinsi dari nama file Excel harga beras, dengan aturan mengganti underscore dengan spasi sebelum melakukan uppercase dan pemetaan varian.

Mapping varian ini penting karena setiap sumber data memiliki konvensi penulisan nama provinsi yang berbeda — ada yang menggunakan titik (`D.I. ACEH`), underscore (`DI_YOGYAKARTA`), atau singkatan (`KEP. RIAU`). Tanpa normalisasi, provinsi yang sama dapat muncul sebagai entitas berbeda dalam dataset, menyebabkan inkonsistensi dalam visualisasi dan analisis.

---

## Diagram Alir Preprocessing

```
Sumber Data/
├── [1] Indeks Ketahanan Pangan/
│   └── data_ikp_provinsi_2025.csv ──────────────────────────────┐
├── [2] K-Means Clustering/                                      │
│   ├── Harga Beras Provinsi 2019-2025/                          │
│   │   └── 34 file .xlsx (per provinsi) ────────────────────────┤
│   ├── MPP/                                                     │
│   │   └── Margin Perdagangan...2024.csv ───────────────────────┤
│   └── Panen, Produksi, Produktivitas Padi/                    ├──► preprocess.py
│       └── Luas Panen, Produksi...2024.csv ─────────────────────┤       │
├── [5] Pareto Analysis/                                         │       ├── ikp_all.csv
│   ├── IKP/                                                     │       ├── harga_beras.csv
│   │   └── data_ikp_provinsi_2024.csv (2019-2024) ─────────────┤       ├── mpp_all.csv
│   └── Konsumsi Pangan 2019-2024/                               │       ├── produksi_padi.csv
│       └── Konsumi Pangan 2019-2025.csv ────────────────────────┤       └── konsumsi_pangan.csv
└── [6] Indeks GINI/                                             │
    └── MPP/                                                     │
        ├── Margin Perdagangan...2019.csv ───────────────────────┤
        ├── Margin Perdagangan...2020.csv ───────────────────────┤
        └── Margin Perdagangan...2021.csv ───────────────────────┘
```

Catatan: Seluruh file di atas merupakan input yang diproses oleh `preprocess.py`. File-file di direktori `[3] Slopegraph Gap Harga/` dan `[4] ARIMA Proyeksi/` merupakan salinan dari data harga beras yang digunakan untuk visualisasi spesifik dan tidak diproses oleh script preprocessing.
