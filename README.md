# Klasifikasi Buah: Oranges vs Grapefruit

* Muhammad Ridwan Nur Ihsan
* 1237050090
* IF'23 - C
* Pembelajaran Mesin

## Tahapan Pembuatan Model

**1. Pengumpulan Data (Data Loading)**
* Dataset diunduh dari Kaggle atau sumber lainnyua
* Kemudian dimuat ke dalam program menggunakan *library* Pandas.

**2. Pra-pemrosesan Data (Data Preprocessing)**
* Menggunakan `LabelEncoder` dari scikit-learn untuk mengubah data target yang bersifat kategorikal teks pada kolom `name` ('orange', 'grapefruit') menjadi nilai numerik biner (0 dan 1). Hal ini wajib dilakukan agar algoritma dapat memproses label tersebut.
* Memisahkan data menjadi dua bagian: `X` sebagai fitur independen (diameter, berat, dan komposisi warna RGB) dan `y` sebagai variabel target (nama buah).

**3. Pemisahan Data (Train-Test Split)**
* Keseluruhan dataset dibagi menjadi dua kelompok: **Data Latih (Training Data)** sebesar 80% dan **Data Uji (Testing Data)** sebesar 20%. Pemisahan ini menggunakan *random state* agar hasil pembagian konsisten dan dapat direproduksi.

**4. Penyesuaian Skala Fitur (Feature Scaling)**
* Melakukan standarisasi menggunakan `StandardScaler`. Skala disesuaikan (di-fit) berdasarkan data latih, kemudian transformasi diterapkan pada data latih dan data uji. Langkah krusial ini memastikan setiap fitur memiliki skala yang seragam, sehingga algoritma berbasis jarak seperti SVM dapat beroperasi secara optimal tanpa didominasi oleh rentang nilai fitur tertentu (misal: berat buah).

**5. Inisialisasi dan Pelatihan Model (Model Training)**
Tahap ini melatih tiga algoritma klasifikasi yang berbeda menggunakan data latih yang sudah diskalakan:
* **Decision Tree:** Membangun aturan keputusan hierarkis berdasarkan nilai fitur.
* **Naive Bayes (Gaussian):** Pendekatan probabilistik yang mengasumsikan distribusi Gaussian pada fitur dan independensi antar fitur.
* **Support Vector Machine (SVM):** Mencari *hyperplane* optimal untuk memisahkan kedua kelas buah.

**6. Evaluasi Model (Model Evaluation)**
* Menguji ketiga model yang telah dilatih menggunakan 20% data uji (sebanyak 2000 sampel data buah).
* Metrik performa yang dievaluasi mencakup Akurasi, Presisi, Recall, dan F1-Score menggunakan laporan klasifikasi (*classification report*).

---

## Hasil Komparasi Model

Setelah ketiga model dilatih dan dievaluasi, berikut adalah perbandingan kinerja berdasarkan metrik akurasi dari hasil pengujian:

| Algoritma / Model | Akurasi | F1-Score (Macro Avg) | Keterangan |
| :--- | :---: | :---: | :--- |
| **Decision Tree** | **94.40%** | 0.94 | Menunjukkan keseimbangan yang sangat baik antara *precision* dan *recall* untuk kedua kelas buah. |
| **Support Vector Machine (SVM)** | 93.70% | 0.94 | Model ini cukup baik dalam mengidentifikasi kelas *grapefruit* (recall 0.95), namun sedikit kurang sensitif untuk mendeteksi *orange* (recall 0.92). |
| **Naive Bayes (Gaussian)** | 92.00% | 0.92 | Menghasilkan akurasi paling rendah. Hal ini kemungkinan terjadi karena asumsi independensi mutlak antar fitur pada Naive Bayes tidak sepenuhnya terpenuhi pada dataset fisik buah (misalnya, diameter dan berat buah pasti memiliki korelasi kuat). |

### Kesimpulan

Berdasarkan perbandingan di atas, dapat disimpulkan bahwa **Decision Tree adalah model klasifikasi yang paling optimal** untuk dataset Oranges vs Grapefruit ini. Model tersebut menghasilkan tingkat akurasi tertinggi sebesar 94.40% dengan nilai F1-Score yang sangat seimbang di angka 0.94, menjadikannya model yang paling dapat diandalkan untuk membedakan antara buah jeruk dan *grapefruit* berdasarkan dimensi fisik dan warnanya.
