# 🛒 Maven Market — Power BI Multi-National Retail Analytics

An end-to-end **Business Intelligence and Data Analytics project** built using Power BI, tracking retail performance across North America (USA, Canada, and Mexico).

The project processes transactional order streams and customer metrics to deliver executive-level insights, regional geospatial mapping, and product-brand profitability analysis.

---

## 🎯 Project Overview

**Maven Market** is a multi-national grocery chain with stores in the USA, Canada, and Mexico. This interactive dashboard monitors key operational metrics (Orders, Profit, Returns), visualizes sales distribution across geographic territories, tracks weekly revenue trends against a performance target, and highlights key strategic findings.

<img width="1920" height="1032" alt="Maven Market dashboard page" src="https://github.com/user-attachments/assets/46df3a7a-1edc-474b-93b5-e42a0a1ed869" />
<img width="1920" height="1032" alt="Maven Market performance notes page" src="https://github.com/user-attachments/assets/75390eed-1584-41ec-b32f-846f2a9a725e" />

*Screenshot 1: the `Dashboard` page. Screenshot 2: the `Notes` page.*

---

## 📁 Dataset

**Source:** the public **Maven Market** sample dataset published by Maven Analytics (the dataset used in their Power BI course). It is public practice data, not real company data.

- Period: 1997 and 1998 transactions, with a matching 1997–1998 returns table
- Scale: 1,560 products across 111 brands, plus customer, store, region, and calendar tables
- Geography: stores in the USA, Canada, and Mexico

---

## ⚙️ Steps & Methodology

### 🛠️ Data Preparation & Transformation
Raw transactional and lookup data was cleaned and structured in **Power Query**:
* Cleaning and standardizing the customer, product, store, and region tables.
* Data type updates across transactional dates, monetary fields, and key columns.
* Unpivoting and restructuring the geographical and regional tables.
* Building clean key relationships (Customer Key, Product Key, Store Key, Region Key).

---

### 🧩 Data Modeling
The model is a **star schema**, with transaction fact tables connected to the dimension tables behind them:

* **Fact Tables:** `Fact Sales` & `Fact Returns`
* **Dimension Tables:** `Dim Stores`, `Dim Customers`, `Dim Products`, `Dim Region`, `Dim Calendar`

---

### 📈 DAX & KPI Development
DAX measures for executive tracking and visual indicators:
* **Core Metrics:** Total Orders (113,668), Total Profit ($449,627), and Overall Profit Margin % (59.94%).
* **Time Intelligence:** current-month KPI cards comparing Orders (18,325 / +5.69%) and Profit ($71,682 / +5.61%) with the previous month.
* **Target Tracking:** Revenue vs. Target gauge ($120.16K achieved against a $119.48K target).
* **Return Rate Analysis:** brand-level return rates used to flag quality-control risks.

---

## 📊 Dashboard Key Features

1. **KPI Cards:** month-over-month change in Orders, Profit, and Returns against the previous month.
2. **Geospatial Analytics:** interactive map showing order volume and performance across store locations in the USA, Canada, and Mexico.
3. **Brand Performance Table:** product brands (e.g., Plato, BBB Best, Cormorant) with total orders, profit, margin %, and return rate, sorted by profit margin.
4. **Country Breakdown:** treemap visual highlighting order volume distribution by country.
5. **Revenue Trending:** weekly revenue trend line tracking sales seasonality over the period.
6. **Performance Notes:** a second report page with the executive findings (e.g., Portland reaching 1,000 sales in December, High Top returns doubling in Mexico, Plato driving the top profit margin at 63.55%).

Bookmarks control what each card and note shows, so the report opens on the summary view and reveals the detail on click.

---

## 🔄 BI Development Workflow

```text
Raw Retail Data (Stores, Products, Sales, Returns)
      ↓
  Power Query (ETL, Validation & Data Cleansing)
      ↓
  Star Schema Data Modeling & Relationships
      ↓
DAX KPI Measures (MoM Growth, Profit Margins, Target Gauges)
      ↓
Interactive Power BI Visuals & Geospatial Mapping
      ↓
Actionable Business Insights & Performance Notes
```

---

## 🧑‍💻 What I built

* Cleaned and shaped the raw tables in **Power Query**: standardised the customer, product, store, and region tables, corrected data types on the date and monetary columns, and unpivoted the geographical tables.
* Built the **star-schema model**, with `Fact Sales` and `Fact Returns` connected to the dimension tables.
* Wrote the **DAX measures** behind the KPI cards, the month-over-month comparisons, the revenue-vs-target gauge, and the brand-level return rate.
* Designed and built both report pages: `Dashboard` (KPI cards, map, country treemap, weekly revenue trend, revenue vs target, brand performance table) and `Notes` (the performance findings).

---

## 🛠️ Technologies

* Power BI
* Power Query (ETL)
* DAX (Data Analysis Expressions)
* Data Modeling (Star Schema)
* Geospatial Mapping
* Time Intelligence & Target Analytics

---

## 🚀 Strategic Takeaways

* **Top Profit Driver:** Plato products had the highest overall profit margin at 63.55% in 1998.
* **Regional Milestone:** Portland closed December with 1,000+ sales.
* **Quality-Control Flag:** High Top returns doubled in Mexico, from 4 to 8 items, at a 1.2% return rate, which is worth a supply-chain check.
