# Processed Dataset

Dataset hasil Data Preparation & Graph Construction
untuk proyek UAS Graf Sains Data Kelompok 7.

## Karakteristik Dataset

- Jumlah perguruan tinggi: 9
- Jumlah node: 14.480
- Hubungan wajib: 7.414
- Hubungan alternatif: 2.928
- Pasangan negatif: 10.342
- Total pasangan: 20.684
- Jenis graf: directed graph
- Task: Multi-relational Link Prediction
- Learning setting: transductive

## Fitur Simpul

| File | Ukuran | Tipe Data |
|---|---|---|
| text_x.npy | (14480, 384) | float32 |
| subject_id.npy | (14480,) | int64 |
| credit_x.npy | (14480, 1) | float32 |

Subject embedding berdimensi 16 dipelajari saat training.
Total dimensi fitur awal model adalah 401.

Urutan baris seluruh fitur mengikuti node_id
pada node_map.csv.

## Dataset Training dan Evaluasi

| File | Jumlah Pasangan |
|---|---:|
| train_pairs.csv | 14478 |
| val_pairs.csv | 3102 |
| test_pairs.csv | 3104 |

Label klasifikasi:

- 0: hubungan prasyarat tidak tercatat
- 1: hubungan prasyarat wajib
- 2: hubungan prasyarat alternatif

## Aturan Graph Context

Training menggunakan rotating 5-fold masking.

Pada epoch k:

- Target: fold_id == k % 5.
- Context: fold_id != k % 5 dan y > 0.

Validation dan testing menggunakan seluruh hubungan
positif training sebagai graph context tetap.

Edge type pada graph context adalah y - 1.

Seluruh model menggunakan fitur, split, dan jadwal
target supervisi yang sama.

MLP tidak menggunakan graph context.
GraphSAGE menggunakan graph context.
Relation-aware GraphSAGE menggunakan graph context
beserta edge type.

## Ketentuan Pencegahan Data Leakage

- Jangan menggunakan seluruh edges_mapped.csv
  sebagai graph context training.
- Jangan memasukkan pasangan negatif ke adjacency.
- Jangan memasukkan edge validation dan testing
  ke graph context.
- Jangan menambahkan reverse edge.
- Jangan mengubah pembagian dataset utama
  berdasarkan hasil testing.
- Pertahankan transformasi fitur node sendiri.
- Agregasi tetangga kosong menghasilkan vektor nol.

## Keterbatasan

- Label 0 menunjukkan hubungan tidak tercatat,
  bukan kepastian bahwa prasyarat tidak layak.
- Random negative sampling dapat menghasilkan
  pasangan yang relatif mudah dibedakan.
- Cleaning teks tidak menjamin seluruh informasi
  prasyarat tersirat telah dihilangkan.
- Chunking memproses setiap bagian teks secara terpisah
  sehingga konteks antarchunk dapat terbatas.
- Kesetaraan satuan kredit antaruniversitas belum
  diverifikasi secara menyeluruh.
- Hasil prediksi memerlukan validasi akademik.

## Sumber Dataset

https://doi.org/10.17632/fs2hvkps7z.1

Konfigurasi pengolahan dan checksum tersedia
pada data_config.json.
