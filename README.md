# E-Commerce Data Analysis & Streamlit Dashboard

![Program](https://img.shields.io/badge/Dicoding-Data_Analysis_Fundamentals-2F81F7?style=flat-square)
![Python](https://img.shields.io/badge/Python-pandas_|_seaborn-555555?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-555555?style=flat-square&logo=streamlit&logoColor=white)
[![Live](https://img.shields.io/badge/Live-Streamlit_Cloud-2EA44F?style=flat-square)](https://ecommerce-dashboard-dicoding-gabriel.streamlit.app/)

Analysis of Brazilian e-commerce transactions (Olist) for 2017–2018 to find the highest-revenue product categories and measure how late deliveries affect customer satisfaction. The results are presented in an interactive Streamlit dashboard.

| | |
|---|---|
| **Program** | Dicoding — Data Analysis Fundamentals (*Belajar Fundamental Analisis Data*) |
| **Type** | Individual |
| **Links** | [Streamlit Cloud dashboard](https://ecommerce-dashboard-dicoding-gabriel.streamlit.app/) |

[![Dashboard preview](assets/dashboard-preview.png)](https://ecommerce-dashboard-dicoding-gabriel.streamlit.app/)

*Click the image to open the live dashboard. If the app is asleep, select "Yes, get this app back up!" and wait about a minute.*

## Overview

This project runs a complete data analysis workflow: data wrangling, exploration, visualization, and further analysis (RFM and geographic distribution). The findings are summarized in a dashboard that can be filtered by date range and region.

**Questions / goals:**

1. Which product categories generated the highest and lowest total revenue during 2017–2018?
2. How did late delivery affect the average customer review score in 2017–2018?

## Dataset

| | |
|---|---|
| **Source** | E-Commerce Public Dataset (Brazilian E-Commerce by Olist) |
| **Coverage** | 6 tables: orders, order items, products, category translations, reviews, and customers; analyzed for 2017–2018 (96,478 orders with *delivered* status) |
| **Key features** | `price`, `order_purchase_timestamp`, `delivery_status`, `product_category_name_english`, `review_score`, `customer_state` |

## Repository Structure

```text
.
├── assets/
│   └── dashboard-preview.png   # Dashboard screenshot
├── dashboard/
│   ├── dashboard.py            # Streamlit dashboard app
│   └── main_data.csv           # Cleaned, merged data (used by the dashboard)
├── Proyek_Analisis_Data.ipynb  # Full analysis notebook
├── requirements.txt            # Dependencies
├── url.txt                     # Streamlit Cloud dashboard link
└── README.md
```

## Methodology

1. **Gathering data**: loaded 6 CSV tables and joined them on `order_id`, `product_id`, and `customer_id`.
2. **Assessing & cleaning**: converted date columns to `datetime`, translated product categories into English, and filled 610 missing categories with `others`.
3. **Feature engineering**: labeled each delivery *On Time* or *Late* by comparing the actual and estimated arrival dates.
4. **EDA & visualization**: calculated revenue per category and the review score distribution by delivery status.
5. **Further analysis**: RFM segmentation (*Recency, Frequency, Monetary*) and order distribution by state.

## Key Results

**Revenue by category (2017–2018):**

| Highest | Revenue | Lowest | Revenue |
|---|---|---|---|
| `health_beauty` | R$ 1,233,029 | `security_and_services` | R$ 283 |
| `watches_gifts` | R$ 1,184,281 | `fashion_childrens_clothes` | R$ 552 |
| `bed_bath_table` | R$ 1,023,238 | `cds_dvds_musicals` | R$ 730 |

**Delivery and customer satisfaction:**

- 92.2% of orders arrived on time and 7.8% were late.
- The average review score fell from **4.29** (on time) to **2.25** (late).
- 56.6% of customers with a late order gave a 1-star review.

**RFM and geography:**

- About 97% of customers purchased only once; the average spend was R$ 137.
- Orders were concentrated in southeastern Brazil: São Paulo (SP) accounted for more than 40%, followed by Rio de Janeiro (RJ) and Minas Gerais (MG).

## Recommendations

1. Recalibrate the estimated arrival dates, and send proactive notifications or compensation when an order is likely to be late.
2. Strengthen the leading categories and re-evaluate those with very low revenue.
3. Run a loyalty program for one-time buyers and optimize distribution centers in SP, RJ, and MG.

## How to Run

```bash
python -m venv venv
# Windows: .\venv\Scripts\Activate.ps1   |   Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python -m streamlit run dashboard/dashboard.py
```

The dashboard opens at `http://localhost:8501`. The analysis notebook needs the 6 original CSV files in a `data/` folder, which are not included in this repository.

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/%F0%9F%93%88%20Matplotlib-11557C?style=for-the-badge)
![seaborn](https://img.shields.io/badge/%F0%9F%8C%8A%20seaborn-4C72B0?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Babel](https://img.shields.io/badge/%F0%9F%8C%8D%20Babel-6C757D?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Author

**Gabriel Jel Blessly Aipassa** — [GitHub @BlesslyA](https://github.com/BlesslyA)
