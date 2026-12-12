# Deteksi fraud transaksi perbankan dengan Decision Tree

**Tugas 2 Big Data · S1 Teknik Informatika · Universitas Pelita Bangsa**

Proyek ini menggabungkan analisis graf rekening–merchant dan klasifikasi transaksi untuk menjawab satu pertanyaan utama. Berapa banyak transaksi fraud yang dapat dikenali model ketika diuji pada transaksi yang lebih baru?

**Model mendeteksi 120 dari 546 transaksi fraud** pada data uji. Dari 218 peringatan yang dihasilkan, 98 merupakan alarm palsu. Sebanyak 426 kasus fraud terlewat.

[Notebook Python](./Tugas_2_Decision_Tree_Drive.ipynb) · [Laporan Word](./Laporan_Tugas_2_Big_Data.docx) · [Dataset di Google Drive](https://drive.google.com/file/d/1HW4U_aUNl_x5q8DvV8okfNbSw8P5ogNF/view)

## Menjalankan analisis di Google Colab

1. Unduh [Tugas_2_Decision_Tree_Drive.ipynb](./Tugas_2_Decision_Tree_Drive.ipynb) dari repositori ini.
2. Buka [Google Colab](https://colab.research.google.com/), lalu pilih **File → Upload notebook**.
3. Pilih file notebook dan jalankan **Runtime → Run all**.
4. Periksa keluaran sel pertama. Dataset asli berisi 5.389 transaksi. Sel berikutnya menampilkan graf, peringkat merchant, pohon keputusan, dan hasil evaluasi.

Notebook menggunakan Python, pandas, NumPy, SciPy, Matplotlib, scikit-learn, dan gdown. Sel pertama mengunduh CSV langsung dari Google Drive sebagai `transaksi.csv`. Jika unduhan gagal, periksa akses ke tautan dataset. Jika muncul `ModuleNotFoundError` untuk gdown, jalankan `%pip install -q gdown` di sel baru sebelum menjalankan ulang notebook.

## Dataset dan pembagian waktu

File `Banking_Transactions_USA_2023_2024.csv` memuat transaksi dari 21 Januari 2023 hingga 20 Januari 2025. Kolom target `Fraud_Flag` bernilai `Yes` untuk fraud dan `No` untuk transaksi normal. Notebook mengganti nomor rekening dengan kode unik dan mengurutkan transaksi menurut waktu.

| Kelompok | Normal | Fraud | Total |
|---|---:|---:|---:|
| Latih, 80% paling awal | 2.200 | 2.111 | 4.311 |
| Uji, 20% paling akhir | 532 | 546 | 1.078 |
| **Seluruh transaksi** | **2.732** | **2.657** | **5.389** |

Pengujian dimulai pada 28 Agustus 2024 pukul 02.38.04. Pembagian ini menguji kemampuan model mengenali fraud pada transaksi yang terjadi setelah periode pelatihan.

## Analisis graf dan pemodelan

Graf berarah menghubungkan 5.389 rekening dengan 4.880 merchant melalui 5.389 transaksi. Setiap panah mewakili satu transaksi dari rekening ke merchant. Nama merchant yang sama dianggap mewakili satu entitas.

- **PageRank** menggunakan faktor redaman 0,85 untuk menggambarkan keterhubungan selama seluruh periode. Smith LLC dan Smith PLC menempati peringkat teratas dengan masing-masing 10 rekening. Setiap rekening hanya muncul sekali sehingga peringkat merchant mengikuti jumlah rekening yang terhubung. Skor tinggi saja belum membuktikan fraud.
- **Fitur graf** `Degree_sebelumnya` menghitung transaksi yang terjadi di merchant yang sama sebelum transaksi saat ini. Model menggunakan riwayat ini tanpa melihat label fraud atau transaksi masa depan. PageRank seluruh periode hanya digunakan untuk deskripsi.
- **Fitur lain** meliputi nominal, jenis dan kategori transaksi, kota, metode pembayaran, usia dan pendapatan nasabah, jam, serta hari dalam minggu. Kolom indikator untuk kategori data uji mengikuti kolom data latih.

Notebook melatih `DecisionTreeClassifier` dengan `criterion="gini"`, `max_depth=5`, `min_samples_leaf=30`, dan `random_state=42`. Pohon yang terbentuk memiliki kedalaman 5 dan 23 daun.

## Hasil pengujian

### Confusion matrix

Baris menunjukkan kelas aktual dan kolom menunjukkan prediksi model.

| Kelas aktual | Prediksi normal | Prediksi fraud | Total |
|---|---:|---:|---:|
| Normal | 434 (TN) | 98 (FP) | 532 |
| Fraud | 426 (FN) | **120 (TP)** | 546 |
| **Total** | **860** | **218** | **1.078** |

### Kinerja model

| Metrik | Hasil | Cara membaca |
|---|---:|---|
| Akurasi | 51,39% | Model mengklasifikasikan 554 dari 1.078 transaksi dengan benar. |
| Precision fraud | 55,05% | Dari 218 peringatan, 120 merupakan fraud. |
| Recall fraud | 21,98% | Dari 546 kasus fraud, model menemukan 120. |
| F1-score fraud | 31,41% | Rata-rata harmonik precision dan recall untuk kelas fraud. |

## Kesimpulan dan pengembangan

Jika seluruh transaksi diprediksi normal, akurasinya mencapai 49,35%. Decision Tree meningkatkan akurasi sebesar 2,04 poin persentase, tetapi masih melewatkan hampir empat dari lima kasus fraud. Model ini belum memadai sebagai satu-satunya alat penyaring fraud.

Hanya 327 merchant yang terhubung dengan lebih dari satu rekening. Riwayat merchant tersedia untuk 509 transaksi, sedangkan riwayat berulang per rekening tidak tersedia. Pengembangan berikutnya dapat menggunakan transaksi berulang untuk mengukur perubahan nominal dan frekuensi per rekening. Data validasi terpisah juga dapat digunakan untuk menguji bagaimana perubahan ambang peringatan memengaruhi jumlah fraud terdeteksi dan alarm palsu.
