# PERBANDINGAN ALGORITMA LINEAR REGRESSION DAN RANDOM FOREST REGRESSION DALAM MEMPREDIKSI KONSUMSI ENERGI LISTRIK

Studi komparasi algoritma *Machine Learning* untuk memprediksi konsumsi energi listrik (**Zone 1**) di Kota Tetouan, Maroko, dengan membandingkan performa **Linear Regression** dan **Random Forest Regression** pada dua skenario pembagian data (**80:20** dan **70:30**).

## Struktur Repositori

- `code.ipynb` — Notebook eksplorasi data (EDA), rekayasa fitur waktu (*feature engineering*), visualisasi matriks korelasi, pemodelan pada skenario 80:20 dan 70:30, serta analisis *feature importance*.
- `Tetuan City power consumption.csv` — Dataset historis konsumsi daya listrik dan kondisi cuaca Kota Tetouan tahun 2017 dari UCI Machine Learning Repository (52.416 sampel, interval 10 menit).
- `paper.pdf` — Artikel penelitian lengkap mengenai metodologi, eksperimen lintas skenario, dan analisis hasil.

## Fitur yang Digunakan

- **Variabel Target (Dependen):** `Zone 1 Power Consumption`
- **Fitur Meteorologis:** `Temperature`, `Humidity`, `Wind Speed`, `general diffuse flows`, `diffuse flows`
- **Fitur Waktu (Ekstraksi dari `DateTime`):** `Hour`, `Day`, `Month`, `DayOfWeek`

## Ringkasan Hasil Evaluasi

| Skenario | Model | MAE | RMSE | $R^2$ |
| :--- | :--- | :---: | :---: | :---: |
| **80:20** | Linear Regression | 3,345.10 | 4,213.35 | 0.6484 |
| **80:20** | **Random Forest Regression** | **610.66** | **920.46** | **0.9832** |
| **70:30** | Linear Regression | 3,372.02 | 4,245.72 | 0.6471 |
| **70:30** | **Random Forest Regression** | **640.22** | **962.29** | **0.9818** |

- **Random Forest Regression** mengungguli Linear Regression di seluruh metrik pada kedua skenario pembagian data dan tetap konsisten meskipun proporsi data latih dikurangi.
- Berdasarkan analisis *feature importance*, fitur **`Hour`** menjadi prediktor paling dominan dalam memengaruhi fluktuasi konsumsi daya listrik, diikuti oleh **`Temperature`** dan **`Month`**.

## Tech Stack

- **Bahasa:** Python
- **Library:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- **Lingkungan:** Google Colab

## Cara Menjalankan

1. Buka `code.ipynb` menggunakan Google Colab atau Jupyter Notebook.
2. Sesuaikan *path* pembacaan file dataset (`Tetuan City power consumption.csv`) jika dijalankan di lingkungan lokal atau direktori Google Drive yang berbeda.
3. Jalankan sel kode secara berurutan untuk melihat visualisasi pola konsumsi, hasil evaluasi model pada skenario 80:20 dan 70:30, serta grafik *feature importance*.