# Analisis Kinerja Pengiriman & Metode Pembayaran E-Commerce Olist

Proyek Exploratory Data Analysis (EDA) *end-to-end* untuk memenuhi **Machine Learning Assignment — GDGoC UNSRI 2026/2027**. Proyek ini berfokus pada pemahaman data, *data cleaning*, analisis deskriptif, visualisasi data, serta penyajian *insight* melalui *dashboard* Streamlit (tanpa pemodelan Machine Learning tambahan karena fokus pada kekuatan fondasi EDA).

## Dataset yang Digunakan
**E-Commerce Public Dataset (Olist)** — menggunakan 3 tabel inti:
* `olist_orders_dataset.csv` (data pesanan dan tanggal pengiriman)
* `olist_order_reviews_dataset.csv` (data skor ulasan pelanggan)
* `olist_order_payments_dataset.csv` (data metode dan nilai pembayaran)

## Cara Menjalankan Notebook & Dashboard
1. Install library yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
   ```
2. Buka dan jalankan `ML_Dinda Misi Islami.ipynb` di Google Colab / Jupyter Notebook untuk melihat alur lengkap dan menghasilkan file data bersih (`data_pengiriman_ulasan.csv` dan `data_pembayaran.csv`).
3. Jalankan dashboard Streamlit secara lokal:
   ```bash
   streamlit run dashboard.py
   ```

## Ringkasan Insight
1. **Pengaruh Keterlambatan terhadap Rating:** Dari **95.824** pesanan selesai yang memiliki ulasan, pesanan **Tepat Waktu (92,01%)** meraih rata-rata rating **4,29 / 5** (rata-rata kirim 10,41 hari), sedangkan pesanan **Terlambat (7,99%)** anjlok ke **2,57 / 5** (rata-rata kirim 30,92 hari).
2. **Metode Pembayaran Terpopuler:** Dari **103.883** transaksi valid (setelah menghapus 3 data `not_defined`), metode **`credit_card`** mendominasi sebesar **73,92%** (76.795 transaksi; total nilai R$ 12.542.084,19), diikuti **`boleto`** (19,04%), **`voucher`** (5,56%), dan **`debit_card`** (1,47%).
