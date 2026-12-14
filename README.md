# Segmentasi Bercak pada Kulit Buah Berbasis Ruang Warna CIE L*a*b* dan Otsu Thresholding untuk Penilaian Tingkat Kematangan

Repositori ini berisi *source code* lengkap implementasi **Ujian Akhir Semester (UAS) Pengolahan Citra Digital (PCD)** untuk deteksi bercak kulit dan penilaian tingkat kematangan pada tiga jenis buah klimakterik berkulit lembut (**Pisang, Mangga, dan Pepaya**).

- **Nama:** Putri Fatima Az’hara
- **NIM:** 2410817120001
- **Program Studi:** Teknologi Informasi, Fakultas Teknik, Universitas Lambung Mangkurat
- **Dosen Pengampu:** Erika Maulidiya, S.Kom., M.Kom.

---

## Ringkasan Metode
1. **Akuisisi Lokal Lintas Format:** Memindai langsung **15.112 citra lokal** (`.jpg`, `.tif`, `.png`) tanpa berkas Excel/CSV perantara, dilanjutkan *balanced stratified sampling* **1.108 citra** di memori (80% latih / 20% uji).
2. **Validasi Objek 3 Buah (*Gatekeeper*):** Penyaringan semantik berbasis **CLIP Vision ONNX** (*offline*, `onnxruntime`) agar antarmuka hanya menerima **Pisang, Mangga, dan Pepaya** (menolak buah lain dan objek non-buah).
3. **Prapemrosesan & Segmentasi Bertingkat:** *Resize* 300 px, *Bilateral Filter* (`d=3, sigmaColor=35, sigmaSpace=35`), konversi **CIE L\*a\*b\***, morfologi **Black-Hat 7×7**, segmentasi badan buah berbasis peta kroma `C*` + *Otsu*, serta segmentasi bercak menggunakan *Otsu* pada `L_pekat` (ambang minimum 85) ∩ `(Black-Hat >= 15)`.
4. **Ekstraksi 8 Fitur Kuantitatif & Klasifikasi:** Persentase Bercak (%), `Mean L*`, `Mean a*`, `Mean b*`, serta 4 fitur tekstur **GLCM** bebas-*background* (`Contrast`, `Homogeneity`, `Energy`, `Correlation`) pada ROI 128×128, lalu diklasifikasikan menggunakan **Random Forest (200 trees)** dan disajikan melalui **GUI Interaktif Gradio**.

---

## Hasil Evaluasi Utama
| Evaluasi | Hasil Aktual |
|---|---|
| **Akurasi 4 Indikator Kematangan UTS** (*Mentah, Matang, Tua, Busuk*) | **88,74%** (Macro F1-Score: **0,89** pada 222 data uji) |
| **Akurasi 9 Kelas Spesifik** (*Jenis Buah × Kematangan*) | **84,23%** (Weighted F1-Score: **0,84**) |
| **Evaluasi Full-Reference Praproses** (*Bilateral Filter*, σ = 10, 25 citra) | **PSNR +4,50 dB** (28,98 → 33,48 dB), **SSIM +0,24** (0,57 → 0,81) |
| **Validasi Objek 3 Buah (*CLIP Vision ONNX*)** | **100%** menolak sampel uji non-target (selfie, kucing, semangka, cempedak, duku) |

---

## Daftar Sumber Dataset (Tidak Diunggah karena Ukuran Besar)
1. **Banana Ripeness Classification Dataset (Pisang):** Dataset publik Kaggle (*unripe, ripe, overripe, rotten*).
2. **Mango Ripeness Dataset (Mangga):** Dataset publik citra mangga (*UnRipe, Ripe, OverRipe*).
3. **Papaya Disease / Freshness Dataset (Pepaya):** Dataset publik citra pepaya (*Good Papaya, Anthracnose, Black Spot, Phytophthora*).
4. **Acuan Literatur Dataset:** H. Muresan & M. Oltean, *Fruits-360 Dataset* (GitHub) dan *Fruits Fresh and Rotten for Classification* (Kaggle).

---

## Cara Menjalankan di Lokal (VS Code / Jupyter Notebook)
1. Pasang pustaka yang diperlukan:
   ```bash
   pip install -r requirements.txt
   ```
2. Unduh berkas model `vision_model_quantized.onnx` (89 MB) dari HuggingFace (`Xenova/clip-vit-base-patch32`), lalu simpan di folder yang sama dengan notebook menggunakan nama **`clip_vision_3buah.onnx`**:
   https://huggingface.co/Xenova/clip-vit-base-patch32/resolve/main/onnx/vision_model_quantized.onnx
3. Buka **`Code_UAS_PCD.ipynb`** di Visual Studio Code, sesuaikan path folder dataset lokal pada Sel 1 jika ingin melatih ulang, lalu jalankan seluruh sel (*Run All*) untuk membuka **GUI Gradio**.
