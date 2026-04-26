# Responsi Sistem Cerdas — Implementasi Chapter 2

> **Nama:** [Nama Mahasiswa]  
> **NIM:** [NIM]  
> **Kelas:** [Kelas]  
> **Mata Kuliah:** Sistem Cerdas  

---

## Daftar Isi

1. [Gambaran Umum](#gambaran-umum)
2. [Sistem 1 — Fuzzy: StudyReady](#sistem-1--fuzzy-studyready)
3. [Sistem 2 — Pakar: PhoneMD](#sistem-2--pakar-phonemd)
4. [Cara Menjalankan](#cara-menjalankan)
5. [Struktur File](#struktur-file)

---

## Gambaran Umum

Repositori ini berisi dua sistem berbasis kecerdasan buatan yang dibangun sebagai implementasi Chapter 2 responsi Sistem Cerdas. Kedua sistem diimplementasikan dalam bentuk **web statis (HTML/CSS/JavaScript)** dan dapat dijalankan langsung di browser tanpa instalasi tambahan.

| # | Sistem | Metode | Topik |
|---|--------|--------|-------|
| 1 | **StudyReady** | Fuzzy Logic (Mamdani) | Penilaian Tingkat Kesiapan Belajar Mahasiswa |
| 2 | **PhoneMD** | Sistem Pakar (Forward Chaining) | Diagnosis Kerusakan Smartphone |

---

## Sistem 1 — Fuzzy: StudyReady

### Deskripsi
Sistem penilaian tingkat kesiapan belajar mahasiswa menggunakan **logika fuzzy metode Mamdani**. Sistem menganalisis 4 faktor utama yang mempengaruhi efektivitas belajar dan menghasilkan nilai kesiapan beserta rekomendasi.

### Variabel Input

| Variabel | Rentang | Himpunan Fuzzy |
|----------|---------|----------------|
| Durasi Tidur | 0 – 12 jam | Kurang, Cukup, Lebih |
| Tingkat Stres | 0 – 10 | Rendah, Sedang, Tinggi |
| Waktu Belajar | 0 – 10 jam | Sedikit, Sedang, Banyak |
| Kehadiran Kuliah | 0 – 100% | Rendah, Sedang, Tinggi |

### Variabel Output

| Output | Rentang Nilai | Deskripsi |
|--------|---------------|-----------|
| Tidak Siap | 0 – 25 | Kondisi sangat tidak ideal untuk belajar |
| Kurang Siap | 25 – 50 | Perlu perbaikan beberapa faktor |
| Cukup Siap | 50 – 75 | Kondisi lumayan, bisa ditingkatkan |
| Siap | 75 – 100 | Kondisi optimal untuk belajar |

### Fungsi Keanggotaan
- **Trapesium** — untuk himpunan di ujung rentang (misal: Tidur Kurang, Stres Tinggi)
- **Segitiga** — untuk himpunan di tengah rentang (misal: Tidur Cukup, Stres Sedang)

### Rule Base
Sistem menggunakan **16 aturan fuzzy (IF-THEN)**, contoh:

```
IF tidur = kurang                           THEN kesiapan = tidak_siap
IF stres = tinggi                           THEN kesiapan = tidak_siap
IF belajar = sedikit AND stres = tinggi     THEN kesiapan = tidak_siap
IF hadir = rendah AND belajar = sedikit     THEN kesiapan = kurang_siap
IF tidur = cukup AND stres = sedang         THEN kesiapan = cukup_siap
IF tidur = cukup AND stres = rendah AND belajar = banyak  THEN kesiapan = siap
IF hadir = tinggi AND belajar = banyak      THEN kesiapan = siap
```

### Proses Inferensi
1. **Fuzzifikasi** — nilai crisp input dikonversi ke derajat keanggotaan
2. **Evaluasi Rule** — setiap rule dievaluasi dengan operator MIN (AND)
3. **Agregasi** — output per kategori diambil nilai MAX
4. **Defuzzifikasi** — metode **Centroid (Center of Gravity)** menghasilkan nilai crisp output

### Fitur Antarmuka
- Slider interaktif untuk 4 variabel input
- Gauge visual output nilai crisp
- Bar derajat keanggotaan output
- Analisis per faktor
- Jejak inferensi lengkap (fuzzifikasi → agregasi → defuzzifikasi)

---

## Sistem 2 — Pakar: PhoneMD

### Deskripsi
Sistem pakar berbasis **Forward Chaining** untuk mendiagnosis kerusakan smartphone. Sistem mengajukan serangkaian pertanyaan terstruktur berdasarkan gejala yang dialami pengguna, kemudian menyimpulkan diagnosis beserta rekomendasi penanganan.

### Basis Pengetahuan

Sistem mencakup **6 kategori kerusakan** dengan total **30+ diagnosis** dan **50+ aturan**:

| Kategori | Contoh Diagnosis |
|----------|-----------------|
| Layar / Display | Backlight mati, LCD rusak, Ghost touch, Digitizer rusak |
| Baterai / Daya | Baterai aus, Baterai kembung, Port charging rusak |
| Kamera | Lensa kotor, OIS rusak, Modul kamera mati |
| Audio / Speaker | Speaker rusak, Mikrofon mati, Jack audio kotor |
| Jaringan / Sinyal | Antena lemah, Modem baseband, Slot SIM rusak |
| Performa / Sistem | Storage penuh, RAM kurang, Overheating |

### Mekanisme Forward Chaining

```
[Fakta Awal: Gejala Pengguna]
        ↓
[Cocokkan dengan Rule Basis]
        ↓
[Hasilkan Fakta Baru (Sub-gejala)]
        ↓
[Ulangi hingga Hipotesis Terbukti]
        ↓
[Output: Diagnosis + Rekomendasi]
```

### Struktur Aturan (Contoh)

```
IF komponen = layar
  AND layar_hitam = ya
  AND ponsel_masih_berfungsi = ya
THEN diagnosis = kerusakan_backlight [CF: 82%]

IF komponen = baterai
  AND casing_terangkat = ya
THEN diagnosis = baterai_kembung [CF: 99%] ⚠️ BERBAHAYA
```

### Output Diagnosis

Setiap diagnosis menghasilkan:
- **Judul kerusakan** beserta tingkat kepercayaan (Confidence Factor)
- **Tingkat keparahan**: Ringan / Sedang / Parah
- **Penjelasan teknis** penyebab kerusakan
- **Rekomendasi bertingkat**: Gratis → Biaya Kecil → Biaya Besar
- **Jejak inferensi** alur penalaran sistem

### Fitur Antarmuka
- Navigasi berbasis pertanyaan (Q&A tree)
- Tombol kembali untuk koreksi jawaban
- Breadcrumb alur jawaban
- Progress bar diagnosa
- Disclaimer untuk penanganan profesional

---

## Cara Menjalankan

Kedua sistem adalah **web statis** — tidak memerlukan server, database, atau instalasi apapun.

### Metode 1 — Buka Langsung di Browser
```
1. Buka folder fuzzy-kesiapan-belajar/
2. Double-click index.html → terbuka di browser

1. Buka folder pakar-smartphone/
2. Double-click index.html → terbuka di browser
```

### Metode 2 — Live Server (VS Code)
```
1. Install ekstensi "Live Server" di VS Code
2. Klik kanan index.html → "Open with Live Server"
```

### Browser yang Didukung
- Google Chrome (disarankan)
- Mozilla Firefox
- Microsoft Edge
- Safari

> Tidak diperlukan koneksi internet — semua berjalan secara lokal.

---

## Struktur File

```
📦 responsi-sistem-cerdas/
├── 📄 README.md
│
├── 📁 fuzzy-kesiapan-belajar/
│   └── 📄 index.html          ← Sistem Fuzzy (self-contained)
│
└── 📁 pakar-smartphone/
    └── 📄 index.html          ← Sistem Pakar (self-contained)
```

Setiap `index.html` bersifat **self-contained** — HTML, CSS, dan JavaScript tergabung dalam satu file.

---

## Referensi

- Kusumadewi, S. & Purnomo, H. (2010). *Aplikasi Logika Fuzzy untuk Pendukung Keputusan*. Graha Ilmu.
- Russell, S. & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
- Turban, E. et al. (2005). *Decision Support Systems and Intelligent Systems*. Prentice Hall.
- Mamdani, E.H. (1974). Application of fuzzy algorithms for control of simple dynamic plant. *IEE Proceedings*, 121(12), 1585–1588.
