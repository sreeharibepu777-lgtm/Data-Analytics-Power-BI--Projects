# HR Employee Attrition & Retention Dashboard

An end-to-end HR analytics project built in **Power BI** using `HR_comma_sep (1).csv` to examine employee turnover patterns, identify high-risk segments, and support data-driven retention strategies.

---
## Dashboard Preview

![HR Employee Attrition & Retention Dashboard](HR_Attrition_Dashboard.png)


## Executive Summary

* **Dataset Size:** 14,999 employee records across 10 attributes (no missing values)
* **Overall Attrition Rate:** **23.81%** (3,571 employees left vs. 11,428 stayed)
* **Average Satisfaction Score:** **0.61** (on a 0.00–1.00 scale)
* **Average Monthly Working Hours:** **201 hours**

---

## Key Insights

### 1. Compensation Gap — Low Salary Drives Over 60% of All Attrition
* Employees in the **low** salary tier show a **29.69%** attrition rate (2,172 of 7,316), compared to **20.43%** for **medium** salary (1,317 of 6,446) and **6.63%** for **high** salary (82 of 1,237).
* **60.82%** of all departing employees come from the low-salary group.
* **Action:** Review entry-level compensation bands, bonus structures, and clear pay-progression milestones.

### 2. Workload Extremes — Underworked (2 Projects) & Overworked (6–7 Projects) Staff Exit Most
* Attrition follows a U-shaped curve across project count:
  * **2 projects:** **65.62%** attrition (1,567 of 2,388) — linked to underutilization or low engagement.
  * **3–4 projects:** Healthy sweet spot with **1.78%** attrition at 3 projects and **9.37%** at 4 projects.
  * **6–7 projects:** **55.79%** attrition at 6 projects and **100.00%** (256 of 256) at 7 projects — strong indicator of overload and burnout.
* **Action:** Balance project allocations so employees stay engaged without exceeding sustainable workload limits.

### 3. Mid-Tenure Risk — Over 92% of Exits Occur Between Years 3 and 5
* Attrition starts low at **2 years (1.63%)**, climbs sharply at **3 years (24.62%)** and **4 years (34.81%)**, peaks at **5 years (56.55%)**, and drops to **0.00%** at **7, 8, and 10 years**.
* **92.66%** of all leavers exit between years 3 and 5.
* **Action:** Introduce mid-tenure career check-ins, growth tracks, and retention incentives around years 3–5.

### 4. Career Stagnation & Burnout — Unpromoted & Dissatisfied Employees Leave More Often
* Employees **not promoted in the last 5 years** have a **24.20%** attrition rate vs. **5.96%** for promoted employees.
* Employees who **left** had a lower average satisfaction score (**0.44** vs. **0.67** for those who stayed) and higher average monthly working hours (**207 hrs** vs. **199 hrs**).
* **Action:** Pair regular employee satisfaction pulse checks with transparent promotion pathways and overtime monitoring.

---

## Dashboard Overview

The single-page Power BI report includes:

* **KPI Cards:** Total Employees (`15K` rounded / `14,999` exact), Employees Left (`4K` rounded / `3,571` exact), Attrition Rate % (`23.81%`), Avg. Satisfaction (`0.61`), and Avg. Monthly Hrs (`201`).
* **Interactive Slicers:** `Department`, `Salary`, `Status`, and `Hours Band` for dynamic filtering.
* **Visuals:**
  * *Attrition Rate % by Department and Salary* (Clustered column breakdown by department and compensation tier)
  * *Avg Satisfaction and Avg Monthly Hours by Left Status* (Comparison between *Stayed* and *Left* employees)
  * *Attrition Trend by Company Tenure* (Attrition rate progression across years spent at the company)
  * *Attrition Rate by Project Workload* (Headcount and attrition rate across 2 to 7 projects)

---

## Data Preparation & DAX Measures

### Power Query Transformations
* Standardized column names and verified numeric (`Decimal Number`, `Whole Number`) and text (`Department`, `salary`) data types.
* Created helper fields such as `Status` (`Left` / `Stayed`) and `Hours Band` for slicing and comparison.
* *(Note: 3,008 exact duplicate rows exist in the raw CSV; verify duplicate-handling rules with stakeholders when adapting for production.)*

### Core DAX Measures
```DAX
Total Employees = COUNTROWS('HR_comma_sep')

Employees Left = SUM('HR_comma_sep'[left])

Attrition Rate % = DIVIDE([Employees Left], [Total Employees], 0)

Avg Satisfaction = AVERAGE('HR_comma_sep'[satisfaction_level])

Avg Monthly Hours = AVERAGE('HR_comma_sep'[average_montly_hours])
```

---

## Repository Structure

```text
├── data/
│   └── HR_comma_sep (1).csv          # Raw HR employee dataset (14,999 records)
├── dashboard/
│   └── HR_Attrition_Dashboard.pbix   # Interactive Power BI report file
├── assets/
│   └── HR_Attrition_Dashboard.png       # Screenshot of the Power BI dashboard
└── README.md                         # Project documentation, insights & setup guide
```

---

## How to Use

### Prerequisites
* **Microsoft Power BI Desktop** (free download from Microsoft)

### Steps to Run Locally
1. **Clone or download the repository:**
   ```bash
   git clone [https://github.com/sreeharibepu777-lgtm/](https://github.com/sreeharibepu777-lgtm/)<your-repo-name>.git
   ```
2. **Open the Power BI file:**
   * Navigate to the `dashboard/` folder and double-click `HR_Attrition_Dashboard.pbix` to open it in Power BI Desktop.
3. **Reconnect the data source (if prompted):**
   * Go to **Home** $\rightarrow$ **Transform data** $\rightarrow$ **Data source settings**.
   * Click **Change Source**, select `data/HR_comma_sep (1).csv` from your local folder, and click **Close & Apply**.
4. **Explore the dashboard:**
   * Use the **Department**, **Salary**, **Status**, and **Hours Band** slicers on the right panel to filter KPIs and charts dynamically.
