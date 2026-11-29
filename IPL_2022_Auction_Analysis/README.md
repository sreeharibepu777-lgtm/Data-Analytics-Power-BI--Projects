# 🏏 IPL 2022 Auction & Squad Spend Analysis (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/Analytics-DAX-0078D4?style=for-the-badge)

An end-to-end exploratory data analysis and interactive Power BI dashboard examining player acquisitions, franchise purse allocation, role-based demand, and bidding premiums from the **Tata IPL 2022 Mega Auction**.

---

## 📊 Dashboard Preview

![IPL 2022 Auction & Squad Spend Analysis Dashboard](IPL_2022_Auction_Analysis_Dashboard.png)

> *Note: Replace `dashboard_preview.png` with the exported screenshot of your Power BI report canvas when uploading to GitHub.*

---

## 🎯 Project Objectives

The 2022 IPL Mega Auction introduced two new franchises (**Gujarat Titans** and **Lucknow Super Giants**), expanding the tournament to 10 teams. This project answers key strategic questions:
1. **Auction Conversion:** Out of the total player pool, how many players secured contracts versus going unsold?
2. **Franchise Purse Strategy:** How did the 10 franchises balance squad size (22–25 players) against total purse expenditure?
3. **Role Supply vs. Demand:** Which player roles (`All-Rounder`, `Bowler`, `Batter`, `Wicketkeeper`) commanded the highest total spend and average valuation?
4. **Bidding Wars & Price Premiums:** Which players experienced the steepest price jumps above their base price, and how did pre-auction retentions/draft picks shape top-tier spending?

---

## 🗂️ Dataset Overview

* **Source File:** `ipl_2022_dataset.csv`
* **Raw Dimensions:** 633 rows × 8 columns (`632` unique player records after removing an exact duplicate entry).
* **Key Attributes:**
  * `Player`: Player full name
  * `Base Price`: Auction reserve price (`20 Lakh` to `2 Cr`) or pre-auction status (`Retained`, `Draft Pick`)
  * `TYPE`: Playing role (`All-Rounder`, `Bowler`, `Batter`, `Wicketkeeper`)
  * `COST IN ₹ (CR.)`: Final acquisition/retention price in Indian Rupees (Crores)
  * `Cost IN $ (000)`: Equivalent valuation in USD (thousands)
  * `2021 Squad`: Previous IPL franchise affiliation (or `Not in 2021 Squad`)
  * `Team`: Final 2022 IPL franchise or `Unsold`

---

## 🧹 Step 1: Data Cleaning & ETL (Power Query)

All data preparation was performed inside **Power Query Editor** prior to modeling:

1. **Index Removal & Deduplication:** Dropped the auto-generated index column (`Unnamed: 0`), revealing and removing **1 exact duplicate row** (*Shivam Sharma*, `20 Lakh`, `ALL-ROUNDER`, `Unsold`), bringing the clean dataset to **632 unique players**.
2. **Text Standardization:** Applied `Trim`, `Clean`, and `Proper Case` formatting across player names, roles, and franchise fields for consistent chart labels.
3. **Missing Value Handling:**
   * Replaced `null` entries in `2021 Squad` (434 records) with `"Not in 2021 Squad"` so slicers remain intuitive and filterable.
   * Preserved `null` values in `COST IN ₹ (CR.)` for `Unsold` players rather than imputing `0`, preventing downward distortion in average player cost metrics.
4. **Unit Normalization (`Base Price Cr`):** Created a custom M formula column to convert mixed `Lakh` and `Cr` text strings into a unified **Decimal Number** column (`₹ Cr`), while keeping `Retained` (27) and `Draft Pick` (6) as `null`:
   ```powerquery
   let
       bp = Text.Trim([Base Price])
   in
       if Text.EndsWith(bp, " Cr") then
           Number.FromText(Text.BeforeDelimiter(bp, " Cr"))
       else if Text.EndsWith(bp, " Lakh") then
           Number.FromText(Text.BeforeDelimiter(bp, " Lakh")) / 100
       else
           null
   ```
5. **Conditional Categorization (`Acquisition Status`):** Added a conditional column classifying records into **`Acquired`** (`Team <> "Unsold"`) and **`Unsold`** (`Team = "Unsold"`).

---

