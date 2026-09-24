# 👥 HR Workforce Attrition Analytics Dashboard

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![HR Analytics](https://img.shields.io/badge/HR_Analytics-Workforce_Planning-blue?style=for-the-badge)
![Data Storytelling](https://img.shields.io/badge/Data_Storytelling-Executive_Reporting-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Ahmed_Mohamed-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

---

## 📌 Executive Summary

The **HR Workforce Attrition Analytics Dashboard** is an executive-level workforce intelligence tool created in **Tableau**. Built to empower Human Resources directors and talent management executives, this dashboard analyzes employee attrition patterns across organizational roles, age demographics, tenure, job satisfaction levels, and salary tiers.

Studying an enterprise dataset of **1,480 total employees** and **238 total departures**, the dashboard uncovers an **overall company attrition rate of 16.08%**, highlighting critical retention risks such as a **35.77% visible attrition rate among employees aged 18–25**.

---

## 🖼️ Visual Preview & Media Assets

### 📊 Interactive Tableau Dashboard Snapshot
![HR Attrition Dashboard](dashboard.png)

---

## 🎯 Business Problem & Key HR Questions

High turnover leads to substantial recruitment costs, lost institutional knowledge, and decreased team productivity. Key questions addressed by this analysis include:
1. **High-Risk Demographics**: Which age brackets and tenure groups display the highest churn rates?
2. **Department & Role Vulnerability**: Which departments (Sales, R&D, Human Resources) and specific job roles suffer disproportionated attrition?
3. **Satisfaction & Overtime Impact**: How strongly do low environment satisfaction, low job involvement, and mandatory overtime correlate with voluntary employee resignations?

---

## 🏗️ Data Structure & Calculated Fields

The dataset comprises detailed workforce demographic records processed and transformed in Tableau:

### Primary Calculated Fields (Tableau Calculated Metrics):
- **`[Total Employees]`**: `COUNT([Employee Count])` -> **1,480**
- **`[Total Attrition]`**: `SUM(IF [Attrition] = 'Yes' THEN 1 ELSE 0 END)` -> **238**
- **`[Attrition Rate %]`**: `[Total Attrition] / [Total Employees]` -> **16.08%**
- **`[Active Employees]`**: `[Total Employees] - [Total Attrition]` -> **1,242**
- **`[Avg Age]`**: `AVG([Age])` -> **36.9 Years**

---

## 📈 Dashboard Layout & Key Findings

1. **Executive Summary Header**:
   - Headline Metrics: 1,480 Total Employees | 238 Attrition Count | 16.08% Attrition Rate | 1,242 Active Staff.

2. **Demographic & Age Decomposition**:
   - Age Group Bins: 18-25 (35.77% Attrition), 26-35 (18.2%), 36-45 (10.5%), 46-55 (9.1%), 55+ (12.3%).
   - Clear indication that early-career professionals (18-25) present the single highest flight risk.

3. **Job Role & Satisfaction Matrix**:
   - Sales Representatives and Research Scientists exhibit higher churn compared to Senior Management.
   - Employees working frequent overtime with low Job Satisfaction (Rating 1 or 2) show a 3x higher probability of leaving.

---

## 💡 HR Strategic Recommendations

- **Early Career Retention Program**: Redesign onboarding and career progression pathways for employees aged 18-25 to curb the 35.77% attrition rate.
- **Overtime & Burnout Audit**: Review overtime workloads in Sales and R&D departments to prevent employee exhaustion.
- **Targeted Compensation Reviews**: Conduct stay-interviews for key mid-level roles with low satisfaction indicators.

---

## 🛠️ How to Open & Explore

1. Clone this repository:
   ```bash
   git clone https://github.com/albashmohandisahmed/hr-attrition-dashboard.git
   ```
2. Open `dashboard.png` to inspect the visual snapshot of the Tableau workbook layout.

---

## 👨‍💻 Author & Contact

**Ahmed Mohamed Abd El Hamid**  
*Data Analyst | Business Intelligence Analyst*  
📍 Cairo, Egypt  
📧 **Email**: [albashmohandisahmed@gmail.com](mailto:albashmohandisahmed@gmail.com)  
🔗 **LinkedIn**: [linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali](https://linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali)  
🐙 **GitHub**: [github.com/albashmohandisahmed](https://github.com/albashmohandisahmed)
