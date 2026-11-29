# Pre-Owned Car Resale Market Analysis (India, 2021) — Power BI Dashboard

## Dashboard Preview
![Dashboard Preview](dashboard_preview.PNG)

## Project Overview
An end-to-end exploratory data analysis and interactive business intelligence dashboard built in **Microsoft Power BI** using a **Power Query–driven modeling approach**. The report analyzes **3,364 pre-owned car listings** across **8 major Indian metro cities** (2021 dataset) to uncover pricing trends, brand positioning, depreciation by vehicle age and mileage, and ownership patterns.

---

## Key Analytical Insights
* **Market Scale & Pricing:** Across **3,364** deduplicated listings, the average resale price is **₹4.34 Lakhs** (₹4,33,709) with a median of **₹3.65 Lakhs**, reflecting upward skew from premium and luxury models (up to ₹36.00 Lakhs).
* **Ownership Profile:** **71.3%** (**2,400** cars) are **1st Owner** vehicles, which command significantly higher resale values than 2nd- and 3rd-owner listings.
* **Brand Dominance vs. Value Retention:** **Maruti** (1,665 listings) and **Hyundai** (823 listings) account for roughly **74%** of total market volume, while **Toyota** leads the top-volume brands in average resale value (**₹7.07 Lakhs**) despite higher average mileage.
* **Regional Variations:** **Ahmedabad** (₹4.29L median / ₹4.83L avg) and **Chennai** (₹4.25L median / ₹4.61L avg) show the strongest resale price levels, whereas **Bengaluru** and **New Delhi** offer lower median entry prices (~₹3.40L).
* **Depreciation Drivers:** Newer model years (2018–2021) and low-mileage vehicles (`0–30k km`, averaging **₹4.95 Lakhs**) retain substantially higher resale value compared to older or high-mileage inventory.

---

## Dataset Summary
* **Source File:** `Pre-Owned Car Resale in India-2021.csv`
* **Raw Records:** 3,365 rows $\rightarrow$ **3,364 cleaned listings** (1 exact duplicate removed)
* **Core Attributes:** `model_year`, `maker`, `model_name`, `city`, `distance_covered (km)`, `fuel_type`, `pre_owner`, `price (₹)`

---

## End-to-End Methodology (Power Query & Power BI)

### 1. Data Cleaning & Feature Engineering (Power Query Editor)
Instead of relying on complex DAX measures, all business logic, flags, and segmentation buckets were engineered directly in **Power Query** so visuals aggregate natively:
* **Deduplication & Indexing:** Removed 1 exact duplicate record and added a 1-based **`listing_id`** index column to preserve row-level granularity.
* **Data Type Standardization:** Enforced `Whole Number` for year, distance, and rupee price, and `Decimal Number` for normalized pricing.
* **Unit Normalization (`Price (Lakhs)`):** Created a custom column (`[#"price (₹)"] / 100000`) to display resale prices cleanly in ₹ Lakhs.
* **Ownership Indicator (`Is_1st_Owner`):** Created a binary conditional column (`1` for `"1st Owner"`, `0` otherwise) to compute the **71.3% 1st Owner Share** via native `Average` aggregation.
* **Mileage Segmentation (`Distance Group` + Sort Column):** Categorized vehicles into `0 - 30k km`, `30 - 60k km`, `60 - 100k km`, and `100k+ km` with a dedicated numeric sort column for chronological axis ordering.

### 2. Interactive Dashboard Architecture
* **Dynamic Slicers:** Filter the entire report simultaneously by **City**, **Fuel Type**, **Pre-Owner Status**, and **Model Year**.
* **Executive KPI Cards:** Track **Total Listings**, **Avg. Distance (km)**, **Avg. Price**, and **1st Owner Share (%)** dynamically across any filter selection.
* **City Comparison:** Compares listing volume against average/median resale prices across all 8 metro markets.
* **Top 8 Makers by Listings & Price:** Combo column-and-line chart contrasting market share (listing count) with brand price positioning (₹ Lakhs).
* **Depreciation Analysis:** Visualizes resale price behavior across **Distance Groups** and **Model Years**.
* **Car Listings Explorer (Drill-Down Table):** Row-level inventory table (`Don't summarize` enabled on numeric fields) allowing users to inspect specific models, years, mileage, and prices under active filters.

---

## Repository Structure
```text
├── Pre-Owned Car Resale in India-2021.csv   # Raw dataset
├── Car_Resale_Market_Analysis.pbix          # Power BI Desktop report file
├── dashboard_preview.PNG                    # Dashboard screenshot
└── README.md                                # Project documentation
