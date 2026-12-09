# Prediksi Hubungan Prasyarat Antarmata Kuliah Menggunakan Graph Neural Network

Proyek Ujian Akhir Semester (UAS) Graf Sains Data
S1 Sains Data – Kelompok 7 2023D

## Anggota Kelompok

| Nama | NIM | GitHub |
|---|---|---|
| Diva Cahya Fatikhah | 23031554206 | [@divacahya21](https://github.com/divacahya21) |
| Rosdiana Vivia Syandana | 23031554171 | [@vviasyanda](https://github.com/vviasyanda) |
| Eka Arinda Wulandari | 23031554185 | [@ekaarinda](https://github.com/ekaarinda) |
| Ilham Akbar S | 23031554044 | [@ilham1629](https://github.com/ilham1629) |


## Deskripsi Proyek

Proyek ini bertujuan mengembangkan model Graph Neural Network (GNN) untuk mendukung evaluasi struktur kurikulum perguruan tinggi.

Mata kuliah direpresentasikan sebagai node, sedangkan hubungan prasyarat wajib dan alternatif direpresentasikan sebagai edge. Melalui pendekatan Multi-relational Link Prediction, model diharapkan dapat menemukan kandidat hubungan prasyarat baru dan membantu meninjau hubungan prasyarat yang sudah tercatat.

Hasil prediksi digunakan sebagai bahan pertimbangan bagi pengelola program studi dalam mengevaluasi kurikulum.

## Tujuan Proyek

- Membangun Knowledge Graph berdasarkan hubungan prasyarat antarmata kuliah.
- Mengembangkan model GNN untuk memprediksi keberadaan dan jenis hubungan prasyarat.
- Membandingkan performa beberapa model.
- Menghasilkan rekomendasi dan visualisasi hubungan prasyarat antarmata kuliah.

## Dataset

Dataset diperoleh dari repositori Mendeley Data.

Sumber: [Mendeley Data](https://data.mendeley.com/datasets/fs2hvkps7z/1)

Dataset awal terdiri dari:

| Karakteristik | Jumlah |
|---|---:|
| Perguruan tinggi | 13 |
| Edisi katalog | 32 |
| Catatan mata kuliah | 51.858 |
| Catatan hubungan prasyarat | 39.709 |

File utama yang digunakan:

- `courses.csv` — Informasi mata kuliah.
- `prereq_edges.csv` — Informasi hubungan prasyarat.
- `datasets.json` — Metadata dataset.

## Desain Graf

- Jenis graf: Multi-relational Directed Graph
- Jenis node: Mata kuliah
- Jenis edge:
  - Required Prerequisite (prasyarat wajib)
  - Alternative Prerequisite (prasyarat alternatif)
- Fitur node:
  - Title
  - Description
  - Credits
  - Subject


## Metode

Proyek ini menggunakan pendekatan *Multi-relational Link Prediction* untuk memprediksi tiga kelas hubungan prasyarat antarmata kuliah:

- Kelas 0: Tidak tercatat sebagai hubungan prasyarat
- Kelas 1: Required Prerequisite (prasyarat wajib)
- Kelas 2: Alternative Prerequisite (prasyarat alternatif)

Tiga arsitektur model yang digunakan dalam proyek ini:

1. **Multi-Layer Perceptron (MLP)** — Model baseline yang menggunakan fitur pasangan mata kuliah tanpa message passing.
2. **GraphSAGE Standar** — Model baseline yang memanfaatkan struktur graf melalui agregasi informasi node tetangga.
3. **Relation-aware GraphSAGE** — Model utama yang dirancang untuk membedakan jenis hubungan prasyarat dalam proses agregasi graf.

Baseline MLP dan GraphSAGE telah diimplementasikan dan dievaluasi pada data validasi. Pengembangan dan evaluasi final Relation-aware GraphSAGE menjadi bagian tahap berikutnya.


Pelatihan baseline menggunakan pembagian lima fold pada data training. Khusus GraphSAGE, hubungan positif di luar fold target digunakan sebagai konteks graf untuk message passing, sedangkan fold target digunakan sebagai pasangan yang diprediksi.

Pada MLP, dilakukan dua eksperimen. Eksperimen pertama menggunakan prosedur training awal tanpa class weighting, sedangkan eksperimen kedua menggunakan seluruh lima fold per epoch dan class-weighted cross-entropy untuk menangani ketidakseimbangan kelas.

GraphSAGE standar dilatih menggunakan lima fold per epoch dengan class-weighted cross-entropy. Pemilihan checkpoint terbaik dilakukan berdasarkan nilai Macro F1-score pada validation set.

## Metrik Evaluasi

- Accuracy
- Precision
- Recall
- Macro F1-score
- ROC-AUC


## Hasil Eksperimen Sementara

Hasil MLP yang ditampilkan merupakan eksperimen kedua, yaitu model terbaik setelah penyesuaian prosedur training. Pada eksperimen pertama, MLP memperoleh Macro F1-score validasi sebesar 0.2222, sedangkan pada eksperimen kedua meningkat menjadi 0.7435.


| Metrik | MLP | GraphSAGE |
|---|---:|---:|
| Accuracy | 0.7563 | 0.7834 |
| Macro Precision | 0.7329 | 0.7650 |
| Macro Recall | 0.7587 | 0.7963 |
| Macro F1-score | 0.7435 | 0.7771 |
| ROC-AUC OvR | 0.8967 | 0.9134 |
| Best Epoch | 71 | 97 |

GraphSAGE memperoleh Macro F1-score validasi yang lebih tinggi dibandingkan MLP, yaitu 0.7771 berbanding 0.7435. Hasil ini menunjukkan manfaat penggunaan informasi struktur graf pada konfigurasi eksperimen yang diuji.

Perbandingan dengan Relation-aware GraphSAGE dan evaluasi pada test set akan dilakukan pada tahap evaluasi final.


## Teknologi

<picture><img alt="Python" src="https://img.shields.io/badge/Python-7895B2?style=flat&logo=python&logoColor=white"></picture>
<picture><img alt="Pandas" src="https://img.shields.io/badge/Pandas-9785BA?style=flat&logo=pandas&logoColor=white"></picture>
<picture><img alt="NumPy" src="https://img.shields.io/badge/NumPy-70A9A1?style=flat&logo=numpy&logoColor=white"></picture>
<picture><img alt="NetworkX" src="https://img.shields.io/badge/NetworkX-91A982?style=flat&logo=python&logoColor=white"></picture>
<picture><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-CE8275?style=flat&logo=pytorch&logoColor=white"></picture>
<picture><img alt="PyTorch Geometric" src="https://img.shields.io/badge/PyTorch%20Geometric-B78DAF?style=flat&logo=pyg&logoColor=white"></picture>
<picture><img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-D5A373?style=flat&logo=scikitlearn&logoColor=white"></picture>
<picture><img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-789BA8?style=flat&logo=python&logoColor=white"></picture>
<picture><img alt="Google Colab" src="https://img.shields.io/badge/Google%20Colab-C5AD68?style=flat&logo=googlecolab&logoColor=white"></picture>



  
