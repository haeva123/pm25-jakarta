# Catatan lanjutan

## Yang berhasil
- Pembersihan data (13 penulisan stasiun menjadi 5, satu tanggal mustahil dibuang).
- Semua model neural lebih rendah MAE-nya daripada "besok = hari ini" (selisih belum signifikan).

## Yang gagal
- Menambah atau mengganti layer tidak memberi perbaikan yang terukur.
- Model usulan kalah dari MLP satu hidden layer dan setara ridge.
- Lonjakan dan penurunan mendadak tidak tertangkap; nilai >100 diprediksi terlalu rendah.

## Keterbatasan
- Hanya 23 bulan, tanpa data cuaca; satu pembagian waktu; tanpa pencarian hiperparameter.
- Target berupa indeks, bukan konsentrasi; input kosong diisi forward fill.

## 3 ide skripsi
1. Tambahkan data cuaca BMKG (hujan, angin) dan uji khusus pada hari penurunan/lonjakan tajam.
2. Model spasio-temporal yang memakai riwayat kelima stasiun sekaligus, dibandingkan dengan model per stasiun.
3. Peringatan dini hari "Tidak Sehat" (>100) dengan data multi-tahun dan quantile loss, dievaluasi dengan precision dan recall.
