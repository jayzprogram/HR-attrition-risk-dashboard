# HR Attrition Risk Analysis Dashboard 🏥

![PowerBI](https://img.shields.io/badge/PowerBI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat)
![HR Analytics](https://img.shields.io/badge/HR_Analytics-green?style=flat)

## Overview
Interactive 2-page Power BI dashboard analyzing employee 
attrition risk across 3 hospital departments with 1,676 employees.
Built completely from scratch using DAX measures, calculated columns 
and a custom risk scoring model.

---

## Page 1 — HR Attrition Risk Overview
![HR Attrition Risk Overview](HR%20Attrition%20Risk%20Overview.png)

### Visuals
- Attrition Rate by Job Satisfaction
- Attrition Rate by Marital Happiness Group
- Attrition Rate by Age Group
- Department Risk Matrix with color coding
- KPI Cards — 1,676 employees | 12% attrition rate

### Key Insights
- Unhappy Singles have highest attrition rate
- Cardiology department at highest risk at 14%
- Employees aged 18-25 most likely to leave

---

## Page 2 — Employee At Risk Dashboard
![Employee At Risk Dashboard](Employee%20At%20Risk%20Dashboard.png)

### Visuals
- Employee Survey Risk Factors Table
- Employee Overall Attrition Risk Factors Table
- KPI Cards — 199 attrition count | $7.78M turnover cost
- Department and Attrition slicers
- Custom flight risk scoring model

### Key Insights
- Youngest employees aged 18-20 show highest risk
- Single employees dominate at risk categories
- Frequent travel AND overtime = highest flight risk
- Low WorkLifeBalance score strongly linked to attrition

---

## DAX Measures Created
| Measure | Purpose |
|---|---|
| Attrition Rate | % of employees who left |
| Attrition Count | Total employees who left |
| Avg Job Satisfaction | Average satisfaction score |
| Avg Performance Rating | Average performance score |
| Manager Risk Flag | Department risk level |
| Turnover Cost | Financial impact $7.78M |
| At Risk Employee Count | Count of flagged employees |

---

## Calculated Columns Created
| Column | Table | Purpose |
|---|---|---|
| Employee Risk Flag | EmployeeSurvey | Survey based risk |
| Attrition Risk Score | Employees | 0-11 scoring model |
| Flight Risk Label | Employees | Risk category label |
| Overall Employee Risk | Employees | Combined risk model |
| Marital Happiness Group | Employees | Marital risk group |
| Age Group | Employees | Age bracket |
| Tenure Group | Employees | Years at company group |

---

## Technical Skills Demonstrated
- Power BI Desktop
- DAX Measures and Calculated Columns
- Data Modeling — Two table relationships
- SWITCH, IF, CALCULATE, LOOKUPVALUE, DIVIDE
- Conditional Formatting
- Multi page dashboard design
- Data storytelling

---

## Business Impact
- Identified **$7.78M** in potential turnover costs
- Built predictive risk scoring model from scratch
- Flagged high risk departments for HR intervention
- Enabled data driven employee retention decisions

---

## Dataset
- **1,676 employees**
- **3 departments** — Cardiology, Maternity, Neurology
- **2 tables** — Employees and EmployeeSurvey

---

## Files in This Repository
| File | Description |
|---|---|
| `HR_Attrition_Dashboard.pbix` | Power BI dashboard file |
| `HR Attrition Risk Overview.png` | Page 1 screenshot |
| `Employee At Risk Dashboard.png` | Page 2 screenshot |
| `HR_Insights.pdf` | Full dashboard PDF export |

---

## Tools Used
Power BI Desktop | DAX | Microsoft Excel

---
**Built by Vijay Amin | March 2026**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](your-linkedin-url-here)
[![GitHub](https://img.shields.io/badge/GitHub-jayzprogram-black)](https://github.com/jayzprogram)
```

---

## After Pasting

1. Scroll down
2. Write commit message:
```
Add README with full project documentation
