# 📊 Power BI Business Intelligence & Data Analytics Portfolio

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/Analytics-DAX-0078D4?style=for-the-badge)

Welcome to my **Power BI Analytics Portfolio**. This repository showcases end-to-end Business Intelligence solutions—spanning raw data cleaning, ETL pipelines in **Power Query (M)**, relational data modeling, **DAX** metric engineering, and executive-ready interactive dashboard design across **Human Resources**, **Sports Analytics**, and **Automotive Retail**.

---

├── HR_Attrition_Analysis/                  # Employee turnover, workload & retention analytics
│   ├── data/
│   │   └── HR_comma_sep (1).csv            # Raw HR employee dataset (14,999 records)
│   ├── dashboard/
│   │   └── HR_Attrition_Dashboard.pbix     # Interactive Power BI report file
│   ├── assets/
│   │   └── HR_Attrition_Dashboard.png      # Screenshot of the Power BI dashboard
│   └── README.md                           # Project documentation, insights & setup guide
├── IPL_2022_Auction_Analysis/              # Tata IPL 2022 Mega Auction spend & squad strategy
│   ├── data/
│   │   └── ipl_2022_dataset.csv            # Raw IPL 2022 auction dataset
│   ├── dashboard/
│   │   └── IPL_2022_Auction_Analysis.pbix  # Power BI Desktop report file
│   ├── assets/
│   │   └── dashboard_preview.png           # High-resolution dashboard export
│   └── README.md                           # Project documentation
├── Pre-Owned_Car_Resale_Analysis/          # Indian used car market pricing & depreciation analysis
│   ├── Pre-Owned Car Resale in India-2021.csv
│   ├── Car_Resale_Market_Analysis.pbix
│   ├── dashboard_preview.PNG
│   └── README.md
└── README.md                               # Main portfolio documentation (You are here)
---

## 🚀 Featured Projects

### 1. 👥 [HR Employee Attrition & Retention Dashboard](./HR_Attrition_Analysis)
An end-to-end HR analytics solution analyzing **14,999 employee records** to uncover key drivers of turnover, workload imbalances, and mid-tenure retention risks.

* **Dashboard Preview:**
  ![HR Employee Attrition & Retention Dashboard](./HR_Attrition_Analysis/HR_Attrition_Dashboard.png)
* **Key Analytical Highlights:**
  * **Overall Attrition Rate:** **23.81%** (3,571 leavers vs. 11,428 retained employees) with an average satisfaction score of **0.61**.
  * **Compensation Impact:** Low-salary employees experience a **29.69%** attrition rate and account for **60.82%** of all departures.
  * **U-Shaped Workload Risk:** Attrition spikes among both underutilized staff with **2 projects (65.62%)** and overworked staff with **6–7 projects (55.79%–100.00%)**, while 3–4 projects represent the healthy engagement sweet spot.
  * **Mid-Tenure Cliff:** **92.66%** of all exits occur between **years 3 and 5** of company tenure.
* **Technical Approach:** Power Query helper columns (`Status`, `Hours Band`) paired with core DAX measures (`Attrition Rate %`, `Avg Satisfaction`, `Avg Monthly Hours`).

---

### 2. 🏏 [IPL 2022 Auction & Squad Spend Analysis](./IPL_2022_Auction_Analysis)
An interactive sports analytics dashboard examining player acquisitions, franchise purse allocation, role scarcity, and bidding premiums across **632 unique players** in the **Tata IPL 2022 Mega Auction**.

* **Dashboard Preview:**
  ![IPL 2022 Auction & Squad Spend Analysis Dashboard](./IPL_2022_Auction_Analysis/IPL_2022_Auction_Analysis_Dashboard.png)
