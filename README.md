# Prediksi Buku yang Diminati Pembaca Menggunakan Graph Neural Network dengan Pendekatan Link Prediction

Proyek UAS mata kuliah **Graf Sains Data**, S1 Sains Data, FMIPA Universitas Negeri Surabaya (Gasal 2026/2027).

## Deskripsi Singkat

Proyek ini memprediksi buku yang kemungkinan diminati seorang pembaca dengan memodelkan data rating Goodreads sebagai **graf heterogen bipartit**:

- **Simpul (node):** `User` (pembaca, biru) dan `Book` (buku, oranye)
- **Busur (edge):** `User —rates→ Book` beserta busur baliknya `rev_rates`
- **Target:** link prediction, yaitu pasangan User–Book berlabel **diminati** jika rating ≥ 4
- **Model:** **GraphSAGE** (heterogen, 2 lapisan), sehingga prediksi memanfaatkan informasi ketetanggaan
- **Skenario:** *Inductive learning*: pembaca pada data uji tidak muncul saat pelatihan

## Dataset

**goodbooks-10k** (Zygmunt Zając)
- Kaggle: https://www.kaggle.com/zygmunt/goodbooks-10k
- GitHub: https://github.com/zygmuntz/goodbooks-10k

File yang digunakan: `ratings.csv`, `books.csv`, `to_read.csv`, `book_tags.csv`, `tags.csv`.

> Data mentah **tidak** diunggah ke repositori ini karena ukurannya besar. Unduh dari tautan Kaggle di atas, lalu letakkan file-filenya di folder `data/raw/`.

## Struktur Repositori

```
├── notebooks/
│   ├── 01_data_eda.ipynb          # Akuisisi, pembersihan data, EDA         
│   ├── 02_graph_features.ipynb    # Fitur simpul, konstruksi graf, split   
│   ├── 03_model_training.ipynb    # Model GraphSAGE & pelatihan            
│   └── 04_evaluation.ipynb        # Evaluasi, baseline, visualisasi        
├── data/
│   ├── raw/                       # data asli dari Kaggle (tidak di-commit)
│   └── clean/                     # data hasil pembersihan (tidak di-commit)
├── models/                        # bobot model terlatih (tidak di-commit)
├── output/                        # gambar & visualisasi mentah setiap tahap
├── requirements.txt
└── README.md
```

## Cara Menjalankan

1. Clone repositori ini.
2. Install library: `pip install -r requirements.txt`
3. Unduh dataset dari Kaggle ke `data/raw/`.
4. Jalankan notebook **berurutan**: `01` → `02` → `03` → `04`.

## Metrik Evaluasi

- Klasifikasi link: ROC-AUC, PR-AUC (Average Precision), F1-score
- Kualitas rekomendasi: Precision@10, Recall@10, NDCG@10, Hit Rate@10
- Pembanding (baseline): rekomendasi berdasarkan popularitas dan MLP tanpa graf

## Anggota Tim

| Nama | NIM | Bagian |
|---|---|---|
| Bintang Prananda Putra | 23031554131 | Data & EDA |
| Tsalma Masytha Zahwa | 23031554103 | Graf & Fitur |
| Hafiz Ramadhan | 23031554049 | Model GraphSAGE |
| Hannia Hary Putri | 23031554077 | Evaluasi, Repo & Laporan |
