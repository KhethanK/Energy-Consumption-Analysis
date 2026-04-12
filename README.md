# 🌍 Energy Analytics Data Platform (MySQL)

## 📌 Overview

This project implements a **relational data analytics platform** for analyzing global energy trends, integrating multiple datasets including:

* ⚡ Energy Consumption
* 🏭 Energy Production
* 🌫️ CO₂ Emissions
* 💰 GDP
* 👥 Population

The system is built using **MySQL** and follows a structured **data modeling + analytical querying approach**, enabling deep insights into energy-economy relationships.

---

## 🎯 Business Problem

Understanding the relationship between:

* Energy usage
* Economic growth
* Environmental impact

is critical for:

* Policy making
* Sustainability analysis
* Economic forecasting

This project simulates a **real-world analytics database** used in energy and economic intelligence systems.

---

## 🏗️ Database Schema

### 🔹 Core Tables

| Table Name     | Description                               |
| -------------- | ----------------------------------------- |
| `country`      | Master reference table (unique countries) |
| `consum_3`     | Energy consumption dataset                |
| `production_3` | Energy production dataset                 |
| `emission_3`   | Emission metrics (including per capita)   |
| `gdp_3`        | GDP values                                |
| `population_3` | Population data                           |

---

## 🔗 Data Model

* Central entity: **`country`**
* All datasets are connected via **country + year**
* Supports **time-series + cross-domain analysis**

### Relationships:

```
country → consum_3
country → production_3
country → emission_3
country → gdp_3
country → population_3
```

---

## 📊 Key Analytical Capabilities

This project goes beyond schema design and includes **real-world analytical SQL queries**:

### 🔹 1. Comparative Analysis

* Top countries by GDP
* Emission comparison across countries
* Production vs consumption analysis

### 🔹 2. Trend Analysis

* Year-over-year global emissions
* GDP growth trends per country
* Population vs emissions correlation

### 🔹 3. Ratio & Per Capita Metrics

* Emission-to-GDP ratio
* Energy consumption per capita
* Production per capita

### 🔹 4. Global Insights

* Global emission share (%) by country
* Top population countries vs emissions
* Average GDP, emission, population trends

---

## 📌 Sample Queries

### 🔥 Emission to GDP Ratio

```sql
SELECT e.country, e.year,
SUM(e.emission)/SUM(g.value) AS emission_to_gdp_ratio
FROM emission_3 e
JOIN gdp_3 g
ON e.country = g.country AND e.year = g.year
GROUP BY e.country, e.year;
```

### 🌍 Global Emission Trend

```sql
SELECT year, SUM(emission) AS total_emissions
FROM emission_3
GROUP BY year
ORDER BY year;
```

### ⚡ Energy Consumption vs Production

```sql
SELECT p.country, p.year,
SUM(p.production) AS production,
SUM(c.consumption) AS consumption
FROM production_3 p
JOIN consum_3 c
ON p.country = c.country AND p.year = c.year
GROUP BY p.country, p.year;
```

---

## ⚙️ Setup Instructions

### Step 1: Create Database

```sql
CREATE DATABASE my_sql_proj;
USE my_sql_proj;
```

### Step 2: Load Data

Ensure all CSV files are available and run:

```sql
LOAD DATA LOCAL INFILE 'file.csv' INTO TABLE table_name;
```

### Step 3: Run Queries

Execute analytical queries from the script to generate insights.

---

## 🛠️ Tech Stack

* **Database:** MySQL
* **Language:** SQL
* **Concepts:**

  * Data Modeling
  * ETL (Extract, Transform, Load)
  * Analytical SQL
  * Joins & Window Functions
  * Aggregations & KPIs

---

## 🧠 Key Learnings

* Designing normalized relational schemas
* Writing optimized analytical SQL queries
* Performing multi-table joins for insights
* Implementing time-series analysis
* Building real-world data analytics workflows

---

## 🚀 Future Enhancements

* Add indexing for performance optimization
* Convert to **data warehouse (star schema)**
* Integrate with **Python (Pandas + SQLAlchemy)**
* Build dashboards in **Power BI / Tableau**
* Automate ETL using **Airflow**

---

## 📁 Project Structure

```
energy-analytics/
│
├── sql/
│   ├── schema.sql
│   ├── queries.sql
│
├── data/
│   ├── *.csv
│
├── assets/
│   └── erd.png
│
└── README.md
```

## 🤝 Contribution

Contributions are welcome. Feel free to fork the repo and submit a pull request.

---

## 👨‍💻 Author

**Khethan Kalluru**

---

## 📬 Contact

For queries or collaboration:

* LinkedIn: https://www.linkedin.com/in/khethan-kalluru-7723aa376/
* Email: khethankalluru05@gmail.com

---

## ⭐ If you found this useful

Give this repo a star ⭐ — it helps visibility!
