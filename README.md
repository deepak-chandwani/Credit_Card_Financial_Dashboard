# 💳 Credit Card Financial Dashboard

An interactive Power BI dashboard that provides comprehensive insights into credit card customers and transactions. The project leverages SQL Server for data storage and Power BI for visualization, enabling business users to analyze revenue, customer behavior, transaction patterns, and key financial metrics.

---

## 📊 Dashboard Preview

### Customer Report

![Customer Report](customer_report.png)

### Transaction Report

![Transaction Report](cc_report.png)

---

## 🚀 Features

### Customer Dashboard
- Revenue, Interest, Income, and Customer Satisfaction KPIs
- Weekly Revenue Trend Analysis
- Revenue Distribution by:
  - Age Group
  - Gender
  - Marital Status
  - Education Level
  - Income Group
  - Dependent Count
  - Top 5 States
  - Customer Job
- Interactive slicers for:
  - Quarter
  - Week Start Date
  - Card Category
  - Gender
  - Income Group
  - Transaction Type

### Transaction Dashboard
- Revenue and Interest Analysis
- Transaction Amount & Transaction Count
- Quarterly Revenue vs Transaction Count
- Revenue by:
  - Card Category
  - Card Type
  - Expenditure Type
  - Education Level
  - Employment Type
- Interactive Filters

---

## 🛠️ Tech Stack

- **Power BI**
- **Microsoft SQL Server**
- **SQL**
- **DAX**
- **Power Query**
- **CSV Datasets**

---

## 📂 Project Structure

```
Credit-Card-Financial-Dashboard/
│
├── Dataset/
│   ├── customer.csv
│   ├── credit_card.csv
│   ├── cust_add.csv
│   └── cc_add.csv
│
├── SQL/
│   └── database.sql
│
├── Dashboard/
│   ├── Credit_Card_Report.pbix
│   ├── customer_report.png
│   └── cc_report.png
│
└── README.md
```

---

## 📈 Key Insights

- Revenue exceeds **57M** across all customers.
- Total Interest Earned is approximately **8M**.
- Quarterly revenue shows consistent growth, with **Q4** generating the highest revenue.
- Blue Card customers contribute the largest share of revenue.
- Business professionals and White-collar employees are among the highest revenue-generating customer segments.
- Bills, Entertainment, and Fuel are the leading expenditure categories.
- High-income customers generate significantly more revenue than medium- and low-income groups.

---

## 🗃️ Database

The data is stored in **SQL Server** using two primary tables:

- **cust_detail**
- **cc_detail**

Data is imported from CSV files using SQL scripts before connecting Power BI to SQL Server.

---

## 📌 KPIs

- Total Revenue
- Total Interest Earned
- Total Income
- Customer Satisfaction Score (CSS)
- Total Transaction Amount
- Total Transaction Count

---

## 📊 Visualizations

- KPI Cards
- Line Chart
- Bar Chart
- Stacked Bar Chart
- Matrix Table
- Interactive Slicers

---

## ⚡ How to Run

1. Clone the repository.

```bash
git clone https://github.com/yourusername/Credit-Card-Financial-Dashboard.git
```

2. Create the SQL Server database.

3. Import the CSV datasets.

4. Open the `.pbix` file in Power BI Desktop.

5. Update the SQL Server connection if required.

6. Refresh the data.

---

## 🎯 Skills Demonstrated

- SQL Server
- Power BI
- Data Cleaning
- ETL
- DAX Measures
- Data Modeling
- Dashboard Design
- Business Intelligence
- Data Visualization

---

## 👨‍💻 Author

**Deepak Chandwani**

Mechanical Engineering Undergraduate, NSUT

If you found this project helpful, consider giving it a ⭐ on GitHub.
