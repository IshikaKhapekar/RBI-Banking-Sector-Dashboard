# 🏦 RBI Banking Sector Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-success)
![Data Modeling](https://img.shields.io/badge/Data%20Model-Star%20Schema-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

# 📌 Project Overview

The **RBI Banking Sector Dashboard** is an end-to-end Business Intelligence project developed using **Microsoft Power BI** to analyze the performance of **Scheduled Commercial Banks in India** using official data published by the **Reserve Bank of India (RBI)**.

The project transforms raw RBI statistical reports into interactive dashboards that provide insights into:

- Banking sector growth
- Asset quality
- Credit risk
- Capital adequacy
- Financial stability
- Bank-wise performance

The dashboard covers **20 years of banking data (2005–2025)** and demonstrates the complete analytics lifecycle including **data collection, cleaning, modeling, DAX calculations, visualization, and business insight generation**.

---

# 🎯 Business Problem

The Indian banking sector consists of numerous Scheduled Commercial Banks with varying financial performance over time. Monitoring assets, liabilities, non-performing assets (NPAs), and capital adequacy is essential for regulators, banking executives, analysts, and investors.

This project aims to build an interactive Power BI dashboard that enables stakeholders to:

- Monitor banking sector performance
- Evaluate asset quality
- Analyze credit risk
- Track capital adequacy
- Compare banks across multiple financial indicators
- Support strategic decision-making using data

---

# 🎯 Project Objectives

- Analyze banking sector performance from **2005–2025**
- Compare financial performance of Scheduled Commercial Banks
- Monitor Gross and Net NPAs
- Evaluate Capital Adequacy Ratio (CRAR)
- Study banking sector growth trends
- Identify top-performing and high-risk banks
- Generate actionable business insights

---

# 📂 Dataset Information

**Source:** Reserve Bank of India (RBI)

**Official Dataset:**
Statistical Tables Relating to Banks in India

**Time Period:**
2005 – 2025

The project combines four official RBI datasets.

---

## 📊 Assets Dataset

Contains information related to:

- Investments
- Advances
- Priority Sector Advances
- Total Assets

Purpose:

Used to evaluate banking sector growth, lending activity, investment trends, and asset expansion.

---

## 💰 Liabilities Dataset

Contains:

- Capital
- Deposits
- Reserves & Surplus
- Total Liabilities

Purpose:

Used to analyze the funding structure and financial position of banks.

---

## 📉 NPA Dataset

Contains:

- Gross NPAs
- Net NPAs
- Gross NPA Additions
- Gross NPA Reductions
- Gross NPA Write-offs

Purpose:

Used to monitor asset quality and credit risk.

---

## 🛡 CRAR Dataset

Contains:

- Capital to Risk Weighted Assets Ratio (CRAR)

Purpose:

Used to evaluate the financial resilience and capital adequacy of banks.

---

# 🧹 Data Cleaning & Transformation

Since RBI reports are published in formatted Excel tables, extensive preprocessing was performed before analysis.

Data preparation included:

- Removing unnecessary header rows
- Eliminating blank rows
- Handling merged cells
- Filling missing Year values
- Removing bank category summary rows
- Replacing unavailable values ("..") with nulls
- Removing errors generated during import
- Standardizing column names
- Combining multiple sheets into a clean analytical dataset
- Importing transformed data into Power BI using Power Query

---

# ⭐ Data Modeling

A **Star Schema** data model was implemented to ensure efficient filtering and reporting.

### Fact Tables

- Assets
- Liabilities
- NPA
- CRAR

### Dimension Tables

- Dim_Bank
- Dim_Year

Relationships were configured using **one-to-many cardinality** with **single-direction filtering** for optimal performance.

---

# 📈 Key Performance Indicators (KPIs)

The dashboard includes several banking KPIs developed using DAX measures.

- Total Assets
- Total Advances
- Total Deposits
- Gross NPA
- Net NPA
- Average CRAR
- Credit-to-Deposit Ratio
- Gross NPA Ratio
- Recovery Ratio
- Write-off Ratio
- Priority Sector Lending Percentage

---

# 📊 Dashboard Pages

## 📄 Page 1 — RBI Banking Sector Dashboard

<img width="1142" height="638" alt="Screenshot 2026-07-05 191801" src="https://github.com/user-attachments/assets/16bc68eb-5436-4a09-b6fd-9cb12175c9e1" />


Executive overview of the Indian banking sector.

Features:

- Total Assets
- Total Advances
- Total Deposits
- Gross NPA
- Net NPA
- Average CRAR
- Credit-to-Deposit Ratio
- Gross NPA Ratio
- Banking sector growth trend
- Top banks by total assets
- Interactive filters

---

## 📄 Page 2 — Asset Quality & Credit Risk Monitoring

<img width="1140" height="638" alt="Screenshot 2026-07-05 191838" src="https://github.com/user-attachments/assets/c540f83f-bae4-4351-baa9-a6383ff5f74b" />


Focuses on banking sector risk and asset quality.

Features:

- Gross vs Net NPA comparison
- Gross NPA trend
- Recovery Ratio trend
- Top banks by Gross NPA
- Risk monitoring matrix
- Recovery analysis
- Write-off analysis

---

## 📄 Page 3 — Insights & Key Findings

<img width="1140" height="642" alt="Screenshot 2026-07-05 191858" src="https://github.com/user-attachments/assets/35ca5af4-c645-4672-8f11-ad40bee8c15d" />


Summarizes analytical observations derived from the dashboards.

Includes:

- Banking sector growth analysis
- Asset quality trends
- Recovery performance
- Capital adequacy observations
- Market concentration
- Credit risk assessment
- Lending activity
- Overall conclusions

---

# 📌 Key Insights

### 📈 Banking Sector Growth

The Indian Scheduled Commercial Banking sector experienced consistent growth between 2005 and 2025. Total Assets, Deposits, and Advances increased steadily, with accelerated expansion after 2021.

---

### 📉 Asset Quality

Gross NPAs increased significantly until approximately 2018 before declining consistently, indicating improvements in banking sector asset quality and credit monitoring.

---

### 📊 Recovery Performance

Recovery Ratios improved during recent years, suggesting enhanced recovery mechanisms and better management of stressed assets.

---

### 🛡 Capital Strength

Banks maintained CRAR levels comfortably above the regulatory minimum, indicating strong capital buffers and improved financial resilience.

---

### 🏦 Market Concentration

Large Public Sector Banks, particularly **State Bank of India**, continue to dominate the Indian banking sector in terms of total assets and advances.

---

### ⚠ Credit Risk

Although overall NPAs have declined, certain banks continue to contribute disproportionately to sector-wide credit risk.

---

### 💳 Lending Activity

Credit expansion has remained strong alongside deposit growth, indicating sustained banking activity while maintaining healthy funding structures.

---

# 💡 Business Recommendations

Based on the analysis, the following recommendations can support banking sector stakeholders.

### Reserve Bank of India (RBI)

- Continue monitoring banks with relatively high NPA concentrations.
- Strengthen supervisory monitoring of credit risk.
- Maintain robust capital adequacy standards.

### Bank Management

- Improve credit appraisal processes.
- Strengthen loan recovery mechanisms.
- Focus on reducing Gross NPAs through proactive monitoring.

### Investors

- Monitor CRAR alongside Gross NPA trends.
- Prefer banks demonstrating improving recovery performance and stable asset quality.

---

# 🛠 Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel
- Star Schema Data Modeling

---

# 📸 Dashboard Preview

> Dashboard screenshots are available in this repository.

- Executive Overview
- Asset Quality & Credit Risk Monitoring
- Insights & Key Findings

---

# 📂 Repository Structure

```
RBI-Banking-Sector-Dashboard
│
├── RBI_Banking_Sector_Dashboard.pbix
├── Dataset
│   ├── Assets.xlsx
│   ├── Liabilities.xlsx
│   ├── NPA.xlsx
│   └── CRAR.xlsx
└── README.md
```

---

# 🚀 Future Enhancements

- Quarterly banking analysis
- Predictive NPA forecasting using Machine Learning
- Power BI Service deployment
- Mobile dashboard optimization
- Real-time RBI data integration

---

# 👩‍💻 Author

**Ishika Khapekar**

Data Analyst | Power BI | SQL | Python | Data Visualization

If you found this project interesting, feel free to ⭐ this repository.
