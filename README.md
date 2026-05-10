# 🌍 Turning Trade Data Into Strategy – Advanced MySQL Analysis of India’s Import & Export Trends

<div align="center">

![MySQL](https://img.shields.io/badge/MySQL-Advanced-blue?style=for-the-badge&logo=mysql)
![Trade Analytics](https://img.shields.io/badge/Domain-Trade%20Analytics-success?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Analytics-Business%20Intelligence-orange?style=for-the-badge)
![Case Study](https://img.shields.io/badge/Project-SQL%20Case%20Study-red?style=for-the-badge)

</div>

---

# 📌 Project Overview

Global trade data contains critical economic insights, but raw import-export records alone cannot support strategic decision-making.

This project demonstrates how advanced MySQL techniques can transform India’s trade data into actionable business intelligence by analyzing:

- Import and export trends
- Trade imbalance patterns
- Country-wise trade contribution
- Commodity-level performance
- Trade growth momentum
- Economic dependency indicators

The project focuses on solving real-world trade analytics problems using advanced SQL and business-oriented reporting.

---

# 🎯 Business Problem

Trade analysts and policymakers often face challenges such as:

- Lack of visibility into trade trends
- Difficulty identifying high-dependency countries
- Monitoring trade deficits
- Understanding commodity contribution
- Tracking export growth
- Measuring long-term trade performance

This project addresses these challenges through SQL-driven analytical reporting and KPI-focused trade intelligence.

---

# 🛠️ Tools & Technologies

| Category | Tools Used |
|---|---|
| Database | MySQL |
| SQL Concepts | CTEs, Window Functions |
| Functions | RANK, DENSE_RANK, LAG, NTILE |
| Domain | Trade Analytics |
| Reporting | Business Intelligence |
| Analysis Type | Economic & Trade Analysis |

---

# 📂 Dataset Information

The dataset contains India’s international trade records including:

- Import values
- Export values
- Countries
- Commodities
- Trade years
- Trade categories
- Trade quantities

The project uses large-scale trade data to simulate real-world economic and business analysis scenarios.

---

# 🧠 Advanced SQL Concepts Used

## ✅ Common Table Expressions (CTEs)

Used for modular analytical query development and layered reporting.

---

## ✅ Window Functions

Implemented:
- `RANK()`
- `DENSE_RANK()`
- `LAG()`
- `NTILE()`
- Running Totals

---

## ✅ Aggregate Functions

Used:
- `SUM()`
- `AVG()`
- `COUNT()`
- `MAX()`
- `MIN()`

---

## ✅ Business Analytics SQL

- Trade Trend Analysis
- Country Ranking
- Commodity Contribution Analysis
- Trade Growth Monitoring
- Economic KPI Reporting

---

# 📊 SQL Business Case Studies

---

# 1️⃣ Top Export Destination Analysis

## 📌 Business Question

Which countries contribute the most to India’s exports?

---

## 💻 SQL Query

```sql
SELECT 
    country_name,
    
    SUM(export_value_usd) AS total_exports,

    RANK() OVER (
        ORDER BY SUM(export_value_usd) DESC
    ) AS export_rank

FROM exports

GROUP BY country_name;
```

---

## 💡 Business Insight

- Identified India’s strongest export partners
- Measured export dependency by country
- Supported international trade strategy
- Improved export market visibility

---

# 2️⃣ Top Import Source Analysis

## 📌 Business Question

Which countries contribute the most to India’s imports?

---

## 💻 SQL Query

```sql
SELECT 
    country_name,

    SUM(import_value_usd) AS total_imports,

    DENSE_RANK() OVER (
        ORDER BY SUM(import_value_usd) DESC
    ) AS import_rank

FROM imports

GROUP BY country_name;
```

---

## 💡 Business Insight

- Identified high-dependency import countries
- Tracked sourcing concentration
- Supported supply chain analysis
- Improved import monitoring

---

# 3️⃣ Trade Balance Trend Analysis

## 📌 Business Question

How is India’s trade balance changing over time?

---

## 💻 SQL Query

```sql
SELECT 
    trade_year,

    SUM(export_value_usd) AS total_exports,
    SUM(import_value_usd) AS total_imports,

    SUM(export_value_usd) -
    SUM(import_value_usd) AS trade_balance

FROM trade_data

GROUP BY trade_year

ORDER BY trade_year;
```

---

## 💡 Business Insight

- Measured trade surplus and deficit trends
- Monitored long-term economic performance
- Supported policy-level analysis
- Improved economic forecasting visibility

---

# 4️⃣ Commodity Contribution Analysis

## 📌 Business Question

Which commodities contribute the most to India’s trade value?

---

## 💻 SQL Query

```sql
SELECT 
    commodity_name,

    SUM(trade_value_usd) AS total_trade_value,

    RANK() OVER (
        ORDER BY SUM(trade_value_usd) DESC
    ) AS commodity_rank

FROM commodity_trade

GROUP BY commodity_name;
```

---

## 💡 Business Insight

- Identified high-value commodities
- Improved commodity-level visibility
- Supported sector performance analysis
- Helped identify strategic trade categories

---

# 5️⃣ Export Growth Momentum

## 📌 Business Question

How are exports growing year-over-year?

---

## 💻 SQL Query

```sql
SELECT 
    trade_year,

    total_exports,

    LAG(total_exports) OVER (
        ORDER BY trade_year
    ) AS previous_year_exports,

    total_exports -
    LAG(total_exports) OVER (
        ORDER BY trade_year
    ) AS export_growth

FROM yearly_exports;
```

---

## 💡 Business Insight

- Tracked export growth trends
- Measured economic momentum
- Supported future trade forecasting
- Improved long-term performance analysis

---

# 6️⃣ High Dependency Country Detection

## 📌 Business Question

Which countries dominate India’s import dependency?

---

## 💻 SQL Query

```sql
SELECT 
    country_name,

    SUM(import_value_usd) AS total_imports,

    NTILE(4) OVER (
        ORDER BY SUM(import_value_usd) DESC
    ) AS dependency_quartile

FROM imports

GROUP BY country_name;
```

---

## 💡 Business Insight

- Identified highly dependent trade partners
- Measured import concentration risk
- Supported diversification strategies
- Improved economic risk analysis

---

# 📈 Overall Business Impact

This project demonstrates how SQL analytics can help trade analysts and policymakers:

✅ Monitor trade performance  
✅ Identify high-value trade partners  
✅ Analyze commodity contribution  
✅ Detect import dependency risks  
✅ Support economic strategy planning  
✅ Forecast trade growth trends  
✅ Improve policy-level reporting  

---

# 🚀 Key Project Highlights

✔ Real-world trade analytics project  
✔ Advanced MySQL implementation  
✔ Business-focused KPI analysis  
✔ Economic intelligence reporting  
✔ Window function optimization  
✔ Country and commodity-level analysis  
✔ Recruiter-friendly SQL case study  

---

# 📁 Project Structure

```bash
India-Trade-Analytics/
│
├── datasets/
├── sql_queries/
├── README.md
└── project_summary.pdf
```

---

# 🔗 Medium Blog

Detailed project explanation:

👉 https://medium.com/@patelkp021/turning-trade-data-into-strategy-advanced-mysql-analysis-of-indias-import-export-trends-9dc6c6087fbe

---

# 👨‍💻 Author

## Karan Patel

Aspiring Data Analyst | SQL | Power BI | Business Intelligence | Trade Analytics

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

</div>
