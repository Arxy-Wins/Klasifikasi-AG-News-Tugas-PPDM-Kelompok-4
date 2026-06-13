# README: Klasifikasi Teks Berita (AG News) Menggunakan Decision Tree

Proyek ini bertujuan untuk membangun model klasifikasi teks otomatis untuk mengkategorikan artikel berita ke dalam beberapa kelas (World, Sports, Business, Sci/Tech) menggunakan algoritma **Decision Tree**.

## Alur Proyek

### 1. Preprocessing Data
- **Case Folding**: Mengubah seluruh teks menjadi huruf kecil.
- **Tokenization**: Memecah kalimat menjadi potongan kata.
- **Filtering (Stopwords)**: Menghapus kata-kata umum yang tidak memiliki makna signifikan (misal: 'the', 'is', 'in').
- **Pembersihan Label**: Menghapus kelas tertentu (Class Index 3) untuk menyederhanakan klasifikasi sesuai kebutuhan analisis.

### 2. Feature Engineering
- **TF-IDF Vectorization**: Mengonversi teks menjadi representasi numerik berdasarkan bobot kepentingan kata.
- **Feature Selection**: Menggunakan **Information Gain (Mutual Information)** untuk memilih 10% fitur (kata) paling berpengaruh, mengurangi dimensi dari ~53k menjadi ~5.3k fitur.

### 3. Pengembangan Model
- **Algoritma**: Decision Tree Classifier.
- **Parameter Awal**: Menggunakan kriteria 'entropy' dan `ccp_alpha` untuk pengendalian pruning.
- **Optimasi**: Dilakukan pencarian parameter terbaik melalui `GridSearchCV` dan analisis `Validation Curve` untuk menentukan `max_depth` yang optimal.

### 4. Evaluasi & Deteksi Overfitting
- **Cross-Validation**: Dilakukan 5-Fold CV untuk memastikan stabilitas model.
- **Learning Curve**: Visualisasi untuk melihat hubungan antara jumlah data dan akurasi.
- **Hasil Akhir**: 
  - Model optimal dengan `max_depth=40` berhasil mengurangi gap overfitting secara signifikan.
  - Akurasi pada data uji Kaggle mencapai sekitar **85%**.

### 5. Deployment / Penyimpanan
Model dan komponen pendukung disimpan dalam format file `.pkl` menggunakan library `joblib` agar dapat digunakan kembali tanpa melatih ulang:
- `vectorizer.pkl` (TF-IDF)
- `selector.pkl` (Feature Selection)
- `model.pkl` (Model Decision Tree)

## Cara Penggunaan
1. Pastikan dataset AG News tersedia di direktori yang sesuai.
2. Jalankan sel preprocessing untuk membersihkan teks.
3. Gunakan file `.pkl` yang tersimpan untuk melakukan prediksi pada data baru.
