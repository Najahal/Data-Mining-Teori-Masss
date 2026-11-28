# UAS Data Mining: Research Replication & Improvement

**Segmentasi Pelanggan pada _Mall Customer Dataset_ Menggunakan Algoritma K-Means dan Hierarchical Clustering**

Repositori ini berisi dataset, artikel penelitian utama, notebook eksperimen, dan dokumentasi proyek UAS mata kuliah Data Mining (S1 Informatika) dengan format _Research Replication & Improvement_.

## Anggota Kelompok

1. `Fauzana Izzati` — `250810701100091`
2. `Kyandaru Annisa Putri` — `250810701100059`
3. `Najahal Khaira` — `250810701100040`
4. `Shofy Suhaila Putri` — `250810701100005`

---

## 1. Informasi Paper Utama

- **Judul:** Perbandingan Algoritma K-Means dan Hierarchical Clustering untuk Segmentasi Pelanggan pada Mall Customer Dataset
- **Penulis:** Putri Nazwa Salsabila Sufi & Hafiyyan Putra Pratama (Universitas Pendidikan Indonesia)
- **Publikasi:** _JISAMAR (Journal of Information System, Applied, Management, Accounting and Research)_, Vol. 10 No. 4, November 2026, hlm. 1062–1071
- **Tautan DOI:** https://doi.org/10.52362/jisamar.v10i4.2448
- **Tautan Google Scholar:** https://publikasi.binainternusa.org/index.php/jisamar/article/view/2448
- **File PDF Lokal:** [`paper/Sufi_Pratama_2026_JISAMAR_Mall_Customer_Clustering.pdf`](./paper/Sufi_Pratama_2026_JISAMAR_Mall_Customer_Clustering.pdf)

### Ringkasan Paper Asli

Paper ini membandingkan kinerja dua algoritma _clustering_, **K-Means** dan **Agglomerative Hierarchical Clustering (Ward Linkage)** untuk mengelompokkan pengunjung pusat perbelanjaan agar manajemen dapat menyusun strategi pemasaran berbasis segmen.

- **Fitur Pembentuk Klaster:** `Annual Income (k\$)` dan `Spending Score (1-100)`. Atribut `Age` hanya digunakan untuk _profiling_ segmen setelah klaster terbentuk.
- **Preprocessing:** Pemeriksaan _missing values_ dan duplikat, _Label Encoding_ pada kolom `Gender`, serta normalisasi skala menggunakan `StandardScaler`.
- **Penentuan Jumlah Klaster Optimal ($K$):**
  - K-Means menggunakan **Elbow Method** ($K=2$ hingga $8$) → optimal di **$K=5$** (`n_init=10`, `random_state=42`).
  - Hierarchical Clustering menggunakan **Dendrogram (Ward Linkage)** dengan _threshold_ jarak 6 → optimal di **$K=5$**.
- **Hasil Evaluasi Paper Asli:**

| Metrik Evaluasi               |                           K-Means                           | Hierarchical Clustering (Ward) |
| :---------------------------- | :---------------------------------------------------------: | :----------------------------: |
| Jumlah Klaster Optimal ($K$)  |                              5                              |               5                |
| Inertia / WCSS                |                            65,57                            |               -                |
| **Silhouette Score**          |                         **0,5547**                          |           **0,5538**           |
| **Adjusted Rand Index (ARI)** | **0,9420** _(kesepakatan sangat tinggi antar kedua metode)_ |                                |

- **5 Segmen Pelanggan yang Teridentifikasi:**
  1. **Menengah Moderat** ($n = 81\text{–}85$)
  2. **Pendapatan Tinggi Aktif Berbelanja** ($n = 39$)
  3. **Muda Antusias Berpendapatan Rendah** ($n = 21\text{–}22$)
  4. **Kaya Konservatif** ($n = 32\text{–}35$)
  5. **Hemat Berpendapatan Rendah** ($n = 23$)

- **Keterbatasan & Celah Pengembangan di Paper Asli:**
  Penulis mencatat bahwa klasterisasi baru memakai 2 fitur utama dan menyarankan penelitian selanjutnya untuk menambahkan atribut `Age` serta menguji algoritma berbasis densitas seperti **DBSCAN**.

---

## 2. Informasi Dataset

