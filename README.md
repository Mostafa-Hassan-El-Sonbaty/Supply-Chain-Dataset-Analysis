# Olist Supply Chain Analytics

An end-to-end data analytics and machine learning project on real Brazilian e-commerce data from **Olist**. The team designed a relational database in PostgreSQL, cleaned and validated the data in Python, explored sales and delivery performance, answered business questions with SQL, forecast demand and late deliveries with machine learning, and presented the findings in interactive **Power BI** and **Tableau** dashboards.

> Built as the final project of the **Digital Egypt Pioneers Initiative (DEPI) — Professional Data Analyst Track**.

## Table of Contents

1. [Dataset](#dataset)
2. [Tech Stack](#tech-stack)
3. [Repository Structure](#repository-structure)
4. [Key Findings](#key-findings)
5. [Dashboards](#dashboards)
6. [Data Model](#data-model)
7. [KPIs](#kpis)
8. [How to Reproduce](#how-to-reproduce)
9. [Limitations](#limitations)
10. [Team](#team)
11. [Work Plan](#work-plan)
12. [Project Files](#project-files)

## Dataset

- **Source:** Brazilian E-Commerce Public Dataset by Olist.
- **Sample:** a month-stratified random sample of **8,002 orders** (purchase dates `2017-01-05` to `2018-08-29`, random seed `42`), drawn from 99,092 orders in that period, with all related rows.
- **Tables (8):** `Orders`, `Order_Items`, `Payments`, `Reviews`, `Customers`, `Products`, `Sellers`, `Translation`.
- **Currency:** Brazilian real (BRL). Monetary values describe merchandise value, not profit.

## Tech Stack

| Area | Tools |
|---|---|
| Database & SQL | PostgreSQL, pgAdmin, Draw.io |
| Python & ML | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels |
| Visualization & BI | Power BI (DAX), Tableau |

## Repository Structure

```text
Supply-Chain-Dataset-Analysis/
├── 1- Data Model & Database/
│   ├── Raw Data/                                      # Original 8 CSV tables
│   ├── Clean Data/                                    # Cleaned 8 CSV tables
│   ├── ERD_diagram.drawio.png                         # Entity-Relationship Diagram
│   ├── olist_code.sql                                 # Schemas (raw & clean), constraints, indexes, COPY scripts
│   ├── Olist_Database_Architecture_Documentation.docx # Database architecture & data dictionary (Arabic)
│   └── README.md                                      # Database setup & troubleshooting guide
│
├── 2- Data Cleaning/
│   ├── Final_Project_Data_Cleaning.ipynb              # Profiling, missing values, validation, IQR outlier flagging
│   └── olist_Cleaned_Dataset.xlsx                     # Consolidated 8-sheet cleaned workbook
│
├── 3- EDA/
│   ├── EDA.ipynb                                      # Integrity checks, descriptive statistics, sales, reviews, delays
│   ├── olist_Cleaned_Dataset.xlsx                     # Cleaned dataset used for exploration
│   └── *.jpeg (14 charts)                             # Exported EDA charts
│
├── 4- Analysis Questions & SQL/
│   ├── oliset queries.sql                             # 13 PostgreSQL analytical queries
│   ├── Olist Explain.docx                             # Methodology & SQL concepts overview
│   ├── Insights & Recommendationdocx.docx             # Business questions, findings, recommendations, limitations
│   └── *.csv (11 files)                               # Exported SQL query results
│
├── 5- Forecasting & ML/
│   ├── Forecasting.ipynb                              # Demand/revenue forecasts, state forecasts, delay models
│   ├── weekly_series.csv                              # 85 complete weeks of orders & revenue (Black Friday flag)
│   ├── forecast_orders_revenue.csv                    # 8-week forecasts with 80% prediction intervals
│   ├── forecast_states.csv                            # 8-week order forecasts for SP, RJ and MG
│   ├── late_and_delivery_time_predictions.csv         # Test-set predictions (1,549 orders) with risk flags
│   ├── metrics_late_delivery.csv                      # Classification metrics
│   ├── metrics_delivery_time.csv                      # Regression model comparison
│   └── *.png (4 charts)                               # Weekly series, forecast, state forecast, delivery error
│
└── 6- Visualization/
    ├── Power BI/                                      # Final Project Depi.pbix, 4 dashboard pages, data model, DAX measures PDF
    └── Tableau/                                       # project tableau Depi.twb, 2 dashboards
```

## Key Findings

### Business & Logistics

- **Orders & revenue:** 8,002 orders (**96.8%** delivered). Merchandise sales **R$ 1,068,867.13**, freight **R$ 176,081.01**, total payments **R$ 1,262,207.08**, average order value **R$ 134.80**.
- **Payments:** credit card is **79.14%** of total payment value.
- **Categories & markets:** *Watches & Gifts* leads sales (**R$ 105,564.80**), followed by *Health & Beauty*. **São Paulo** accounts for **42.1%** of orders (3,369) and **37.8%** of merchandise sales; SP, RJ and MG together make up **65.9%** of valid orders.
- **Delivery & satisfaction:** across **7,745** eligible delivered orders, **8.64%** (669) arrived late, with a median delivery time of **10.21 days**. Late orders average a review score of **2.66** versus **4.30** for on-time orders, and **51.1%** of late orders are rated 2 stars or below (**8.9%** for on-time).
- **Seller dispatch:** **8.97%** of order items were handed to the carrier after the seller's shipping deadline.
- **Retention:** only **23** of **7,979** customers placed repeat orders (average order value **R$ 162.61** versus **R$ 134.64** for one-time buyers).
- **Seasonality:** November 2017 is the strongest month (609 orders); the Black Friday week has about 2.7× the average weekly orders.

### Forecasting & Machine Learning

| Task | Model | Result |
|---|---|---|
| Weekly orders (8 weeks) | 12-week rolling average | **122.8 / week**, 80% interval 78.9–154.9, backtest MAPE **19.2%** |
| Weekly revenue (8 weeks) | 12-week rolling average | **R$ 16,409 / week**, 80% interval 10,898–20,752, MAPE **22.4%** |
| Top-3 state orders | 12-week rolling average | SP **58.7** (WAPE 19.2%), RJ **13.2** (27.5%), MG **12.9** (29.2%) |
| Late-delivery risk | Class-balanced logistic regression | ROC-AUC **0.713**, PR-AUC **0.108** (base rate 0.056), recall **82.8%** at threshold 0.5, **1.8×** lift in the top 10% |
| Delivery time | Gradient boosting (MAE loss) | MAE **3.80 days**, RMSE **5.88**, **72.9%** within 5 days (baselines: 5.12 and 4.47 days MAE) |

**Method notes**

- Forecasts were compared with simple baselines on a **38-origin rolling backtest**; linear trend and exponential smoothing did not beat the rolling average.
- Classification and regression use a **time-ordered 80/20 split** (train on the past, test on the newest orders).
- Gradient boosting and seller-history features were tested for late delivery and rejected because they did not improve results.
- The strongest late-delivery signal is a short promised delivery time. The late-delivery model is weak (precision about 10%), so treat it as a risk ranking, not a precise classifier.

## Dashboards

### Power BI

Four pages: **E-Commerce Sales Overview**, **Products & Sellers Performance**, **Delivery & Customer Satisfaction**, and a drill-through **Category Deep Dive**. All measures are written in DAX and documented in [`Power_BI_Measures.pdf`](<6- Visualization/Power BI/Power_BI_Measures.pdf>).

| | |
|---|---|
| ![Sales Overview](<6- Visualization/Power BI/Dashboard 1.png>) | ![Products & Sellers](<6- Visualization/Power BI/Dashboard 2.png>) |
| ![Delivery & Satisfaction](<6- Visualization/Power BI/Dashboard 3.png>) | ![Category Deep Dive](<6- Visualization/Power BI/Dashboard 4.png>) |

### Tableau

Two dashboards: a sales and cost overview (orders by state map, category treemap, KPIs) and **Customers & Delivery** (late rate by state, reviews by delivery bucket, delivery versus review).

| | |
|---|---|
| ![Tableau Dashboard 1](<6- Visualization/Tableau/Dashboard 1.jpeg>) | ![Tableau Dashboard 2](<6- Visualization/Tableau/Dashboard 2.jpeg>) |

## Data Model

The PostgreSQL database has two schemas: **`raw`** (original data, no constraints) and **`clean`** (cleaned data with primary keys, foreign keys, CHECK constraints and indexes; `order_items` carries two extra flags, `price_outlier` and `freight_outlier`).

![ERD](<1- Data Model & Database/ERD_diagram.drawio.png>)

| Table | Primary key | Foreign keys |
|---|---|---|
| customers | customer_id | — |
| sellers | seller_id | — |
| products | product_id | — |
| translation | product_category_name | — |
| orders | order_id | customer_id |
| order_items | (order_id, order_item_id) | order_id, product_id, seller_id |
| payments | (order_id, payment_sequential) | order_id |
| reviews | (review_id, order_id) | order_id |

`products` and `translation` are intentionally not linked by a foreign key (93 products have a category missing from the translation table); they are joined at analysis time with a `LEFT JOIN`.

## KPIs

**Business KPIs**

- On-time delivery rate and late-delivery rate (versus the estimated date)
- Average delivery time (days from purchase to delivery)
- Total revenue (merchandise sales) and average order value
- Average review score and positive review share (4–5 stars)
- Freight cost as a share of sales

**Project KPIs**

- Share of identified data-quality issues resolved and documented
- Forecast accuracy on a holdout period (MAPE / WAPE / RMSE)
- Late-delivery model performance (ROC-AUC, PR-AUC, recall, F1)
- Number of analysis questions answered and visualized

## How to Reproduce

1. **Database**
   - Create a database in pgAdmin (for example `olist`).
   - Copy `Raw Data` and `Clean Data` to `C:/Database/raw` and `C:/Database/clean` (or update the paths in `olist_code.sql`, using forward slashes).
   - Run `1- Data Model & Database/olist_code.sql`. Check with `SELECT count(*) FROM clean.order_items;`, which should return **8942**.
   - See `1- Data Model & Database/README.md` for troubleshooting.
2. **Python notebooks**
   - Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn statsmodels openpyxl`
   - Run, in order: `2- Data Cleaning/Final_Project_Data_Cleaning.ipynb`, `3- EDA/EDA.ipynb`, `5- Forecasting & ML/Forecasting.ipynb`. The EDA and forecasting notebooks read `olist_Cleaned_Dataset.xlsx`.
3. **SQL analysis**
   - Run `4- Analysis Questions & SQL/oliset queries.sql` against the `clean` schema.
4. **Dashboards**
   - Open `Final Project Depi.pbix` in Power BI Desktop and `project tableau Depi.twb` in Tableau.

## Limitations

- The data is a roughly 8% sample, so counts and rates may not match the full population. With only 23 repeat customers, retention findings are indicative only.
- No discount, procurement-cost, carrier or supplier data is available, so profit, discount impact and carrier comparisons were not possible.
- August 2018 is a partial month (the data ends on 2018-08-29).
- Late-delivery findings show association, not causation.

## Team

| Name | Role |
|---|---|
| Omar Gad Salama Gad | Data Model & Database |
| Abdelrahman Essam Eldin Zakaria | Data Cleaning |
| Zeiad Mohamed Ahmed Talaat | Exploratory Data Analysis (EDA) |
| Laila Mohamed Ahmed Abdallah | Analysis Questions & SQL |
| Mostafa Hassan Mostafa El-Sonbaty | Forecasting / Machine Learning |
| Ali Salah Ali Elbohoty | Dashboards (Tableau & Power BI) |

**Instructor:** Eng. Islam Atef — Digital Egypt Pioneers Initiative (DEPI), Professional Data Analyst Track.

## Work Plan

| Week | Phase | Main tasks | Deliverables |
|---|---|---|---|
| 1 | Data model, cleaning and preprocessing | Build the database, clean and preprocess the data (SQL, Python) | Cleaned dataset, preprocessing notebook |
| 2 | Analysis questions | Define the questions decision makers care about and answer them with SQL and Python | Questions and answers |
| 3 | Forecasting | Define forecasting questions and answer them with scikit-learn | Forecast plots and models |
| 4 | Dashboards and final presentation | Build the Tableau and Power BI dashboards, prepare the final report and presentation | Dashboards, final report, presentation |

## Project Files

**Google Drive (all project files):** [Open the project folder](https://drive.google.com/drive/folders/11TAnH4fV8Wn_y9cJhACtkIaLolthd0aL?usp=sharing)