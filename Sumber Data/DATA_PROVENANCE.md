# Data Provenance and Raw File Notes

This document explains what is inside `Sumber Data/`, what each raw file looks like, which dashboard output consumes it, and what is known about how the file can be reproduced from the cited public sources.

Important limitation: several raw files in this repository are already exported or manually prepared files. The public links in `README!.docx` often point to interactive portals, dataset pages, or PDF/statistics pages, not to the exact local `.csv` or `.xlsx` file path. When an exact one-click download path is not recorded in the repository, this document marks it as "not fully reproducible from repo metadata".

## Repository Summary

`Sumber Data/` currently contains:

| Type | Count | Notes |
|---|---:|---|
| `.xlsx` | 104 | Rice price files by province. The same 34 province files are duplicated in folders `[2]`, `[3]`, and `[6]`; folder `[4]` contains only Papua and Papua Barat. |
| `.csv` | 10 | IKP, MPP, paddy production, and food consumption inputs. |
| `.pdf` | 2 | Supporting publications for price statistics and rice trade analysis. |
| `.docx` | 1 | Existing source reference document, `README!.docx`. |

## Source Links Mentioned Locally

These links are referenced by `Sumber Data/README!.docx` and/or match the local file structure:

| Dataset | Source URL | Notes |
|---|---|---|
| IKP Provinsi 2019-2023 | `https://data.badanpangan.go.id/datasetpublications/tl/indeks-ketahanan-pangan-prov` | Open Data Bapanas page with preview and download controls. |
| IKP Provinsi 2024 | `https://data.badanpangan.go.id/datasetpublications/2dd/ikp-prov-2024` | Open Data Bapanas page with CSV/JSON/XLSX download controls. |
| IKP Kabupaten/Kota 2025 | `https://data.badanpangan.go.id/datasetpublications/uny/ikp-kabupaten-kota-2025` | This is kab/kota-level. The local file is province-level 2025, so the exact derivation/download source needs confirmation. |
| Konsumsi pangan nasional | `https://data.badanpangan.go.id/datasetpublications/o5x/konsumsi_nasional` | Open Data Bapanas page with CSV/JSON/XLSX download controls. Local file matches the page preview structure. |
| Harga pangan eceran Bapanas | `https://panelharga.badanpangan.go.id/harga-eceran` | Interactive portal. At the time checked, the site showed maintenance. Exact export steps are not documented in repo. |
| PIHPS Bank Indonesia | `https://www.bi.go.id/hargapangan/` | Interactive price portal. Local rice price commodity names match PIHPS-style categories. Exact export steps are not documented in repo. |
| Produksi padi BPS | `https://www.bps.go.id/id/statistics-table/2/MTQ5OCMy/luas-panen--produksi--dan-produktivitas-padi-menurut-provinsi.html` | BPS dynamic statistics table. Local CSV looks like a table export with multi-row header. |
| MPP beras BPS | `https://www.bps.go.id/id/statistics-table/2/MTg4NCMy/margin-perdagangan-dan-pengangkutan--mpp--komoditas-beras-menurut-provinsi.html` | BPS dynamic statistics table. Local CSV looks like a table export with multi-row header. |
| Distribusi perdagangan beras 2024 | `https://www.bps.go.id/en/publication/2024/12/31/a688dbac2f627b8b2f5b3b87/distribusi-perdagangan-komoditas-beras-indonesia-2024.html` | Supporting publication for MPP/rice distribution. |
| Analisis Kinerja Perdagangan Beras 2024 | `https://satudata.pertanian.go.id/assets/docs/publikasi/1A_Analisis_Kinerja_Perdagangan_Beras_2024_-_publish.pdf` | Local PDF exists in `[6] Indeks GINI/`. |
| Statistik Konsumsi Pangan publication | `https://satudata.pertanian.go.id/details/publikasi/479` | Referenced in `README!.docx`; local consumed CSV appears to come from Bapanas Open Data, not directly from this PDF/publication link. |

## Folder-by-Folder Documentation

## `[1] Indeks Ketahanan Pangan`

### Files

| File | Shape | Consumed by preprocessing? | Output |
|---|---:|---|---|
| `data_ikp_provinsi_2025.csv` | 38 rows x 5 columns | Yes | `dashboard/data/processed/ikp_all.csv` |