* **Key Analytical Highlights:**
  * **Auction Conversion:** Out of **632** players, **237** were acquired/retained across 10 franchises for a total spend of **₹875.90 Cr** (avg. **₹3.70 Cr/player**), while **395** went unsold (**62.50%** unsold rate).
  * **Franchise Purse Discipline:** Total franchise spending clustered tightly between **₹81.55 Cr** (*Kolkata Knight Riders*) and **₹89.90 Cr** (*Mumbai Indians* & *Sunrisers Hyderabad*).
  * **Role Supply & Scarcity:** **All-Rounders** commanded the highest total spend (**₹317.35 Cr**), whereas **Wicketkeepers** achieved the highest selection rate (**42.19%**) and highest average cost (**₹5.09 Cr**).
  * **Bidding Surges:** Pre-auction retentions/draft picks led overall valuations (topped by **KL Rahul at ₹17.00 Cr**), while **Ishan Kishan (+₹13.25 Cr)** and **Deepak Chahar (+₹12.00 Cr)** recorded the largest live-auction price jumps.
* **Technical Approach:** Custom Power Query M scripts for unit normalization (`Lakh` and `Cr` conversion to unified decimal values), deduplication, and modular `_Measures` DAX tables (`Avg Price Jump Cr`, `Unsold Rate %`).

---

### 3. 🚗 [Pre-Owned Car Resale Market Analysis (India, 2021)](./Pre-Owned_Car_Resale_Analysis)
An exploratory market intelligence report analyzing **3,364 deduplicated used car listings** across **8 major Indian metro cities** to evaluate brand positioning, regional pricing, and depreciation curves.

* **Dashboard Preview:**
  ![Pre-Owned Car Resale Market Analysis Dashboard](./Pre-Owned_Car_Resale_Analysis/dashboard_preview.PNG)
* **Key Analytical Highlights:**
  * **Market Scale & Pricing:** Average resale price stands at **₹4.34 Lakhs** (median **₹3.65 Lakhs**), skewed upward by luxury models up to **₹36.00 Lakhs**.
  * **Ownership Premium:** **71.3%** (**2,400** listings) are **1st Owner** vehicles, which command significantly higher resale valuations than multi-owner cars.
  * **Volume vs. Value Retention:** **Maruti** (1,665 listings) and **Hyundai** (823 listings) represent **~74%** of total inventory, while **Toyota** leads high-volume brands in average resale value (**₹7.07 Lakhs**).
  * **Regional & Depreciation Trends:** **Ahmedabad** (₹4.29L median) and **Chennai** (₹4.25L median) lead resale price levels, while low-mileage vehicles (`0–30k km`) retain an average value of **₹4.95 Lakhs**.
* **Technical Approach:** Power Query–driven data modeling featuring binary ownership indicators (`Is_1st_Owner`), normalized pricing (`Price (Lakhs)`), custom mileage buckets with chronological sort columns, and row-level drill-down tables.

---

## 🛠️ Core Competencies Demonstrated

| Skill Area | Tools & Techniques Applied |
| :--- | :--- |
| **Data Extraction & ETL** | Power Query Editor, M Language Custom Formulas, Deduplication, Null Handling, Data Type Enforcement |
| **Data Modeling** | Star-Schema Principles, Dedicated `_Measures` Tables, Custom Sort-by-Column Hierarchies, Granular Indexing |
| **DAX Analytics** | `CALCULATE`, `DIVIDE`, `AVERAGEX`, `FILTER`, Conditional Aggregations, KPI Cards |
| **Data Visualization** | Dynamic Cross-Filtering, Multi-Attribute Slicers, Combo Charts, Trend Analysis, Drill-Down Inventory Tables |

---

## 💻 How to Run Any Project Locally

1. **Clone this repository:**
   ```bash
   git clone https://github.com/sreeharibepu777-lgtm/<your-repo-name>.git
   ```
2. **Open a project folder** (`HR_Attrition_Analysis`, `IPL_2022_Auction_Analysis`, or `Pre-Owned_Car_Resale_Analysis`) and double-click the `.pbix` file in **Microsoft Power BI Desktop**.
3. **Update data source path (if prompted):**
   * Navigate to **Home** $\rightarrow$ **Transform data** $\rightarrow$ **Data source settings** $\rightarrow$ **Change Source**, select the corresponding `.csv` file from your local folder, and click **Close & Apply**.
