# 📊 Power BI Order Analysis Project

## 📌 Project Overview

This project focuses on cleaning, transforming, and preparing order data for business analysis using **Microsoft Power BI and Power Query**.

The main objective is to transform raw order data into a structured and analysis-ready dataset by applying different data cleaning and transformation techniques.

This project is part of my hands-on learning journey in Data Analytics.

## 🎯 Project Objectives

- Clean and prepare raw order data.
- Standardize text values and date formats.
- Identify and remove duplicate records.
- Combine multiple monthly datasets.
- Integrate product information using table merging.
- Calculate net order values.
- Categorize orders based on their values.

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- Power Query M (Custom Column Formulas)

## ⚙️ Tasks Performed

### 1. Data Import & Preparation
- Imported Excel datasets into Power BI.
- Selected the required worksheets.
- Renamed queries for better organization.

### 2. Data Cleaning
- Removed unnecessary spaces using Trim.
- Standardized text formatting.
- Corrected inconsistent and misspelled values.
- Handled date and numeric data types.
- Removed duplicate Order IDs.

### 3. Data Transformation
- Split Device Location into City and Division.
- Merged First Name and Last Name into Customer Name.
- Appended monthly order queries into a single dataset.
- Merged order data with the Product Catalog using Product ID.

### 4. Custom Calculations

**Net Order Value**

Calculated the net order value using:

`Quantity × Unit_Price × (1 − Discount)`

The result was stored as a Fixed Decimal Number in BDT.

**Order Value Group**

Categorized orders based on their net order values:

| Condition (BDT) | Category |
|---|---|
| ≥ 5,000 | High |
| ≥ 2,000 and < 5,000 | Medium |
| < 2,000 | Low |

All orders were included in the calculation, regardless of order status.

ject ## 📸 Project Screenshots

Screenshots of the data cleaning, transformation, and final results will be added here.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Power Query transformations.
- Append and Merge Queries.
- Data type management.
- Custom column creation.
- Conditional logic.
- Preparing datasets for data analysis.

## 🚀 Learning Journey

This project represents another step in my journey toward becoming a Data Analyst.

I believe that consistent practice and hands-on projects are essential for developing practical data analytics skills.

**Feedback and suggestions are always welcome!**

---
