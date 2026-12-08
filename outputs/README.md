# Outputs

Folder ini berisi hasil eksplorasi data, analisis struktur graf,
audit pengolahan data, distribusi dataset, serta dokumentasi
pendukung penelitian.

## Daftar File

### Ringkasan Data Preparation

| File | Deskripsi |
|---|---|
| data_preparation_summary.csv | Ringkasan hasil akhir Data Preparation dan Graph Construction. |

### Exploratory Network Analysis (ENA)

| File | Deskripsi |
|---|---|
| ena_catalog_stats.csv | Statistik struktur graf pada setiap katalog. |
| ena_node_degree.csv | In-degree, out-degree, dan total degree setiap simpul. |
| ena_top_in_degree.csv | Sepuluh mata kuliah dengan in-degree tertinggi. |
| ena_top_out_degree.csv | Sepuluh mata kuliah dengan out-degree tertinggi. |

### Text Cleaning

| File | Deskripsi |
|---|---|
| text_cleaning_audit.csv | Ringkasan audit pembersihan teks setiap katalog. |
| text_cleaning_comparison.csv | Perbandingan hasil metode cleaning awal dan revisi. |
| text_fallback_review.csv | Hasil peninjauan deskripsi yang sebelumnya menggunakan fallback judul. |

### Subject Encoding

| File | Deskripsi |
|---|---|
| subject_distribution.csv | Distribusi kategori subject mata kuliah. |

### Data Splitting

| File | Deskripsi |
|---|---|
| positive_split_catalog.csv | Distribusi hubungan positif berdasarkan katalog dan subset. |
| positive_split_distribution.csv | Distribusi hubungan wajib dan alternatif pada training, validation, dan testing. |

### Negative Sampling

| File | Deskripsi |
|---|---|
| negative_sampling_audit.csv | Perbandingan karakteristik subject pada pasangan positif dan negatif. |
| pair_distribution.csv | Distribusi pasangan berdasarkan kelas dan subset. |
| pair_distribution_catalog.csv | Distribusi pasangan berdasarkan katalog, kelas, dan subset. |

### Graph Context dan Masking

| File | Deskripsi |
|---|---|
| fold_distribution.csv | Distribusi kelas pada lima fold training. |
| graph_context_audit.csv | Hasil pemeriksaan graph context dan pencegahan kebocoran hubungan target. |

### Environment

| File | Deskripsi |
|---|---|
| environment_stage1.json | Konfigurasi environment pengolahan data. |
| requirements-stage1.txt | Daftar versi library yang digunakan pada tahap persiapan environment. |

## Penggunaan

File dalam folder ini digunakan sebagai dokumentasi proses
pengolahan data, bahan visualisasi, serta pendukung penyusunan
laporan penelitian.

Dataset utama untuk pengembangan model tersedia pada folder
[data/processed](../data/processed).

Kode pembentukan seluruh hasil pengolahan tersedia pada notebook
[Kel7_Graf_Data_Preparation.ipynb](../notebooks/Kel7_Graf_Data_Preparation.ipynb).
