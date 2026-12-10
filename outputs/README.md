# Outputs

Folder `outputs/` berisi hasil pengolahan data, eksplorasi struktur graf, audit dataset, distribusi pasangan mata kuliah, hasil pelatihan model, evaluasi performa, serta visualisasi dari proyek Prediksi Hubungan Prasyarat Antarmata Kuliah Menggunakan Graph Neural Network.

Seluruh keluaran dikelompokkan berdasarkan tahapan pengerjaan untuk mempermudah dokumentasi, interpretasi hasil, evaluasi model, dan penyusunan laporan penelitian.

## 1. Data Preparation dan Graph Construction

| File | Deskripsi |
|---|---|
| [`data_preparation_summary.csv`](data_preparation_summary.csv) | Ringkasan dataset hasil persiapan data dan konstruksi graf, mencakup jumlah katalog, node, edge, subject, dan pasangan berlabel. |

## 2. Exploratory Network Analysis (ENA)

| File | Deskripsi |
|---|---|
| [`ena_catalog_stats.csv`](ena_catalog_stats.csv) | Statistik struktur jaringan mata kuliah berdasarkan katalog. |
| [`ena_node_degree.csv`](ena_node_degree.csv) | Informasi in-degree, out-degree, dan total degree setiap node mata kuliah. |
| [`ena_top_in_degree.csv`](ena_top_in_degree.csv) | Sepuluh mata kuliah dengan jumlah hubungan prasyarat masuk tertinggi. |
| [`ena_top_out_degree.csv`](ena_top_out_degree.csv) | Sepuluh mata kuliah dengan jumlah hubungan prasyarat keluar tertinggi. |

## 3. Text Cleaning

| File | Deskripsi |
|---|---|
| [`text_cleaning_audit.csv`](text_cleaning_audit.csv) | Hasil audit proses pembersihan teks mata kuliah pada setiap katalog. |
| [`text_cleaning_comparison.csv`](text_cleaning_comparison.csv) | Perbandingan hasil metode pembersihan teks awal dan metode revisi. |
| [`text_fallback_review.csv`](text_fallback_review.csv) | Hasil peninjauan deskripsi mata kuliah yang sebelumnya menggunakan judul sebagai fallback. |

## 4. Subject Encoding

| File | Deskripsi |
|---|---|
| [`subject_distribution.csv`](subject_distribution.csv) | Distribusi kategori subject yang digunakan sebagai salah satu fitur node mata kuliah. |

## 5. Data Splitting

| File | Deskripsi |
|---|---|
| [`positive_split_catalog.csv`](positive_split_catalog.csv) | Distribusi pasangan positif berdasarkan katalog dan subset dataset. |
| [`positive_split_distribution.csv`](positive_split_distribution.csv) | Distribusi hubungan prasyarat wajib dan alternatif pada training, validation, dan testing set. |

## 6. Negative Sampling

| File | Deskripsi |
|---|---|
| [`negative_sampling_audit.csv`](negative_sampling_audit.csv) | Hasil audit karakteristik subject pada pasangan positif dan pasangan negatif hasil sampling. |
| [`pair_distribution.csv`](pair_distribution.csv) | Distribusi pasangan mata kuliah berdasarkan kelas target dan subset dataset. |
| [`pair_distribution_catalog.csv`](pair_distribution_catalog.csv) | Distribusi pasangan mata kuliah berdasarkan katalog, kelas target, dan subset dataset. |

Kelas target yang digunakan:

| Label | Kelas | Keterangan |
|---|---|---|
| 0 | Tidak Tercatat | Hubungan prasyarat tidak tercatat dalam dataset. |
| 1 | Wajib | Hubungan prasyarat wajib. |
| 2 | Alternatif | Hubungan prasyarat alternatif. |

Label 0 merupakan pasangan negatif hasil sampling dan tidak selalu menunjukkan bahwa hubungan prasyarat tersebut tidak mungkin ada.

## 7. Graph Context dan Masking

