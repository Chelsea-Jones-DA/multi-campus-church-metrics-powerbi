# multi-campus-church-metrics-powerbi
End-to-end data cleaning, anonymization, and interactive Power BI reporting across four campuses, tracking multi-year baptism trends and campus-level KPIs.

# Multi-Campus Organization Metrics & Baptism Trends (Power BI)

## 📌 Project Overview
This project transforms a large, multi-sheet Excel dataset tracking organizational and baptism metrics across **four campuses** into a clean, color coded, standardized, and interactive **Power BI** report. 

To protect organizational confidentiality and adhere to data privacy best practices, all identifying details were removed and campus identifiers were standardized to **Campus 1, Campus 2, Campus 3, and Campus 4**. The raw source file is excluded from this repository to maintain strict confidentiality.

Screenshot of visualizations created to display total baptisms by year over all four campuses: 
<img width="1920" height="1020" alt="Total Baptism by Year" src="https://github.com/user-attachments/assets/f74613a9-8347-40d2-9b75-d18ee1ff5681" />

---

## 🎯 Business Objectives
* **Data Standardization & Hygiene:** Audit and restructure a complex, raw Excel workbook into a clean tabular model ready for visual reporting.
* **Confidentiality & Anonymization:** Strip proprietary identifiers while preserving 100% of the analytical integrity across locations.
* **Executive & Campus-Level Visibility:** Provide leadership with both a high-level cross-campus comparison and granular, campus-specific performance breakdowns.

---

## 🛠️ Data Cleaning & Preparation Process
Before building visuals, the raw Excel workbook underwent structured sanitation in Power Query / Excel:
* **Data Anonymization:** Replaced all organization and campus names with standardized labels (`Campus 1` – `Campus 4`).
* **Structural Normalization:** Reshaped wide/irregular spreadsheet layouts into consistent, analysis-ready tables.
* **Data Type & Format Enforcement:** Standardized date fields, year groupings, and numeric counts to prevent aggregation errors.
* **Null & Exception Handling:** Audited missing entries and duplicate rows across campus tabs to ensure accurate multi-year totals.

Screenshot of Power Query after cleaning for confidentiality:
<img width="1920" height="1020" alt="All Campuses After Cleaning" src="https://github.com/user-attachments/assets/5806912d-deaa-4dda-9b41-1b3d468991c3" />


---

## 📊 Dashboard Architecture
The Power BI report is organized into dedicated analytical sections:

**Total Baptisms by Campus (Column Chart):** A high-level comparative view evaluating total baptism volume across all four campuses. (Photo shown below in Before and After section.)

**Total Baptisms by Year (Line Graphs):** Multi-year trend analysis highlighting longitudinal growth, seasonal shifts, and year-over-year performance. (Photo shown above in Project Overview section.)

**Campus Deep Dives:** Dedicated multi-visual breakdown tracking each campus' specific KPIs and historical trends.

---


## ⛪ Campus Visualizations 
**Campus 1:** Multiple charts showing attendance totals that are color coded based on age group and service category (Sunday and Wednesday attendance along with visuals displaying Sunday vs. Wednesday attendance comparisons with trend line), a scatter plot graph showing the ages of those baptized based on year, along with three KPI cards revealing the total number, the average age, and oldest age of people baptized. 

<img width="1920" height="1020" alt="Campus 1 PBI" src="https://github.com/user-attachments/assets/f8de9649-3a8b-4009-acf6-2cad1a6d8911" />


**Campus 2:** Similar to Campus 1, but less visuals as this campus does not have as many services as Campus 1. 

<img width="1920" height="1020" alt="Campus 2 PBI" src="https://github.com/user-attachments/assets/87f0dd8f-531a-4720-84f5-a4a42dfe4cf5" />


**Campus 3:** Dedicated multi-visual breakdown tracking Campus 3's specific KPIs and historical trends; specifically Sunday attendance metrics based on service date and baptism statistics.

<img width="1920" height="1020" alt="Campus 3 PBI" src="https://github.com/user-attachments/assets/62945912-da94-4166-aa4f-ddb417102bf9" />


**Campus 4:** This campus had less data as it is the newest and smallest campus of this multi-campus church. 

<img width="1920" height="1020" alt="Campus 4 PBI" src="https://github.com/user-attachments/assets/69a8c7b8-30b3-4139-a989-6adcebc74a16" />


---

## 📸 Before & After Previews

### Before Cleaning (Raw Data Structure)
*Screenshots illustrating the unformatted source structure prior to sanitation and anonymization (Please note some identifying information in Column 1 has been removed for confidentiality)* 
<img width="1920" height="1020" alt="Campus 1 Before Cleaning" src="https://github.com/user-attachments/assets/80676070-97bb-497a-8099-97ffaddf8b79" />

<img width="1920" height="1020" alt="Monthly Metrics Before Cleaning" src="https://github.com/user-attachments/assets/e041940f-a200-4d3f-a19e-88134f6a644c" />


### After Cleaning (Power BI Report)
*Screenshots of the final interactive Power BI visuals*
<img width="1920" height="1020" alt="Campus 1 After Cleaning" src="https://github.com/user-attachments/assets/8515df8e-a7e9-4aa3-b8d6-e28bda7ad793" />

<img width="1920" height="1020" alt="Total Baptism by Campus" src="https://github.com/user-attachments/assets/280ec41b-da4a-4b04-80d1-0aa05e9300ac" />


---

## 💻 Tools Used
* **Power BI Desktop** (Data modeling, Power Query transformation, DAX, interactive visualizations)
* **Microsoft Excel** (Initial data audit and source profiling)

---
## 📂 Repository Contents
* `README.md` - Project overview, data preparation summary, and report structure.
* `"C:\Users\chela\Desktop\Baptism YTD 2026 PBI.pbix"` - Cleaned, anonymized Power BI report covering all six sections.
* `"C:\Users\chela\Downloads\PBIX"` - "Before cleaning" data snapshots and finished Power BI report visuals. 
* *Note: The original raw Excel workbook is excluded to preserve organizational confidentiality.*
