# 👥 HR Analytics Dashboard | Power BI

An interactive **HR Analytics Dashboard built using Microsoft Power BI** to analyze employee attrition, workforce demographics, job roles, salary levels, employee satisfaction, and tenure.

This project demonstrates an end-to-end **Data Analytics and Business Intelligence workflow**, transforming employee-level HR data into an interactive dashboard for workforce analysis and attrition monitoring.

---

## 📊 Dashboard Preview

![HR Analytics Dashboard](Dashboard.png)

---

## 📌 Project Overview

Employee attrition is an important HR challenge because high employee turnover can increase recruitment costs, reduce productivity, and affect organizational performance.

This project uses employee HR data to analyze patterns associated with employee attrition and provides an interactive Power BI dashboard for exploring workforce characteristics.

The dashboard focuses on:

* Employee headcount
* Employee attrition
* Attrition rate
* Average employee age
* Average salary
* Average years at company
* Attrition by gender
* Attrition by education field
* Attrition by age group
* Attrition by salary slab
* Attrition by job role
* Attrition by years at company

---

## 🎯 Business Objectives

The main objectives of this project are:

* Monitor overall employee attrition
* Calculate and track attrition rate
* Understand employee demographic patterns
* Identify job roles with higher attrition
* Analyze attrition across salary levels
* Analyze attrition across age groups
* Compare attrition between genders
* Analyze attrition across education fields
* Understand the relationship between employee tenure and attrition
* Provide HR stakeholders with an interactive analytical dashboard

---

## 🗂️ Dataset

The project uses an **HR Analytics employee dataset containing 1,480 employee records and 38 attributes**.

The dataset contains information related to:

* Employee demographics
* Department
* Job role
* Salary
* Business travel
* Job satisfaction
* Environment satisfaction
* Work-life balance
* Overtime
* Performance rating
* Years at company
* Years in current role
* Years since last promotion
* Years with current manager
* Employee attrition

### Important Fields

| Field                    | Description                                |
| ------------------------ | ------------------------------------------ |
| EmpID                    | Employee identifier                        |
| Age                      | Employee age                               |
| AgeGroup                 | Employee age category                      |
| Attrition                | Whether the employee left the organization |
| BusinessTravel           | Employee travel frequency                  |
| Department               | Employee department                        |
| DistanceFromHome         | Distance from home                         |
| Education                | Education level                            |
| EducationField           | Employee education field                   |
| EnvironmentSatisfaction  | Satisfaction with work environment         |
| Gender                   | Employee gender                            |
| JobInvolvement           | Employee involvement level                 |
| JobLevel                 | Employee job level                         |
| JobRole                  | Employee job role                          |
| JobSatisfaction          | Job satisfaction level                     |
| MaritalStatus            | Marital status                             |
| MonthlyIncome            | Monthly employee income                    |
| SalarySlab               | Salary category                            |
| NumCompaniesWorked       | Number of companies previously worked for  |
| OverTime                 | Overtime status                            |
| PercentSalaryHike        | Percentage salary increase                 |
| PerformanceRating        | Performance rating                         |
| RelationshipSatisfaction | Relationship satisfaction                  |
| StockOptionLevel         | Stock option level                         |
| TotalWorkingYears        | Total working experience                   |
| TrainingTimesLastYear    | Training sessions completed                |
| WorkLifeBalance          | Work-life balance rating                   |
| YearsAtCompany           | Years spent at current company             |
| YearsInCurrentRole       | Years in current role                      |
| YearsSinceLastPromotion  | Years since last promotion                 |
| YearsWithCurrManager     | Years with current manager                 |

---

## 🛠️ Tools & Technologies

* **Microsoft Power BI** — Dashboard development and visualization
* **Power Query** — Data preparation and transformation
* **DAX** — KPI and analytical calculations
* **CSV** — Source dataset
* **GitHub** — Project documentation and portfolio hosting

---

## 🔄 Project Workflow

