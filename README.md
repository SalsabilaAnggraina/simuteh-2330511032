# 🍃 SIMUTEH: Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra
> **Laporan Praktikum Berkelanjutan Pertemuan 1–12 Mata Kuliah Computer Vision**  
> **Program Studi Teknik Informatika, Fakultas Sains dan Teknologi, Universitas Muhammadiyah Sukabumi (TA 2026/2027)**

---

## 📌 Identitas Peneliti & Repositori
* **Nama Lengkap**: Salsabila Anggraina Putri
* **NIM / Kelas**: 2330511032 / Teknik Informatika 7A
* **SEED Dataset**: `1032`
* **Dosen Pengampu**: Asriyanik, M.T.
* **Tautan Repositori**: [https://github.com/SalsabilaAnggraina/simuteh-2330511032](https://github.com/SalsabilaAnggraina/simuteh-2330511032)
* **Release Tags**: `v0.1-praproses` $\rightarrow$ `v0.2-tepi` $\rightarrow$ `v0.3-morfologi` $\rightarrow$ `v0.4-segmentasi` $\rightarrow$ `v0.5-fitur` $\rightarrow$ `v0.6-geometri` $\rightarrow$ `v0.7-klasifikasi` $\rightarrow$ `v0.8-cnn`

---

## 📝 1. Pendahuluan & Formulasi Masalah

### 💡 Ringkasan Kasus & Problem Statement
Penyortiran manual pucuk daun teh di nampan oleh kelompok tani Kabupaten Sukabumi sering terkendala ketidakseragaman penilaian dan kelambatan akibat variasi cahaya lokasi serta gejala penyakit cacar daun (*Exobasidium vexans*). **SIMUTEH** dibangun sebagai sistem berbasis visi komputer yang menerima foto daun teh di atas nampan dan menghasilkan klasifikasi kelas mutu (**Sehat**, **Bercak Ringan**, **Bercak Berat**) serta jumlah, luas ($\text{mm}^2$), dan persentase luas bercak secara cepat, objektif, dan transparan tanpa mengesampingkan keputusan akhir petugas.

### 🎯 Alur Pipeline SIMUTEH (`v0.1` – `v0.8`)
1. **Akuisisi & Praproses (`P1–P4`, `v0.1-praproses`)**: Standardisasi jarak pemotretan, koreksi pencahayaan (*gamma* otomatis & CLAHE adaptif kanal V), serta penapisan derau (*median* $3\times3$) melalui `src/praproses.py`.
2. **Deteksi Tepi (`P5`, `v0.2-tepi`)**: Evaluasi gradien dan operator tepi (Sobel, Prewitt, LoG, Canny) serta perbaikan ambang adaptif berbasis persentil magnitudo.
3. **Morfologi & Analisis Bercak (`P6`, `v0.3-morfologi`)**: Pembersihan citra biner bercak dengan operasi morfologi (*opening* & *closing*), pelabelan komponen terhubung, pengukuran geometri ($\text{px}$ dan $\text{mm}^2$), penyaringan bercak palsu, dan klasifikasi awal melalui `src/bercak.py`.
4. **Segmentasi & Pemisahan Bercak (`P7`, `v0.4-segmentasi`)**: Pemisahan mask daun utuh (Otsu kanal S + morfologi + pengisian lubang) dan pemisahan bercak bertumpuk menggunakan *distance transform* dan algoritma **Watershed**.
5. **Ekstraksi & Seleksi Fitur (`P9`, `v0.5-fitur`)**: Ekstraksi 54 fitur (bentuk/Hu, warna HSV/R, tekstur GLCM & LBP, fitur bercak) dan seleksi menggunakan **rasio Fisher** menjadi 6 fitur terpilih yang tahan variasi cahaya.
6. **Transformasi Geometri & Penjajaran (`P10`, `v0.6-geometri`)**: Pelurusan perspektif nampan (homografi 4 titik), normalisasi orientasi daun (momen orde dua), dan penjajaran foto berkala untuk memantau bercak baru menggunakan **SIFT + uji rasio Lowe + RANSAC**.
7. **Klasifikasi Fitur Rekayasa (`P11`, `v0.7-klasifikasi`)**: Pelatihan dan penyetelan **KNN** serta **SVM** dengan validasi silang 5 lipatan pada 300 citra tahap 2 (pembagian berstrata 60/20/20) tanpa kebocoran data.
8. **CNN & Transfer Learning (`P12`, `v0.8-cnn`)**: Pelatihan **CNN sederhana** (dengan augmentasi data) dan **Transfer Learning MobileNetV2** (bekukan backbone lalu *fine-tuning*), dibandingkan secara adil dengan SVM P11 serta dijelaskan dengan **peta oklusi**.

---

## 📐 2. Syarat Pemotretan & Ruang Warna Terbaik (P1–P2)

* **Hasil Lembar Hitung Akuisisi**: Pemotretan ideal dilakukan pada jarak **$20 - 30\text{ cm}$** tegak lurus di atas nampan dengan resolusi kerja lebar **$640\text{ px}$** (pada jarak $200\text{ mm}$, skala konversi adalah **$1\text{ piksel} = 0{,}4375\text{ mm}$** atau $0{,}1914\text{ mm}^2$).
* **Kanal Warna Terpilih**: Kanal **Hue (H)** pada HSV dan **Blue (B)** memberikan Kontras Bercak (KB) tertinggi pada tahap awal, sedangkan **Kanal Red (R)** terpilih untuk deteksi tepi dan segmentasi bercak karena klorofil daun menyerap cahaya merah secara homogen (menekan kontras tulang daun) sementara bercak kecokelatan memantulkan merah dengan kuat.

---

## 📊 3. Perbaikan Citra & Penapisan Spasial (P3–P4)

* **Perbaikan Pencahayaan**: Penerapan koreksi *gamma* otomatis dan **CLAHE pada Kanal V** (HSV) secara adaptif saat indeks ketidakrataan cahaya $> 0{,}65$ efektif mengeliminasi gradien bayangan lokal tanpa menggeser warna asli daun.
* **Penapisan Derau**: Filter **Median $3 \times 3$** terpilih sebagai penapis paling seimbang karena cepat ($0{,}08\text{ ms}$) dan mampu meredam derau impuls tanpa mengerosi detail bercak kecil kelas ringan ($dI$ terjaga di $37{,}10$).

---

## ⚙️ 4. Evaluasi Integrasi Praproses Final (`v0.1-praproses`)

Rangkaian praproses dalam `src/praproses.py` dengan konfigurasi `hasil/param_praproses.json` berhasil menaikkan Kontras Bercak (KB) pada seluruh kondisi pencahayaan:

| Kondisi Cahaya | KB Sebelum | KB Sesudah | Perubahan (%) | Catatan Ringkas Analisis |
| :--- | :---: | :---: | :---: | :--- |
| **bayangan** | $1.31$ | $2.71$ | $+106.9\%$ | CLAHE kanal V mengeliminasi gradien bayangan secara adaptif. |
| **gelap** | $1.14$ | $2.12$ | $+86.0\%$ | Filter median $3\times3$ meredam derau sensor dan menaikkan KB. |
| **kontras_rendah** | $0.58$ | $1.96$ | **$+237.9\%$** | **Lonjakan Tertinggi**: Memunculkan kontras bercak yang semula tersamar ($KB < 1$). |
| **normal** | $1.97$ | $3.62$ | $+83.8\%$ | **KB Akhir Tertinggi**: Pemisahan tepi bercak dari daun sangat tegas. |
| **terang** | $1.71$ | $2.44$ | $+42.7\%$ | Meredam pantulan silau (*glare*), meski peningkatannya terbatas akibat saturasi piksel. |

---

## 🔍 5. Deteksi Tepi & Keputusan Arsitektur (P5 — `v0.2-tepi`)

Evaluasi kuantitatif pada 40 citra berbercak (dengan toleransi jarak 2 piksel terhadap tepi acuan) menghasilkan temuan utama berikut:
* **Operator & Kanal Terbaik**: **Canny (`30/90`, $\sigma=2{,}0$) pada Kanal R sesudah praproses** menghasilkan skor $F_1$ tertinggi dan menekan deteksi tepi palsu pada tulang daun sehat dibandingkan kanal Gray.
* **Perbaikan Ambang Otomatis (`canny_persentil`)**: Ambang otomatis berbasis median intensitas gagal pada citra kontras rendah karena nilai median intensitasnya tinggi sementara gradien tepinya lemah. Penggunaan persentil magnitudo gradien Sobel ($q=95$, rasio $0{,}4$) terbukti jauh lebih stabil lintas kondisi cahaya.
* **Keputusan Pemakaian Tepi**: Deteksi tepi Canny **tidak digunakan** untuk mengisi wilayah segmentasi bercak karena garis batas selebar 1 piksel berisiko terbuka (*open contour*) pada bercak samar dan memperlambat komputasi.

---

## 🧩 6. Morfologi, Segmentasi & Ekstraksi Fitur (P6–P9 — `v0.3` s.d. `v0.5`)

* **Morfologi (`P6`, `v0.3-morfologi`)**: Kombinasi *opening* dan *closing* dengan *structuring element* **Elips $5\times5$** serta penyaringan komponen terhubung (`luas_min >= 40 px`, `bulat_min >= 0.3`, `rasio_maks <= 2.2`) efektif membuang potongan tulang daun dan derau.
* **Segmentasi & Watershed (`P7`, `v0.4-segmentasi`)**: Mask daun dirapikan dengan *opening* ($7\times7$), *closing* ($15\times15$), pengambilan komponen terbesar, dan `cv2.floodFill` untuk menutup lubang akibat bercak di dalam daun. Bercak yang bertumpuk dipisahkan menggunakan `distanceTransform` dan **Watershed** (`jarak_min = 7 px`).
* **Seleksi Fitur (`P9`, `v0.5-fitur`)**: Dari 54 fitur skalar yang diekstrak (bentuk, momen Hu, warna HSV/R, GLCM, LBP, dan fitur bercak), dipilih **6 fitur terbaik** berdasarkan **rasio Fisher** tertinggi yang tahan terhadap variasi pencahayaan: `persen_bercak`, `jumlah_bercak`, `persen_kuning`, `rerata_luas_bercak`, `simpang_H`, dan `simpang_R`.

---

## 📐 7. Transformasi Geometri & Penjajaran Citra (P10 — `v0.6-geometri`)

* **Pelurusan Perspektif Nampan**: Menggunakan homografi 4 titik ke ukuran $640\times480$. Pada kondisi **bayangan**, ambang global Otsu kanal V gagal mendeteksi sisi nampan yang gelap sehingga diperbaiki dengan gabungan `adaptiveThreshold` dan deteksi tepi `Canny`.
* **Normalisasi Orientasi**: Daun diputar mendatar berdasarkan sudut momen orde dua ($\mu_{20}, \mu_{02}, \mu_{11}$) sebelum ekstraksi fitur peka arah seperti HOG.
* **Penjajaran Foto Berkala**: Penjajaran foto minggu ke-1 dan minggu ke-2 menggunakan **SIFT + uji rasio Lowe (`0,75`) + RANSAC (`5 px`)** dengan bantuan pola acuan di sudut nampan dan syarat mutu (`inlier_min`, `rasio_inlier_min`) untuk mendeteksi bercak baru secara akurat.

---

## 🤖 8. Klasifikasi Citra: Fitur Rekayasa vs CNN (P11–P12 — `v0.7` & `v0.8`)

* **Klasifikasi Fitur Rekayasa (`P11`, `v0.7-klasifikasi`)**: Evaluasi menggunakan pembagian berstrata 60/20/20 (180 latih, 60 validasi, 60 uji) dari 300 citra tahap 2 serta uji terpisah pada 60 citra P1–P10. **SVM (RBF)** dengan `StandardScaler` di dalam `Pipeline` (untuk mencegah kebocoran data) dan penyetelan `GridSearchCV` menghasilkan kinerja tinggi dan stabil.
* **CNN & Transfer Learning (`P12`, `v0.8-cnn`)**:
  * Daun dipotong mengikuti kotak pembatas segmentasi P7 ke ukuran $128\times128\times3$ agar bercak kecil kelas ringan tidak hilang saat pengecilan citra.
  * **Augmentasi** (cermin horizontal/vertikal, rotasi kecil, zoom kecil) menekan *overfitting* pada CNN sederhana dari awal.
  * **Transfer Learning MobileNetV2** (tahap 1 bekukan *backbone*, tahap 2 *fine-tuning* 30 lapisan atas dengan `lr = 1e-5`) unggul pada dataset terbatas dan diverifikasi transparansinya menggunakan **peta oklusi**.

---

## 💻 9. Cara Menggunakan Modul `analisis_daun`

Pastikan direktori kerja berada di folder `notebook/` atau tambahkan jalur `src/` ke `sys.path`:

```python
import sys
import json
sys.path.append("src")

from utils_cv import baca
from praproses import praproses
from bercak import analisis_daun

img = baca("data/sintetis/citra/teh_041.png")
param_pra = json.load(open("hasil/param_praproses.json"))
param_bercak = json.load(open("hasil/param_bercak.json"))

img_bersih = praproses(img, param_pra)
hasil = analisis_daun(img_bersih, param_bercak)

print(f"Kelas Mutu    : {hasil['kelas']}")
print(f"Jumlah Bercak : {hasil['jumlah_bercak']} bercak")
print(f"Persen Bercak : {hasil['persen_bercak']}%")
```

---

## 📁 10. Struktur Repositori

```text
simuteh-2330511032/
├── data/
│   └── sintetis/                                  # Dataset sintetis (tidak diunggah ke GitHub)
├── hasil/                                         # Parameter JSON, tabel evaluasi CSV, grafik & model
├── laporan/                                       # Berkas Laporan PDF & Slide Presentasi PPTX
├── notebook/
│   ├── B1_lingkungan.ipynb .. B5_praproses.ipynb  # Notebook eksperimen P1–P4
│   ├── P5_tepi.ipynb & P6_morfologi.ipynb         # Notebook praktikum P5–P6
│   ├── Praktikum_P7_Segmentasi_SIMUTEH.ipynb      # Praktikum P7 (v0.4-segmentasi)
│   ├── Praktikum_P9_Fitur_SIMUTEH.ipynb           # Praktikum P9 (v0.5-fitur)
│   ├── Praktikum_P10_Geometri_SIMUTEH.ipynb       # Praktikum P10 (v0.6-geometri)
│   ├── Praktikum_P11_Klasifikasi_SIMUTEH.ipynb    # Praktikum P11 (v0.7-klasifikasi)
│   └── Praktikum_P12_CNN_SIMUTEH.ipynb            # Praktikum P12 (v0.8-cnn)
├── src/                                           # Modul Python (praproses.py, bercak.py, dll.)
├── README.md
└── requirements.txt
```
