# Klasifikasi Jenis Jeruk Purut dan Jeruk Lemon Berdasarkan Fitur Tekstur GLCM Menggunakan Metode k-Nearest Neighbor (k-NN)

Repositori ini berisi implementasi proyek mata kuliah **Pengenalan Pola** untuk mengklasifikasikan citra buah **Jeruk Purut** dan **Jeruk Lemon** berdasarkan karakteristik tekstur permukaan kulit buah menggunakan segmentasi ROI otomatis, ekstraksi fitur *Gray-Level Co-occurrence Matrix* (GLCM), dan algoritma klasifikasi *k-Nearest Neighbor* (k-NN).

---

## Identitas Proyek

| Keterangan | Informasi |
| :--- | :--- |
| **Nama** | Nabil Rifqi Shandryan |
| **NIM** | 12450111215 |
| **Kelas** | TIF 5C |
| **Institusi** | UIN Suska Riau |
| **Mata Kuliah** | Pengenalan Pola |
| **Dosen Pengampu** | Fitri Insani, S.T., M.Kom. |

---

## Tautan Penting

> Silakan isi tautan berikut setelah diunggah/dibagikan:

- **Google Colab Notebook:** `[Tautan Google Colab — isi di sini]`
- **Google Drive Dataset:** `[Tautan Google Drive Dataset — isi di sini]`

---

## Ringkasan Metode

1. **Dataset Citra**
   - Total **300 citra** buah jeruk yang terdiri dari **150 citra Jeruk Purut** dan **150 citra Jeruk Lemon**.
2. **Segmentasi ROI Otomatis & Preprocessing**
   - Segmentasi objek buah dari latar belakang secara otomatis menggunakan ruang warna **HSV** dan **Otsu Thresholding**.
   - **Inner crop 15%** untuk memfokuskan area permukaan kulit buah dan meminimalkan gangguan tepi.
   - **Resize** citra ROI ke ukuran **150 × 150 piksel** dan konversi ke **Grayscale**.
3. **Ekstraksi Fitur Tekstur (GLCM)**
   - Mengekstraksi **4 fitur GLCM**: *Contrast*, *Correlation*, *Energy*, dan *Homogeneity*.
   - Dihitung pada **4 arah sudut**: `0°`, `45°`, `90°`, dan `135°`, kemudian dirata-ratakan.
4. **Normalisasi Fitur**
   - Standarisasi fitur menggunakan **`StandardScaler`** (Z-score).
5. **Klasifikasi**
   - Metode **k-Nearest Neighbor (k-NN)** menggunakan metrik jarak **Euclidean Distance** dengan pengujian nilai **K = 1 sampai 8**.

---

## Ringkasan Hasil Evaluasi

| Skenario Evaluasi | Hasil |
| :--- | :--- |
| **Train-Test Split (80:20)** | Akurasi **100,00%** untuk seluruh nilai **K = 1–8** |
| **5-Fold Cross-Validation (tanpa acak)** | Rata-rata akurasi tertinggi **97,33%** pada **K = 1** |
| **Uji Prediksi Foto Demo** (`Foto demo jeruk.jpg`) | Diprediksi **Jeruk Purut (100,0%)** |

---

## Struktur Repositori

```text
.
├── Klasifikasi_Jeruk_ROI_GLCM_KNN.ipynb   # Notebook utama (lengkap dengan output & visualisasi)
├── Foto demo jeruk.jpg                    # Citra uji demo untuk pengujian prediksi
└── README.md                              # Dokumentasi proyek
```

---

## Cara Menjalankan

1. Buka notebook [`Klasifikasi_Jeruk_ROI_GLCM_KNN.ipynb`](Klasifikasi_Jeruk_ROI_GLCM_KNN.ipynb) di Google Colab (atau melalui tautan Google Colab di atas setelah diisi).
2. Pastikan dataset telah tersedia di Google Drive sesuai path pada sel konfigurasi.
3. Jalankan sel secara berurutan mulai dari mount Google Drive, unggah `Foto demo jeruk.jpg`, ekstraksi fitur GLCM, evaluasi model K-NN (`K = 1–8`), 5-Fold Cross-Validation, hingga prediksi citra demo.
