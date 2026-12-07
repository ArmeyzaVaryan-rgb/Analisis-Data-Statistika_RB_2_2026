# Analisis Perbedaan Nilai UTS dan UAS Mahasiswa Mata Kuliah ADS Menggunakan Uji Wilcoxon Berpasangan

Proyek Tugas Besar Mata Kuliah **Analisis Data Statistik (ADS)** — Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA).

---

## 📌 Latar Belakang
Evaluasi capaian belajar mahasiswa pada mata kuliah **Analisis Data Statistik (ADS)** penting untuk memantau perkembangan pemahaman materi. Proyek ini menganalisis perbedaan signifikan antara nilai **Tes Tulis (UTS)** dan **Tes Tulis (UAS)** mahasiswa ($n = 125$) untuk melihat efektivitas pembelajaran dari pertengahan hingga akhir semester.

---

## 🎯 Rumusan Masalah & Tujuan Penelitian

### Rumusan Masalah
1. Bagaimana distribusi nilai UTS dan UAS mata kuliah ADS?
2. Apakah data nilai memenuhi uji normalitas dan homogenitas?
3. Apakah terdapat perbedaan yang signifikan antara nilai UTS dan UAS menggunakan **Uji Wilcoxon Berpasangan**?

### Tujuan Penelitian
1. Mendeskripsikan sebaran dan perbandingan nilai UTS dan UAS mata kuliah ADS.
2. Menguji normalitas dan homogenitas data sebagai dasar pemilihan uji hipotesis non-parametrik.
3. Menganalisis signifikansi perbedaan nilai UTS dan UAS menggunakan **Uji Wilcoxon Berpasangan (Wilcoxon Signed-Rank Test)** 2 arah.

---

## 📂 Struktur Repositori
```text
├── Dataset_ADS_RB_kelompok2.xlsx        # Dataset nilai mahasiswa (sheet: dataset_2_RB, n = 125)
├── Analisis_UTS_UAS_ADS.Rmd             # Skrip R Markdown (Normalitas, Homogenitas, Wilcoxon & Visualisasi)
├── Homogenitas_UTS_vs_UAS_Kelompok2.png # Output visualisasi Uji Homogenitas (Violin + Boxplot + Jitter)
├── Poster_Tubes_ADS_Kelompok2_RB.pdf    # Poster infografis hasil penelitian
└── README.md                            # Dokumentasi lengkap proyek
```

---

## 🛠️ Rincian Pengolahan & Metodologi

- **Jumlah Data:** 125 mahasiswa (dari sheet `dataset_2_RB`).
- **Output:** Visualisasi distribusi & hasil uji hipotesis statistik.
- **Metode Pengolahan:** Uji Wilcoxon Berpasangan (*Wilcoxon Signed-Rank Test*, 2 arah, $\alpha = 0,05$).

### Tahapan Analisis
1. **Cleaning & Persiapan Data:** Membaca sheet `dataset_2_RB`, mengambil kolom `Tes Tulis (UTS)` dan `Tes Tulis (UAS)` (kolom ke-6), menghapus 128 baris kosong (`NA`), serta mengubah struktur data dari format *wide* ke *long*.
2. **Uji Asumsi (Normalitas & Homogenitas):**
   - **Uji Normalitas (Q-Q Plot & Shapiro-Wilk):** Titik-titik sebaran data (biru) pada nilai UTS maupun UAS melengkung menjauhi garis diagonal merah terutama pada bagian ekor atas dan bawah ($p < 0,001$). Data tidak berdistribusi normal sehingga tidak memenuhi syarat uji parametrik (*Paired Sample t-test*).
   - **Uji Homogenitas (Fligner-Killeen & Levene berbasis Median):** Nilai signifikansi $p < 0,001$ pada uji Fligner-Killeen ($\chi^2 = 40,72$) dan Levene berbasis Median ($F = 26,73$) membuktikan bahwa keragaman data bersifat **heterogen**, di mana varians UAS ($825,72$) adalah **4,49 kali** lebih besar dibandingkan varians UTS ($183,89$).
3. **Uji Wilcoxon Berpasangan:** Digunakan sebagai uji non-parametrik alternatif untuk menguji perbedaan distribusi berpasangan antara nilai UTS dan UAS.
4. **Visualisasi & Interpretasi:** Pembuatan Q-Q Plot, Violin-Boxplot Uji Homogenitas, Boxplot Skala Penuh (0–100), dan Histogram Berpasangan menggunakan `ggplot2`.

---

## 📊 Ringkasan Hasil & Interpretasi

| Statistik Deskriptif | Tes Tulis (UTS) | Tes Tulis (UAS) |
| :--- | :---: | :---: |
| **Jumlah Sampel ($n$)** | 125 | 125 |
| **Rata-rata (Mean)** | 20,11 | 40,62 |
| **Nilai Tengah (Median)** | 15,00 | 43,00 |
| **Simpangan Baku (SD)** | 13,56 | 28,74 |
| **Varians** | 183,89 | 825,72 |
| **Interquartile Range (IQR)** | 16,00 | 55,00 |
| **Skor Minimum – Maksimum** | 0 – 60 | 0 – 94 |

