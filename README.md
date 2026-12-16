# HR Analytics Executive Dashboard (Microsoft Excel)

An automated, formula-driven HR analytics dashboard built in Microsoft Excel to analyze workforce demographics, compensation, job satisfaction, and employee attrition across 250 employees and 6 departments.

## Dashboard Preview
![HR Analytics Dashboard](hr_dashboard_preview.png)

## Key Insights & KPIs
- **Total Employees:** 250 (202 Active | 48 Attrition)
- **Overall Attrition Rate:** 19.2%
- **Average Monthly Salary:** ₹93,218
- **Average Job Satisfaction:** 3.37 / 5.0

## Key Features
- **6 Dynamic KPI Cards:** Total Employees, Active Employees, Attrition Count, Attrition Rate %, Average Monthly Salary, and Average Satisfaction.
- **100% Formula-Driven Analysis:** Built using `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `IFERROR`, and `IF` formulas so all metrics update automatically when raw data changes.
- **Interactive Visuals:**
  - Department Headcount vs. Attrition (Clustered Column Chart)
  - Attrition Count by Age Group (Column Chart)
  - Workforce Gender Distribution (Pie/Donut Chart)
  - Average Monthly Salary by Job Role (Horizontal Bar Chart)
- **Data Quality Controls:** Dropdown Data Validation on `Overtime` and `Attrition` columns, plus color-coded Conditional Formatting for attrition status and performance ratings.

## Workbook Structure
1. **`Dashboard`** – Executive overview with 6 KPI cards and 4 visual charts.
2. **`Analysis`** – Automated summary tables for department attrition, age groups, gender breakdown, and job role compensation.
3. **`HR_Data`** – Raw dataset of 250 employees with auto-calculated `Age_Group` and `Annual_CTC` columns.

## Tools Used
- Microsoft Excel (Formulas, Conditional Formatting, Data Validation, Charts)