## 📐 Step 2: Data Modeling & DAX Measures

All business metrics were organized inside a dedicated **`_Measures`** table to keep the semantic model modular and maintainable:

```dax
Total Players = COUNTROWS('ipl_2022_dataset')

Acquired Players = 
CALCULATE(
    COUNTROWS('ipl_2022_dataset'),
    'ipl_2022_dataset'[Team] <> "Unsold"
)

Unsold Rate % = 
DIVIDE(
    CALCULATE(COUNTROWS('ipl_2022_dataset'), 'ipl_2022_dataset'[Team] = "Unsold"),
    [Total Players]
)

Total Spend Cr = SUM('ipl_2022_dataset'[COST IN ₹ (CR.)])

Avg Cost per Player Cr = AVERAGE('ipl_2022_dataset'[COST IN ₹ (CR.)])

Avg Price Jump Cr = 
AVERAGEX(
    FILTER(
        'ipl_2022_dataset',
        NOT ISBLANK('ipl_2022_dataset'[Base Price Cr]) &&
        NOT ISBLANK('ipl_2022_dataset'[COST IN ₹ (CR.)])
    ),
    'ipl_2022_dataset'[COST IN ₹ (CR.)] - 'ipl_2022_dataset'[Base Price Cr]
)
```

---

## 🔍 Key Analytical Insights

* **Headline Auction Summary:** Out of **632** unique players in the pool, **237** were acquired/retained across 10 franchises for a combined spend of **₹875.90 Cr** (an average of **₹3.70 Cr** per player), while **395** went unsold (**62.50% unsold rate**).
* **Tight Purse Discipline Across Franchises:** Team expenditure clustered tightly between **₹81.55 Cr** (*Kolkata Knight Riders*, 25 players) and **₹89.90 Cr** (*Mumbai Indians* with 25 players; *Sunrisers Hyderabad* with 23 players), followed closely by *Gujarat Titans* (**₹89.65 Cr**, 22 players) and *Lucknow Super Giants* (**₹89.40 Cr**, 22 players).
* **Role Supply & Scarcity Premium:**
  * **All-Rounders** captured the largest budget share (**₹317.35 Cr** across 88 acquired players vs. 153 unsold), followed by **Bowlers** (**₹236.35 Cr**, 77 acquired), **Batters** (**₹184.85 Cr**, 45 acquired), and **Wicketkeepers** (**₹137.35 Cr**, 27 acquired).
  * **Wicketkeepers** had the smallest supply pool (64 players) yet achieved the highest selection rate (**42.19%** sold) and highest average cost (**₹5.09 Cr**).
* **Top Valuations & Bidding Wars:**
  * Pre-auction retentions and draft picks accounted for 7 of the 8 highest contracts (`₹15.00 Cr`–`₹17.00 Cr`), topped by **KL Rahul (`₹17.00 Cr`)**, **Ravindra Jadeja (`₹16.00 Cr`)**, **Rishabh Pant (`₹16.00 Cr`)**, and **Rohit Sharma (`₹16.00 Cr`)**.
  * Inside the live auction room, **Ishan Kishan** (`₹2.00 Cr` → `₹15.25 Cr`, `+₹13.25 Cr`), **Deepak Chahar** (`₹2.00 Cr` → `₹14.00 Cr`, `+₹12.00 Cr`), and **Liam Livingstone** (`₹1.00 Cr` → `₹11.50 Cr`, `+₹10.50 Cr`) recorded the largest price surges, while **Avesh Khan** jumped from a `₹0.20 Cr` base price to `₹10.00 Cr`.

---

## 📁 Repository Structure

```text
├── data/
│   └── ipl_2022_dataset.csv          # Raw IPL 2022 auction dataset
├── dashboard/
│   └── IPL_2022_Auction_Analysis.pbix # Power BI Desktop report file
├── assets/
│   └── dashboard_preview.png         # High-resolution dashboard export
└── README.md                         # Project documentation
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `IPL_2022_Auction_Analysis.pbix` in **Power BI Desktop**.
3. Use the interactive slicers at the top (**Role**, **Base Price**, **2021 Squad**, and **Acquisition Status**) or click any bar/point in the charts to cross-filter squad budgets, player rosters, and bidding scatter plots dynamically.
