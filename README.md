# 📱 Mobile Sales Report Dashboard

An end-to-end **Python + Power BI** analytics project that turns three years of mobile-phone retail transactions into an interactive sales dashboard, with **Month-to-Date (MTD)** reporting and a **Same Period Last Year (SPLY)** comparison built on a custom calendar table.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Pandas-3776AB?logo=python&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-0078D4)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Objectives](#-business-objectives)
3. [Dataset](#-dataset)
4. [Tech Stack](#-tech-stack)
5. [Project Workflow](#-project-workflow)
6. [Data Cleaning (Python)](#-data-cleaning-python)
7. [Custom Calendar Table](#-custom-calendar-table)
8. [Data Model](#-data-model)
9. [DAX Measures](#-dax-measures)
10. [Dashboard Pages](#-dashboard-pages)
11. [Key Insights](#-key-insights)
12. [Recommendations](#-recommendations)
13. [Repository Structure](#-repository-structure)
14. [How to Use](#-how-to-use)
15. [Skills Demonstrated](#-skills-demonstrated)
16. [Author](#-author)

---

## 🎯 Project Overview

A mobile retail business records every sale across multiple cities, brands and payment channels. Raw data alone does not answer the questions management actually asks: *Which brand and model sell best? Which cities drive revenue? How is this month doing against last year?*

This project answers those questions through:

- **Data cleaning in Python** (Pandas) – fixing the date structure and preparing a analysis-ready table
- **A custom calendar table** created in Python to enable time-intelligence DAX
- **A star-schema style data model** in Power BI connecting the calendar to the sales table
- **Calculated columns and DAX measures** for KPIs, MTD and SPLY analysis
- **A 3-page interactive dashboard** with navigation, slicers and drill-ready visuals

---

## 🎯 Business Objectives

| # | Objective |
|---|-----------|
| 1 | Track headline KPIs: Total Sales, Total Quantity, Total Transactions, Average Price |
| 2 | Identify top brands, mobile models and cities by revenue |
| 3 | Understand customer behaviour: payment preference, age group, ratings |
| 4 | Report **Month-to-Date** performance dynamically |
| 5 | Compare current performance with the **same period last year** |

---

## 🗂 Dataset

| Property | Detail |
|----------|--------|
| Source file | `Mobile Sales Data.xlsx` (raw) → `Mobile_Sales_Cleaned.xlsx` (cleaned) |
| Records | **3,835 transactions** |
| Period | **9 Oct 2021 – 8 Oct 2024** (3 years) |
| Brands | 5 – Apple, Samsung, OnePlus, Vivo, Xiaomi |
| Mobile models | 15 (3 per brand) |
| Cities | 19 across India |
| Payment methods | 4 – UPI, Debit Card, Credit Card, Cash |
| Customers | 988 unique names, ages 18–59 |
| Missing values | 0 |
| Duplicate Transaction IDs | 0 |

### Columns in the cleaned table

| Column | Type | Description |
|--------|------|-------------|
| Transaction ID | Integer | Unique transaction identifier |
| Date | Date | Built from separate Day / Month / Year columns |
| Day_Name | Text | Weekday derived from Date |
| Brand | Text | Mobile brand |
| Mobile Model | Text | Specific phone model |
| Units Sold | Integer | Quantity per transaction (1–9) |
| Price Per Unit | Decimal | Selling price per phone (₹10,011 – ₹69,984) |
| Customer Name | Text | Customer |
| Customer Age | Integer | Age of customer |
| City | Text | City of sale |
| Payment Method | Text | UPI / Debit Card / Credit Card / Cash |
| Customer Ratings | Integer | Rating from 1 to 5 |

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** (Pandas, NumPy, Jupyter) | Data cleaning, date handling, calendar generation |
| **Excel** | Storage of cleaned data and calendar |
| **Power BI Desktop** | Data modelling, DAX, visualisation |
| **DAX** | Calculated columns, KPI measures, MTD, SAMEPERIODLASTYEAR |

---

## 🔄 Project Workflow

```
Raw Excel Data
      │
      ▼
Python Cleaning (Pandas)  ──►  Mobile_Sales_Cleaned.xlsx
      │
      ▼
Custom Calendar (Python)  ──►  Custom Calendar.xlsx
      │
      ▼
Power BI: Import → Data Model (Calendar 1 ──► * Sales)
      │
      ▼
Calculated Columns + DAX Measures
      │
      ▼
3-Page Interactive Dashboard
```

---

## 🧹 Data Cleaning (Python)

The cleaning steps are in [`Data_Cleaning_Code.ipynb`](./Data_Cleaning_Code.ipynb).

1. **Loaded** the raw Excel file with `pd.read_excel()`.
2. **Inspected** structure with `df.info()`, `df.shape` and `df.columns` – 3,835 rows, 14 columns, no nulls.
3. **Checked duplicates** on `Transaction ID` – none found.
4. **Combined Day, Month and Year** columns into one string (`Day-Month-Year`) and converted it to a true `datetime` using `pd.to_datetime(..., format='%d-%m-%Y')`.
5. **Dropped** the now-redundant `Day`, `Month`, `Year` columns.
6. **Dropped the original `Day Name`** column and **re-derived it** from the new Date column with `dt.day_name()` so weekday values always match the date.
7. **Exported** the cleaned table to `Mobile_Sales_Cleaned.xlsx`.

```python
df['Date'] = df['Day'] + "-" + df['Month'] + "-" + df['Year']
df['Date'] = pd.to_datetime(df['Date'], format='%d-%m-%Y')
df = df.drop(['Day', 'Month', 'Year'], axis=1)
df['Day_Name'] = df['Date'].dt.day_name()
```

---

## 📅 Custom Calendar Table

DAX time-intelligence functions need a **continuous date table**. Because the sales data does not contain every calendar day, a separate calendar was generated in Python:

```python
df2 = pd.DataFrame()
df2['Date'] = pd.date_range(start='2021-01-01', end='2024-12-31', freq='D')
df2.to_excel('Custom Calendar.xlsx', index=False)
```

- **1,461 continuous dates** covering 2021 → 2024 (full years, no gaps)
- Loaded into Power BI as **`Custom Cender`** and used as the date table
- Used for every date slicer and time axis in the report

---

## 🔗 Data Model

```
┌─────────────────┐              ┌──────────────────────┐
│  Custom Cender  │ 1          * │      Clean Data      │
│  (Calendar)     │──────────────│  (Sales fact table)  │
│  Date           │   Date       │  Transaction ID …    │
└─────────────────┘              └──────────────────────┘
```

- **Relationship:** `Custom Cender[Date]` (one) → `Clean Data[Date]` (many)
- **Direction:** Single, calendar filters sales
- Every time-based visual uses the **calendar's Date**, not the sales table's date, so MTD and SPLY work correctly even on days with no sales.

---

## 🧮 DAX Measures

The dashboard is driven by the following calculated columns and measures (names as used in the report):

| Name | Type | Purpose |
|------|------|---------|
| `Total Sales` | Measure | Revenue = Σ (Units Sold × Price Per Unit) |
| `Total Quantity` | Measure | Σ Units Sold |
| `Total_Transaction` | Measure | Count of transactions |
| `Average_Price` | Measure | Average selling price per unit |
| `MTD` | Measure | Month-to-date sales using DAX MTD logic |
| `Same Period Last Year` | Measure | Sales for the same dates one year earlier |
| `Rating Status` | Calculated column | Groups 1–5 ratings into rating categories (funnel chart) |
| `Day name` | Field | Weekday field used on the area chart (sales by weekday) |

### Illustrative DAX

> The patterns below show the logic used. Open the `.pbix` file to see the exact formulas.

```DAX
Total Sales = SUMX ( 'Clean Data', 'Clean Data'[Units Sold] * 'Clean Data'[Price Per Unit] )

Total_Transaction = COUNTROWS ( 'Clean Data' )

MTD = TOTALMTD ( [Total Sales], 'Custom Cender'[Date] )

Same Period Last Year = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Custom Cender'[Date] ) )
```

---

## 📊 Dashboard Pages

The report has **3 pages** (1920 × 1080), each with a navigation panel, brand header, KPI cards and slicers.

### 1️⃣ Dashboard (Overview)
- **KPI cards:** Total Sales, Total Quantity, Total Transactions, Average Price
- **Map:** Sales by city
- **Line chart:** Quantity sold over time
- **Table:** Brand-wise sales and transactions
- **Donut / pie:** Transactions by payment method
- **Clustered bar:** Sales by mobile model
- **Area chart:** Sales by weekday
- **Funnel:** Customer ratings by rating status
- **Slicers:** Date, Brand, Mobile Model, Payment Method

### 2️⃣ MTD Report
- KPI cards and slicers (Date, Mobile Model, Payment Method)
- **Line chart** of the `MTD` measure over the calendar date – shows how sales build up within each month

### 3️⃣ Same Period Last Year
- KPI cards and slicers
- **Table** of Total Sales vs Same Period Last Year by date
- **Three clustered column charts** comparing current-period sales against the same period one year earlier

---

## 💡 Key Insights

### Headline numbers (full dataset)

| KPI | Value |
|-----|-------|
| Total Sales | **₹76.92 Cr** (₹769.2 M) |
| Total Quantity | **19,150 units** |
| Total Transactions | **3,835** |
| Average Price per Unit | **₹40,114** |
| Average Order Value | **≈ ₹2.0 lakh** per transaction |
| Average Customer Rating | **3.69 / 5** |

### Findings

1. **Brand race is extremely close.** Apple leads with ₹16.16 Cr (21.0%), followed by Samsung (20.8%), OnePlus (20.0%), Vivo (19.5%) and Xiaomi (18.7%). The gap between 1st and 5th is only ~2.3 percentage points – there is no dominant brand.
2. **Top models:** iPhone SE (₹5.96 Cr), OnePlus Nord (₹5.79 Cr) and Galaxy Note 20 (₹5.60 Cr) lead. Redmi 9 and Vivo S1 are the weakest.
3. **Two cities dominate.** Delhi (₹20.4 Cr) and Mumbai (₹12.7 Cr) together generate **~43%** of all revenue. The remaining 17 cities each contribute only 3–4%.
4. **UPI is the top payment method** (26.2% of sales, 1,011 transactions), but all four methods sit between 24% and 26% – cash is still used for almost a quarter of sales.
5. **Customers aged 46–59 spend the most** (₹24.95 Cr, 32% of sales), ahead of 26–35 and 36–45.
6. **Saturday is the strongest weekday** (₹11.46 Cr) and **Wednesday the weakest** (₹10.49 Cr); the weekly pattern is fairly flat.
7. **Customer satisfaction is positive but improvable.** 38.8% of transactions are rated 5★ and 60.8% are 4★ or above, but 22.2% are rated 1★–2★.
8. **Year-on-year trend (SPLY view):**
   - 2022 → 2023 full-year sales: ₹26.20 Cr → ₹25.33 Cr (**−3.3%**)
   - 2024 year-to-date (to 8 Oct) vs the same period in 2023: ₹19.51 Cr vs ₹19.47 Cr (**+0.2%**) – effectively flat
   - Oct 1–8 MTD: ₹0.63 Cr in 2024 vs ₹0.44 Cr in 2023 (**+41%**, small base)

> **Note on partial years:** 2021 contains only Oct–Dec and 2024 only Jan–8 Oct, so full-year totals for those years are not directly comparable. Use SPLY / YTD comparisons for fair analysis.

---

## ✅ Recommendations

- **Stock and promote iPhone SE, OnePlus Nord and Galaxy Note 20** – they consistently lead model-level revenue; review or bundle the slowest models (Redmi 9, Vivo S1).
- **Defend Delhi and Mumbai, grow tier-2 cities.** Concentration of ~43% revenue in two cities is a risk; targeted campaigns in Ranchi, Chennai, Rajkot and Jodhpur could lift the long tail.
- **Run weekday-specific offers** on Wednesday and Thursday to lift the slowest days.
- **Strengthen digital payments** – partner with UPI/bank cashback offers while keeping cash and cards available.
- **Target the 46–59 age group** with premium-model campaigns, and build offers for the 18–25 segment, which currently spends least.
- **Investigate low ratings.** One in five transactions is rated 1–2★; capture after-sales and service feedback to find the cause.
- **Monitor SPLY monthly** – flat YTD growth suggests the business needs new growth levers.

---

## 📁 Repository Structure

```
Mobile-Sales-Dashboard/
│
├── Mobile_Sales_Report_Dashboard.pbix   # Power BI report
├── Mobile_Sales_Cleaned.xlsx            # Cleaned dataset
├── Custom Calendar.xlsx                 # Python-generated calendar table
├── Data_Cleaning_Code.ipynb             # Python cleaning notebook
├── Mobile_Sales_Dashboard_Presentation.pptx
├── screenshots/                         # Dashboard page images
└── README.md
```

---

## 🚀 How to Use

1. **Clone or download** this repository.
2. Open `Mobile_Sales_Report_Dashboard.pbix` in **Power BI Desktop**.
3. If the data source path breaks, go to **Home → Transform data → Data source settings** and point to your local copy of `Mobile_Sales_Cleaned.xlsx` and `Custom Calendar.xlsx`.
4. To re-run the cleaning, open `Data_Cleaning_Code.ipynb` in Jupyter and update the file path in the first `read_excel` cell.
5. Use the **navigation panel** to move between *Dashboard*, *MTD Report* and *Same Period Last Year* pages.

**Requirements:** Power BI Desktop, Python 3.x, `pandas`, `numpy`, `openpyxl`.

---

## 🎓 Skills Demonstrated

- Data cleaning and date engineering with **Python / Pandas**
- **Data modelling** – calendar table and relationships
- **DAX** – calculated columns, measures, MTD, `SAMEPERIODLASTYEAR`
- **Dashboard design** – KPI cards, maps, funnel, area, pie, column charts, slicers, page navigation
- **Business storytelling** – turning data into insights and recommendations

---

## 👤 Author

**Prem Kumar**
BCA Student | Aspiring Data Analyst – Excel · SQL · Power BI · Python
📧 prem.learnandshare@gmail.com
🔗 GitHub: <https://share.google/dMsGIdk1IQpR5bgNE>

⭐ If you found this project useful, please star the repository!
