Praktikum Pembelajaran Mesin – P12

Klasifikasi Kanker Payudara Menggunakan Machine Learning

Deskripsi

Proyek ini merupakan tugas Praktikum Pembelajaran Mesin P12 yang bertujuan untuk melakukan klasifikasi kanker payudara menggunakan dataset Wisconsin Diagnostic Breast Cancer. Beberapa algoritma Machine Learning digunakan untuk membandingkan performa model dalam membedakan tumor ganas (malignant) dan tumor jinak (benign).

Dataset

Dataset yang digunakan berasal dari Wisconsin Diagnostic Breast Cancer dengan rincian:

Jumlah data: 569 sampel

Jumlah fitur: 30 fitur numerik

Kelas 0: Malignant (212 data)

Kelas 1: Benign (357 data)

Metode

Beberapa algoritma yang digunakan dalam praktikum ini:

Decision Tree

Random Forest

K-Nearest Neighbors (KNN)

Logistic Regression

Support Vector Machine (SVM)

Pengujian dilakukan dengan membandingkan performa model, melakukan eksperimen fitur dan scaling, serta menganalisis feature importance.

Hasil

Model terbaik yang dipilih adalah Support Vector Machine (RBF) dengan hasil:

Validation Macro-F1: 0.9719

Validation Malignant Recall: 0.9535

Test Macro-F1: 0.9906

Test Malignant Recall: 1.0000

Hasil tersebut menunjukkan bahwa model memiliki performa yang baik pada pembagian data yang digunakan dalam praktikum.

Kesimpulan

Melalui praktikum ini, dilakukan proses pengolahan data, eksplorasi data, pelatihan beberapa model klasifikasi, evaluasi, dan pemilihan model terbaik. Berdasarkan hasil pengujian, SVM dengan kernel RBF memperoleh performa terbaik pada data validasi dan pengujian.
