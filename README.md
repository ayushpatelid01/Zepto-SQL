# Zepto SQL EDA Project

This repository contains a project inspired by **Zepto**'s data and business problems, where Exploratory Data Analysis (EDA) is performed entirely using SQL queries. It showcases how SQL can be effectively used to gain insights from data related to customers, orders, products, and deliveries.

---

## 📌 Project Overview

The objective of this project is to:
- Conduct thorough Exploratory Data Analysis (EDA) using SQL.
- Understand customer behavior, order patterns, and product performance.
- Develop reusable and modular SQL scripts for analysis.

---

## 📁 Dataset Overview
The dataset was sourced from [Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv) and was originally scraped from Zepto’s official product listings. It mimics what you’d typically encounter in a real-world e-commerce inventory system.

Each row represents a unique SKU (Stock Keeping Unit) for a product. Duplicate product names exist because the same product may appear multiple times in different package sizes, weights, discounts, or categories to improve visibility – exactly how real catalog data looks.

🧾 Columns:
- **sku_id:** Unique identifier for each product entry (Synthetic Primary Key)

- **name:** Product name as it appears on the app

- **category:** Product category like Fruits, Snacks, Beverages, etc.

- **mrp:** Maximum Retail Price (originally in paise, converted to ₹)

- **discountPercent:** Discount applied on MRP

- **discountedSellingPrice:** Final price after discount (also converted to ₹)

- **availableQuantity:** Units available in inventory

- **weightInGms:** Product weight in grams

- **outOfStock:** Boolean flag indicating stock availability

- **quantity:** Number of units per package (mixed with grams for loose produce)

---

## 🏗️ Future Enhancements

- Automate EDA leveraging Python integration with SQL.
- Develop dashboards using visualization tools like Metabase or Power BI based on SQL insights.
- Extend cohort and retention analyses with advanced SQL window functions.
