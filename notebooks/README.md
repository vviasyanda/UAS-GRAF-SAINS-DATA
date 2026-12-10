# Notebook Proyek — UAS Graf Sains Data

Folder `notebooks/` berisi notebook pengolahan data, analisis graf, dan pengembangan model untuk proyek **Prediksi Hubungan Prasyarat Antarmata Kuliah Menggunakan Graph Neural Network**.

## Daftar Notebook

| Urutan | Notebook | Cakupan | Status berdasarkan snapshot |
|---|---|---|---|
| 1 | [Kel7_Graf_Preprocessing_EDA.ipynb](Kel7_Graf_Preprocessing_EDA.ipynb) | Audit katalog, seleksi data, pembersihan awal, validasi hubungan dan EDA. | Notebook tersedia |
| 2 | [Kel7_ Graf_Data_Preparation.ipynb](Kel7_%20Graf_Data_Preparation.ipynb) | Analisis struktur graf, pemetaan node dan edge, fitur, negative sampling, pembagian dataset, dan konteks graf. | Notebook tersedia |
| 3 | [Kel7_Graf_Baseline_MLP.ipynb](Kel7_Graf_Baseline_MLP.ipynb) | Dua eksperimen MLP, training, validasi, classification report, confusion matrix, dan checkpoint. | Hasil validasi tersedia |
| 4 | [Kel7_Graf_Baseline_GraphSAGEStandar.ipynb](Kel7_Graf_Baseline_GraphSAGEStandar.ipynb) | GraphSAGE standar, masking konteks, training, validasi, visualisasi, dan perbandingan baseline. | Hasil validasi tersedia |

> **Penting:** Dua nama notebook baseline di tabel adalah nama baru. Pastikan file benar-benar telah diganti namanya di repository sebelum memperbarui README ini. Notebook Data Preparation masih memakai spasi pada nama file aslinya.

## Alur Pengerjaan

1. Preprocessing dan Exploratory Data Analysis (EDA).
2. Data Preparation dan Graph Construction.
3. Pengembangan baseline MLP dan GraphSAGE standar.
4. Pengembangan model utama Relation-aware GraphSAGE.
5. Evaluasi akhir pada test set dan inferensi.
6. Dokumentasi serta visualisasi hasil.

## Folder Terkait

- [curriculum_audit/](../curriculum_audit/) — hasil audit dan kandidat dataset.
- [data/raw/](../data/raw/) — sumber data.
- [data/processed/](../data/processed/) — data dan fitur siap model.
- [outputs/](../outputs/) — metrik, riwayat training, konfigurasi, serta grafik.
- [checkpoints/](../checkpoints/) — bobot model terbaik.

**Catatan:** Hasil baseline yang tersedia adalah hasil pada **validation set**, belum evaluasi final test set.
