
# SISTEM PENGENDALIAN PERSEDIAAN SEPEDA MENGGUNAKAN Q-LEARNING

## Deskripsi Proyek
Proyek ini merupakan implementasi Reinforcement Learning menggunakan algoritma Q-Learning untuk menentukan keputusan penambahan stok sepeda berdasarkan kondisi persediaan dan perkiraan permintaan.

Sistem bertujuan untuk meminimalkan biaya operasional, mengurangi kekurangan stok (shortage), serta meningkatkan tingkat pemenuhan permintaan pelanggan (service ratio).

Eksperimen menggunakan dataset Bike Sharing dan simulator persediaan dengan sejumlah asumsi kapasitas, stok, permintaan, dan biaya.

## Tujuan
1. Menerapkan algoritma Q-Learning untuk pengambilan keputusan persediaan.
2. Menentukan jumlah penambahan stok berdasarkan kondisi sistem.
3. Meminimalkan biaya pemesanan, penyimpanan, dan kekurangan stok.
4. Mengevaluasi performa menggunakan data training, validation, dan test.
5. Membandingkan Q-Learning dengan beberapa algoritma pembanding.

## Metode yang Digunakan
- Q-Learning
- SARSA
- Expected SARSA
- Random Forest Forecast
- Hourly Rule
- Fixed Order
- Random Policy

## Komponen Sistem

### 1. State (Keadaan)
Menggunakan informasi:
- Jam pengamatan.
- Kondisi stok.
- Lag permintaan.
- Jenis hari.

### 2. Action (Tindakan)
Agen memilih jumlah tambahan stok:
- 0 unit.
- 300 unit.
- 600 unit.

### 3. Reward (Imbalan)
Reward dihitung berdasarkan biaya operasional. Semakin kecil biaya, semakin baik keputusan agen.

### 4. Simulator
Simulator menggunakan:
- Kapasitas maksimum: 1.000 unit.
- Stok awal: 500 unit.
- Action tambahan: 0, 300, dan 600 unit.
- Komponen biaya pemesanan, penyimpanan, dan kekurangan stok.

## Hasil Eksperimen

### Konfigurasi Terpilih
| Komponen | Hasil |
|---|---|
| Konfigurasi | QL_EPS0 |
| Seed final | 2026 |
| Mean biaya CV | 798,29 |
| Service ratio CV | 98,45% |
| Development days | 539 hari |

### Hasil Final Test
| Metrik | Hasil |
|---|---:|
| Cost per day | 904,9831 |
| Return per day | -9,0498 |
| Service ratio | 98,10% |
| Unmet per day | 111,4741 |
| Unseen state rate | 0,0014 |
| Unvisited action rate | 0,0025 |
| Hari pengujian | 116 |
| Total transisi | 2.784 |

## Pembagian Data dan Evaluasi
Evaluasi dilakukan menggunakan:
- 5 fold berdasarkan urutan waktu (temporal cross-validation).
- 3 seed untuk setiap konfigurasi.
- Data development sebanyak 539 hari.
- Data test dimulai pada 1 September 2012.
- Evaluasi validation tanpa memperbarui nilai Q.

## Teknologi yang Digunakan
- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Cara Menjalankan Program
1. Buka Google Colab.
2. Buka notebook proyek dari repository GitHub.
3. Pastikan dataset yang dibutuhkan tersedia.
4. Jalankan setiap cell notebook secara berurutan.
5. Amati hasil training, validation, grafik, dan evaluasi final test.

## Keterbatasan
1. Variabel `cnt` hanya digunakan sebagai proxy demand, bukan seluruh permintaan pelanggan sebenarnya.
2. Simulator menggunakan asumsi kapasitas, stok, dan biaya.
3. Stok direset setiap hari sehingga tidak memperhitungkan persediaan yang terbawa ke hari berikutnya.
4. Hasil simulasi belum membuktikan penghematan biaya pada stasiun sepeda nyata.

## Pengembangan Selanjutnya
- Menggunakan data permintaan nyata.
- Menambahkan informasi ketersediaan stok aktual.
- Memperbaiki representasi state.
- Mempertimbangkan stok yang terbawa ke hari berikutnya.
- Mengembangkan simulator dengan mekanisme retur.
- Melakukan evaluasi menggunakan periode test baru.

## Kesimpulan
Proyek ini menerapkan Q-Learning untuk membantu pengambilan keputusan penambahan persediaan sepeda.

Berdasarkan hasil eksperimen, konfigurasi QL_EPS0 memperoleh mean biaya CV sebesar 798,29 per hari dan biaya final test sebesar 904,9831 per hari dengan service ratio 98,10%.

Hasil tersebut menunjukkan potensi penggunaan Reinforcement Learning dalam pengendalian persediaan, meskipun masih diperlukan pengujian menggunakan data dan kondisi operasional nyata.

---

**Catatan:** Proyek ini dibuat untuk keperluan pembelajaran dan eksperimen akademik.
