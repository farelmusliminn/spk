# SPK Hybrid Entropy & MARCOS — Pemeringkatan Prioritas Pemantauan Risiko Kesehatan Ibu Hamil

Aplikasi web **Sistem Pendukung Keputusan (SPK)** berbasis sisi klien (*client-side*) yang mengintegrasikan metode pembobotan objektif **Shannon Entropy** dengan algoritma pemeringkatan kompromi **MARCOS** (*Measurement of Alternatives and Ranking according to Compromise Solution*). Aplikasi ini dirancang untuk memeringkatkan prioritas pemantauan risiko kesehatan ibu hamil berdasarkan 6 indikator klinis dari dataset **UCI Maternal Health Risk**.

---

## Fitur Utama

Aplikasi ini terdiri dari **4 halaman utama** yang saling terintegrasi secara *real-time*:

1. **Dashboard**
   - Menampilkan ringkasan KPI: total alternatif, jumlah kriteria (*6 Benefit*), pendekatan metode, dan alternatif prioritas tertinggi (#1).
   - Visualisasi 6 tahapan alur penelitian dan komputasi SPK.
   - Ringkasan grafik batang proporsi bobot kriteria (Entropy) dan tabel 5 prioritas pemantauan teratas (MARCOS).
2. **Data Alternatif & Preprocessing**
   - **CRUD Data Pasien**: Tambah data pasien baru (melalui form *inline* maupun *modal*), edit, dan hapus data alternatif secara langsung.
   - **Preprocessing Otomatis**: Pemeriksaan nilai kosong (*null*), pencatatan data duplikat (dipertahankan sesuai karakteristik observasi), pemisahan atribut deskriptif `RiskLevel`, serta konversi otomatis suhu tubuh dari Fahrenheit ($^\circ\text{F}$) ke Celsius ($^\circ\text{C}$).
   - **Impor & Ekspor CSV**: Mendukung impor dataset `.csv` dengan pilihan **Timpa (Replace)** atau **Gabungkan (Append)**, serta fitur *Backup Dataset* dan *Reset* ke data simulasi awal (122 baris).
   - **Pencarian, Filter & Paginasi**: Filter berdasarkan kategori `RiskLevel`, pencarian kode alternatif (`A1..Am`), dan paginasi 50 baris per halaman.
3. **Bobot Entropy**
   - Menampilkan tabel lengkap perhitungan pembobotan objektif untuk 6 kriteria: total kolom ($\sum x_{ij}$), nilai Entropy ($E_j$), derajat diversifikasi ($d_j$), bobot ($w_j$), dan persentase bobot.
   - Visualisasi proporsi bobot kriteria dan cuplikan matriks normalisasi Entropy ($p_{ij}$) untuk 25 alternatif pertama.
4. **Hasil MARCOS**
   - Menampilkan tabel Solusi Ideal ($AI$) dan Solusi Anti-Ideal ($AAI$) beserta nilai agregat terbobot ($S_{AI}$ dan $S_{AAI}$).
   - Tabel pemeringkatan lengkap mulai dari nilai $S_i$, $K_i^-$, $K_i^+$, $f(K_i^-)$, $f(K_i^+)$, hingga skor fungsi utilitas akhir $f(K_i)$.
   - Fitur **Ekspor Hasil SPK (.CSV)** untuk mengunduh seluruh hasil pemeringkatan.

---

## Kriteria & Atribut Dataset

Seluruh kriteria dimodelkan sebagai kriteria **Benefit** operasional (semakin tinggi nilai indikator, semakin tinggi prioritas pemantauan):

| Kode | Nama Kriteria | Atribut CSV | Satuan | Tipe |
| :---: | :--- | :--- | :---: | :---: |
| **C1** | Usia ibu hamil | `Age` | Tahun | Benefit |
| **C2** | Tekanan darah sistolik | `SystolicBP` | mmHg | Benefit |
| **C3** | Tekanan darah diastolik | `DiastolicBP` | mmHg | Benefit |
| **C4** | Kadar gula darah | `BS` | mmol/L | Benefit |
| **C5** | Suhu tubuh | `BodyTemp` | $^\circ\text{C}$ | Benefit |
| **C6** | Detak jantung | `HeartRate` | bpm | Benefit |

> **Catatan:** Atribut `RiskLevel` (`high risk`, `mid risk`, `low risk`, atau `unknown`) hanya digunakan sebagai informasi deskriptif dan **tidak diikutsertakan** dalam matriks keputusan SPK.

---

## Metodologi Matematis

### 1. Preprocessing Konversi Suhu
Jika data suhu tubuh (`BodyTemp`) dimasukkan dalam satuan Fahrenheit ($> 50$), sistem otomatis mengonversinya ke Celsius:
$$T_C = (T_F - 32) \times \frac{5}{9}$$

### 2. Pembobotan Objektif (Shannon Entropy)
- **Normalisasi Matriks:**
  $$p_{ij} = \frac{x_{ij}}{\sum_{i=1}^{m} x_{ij}}$$
- **Nilai Entropy:**
  $$E_j = -\frac{1}{\ln(m)} \sum_{i=1}^{m} p_{ij} \ln(p_{ij})$$
- **Derajat Diversifikasi:**
  $$d_j = 1 - E_j$$
- **Bobot Kriteria:**
  $$w_j = \frac{d_j}{\sum_{j=1}^{n} d_j}$$

### 3. Pemeringkatan Kompromi (MARCOS)
- **Solusi Ideal ($AI$) & Anti-Ideal ($AAI$)** untuk kriteria Benefit:
  $$AI_j = \max_i (x_{ij}), \quad AAI_j = \min_i (x_{ij})$$
- **Normalisasi & Agregat Terbobot ($S_i$):**
  $$n_{ij} = \frac{x_{ij}}{AI_j}, \quad S_i = \sum_{j=1}^{n} n_{ij} \cdot w_j$$
- **Derajat Utilitas:**
  $$K_i^- = \frac{S_i}{S_{AAI}}, \quad K_i^+ = \frac{S_i}{S_{AI}}$$
- **Fungsi Utilitas terhadap Ideal & Anti-Ideal:**
  $$f(K_i^-) = \frac{K_i^+}{K_i^+ + K_i^-}, \quad f(K_i^+) = \frac{K_i^-}{K_i^+ + K_i^-}$$
- **Fungsi Utilitas Akhir ($f(K_i)$):**
  $$f(K_i) = \frac{K_i^+ + K_i^-}{1 + \frac{1 - f(K_i^+)}{f(K_i^+)} + \frac{1 - f(K_i^-)}{f(K_i^-)}}$$

Alternatif diurutkan dari nilai $f(K_i)$ **tertinggi ke terendah**.

---

## Teknologi yang Digunakan

- **HTML5** (Arsitektur *single-file*, tanpa perlu instalasi server atau *build tools*)
- **Tailwind CSS** (via CDN) & **Google Fonts (Inter)**
- **Vanilla JavaScript (ES6+)** untuk seluruh mesin komputasi Entropy–MARCOS dan manipulasi DOM
- **Web Storage API (`localStorage`)** untuk penyimpanan data permanen di peramban pengguna

---

## Cara Menjalankan Aplikasi

1. Unduh atau salin file `spk_hybrid_entropy_marcos_ibu_hamil.html`.
2. Buka file tersebut langsung menggunakan peramban web modern (Chrome, Edge, Firefox, atau Safari).
3. Pastikan perangkat terhubung ke internet pada saat memuat halaman agar *styling* Tailwind CSS dan font Inter dapat dimuat dari CDN.
4. Secara *default*, aplikasi akan memuat **122 baris data simulasi representatif**. Anda dapat mengunggah dataset UCI `Maternal Health Risk Data Set.csv` melalui tombol **Impor CSV Dataset** di sidebar atau halaman Dashboard.

### Format CSV yang Didukung
File `.csv` dapat menggunakan pemisah koma (`,`) atau titik koma (`;`) dengan urutan kolom sebagai berikut:
```csv
Age,SystolicBP,DiastolicBP,BS,BodyTemp,HeartRate,RiskLevel
35,140,90,15.0,98.0,77,high risk
29,130,70,8.0,98.0,78,mid risk
23,90,60,7.01,98.0,76,low risk
```

---

## Batasan & Disclaimer

Aplikasi ini merupakan implementasi matematis **Sistem Pendukung Keputusan** untuk keperluan penelitian dan pemeringkatan prioritas pemantauan risiko kesehatan ibu hamil. Hasil pemeringkatan **bukan merupakan pengganti diagnosis, konsultasi, maupun rekomendasi tindakan medis klinis** dari tenaga kesehatan profesional.
