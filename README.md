# HR Employee Attrition Analysis Using SQL

## Project Overview

The **HR Employee Attrition Analysis** project focuses on analyzing employee workforce data to understand employee attrition patterns and identify potential factors contributing to employee turnover.

Using SQL, this project explores different employee attributes, including age, department, job satisfaction, work-life balance, overtime, salary hikes, years of experience, distance from home, and manager relationships.

The objective is to transform raw HR data into meaningful insights that can help HR professionals understand workforce trends and support data-driven employee retention strategies.

## Business Objectives

- Analyze overall employee attrition patterns.
- Identify employee groups with higher attrition rates.
- Understand the relationship between overtime and employee turnover.
- Analyze attrition across different age groups and departments.
- Evaluate the impact of work-life balance and job satisfaction.
- Examine the relationship between salary hikes and attrition.
- Analyze employee tenure and years since the last promotion.
- Understand how distance from home and manager relationships relate to attrition.

## Tools & Technologies

- **Database:** MySQL
- **Language:** SQL
- **Analysis Techniques:** Data aggregation, filtering, conditional logic, grouping, and joins.
- **SQL Concepts:** CASE WHEN, GROUP BY, WHERE, ORDER BY, AVG(), COUNT(), SUM(), MIN(), MAX(), ROUND(), CREATE VIEW, UPDATE, and LEFT JOIN.

## Database Structure

The project uses the `Employee_project` database with the following tables:

### 1. Attrition_employee

Contains employee-level HR information.

Key attributes include:

| Category | Columns |
|---|---|
| Employee Demographics | Age, Gender, Maritalstatus, Education |
| Employment Details | Department, Jobrole, Joblevel, BusinessTravel |
| Job Satisfaction | Jobsatisfaction, Jobinvolement, Enviromentsatisfaction |
| Compensation | Dailyrate, Percentsalaryhike, Stock_option_level |
| Work Experience | Totalworking_year, Years_at_company, Years_since_lastpromotion |
| Work Environment | Overtime, Work_life_balance, Distancefromhome |
| Employee Attrition | Attrition |

### 2. Department_lookup

Contains department-level reference information.

Columns:
- Department
- Region
- Department_head
- Employee_budget
- Employee_count_target

## Key Analysis Performed

### 1. Overall Employee Attrition
- Calculated the total number of employees.
- Analyzed employee distribution based on attrition status.
- Examined attrition distribution by gender.

### 2. Age-Based Attrition Analysis
- Categorized employees into age groups:
  - Young
  - Mid
  - Old
- Analyzed attrition across different age categories.

### 3. Work-Life Balance Analysis
- Examined employee attrition based on work-life balance.
- Compared employee satisfaction levels and workforce patterns.

### 4. Overtime Analysis
- Calculated total employees working overtime and not working overtime.
- Calculated attrition counts and attrition percentages for each overtime category.

### 5. Marital Status Analysis
- Compared employee attrition across marital status categories.
- Calculated attrition rates for each group.

### 6. Salary Hike Analysis
- Segmented employees into salary hike groups:
  - 11–14%
  - 15–19%
  - 20–25%
- Compared employee attrition rates across salary hike categories.

### 7. Promotion & Experience Analysis
- Analyzed attrition based on years since the last promotion.
- Examined average working experience across attrition groups.
- Evaluated employee tenure using minimum, maximum, and average years at the company.

### 8. Department-Wise Analysis
- Analyzed employee distribution by department.
- Calculated overtime rates.
- Examined average distance from home and average salary hike across departments.

### 9. Manager Relationship Analysis
- Grouped employees based on their years with their current manager:
  - 0–1 years
  - 2–3 years
  - 4–6 years
  - 7+ years
- Calculated attrition counts and rates for each group.

### 10. Distance from Home Analysis
- Segmented employees into distance categories:
  - 1–5 km
  - 6–10 km
  - 11–20 km
  - 21+ km
- Analyzed attrition percentages across distance groups.

## SQL Techniques Implemented

This project demonstrates practical implementation of several SQL concepts:

- **Aggregate Functions:** COUNT(), SUM(), AVG(), MIN(), MAX()
- **Conditional Logic:** CASE WHEN statements for employee categorization.
- **Grouping:** GROUP BY for department-wise and category-wise analysis.
- **Filtering:** WHERE conditions to analyze specific employee segments.
- **Sorting:** ORDER BY for organizing analytical results.
- **Calculated Metrics:** Attrition rate and overtime rate calculations.
- **Data Transformation:** UPDATE statements for creating employee categories.
- **Views:** Created a reusable analytical view named `attrition_labeles`.
- **Table Joins:** Used LEFT JOIN to combine employee information with department lookup data.

## Data Transformation & SQL View

Created a SQL view called `attrition_labeles` to make employee analysis more structured and reusable.

The view includes additional calculated attributes:

- Attrition flag (1 for Yes, 0 otherwise).
- Job involvement labels.
- Environment satisfaction labels.
- Job satisfaction labels.
- Work-life balance labels.
- Manager experience groups.
- Distance from home groups.
- Numeric sorting columns for categorized fields.

This helps simplify further analysis and improves the usability of the dataset.

## Business Value

The analysis provides a foundation for HR teams to:

- Understand employee turnover patterns.
- Identify workforce segments that may require additional attention.
- Monitor overtime and employee satisfaction.
- Evaluate compensation and promotion-related trends.
- Support employee engagement and retention initiatives.
- Make more informed HR decisions using data.

## Project Files

```text
HR-Employee-Attrition-Analysis/
│
├──HR_Attrition_Analysis.sql
└── README.md
```

## Conclusion

The HR Employee Attrition Analysis project demonstrates how SQL can be used to explore HR datasets, perform employee segmentation, calculate meaningful business metrics, and identify workforce trends.

By applying SQL queries, aggregate functions, conditional statements, views, and joins, this project converts employee-level data into structured information that can support data-driven HR decision-making.

---

**Author:** [Sangam kumari]

**Project Domain:** Human Resources Analytics

**Technology:** MySQL

**Skills Demonstrated:** SQL | Data Analysis | Data Cleaning | Data Transformation | Business Analytics