```text
HR Analytics Dataset
        ↓
Data Import
        ↓
Data Cleaning & Transformation
        ↓
Data Modeling
        ↓
DAX Calculations
        ↓
KPI Development
        ↓
Data Visualization
        ↓
Interactive HR Dashboard
        ↓
Business Analysis
```

---

## 📊 Dashboard KPIs

The dashboard provides high-level HR performance indicators including:

* **Employee Count**
* **Attrition Count**
* **Attrition Rate**
* **Average Age**
* **Average Salary**
* **Average Years at Company**

These KPIs provide an overview of workforce size, employee turnover, and workforce characteristics.

---

## 📈 Dashboard Analysis

### Attrition by Gender

The dashboard compares employee attrition across:

* Male employees
* Female employees

This helps identify differences in attrition patterns across genders.

### Attrition by Education

Attrition is analyzed across different education fields, including:

* Life Sciences
* Medical
* Marketing
* Technical Degree
* Other education fields

### Attrition by Age

Employees are grouped into age categories to analyze attrition patterns across different stages of their careers.

### Attrition by Salary

Employees are grouped into salary slabs to understand how attrition varies across different income levels.

### Attrition by Job Role

The dashboard compares attrition across different job roles, helping identify roles that may require additional HR attention.

### Attrition by Years at Company

Employee tenure is analyzed to understand how attrition changes as employees spend more years with the organization.

---

## 💡 Key Business Questions

This dashboard can help HR teams answer questions such as:

1. What is the current employee attrition rate?
2. How many employees have left the organization?
3. Which age group has the highest number of attrition cases?
4. Which job roles experience higher attrition?
5. How does attrition vary across salary slabs?
6. Does attrition differ by gender?
7. Which education fields have higher attrition?
8. How does employee tenure relate to attrition?
9. What is the average employee age?
10. What is the average employee salary?
11. How many years do employees stay with the company on average?

---

## 🔍 Key Findings from the Dashboard

The dashboard visually highlights several important patterns:

* The **26–35 age group** has the highest number of attrition cases in the displayed dashboard.
* Employees in the **lowest salary slab (up to 5K)** account for the largest number of displayed attrition cases.
* **Laboratory Technician** is the job role with the highest displayed attrition count.
* **Research & Development** and **Sales** account for a large share of the displayed attrition cases.
* The dashboard shows differences in attrition between male and female employees.
* Attrition is concentrated more heavily among employees with shorter tenure.

> Note: Dashboard figures should be interpreted according to the filters and data version used by the Power BI report.

---

## 🧮 Data Analysis & DAX

DAX measures were used to calculate important HR metrics.

Examples include:

```DAX
Employee Count = COUNTROWS(HR_Analytics)
```

```DAX
Attrition Count =
CALCULATE(
    COUNTROWS(HR_Analytics),
    HR_Analytics[Attrition] = "Yes"
)
```

```DAX
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Employee Count],
    0
)
```

Additional measures can be created for average salary, average age, average tenure, and other HR metrics.

---

## 📁 Repository Structure

```text
hr-analytics-powerbi-dashboard/
│
├── README.md
├── Dashboard.png
│
├── PowerBI/
│   └── Project-2.pbix
│
└── Dataset/
    └── HR_Analytics.csv
```

---

## 📚 Skills Demonstrated

This project demonstrates practical skills in:

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis
* Data Modeling
* Power Query
* DAX
* KPI Development
* Data Visualization
* Business Intelligence
* HR Analytics
* Dashboard Design
* Business Analysis
* GitHub Documentation

---

## 🚀 Future Improvements

Potential improvements include:

* Adding department-level attrition analysis
* Adding overtime vs. attrition analysis
* Adding job satisfaction vs. attrition analysis
* Adding work-life balance analysis
* Adding employee turnover trends
* Adding interactive drill-through pages
* Adding advanced DAX time-independent HR metrics
* Adding predictive attrition analysis using machine learning
* Publishing the dashboard to Power BI Service

---

## 👨‍💻 Author

**Md Arshad Raza**

B.Tech — Computer Science & Engineering (AI & ML)


## ⭐ Project