### Actual Data Shape

Columns:

```text
KODE PROV, PROVINSI, TAHUN, IKP, PERINGKAT
```

Example rows:

```text
11, ACEH, 2025, 69.99983398, 25
12, SUMATERA UTARA, 2025, 71.46633133, 22
13, SUMATERA BARAT, 2025, 77.72382799, 7
```

### Meaning

Province-level Food Security Index (`IKP`) for 38 provinces in 2025.

### Source and Reproduction Status

Likely source: Badan Pangan Nasional / Open Data Pangan.

The exact local file is province-level 2025, but `README!.docx` references a 2025 kabupaten/kota page. That page is not the same granularity as the local CSV. The repository does not document whether this province-level 2025 CSV was:

- downloaded from a separate province-level 2025 endpoint,
- derived from kabupaten/kota data,
- copied from a Bapanas table manually,
- or prepared by another process.

Status: not fully reproducible from repo metadata. Ask the data owner for the exact download URL or aggregation method.

## `[2] K-Means Clustering`

This folder contains the raw indicators used for clustering: MPP 2024, paddy production 2024, and monthly rice prices by province.

### `[2]/Harga Beras Provinsi 2019-2025`

#### Files

34 `.xlsx` files, one per province:

```text
Aceh.xlsx
Bali.xlsx
Banten.xlsx
Bengkulu.xlsx
DI_Yogyakarta.xlsx
DKI_Jakarta.xlsx
Gorontalo.xlsx
Jambi.xlsx
Jawa_Barat.xlsx
Jawa_Tengah.xlsx
Jawa_Timur.xlsx
Kalimantan_Barat.xlsx
Kalimantan_Selatan.xlsx
Kalimantan_Tengah.xlsx
Kalimantan_Timur.xlsx
Kalimantan_Utara.xlsx
Kepulauan_Bangka_Belitung.xlsx
Kepulauan_Riau.xlsx
Lampung.xlsx
Maluku.xlsx
Maluku_Utara.xlsx
Nusa_Tenggara_Barat.xlsx
Nusa_Tenggara_Timur.xlsx
Papua.xlsx
Papua_Barat.xlsx
Riau.xlsx
Sulawesi_Barat.xlsx
Sulawesi_Selatan.xlsx
Sulawesi_Tengah.xlsx
Sulawesi_Tenggara.xlsx
Sulawesi_Utara.xlsx
Sumatera_Barat.xlsx
Sumatera_Selatan.xlsx
Sumatera_Utara.xlsx
```

The 4 post-expansion Papua provinces are not present as separate Excel files:

```text
Papua_Barat_Daya.xlsx
Papua_Selatan.xlsx
Papua_Tengah.xlsx
Papua_Pegunungan.xlsx
```

#### Actual Data Shape

Most files: 7 rows x 86 columns.

Special case: `Gorontalo.xlsx` has 3 rows x 86 columns.

Columns:

```text
No, Komoditas (Rp), Jan  2019, Feb  2019, ..., Dec  2025
```

Rows in most province files:

```text
I, Beras
1, Beras Kualitas Bawah I
2, Beras Kualitas Bawah II
3, Beras Kualitas Medium I
4, Beras Kualitas Medium II
5, Beras Kualitas Super I
6, Beras Kualitas Super II
```

Rows in `Gorontalo.xlsx` only:

```text
I, Beras
3, Beras Kualitas Medium I
5, Beras Kualitas Super I
```

Values are stored as strings with thousands separators, for example:

```text
12,550
14,650
18,950
```

The preprocessing script only uses the aggregate `Beras` row, not the individual quality rows.

#### Source and Reproduction Status

Likely source: PIHPS Bank Indonesia and/or Panel Harga Pangan Bapanas. The commodity labels match the PIHPS rice quality names, and `README!.docx` cites both `https://www.bi.go.id/hargapangan/` and `https://panelharga.badanpangan.go.id/harga-eceran`.

The local files are monthly province-level Excel exports for 2019-2025. The repo does not document:

- which portal was used for the exact Excel files,
- whether data was exported monthly or manually pivoted,
- whether the aggregate `Beras` row was provided by the source or computed,
- the exact filters used,
- the date when the export was performed.

