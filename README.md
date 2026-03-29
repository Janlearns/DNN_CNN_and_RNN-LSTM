# DNN, CNN, and RNN-LSTM Experiments

Repositori ini berisi eksperimen pemodelan deep learning menggunakan beberapa arsitektur utama:

- DNN untuk klasifikasi teks sentimen.
- CNN untuk klasifikasi citra.
- RNN/LSTM untuk pemodelan data sekuens.
- dataset DNN : https://github.com/IndoNLP/indonlu/tree/master/dataset/smsa_doc-sentiment-prosa
- dataset CNN : https://www.kaggle.com/datasets/phucthaiv02/butterfly-image-classification/data
- dataset RNN : https://github.com/ranaroussi/yfinance

## Ringkasan Proyek

Proyek ini menunjukkan perbandingan pendekatan model berbasis jaringan saraf untuk tipe data yang berbeda:

- Data teks (TSV) diproses menjadi fitur numerik menggunakan TF-IDF, lalu dilatih dengan DNN.
- Data citra (CSV daftar file + label) digunakan pada eksperimen CNN.
- Data sekuens diuji dengan layer RNN/LSTM untuk melihat performa prediksi deret waktu.

Model hasil training disimpan dalam format Keras:

- `model_keras.keras`

Contoh hasil prediksi tersedia di:

- `hasil_prediksi(labeling_test).csv`

## Struktur Data dan Berkas

Beberapa berkas penting yang digunakan:

- `train_preprocess.tsv`, `valid_preprocess.tsv`, `test_preprocess.tsv`: data teks terproses.
- `Training_set.csv`, `Testing_set.csv`: metadata data citra untuk pelatihan/pengujian.
- `test_preprocess_masked_label.tsv`: data uji tambahan.
- `model_keras.keras`: model tersimpan.
- `RayzanFazriRamdany_DSML40_Day40.ipynb`: notebook utama eksperimen.

## Prasyarat

Pastikan perangkat Anda memiliki:

- Python 3.9 atau lebih baru.
- `pip` (package manager Python).
- Jupyter Notebook atau VS Code dengan ekstensi Jupyter.

## Cara Install

1. Clone repositori:

```bash
git clone <url-repositori-anda>
cd DNN_CNN_and_RNN-LSTM
```

2. (Opsional, direkomendasikan) Buat virtual environment:

```bash
python -m venv .venv
```

3. Aktifkan virtual environment:

Untuk Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

Untuk Linux/macOS:

```bash
source .venv/bin/activate
```

4. Install dependensi utama:

```bash
pip install numpy pandas matplotlib tensorflow scikit-learn seaborn yfinance jupyter
```

Jika Anda menggunakan VS Code, pastikan kernel notebook mengarah ke environment yang sama dengan paket di atas.

## Cara Menggunakan

### 1. Jalankan Notebook Utama

1. Buka `NN.ipynb`.
2. Jalankan sel secara berurutan dari awal sampai akhir.
3. Pastikan semua file data berada di root folder project agar path relatif pada notebook tidak gagal.

### 2. Alur Umum Eksperimen

1. Memuat data teks dari file TSV (`train_preprocess.tsv`, `valid_preprocess.tsv`, `test_preprocess.tsv`).
2. Melakukan vektorisasi teks dengan TF-IDF.
3. Melatih dan evaluasi model DNN untuk klasifikasi sentimen.
4. Menjalankan eksperimen CNN pada data citra.
5. Menjalankan eksperimen RNN/LSTM untuk data sekuens.

### 3. Menyimpan dan Menggunakan Model

- Model Keras dapat disimpan/dimuat dalam format `.keras`.
- Gunakan `model_keras.keras` untuk inferensi lanjutan sesuai sel prediksi pada notebook.
- Hasil prediksi dapat diekspor ke CSV, contoh: `hasil_prediksi(labeling_test).csv`.

## Catatan Penting

- Untuk hasil yang konsisten, gunakan versi pustaka yang sama antar mesin.
- Jika terjadi error memori saat training CNN, kurangi `batch_size` atau resolusi input.
- Jalankan ulang kernel notebook setelah instalasi paket baru.

## Lisensi

Tambahkan lisensi sesuai kebutuhan proyek (misalnya MIT, Apache-2.0, atau lisensi internal organisasi).