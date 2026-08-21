# ecommerce-sales-analysis
# 🛒 E-Commerce Sales Analysis Pipeline

An end-to-end data analytics project analysing 100,000+ real-world 
e-commerce orders to uncover revenue drivers and customer retention risks.

---

## 📌 Business Question

> **Which products, regions, and customer segments are driving revenue, 
> and where is the business losing customers?**

---

## 📁 Dataset

[Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) 
from Kaggle — a real-world dataset containing orders placed between 2016 
and 2018 across five relational tables.

| Table | Rows | Description |
|---|---|---|
| orders | 96,478 | One row per delivered order with status and timestamps |
| order_items | 112,650 | Products within each order with price and freight |
| customers | 99,441 | Customer location and unique identifier |
| products | 32,951 | Product category names |
| payments | 99,440 | Payment method and value per order |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data ingestion and cleaning |
| SQLite | Local relational database |
| SQL | Analytical queries |
| Plotly | Interactive visualisations |
| Google Colab | Development environment |

---

## 🔄 Pipeline Overview

**Stage 1 & 2 — Ingest & Clean**
- Loaded 5 CSVs into Pandas DataFrames
- Filtered to delivered orders only
- Converted date strings to datetime
- Aggregated payments by order
- Standardised column names and handled nulls

**Stage 3 — Load to SQLite**
- Connected to a local SQLite database
- Loaded all 5 cleaned tables using `pandas.to_sql()`
- Verified row counts and previewed each table

**Stage 4 — SQL Analysis**
- Wrote 4 business-driven SQL queries
- Used joins, aggregations, subqueries, and window functions
- Retrieved results back into Pandas via `pd.read_sql()`

**Stage 5 — Visualisation**
- Built 4 interactive Plotly charts from query results
- Annotated charts with business context (e.g. Black Friday spike)

---

## 📊 Key Findings

| # | Finding |
|---|---|
| 1 | **São Paulo dominates** — accounts for ~45% of all orders and R$4.9M in revenue |
| 2 | **Health & Beauty leads revenue** — highest sales volume; Watches & Gifts command the highest avg item price at R$199 |
| 3 | **~10x order growth in 2017** — with a clear Black Friday spike in November reaching R$987K |
| 4 | **97% of customers only bought once** — a critical retention problem for the business |

---

## 💡 Business Recommendations

1. **Develop secondary markets** — smaller states show higher avg order values 
   (R$183–192 vs R$110 in SP), suggesting high-intent buyers in underserved regions
2. **Invest in retention** — a 97% one-time buyer rate signals over-reliance on 
   new customer acquisition; loyalty programmes and post-purchase email sequences 
   could drive repeat purchases
3. **Capitalise on seasonal peaks** — the Black Friday spike shows strong demand 
   elasticity; a planned promotional calendar could replicate this systematically
4. **Protect the Health & Beauty category** — as the top revenue driver by volume, 
   it warrants dedicated inventory and marketing investment

---

## 📂 Repository Structure

---

## 🚀 View the Full Notebook

📎 [Open in Google Colab] -> https://colab.research.google.com/drive/1nxzMeKFaoBKqmyKm9SH3V09j1m1Sb7Ru?usp=sharing 

> Note: Interactive Plotly charts are best viewed via the Colab link above.

---

## 👩‍💻 Author

**Andrea**  
Aspiring Data Analyst  
[LinkedIn](<www.linkedin.com/in/andrea-perez-galicia-36b598204>) · [GitHub](<YOUR GITHUB URL HERE>)