Status: not fully reproducible from repo metadata. To reproduce, the data owner should provide the portal, filter settings, and export steps for each province.

Expected filters if using PIHPS/Bapanas:

```text
Commodity: Beras and rice quality categories
Market/price type: eceran / consumer price
Region: one province per file
Period: January 2019 to December 2025
Frequency: monthly average
Output layout: commodities as rows, months as columns
```

### `[2]/MPP`

#### Files

| File | Shape when read normally | Consumed by preprocessing? | Output |
|---|---:|---|---|
| `Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi, 2024.csv` | 42 rows x 3 columns | Yes | `dashboard/data/processed/mpp_all.csv` |

#### Actual Data Shape

This is a BPS-style CSV export with a multi-row preamble.

Raw first rows:

```text
38 Provinsi,,
,Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi,
,Margin Perdagangan dan Pengangkutan/MPP Total (%),Jumlah Rantai Utama
,2024,2024
ACEH,5.61,2
SUMATERA UTARA,24.35,4
```

After preprocessing, the columns become:

```text
PROVINSI, TAHUN, MPP_TOTAL_PCT, JUMLAH_RANTAI
```

The file includes `INDONESIA` as an aggregate row; preprocessing removes it.

#### Source and Reproduction Status

Likely source: BPS statistics table "Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi".

The local file looks like a direct export from the BPS statistics table, but the repo does not record the exact export button/API request.

Status: partially reproducible. The public BPS table is known, but exact CSV export steps should be documented by the data owner.

### `[2]/Panen, Produksi, Produktivitas Padi`

#### Files

| File | Shape when read normally | Consumed by preprocessing? | Output |
|---|---:|---|---|
| `Luas Panen, Produksi, dan Produktivitas Padi Menurut Provinsi, 2024.csv` | 42 rows x 4 columns | Yes | `dashboard/data/processed/produksi_padi.csv` |

#### Actual Data Shape

This is a BPS-style CSV export with a multi-row preamble.

Raw first rows:

```text
38 Provinsi,,,
,"Luas Panen, Produksi, dan Produktivitas Padi Menurut Provinsi",,
,Luas Panen (ha),Produktivitas (ku/ha),Produksi (ton)
,2024,2024,2024
ACEH,301196.35,55.11,1659966.28
SUMATERA UTARA,419463.48,52.56,2204875.51
```

After preprocessing, the columns become:

```text
PROVINSI, LUAS_PANEN_HA, PRODUKSI_TON, PRODUKTIVITAS_KUINTAL_HA
```

The file includes `INDONESIA` as an aggregate row; preprocessing removes it.

#### Source and Reproduction Status

Likely source: BPS statistics table "Luas Panen, Produksi, dan Produktivitas Padi Menurut Provinsi".

Status: partially reproducible. The public BPS table is known, but exact CSV export steps should be documented by the data owner.

## `[3] Slopegraph Gap Harga`

### Files

Contains `Harga Beras Provinsi 2019-2025/` with the same 34 `.xlsx` province files as `[2]/Harga Beras Provinsi 2019-2025`.

Hash checks on sample files (`Papua.xlsx`, `Aceh.xlsx`, `Jawa_Barat.xlsx`) show that the files in `[3]` are byte-identical to the matching files in `[2]` and `[6]`.

### Actual Data Shape

Same as `[2]/Harga Beras Provinsi 2019-2025`:

```text
No, Komoditas (Rp), Jan  2019, Feb  2019, ..., Dec  2025
```

Most provinces have 7 commodity rows; `Gorontalo.xlsx` has 3 commodity rows.

### Source and Reproduction Status

Same unresolved provenance as the rice price Excel files in `[2]`.

Status: duplicate local copy for visualization convenience; not independently sourced.

## `[4] ARIMA Proyeksi Harga Pangan 2026-2027`

### Files

| File | Shape | Consumed by preprocessing? |
|---|---:|---|
| `Papua.xlsx` | 7 rows x 86 columns | No |
| `Papua_Barat.xlsx` | 7 rows x 86 columns | No |

### Actual Data Shape

Same monthly rice price schema:

```text
No, Komoditas (Rp), Jan  2019, Feb  2019, ..., Dec  2025
```

