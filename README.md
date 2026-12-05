# Tugas Individu Peramalan Time Series — Sains Manajemen

**Nama - NIM:** Alifa Batrisyia Nariswari - 24/535256/PA/22707

## Dataset
Industrial Production: Electric and Gas Utilities (`IPG2211A2N`), indeks bulanan 2022=100, tidak disesuaikan musiman.
Sumber: Federal Reserve Bank of St. Louis (FRED), https://fred.stlouisfed.org/series/IPG2211A2N
Periode analisis: Jan 2005 – Des 2024 (240 observasi). Latih 192, uji 48 (20% terakhir).

## Isi repositori
| Berkas | Keterangan |
|---|---|
| `Laporan_24 535256 PA 22707_Alifa Batrisyia Nariswari.pdf` | Laporan |
| `Kode_24 535256 PA 22707_Alifa Batrisyia Nariswari_Time Series.ipynb` | Notebook lengkap (eksplorasi s.d. evaluasi) |
| `data/IPG2211A2N.csv` | Data mentah yang dipakai (unduhan FRED, disimpan agar angka tidak berubah karena revisi) |
| `figures/`, `results/` | Grafik dan tabel yang dihasilkan notebook |

## Cara menjalankan
1. Clone atau unduh repositori ini, lalu buka notebook dari folder utama repositori sehingga `data/IPG2211A2N.csv` terbaca. Di Google Colab, pilih runtime **CPU** dan unggah folder `data/` ke direktori kerja.
2. *Run all*. Notebook memakai CSV di `data/` dan seed tetap (0, 1, 2 untuk MLP/LSTM), sehingga angka sama dengan laporan.
3. Jika `data/IPG2211A2N.csv` tidak ditemukan, notebook mengunduh ulang dari FRED; angka dapat berbeda bila FRED telah merevisi data.

Paket: numpy, pandas, scipy, matplotlib, statsmodels, scikit-learn, tensorflow (versi tercetak di sel setup).
