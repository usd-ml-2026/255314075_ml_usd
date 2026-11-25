# Praktikum 11 — Gaussian Naive Bayes dan Support Vector Machine (SVM)

## Deskripsi
Praktikum ini membahas penerapan dan perbandingan algoritma **Gaussian Naive Bayes (GaussianNB)** dan **Support Vector Machine (SVM)** menggunakan dataset Iris. Praktikum dilakukan menggunakan Python untuk memahami proses perhitungan manual, pelatihan model, pemilihan parameter, serta evaluasi hasil prediksi.

## Tujuan Praktikum
1. Memahami konsep dan perhitungan Gaussian Naive Bayes secara manual.
2. Menerapkan GaussianNB menggunakan Python.
3. Memahami proses pelatihan SVM menggunakan metode SGD.
4. Membandingkan performa GaussianNB, SVM, KNN, dan Logistic Regression.
5. Melakukan eksperimen parameter menggunakan data validation.
6. Mengevaluasi model menggunakan data test.

## Materi Praktikum

| Bagian | Materi |
|---|---|
| P11.1 | Persiapan dataset dan pembagian data |
| P11.2 | Perhitungan GaussianNB secara manual |
| P11.3 | Implementasi GaussianNB menggunakan Python |
| P11.4 | Perhitungan SVM manual menggunakan SGD |
| P11.5 | Exploratory Data Analysis (EDA) |
| P11.6 | Training dan perbandingan model |
| P11.7 | Eksperimen dan pemilihan parameter |
| P11.8 | Evaluasi akhir menggunakan data test |
| P11.9 | Analisis akhir dan kesimpulan |

## Algoritma yang Digunakan
- **Gaussian Naive Bayes:** Algoritma klasifikasi berdasarkan probabilitas dengan asumsi fitur saling independen.
- **Support Vector Machine:** Algoritma klasifikasi yang mencari batas pemisah terbaik antar kelas menggunakan margin.
- **Kernel SVM:** Menggunakan kernel Linear, RBF, dan Polynomial untuk membentuk batas keputusan yang berbeda.
- **KNN dan Logistic Regression:** Digunakan sebagai model pembanding.

## Hasil Evaluasi

Hasil pengujian menggunakan data test:

| Model | Macro-F1 | Accuracy |
|---|---:|---:|
| GaussianNB | 0.9333 | 0.9333 |
| SVM RBF | 0.9666 | 0.9667 |

Berdasarkan hasil tersebut, SVM RBF memperoleh nilai evaluasi lebih tinggi dibandingkan GaussianNB pada pembagian dataset yang digunakan.

## Kesimpulan
Praktikum ini memberikan pemahaman mengenai cara kerja GaussianNB dan SVM, mulai dari perhitungan manual hingga implementasi menggunakan Python. Hasil pengujian menunjukkan bahwa SVM RBF memiliki performa lebih baik pada dataset dan pembagian data yang digunakan. Namun, hasil ini belum dapat membuktikan bahwa SVM selalu lebih baik daripada GaussianNB karena pengujian hanya menggunakan satu dataset dan satu pembagian data.



---
**Catatan:** Pastikan semua sel kode berhasil dijalankan dan seluruh tabel serta grafik terlihat sebelum notebook dikumpulkan.
