# 🛒 Maven Market — Power BI Multi-National Retail Analytics

An end-to-end **Business Intelligence and Data Analytics project** built using Power BI, tracking global retail performance across North America (USA, Canada, and Mexico).

The project processes transactional order streams and customer metrics to deliver high-level executive insights, regional geospatial mapping, and product-brand profitability analysis.

---

## 🎯 Project Overview

**Maven Market** is a multi-national grocery chain operating across multiple countries. This interactive dashboard monitors key operational metrics (Orders, Profit, Returns), visualizes sales distribution across geographic territories, tracks weekly revenue trends against performance targets, and highlights key strategic findings.

<img width="1920" height="1032" alt="Screenshot 2026-07-18 100957" src="https://github.com/user-attachments/assets/46df3a7a-1edc-474b-93b5-e42a0a1ed869" />
<img width="1920" height="1032" alt="Screenshot 2026-07-18 102323" src="https://github.com/user-attachments/assets/75390eed-1584-41ec-b32f-846f2a9a725e" />


---

## ⚙️ Steps & Methodology

### 🛠️ Data Preparation & Transformation
Raw transactional and lookup data was cleaned and structured in **Power Query**:
* Cleaning and standardizing customer, product, store, and region tables.
* Data type updates across transactional dates, monetary fields, and key columns.
* Unpivoting and restructuring geographical and regional datasets.
* Establishing clean key relationships (Customer Key, Product Key, Store Key, Region Key).

---

### 🧩 Data Modeling
The data architecture relies on a structured **Star Schema** connecting transaction fact tables to normalized dimension lookups:

* **Fact Tables:** `Fact Sales` & `Fact Returns`
* **Dimension Tables:** `Dim Stores`, `Dim Customers`, `Dim Products`, `Dim Region`, `Dim Calendar`

---

### 📈 DAX & KPI Development
Developed DAX measures for executive tracking and visual indicators:
* **Core Metrics:** Total Orders (113,668), Total Revenue, Total Profit ($449,627), and Overall Profit Margin % (59.94%).
* **Time Intelligence:** Current Month KPI cards comparing Orders (18,325 / +5.69%), Profit ($71,682 / +5.61%), and Returns (496 / -2.9%) against previous month targets.
* **Target Tracking:** Revenue vs. Target gauge visual ($120.16K achieved vs. $119.40K target).
* **Return Rate Analysis:** Measuring brand-level return rates to flag quality control risks.

---

## 📊 Dashboard Key Features

1. **Executive Cards:** Real-time KPI summaries showing Month-over-Month (MoM) growth trends for Orders, Profit, and Returns.
2. **Geospatial Analytics:** Interactive map visual displaying order volume and performance across North American store locations (USA, Canada, Mexico).
3. **Brand Performance Table:** Detailed breakdown of product brands (e.g., Plato, BBB Best, Cormorant) sorted by total orders, profit, margin %, and return rates.
4. **Country Breakdown:** Treemap visual highlighting order volume distribution by country.
5. **Revenue Trending:** Weekly revenue trend line tracking sales seasonality over time.
6. **Performance Notes:** Dedicated executive summary view highlighting critical business findings (e.g., Portland reaching 1,000 sales in December, High Top returns doubling in Mexico, Plato driving top profit margins at 63.55%).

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
## 🛠️ Technologies
* Power BI

* Power Query (ETL)

* DAX (Data Analysis Expressions)

* Data Modeling (Star Schema)

* Geospatial Mapping

* Time Intelligence & Target Analytics

## 🚀 Strategic Takeaways
* Top Profit Drivers: Plato products yielded the highest overall profit margin at 63.55%.

* Regional Milestones: Portland hit a major sales milestone, closing December with 1,000+ sales.

* <img width="1920" height="1032" alt="Screenshot 2026-07-18 102323" src="https://github.com/user-attachments/assets/e01ad08c-e144-497b-b15b-1a382f06dbf1" />
<img width="1920" height="1032" alt="Screenshot 2026-07-18 100957" src="https://github.com/user-attachments/assets/d8d84319-c9d5-4e03-814a-57ab1248772c" />
Quality Control Flags: High Top product returns doubled in Mexico (from 4 to 8 items), reaching a 1.2% return rate that requires supply chain review.
