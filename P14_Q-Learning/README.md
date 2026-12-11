# Praktikum Pembelajaran Mesin – P14

## Q-Learning untuk Kebijakan Persediaan

### Deskripsi
Proyek ini merupakan tugas Praktikum Pembelajaran Mesin P14 (Pertemuan 14: Q-Learning) yang bertujuan menelusuri tiga episode manual, lalu membangun satu *pipeline* kebijakan persediaan berbasis jejak permintaan nyata (`hour.csv`). Evaluasi berfokus pada **biaya per hari** (semakin kecil semakin baik) dan **layanan**, bukan akurasi klasifikasi, serta dilengkapi analisis *ablation*, pemilihan dari lima *fold* waktu, *refit*, dan pengujian *test* akhir[cite: 10].

### Dataset
Dataset yang digunakan dalam eksperimen ini meliputi:

- **Jejak Permintaan Nyata (`hour.csv`):**
  - Disimpan pada folder `data` di samping *notebook* (atau diatur melalui `DATA_PATH`)
  - Digunakan untuk membangun dan mengevaluasi *pipeline* kebijakan persediaan berbasis waktu[cite: 10]

### Metode dan Eksperimen
Beberapa tahapan dan pendekatan yang dilakukan dalam praktikum ini meliputi:

- Penelusuran tiga episode manual (*state & action*, *reward*, *Q-table update*, dan *learning policy*)[cite: 10]
- Perbandingan **Q-learning**, **SARSA**, **Expected SARSA**, peramal **Random Forest**, serta aturan sederhana[cite: 10]
- Evaluasi lengkap mencakup **13 konfigurasi × 5 fold × 3 seed** dengan analisis *ablation*[cite: 10]
- Pemilihan kandidat berdasarkan *5 fold* waktu sebelum mengubah gerbang `BUKA_TEST` menjadi `True`, diikuti *refit* dan uji *test* terakhir[cite: 10]
