# UTS Pengolahan Citra — Notebook

Deskripsi singkat:

- Mata kuliah: Pengolahan Citra (UTS praktikum)
- Repo ini berisi dua notebook praktikum yang mengimplementasikan teknik dasar pengolahan citra: pra-pemrosesan, filtering, deteksi tepi, transformasi frekuensi, segmentasi, dan ekstraksi fitur.

File utama:

- UTS_Pengolahan Citra_Bagus Sulistyo.ipynb
- Uts4_Pengolahan Citra_Adha Adnan Febryan.ipynb

Cara menjalankan:

1. Pastikan Python 3.8+ terpasang.
2. Buat virtual environment (opsional):

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows: .venv\Scripts\activate
```

3. Pasang dependensi minimal:

```bash
pip install jupyterlab numpy scipy scikit-image scikit-learn matplotlib pandas
```

4. Jalankan Jupyter Lab/Notebook dan buka salah satu file `.ipynb`:

```bash
jupyter lab
```

Isi dan struktur tugas:

- Pra-pemrosesan: load, konversi grayscale, resize, normalisasi, equalization.
- Filtering & deteksi tepi: smoothing, Sobel/Prewitt/Canny.
- Domain frekuensi: FFT, visualisasi spektrum, filtering frekuensi.
- Segmentasi & morphology: thresholding, operasi morfologi, watershed/contour.
- Ekstraksi fitur: histogram, GLCM, fitur bentuk; (opsional) klasifikasi sederhana.

Catatan:

- Notebook sudah ditambahkan ke repo. Jika Anda ingin README ini dikembangkan menjadi laporan singkat atau menambahkan dependensi spesifik, beri tahu saya.

---
Generated and added by assistant.
