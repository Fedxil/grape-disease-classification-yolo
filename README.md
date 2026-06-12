# Grape Leaf Disease Classification using YOLOv8

Proyek ini menggunakan arsitektur **YOLOv8 (Ultralytics)** untuk mengklasifikasikan penyakit pada daun anggur. Model ini dilatih untuk mengenali kondisi sehat maupun beberapa jenis penyakit tanaman anggur dengan akurasi tinggi.

## 📊 Dataset
Dataset terdiri dari gambar daun anggur yang dibagi menjadi beberapa kategori:
- **Grape black rot**
- **Grape esca (black measles)**
- **Grape healthy**
- **Other** (Kelas tambahan untuk penyaringan objek)

## 🚀 Fitur Utama
- **Training Otomatis**: Pipeline training menggunakan YOLOv8l-cls.
- **Sistem Diagnosa**: Script inferensi yang dilengkapi dengan fitur penyaringan objek (Filtering) untuk membedakan antara daun anggur dan objek lain.
- **Visualisasi**: Laporan otomatis berupa Confusion Matrix, Tren Loss, dan Tren Akurasi.

## 📈 Hasil Training
Model menunjukkan performa yang sangat baik pada data validasi:
- **Top-1 Accuracy**: ~100% (berdasarkan log terakhir)
- **Inference Speed**: ~4.0ms per image

## 🛠️ Cara Penggunaan di Colab
1. Clone repository ini.
2. Install dependensi: `pip install ultralytics`.
3. Jalankan notebook `GrapeLeafDisease.ipynb`.
4. Gunakan fungsi `prediksi_daun()` untuk mengunggah foto dan mendapatkan diagnosa instan.

## 📁 Struktur Folder
- `GrapeLeafDisease.ipynb`: Notebook utama.
- `yolov8_runs_grape_v4/`: Berisi hasil training (grafik, bobot model/weights, dan log).
- `.gitignore`: Mengabaikan file dataset yang besar agar repository tetap efisien.

---
**Author:** [Fedxil](https://github.com/Fedxil)
