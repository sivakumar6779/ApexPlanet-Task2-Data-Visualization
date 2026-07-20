# Task 2: Exploratory Data Analysis (EDA) & Business Intelligence

**Internship:** Data Analytics Internship — ApexPlanet Software Pvt. Ltd.
**Timeline:** 14 Days
**Dataset:** `cleaned_superstore.csv` (output of Task 1 — Data Immersion & Wrangling)

## Objective
To uncover patterns, trends, and relationships within the data and develop proficiency in SQL for data extraction and basic dashboarding.

## Dataset Overview
- 9,800 orders
- Date range: 2015–2018
- Key fields: Order Date, Ship Date, Ship Mode, Segment, Region, Category, Sub-Category, Product Name, Sales
- Total Sales: $2,261,536.78

## Repository Structure
```
├── README.md
├── Task2_EDA_BI.ipynb          # Main notebook: stats, SQL, multivariate analysis
├── cleaned_superstore.csv      # Input dataset (from Task 1)
├── sql_queries/                # Exported SQL query results (CSV/screenshots)
├── Superstore_Dashboard_Mockup.pptx   # Static dashboard mock-up
└── images/                     # Chart exports used in the report/video
```

## 1. Descriptive Statistics & Univariate Analysis
- Summary statistics for `Sales` (mean, median, std, quartiles)
- Frequency counts for Segment, Category, Sub-Category, Region, Ship Mode
- Histogram of Sales (raw + log-transformed) — distribution is right-skewed
- Box plot + IQR-based outlier detection on Sales

## 2. SQL for Business Questions
Queried via an in-memory SQLite database built from the cleaned CSV. Business questions answered:

| # | Question | Technique |
|---|---|---|
| 1 | Top 5 products by total revenue | `GROUP BY`, `ORDER BY`, `LIMIT` |
| 2 | Monthly sales trend across all years | Date functions, `GROUP BY` |
| 3 | Revenue and average order value by region | Aggregation |
| 4 | Top sub-category by revenue within each category | Window function (`RANK() OVER PARTITION BY`) |
| 5 | Order frequency vs. revenue by customer segment | Aggregation |
| 6 | Sales by weekday | `GROUP BY` + custom sort |
| 7 | Ship mode usage by region | Multi-column `GROUP BY` |

Full queries and results are in the notebook and `sql_queries/`.

## 3. Multivariate Analysis & Correlation
- Heatmap: Sales by Category × Region
- Heatmap: Sales by Sub-Category × Segment
- Multi-line trend: monthly sales split by Category (shows seasonality, Q4 spikes)
- Engineered feature: shipping lead time (`Ship Date` − `Order Date`) vs. Sales scatter plot, colored by Ship Mode
- Correlation coefficient computed between lead time and Sales (weak, as expected — noted explicitly)

## 4. Static Dashboard Mock-up
Built in PowerPoint (`Superstore_Dashboard_Mockup.pptx`), proposing the following KPIs for a future live dashboard (Task 3):

| KPI | Why It Matters |
|---|---|
| Total Sales (YoY %) | Top-line growth signal |
| Sales by Region | Where revenue concentrates |
| Top 5 Sub-Categories | What drives revenue |
| Sales by Segment | Which customer type to prioritize |
| Average Order Value trend | Whether order sizes are growing/shrinking |
| Ship Mode mix | Fulfillment cost/speed tradeoffs |

## Key Insights
- **West** is the top-performing region ($710K), followed by East ($670K); **South** lags ($389K).
- **Phones** and **Chairs** are the top two revenue-generating sub-categories.
- **Consumer** segment drives 51% of total sales — more than Corporate and Home Office combined.
- Sales grew every year except a dip in 2016; 2018 saw the strongest growth (+20.3% YoY).
- Shipping lead time shows negligible correlation with order value.

## How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook Task2_EDA_BI.ipynb
```

## Author
Data Analytics Intern — ApexPlanet Software Pvt. Ltd.
