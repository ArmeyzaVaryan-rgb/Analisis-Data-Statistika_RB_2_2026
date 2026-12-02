# Analisis Perbedaan Nilai Akhir Mata Ujian Kuliah ADS Berdasarkan Kategori Ujian Tulis Dengan Metode One-Way Anova

**Mata Kuliah**: Analisis Data Statistika 2026

Dosen Pengampu: 1. Mika Alvionita S, M.Si (MAS) 
2. Dewi Indra Setiawan, M.Si. (DIS) 
3. Febri Dwi Irawati, M.Si (FDI) 

Penulis: 1. Jauza Virna Radyta (125450009) 
2. Rafael Petrus Gilbert Silitonga (125450012) 
3. Armeyza Varyan (125450024) 
4. Dendy Noverianto (125450030)
5. Zaky Firmansyah (125450027) 
6. Melania Felycitas Gisella Manurung (125450063) 
7. Lidya Tirza Hanum (125450096) 
8. Citra Handayani Pakpahan (125450105) 
9. Muhammad Ayyas Haidar Farros (125450105) 


## Latar Belakang

Proyek ini berawal dari kekhawatiran terhadap hasil nilai mata kuliah **Analisis Data Statistik (ADS)**, khususnya mengenai kemungkinan mahasiswa dinyatakan lulus atau tidak lulus. Kekhawatiran tersebut muncul karena terdapat berbagai aspek penilaian yang dapat memengaruhi hasil akhir, sehingga kami tertarik untuk mengetahui bagaimana aspek-aspek tersebut berkontribusi terhadap persentase kelulusan mahasiswa.

---

## Rumusan Masalah

1. Bagaimana hubungan (korelasi) antara komponen penilaian (**skor tugas mandiri**, **skor tugas kelompok**, dan **skor ujian tulis**) terhadap **nilai akhir** mata kuliah Analisis Data Statistika (ADS)?
2. Dimensi penilaian manakah yang memiliki tingkat korelasi paling erat dengan nilai akhir mahasiswa pada mata kuliah ADS?
3. Apakah terdapat perbedaan rata-rata nilai akhir mahasiswa yang signifikan berdasarkan kategori tingkat kemampuan skor ujian tulis (**Rendah**, **Sedang**, dan **Tinggi**)?

---

## Tujuan Penelitian

- Menganalisis korelasi antara skor tugas mandiri, tugas kelompok, dan ujian tulis terhadap nilai akhir ADS.
- Mengidentifikasi dimensi penilaian yang memiliki korelasi paling erat dengan nilai akhir mahasiswa.
- Menguji perbedaan signifikan rata-rata nilai akhir berdasarkan kategori skor ujian tulis (**Rendah**, **Sedang**, **Tinggi**) menggunakan metode **One-Way ANOVA**.

---

## Rincian Pengolahan & Metodologi

- **Jumlah Data (`n`):** 125
- **Metode Pengolahan:** One-Way ANOVA & Analisis Korelasi
- **Alur Pengolahan:** Cleaning & Agregasi Data --> Pengelompokan Data --> Metode Analisis Data --> Visualisasi Data
- **Output Visualisasi:** Heatmap, Boxplot (One-Way ANOVA), dan Histogram Distribusi Data Nilai Akhir

---

## Hasil & Penjelasan Visualisasi

### 1. Heatmap Korelasi
- Komponen `skor_ujian` memiliki korelasi paling kuat dengan `nilai_akhir` (**r = 0,73**).
- Korelasi antar sesama pilar sangat rendah (**r <= 0,17**), yang berarti nilai tugas mandiri, tugas kelompok, dan ujian tidak saling tumpang tindih — mahasiswa yang tinggi di tugas belum tentu tinggi di ujian, sehingga ketiga aspek saling melengkapi dalam penilaian.

### 2. One-Way ANOVA & Boxplot
- Nilai akhir konsisten naik dari median **56,0** pada kategori **Rendah**, **66,2** pada kategori **Sedang**, hingga **71,2** pada kategori **Tinggi**.
- Hasil ini mengonfirmasi adanya perbedaan rata-rata `nilai_akhir` yang sangat signifikan antar kategori `skor_ujian` (**F = 48,48; p < 0,0001**).

### 3. Distribusi Data Nilai Akhir
- Distribusi data `nilai_akhir` menceng kuat ke kiri (*left-skewed*) dengan nilai **skewness = -1,37**, akibat adanya beberapa nilai pencilan (*outlier*) rendah di bawah **50**.

---

## Pengujian Hipotesis

- **H0:** Tidak terdapat perbedaan rata-rata yang signifikan pada Nilai Akhir Mata Kuliah ADS antar kelompok Kategori Ujian Tulis (Rendah, Sedang, Tinggi).
- **H1:** Terdapat perbedaan rata-rata yang signifikan pada Nilai Akhir Mata Kuliah ADS antar kelompok Kategori Ujian Tulis (Rendah, Sedang, Tinggi).
- **Keputusan:** **H0 ditolak**. Terdapat perbedaan nilai akhir mata kuliah ADS yang sangat signifikan berdasarkan kategori ujian tulis (**Rendah**, **Sedang**, **Tinggi**), membuktikan bahwa komponen ujian tulis (**UTS & UAS**) berkaitan secara signifikan dengan perbedaan rata-rata hasil akhir mahasiswa.

---

## Kesimpulan

- **Korelasi Positif:** Semua komponen berhubungan positif dengan `nilai_akhir` ADS (`n = 125`), tertinggi pada `skor_ujian` (**r = 0,73**), diikuti `skor_mandiri` (**r = 0,65**) dan `skor_kelompok` (**r = 0,56**).
- **Asosiasi Terkuat:** `skor_ujian` paling erat kaitannya dengan `nilai_akhir`, meskipun bobotnya **30%** (di bawah `skor_mandiri` **40%** dan setara `skor_kelompok` **30%**).
- **Perbedaan Kelompok:** Uji One-Way ANOVA dan boxplot menunjukkan kenaikan `nilai_akhir` dari kategori ujian **Rendah** (median **56,0**), **Sedang** (median **66,2**), hingga **Tinggi** (median **71,2**).

---

## Saran

- Mahasiswa perlu memprioritaskan persiapan ujian tulis (**UTS** dan **UAS**) melalui latihan soal analitis secara berkala, sembari tetap menjaga konsistensi pengerjaan tugas mandiri dan kelompok.
- Penelitian selanjutnya disarankan menambahkan variabel non-nilai seperti persentase kehadiran dan keaktifan kelas, serta membandingkan efektivitas bobot penilaian antarkelas.

---
