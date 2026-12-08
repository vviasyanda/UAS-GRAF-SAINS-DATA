# Notebooks

Folder ini berisi notebook yang digunakan dalam tahapan penelitian
Prediksi Hubungan Prasyarat Antarmata Kuliah Menggunakan Graph Neural Network.

## Daftar Notebook

| Notebook | Deskripsi | Status |
|---|---|---|
| [Kel7_Graf_Preprocessing_EDA.ipynb](Kel7_Graf_Preprocessing_EDA.ipynb) | Pembersihan data awal, audit katalog, seleksi dataset, validasi hubungan prasyarat, dan eksplorasi data. | Selesai |
| [Kel7_Graf_Data_Preparation.ipynb](Kel7_Graf_Data_Preparation.ipynb) | Validasi dataset kandidat, analisis struktur graf, node mapping, edge mapping, pembentukan fitur simpul, pembagian dataset, negative sampling, serta graph context dan masking. | Selesai |

## Urutan Pengerjaan

1. Preprocessing dan Exploratory Data Analysis (EDA).
2. Data Preparation dan Graph Construction.
3. Pengembangan model baseline MLP dan GraphSAGE.
4. Pengembangan model Relation-aware GraphSAGE.
5. Evaluasi model dan inferensi.
6. Visualisasi hasil penelitian.

Hasil preprocessing awal tersedia pada folder
[curriculum_audit](../curriculum_audit).

Dataset akhir untuk pengembangan model tersedia pada folder
[data/processed](../data/processed).

Hasil audit, statistik, dan dokumentasi pendukung tersedia pada folder
[outputs](../outputs).
