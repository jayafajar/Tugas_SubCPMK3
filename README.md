# ⚖️ AI Asisten Hukum Lokal: Sistem Case-Based Reasoning (CBR) Putusan Mahkamah Agung

Proyek ini adalah implementasi dari **Sistem Case-Based Reasoning (CBR)** berbasis Kecerdasan Buatan untuk menganalisis dan memprediksi putusan pengadilan. Sistem ini dirancang untuk memproses dokumen PDF putusan Mahkamah Agung RI dalam kasus Perdata - Perbuatan Melawan Hukum, mengekstrak fakta hukum secara cerdas, dan mencari yurisprudensi terdahulu yang paling mirip untuk memberikan rekomendasi vonis (Amar Putusan).

Proyek ini dikembangkan untuk memenuhi tugas **SubCPMK-3 Mata Kuliah Penalaran Komputer**, Program Studi Teknik Informatika, Universitas Muhammadiyah Malang.

## ✨ Fitur Utama
1. **Automated Data Extraction:** Secara cerdas mengekstrak metadata dari 40 dokumen PDF putusan MA (Nomor Putusan, Nama Penggugat, Tergugat, Jenis Perkara, dan Amar Putusan) menggunakan `pdfplumber` dan Regex tingkat lanjut.
2. **Ultimate Text Preprocessing:** Mampu mendeteksi dan membersihkan teks sampah seperti *watermark* diagonal MA, nomor halaman, dan *disclaimer* secara otomatis.
3. **Indonesian NLP:** Menggunakan library `Sastrawi` untuk *Stopword Removal* dan *Stemming* agar AI memahami akar kata bahasa Indonesia.
4. **Similarity Search (Case Retrieval):** Mengubah "Duduk Perkara" menjadi matriks angka menggunakan **TF-IDF Vectorizer** dan menghitung tingkat kemiripan kasus baru dengan kasus terdahulu menggunakan **Cosine Similarity**.
5. **Prediction & Solution Reuse:** Memberikan rekomendasi vonis bagi kasus baru berdasarkan Amar Putusan dari dokumen yurisprudensi yang paling relevan.
6. **Model Evaluation:** Dilengkapi dengan *train-test split* untuk menguji akurasi prediksi. Model dievaluasi menggunakan metrik *Accuracy, Precision, Recall*, dan *F1-Score*.

## 📂 Struktur Repository
```text
├── folder data keputusan MA/       # Folder berisi 40+ raw dokumen PDF putusan Mahkamah Agung
├── PMH.ipynb                       # Jupyter Notebook utama (Data Pipeline, CBR, Evaluasi)
├── dataset_putusan_pmh_final.csv   # Dataset hasil ekstraksi (Cleaned & Structured)
├── dataset_putusan_pmh_final.json  # Dataset hasil ekstraksi dalam format JSON
├── predictions.csv                 # Hasil pengujian demo prediksi kasus baru
├── retrieval_metrics.csv           # Hasil perbandingan metrik evaluasi model
├── README.md                       # Dokumentasi proyek
└── requirements.txt                # Daftar library dependensi