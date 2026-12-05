# Tugas Individu Peramalan Time Series — Sains Manajemen

**Nama - NIM:** Alifa Batrisyia Nariswari - 24/535256/PA/22707

## Dataset
Industrial Production: Electric and Gas Utilities (`IPG2211A2N`), indeks bulanan 2017=100, tidak disesuaikan musiman.
Sumber: Federal Reserve Bank of St. Louis (FRED), https://fred.stlouisfed.org/series/IPG2211A2N
Periode analisis: Jan 2005 – Des 2024 (240 observasi). Latih 192, uji 48 (20% terakhir).

## Isi repositori
| Berkas | Keterangan |
|---|---|
| `Laporan_NIM_Nama.pdf` | Laporan |
| `Tugas_Time_Series.ipynb` | Notebook lengkap (eksplorasi s.d. evaluasi) |
| `data/IPG2211A2N.csv` | Data mentah yang dipakai (unduhan FRED, disimpan agar angka tidak berubah karena revisi) |
| `figures/`, `results/` | Grafik dan tabel yang dihasilkan notebook |

## Cara menjalankan
1. Buka notebook di Google Colab, pilih runtime **CPU**.
2. Unggah folder `data/` (atau biarkan notebook mengunduh dari FRED pada run pertama).
3. *Runtime → Run all*. Seed tetap (0, 1, 2 untuk MLP/LSTM) sehingga angka sama dengan laporan.

Paket: numpy, pandas, scipy, matplotlib, statsmodels, scikit-learn, tensorflow (versi tercetak di sel setup).
