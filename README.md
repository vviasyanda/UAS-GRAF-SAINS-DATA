# Prediksi Hubungan Prasyarat Antarmata Kuliah Menggunakan Graph Neural Network

**Proyek Ujian Akhir Semester (UAS) — Graf Sains Data**  
**S1 Sains Data | Kelompok 7 — Kelas 2023D**

## Anggota Kelompok

| Nama | NIM | GitHub |
|---|---|---|
| Diva Cahya Fatikhah | 23031554206 | [@divacahya21](https://github.com/divacahya21) |
| Rosdiana Vivia Syandana | 23031554171 | [@vviasyanda](https://github.com/vviasyanda) |
| Eka Arinda Wulandari | 23031554185 | [@ekaarinda](https://github.com/ekaarinda) |
| Ilham Akbar S | 23031554044 | [@ilham1629](https://github.com/ilham1629) |

## Gambaran Proyek

Proyek ini mengkaji **prediksi hubungan prasyarat antarmata kuliah** untuk mendukung evaluasi struktur kurikulum perguruan tinggi. Mata kuliah direpresentasikan sebagai **node**, sedangkan hubungan prasyarat dimodelkan sebagai **edge berarah** dari mata kuliah prasyarat menuju mata kuliah tujuan.

Pendekatan yang digunakan adalah *multi-relational link prediction*, yaitu klasifikasi pasangan mata kuliah ke dalam tiga kategori: tidak tercatat, prasyarat wajib, dan prasyarat alternatif. Proyek meliputi audit dan preprocessing dataset, analisis jaringan, konstruksi fitur dan graf, pelatihan model baseline, serta rancangan model yang mempertimbangkan jenis relasi.

Prediksi merupakan **kandidat untuk ditinjau**, bukan keputusan otomatis bahwa suatu mata kuliah harus menjadi prasyarat. Keputusan akademik tetap memerlukan verifikasi pengelola kurikulum.

## Tujuan

1. Menyiapkan dataset mata kuliah dan hubungan prasyarat yang konsisten untuk analisis graf.
2. Menganalisis karakteristik jaringan, distribusi kelas, dan kualitas data.
3. Membentuk fitur node, pasangan klasifikasi, serta konteks graf dengan pengendalian *data leakage*.
4. Membandingkan baseline **MLP** dan **GraphSAGE standar**, serta mengembangkan **Relation-aware GraphSAGE** sebagai model utama.
5. Menyajikan metrik, visualisasi, dan hasil analisis untuk mendukung peninjauan kurikulum.

## Sumber dan Karakteristik Dataset

Sumber dataset: [Mendeley Data](https://data.mendeley.com/datasets/fs2hvkps7z/1) — DOI: [10.17632/fs2hvkps7z.1](https://doi.org/10.17632/fs2hvkps7z.1).

**Korpus awal** mencakup 13 perguruan tinggi, 32 edisi katalog, 51.858 catatan mata kuliah, dan 39.709 catatan hubungan prasyarat. File sumber yang tersimpan di [`data/raw/`](data/raw/) adalah `courses.zip` (memuat data mata kuliah), `prereq_edges.csv`, `datasets.json`, dan `data_dictionary.csv`.

Setelah pemilihan katalog, pemeriksaan integritas, dan konstruksi dataset, diperoleh data eksperimen berikut (berdasarkan [`outputs/data_preparation_summary.csv`](outputs/data_preparation_summary.csv) dan [`data/processed/data_config.json`](data/processed/data_config.json)):

| Karakteristik data eksperimen | Jumlah |
|---|---:|
| Katalog terpilih | 9 |
| Node mata kuliah | 14.480 |
| Edge prasyarat wajib | 7.414 |
| Edge prasyarat alternatif | 2.928 |
| Total edge positif | 10.342 |
| Pasangan negatif hasil sampling | 10.342 |
| **Total pasangan berlabel** | **20.684** |
| Node terisolasi pada graf positif | 6.020 |
| Subject unik | 552 |

### Pembagian Dataset

Pembagian pasangan berlabel menggunakan rasio sekitar **70% training, 15% validation, dan 15% testing**. Negatif disampling dengan rasio 1:1 terhadap hubungan positif, dari pasangan dalam katalog yang sama dan dengan pengecualian pasangan hubungan yang diketahui serta *self-loop*.

| Subset | Tidak tercatat (0) | Wajib (1) | Alternatif (2) | Total |
|---|---:|---:|---:|---:|
| Training | 7.239 | 5.190 | 2.049 | 14.478 |
| Validation | 1.551 | 1.112 | 439 | 3.102 |
| Testing | 1.552 | 1.112 | 440 | 3.104 |
| **Total** | **10.342** | **7.414** | **2.928** | **20.684** |

**Catatan:** Label 0 berarti hubungan **tidak tercatat dalam dataset**, bukan bukti bahwa pasangan mata kuliah pasti tidak memiliki hubungan prasyarat.

## Representasi Graf dan Fitur

- **Jenis graf:** multi-relational directed graph; arah edge: prasyarat → mata kuliah tujuan.
- **Kelas target:** `0 = tidak tercatat`, `1 = wajib`, `2 = alternatif`.
- **Fitur node:** judul, deskripsi, subject, dan kredit mata kuliah.
- **Text embedding:** 384 dimensi dari `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`, menggunakan *chunking*, *weighted mean pooling*, dan normalisasi.
- **Subject embedding:** 16 dimensi, dipelajari saat training.
- **Credits:** 1 fitur numerik yang dinormalisasi.
- **Gabungan dimensi fitur model:** **401** (384 + 16 + 1).

File utama: [`text_x.npy`](data/processed/text_x.npy), [`subject_id.npy`](data/processed/subject_id.npy), [`credit_x.npy`](data/processed/credit_x.npy), [`node_map.csv`](data/processed/node_map.csv), dan [`edges_mapped.csv`](data/processed/edges_mapped.csv). Konfigurasi detail tersedia di [`data/processed/`](data/processed/).

### Pengendalian Kebocoran Data

Pada **GraphSAGE**, training menggunakan *rotating stratified 5-fold masking*: pasangan dalam fold target digunakan untuk supervisi, sementara hanya **edge positif dari fold lainnya** yang membentuk graf konteks. Data validation dan testing tidak dimasukkan sebagai edge konteks. Untuk evaluasi validation, konteks graf menggunakan 7.239 edge positif training. Edge negatif tidak dimasukkan ke adjacency, dan edge balik tidak ditambahkan.

**MLP tidak melakukan message passing**, sehingga tidak menggunakan graf konteks dalam prediksinya. Audit pemisahan konteks tersedia di [`outputs/graph_context_audit.csv`](outputs/graph_context_audit.csv).

## Alur Pengerjaan dan Notebook

> **Catatan penamaan:** Tautan notebook baseline di bawah menggunakan nama baru `Kel7_Graf_Baseline_MLP.ipynb` dan `Kel7_Graf_Baseline_GraphSAGEStandar.ipynb`. Pastikan kedua file sudah di-*rename* pada branch `main` sebelum menggunakan README ini.

| Tahap | Notebook / keluaran | Cakupan |
|---|---|---|
| 1. Preprocessing & EDA | [`Kel7_Graf_Preprocessing_EDA.ipynb`](notebooks/Kel7_Graf_Preprocessing_EDA.ipynb) | Audit katalog, duplikasi dan identitas, validasi relasi, seleksi katalog, pemeriksaan siklus, EDA awal. |
| 2. Data Preparation & Graph Construction | [`Kel7_ Graf_Data_Preparation.ipynb`](notebooks/Kel7_%20Graf_Data_Preparation.ipynb) | Pemetaan node/edge, analisis graf, pembersihan teks, embedding, encoding subject/kredit, negative sampling, split dan graf konteks. |
| 3. Baseline MLP | [`Kel7_Graf_Baseline_MLP.ipynb`](notebooks/Kel7_Graf_Baseline_MLP.ipynb) | Dua eksperimen MLP, training/validation, evaluasi, visualisasi, dan checkpoint. |
| 4. Baseline GraphSAGE | [`Kel7_Graf_Baseline_GraphSAGESatandar.ipynb`](notebooks/Kel7_Graf_Baseline_GraphSAGEStandar.ipynb) | Mean aggregation, masking graf konteks, training/validation, evaluasi, dan perbandingan baseline. |
| 5. Relation-aware GraphSAGE | [`images/`](images/) | **Dokumentasi arsitektur tersedia**; notebook training dan hasil evaluasinya belum ada dalam snapshot repository yang diperiksa. |
| 6. Evaluasi final & inferensi | Belum tersedia pada snapshot | Perbandingan akhir tiga model pada test set dan peninjauan kandidat hubungan. |

Pada snapshot repository yang diperiksa, notebook baseline memiliki output eksekusi dan tidak menyimpan *error output*. Hal ini tidak menggantikan pengujian reproduktibilitas dari runtime baru.

## Model dan Konfigurasi Baseline

### MLP

MLP menggunakan fitur pasangan mata kuliah tanpa memanfaatkan struktur ketetanggaan graf. Dua eksperimen tercatat:

- **Eksperimen 1:** satu fold target per epoch, tanpa class weighting. Model cenderung memprediksi kelas 0.
- **Eksperimen 2:** lima fold target per epoch, menggunakan *class-weighted cross-entropy*. Checkpoint dipilih berdasarkan validation Macro F1-score.

### GraphSAGE Standar

GraphSAGE membentuk embedding node dengan dua lapisan agregasi rata-rata (*mean aggregation*) terhadap tetangga masuk, lalu melakukan klasifikasi pasangan mata kuliah. Versi baseline ini **belum menggunakan bobot agregasi terpisah untuk jenis edge wajib dan alternatif**.

Konfigurasi utama eksperimen baseline terbaik:

| Komponen | Nilai |
|---|---|
| Optimizer | Adam |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Dropout | 0.2 |
| Maksimum epoch | 100 |
| Fold target training | 5 fold per epoch |
| Loss | Class-weighted cross-entropy |
| Pemilihan model | Macro F1-score validation |

### Relation-aware GraphSAGE

Model utama direncanakan membedakan jenis edge wajib dan alternatif saat agregasi. Pada snapshot repository yang diperiksa, tersedia ilustrasi [arsitektur Relation-aware GraphSAGE](images/arsitektur_relation_aware_graphsage.jpeg) dan [ontologi prasyarat](images/ontologi_prasyarat.jpeg), **namun notebook implementasi atau hasil evaluasi Relation-aware GraphSAGE belum ditemukan** dalam snapshot yang diperiksa.

## Hasil Validasi Baseline

Metrik berikut berasal dari file CSV yang tersimpan di [`outputs/`](outputs/). **Ini adalah hasil validation set, bukan hasil test set.**

| Metrik | MLP (eksperimen 2) | GraphSAGE standar |
|---|---:|---:|
| Accuracy | 0.7563 | **0.7834** |
| Macro Precision | 0.7329 | **0.7650** |
| Macro Recall | 0.7587 | **0.7963** |
| **Macro F1-score** | **0.7435** | **0.7771** |
| ROC-AUC OvR | 0.8967 | **0.9134** |
| Epoch terbaik | 71 | 97 |

Eksperimen MLP pertama memperoleh validation Macro F1-score **0.2222**. Setelah perubahan prosedur training dan pembobotan kelas, MLP eksperimen kedua mencapai **0.7435**. GraphSAGE standar mencapai **0.7771**, atau lebih tinggi sekitar **0.0337** poin Macro F1 dibandingkan hasil MLP eksperimen kedua. Hasil ini menunjukkan manfaat struktur graf **pada konfigurasi baseline yang telah diuji**, bukan klaim performa final seluruh model.

### Visualisasi Hasil

**Perbandingan validasi MLP dan GraphSAGE**

![Perbandingan metrik baseline](outputs/baseline_model_comparison.png)

| Classification Report MLP (Eksperimen 2) | Classification Report GraphSAGE |
|---|---|
| ![Classification report MLP](outputs/baseline_mlp_v2_classification_report.png) | ![Classification report GraphSAGE](outputs/baseline_graphsage_classification_report.png) |

| Confusion Matrix MLP (Eksperimen 2) | Confusion Matrix GraphSAGE |
|---|---|
| ![Confusion matrix MLP](outputs/baseline_mlp_v2_confusion_matrix.png) | ![Confusion matrix GraphSAGE](outputs/baseline_graphsage_confusion_matrix.png) |

Grafik training lainnya tersedia pada folder [`outputs/`](outputs/), termasuk riwayat loss, Macro F1-score, serta visualisasi eksperimen MLP pertama.

## Visualisasi Konsep Graf

| Ontologi hubungan prasyarat | Rancangan Relation-aware GraphSAGE |
|---|---|
| ![Ontologi prasyarat](images/ontologi_prasyarat.jpeg) | ![Arsitektur relation-aware GraphSAGE](images/arsitektur_relation_aware_graphsage.jpeg) |

Kedua gambar tersebut merupakan dokumentasi konsep/arsitektur, bukan bukti bahwa model utama telah selesai dilatih.

## Struktur Repository

```text
UAS-GRAF-SAINS-DATA/
├── README.md
├── curriculum_audit/       # Data kandidat dan hasil audit katalog/relasi
├── data/
│   ├── raw/                # Dataset awal dan data dictionary
│   └── processed/          # Dataset siap model, fitur .npy, split, konfigurasi
├── notebooks/
│   ├── Kel7_Graf_Preprocessing_EDA.ipynb
│   ├── Kel7_ Graf_Data_Preparation.ipynb
│   ├── Kel7_Graf_Baseline_MLP.ipynb
│   └── Kel7_Graf_Baseline_GraphSAGEStandar.ipynb
├── outputs/                # Hasil audit, tabel metrik, grafik, konfigurasi
├── checkpoints/
│   ├── baseline_mlp_best.pt
│   ├── baseline_mlp_v2_best.pt
│   └── baseline_graphsage_best.pt
└── images/
    ├── ontologi_prasyarat.jpeg
    └── arsitektur_relation_aware_graphsage.jpeg
```

### Isi Folder Penting

| Folder | File atau keluaran utama |
|---|---|
| [`curriculum_audit/`](curriculum_audit/) | `candidate_nodes.csv`, `candidate_edges.csv`, `candidate_groups.csv`, `catalog_audit.csv`, `quarantine_cycles.csv`, dan audit terkait. |
| [`data/raw/`](data/raw/) | `courses.zip`, `prereq_edges.csv`, `datasets.json`, `data_dictionary.csv`. |
| [`data/processed/`](data/processed/) | `text_x.npy`, `subject_id.npy`, `credit_x.npy`, `train_pairs.csv`, `val_pairs.csv`, `test_pairs.csv`, konfigurasi dan pemetaan. |
| [`notebooks/`](notebooks/) | 2 notebook preprocessing/data preparation dan 2 notebook baseline. |
| [`outputs/`](outputs/) | Audit preprocessing/EDA, distribusi dan masking, CSV evaluasi, history, grafik, konfigurasi dan perbandingan baseline. |
| [`checkpoints/`](checkpoints/) | 2 checkpoint MLP dan 1 checkpoint GraphSAGE. |
| [`images/`](images/) | Visualisasi ontologi dan rancangan arsitektur model utama. |

## Menjalankan Proyek

1. *Clone* repository dan gunakan Google Colab atau lingkungan Python yang kompatibel.
2. Pelajari [`data/raw/README.md`](data/raw/README.md) dan [`data/processed/README.md`](data/processed/README.md) untuk skema data, fitur, dan ketentuan konteks graf.
3. Urutan persiapan data: [`Kel7_Graf_Preprocessing_EDA.ipynb`](notebooks/Kel7_Graf_Preprocessing_EDA.ipynb) → [`Kel7_ Graf_Data_Preparation.ipynb`](notebooks/Kel7_%20Graf_Data_Preparation.ipynb).
4. Gunakan keluaran pada `data/processed/` untuk menjalankan [`Kel7_Graf_Baseline_MLP.ipynb`](notebooks/Kel7_Graf_Baseline_MLP.ipynb) dan [`Kel7_Graf_Baseline_GraphSAGESatandar.ipynb`](notebooks/Kel7_Graf_Baseline_GraphSAGEStandar.ipynb).
5. Periksa hasil yang tersimpan pada `outputs/` dan bobot model pada `checkpoints/`.

**Catatan reproduktibilitas:** Notebook disusun untuk eksekusi di Colab, sebagian memasang dependensi dan mengambil repository GitHub secara langsung. Daftar versi environment tahap persiapan tersedia pada [`outputs/requirements-stage1.txt`](outputs/requirements-stage1.txt); file tersebut bukan jaminan bahwa seluruh dependensi untuk setiap notebook telah dikunci secara lengkap. Jangan menggunakan `test_pairs.csv` untuk memilih hyperparameter atau checkpoint.

## Teknologi

![Python](https://img.shields.io/badge/Python-7895B2?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-9785BA?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-70A9A1?style=flat&logo=numpy&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-91A982?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CE8275?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-D5A373?style=flat&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-789BA8?style=flat&logo=python&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence%20Transformers-B9A27A?style=flat&logo=huggingface&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-C5AD68?style=flat&logo=googlecolab&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-7A8BA6?style=flat&logo=github&logoColor=white)

## Status Pengerjaan Berdasarkan Snapshot Repository

| Tahap | Status yang dapat diverifikasi |
|---|---|
| Preprocessing dan audit dataset | Notebook, data kandidat, dan output tersedia |
| Data preparation dan graph construction | Notebook, fitur, split, konfigurasi, dan output tersedia |
| Baseline MLP (dua eksperimen) | Notebook tereksekusi, output dan checkpoint tersedia |
| Baseline GraphSAGE standar | Notebook tereksekusi, output dan checkpoint tersedia |
| Perbandingan baseline pada validation set | CSV dan grafik tersedia |
| Dokumentasi ontologi dan Relation-aware GraphSAGE | Dua gambar tersedia |
| Implementasi Relation-aware GraphSAGE | **Belum ditemukan pada snapshot repository** |
| Evaluasi test set dan rekomendasi final | **Belum ditemukan pada snapshot repository** |

*Status di atas berdasarkan file yang tersedia pada salinan repository yang diperiksa, bukan penilaian terhadap pekerjaan yang mungkin masih disimpan secara lokal oleh anggota kelompok.*

## Referensi Dataset

Mendeley Data. *A Confound-Annotated Multi-Institution Curriculum Dataset with Parsed Prerequisite Logic*. [https://doi.org/10.17632/fs2hvkps7z.1](https://doi.org/10.17632/fs2hvkps7z.1).
