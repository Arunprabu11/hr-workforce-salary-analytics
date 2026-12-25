# HR Workforce & Salary Analytics Dashboard

An end-to-end data analytics project transforming a raw HR dataset (`employees.csv`) into a 3-page interactive Power BI dashboard. The workflow starts with exploratory data analysis (EDA) and statistical verification in Python, moves through structured data cleaning in Microsoft Excel and Power Query, and finishes with relational data modeling, DAX calculations, and executive-ready reporting in Power BI.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Data Cleaning & Quality Decisions](#data-cleaning--quality-decisions)
- [Data Model & DAX Logic](#data-model--dax-logic)
- [Key Statistical & Business Insights](#key-statistical--business-insights)
- [Dashboard Previews](#dashboard-previews)
- [How to Run / View This Project](#how-to-run--view-this-project)
- [Author](#author)

---

## Project Overview

**Objective:** Help HR and leadership answer core workforce questions accurately—headcount distribution, city footprint, hiring trends, salary fairness across departments and experience bands, and performance ratings—without letting data anomalies or extreme outliers distort executive decisions.

**Core Business Questions Answered:**
1. What is the true active headcount after removing duplicate records?
2. How are employees distributed across departments and cities?
3. How has hiring evolved year-over-year (2015–2025)?
4. How do salaries vary by experience band and department, and how much does a single extreme outlier distort averages?
5. Does higher experience or higher performance rating translate into higher pay?

---

## Tech Stack
- **Exploratory Analysis & Statistics:** Python 3 (`Pandas`, `NumPy`, `Matplotlib`), VS Code
- **Data Inspection & Cleaning:** Microsoft Excel (Pivot Tables, validation checks), Power Query
- **Data Modeling & Reporting:** Power BI Desktop (Data Modeling, DAX, Interactive Visuals)

---

## Repository Structure

```text
hr-workforce-salary-analytics/
├── data/
│   └── employees.csv
├── notebooks/
│   └── .ipynb files
├── dashboard/
│   └── HR_Workforce_Analytics.pbix
├── images/
│   ├── 01_workforce_overview.png
│   ├── 02_salary_experience.png
│   └── 03_department_performance.png
└── README.md
```

---

## Data Cleaning & Quality Decisions

The raw dataset contains **201 rows and 12 columns** (`emp_id`, `dept_id`, `name`, `department`, `city`, `education`, `rating`, `experience`, `age`, `height_cm`, `salary`, `join_date`). Rather than deleting rows blindly, each issue was classified as either **data cleaning** (confirmed error) or **data analysis** (requires stakeholder judgment):

| Issue | Finding in `employees.csv` | Action Taken | Rationale |
| :--- | :--- | :--- | :--- |
| **Duplicate Record** | `emp_id` `1021` (Anita Patel) appeared twice (201 → 200 rows) | Removed duplicate in Power Query | Confirmed data entry duplication |
| **Invalid Ages** | `emp_id` `1151` (`-4`) and `emp_id` `1178` (`210`), plus `1092` already `null` | Replaced `-4` and `210` with `null` | Prevents distorted age metrics (197 valid ages, range 21–58, mean 37.45) while keeping employee records |
| **Missing Salaries** | `emp_id` `1008` (Manoj Kumar) and `emp_id` `1043` (Pooja Rao) | Retained as `null` | Real employees; deleting them would undercount headcount (198 non-null salaries, 200 total employees) |
| **Salary Outlier** | `emp_id` `1004` (Lakshmi Kumar, Tech, 11 yrs exp) — ₹52,00,000 | Retained row; reported dual metrics | An analyst flags outliers and shows impact both ways; stakeholders confirm if genuine or an error |

Data types were standardized before loading into Power BI (`join_date` set to `Date`, identifiers/metrics set to numeric, categorical fields set to `Text`), and the cleaned query was renamed to `employees_clean`.

---

## Data Model & DAX Logic

### Star-Schema Relationship
- Created a continuous custom **`Calendar`** DAX table spanning `2015-01-19` to `2025-12-21` with `Year`, `Month Number`, `Month` (sorted chronologically by `Month Number`), and `Quarter`.
- Marked `Calendar` as the official **Date Table** and linked `Calendar[Date]` → `employees_clean[join_date]` via a **One-to-Many (`1:*`)** relationship.

### Calculated Columns (`employees_clean`)
```dax
// Map text ratings to numeric scores (1–4)
Rating Number =
SWITCH(
    employees_clean[rating],
    "Poor", 1,
    "Average", 2,
    "Good", 3,
    "Excellent", 4
)

// Group experience years into reporting bands
Experience Band =
SWITCH(
    TRUE(),
    employees_clean[experience] <= 3, "0-3",
    employees_clean[experience] <= 7, "4-7",
    employees_clean[experience] <= 11, "8-11",
    "12-15"
)
```

### Core Measures (`employees_clean`)
```dax
Total Employees = DISTINCTCOUNT(employees_clean[emp_id])
Average Salary = AVERAGE(employees_clean[salary])
Median Salary = MEDIAN(employees_clean[salary])
Average Salary Excluding Outlier =
CALCULATE(
    [Average Salary],
    employees_clean[salary] <> 5200000
)
Average Experience = AVERAGE(employees_clean[experience])
Average Age = AVERAGE(employees_clean[age])
Employees With Salary = COUNT(employees_clean[salary])
Hires = COUNTROWS(employees_clean)
Average Rating = AVERAGE(employees_clean[Rating Number])
```

---

## Key Statistical & Business Insights

### 1. Outlier Distortion Check (With vs. Without ₹52L Outlier)
| Metric | Including ₹52L Outlier | Excluding ₹52L Outlier | Takeaway |
| :--- | :---: | :---: | :--- |
| **Mean Salary** | ₹95.8K (₹95,829.66) | ₹69.9K (₹69,920.17) | Single outlier inflates average pay by ~₹25.9K |
| **Median Salary** | ₹68.8K (₹68,841) | ₹68.6K (₹68,647) | Median stays stable and represents typical pay |
| **Skewness** | 14.03 | 0.17 | Distribution shifts from heavily right-skewed to nearly symmetric |
| **Salary–Experience Correlation ($r$)** | 0.08 (Weak) | 0.61 (Moderate positive) | Outlier hides the true positive pay–experience relationship |

### 2. Workforce & Location Distribution
- **Total Headcount:** 200 unique employees (average experience: **7.8 years**, overall average rating: **2.46 / 4.00**).
- **By Department:** Sales (**64**), Tech (**49**), HR (**45**), Marketing (**42**).
- **By City:** Chennai (**61**), Bangalore (**54**), Hyderabad (**48**), Pune (**37**).
- **Hiring Trend (2015–2025):** Peaked between **2020 and 2022** (22, 24, and 25 hires/year), then stabilized at 17–18 hires/year from 2023 to 2025.

### 3. Department Compensation & Ratings
| Department | Employees | Avg Salary | Median Salary | Avg Rating |
| :--- | :---: | :---: | :---: | :---: |
| **Sales** | 64 | ₹66.6K | ₹67.3K | 2.47 |
| **Tech** | 49 | ₹189.8K | ₹85.5K | 2.49 |
| **HR** | 45 | ₹56.7K | ₹57.4K | 2.56 |
| **Marketing** | 42 | ₹74.0K | ₹74.0K | 2.29 |

- **Tech** leads compensation even after controlling for the ₹52L outlier (highest median at **₹85.5K**).
- **Experience Bands:** `0-3` (43 employees, avg ₹56.7K), `4-7` (56, avg ₹65.0K), `8-11` (47, avg ₹182.1K — inflated by ₹52L outlier), `12-15` (54, avg ₹82.9K).
- **Performance Ratings** are closely clustered (**2.29 to 2.56**), indicating no single department vastly outperforms the others.

---

## Dashboard Previews

Interactive usability features across all three pages include **dropdown Sync Slicers** (Department, City, Rating, Year — kept visible on synced pages to prevent misreading filtered totals), **Page Navigator** buttons, and custom **Edit Interactions**.

### 01 Workforce Overview
Headcount KPIs, department and city breakdowns, and multi-year hiring trends.
![Workforce Overview](images/01_workforce_overview.png)

### 02 Salary & Experience
Dual salary KPIs (including vs. excluding the ₹52L outlier), average salary by experience band, and a scatter plot highlighting the outlier.
![Salary & Experience](images/02_salary_experience.png)

### 03 Department & Performance
Department-level comparison of mean vs. median salary, average performance ratings, and a summary matrix table.
![Department & Performance](images/03_department_performance.png)

---

## How to Run / View This Project
1. **Python EDA:** Open `notebooks/.ipynb files` in VS Code or Jupyter Notebook to inspect the statistical analysis and plots.
2. **Power BI Report:** Download `dashboard/HR_Workforce_Analytics.pbix` and open it in **Power BI Desktop** (free on Windows) to interact with slicers, filters, and page navigation (`Ctrl + Click` on navigation buttons in Desktop).
3. **Source Data:** Review the original raw file in `data/employees.csv`.

---

## Author
**S H Arun Prabu**  
B.Tech in Computer Science & Engineering | Aspiring Data Analyst  
Email: arunsherikar11@gmail.com