Rows:

```text
I, Beras
1, Beras Kualitas Bawah I
2, Beras Kualitas Bawah II
3, Beras Kualitas Medium I
4, Beras Kualitas Medium II
5, Beras Kualitas Super I
6, Beras Kualitas Super II
```

### Source and Reproduction Status

Same unresolved provenance as the rice price Excel files in `[2]`. This folder is a subset used for the ARIMA page, focused on Papua and Papua Barat.

Status: not fully reproducible from repo metadata.

## `[5] Pareto Analysis`

### Files

| File | Type | Shape | Consumed by preprocessing? | Output |
|---|---|---:|---|---|
| `IKP/data_ikp_provinsi_2024.csv` | CSV | 204 rows x 8 columns | Yes | `ikp_all.csv` |
| `IKP/data_ikp_provinsi_2025.csv` | CSV | 38 rows x 5 columns | No direct unique use; duplicate of `[1]` | N/A |
| `Konsumsi Pangan 2019-2024/Konsumi Pangan 2019-2025.csv` | CSV | 259 rows x 6 columns | Yes | `konsumsi_pangan.csv` |
| `BUKU_STATISTIK_HARGA_KOMODITAS_PERTANIAN_TAHUN_2024_VINAL.pdf` | PDF | Publication | No | Supporting reference |

### `IKP/data_ikp_provinsi_2024.csv`

Columns:

```text
NO, KODE PROV, PROVINSI, TAHUN, IKP, PERINGKAT, Kelompok IKP, Kerentanan Area
```

Example rows:

```text
1, 11, ACEH, 2019, 66.22, 23, 5, Tahan
2, 12, SUMATERA UTARA, 2019, 69.81, 16, 5, Tahan
3, 13, SUMATERA BARAT, 2019, 75.43, 9, 6, Sangat Tahan
```

Meaning: province-level IKP data for 2019-2024. There are 204 rows, consistent with 34 provinces x 6 years. This does not include the 4 new Papua provinces before 2025.

Likely source: Bapanas Open Data "Indeks Ketahanan Pangan (IKP) Provinsi" and/or "IKP Provinsi Update Tahun 2024".

Status: mostly reproducible from Bapanas Open Data pages, but exact export URL/file name is not recorded.

### `IKP/data_ikp_provinsi_2025.csv`

Same as `[1]/data_ikp_provinsi_2025.csv`.

Status: not fully reproducible from repo metadata for the same reason described in folder `[1]`.

### `Konsumsi Pangan 2019-2024/Konsumi Pangan 2019-2025.csv`

Note: local file name has a typo, `Konsumi` instead of `Konsumsi`.

Columns:

```text
No, Kelompok Bahan Pangan, Komoditas, konsumsi_pangan, Satuan, Tahun
```

Example rows:

```text
1, Padi-padian, Padi-padian, 116.9, kg/kap/tahun, 2018
2, Padi-padian, Beras, 97.1, kg/kap/tahun, 2018
3, Padi-padian, Jagung, 1.6, kg/kap/tahun, 2018
```

Meaning: national average food consumption by food group/commodity and year. Despite the folder saying `2019-2024` and the file name saying `2019-2025`, the local file starts at 2018.

Likely source: Bapanas Open Data "Rata-rata Konsumsi per Jenis Pangan Penduduk Indonesia Nasional Update Tahun 2024".

Status: mostly reproducible. The Bapanas page exposes CSV/JSON/XLSX download controls and its preview matches the local schema.

### `BUKU_STATISTIK_HARGA_KOMODITAS_PERTANIAN_TAHUN_2024_VINAL.pdf`

Supporting publication. It is not read by `dashboard/data/preprocess.py`.

Likely source: Ministry of Agriculture / Pusdatin publication. The exact download page for this local PDF is not captured in repo metadata.

Status: supporting reference only.

## `[6] Indeks GINI`

### Files

| Subfolder/File | Type | Count/Shape | Consumed by preprocessing? |
|---|---|---:|---|
| `Harga Beras Provinsi 2019-2025/*.xlsx` | XLSX | 34 files | No direct unique use; duplicate price files |
| `MPP/*.csv` | CSV | 4 files, each 42 rows x 3 columns when read normally | 2019, 2020, 2021 are used; 2024 duplicate is not used by current script |
| `1A_Analisis_Kinerja_Perdagangan_Beras_2024_-_publish.pdf` | PDF | Publication | No |