| File | Deskripsi |
|---|---|
| [`fold_distribution.csv`](fold_distribution.csv) | Distribusi pasangan dan kelas target pada lima fold training. |
| [`graph_context_audit.csv`](graph_context_audit.csv) | Hasil audit pembentukan graf konteks dan pemeriksaan pemisahan hubungan target untuk mengendalikan data leakage. |

Output pada tahap ini digunakan untuk mendokumentasikan penerapan rotating stratified 5-fold masking dalam pembentukan graf konteks pada model GraphSAGE.

## 8. Baseline Multilayer Perceptron (MLP)

Baseline MLP digunakan sebagai model pembanding yang melakukan klasifikasi pasangan mata kuliah berdasarkan fitur node tanpa memanfaatkan struktur ketetanggaan graf melalui message passing.

Tahap baseline MLP terdiri dari dua eksperimen.

### Eksperimen 1

Eksperimen awal menggunakan satu fold target per epoch tanpa pembobotan kelas pada fungsi loss.

File dengan awalan `baseline_mlp_` (selain `baseline_mlp_v2_`) mencakup keluaran eksperimen pertama, seperti riwayat pelatihan, hasil evaluasi, konfigurasi, dan visualisasi performa model.

### Eksperimen 2

Eksperimen kedua menggunakan lima fold target per epoch dan class-weighted cross-entropy untuk meningkatkan kemampuan model dalam mengenali setiap kelas target.

File dengan awalan `baseline_mlp_v2_` merupakan keluaran dari eksperimen kedua.

| File | Deskripsi |
|---|---|
| [`baseline_mlp_v2_classification_report.png`](baseline_mlp_v2_classification_report.png) | Visualisasi precision, recall, dan F1-score setiap kelas pada validation set. |
| [`baseline_mlp_v2_confusion_matrix.png`](baseline_mlp_v2_confusion_matrix.png) | Visualisasi perbandingan kelas aktual dan hasil prediksi model MLP eksperimen kedua. |

Keluaran pelatihan dan evaluasi MLP mencakup:

- Training dan validation loss.
- Riwayat Macro F1-score.
- Metrik evaluasi model.
- Classification report.
- Confusion matrix.
- Konfigurasi eksperimen.

## 9. Baseline GraphSAGE Standar

Baseline GraphSAGE standar digunakan untuk mengukur kontribusi informasi struktural graf terhadap performa prediksi hubungan prasyarat antarmata kuliah.

Model menggunakan mean aggregation untuk membentuk representasi node berdasarkan informasi dari node tetangga.

File dengan awalan `baseline_graphsage_` merupakan hasil pelatihan dan evaluasi model GraphSAGE standar.

| File | Deskripsi |
|---|---|
| [`baseline_graphsage_classification_report.png`](baseline_graphsage_classification_report.png) | Visualisasi precision, recall, dan F1-score setiap kelas pada validation set. |
| [`baseline_graphsage_confusion_matrix.png`](baseline_graphsage_confusion_matrix.png) | Visualisasi distribusi hasil klasifikasi model GraphSAGE berdasarkan kelas aktual dan kelas prediksi. |

Keluaran pelatihan dan evaluasi GraphSAGE mencakup:

- Training dan validation loss.
- Riwayat Macro F1-score.
- Metrik evaluasi model.
- Classification report.
- Confusion matrix.
- Konfigurasi eksperimen.

## 10. Baseline Model Comparison

| File | Deskripsi |
|---|---|
| [`baseline_model_comparison.png`](baseline_model_comparison.png) | Visualisasi perbandingan performa model baseline MLP dan GraphSAGE standar. |

### Ringkasan Hasil Validasi

| Metrik | MLP Eksperimen 2 | GraphSAGE Standar |
|---|---:|---:|
| Accuracy | 0.7563 | 0.7834 |
| Macro Precision | 0.7329 | 0.7650 |
| Macro Recall | 0.7587 | 0.7963 |
| Macro F1-score | 0.7435 | 0.7771 |
| ROC-AUC OvR | 0.8967 | 0.9134 |
| Best Epoch | 71 | 97 |

GraphSAGE standar memperoleh Macro F1-score yang lebih tinggi dibandingkan baseline MLP pada konfigurasi eksperimen yang digunakan.

