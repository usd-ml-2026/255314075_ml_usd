# Praktikum Pembelajaran Mesin – P13

## Artificial Neural Network (ANN) untuk Klasifikasi dan Regresi

### Deskripsi
Proyek ini merupakan tugas Praktikum Pembelajaran Mesin P13 (Pertemuan 13: Artificial Neural Network) yang bertujuan menelusuri alur kerja jaringan saraf tiruan dari *neuron*, aktivasi, *forward pass*, *loss*, *backpropagation*, pembaruan parameter (*update*), *batch/epoch/validation*, hingga membandingkan *pipeline* klasifikasi dan regresi pada data nyata dengan validasi silang lima-fold (*5-fold CV*), *ablation*, *refit*, evaluasi *test*, dan analisis kesalahan.

### Dataset
Dataset yang digunakan dalam eksperimen ini meliputi:

- **Wine (Klasifikasi):**
  - Jumlah data: 178 sampel (142 data *dev* / 36 data *test*)
  - Jumlah fitur: 13 fitur numerik
  - Target: klasifikasi 3 kelas

- **Diabetes (Regresi):**
  - Jumlah data: 442 sampel
  - Jumlah fitur: 10 fitur
  - Target: nilai kontinu progresi penyakit

### Metode dan Eksperimen
Beberapa tahapan dan pendekatan yang dilakukan dalam praktikum ini meliputi:

- Eksplorasi data awal (EDA) untuk menuntun pemilihan kandidat dan *preprocessing*
- Implementasi ANN manual serta perbandingan dengan ANN berbasis *library*
- Evaluasi *pipeline* menggunakan *5-fold cross-validation* dengan pencegahan kebocoran data (*scaler*, *imputer*, dan *target transformer* di-*fit* sesuai protokol)
- Eksperimen *ablation* beserta selisih performa per-*fold*
- Penguncian konfigurasi sebelum evaluasi *test* (`BUKA_TEST_KLASIFIKASI` dan `BUKA_TEST_REGRESI`), *refit*, serta analisis kurva, *error* per kelas/kelompok, dan *feature importance*
