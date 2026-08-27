# 📊 HR Analytics Power BI Dashboard

## 🚀 Project Overview

**HR Analytics Power BI Dashboard** is an interactive business intelligence project designed to transform raw HR data into **actionable workforce insights**.

The dashboard helps HR teams and business leaders monitor employee trends, understand workforce composition, identify attrition patterns, and make **data-driven decisions**.

---

## 🎯 Project Objectives

* Analyze overall workforce trends
* Monitor employee headcount and attrition
* Understand employee demographics
* Analyze departments and job roles
* Identify key factors related to employee turnover
* Track important HR KPIs
* Build an interactive and user-friendly Power BI dashboard
* Convert raw HR data into meaningful business insights

---

## 🛠️ Tools & Technologies

* **Power BI**
* **Power Query**
* **DAX**
* **Microsoft Excel / CSV**
* **Data Cleaning & Transformation**
* **Data Modeling**
* **Data Visualization**

---

## 📌 Key KPIs

The dashboard focuses on important HR metrics such as:

* 👥 Total Employees
* 📉 Attrition Rate
* 🧑‍💼 Active Employees
* 🚪 Employee Attrition
* 💰 Average Salary
* 🎂 Average Employee Age
* 🏢 Department-wise Employees
* 💼 Job Role-wise Workforce
* ⚧️ Gender Distribution

---

## 📊 Dashboard Insights

The analysis provides insights into:

### 👥 Workforce Analysis

Understand employee distribution across departments, roles, and demographics.

### 📉 Attrition Analysis

Identify employee turnover patterns and areas with higher attrition.

### 🏢 Department Analysis

Compare workforce size and employee trends across different departments.

### 💼 Job Role Analysis

Analyze employee distribution and attrition across various job roles.

### 💰 Salary Analysis

Explore salary patterns and their relationship with employee characteristics.

### 👨‍👩‍👧 Demographic Analysis

Analyze workforce composition based on age, gender, education, and other available attributes.

---

## 🔄 Project Workflow

```text
Raw HR Data
     ↓
Data Cleaning
     ↓
Power Query Transformation
     ↓
Data Modeling
     ↓
DAX Measures
     ↓
Interactive Visualizations
     ↓
HR Insights & Recommendations
```

---

## 🧮 Power BI & DAX

The project uses DAX measures to calculate important HR metrics and create dynamic business insights.

Examples include:

```DAX
Total Employees = COUNTROWS(EmployeeData)
```

```DAX
Active Employees = 
CALCULATE(
    [Total Employees],
    EmployeeData[Attrition] = "No"
)
```

```DAX
Attrition Count = 
CALCULATE(
    [Total Employees],
    EmployeeData[Attrition] = "Yes"
)
```

```DAX
Attrition Rate = 
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

---

## 📂 Repository Structure

```text
hr-analytics-powerbi-dashboard/
│
├── 📊 HR_Analytics_Dashboard.pbix
├── 📁 Dataset/
│   └── HR_Data.xlsx
│
├── 📁 Screenshots/
│   └── dashboard.png
│
├── 📁 Documentation/
│   └── Project_Insights.pdf
│
└── README.md
```

---

## 💡 Business Impact

This project demonstrates how HR data can be transformed into actionable insights that can help organizations:

* Identify workforce trends
* Monitor employee attrition
* Understand high-risk areas
* Improve workforce planning
* Support HR decision-making
* Develop data-driven employee retention strategies

---

## 🧠 Skills Demonstrated

**Power BI | DAX | Power Query | Data Cleaning | Data Modeling | Data Visualization | HR Analytics | Business Intelligence | Data Analysis**

---

## 📸 Dashboard Preview

Add your dashboard screenshot here:

``` ## Markdown 
[HR Analytics Dashboard](Screenshots/dashboard.png)
```
<img width="956" height="509" alt="Screenshot 2026-08-26 214046" src="https://github.com/user-attachments/assets/b58ba4cd-d0c1-462d-a455-3402c0a5d6e1" />

---

## 🔮 Future Enhancements

* Add employee attrition prediction
* Implement advanced DAX calculations
* Add year-over-year HR analysis
* Build automated data refresh
* Add predictive analytics using Python
* Develop an executive HR summary page

---

## 👨‍💻 Author

**Aditya Kalyan**  connect by linkedin : https://www.linkedin.com/in/adityaakalyan/ 

Data Analyst | Data Analytics Trainer

**Skills:** SQL | Power BI | DAX | Python | Excel | ETL | Data Visualization

---

⭐ If you find this project useful, consider **starring the repository**

#PowerBI #HRAnalytics #DataAnalytics #DAX #PowerQuery #BusinessIntelligence #DataAnalyst #Dashboard
