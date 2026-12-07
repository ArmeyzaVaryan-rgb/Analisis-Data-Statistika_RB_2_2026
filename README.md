# ANALISIS PERBEDAAN NILAI UTS DAN UAS MAHASISWA MATA KULIAH ADS MENGGUNAKAN UJI WILCOXON BERPASANGAN

Proyek Tugas Besar Mata Kuliah **Analisis Data Statistik (ADS)** — Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA).

---

## Latar Belakang
Evaluasi capaian belajar mahasiswa pada mata kuliah **Analisis Data Statistik (ADS)** penting untuk memantau perkembangan pemahaman materi. Proyek ini menganalisis perbedaan signifikan antara nilai **UTS** dan **UAS** mahasiswa untuk melihat efektivitas pembelajaran dari pertengahan hingga akhir semester.

---

## Rumusan Masalah
1. Bagaimana distribusi nilai UTS dan UAS mata kuliah ADS?
2. Apakah data nilai memenuhi uji normalitas?
3. Adakah perbedaan signifikan antara nilai UTS dan UAS (Uji Wilcoxon)?

---

## Tujuan Penelitian
1. Mendeskripsikan sebaran dan perbandingan nilai UTS-UAS mata kuliah ADS.
2. Menguji normalitas data sebagai dasar pemilihan uji hipotesis.
3. Menganalisis signifikansi perbedaan nilai UTS dan UAS (Uji Wilcoxon Berpasangan).

---

## Rincian Pengolahan
- **Jumlah Data:** 125
- **Output:** Visualisasi
- **Metode Pengolahan:** Uji Wilcoxon Berpasangan

---

## Metodologi
1. **Cleaning & Persiapan Data:** Pembersihan dan penyiapan dataset nilai UTS dan UAS mahasiswa (n = 125).
2. **Uji Asumsi (Normalitas):** Pengujian distribusi data sebagai dasar penentuan metode uji hipotesis.
3. **Uji Wilcoxon Berpasangan:** Pengujian signifikansi perbedaan berpasangan antara nilai UTS dan UAS.
4. **Visualisasi & Interpretasi:** Penyajian grafik perbandingan sebaran serta penarikan kesimpulan.

---

## Penjelasan Hasil Analisis

### 1. Uji Normalitas
Hasil Q-Q Plot pada data nilai UTS maupun UAS menunjukkan titik-titik sebaran data (biru) melengkung menjauhi garis diagonal merah, terutama pada bagian ujung atas dan bawah. Pola ekor kurva ini menandakan bahwa data tidak berdistribusi normal sehingga tidak memenuhi syarat uji parametrik (*Paired Sample T-Test*), dan analisis dialihkan ke uji non-parametrik berupa **Uji Wilcoxon Berpasangan**.

### 2. Uji Homogenitas
Nilai signifikansi p < 0,001 pada uji Fligner-Killeen (chi² = 40,72) dan Levene berbasis Median (F = 26,73) membuktikan bahwa keragaman data bersifat heterogen. Hal ini tampak dari perbedaan lebar sebaran skor UTS yang sempit di rentang rendah (Median = 15,0; IQR = 16,0; Varians = 183,89; SD = 13,56) dibandingkan skor UAS yang menyebar luas di angka 0–94 (Median = 43,0; IQR = 55,0; Varians = 825,72; SD = 28,74), dengan varians UAS 4,49 kali lebih besar dari UTS.

### 3. Uji Wilcoxon Antara UTS & UAS
Berdasarkan visualisasi boxplot, terlihat garis median nilai UAS (43,0) jauh lebih tinggi dibandingkan median nilai UTS (15,0). Sebaran nilai UAS juga tampak lebih lebar hingga mencapai skor 94, sedangkan nilai UTS cenderung menumpuk di rentang bawah (0–30). Pergeseran posisi median ini menunjukkan adanya peningkatan capaian nilai mahasiswa yang signifikan dari UTS menuju UAS.

### 4. Histogram UTS & UAS
Histogram menunjukkan pergeseran distribusi skor yang nyata antara UTS dan UAS (n = 125). Pada saat UTS, nilai mahasiswa menumpuk pada rentang rendah (0–30) dengan rata-rata 20,11 dan skor tertinggi hanya mencapai 60. Sebaliknya, pada saat UAS rata-rata meningkat dua kali lipat menjadi 40,62 dengan sebaran yang jauh lebih luas hingga mencapai nilai 94, meskipun masih terdapat kelompok mahasiswa pada rentang 0–10. Bentuk kedua histogram yang tidak simetris menegaskan bahwa data tidak berdistribusi normal.

---

## Ringkasan Statistik Deskriptif

| Metrik Statistik | Tes Tulis (UTS) | Tes Tulis (UAS) |
| :--- | :---: | :---: |
| **Jumlah Data (n)** | 125 | 125 |
| **Rata-rata (Mean)** | 20,11 | 40,62 |
| **Nilai Tengah (Median)** | 15,0 | 43,0 |
| **Simpangan Baku (SD)** | 13,56 | 28,74 |
| **Varians** | 183,89 | 825,72 |
| **Interquartile Range (IQR)** | 16,0 | 55,0 |
| **Skor Minimum – Maksimum** | 0 – 60 | 0 – 94 |

---

## Hipotesis
- **H₀:** Tidak terdapat perbedaan distribusi nilai UTS dan nilai UAS mahasiswa pada mata kuliah Analisis Data Statistik (ADS).
- **H₁:** Terdapat perbedaan distribusi nilai UTS dan nilai UAS mahasiswa pada mata kuliah Analisis Data Statistik (ADS).
- **Hasil Uji (α = 0,05):** Diperoleh nilai statistik uji Wilcoxon V = 1061 dengan p-value < 0,001 (p = 2,265 × 10⁻¹²), sehingga **H₀ ditolak** dan terbukti terdapat perbedaan yang signifikan antara nilai UTS dan UAS.

---

## Kesimpulan
- **Karakteristik & Uji Hipotesis:** Data nilai UTS dan UAS tidak berdistribusi normal serta tidak homogen, sehingga digunakan **Uji Wilcoxon Berpasangan** yang membuktikan adanya perbedaan signifikan (p < 0,001, menolak H₀).
- **Perbandingan Capaian UTS vs UAS:** Terjadi peningkatan signifikan pada hasil ujian di akhir semester, ditunjukkan oleh kenaikan nilai tengah (median) dari **15,0** (UTS) menjadi **43,0** (UAS) dan rata-rata dari **20,11** menjadi **40,62**.
- **Implikasi terhadap Kelulusan:** Lonjakan capaian nilai UAS memberikan kontribusi positif terhadap peluang kelulusan mata kuliah ADS dibandingkan performa awal saat UTS, meskipun kelompok mahasiswa dengan skor rendah di rentang 0–10 tetap perlu menjadi perhatian.

---

## Tim Penyusun

### Kelompok 2
- Jaliza Virna Raditya
- Rafael Petrus Gilbert Silitonga
- Armeyza Varyan
- Dendy Nofrianto
- Zaky Firmansyah
- Melania Felysitas Gisella Manurung
- Lidya Tirza Hanum
- Citra Handayani Pakpahan
- Muhammad Ayyas Haidar Farros

### Dosen Pengampu
- Mika Alvionita S, M.Si (MAS)
- Dewi Indra Setiawan, M.Si. (DIS)
- Febri Dwi Irawati, M.Si (FDI)
````[cite: 14]
