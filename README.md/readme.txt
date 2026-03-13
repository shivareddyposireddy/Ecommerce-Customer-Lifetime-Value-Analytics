# E-Commerce Customer Lifetime Value & Revenue Analytics

## Project Overview

This project analyzes an e-commerce retail dataset to understand customer purchasing behavior, revenue trends, and high-value customers.

The goal of the project is to identify **valuable customers, top-selling products, and revenue trends** using **Python for data analysis and Power BI for visualization**.

This type of analysis is commonly used by e-commerce companies such as Amazon, Flipkart, Shopify, and Alibaba to improve marketing strategies and customer retention.

---

# Business Problem

E-commerce companies need to answer important questions such as:

• Which customers generate the most revenue?
• Which products sell the most?
• Which countries contribute the highest sales?
• Which customers have the highest lifetime value?

By answering these questions, companies can improve **marketing strategies, product recommendations, and revenue growth**.

---

# Dataset

Dataset used: **Online Retail Dataset**

The dataset contains transaction-level information including:

| Column      | Description                |
| ----------- | -------------------------- |
| InvoiceNo   | Order number               |
| StockCode   | Product ID                 |
| Description | Product name               |
| Quantity    | Units purchased            |
| InvoiceDate | Purchase date              |
| UnitPrice   | Price of product           |
| CustomerID  | Unique customer identifier |
| Country     | Customer location          |

---

# Tools & Technologies

The project was built using the following tools:

• Python
• Pandas
• NumPy
• Matplotlib
• Power BI

Development environment: VS Code

---

# Project Workflow

## 1 Data Cleaning (Python)

The dataset contained missing values and inconsistent records.

Cleaning steps performed:

• Removed missing CustomerID values
• Removed negative quantities
• Removed negative product prices
• Converted date columns into datetime format
• Created a new column **TotalPrice = Quantity × UnitPrice**

Cleaned dataset generated:

```
cleaned_retail.csv
```

---

## 2 Exploratory Data Analysis (Python)

Performed analysis to understand sales patterns:

• Monthly revenue analysis
• Top selling products
• Revenue by country
• Customer purchasing patterns

Generated datasets:

```
monthly_revenue.csv
top_products.csv
customer_clv.csv
```

---

## 3 Customer Segmentation (RFM Analysis)

Customers were segmented using **RFM analysis**:

R – Recency (last purchase)
F – Frequency (number of purchases)
M – Monetary (total spending)

This helps identify:

• High value customers
• Loyal customers
• At-risk customers

---

## 4 Customer Lifetime Value (CLV)

Customer Lifetime Value helps estimate the total value a customer generates for a business.

Formula used:

CLV = Average Order Value × Purchase Frequency

This helps businesses identify **high-value customers for targeted marketing**.

---

# Power BI Dashboards

Interactive dashboards were built using Microsoft Power BI.

## 1 Executive Overview

Shows key business metrics.

KPIs:
• Total Revenue
• Total Orders
• Total Customers
• Average Order Value

Visualization:
• Monthly Revenue Trend

---

## 2 Customer Insights

Shows customer behavior and segmentation.

Charts:
• Top Customers by Revenue
• Customer Spending Distribution
• RFM Customer Segmentation

---

## 3 Revenue & Product Analytics

Shows product performance and revenue insights.

Charts:
• Top Selling Products
• Revenue by Product
• Product Sales Distribution

---

# Key Insights

• A small group of customers contributes a large portion of total revenue.
• Some products generate significantly higher sales than others.
• Revenue varies across months showing seasonal demand patterns.
• Customer segmentation helps identify loyal and high-value customers.

---

# Project Folder Structure

```
Ecommerce-Customer-Analytics

dataset/
    online_retail.csv
    cleaned_retail.csv
    monthly_revenue.csv
    top_products.csv
    customer_clv.csv

python/
    data_cleaning.py
    eda_analysis.py
    rfm_analysis.py
    clv_analysis.py

powerbi/
    ecommerce_dashboard.pbix

images/
    dashboard.png

README.md
```

---

# Dashboard Preview

Power BI dashboards provide interactive insights into revenue, customer behavior, and product performance.

---

# Conclusion

This project demonstrates how data analysis can be used to extract meaningful insights from raw e-commerce data.

Skills demonstrated in this project:

• Data cleaning using Python
• Exploratory data analysis
• Customer segmentation using RFM
• Customer lifetime value analysis
• Business dashboard creation using Power BI

---

# Author

Shiva Reddy
Aspiring Data Analyst