Hasil ini digunakan sebagai dasar perbandingan dalam pengembangan model Relation-aware GraphSAGE.

**Catatan:** Seluruh metrik pada tabel merupakan hasil evaluasi validation set, bukan hasil evaluasi final pada testing set.

## 11. Visualisasi Hasil

### Baseline Model Comparison

<div align="center">
  <img src="baseline_model_comparison.png" width="85%" alt="Baseline Model Comparison">
</div>

### Classification Report

| Baseline MLP | Baseline GraphSAGE |
|:---:|:---:|
| <img src="baseline_mlp_v2_classification_report.png" width="400"> | <img src="baseline_graphsage_classification_report.png" width="400"> |

### Confusion Matrix

| Baseline MLP | Baseline GraphSAGE |
|:---:|:---:|
| <img src="baseline_mlp_v2_confusion_matrix.png" width="400"> | <img src="baseline_graphsage_confusion_matrix.png" width="400"> |

## 12. Environment dan Dependencies

| File | Deskripsi |
|---|---|
| [`environment_stage1.json`](environment_stage1.json) | Dokumentasi konfigurasi environment yang digunakan pada tahap persiapan data. |
| [`requirements-stage1.txt`](requirements-stage1.txt) | Daftar versi library yang digunakan pada tahap persiapan environment dan pengolahan data. |

## Format File

| Format | Kegunaan |
|---|---|
| `.csv` | Menyimpan hasil audit, statistik graf, distribusi data, riwayat pelatihan, dan metrik evaluasi. |
| `.png` | Menyimpan visualisasi hasil analisis dan evaluasi model. |
| `.json` | Menyimpan konfigurasi dan informasi pendukung eksperimen. |
| `.txt` | Menyimpan daftar dependensi dan versi library. |
| `.md` | Dokumentasi isi folder dan penjelasan hasil pengolahan. |

## Sumber Output

File dalam folder ini dihasilkan melalui tahapan pengerjaan pada notebook berikut:

| Notebook | Tahapan |
|---|---|
| [`Kel7_Graf_Preprocessing_EDA.ipynb`](../notebooks/Kel7_Graf_Preprocessing_EDA.ipynb) | Preprocessing dan exploratory data analysis. |
| [`Kel7_ Graf_Data_Preparation.ipynb`](../notebooks/Kel7_%20Graf_Data_Preparation.ipynb) | Data preparation, feature construction, graph construction, negative sampling, dan masking. |
| [`Kel7_Graf_Baseline_MLP.ipynb`](../notebooks/Kel7_Graf_Baseline_MLP.ipynb) | Pelatihan dan evaluasi baseline Multilayer Perceptron. |
| [`Kel7_Graf_Baseline_GraphSAGEStandar.ipynb`](../notebooks/Kel7_Graf_Baseline_GraphSAGEStandar.ipynb) | Pelatihan, evaluasi, dan perbandingan model baseline GraphSAGE standar. |

## Penggunaan

Seluruh file output digunakan sebagai:

- Dokumentasi hasil preprocessing dan data preparation.
- Pendukung analisis struktur jaringan mata kuliah.
- Dokumentasi pembentukan fitur, pasangan data, dan graf konteks.
- Bahan evaluasi performa model.
- Bahan perbandingan antar-model.
- Bahan visualisasi laporan dan presentasi.
- Pendukung reproduktibilitas eksperimen.

## Direktori Terkait

| Direktori | Keterangan |
|---|---|
| [`data/raw/`](../data/raw/) | Dataset awal sebelum pengolahan. |
| [`data/processed/`](../data/processed/) | Dataset, fitur node, pasangan berlabel, dan konfigurasi siap pemodelan. |
| [`curriculum_audit/`](../curriculum_audit/) | Hasil audit dan validasi struktur kurikulum. |
| [`notebooks/`](../notebooks/) | Notebook pengolahan data, pelatihan, dan evaluasi model. |
| [`checkpoints/`](../checkpoints/) | Bobot model terbaik hasil pelatihan. |
| [`images/`](../images/) | Dokumentasi ontologi dan ilustrasi arsitektur model. |

---

[Kembali ke halaman utama repository](../README.md)
