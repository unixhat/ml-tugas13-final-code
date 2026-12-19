# Tugas 13 dan UAS: Kode Final (Semua Angka dan Gambar Naskah)

[![notebook](https://github.com/unixhat/ml-tugas13-final-code/actions/workflows/notebook.yml/badge.svg)](https://github.com/unixhat/ml-tugas13-final-code/actions/workflows/notebook.yml)

**Bahasa Indonesia** · [English](#english)

Pipeline Tugas 12 tanpa perubahan, ditambah gambar 300 DPI berlabel bahasa Inggris dan tabel ringkas (SHAP global, cek aditivitas SHAP, fidelity LIME, confusion matrix) yang menjadi sumber setiap angka naskah.

Tugas mata kuliah Pembelajaran Mesin, Universitas Nusa Mandiri, kelas 12.8A.12, Kelompok 01: Heriyanto (12250129) dan
Ahmad Faozi (12250156). Tenggat Tugas 13: Kamis, 17 Desember 2026.

Repo ini juga kode final UAS (tenggat Kamis, 24 Desember 2026): `UAS_Kode_Final_Kelompok_01.zip` berisi persis file repo ini pada
release v1.1, dan semua angka naskah UAS berasal dari notebook ini.

Masalah prediksi yang sama sejak Tugas 02: dari nilai rapor tahun ajaran *t*, apakah seorang siswa akan masuk 25% nilai
terendah angkatannya pada semester ganjil *t+1*? Klasifikasi biner, y = 1 berisiko, y = 0 aman.

### Data

Data asli adalah leger nilai rapor anonim dari sekolah mitra penelitian. Data itu menyangkut anak di bawah umur, jadi
**tidak dipublikasikan**, begitu pula model terlatih dan hasil olahan per siswa. Yang dipublikasikan hanya ringkasan
agregat dari run asli (lihat notebook hasil eksekusi di bawah). Tanpa file data, notebook berjalan dalam
**mode demo** dengan data sintetis. Mode demo sudah ada di dalam notebook (fungsi `data_sintetis`). Angka dari mode demo bukan hasil penelitian; hasil sebenarnya ada di
laporan yang dikumpulkan ke dosen.

Notebook di repo ini sama dengan yang dikumpulkan, kecuali nama sekolah yang diganti "sekolah mitra penelitian" dan nama jurnal yang tidak disebut.

Hasil eksekusi run asli (Colab, 15 Desember 2026, data ASLI, 3,9 menit) ada di `executed/Kode_Final_Tugas_13_Kelompok_01_executed.ipynb`: semua tabel ringkas dan gambar yang menjadi sumber angka naskah. Output per siswa (nilai, probabilitas dan penjelasan lima kasus audit galat) diganti catatan karena datanya menyangkut anak di bawah umur; yang tersisa hanya nomor baris data uji, yang tidak mengidentifikasi siswa.

### Menjalankan

- **Colab:** buka `Kode_Final_Tugas_13_Kelompok_01.ipynb`, unggah file data (kalau punya akses) lewat panel Files, lalu Runtime > Run all.
- **Lokal:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute "Kode_Final_Tugas_13_Kelompok_01.ipynb" --output executed.ipynb
```

### Pengujian

GitHub Actions menjalankan seluruh notebook dengan data demo di setiap push; notebook hasil eksekusi bisa diunduh dari
artifact `executed-notebook`.

---

## English

The Assignment 12 pipeline unchanged, plus 300 DPI figures with English labels and summary tables (global SHAP, SHAP additivity check, LIME fidelity, confusion matrix) that every number of the manuscript comes from.

Coursework for Machine Learning (Pembelajaran Mesin), Universitas Nusa Mandiri, class 12.8A.12, Group 01: Heriyanto
(12250129) and Ahmad Faozi (12250156). Assignment 13 due Thursday, 17 December 2026.

This repository is also the final code of the final exam (UAS, due Thursday, 24 December 2026): `UAS_Kode_Final_Kelompok_01.zip`
holds exactly the files of this repository at release v1.1, and every number of the UAS manuscript comes from this notebook.

The prediction problem is the same since Assignment 02: from a student's report-card scores in school year *t*, will the
student fall into the bottom 25% of their cohort in the odd semester of *t+1*? Binary classification, y = 1 at risk,
y = 0 safe.

### Data

The real data is an anonymised report-card ledger from a partner school. It concerns minors, so it is **not published**,
and neither are trained models or per-student outputs. Only aggregate summaries of the real run are published (see the
executed notebook below). Without the data file the notebook runs in **demo mode** on synthetic
data. Demo mode is built into the notebook (function `data_sintetis`). Numbers from demo mode are not research results; the real results are in the report submitted to the
lecturer.

The notebook here is the submitted one, except that the school's name is replaced with "partner school" and the journal is not named.

The output of the real run (Colab, 15 December 2026, real data, 3.9 minutes) is in `executed/Kode_Final_Tugas_13_Kelompok_01_executed.ipynb`: every summary table and figure the manuscript numbers come from. Per-student outputs (scores, probabilities and explanations of the five audited error cases) are replaced by a note because the data concern minors; only test-row numbers remain, which do not identify any student.

### Running

- **Colab:** open `Kode_Final_Tugas_13_Kelompok_01.ipynb`, upload the data file (if you have access) through the Files panel, then Runtime > Run all.
- **Local:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute "Kode_Final_Tugas_13_Kelompok_01.ipynb" --output executed.ipynb
```

### Testing

GitHub Actions runs the whole notebook on demo data on every push; the executed notebook is available as the
`executed-notebook` artifact.
