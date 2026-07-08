# Summit Outfitters — Sales Analysis
### Power BI End-to-End Data Analytics Project

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![Power Query](https://img.shields.io/badge/Power%20Query-M-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Business Scenario

Summit Outfitters is a fast-growing US retailer of outdoor and adventure gear — tents, footwear, apparel, packs, navigation, and cooking equipment — selling online and through physical stores. The company had grown for three years on instinct and spreadsheets with no formal data analysis.

As the incoming data analyst, I was handed three years of raw order exports (never cleaned), a product list, and a customer file, and asked to build one report that finally tells leadership how the business is actually doing.

---

## Key Findings

| Question | Answer |
|---|---|
| Total Revenue (3 years) | **$2.90M** |
| Total Cost (COGS) | **$1.63M** |
| Gross Profit | **$1.28M** |
| Profit Margin | **44%** |
| YoY Revenue Growth (2022→2023) | **+33%** |
| Top Category by Profit | **Tent — $407K** |
| Top Region by Profit | **West — $562K (44% of total)** |
| FY2024 Target Progress | **$644K of $1.55M (42%) — to August** |
| Peak Season | **April – August (Q2–Q3)** |
| Dominant Sales Channel | **Online — $1.89M (65%)** |

---

## Dashboard

> *Screenshot of the full report dashboard*

![Dashboard](assets/Dashboard.png)

---

## Project Structure

```
summit-outfitters-powerbi/
  Summit_Outfitters_project.pbix        (Power BI report file)
  presentation/
    PowerBi Project 1 - Summit Outfitters.pptx   (Full slide deck, 19 slides)
  assets/
    Dashboard.png                        (Dashboard screenshot)
  README.md
```
## Data Pipeline

### Source Files
Six raw CSV exports — never previously cleaned:

| File | Description |
|---|---|
| `summit_orders_2022/2023/2024.csv` | Three yearly order exports (fact table) |
| `summit_customers.csv` | Customer list — name, segment, city, state |
| `summit_products.csv` | Product list with category, subcategory, unit cost |
| `summit_state_region.csv` | US state → sales region lookup |

**Total: 6,712 raw rows → 6,700 after deduplication**

---

### Data Cleaning (Power Query)

8 data quality issues identified and resolved before modelling:

| Issue | Fix Applied |
|---|---|
| Order Date stored as Text | Change Type Using Locale (English US, MM/DD/YYYY) — applied directly from Text to avoid silent day/month swaps |
| Unit Price had `$` symbol prefix | Replace Values (`$` → `""`) then Change Type to Fixed Decimal. Verified no commas present before applying |
| Discount column had nulls | Replace Values (null → 0) — business logic: null means no discount, not unknown data |
| Customer Name was one combined field | Split Column by Space delimiter → First Name + Last Name |
| Channel: casing and whitespace | Trim + Capitalise Each Word → 10 distinct values reduced to 2 (Store, Online) |
| Segment: leading spaces | Trim + standardise casing → 8 distinct values reduced to 3 |
| State: all-caps variants | Standardise casing → 84 distinct values reduced to 26 (correct US state count) |
| Category: spelling variants | Replace Values → 17 variants (e.g. Foot Wear, Shoes) reduced to 6 clean categories |
| Duplicate order rows | Appended 3 files first (6,712 rows), then Remove Duplicates on Order ID → 12 duplicates removed, 6,700 clean rows |

**Import mode** used over DirectQuery — pulls a copy into Power BI's memory, enabling full Power Query profiling and transformation before any data reaches the report.

---

### Data Model (Star Schema)

```
                DateTable (dimension)
                        |
                        |
summit_products ---- summit_orders (fact) ---- summit_customers
   (dimension)                                     (dimension)
```

- 4 relationships: all **One-to-Many**, **Single cross-filter direction**
- Date table built via DAX `CALENDARAUTO()`, marked as Date Table
- Month Name sorted by Month Number column
- Key columns hidden; numeric columns set to Don't Summarize

---

## DAX Measures

### Core Measures

```dax
Total Revenue = SUM(Orders[Discounted Sales Price])

Total Cost = SUMX(Orders, Orders[Quantity] * RELATED(Products[Unit Cost]))

Total Profit = [Total Revenue] - [Total Cost]

Profit Margin % =
VAR Revenue = [Total Revenue]
VAR Profit  = [Total Profit]
RETURN DIVIDE(Profit, Revenue)
```

### Filter Context

```dax
-- % of total revenue across all categories
% of Total Revenue =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(summit_products)))

-- % within a specific category
% of Category =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLEXCEPT(summit_products, summit_products[Category])))

-- Single region measure
Revenue West =
CALCULATE([Total Revenue], summit_customers[Region] = "West")
```

### Time Intelligence

```dax
Revenue YTD =
TOTALYTD([Total Revenue], DateTable[Date])

Revenue LY =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DateTable[Date]))

Revenue YoY% =
DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY])

Rolling 3-Month Revenue =
CALCULATE([Total Revenue], DATESINPERIOD(DateTable[Date], MAX(DateTable[Date]), -3, MONTH))
```

### Calculated Columns

```dax
-- Orders table
Product Price = Orders[Quantity] * Orders[Unit Price]

Discounted Sales Price = Orders[Product Price] - (Orders[Discount] × Orders[Product Price])

-- Customers table
Revenue per Customer = CALCULATE([Total Revenue])

Customer Tier =
SWITCH(TRUE(),
    [Revenue per Customer] < 10000, "Low Value",
    [Revenue per Customer] < 15000, "Mid Value",
    "High Value"
)

-- Discount Impact Analysis
Discount Band =
SWITCH(TRUE(),
    Orders[Discount] = 0,    "0% Discount",
    Orders[Discount] <= 0.10, "1-10% Discount",
    Orders[Discount] <= 0.20, "11-20% Discount",
    Orders[Discount] <= 0.30, "21-30% Discount",
    "31%+ Discount"
)
```

---

## Business Questions Answered

**Q1 — Revenue, Cost, Profit, Margin?**
$2.90M revenue | $1.63M COGS | $1.28M profit | **44% margin** — 44 cents of every dollar becomes profit.

**Q2 — Is the business growing?**
Yes. Revenue grew from $967K (2022) to $1.29M (2023) — **+33% YoY**. 2024 is partial (Jan–Aug only) at $644K, tracking consistently with prior years.

**Q3 — Which categories and regions drive the most profit?**
**Tent leads** at $407K profit (32% of category total). **West dominates** regionally at $562K profit (44% of total). Tent products × West region customers are Summit's core profit engine.

**Q4 — Are we on track vs the $1.55M FY2024 target?**
**$644K reached by August 2024 (42% of target).** ~$906K needed in Q4. With peak season (Apr–Aug) behind us and seasonal drop-off ahead, the target is at risk without a Q4 promotional push.

**Q5 — Where are customers geographically?**
Customers across **26 US states**, revenue heavily concentrated in the West. West alone = 44% of total revenue ($1.27M). Top state: California ($186K), followed by Oregon ($185K).

**Q6 — Which segments and channels matter most?**
**Retail segment** dominates at $2M (69%). **Online channel** leads at $1.89M (65%) vs Store at $1.01M (35%) — Summit is primarily a digital retailer. Wholesale at $150K (5%) is underperforming.

**Q7 — When does Summit sell most?**
Clear and consistent **seasonal bell curve peaking April–August** (Q2–Q3) across all three years, driven by outdoor and camping season. November–January are the quietest months. Pattern is structural — holds across all years.

**Discount Impact Analysis**
Orders with no discount carry the highest margin at **47.38%**. Each discount tier erodes margin: 1–10% band → 43.06%, 11–20% → 36.53%, 21–30% → **29.93%** — a 17.45 percentage point drop from top to bottom. Deeper discounting is not driving proportional revenue growth.

---

## Dashboard Visuals

The report is built as one coordinated dashboard page with a mobile layout:

- **KPI Cards** — Total Revenue, Total Profit, Profit Margin %
- **Gauge** — Revenue 2024 vs $1.55M FY2024 target
- **Line Chart** — Total Revenue by Month × Year (seasonal trend + RUNNINGSUM visual calculation)
- **Bar Chart** — Total Profit by Category and by Region
- **Filled Map** — Revenue by State (colour-coded by region)
- **Matrix** — Revenue × Region × Year

---

## Tools & Skills Demonstrated

| Area | Detail |
|---|---|
| **Tool** | Power BI Desktop |
| **Data prep** | Power Query (M) — profiling, cleaning, appending, merging |
| **Modelling** | Star schema, DAX calculated tables, relationships |
| **DAX** | SUM, SUMX, CALCULATE, ALL, ALLEXCEPT, RELATED, SWITCH, VAR/RETURN, DIVIDE, TOTALYTD, SAMEPERIODLASTYEAR, DATESINPERIOD |
| **Visualisation** | Cards, gauge, line, bar, filled map, matrix, mobile layout, visual calculations |
| **Communication** | 7 business questions answered with figures; insight summary; recommendations |

---

## About

Built as part of the **Newto Training PL-300 Power BI Certification Course** — Capstone Project 1.
Assessed score: **Distinction**.

*Adarsh Kumar Singh — 2026*
