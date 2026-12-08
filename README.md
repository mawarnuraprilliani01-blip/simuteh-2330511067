# SIMUTEH-2330511067: Sistem Pemeriksaan Mutu Daun Teh Berbasis Computer Vision

## Identitas Mahasiswa

- **Nama:** Mawar Nur April Liani
- **NIM:** 2330511067
- **Kelas:** TI-7B
- **Program Studi:** Teknik Informatika
- **Universitas:** Universitas Muhammadiyah Sukabumi
- **Mata Kuliah:** Computer Vision
- **Tahun Akademik:** 2026/2027
- **SEED Dataset:** 1067

## Deskripsi Proyek

SIMUTEH merupakan sistem pemeriksaan mutu daun teh berbasis pengolahan citra digital untuk kelompok tani teh rakyat di Kabupaten Sukabumi. Sistem ini dikembangkan untuk mengidentifikasi kondisi daun teh berdasarkan karakteristik visual dan bercak pada permukaan daun.

Pengembangan sistem mencakup akuisisi citra, praproses, deteksi tepi, morfologi, segmentasi, ekstraksi fitur, transformasi geometri, pencocokan citra, klasifikasi menggunakan machine learning, serta deep learning menggunakan CNN dan transfer learning.

## Tujuan Proyek

- Menerapkan teknik pengolahan citra digital untuk pemeriksaan mutu daun teh.
- Meningkatkan kualitas citra melalui tahapan praproses.
- Mengidentifikasi dan menganalisis bercak pada permukaan daun.
- Mengekstraksi karakteristik visual citra daun teh.
- Mengimplementasikan metode klasifikasi untuk membedakan kondisi mutu daun teh.
- Menerapkan metode computer vision dan deep learning dalam pengembangan SIMUTEH.

## Dataset

Dataset yang digunakan pada tahap awal merupakan dataset sintetis sebanyak 60 citra daun teh dengan tiga kategori:

- Sehat
- Bercak Ringan
- Bercak Berat

Dataset memiliki variasi kondisi pencahayaan berupa normal, gelap, terang, kontras rendah, dan bayangan. Pembangkitan dataset menggunakan SEED 1067 berdasarkan empat digit terakhir NIM.

## Status Praktikum dan Versi

| Pertemuan | Materi | Tag | Status |
|---|---|---|---|
| P1–P4 | Akuisisi citra dan praproses | v0.1-praproses | Selesai |
| P5 | Deteksi tepi | v0.2-tepi | Selesai |
| P6 | Morfologi dan analisis bercak | v0.3-morfologi | Selesai |
| P7 | Segmentasi citra | v0.4-segmentasi | Selesai |
| P8 | Ujian Tengah Semester | - | UTS |
| P9 | Ekstraksi fitur | v0.5-fitur | Selesai |
| P10 | Transformasi geometri dan pencocokan | v0.6-geometri | Selesai |
| P11 | Klasifikasi KNN dan SVM | v0.7-klasifikasi | Selesai |
| P12 | CNN dan transfer learning | v0.8-cnn | Selesai |

## Tahapan Pengembangan

### 1. Akuisisi dan Praproses Citra (P1–P4)

Tahap praproses dilakukan untuk meningkatkan kualitas citra daun teh dan mempersiapkan citra sebelum memasuki tahap pengolahan selanjutnya.

Parameter final praproses:

| Parameter | Nilai |
|---|---|
| Lebar citra | 640 px |
| Koreksi gamma | 1,0 |
| CLAHE kanal V | Clip 1,0; tile 8 |
| Reduksi derau | Median, kernel 5 |
| Penajaman | Nonaktif |
| Kanal terpilih | R |

### 2. Deteksi Tepi (P5)

Deteksi tepi dilakukan menggunakan operator Sobel, Prewitt, Laplacian of Gaussian (LoG), dan Canny. Evaluasi dilakukan menggunakan precision, recall, dan F1-score untuk membandingkan hasil deteksi terhadap tepi acuan.

### 3. Morfologi dan Analisis Bercak (P6)

Operasi morfologi digunakan untuk memperbaiki mask bercak dan mengurangi objek yang tidak relevan. Analisis dilanjutkan dengan komponen terhubung serta penyaringan berdasarkan luas, kebulatan, dan rasio aspek.

