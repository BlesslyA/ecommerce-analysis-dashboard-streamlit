# E-Commerce Data Analysis & Streamlit Dashboard

![Program](https://img.shields.io/badge/Dicoding-Fundamental_Analisis_Data-2F81F7?style=flat-square)
![Python](https://img.shields.io/badge/Python-pandas_|_seaborn-555555?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-555555?style=flat-square&logo=streamlit&logoColor=white)
[![Live](https://img.shields.io/badge/Live-Streamlit_Cloud-2EA44F?style=flat-square)](https://ecommerce-dashboard-dicoding-gabriel.streamlit.app/)

Analisis data transaksi e-commerce Brasil (Olist) periode 2017–2018 untuk menemukan kategori produk paling menguntungkan dan mengukur dampak keterlambatan pengiriman terhadap kepuasan pelanggan. Hasilnya disajikan dalam dashboard Streamlit interaktif.

| | |
|---|---|
| **Program** | Dicoding — Belajar Fundamental Analisis Data |
| **Jenis** | Individu |
| **Tautan** | [Dashboard Streamlit Cloud](https://ecommerce-dashboard-dicoding-gabriel.streamlit.app/) |

## Ringkasan

Proyek ini menjalankan alur analisis data lengkap, mulai dari *data wrangling*, eksplorasi, visualisasi, hingga analisis lanjutan (RFM dan sebaran geografis), lalu merangkumnya dalam dashboard yang bisa difilter berdasarkan rentang waktu dan wilayah.

**Pertanyaan / tujuan analisis:**

1. Kategori produk apa saja yang menghasilkan total revenue tertinggi dan terendah selama periode 2017–2018?
2. Bagaimana pengaruh status keterlambatan pengiriman terhadap rata-rata skor ulasan pelanggan pada 2017–2018?

## Dataset

| | |
|---|---|
| **Sumber** | E-Commerce Public Dataset (Brazilian E-Commerce by Olist) |
| **Cakupan** | 6 tabel: pesanan, item pesanan, produk, terjemahan kategori, ulasan, dan pelanggan; dianalisis untuk 2017–2018 (96.478 pesanan berstatus *delivered*) |
| **Fitur utama** | `price`, `order_purchase_timestamp`, `delivery_status`, `product_category_name_english`, `review_score`, `customer_state` |

## Struktur Repositori

```text
.
├── dashboard/
│   ├── dashboard.py            # Aplikasi dashboard Streamlit
│   └── main_data.csv           # Data gabungan yang sudah dibersihkan (dipakai dashboard)
├── Proyek_Analisis_Data.ipynb  # Notebook analisis lengkap
├── requirements.txt            # Daftar dependensi
├── url.txt                     # Tautan dashboard di Streamlit Cloud
└── README.md
```

## Metodologi

1. **Gathering data**: memuat 6 tabel CSV dan menghubungkannya lewat `order_id`, `product_id`, dan `customer_id`.
2. **Assessing & cleaning**: mengubah kolom tanggal ke `datetime`, menerjemahkan kategori produk ke bahasa Inggris, dan mengisi 610 kategori kosong dengan `others`.
3. **Feature engineering**: menandai status pengiriman *On Time* atau *Late* dengan membandingkan tanggal tiba aktual dan estimasi.
4. **EDA & visualisasi**: menghitung revenue per kategori serta distribusi skor ulasan per status pengiriman.
5. **Analisis lanjutan**: segmentasi RFM (*Recency, Frequency, Monetary*) dan sebaran pesanan per negara bagian.

## Hasil Utama

**Revenue per kategori (2017–2018):**

| Tertinggi | Revenue | Terendah | Revenue |
|---|---|---|---|
| `health_beauty` | R$ 1.233.029 | `security_and_services` | R$ 283 |
| `watches_gifts` | R$ 1.184.281 | `fashion_childrens_clothes` | R$ 552 |
| `bed_bath_table` | R$ 1.023.238 | `cds_dvds_musicals` | R$ 730 |

**Pengiriman dan kepuasan pelanggan:**

- 92,2% pesanan tiba tepat waktu dan 7,8% terlambat.
- Rata-rata skor ulasan turun dari **4,29** (tepat waktu) menjadi **2,25** (terlambat).
- 56,6% pelanggan dengan pesanan terlambat memberi bintang 1.

**RFM dan geografis:**

- Sekitar 97% pelanggan hanya berbelanja sekali; rata-rata nilai belanja R$ 137.
- Pesanan terpusat di wilayah tenggara Brasil: São Paulo (SP) menyumbang lebih dari 40%, disusul Rio de Janeiro (RJ) dan Minas Gerais (MG).

## Rekomendasi

1. Mengkalibrasi ulang estimasi tanggal tiba dan memberi notifikasi atau kompensasi proaktif saat pesanan berpotensi terlambat.
2. Memperkuat kategori unggulan dan mengevaluasi ulang kategori dengan revenue sangat rendah.
3. Menjalankan program loyalitas untuk pembeli satu kali dan mengoptimalkan pusat distribusi di SP, RJ, dan MG.

## Cara Menjalankan

```bash
python -m venv venv
# Windows: .\venv\Scripts\Activate.ps1   |   Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python -m streamlit run dashboard/dashboard.py
```

Dashboard akan terbuka di `http://localhost:8501`. Notebook analisis membutuhkan 6 berkas CSV dataset asli di folder `data/`, yang tidak disertakan di repositori ini.

## Teknologi

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/%F0%9F%93%88%20Matplotlib-11557C?style=for-the-badge)
![seaborn](https://img.shields.io/badge/%F0%9F%8C%8A%20seaborn-4C72B0?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Babel](https://img.shields.io/badge/%F0%9F%8C%8D%20Babel-6C757D?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Penulis

**Gabriel Jel Blessly Aipassa** — [GitHub @BlesslyA](https://github.com/BlesslyA)
