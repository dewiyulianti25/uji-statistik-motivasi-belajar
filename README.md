# Uji Statistik: Perbandingan Motivasi Belajar Matematika Berdasarkan Gaya Belajar

Analisis statistik data kuesioner motivasi belajar matematika siswa kelas X SMA Berpinter Malang berdasarkan gaya belajar (kinestetik, visual, audio, autodidak). Analisis dilakukan dengan SPSS.

## Data
- Responden: 60 siswa (4 kelompok gaya belajar, masing-masing 15 siswa)
- Instrumen: kuesioner motivasi belajar 10 butir

## Metode
1. Uji validitas dan reliabilitas (Corrected Item-Total Correlation, Cronbach's Alpha)
2. Transformasi ordinal ke interval (Method of Successive Interval / MSI)
3. Statistik deskriptif per kelompok
4. Uji normalitas (Shapiro-Wilk)
5. Uji homogenitas (Levene)
6. Uji Kruskal-Wallis dan uji lanjut pairwise (Dunn, koreksi Bonferroni)

## Hasil Utama
- 5 dari 10 butir valid (b3, b5, b6, b7, b8); Cronbach's Alpha = 0,650
- Kelompok audio tidak berdistribusi normal (Shapiro-Wilk p = 0,003); varians homogen (Levene p = 0,412)
- Terdapat perbedaan motivasi belajar yang signifikan antar gaya belajar: H(3) = 14,445; p = 0,002; ε² = 0,245
- Uji lanjut: perbedaan signifikan hanya antara visual dan autodidak (p adj. = 0,002)
- Motivasi tertinggi pada autodidak, terendah pada visual
  
![Grafik rata-rata motivasi belajar per gaya belajar](grafik_motivasi_gaya_belajar.png)

## Isi Repo
| File | Keterangan |
| --- | --- |
| `laporan_uji_statistik.docx` | Laporan lengkap |
| `dataset_MSI.xlsx` | Data dan perhitungan MSI |
| `dataset_uji_validitas_reliabilitas.sav` | Data SPSS untuk uji validitas dan reliabilitas |
| `dataset_uji_normalitas.sav` | Data SPSS untuk uji normalitas dan uji lanjutan |
| `output_uji_statistik.spv` | Output SPSS |

## Penulis
Dewi Yulianti