### `[6]/Harga Beras Provinsi 2019-2025`

Same 34 province Excel files as `[2]` and `[3]`.

Status: duplicate local copy for the GINI page; not independently sourced.

### `[6]/MPP`

Files:

```text
Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi, 2019.csv
Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi, 2020.csv
Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi, 2021.csv
Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi, 2024.csv
```

Raw structure is the same BPS-style format as `[2]/MPP`:

```text
38 Provinsi,,
,Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi,
,Margin Perdagangan dan Pengangkutan/MPP Total (%),Jumlah Rantai Utama
,<year>,<year>
ACEH,<mpp_value>,<chain_count>
```

After preprocessing:

```text
PROVINSI, TAHUN, MPP_TOTAL_PCT, JUMLAH_RANTAI
```

Current preprocessing uses:

```text
[6]/MPP/...2019.csv
[6]/MPP/...2020.csv
[6]/MPP/...2021.csv
[2]/MPP/...2024.csv
```

It does not use `[6]/MPP/...2024.csv`, although the file exists.

Likely source: BPS statistics table "Margin Perdagangan dan Pengangkutan (MPP) Komoditas Beras Menurut Provinsi" and related rice distribution publications.

Status: partially reproducible. The BPS table/publication source is known, but exact CSV export steps are not recorded.

### `1A_Analisis_Kinerja_Perdagangan_Beras_2024_-_publish.pdf`

Supporting publication from Satu Data Pertanian / Pusdatin Kementerian Pertanian.

Known URL from `README!.docx`:

```text
https://satudata.pertanian.go.id/assets/docs/publikasi/1A_Analisis_Kinerja_Perdagangan_Beras_2024_-_publish.pdf
```

This PDF is not read by `dashboard/data/preprocess.py`.

## Preprocessing Consumption Map

`dashboard/data/preprocess.py` reads only these raw files:

| Output file | Raw inputs |
|---|---|
| `ikp_all.csv` | `[5]/IKP/data_ikp_provinsi_2024.csv`; `[1]/Indeks Ketahanan Pangan/data_ikp_provinsi_2025.csv` |
| `harga_beras.csv` | `[2]/K-Means Clustering/Harga Beras Provinsi 2019-2025/*.xlsx` |
| `mpp_all.csv` | `[2]/MPP/...2024.csv`; `[6]/MPP/...2019.csv`; `[6]/MPP/...2020.csv`; `[6]/MPP/...2021.csv` |
| `produksi_padi.csv` | `[2]/Panen, Produksi, Produktivitas Padi/...2024.csv` |
| `konsumsi_pangan.csv` | `[5]/Konsumsi Pangan 2019-2024/Konsumi Pangan 2019-2025.csv` |

Folders `[3]`, `[4]`, and parts of `[6]` contain raw/reference files for page-specific visualizations, but they are not all consumed by the central preprocessing script.

## Questions Needed to Fully Reproduce the Raw Folder

Ask the original data collector these questions:

1. For every rice price `.xlsx`, which portal was used: PIHPS BI, Panel Harga Bapanas, or another source?
2. What exact filters were selected for the price exports: market type, commodity, province, date range, frequency, and aggregation?
3. Was the aggregate `Beras` row directly exported, or manually computed from rice quality categories?
4. Why does `Gorontalo.xlsx` only have 3 commodity rows while other province files have 7?
5. Where exactly did `data_ikp_provinsi_2025.csv` come from, since the documented 2025 link is kabupaten/kota-level?
6. Were the BPS MPP and paddy production CSVs downloaded with a BPS export button/API, or copied manually from the table?
7. Are the duplicate rice price folders intentionally copied snapshots, or should the dashboard use one canonical folder?
8. What was the download/export date for each source?

## Suggested Canonicalization

To reduce ambiguity, keep one canonical copy of duplicated rice price files, for example:

```text
Sumber Data/common/Harga Beras Provinsi 2019-2025/
```

Then update page-specific documentation to reference that canonical folder instead of maintaining duplicate copies under `[2]`, `[3]`, and `[6]`.
