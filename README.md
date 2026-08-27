# Outline Overview Project — Superindo Retail Data Analysis

## Business Understanding

### Problem:
Superindo ingin memahami pola penjualan di seluruh gerai mereka sepanjang tahun 2023, namun belum memiliki gambaran yang jelas mengenai kategori produk mana yang paling mendominasi penjualan, produk apa yang paling laris, bagaimana perilaku member dalam berbelanja, serta strategi diskon seperti apa yang paling efektif mendorong transaksi.

### Objective:
Memberikan rekomendasi berbasis data kepada tim manajemen Superindo untuk mengoptimalkan strategi produk, promosi, dan segmentasi pelanggan.

### Specific Questions:
1. Bagaimana tren revenue Superindo sepanjang tahun 2023 — adakah pola seasonal yang terlihat?
2. Kategori produk mana yang mendominasi penjualan dari sisi kuantitas maupun revenue?
3. Apa saja Top 10 produk terlaris di Superindo berdasarkan jumlah unit terjual?
4. Seberapa efektif strategi diskon yang diterapkan terhadap volume transaksi per kategori dan per kota?
5. Bagaimana perilaku belanja berdasarkan segmentasi tipe member (Non-Member, Silver, Gold, Platinum)?
6. Metode pembayaran apa yang paling dominan, dan apakah ada perbedaan preferensi antar kota?
7. Insight dan rekomendasi apa yang bisa diberikan kepada manajemen Superindo?

## Result Summary of the Project

### Revenue & Transaksi Keseluruhan
Total revenue Superindo sepanjang 2023 mencapai Rp 1,28 Miliar dari 10.000 transaksi, dengan Average Order Value (AOV) sebesar Rp 128.119.

### Bulan dengan Revenue Tertinggi
Januari menjadi bulan dengan performa terbaik dengan revenue Rp 116,2 juta, sementara Februari menjadi yang terendah di Rp 100,5 juta — selisih drop sebesar 13,5% dalam satu bulan.

### Kategori Produk Terlaris
Minuman menjadi kategori dengan kuantitas terjual terbanyak dengan 7.586 unit, diikuti Mie & Pasta (7.511 unit) dan Frozen Food (7.495 unit).

### Produk Terlaris
Scotch Brite Spons menjadi produk dengan penjualan unit tertinggi dengan 1.406 unit terjual, diikuti Aice Es Krim 65ml (1.369 unit) dan Bihun Cap Cangak 400g (1.309 unit).

### Total Diskon
Total nilai diskon yang diberikan sepanjang 2023 mencapai Rp 116,9 juta, dengan rata-rata diskon per transaksi sebesar 8,44%.

## Key Takeaways
### Apa yang dipelajari?
~ Melakukan feature engineering seperti ekstraksi bulan dari kolom tanggal transaksi untuk menganalisis tren temporal, serta mempelajari cara membaca pola perilaku konsumen berdasarkan segmentasi member dan metode pembayaran.

~ Belajar cara menarik insight dari data ritel multi-dimensi yang melibatkan kombinasi antara dimensi produk, wilayah, dan perilaku konsumen secara bersamaan.

### Kesalahan yang dilakukan?
~ Belum mengintegrasikan data eksternal seperti data hari libur nasional, kalender promo retail, atau data kompetitor untuk memvalidasi anomali yang ditemukan (misal: kenapa Januari sangat tinggi? kenapa Lebaran tidak terlihat sebagai peak?).

### Yang akan dilakukan berbeda ke depannya?
~ Menggunakan data pendukung eksternal (kalender event, data ekonomi makro) untuk memperkuat interpretasi tren.

~ Menerapkan metode analisis yang lebih variatif seperti segmentasi RFM (Recency, Frequency, Monetary) untuk mengklasifikasikan member secara lebih mendalam, serta cohort analysis untuk melihat retensi pelanggan.

## Describe the Process
~ Melakukan data understanding dan data inspection — memeriksa jumlah baris/kolom, tipe data, missing value, dan duplikasi.

~ Melakukan data preprocessing: membersihkan format tanggal, mengekstrak kolom bulan, memastikan konsistensi nilai pada kolom kategorikal (Kategori, Tipe_Member, Metode_Pembayaran, Kota).

~ Melakukan Exploratory Data Analysis (EDA) — distribusi revenue, distribusi kuantitas, dan sebaran diskon.

~ Melakukan Univariate Analysis (distribusi tiap variabel) dan Bivariate Analysis (hubungan antar variabel, misalnya diskon vs kuantitas, kota vs metode pembayaran).

## Solution Statement
Berdasarkan hasil analisis data penjualan Superindo 2023, berikut rekomendasi yang dapat dijadikan strategi bisnis:

~ Strategi Promo Bulan Februari: Penurunan revenue sebesar 13,5% di Februari perlu diantisipasi dengan program promo khusus — misalnya diskon kategori Minuman dan Snack yang memiliki volume tinggi, atau program double-point untuk member agar frekuensi kunjungan tetap terjaga.

~ Fokus Kategori Unggulan: Minuman, Mie & Pasta, dan Frozen Food adalah tiga kategori teratas dalam volume. Superindo dapat memperkuat visibility ketiga kategori ini di posisi gondola strategis dan bundling promo untuk mendorong cross-selling.

~ Optimasi Strategi Diskon per Kategori: Rata-rata diskon saat ini seragam di kisaran 8–9% untuk semua kategori. Superindo dapat menerapkan diskon berbasis elastisitas — kategori dengan permintaan sensitif harga seperti Makanan Pokok dan Snack bisa mendapat diskon lebih tinggi saat low-season untuk mendorong volume.

~ Program Retensi Member: Data menunjukkan ada 4 segmen member. Superindo perlu memastikan program loyalitas memberikan nilai nyata bagi member Silver dan Gold agar mereka naik tier ke Platinum — karena member tier tinggi cenderung memiliki AOV lebih besar.

~ Ekspansi Cashless Payment: Dengan 8 metode pembayaran tersedia, Superindo dapat bernegosiasi dengan platform e-wallet (GoPay, Dana, ShopeePay) untuk cashback eksklusif di kategori tertentu, guna meningkatkan stickiness pelanggan sekaligus mendorong transaksi digital.

## The Project
Dataset: Data Transaksi Superindo 2023 | 10.000 baris | 15 kolom
Tools: Python (Pandas, Matplotlib, Seaborn) + Excel (Pivot Table + Dashboard)

Dimensi analisis: 9 Kategori Produk · 10 Kota · 4 Tipe Member · 8 Metode Pembayaran · 12 Bulan

## Dashboard Preview
[View interactive Dashboard](https://docs.google.com/spreadsheets/d/1UStpNQTihDJk1PbRslnpdchUlhOr-GD6/edit?usp=sharing&ouid=117088864560397221542&rtpof=true&sd=true)

<img width="1007" height="514" alt="Screenshot 2026-08-27 111838" src="https://github.com/user-attachments/assets/cd420ec7-958c-4a38-865c-27ca3e728606" />

