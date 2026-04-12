# 🌍 Global Energy Analytics Database (MySQL)

## 📌 Project Overview

This project implements a **relational database system** for analyzing global energy trends across multiple dimensions such as **consumption, production, emissions, GDP, and population**.

The solution is designed using **MySQL** with a focus on:

* Data normalization (3NF)
* Referential integrity using foreign keys
* Efficient bulk data ingestion using CSV files

This project simulates a **real-world data warehouse pipeline** for energy analytics and economic insights.

---

## 🎯 Objectives

* Design a **scalable relational schema** for multi-source energy datasets
* Enable **cross-domain analysis** (energy ↔ economy ↔ population)
* Ensure **data integrity and consistency** using constraints
* Support **analytical queries** for insights and reporting

---

## 🏗️ Database Schema

### Core Entities:

| Table Name    | Description                                   |
| ------------- | --------------------------------------------- |
| `country`     | Master table with unique country identifiers  |
| `consumption` | Energy consumption by country, year, and type |
| `production`  | Energy production metrics                     |
| `emission`    | CO₂ emissions and per capita emission data    |
| `gdp_3`       | GDP values per country and year               |
| `population`  | Population statistics                         |

---

## 🔗 Data Relationships

* Central key: `country.CID`
* All fact tables reference:

```
country.CID → consumption.country_cid  
country.CID → production.country_cid  
country.CID → emission.country_cid  
country.CID → gdp_3.country_cid  
country.CID → population.country_cid  
```

This ensures **referential integrity and consistency across datasets**.

---

## ⚙️ Key Features

✅ Normalized relational schema (3NF)
✅ Foreign key constraints with cascade updates
✅ Bulk ingestion using `LOAD DATA LOCAL INFILE`
✅ Modular staging tables for ETL workflow
✅ Supports analytical and reporting queries
✅ Designed for scalability and extensibility

---

## 📂 Required Dataset Files

Ensure the following CSV files are available:

* `country_3.csv`
* `consum_3.csv`
* `emission_3.csv`
* `gdp_3.csv`
* `population_3.csv`
* `production_3.csv`

---

## ▶️ Setup & Execution

### Step 1: Enable Local File Loading

```sql
SET GLOBAL local_infile = 1;
```

### Step 2: Run SQL Script

```sql
SOURCE energy_database.sql;
```

### Step 3: Verify Tables

```sql
SHOW TABLES;
```

---

## 📊 Sample Analytical Queries

### 🔹 Total Energy Consumption by Country

```sql
SELECT country, SUM(consumption) AS total_consumption
FROM consumption
GROUP BY country;
```

### 🔹 Year-wise Global Emissions

```sql
SELECT year, SUM(emission) AS total_emission
FROM emission
GROUP BY year
ORDER BY year;
```

### 🔹 GDP vs Energy Consumption Analysis

```sql
SELECT g.country, g.year, g.value AS gdp, c.consumption
FROM gdp_3 g
JOIN consumption c
ON g.country = c.country AND g.year = c.year;
```

---

## ⚠️ Important Notes

* Ensure MySQL has permission to access local CSV files
* Use `LOCAL` keyword if loading from client system
* Verify column formats before ingestion (INT, DOUBLE, etc.)

---

## 🛠️ Tech Stack

* **Database:** MySQL
* **Language:** SQL (DDL + DML)
* **Data Source:** CSV files
* **Concepts Used:**

  * Data Modeling
  * ETL (Extract, Transform, Load)
  * Data Warehousing
  * Relational Integrity

---

## 🚀 Future Enhancements

* Add indexing for performance optimization
* Build materialized views for faster analytics
* Integrate with Python (Pandas, SQLAlchemy)
* Develop dashboards using Power BI / Tableau
* Automate ETL pipeline using Airflow

---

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