### Hasil Uji Hipotesis ($\alpha = 0,05$)
- **$H_0$:** Tidak terdapat perbedaan distribusi nilai UTS dan nilai UAS mahasiswa pada mata kuliah Analisis Data Statistik (ADS).
- **$H_1$:** Terdapat perbedaan distribusi nilai UTS dan nilai UAS mahasiswa pada mata kuliah Analisis Data Statistik (ADS).
- **Hasil Uji:** Diperoleh nilai statistik uji Wilcoxon $V = 1061$ dengan $p\text{-value} < 0,001$ ($p = 2,24 \times 10^{-12}$), sehingga **$H_0$ ditolak** dan terbukti terdapat perbedaan yang signifikan antara nilai UTS dan UAS.

---

## 💡 Kesimpulan
- **Karakteristik & Uji Hipotesis:** Data nilai UTS dan UAS tidak berdistribusi normal serta tidak homogen, sehingga digunakan **Uji Wilcoxon Berpasangan** yang membuktikan adanya perbedaan signifikan ($p < 0,001$, menolak $H_0$).
- **Perbandingan Capaian UTS vs UAS:** Terjadi peningkatan signifikan pada hasil ujian di akhir semester, ditunjukkan oleh kenaikan nilai tengah (median) dari **15,0** (UTS) menjadi **43,0** (UAS) dan rata-rata dari **20,11** menjadi **40,62**.
- **Implikasi terhadap Kelulusan:** Lonjakan capaian nilai UAS memberikan kontribusi positif terhadap peluang kelulusan mata kuliah ADS dibandingkan performa awal saat UTS, meskipun kelompok mahasiswa dengan skor rendah di rentang 0–10 tetap perlu menjadi perhatian.

---

## 💻 Kode Lengkap Analisis (R / RStudio)

### 1. Instalasi Package
```r
install.packages(c("readxl", "tidyverse", "car"))
```

