# 🏥 Healthcare & Hospital Admissions Analytics

An interactive and data-driven analysis of patient admissions, diagnostic test results, and billing records (2018–2023). This project transforms raw clinical datasets into structured, executive-ready insights using advanced spreadsheet modeling.

---

## 📊 Executive Summary & Key KPIs
This analysis spans multiple years of hospital records, tracking the intersection of **patient demographics**, **medical conditions**, **operational admission types**, and **financial billing metrics**.

| Metric | Case Study Findings | Analytics Highlight |
| :--- | :--- | :--- |
| **Top Disease Categories** | 🩺 **Arthritis** (1,587 cases) & 🌬️ **Asthma** (1,550 cases) | Primary drivers of patient volumes |
| **Average Billing (Elective)** | 💳 **$22,958.01** | Highest average billing among all admission types |
| **Peak Admission Volumes** | 📅 **2019** (1,973 admissions) | Historic operational workload peak |

---

## 💡 Key Business Insights

### 1. Diagnostic Trends (Normal vs. Abnormal)
Using a custom-built temporal diagnostic matrix, I isolated test results across a 5-year timeline:
* **Pattern Identified:** Diagnostic results (Normal, Abnormal, Inconclusive) remain highly distributed, but temporal volume surges align closely with seasonal shifts (analyzed by month/year).
* **Actionable Insight:** Hospitals can use this temporal diagnostic distribution to anticipate medical supply needs and schedule lab technician shifts during peak months.

### 2. Operational Profitability by Admission Type
* **Finding:** Elective admissions command premium billing rates (~$22,958 average), exceeding standard urgent care or emergency room admissions.
* **Actionable Insight:** Optimizing room allocations and scheduling workflows for elective procedures can significantly enhance hospital revenue cycles without compromising emergency care capacity.

### 3. Patient Demographics & Cases
* **Finding:** Chronic illnesses like Arthritis and Asthma constitute the vast majority of repeating patient records.
* **Actionable Insight:** Establishing outpatient care programs and targeted check-ups for elderly age buckets can reduce long-term hospital admission rates and readmission penalties.

---

## 🛠️ Tools & Spreadsheet Engineering Techniques
Only the highest-standard analytical functions were utilized to ensure clean, automated, and dynamic data:
* **Dynamic Matrices:** Built multi-criteria calculations using `=COUNTIFS()` to cross-reference `Month`, `Year of Admission`, and `Test Results` (`Normal`, `Abnormal`, `Inconclusive`) from the raw database.
* **Data Cleansing:** Implemented standard procedures for data bucketing (converting ages to logical ranges) and standardized date formats (`Year adm` / `Year dis`).
* **Interactive Pivot Tables:** Designed interactive reports to isolate average billing rates by insurance provider and medical condition.

---

## 🧠 What I Learned (Data Analyst Competencies)
* **Spreadsheet Modeling:** I learned how to structure complex lookup tables that remain performant even when processing thousands of transaction rows.
* **Analytical Thinking:** Developed the ability to connect disparate data points (e.g., how billing rates vary by doctor and admission type) to form clear operational recommendations for hospital administrators.
* **Data Auditing:** Mastered validation techniques to identify and isolate incomplete records or outliers before aggregating results.

---

## 🚀 How to Run & Explore
1. Open the [hospital_admissions_data.xlsx](hospital_admissions_data.xlsx) file in **Microsoft Excel**.
2. Go to the `PIVOT TABLE` sheet to interact with the visual charts.
3. Review the `Sheet1` tab to see the custom-engineered `=COUNTIFS(...)` month-by-month diagnostic matrix.
