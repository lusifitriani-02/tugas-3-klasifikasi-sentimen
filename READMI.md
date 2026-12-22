# Klasifikasi Sentimen Ulasan E-Commerce Bahasa Indonesia

## Deskripsi Proyek
Proyek ini bertujuan untuk melakukan analisis sentimen terhadap ulasan produk e-commerce berbahasa Indonesia. Analisis sentimen dilakukan untuk mengetahui apakah sebuah ulasan termasuk ke dalam kategori positif atau negatif.

Proyek ini menggunakan metode Machine Learning dengan membandingkan tiga algoritma, yaitu **Naive Bayes, Logistic Regression, dan Support Vector Machine (SVM)**.

## Dataset
Dataset yang digunakan adalah dataset ulasan produk e-commerce berbahasa Indonesia yang diperoleh dari Hugging Face.

Sumber dataset:
https://huggingface.co/datasets/dipawidia/ecommerce-product-reviews-sentiment

Dataset memiliki:
- Jumlah data: 11.606 ulasan.
- Sentimen negatif: 5.803 data.
- Sentimen positif: 5.803 data.

## Tahapan Preprocessing Data
Sebelum data digunakan untuk pelatihan model, dilakukan beberapa tahapan preprocessing, yaitu:

1. **Case Folding**: Mengubah seluruh teks menjadi huruf kecil.
2. **Cleaning**: Menghapus URL, angka, dan karakter yang tidak diperlukan.
3. **Tokenizing**: Memisahkan kalimat menjadi kata-kata.
4. **Stopword Removal**: Menghapus kata-kata yang kurang memiliki makna penting.
5. **Stemming**: Mengubah kata menjadi bentuk kata dasar.

## Metode yang Digunakan

### 1. Pembagian Data
Dataset dibagi menjadi:
- 80% data training.
- 20% data testing.

### 2. Ekstraksi Fitur TF-IDF
TF-IDF digunakan untuk mengubah teks ulasan menjadi bentuk angka agar dapat diproses oleh algoritma Machine Learning.

### 3. Algoritma Klasifikasi
Tiga algoritma yang digunakan adalah:
- Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)

## Evaluasi Model
Evaluasi dilakukan untuk mengetahui kemampuan setiap model dalam mengklasifikasikan sentimen.

Metrik evaluasi yang digunakan:
- **Accuracy**: Mengukur tingkat ketepatan prediksi model.
- **Precision**: Mengukur ketepatan hasil prediksi pada suatu kelas.
- **Recall**: Mengukur kemampuan model menemukan data dari suatu kelas.
- **F1-Score**: Menggabungkan nilai Precision dan Recall.

Selain itu, digunakan Confusion Matrix untuk melihat perbandingan hasil prediksi dengan label sebenarnya.

## Hasil dan Perbandingan Model

Hasil pengujian ketiga algoritma akan ditampilkan dalam tabel berikut setelah proses pelatihan dan evaluasi selesai.

| Algoritma | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Naive Bayes | - | - | - | - |
| Logistic Regression | - | - | - | - |
| SVM | - | - | - | - |

**Model terbaik:** Diisi berdasarkan hasil evaluasi dengan nilai metrik yang diperoleh.

## Kesimpulan
Melalui proyek ini, dilakukan klasifikasi sentimen terhadap ulasan produk e-commerce berbahasa Indonesia menggunakan tiga algoritma Machine Learning. Penggunaan TF-IDF membantu mengubah data teks menjadi fitur numerik, sedangkan proses evaluasi digunakan untuk membandingkan kinerja setiap algoritma.

Model terbaik ditentukan berdasarkan hasil pengujian Accuracy, Precision, Recall, dan F1-Score.

## Tools dan Library
Tools dan library yang digunakan dalam proyek ini:
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Sastrawi
- Matplotlib
- Seaborn
- NLTK

## Cara Menjalankan Program
1. Download atau clone repository ini.
2. Buka file notebook menggunakan Jupyter Notebook atau Google Colab.
3. Pastikan library yang dibutuhkan sudah terinstal.
4. Jalankan setiap bagian kode secara berurutan.
5. Lihat hasil klasifikasi dan evaluasi model.

## Identitas Pembuat
- Nama: [Lusi Fitriani]
- NIM: [25146065]
- Program Studi: [Sistem Informasi]
- Mata Kuliah: Natural Language Processing (NLP)