Hasil evaluasi modul bercak pada 60 citra:

| Metrik | Hasil |
|---|---|
| Galat absolut rerata persen bercak | 0,487 |
| Korelasi prediksi dan acuan | 0,946 |
| Akurasi kelas | 83,33% |
| Prediksi benar | 50 dari 60 citra |

### 4. Segmentasi Citra (P7)

Segmentasi citra digunakan untuk memisahkan objek daun dan area yang relevan dari bagian citra lainnya, sehingga analisis dapat dilakukan secara lebih terarah.

### 5. Ekstraksi Fitur (P9)

Ekstraksi fitur dilakukan untuk memperoleh karakteristik citra yang dapat digunakan sebagai representasi numerik dalam proses analisis dan klasifikasi mutu daun teh.

### 6. Transformasi Geometri dan Pencocokan (P10)

Transformasi geometri dan pencocokan citra digunakan untuk mempelajari perubahan posisi, orientasi, serta hubungan kesesuaian antarcitra.

### 7. Klasifikasi KNN dan SVM (P11)

Tahap klasifikasi menggunakan algoritma K-Nearest Neighbors (KNN) dan Support Vector Machine (SVM) untuk mengelompokkan citra daun teh berdasarkan fitur yang telah diperoleh.

### 8. CNN dan Transfer Learning (P12)

Tahap akhir pengembangan menerapkan Convolutional Neural Network (CNN) dan transfer learning sebagai pendekatan deep learning dalam klasifikasi citra daun teh.

## Struktur Repository

- `data/` — Dataset citra daun teh.
- `notebook/` — Notebook praktikum Computer Vision.
- `src/` — Skrip Python dan modul pengolahan citra.
- `hasil/` — Hasil pengolahan dan evaluasi.
- `laporan/` — Dokumentasi laporan praktikum.
- `requirements.txt` — Daftar pustaka Python.
- `README.md` — Dokumentasi proyek SIMUTEH.

## Cara Menjalankan Proyek

1. Clone atau unduh repository SIMUTEH.
2. Instal pustaka yang diperlukan menggunakan perintah `pip install -r requirements.txt`.
3. Bangkitkan dataset sintetis menggunakan perintah `python src/buat_dataset_sintetis.py` dari folder utama repository.
4. Buka notebook praktikum menggunakan Google Colab atau Jupyter Notebook.
5. Pastikan identitas mahasiswa dan SEED 1067 telah sesuai.
6. Jalankan notebook secara berurutan menggunakan Restart Session and Run All.
7. Hasil pengolahan dan evaluasi dapat dilihat pada output notebook serta folder hasil.

## Keterbatasan

- Dataset sintetis belum sepenuhnya merepresentasikan kondisi daun teh di lingkungan nyata.
- Variasi pencahayaan dan karakteristik bercak dapat memengaruhi hasil pengolahan citra.
- Parameter analisis bercak yang ditentukan menggunakan dataset evaluasi yang sama dapat menghasilkan akurasi yang optimistis.
- Diperlukan pengujian lebih lanjut menggunakan citra daun teh nyata untuk mengetahui kemampuan generalisasi sistem.
- Sistem tidak dimaksudkan sebagai acuan diagnosis penyakit tanaman.

## Repository dan Versi Terakhir

**Repository:**  
https://github.com/mawarnuraprilliani01-blip/simuteh-2330511067

**Tag versi terakhir:** `v0.8-cnn`

**Status proyek:** Praktikum P1–P12 selesai, kecuali P8 yang merupakan Ujian Tengah Semester.

## Referensi dan Bantuan

- Modul dan materi praktikum Computer Vision Universitas Muhammadiyah Sukabumi.
- Dokumentasi pustaka Python yang digunakan dalam pengembangan SIMUTEH.
- ChatGPT sebagai bantuan penyusunan dan perapian dokumentasi README.

## Penutup

Repository ini merupakan dokumentasi portofolio praktikum mata kuliah Computer Vision dengan studi kasus SIMUTEH, mulai dari tahap dasar pengolahan citra hingga penerapan machine learning dan deep learning.

© 2026 Mawar Nur April Liani — 2330511067