### 2. Skrip Pengolahan Data, Uji Statistik & Visualisasi
```r
# ==============================================================================
# 1. MEMUAT LIBRARY
# ==============================================================================
library(readxl)
library(tidyverse)
library(car)

# ==============================================================================
# 2. MEMBACA & MEMBERSIHKAN DATASET
# ==============================================================================
file_path <- "Dataset_ADS_RB_kelompok2.xlsx"
df_raw <- read_excel(file_path, sheet = "dataset_2_RB")

df_ujian <- df_raw %>%
  select(
    uts = `Tes Tulis (UTS)`,
    uas = ...6
  ) %>%
  drop_na()

df_long <- df_ujian %>%
  pivot_longer(
    cols = c(uts, uas),
    names_to = "Jenis_Ujian",
    values_to = "Nilai"
  ) %>%
  mutate(
    Jenis_Ujian = toupper(Jenis_Ujian),
    Komponen = factor(
      ifelse(Jenis_Ujian == "UTS", "Tes Tulis (UTS)", "Tes Tulis (UAS)"),
      levels = c("Tes Tulis (UTS)", "Tes Tulis (UAS)")
    )
  )

# ==============================================================================
# 3. UJI NORMALITAS, HOMOGENITAS & WILCOXON BERPASANGAN
# ==============================================================================
# Uji Normalitas Shapiro-Wilk
shapiro.test(df_ujian$uts)
shapiro.test(df_ujian$uas)

# Uji Homogenitas Non-Parametrik
uji_fligner <- fligner.test(Nilai ~ Komponen, data = df_long)
uji_levene  <- leveneTest(Nilai ~ Komponen, data = df_long, center = median)

# Uji Wilcoxon Berpasangan (2 Arah)
uji_wilcoxon <- wilcox.test(df_ujian$uts, df_ujian$uas, paired = TRUE)
print(uji_wilcoxon)

# ==============================================================================
# 4. VISUALISASI 1: UJI HOMOGENITAS (VIOLIN + BOXPLOT + JITTER)
# ==============================================================================
ringkasan_sebaran <- df_long %>%
  group_by(Komponen) %>%
  summarise(
    Median  = median(Nilai),
    IQR     = IQR(Nilai),
    Varians = var(Nilai),
    SD      = sd(Nilai),
    .groups = "drop"
  ) %>%
  mutate(
    Label_Metrik = sprintf(
      "Median = %.1f | IQR = %.1f\nVarians = %.1f | SD = %.1f",
      Median, IQR, Varians, SD
    ),
    Posisi_Y = 106
  )

rasio_varians <- ringkasan_sebaran$Varians[2] / ringkasan_sebaran$Varians[1]

ggplot(df_long, aes(x = Komponen, y = Nilai, fill = Komponen, color = Komponen)) +
  geom_violin(alpha = 0.22, trim = FALSE, width = 0.65, linewidth = 0.85) +
  geom_boxplot(width = 0.16, alpha = 0.75, color = "#1F2937", outlier.shape = NA, linewidth = 0.75) +
  geom_jitter(width = 0.06, alpha = 0.45, size = 1.9) +
  geom_label(
    data = ringkasan_sebaran,
    aes(x = Komponen, y = Posisi_Y, label = Label_Metrik),
    inherit.aes = FALSE,
    fill = "#F9FAFB", color = "#111827", size = 3.6, fontface = "bold",
    label.padding = unit(0.45, "lines"), label.r = unit(0.2, "lines")
  ) +
  scale_fill_manual(values = c("Tes Tulis (UTS)" = "#2B5C8F", "Tes Tulis (UAS)" = "#D95F02")) +
  scale_color_manual(values = c("Tes Tulis (UTS)" = "#2B5C8F", "Tes Tulis (UAS)" = "#D95F02")) +
  scale_y_continuous(limits = c(-8, 118), breaks = seq(0, 100, by = 20)) +
  labs(
    title = "Uji Homogenitas Distribusi Skor Ujian Tulis (UTS vs UAS)",
    subtitle = sprintf(
      "Varians UAS %.2fx lebih lebar dari UTS | Fligner-Killeen: chi-sq = %.2f (p < 0,001) | Levene (Median): F = %.2f (p < 0,001)",
      rasio_varians, uji_fligner$statistic, uji_levene$`F value`[1]
    ),
    x = NULL, y = "Skor Ujian (0 - 100)",
    caption = "Sumber: Dataset ADS Kelompok 2 (N = 125 mahasiswa; hanya melibatkan variabel Tes Tulis UTS dan UAS)."
  ) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "none")

# ==============================================================================
# 5. VISUALISASI 2: BOXPLOT PERBANDINGAN SEBARAN NILAI (SKALA 0-100)
# ==============================================================================
ggplot(df_long, aes(x = Jenis_Ujian, y = Nilai, fill = Jenis_Ujian)) +
  geom_boxplot(alpha = 0.7, outlier.colour = "red", outlier.shape = 16, outlier.size = 3) +
  stat_summary(fun = mean, geom = "point", shape = 18, size = 4, color = "darkblue") +
  geom_jitter(width = 0.1, alpha = 0.2, color = "black") +
  scale_fill_manual(values = c("UAS" = "#e53e3e", "UTS" = "#3182ce")) +
  scale_y_continuous(limits = c(0, 100), breaks = seq(0, 100, by = 10)) +
  labs(
    title = "Perbandingan Sebaran Nilai UTS dan UAS",
    subtitle = "Skala Penuh 0-100 | Titik merah = Pencilan | Berlian biru = Rata-rata",
    x = "Jenis Ujian", y = "Skor Ujian"
  ) +
  theme_minimal() +
  theme(legend.position = "none")

# ==============================================================================
# 6. VISUALISASI 3: HISTOGRAM BERDAMPINGAN (FACET)
# ==============================================================================
ggplot(df_long, aes(x = Nilai, fill = Jenis_Ujian)) +
  geom_histogram(binwidth = 10, boundary = 0, color = "white", linewidth = 0.5, alpha = 0.9) +
  geom_vline(
    data = df_long %>% group_by(Jenis_Ujian) %>% summarise(mean_val = mean(Nilai)),
    aes(xintercept = mean_val), linetype = "dashed", color = "#2c3e50", linewidth = 1
  ) +
  facet_wrap(~ Jenis_Ujian, ncol = 2) +
  scale_fill_manual(values = c("UTS" = "#1f3a5f", "UAS" = "#e07a5f")) +
  scale_x_continuous(limits = c(0, 100), breaks = seq(0, 100, by = 20)) +
  labs(
    title = "Sebaran Frekuensi Nilai UTS dan UAS",
    subtitle = "Garis putus-putus menunjukkan nilai rata-rata (Mean)",
    x = "Skor Ujian (0 - 100)", y = "Jumlah Mahasiswa"
  ) +
  theme_minimal() +
  theme(legend.position = "none")
```

---

## 👥 Tim Penyusun — Kelompok 2 (Kelas RB)

**Anggota Kelompok:**
- Jaliza Virna Raditya
- Rafael Petrus Gilbert Silitonga
- Armeyza Varyan
- Dendy Nofrianto
- Zaky Firmansyah
- Melania Felysitas Gisella Manurung
- Lidya Tirza Hanum
- Citra Handayani Pakpahan
- Muhammad Ayyas Haidar Farros

**Dosen Pengampu:**
- Mika Alvionita S, M.Si (MAS)
- Dewi Indra Setiawan, M.Si. (DIS)
- Febri Dwi Irawati, M.Si (FDI)
````[cite: 10]
