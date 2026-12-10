# personal-finance-dashboard
Personal Finance Dashboard  Analisis dan Visualisasi Data Transaksi Keuangan menggunakan Python.
# Personal Finance Dashboard

## Analisis dan Visualisasi Data Transaksi Keuangan

Personal Finance Dashboard merupakan proyek analisis dan visualisasi data transaksi keuangan menggunakan Python. Proyek ini bertujuan untuk memberikan gambaran mengenai kondisi keuangan melalui pengolahan data transaksi, analisis pemasukan dan pengeluaran, serta visualisasi data dalam bentuk dashboard interaktif.

Dashboard dikembangkan menggunakan Python dan Gradio sehingga pengguna dapat melihat ringkasan keuangan berdasarkan periode, kategori, dan jenis transaksi.

## 1. Dataset

Dataset yang digunakan adalah **Personal Finance Dataset** yang diperoleh dari Kaggle.

Dataset berisi informasi transaksi keuangan dengan beberapa variabel, yaitu:

- Date: Tanggal transaksi.
- Description: Keterangan transaksi.
- Amount: Nominal transaksi.
- Transaction Type: Jenis transaksi (credit dan debit).
- Category: Kategori transaksi.
- Account Name: Nama akun atau metode pembayaran.

**Periode data:** 1 Januari 2018 – 30 September 2019.

## 2. Tools dan Library

Proyek ini menggunakan beberapa tools dan library Python, yaitu:

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- Gradio
- Google Colab

## 3. Tahapan Analisis Data

Tahapan pengerjaan proyek meliputi:

1. **Data Loading:** Memuat dataset transaksi keuangan.
2. **Data Cleaning:** Memeriksa data duplikat, nilai kosong, serta nilai Amount negatif dan nol.
3. **Exploratory Data Analysis (EDA):** Melakukan eksplorasi terhadap jenis transaksi, kategori, dan periode transaksi.
4. **Data Visualization:** Membuat visualisasi untuk melihat pola pemasukan dan pengeluaran.
5. **Dashboard Development:** Mengembangkan dashboard interaktif menggunakan Gradio.

## 4. Hasil Analisis Data

Berdasarkan hasil pengolahan dataset, diperoleh ringkasan sebagai berikut:

| Indikator | Hasil |
|---|---:|
| Jumlah transaksi | 806 |
| Total Credit | 124,269.76 |
| Total Debit | 96,083.78 |
| Selisih Credit - Debit | 28,185.98 |
| Jumlah kategori | 22 |
| Transaksi Credit | 118 |
| Transaksi Debit | 688 |

Hasil analisis menunjukkan bahwa jumlah transaksi debit lebih banyak dibandingkan transaksi credit. Namun, total nominal credit lebih besar daripada total nominal debit.

Lima kategori dengan total nominal pengeluaran terbesar adalah:

1. Credit Card Payment: 33,041.36
2. Mortgage & Rent: 24,754.50
3. Home Improvement: 19,092.87
4. Groceries: 2,795.21
5. Utilities: 2,776.00

## 5. Fitur Dashboard

Dashboard menyediakan beberapa fitur utama, yaitu:

- **Filter Bulan:** Menampilkan data transaksi berdasarkan bulan tertentu.
- **Filter Kategori:** Memilih kategori transaksi yang ingin dianalisis.
- **Filter Jenis Transaksi:** Memisahkan transaksi credit dan debit.
- **Ringkasan Keuangan:** Menampilkan total credit, total debit, selisih, dan jumlah transaksi.
- **Tren Transaksi Bulanan:** Menampilkan perkembangan transaksi berdasarkan periode.
- **Pengeluaran Berdasarkan Kategori:** Menampilkan perbandingan nominal pengeluaran setiap kategori.
- **Distribusi Transaksi:** Menampilkan proporsi transaksi credit dan debit.
- **Tabel Data Transaksi:** Menampilkan rincian transaksi berdasarkan tanggal, deskripsi, nominal, jenis transaksi, kategori, dan akun.

## 6. Tampilan Dashboard

### A. Filter Data dan Ringkasan Keuangan

![Filter dan Ringkasan Keuangan](screenshots/dashboard-ringkasan.png)

### B. Visualisasi Tren Transaksi dan Pengeluaran Berdasarkan Kategori

![Visualisasi Dashboard](screenshots/dashboard-visualisasi.png)

### C. Distribusi Transaksi

![Distribusi Transaksi](screenshots/dashboard-distribusi.png)

### D. Tabel Data Transaksi

![Tabel Data Transaksi](screenshots/dashboard-tabel.png)

## 7. Cara Menjalankan Proyek

1. Buka file notebook `personal_finance_dashboard.ipynb` melalui Google Colab.
2. Siapkan dataset Personal Finance dari Kaggle.
3. Upload dataset sesuai lokasi file yang digunakan dalam notebook.
4. Jalankan seluruh cell notebook secara berurutan.
5. Jalankan cell pengembangan dashboard Gradio.
6. Buka tautan Gradio yang dihasilkan untuk mengakses dashboard interaktif.

## 8. Repository

GitHub Repository:

https://github.com/haan0704/personal-finance-dashboard

---

**Author:** haan0704

**Project:** Personal Finance Dashboard – Analisis dan Visualisasi Data Transaksi Keuangan menggunakan Python.