- **Nama Dataset:** Mall Customer Segmentation Data (oleh Vijay Choudhary)
- **Tautan Sumber (Kaggle):** https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
- **File Dataset Lokal:** [`data/Mall_Customers.csv`](./data/Mall_Customers.csv)
- **Karakteristik Data:**
  - **Jumlah Data:** 200 baris, 5 kolom (`CustomerID`, `Gender`, `Age`, `Annual Income (k\$)`, `Spending Score (1-100)`).
  - **Kualitas Data:** Bersih (0 _missing values_, 0 data duplikat).
  - **Komposisi Gender:** 112 Female (56%) dan 88 Male (44%).
  - **Rentang Nilai:** `Age` (18–70 tahun), `Annual Income` (15–137 k$), `Spending Score` (1–99).

---

## 3. Rencana Eksperimen (Apa yang Akan Kita Kerjakan)

### A. Tahap 1 — Experiment Replication (Baseline)

Mereplikasi seluruh alur eksperimen dari paper utama menggunakan Python (Google Colab / Jupyter Notebook) untuk memverifikasi kesesuaian hasil:

1. **EDA:** Memeriksa statistik deskriptif, distribusi data (histogram & boxplot), serta _scatter plot_ awal `Annual Income` vs `Spending Score`.
2. **Preprocessing:** Menerapkan `LabelEncoder` pada `Gender` dan `StandardScaler` pada fitur numerik.
3. **Modeling & Evaluasi Baseline:**
   - Menjalankan **K-Means** (Elbow Method + $K=5$, `n_init=10`, `random_state=42`) dan mencatat Inertia serta Silhouette Score.
   - Menjalankan **Hierarchical Clustering (Ward Linkage)** (Dendrogram + $K=5$) dan mencatat Silhouette Score.
   - Menghitung **Adjusted Rand Index (ARI)** antar kedua model.
4. **Result Comparison:** Membandingkan seluruh nilai metrik, jumlah anggota klaster, dan profil segmen hasil replikasi dengan tabel pada paper asli.

### B. Tahap 2 — Experiment Improvement (Minimal 2 Eksperimen Tambahan)

Mengembangkan eksperimen di luar paper asli untuk menjawab keterbatasan penelitian dan menguji apakah kualitas/wawasan segmentasi dapat ditingkatkan:

1. **Improvement 1 — Perbandingan Algoritma Baru (DBSCAN & Gaussian Mixture Model):**
   - Menguji algoritma berbasis densitas (**DBSCAN** dengan tuning `eps` via _k-distance plot_) dan berbasis probabilitas (**GMM**) pada data yang sama untuk melihat performa pemisahan segmen serta deteksi _outlier_ berpendapatan tinggi.
2. **Improvement 2 — Penambahan Fitur Klasterisasi (`Age` & `Gender`) + Visualisasi 3D/PCA:**
   - Membandingkan klasterisasi 2 fitur (baseline) dengan skenario **3 fitur** (`Annual Income`, `Spending Score`, `Age`) dan **4 fitur** (+ `Gender`) untuk melihat pengaruh dimensi demografi terhadap ketajaman segmen dan nilai evaluasi.
3. **Improvement 3 _(Opsional)_ — Variasi Linkage, Scaler, & Metrik Evaluasi Tambahan:**
   - Membandingkan metode _linkage_ lain (`complete`, `average`, `single` vs `ward`), membandingkan `StandardScaler` vs `MinMaxScaler`, serta menambahkan metrik evaluasi **Davies-Bouldin Index (DBI)** dan **Calinski-Harabasz Index (CHI)**.

---

## 4. Progres & Luaran UAS

- [x] Pemilihan artikel penelitian utama (PDF)
- [x] Pengunduhan & verifikasi dataset (`Mall_Customers.csv`)
- [ ] Notebook eksperimen Replikasi & Improvement (`.ipynb`)
- [ ] Laporan akhir dalam format _mini research paper_
- [ ] Slide presentasi & persiapan pertanggungjawaban individu

---

## 5. Struktur file

```
├── README.md
├── data/
│   └── Mall_Customers.csv
├── paper/
│   └── Sufi_Pratama_2026_JISAMAR_Mall_Customer_Clustering.pdf
├── notebooks/
│   └── UAS_DataMining_Replication_Improvement.ipynb   # (menyusul)
└── reports/
    ├── Laporan_Akhir_Mini_Paper.pdf                   # (menyusul)
    └── Slide_Presentasi.pdf                           # (menyusul)

```
