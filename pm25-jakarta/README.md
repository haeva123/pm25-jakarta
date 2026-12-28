# Peramalan PM2.5 Harian DKI Jakarta (Conv1D-LSTM, studi ablasi layer)

UAS Deep Learning. Haeva Salsabila (231730024), Informatika, UIN Sultan Maulana Hasanuddin Banten.

## Menjalankan ulang
1. Buka [Google Colab](https://colab.research.google.com), pilih File > Upload notebook > `UAS_DL_PM25_Colab.ipynb`.
2. Runtime > Run all.
3. Saat diminta, unggah `data/raw/ispu_dki_jakarta.csv`.

Seed utama 42 (ulangan 0-3). Versi library saat hasil dibuat ada di `requirements.txt`; versi Colab bisa berbeda
sehingga angka desimal akhir dapat sedikit bergeser. Sel terakhir mengevaluasi bobot yang tersimpan.

## Hasil (data uji 18 Agu - 30 Nov 2025, seed 42, satuan poin indeks)
| Model | MAE | RMSE |
|---|---|---|
| B0 Persistence | 12.21 | 15.90 |
| B1 Ridge | 11.26 | 14.42 |
| B2 MLP 1 hidden layer | 11.03 | 14.16 |
| **P Conv1D-LSTM-Dense (usulan)** | 11.24 | 14.34 |
| V1 tanpa Conv1D | 11.34 | 14.50 |
| V2 tanpa LSTM | 11.23 | 14.45 |
| V3 tanpa Dense | 11.20 | 14.49 |
| V4 GRU | 11.36 | 14.51 |
| V5 LSTM sebelum Conv1D | 11.29 | 14.50 |
| V6 dua Conv1D | 11.46 | 14.62 |

Model usulan **tidak** lebih baik daripada ridge atau MLP, dan tidak ada layer yang pengaruhnya terbukti.

## Data
Data ISPU Provinsi DKI Jakarta, 1 Januari 2024 - 30 November 2025:
https://data.go.id/dataset/dataset/data-indeks-standar-pencemar-udara-ispu-di-provinsi-dki-jakarta
Hak atas data tetap pada penerbitnya; lisensi MIT di repo ini hanya berlaku untuk kode.

## Struktur
`UAS_DL_PM25_Colab.ipynb` seluruh kode, `data/` data mentah dan bersih, `results/` metrik, `models/` bobot (seed 42),
`figures/` gambar, `paper/` draft artikel. Catatan lanjutan: [NOTES.md](NOTES.md).

## Alat AI
Claude (Anthropic) dipakai secara luas: menulis kode, menjalankan eksperimen, analisis, mencari referensi, dan menyusun draft artikel.
