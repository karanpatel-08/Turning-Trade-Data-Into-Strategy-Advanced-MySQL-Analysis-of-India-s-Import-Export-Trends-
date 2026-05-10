# 🌍 Turning Trade Data into Strategy: Advanced MySQL Analysis of India’s Import–Export Trends (2010–2021)

<div align="center">

![MySQL](https://img.shields.io/badge/MySQL-Advanced-blue?style=for-the-badge&logo=mysql)
![Trade Analytics](https://img.shields.io/badge/Domain-Trade%20Analytics-success?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Analytics-Business%20Intelligence-orange?style=for-the-badge)
![SQL Case Study](https://img.shields.io/badge/Project-SQL%20Case%20Study-red?style=for-the-badge)

</div>

---

# 📌 Introduction

In global commerce, data is not just history — it is strategy.

For a fast-developing economy like India, international trade plays a decisive role in shaping industrial growth, supply chains, and global competitiveness. For exporters, importers, and market intelligence teams, understanding how, where, and what India trades over time is essential for making informed business decisions.

This project presents an advanced MySQL analysis of India’s import–export data from 2010 to 2021, transforming raw trade records into actionable business insights using structured SQL analytics.

Rather than focusing on dashboards or visual tools, this project emphasizes query-driven intelligence, mirroring how real-world analysts work with large trade datasets.

---

# 📂 Dataset Overview

## Context

The dataset captures India’s international trade activity across commodities classified under the HS2 (Harmonized System — 2 digit) basket. Trade between nations is a fundamental pillar of economic development, and this dataset allows a long-term evaluation of India’s trade evolution across commodities and partner countries.

According to Kaggle.com the data was formally requested from the Department of Commerce, Government of India, using Python.

Dataset was taken from Kaggle.com.

---

## Content

- Import and export values in million USD
- Time period: 2010–2021
- Commodity-wise (HS code) and country-wise trade records
- Tidy, relational structure suitable for analytical SQL

Each row represents a single trade observation, enabling precise aggregation, ranking, and trend analysis.

---

# 🎯 Stakeholder Focus

This analysis is designed for:

## Business & Market Intelligence Teams
(Exporters, Importers, Trade Analysts, Strategy Teams)

The insights help stakeholders:

- Identify growth and decline trends
- Assess concentration and dependency risks
- Spot expansion and import substitution opportunities
- Understand structural shifts in trade relationships

---

# 🧠 Analytical Framework

The database follows a clean analytical model:

- `exports` – Export fact table
- `imports` – Import fact table
- `commodity` – Commodity dimension
- `country` – Country dimension

The project uses advanced MySQL concepts, including:

- Common Table Expressions (CTEs)
- Window functions (`RANK`, `LAG`, cumulative aggregations)
- Subqueries and conditional logic
- Aggregation and time-series analysis

---

# 📊 Key Business Insights

Below are the 10 core insights extracted from the dataset.

---

# 1️⃣ Commodity Growth vs Decline

## 📌 Business Question

Which commodities have shown consistent export growth over 2010–2021, and which are declining?

---

## 🎯 Why it matters

Helps businesses focus on structurally growing commodities and exit or rethink declining segments.

---

## 💻 SQL Query

```sql
WITH yearly_exports AS (
    SELECT
        HSCode,
        Commodity,
        year,
        SUM(value) AS yearly_value
    FROM exports
    GROUP BY HSCode, Commodity, year
),

growth_summary AS (
    SELECT
        HSCode,
        Commodity,

        MIN(CASE WHEN year = 2010 THEN yearly_value END) AS value_2010,

        MIN(CASE WHEN year = 2021 THEN yearly_value END) AS value_2021

    FROM yearly_exports
    GROUP BY HSCode, Commodity
)

SELECT
    HSCode,
    Commodity,
    value_2010,
    value_2021,

    (value_2021 - value_2010) AS absolute_growth

FROM growth_summary

WHERE value_2010 IS NOT NULL
AND value_2021 IS NOT NULL

ORDER BY absolute_growth DESC;
```

---

# 2️⃣ Top Export Destinations by Year

## 📌 Business Question

For each year, which top 5 countries contributed the highest share of India’s exports?

---

## 🎯 Why it matters

Supports market prioritization and reveals shifts in geopolitical and trade focus.

---

## 💻 SQL Query

```sql
WITH country_year_exports AS (
    SELECT
        year,
        country,

        SUM(value) AS total_exports

    FROM exports

    GROUP BY year, country
),

ranked_exports AS (
    SELECT
        year,
        country,
        total_exports,

        RANK() OVER (
            PARTITION BY year
            ORDER BY total_exports DESC
        ) AS country_rank

    FROM country_year_exports
)

SELECT
    year,
    country,
    total_exports,
    country_rank

FROM ranked_exports

WHERE country_rank <= 5

ORDER BY year, country_rank;
```

---

# 3️⃣ Trade Concentration & Dependency Risk

## 📌 Business Question

Which commodities are highly dependent on a small number of partner countries?

---

## 🎯 Why it matters

Identifies concentration risk and exposure to geopolitical or supply chain disruptions.

---

## 💻 SQL Query

```sql
WITH commodity_country_trade AS (
    SELECT
        Commodity,
        country,

        ROUND(SUM(value),2) AS trade_value

    FROM exports

    GROUP BY Commodity, country
),

commodity_totals AS (
    SELECT
        Commodity,

        ROUND(SUM(trade_value),2) AS total_trade

    FROM commodity_country_trade

    GROUP BY Commodity
),

ranked_countries AS (
    SELECT
        cct.Commodity,
        cct.country,
        cct.trade_value,
        ct.total_trade,

        RANK() OVER (
            PARTITION BY cct.Commodity
            ORDER BY cct.trade_value DESC
        ) AS rnk

    FROM commodity_country_trade cct

    JOIN commodity_totals ct
        ON cct.Commodity = ct.Commodity
)

SELECT
    Commodity,
    country,
    trade_value,

    ROUND(trade_value / total_trade, 2) AS concentration_ratio

FROM ranked_countries

WHERE rnk = 1
AND (trade_value / total_trade) >= 0.5

ORDER BY concentration_ratio DESC;
```

---

# 4️⃣ Trade Balance by Commodity

## 📌 Business Question

How has India’s trade balance (exports − imports) evolved year over year for each commodity?

---

## 🎯 Why it matters

Highlights surplus vs deficit commodities and informs policy and sourcing strategies.

---

## 💻 SQL Query

```sql
WITH export_yearly AS (
    SELECT
        year,
        HSCode,
        Commodity,

        ROUND(SUM(value),2) AS export_value

    FROM exports

    GROUP BY year, HSCode, Commodity
),

import_yearly AS (
    SELECT
        year,
        HSCode,
        Commodity,

        ROUND(SUM(value),2) AS import_value

    FROM imports

    GROUP BY year, HSCode, Commodity
)

SELECT
    e.year,
    e.HSCode,
    e.Commodity,
    e.export_value,
    i.import_value,

    (e.export_value - i.import_value) AS trade_balance

FROM export_yearly e

JOIN import_yearly i
    ON e.year = i.year
    AND e.HSCode = i.HSCode

ORDER BY e.HSCode, e.year;
```

---

# 5️⃣ Emerging Trade Partners

## 📌 Business Question

Which countries have newly emerged as export destinations or import sources in recent years?

---

## 🎯 Why it matters

Helps businesses identify new markets and early-stage trade relationships.

---

## 💻 SQL Query

```sql
SELECT
    country,

    ROUND(SUM(value),2) AS recent_export_value

FROM exports

WHERE year >= 2018

AND country NOT IN (
    SELECT DISTINCT country
    FROM exports
    WHERE year < 2018
)

GROUP BY country

ORDER BY recent_export_value DESC;
```

---

# 6️⃣ Year-on-Year Growth & Structural Breaks

## 📌 Business Question

What is the year-on-year growth or decline rate for each commodity, and where do major shifts occur?

---

## 🎯 Why it matters

Detects structural changes caused by policy shifts, global events, or demand changes.

---

## 💻 SQL Query

```sql
WITH yearly_trade AS (
    SELECT
        HSCode,
        Commodity,
        year,

        SUM(value) AS trade_value

    FROM exports

    GROUP BY HSCode, Commodity, year
),

yoy_calc AS (
    SELECT
        HSCode,
        Commodity,
        year,
        trade_value,

        COALESCE(
            LAG(trade_value) OVER (
                PARTITION BY HSCode
                ORDER BY year
            ),
        "-") AS prev_year_value

    FROM yearly_trade
)

SELECT
    HSCode,
    Commodity,
    year,
    trade_value,
    prev_year_value,

    COALESCE(
        ROUND(
            (trade_value - prev_year_value) / prev_year_value * 100,
            2
        ),
    "-") AS yoy_growth_percent

FROM yoy_calc

ORDER BY HSCode, year;
```

---

# 7️⃣ Volatility & Stability Across Commodities

## 📌 Business Question

Which commodities show high volatility versus stable trade behavior over time?

---

## 🎯 Why it matters

Supports risk assessment, forecasting reliability, and long-term planning.

---

## 💻 SQL Query

```sql
WITH yearly_trade AS (
    SELECT
        HSCode,
        Commodity,
        year,

        SUM(value) AS trade_value

    FROM exports

    GROUP BY HSCode, Commodity, year
),

volatility_calc AS (
    SELECT
        HSCode,
        Commodity,

        ROUND(AVG(trade_value),2) AS avg_trade_value,

        ROUND(STDDEV(trade_value),2) AS volatility

    FROM yearly_trade

    GROUP BY HSCode, Commodity
)

SELECT
    HSCode,
    Commodity,
    avg_trade_value,
    volatility

FROM volatility_calc

ORDER BY volatility DESC;
```

---

# 8️⃣ Fastest-Growing Trade Partners (Cumulative)

## 📌 Business Question

Which countries show the fastest cumulative growth in trade value with India?

---

## 🎯 Why it matters

Identifies strengthening bilateral relationships and long-term growth partners.

---

## 💻 SQL Query

```sql
WITH yearly_trade AS (
    SELECT
        country,
        year,

        SUM(value) AS trade_value

    FROM exports

    GROUP BY country, year
),

cumulative_trade AS (
    SELECT
        country,
        year,

        ROUND(
            SUM(trade_value) OVER (
                PARTITION BY country
                ORDER BY year
                ROWS BETWEEN UNBOUNDED PRECEDING
                AND CURRENT ROW
            ),
        2) AS cumulative_value

    FROM yearly_trade
)

SELECT
    country,

    MAX(cumulative_value) AS total_cumulative_trade

FROM cumulative_trade

GROUP BY country

ORDER BY total_cumulative_trade DESC;
```

---

# 9️⃣ Top-10 Commodity Consistency

## 📌 Business Question

Which commodities consistently remain in the top 10 by trade value across multiple years?

---

## 🎯 Why it matters

Distinguishes core trade commodities from short-term or cyclical performers.

---

## 💻 SQL Query

```sql
WITH yearly_trade AS (
    SELECT
        year,
        HSCode,
        Commodity,

        SUM(value) AS trade_value

    FROM exports

    GROUP BY year, HSCode, Commodity
),

ranked_trade AS (
    SELECT
        year,
        HSCode,
        Commodity,
        trade_value,

        DENSE_RANK() OVER (
            PARTITION BY year
            ORDER BY trade_value DESC
        ) AS trade_rank

    FROM yearly_trade
)

SELECT
    HSCode,
    Commodity,

    COUNT(DISTINCT year) AS years_in_top_10

FROM ranked_trade

WHERE trade_rank <= 10

GROUP BY HSCode, Commodity

ORDER BY years_in_top_10 DESC;
```

---

# 🔟 Import vs Export Gap Analysis

## 📌 Business Question

Where do import and export trends diverge for the same commodity?

---

## 🎯 Why it matters

Reveals import substitution opportunities and potential areas for domestic capacity expansion.

---

## 💻 SQL Query

```sql
WITH export_yearly AS (
    SELECT
        year,
        HSCode,
        Commodity,

        ROUND(SUM(value),2) AS export_value

    FROM exports

    GROUP BY year, HSCode, Commodity
),

import_yearly AS (
    SELECT
        year,
        HSCode,
        Commodity,

        ROUND(SUM(value),2) AS import_value

    FROM imports

    GROUP BY year, HSCode, Commodity
)

SELECT
    e.year,
    e.HSCode,
    e.Commodity,
    e.export_value,
    i.import_value,

    ROUND((i.import_value - e.export_value),2) AS trade_gap

FROM export_yearly e

JOIN import_yearly i
    ON e.year = i.year
    AND e.HSCode = i.HSCode

ORDER BY trade_gap DESC;
```

---

# 🌟 Why This Project Stands Out

- Focuses on decision-oriented SQL analytics, not just reporting
- Mirrors real-world workflows used by trade and strategy teams
- Demonstrates strong command of advanced MySQL
- Converts raw data into business-ready insights

This project is intentionally built to reflect the expectations of Business Analyst and Market Intelligence roles.

---

# 📌 Conclusion

Trade data tells a story — but only when asked the right questions.

By applying advanced MySQL techniques to India’s import–export data, this project uncovers trends, risks, and opportunities that are directly relevant to businesses operating in global markets.

This analysis demonstrates how SQL can be used as a strategic tool, transforming large trade datasets into insights that support smarter, data-driven decisions.

Thank you for reading. Feel free to share feedback or discuss insights.

---

# 📁 Project Structure

```bash
India-Import-Export-Trade-Analysis/
│
├── datasets/
├── sql_queries/
├── README.md
└── project_summary.pdf
```

---

# 🔗 Medium Blog

👉 https://medium.com/@patelkp021/turning-trade-data-into-strategy-advanced-mysql-analysis-of-indias-import-export-trends-9dc6c6087fbe

---

# 👨‍💻 Author

## Karan Patel

Aspiring Data Analyst | SQL | Power BI | Business Intelligence | Trade Analytics

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

</div>
