# GWE Modul 3 — Exploratory Data Analysis (EDA)

Repositori penugasan **Study Group GWE (Grow With EDM) — Modul 3: Exploratory Data Analysis (EDA)** menggunakan **Python** dan **Jupyter Notebook** pada dataset penjualan e-commerce **`ecommerce_sales_data.csv`**. Notebook `Penugasan_GWE3_Peserta.ipynb` memandu seluruh alur eksplorasi data dalam **6 bab (14 soal terstruktur)**, mulai dari pengenalan dataset dengan Pandas, pembersihan data, visualisasi distribusi *univariate* dan *multivariate*, hingga perumusan *insight* serta hipotesis bisnis.

### Fitur Utama
- **Pengenalan data awal (Pandas):** pemuatan file CSV, pemeriksaan dimensi tabel, validasi tipe data tiap kolom, dan ringkasan statistik deskriptif.
- **Pembersihan data untuk EDA:** standardisasi nama kolom, pemeriksaan nilai kosong (*missing values*), serta deteksi baris duplikat.
- **Visualisasi distribusi *univariate*:** analisis sebaran data kategorikal, distribusi data numerik, dan deteksi pencilan (*outliers*).
- **Analisis *multivariate* & korelasi:** perbandingan *bivariate* kategori vs numerik, *scatter plot* numerik vs numerik, *pair plot*, serta matriks korelasi dan *heatmap*.
- **Perumusan *insight* & hipotesis bisnis:** dilengkapi bagian analisis tertulis di setiap output soal serta kesimpulan akhir pada Bab VI.

---

## Ringkasan Materi & Daftar Soal

| Bab | Topik | Cakupan Soal |
| :--- | :--- | :--- |
| **BAB I & II** | Introduction to Pandas & Initial Data Understanding | **Soal 1–4:** Import library & load dataset, dimensi data, validasi tipe data, statistik deskriptif |
| **BAB III** | Data Cleaning for EDA | **Soal 5–7:** Merapikan nama kolom, cek *missing values*, cek data ganda (*duplicates*) |
| **BAB IV** | Univariate Analysis (Visualizing Distributions) | **Soal 8–10:** Distribusi data kategori, distribusi data numerik, deteksi *outliers* |
| **BAB V** | Multivariate Analysis & Correlation | **Soal 11–14:** *Bivariate* kategori vs numerik, *scatter plot* numerik vs numerik, *pair plot*, korelasi & *heatmap* |
| **BAB VI** | Insights & Hypothesis Generation | Penyusunan kesimpulan utama dan hipotesis bisnis berdasarkan temuan EDA |

### Sekilas Dataset (`ecommerce_sales_data.csv`)
Dataset transaksi penjualan produk e-commerce berisi **7 kolom**:

`Order Date` · `Product Name` · `Category` · `Region` · `Quantity` · `Sales` · `Profit`

---

## Struktur Folder

```text
.
├── Penugasan_GWE3_Peserta.ipynb    # Notebook pengerjaan 14 soal EDA & analisis tertulis
├── ecommerce_sales_data.csv        # Dataset transaksi penjualan e-commerce (~175 KB)
└── README.md
```

---

## Cara Menjalankan di Lokal

Pastikan **Python 3** serta **Jupyter Notebook / JupyterLab** (atau ekstensi Jupyter di VS Code / Google Colab) sudah tersedia.

1. **Clone repositori & masuk ke direktori proyek:**
   ```bash
   git clone https://github.com/alvinhibatullah/GWE-MODUL-3.git
   cd GWE-MODUL-3
   ```
2. **Pasang pustaka yang digunakan:**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. **Buka & jalankan notebook:**
   ```bash
   jupyter notebook Penugasan_GWE3_Peserta.ipynb
   ```
   Pastikan `ecommerce_sales_data.csv` berada di folder yang sama dengan file notebook agar `pd.read_csv('ecommerce_sales_data.csv')` langsung terbaca.
4. **Alternatif Google Colab:** unggah `Penugasan_GWE3_Peserta.ipynb` ke Google Colab beserta `ecommerce_sales_data.csv` ke direktori kerja Colab, lalu jalankan sel secara berurutan.
