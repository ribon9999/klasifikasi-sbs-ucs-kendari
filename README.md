
# Klasifikasi Status Stop Buang Air Besar Sembarangan (SBS) dan Optimasi Rute Verifikasi Sanitarian Berbasis Uniform Cost Search

Proyek Final Mata Kuliah **Kecerdasan Buatan (`EEA63032`)**  
Program Studi Teknik Informatika, Fakultas Teknik, Universitas Halu Oleo, Kendari

- **Nama:** Laode Usman Rassya Rianta  
- **NIM:** `E1E125079`  
- **Dosen Pengampu:** Rizal Adi Saputra, S.T., M.Kom.  

---

## Ringkasan Sistem
Sistem ini mengintegrasikan **Machine Learning** (klasifikasi biner untuk skrining kandidat kelurahan yang memerlukan verifikasi lapangan) dengan **Uniform Cost Search (UCS)** (pencarian jalur terpendek berbasis bobot jarak Google Maps dalam km dari tiap Puskesmas).

### Komponen Utama
1. **Klasifikasi Machine Learning (`AdaBoost` vs `KNN`)**
   - **Data Latih:** Kabupaten Tanah Bumbu 2024 (`147` wilayah bersih dari `149` awal; `93` kelas `1` / SBS 100% dan `54` kelas `0` / `<100%` SBS).
   - **Pembagian Data:** *Stratified Split* 80:20 (`117` data latih, `30` data uji) dan validasi silang *5-Fold StratifiedKFold* (metrik utama: F1-Score kelas `0`).
   - **Fitur Input (4 Indikator Sanitasi):** `CTPS_Persen`, `PAMMRT_Persen`, `PSRT_Persen`, dan `PALDRT_Persen`.
2. **Penerapan Lintas Wilayah (Kota Kendari, Jan–Okt 2026)**
   - Diterapkan pada `65` kelurahan Kota Kendari (seluruhnya berstatus aktual SBS 100%).
   - **AdaBoost** lebih adaptif lintas wilayah (`90,77%` cocok; `6` kelurahan diprediksi kelas `0` sebagai kandidat verifikasi) dibanding **KNN** (`23,08%` cocok) akibat pergeseran distribusi fitur (*domain shift*), terutama pada `PSRT` (`+25,05%`) dan `PALDRT` (`+41,89%`).
3. **Optimasi Rute Verifikasi (Uniform Cost Search / UCS)**
   - **Graf 1 — Puskesmas Kemaraya (`3,55 km`):** `Puskesmas Kemaraya -> Lahundape (0,55 km)` & `Puskesmas Kemaraya -> Kemaraya (1,40 km) -> Watu-Watu (1,60 km)`.
   - **Graf 2 — Puskesmas Poasia (`5,70 km`):** `Puskesmas Poasia -> Anduonohu (2,10 km)` & `Anggoeya (3,60 km)`.
   - **Graf 3 — Puskesmas Abeli (`1,70 km`):** `Puskesmas Abeli -> Lapulu (1,70 km)`.
   - **Total Akumulasi Tiga Graf Terpisah:** **`10,95 km`**.
4. **Antarmuka Interaktif (`Gradio`)**
   - **Tab 1:** Evaluasi dan pengecekan rute UCS pada `65` kelurahan Kota Kendari.
   - **Tab 2:** Simulasi input baru secara *real-time* (4 *slider* indikator, pemilih algoritma, dan graf wilayah Puskesmas).
5. **Etika, Privasi, dan SDGs**
   - Mendukung **SDG 6.2** (akses sanitasi layak dan penghentian praktik BABS).
   - Menggunakan data agregat tingkat kelurahan tanpa identitas individu (patuh **UU PDP No. 27/2022**).
   - Hasil prediksi merupakan skrining awal yang tetap memerlukan verifikasi lapangan oleh petugas sanitarian.

---

## Ringkasan Hasil Evaluasi Internal (`n = 30`)

| Metrik (Kelas 0) | AdaBoost (`150 est, lr=1.0`) | KNN (`K=3, uniform`) |
| :--- | :---: | :---: |
| **Accuracy (Uji)** | 73,33% | **86,67%** |
| **Precision (Kelas 0)** | 61,54% | **88,89%** |
| **Recall (Kelas 0)** | 72,73% | 72,73% |
| **F1-Score (Kelas 0)** | 66,67% | **80,00%** |
| **F1 Cross-Validation (5-Fold)** | 0,5576 | **0,6551** |

---

## Struktur Repositori

```text
├── notebook/
│   └── Proyek_UAS_Klasifikasi_Status_SBS_Fixed.ipynb   # Notebook utama + aplikasi Gradio
├── data/
│   ├── Dataset_Model_SBS_TanahBumbu.xlsx
│   ├── SANITASI TOTAL Perkelurahan TAHUN 2026.xlsx
│   ├── AKSES SANITASI BULAN JANUARI SD OKTOBER TAHUN 2026.xlsx
│   └── LAPORAN RAKOR  JANUARI SD OKOBER 2026 dinkes.xlsx
├── docs/
│   ├── E1E125079_Laode_Usman_Rassya_Rianta_AI.docx     # Draft paper
│   └── Poster_UAS_KB_A1.pdf                            # Poster A1 (594 x 841 mm)
└── README.md
```

---

## Cara Menjalankan di Google Colab
1. Buka `notebook/Proyek_UAS_Klasifikasi_Status_SBS_Fixed.ipynb` di Google Colab.
2. Unggah file dataset `.xlsx` dari folder `data/` ke sesi Colab saat diminta.
3. Jalankan seluruh sel secara berurutan (*Run all*) hingga antarmuka **Gradio** muncul dengan tautan publik (`share=True`).

---

## Pernyataan Penggunaan AI (*AI Usage Declaration*)
Dalam penyusunan proyek ini, perangkat AI generatif digunakan secara terbatas sebagai asisten untuk membantu:
1. Perbaikan *bug* kode Python/NetworkX dan penyusunan antarmuka 2-tab Gradio pada notebook.
2. Perapian bahasa, penyusunan tata letak grafis, serta pembuatan aset visualisasi untuk poster A1.

Seluruh pengumpulan dataset resmi, perancangan eksperimen, validasi metrik model, penentuan bobot graf jarak Puskesmas, serta verifikasi akhir isi paper, kode, dan poster dilakukan dan dipertanggungjawabkan sepenuhnya oleh penulis.
