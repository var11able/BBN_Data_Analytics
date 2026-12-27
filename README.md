# BBN Data Analytics

## Final Project for Big Data Analytics

**2602202021 - Alvin Ariyanto Putra**  
**2602181004 - Ishvara Pranidhana Lakshmana**

Dalam project ini, kami menganalisis data penjualan *Bakso Bakar Nyonya* selama bulan September. Analisis ini bertujuan untuk memberikan wawasan mengenai pola konsumsi, preferensi pelanggan, dan tren pasar yang dapat digunakan untuk meningkatkan kinerja bisnis.

> **Diperbarui Desember 2026.** Analisis tugas kuliah tahun 2024 diperiksa ulang oleh Ishvara, dan beberapa kesimpulannya dikoreksi. Lihat [Perubahan dari versi 2024](#perubahan-dari-versi-2024).

| Notebook | Isi |
| --- | --- |
| [`BBN_Big_Data_analysis_v2.ipynb`](BBN_Big_Data_analysis_v2.ipynb) | Versi terbaru, membaca data mentah langsung |
| [`BBN_Big_Data_analysis.ipynb`](BBN_Big_Data_analysis.ipynb) | Versi asli 2024, disimpan sebagai pembanding |

---

### Hasil Utama

Data mencakup 850 baris produk dari 196 struk, pada 24 hari transaksi antara 2 dan 30 September 2024. Total omzetnya Rp12.478.000.

- **Produk terlaris** (harga normal): Es Teh 129, Pentol 111, Kentang Goreng 77, Bakso Nyonya 48, dan Teh 37.
- **Kategori terbesar** adalah Minuman, dengan 36,0% dari jumlah item dan 27,3% dari omzet. Bakso menyumbang 10,5% dari jumlah item dan 14,9% dari omzet.
- **Jam paling ramai** adalah pukul 21, dengan omzet Rp1.480.000. Sekitar 61% omzet harga normal terjadi antara pukul 18.00 dan 22.59.
- **Pesanan nego** hanya 7 dari 196 struk, tetapi menyumbang 21,5% omzet.

---

### Perubahan dari Versi 2024

#### Kesimpulan yang dikoreksi

| Tertulis di versi 2024 | Menurut data |
| --- | --- |
| Bakso bakar menyumbang 40% penjualan | Seluruh kategori Bakso hanya 10,5% dari jumlah item dan 14,9% dari omzet |
| Rata-rata 150 porsi terjual pada akhir pekan | Rata-rata 53 item per hari pada akhir pekan. Hari paling ramai hanya 109 item, pada Senin 30 September |
| Penjualan bulan depan diprediksi meningkat | Belum bisa disimpulkan, karena datanya hanya 24 hari |
| Regresi memberikan prediksi pendapatan yang akurat | Hampir sama dengan menebak rata-rata |

#### Hasil yang berubah

| Hasil | Versi 2024 | Versi baru |
| --- | --- | --- |
| Jam paling ramai | Pukul 00, Rp1.602.000 | Pukul 21, Rp1.480.000 |
| Produk terlaris ke-5 | Reguler, 40 | Teh, 37 |
| RMSE regresi linear | 19.148 | 9.815 |
| RMSE regresi polinomial | 17.283 | 9.805 |
| RMSE tebakan rata-rata | 20.316, tidak ditampilkan | 9.826 |

RMSE turun terutama karena pesanan nego yang besar dikeluarkan, bukan karena modelnya lebih baik.

#### Perbaikan di notebook

- **Sumber data:** membaca data mentah dari kasir dan merapikannya di notebook, bukan memakai file yang dirapikan manual.
- **Harga nego:** 21 baris nego dipisahkan. Pukul 00 sebelumnya terlihat paling ramai hanya karena dua pesanan nego.
- **Tanggal:** hari dan bulan tidak lagi tertukar. Sebelumnya 2 September terbaca sebagai 9 Februari.
- **Produk:** dikelompokkan berdasarkan kategori dan nama, karena Nyonya ada di dua kategori dengan harga berbeda.
- **Regresi:** dibandingkan dengan tebakan rata-rata, supaya terlihat apakah modelnya berguna.
- **Forecasting:** dipersingkat dari 30 menjadi 7 hari.
- **Grafik kategori:** diagram lingkaran diganti diagram batang yang berurutan.
- **Privasi:** nama kasir tidak lagi muncul di hasil notebook baru.

---

### Potensi Pasar dan Ketersediaan Data

1. **Potensi Pasar yang Besar**  
   Bakso merupakan makanan favorit masyarakat Indonesia lintas generasi. Hal ini mengindikasikan adanya pasar yang luas dan permintaan yang stabil untuk produk *Bakso Bakar Nyonya*.

2. **Ketersediaan Data yang Lengkap**  
   UMKM *Bakso Bakar Nyonya* memiliki catatan data penjualan dan operasional yang terstruktur, memungkinkan kami melakukan analisis yang mendalam dan akurat.

3. **Relevansi dengan Konsep Big Data Analytics for Business**  
   Melalui analisis data penjualan *Bakso Bakar Nyonya*, kami dapat mengidentifikasi pola konsumsi, preferensi pelanggan, serta tren pasar yang relevan untuk mendukung pengambilan keputusan bisnis berbasis data.

---

### Langkah Analisis

Gambar di bagian ini berasal dari versi 2024.

#### 1. Pre-Processing Data
- **Membersihkan Kolom/Data Kosong**: Menghapus atau melengkapi data yang tidak valid atau kosong untuk memastikan kualitas data.
- **Menyeleksi Data yang Penting**: Memilih fitur atau kolom yang relevan untuk proses analisis dan prediksi.

#### 2. Model Algoritma

**Regresi Linear**  
- **Definisi**: Model ini digunakan untuk memprediksi total satu baris produk di struk berdasarkan jam transaksi, dengan asumsi bahwa hubungannya linier.
- **Hasil**: RMSE 9.815, hampir sama dengan tebakan rata-rata (9.826). Jam transaksi hampir tidak membantu memprediksi nilai penjualan.
- **Alasan Memilih**:  
  - *Simplicity*: Mudah dipahami dan diinterpretasikan.
  - *Hubungan Linier*: Efektif untuk data yang memiliki hubungan linier.
  - *Pembanding Awal*: Menjadi dasar untuk menilai model yang lebih kompleks.

![image](https://github.com/user-attachments/assets/12bc55d6-3ecb-4d61-94ab-6e8c477db12f)


**Regresi Polinomial**  
- **Definisi**: Model ini digunakan untuk menangkap pola data dengan fluktuasi yang lebih kompleks dibandingkan regresi linear, menggunakan jam untuk memprediksi total satu baris produk.
- **Hasil**: RMSE 9.805, juga hampir sama dengan tebakan rata-rata. Kurva yang lebih kompleks tidak memberi peningkatan berarti.
- **Alasan Memilih**:  
  - *Fleksibilitas*: Dapat menangkap hubungan non-linier dalam data.
  - *Visualisasi yang Jelas*: Memudahkan interpretasi hasil melalui kurva prediksi.

![image](https://github.com/user-attachments/assets/f5653348-be19-4c92-966e-0a450e156bf5)


**Forecasting**  
- **Definisi**: Model ini digunakan untuk menganalisis data penjualan dan memperkirakan penjualan harian menggunakan metode deret waktu (Prophet).
- **Aplikasi**: Memproyeksikan jumlah item terjual selama 7 hari ke depan, termasuk batas atas dan bawah prediksi.
- **Keterbatasan**: Datanya hanya 24 hari, dan sebagian batas bawah prediksinya negatif, padahal penjualan tidak mungkin negatif. Hasilnya adalah latihan metode, bukan dasar keputusan bisnis.
- **Alasan Memilih**:  
  - *Analisis Tren*: Mempelajari cara membaca tren dari data historis.
  - *Metode Deret Waktu*: Dapat menangkap pola mingguan dalam data.

![image](https://github.com/user-attachments/assets/5256e06d-b335-444d-9067-a346fa4cedc2)


---

### Visualisasi Data (Versi 2024)

Grafik berikut dibuat dari analisis 2024, yang masih mencampur pesanan nego dengan penjualan biasa. Grafik terbaru ada di [`BBN_Big_Data_analysis_v2.ipynb`](BBN_Big_Data_analysis_v2.ipynb).

1. **Grafik Model Regresi Linear**  
   ![image](https://github.com/user-attachments/assets/4d178158-f891-4139-98e0-4221a99ab017)


2. **Grafik Model Regresi Polinomial**  
   ![image](https://github.com/user-attachments/assets/d69b8ff3-5bcd-427a-9508-6dfddfcd4518)


3. **Grafik Model Forecasting**  
   ![image](https://github.com/user-attachments/assets/5f9531c6-d05a-423f-9423-a10850541a3b)


4. **Produk Paling Laris**  
   ![image](https://github.com/user-attachments/assets/c7e8c5f1-0fcb-4e35-880d-05d7629d8bd6)


5. **Penjualan Harian**  
   ![penjualanharian](https://github.com/user-attachments/assets/7102bcaf-123b-4ed2-bb75-6015c219c752)


6. **Penjualan Berdasarkan Jam**
   ![image](https://github.com/user-attachments/assets/d60fdbc2-fbc5-4de7-af6e-38cb07543420)


---

### Kesimpulan

Untuk harapannya proyek analisis ini bisa membantu Warung Bakso Bakar Nyonya memahami produk terlaris dan jam ramai. Data September 2024 menunjukkan bahwa Minuman adalah kategori terbesar, dan penjualan harga normal paling tinggi pada malam hari. Informasi ini bisa menjadi bahan pertimbangan untuk mengatur stok dan jam operasional.

Regresi dan forecasting belum cukup kuat untuk dijadikan dasar keputusan. Untuk itu, dibutuhkan data beberapa bulan.

Link PPT : https://www.canva.com/design/DAGY50qPbqM/LGCQljrGobuo3kD5pu_QxA/edit


